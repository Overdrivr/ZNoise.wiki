Unlike simple noises, using FBM (fractionnal brownian motion) noise can be a little hard at first. However, complex noises arent't called that way because they are hard to use, but because they are a combination of simple noises.

Remember the prototype of the 1D FBM function :

    Get2DFBMNoiseValue(float x, double H, double lacunarity, double octaves, double resolution);

At that point, you should be familiar with the x coordinate and resolution parameters. If not, consult [this tutorial].

There are three new parameters. As I said earlier, a complex noise is formed by a weighted addition of layers of simple noise. 

### Octaves
"octaves" is the total number of theses layers. Keep in mind that the noise function's speed is directly proportional to the number of octaves. You may have noticed that "octaves" is a decimal number, not an integer. This is hard to vizualise with the layer model, but this is taken into account inside the code. The visual difference between an integer and a decimal number of octaves is really small.

advised interval : (2 to 8) _at least superior to 2_

### Lacunarity

The lacunarity represents the frequency difference between two successive layers. In the code, it's the resolution of the octave n+1 divided by the resolution of the octave n.

advised interval : (2 to 20) _at least superior to 2_

### H (Hurst parameter)

This parameter controls how the layers are added together. A small value will make small frequencies more visible, and a big value will filter small frequencies. Choosing the right value for this parameter can be pretty hard. If you choose a value too big, you will totaly filter small frequencies, and computing the values for theses small frequencies takes time, in that case, wasted time. So choose carefully H with the number of octaves and the lacunarity. 

advised interval : (0 to 2)

[matrix here showing H = f(octaves,lacunarity) to avoid previous effect]

[matrix of terrain profile images at different lacunarity and H]


Note : There is no restriction in the code on theses parameters. You can try whatever values you want, but I recommend to limit yourself to the advised interval for the H parameter, since no good comes out from outside this interval.