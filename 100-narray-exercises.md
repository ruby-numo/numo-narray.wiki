This is narray version of [100 numpy exercises](http://www.labri.fr/perso/nrougier/teaching/numpy.100/)

1. Import the narray gem

    ```ruby
    require "numo/narray"
    ```

1. Create a null vector of size 10

    ```ruby
    p Numo::Int32.zeros(10)
    p Numo::Float32.zeros(10)
    ```

1. Create a null vector of size 10 but the fifth value which is 1

    ```ruby
    Z = Numo::Int32.zeros(10)
    Z[4] = 1
    p Z
    ```

1. Create a vector with values ranging from 10 to 49

    ```ruby
    Z = Numo::Int32[10..49]
    p Z
    ```

1. Reverse a vector (first element becomes last)

    ```ruby
    Z = Numo::Int32[0..49]
    p Z.reverse
    ```

1. Create a 3x3 matrix with values ranging from 0 to 8

    ```ruby
    Z = Numo::Int32[0..8].reshape(3,3)
    p Z
    ```

1. Find indices of non-zero elements from [1,2,0,0,4,0]

    ```ruby


    ```

1. Create a 3x3 identity matrix

    ```ruby
    Z = Numo::DFloat.eye(3)
    p Z
    ```