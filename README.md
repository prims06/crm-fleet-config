# crm-fleet-config
Configs flotte signees (Ed25519) du CRM multi-client
# Ressources Fleet

Les configurations signées restent dans `clients/<slug>/config.json` et
`config.json.sig`. Les images et modèles récents résident dans les dossiers
`assets/` et `templates/` du même client. Le manifeste signé référence chaque
fichier par `path`, `sha256`, `size` et `mime`. Le poste vérifie les octets avant
de les conserver dans son cache local et réutilise les fichiers inchangés hors ligne.

Ne jamais modifier un manifeste publié sans le re-signer. Publier le manifeste,
sa signature et les nouveaux fichiers en un commit unique. Ne pas effacer les
anciens fichiers encore référencés par des configurations ou packs installés.
