

## 行列操作の入門編で扱ったもの by piacerex

> Nxリファレンス（下記）のうち、AI・MLの鬼門であるreshape含む、行列操作の入門編で扱ったもの - piacerex

See https://hexdocs.pm/nx/Nx.html

```elixir
Mix.install([{:nx, "~> 0.1.0"}])

Nx.tensor([1, 2, 3, 4])
|> Nx.reshape({1, 4})

Nx.tensor([1, 2, 3, 4])
|> Nx.reshape({2, 2})

# エラー：行と列が合わないとNG
Nx.tensor([1, 2, 3, 4, 5])
|> Nx.reshape({2, 2})

# エラー：数値（整数、小数）以外はNG
Nx.tensor(["piacere", 2, "taro", 4])
|> Nx.reshape({2, 2})

# 行と列に名前を付けることができる
Nx.tensor([1, 2, 3, 4], names: [:x])
|> Nx.reshape({2, 2}, names: [:x, :y])

# 名前を取得できる
Nx.tensor([[1, 2], [3, 4]], names: [:x, :y])
|> Nx.names

Nx.tensor([1, 2, 3, 4])
|> Nx.slice([1], [2])

# ストライドの指定（CNNやRedNetで良く使う）
Nx.tensor([1, 2, 3, 4, 5, 6])
|> Nx.slice([1], [6], strides: 2)

# 除算（正規化でよく利用）
Nx.tensor([[1, 2], [3, 4]])
|> Nx.divide(255)

Nx.from_binary(<<12, 34, 56, 78>>, {:s, 8})

Nx.tensor([[1, 2, 3, 4], [3, 4, 2, 1], [2, 3, 4, 1], [3, 2, 1, 4]])
|> Nx.to_heatmap
```

## Nx functions memo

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
