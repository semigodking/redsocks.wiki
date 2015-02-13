打算用这里来记录一些想法，以便其它人可以更好地参与进来。

新增功能
1. 基于TCP的DNS Resolver
这个功能主要是为了方便解决DNS污染问题。你可以将基于UDP的DNS请求通过TCP连接转发，甚至可以再将用于转发的TCP连接重定向到redsocks提供的透明代理从而实现通过代理转发DNS请求的目的。

### 待实现功能：
1. 内置GoAgent Client   
内置GoAgent Client 可以在连接被墙时，将HTTP请求通过GoAgent进行代理。仅需要实现HTTP的支持，不需要支持HTTPS。这个功能可以通过配置使其仅对部分域名下的访问生效，如youtube.com等。此功能应该可有效提高视频网站的访问速度。

2. 内置Shadowsocks客户端   
没有研究过shadowsocks的协议，估计不会太复杂。在REDSOCKS2现有架构上加入shadowsocks的支持应该是可行的。如果有人在这方面有所研究且希望实现此功能的话，欢迎联系我。如果你能直接将代码提交过来那就更好了.