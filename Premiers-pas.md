Utiliser le générateur de bruit est très simple. Il suffit d'en créer une instance, de définir un nombre racine pour la génération aléatoire puis de mixer la table de permutation :

    NoiseGenerator nGene(13,1,2);

    nGene.SetNewSeed(1313);
    nGene.MixPermutationTable();

Si vous oubliez de mixer la table de permutation, le générateur ne renverra pas de valeurs aléatoires, les bruits produiront des motifs réguliers.

Vous pouvez désormais utiliser les fonctions de bruit simple ou complexes :

    float result = nGene.Get2DPerlinNoiseValue(x,y,resolution);

Note : Les bruits renvoient (normalement) tous des valeurs comprises entre -1 et 1, il vous faudra probablement rajouter un offset ou multiplier le résultat par une constante en fonction de votre application.