redocks2是原来redoscks的升级版，支持了更多的代理方法，也修正了不少bug.和原来的redsocks一样，也可以在android平台上使用，在作者@semigodking的帮助下，我顺利编译成功了redsocks，下面讲一下编译方法：
首先，redsocks2可以使用git下载redsocks2最先的源代码。
然后，我们需要对源代码做以下几个修改：android NDK编译需要这样几个文件，分别是search.h,tsearch.c,twalk.c,twalk.c,tdelte.c,tdenstroy.c，网上可以搜到这几个文件，搜到之后下载下来放到redsocks2的元代目录下即可，和原来的源代码平级；
其次，android NDK编译需要以下类库，libevent和openssl类库。在源代码目录下创建一个android文件夹，再在android文件夹创建一个jni文件夹，还有个version.c文件。version.c文件的内容就是版本信息，您可以自己改为最新的，如下：

    //============start===================
    /* this file is auto-generated during build */
    #include "../version.h"
    const char* redsocks_version = 
    "redsocks.git/release-0.65-50-g09ffb10 OpenSSL-unclean"
    ;
    //================end=============

接下来，你需要从github上搜索shadows-android项目，把andorid部分里的jni文件下的openssl和libevent2复制过来，放在redosocks/android/jni目录下。
同时在redosocks/android/jni目录下创建两个文件，分别是Android.mk和Application.mk，这是android NDK编译所必须的两个文件。
Android.mk的内容如下:

    LOCAL_PATH := $(call my-dir)
    LOCAL_SHORT_COMMANDS := true

    ########################################################
    ## libevent
    ########################################################

    include $(CLEAR_VARS)

    LIBEVENT_SOURCES := \
    	buffer.c \
    	bufferevent.c bufferevent_filter.c \
    	bufferevent_openssl.c bufferevent_pair.c bufferevent_ratelim.c \
    	bufferevent_sock.c epoll.c \
    	epoll_sub.c evdns.c event.c \
        event_tagging.c evmap.c \
    	evrpc.c evthread.c \
    	evthread_pthread.c evutil.c \
    	evutil_rand.c http.c \
    	listener.c log.c poll.c \
    	select.c signal.c strlcpy.c
    
    LOCAL_MODULE := libevent2
    LOCAL_SRC_FILES := $(addprefix libevent2/, $(LIBEVENT_SOURCES))
    LOCAL_CFLAGS := -O2 -I$(LOCAL_PATH)/libevent2 \
    	-I$(LOCAL_PATH)/libevent2/include \
    	-I$(LOCAL_PATH)/openssl/include

    include $(BUILD_STATIC_LIBRARY)
    ########################################################
    ## OpenSSL
    ########################################################
    include $(CLEAR_VARS)
    LOCAL_SHORT_COMMANDS := true
    openssl_subdirs := $(addprefix $(LOCAL_PATH)/openssl/,$(addsuffix /Android.mk, \
    	crypto \
    	ssl \
    	))
    include $(openssl_subdirs)

    ########################################################
    ## redsocks
    ########################################################

    include $(CLEAR_VARS)
    REDSOCKS_PATH := $(LOCAL_PATH)/../../../..
    LOCAL_PATH := $(REDSOCKS_PATH)
    JNI_PATH := $(LOCAL_PATH)/android/jni/


    LOCAL_MODULE:= redsocks

    LOCAL_SRC_FILES := \
	    parser.c main.c redsocks.c log.c direct.c ipcache.c autoproxy.c encrypt.c shadowsocks.c http-connect.c \
    	socks4.c socks5.c http-relay.c base.c base64.c md5.c http-auth.c utils.c redudp.c socks5-udp.c shadowsocks-udp.c \
    	tcpdns.c tsearch.c tdelete.c tdestroy.c tfind.c twalk.c \
    	$(LOCAL_PATH)/android/version.c

    LOCAL_C_INCLUDES := \
    	$(JNI_PATH)/libevent2 \
    	$(JNI_PATH)/libevent2/android \
    	$(JNI_PATH)/libevent2/include \
    	$(JNI_PATH)/openssl/include/openssl


    LOCAL_STATIC_LIBRARIES := libev libevent2 libcrypto libssl


    LOCAL_CFLAGS := -O2 -std=gnu99 -Wall -fPIE -DUSE_IPTABLES -DUSE_CRYPTO_OPENSSL \
    		-DUSE_CRYPTO_OPENSSL -DANDROID -DHAVE_CONFIG_H \
    		-I$(LOCAL_PATH)/openssl/include/openssl \
    		-I$(LOCAL_PATH)/libevent2/include

    LOCAL_LDFLAGS += -fPIE -pie

    include $(BUILD_EXECUTABLE)

下面这部分是Application.mk的内容，非常短:

    APP_ABI      			:= armeabi armeabi-v7a x86
    APP_PLATFORM 			:= android-14
    APP_STL      			:= stlport_static
    APP_SHORT_COMMANDS:=true
    NDK_TOOLCHAIN_VERSION 	:= 4.9

下面我们就可以编译啦。
把android NDK加到系统环境变量里，然后在redosocks/android/jni目录下运行命令ndk-build，就开始编译啦，首次编译有点忙，耐心等待，等编译成功后就可以复制到android程序里作为可执行程序在android平台单独运行了。

最后感谢@semigodking的努力开发这个优秀的软件，同时感谢@semigodking在编译过程中的帮助。