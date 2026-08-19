# Coffee Hazel — T-Display-C5 firmware releases

LilyGO **T-Display-C5**（ESP32-C5）用 Coffee Hazel のファームウェア配布先です。
バイナリのみを置いています。ソースコードは別リポジトリです。

## T-Display-S3 とは配布経路が別です

| 機種 | 配布先 | 資産名 |
|---|---|---|
| T-Display-S3 | [soramamelab/coffee-hazel-releases](https://github.com/soramamelab/coffee-hazel-releases) | `coffee_hazel.bin` |
| **T-Display-C5** | **このリポジトリ** | **`coffee_hazel_c5.bin`** |

**このリポジトリの資産を T-Display-S3 に書き込まないでください。**
SoC が異なる（Xtensa と RISC-V）ため起動しなくなります。逆も同様です。

機種ごとにリポジトリを分けているのは、資産名だけで区別する方式だと
同じリリースに両方の bin が並び、取り違えが機器の文鎮化に直結するためです。
リポジトリが別であれば原理的に起こりません。

## OTA について

各機体は自機の配布先の `releases/latest` を参照し、自機用の資産名に一致する
ものだけをダウンロードします。デバイスは認証なしでアクセスするため、
**このリポジトリは public である必要があります。**
