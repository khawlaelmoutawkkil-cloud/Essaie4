# Pipeline Scan-to-Plan par étages

## Objectif
Ce dépôt adapte une pipeline existante mono-étage pour traiter automatiquement un nuage complet de bâtiment, détecter les étages, découper le nuage par étage et lancer la même logique aval sur chaque étage.

## Structure générale

- `scripts/step10a_detect_storeys_from_full_cloud.py` : détection verticale des étages à partir du nuage complet.
- `scripts/step10b_split_full_cloud_into_storeys.py` : découpe en sous-nuages par étage et filtrage du bruit extérieur principal.
- `scripts/step11_prepare_full_cloud.py` : préparation d'un sous-nuage d'étage unique.
- `scripts/step12_build_dense_slice_stack.py` à `scripts/step23_export_final_vectors.py` : mêmes étapes aval, avec prise en charge de chemins par étage.
- `run_all_storeys.py` : pilote pour exécuter toute la pipeline sur un nuage complet et chaque étage détecté.

## Environnement recommandé

Activez l'environnement Python indiqué :

```powershell
C:\Users\pc\Desktop\Pipline_PFE\.venv312\Scripts\Activate.ps1
```

Vérifiez que les dépendances suivantes sont disponibles :
- numpy
- scipy
- matplotlib
- open3d
- scikit-image
- shapely
- ezdxf (optionnel pour l'export DXF)

## Schéma des entrées / sorties

| Étape | Entrée | Sortie | Objectif |
|---|---|---|---|
| `step10a` | `data/Nuage.e57` | `outputs/step10a_detect_storeys/vertical_storey_segmentation.json`, `histogram_vertical_annotated.png`, `rapport_step10a.json` | Détecte l'architecture verticale et les plages de z candidate pour chaque étage |
| `step10b` | JSON de `step10a` + nuage complet | `outputs/step10b_split_storeys/storey_XX/` | Découpe par étage, filtre le bruit extérieur principal, conserve la numérotation même si un étage manque |
| `step11` | sous-nuage d'étage `.npy` ou `.ply` | `points_local_full.npy`, `points_local_downsampled.npy`, `metadata_step11.json` | Prépare localement chaque étage |
| `step12` | `step11` | grille de slices denses et métadonnées | Construit la stack verticale |
| `step14` | `step12` | cartes de persistance verticale | Détecte la structure murale verticale |
| `step15` | `step14` | masque structurel des murs | Sélectionne le fond de mur fiable |
| `step18` | `step15`, `step12` | branches du squelette ordonnées | Trace les axes du squelette |
| `step19` | `step18` | axes muraux robustes | Fusionne et nettoie les branches |
| `step20d` | `step19` | axes réparés localement | Répare les coins sans fausses intersections |
| `step21` | `step20d` | polylignes murales finales | Regroupe les axes en polylignes de murs |
| `step22` | `step21` | polylignes topologiquement propres | Nettoie la topologie finale |
| `step23` | `step22` | GeoJSON final, DXF potentiel, rapport | Exporte les vecteurs finaux |

## Mode d'emploi

### Exécution étape par étape

```powershell
python scripts/step10a_detect_storeys_from_full_cloud.py --input-full-cloud data/Nuage.e57 --outdir outputs/step10a_detect_storeys
python scripts/step10b_split_full_cloud_into_storeys.py --storey-json outputs/step10a_detect_storeys/vertical_storey_segmentation.json --input-full-cloud data/Nuage.e57 --outdir outputs/step10b_split_storeys
```

Pour traiter un étage particulier :

```powershell
python scripts/step11_prepare_full_cloud.py --input-file outputs/step10b_split_storeys/storey_00/storey_points_filtered.npy --output-dir outputs/storeys/storey_00/step11_prepare_full_cloud
python scripts/step12_build_dense_slice_stack.py --input-dir outputs/storeys/storey_00/step11_prepare_full_cloud --output-dir outputs/storeys/storey_00/step12_dense_slice_stack
```

Les étapes 14 à 23 acceptent également `--input-dir` / `--output-dir` ou `--input-file` pour être exécutées par étage.

### Exécution complète automatique

```powershell
python run_all_storeys.py --input-full-cloud data/Nuage.e57 --outputs-root outputs --python C:\Users\pc\Desktop\Pipline_PFE\.venv312\Scripts\python.exe
```

Cette commande lance :
1. `step10a_detect_storeys_from_full_cloud.py`
2. `step10b_split_full_cloud_into_storeys.py`
3. traitement de chaque étage valide avec `step11` à `step23`

## Notes importantes

- La logique algorithmique des étapes `step12` à `step23` n'a pas été modifiée : seule la gestion des chemins et l'organisation par étage ont été ajoutées.
- La sortie par étage est conservée dans des dossiers `outputs/step10b_split_storeys/storey_XX/`.
- Chaque étage absent ou non scanné est clairement marqué en `status: missing_or_unscanned` et n'est pas traité jusqu'à la vectorisation finale.
- Le filtrage extérieur est réalisé par étage sur la composante XY la plus importante.
