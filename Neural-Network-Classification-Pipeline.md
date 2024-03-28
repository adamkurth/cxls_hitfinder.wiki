# Classification Categories

Currently, we want the model to be able to tell us three things: are there Bragg peaks discernible from noise, what is the incident photon energy, and what is the camera length of the Dectris x-ray detector. 

# Pipeline Method for Convolutional Neutral Network

To do all three types of categorization, we are going to implement 3 back-to-back CNN's for classification. Images will pass though the peak classification first, and if peaks are detected the image will move onto the next neural network. The next neural network will take the images and classify the photon energy. Each output will then be fed into the final neural network to classify the camera length. 


