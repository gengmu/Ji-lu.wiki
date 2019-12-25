1.firefox缩放设置：about:config    layout.css.devPixelsPerPx



2.zhongwen:
    intl.locale.requested

3.GoldenDict添加构词法规则库: https://sourceforge.net/projects/goldendict/files/better%20morphologies/1.0/

3.android_q :
值得注意的是，用户可以通过以下ADB命令，强制在第三方启动器上使用手势导航。

adb shell cmd overlay enable com.android.internal.systemui.navbar.gestural

4.adb在linux配置环境变量
配置环境变量
在文件/etc/profile末端添加如下两行：

    export ANDROID_HOME=/usr/local/android-sdk-linux
    export PATH=$ANDROID_HOME/tools:$PATH
执行命令文件立马生效

source /etc/profile
