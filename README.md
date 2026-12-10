# resunet-1d-signal-denoising
PyTorch implementation of a Residual U-Net for 1D signal denoising, applied to Raman Spectra.

Model structure designed after some iterations for balancing model depth (model size), time and resources for training, and performance.
![Alt text](resunet_structure.png)\
It is based on convolutional units of convolution + batch normalization + ReLu activation, used four times in both encoder and decoder section. The autoencoder operates between an external data type of 801x1 vector and 50x1 x512 convolutional channels in the latent space.

Training data with clean truth:\
![Alt text](data_1example.png)

and prediction on a test example:
![Alt text](test_prediction_example.png)

Results of the metrics used:
![Alt text](results.png)


Further information in the [report](resunet-1d-signal-denoising__Report.pdf).
