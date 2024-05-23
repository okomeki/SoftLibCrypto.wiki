RSA暗号のいろいろ

RFC 8017 [[PKCS]] #1 Version 2.2

[https://scrapbox.io/standard/RSA](https://scrapbox.io/standard/RSA)

* 暗号/復号 Section 5.1 modules 以下のサイズ 原型 (直接利用はおすすめしない)
  * RSAEP 公開鍵 暗号
  * RSADP 秘密鍵 復号
* 署名/検証 Section 5.2 (ハッシュ未使用) 原型 (直接利用はおすすめしない)
  * RSASP1 秘密鍵 署名
  * RSAVP1 公開鍵 検証
* 暗号化スキーム
  * [[RSAES]]-OAEP-ENCRYPT 公開鍵 暗号
  * RSAES-OAEP-DECRYPT 秘密鍵 復号
    * 	EME-OAEP
  * RSAES-PKCS1-v1_5-ENCRYPT 公開鍵 暗号 (旧?)
  * RSAES-PKCS1-v1_5-DECRYPT 秘密鍵 復号
    * EME-PKCS1-v1_5
* [[RSASSA]] 署名・検証すきーむ
  * RSASSA-PKCS1_v1_5 (旧式)
  * RSASSA-PSS