## Encoding
### encode VS force_encoding
http://tmtms.hatenablog.com/entry/20120812/ruby_encoding

* **String#encode**  
文字列を指定したエンコーディングに変換した文字列を生成して返します。

* **String#force_encoding**  
文字列のバイト列はそのままでエンコーディングを変更します。
encode と異なり文字列オブジェクトのエンコーディングを変更する破壊的メソッドです。

#### 文字オブジェクトの文字コードに互換性を確認
**compatible?(obj1, obj2) -> Encoding | nil**
``` 
Encoding.compatible?(Encoding::UTF_8, Encoding::CP932)
# => nil
Encoding.compatible?(Encoding::UTF_8, Encoding::US_ASCII)
# => #<Encoding:UTF-8>
```

#### 文字オブジェクトの文字コードを明示的に指定
**force_encoding(encoding) -> self**
```
s = [164, 164, 164, 237, 164, 207].pack("C*")
p s.encoding                                  #=> ASCII-8BIT
p s.force_encoding("EUC-JP")                  #=> "いろは"
```
#### 文字オブジェクトの文字コードを変更有無の確認
**valid_encoding? -> bool**
```
s = "\xa4".force_encoding("utf-8")
s.valid_encoding # => false
```

#### 文字オブジェクトの解釈する文字コードを指定して文字コード変換する
iso-8859-15と解釈した後にutf-8に文字コード変換する
```
byte="\xA4"
char = byte.encode("utf-8","iso-8859-15")
```

下記は２つとも同じ
```
text = bytes.encode(to, from)
text = bytes.dup.force_encoding(from).encode(to)
```
#### 文字コード名からEncodingオブジェクトを取得
```
encoding = Encoding.find("utf-8")
```
#### Encodingオブジェクト一覧を取得

```
Encoding.list　#=> 配列で返却
Encoding.name_list #=> エンコーディング文字列の配列を返却
```






