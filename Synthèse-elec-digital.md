# Électronique Digitale & Analyse des Signaux (2T)
## Synthèse de Cours : Formules et Théorie (Chapitres 7 à 11)

---

### Chapitre 7 : Compteurs

En logique séquentielle, l'étude des compteurs asynchrones (compteurs à propagation) met en évidence que l'effet du signal d'horloge n'est ressenti au départ que par la première bascule. L'effet n'atteindra la bascule suivante qu'après un certain délai.

#### 1. Temps de propagation total ($t_{p(total)}$)
Le temps de propagation total d'un compteur asynchrone composé de $n$ bascules en cascade est égal à la somme des retards de propagation individuels de chaque bascule $i$ :
$$t_{p(total)} = \sum_{i=1}^{n} t_{p,i}$$

Si toutes les bascules du compteur sont identiques et possèdent le même retard de propagation ($t_p$), la formule se simplifie :
$$t_{p(total)} = n \times t_p$$

#### 2. Fréquence de synchronisation maximale ($f_{max}$)
Pour garantir un déclenchement et un fonctionnement fiables de l'ensemble du compteur, la période du signal d'horloge doit être strictement supérieure au temps de propagation total. La fréquence maximale d'horloge admissible est donnée par :
$$f_{max} = \frac{1}{t_{p(total)}}$$

---

### Chapitre 8 : Registres à décalage

Ce chapitre couvre l'analyse de la logique séquentielle liée au déplacement de l'information binaire.
* **Typologies de transfert :** * **SISO** (*Serial In / Serial Out*) : Entrée série / Sortie série.
  * **SIPO** (*Serial In / Parallel Out*) : Entrée série / Sortie parallèle.
  * **PISO** (*Parallel In / Serial Out*) : Entrée parallèle / Sortie série.
  * **PIPO** (*Parallel Out / Parallel Out*) : Entrée parallèle / Sortie parallèle.
* **Remarque :** Ce chapitre décrit des structures d'interconnexions de bascules et des chronogrammes de décalage de bits. Il ne comporte pas d'équations mathématiques de calcul numérique explicites dans le cadre de ce syllabus.

---

### Chapitre 9 : Interfaçage (CNA et CAN)

Ce chapitre traite des structures permettant d'effectuer le passage entre le domaine analogique (valeurs continues) et le domaine numérique (valeurs discrètes).

#### 1. Convertisseur Numérique-Analogique (CNA / DAC)
* **Résolution en pourcentage :** La résolution exprime la plus petite variation du signal de sortie relative à la plage de pleine échelle ($V_{PE}$). Pour un convertisseur à $n$ bits, elle se calcule par :
$$\text{Résolution} = \frac{1}{2^n - 1} \times 100\%$$

* **Tension de sortie analogique ($V_{out}$) :** La tension obtenue en sortie est directement proportionnelle à la valeur décimale ($D$) du code binaire appliqué à l'entrée :
$$V_{out} = \text{Résolution} \times D$$
*Où la Résolution est ici exprimée sous sa forme fractionnaire $\frac{V_{PE}}{2^n - 1}$.*

#### 2. Convertisseur Analogique-Numérique (CAN / ADC)
Le passage du domaine analogique au domaine numérique impose deux étapes essentielles : l'échantillonnage et la quantification.
* **Pas de quantification ($q$ ou Résolution du CAN) :** Il représente la plus petite variation de tension analogique d'entrée nécessaire pour provoquer le changement d'un bit de poids faible (LSB) en sortie. Pour une tension de référence donnée ($V_{REF}$) et un convertisseur de $n$ bits :
$$q = \frac{V_{REF}}{2^n}$$

---

### Chapitre 10 : Introduction aux Microcontrôleurs ($\mu$C)

Ce chapitre introduit la mise en œuvre pratique de la logique programmée à travers l'étude de l'architecture d'un microcontrôleur. 

#### 1. Conversion Analogique-Numérique sur la carte Raspberry Pi Pico
La carte **Raspberry Pi Pico** intègre un convertisseur analogique-numérique (ADC) d'une résolution interne de **12 bits**. Cependant, lors de la lecture logicielle (via le langage MicroPython), la valeur numérique renvoyée est automatiquement convertie sur une échelle de **16 bits**, s'étendant ainsi de $0$ à $65535$. La tension de référence maximale ($V_{REF}$) est de $3,3\text{ V}$.

La formule officielle permettant de convertir la valeur numérique lue ($V_{bits}$) en une tension analogique exprimée en volts ($V_{volts}$) est :
$$V_{volts} = \frac{3,3}{65535} \times V_{bits}$$

#### 2. Pont diviseur de tension pour l'adaptation de niveau
Lorsque le capteur utilisé délivre un signal dont la tension maximale excède les $3,3\text{ V}$ admissibles par l'entrée ADC de la carte Pico (par exemple un capteur $5\text{ V}$), un pont diviseur composé de deux résistances $R_1$ et $R_2$ doit être inséré pour abaisser la tension :
$$V_{out\_pont} = V_{in\_capteur} \times \frac{R_2}{R_1 + R_2}$$

---

### Chapitre 11 : Introduction à l'analyse des signaux

Ce chapitre introduit les outils fondamentaux d'analyse spectrale appliqués aux signaux périodiques à énergie infinie (signaux non réels), servant de fondement préparatoire aux outils de traitement de signal.

#### 1. Décomposition en série de Fourier (Forme exponentielle bilatérale)
Tout signal périodique $s(t)$ possédant une période temporelle $T_0$ et une fréquence fondamentale $F_0 = \frac{1}{T_0}$ peut être décomposé sous une forme spectrale complexe bilatérale (somme infinie de fonctions exponentielles imaginaires) :
$$s(t) = \sum_{k=-\infty}^{+\infty} c_k \cdot e^{j 2 \pi k F_0 t}$$

Les **coefficients de Fourier complexes ($c_k$)** associés à chaque harmonique $k$ se calculent en intégrant le signal sur une période complète $T_0$ :
$$c_k = \frac{1}{T_0} \int_{t_0}^{t_0 + T_0} s(t) \cdot e^{-j 2 \pi k F_0 t} \, dt$$

#### 2. Équation spectrale d'un cosinus et d'un sinus pur
En utilisant les formules d'Euler, on peut déterminer les coefficients $c_k$ et formuler les équations spectrales à l'aide de distributions de Dirac ($\delta$) :

* **Cosinus pur :** $s(t) = \cos(2 \pi F_0 t) = \frac{e^{j 2 \pi F_0 t} + e^{-j 2 \pi F_0 t}}{2}$
  * Les seuls coefficients non nuls sont : $c_1 = \frac{1}{2}$ et $c_{-1} = \frac{1}{2}$.
  * L'équation spectrale s'écrit : $S(f) = \frac{1}{2}\delta(f - F_0) + \frac{1}{2}\delta(f + F_0)$

* **Sinus pur :** $s(t) = \sin(2 \pi F_0 t) = \frac{e^{j 2 \pi F_0 t} - e^{-j 2 \pi F_0 t}}{2j}$
  * Les seuls coefficients non nuls sont : $c_1 = \frac{1}{2j} = -\frac{j}{2}$ et $c_{-1} = -\frac{1}{2j} = \frac{j}{2}$.
  * L'équation spectrale s'écrit : $S(f) = -\frac{j}{2}\delta(f - F_0) + \frac{j}{2}\delta(f + F_0)$

#### 3. Spectre bilatéral de la puissance d'un cosinus
La puissance instantanée d'un signal $s(t)$ correspond au carré de son amplitude instantanée ($s^2(t)$). Pour un signal cosinusoidal pur $s(t) = \cos(2 \pi F_0 t)$ :
$$s^2(t) = \cos^2(2 \pi F_0 t) = \frac{1}{2}\cos(2 \pi (2F_0) t) + \frac{1}{2}$$

Sous sa forme de développement exponentielle, l'équation devient :
$$s^2(t) = \frac{1}{2} + \frac{1}{4}e^{j 2 \pi (2F_0) t} + \frac{1}{4}e^{-j 2 \pi (2F_0) t}$$

Les coefficients de puissance extraits pour ce spectre de raies sont :
* Pour la composante continue ($k = 0$) : $c_0 = \frac{1}{2}$
* Pour l'harmonique double négative ($k = -2$) : $c_{-2} = \frac{1}{4}$
* Pour l'harmonique double positive ($k = 2$) : $c_2 = \frac{1}{4}$

#### 4. Transformée de Fourier pour les signaux non périodiques
Lorsque le signal analysé n'est plus périodique, son spectre ne se compose plus de raies discrètes situées aux multiples entiers $kF_0$, mais devient une fonction continue de la fréquence, notée $S(f)$. La généralisation implique la transition de la variable discrète $kF_0$ vers la variable continue $f$.

* **Transformée de Fourier (TF) :** Permet d'extraire l'équation spectrale continue à partir du signal temporel :
$$S(f) = \int_{-\infty}^{+\infty} s(t) \cdot e^{-j 2 \pi f t} \, dt$$

* **Transformée de Fourier Inverse (TFI) :** Permet de reconstituer l'expression temporelle du signal à partir de sa fonction spectrale :
$$s(t) = \int_{-\infty}^{+\infty} S(f) \cdot e^{j 2 \pi f t} \, df$$