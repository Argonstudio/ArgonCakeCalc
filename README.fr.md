# ArgonCakeCalc

[English](README.md) · [Русский](README.ru.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Norsk bokmål](README.nb.md) · [Español](README.es.md) · [Italiano](README.it.md) · [简体中文](README.zh.md) · [日本語](README.ja.md)

**Connaissez votre coût réel avant d’annoncer un prix au client.**

> **Démo en ligne :** [ArgonCakeCalc](https://argonstudio.github.io/ArgonCakeCalc/)
> **Paiement de la licence :** [Lava.top](https://app.lava.top/products/fb5da3ad-1643-4d75-94ee-6698831ec056)

ArgonCakeCalc est un outil de calcul des coûts destiné aux pâtissiers et aux professionnels de la confection de gâteaux. Créez des recettes, gérez des listes d’ingrédients et de fournitures, composez des produits finis — y compris des gâteaux à plusieurs étages avec visualisation — et calculez les coûts et les bénéfices. Les recettes et les produits peuvent être exportés au format PDF.

Vous choisissez le montant de la licence. Le prix minimum d’une licence perpétuelle est de **5 USD**. Vous pouvez télécharger et tester gratuitement l’application complète avant de payer. Consultez la section [Licence, essai et paiement](#licence-essai-et-paiement).

Aucune inscription, aucun abonnement ni aucune base de données dans le cloud ne sont nécessaires. Vos recettes et vos prix restent dans le navigateur, sur votre appareil. L’application fonctionne localement, sans installation ni connexion Internet.

## Démarrage rapide

L’application est fournie sous la forme d’un seul fichier HTML. Aucune installation n’est nécessaire.

1. Ouvrez le [dépôt GitHub d’ArgonCakeCalc](https://github.com/Argonstudio/ArgonCakeCalc) et accédez au fichier [`ArgonCakeCalc.html`](ArgonCakeCalc.html).
2. Sur la page du fichier, cliquez sur l’icône de téléchargement (**Download raw file**) et enregistrez le fichier dans un dossier où vous le conserverez.
3. Ouvrez le fichier enregistré dans un navigateur récent sur votre ordinateur, tablette ou smartphone.

Le fichier contient l’application, toutes les traductions de l’interface, les styles et les polices utilisées pour les PDF. Après le téléchargement, il peut fonctionner sans connexion Internet.

Vous préférez ne rien télécharger ? Ouvrez le [site ArgonCakeCalc](https://argonstudio.github.io/ArgonCakeCalc/shop/). Avec une adresse HTTPS stable, l’application peut également se préparer à fonctionner hors ligne après le premier chargement.

L’interface s’ouvre en anglais. Vous pouvez choisir directement dans l’application le russe, le français, l’allemand, le norvégien bokmål, l’espagnol, l’italien, le chinois simplifié ou le japonais.

Pour les développeurs : l’application peut être modifiée et reconstruite. Consultez [DEVELOPMENT.md](DEVELOPMENT.md) (en anglais uniquement). Un assistant de programmation IA peut aider à explorer le code et à effectuer des modifications.

> [!WARNING]
> **Vos données sont stockées dans le navigateur, et non dans le fichier HTML.** Si vous déplacez ou renommez le fichier, changez de navigateur, effacez les données du navigateur ou utilisez la navigation privée, vous risquez de perdre l’accès à vos recettes et à vos prix. Conservez le fichier au même endroit, ouvrez-le toujours dans le même navigateur et exportez régulièrement une sauvegarde JSON.

## Fonctions de l’application

- **Matières et fournitures.** Gérez un catalogue d’ingrédients, de décorations, d’emballages et de consommables. Indiquez le prix et la quantité du conditionnement, l’unité, la catégorie et, si nécessaire, la densité. Les grammes, kilogrammes, millilitres et litres sont pris en charge. La conversion entre masse et volume n’est effectuée que si la densité est connue ; les pièces ne sont jamais converties automatiquement en poids.
- **Recettes et composants.** Créez des recettes avec rendement, pertes, instructions et ingrédients. Un composant peut être une matière ou une autre recette. Les recettes imbriquées sont décomposées en matières premières et les composants identiques sont regroupés dans une liste d’achats. Les recettes et produits dépendants sont recalculés lorsque le prix d’une matière change.
- **Créateur de produits.** Composez un produit avec des couches de gâteau, garnitures, crèmes, sirops, glaçages, décorations et emballages. Enregistrez les produits, dupliquez-les comme modèles et comparez plusieurs prix de vente.
- **Coût complet.** Ajoutez la main-d’œuvre, l’électricité, la livraison, l’emballage, les autres dépenses et une réserve pour les pertes. Définissez une majoration, une marge cible et, si nécessaire, un bénéfice minimum. Seule la quantité réellement utilisée d’un conditionnement entre dans le coût.
- **Mise à l’échelle.** Recalculez une recette selon le rendement souhaité ou le diamètre et la hauteur d’un gâteau rond. Chaque ingrédient peut être ajusté proportionnellement, selon la surface, conservé fixe ou arrondi à des pièces entières. La géométrie du gâteau n’est qu’une estimation auxiliaire, pas un calcul d’ingénierie de résistance ou de sécurité alimentaire.
- **PDF, liste d’achats et sauvegarde.** Exportez un PDF avec les ingrédients, les matières premières, les instructions, le coût, le prix conseillé et les dimensions. Téléchargez une liste d’achats et enregistrez une sauvegarde JSON complète.

## Votre premier calcul

Au premier lancement, vous pouvez commencer avec un espace de travail vide ou charger une démonstration fictive. Les prix de la démo sont des exemples et ne reflètent pas les prix réels du marché.

1. Ajoutez les prix d’achat que vous payez réellement.
2. Créez une recette et indiquez son rendement et ses pertes.
3. Composez un produit et définissez ses dimensions ou le nombre de portions.
4. Ajoutez la main-d’œuvre, l’électricité, l’emballage et les autres dépenses.
5. Comparez le prix de vente calculé selon la majoration et selon la marge cible.
6. Exportez un PDF et une liste d’achats, puis enregistrez une sauvegarde JSON.

## Calcul des prix

- Rendement après pertes = rendement saisi × pourcentage restant après les pertes.
- Prix avec majoration = coût complet × (1 + taux de majoration % ÷ 100).
- Prix selon la marge cible = coût complet ÷ (1 − marge % ÷ 100).
- Le prix conseillé est arrondi à la hausse selon la précision de la devise sélectionnée.
- Les résultats intermédiaires ne sont pas arrondis à l’avance.
- Les recettes imbriquées sont décomposées en quantités de matières premières.
- Dans la liste d’achats, les conditionnements sont arrondis à l’unité supérieure ; dans le coût, seule la fraction réellement utilisée est comptabilisée.
- Le choix d’une devise ne modifie que son symbole et sa précision. Aucune conversion au taux de change n’est effectuée.

Les formules et les hypothèses sont décrites dans les [règles de calcul](docs/CALCULATIONS.md).

## Vos données et vos sauvegardes

Les matières, recettes, produits et paramètres sont stockés dans IndexedDB du navigateur, séparément pour chaque adresse de site ou emplacement de fichier. La langue de l’interface est enregistrée dans un petit paramètre local. Il n’y a ni compte, ni analytique, ni synchronisation cachée dans le cloud, ni base de recettes sur un serveur. Aucune donnée n’est envoyée sans action de votre part.

Exportez régulièrement des sauvegardes JSON, et faites-le impérativement avant de déplacer ou de renommer le fichier HTML. L’effacement des données du navigateur, la navigation privée, le changement d’adresse du site, le déplacement du fichier ou la perte de l’appareil peuvent rendre la base locale inaccessible. Pour une utilisation régulière, une adresse HTTPS stable est plus fiable. Le stockage persistant du navigateur ne remplace pas une sauvegarde.

## Limitations

Les PDF sont générés sur votre appareil, sans fenêtre d’impression et sans envoi à un serveur. Le latin, le cyrillique, le chinois et le japonais sont pris en charge. Les polices chinoises et japonaises augmentent la taille du fichier de l’application. Les emoji non pris en charge et les caractères rares peuvent apparaître sous la forme `?` dans les PDF.

L’application ne comprend pas de gestion des stocks, de module fiscal, de conversion des devises, de gestion des commandes, de comptes cloud, de synchronisation entre appareils ni de calcul technique de la sécurité structurelle d’un gâteau. Vérifiez vous-même les résultats avant de les utiliser en production ou de communiquer un prix à un client.

## Licence, essai et paiement

ArgonCakeCalc est distribué sous la **ArgonCakeCalc Commercial Source-Available License, version 1.1**. Le code source est accessible au public pour consultation, mais sa visibilité publique n’autorise pas la redistribution, le transfert ni la publication de versions modifiées destinées à des tiers. Vous pouvez modifier l’application pour votre usage personnel.

Avant de payer, vous pouvez télécharger et utiliser gratuitement l’application complète pendant **un (1) mois** afin d’évaluer ses fonctions et son adéquation à vos besoins. L’application est disponible immédiatement ; aucune clé d’activation ni validation de compte n’est nécessaire.

Après le paiement réussi, la licence non exclusive est réputée accordée immédiatement. Vous choisissez le montant de la licence, à partir de **5 USD**. Le prestataire de paiement peut afficher le montant dans une autre devise : vérifiez le montant affiché avant de confirmer le paiement.

Le montant choisi est considéré comme intentionnel et n’est pas remboursé simplement parce que vous changez d’avis ou cessez d’utiliser l’application. Après l’octroi de la licence, un remboursement n’est envisagé qu’en cas de débit en double, d’erreur technique du système de paiement ou dans tout autre cas expressément prévu par la loi applicable. Envoyez votre demande à `voit.ne@gmail.com` en indiquant la date du paiement, le montant, l’adresse e-mail du payeur et la référence de paiement fournie par Lava.top.

L’application est fournie **« EN L’ÉTAT » (AS IS)**. Le développeur ne garantit pas qu’elle répondra à des attentes particulières, à des processus métier ou à l’usage envisagé par l’utilisateur et, dans toute la mesure autorisée par la loi, n’est pas responsable des dommages causés à une activité, au chiffre d’affaires, aux bénéfices, aux données, à la réputation ou aux opérations. Il appartient à l’utilisateur de vérifier l’application et de décider si elle convient à ses besoins.

Consultez [LICENSE](LICENSE), [NOTICE](NOTICE), [ADDITIONAL_TERMS.md](ADDITIONAL_TERMS.md) et les [licences des composants tiers](THIRD_PARTY.md).

## Vendeur et assistance

- **Vendeur / titulaire des droits :** Ivan Voitkov
- **Produit logiciel :** ArgonCakeCalc
- **Objet du paiement :** octroi d’un droit non exclusif d’utilisation du logiciel sous licence commerciale
- **Assistance et demandes :** `voit.ne@gmail.com`
- **Page de paiement :** [Lava.top](https://app.lava.top/products/fb5da3ad-1643-4d75-94ee-6698831ec056)
- **Site du service :** https://argonstudio.github.io/ArgonCakeCalc/shop/

Le paiement constitue une redevance de licence et non un don. La page de paiement est hébergée par Lava.top ; les conditions complètes figurent dans [LICENSE](LICENSE).

## Auteur

**Ivan Voitkov** · [site de l’auteur](https://argon-studio.ru/) · [GitHub](https://github.com/Argonstudio) · [dépôt du projet](https://github.com/Argonstudio/ArgonCakeCalc)

ChatGPT (OpenAI) est coauteur. Je remercie les développeurs de cet outil remarquable.
