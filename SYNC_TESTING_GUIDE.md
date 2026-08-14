# End-to-End Sync Testing Guide

## Prérequis

1. **Supabase**: Créer un compte sur [supabase.com](https://supabase.com) et créer un nouveau projet
2. **Tables SQL**: Exécuter le script SQL ci-dessous dans l'éditeur SQL Supabase
3. **Deux appareils**: Windows PC + Android (ou deux appareils Android)

## Script SQL Supabase

```sql
-- Créer les tables pour la synchronisation

CREATE TABLE cycles (
  id bigint PRIMARY KEY,
  year_month text NOT NULL,
  starting_balance double precision DEFAULT 0,
  is_closed boolean DEFAULT false,
  closed_at timestamptz,
  updated_at timestamptz DEFAULT now(),
  sync_id text DEFAULT ''
);

CREATE TABLE expenses (
  id bigint PRIMARY KEY,
  cycle_id bigint NOT NULL,
  person text NOT NULL,
  motif text NOT NULL,
  amount double precision NOT NULL,
  obs text DEFAULT '',
  receipt_image_path text,
  created_at timestamptz DEFAULT now(),
  updated_at timestamptz DEFAULT now(),
  sync_id text DEFAULT ''
);

CREATE TABLE inflows (
  id bigint PRIMARY KEY,
  cycle_id bigint NOT NULL,
  source text NOT NULL,
  amount double precision NOT NULL,
  date timestamptz DEFAULT now(),
  updated_at timestamptz DEFAULT now(),
  sync_id text DEFAULT ''
);

CREATE TABLE fixed_expenses (
  id bigint PRIMARY KEY,
  person text NOT NULL,
  motif text NOT NULL,
  amount double precision NOT NULL,
  obs text DEFAULT '',
  is_active boolean DEFAULT true,
  updated_at timestamptz DEFAULT now(),
  sync_id text DEFAULT ''
);

-- Activer RLS (Row Level Security) - optionnel
ALTER TABLE cycles ENABLE ROW LEVEL SECURITY;
ALTER TABLE expenses ENABLE ROW LEVEL SECURITY;
ALTER TABLE inflows ENABLE ROW LEVEL SECURITY;
ALTER TABLE fixed_expenses ENABLE ROW LEVEL SECURITY;

-- Politique pour permettre tout (single-user app)
CREATE POLICY "Allow all" ON cycles FOR ALL USING (true);
CREATE POLICY "Allow all" ON expenses FOR ALL USING (true);
CREATE POLICY "Allow all" ON inflows FOR ALL USING (true);
CREATE POLICY "Allow all" ON fixed_expenses FOR ALL USING (true);
```

## Étapes de Test

### Test 1: Configuration initiale

1. **Windows**: Lancer `frais_de_caisse.exe`
2. Aller dans **Paramètres** → **Synchronisation Cloud** → **Configurer Supabase**
3. Entrer l'URL du projet Supabase et la clé Anon
4. Cliquer sur **Connecter**
5. **Android**: Installer `app-release.apk` et répéter les étapes 2-4

### Test 2: Synchronisation montante (Android → Windows)

1. **Android**: Ajouter une nouvelle dépense
   - Personne: "Test Android"
   - Motif: "Repas déjeuner"
   - Montant: 150 MAD
2. **Android**: Vérifier l'indicateur de sync dans l'AppBar
   - 🟠 Orange = En attente de synchronisation
   - 🟢 Vert = Synchronisé
3. **Windows**: Attendre 5 secondes puis rafraîchir (ou cliquer sur l'indicateur de sync)
4. **Windows**: Aller dans le Tableau et vérifier que la dépense "Test Android - Repas déjeuner" apparaît

### Test 3: Synchronisation descendante (Windows → Android)

1. **Windows**: Ajouter une nouvelle dépense
   - Personne: "Test Windows"
   - Motif: "Fournitures bureau"
   - Montant: 250 MAD
2. **Windows**: Vérifier que la sync se fait automatiquement
3. **Android**: Attendre 5 secondes
4. **Android**: Vérifier que la dépense "Test Windows - Fournitures bureau" apparaît

### Test 4: Mode hors ligne (Offline-First)

1. **Android**: Couper le WiFi et les données mobiles
2. **Android**: Ajouter 2-3 dépenses
3. **Android**: Vérifier que l'indicateur de sync affiche ⚪ Gris (Hors ligne)
4. **Android**: Vérifier que les dépenses sont bien enregistrées localement
5. **Windows**: Vérifier que les nouvelles dépenses Android n'apparaissent PAS encore
6. **Android**: Réactiver le WiFi
7. **Android**: Vérifier que l'indicateur passe à 🟠 puis 🟢
8. **Windows**: Attendre quelques secondes et vérifier que les dépenses apparaissent

### Test 5: Conflits (Last-Write-Wins)

1. **Windows et Android**: Couper Internet sur les deux
2. **Windows**: Modifier la dépense "Repas déjeuner" → Montant: 200 MAD
3. **Android**: Modifier la même dépense → Montant: 180 MAD
4. **Réactiver Internet** sur les deux appareils
5. **Vérifier**: La dernière modification enregistrée gagne (dernière horodatage `updatedAt`)

### Test 6: Dépenses fixes

1. **Windows**: Aller dans Dépenses Fixes et ajouter une dépense récurrente
   - Personne: "Loyer"
   - Montant: 3000 MAD
   - Activer la dépense
2. **Windows**: Clôturer le mois
3. **Vérifier**: Le mois suivant est créé automatiquement avec la dépense "Loyer" de 3000 MAD
4. **Android**: Vérifier que la nouvelle dépense fixe apparaît après synchronisation

## Résultats attendus

| Test | Résultat attendu |
|------|------------------|
| Config initiale | Connexion Supabase établie sur les 2 appareils |
| Sync montante | Dépense Android visible sur Windows < 10s |
| Sync descendante | Dépense Windows visible sur Android < 10s |
| Mode hors ligne | Données sauvegardées localement, sync auto à la reconnexion |
| Conflits | Dernière modification gagne (updatedAt) |
| Dépenses fixes | Auto-ajoutées au nouveau mois + synchronisées |

## Dépannage

- **Pas de sync**: Vérifier la connexion Internet et la configuration Supabase
- **Erreurs de sync**: Consulter les logs dans le dialog de sync (cliquer sur l'indicateur)
- **Données manquantes**: Forcer la sync manuelle depuis le dialog de sync
