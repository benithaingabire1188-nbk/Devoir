Hôtel Booking est une application Django de gestion hôtelière développée pour gérer les clients, les chambres, les réservations et les paiements. Elle intègre une authentification utilisateur, une interface d'administration Django et une interface web responsive basée sur Bootstrap.

## Technologies utilisées

- Python
- Django
- SQLite
- Bootstrap
- HTML / CSS

## Fonctionnalités implémentées

- Authentification utilisateur avec connexion et déconnexion
- Administration Django activée
- CRUD complet pour :
  - clients
  - chambres
  - types de chambres
  - réservations
  - paiements
- Recherche globale sur les clients, les chambres et les réservations
- Interface utilisateur moderne avec Bootstrap
- Validations métier sur les réservations : conflit de dates, chambre hors service, calcul automatique du montant

## Structure du projet

- accounts/ : gestion des utilisateurs et administration
- clients/ : gestion des clients
- chambres/ : gestion des chambres et des types de chambre
- reservations/ : gestion des réservations
- paiements/ : gestion des paiements
- config/ : configuration globale du projet Django
- templates/ : templates HTML Bootstrap
- static/ : fichiers CSS, JS et images
- db.sqlite3 : base de données SQLite

## Installation

1. Clone le projet ou copiez le dossier sur votre machine.
2. Ouvrez un terminal dans le dossier hotel_booking.
3. Créez un environnement virtuel :

bash
python -m venv venv


4. Activez l'environnement :

- Windows PowerShell :

powershell
venv\Scripts\Activate.ps1


- Windows CMD :

cmd
venv\Scripts\activate.bat


5. Installez Django :

bash
pip install django


6. Appliquez les migrations :

bash
python manage.py migrate


7. Créez un superutilisateur :

bash
python manage.py createsuperuser


8. Démarrez le serveur :

bash
python manage.py runserver


9. Ouvrez le navigateur à l'adresse :


http://127.0.0.1:8000/


## Utilisation

- Accédez à la page de connexion depuis le menu ou via /accounts/login/.
- Après authentification, vous arrivez sur le tableau de bord.
- Utilisez les menus pour gérer les clients, les chambres, les réservations et les paiements.
- Le module d'administration Django est disponible sur /admin/.
# Devoir
