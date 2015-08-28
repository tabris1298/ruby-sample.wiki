## Encoding

#### 文字オブジェクトの文字コードに互換性を確認

**compatible?(obj1, obj2) -> Encoding | nil**
``` 
Encoding.compatible?(Encoding::UTF_8, Encoding::CP932)
# => nil
Encoding.compatible?(Encoding::UTF_8, Encoding::US_ASCII)
# => #<Encoding:UTF-8>
```