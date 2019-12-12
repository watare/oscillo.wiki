# Fonctionnalités de l'application

Le programme est un sniffer réseau qui met à disposition les paquets capturés via un serveur ftp.
Il dispose d'une interface permettant de sélectionner une fenêtre temporelle. le paquet est ensuite mise à disposition sur un serveur ftp sous forme d'un fichier pcap.

Dans un second temps un programme transformant ce fichier pcap en COMTRADE sera développé.

## limitations actuelles

-une seule requête à la fois (alors que l'application en autorise plusieurs)
-un message d'erreur est renvoyé par l'application (problème POST fichier non supporté) alors que le fichier pcap a bien été créé. 

## Schémas

[Schémas](https://drive.google.com/file/d/1U780cBKay0g2jNY0L636YluKDFLbIYTa/view?usp=sharing)

<div class="mxgraph" style="max-width:100%;border:1px solid transparent;" data-mxgraph="{&quot;highlight&quot;:&quot;#0000ff&quot;,&quot;nav&quot;:true,&quot;resize&quot;:true,&quot;page&quot;:1,&quot;toolbar&quot;:&quot;pages zoom layers lightbox&quot;,&quot;edit&quot;:&quot;_blank&quot;,&quot;url&quot;:&quot;https://drive.google.com/uc?id=1U780cBKay0g2jNY0L636YluKDFLbIYTa&amp;export=download&quot;}"></div>
<script type="text/javascript" src="https://www.draw.io/embed2.js?&fetch=https%3A%2F%2Fdrive.google.com%2Fuc%3Fid%3D1U780cBKay0g2jNY0L636YluKDFLbIYTa%26export%3Ddownload"></script>