# 🎭 Module 11 : Social-Engineer Toolkit (SET)

Ce document explique simplement comment fonctionne l'outil **SET (Social-Engineer Toolkit)**. C'est un logiciel utilisé par les experts en cybersécurité pour tester la vigilance des employés face aux pièges et aux arnaques sur Internet (l'ingénierie sociale).

## Qu'est-ce que SET ?

**SET (Social-Engineer Toolkit)** est un outil gratuit et open-source créé spécialement pour faire des tests d'**ingénierie sociale**.

> 💡 **C'est quoi l'ingénierie sociale ?**
> Au lieu de pirater un ordinateur avec du code complexe, le pirate manipule la psychologie des humains (la peur, la curiosité, l'urgence) pour qu'ils donnent eux-mêmes leurs mots de passe ou cliquent sur un lien piégé.

### À quoi sert SET ?

* **Automatiser les pièges :** Il permet de créer très facilement de faux e-mails (phishing) ou de faux sites web.

* **Tester la sécurité humaine :** Il est fait pour les **pentesters** (les gentils pirates) et les formateurs qui veulent entraîner les employés d'une entreprise à repérer les arnaques.

⚠️ Règle d'or : On ne doit l'utiliser **que si on a une autorisation officielle**.

## Architecture et modules principaux

SET est très facile à utiliser, même si on n'est pas un grand expert en programmation.

### Comment il fonctionne :

* **Une interface en ligne de commande (CLI) guidée :** c'est très simple l'outil affiche un menu avec des chiffres (1, 2, 3...) et vous tapez juste le numéro de ce que vous voulez faire.

* **Connexion avec Metasploit :** SET travaille main dans la main avec un autre outil célèbre appelé *Metasploit*. Cela permet de créer des petits programmes cachés (des *payloads*) pour prendre le contrôle d'un ordinateur à distance.

* **Des modèles tout prêts (Templates) :** Il contient déjà de fausses pages de connexion (comme Google, Facebook, etc.) ou permet de copier n'importe quel site web en quelques secondes.

### Les 4 modules principaux :

**Website Attack Vectors :** Pour piéger les gens via un faux site web.

**Mass Mailer :** Pour envoyer un faux e-mail à beaucoup de personnes en même temps.

**Spear-Phishing :** Pour envoyer un faux e-mail très personnalisé à une seule personne précise (par exemple le directeur financier).

**Infectious Media Generator :** Pour préparer des clés USB piégées.

## Installation et démarrage sous Kali Linux

SET est déjà installé par défaut sur **Kali Linux** (le système d'exploitation des experts en sécurité).

### Si jamais il n'est pas installé :

Vous pouvez le télécharger depuis Internet et installer les fichiers nécessaires avec ces commandes dans le terminal :

```bash
# Télécharger l'outil depuis GitHub
git clone https://github.com/trustedsec/social-engineer-toolkit

# Mettre à jour le système et installer les outils Python nécessaires
sudo apt update && sudo apt install python3-requests -y
```

### Comment démarrer SET :

Pour lancer l'outil, ouvrez votre terminal et tapez :

```bash
sudo setoolkit
```

*(Note : Il faut écrire `sudo` car l'outil a besoin des droits administrateur pour créer de faux serveurs web).*

### 🛡️ Précaution importante :

Faites toujours vos tests dans un **laboratoire isolé**. Utilisez des **machines virtuelles (VM)** sur un réseau privé qui n'est pas connecté au vrai Internet, pour ne pas attaquer de vraies personnes par erreur.

## Démonstration : Website Attack Vectors (Clonage de site)

C'est la technique la plus connue de SET. Elle permet de voler des identifiants (on appelle ça le **Credential Harvesting**).

### Comment ça marche ?

1. **Clonage de site web (Site Cloner) :** Vous donnez à SET l'adresse d'un vrai site (par exemple la page de connexion de votre entreprise). SET va copier tout le code HTML et les images pour créer une copie parfaite sur votre ordinateur.

2. **Le piège :** Vous envoyez le lien de votre faux site à la victime. Elle voit exactement la même page que d'habitude, donc elle a confiance. Elle tape son nom d'utilisateur et son mot de passe.

3. **La récupération (Harvesting) :** Dès qu'elle clique sur "Connexion", SET enregistre son mot de passe dans votre terminal et la redirige vers le vrai site pour qu'elle ne se doute de rien.

## Mass Mailer, Spear-Phishing et Clés USB

### 📧 Mass Mailer & Spear-Phishing (Les attaques par e-mail)

* **Mass Mailer (Envoi en masse) :** Permet d'envoyer le même e-mail piège à une grande liste d'adresses e-mail. En laboratoire, on utilise un faux serveur d'envoi (un serveur SMTP local).

* **Spear-Phishing (Harponnage) :** Ici, on vise une personne précise. On fait des recherches sur elle (sur LinkedIn par exemple) et on écrit un e-mail très crédible rien que pour elle, avec un fichier joint piégé (un faux PDF ou un faux fichier Word).

> **🧪 Exercice pratique en laboratoire :**
> 1. Choisir un modèle d'e-mail (template) dans SET.
> 2. Ajouter le lien vers votre faux site cloné (le payload link).
> 3. Envoyer cet e-mail uniquement vers l'adresse de votre machine virtuelle (VM) de test pour voir comment il apparaît.

### 💾 Infectious Media Generator (Les clés USB piégées)

* **Le principe :** Ce module permet de créer des fichiers à mettre sur une clé USB ou un CD. Dès que quelqu'un branche la clé USB sur son ordinateur, le programme piégé démarre tout seul (grâce à une fonction appelée *Autorun*).

## Contre-mesures et prévention (Comment se protéger ?)

Pour empêcher les pirates d'utiliser SET contre une entreprise, il faut combiner la formation humaine et des outils techniques :

* **Sensibiliser et former les employés :** C'est la meilleure défense. Il faut apprendre aux gens à vérifier l'adresse e-mail de l'expéditeur, à ne pas cliquer dans l'urgence et à vérifier l'adresse (URL) dans la barre du navigateur avant de taper un mot de passe.

* **Activer l'authentification forte (MFA / 2FA) :** Même si un employé se fait piéger et donne son mot de passe sur un faux site cloné, le pirate ne pourra pas entrer sur le vrai compte s'il n'a pas le code envoyé par SMS ou sur l'application mobile de l'employé.

* **Protéger la boîte e-mail (SPF, DKIM, DMARC) :** Ce sont des réglages techniques sur les serveurs e-mails. Ils permettent de vérifier que l'e-mail vient bien de la vraie entreprise et pas d'un pirate qui imite son adresse.

## ⚖️ Aspects légaux et éthiques

SET est un outil très puissant. Si vous l'utilisez mal, vous pouvez aller en prison ou payer de très grosses amendes. Voici les règles obligatoires :

**Toujours avoir une autorisation écrite :** Avant de lancer le moindre test, le client doit signer un document officiel qui vous donne le droit de faire ce test.

**Respecter le périmètre (le Scope) :** Si vous avez le droit de tester uniquement le service comptabilité, ne testez pas le service des ressources humaines.

**Protéger les données privées :** Si vous récupérez de vrais mots de passe pendant le test, vous devez les garder secrets, ne jamais les utiliser pour fouiller dans les fichiers des gens, et les supprimer à la fin de votre mission.

**Documenter et expliquer (Divulgation responsable) :** Notez tout ce que vous faites pour pouvoir expliquer au client comment il s'est fait piéger et comment il peut réparer la faille.

## 📚 Ressources utiles

Pour aller plus loin et s'entraîner légalement :

* **Code officiel de SET sur GitHub :** `https://github.com/trustedsec/social-engineer-toolkit`

* **Documentation de Kali Linux :** Rechercher *"Kali Linux SEToolkit documentation"* pour voir tous les menus détaillés.