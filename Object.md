### オブジェクト参照
Rubyプログラムが操作している変数には、オブジェクト自体は格納されていない。
オブジェクトの参照が格納されている。
```
s = "Ruby" # Stringオブジェクトを作成して、オブジェクトの参照先を格納する
t = s # オブジェクト参照先を格納する
p s.object_id # => 70278696931880
p t.object_id # => 70278696931880
t[-1] = "" # tに格納されているオブジェクトを介して、オブジェクトを書き換える
p s # => "Rub" 
p t # => "Rub"
t = "Java" # 新しいStringオブジェクトの参照先を格納する
p t.object_id # => 70278693102820
t[-1] = ""
p s # => "Rub"
p t # => "Jav"
```

### オブジェクトの等価性

|equal?|オブジェクトの参照先を比較する。object_idの比較|
|==|オブジェクトの中身を比較する。|
|eql?||
#### オブジェクトのクラス名を確認
```
o.class
```

#### オブジェクトの親クラス名を確認
```
o.superclass
```
#### オブジェクトがあるサブクラスのインスタンスかを確認
```
x = 1
x.instance_of? Fixnum # => false
x.instance_of? Numeric # => false
x.is_a? Fixnum # => true
x.is_a? Integer # => true
```
#### オブジェクトIDの確認
```
o.object_id
```

#### オブジェクトがメソッドを呼び出せるか確認

```
o.respond_to?(:hello)
```
