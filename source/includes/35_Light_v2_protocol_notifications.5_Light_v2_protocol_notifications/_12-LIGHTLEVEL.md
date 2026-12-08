## LIGHT\_LEVEL

Used to inform the proxy that the light level has changed.


### Name

`LIGHT_LEVEL ()`



| Parameter | Type | Description                                    |
| --------- | ---- | ---------------------------------------------- |
| (value)   | INT  | Percent from 0-100 of the current light level. |

The level is sent as the notification's value, not as a named parameter in a table. The proxy reads the message data as a number and ignores parameters such as `LEVEL`.


### Example

`C4:SendToProxy(5001, "LIGHT_LEVEL", 75, "NOTIFY")`

A table such as `{LEVEL = 75}` isn't read by the proxy, and the level doesn't change.


### Returns

`None`


### Usage Note

LIGHT\_LEVEL is being deprecated. New drivers should use [LIGHT\_BRIGHTNESS\_CHANGED][2] and [LIGHT\_BRIGHTNESS\_CHANGING][1].

As of Operating System 3.3.0, drivers should no longer send incremental notifies of light level every 20ms, 500ms, 1000ms, etc, as the lights brightness ramps. Sending excessive incremental level updates caused performance issues including:

- Excessive slowness in Proxies, Director, and Navigators.
- Slow performance and inaccurate states for Advanced Lighting Scene tracking.
- Excessive Zigbee traffic and often incorrect keypad button LED status.
- Inconsistent slider movement in Navigators.
- Excessive triggering and sometimes incorrect Composer programming being fired.

See the [LIGHT\_BRIGHTNESS\_CHANGING][1] notification for additional information.

[1]:	https://snap-one.github.io/docs-driverworks-proxyprotocol-lightv2/#light-v2-protocol-notifications-light_brightness_changing
[2]:	https://snap-one.github.io/docs-driverworks-proxyprotocol-lightv2/#light-v2-protocol-notifications-light_brightness_changed