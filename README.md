# resunet-1d-signal-denoising
PyTorch implementation of a Residual U-Net for 1D signal denoising, applied to Raman Spectra.

# Overview
Noise reduction and low frequency baseline removal applied to 1D signal data.\
Examples of training data with clean truth:\
![Alt text](data_2example.png)


# Model architecture
Designed after some iterations for balancing model depth (model size), time and resources for training, and performance.
![Alt text](resunet_structure.png)\
It is based on convolutional units of convolution + batch normalization + ReLu activation, used four times in both encoder and decoder section. The autoencoder operates between an external data type of 801x1 vector and 50x1 x512 convolutional channels in the latent space.
- 6.46 M trainable parameters,
- MSE loss,
- Adam optimizer,
- scheduled learning rate,
- 100 epochs done in 25' in Google Colab with Tesla T4.

# Results
- +34 dB global SNR
- +29 dB peaks SNR
- 99.4 % RMSE reduction

Prediction on a test example:
![Alt text](test_prediction_example.png)

Results of the metrics used:
![Alt text](results.png)


Further information in the [report](resunet-1d-signal-denoising__Report.pdf).
