# Macro-Financial Research — Un gros détenteur de bitcoins dans un petit pays

**PPE Recherche – ECE Paris · Novembre 2026**
Alexis Hanna Gerguis, Matthieu Hanna Gerguis, Gwenn Hasle, Pierre Gillardin, Roman Maignan Le Guillou
Tuteur : M. Duc Pham-Hi

## Problématique

> À partir de quand, et dans quelles conditions, la crypto fait-elle basculer l'économie d'un pays ?

« Basculer » : après un choc, le PIB ne revient plus à l'équilibre, ou très tard. On ne fixe aucun seuil de récession ou d'inflation : on fait varier les paramètres et on regarde où le comportement change.

Le modèle est un **IS-LM dynamique à la Hall-Taylor**, repris de l'article de D. Pham-Hi (CRC 2025), appliqué à un pays fictif, *Braavos* (Y_N = 5144,3 ; r* = 9,56 % ; M₀ = 1200), auquel on ajoute le bitcoin.

## Organisation du dépôt

```
.
├── README.md
├── notebook/
│   ├── Notebook_version_courte.ipynb          # le code (notebook Jupyter)
│   └── Notebook_version_courte_apercu.html    # aperçu avec tous les graphiques et résultats
├── documents_pham_hi/                         # documents fournis par M. Pham-Hi
│   ├── CRC2025_final3_DucPhamHi.pdf           # article de base [1]
│   └── veam2025_final_16nine_3.pdf            # slides VEAM 2025 [5]
└── documents_groupe/                          # documents de travail du groupe
    ├── Description_Sujet_PPE_Recherche.docx
    ├── Squelette_PPE_Recherche_Crypto-SFC.docx
    ├── Comprendre_nos_deux_axes_finance-fiction_et_crypto_quantitatif.docx
    ├── Comprendre_le_projet_Crypto_IA_ISLM.pdf
    ├── 2026-11-12_Mise_a_niveau_IS-LM_choc_crypto.pdf
    ├── 2026-11-12_Modele_Pham-Hi_et_notre_extension.pdf
    └── Comment_faire_un_projet_de_these_ou_de_recherche_Didier_Courbet.pdf
```

## Contenu du notebook

| Partie | Question | Réponse (résumé) |
|---|---|---|
| 1-2 | Mise en place du modèle : équilibre, bitcoin, horloge, emploi | modèle de l'article, vérifié |
| 3 | Le cours du bitcoin suffit-il à faire basculer ? | non : écart du PIB de −0,2 % |
| 4 | Un choc unique (dégel, fuite) fait-il basculer ? Qu'est-ce qui le fait durer ? | non dans nos tests ; vitesse des prix ⇒ durée, taille ⇒ profondeur |
| 5 | Et sans choc : crypto qui grandit, achats qui suivent le revenu ? | oui : PIB hors crypto −3,4 % en 10 ans ; plus de retour si γ1 ≳ 0,47 |
| 6 | Et avec plein de petits chocs (Monte-Carlo) ? | distinguable du bruit à partir de ≈ 7 % de la monnaie |

**Conclusion :** un choc unique ne fait pas basculer l'économie ; le basculement vient d'une crypto qui grandit en continu, ou d'une boucle revenu → achats de crypto assez forte (γ1 ≳ 0,47).

## Lancer le code

```bash
pip install numpy pandas matplotlib jupyter
jupyter notebook notebook/Notebook_version_courte.ipynb
```

La partie 3 utilise les données bitcoin de [Coin Metrics](https://github.com/coinmetrics/data) : si le fichier local n'est pas présent, le notebook le télécharge directement.

Pour voir les résultats sans rien installer, ouvrir `notebook/Notebook_version_courte_apercu.html` dans un navigateur.

## Source principale

D. Pham-Hi (2025), *Extending Hall-Taylor-Woodford to incorporate Cryptocurrencies – holding investor behavior*, article CRC 2025 (`documents_pham_hi/CRC2025_final3_DucPhamHi.pdf`). La liste complète des 15 sources est à la fin du notebook.
