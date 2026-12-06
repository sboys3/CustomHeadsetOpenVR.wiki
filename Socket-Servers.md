# Socket Servers

The driver exposes two sockets that external applications can use to read driver state and change settings in real time while the driver is running.

* `CustomHeadset` — driver state and config overrides
* `PackedFoveation` — packed foveation values

## Overview

The socket servers have a basic message format that is used both for sending commands to the server and receiving events from the server. On connection, the server will send some events containing information to the client. To prevent the server from ever getting blocked, it will only wait five hundred milliseconds for things to be sent to the client. If the client fails to consume messages in a timely manner, it will disconnect the client. So, in order to remain connected, you must always be ready to consume messages from it. If you do not want to consume messages because it is not required by your application, you can call the PauseOutput command and then finish consuming any events that may still be in the socket.

The `CustomHeadset` server exists mainly so that applications can acquire real time information about the driver. In addition, vendor drivers that use different names and settings directories should still keep this AIM socket name, which allows applications to find the settings directory no matter where it is. The config overrides also provide an easy way for applications to temporarily override settings, potentially with higher write frequencies than would be possible for the file. The config overrides are cleared upon socket disconnection.

The `PackedFoveation` server is designed as a standard interface for configuring Packed Foveation from an application that submits Packed Frames. This allows the application to determine if Packed Foveation is available and apply settings so that the parameters of the foveation match in both places. The settings can either be configured within the application itself or within the driver. In the case where the application has dedicated settings for Packed Foviation, it should write the settings and enable it automatically using this server. Alternatively, the application can have no settings interface for Packed Foviation and instead can read the settings through this server and apply them to itself. The preferred method is having the application client do all of the configuration so that it can constrain them to what it supports and allow users to configure it on a per application basis.  
If this standard for encoding foveation becomes widespread, implementing a compatible server in other compositors would allow them to support and interoperate with existing packed foveation clients.

## Endpoints

| Server | Windows | Linux |
|--------|---------|-------|
| `CustomHeadset` | Named pipe `\\.\pipe\CustomHeadset` | Unix socket `$XDG_RUNTIME_DIR/CustomHeadset.sock` |
| `PackedFoveation` | Named pipe `\\.\pipe\PackedFoveation` | Unix socket `$XDG_RUNTIME_DIR/PackedFoveation.sock` |

Note: The PackedFoveation server is named CustomHeadsetFoveation 1.3.1, any versions after that have the correct name listed here.

On Linux the socket is created in `/tmp` if `XDG_RUNTIME_DIR` is not set. Any number of clients can be connected at the same time.

## Message Format

Every message in both directions uses the same framing:

| Field | Size |
|-------|------|
| Name size | 1 byte |
| Name | `name size` bytes |
| Null | 1 byte |
| Data size | 4 bytes, little endian |
| Data | `data size` bytes |
| Null | 1 byte |

Example:  
Type: Hello  
Data: World  
Binary form:  
`0x05 0x48 0x65 0x6c 0x6c 0x6f 0x00 0x05 0x00 0x00 0x00 0x57 0x6f 0x72 0x6c 0x64 0x00`

## Common Commands

Both servers accept:

| Command | Data | Description |
|---------|------|-------------|
| `Ping` | none | the server responds with `Pong` |
| `PauseOutput` | none | the server stops sending events to this client, dropping them until `ResumeOutput` |
| `ResumeOutput` | none | the server starts sending events to this client again |

Use `PauseOutput` if your client only sends commands and does not want to keep reading events. Failing to read the events from the server within 500 milliseconds will cause it to close your connection. So, if you do not want to consume events in a timely fashion, call pause output and then drain any events out of the server.

## Config Server (`CustomHeadset`)

### Connection Events

Sent immediately on connect:

| Event | Data | Description |
|-------|------|-------------|
| `IsCustomHeadsetEnabled` | 1 byte | always `1`, But could be zero if in the future there is some reason for this socket to exist but the driver to be disabled. |
| `IsRunningHeadset` | 1 byte | `1` if the driver is running a headset, `0` otherwise. Specifically, this refers to headsets that have their own tabs and are mostly being run by this driver. |
| `HeadsetType` | 4 bytes little endian | the connected headset, see the HeadsetType enum in [config.h](https://github.com/sboys3/CustomHeadsetOpenVR/blob/main/CustomHeadsetOpenVR/src/Config/Config.h#L147)|
| `ConfigFolder` | string | the driver's config folder; `settings.json` is in it |

### State Events

Sent whenever the value changes in addition to being sent at startups.

| Event | Data |
|-------|------|
| `IsRunningHeadset` | 1 byte |
| `HeadsetType` | 4 bytes little endian |


### Commands

| Command | Data | Description |
|---------|------|-------------|
| `ConfigOverride` | JSON | merged on top of the driver's config, same format as `settings.json`. Only applied while the client is connected and removed when it disconnects. Empty data unsets the client's override |
| `ReceiveOverrides` | none | opt in to `OverrideSet` / `OverrideRemoved`; all existing overrides are sent immediately |
| `Reset` | none | does what disconnecting does, without disconnecting: removes the client's override and stops sending it override events. Note: not available in 1.3.1. |

### Override Events

Only sent to clients that sent `ReceiveOverrides`, and only to those clients. These are mainly for use to allow the compositor to get overrides by being a client to this server, but they can also be useful to find out what the overrides are for any application.

| Event | Data | Description |
|-------|------|-------------|
| `OverrideSet` | JSON object | the override, with an `"overrideId"` field added. Sent when an override is added or replaced |
| `OverrideRemoved` | `{"overrideId": "..."}` | sent when an override is removed |


## Packed Foveation Server (`PackedFoveation`)

Values are binary:

| Type | Encoding |
|------|----------|
| Bool | 1 byte, `0` or `1` |
| Int | 4 bytes little endian |
| Double | 8 bytes little endian, IEEE 754 |

### Connection Events

`PackedFoveationSupport` (the supported option names joined by `|`)
A  minimal server should support at least `CenterSizeX|CenterSizeY|FovX|FovY|Centered|GridCount|CellPadding|FoveaPadding|Enable`, But custom headset implements all of the following options in the next section. This event is the first event that the server will send, so you can count on parsing it first as soon as the server connects.

After that, the server sends the current values for each of the options.



### Option Events

Each option is one message that works in both directions. It serves as both an event from the server and a command from the client. The server will send the event at startup and whenever the value changes, and the client can send the command to change the value.

| Event | Type |
|-------|------|
| `Enable` | Bool |
| `CenterSizeX` | Double |
| `CenterSizeY` | Double |
| `FovX` | Double |
| `FoveY` | Double |
| `Centered` | Bool |
| `GridCount` | Int |
| `CellPadding` | Double |
| `FoveaPadding` | Double |
| `DataThreshold` | Double |
| `FoveaTransition` | Double |
| `DisableForInvalidData` | Bool |

* **Server → client**: sent whenever the value changes
* **Client → server**: sets the value. A client's values only apply to that client and are removed when it disconnects, reverting to the base config

The server sending events is also triggered whenever the value is changed by the client, so it serves as an echo mechanism for whenever the value is changed. However, if the client writes the same as the existing value, it will not respond.

### Commands

| Command | Data | Description |
|---------|------|-------------|
| `Reset` | none | removes the values set by this client and reverts to the base config |
