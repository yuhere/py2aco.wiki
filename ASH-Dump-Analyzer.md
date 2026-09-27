# 快速启动

## 2.0.x

  1. 下载 [ashda-2.0.4-bin.tar.gz](https://github.com/yuhere/py2aco/releases/download/ashda-2.0.x/ashda-2.0.4-bin.tar.gz)，并解压到适当的地方。
  2. 通过 `bin\auto-updater.cmd` 和 `bin/auto-updater.sh` 升级到最新的版本，如果要使用代理则需要设置环境变量 `HTTP_PROXY=http://xxx.yy.com:80`；

Windows 解压后通过 `bin\ashda.cmd` 启动，MacOS/Linux 解压后(`tar zxvf ashda-2.0.4-bin.tar.gz`)通过 `bin/ashda.sh` 启动。

> 需要注意的是：
>   1. `2.0.x` 需要自行安装 1.8 或以后版本的 JRE（或JDK）；
>   2. 不再支持 Java Web Start 的方式启动，所以也不再需要额外的设置。它通过 `ashda.cmd` 和 `ashda.sh` 启动；

#### 制作快捷方式：

Windows：

资源浏览器中在 `bin\ashda.cmd` 上右键, 选择`发送到 -> 桌面快捷方式`，在桌面上就可以看到了。

MacOS：

  1. Finder 中在 `bin/ashda.sh` 上右键，修改打开方式为 `实用工具 -> 终端`，双击这个文件测试一下，正常的情况下应该可以看到它被启动；注意：如果看不到 `实用工具 -> 终端`，则需要将"推荐的应用程序"改成"全部应用程序"
  2. 再次在 `bin/ashda.sh` 上右键，选择 `制作替身`，将生成的替身文件拖到桌面；

## 1.0.x `no longer update`

  + 如果使用的是 Firefox 或 IE，请直接点击 [这里](https://yuhere.github.io/py2aco/releases/ashda/jws.jnlp) 启动；
  + 如果使用的是 Chrome，点击 [这里](https://yuhere.github.io/py2aco/releases/ashda/jws.jnlp) 会提示下载，下载完成后通过资源管理器打开 jws.jnlp 启动；
  + 在 Mac 电脑上，需要先 [下载](https://yuhere.github.io/py2aco/releases/ashda/jws.jnlp)，然后双击通过 Finder 打开 jws.jnlp；
  + 如果您的 Windows 上没有安装 JRE，可以在 [这里](https://github.com/yuhere/py2aco/releases/download/1.1.30/ashda_with_JRE.7z) 下载绿色版，它包含了JRE，解压即用，它提供了几种选项:
     1. startup_jws.cmd，可以省去 policy 文件的设置（但仍需要在 JAVA 控制面板中 加入安全站点，通过 jre/bin/javacpl.exe 启动面板）；
     2. startup.cmd，offline 运行，不做更新检查，直接启动；
     3. launcher.cmd，检查、下载、运行最新的程序，它可以替代 JWS 方式启动；

# What? Why?

手工分析 ASH dump 大概需要下边步骤：

  1. 上传到分析服务器；
  2. imp 或 impdp 导入；
  3. 执行分析脚本；

上边几部过程中，
  * 第 1 步可能比较耗时，经常传完之后就忘记了；
  * 第 2 步可能遇到的问题；
    + 判断 dump 文件是 imp 或者 impdp；
    + 版本的判断；
    + 判断 dba_hist_active_sess_history 或者 v$active_sess_history，修改表结构/分析脚本；
  * 第 3 步可能会由于数据巨大导致分析脚本执行缓慢，在长时间执行之后，经常为忘记了哪些执行过，哪些没执行过；

因为上边的原因，手工分析效率是比较低的。使用该工具，可以自动化上边的步骤，节省了80%的时间，提高效率。

# 客户端 Java 设置

这个工具使用 Java 语言编写，通过 Java Web Start 方式发布，因此要求电脑上安装 JRE 1.6 或以上版本，并进行如下必要的设置：

  + 控制面板 / 配置 java (命令行启动，Wdindow：%JRE_HOME%\bin\javacpl.exe；Mac 或 Linux：$JRE_HOME/bin/jcontrol)；

    + 添加安全站点 `https://yuhere.github.io`；

      ![image](https://user-images.githubusercontent.com/4280487/70872208-55742880-1fe1-11ea-880e-79e025121577.png)

  + 添加权限 - 找到 policy 文件，添加如下代码（注意：当 JRE 升级时，JRE目录也会发生变化，需要重新设置）；
    ``` shell
    // @@@@@@@@@@@@@@@@@@@@@@@@@@ https://docs.oracle.com/javase/jp/7/technotes/guides/security/PolicyFiles.html
    grant {
        permission java.lang.reflect.ReflectPermission "*";
        permission java.lang.RuntimePermission "*";
        permission java.util.PropertyPermission "*", "read";
        permission java.io.FilePermission "<<ALL FILES>>", "read,write,execute";
        permission java.awt.AWTPermission "*";
    };
    // @@@@@@@@@@@@@@@@@@@@@@@@@@
    ```
    + Windows - $JRE_HOME/lib/security/java.policy（比如：C:\Program Files (x86)\Java\jre1.8.0_231\lib\security\java.policy 或者 C:\Program Files (x86)\Java\jre1.8.0_241\lib\security\javaws.policy）；
    + Mac - 通过 `-verbose` 找到 policy 文件（比如：/Library/Internet Plug-Ins/JavaAppletPlugin.plugin/Contents/Home/lib/security/javaws.policy）；
      ``` shell
      PYdeiMac:Downloads pyw$ javaws -verbose jws.jnlp 
      Java Web Start: Launching: /Library/Internet Plug-Ins/JavaAppletPlugin.plugin/Contents/Home/bin/java
      /Library/Internet Plug-Ins/JavaAppletPlugin.plugin/Contents/Home/bin/java
       -classpath
       /Library/Internet Plug-Ins/JavaAppletPlugin.plugin/Contents/Home/lib/deploy.jar
       -Djava.security.policy=file:/Library/Internet Plug-Ins/JavaAppletPlugin.plugin/Contents/Home/lib/security/javaws.policy  <<<<<<
       -DtrustProxy=true
       -Xverify:remote
       -Djnlpx.home=/Library/Internet Plug-Ins/JavaAppletPlugin.plugin/Contents/Home/bin
       -Djava.security.manager
       -Djnlpx.origFilenameArg=jws.jnlp
       -Djnlpx.remove=false
       -Dsun.awt.warmup=true
       -Xbootclasspath/a:/Library/Internet Plug-Ins/JavaAppletPlugin.plugin/Contents/Home/lib/javaws.jar:/Library/Internet Plug-Ins/JavaAppletPlugin.plugin/Contents/Home/lib/deploy.jar:/Library/Internet Plug-Ins/JavaAppletPlugin.plugin/Contents/Home/lib/plugin.jar
       -Xdock:name=ASH Dump analyzer
       -Dmacosx.jnlpx.dock.name=ASH Dump analyzer
       -Xdock:icon=/Library/Internet Plug-Ins/JavaAppletPlugin.plugin/Contents/Home/lib/deploy/webStartAppIcon.icns
       -Dmacosx.jnlpx.dock.icon=/Library/Internet Plug-Ins/JavaAppletPlugin.plugin/Contents/Home/lib/deploy/webStartAppIcon.icns
       -splash:/Library/Internet Plug-Ins/JavaAppletPlugin.plugin/Contents/Home/lib/deploy/splash.gif
       -Djnlpx.jvm="/Library/Internet Plug-Ins/JavaAppletPlugin.plugin/Contents/Home/bin/java"
       com.sun.javaws.Main
       -verbose
       -notWebJava
       jws.jnlp
      ```

# 分析环境 设置

  * 这个工具会利用 `scp` 将 ASH dump 文件上传至分析数据库所在的主机，并通过 `imp` 或 `impdp` 将数据导入到分析数据库中，因为高版本的库可以导入低版本数据库导出 dump，因此分析数据版本应该尽量的高，目前缺省的分析环境是 部署在 VCAP 上的 `19c` 的数据库（仅限内网使用）；

  * 这个工具会使用 `. oraenv` 设置 ORACLE 相关的环境变量，因此，请确保这个命令可以在主机上正确执行。如果在安装时没有执行 root.sh，则需要配置 `/etc/oratab`；
    ``` conf 
    [username1@host07578 ~]$ cat /etc/oratab
    #
    # This file is used by ORACLE utilities.  It is created by root.sh
    # and updated by either Database Configuration Assistant while creating
    # a database or ASM Configuration Assistant while creating ASM instance.

    # A colon, ':', is used as the field terminator.  A new line terminates
    # the entry.  Lines beginning with a pound sign, '#', are comments.
    #
    # Entries are of the form:
    #   $ORACLE_SID:$ORACLE_HOME:<N|Y>:
    #
    # The first and second fields are the system identifier and home
    # directory of the database respectively.  The third field indicates
    # to the dbstart utility that the database should , "Y", or should not,
    # "N", be brought up at system boot time.
    #
    # Multiple entries with the same $ORACLE_SID are not allowed.
    #
    #
    db193cdb:/refresh/home/app/oracle/product/19.3.0:N
    db199ncdb:/refresh/home/app/oracle/product/19.9.0:N
    ```

  * `配置文件` tab 页上 点击 "使用默认程序编辑配置文件"；
    ``` js
    module.exports = {
        tmp_dir: "C:\\Users\\yupen\\AppData\\Local\\Temp\\",
        usr_dir: "C:\\Users\\yupen",
        workdir: "C:\\Users\\yupen\\Desktop\\SRs",
        version : 1,
        servers: {
            celvpvm17336 : {                           // 分析数据库，主机信息
                host: "host7336.xyz.com",    //
                port: 22,
                user: "oracle",                        // ORACLE dba 用户
                passwd: "Password",
                shell: {
                    FPS1: "-bash-4.1$ ", // 第一次 `wait` 提示符。注意：这里需要根据主机提示符修改。常见的比如: {"[oracle@node01 ~]$ ", "-bash-4.1$ "} 等
                    charset: "utf-8"
                },
                rdbms: {
                    SID: "orcl19300",         // `. oraenv` 设置 ORACLE 相关的环境变量。
                    DMP_WORK_DIR: "DPDATA1"   // ORACLE DIRECTORY 目录名， 保存dump的目录
                }
            },
        }
    };
    ```

# 使用方法?

  * 输入 SR 号作为标记；
  * 输入 Dump 文件名；

# 其它参考

  + [脚本化 Shell 交互命令](https://github.com/yuhere/py2web/wiki/01.-%E8%84%9A%E6%9C%AC%E5%8C%96-%22Shell-%E5%91%BD%E4%BB%A4%E4%BA%A4%E4%BA%92%22)
  + 如果您的 Windows 上没有安装 JRE，可以在 [这里](https://github.com/yuhere/py2aco/releases/download/1.1.30/ashda_with_JRE.7z) 下载，它包含了JRE，解压即用，可以省去 policy 文件的设置




