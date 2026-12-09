# Taxi Belgium – site de réservation

Page unique (`index.html`) : le client choisit son trajet, voit le prix indicatif et envoie sa demande toute prête sur WhatsApp (0471 78 83 96).

- Tarifs fixes au départ de Bruxelles : tableau `T` dans le script.
- Autres trajets : 5 € + 1,30 €/km jusqu'à 40 km puis 1,60 €/km au-delà (distance à vol d'oiseau × 1,25), + 0,70 €/km à vide : (Gare du Nord → départ) + (arrivée → Gare du Nord) − trajet client, si positif et seulement si ni le départ ni l'arrivée ne sont à Bruxelles ou à moins de 15 km de la Gare du Nord (Wemmel, Zaventem, Vilvorde…) ; prix fixes de la grille quand un bout est à Bruxelles et l'autre dans une ville de la grille ; minimum 20 €, arrondi aux 5 € les plus proches.
- Prix fixes à part : Wavre ↔ Zaventem 50 €, Alost ↔ Zaventem 50 € (tableau `FIX`).
- Liste des communes : données issues de jief/zipcode-belgium, intégrées dans la page.
- Aller-retour le même jour : prix × 1,75, arrondi aux 5 € supérieurs.
- Nuit (23 h – 6 h) : +5 €. Attente : 5 minutes offertes, puis 20 € de l'heure.
- Option « Maintenant » (course immédiate) ou « Plus tard » (date et heure).
