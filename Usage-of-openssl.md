OpenSSL is a software library for applications that secure communications over computer networks against eavesdropping or need to identify the party at the other end. It is widely used in Internet web servers, serving a majority of all web sites. OpenSSL contains an open-source implementation of the SSL and TLS protocols. [Please refer to https://en.wikipedia.org/wiki/OpenSSL]

这里主要介绍一些openssl的基本用法，比如生成公私钥，对文件签名等。

在介绍openssl之前，需要知道一些基本知识：
1. 哈希与加密的区别。简单的说，哈希就像是指纹，无论数据多长，都会有一段固定长度的哈希码与之对应，可以把哈希码当做数据的数字特征。
   https://en.wikipedia.org/wiki/Hash_function 
   https://en.wikipedia.org/wiki/Encryption
2. 非对称加密。
   https://en.wikipedia.org/wiki/Public-key_cryptography
3. 多种非对称加密算法，包括
4. 非对称加密的用途1是数据加密
5. 非对称加密的用途2是数字签名

