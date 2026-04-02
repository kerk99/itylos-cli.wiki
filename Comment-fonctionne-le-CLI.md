# Comment fonctionne le CLI itylos

Ce guide explique comment utiliser itylos en ligne de commande. Pas besoin d'etre expert, tout est explique pas a pas.

## Installation

Trois facons d'installer itylos :

**Windows (PowerShell) :**
```powershell
irm https://raw.githubusercontent.com/kerk99/itylos-cli/main/scripts/install.ps1 | iex
```

**macOS et Linux :**
```bash
curl -fsSL https://raw.githubusercontent.com/kerk99/itylos-cli/main/scripts/install.sh | sh
```

**Depuis les sources (Rust 1.85+) :**
```bash
cargo install itylos-cli
```

Pour verifier que tout fonctionne :
```bash
itylos --version
```

## Envoyer un secret

### Message texte simple

Vous voulez envoyer un mot de passe a quelqu'un ? Tapez :

```bash
itylos send "le mot de passe wifi est Soleil2026"
```

Les guillemets `"..."` sont obligatoires quand votre secret contient des espaces. Si c'est un seul mot sans espace, vous pouvez les omettre :

```bash
itylos send MonMotDePasse123
```

Le CLI vous donne un lien secret. Copiez ce lien et envoyez-le a votre destinataire (par email, SMS, messagerie...). Le secret dure 1 heure par defaut.

### Choisir la duree de vie

Trois durees disponibles. Ajoutez `-d` suivi de la duree :

```bash
itylos send "secret" -d 1h     # dure 1 heure (par defaut si vous ne mettez rien)
itylos send "secret" -d 24h    # dure 24 heures
itylos send "secret" -d 7j     # dure 7 jours
```

Si vous ne mettez pas `-d`, le secret dure 1 heure.

### Envoyer un fichier

Vous pouvez envoyer n'importe quel fichier jusqu'a 8 Mo (PDF, photo, document...). Utilisez `-f` suivi du nom du fichier :

```bash
itylos send -f document.pdf
itylos send -f photo.jpg -d 24h
itylos send "Voici le rapport" -f rapport.pdf -d 7j
```

Vous pouvez ajouter un message texte en plus du fichier (comme dans le dernier exemple). Le fichier est chiffre sur votre machine avant d'etre envoye. Le serveur ne voit que du bruit.

### Proteger avec un mot de passe

Si vous voulez une securite supplementaire, ajoutez `-p` a la fin. Le destinataire devra connaitre le mot de passe pour lire le secret :

```bash
itylos send "code coffre : 4521" -p
```

Le CLI vous demande de taper le mot de passe, puis de le confirmer (vous ne le verrez pas s'afficher, c'est normal, c'est pour la securite).

Conseil : envoyez le lien par un canal et le mot de passe par un autre. Par exemple : le lien par email, le mot de passe par SMS.

Vous pouvez combiner fichier + mot de passe + duree :

```bash
itylos send -f contrat.pdf -d 7j -p
```

## Lire un secret

Quand quelqu'un vous envoie un lien itylos, collez-le dans la commande `read` :

```bash
itylos read https://itylos.com/v/abc123def456#MaCleSecrete
```

Le CLI :
1. Recupere la capsule chiffree depuis le serveur
2. La dechiffre sur votre machine (le serveur ne voit rien)
3. Affiche le contenu
4. Detruit la capsule du serveur
5. Verifie la preuve de destruction

Si la capsule est protegee par mot de passe, le CLI vous le demande automatiquement.

### Le Proof ID

Apres la lecture, le CLI affiche un **Proof ID** :

```
  Proof ID : a3380d6b6895ef22034d54c38f1eaf27
  Envoyez ce proof_id a l'expediteur pour qu'il verifie la destruction :
  itylos verify a3380d6b6895ef22034d54c38f1eaf27
```

Ce Proof ID est la preuve que le secret a ete detruit. Envoyez-le a la personne qui vous a envoye le secret pour qu'elle puisse verifier.

### Ou trouver le Proof ID dans le lien ?

Le lien itylos a cette forme :

```
https://itylos.com/v/abc123def456#MaCleSecrete
                     ^^^^^^^^^^^^^^
                     C'est le secret_id (pas le proof_id)
```

Le **proof_id** est different du secret_id. Il est genere au moment de la destruction et affiche par le CLI apres la lecture. C'est ce proof_id que vous envoyez a l'expediteur.

## Verifier une preuve de destruction

L'expediteur recoit le Proof ID de la part du destinataire. Il le colle dans `verify` :

```bash
itylos verify a3380d6b6895ef22034d54c38f1eaf27
```

Le CLI va chercher la preuve sur le serveur et verifie la signature Ed25519. Si tout est bon :

```
  PREUVE AUTHENTIQUE - la destruction a ete confirmee cryptographiquement par ITYLOS
```

Vous pouvez aussi verifier un fichier de preuve JSON si vous en avez un :

```bash
itylos verify preuve.json
```

## Mettre a jour

Pour passer a la derniere version :

```bash
itylos update
```

Le CLI verifie GitHub Releases et installe automatiquement la nouvelle version.

## Resume des commandes

| Ce que vous voulez faire | Commande | Note |
|---|---|---|
| Envoyer un texte secret | `itylos send "mon secret"` | Guillemets obligatoires si espaces |
| Envoyer un seul mot | `itylos send MonSecret` | Pas besoin de guillemets |
| Envoyer un fichier | `itylos send -f document.pdf` | |
| Choisir la duree (24h) | `itylos send "secret" -d 24h` | 1h, 24h ou 7j |
| Ajouter un mot de passe | `itylos send "secret" -p` | Le CLI demande le mot de passe |
| Fichier + password + 7 jours | `itylos send -f doc.pdf -d 7j -p` | |
| Lire un secret | `itylos read <lien>` | Collez le lien recu |
| Verifier une preuve | `itylos verify <proof_id>` | Collez le Proof ID recu |
| Mettre a jour | `itylos update` | |
| Voir l'aide | `itylos --help` | |
| Voir la version | `itylos --version` | |

## Comment ca marche (en simple)

1. Vous tapez votre secret dans le terminal
2. Il est chiffre sur votre machine avec une cle generee aleatoirement
3. Le secret chiffre (illisible) est envoye au serveur
4. La cle reste dans le lien (apres le `#`) et n'est jamais envoyee au serveur
5. Le destinataire colle le lien, la cle est extraite, le secret est dechiffre sur sa machine
6. Le serveur detruit le secret et genere une preuve signee
7. Personne d'autre n'a pu lire le secret
