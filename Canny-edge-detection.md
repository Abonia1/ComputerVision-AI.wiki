### Canny edge detection

we have a greyscaled and Gaussian Blurred image, we are going to try to find all the edges in image.<br>
An edge is simply an area in the image where there is a sudden jump in value.

For example, there is a clear edge between the grey road and the dashed white line, since the grey road may have a value of something like 126, the white line has a value close to 255, and there is no gradual transition between these values.

Again, the Canny Edge Detection filter uses very simple math to find edges:<br>
    1.Select a pixel in the photo<br>
    2.Identify the value for the group of pixels to the left and the group of pixels to the right of the selected pixel<br>
    3.Take the difference between these two groups (i.e. subtract the value of one from the other).<br>
    4.Change the value of the selected pixel to the value of the difference computed in Step 3.<br>
    5.Do this for all pixels.<br>
we are only looking at the one pixel to the left and to the right of the selected pixel, and imagine these are the values: (Left pixel, selected pixel, right pixel) = (133, 134, 155). Then, we would compute the difference between the right and left pixel, 155–133 = 22, and set the new value of the selected pixel to 22.<br>
f the selected pixel is an edge, the difference between the left and right pixels will be a greater number (closer to 255) and therefore will show up as white in the outputted image. If the selected pixel isn’t an edge, the difference will be close to 0 and will show up as black.
  The above method would only find edges in the vertical direction, so we must do a second process where we compare the pixels above and below the selected pixel to address edges in the horizontal direction.

These differences are called gradients, and we can compute the total gradient by essentially using the Pythagorean Theorem to add up the individual contributions from the vertical and horizontal gradients. In other words, we can say that the total gradient²= the vertical gradient²+ the horizontal gradient².
So, for example, let’s say the vertical gradient = 22 and the horizontal gradient = 143, then the total gradient = sqrt(22²+143²) = ~145.
The image proceessed after applying canny edge filter look like the below:<br>
![canny edge filtered img](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTDCan1oHMoytPIXCiPwjRUeA0pH9LDKkukrzgpbZx94AMms7r8)

