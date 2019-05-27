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

### ArrayFire::Array#col(column_index)
Gets a reference of a col in a 2D 
* `column_index` - index of the column to be returned

```ruby
2.6.0 :001 > array = ArrayFire::Array.new([5,5], (0..24).to_a, :f32)
this->c_array(seq(0,4), span)
[5 5 1 1]
    0.0000     5.0000    10.0000    15.0000    20.0000
    1.0000     6.0000    11.0000    16.0000    21.0000
    2.0000     7.0000    12.0000    17.0000    22.0000
    3.0000     8.0000    13.0000    18.0000    23.0000
    4.0000     9.0000    14.0000    19.0000    24.0000

 => #<ArrayFire::Array:0x00007fce569087c0>
2.6.0 :002 > array.col(1)
afarray
[5 1 1 1]
    5.0000
    6.0000
    7.0000
    8.0000
    9.0000

 => #<ArrayFire::Array:0x00007fce56080238>
```

### ArrayFire::Array#cols(first_column, last_column)
Returns a reference to sequence of columns.
* `first_column` - index of the first column in the sequence
* `last_column` - index of the last column in the sequence

```ruby
2.6.0 :001 > array = ArrayFire::Array.new([5,5], (0..24).to_a, :f32)
this->c_array(seq(0,4), span)
[5 5 1 1]
    0.0000     5.0000    10.0000    15.0000    20.0000
    1.0000     6.0000    11.0000    16.0000    21.0000
    2.0000     7.0000    12.0000    17.0000    22.0000
    3.0000     8.0000    13.0000    18.0000    23.0000
    4.0000     9.0000    14.0000    19.0000    24.0000

 => #<ArrayFire::Array:0x00007fce569087c0>
2.6.0 :002 > array.cols(1, 3)
afarray
[5 3 1 1]
    5.0000    10.0000    15.0000
    6.0000    11.0000    16.0000
    7.0000    12.0000    17.0000
    8.0000    13.0000    18.0000
    9.0000    14.0000    19.0000

 => #<ArrayFire::Array:0x00007fce5607beb8>
```

### ArrayFire::Array#row(row_index)
Gets a reference of a row in a 2D 
* `row_index` - index of the row to be returned

```ruby
2.6.0 :001 > array = ArrayFire::Array.new([5,5], (0..24).to_a, :f32)
this->c_array(seq(0,4), span)
[5 5 1 1]
    0.0000     5.0000    10.0000    15.0000    20.0000
    1.0000     6.0000    11.0000    16.0000    21.0000
    2.0000     7.0000    12.0000    17.0000    22.0000
    3.0000     8.0000    13.0000    18.0000    23.0000
    4.0000     9.0000    14.0000    19.0000    24.0000

 => #<ArrayFire::Array:0x00007fe9e81186c0>
2.6.0 :002 > array.row(1)
afarray
[1 5 1 1]
    1.0000     6.0000    11.0000    16.0000    21.0000
 => #<ArrayFire::Array:0x00007fe9eb940200>
```

### ArrayFire::Array#rows(first_row, last_row)
Returns a reference to sequence of rows.

* `first_row` - index of the first row in the sequence
* `last_row` - index of the last row in the sequence

```ruby
2.6.0 :001 > array = ArrayFire::Array.new([5,5], (0..24).to_a, :f32)
this->c_array(seq(0,4), span)
[5 5 1 1]
    0.0000     5.0000    10.0000    15.0000    20.0000
    1.0000     6.0000    11.0000    16.0000    21.0000
    2.0000     7.0000    12.0000    17.0000    22.0000
    3.0000     8.0000    13.0000    18.0000    23.0000
    4.0000     9.0000    14.0000    19.0000    24.0000

 => #<ArrayFire::Array:0x00007fe9e81186c0>
afarray
[3 5 1 1]
    1.0000     6.0000    11.0000    16.0000    21.0000
    2.0000     7.0000    12.0000    17.0000    22.0000
    3.0000     8.0000    13.0000    18.0000    23.0000

 => #<ArrayFire::Array:0x00007fe9eb953e68>
```