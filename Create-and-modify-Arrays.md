# Constructors

### `ArrayFire::Array.new(dimensions, elements, dtype)`
Explicit constructor of an array.
* `dimensions` - array of dimensions (up to 4), ie. `[5, 5]` will create 5x5 matrix
* `elements` - array of elements to be placed into created object
* `dtype` - type of elements

Example:
```ruby
2.6.0 :001 > ArrayFire::Array.new([5,5], (0..24).to_a, :f32)
this->c_array(seq(0,4), span)
[5 5 1 1]
    0.0000     5.0000    10.0000    15.0000    20.0000
    1.0000     6.0000    11.0000    16.0000    21.0000
    2.0000     7.0000    12.0000    17.0000    22.0000
    3.0000     8.0000    13.0000    18.0000    23.0000
    4.0000     9.0000    14.0000    19.0000    24.0000

 => #<ArrayFire::Array:0x00007fac320d58c8>
```

# Functions to create arrays

### `ArrayFire::Array.constant(value, dimensions, dtype)`
Creates an array from a scalar input value.
* `value` - scalar input value, ie. integer `2`
* `dimensions` - array of dimensions (up to 4), ie. `[5, 5]` will create 5x5 matrix
* `dtype` - type of elements

```ruby
2.6.0 :001 > ArrayFire::Array.constant(2, [5,5], :f32)
Showing head
afarray
[5 5 1 1]
    2.0000     2.0000     2.0000     2.0000     2.0000
    2.0000     2.0000     2.0000     2.0000     2.0000
    2.0000     2.0000     2.0000     2.0000     2.0000
    2.0000     2.0000     2.0000     2.0000     2.0000
    2.0000     2.0000     2.0000     2.0000     2.0000

 => #<ArrayFire::Array:0x00007f902f0972e0>
```

### `ArrayFire::Array#diag(num = 0, extract = true)`
Finds diagonal from a matrix.
* `num` - diagonal index
* `extract` - returns an array containing diagonal of the matrix

```ruby
2.6.0 :001 > array = ArrayFire::Array.new([5,5], (0..24).to_a, :f32)
this->c_array(seq(0,4), span)
[5 5 1 1]
    0.0000     5.0000    10.0000    15.0000    20.0000
    1.0000     6.0000    11.0000    16.0000    21.0000
    2.0000     7.0000    12.0000    17.0000    22.0000
    3.0000     8.0000    13.0000    18.0000    23.0000
    4.0000     9.0000    14.0000    19.0000    24.0000

 => #<ArrayFire::Array:0x00007fdb07138b18>
2.6.0 :002 > array.diag
Showing head
afarray
[5 1 1 1]
    0.0000
    6.0000
   12.0000
   18.0000
   24.0000

 => #<ArrayFire::Array:0x00007fdb07141290>
2.6.0 :003 > array.diag(0, false)
Showing head
afarray
[5 5 5 1]
    0.0000     0.0000     0.0000     0.0000     0.0000
    0.0000     1.0000     0.0000     0.0000     0.0000
    0.0000     0.0000     2.0000     0.0000     0.0000
    0.0000     0.0000     0.0000     3.0000     0.0000
    0.0000     0.0000     0.0000     0.0000     4.0000

    5.0000     0.0000     0.0000     0.0000     0.0000
    0.0000     6.0000     0.0000     0.0000     0.0000
    0.0000     0.0000     7.0000     0.0000     0.0000
    0.0000     0.0000     0.0000     8.0000     0.0000
    0.0000     0.0000     0.0000     0.0000     9.0000

   10.0000     0.0000     0.0000     0.0000     0.0000
    0.0000    11.0000     0.0000     0.0000     0.0000
    0.0000     0.0000    12.0000     0.0000     0.0000
    0.0000     0.0000     0.0000    13.0000     0.0000
    0.0000     0.0000     0.0000     0.0000    14.0000

   15.0000     0.0000     0.0000     0.0000     0.0000
    0.0000    16.0000     0.0000     0.0000     0.0000
    0.0000     0.0000    17.0000     0.0000     0.0000
    0.0000     0.0000     0.0000    18.0000     0.0000
    0.0000     0.0000     0.0000     0.0000    19.0000

   20.0000     0.0000     0.0000     0.0000     0.0000
    0.0000    21.0000     0.0000     0.0000     0.0000
    0.0000     0.0000    22.0000     0.0000     0.0000
    0.0000     0.0000     0.0000    23.0000     0.0000
    0.0000     0.0000     0.0000     0.0000    24.0000


 => #<ArrayFire::Array:0x00007fb8109c5930>
```

### `ArrayFire::Array.identity(dimensions, dtype)`
Creates an identity array with diagonal values 1.
* `dimensions` - array of dimensions (up to 4), ie. `[5, 5]` will create 5x5 matrix
* `dtype` - type of elements 

```ruby
2.6.0 :001 > ArrayFire::Array.identity([5,5], :f32)
Showing head
afarray
[5 5 1 1]
    1.0000     0.0000     0.0000     0.0000     0.0000
    0.0000     1.0000     0.0000     0.0000     0.0000
    0.0000     0.0000     1.0000     0.0000     0.0000
    0.0000     0.0000     0.0000     1.0000     0.0000
    0.0000     0.0000     0.0000     0.0000     1.0000

 => #<ArrayFire::Array:0x00007fb81288f2a8>
```

### `ArrayFire::Array.iota(dimensions, tile_dimensions, dtype)`
Creates a sequence `[0, dims.elements() - 1]` and modify to specified dimensions dims and then tile it according to tile_dims.
* `dimensions` - array of dimensions (up to 4), ie. `[5, 5]` will create 5x5 matrix
* `tile_dimensions` - array of tile dimensions, number of repetitions of the unit dimensions
* `dtype` - type of elements 

```ruby
# Generate [0, 5x3 - 1] in dimensions 5, 3
2.6.0 :006 > ArrayFire::Array.iota([5,3], :f32)
Showing head
afarray
[5 3 1 1]
    0.0000     5.0000    10.0000
    1.0000     6.0000    11.0000
    2.0000     7.0000    12.0000
    3.0000     8.0000    13.0000
    4.0000     9.0000    14.0000

 => #<ArrayFire::Array:0x00007fb8138116b8>

# Create an array as above and then tile once along dim0 and twice along dim1
2.6.0 :002 > ArrayFire::Array.iota([5,3], [1, 2], :f32)
Showing head
afarray
[5 6 1 1]
    0.0000     5.0000    10.0000     0.0000     5.0000    10.0000
    1.0000     6.0000    11.0000     1.0000     6.0000    11.0000
    2.0000     7.0000    12.0000     2.0000     7.0000    12.0000
    3.0000     8.0000    13.0000     3.0000     8.0000    13.0000
    4.0000     9.0000    14.0000     4.0000     9.0000    14.0000

 => #<ArrayFire::Array:0x00007fb8109de9a8>
```

### `ArrayFire::Array#lower(is_unit_diag = false)`
Creates a lower triangular matrix from input array.
* `is_unit_diag` - boolean parameter specifying if the diagonal elements should be 1 (default: `false`)

```ruby
2.6.0 :001 > array = ArrayFire::Array.new([5,5], (0..24).to_a, :f32)
this->c_array(seq(0,4), span)
[5 5 1 1]
    0.0000     5.0000    10.0000    15.0000    20.0000
    1.0000     6.0000    11.0000    16.0000    21.0000
    2.0000     7.0000    12.0000    17.0000    22.0000
    3.0000     8.0000    13.0000    18.0000    23.0000
    4.0000     9.0000    14.0000    19.0000    24.0000

 => #<ArrayFire::Array:0x00007fb810a1dce8>
2.6.0 :002 > array.lower
Showing head
afarray
[5 5 1 1]
    0.0000     0.0000     0.0000     0.0000     0.0000
    1.0000     6.0000     0.0000     0.0000     0.0000
    2.0000     7.0000    12.0000     0.0000     0.0000
    3.0000     8.0000    13.0000    18.0000     0.0000
    4.0000     9.0000    14.0000    19.0000    24.0000

 => #<ArrayFire::Array:0x00007fb810a2efc0>
2.6.0 :003 > array.lower(true)
Showing head
afarray
[5 5 1 1]
    1.0000     0.0000     0.0000     0.0000     0.0000
    1.0000     1.0000     0.0000     0.0000     0.0000
    2.0000     7.0000     1.0000     0.0000     0.0000
    3.0000     8.0000    13.0000     1.0000     0.0000
    4.0000     9.0000    14.0000    19.0000     1.0000

 => #<ArrayFire::Array:0x00007fb810a378c8>
```

### `ArrayFire::Array#upper(is_unit_diag = false)`
Creates an upper triangular matrix from input array.
* `is_unit_diag` - boolean parameter specifying if the diagonal elements should be 1 (default: `false`)

```ruby
2.6.0 :001 > array = ArrayFire::Array.new([5,5], (0..24).to_a, :f32)
this->c_array(seq(0,4), span)
[5 5 1 1]
    0.0000     5.0000    10.0000    15.0000    20.0000
    1.0000     6.0000    11.0000    16.0000    21.0000
    2.0000     7.0000    12.0000    17.0000    22.0000
    3.0000     8.0000    13.0000    18.0000    23.0000
    4.0000     9.0000    14.0000    19.0000    24.0000

 => #<ArrayFire::Array:0x00007fb810a1dce8>
2.6.0 :002 > array.upper
Showing head
afarray
[5 5 1 1]
    0.0000     5.0000    10.0000    15.0000    20.0000
    0.0000     6.0000    11.0000    16.0000    21.0000
    0.0000     0.0000    12.0000    17.0000    22.0000
    0.0000     0.0000     0.0000    18.0000    23.0000
    0.0000     0.0000     0.0000     0.0000    24.0000

 => #<ArrayFire::Array:0x00007fb810a34ad8>
2.6.0 :003 > array.upper(true)
Showing head
afarray
[5 5 1 1]
    1.0000     5.0000    10.0000    15.0000    20.0000
    0.0000     1.0000    11.0000    16.0000    21.0000
    0.0000     0.0000     1.0000    17.0000    22.0000
    0.0000     0.0000     0.0000     1.0000    23.0000
    0.0000     0.0000     0.0000     0.0000     1.0000

 => #<ArrayFire::Array:0x00007fb810a3cf58>
```

### `ArrayFire::Array.range(seq_dim, dimensions, dtype)`
Creates an array with [0, n] values along the `seq_dim` which is tiled across other dimensions.
* `seq_dim ` - is dimesion along which [0, dim[seq_dim] - 1] is generated
* `dimensions` - array of dimensions (up to 4), ie. `[5, 5]` will create 5x5 matrix
* `dtype` - type of elements

```ruby
2.6.0 :026 > ArrayFire::Array.range(-1, [5,3], :f32)
Showing head
afarray
[5 3 1 1]
    0.0000     0.0000     0.0000
    1.0000     1.0000     1.0000
    2.0000     2.0000     2.0000
    3.0000     3.0000     3.0000
    4.0000     4.0000     4.0000

 => #<ArrayFire::Array:0x00007fb8109bd988>
```