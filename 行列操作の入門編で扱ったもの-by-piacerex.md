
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