# Taxi Belgium – site de réservation

Page unique (`index.html`) : le client choisit son trajet, voit le prix indicatif et envoie sa demande toute prête sur WhatsApp (0471 78 83 96).

- Tarifs fixes au départ de Bruxelles : tableau `T` dans le script.
- Autres trajets : 5 € + 1,30 €/km (distance à vol d'oiseau × 1,25), + 0,70 €/km à vide : (Gare du Nord → départ) + (arrivée → Gare du Nord) − trajet client, si positif ; prix fixes de la grille quand un bout est à Bruxelles et l'autre dans une ville de la grille ; minimum 35 € pour les communes à moins de 30 km de Bruxelles ; minimum 20 €, arrondi aux 5 € supérieurs.
- Liste des communes : données issues de jief/zipcode-belgium, intégrées dans la page.
- Aller-retour le même jour : prix × 1,75, arrondi aux 5 € supérieurs.
