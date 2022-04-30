- a data structure with four key fields:
  - `:data`
  - `:shape`
  - `:type`
  - `:names`

### data

- stored in a flat container

```elixir
Nx.tensor([[1, 2, 3], [4, 5, 6]]) |> Nx.to_binary()
Nx.tensor([[1.0, 2.0, 3.0], [4.0, 5.0, 6.0]]) |> Nx.to_binary()
```

### shape

```elixir
# rank-0 tensors (scalars)
Nx.tensor(1) |> Nx.rank()

# rank-1 tensors (vectors)
Nx.tensor([1, 2, 3]) |> Nx.rank()

# rank-2 tensors (matrices)
Nx.tensor([[1, 2, 3], [4, 5, 6]]) |> Nx.rank()
```

### name

- to accurately describe an shape
- channels-first or channels-last tensor representations of images
  - `{color_channels, height, width}`
  - `{height, width, color_channels}`

```elixir
Nx.tensor([[1, 2, 3], [4, 5, 6]])
Nx.tensor([[1, 2, 3], [4, 5, 6]]) |> Nx.axes()

Nx.tensor([[1, 2, 3], [4, 5, 6]], names: [:x, :y])
Nx.tensor([[1, 2, 3], [4, 5, 6]], names: [:x, :y]) |> Nx.names()
```

### type

- every value in the tensor must be the same type to support efficient, parallel computation

## Resources

- https://hexdocs.pm/nx/Nx.html
- [Nx for Absolute Beginners](https://dockyard.com/blog/2022/03/15/nx-for-absolute-beginners)