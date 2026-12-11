# Compte verrouillé : trop de tentatives de mot de passe

Billet : [#2](https://github.com/Vikmanou/TP3-Soutien-Technique/issues/2)

## Symptôme

Au démarrage, Windows affiche « Le compte référencé est actuellement verrouillé et il se peut qu'il ne soit pas possible de s'y connecter. » Le mot de passe correct est refusé et l'utilisateur ne peut plus ouvrir sa session.

![Compte verrouillé](images/p2b-01-symptome-verrouille.png)

## Cause

Le mot de passe a été changé, mais l'ancien mot de passe a été saisi plusieurs fois, avec le clavier en QWERTY et **Verr. Maj** activé. Après 10 échecs, la stratégie de verrouillage du poste a bloqué le compte pendant 10 minutes.

## Diagnostic

1. Depuis un compte administrateur, ouvrir une invite de commandes et lancer `net accounts`. La stratégie indique un seuil de 10 tentatives, une durée de verrouillage de 10 minutes et une fenêtre de réinitialisation de 10 minutes.

   ![net accounts](images/p2b-02-net-accounts.png)

2. Dans l'Observateur d'événements > **Journaux Windows** > **Sécurité**, l'événement **4740** confirme le verrouillage du compte et le poste à l'origine des tentatives. La commande PowerShell `Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4740} -MaxEvents 5` permet de le retrouver rapidement.

3. `net user <nom>` affiche que le compte est actif. Il s'agit donc bien d'un verrouillage lié aux tentatives de connexion, pas d'une désactivation du compte.

## Correction

Depuis le compte administrateur local :

1. Ouvrir `lusrmgr.msc` > **Utilisateurs** > clic droit sur le compte > **Propriétés**.
2. Décocher **Le compte est verrouillé** (ou **Account is locked out** sur un Windows en anglais), puis cliquer sur **OK**.

   ![Case Account is locked out cochée](images/p2b-04-lusrmgr-verrouille.png)
   ![Case Account is locked out décochée](images/p2b-05-lusrmgr-deverrouille.jpg)

3. Demander à l'utilisateur de se connecter avec le **nouveau** mot de passe. Vérifier que le clavier est en AZERTY et que **Verr. Maj** est désactivé.

Si `lusrmgr.msc` n'est pas disponible (Windows 11 Famille), attendre la fin du délai de 10 minutes ou réinitialiser le mot de passe depuis **Paramètres** > **Comptes** > **Autres utilisateurs** avec un compte administrateur.

## Vérification

La session Windows s'ouvre avec le nouveau mot de passe. `net user <nom>` ne signale plus de verrouillage et l'utilisateur confirme l'accès à ses fichiers.

![Connexion réussie](images/p2b-06-connexion-ok.png)

## Prévention

- Vérifier le clavier (AZERTY/QWERTY) et **Verr. Maj** avant de saisir un mot de passe.
- Après un changement de mot de passe, utiliser le nouveau mot de passe sur tous les appareils.
- Éviter les tentatives répétées : attendre ou appeler le soutien.
