# Hunderacer med CNN og ResNet50

Eksamensprojekt i machine learning.

## Problem
Kan en model gætte hvilken race en hund er ud fra et billede?
Projektet sammenligner to modeller på 5 hunderacer: golden retriever, labrador, schæferhund, fransk bulldog og puddel.

## Datasæt
[Stanford Dogs Dataset](http://vision.stanford.edu/aditya86/ImageNetDogs/). Notebooken henter det selv.
Der er brugt 5 af de 120 racer. Mappenavnet er labelen.

## Modeller
1. **Eget CNN**: tre Conv2D/MaxPooling-blokke og to Dense-lag, trænet fra bunden.
2. **ResNet50**: forudtrænet på ImageNet og frosset, med et nyt Dense-lag oven på til de 5 racer.

## Resultater
Accuracy på 158 testbilleder:

| Model | Accuracy på testdata |
|---|---|
| Tilfældigt gæt | 20 % |
| Eget CNN | 36,7 % |
| ResNet50 | 93,7 % |

## Hvis du vil kører projektet
1. Åbn `hunderace_eksamensprojekt.ipynb` i [Google Colab](https://colab.research.google.com)
2. Vælg Runtime → Change runtime type → T4 GPU
3. Kør cellerne oppefra og ned

## Indhold
- `hunderace_eksamensprojekt.ipynb`: hele projektet (data, modeller, evaluering, demo)
- `README.md`: denne fil
