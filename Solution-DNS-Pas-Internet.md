# Résolution : Pas d'accès Internet – configuration DNS incorrecte

| Version | Billet associé | Catégorie | Public visé |
|---|---|---|---|
| 1.0 | [Billet #1](https://github.com/Vikmanou/TP3-Soutien-Technique/issues/1) | Réseau | Techniciens (niveau 1) |

## Objectif

Diagnostiquer et corriger un poste Windows qui **semble connecté au réseau, mais n'ouvre aucun site Web**, parce que son adresse de serveur DNS a été configurée manuellement avec une valeur invalide.

## Portée

- **Qui ?** Techniciens du soutien technique. L'intervention se fait sur place, ou en guidant l'utilisateur par téléphone. Sans DNS, le poste ne peut pas joindre le service Ammyy, donc une session à distance n'est possible que si elle était déjà ouverte avant la panne.
- **Quand ?** Lorsqu'un utilisateur signale « Internet ne fonctionne plus » alors que l'icône réseau indique une connexion.
- **Où ?** Poste Windows 10/11, carte réseau Wi-Fi ou Ethernet.

## Symptômes

- Le navigateur affiche **« Ce site est inaccessible »** ou **`DNS_PROBE_FINISHED_BAD_CONFIG`** / **`DNS_PROBE_FINISHED_NXDOMAIN`**.
- L'icône réseau indique « Connecté » (parfois « Aucun accès Internet »).
- Tous les sites sont touchés, dans tous les navigateurs.

![Symptôme – site inaccessible](images/p2-01-symptome-navigateur.png)

## Cause

Un serveur DNS **manuel et invalide** est configuré sur la carte réseau, par exemple à la suite d'un mauvais « conseil » trouvé en ligne, d'un logiciel VPN mal désinstallé ou d'une erreur de manipulation. Le DNS traduit les noms (`google.com`) en adresses IP. Sans DNS fonctionnel, la connexion existe, mais aucun nom n'est trouvé.

## Méthode QQOQCP

| Question | Réponse |
|---|---|
| **Qui ?** | Un utilisateur, sur son poste de travail |
| **Quoi ?** | Aucun site Web ne s'ouvre |
| **Où ?** | Sur ce poste seulement (les autres appareils du réseau fonctionnent) |
| **Quand ?** | Depuis aujourd'hui, après une modification des paramètres réseau |
| **Comment ?** | Le poste est connecté, mais les noms de sites ne sont pas trouvés |
| **Combien ?** | 1 poste ; outils : Invite de commandes, Paramètres Windows |
| **Pourquoi ?** | Serveur DNS manuel invalide (cause confirmée au diagnostic) |

## Arbre de diagnostic

```mermaid
flowchart TD
    A([Aucun site ne s'ouvre]) --> B{Les autres appareils du réseau ont Internet ?}
    B -- Non --> X[Problème généralisé : modem ou FAI - procédure Internet générale]
    B -- Oui --> C{ping 8.8.8.8 répond ?}
    C -- Non --> Y[Problème de connectivité : câble, Wi-Fi, IP, pare-feu]
    C -- Oui --> D{nslookup google.com répond ?}
    D -- Non --> E[Problème DNS : vérifier ipconfig /all]
    D -- Oui --> Z[Problème de navigateur ou de proxy]
    E --> F[Corriger le DNS puis ipconfig /flushdns]
    F --> G([Vérifier : site accessible])
```

## Étapes de diagnostic

1. **Vérifier si le problème est isolé ou généralisé.** Demandez si les autres appareils (cellulaire, autre PC) ont Internet. Oui → le problème est isolé à ce poste.
2. **Vérifier la connexion physique.** Wi-Fi connecté ou câble branché, icône réseau active.
3. **Afficher la configuration IP.** Ouvrez l'**Invite de commandes** (touche Windows, tapez `cmd`, Entrée) et tapez :
   ```
   ipconfig /all
   ```
   Repérez la ligne **Serveurs DNS** de votre carte réseau. Une adresse inhabituelle (ex. : `10.255.255.1`) est suspecte.

   ![ipconfig /all – DNS suspect](images/p2-02-ipconfig-dns.png)

4. **Tester la connectivité par adresse IP :**
   ```
   ping 8.8.8.8
   ```
   ✅ Des réponses arrivent : la connexion Internet fonctionne.

   ![ping 8.8.8.8 réussi](images/p2-03-ping-ip-ok.png)

5. **Tester la résolution de noms :**
   ```
   ping google.com
   nslookup google.com
   ```
   ❌ « La requête Ping n'a pas pu trouver l'hôte » ou « Délai d'attente de la requête dépassé » : **le DNS ne répond pas**.

   ![ping google.com et nslookup en échec](images/p2-04-nslookup-echec.png)

6. **Conclusion :** IP OK + noms KO = **problème de DNS**.

## Étapes de résolution

### Méthode A – Interface graphique (recommandée)

1. Ouvrez **Paramètres → Réseau et Internet**.
2. Cliquez sur votre connexion (**Wi-Fi** → *Propriétés de [nom du réseau]*, ou **Ethernet**).
3. À la ligne **Attribution du serveur DNS**, cliquez sur **Modifier**.
4. Choisissez **Automatique (DHCP)**, puis cliquez sur **Enregistrer**.

5. Videz le cache DNS. Dans l'Invite de commandes :
   ```
   ipconfig /flushdns
   ```

### Méthode B – PowerShell (administrateur)

```powershell
# Afficher la configuration DNS actuelle
Get-DnsClientServerAddress -AddressFamily IPv4

# Remettre le DNS en automatique (remplacer "Wi-Fi" par le nom de la carte)
Set-DnsClientServerAddress -InterfaceAlias "Wi-Fi" -ResetServerAddresses

# Vider le cache DNS
Clear-DnsClientCache
```

![Correction du DNS avec PowerShell](images/p2-05-dns-automatique.png)

> 💡 Si le DHCP du réseau ne fournit pas de DNS fonctionnel, utilisez temporairement un DNS public fiable : `1.1.1.1` (Cloudflare) ou `8.8.8.8` (Google).

## Vérification

1. `nslookup google.com` renvoie une adresse IP.
2. `ping google.com` reçoit des réponses.
3. Le navigateur ouvre un site Web normalement.
4. Le client confirme que tout fonctionne.

![nslookup réussi](images/p2-06-nslookup-ok.png)
![Site Web accessible](images/p2-07-site-ok.png)

## Prévention

- Laissez l'attribution DNS en **Automatique (DHCP)**, sauf si le service informatique demande autre chose.
- Ne suivez pas de « trucs » trouvés en ligne qui modifient les paramètres réseau.
- Après la désinstallation d'un VPN, vérifiez les paramètres DNS.

## Escalade

Si le problème persiste après la correction (DNS automatique + flushdns + redémarrage), **escaladez au technicien sénior** : vérifier le pare-feu, le proxy, le fichier `hosts` et le serveur DHCP.

## Terminologie

- **DNS** (*Domain Name System*) : service qui traduit un nom de site (`google.com`) en adresse IP.
- **DHCP** : service qui attribue automatiquement l'adresse IP et le DNS aux appareils.
- **ping** : commande qui teste si une adresse répond.
- **nslookup** : commande qui interroge un serveur DNS.
- **Cache DNS** : mémoire locale des noms déjà résolus.

## Références

- [Billet #1 – Pas d'accès Internet](https://github.com/Vikmanou/TP3-Soutien-Technique/issues/1)
- [Guide du technicien – Ammyy Admin](Ammyy-Guide-Technicien)
- Microsoft Learn – `ipconfig` : <https://learn.microsoft.com/fr-fr/windows-server/administration/windows-commands/ipconfig>
- Microsoft Learn – `Set-DnsClientServerAddress` : <https://learn.microsoft.com/fr-fr/powershell/module/dnsclient/set-dnsclientserveraddress>

## Journal des modifications

| Version | Date | Auteur | Modification |
|---|---|---|---|
| 1.0 | 2026-12-10 | Viken | Création de la solution à la suite du billet #1 |
