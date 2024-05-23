[[keccak]]系可変長出力ハッシュアルゴリズム

FIPS PUB 202

SHAKE128とSHAKE256がある。

ところてん方式で可変長出力が可能になっている。

出力サイズによって中身が変わらないので[[XOF]]として扱うことができる。

* Keccak
  * RawSHAKE
    * SHAKE
  * cSHAKE
    * KMAC
      * KMACXOF
    * TupleHash
      * TupleHashXOF
    * ParallelHash
      * ParallelHashXOF
