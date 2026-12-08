# RIDENOVA R1

RIDENOVA R1 est un projet de tableau de bord pour moto autour d’un boîtier ESP32-S3. Il réunit l’affichage des instruments, la navigation GPS et les données de mouvement. Les données moteur dépendent du véhicule, de son protocole et de l’interface de diagnostic. Le projet se construit avec les retours des personnes qui testent le matériel et proposent de nouveaux tableaux de bord.

[Site RIDENOVA R1](https://ridenova-r1.com/) · [Téléchargements publics](https://ridenova-r1.com/#telechargements) · [Soutenir le projet via PayPal](https://www.paypal.com/donate/?hosted_button_id=H6K7V4395QV5E)

## Comment fonctionne le boîtier

Le premier modèle documenté utilise la **Waveshare ESP32-S3-Touch-LCD-2.8B** avec écran 2,8 pouces et centrale inertielle QMI8658. Un GPS externe fournit la position au firmware. Le microcontrôleur lit les capteurs et affiche les pages de bord. Le R1 peut utiliser une interface OBD Wi-Fi compatible pour récupérer les données que la moto rend accessibles.

Le projet propose des boîtiers préprogrammés sur demande. Pour un faisceau, indiquez la marque, le modèle, l’année, la motorisation et, si vous l’avez, la référence du connecteur ou du calculateur. Un montage filaire dépend du schéma électrique propre à la machine.

## Télécharger et installer

[Voir la première publication et ses fichiers](https://github.com/artresinedeco-pixel/RIDENOVA-R1/releases/tag/v1.0.0) · [Télécharger le dossier complet](https://github.com/artresinedeco-pixel/RIDENOVA-R1/releases/download/v1.0.0/RIDENOVA-R1-dossier-GitHub.zip)

| Fichier | Usage |
| --- | --- |
| [Firmware 1.0.0](https://github.com/artresinedeco-pixel/RIDENOVA-R1/releases/download/v1.0.0/RIDENOVA_R1_1.0.0.bin) | Image applicative déjà distribuée sur le site RIDENOVA, pour le boîtier R1 2.8B documenté |
| [Firmware 2.8.1](https://github.com/artresinedeco-pixel/RIDENOVA-R1/releases/download/v1.0.0/RIDENOVA_R1_2.8.1.bin) | Version historique conservée comme référence |
| [Empreintes SHA-256](firmware/SHA256SUMS.txt) | Vérification de l’intégrité après téléchargement |
| [Sources historiques du boîtier](https://github.com/artresinedeco-pixel/RIDENOVA-R1/releases/download/v1.0.0/RIDENOVA-R1-dossier-GitHub.zip) | Base RAILCOR pour Waveshare 2.8B, avec son script de compilation et les dépendances d’origine |
| [Guides et câblage](docs/DEMARRAGE.md) | Notices, fiche de demande et études de câblage |
| [Tableaux de bord](dashboards/README.md) | Fichiers MHD et sources d’édition pour Moto Hub Studio |

Les numéros de version ci-dessus sont ceux des fichiers d’origine. Les sources historiques correspondent à une autre révision que les BIN publiés. Le guide de démarrage indique comment identifier la carte et vérifier la mise à jour avant écriture.

L’application compagnon iPhone et Android est distribuée séparément de ce dépôt. Retrouvez les annonces de disponibilité sur le [site RIDENOVA](https://ridenova-r1.com/#logiciels).

## Les projets RIDENOVA SOS

- [SOS V2 Connect](https://github.com/ridenova-r1/RIDENOVA-SOS#pcb-et-int%C3%A9rieur-du-bo%C3%AEtier) · détecteur avec M5StickC PLUS, vues du boîtier, matériel et firmware de banc.
- [Notice SOS V2 et demande de PCB](https://github.com/ridenova-r1/RIDENOVA-SOS/blob/main/NOTICE-MONTAGE-RIDENOVA-SOS-V2.md) · montage, fournisseurs et prise de contact RIDENOVA R1.
- [SOS PRO 4G](https://github.com/ridenova-r1/RIDENOVA-SOS-4G) · architecture autonome en simulation, boîtier et intégration du modem en préparation.

<!-- Provenance : RIDENOVA R1 · Philippe Rancillac · documentation SOS -->

## Contribuer

Pour signaler un problème, indiquez la référence de la carte, le fichier firmware et sa version, puis les étapes pour reproduire le problème. Pour proposer un tableau de bord, joignez un aperçu, renseignez le format d’écran et précisez l’origine des images utilisées. Les propositions de faisceau doivent renvoyer au schéma constructeur et indiquer les essais réalisés.

Le firmware RIDENOVA R1 est soumis aux conditions du fichier [LICENCE.md](LICENCE.md) : usage personnel et non commercial, vente soumise à l’accord préalable du fondateur. Les dépendances tierces gardent leurs propres licences et mentions d’origine.

## Soutenir le projet

Les dons sont volontaires. Ils contribuent aux prototypes, aux essais sur le matériel et à la documentation.

[**Faire un don via PayPal**](https://www.paypal.com/donate/?hosted_button_id=H6K7V4395QV5E)
