# Comparison with Numpy:

## Slice

* Numpy:

```python
a[ 0, ... , 1:5, 1: , ::-1, numpy.newaxis, : ]
```

* Numo::NArray:

```ruby
a[ 0, false, 1..4, 1..-1, (-1..0).step(-1), :new, true ]
```
