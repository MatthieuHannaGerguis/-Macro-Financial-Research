# Macro-Financial Research | A Large Bitcoin Holder in a Small Country

> 🚧 **Work in progress** | this research project is not finished yet. The notebook, results and conclusions below are preliminary and will keep changing.

**Research Project (PPE Recherche) | ECE Paris | 2026**
Alexis Hanna Gerguis, Matthieu Hanna Gerguis, Gwenn Hasle, Pierre Gillardin, Roman Maignan Le Guillou
Supervisor | Dr. Duc Pham-Hi

## Main files

| File | Content |
|---|---|
| 📄 [**Extending Hall-Taylor-Woodford to incorporate Cryptocurrencies**](Extending_Hall-Taylor-Woodford_to_incorporate_Cryptocurrencies.pdf) | D. Pham-Hi (2025), CRC 2025. The research paper the whole project builds on. |
| 📐 [**Mathematical formalisation of the model and our extension**](Mathematical_Formalisation_of_the_Model_and_Our_Extension.pdf) | Full derivation written in LaTeX, from the static IS-LM and the Hall-Taylor price dynamics to the paper's crypto sector and our extension up to the tipping threshold (in French). |
| 💻 [**Notebook (work in progress)**](Notebook%20(work%20in%20progress).ipynb) | Our code, with the paper's model extended to bitcoin and all our simulations (in French). |

## Research question

> When, and under which conditions, does crypto tip a country's economy over?

"Tipping over" means that after a shock, GDP no longer returns to equilibrium, or only very late. We set no recession or inflation threshold. Instead we vary the parameters and look for where the behaviour changes.

The model is a **dynamic Hall-Taylor IS-LM** taken from the paper and applied to a fictional country, *Braavos* (Y_N = 5144.3, r* = 9.56%, M₀ = 1200), to which we add bitcoin.

## Notebook progress

| Part | Question | Preliminary result |
|---|---|---|
| 1-2 | Model set-up with equilibrium, bitcoin, timing and employment | paper's model reproduced and checked |
| 3 | Is a bitcoin price crash enough to tip the economy? | no, GDP gap of only −0.2% |
| 4 | Does a single shock (thaw or flight) tip it? What makes it last? | not in our tests, price speed drives duration and shock size drives depth |
| 5 | What happens without a shock, with a growing crypto sector or purchases that follow income? | yes, non-crypto GDP falls 3.4% over 10 years and there is no return if γ1 ≳ 0.47 |
| 6 | What about many small random shocks (Monte Carlo)? | distinguishable from noise above ≈ 7% of the money supply |

**Current direction.** A single shock does not tip the economy. Tipping would come from a crypto sector that keeps growing, or from a strong enough income to crypto-purchase feedback loop (γ1 ≳ 0.47). These results still need to be confirmed.

## Repository structure

```
.
├── README.md
├── Extending_Hall-Taylor-Woodford_to_incorporate_Cryptocurrencies.pdf
├── Mathematical_Formalisation_of_the_Model_and_Our_Extension.pdf
├── Notebook (work in progress).ipynb
├── pham-hi_documents/          # other material from Dr. Pham-Hi
│   └── Pham-Hi_VEAM_2025_Slides.pdf
└── group_documents/            # our working documents (in French)
    ├── Research_Topic_Description.docx
    ├── Research_Outline_Crypto-SFC.docx
    ├── Our_Two_Research_Axes.docx
    ├── 2026-10-07_Understanding_the_Project_Crypto_AI_IS-LM.pdf
    ├── 2026-11-12_From_IS-LM_to_the_Crypto_Shock.pdf
    └── Courbet_2017_How_to_Write_a_Research_Project.pdf
```

## Running the code

```bash
pip install numpy pandas matplotlib jupyter
jupyter notebook "Notebook (work in progress).ipynb"
```

Part 3 uses bitcoin data from [Coin Metrics](https://github.com/coinmetrics/data). If the local file is missing, the notebook downloads it directly.

## Main reference

D. Pham-Hi (2025), *Extending Hall-Taylor-Woodford to incorporate Cryptocurrencies - holding investor behavior*, CRC 2025, LyRIDS Research Lab, ECE Paris. The full list of 15 sources is at the end of the notebook.
