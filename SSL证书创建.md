 要使用ssl验证,就必须先要生成服务端和客户端的证书，常用的验证分单向认证与双向认证。双向认证需要单向认证的基础上，服务端证书增加客户端的证书的信任.生成工具:  
 Keytool是一个Java数据证书的管理工具，这个工具一般在 %JAVA_HOME%\jre\bin\目录下。  
 以下以windows下的生成进行说明,打开cmd: cd %JAVA_HOME%\jre\bin\，然后如下。

**SSL单向认证证书**

  1、生成服务端私钥和证书.
    keytool -genkey -alias sshserver -keysize 2048 -validity 7200 -keyalg RSA -dname "CN=localhost" -keypass server -storepass server -keystore "d:\ssl_server.jks"

  * -genkey: 表示要创建一个新的密钥
  * -dname: 表示密钥的Distinguished Names，表明了密钥的发行者身份
       CN=commonName 注：生成证书时，CN要和服务器的域名相同，如果在本地测试，则使用localhost
  * -keysize 2048: 密钥长度2048位（这个长度的密钥目前可认为无法被暴力破解）
  * -validity 7200: 证书有效期7200 天
  * -keyalg RSA: 使用RSA非对称加密算法
  * -dname "CN=localhost": 设置Common Name为localhost
  * -keypass server: 密钥的访问密码为server 
  * -storepass server: 密钥库的访问密码为server
  * -keystore "d:\ssl_server.jks": 指定生成的密钥库文件为sChata.jks

  2、生成服务端自签名证书.
    keytool -export -alias sshserver -keystore "d:\ssl_server.jks" -storepass server -file "d:\ssl_server.cer"

  3、生成客户端的密钥对和证书仓库，用于将服务端的证书保存到客户端的授信证书仓库中.
    keytool -genkey -alias sshclient -keysize 2048 -validity 7200 -keyalg RSA -dname "CN=localhost" -keypass client -storepass client -keystore "d:\ssl_client.jks"

  4、将服务端证书导入到客户端的证书仓库中.
    keytool -import -trustcacerts -alias  sshserver  -file "d:\ssl_server.cer" -storepass client -keystore "d:\ssl_client.jks"
    是否信任此证书? 键入"是"完成导入

  5、删除证书.
    keytool -delete -alias sshserver -keystore "d:\ssl_client.jks" -storepass  client
   

以上是SSL单向认证证书的生成, SSL双向认证与单向认证不同的是服务端也需要对客户端进行安全认证。这就意味着客户端的自签名证书也需要导入到服务端的数字证书仓库中

**SSL双向认证**

  6、生成客户端的自签名证书.
     keytool -export -alias sshclient -keystore "d:\ssl_client.jks" -storepass client -file "d:\ssl_client.cer"

  7、将客户端证书导入到服务端的证书仓库中.
     keytool -import -trustcacerts -alias sshclient  -file "d:\ssl_client.cer" -storepass server -keystore "d:\ssl_server_both.jks"


  