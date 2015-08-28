## Encoding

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
