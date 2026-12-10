# Guide du client – Recevoir de l'aide à distance avec Ammyy Admin

| Version | Public visé | Durée estimée |
|---|---|---|
| 1.0 | Clients et utilisateurs | 5 minutes |

## Objectif

Ce guide vous explique comment permettre à un technicien du soutien technique de voir et de contrôler votre ordinateur à distance, **de façon simple et sécuritaire**, à l'aide du logiciel Ammyy Admin. Ainsi, le technicien peut régler votre problème sans se déplacer.

## Portée

- **Qui ?** Tout client ou utilisateur qui a ouvert une demande de soutien (billet) et à qui un technicien demande une session à distance.
- **Quand ?** Seulement **pendant un appel ou un échange avec un technicien que vous avez vous-même contacté**.
- **Où ?** Sur votre ordinateur Windows, branché à Internet.

## Responsabilités

| Qui | Fait quoi |
|---|---|
| **Vous (client)** | Téléchargez et lancez Ammyy, donnez votre ID au technicien, acceptez ou refusez la connexion, fermez Ammyy à la fin. |
| **Technicien** | Vous explique ce qu'il va faire, se connecte, règle le problème, met fin à la session et met à jour votre billet. |

## Ressources nécessaires

- Un ordinateur sous **Windows** (10 ou 11).
- Une connexion **Internet**.
- Le numéro de votre billet de soutien (ex. : *Billet #1*).
- Aucune installation ni mot de passe : Ammyy Admin est un petit programme (environ 1 Mo) qui s'exécute directement.

## Étapes

### 1. Télécharger Ammyy Admin

1. Ouvrez votre navigateur Web.
2. Rendez-vous sur le **site officiel**, page **Téléchargements** : <https://www.ammyy.com/fr/downloads.html>
3. Dans le tableau, cliquez sur **AMMYY Admin (exe)**. Le fichier **`AA_v3.exe`** est enregistré dans votre dossier **Téléchargements**.
   Si rien ne se passe, utilisez **Microsoft Edge** : le site indique que certains navigateurs (Chrome, Firefox) ne permettent pas ce téléchargement.

![Téléchargement d'Ammyy Admin](images/client-01-telechargement.png)

> ⚠️ **Téléchargez Ammyy uniquement depuis le site officiel** ou depuis un lien envoyé par votre technicien. Ne l'installez jamais depuis un lien reçu d'un inconnu.

### 2. Lancer le programme

1. Ouvrez votre dossier **Téléchargements**.
2. Double-cliquez sur **`AA_v3.exe`**.
3. Si Windows affiche **« Windows a protégé votre ordinateur »** (SmartScreen), cliquez sur **Informations complémentaires**, puis sur **Exécuter quand même**.

![Avertissement SmartScreen](images/client-02-smartscreen.png)

> ℹ️ **Pourquoi cet avertissement ?** Windows avertit pour tout programme de prise de contrôle à distance, car ce type d'outil est parfois utilisé par des fraudeurs. C'est normal, **à condition que ce soit votre technicien qui vous l'ait demandé**. Si votre antivirus bloque le fichier, contactez votre technicien.

### 3. Repérer votre ID et le donner au technicien

1. La fenêtre d'Ammyy Admin s'ouvre. Regardez la partie **gauche** (section **Client**).
2. Repérez le numéro **« Votre ID »** (ex. : `12 345 678`).
3. **Dictez ce numéro à votre technicien** au téléphone, ou écrivez-le dans votre billet.

![Fenêtre principale – votre ID](images/client-03-votre-id.png)

> 💡 Laissez la fenêtre d'Ammyy **ouverte** : si vous la fermez, le technicien ne pourra pas se connecter.

### 4. Accepter la connexion du technicien

1. Une fenêtre de demande de connexion apparaît. Elle affiche l'ID du technicien.
2. Vérifiez les **permissions** demandées :
   - **Écran / Voir le bureau** – le technicien voit votre écran ;
   - **Contrôle à distance** – le technicien peut utiliser la souris et le clavier ;
   - **Gestionnaire de fichiers** – le technicien peut transférer des fichiers ;
   - **Chat vocal** – vous pouvez vous parler par le micro.
3. Décochez une permission si vous ne voulez pas l'accorder.
4. Cliquez sur **Accepter** (*Allow*).

![Demande de connexion – permissions](images/client-04-accepter.png)

> ⛔ Si vous **n'attendiez pas** de connexion, ou si vous ne reconnaissez pas la personne, cliquez sur **Refuser** (*Refuse*).

### 5. Pendant la session

- Vous voyez la souris bouger toute seule : c'est le technicien. **Ne touchez pas à la souris ni au clavier**, sauf s'il vous le demande.
- Le technicien vous explique ce qu'il fait. Posez-lui vos questions !
- Vous pouvez **reprendre le contrôle en tout temps** en fermant la fenêtre d'Ammyy.

![Session en cours](images/client-05-session.png)

### 6. Terminer la session

1. Quand le technicien vous confirme que le problème est réglé, il se déconnecte.
2. **Fermez la fenêtre d'Ammyy Admin** (bouton **X** en haut à droite).
3. Vous pouvez supprimer le fichier `AA_v3.exe` ou le garder pour une prochaine fois.

![Fermeture d'Ammyy](images/client-06-fermer.png)

## Conseils de sécurité

| ✅ À faire | ❌ À ne jamais faire |
|---|---|
| Accepter une connexion **seulement** d'un technicien que **vous** avez contacté. | Donner votre ID à quelqu'un qui **vous appelle** sans que vous l'ayez demandé (fraude fréquente). |
| Fermer vos documents personnels et vos courriels avant la session. | Donner vos **mots de passe** au technicien. Il n'en a jamais besoin. |
| Rester devant l'écran pendant toute la session. | Laisser Ammyy ouvert après la session. |
| Fermer Ammyy à la fin. | Télécharger Ammyy depuis un autre site que le site officiel. |

## Dépannage

| Problème | Solution |
|---|---|
| Votre ID ne s'affiche pas ou la fenêtre indique « en attente… » | Vérifiez votre connexion Internet, attendez 30 secondes, puis relancez `AA_v3.exe`. |
| L'antivirus supprime ou bloque `AA_v3.exe` | Ne désactivez pas votre antivirus. Contactez votre technicien, qui vous indiquera quoi faire. |
| Le technicien dit qu'il ne peut pas se connecter | Vérifiez que la fenêtre d'Ammyy est toujours ouverte et relisez votre ID au technicien. |
| J'ai cliqué sur « Refuser » par erreur | Demandez au technicien de relancer la connexion, puis cliquez sur **Accepter**. |

Plus de solutions : [FAQ et dépannage](Ammyy-FAQ-Depannage).

## Terminologie

- **ID** : numéro unique qui identifie votre ordinateur dans Ammyy, comme un numéro de téléphone.
- **Client** : l'ordinateur qui reçoit l'aide (le vôtre).
- **Opérateur** : l'ordinateur du technicien qui se connecte.
- **Session** : la période pendant laquelle le technicien est connecté.

## Références

- Site officiel d'Ammyy Admin : <https://www.ammyy.com>
- [Guide du technicien](Ammyy-Guide-Technicien)
- [FAQ et dépannage](Ammyy-FAQ-Depannage)

## Journal des modifications

| Version | Date | Auteur | Modification |
|---|---|---|---|
| 1.0 | 2026-12-10 | Viken | Création du guide |
