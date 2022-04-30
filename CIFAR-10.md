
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
    {:scidata, "~> 0.1.5"},
    {:stb_image, "~> 0.1.2"}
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

- Create a one-dimensinal tensor from binary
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

- Create a one-dimensinal tensor [50000] from binary
- Create a two-dimensinal tensor [50000][1] by adding a new axis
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

## [convolutional neural network](https://en.wikipedia.org/wiki/Convolutional_neural_network) (CNN)

- a class of artificial neural network (ANN), most commonly applied to analyze visual imagery
- regularized versions of multilayer perceptrons
- each neuron in one layer is connected to all neurons in the next layer
- needs to prevent overfitting

## Define model for image processing neural networks

**input**

- three colors
- image width
- image height

**convolutional layers**

- pooling layers

**dense layers**

- perform classification
- take a one-dimensional vector as input
- `Axon.flatten/2` is useful
- the last dense layer has ten outputs because Cifar-10 has 10 output classes

```elixir
require Axon

# TODO: what is first nil in the input?
# TODO: what is relu?
# TODO: what is softmax?
# TODO: what is the kernel size?
# TODO: what is the pooling for?
model = (
  Axon.input({nil, 3, 32, 32})
  |> Axon.conv(32, kernel_size: {3, 3}, activation: :relu)
  |> Axon.max_pool(kernel_size: {2, 2})
  |> Axon.conv(64, kernel_size: {3, 3}, activation: :relu)
  |> Axon.max_pool(kernel_size: {2, 2})
  |> Axon.flatten()
  |> Axon.dense(64, activation: :relu)
  |> Axon.dense(10, activation: :softmax)
)
```

## Training neural network

**epochs**

- the lower value, the less accuracy

```elixir
params = (
  model
  |> Axon.Loop.trainer(:categorical_cross_entropy, :adam)
  |> Axon.Loop.metric(:accuracy, "Accuracy")
  |> Axon.Loop.run(Stream.zip(train_images, train_labels), epochs: 5, compiler: EXLA)
)
```

## TODO: Testing neural network

I get this error. I'll come back later after studying more.

```
** (ArgumentError) invalid input shape given to model, expected input with shape {nil, 3, 32, 32}, but got input with shape {1, 3, 163, 309}
```

```elixir
{:ok, sample_binary, sample_shape, :u8, _} = StbImage.from_file("tmp/toyota-carolla-1990.jpg")

sample_tensor = (
  sample_binary
  |> Nx.from_binary({:u, 8})
  |> Nx.divide(255.0)
  |> Nx.reshape(sample_shape, names: [:x, :y, :z])
  |> Nx.transpose(axes: [:z, :x, :y])
  |> Nx.new_axis(0)
)

object_names = ~w[airplane automobile bird cat deer dog frog horse ship truck]

list = (
  Axon.predict(model, params, sample_tensor, compiler: EXLA)
  |> Nx.to_flat_list()
)

Enum.zip([list, object_names])
```

## References

- [How to Create Neural Network in Elixir Using Nx and Axon](https://curiosum.com/blog/how-create-neural-network-elixir-nx-axon) by MATEUSZ TATARSKI
