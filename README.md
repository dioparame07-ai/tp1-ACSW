# TP1 — Le modèle client-serveur

**Applications Client-Serveur et Web (ACSW) — Licence 2 Réseaux et Télécommunications (L2 SRTB)**
UCAD — École Supérieure Polytechnique (ESP), Département Génie Informatique

- **Auteures** : Arame DIOP et Sokhna Khady BA
- **Enseignant** : Dr Keba GUEYE
- **Année universitaire** : 2026-2027

## Sommaire

[Objectif et architecture](#objectif-et-architecture) · [Partie 1](#partie-1--préparer-le-serveur-vm1) · [Partie 2](#partie-2--ouvrir-le-service-au-réseau) · [Partie 3](#partie-3--plusieurs-clients-un-seul-serveur) · [Partie 4](#partie-4--le-serveur-web) · [Partie 5](#partie-5--les-limites-du-modèle) · [Synthèse](#synthèse-et-q16) · [Fichiers](#contenu-du-dépôt)

## Objectif et architecture

Observer le modèle client-serveur avec deux services sur une même machine serveur (VM1) : **MariaDB** (port 3306, base `scolarite`) et **Apache2** (port 80). Les clients sont l'hôte Windows (HeidiSQL, navigateur) et une seconde machine virtuelle (VM2 : `mariadb`, `curl`).

| Machine | Adresse | Rôle |
|---|---|---|
| Hôte Windows | 192.168.56.1 | Client (HeidiSQL, navigateur) |
| VM1 (Ubuntu-SRT1) | 192.168.56.11 | Serveur MariaDB 10.11 et Apache2 |
| VM2 (Ubuntu-SRT2) | 192.168.56.12 | Client (`mariadb`, `curl`) |

Environnement : VMware Workstation, réseau privé hôte VMnet1 (192.168.56.0/24), Ubuntu 24.04. L'interface host-only s'appelle `ens37` (et non `enp0s8` comme dans l'énoncé). Le pare-feu `ufw` est inactif.

![ip -br address sur VM1 : ens37 = 192.168.56.11](captures/00_ip_vm1.jpeg)

## Partie 1 — Préparer le serveur (VM1)

Les fichiers ont été copiés sur VM1 avec `scp`, puis la base a été créée avec `sudo mariadb < scolarite.sql`.

![SHOW TABLES](captures/01a_show_tables.jpeg)

![Comptages des tables](captures/01b_comptages.jpeg)

![Étudiants de la filière RT (12 lignes)](captures/01c_etudiants_rt.jpeg)

![Notes de ESP260001 (6 lignes)](captures/01d_notes_esp260001.jpeg)

### Q1 — Contenu de la base

La base contient **30 étudiants**, **6 EC** et **180 notes** (30 × 6), répartis en 4 tables :

| Table | Colonnes | Clés |
|---|---|---|
| `filiere` | code, libelle | PK : code |
| `etudiant` | matricule, prenom, nom, filiere, email | PK : matricule ; FK : filiere → filiere.code |
| `ec` | code, intitule, credits | PK : code |
| `note` | id, matricule, ec, valeur | PK : id ; FK : matricule → etudiant, ec → ec.code ; unique (matricule, ec) |

**Schéma des quatre tables** (PK = clé primaire, FK = clé étrangère, UK = valeur unique) :

![Schéma des 4 tables avec clés primaires et étrangères](captures/schema_tables.png)

**Clés primaires**
- `filiere` : `code`
- `etudiant` : `matricule`
- `ec` : `code`
- `note` : `id` (numéro automatique)

**Clés étrangères**
- `etudiant.filiere` → `filiere.code` : chaque étudiant appartient à une filière.
- `note.matricule` → `etudiant.matricule` : chaque note appartient à un étudiant.
- `note.ec` → `ec.code` : chaque note concerne un EC.

**Autres contraintes** : `etudiant.email` est unique, et le couple (`note.matricule`, `note.ec`) est unique (un étudiant n'a qu'une note par EC).

**Relations** : une filière a plusieurs étudiants ; un étudiant a plusieurs notes (une par EC, soit 6) ; un EC a plusieurs notes (une par étudiant, soit 30). La table `note` relie donc `etudiant` et `ec`.

![ps -ef | grep -i mariadb](captures/02_ps_mariadb.jpeg)

### Q2 — Le client et le serveur sont-ils le même programme ?

**Non.** Le serveur est `mariadbd` (PID 1149, utilisateur `mysql`), lancé au démarrage de la machine. Le client est `mariadb` (PID 7967, utilisateur `root`), lancé par la commande `sudo mariadb`. Ce sont deux processus distincts, avec chacun son PID, et ils peuvent être arrêtés séparément.

## Partie 2 — Ouvrir le service au réseau

![Erreur 10061 dans HeidiSQL](captures/03_erreur_10061.jpeg)

### Q3 — Que signifie l'erreur 10061 ?

C'est l'erreur Windows **« connexion refusée »**. VM1 était joignable (le refus vient d'elle) et MariaDB fonctionnait, mais il n'écoutait que sur `127.0.0.1` : aucun programme n'écoutait sur le port 3306 de l'interface réseau.

![ss avant : 127.0.0.1:3306](captures/04a_ss_avant.jpeg)

![ss après : 0.0.0.0:3306](captures/04b_ss_apres.jpeg)

Modifications faites sur VM1 : `bind-address = 0.0.0.0` dans `/etc/mysql/mariadb.conf.d/50-server.cnf`, redémarrage de MariaDB, puis création des comptes avec `utilisateurs_tp1.sql`. Le pare-feu étant inactif, aucun port n'a eu besoin d'être ouvert.

![Comptes créés par utilisateurs_tp1.sql](captures/06b_comptes_sql.jpeg)

### Q4 — Différence entre 127.0.0.1 et 0.0.0.0

`127.0.0.1` est l'adresse de bouclage : le serveur n'accepte que les connexions venant de sa propre machine. `0.0.0.0` signifie « toutes les interfaces » : il accepte aussi les connexions venant du réseau. Le choix par défaut de `127.0.0.1` est une question de **sécurité** : un serveur de base de données ne doit pas être exposé au réseau tant que l'administrateur ne l'a pas décidé.

![HeidiSQL connecté (session VM1 etudiant)](captures/05a_heidisql_connecte.jpeg)

![SELECT USER(), CURRENT_USER()](captures/05b_user_current_user.jpeg)

### Q5 — USER() et CURRENT_USER()

`USER()` = `etudiant@192.168.56.1` et `CURRENT_USER()` = `etudiant@192.168.56.%`. `USER()` est l'identité **annoncée par le client** (son adresse réelle). `CURRENT_USER()` est le **compte retenu par le serveur** pour vérifier les droits. Un compte MariaDB est un couple (utilisateur, machine d'origine) et ici le compte couvre tout le réseau `192.168.56.%`.

![Accès refusé pour root depuis le réseau](captures/06_root_refuse.jpeg)

### Q6 — Connexion en root depuis le réseau

La connexion est **refusée** (erreur 1045 : `Access denied for user 'root'@'192.168.56.1'`). Aucun compte `root` n'existe pour le réseau, seulement `root@localhost`. C'est une bonne chose : le compte tout-puissant n'est pas accessible à distance, donc un mot de passe deviné ou intercepté ne permet pas d'administrer le serveur (principe du moindre privilège).

## Partie 3 — Plusieurs clients, un seul serveur

Sur VM2, `mariadb-client` a été installé et la connexion faite avec le compte `secretariat`. Une requête `SELECT SLEEP(...)` a été lancée en même temps depuis Windows (`etudiant`) et VM2 (`secretariat`).

![PROCESSLIST pendant le SLEEP](captures/07b_processlist.jpeg)

![Connexions établies sur le port 3306](captures/07a_ss_connexions.jpeg)

### Q7 — Connexions vues par le serveur

Le serveur voit **deux connexions simultanées** vers son port 3306, une par client :

| Client | Compte | Port source | Adresse IP |
|---|---|---|---|
| Windows | etudiant | 54782 | 192.168.56.1 |
| VM2 | secretariat | 55380 | 192.168.56.12 |

Les ports sources sont choisis par le système d'exploitation de chaque client parmi les **ports éphémères**. Ils diffèrent de 3306 (port du serveur) et entre eux, pour que chaque connexion soit identifiable de façon unique.

![UPDATE refusé pour etudiant](captures/08a_update_refuse_etudiant.jpeg)

![UPDATE réussi pour secretariat](captures/08b_update_ok_secretariat.jpeg)

![DELETE refusé pour secretariat](captures/08c_delete_refuse_secretariat.jpeg)

### Q8 — Les droits

- `etudiant` (SELECT seul) : `UPDATE command denied to user 'etudiant'@'192.168.56.1' for table 'scolarite'.'note'` (erreur 1142).
- `secretariat` : le `UPDATE` **réussit** (1 ligne modifiée), mais `DELETE command denied to user 'secretariat'@'192.168.56.12' for table 'scolarite'.'note'` (erreur 1142).

Les droits sont enregistrés **sur le serveur** (base `mysql`) et c'est le serveur qui les vérifie, jamais le client. Un client modifié ne peut donc pas contourner les droits : la sécurité repose sur le serveur.

![La note modifiée depuis VM2 est visible depuis Windows](captures/09_note_12_windows.jpeg)

### Q9 — La modification est-elle visible par les autres clients ?

**Oui**, Windows voit tout de suite la valeur `12,0` écrite depuis VM2. Les données n'existent qu'en **un seul exemplaire, sur le serveur**, et tous les clients les lisent là : il n'y a pas de copies locales à synchroniser.

## Partie 4 — Le serveur web

Apache2 est installé sur VM1, `index.html` est copié dans `/var/www/html` et le serveur écoute sur le port 80.

![Apache2 écoute sur le port 80](captures/10a_apache_port80.jpeg)

![Page affichée dans le navigateur Windows](captures/10b_page_web_windows.jpeg)

![curl -v depuis VM2](captures/10c_curl_v.jpeg)

![access.log d'Apache sur VM1](captures/11_access_log.jpeg)

### Q10 — Lecture de `curl -v`

- **Requête du client** (lignes `>`) : première ligne `GET / HTTP/1.1` (méthode, ressource, version), puis les en-têtes `Host: 192.168.56.11`, `User-Agent: curl/8.5.0`, `Accept: */*`.
- **Réponse du serveur** (lignes `<`) : première ligne `HTTP/1.1 200 OK` (version, code, message), puis les en-têtes `Date`, `Server: Apache/2.4.58 (Ubuntu)`, `Content-Length: 1145`, `Content-Type: text/html`, suivis du contenu de la page.

### Q11 — Ce que le serveur enregistre

Pour chaque requête, `access.log` contient l'adresse IP du client, la date et l'heure, la requête (`GET / HTTP/1.1`), le code de réponse (200), la taille envoyée et le `User-Agent`. Windows : `192.168.56.1`, navigateur Chrome/Edge (il a aussi demandé `/favicon.ico`, réponse 404). VM2 : `192.168.56.12`, `curl/8.5.0`.

### Q12 — Comment le bon programme reçoit-il la requête ?

Le système utilise le **port de destination** du segment TCP (80 pour Apache, 3306 pour MariaDB) pour remettre les données au programme qui a ouvert ce port. Le client doit connaître à l'avance **l'adresse** (pour trouver la machine) **et le port** (pour trouver le service), car le serveur ne peut pas le contacter en premier.

### Q13 — Connexion persistante ou requêtes indépendantes

- **MariaDB (connexion persistante)** : avantage, pas de reconnexion ni de nouvelle authentification à chaque requête, et la session garde son contexte. Inconvénient : la connexion occupe des ressources du serveur tant qu'elle est ouverte.
- **HTTP (requêtes indépendantes)** : avantage, léger et facile à répartir sur beaucoup de clients. Inconvénient : le serveur ne se souvient de rien entre deux requêtes.

Un site web « se souvient » d'un utilisateur grâce aux **cookies** et aux **sessions** : le serveur envoie un identifiant que le navigateur renvoie à chaque requête.

## Partie 5 — Les limites du modèle

### 5.1 Le serveur s'arrête

![VM2 : ERROR 2013 quand MariaDB est arrêté](captures/14a_vm2_erreur_2013.jpeg)

![Windows : erreur 10061 quand MariaDB est arrêté](captures/14b_windows_10061.jpeg)

### Q14 — Effet de l'arrêt du serveur

Windows obtient `Can't connect to server on '192.168.56.11' (10061)`. VM2, dont la session était déjà ouverte, obtient `ERROR 2013: Lost connection to server during query`. **Les deux clients sont affectés.** C'est le **point unique de défaillance** (SPOF) : si le serveur tombe, plus personne n'a accès aux données.

### 5.2 Ce qui circule sur le réseau

Le trafic du port 3306 a été capturé avec `tcpdump` sur VM1 (fichier `capture.txt`) pendant que Windows exécutait la requête sur `ESP260011`.

![Requête exécutée depuis HeidiSQL](captures/15a_requete_esp260011.jpeg)

![Capture tcpdump : requête lisible](captures/15b_tcpdump_1.jpeg)

![Capture tcpdump : données de la réponse lisibles](captures/15c_tcpdump_2.jpeg)

### Q15 — Ce qu'on lit dans la capture

On lit **en clair** le texte de la requête (`SELECT nom, valeur FROM note JOIN etudiant USING(matricule) WHERE matricule = 'ESP260011'`), les noms de bases et de colonnes (`scolarite.etudiant.nom`, `scolarite.note.valeur`) et les données de la réponse (`SECK` et les notes 9.50, 16.50, 15.50, 7.50, 11.75, 14.75). Le mot de passe ne circule pas en clair (MariaDB utilise un échange avec empreinte), mais tout le reste est lisible par quiconque capte le réseau.

**Solution** : chiffrer les échanges avec **TLS/SSL** sur MariaDB (certificats, comptes avec `REQUIRE SSL`), ou passer par un **tunnel SSH** ou un **VPN**.

## Synthèse et Q16

| Caractéristique | MariaDB | Apache (HTTP) |
|---|---|---|
| Machine et port du serveur | VM1, 192.168.56.11, port 3306 | VM1, 192.168.56.11, port 80 |
| Logiciel client utilisé | HeidiSQL (Windows), `mariadb` (VM2) | Navigateur (Windows), `curl` (VM2) |
| Qui prend l'initiative ? | Le client | Le client |
| Durée de vie d'une connexion | Toute la session | Une requête (courte) |
| Où sont vérifiés les droits ? | Sur le serveur (comptes et privilèges) | Sur le serveur (configuration Apache) |
| Effet d'un arrêt du serveur | Les clients perdent la connexion ou ne peuvent plus se connecter | Les pages ne sont plus servies |

### Q16 — Le modèle client-serveur

Le modèle repose sur un **serveur**, programme qui écoute sur un port connu d'une machine connue, et des **clients** qui prennent l'initiative de se connecter, envoient une requête et attendent la réponse. Nous l'avons observé avec MariaDB (port 3306) et Apache (port 80) sur VM1, interrogés depuis Windows et VM2. Le serveur détient les données et vérifie les droits ; les clients ne communiquent jamais entre eux. Plusieurs clients peuvent se connecter en même temps, chacun avec un port source différent.

**Avantages**
- Données centralisées et cohérentes : tous les clients voient la même note (12,0) immédiatement.
- Sécurité et administration centralisées : les droits sont vérifiés par le serveur (`UPDATE` et `DELETE` refusés, `root` absent du réseau).

**Inconvénients**
- Point unique de défaillance : quand MariaDB s'arrête, tous les clients sont touchés.
- Trafic en clair : requêtes et données sont lisibles dans la capture `tcpdump` sans chiffrement (TLS, tunnel SSH ou VPN nécessaires).

## Contenu du dépôt

```
tp1-client-serveur/
├── README.md
├── rapport/
│   ├── Compte_rendu_TP1_avec_captures_Diop_Ba.docx   # compte rendu Word
│   └── Enonce_TP1.pdf                                # énoncé du TP
├── sql/
│   ├── scolarite.sql                                 # création de la base (données fictives)
│   └── utilisateurs_tp1.sql                          # comptes distants etudiant et secretariat
└── captures/                                         # captures d'écran citées dans ce README
```

## Rejouer le TP (sur VM1)

```bash
sudo mariadb < sql/scolarite.sql
# ouvrir MariaDB au réseau : bind-address = 0.0.0.0 dans /etc/mysql/mariadb.conf.d/50-server.cnf
sudo systemctl restart mariadb
sudo mariadb < sql/utilisateurs_tp1.sql
sudo apt install -y apache2
```

*Données fictives. Les mots de passe des comptes sont ceux du TP et ne doivent pas être réutilisés.*
