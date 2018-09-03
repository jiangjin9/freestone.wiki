OpenSSL is a software library for applications that secure communications over computer networks against eavesdropping or need to identify the party at the other end. It is widely used in Internet web servers, serving a majority of all web sites. OpenSSL contains an open-source implementation of the SSL and TLS protocols. [Please refer to https://en.wikipedia.org/wiki/OpenSSL]

这里主要介绍一些openssl的基本用法，比如生成公私钥，对文件签名等。

在介绍openssl之前，需要知道一些基本知识：
1. 哈希与加密的区别。简单的说，哈希就像是指纹，无论数据多长，都会有一段固定长度的哈希码与之对应，可以把哈希码当做数据的数字特征。
   https://en.wikipedia.org/wiki/Hash_function 
   https://en.wikipedia.org/wiki/Encryption
2. 非对称加密。
   https://en.wikipedia.org/wiki/Public-key_cryptography
3. 多种非对称加密算法，包括RSA，椭圆曲线加密算法。
4. 非对称加密的用途1是数据加密。
5. 非对称加密的用途2是数字签名。简单的说，如果用户想要对一份电子文档签名，那么数字签名的产生有两个步骤，第一步是对文档进行hash，从而得到文档的哈希值，第二部是对哈希值进行签名，也就是hash-then-sign。https://en.wikipedia.org/wiki/Digital_signature#Method
6. hash的方法也很多，包括MD5,SHA1,SHA256,SHA512等等。
7. 椭圆曲线加密算法。不同参数会得到不同的曲线，一些标准化组织指定了特定的参数，从而得到一些”标准曲线“，例如NIST，SECG里面介绍的标准曲线。这里不赘述了，openssl里面的标准曲线有很多，也涵盖了大部分常用的标准。 https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.186-4.pdf

RSA相关的文档太多了，我们这里主要介绍openssl中椭圆曲线加密算法的部分。


