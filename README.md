# Simulation des Équations de Saint-Venant en 2D

Ce projet propose une simulation numérique des **équations de Saint-Venant** (également appelées équations en eau peu profonde ou *Shallow Water Equations*) en deux dimensions spatiales (2D). La résolution est effectuée à l'aide du schéma numérique de **Lax-Friedrichs**.

## 1. Introduction théorique

Les équations de Saint-Venant modélisent l'écoulement d'un fluide sous une surface libre, lorsque la profondeur est petite par rapport aux dimensions horizontales. Elles décrivent l'évolution de la hauteur d'eau $h(x, y, t)$ et du champ de vitesse $(u, v)$.

### Équations sous forme conservative
Le système d'équations peut s'écrire :
$$ \frac{\partial \mathbf{U}}{\partial t} + \frac{\partial \mathbf{F}(\mathbf{U})}{\partial x} + \frac{\partial \mathbf{G}(\mathbf{U})}{\partial y} = 0 $$

Où :
- $\mathbf{U} = [h, hu, hv]^T$ est le vecteur des variables conservatives.
- $\mathbf{F}(\mathbf{U}) = [hu, hu^2 + \frac{1}{2}gh^2, huv]^T$ est le flux selon l'axe $x$.
- $\mathbf{G}(\mathbf{U}) = [hv, huv, hv^2 + \frac{1}{2}gh^2]^T$ est le flux selon l'axe $y$.
- $g$ est l'accélération de la pesanteur.

## 2. Méthode Numérique : Schéma de Lax-Friedrichs

Pour résoudre numériquement ce système hyperbolique, le schéma de **Lax-Friedrichs** est utilisé. C'est un schéma de premier ordre, explicite et stable sous condition CFL.

### Discrétisation
La mise à jour de la solution au temps $n+1$ s'effectue par :
$$ \mathbf{U}_{i,j}^{n+1} = \mathbf{U}_{avg} - \Delta t \left( \frac{\mathbf{F}_{i+1,j}^n - \mathbf{F}_{i-1,j}^n}{2\Delta x} + \frac{\mathbf{G}_{i,j+1}^n - \mathbf{G}_{i,j-1}^n}{2\Delta y} \right) $$

Où $\mathbf{U}_{avg}$ est la moyenne des quatre voisins directs :
$$ \mathbf{U}_{avg} = \frac{1}{4} (\mathbf{U}_{i+1,j}^n + \mathbf{U}_{i-1,j}^n + \mathbf{U}_{i,j+1}^n + \mathbf{U}_{i,j-1}^n) $$

## 3. Contenu du Notebook

Le fichier `Saint_venant_Simulation.ipynb` est structuré de la manière suivante :

1.  **Initialisation des paramètres** : Définition des dimensions du domaine ($10m \times 10m$), de la grille spatiale ($100 \times 100$), de la gravité ($9.81 m/s^2$) et du coefficient CFL ($0.5$).
2.  **Conditions Initiales** : Simulation d'une surélévation locale de la hauteur d'eau (colonne d'eau) au centre du domaine pour observer la propagation des ondes.
3.  **Boucle de Calcul** : Implémentation du schéma itératif avec calcul dynamique du pas de temps $\Delta t$ respectant la condition de stabilité de Courant-Friedrichs-Lewy (CFL).
4.  **Visualisation** :
    *   **Surfaces 3D** : Évolution de la hauteur d'eau $h$ à différents instants ($t=0s, 0.25s, 0.5s, 1.0s$).
    *   **Champs de vecteurs (Quiver)** : Visualisation du champ de vitesse $(u, v)$ montrant la direction et l'intensité des courants.

## 4. Prérequis

Pour exécuter ce notebook, vous devez avoir installé Python ainsi que les bibliothèques suivantes :
- `numpy`
- `matplotlib`

## 5. Utilisation

1.  Ouvrez le notebook dans un environnement compatible (Jupyter Notebook, VS Code, Google Colab).
2.  Exécutez toutes les cellules pour lancer la simulation.
3.  Les graphiques finaux s'afficheront automatiquement, illustrant la propagation de l'onde de choc et l'établissement des courants.

---
*Ce travail a été réalisé dans le cadre d'une étude sur la mécanique des fluides numérique.*
