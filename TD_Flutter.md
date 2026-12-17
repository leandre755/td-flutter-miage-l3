# TD Flutter — Application Boutique

## Informations académiques

- **Filière :** MIAGE — Licence 3
- **Étudiants :**
  - `ALLE CHRIST LEANDRE N'TAMON`
  - `Koffi Ama Kacoubla Sophia Carene`

---

## Structure du projet (`lib/`)

```text
lib/
├── main.dart
├── controllers/
│   ├── favoris_controller.dart
│   ├── panier_controller.dart
│   └── product_controller.dart
├── models/
│   ├── ligne_panier.dart
│   └── product.dart
├── screens/
│   ├── detail_screen.dart
│   ├── panier_screen.dart
│   └── product_list_screen.dart
├── services/
│   └── product_api.dart
└── widgets/
    ├── carte_produit.dart
    └── ecran_erreur.dart
```

---

## Modules implémentés

- **`lib/main.dart`** : point d'entrée de l'application (`BoutiqueApp`) configurant `MaterialApp` et affichant `ProductListScreen`.
- **`lib/models/product.dart`** : modèle `Product` (`id`, `title`, `price`, `category`, `image`, `rate`) avec la fabrique `Product.fromJson` adaptée au format de FakeStoreAPI.
- **`lib/services/product_api.dart`** : service HTTP `ProductApi` interrogeant `https://fakestoreapi.com/products` avec un délai maximal de `10` secondes et injection optionnelle de `http.Client`.
- **`lib/screens/product_list_screen.dart`** : écran principal `ProductListScreen` chargeant la liste des produits via `FutureBuilder` et affichant un `ListView.builder` avec titre et prix.

## Fichiers squelettes à compléter

- **Contrôleurs :** `favoris_controller.dart`, `panier_controller.dart`, `product_controller.dart`
- **Modèles :** `ligne_panier.dart`
- **Écrans :** `detail_screen.dart`, `panier_screen.dart`
- **Widgets :** `carte_produit.dart`, `ecran_erreur.dart`
