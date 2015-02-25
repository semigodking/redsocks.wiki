# 什么是REDSOCKS2
REDSOCKS2是基于原版REDSOCKS做大量改进而成的智能透明代理软件。为区别于原版REDSOCKS，特改名为REDSOCKS2。
REDSOCKS2在几乎兼容原REDSOCKS的全部功能（除dnstc）的同时，还向您提供以下功能：

* 智能代理(autoproxy)功能，无需黑白名单即可自动将且仅将到无法直接正常连接的网站或目标的连接通过代理转发。
* TCPDNS功能，将基于UDP的DNS请求通过TCP连接透明转发，达到防止DNS污染的目的。
* 内置[shadowsocks](http://shadowsocks.org/)代理支持
* direct代理，不通过代理中转的透明转发功能
* 将TCP连接透明转发到指定的网络接口

# 关于捐助开发
持开发并维护这个软件需要我投入大量业余时间和精力。如果你觉得我所做的这些工作对你有帮助的话，请考虑捐助开发，给我动力。
接受捐助方式：  
    支付宝帐号： semigodking@gmail.com

# 智能代理(autoproxy)功能介绍
当智能代理功能关闭时，REDSOCKS2会将所有通过iptables等方式重定向到REDSOCKS监听端口的TCP连接通过指定的代理进行中转。  
当智能代理功能打开时（REDSOCKS部分的autoproxy属性值不为0），在REDSOCKS2的监听端口接收到通过iptables等方式重定过来的TCP连接时，会首先尝试不通过代理而是直接将这些连接进行中转。当直接中转发生错误或连接超时，REDSOCKS2才会再次将这些遇到问题的连接通过指定代理中转。为了到提高连接超时目标的中转速度，REDSOCKS2内部有cache，会根据内部的一些规则和机制将到这些目标的连接直接通过指定代理进行中转而不尝试直接连接。简单来说就是：能直接连接的直接连接，直接连接走不通的就走代理。   
利用智能代理可以有效提高正常网站的访问速度，无障碍地访问特殊网站，有效减少代理流量使用。 

# 应用场景与配置
### 基本配置与使用
要运行REDSOCKS2请先为它准备一份配置文件。该配置文件的详细格式及内容请参考_redsocks.conf.example_.  
REDSOCKS2的配置文件要求必须包含base部分。在后续章节中将不再重复出现该部分，请在配置时注意将该部分内容写入配置文件。

    base {
      log_debug = off; 
      log_info = on;
      daemon = on;
      redirector= iptables;
    }

主要参数：
* log_debug   - on/off 打开或关闭调试信息  
* log_info    - on/off 打开或关闭基本信息  
* daemon      - on/off 是否使用daemon模式运行  
* redirector  - iptables/pf/ipf/generic 重定向器，Linux下请使用iptables  

### 智能代理(autoproxy)
智能代理的配置如下。

    redsocks {
     local_ip = 192.168.1.1;
     local_port = 1081;
     ip = 192.168.1.1;
     port = 9050;
     type = socks5;
     timeout = 12;
     autoproxy = 1;
     //login = "username";
     //password = "password";
    }

主要参数：  
* local_ip     - 用于接受重定向连接的本地IP，应该与你要转发的网段的IP在同一网段(或包含)  
* local_port   - 用于接受重定向连接的本地端口  
* ip           - 代理服务器的IP或域名  
* port         - 代理服务器的端口  
* type         - socks4/socks5/http-connect/http-relay/direct/shadowsocks 代理服务器的类型  
* timeout      - 超时值。在智能代理打开时，当尝试直接连接到目标IP的时候，如果连接超时，则认为此IP不可达，需要通过代理中转。在智能代理关闭时，此超时值仅适用于到代理服务器的连接建立，如超时则连接被关闭，不再做任何尝试。**此值不建议设置过小，设置过小将导致正常网站因偶尔的连接速度变慢而被加入屏蔽网络缓存，进而使后续到这些网站的访问需要通过代理**。  
* autoproxy    - 0/1。当此值为0时，表示关闭智能代理。当此值不为0时，表示智能代理开启。  
* login        - 当代理服务器需要认证时，指定代理服务器的用户名。 **当代理类型为shadowsocks时，此值被用于指定代理的加密方式。 **
* password     - 当代理服务器需要认证时，指定代理服务器的密码。  

# iptables的配置
该部分暂未完成。