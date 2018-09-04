OpenSSL is a software library for applications that secure communications over computer networks against eavesdropping or need to identify the party at the other end. It is widely used in Internet web servers, serving a majority of all web sites. OpenSSL contains an open-source implementation of the SSL and TLS protocols. [Please refer to https://en.wikipedia.org/wiki/OpenSSL]

这里主要介绍一些openssl的基本用法，比如生成公私钥，对文件签名等。

在介绍openssl之前，需要知道一些基本知识：
1. 哈希与加密的区别。简单的说，哈希就像是指纹，无论数据多长，都会有一段固定长度的哈希码与之对应，可以把哈希码当做数据的指纹。
   https://en.wikipedia.org/wiki/Hash_function 
   https://en.wikipedia.org/wiki/Encryption
2. 非对称加密。
   https://en.wikipedia.org/wiki/Public-key_cryptography
3. 多种非对称加密算法，包括RSA，DSA，DH，椭圆曲线加密算法。
4. 非对称加密的用途1是数据加密。
5. 非对称加密的用途2是数字签名。简单的说，如果用户想要对一份电子文档签名，那么数字签名的产生有两个步骤，第一步是对文档进行hash，从而得到文档的哈希值，第二部是对哈希值进行签名，也就是hash-then-sign。https://en.wikipedia.org/wiki/Digital_signature#Method
6. hash的方法也很多，包括MD5,SHA1,SHA256,SHA512等等。
7. 椭圆曲线加密算法。不同参数会得到不同的曲线，一些标准化组织指定了特定的参数，从而得到一些”标准曲线“，例如NIST，SECG里面介绍的标准曲线。这里不赘述了，openssl里面的标准曲线有很多，也涵盖了大部分常用的标准。 https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.186-4.pdf
8. Base64 编码，由于二进制数据不方便传输和阅读，很多时候，二进制数据都被base64编码过，特别是openssl使用时，需要了解下base64编码。
9. 16进制，一个byte有两个16进制位。

RSA相关的文档比较多，这里主要介绍如何使用openssl中椭圆曲线的部分（命令行方式）。如果想在代码中使用加密，可以用相应的lib，比如java中可以用Java SE Security, Bouncy Castle Crypto APIs。

openssl实现了很多种椭圆曲线标准，比如NIST，SECG。可以通过此命令查看有哪些实现： 
`$ openssl ecparam -list_curves`
https://wiki.openssl.org/index.php/Command_Line_Elliptic_Curve_Operations

这里只介绍 P256， P384，P521，ED25519，ED448的使用。需要注意的是，由于标准制定者不统一，很多时候，同一个标准会有多个名字，比如，prime256v1， secp256r1，P256都是同一个标准的不同名字。

1. P256 （也指prime256v1， secp256r1）
  * 生成key `openssl ecparam -genkey -name prime256v1 -out p256.pem`
  * 查看key `openssl ec -in p256.pem  -text -noout`

	`read EC key`

	`Private-Key: (256 bit)`

	`priv:`

	    `00:d1:6f:27:d3:80:ec:c4:dd:e4:a3:ba:76:b6:60:`

	    `f1:1b:1b:3d:f2:a5:42:c1:40:e2:6c:f0:3f:c4:45:`

	    `b2:08:f7`

	`pub: `

	    `04:2f:fb:94:b4:82:ab:7b:de:98:83:0e:ec:d4:f5:`

	    `cd:80:f9:44:c6:8c:d4:d5:c7:21:5c:b2:75:ad:f5:`

	    `05:ac:20:ff:22:03:40:fa:95:7e:2b:68:07:fa:37:`

	    `8e:f4:3e:ef:59:58:6d:a7:59:8d:e3:d9:a9:e4:09:`

	    `be:a9:6d:c9:70`

	`ASN1 OID: prime256v1`

    `NIST CURVE: P-256`

   * 提取公钥 `openssl ec -in p256.pem -pubout -out public.pem`
   * 签名文件 `openssl dgst -sha256 -sign p256.pem -out sign.txt.sha256 text2sign.txt`
   * 查看签名 `openssl asn1parse -inform DER -in sign.txt.sha256`
   * 验证签名 `openssl dgst -sha256 -verify public256.pem -signature sign.txt.sha256 text2sign.txt`
   * 查看文件哈希值 `shasum -a 256 text2sign.txt`

2. P384 Secp384r1
   * 生成key `openssl ecparam -genkey -name secp384r1 -out p384.pem`
   * 查看key `openssl ec -in p384.pem  -text -noout`
   * 提取公钥 `openssl ec -in p384.pem -pubout -out public384.pem`
   * 签名文件 `openssl dgst -sha384 -sign p384.pem -out sign.txt.sha384 text2sign.txt`
   * 查看签名 `openssl asn1parse -inform DER -in sign.txt.sha384`
   * 验证签名 `openssl dgst -sha384 -verify public384.pem -signature sign.txt.sha384 text2sign.txt`
   * 查看文件哈希值 `shasum -a 256 text2sign.txt`

3. P521 secp521r1 (需要注意，P521的钥匙长度不是512，但是用了sha512做哈希)
   * 生成key `openssl ecparam -genkey -name secp521r1 -out p521.pem`
   * 查看key `openssl ec -in p521.pem  -text -noout`
   * 提取公钥 `openssl ec -in p521.pem -pubout -out public521.pem`
   * 签名文件 `openssl dgst -sha512 -sign p521.pem -out sign.txt.sha512 text2sign.txt`
   * 查看签名 `openssl asn1parse -inform DER -in sign.txt.sha512`
   * 验证签名 `openssl dgst -sha512 -verify public521.pem -signature sign.txt.sha512 text2sign.txt`
   * 查看文件哈希值 `shasum -a 512 text2sign.txt`


到这里，如果你阅读过椭圆曲线加密算法，并且想将钥匙文件、签名文件与算法对照，那么你可以读下面的内容；如果不想对照算法，就可以不读下面的内容。

首先，base64编码。如果你直接查看 p256.perm，你看到的内容是经过base64编码过的。而使用命令`openssl ec -in p256.pem  -text -noout`就能看到其二进制内容。

其次，我们注意到，ecdsa（椭圆曲线加密）中，私钥和公钥长度不同，公钥分为两个部分，coordinate x 和 coordinate y。而命令`openssl ec -in p256.pem  -text -noout`中，看到的公钥只有一串数字，我们需要对其进行拆解，数字串前两位04意味着数字串是uncompressed，后面的数字有64个bytes，前面32个bytes是coordinate x，后面32个bytes是coordinate y。


4. Ed25519 (openssl 1.0.2不支持，需要安装openssl 1.1.0)
  * 生成key `openssl genpkey -algorithm X25519 -out ed25519.pem`
  * 查看key `openssl pkey -in ed25519.pem -text -noout`
  * 查看公钥 `openssl pkey -in ed25519.pem -pubout`

5. Ed448 (openssl 1.0.2不支持，需要安装openssl 1.1.0)
  * 生成key `openssl genpkey -algorithm ED448 -out ed448.pem`
  * 查看key `openssl ssl pkey -in ed448.pem -text -noout`
  * 查看公钥 `openssl pkey -in ed448.pem -pubout`

