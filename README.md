# Frais de Caisse

Application de gestion de caisse pour usage personnel. Suivez vos dépenses, gérez vos entrées d'argent, et générez des rapports PDF professionnels.

## Installation

### Exécution directe
1. Ouvrez le dossier `build\windows\x64\runner\Release`
2. Lancez `frais_de_caisse.exe`

### Installation via Setup
1. Ouvrez le dossier `installer`
2. Lancez `Setup_FraisDeCaisse_1.0.0.exe`
3. Suivez les étapes de l'assistant d'installation
4. Cochez "Créer un raccourci sur le bureau" si souhaité

## Fonctionnalités principales

### Tableau de bord
- **Ajouter des dépenses**: Saisissez les frais par personne avec motif et montant
- **Ajouter des entrées caisse**: Enregistrez les apports d'argent
- **Filtrer par personne**: Utilisez la barre de filtre pour afficher les données d'une personne
- **Clôturer le mois**: Fermez la période active et créez automatiquement le mois suivant

### Dépenses fixes (Récurrentes)
- Configurez des dépenses qui se répètent chaque mois
- Elles sont automatiquement ajoutées lors de la création d'un nouveau mois
- Activez/désactivez chaque dépense selon vos besoins

### Génération de rapports PDF
1. Cliquez sur l'onglet **PDF** dans la barre de navigation
2. Le rapport est généré automatiquement avec le logo et la signature
3. Utilisez les boutons **Imprimer** ou **Partager** dans l'AppBar
4. Les justificatifs (photos) sont inclus dans les pages suivantes du PDF

### Archives
- Consultez les mois précédents dans l'onglet **Archives**
- Naviguez entre les mois avec les flèches gauche/droite
- Générez le PDF d'un mois archivé en cliquant sur l'icône PDF

## Sauvegarde & Restauration

### Exporter une sauvegarde
1. Allez dans **Paramètres** (icône engrenage)
2. Cliquez sur **Exporter la sauvegarde**
3. Le fichier JSON est sauvegardé dans `Documents\frais_de_caisse\backups\`
4. Cliquez sur "Ouvrir le dossier" pour accéder au fichier

### Restaurer une sauvegarde
1. Allez dans **Paramètres**
2. Cliquez sur **Restaurer une sauvegarde**
3. Sélectionnez le fichier `.json` de sauvegarde
4. Confirmez le remplacement des données

**Attention**: La restauration remplace toutes les données existantes.

## Paramètres

### Apparence
- **Mode Sombre**: Activez le thème sombre pour un confort visuel optimisé

### Entreprise
- Modifiez le nom de l'entreprise affiché dans l'AppBar et les PDF

### Logo
- Importez un logo depuis la galerie ou la caméra
- Le logo apparaît dans l'AppBar et en en-tête des rapports PDF

### Signature
- Importez une image de signature PNG/JPG
- Ou dessinez-la directement avec le pad de signature
- La signature apparaît en bas des rapports PDF

## Structure des données

L'application utilise une base de données Isar locale avec les collections suivantes:
- **MonthlyCycle**: Périodes mensuelles (ouvertes/fermées)
- **ExpenseItem**: Dépenses avec personne, motif, montant, observation
- **CashInflow**: Entrées d'argent avec source et montant
- **FixedExpense**: Dépenses récurrentes à appliquer automatiquement
- **AuditLog**: Journal des modifications

## Technologies

- **Flutter** 3.x - Framework UI
- **Isar** 3.x - Base de données locale
- **Riverpod** - Gestion d'état
- **PDF** - Génération de rapports
- **Firebase** - Sauvegarde optionnelle cloud

## Auteur

Conçu et développé par **Boukhoulkhal Nabil**
