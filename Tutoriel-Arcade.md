# Comment utiliser ce template ?

Le template tgd-template-slick2d-arcade a pour but de faciliter le développement pour la borne d'arcade et remplace certaines fonctionnalités de Slick2D.

Chaque classe que vous créez qui a besoin d'un fonctionnement graphique doivent contenir les fonctions : <br>
`public void update (GameContainer container, StateBasedGame game, int delta)`<br>
`public void render (GameContainer container, StateBasedGame game, Graphics context)`

Update doit servir au fonctionnement logique de l'élément (lecture des entrées clavier, mise à jour des positions, vitesses, etc). Render doit servir à afficher l'élément sans modifier ses données non graphiques. Il est important de faire la distinction entre les données et l'affichage. Par exemple, il ne faut éviter de déterminer la position du joueur avec un entier représentant sa position en pixels. Utilisez plutôt un float qui sera converti en entier en pixels à l'affichage.

# AppLoader

AppLoader permet de charger les ressources.<br><br>
`AppFont loadFont(String filename, int type, int size)`<br>
`AppPicture loadPicture(String filename)`<br>
`AppAudio loadAudio(String filename)`
<br><br>
Exemples :<br>
`Image img = AppLoader.loadPicture("/images/nomDuJeu/monImage.png");`<br>
`Font scoreFont = AppLoader.loadFont("/fonts/vt323.ttf", AppFont.BOLD, 48);`

# AppInput

AppInput permet de gérer les entrées de la bornée d'arcade, c'est-à-dire de lire les données de la manette et du clavier. **N'utilisez pas les fonctions d'Input de Slick.** AppInput a pour particularité de simuler les axes des stick analogique avec le clavier.
<br><br>
`void poll(int width, int height)`<br>
Doit être appelé uniquement depuis World.poll() pour mettre à jour les valeurs des entrées.

## Boutons

Le mapping actuel est le suivant :
* BUTTON_A = [Espace] ou (A)
* BUTTON_B = [B] ou (B)
* BUTTON_X = [C] ou (X)
* BUTTON_Y = [V] ou (Y)
* DPAD_DOWN = [G]
* DPAD_RIGHT = [H]
* DPAD_LEFT = [F]
* DPAD_UP = [T]
* BUTTON_START = [Entrée]
* BUTTON_SELECT = [Retour]
<br><br>
Fonctions utiles :
<br><br>
`boolean isButtonPressed(int buttons)`<br>
Vérifie si un des boutons demandés est maintenu.<br>
Exemples :<br>
`input.isButtonPressed(AppInput.DPAD_RIGHT)`<br>
`input.isButtonPressed(AppInput.BUTTON_A | AppInput.BUTTON_START)`
<br><br>
`boolean isButtonDown(int buttons)`<br>
Vérifie si un des boutons demandés vient d'être pressé lors de cette frame.
<br><br>
`boolean isButtonUp(int buttons)`<br>
Vérifie si un des boutons demandés vient d'être relâché lors de cette frame.

## Axes
Les axes analogiques sont simulées sur le clavier avec ZQSD pour le stick gauche et les flèches directionnelles pour le stick droit.

Les paramètres de ces fonctions doivent être une de ces variables statiques :
* AXIS_XL = Stick gauche X
* AXIS_YL = Stick gauche Y
* AXIS_XR = Stick droit X
* AXIS_YR = Stick droit Y
<br><br>
Fonctions utiles :
<br><br>
`float getAxisValue(int axis)`<br>
Permet de lire la valeur d'un axe dans l'intervalle [-1;1].<br>
Exemple :<br>
`input.getAxisValue(AppInput.AXIS_XR)` permet de lire la valeur de l'axe Y du stick gauche.<br>
On peut directement associer cette valeur à la vitesse d'un personnage.
<br><br>
`boolean isAxisPos(int axis)`<br>
Vérifie si un axe est vraiment positif (>0.7)
<br><br>
`boolean isAxisNeg(int axis)`<br>
Vérifie si un axe est vraiment négatif (<-0.7)