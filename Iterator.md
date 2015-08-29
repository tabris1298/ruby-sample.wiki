### Enumerable

#### each
```
[1,2,3].each{|x| print x } #=> "123"
```
#### collect (=map)
```
[1,2,3].collect{|x| x*x } #=> [1,4,9]
```
#### select
```
(1..10).select{|x| x%2 == 0 } #=> [2,4,6,8,10]
```
#### reject
```
(1..10).reject{|x| x%2 == 0 } #=> [1,3,5,7,9]
```
#### inject

### カスタムイテレータ
```
def sequence(n, m, c)
  i = 0
  while(i < n)
    yield m*i + c if block_given?
    i += 1
  end
end

sequence(3, 5, 1){|y| puts y} # => 1 6 11
```
### Enumerator
/
#### with_index
```
p ["a","b","c"].map.with_index {|v, i| v + i.to_s } #=> ["a0", "b1", "c2"]
p [2,1,0].find.with_index {|v, i| v == i }  #=> 1
```

#### 外部イテレータ
```
enumerator = [1,2,3].each
p enumerator.next # => 1
p enumerator.next # => 2
p enumerator.next # => 3
```

