

See https://hexdocs.pm/nx/Nx.html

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
Nx.tensor([6, 9, 9, 4, 1]) |> Nx.new_axis(-1)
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

```elixir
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
