# YOLOv8-s Estimation de Pose Animale - Détection de Points Clés de Cheval

Ce dépôt contient un projet académique portant sur le fine-tuning du modèle YOLOv8s-pose pour l'estimation de pose chez les chevaux. Le projet montre comment adapter un modèle de détection de pose à la pointe pour fonctionner spécifiquement avec des images de chevaux, en détectant **22 points clés** sur l'anatomie du cheval.  

**Ce travail a été réalisé par le binôme : Soumaya Boukadida et Mabahej Ben Hassine.**

## Vue d'ensemble du projet

L'objectif de ce projet est de détecter et suivre avec précision les points clés des chevaux en utilisant l'architecture du modèle YOLOv8s. Le modèle est entraîné sur le dataset **Horse10** afin de reconnaître les caractéristiques anatomiques et les positions des articulations des chevaux.

## Installation

Pour exécuter ce projet, vous devez installer le package Ultralytics :

```bash
pip install ultralytics

```
## Dataset

Le projet utilise le dataset Horse10, qui contient des images de chevaux avec des points clés annotés. Le dataset est organisé en :

- Training set : Images avec 22 points clés annotés par cheval

- Validation set : Images séparées pour l'évaluation

Le pipeline de prétraitement des données transforme les annotations JSON originales au format compatible YOLO :

- Extraction des IDs des images et des bounding boxes

- Conversion des coordonnées des points clés au format YOLO normalisé

- Génération de fichiers texte avec les données de bounding box et de points clés
  
## Ressources 
Vous pouvez accéder au dataset ici : [Horses10](https://drive.google.com/drive/folders/1YfaYiLtecKTy9ckC8S8erU24_nlC4Xs5?usp=sharing)
## Training
Le modèle YOLOv8s-pose est fine-tuné avec la configuration suivante :

DATASET_YAML = "horse-keypoints.yaml"
MODEL = "yolov8s-pose.pt"
EPOCHS = 50
KPT_SHAPE = (22, 3)  # 22 keypoints, each with x, y, visibility
BATCH_SIZE = 32

Le processus d'entraînement inclut des techniques d'augmentation de données comme le mosaic (0.4) et gère automatiquement le scheduler du learning rate.

## Évaluation
Le modèle entraîné est évalué sur le set de validation, produisant des métriques telles que :

- Courbes Precision-Recall pour la détection de bounding box et pour l'estimation de pose

- Courbes F1 score

- Comparaison visuelle entre les annotations et les prédictions
## Résultats

Le modèle montre une détection réussie des points clés des chevaux à travers différentes poses, conditions d'éclairage et scénarios. Les résultats visuels et les métriques d'évaluation sont disponibles dans le notebook.

## Usage
Pour entraîner le modèle :

1. Préparer votre dataset au format requis

2. Configurer les paramètres d'entraînement dans le notebook

3. Exécuter les cellules d'entraînement

4. Évaluer le modèle sur les données de validation