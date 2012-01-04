Using the noise generator is pretty simple. First, you need to create an instance, define a seed number and mix the permutation table :

    NoiseGenerator nGene(13,1,2);

    nGene.SetNewSeed(1313);
    nGene.MixPermutationTable();

If you forget to mix the table at least once, the noise generator will return non random values.

Now you can call any simple or complex noise function :

    float result = nGene.Get2DPerlinNoiseValue(x,y,resolution);

Remember that every noise function returns a value comprised between -1 and 1, so you might need to do a scaling depending on your application.