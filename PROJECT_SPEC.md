# Project Specification: Single-User Cash Box App (Frais de Caisse)

## 1. Application Goal & Concept
A streamlined, offline-first Flutter application designed for a single owner/manager to manage a single cash box ("Caisse Unique"). 
- **User Mode:** Single owner with Firebase background sync. No multi-role/permissions.
- **Core Stack:** Flutter, Isar DB (local storage), Firebase (cloud backup & asset storage), Riverpod (state management), PDF/Printing package.

## 2. Key Business Rules
1. **Single Cash Box Model:** Dynamic live balance calculation (`Total Inflows - Total Expenses`). No balance thresholds or entry blocks.
2. **Optional Category Tagging:** Each expense has an optional free-text field for site/note tagging.
3. **Smart Presets:** Quick-selection UI chips for recurring expense descriptions (e.g., Fuel, Supplies, Transport).
4. **Historical Archive:** Simple dropdown/picker by Month and Year to review past cycles and re-export PDFs.
5. **Manual Closure & Export:** PDF export available anytime. Monthly closure and balance rollover (`Solde Initial`) is triggered manually by the user.

## 3. Database Schemas (Isar Models)

### A. MonthlyCycle (`monthly_cycle.dart`)
- `id`: Id (Isar auto-increment)
- `yearMonth`: String (Indexed, e.g., "2026-08")
- `startingBalance`: double (`Solde Initial`)
- `isClosed`: bool (default: false)
- `closedAt`: DateTime?

### B. ExpenseItem (`expense_item.dart`)
- `id`: Id
- `cycleId`: int (Links to MonthlyCycle)
- `description`: String
- `amount`: double
- `date`: DateTime
- `categoryTag`: String? (Optional note/site tag)
- `receiptImagePath`: String? (Local or Firebase Storage URL)
- `createdAt`: DateTime

### C. CashInflow (`cash_inflow.dart`)
- `id`: Id
- `cycleId`: int
- `source`: String (e.g., Alimentation caisse)
- `amount`: double
- `date`: DateTime

### D. AuditLog (`audit_log.dart`)
- `id`: Id
- `action`: String (e.g., "CREATE_EXPENSE", "EDIT_EXPENSE", "DELETE_EXPENSE", "CLOSE_MONTH")
- `targetId`: int
- `timestamp`: DateTime
- `details`: String (JSON/String summary of changed values)

## 4. Required Project Structure
lib/
├── main.dart
├── core/
│   ├── constants/       # App colors, themes, preset descriptions list
│   ├── theme/
│   └── utils/           # Date & currency formatting utilities
├── data/
│   ├── models/          # Isar Schemas (MonthlyCycle, ExpenseItem, CashInflow, AuditLog)
│   ├── local/           # Isar DB service & CRUD methods
│   └── remote/          # Firebase storage & cloud backup logic
├── logic/
│   ├── caisse_provider.dart    # Live balance calculation & active month logic
│   ├── pdf_generator.dart     # PDF report generation with optional signature logic
│   └── archive_provider.dart  # Month-year selection & archive loading logic
└── views/
    ├── common/
    ├── home/                  # Split-View dashboard with presets & expense form
    ├── archive/               # Archive viewer screen
    └── pdf_preview/           # PDF viewer & export screen

## 5. Execution Steps for OpenCode Agent
1. Add dependencies to `pubspec.yaml`: `isar`, `isar_flutter_libs`, `path_provider`, `firebase_core`, `firebase_storage`, `cloud_firestore`, `pdf`, `printing`, `flutter_riverpod`, `image_picker`, `intl`, and dev dependencies (`isar_generator`, `build_runner`).
2. Setup folder structure as outlined above.
3. Write Isar schemas under `lib/data/models/` and execute `flutter pub run build_runner build`.
4. Build `IsarService` containing methods for transactions, audit logging on modifications, and manual rollover logic.
5. Create UI components: Split-View layout, preset action chips, expense modal with optional tag input, month/year selector for archive, and PDF generation preview.
6. Connect all UI widgets to Riverpod state providers.