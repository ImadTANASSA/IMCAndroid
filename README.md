# IMCApp — Calculateur d’IMC (Android, Java)

Mini-application Android qui calcule l’**IMC** à partir du **poids (kg)** et de la **taille (cm ou m)**, puis affiche la **catégorie** et une **image** correspondante.

## Fonctionnalités
- Saisie du poids & taille
- Calcul **IMC = poids / (taille_m²)** avec 2 décimales
- Catégorie + image selon l’IMC
- Virgule **ou** point acceptés (ex. `1,77` ou `1.77`)

## Catégories IMC (OMS)

| Catégorie        | IMC (kg/m²)    |
|------------------|----------------|
| Maigreur         | **< 18,5**     |
| Normal           | **18,5–24,9**  |
| Surpoids         | **25–29,9**    |
| Obésité modérée  | **30–39,9**    |
| Obésité sévère   | **≥ 40**       |

## Captures d’écran

| Maigreur                            | Normal |
|-------------------------------------|---|
| ![Maigreur](screenshots/maigre.png) | ![Normal](screenshots/normal.png) |

| Surpoids | Obésité sévère |
|---|---|
| ![Surpoids](screenshots/surpoids.png) | ![Obésité sévère](screenshots/obese.png) |
