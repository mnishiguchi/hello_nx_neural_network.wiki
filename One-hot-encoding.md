
> In digital circuits and machine learning, a one-hot is a group of bits among which the legal combinations of values are only those with a single high (1) bit and all the others low (0).

- to convert our categories into something that the machine learning model can understand

```
         76543210
0b001 -> 00000010
0b111 -> 10000000
```

```elixir
Nx.tensor([[0], [1], [2], [3]])
|> Nx.equal(Nx.tensor(Enum.to_list(0..9)))

Nx.tensor([[0], [1], [2], [3]])
|> Nx.equal(Nx.tensor([0, 1, 2, 3, 4, 5, 6, 7, 8, 9]))
# #Nx.Tensor<
#   u8[4][10]
#   [
#     [1, 0, 0, 0, 0, 0, 0, 0, 0, 0],
#     [0, 1, 0, 0, 0, 0, 0, 0, 0, 0],
#     [0, 0, 1, 0, 0, 0, 0, 0, 0, 0],
#     [0, 0, 0, 1, 0, 0, 0, 0, 0, 0]
#   ]
# >
```
