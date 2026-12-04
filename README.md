# photos/

Vignettes des props prises par le studio photo (`/lsc_photos`, staff) : `<modèle>.webp`,
256 × 192, fond transparent. Ce dossier n'est pas envoyé aux joueurs.

Les publier sur GitHub : `python tools/props/push_photos.py --repo <clone local du dépôt>`,
puis `Config.Editor.PropImages` (config.lua) pointe sur le dépôt.

`_failed.txt` : modèles qui n'ont pas pu être photographiés, avec la raison (sautés ensuite ;
`/lsc_photos retry` pour les refaire, `/lsc_photos all` pour tout refaire).
