# tp44
L'application contient une vérification de code secret dans la méthode onCreate de MainActivity.
Le but est de déchiffrer une chaîne pour obtenir un secret qui, une fois entré dans l'application, affiche un message de succès.


<img width="357" height="277" alt="image" src="https://github.com/user-attachments/assets/9c3cef27-5c32-44c3-bef4-8dd7e80b8ec5" />



<img width="888" height="383" alt="image" src="https://github.com/user-attachments/assets/c66e9e50-f0d5-4e8d-937b-27d00e9b1509" />

b("8d127684cb37c1616d806cf50473cc") convertit une chaîne hexadécimale en tableau d'octets.

a( ... ) est en réalité une méthode qui déchiffre (voir plus bas).

Le résultat est loggué dans Log.d("Solved", ...).


Reconstitution du processus
Clé AES (en hex) : 8d127684cb37c1616d806cf50473cc → convertie en bytes.

Données chiffrées (en Base64) : 5UJiFctbmgbDoLXm → décodées en bytes.

Déchiffrement AES/ECB avec la clé obtenue.

Affichage du résultat dans les logs.

<img width="903" height="477" alt="image" src="https://github.com/user-attachments/assets/d8ad8eda-31c9-4f19-a38b-926b38d5418f" />

Le message déchiffré est "I want to believe".

<img width="261" height="42" alt="image" src="https://github.com/user-attachments/assets/44ee2bb8-4b91-4477-8c45-1345b59b22a7" />




<img width="291" height="218" alt="image" src="https://github.com/user-attachments/assets/ea05a867-9983-4398-be70-40bee9165c64" />

