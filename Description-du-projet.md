# Fonctionnalités de l'application

Le programme est un sniffer réseau qui met à disposition les paquets capturés via un serveur ftp.
Il dispose d'une interface permettant de sélectionner une fenêtre temporelle. le paquet est ensuite mise à disposition sur un serveur ftp sous forme d'un fichier pcap.

Dans un second temps un programme transformant ce fichier pcap en COMTRADE sera développé.

## limitations actuelles

-une seule requête à la fois (alors que l'application en autorise plusieurs)
-un message d'erreur est renvoyé par l'application (problème POST fichier non supporté) alors que le fichier pcap a bien été créé. 

## Schémas

[Schémas](https://drive.google.com/file/d/1U780cBKay0g2jNY0L636YluKDFLbIYTa/view?usp=sharing)
[r](https://www.draw.io/embed2.js?&fetch=https%3A%2F%2Fdrive.google.com%2Fuc%3Fid%3D1U780cBKay0g2jNY0L636YluKDFLbIYTa%26export%3Ddownload)
<script type="text/javascript" src="https://www.draw.io/embed2.js?&fetch=https%3A%2F%2Fdrive.google.com%2Fuc%3Fid%3D1U780cBKay0g2jNY0L636YluKDFLbIYTa%26export%3Ddownload"></script>