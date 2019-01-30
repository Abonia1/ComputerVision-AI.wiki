### Gaussian Blur
**Removing Noise in Image**
By applying a slight blur, we can remove the highest-frequency information (a.k.a noise) from the image, which will give us “smoother” blocks of color that we can analyze.

<br>
 A blur just takes more averages of pixels.This averaging process is a type of kernel convolution

<br>
Steps to generate a blur:
    1.Select a pixel in the photo and determine it’s value<br>
    2.Find the values for the selected pixel’s local neighbors (we can arbitrarily define the size of this “local region”, but it’s typically fairly small)<br>
    3.Take the value of the original pixel and the neighbor pixels and average them together using some weighting system<br>
    4.Replace the value of the original pixel with the outputted averaged value<br>
    5.Do this for all pixels<br>