# Préparation de la séance 2 : installation de PHP


| | |
|---|---|
| **Numéro ETU** | ETU002735 |
| **Système** (Windows, macOS, Linux et version) | Linux Ubuntu 22.04.5 LTS |
| **Méthode d'installation** | |
| **Durée de l'installation** | dejà installé |


## Résultats des tests


**Test 1, `php -v` :**

> ivo@DESKTOP-X555LD:~$ php -v \
PHP 8.2.12 (cli) (built: Nov 25 2023 08:09:53) (NTS) \
Copyright (c) The PHP Group \
Zend Engine v4.2.12, Copyright (c) Zend Technologies

(coller la sortie)


**Test 2, extensions :**

> ivo@DESKTOP-X555LD:~$ php -m | grep -i -E "pdo_sqlite|sqlite3|mbstring" \
mbstring \
pdo_sqlite \
sqlite3

(coller la sortie)


**Test 3, `php test.php` :**

> ivo@DESKTOP-X555LD:~/Fianarana/S7/Mr Rojo/Harmonisation de compétences/m1-pret-materiel/test-php$ php test.php \
PHP 8.2.12 fonctionne \
SQLite OK : Aina

(coller la sortie)


**Test 4, serveur intégré** (fonctionne : oui ou non) : oui


## Difficultés rencontrées


| Message d'erreur exact | Cause trouvée | Solution appliquée |
|---|---|---|
| | | |


## Usage de l'IA (si utilisée)


Prompt envoyé, réponse retenue, vérification effectuée :
