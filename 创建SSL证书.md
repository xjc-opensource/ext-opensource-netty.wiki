一： 什么是证书？为什么要使用证书？
　　对数据进行签名(加密)是我们在网络中最常见的安全操作。签名有双重作用，作用一就是保证数据的完整性，证明数据并非伪造，而且在传输的过程中没有被篡改，作用二就是防止数据的发布者否认其发布了该数据。

　　签名同时使用了非对称性加密算法和消息摘要算法，对一块数据签名时，会先对这块数据进行消息摘要运算生成一个摘要，然后对该摘要使用发布者的私钥进行加密。 比如微信公众平台开发中最常见的调用api接口方法是将参数进行字典序排序，然后将参数名和参数值接成一个字符串，组合的字符串也就相当于我们这里说的摘要，然后将摘要用平台密钥加密。

　　接收者(客户端)接受到数据后，先使用发布者的公钥进行解密得到原数据的摘要，再对接收到的数据计算摘要，如果两个摘要相同，则说明数据没有被篡改。同时，因为发布者的私钥是不公开的，只要接收者通过发布者的公钥能成功对数据进行解密，就说明该数据一定来源于该发布者。

 　　那么怎么确定某公钥一定是属于某发布者的呢？这就需要证书了。证书由权威认证机构颁发，其内容包含证书所有者的标识和它的公钥，并由权威认证机构使用它的私钥进行签名。信息的发布者通过在网络上发布证书来公开它的公钥，该证书由权威认证机构进行签名，认证机构也是通过发布它的证书来公开该机构的公钥，认证机构的证书由更权威的认证机构进行签名，这样就形成了证书链。证书链最顶端的证书称为根证书，根证书就只有自签名了。总之，要对网络上传播的内容进行签名和认证，就一定会用到证书。关于证书遵循的标准，最流行的是 X.509.

二：证书管理
Keytool是一个Java数据证书的管理工具，这个工具一般在 %JAVA_HOME%\jre\bin\目录下 。所有的数字证书是以一条一条(采用别名区别)的形式存入证书库的中，证书库中的每个证书包含该条证书的私钥，公钥和对应的数字证书的信息。证书库中的一条证书可以导出数字证书文件，数字证书文件只包括主体信息和对应的公钥Keytool将密钥（key）和证书（certificates）存在一个称为keystore的文件中
在keystore里，包含两种数据： 
  密钥实体（Key entity）— 密钥（secret key）又或者是私钥和配对公钥（采用非对称加密）
  可信任的证书实体（trusted certificate entries）— 只包含公钥

 1.生成Netty服务端私钥和证书
 keytool -genkey -alias sshserver -keysize 2048 -validity 7200 -keyalg RSA -dname "CN=localhost" -keypass server -storepass server -keystore "d:\ssl_server.jks"
* -genkey: 表示要创建一个新的密钥
* -dname: 表示密钥的Distinguished Names，  表明了密钥的发行者身份
* 　　CN=commonName 注：生成证书时，CN要和服务器的域名相同，如果在本地测试，则使用localhost
* -keysize 2048: 密钥长度2048位（这个长度的密钥目前可认为无法被暴力破解）
* -validity 7200: 证书有效期7200 天
* -keyalg RSA: 使用RSA非对称加密算法
* -dname "CN=localhost": 设置Common Name为localhost
* -keypass server: 密钥的访问密码为server 
* -storepass server: 密钥库的访问密码为server （其实这两个密码也可以设置一样，通常都设置一样，方便记）
* -keystore "d:\ssl_server.jks": 指定生成的密钥库文件为sChata.jks

2.生成Netty服务端自签名证书
  keytool -export -alias sshserver -keystore "d:\ssl_server.jks" -storepass server -file "d:\ssl_server.cer"

3.生成客户端的密钥对和证书仓库，用于将服务端的证书保存到客户端的授信证书仓库中
keytool -genkey -alias sshclient -keysize 2048 -validity 7200 -keyalg RSA -dname "CN=localhost" -keypass client -storepass client -keystore "d:\ssl_client.jks"

4.将服务端证书导入到客户端的证书仓库中.
keytool -import -trustcacerts -alias  sshserver  -file "d:\ssl_server.cer" -storepass client -keystore "d:\ssl_client.jks"

删除证书.
keytool -delete -alias sshserver -keystore "d:\ssl_client.jks" -storepass  client
   

以上是SSL单向认证证书的生成, SSL双向认证与单向认证不同的是服务端也需要对客户端进行安全认证。这就意味着客户端的自签名证书也需要导入到服务端的数字证书仓库中

5. 生成客户端的自签名证书.
keytool -export -alias sshclient -keystore "d:\ssl_client.jks" -storepass client -file "d:\ssl_client.cer"

6.将客户端证书导入到服务端的证书仓库中.
keytool -import -trustcacerts -alias sshclient  -file "d:\ssl_client.cer" -storepass server -keystore "d:\ssl_server_both.jks"



  