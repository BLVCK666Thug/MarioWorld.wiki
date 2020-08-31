Welcome to the MarioWorld wiki!

# Documentation 
## Travail demandé 
Decrire chaque ligne. Si c'est une fonction, expliquer la signature de la fonction: les paramètres, Nom, valeur et type de retour.

## Separation des fichiers 
`fonctions.c`: contient la déclaration des variation et l'implementation des fonctions du jeu. 

`fonctions.h`: contient les entêtes des fonctions.

`main.c`: contient l'appel des fonctions.

`Makefile`: contient les commandes qui seront exécutées par
l'outil Make pour automatiser la compilation du projet .

`mario.bmp`image du premier personnage "mario".

`luigi.bmp`image du deuxième personnage "luigi".

`smbss_intro-cartoon.mp3`music du jeu.

## fonctions.h

`int initialiser();` c'est la définition de la fonction d'initialisation.
Le type de retour est "int" (entier).

`void afficher();` c'est la définition de la fonction
d'affichage.

`int deplacer();` c'est la définition de la fonction de déplacement.
Le type de retour est "int" (entier).

`int collision(SDL_Rect p1, SDL_Rect p2);` c'est la définition de la fonction de collision.
Le type de retour est `int` (entier). 

`void freememory();` c'est la définition de la fonction qui permet de vider la memoire.

## fonctions.c

`SDL_Surface *screen` est la déclaration d'un pointeur d'une surface graphique sous le nom de `screen`, de type `SDL_Surface *`.

`Mix_Music *music` est la declaration d'un pointeur applée `music` de type `Mix_Music *`.

`Mix_Music *musicgameover;` est la déclaration d'un pointeur `musicgameover` de type `Mix_Music *`.

`SDL_Surface *mario` est la déclaration d'un pointeur d'une surface graphique sous le nom de `mario`.
de type `SDL_Surface *`. 

`SDL_Surface *luigi` est la déclaration d'un pointeur d'une surface graphique sous le nom de`luigi`.
de type `SDL_Surface *`.

`SDL_Rect positionmario` est la déclaration d'une surface rectangulère en pixel dans un repere qui definie la position de `mario`.

`x`,`y`(Position de haut et de bas du rectangle)

`w`,`h`(la largeur et la longeur du rectangle)
de type `SDL_Rect`.

`SDL_Rect positionluigi` est la déclaration d'une surface rectangulère en pixel dans un repere qui definie la position de `luigi`.

`x`,`y`(Position d'origine du rectangle par rapport à l'ecran).

`w`,`h`(la largeur et la longeur du rectangle).
de type `SDL_Rect`.

`SDL_Rect positiontext` est la déclaration d'une surface rectangulère en pixel dans un repere qui definie la position du `text`.

`SDL_Rect positiontextgameover;` est la déclaration d'une surface rectangulère en pixel dans un repere qui définie la position du `textgameover`.

`SDL_Event event`est la déclaration d'un type d'evenement ,ici est sous le nom de `event`.
de type `SDL_Event`.

`TTF_Font *police = NULL` est la déclaration d'un pointeur `police` de type `TTF_Font`.

`TTF_Font *policegameover=NULL;` est la déclaration d'un pointeur`policegameover` de type `TTF_Font`.

`SDL_Surface *text` est la déclaration d'un pointeur `text` d'une surface graphique de type `SDL_Surface`.

`SDL_Surface *textgameover`est la déclaration d'un pointeur ``textgameover` d'une surface graphique de type `SDL_Surface`.

`int gameover=0;` est la déclaration d'un booleen`gameover` initialiser à une valeur `0` de type `int`. 

### La fonction `initialiser()`

```c
if(SDL_Init(SDL_INIT_VIDEO|SDL_INIT_AUDIO)!=0)

```
Est la fonction qui initialise la librairie SDL. Elle faut qu'elle soit appeler avant toute autre fonction SDL.
Elle a besion d'un seul paramètre qui est le flag. Dans ce cas là c'est l'initialisation video et audio définie par `SDL_INIT_VIDEO` et 
`SDL_INIT_AUDIO`. 

Elle retourne `0` si tous va bien.

```c
if(TTF_Init()== -1)
    {
        printf("Erreur d'initialisation de TTF_Init : %s\n", TTF_GetError());
        return 1;
    }
``` 
Est la fonction qui vérifie le démarrage de `TTF_Init()`, s'il y a une erreur ou pas, si oui elle nous rendra (-1).


```c
police = TTF_OpenFont("signature.ttf", 65);

```
La fonction `TTF_OpenFont` stocke son résultat dans une variable `police` qui contiendra le type de police qu'on va utiliser our l'écriture.
Elle contient deux paramètres: le nom du ficher police .ttf et la taille de l'ecriture.

```c
policegameover= TTF_OpenFont("gameover.ttf",50);

```
La fonction `TTF_OpenFont` stocke son résultat dans une variable `policegameover` qui contiendra le type de police qu'on va utiliser our l'écriture.
Elle contient deux paramètres: le nom du ficher police .ttf et la taille de l'ecriture.

```c
SDL_Color couleurrouge = {250, 0, 0};

```
Cette structure comporte trois sous-variables qui nous aidera a choisir la couleur de notre écriture: la quantité de rouge, de vert et de bleu.

```c
text = TTF_RenderText_Blended(police,"Mario World",couleurrouge);

```
C'est la fonctions utilisant le charset Latin1 `TTF_RenderText_Blended` qui envoie les paramètres `police` `text a ecrire` et `couleur`  au pointeur `text`.

```c
textgameover = TTF_RenderText_Blended(policegameover,"Game Over",couleurrouge);

```
C'est la fonctions utilisant le charset Latin1 `TTF_RenderText_Blended` qui envoie les paramètres `policegameover` `text a ecrire` et `couleur`  au pointeur `textgameover`.

```c
if(Mix_OpenAudio(44100,MIX_DEFAULT_FORMAT,MIX_DEFAULT_CHANNELS,1024)==-1)

```
Est la fonction qui permet d'initialiser **l'API mixer** , 
(la bibliothèque permettant de jouer du son avec une application graphique).

1.le **1er paramètre** `MIX_DEFAULT_FREQUENCY` est la `fréquence`, c'est la qualité du son que `SDL_Mixer` doit jouer. Il est conseillé d'utiliser la fréquence `44100`, sinon la quatilé ne sera pas belle ou acceptable.

2.le **2ème paramètre** `MIX_DEFAULT_FORMAT` est celui qui demande le format audio.(exp:.wav.aiff.voc.mod .xm .s3m .669 .it .med et autres.mid.ogg.mp3).

3.le **3ème paramètre** `MIX_DEFAULT_CHANNELS` est un define (vaut `2`) qui signifie **stéréo**, `1` signifie **mono**, mais l'utilisation de  `MIX_DEFAULT_CHANNELS` est pour une plus belle musique.

4.le **4ème paramètre** s'appel `chunksize`, qui est le nombre de bits pour les sons. L'utilisation de `1024` est suffisante ou recommandé.

Elle retourne `0` si tous va bien.
Elle retourne `-1` si il y a une erreur .


```c
music = Mix_LoadMUS("smbss_intro-cartoon.mp3");

```
Est la fonction qui permet de charger un `ficher audio`(musique) dans le **poiteur** `music`.
**De paramètre** un `ficher audio` (notre exp: `smbss_intro-cartoon.mp3`).

```c
musicgameover = Mix_LoadMUS("smb_gameover.wav");

```
Est la fonction qui permet de charger un `ficher audio`(musique) dans le **poiteur** `musicgameover`.
**De paramètre** un `ficher audio` (notre exp: `smb_gameover.wav`).

```c
Mix_PlayMusic(music,-1);

```
Est la fonction qui permet de **jouer** de la `musique`.
1.le **1ere paramètre** `music` est le `pointeur créer`.
2.le **2eme paramètre** est un **entier**(exp:`-1`) qui determine le **nombre** de **répitition** de la music.`-1`est la répitition `infenie` de la musique,
`1` est la lecture de la musique une **seul fois**, `2` est la repitition **deux fois** de la musique , **etc** ...

```c
screen = SDL_SetVideoMode( 600, 400, 16, SDL_HWSURFACE|SDL_DOUBLEBUF);

```
Est la fonction qui **configure** le **mode** de video **specifié**. 
**De paramètre** : (`largeur`,`longeur` ,`les bitsperpixel`, `les flags`).

```c
SDL_WM_SetCaption("Gestion des évènements en SDL", NULL);

```
Est la fonction permet de mettre un **nom** de l'icone et un `titre-bar` sur la fenetre d'affichage .
1.le **1ere paramètre** est le `title-bar`.
2.le **2eme paramètre** est le `nom de l'icone`

```c
mario=SDL_LoadBMP("Mario.bmp");

```
Est la fonction qui permet de **charger** une image **sous la forme** `BMP` dans le **pointeur** `mario`. (exp:`Mario.bmp`).

```c
luigi=SDL_LoadBMP("luigi.bmp");

```
Est la fonction qui permet de **charger** une image **sous la forme** `BMP` dans le **pointeur** `luigi`. (exp:`luigi.bmp`)


```c
positionmario.x=0;
```
Correspond au coordonnées initial de mario sur le repère "x".

```c
positionmario.y=0;
```
Correspond au coordonnées initial de mario sur le repère "x".

```c
positionmario.w=mario->w;
```
Correspond à la largeur de mario.

```c
positionmario.h=mario->h;
```
Correspond à la longeur de mario.

```c
positionluigi.x=300;
```
Correspond au coordonnées initial de luigi sur le repère "x".

```c
positionluigi.y=0;
```
Correspond au coordonnées initial de luigi sur le repère "x".

```c
positionluigi.w=luigi->w;
```
Correspond à la largeur de luigi.

```c
positionluigi.h=luigi->h;
```
Correspond à la longeur de luigi.

```c
positiontext.x=150;
```    
Correspong à la position du text à l'axe des **x**
```c
positiontext.y=0;
```
Correspong à la position du text à l'axe des **y**

```c
positiontextgameover.x=150;

```
Correspong à la position du textgameover à l'axe des **x**

```c    
positiontextgameover.y=150;

```
Correspong à la position du textgameover à l'axe des **y**
```c
SDL_EnableKeyRepeat(10, 10);

```
Est la fonction qui peut `activer` ou `desactiver` le taux de `répitition` du clavier.

1.le **1ere paramètre** `delay` qui spécifie la longeur de la durée dont une touche doit etre appuiée avant qu'elle soit répeter.

2.le **2eme paramètre** `interval` qui determine la vitesse de répitition de l'appuit de la touche.
Les deux paramètre sont exprimés en milliseconds .

En configurant le `delay` en `0`, on desactive complétement la répitition.

### La fonction `afficher()`

```c
SDL_FillRect(screen, NULL, SDL_MapRGB(screen->format, 0, 0, 0));

```
Est la fonction qui permet de **remplir** le rectangle avec une **couleur**.

1.le **1ere parametre** definie la `distination` qu'il doit remplir.

2.le **2eme parametre** definie `distination rectangle`.

3.le **3eme parametre** definie le `choix du couleur`.

Si la distination rectangle est `NULL`, toute la surface sera remplis de couleur.

```c
SDL_BlitSurface(text, NULL, screen, &positiontext);

SDL_BlitSurface(mario, NULL, screen, &positionmario);

SDL_BlitSurface(luigi, NULL, screen, &positionluigi);
```
Est la fonction qui permet de **copier** la `source` de la surface dans une `destination surface`. 

-La largeur et la longeur dans la `source rectangle` determine la **taille du rectangle copier**.

-Juste la position est utilisé dans la `destination rectangle` (La largeur et la longeur sont igniorées).

-Si la `source` est `NULL`, la **surface entiere est copiée**. Si la `distination` est `NULL`, alors la **position de la destination (en haut et à gauche du coin) est (0,0).**

-la **copie final** du rectangle est sauvgardée dans la `destination rectangle` après que tous le clipping est performé (source rectange n'est pas modifiée).

1.Le *1ere parametre** est la `source`.

2.Le **2eme parametre** est la `source rectangle`.

3.Le **3eme parametre** est la `destination`.

4.Le **4eme parametre** est la `destination rectangle`.

```c
if(gameover==1)
    {
        SDL_BlitSurface(textgameover, NULL, screen, &positiontextgameover);
    }
```
Est la fonction qui test si le booleen `gameover` est vrai ou pas,si oui, alors elle va passer à `SDL_BlitSurface(textgameover, NULL, screen, &positiontextgameover);`

qui va copier /afficher le `textgameover` à sa position définie `positiongameover`.

```c
SDL_Flip(screen);

```
Est la fonction qui permet de **mettre à jour** l'écran pour qu'elle ressemble à celui que nous avons en mémoire.
**De parametre** `screen` (le pointeur de la surface video qui a besion d'etre afficher ).


### La fonction `deplacer()`

```c
int done=0;

```
Est la **déclaration** d'une variable booléenne sous le nom de `done` et on lui a donné une valeur initiale `0`. 

Si la valeur est **vraie** (`1`), alors la boucle principle du jeu va **s'arreter.**

Son type est `int` (Entier).


```c
while (SDL_PollEvent(&event)

```
C'est la boucle d'attente des evenement.

Dès qu'il y a un evenement(une touche appuiée,click du souris etc ..)

il va etre stocké dans la variable event.

```c
switch(event.type)

```
Est pour tester le type d'evenement.

```c
case SDL_QUIT:
done = 1;

```
Dans le cas de `SDL_QUIT` le booleen `done` devient vrai pour arreter la boucle principal du jeu.

```c
case SDL_KEYDOWN
switch(event.key.keysym.sym)

```
Dans le cas de `SDL_KEYDOWN` (une touche appuiée), on va tester la touche appuiée. 

```c
SDLK_ESCAPE:
done=1;

```
Dans le cas ou `SDLK_ESCAPE` est appuiée, donc la touche `ESCAPE` est appuiée, alors `done` devient vrai. 

pour arreter la boucle principal du jeu. 	

```c
case SDLK_UP: 
if(gameover==1)
{
    break;
}
positionmario.y--;

```
Dans le cas de `SDLK_UP` est appuiée, donc la touch `UP`(la flesh derigée en haut)est appuiée. 

Alors la position de `mario` va glisser en haut.

Dans le cas ou `gameover` est vrai la touche `SDLK_UP` s'arrete de fonctionner.

```c
case SDLK_DOWN:
if(gameover==1)
{
    break;
}
positionmario.y++;

```
Dans le cas de `SDLK_DOWN` est appuiée, donc la touch `DOWN`(la flesh derigée en bas)est appuiée. 

Alors la position de `mario` va glisser en bas.

Dans le cas ou `gameover` est vrai la touche `SDLK_DOWN` s'arrete de fonctionner.

```c
case SDLK_RIGHT:
if(gameover==1)
{
    break;
}
positionmario.x++;

```
Dans le cas de `SDLK_RIGHT` est appuiée, donc la touch `RIGHT`(la flesh derigée a droite)est appuiée. 

Alors la position de `mario` va glisser a droite.

Dans le cas ou `gameover` est vrai la touche `SDLK_RIGHT` s'arrete de fonctionner.

```c
case SDLK_LEFT:
if(gameover==1)
{
    break;
}
positionmario.x--;

```
Dans le cas de `SDLK_LEFT` est appuiée, donc la touch `LEFT`(la flesh derigée a gauche)est appuiée. 

Alors la position de `mario` va glisser a gauche.

Dans le cas ou `gameover` est vrai la touche `SDLK_LEFT` s'arrete de fonctionner.

```c
case SDLK_z:
if(gameover==1)
{
    break;
}
positionluigi.y--;

```
Dans le cas de `SDLK_z` est appuiée, donc la touch `z`(la flesh derigée en haut)est appuiée. 

Alors la position de `luigi` va glisser en haut.

Dans le cas ou `gameover` est vrai la touche `SDLK_z` s'arrete de fonctionner.

```c 
case SDLK_s:
if(gameover==1)
{
    break;
}
positionluigi.y++;

```
Dans le cas de `SDLK_s` est appuiée, donc la touch `s`(la flesh derigée en bas)est appuiée.
 
Alors la position de `luigi` va glisser en bas.

Dans le cas ou `gameover` est vrai la touche `SDLK_s` s'arrete de fonctionner.

```c
case SDLK_d:
if(gameover==1)
{
    break;
}
positionluigi.x++;

```
Dans le cas de `SDLK_d` est appuiée, donc la touch `d`(la flesh derigée a droite)est appuiée. 

Alors la position de `luigi` va glisser à droite.

Dans le cas ou `gameover` est vrai la touche `SDLK_d` s'arrete de fonctionner.
```c
case SDLK_q:
if(gameover==1)
{
    break;
}
positionluigi.x--;

```
Dans le cas de `SDLK_q` est appuiée, donc la touch `q`(la flesh derigée à gauche)est appuiée. 

Alors la position de `luigi` va glisser à gauche.

Dans le cas ou `gameover` est vrai la touche `SDLK_q` s'arrete de fonctionner.
```c
if(collision(positionmario,positionluigi)==0)

```
Est la fonction qui va tester si il ya une collision entre mario et luigi par rapport à leur positon ou non.

de parametre `positionmario` et `positionluigi`.

Elle retourne `0` si il n y a pas collision et `1` si il y a collision .

```c
Mix_HaltMusic();

```
Est la fonction qui permet d'arreter la musique du fond.

```c
Mix_PlayMusic(musicgameover,0);
```
Est la fonction qui permet de charger de la musique .

De paramètre pointeur nom de la musique`musicgameover` et le nombre de répitition (`0` dans notre cas).

### la fonction `collision(,)`
Contient deux parametres des noms des deux surface rectangulere.

Elle retourne un entier `1` ou `0`

pour dire si c'est vrai ou pas .

```
 if(p2.y+p2.h<p1.y || p1.y+p1.h<p2.y||p1.x+p1.w<p2.x || p2.x+p2.w<p1.x)
 .
 .
 else
 .
 .
```
Est pour tester/valider le routour de la fonction précédante .

On a comparaison des coordonnées de p1 et p9 par rapport à l'axe des **x** et **y**,

et voir si la collision est vraie ou pas .

Si oui, alors elle retoune `1`.

Si non, elle retoune `0`.


### la fonction `freememory()`

```c
SDL_FreeSurface(mario);`

```
Est lefonction qui permet de **vider les resources utilisées** qui sont crées par `SDL_Surface`.
 
De paramètre `surface`, le **pointeur** `surface` qui doit etre **supprimer**.

```c
Mix_FreeMusic(music);

```
Est la fonction qui permet de **libérer la memoire utilisée** par la music chargée. 

De paramètre `music`, le pointeur `music` qui doit etre **supprimer.** 

```c
TTF_CloseFont(police);

```
Est la fonction qui permet d'arreter `TTF_OpenFont`.
```c
TTF_Quit();

```
Est la fonction qui permet d'arreter `SDL_ttf`.

```c
SDL_Quit();
```
Est la fonction qui permet de **quitter** la surface du jeu.


## main.c

```c
int done=0;

```
Est la **déclaration** d'une variable booléenne sous le nom de `done`et on lui a donné une valeur initiale `0`. 

Si la valeur est **vraie** (`1`), alors **la boucle principale** du jeu va s'arreter.

Elle est de type `int` (Entier).

```c
while(!done)


```
Est la l'appel à la **boucle principale** du jeu.

Si done **n'est pas vrai**, alors la boucle sera **infinie.**

``` 
done=deplacer();

```
Est **déclarer** de la variable `done`à la fonction `déplacer();`

et **l'appeler** dans la **boucle principale** du jeu `While(!done)`.

```
afficher();

```
Est **l'appel** de la fonction `afficher();` 

dans **la boucle principale** du jeu `While(!done)` .

```c
freememory();

```
Est **l'appel** de la fonction`freememory();` 

avant la sortie du programme.

## Makefile

```makefile 
audio:main.o fonctions.o
	gcc main.o fonctions.o -o audio -lSDL -lSDL_image -lSDL_ttf -lSDL_mixer -g
``` 
Compilation de l'exécutable .

```makefile
main.o:main.c
	gcc -c main.c -g
```
Compilation de main.o

```makefile
fonctions.o:fonctions.c
	gcc -c fonctions.c -g
```
Compilation de fonctions.o 

```makefile
clean:
	rm main.o fonctions.o audio
```
Nettoyage des fichers main.o, fonctions.o et audio .




