## [How to Create Neural Network in Elixir Using Nx and Axon](https://curiosum.com/blog/how-create-neural-network-elixir-nx-axon) by MATEUSZ TATARSKI

- train a simple [Convolutional Neural Network] to classify [CIFAR-10] images.
  - load data
  - prepare pictures in an appropriate form
  - create a neural network model
  - train our model
  - test our model with previously trained parameters

[Convolutional Neural Network]: https://en.wikipedia.org/wiki/Convolutional_neural_network
[CIFAR-10]: https://www.cs.toronto.edu/~kriz/cifar.html

## Axon

- allows the creation of neural networks in Elixir
- https://github.com/elixir-nx/axon

## [CIFAR-10]

- 60000 color images
- 32x32
- 10 classes x 6000 images
  - airplane
  - car
  - bird
  - cat
  - deer
  - dog
  - frog
  - horse
  - ship
  - truck
- Hex package: https://hexdocs.pm/scidata/Scidata.CIFAR10.html

## Nx functions

```elixir
{train_labels, test_labels} =
  d.labels_binary
  |> Nx.from_binary(d.labels_type)            # Create a one-dimensional tensor from a binary
  |> Nx.new_axis(-1)                          # Adds a new axis of size 1
  |> Nx.equal(Nx.tensor(Enum.to_list(0..9)))  # Create a one-dimentional tensor of 0..9
  |> Nx.to_batched_list(32)                   # Converts the tensor to a list of tensors
  |> Enum.split(1000)
```

### Nx.from_binary/2

- Create a one-dimensional tensor with the given type

```elixir
Nx.from_binary(<<6, 9, 9, 4, 1>>, {:u, 8})
# #Nx.Tensor<
#   u8[5]
#   [6, 9, 9, 4, 1]
# >
```

### Nx.new_axis/2

- Adds a new axis of size 1

```elixir
# What is second arg (-1) for???
Nx.from_binary(<<6, 9, 9, 4, 1>>, {:u, 8}) |> Nx.new_axis(-1)
# #Nx.Tensor<
#   u8[5][1]
#   [
#     [6],
#     [9],
#     [9],
#     [4],
#     [1]
#   ]
# >
```

### Nx.tensor/2

- Create a tensor

```elixir
Nx.tensor(Enum.to_list(0..9))
# #Nx.Tensor<
#   s64[10]
#   [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
# >

Nx.tensor([Enum.to_list(0..9), Enum.to_list(0..9)])
# #Nx.Tensor<
#   s64[2][10]
#   [
#     [0, 1, 2, 3, 4, 5, 6, 7, 8, 9],
#     [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
#   ]
# >
```

### Nx.equal/2

- Element-wise equality comparison of two tensors.

```elixir
Nx.equal(2, Nx.tensor([1, 2, 3]))
# #Nx.Tensor<
#   u8[3]
#   [0, 1, 0]
# >

Nx.equal(Nx.tensor([1, 2, 3]), Nx.tensor([1, 2, 3]))
# #Nx.Tensor<
#   u8[3]
#   [1, 1, 1]
# >

Nx.equal(Nx.tensor([1, -1, 3]), Nx.tensor([1, 2, 3]))
# #Nx.Tensor<
#   u8[3]
#   [1, 0, 1]
# >
```

### Nx.to_batched_list/2

- Converts the tensor to a list of tensors

```elxiir
Nx.tensor(Enum.map(0..9, fn _ -> [1, 2, 3] end))
|> Nx.to_batched_list(2) 
# [
#   #Nx.Tensor<
#     s64[2][3]
#     [
#       [1, 2, 3],
#       [1, 2, 3]
#     ]
#   >,
#   #Nx.Tensor<
#     s64[2][3]
#     [
#       [1, 2, 3],
#       [1, 2, 3]
#     ]
#   >,
#   #Nx.Tensor<
#     s64[2][3]
#     [
#       [1, 2, 3],
#       [1, 2, 3]
#     ]
#   >,
#   #Nx.Tensor<
#     s64[2][3]
#     [
#       [1, 2, 3],
#       [1, 2, 3]
#     ]
#   >,
#   #Nx.Tensor<
#     s64[2][3]
#     [
#       [1, 2, 3],
#       [1, 2, 3]
#     ]
#   >
# ]
```