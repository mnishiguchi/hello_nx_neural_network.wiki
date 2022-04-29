
- [CIFAR-10]
- 60000 images (50000 for training; 10000 for testing)
- RGB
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

## Install hex packages

- https://curiosum.com/blog/how-create-neural-network-elixir-nx-axon
- https://github.com/elixir-nx/axon#installation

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

## Download CIFAR-10 dataset

See https://hexdocs.pm/scidata/Scidata.CIFAR100.html

```elixir
{
  {images_binary, images_type, images_shape},
  {labels_binary, labels_type, labels_shape}
} = Scidata.CIFAR10.download()
```

## Reshape images to an appropreiate representation for our model

- Create a 1-dimensinal tensor from binary
- Reshape that tensor to the specified shape (50000, 3, 32, 32)
- Rescale pixel values from 0..255 to 0..1

```elixir
reshaped_images = (
  images_binary
  |> Nx.from_binary(images_type)
  |> Nx.reshape(images_shape)
  |> Nx.divide(255.0)
)
```

## One-hot encode the labels

- Create a 1-dimensinal tensor [50000] from binary
- Create a 2-dimensinal tensor [50000][1] by adding a new axis
- One-hot encode the labels
  - E.g., [6] -> [0, 0, 0, 0, 0, 0, 1, 0, 0, 0]

```elixir
one_hot_encoded_labels = (
  labels_binary
  |> Nx.from_binary(labels_type)
  |> Nx.new_axis(-1)
  |> Nx.equal(Nx.tensor(Enum.to_list(0..9)))
)
```

## Batch data

- Convert one big tensor to a list of tensors
- Split the list into first 1000 and the rest

```elixir
batch_and_split_fn = fn tensor ->
  tensor
  |> Nx.to_batched_list(32)
  |> tap(&IO.puts("length: #{length(&1)}"))
  |> Enum.split(1000)
end

{train_images, test_images} = batch_and_split_fn.(reshaped_images) ; nil

{train_labels, test_labels} = batch_and_split_fn.(one_hot_encoded_labels) ; nil
```
