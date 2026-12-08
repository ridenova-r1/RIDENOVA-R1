# Démarrage du RIDENOVA R1

## Carte et fichiers

Identifiez la carte à partir de la référence imprimée ou de la fiche du vendeur. Les fichiers de cette livraison concernent le R1 basé sur la [Waveshare ESP32-S3-Touch-LCD-2.8B](https://docs.waveshare.com/ESP32-S3-Touch-LCD-2.8B), sous réserve du partitionnement utilisé par le boîtier. Les futurs modèles Square et Round auront leurs propres fichiers lorsqu’ils seront validés.

## Boîtier déjà préprogrammé

1. Vérifiez la référence de la carte et l’alimentation indiquées pour votre boîtier.
2. Faites le premier démarrage à l’arrêt. Vérifiez l’écran, le tactile et le GPS à ciel ouvert.
3. Vérifiez les données moteur séparément avec l’interface et le câble adaptés à votre moto.
4. Sauvegardez vos trajets et paramètres avant une mise à jour. Pour les tableaux de bord Moto Hub Studio, voir le [guide des MHD](../dashboards/README.md).

## Mise à jour du firmware

1. Téléchargez le BIN correspondant au matériel. Le BIN 1.0.0 fourni est une image de mise à jour applicative. Une carte vierge demande les fichiers et la procédure de flash complets de sa révision.
2. Comparez le fichier aux [empreintes SHA-256](../firmware/SHA256SUMS.txt). Sous Windows, utilisez PowerShell.

   ```powershell
   Get-FileHash .\RIDENOVA_R1_1.0.0.bin -Algorithm SHA256
   ```

3. Utilisez la procédure de mise à jour prévue pour votre boîtier avec une alimentation stable. Le schéma de partitions et l’adresse d’écriture doivent correspondre à la version installée.
4. Après le redémarrage, vérifiez l’écran, le GPS et les réglages à l’arrêt avant de remettre le boîtier en service.

Pour compiler les sources historiques, lisez le [guide de compilation d’origine, inclus dans le dossier complet](https://github.com/artresinedeco-pixel/RIDENOVA-R1/releases/download/v1.0.0/RIDENOVA-R1-dossier-GitHub.zip). Son résultat correspond à la révision de ces sources.

