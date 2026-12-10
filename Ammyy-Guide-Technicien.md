# Guide du technicien – Offrir du soutien à distance avec Ammyy Admin

| Version | Public visé | Durée estimée |
|---|---|---|
| 1.0 | Techniciens du soutien technique | 10 minutes (première utilisation) |

## Objectif

Cette procédure décrit comment **installer, configurer et utiliser Ammyy Admin** pour se connecter au poste d'un client, diagnostiquer et résoudre un problème à distance, puis fermer la session de façon professionnelle et traçable.

## Portée

- **Qui ?** Tout technicien du soutien technique (niveau 1 et 2).
- **Quand ?** Lorsqu'un billet nécessite une intervention sur le poste du client et que celui-ci est disponible et consentant.
- **Où ?** Depuis le poste du technicien (Windows) vers le poste Windows du client, par Internet.
- **Hors portée :** l'accès sans surveillance à des serveurs de production (utiliser l'outil approuvé par l'organisation).

## Responsabilités

| Qui | Fait quoi |
|---|---|
| **Technicien** | Prépare la session, obtient le consentement, se connecte, intervient, documente tout dans le billet, ferme la session. |
| **Client** | Lance Ammyy, transmet son ID, accepte la connexion et reste disponible pendant la session. Voir le [Guide du client](Ammyy-Guide-Client). |
| **Technicien sénior** | Reçoit les cas escaladés qui ne peuvent pas être réglés à distance. |

## Ressources nécessaires

- Poste Windows 10/11 avec accès Internet.
- **Ammyy Admin v3** (`AA_v3.exe`) – <https://www.ammyy.com>.
- Le **numéro du billet** (GitHub Issues) et l'**ID Ammyy** du client.
- Un moyen de communication avec le client (téléphone ou chat vocal Ammyy).
- **Licence :** la version gratuite est réservée à un usage **non commercial** et limitée en heures par mois. En entreprise, une licence payante (Starter, Premium ou Corporate) est requise. Vérifiez les conditions actuelles sur le site officiel.

## Processus général

```mermaid
flowchart TD
    A([Le client signale un problème]) --> B[Créer ou mettre à jour le billet GitHub]
    B --> C[Envoyer le Guide du client et demander son ID Ammyy]
    C --> D[Se connecter avec Ammyy - mode Opérateur]
    D --> E{Le client accepte ?}
    E -- Non --> C
    E -- Oui --> F[Diagnostiquer et documenter dans le billet]
    F --> G{Problème réglé ?}
    G -- Non --> H[Escalader au technicien sénior]
    G -- Oui --> I[Faire vérifier par le client]
    I --> J[Fermer la session et demander au client de fermer Ammyy]
    J --> K([Documenter la solution et fermer le billet])
```

## Étapes

### 1. Télécharger et lancer Ammyy Admin (poste du technicien)

1. Téléchargez **`AA_v3.exe`** depuis <https://www.ammyy.com> (bouton **Download**).
2. Placez le fichier dans un dossier d'outils (ex. : `C:\Outils\Ammyy\`). **Aucune installation n'est requise.**
3. Lancez `AA_v3.exe`. Au besoin, autorisez-le dans SmartScreen (**Informations complémentaires → Exécuter quand même**).
4. Au premier lancement, la fenêtre principale affiche deux zones :
   - à gauche, **Client** : votre propre ID (utile si quelqu'un doit se connecter à **vous**) ;
   - à droite, **Opérateur** : le champ pour vous connecter au poste d'un client.

![Fenêtre principale – zones Client et Opérateur](images/tech-01-fenetre-principale.png)

> ℹ️ Windows Defender et certains antivirus classent Ammyy comme **« outil d'administration à distance »** (application potentiellement indésirable), car des fraudeurs l'utilisent. Dans un contexte professionnel, faites-le approuver par la sécurité informatique et ajoutez une exception seulement si la politique de l'organisation le permet.

### 2. (Optionnel) Installer le service pour l'accès sans surveillance

À utiliser **seulement** sur des postes gérés par l'organisation, avec l'accord écrit du client.

1. Sur le poste **client**, menu **Ammyy → Service → Installer**, puis **Ammyy → Service → Démarrer**.
2. Menu **Ammyy → Paramètres → Client → Droits d'accès** : ajoutez l'ID de l'opérateur autorisé et protégez l'accès par un **mot de passe**.
3. Ammyy démarre alors avec Windows, et la connexion ne nécessite plus que le client clique sur « Accepter ».

![Installation du service](images/tech-02-service.png)

> ⚠️ Un accès sans surveillance mal protégé est un risque de sécurité majeur. Désinstallez le service (**Ammyy → Service → Supprimer**) dès qu'il n'est plus nécessaire.

### 3. Préparer la session

1. Ouvrez le billet du client et **notez l'heure de prise en charge** dans un commentaire.
2. Envoyez au client le lien du [Guide du client](Ammyy-Guide-Client).
3. Demandez-lui de lancer Ammyy et de vous **dicter son ID**. Écrivez l'ID dans le billet.
4. Expliquez au client ce que vous allez faire et **obtenez son consentement verbal**.

### 4. Se connecter au poste du client

1. Dans la zone **Opérateur**, inscrivez l'**ID du client** (ou son adresse IP en réseau local) dans le champ **ID/IP du client**.
2. Choisissez le mode de connexion :
   - **Voir seulement** (*View only*) : pour observer sans toucher, par exemple pendant que le client reproduit le problème ;
   - **Bureau à distance** (par défaut) : contrôle complet de la souris et du clavier.
3. Cliquez sur **Connecter**.
4. Le client voit la demande et clique sur **Accepter**. Demandez-lui de cocher seulement les permissions nécessaires.

![Connexion – champ ID du client et bouton Connecter](images/tech-03-connecter.png)

### 5. Utiliser les fonctions pendant la session

La fenêtre de la session affiche le bureau du client et une barre d'outils en haut.

| Fonction | Utilité |
|---|---|
| **Gestionnaire de fichiers** | Transférer des fichiers (journaux, correctifs) entre les deux postes. |
| **Chat vocal** | Parler au client sans téléphone. |
| **Ctrl+Alt+Suppr** | Envoyer la combinaison au poste distant (gestionnaire des tâches, verrouillage). |
| **Paramètres d'affichage** | Réduire la qualité ou les couleurs si la connexion est lente. |
| **Plein écran / Ajuster** | Mieux voir le bureau du client. |
| **Carnet de contacts** (fenêtre principale) | Enregistrer l'ID des clients fréquents avec une description. |

![Barre d'outils de la session](images/tech-04-session.png)

### 6. Intervenir et documenter

1. **Annoncez chaque action** au client avant de la faire (« Je vais ouvrir les paramètres réseau… »).
2. Prenez des **captures d'écran** des messages d'erreur et des résultats des commandes.
3. Ajoutez un **commentaire au billet** pour chaque étape importante : constat, action, résultat.

![Intervention et capture](images/tech-05-intervention.png)

### 7. Terminer la session

1. Demandez au client de **vérifier lui-même** que le problème est réglé.
2. Fermez la fenêtre de la session (ou cliquez sur **Déconnecter**).
3. Demandez au client de **fermer Ammyy Admin**.
4. Dans le billet, inscrivez la **solution finale** et le lien vers la page de la base de connaissances, puis fermez le billet.

![Fin de la session](images/tech-06-fin.png)

## Bonnes pratiques

- **Consentement d'abord :** ne vous connectez jamais sans l'accord explicite du client.
- **Transparence :** annoncez vos actions et laissez le client observer.
- **Confidentialité :** ne demandez jamais un mot de passe. Si une authentification est nécessaire, laissez le client la saisir lui-même.
- **Moindre privilège :** demandez seulement les permissions nécessaires (ex. : *Voir seulement* pour un simple diagnostic).
- **Traçabilité :** tout est documenté dans le billet (heure, ID, actions, résultat).
- **Propreté :** à la fin, aucune session, aucun service et aucun fichier temporaire ne doit rester sur le poste du client.

## Dépannage

| Problème | Cause probable | Solution |
|---|---|---|
| « ID introuvable » / la connexion échoue | Ammyy n'est pas lancé chez le client, ou l'ID est erroné | Demandez au client de relancer Ammyy et de relire son ID. |
| Le client ne voit pas la demande | La fenêtre Ammyy est minimisée ou derrière une autre fenêtre | Demandez-lui de mettre la fenêtre d'Ammyy au premier plan. |
| Session lente ou saccadée | Bande passante faible | Réduisez la qualité et les couleurs dans les paramètres de la session. |
| La connexion coupe | Pare-feu ou proxy d'entreprise | Vérifiez le pare-feu et configurez le proxy dans **Ammyy → Paramètres → Réseau**. |
| L'antivirus supprime `AA_v3.exe` | Ammyy est classé comme outil d'administration à distance | Suivez la politique de sécurité de l'organisation. Si c'est permis, ajoutez une exception. |

Plus de cas : [FAQ et dépannage](Ammyy-FAQ-Depannage).

## Terminologie

- **Opérateur** : le poste du technicien qui initie la connexion.
- **Client** : le poste qui reçoit l'assistance.
- **ID** : identifiant unique d'un poste dans le réseau Ammyy.
- **Accès sans surveillance** : connexion possible sans qu'une personne accepte la demande (service installé).
- **RDP** : protocole de bureau à distance de Microsoft, qu'Ammyy peut utiliser à travers son réseau.
- **Escalade** : transfert d'un cas à un technicien de niveau supérieur.

## Références

- Site officiel : <https://www.ammyy.com>
- [Guide du client](Ammyy-Guide-Client)
- [FAQ et dépannage](Ammyy-FAQ-Depannage)
- Billets de soutien : onglet **Issues** du dépôt

## Journal des modifications

| Version | Date | Auteur | Modification |
|---|---|---|---|
| 1.0 | 2026-12-10 | Viken | Création du guide |
