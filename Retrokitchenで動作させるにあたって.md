== タグの割り当て ==
* 0: symbol
 - データが0はnil
 - <0:11> symbol id
* 1: integer
 - <0:31> 符号付き整数
* 2: boolean
 - 0: false, others:true
* 3: cons-pointer
* 4: function
* 5: frame-pointer
* 6: code-pointer
 - <0:19>  アドレス
* 7: cons-header
* 8: function-header
 - <30:31> GC用タグ
* 9: frame-header
 - <0:19>  親のアドレス
 - <20:29> 使用ワード数(自身を含む)
 - <30:31> GC用タグ
* 10-14: 知らん
* 15: don't care

== レジスタの割り当て ==
* 0-15: 適当につかう
* 16-24: reserved
* 25: 使用中のヒープ(0 or 1)
* 26: 大域環境
* 27: 現在の局所環境
* 28: リターンスタックの先頭
* 29: データスタックの先頭
* 30: 0x100000
* 31: zero register

== ヒープの使用領域 ==
* 0x00000- 実行コード
* 0x03000- global env
* 0x04000- スタック (→データスタック : リターンスタック←)
* 0x80000- ヒープ1
* 0xc0000- ヒープ2
