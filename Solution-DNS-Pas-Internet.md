# Pas d'accès Internet : DNS incorrect

Billet : [#1](https://github.com/Vikmanou/TP3-Soutien-Technique/issues/1)

## Symptôme

Le poste est connecté, mais aucun site ne s'ouvre. Le navigateur affiche « Ce site est inaccessible ». Les autres appareils du réseau fonctionnent.

![Site inaccessible](images/p2-01-symptome-navigateur.png)

## Cause

Un serveur DNS invalide a été entré à la main. Sans DNS, les noms de sites ne sont pas trouvés.

## Diagnostic

Dans l'Invite de commandes :

1. `ipconfig /all` : la ligne « Serveurs DNS » montre une adresse inhabituelle (ici `10.255.255.1`).

   ![ipconfig /all](images/p2-02-ipconfig-dns.png)

2. `ping 8.8.8.8` répond, donc la connexion fonctionne.

   ![ping 8.8.8.8](images/p2-03-ping-ip-ok.png)

3. `nslookup google.com` échoue. Les noms ne sont pas résolus, le problème vient donc du DNS.

   ![nslookup en échec](images/p2-04-nslookup-echec.png)

## Correction

Paramètres > Réseau et Internet > Wi-Fi (ou Ethernet) > Attribution du serveur DNS > **Modifier** > **Automatique (DHCP)** > **Enregistrer**. Ensuite, `ipconfig /flushdns`.

Ou en PowerShell (admin) :

```powershell
Set-DnsClientServerAddress -InterfaceAlias "Wi-Fi" -ResetServerAddresses
Clear-DnsClientCache
```

![Correction en PowerShell](images/p2-05-dns-automatique.png)

## Vérification

`nslookup google.com` donne une adresse et le site s'ouvre.

![nslookup réussi](images/p2-06-nslookup-ok.png)
![Site accessible](images/p2-07-site-ok.png)

## Prévention

Laissez le DNS en automatique, à moins que le service informatique demande autre chose.
