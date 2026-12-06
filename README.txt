CARNET VOITURE - PWA OCR V3

Mise a jour GitHub Pages : remplacer index.html et sw.js. Les icones et le manifest peuvent rester inchanges, mais ils sont inclus dans le ZIP.

OCR V3 :
- OCR automatique de la photo pour localiser les libelles
- creation de zones distinctes pour total, litres et prix/L
- quatre pretraitements par zone : original, contraste, seuil noir/blanc, inverse
- OCR chiffres uniquement dans chaque zone
- score global par coherence prix/L x litres = total
- selection manuelle tactile de trois rectangles si l'automatique echoue

Ordre de selection manuelle : prix total, volume en litres, prix au litre.
