# CLAUDE.md — Contexte du projet Trabalho_Final_Abscence_Medical

- **Dataset** : Medical Appointment No-Shows (Vitória, ES — 110 527 lignes brutes, 110 521 conservées après retrait de 1 ligne `Age < 0` et 5 lignes `LeadTime_Days < 0`).
- **Règles données** :
  1. `No-show == 'Yes'` signifie ABSENT (`No_show_bin = 1`, taux global = 20,19 %).
  2. Normaliser `AppointmentDay` et `ScheduledDay` au jour calendaire (`.dt.normalize()`) pour calculer `LeadTime_Days`.
  3. `Handcap` est ordinale (0 à 4) ; utiliser `Handcap_bin = (Handcap > 0).astype(int)` pour les tests binaires.
  4. Convertir `PatientId` en chaîne de caractères (`str`).
- **Workflow** : Le binôme réalise d'abord l'exploration ; Claude aide à la revue statistique, la refactorisation dans `src/` et la clarté visuelle.
