打算用这里来记录一些想法，以便其它人可以更好地参与进来。

新增功能
1. 基于TCP的DNS Resolver
这个功能主要是为了方便解决DNS污染问题。你可以将基于UDP的DNS请求通过TCP连接转发，甚至可以再将用于转发的TCP连接重定向到redsocks提供的透明代理从而实现通过代理转发DNS请求的目的。

### 待实现功能：
1. 内置GoAgent Client   
内置GoAgent Client 可以在连接被墙时，将HTTP请求通过GoAgent进行代理。仅需要实现HTTP的支持，不需要支持HTTPS。这个功能可以通过配置使其仅对部分域名下的访问生效，如youtube.com等。此功能应该可有效提高视频网站的访问速度。

2. 内置Shadowsocks客户端   
已经初步实现了一个可以工作的基于TCP的shadowsocks proxy。还有很多细节需要完善。由于我的时间有限，估计正式放出还有得等了。