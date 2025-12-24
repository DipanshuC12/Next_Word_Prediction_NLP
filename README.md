## Project Description: Next Word Prediction Using LSTM
#### Project Overview:

This project develops a Deep Learning model capable of predicting the next word in a sentence. Built using TensorFlow and Keras, the model utilizes a Long Short-Term Memory (LSTM) network to analyze the context of input text and generate coherent predictions. The model achieves approximately 98% accuracy on the training data.

1- Data Collection: We utilize a text corpus focused on international relations (IndiaUS.txt). This real-world textual data allows the model to learn context-specific vocabulary related to economics, trade, and diplomacy.

2- Data Preprocessing: (.)Tokenization: The text is converted into numerical integers using a Tokenizer.

(.)N-Gram Generation: We use a "sliding window" approach to generate multiple training sequences from each sentence (e.g., "India and" → "US").

(.)Padding: All input sequences are padded to a uniform length (83 words) to ensure compatibility with the neural network.

3- Model Building:(.) The architecture is built using a Sequential model with three primary layers:

(.)Embedding Layer: Transforms sparse word indices into dense vector representations.

(.)LSTM Layer: A single LSTM layer with 150 units to capture sequential dependencies and context.

(.)Dense Output Layer: Uses a Softmax activation function to output a probability distribution across the entire vocabulary.

4- Model Training: The model is trained for 100 epochs using the Adam optimizer and Categorical Crossentropy loss. By the final epoch, the model converged with a loss of ~0.05 and an accuracy of ~98.7%, indicating effective learning of the corpus patterns.

5- Model Evaluation: The model is evaluated using a set of example sentences to test its ability to predict the next word accurately.

