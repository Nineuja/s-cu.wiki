# Explication
On envoie en boucle des MacAdress aléatoires au switch pour qu'il atteigne sa limite et envoie juste les packets à tout le monde

# Base

### Ping Red 1

<img width="737" height="281" alt="image" src="https://github.com/user-attachments/assets/8860bef6-cc88-4097-ba16-6d0ecd4d2d75" />

### sh macadress-table dynamic et macadress count sur switch 

<img width="723" height="477" alt="image" src="https://github.com/user-attachments/assets/921558dc-268e-4333-8b68-79fda07b07a0" />

<img width="738" height="476" alt="image" src="https://github.com/user-attachments/assets/c7d3361e-61bb-4362-a313-2156def11d66" />

### Commande Macof

# Setup d'attaque

### commande pour lancer l'attaque

<img width="742" height="140" alt="image" src="https://github.com/user-attachments/assets/bb0a43d4-3c3e-477e-8d83-10c70896eeae" />

### voici le nombre de mac adresses dans la table du switch 

<img width="427" height="570" alt="image" src="https://github.com/user-attachments/assets/49bd0059-b88c-4bd2-870a-59b4d0b93226" />

### la table d'adresses dynamique

<img width="601" height="451" alt="image" src="https://github.com/user-attachments/assets/7481aa9f-5942-4b9c-ba64-fb2548b255f8" />

# Que différencie une trame legit d'une autre ?

l'adress mac de destination n'est pas une d'un appareil présent dans le réseau.

# Protection

Activer le port security sur chaque interface connectée à des utilisateurs finaux.
Segmenter le Réseau
Avoir de la surveillance active
Limiter le nombre de mac adress limites pour un port utilisateur
Autoriser uniquement les macAdress legit

