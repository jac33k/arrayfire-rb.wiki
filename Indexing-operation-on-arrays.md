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
Gets a reference of a col in a 2D array.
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
Gets a reference of a row in a 2D array.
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

### ArrayFire::Array#slice(slice_index)
Gets a reference of a matrix in a 3D array.
* `slice_index` - index of the slice to be returned

```ruby
2.6.0 :001 > array = ArrayFire::Array.randu([5, 5, 3], :f32)
afarray
[5 5 3 1]
    0.6010     0.5497     0.1583     0.3636     0.6755
    0.0278     0.2864     0.3712     0.4165     0.6105
    0.9806     0.3410     0.3543     0.5814     0.5232
    0.2126     0.7509     0.6450     0.8962     0.5567
    0.0655     0.4105     0.9675     0.3712     0.7896

    0.8966     0.5143     0.0123     0.7917     0.2522
    0.0536     0.3670     0.3988     0.1654     0.9644
    0.5775     0.3336     0.9787     0.8657     0.4711
    0.2908     0.0363     0.2308     0.3766     0.3637
    0.9941     0.5349     0.6244     0.7331     0.9643

    0.9092     0.6484     0.5970     0.0192     0.9048
    0.8865     0.6353     0.9594     0.7191     0.0198
    0.9676     0.7449     0.2323     0.4035     0.4436
    0.1425     0.4391     0.9623     0.4692     0.6808
    0.5137     0.6982     0.8578     0.3353     0.6636


 => #<ArrayFire::Array:0x00007f96170dd6f8>
```

### ArrayFire::Array#slices(first_slice, last_slice)
Returns a reference to a matrix in a volume.
* `first_slice` - index of the first slice to be returned
* `last_slice` - index of the last slice to be returned

```ruby
2.6.0 :001 > array = ArrayFire::Array.randu([5, 5, 3], :f32)
afarray
[5 5 3 1]
    0.6010     0.5497     0.1583     0.3636     0.6755
    0.0278     0.2864     0.3712     0.4165     0.6105
    0.9806     0.3410     0.3543     0.5814     0.5232
    0.2126     0.7509     0.6450     0.8962     0.5567
    0.0655     0.4105     0.9675     0.3712     0.7896

    0.8966     0.5143     0.0123     0.7917     0.2522
    0.0536     0.3670     0.3988     0.1654     0.9644
    0.5775     0.3336     0.9787     0.8657     0.4711
    0.2908     0.0363     0.2308     0.3766     0.3637
    0.9941     0.5349     0.6244     0.7331     0.9643

    0.9092     0.6484     0.5970     0.0192     0.9048
    0.8865     0.6353     0.9594     0.7191     0.0198
    0.9676     0.7449     0.2323     0.4035     0.4436
    0.1425     0.4391     0.9623     0.4692     0.6808
    0.5137     0.6982     0.8578     0.3353     0.6636


 => #<ArrayFire::Array:0x00007f96170dd6f8>
2.6.0 :002 > array.slices(0, 1)
afarray
[5 5 2 1]
    0.6010     0.5497     0.1583     0.3636     0.6755
    0.0278     0.2864     0.3712     0.4165     0.6105
    0.9806     0.3410     0.3543     0.5814     0.5232
    0.2126     0.7509     0.6450     0.8962     0.5567
    0.0655     0.4105     0.9675     0.3712     0.7896

    0.8966     0.5143     0.0123     0.7917     0.2522
    0.0536     0.3670     0.3988     0.1654     0.9644
    0.5775     0.3336     0.9787     0.8657     0.4711
    0.2908     0.0363     0.2308     0.3766     0.3637
    0.9941     0.5349     0.6244     0.7331     0.9643


 => #<ArrayFire::Array:0x00007f9617891228>
```

### ArrayFire::Array#[](dim0, dim1, dim2, dim3)
Gets a reference to an element or a set of elements.
NOTE: introducing `:span` and `:end` symbols. `:span` symbol indicates a sequence from given index to the end of row/column. The `:end` symbol points to the last element of row/column.

```ruby
2.6.0 :001 > array = ArrayFire::Array.new([5,5], (0..24).to_a, :f32)
this->c_array(seq(0,4), span)
[5 5 1 1]
    0.0000     5.0000    10.0000    15.0000    20.0000
    1.0000     6.0000    11.0000    16.0000    21.0000
    2.0000     7.0000    12.0000    17.0000    22.0000
    3.0000     8.0000    13.0000    18.0000    23.0000
    4.0000     9.0000    14.0000    19.0000    24.0000

 => #<ArrayFire::Array:0x00007faf3e908400>
2.6.0 :002 > array[0]
afarray
[1 1 1 1]
    0.0000
 => #<ArrayFire::Array:0x00007faf3e9106f0>
2.6.0 :003 > array[1, 2]
afarray
[1 1 1 1]
   11.0000
 => #<ArrayFire::Array:0x00007faf3e918a30>
2.6.0 :004 > array[0, :span]
afarray
[1 5 1 1]
    0.0000     5.0000    10.0000    15.0000    20.0000
 => #<ArrayFire::Array:0x00007faf3f1cced8>
2.6.0 :005 > array[0, :end]
afarray
[1 1 1 1]
   20.0000
 => #<ArrayFire::Array:0x00007faf3f1d4610>
2.6.0 :006 > array[:end, :span]
afarray
[1 5 1 1]
    4.0000     9.0000    14.0000    19.0000    24.0000
 => #<ArrayFire::Array:0x00007faf3f1dc0b8>
2.6.0 :007 > array[:end, :end]
afarray
[1 1 1 1]
   24.0000
 => #<ArrayFire::Array:0x00007faf3e933768>
```