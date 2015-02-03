打算用这里来记录一些想法，以便其它人可以更好地参与进来。

### 待实现功能：
1. 基于TCP的DNS Resolver（已经基本实现）   
这个功能主要是为了方便解决DNS污染问题。
2. 内置GoAgent Client   
内置GoAgent Client 可以在连接被墙时，将HTTP请求通过GoAgent进行代理。仅需要实现HTTP的支持，不需要支持HTTPS。这个功能可以通过配置使其仅对部分域名下的访问生效，如youtube.com等。此功能应该可有效提高视频网站的访问速度。

