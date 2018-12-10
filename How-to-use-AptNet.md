First, we upload the "neural_network_generator.py" module. like this

`import neural_network_generator as aptnet`

Then we create the Neural Network with "NeuralNet" class

`my_neuralnet = aptnet.NeuralNet(input_layer_size , [hidden_layer1_size, hidden_layer2_size, ...], output_layer_size)`

`example = aptnet.NeuralNet(2, [2, 4, 2, 5], 1) `

we choose our activation function (for now we just have Sigmoid function)

`example.set_activation_f(activation_functions.SIGMOID)` 

then we 

`example.set_training_samples(samples_input, samples_output)`

and train the network

`example.train()`