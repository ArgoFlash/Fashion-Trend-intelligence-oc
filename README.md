# Fashion Trend Intelligence - Segmentation de Vetements

Projet d'analyse automatique de tendances mode par segmentation d'images a l'aide du modele **SegFormer B3 Clothes** via l'API d'inference Hugging Face.

## Objectif

Evaluer la capacite du modele [`sayeed99/segformer_b3_clothes`](https://huggingface.co/sayeed99/segformer_b3_clothes) a segmenter automatiquement les vetements sur des photos de mode (haut, pantalon, jupe, chaussures, sac, etc.), dans l'optique d'analyser les tendances vestimentaires a grande echelle.

## Structure du projet

```
Fashion Trend Intelligence/
├── data/
│   └── images/              # Images source (.png/.jpg)
├── outputs/
│   └── visualizations/      # Triptiques generes (originale + masque + overlay)
├── .env                     # Token API Hugging Face (HF_TOKEN)
├── .gitignore
├── requirements.txt
├── README.md
└── huggingface_api_cloth_seg (1).ipynb   # Notebook principal
```

## Pre-requis

- Python 3.8+
- Un compte [Hugging Face](https://huggingface.co/) avec un token API disposant de la permission **"Make calls to Inference Providers"**

## Installation

```bash
# Creer et activer l'environnement virtuel
python -m venv .venv

# Windows
.venv\Scripts\activate

# macOS / Linux
source .venv/bin/activate

# Installer les dependances
pip install -r requirements.txt
```

## Configuration

Creer un fichier `.env` a la racine du projet :

```
HF_TOKEN=hf_votre_token_ici
```

Le token est disponible dans : Hugging Face > Settings > Access Tokens.

## Utilisation

1. Placer les images a analyser dans `data/images/`
2. Ouvrir le notebook `huggingface_api_cloth_seg (1).ipynb`
3. Executer toutes les cellules (**Restart Kernel > Run All**)
4. Les visualisations sont sauvegardees dans `outputs/visualizations/`

## Exemple de resultat

![Segmentation example](outputs/visualizations/image_1_segmentation.png)

*Triptique genere par le notebook : image originale, masque de segmentation complet, et overlay des vetements detectes avec contours.*

## Fonctionnement

Le notebook effectue les etapes suivantes :

1. **Chargement de la configuration** : token API, chemins des images
2. **Appel a l'API Hugging Face** : envoi de chaque image au modele SegFormer qui renvoie un masque de segmentation par classe detectee
3. **Combinaison des masques** : les masques individuels sont assembles en un masque unique ou chaque pixel porte l'identifiant de sa classe
4. **Visualisation en triptique** :
   - Image originale
   - Masque segmente complet (toutes les classes)
   - Overlay vetements uniquement (contours + couleur legere sur les pieces de mode)

## Classes detectees

| Classe | Description |
|--------|-------------|
| Upper-clothes | Haut / veste / manteau |
| Pants | Pantalon / collants |
| Skirt | Jupe |
| Dress | Robe |
| Hat | Chapeau / casquette |
| Shoes | Chaussures |
| Bag | Sac |
| Belt | Ceinture |
| Scarf | Echarpe |
| Sunglasses | Lunettes de soleil |

## Technologies

- **Python** : langage principal
- **Hugging Face Inference API** : inference du modele SegFormer sans infrastructure locale
- **Pillow / NumPy** : manipulation d'images et de masques
- **Matplotlib** : generation des visualisations
- **Requests** : appels HTTP vers l'API
