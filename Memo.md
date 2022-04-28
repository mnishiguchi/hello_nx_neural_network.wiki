## Install Hex packages

```elixir
Mix.install(
  [
    {:axon, "~> 0.1.0-dev", github: "elixir-nx/axon"},
    {:exla, "~> 0.2.0", sparse: "exla", override: true},
    {:nx, "~> 0.2.0", sparse: "nx", override: true},
    {:scidata, "~> 0.1.5"}
  ]
)
```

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

### Enum.split/2

- Splits the enumerable into two enumerables, leaving count elements in the first one.

```elixir

```

## One-hot encoding

> In digital circuits and machine learning, a one-hot is a group of bits among which the legal combinations of values are only those with a single high (1) bit and all the others low (0).

```
         76543210
0b001 -> 00000010
0b111 -> 10000000
```


## Tutorials

### [How to Create Neural Network in Elixir Using Nx and Axon](https://curiosum.com/blog/how-create-neural-network-elixir-nx-axon) by MATEUSZ TATARSKI

- train a simple [Convolutional Neural Network] to classify [CIFAR-10] images.
  - load data
  - prepare pictures in an appropriate form
  - create a neural network model
  - train our model
  - test our model with previously trained parameters

### [書籍のJupyter + KerasのコードをLiveBook + Axonで書き換えてみた](https://qiita.com/the_haigo/items/09e055336137db78ba77) by the_haigo

### [Elixirのみでディープラーニング初歩編：Livebook＋Nx＋AxonでMNIST手書き文字識別を実現（Python JupyterNotebook／Colaboratoryと同じ使い方）](https://qiita.com/piacerex/items/9cf4f328222103458167) by piacerex

[Convolutional Neural Network]: https://en.wikipedia.org/wiki/Convolutional_neural_network
[CIFAR-10]: https://www.cs.toronto.edu/~kriz/cifar.html
