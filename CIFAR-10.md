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

[CIFAR-10]: https://www.cs.toronto.edu/~kriz/cifar.html

### Download CIFAR-10 dataset

See https://hexdocs.pm/scidata/Scidata.CIFAR100.html

```elixir
{
  {images_binary, images_type, images_shape},
  {labels_binary, labels_type, labels_shape}
} = Scidata.CIFAR10.download()
```

### One-hot encode the labels

```elixir
labels_binary
# Create 1-dimensinal tensor [50000] from binary
|> Nx.from_binary(labels_type)
# Create 2-dimensinal tensor [50000][1] by adding a new axis
|> Nx.new_axis(-1)
# One-hot encode the labels
# E.g., [6] -> [0, 0, 0, 0, 0, 0, 1, 0, 0, 0]
|> Nx.equal(Nx.tensor(Enum.to_list(0..9)))
```
