Official Shadowsocks implementations under active maintenance: 


## Servers

- [shadowsocks][ss]: The original Python implementation.
- [shadowsocks-libev][ss-libev]: Lightweight C implementation for embedded devices and low end boxes. Very small footprint (several megabytes) for thousands of connections.
- [shadowsocks-go][ss-libev]: Go implementation with multi-port, multi-password, user management and traffic statistics support for commercial deployments.
- [go-shadowsocks2][go-ss2]: Another Go implementation focusing on core features and code reusability.



### Feature comparison

                  | [ss]      | [ss-libev]  |  [ss-go]  | [go-ss2]
----------------- | --------- | ----------- | ----------|------
TCP Fast Open     |     ✓     |      ✓      |      ✗    | ✗
Multiuser         |     ✓     |      ✓      |      ✓    | ✗
Management API    |     ✓     |      ✓      |      ✗    | ✗
Redirect mode     |     ✗     |      ✓      |      ✗    | ✓
Tunnel mode       |     ✓     |      ✓      |      ✗    | ✓
UDP Relay         |     ✓     |      ✓      |      ✓    | ✓
AEAD ciphers      |    ✓      |      ✓      |      ✗    | ✓
Plugin            |     ✗     |      ✓      |      ✗    | ✗


## Clients

- [shadowsocks-android][ss-android]: Android client.
- [shadowsocks-windows][ss-win]: Windows client.
- [shadowsocksX-NG][ssx-ng]: MacOS client.
- [shadowsocks-qt5][ss-qt5]: Cross-platform client for Windows/MacOS/Linux.



### Feature comparison


                   | [ss-win] | [ssx-ng] | [ss-qt5] | [ss-android]
------------------ | --------- | -------------- | ----- | ------- 
System Proxy       |    ✓      |      ✓         |  ✗    |    ✓    
CHNRoutes          |    ✓      |      ✓         |  ✗    |    ✓    
PAC Configuration  |    ✓      |      ✓         |  ✗    |    ✗    
Profile Switching  |    ✓      |      ✓         |  ✓    |    ✓    
QR Code Scan       |    ✓      |      ✓         |  ✓    |    ✓    
QR Code Generation |    ✓      |      ✓         |  ✓    |    ✓    



[ss]: https://github.com/shadowsocks/shadowsocks
[ss-libev]: https://github.com/shadowsocks/shadowsocks-libev
[ss-go]: https://github.com/shadowsocks/shadowsocks-go
[go-ss2]: https://github.com/shadowsocks/go-shadowsocks2
[ss-win]: https://github.com/shadowsocks/shadowsocks-csharp
[ssx-ng]: https://github.com/shadowsocks/ShadowsocksX-NG
[ss-qt5]: https://github.com/shadowsocks/shadowsocks-qt5
[ss-android]: https://github.com/shadowsocks/shadowsocks-android

