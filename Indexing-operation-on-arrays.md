### ArrayFire::Array#lookup(indices)
Lookup values of an array by indexing with another array.
* `indices` - lookup indices

```ruby
2.6.0 :001 > array = ArrayFire::Array.new([5], [10, 20, 30, 40, 50], :f32)
this->c_array(seq(0,4), span)
[5 1 1 1]
   10.0000
   20.0000
   30.0000
   40.0000
   50.0000

 => #<ArrayFire::Array:0x00007f88908e7338>
2.6.0 :002 > array.lookup([3, 1, 2])
afarray
[3 1 1 1]
   40.0000
   20.0000
   30.0000

 => #<ArrayFire::Array:0x00007f88908ed8f0>
```