Contrairement aux bruits simples (Perlin, Simplex), le bruit complexe FBM (fractionnal brownian motion) peut paraître un peu difficile à utiliser au début. Néanmoins, les bruits complexes ne sont pas plus compliqués à utiliser, si ils portent ce nom c'est parce qu'ils sont une combinaison de bruits simples.

Un petit rappel du prototype de la méthode FBM 1D :

    Get1DFBMNoiseValue(float x, double H, double lacunarity, double octaves, double resolution);

Note : A ce point, vous devriez savoir qu'est ce que "x" et comment "resolution" influence l'aspect des bruits simples (et par extension celui des bruits complexes). Si ce n'est pas le cas, jetez un oeil ici : [this tutorial].

Comme vous pouvez le constater, il y a trois nouveaux paramètres : H, lacunarity et octaves. Pour comprendre leur utilité, gardez en tête qu'un bruit complexe est formé par le mélange pondérée de couches de bruit simple (généralement de différentes résolution). 

### Octaves
"octaves" est le nombre de couches, c'est à dire le nombre de valeurs de bruits simples mélangés. Plus ce nombre est grand, plus la fonction sera lente à l'exécution. Vous avez probablement remarqué que "octaves" est un nombre décimal, pas un entier. Ceci est difficile à visualiser pour un humain avec le modèle de couches, mais c'est pris en compte dans le compte. Bon il faut l'avouer, la différence visuelle apportée par les chiffres après la virgule est assez faible, ne vous prenez pas la tête là-dessus.

intervalle conseillé : (2 à 8) _au moins supérieur à 1_

### Lacunarity

La lacunarité représente l'intervalle de frequence entre deux couches successives. Dans le code, c'est tout simplement la resolution de l'octave n+1 divisée par la résolution de l'octave n.

intervalle conseillé : (2 à 20) _au moins supérieur à 1_

### H (paramètre de Hurst)

Ce paramètre contrôle comment les couches sont ajoutées ensemble. Une faible valeur fera ressortir les hautes fréquences (= faible résolution), produisant un bruit similaire à un signal électronique très bruité, et une plus grande valeur va filtrer ces hautes fréquences. Choisir la valeur optimale pour ce paramètre peut être assez difficile. Dans le cas où vous choisissez une valeur trop grande, vous allez complètement filtrer les hautes fréquences, et au final vous avez utilisé du temps de calcul pour générer dans un premier temps pour rien. Essayez donc de choisir intelligemment la valeur de H en fonction du nombre d'octaves et de la lacunarité. 

intervalle conseillé : (0 to 2)

[matrix here showing H = f(octaves,lacunarity) to avoid previous effect]

[matrix of terrain profile images at different lacunarity and H]


Note : Il n'y a aucune restriction dans le code sur ces paramètres. Vous pouvez essayer les valeurs que vous voulez, je vous recommande juste très fortement de vous limiter à l'intervalle conseillé pour le paramètre de Hurst H, car d'expérience aucun bon résultat n'est produit en dehors.