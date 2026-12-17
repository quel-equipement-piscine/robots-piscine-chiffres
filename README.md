# Robots de piscine : chiffres clés (CSV)

DOI : [10.5281/zenodo.25323072](https://doi.org/10.5281/zenodo.25323072) (toutes versions) · version du 17/12/2026 : [10.5281/zenodo.25323073](https://doi.org/10.5281/zenodo.25323073)

Jeu de données de **31 robots de piscine** suivis par [Quel équipement piscine](https://quel-equipement-piscine.fr) : note sur 10, prix le plus bas relevé chez les marchands suivis et caractéristiques annoncées par les fabricants (surface, autonomie ou cycle, connectivité, ligne d'eau). Une ligne par robot noté.

- Fichier : [`robots-piscine-chiffres.csv`](robots-piscine-chiffres.csv) (CSV UTF-8 sans BOM, séparateur virgule, point décimal, en-tête sur la première ligne, 31 lignes de données)
- Version : `v2026-12-17`
- Date du relevé des prix : **17/12/2026** (colonne `date_releve`)
- Page source, chiffres calculés et méthode : <https://quel-equipement-piscine.fr/robots-piscine/chiffres-cles/>
- Couverture géographique : France (prix en euros TTC chez des marchands qui livrent en France)
- Langue : français
- Licence : [CC BY 4.0](LICENSE), limitée à ce seul fichier (voir plus bas)

## Source et méthode de relevé

Les données sont **compilées et calculées de façon automatisée** à partir de sources publiées :

- les caractéristiques (surface, autonomie ou cycle, connectivité, ligne d'eau) sont celles **annoncées par les fabricants** (fiches et manuels publics) ;
- les prix sont les **prix affichés publiquement** par 3 marchands en ligne suivis (MyPiscine, Piscine Center, Boulanger) à la date du relevé ; la colonne `prix_le_plus_bas_eur` retient le plus bas des prix relevés pour chaque robot, livraison comprise ;
- la note sur 10 est calculée par le site selon une formule publique (voir la [méthodologie](https://quel-equipement-piscine.fr/methodologie/)) à partir des seules caractéristiques publiées.

**Aucun produit n'est testé en main.** La note est un indicateur calculé, pas une mesure ni un avis d'utilisateur. Le classement ne dépend d'aucune commission ; les liens marchands éventuellement affiliés seront signalés.

## Colonnes

| Nom | Type / unité | Valeurs | Définition |
|---|---|---|---|
| `marque` | texte | Aiper, Dolphin, iGarden, Polaris, Wybot, Zodiac (voir le fichier) | Marque du robot. |
| `modele` | texte | | Modèle du robot, tel que nommé sur le site. |
| `type` | texte | `sans fil`, `filaire`, `hydraulique` | Type de robot. |
| `note_sur_10` | nombre, 0 à 10, une décimale | 4.8 à 7.9 dans cette version | Note « caractéristiques » du site (méthode publique). |
| `prix_le_plus_bas_eur` | euro TTC | 169.00 à 1199.00 dans cette version | Prix le plus bas relevé chez les marchands suivis, livraison comprise. |
| `marchand` | texte | `MyPiscine`, `Piscine Center`, `Boulanger` | Marchand qui propose ce prix le plus bas (cité pour identifier la source du prix). |
| `date_releve` | date AAAA-MM-JJ | `2026-12-17` | Date du relevé de ce prix. |
| `en_stock` | oui / non | `oui`, `non` | Disponibilité annoncée par le marchand à la date du relevé. |
| `surface_annoncee_m2` | m², nombre décimal possible | 32 à 200 dans cette version | Surface de bassin annoncée par le fabricant (par exemple `112.5`). Vide si non publiée. |
| `autonomie_ou_cycle_min` | minute, entier | 90 à 360 dans cette version | Autonomie sur batterie (sans fil) ou durée du cycle (filaire, hydraulique) annoncée. Vide si non publiée. |
| `connecte` | texte | `oui`, `non`, `non communiqué` | Robot annoncé connecté (application) par le fabricant. |
| `ligne_d_eau` | oui / non | `oui`, `non` | Nettoyage de la ligne d'eau annoncé par le fabricant. |

Notes de lecture :

- Séparateur décimal : le point. Les prix portent deux décimales.
- Une cellule vide signifie que la donnée n'est pas publiée par le fabricant. Dans cette version, seule `autonomie_ou_cycle_min` contient des cellules vides (6). La valeur `non communiqué` de `connecte` signifie que le fabricant ne précise pas si le robot est connecté.
- Les lignes sont triées par note décroissante.
- `date_releve` est identique pour toutes les lignes de cette version.

## Licence

Ce fichier est diffusé sous licence **Creative Commons Attribution 4.0 International (CC BY 4.0)** : <https://creativecommons.org/licenses/by/4.0/deed.fr>. Le texte officiel de la licence est dans [`LICENSE`](LICENSE).

La licence couvre le fichier et le droit du producteur de la base de données sur ce fichier. Vous pouvez le copier, le redistribuer et l'adapter, y compris à titre commercial, à condition de citer la source, d'indiquer la licence et de signaler les modifications apportées, sans laisser entendre que Quel équipement piscine approuve votre usage. Aucun partage à l'identique n'est exigé.

**Cette licence ne couvre que ce fichier tel que nous le diffusons.** Les autres contenus du site et de sa base (fiches produits, notes détaillées, textes, illustrations, logo) ne sont pas concernés et restent réservés (voir les [mentions légales](https://quel-equipement-piscine.fr/mentions-legales/)). Elle ne donne aucun droit sur les marques, ni sur les contenus des marchands et des fabricants cités dans le fichier.

## Citation recommandée

Forme courte :

> Quel équipement piscine, robots de piscine : chiffres clés, données au 17/12/2026, https://quel-equipement-piscine.fr/robots-piscine/chiffres-cles/

Forme bibliographique :

> Quel équipement piscine (2026). *Robots de piscine : chiffres clés* [jeu de données, CSV], version v2026-12-17. https://quel-equipement-piscine.fr/robots-piscine/chiffres-cles/

Les métadonnées de citation lisibles par machine sont dans [`CITATION.cff`](CITATION.cff) (bouton « Cite this repository »). Le DOI sera ajouté ici après attribution par Zenodo.

## Limites

- Les prix sont ceux des marchands suivis **à la date du relevé**, pas un prix de marché : ils ont pu changer depuis, et le stock aussi.
- Seuls 3 marchands sont suivis ; le prix le plus bas du fichier n'est pas forcément le plus bas du marché.
- Les caractéristiques sont celles annoncées par les fabricants et les marchands. Aucun robot n'est testé en main.
- `note_sur_10` est un indicateur calculé sur des caractéristiques publiées ; elle ne mesure ni la qualité réelle ni la satisfaction des utilisateurs.
- `autonomie_ou_cycle_min` regroupe deux notions (autonomie sur batterie, durée de cycle) : à garder en tête avant de comparer les types entre eux.
- Le périmètre est celui des robots notés par le site : ce n'est pas un recensement exhaustif du marché.
- Les marques et noms de produits appartiennent à leurs titulaires ; ils sont cités uniquement pour désigner les produits comparés.
- Le fichier est fourni tel quel, sans garantie d'exactitude ni d'exhaustivité, comme le prévoit la licence.
- Le fichier est un relevé daté (`date_releve`), pas une offre en cours ni un prix contractuel.
- Le fichier ne contient aucune donnée personnelle.

## Mises à jour et versions

Le fichier du site est recalculé à chaque mise à jour. Chaque version publiée ici correspond à une date de relevé et à une release GitHub nommée `v<AAAA-MM-JJ>`, archivée sur Zenodo. Merci de citer la version et la date utilisées.

## Contact

Quel équipement piscine, contact@quel-equipement-piscine.fr. Pour signaler une erreur, indiquez le modèle et la valeur concernée. Un marchand ou un fabricant peut demander le retrait ou la rectification d'une ligne par simple message : les versions suivantes du fichier en tiendront compte.

---

## English summary

**Pool cleaning robots: key figures (CSV).** A dataset of 31 robotic pool cleaners tracked by *Quel équipement piscine*, a French comparison site: a score out of 10 computed by a public formula, the lowest price observed at three French online retailers (MyPiscine, Piscine Center, Boulanger) on 17 December 2026, and manufacturer-announced specifications (pool surface in m², battery life or cycle length in minutes, app connectivity, waterline cleaning). One row per robot. Prices are in euros including VAT, for France.

- File: `robots-piscine-chiffres.csv` (UTF-8, comma-separated, decimal point, header row). Column names and values are in French; see the table above.
- Method: data are compiled and computed automatically from publicly available sources. No product is tested hands-on. The score is a computed indicator, not a measurement or a user review.
- Limits: prices are snapshots from the observation date, not market prices; only three retailers are followed; the file is not an exhaustive market survey.
- License: [CC BY 4.0](LICENSE), applying **only to this file**. The rest of the site and its database remains reserved. The license grants no rights over trademarks or retailers' and manufacturers' content.
- Cite as: *Quel équipement piscine, robots de piscine : chiffres clés, data as of 2026-12-17, https://quel-equipement-piscine.fr/robots-piscine/chiffres-cles/*
- Contact: contact@quel-equipement-piscine.fr
