# Macro-Financial Research — Un gros détenteur de bitcoins dans un petit pays

> 🚧 **Projet pas encore terminé** — ce travail de recherche est toujours en cours. Le notebook, les résultats et les conclusions présentés ici sont provisoires et vont encore évoluer.

**PPE Recherche – ECE Paris · 2026**
Alexis Hanna Gerguis, Matthieu Hanna Gerguis, Gwenn Hasle, Pierre Gillardin, Roman Maignan Le Guillou
Tuteur : M. Duc Pham-Hi

## Les fichiers principaux

| Fichier | Contenu |
|---|---|
| 📄 [**Article de D. Pham-Hi (2025)**](Article_Pham-Hi_2025_Extending_Hall-Taylor-Woodford_to_incorporate_Cryptocurrencies.pdf) | *Extending Hall-Taylor-Woodford to incorporate Cryptocurrencies – holding investor behavior*, CRC 2025. L'article de recherche sur lequel repose tout le projet. |
| 📐 [**Le modèle de M. Pham-Hi et notre extension**](Modele_Pham-Hi_et_notre_extension_formalisation_mathematique.pdf) | Formalisation mathématique complète (LaTeX) : IS-LM statique, prix et inflation à la Hall-Taylor, secteur crypto de l'article, puis notre extension jusqu'au seuil de bascule. |
| 💻 [**Notebook (pas encore terminé)**](Notebook%20(pas%20encore%20termin%C3%A9).ipynb) | Notre code : le modèle de l'article, étendu au bitcoin, et nos simulations. |

## Problématique

> À partir de quand, et dans quelles conditions, la crypto fait-elle basculer l'économie d'un pays ?

« Basculer » : après un choc, le PIB ne revient plus à l'équilibre, ou très tard. On ne fixe aucun seuil de récession ou d'inflation : on fait varier les paramètres et on regarde où le comportement change.

Le modèle est un **IS-LM dynamique à la Hall-Taylor**, repris de l'article de D. Pham-Hi, appliqué à un pays fictif, *Braavos* (Y_N = 5144,3 ; r* = 9,56 % ; M₀ = 1200), auquel on ajoute le bitcoin.

## Avancement du notebook

| Partie | Question | Résultat provisoire |
|---|---|---|
| 1-2 | Mise en place du modèle : équilibre, bitcoin, horloge, emploi | modèle de l'article, vérifié |
| 3 | Le cours du bitcoin suffit-il à faire basculer ? | non : écart du PIB de −0,2 % |
| 4 | Un choc unique (dégel, fuite) fait-il basculer ? Qu'est-ce qui le fait durer ? | non dans nos tests ; vitesse des prix ⇒ durée, taille ⇒ profondeur |
| 5 | Et sans choc : crypto qui grandit, achats qui suivent le revenu ? | oui : PIB hors crypto −3,4 % en 10 ans ; plus de retour si γ1 ≳ 0,47 |
| 6 | Et avec plein de petits chocs (Monte-Carlo) ? | distinguable du bruit à partir de ≈ 7 % de la monnaie |

**Piste actuelle :** un choc unique ne fait pas basculer l'économie ; le basculement viendrait d'une crypto qui grandit en continu, ou d'une boucle revenu → achats de crypto assez forte (γ1 ≳ 0,47). Ces résultats restent à confirmer.

## Organisation du dépôt

```
.
├── README.md
├── Article_Pham-Hi_2025_Extending_Hall-Taylor-Woodford_to_incorporate_Cryptocurrencies.pdf
├── Modele_Pham-Hi_et_notre_extension_formalisation_mathematique.pdf
├── Notebook (pas encore terminé).ipynb
├── documents_pham_hi/          # autres documents fournis par M. Pham-Hi
│   └── Slides_Pham-Hi_VEAM_2025.pdf
└── documents_groupe/           # documents de travail du groupe
    ├── Description_Sujet_PPE_Recherche.docx
    ├── Squelette_PPE_Recherche_Crypto-SFC.docx
    ├── Comprendre_nos_deux_axes_finance-fiction_et_crypto_quantitatif.docx
    ├── Comprendre_le_projet_Crypto_IA_ISLM.pdf
    ├── 2026-11-12_Mise_a_niveau_IS-LM_choc_crypto.pdf
    └── Comment_faire_un_projet_de_these_ou_de_recherche_Didier_Courbet.pdf
```

## Lancer le code

```bash
pip install numpy pandas matplotlib jupyter
jupyter notebook "Notebook (pas encore terminé).ipynb"
```

La partie 3 utilise les données bitcoin de [Coin Metrics](https://github.com/coinmetrics/data) : si le fichier local n'est pas présent, le notebook le télécharge directement.

## Source principale

D. Pham-Hi (2025), *Extending Hall-Taylor-Woodford to incorporate Cryptocurrencies – holding investor behavior*, CRC 2025, LyRIDS Research Lab, ECE Paris. La liste complète des 15 sources est à la fin du notebook.
