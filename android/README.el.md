[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · **Ελληνικά** · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

# Tobi για Android

Η πλευρά του τηλεφώνου [Tobi](https://github.com/sailxx/Tobi): τους κωδικοποιητές σας ως Tobi στο τηλέφωνό σας. Εγκρίνετε ή απορρίπτετε τους
αιτήματα άδειας (το Allow χρειάζεται το δακτυλικό σας αποτύπωμα ή το κλείδωμα οθόνης), απαντήστε στις ερωτήσεις τους, συνομιλήστε μέσω του AI του υπολογιστή σας
παρόχους και διατηρήστε δέκα γραφικά στοιχεία αρχικής οθόνης. Σκούρο από προεπιλογή με το μπλε του Tobi. φως και τα χρώματα του τηλεφώνου είναι μέσα
Ρυθμίσεις &gt; Εμφάνιση. Δωρεάν: χωρίς διαφημίσεις, χωρίς χρέωση, χωρίς αναλυτικά στοιχεία, χωρίς λογαριασμό.

Με βάση [Coucou για Android](https://github.com/Louis-CFM/coucou/tree/main/android) από τον Rhytam Biswas ( MIT ), το οποίο αποτελεί μέρος του
Coucou από τον Louis Raillé. Ο χαρακτήρας, το όνομα, το εικονίδιο και οι ήχοι Tobi είναι δικά του Tobi. Τα Coucou δεν χρησιμοποιούνται εδώ.

## Εγκαθιστώ

1. Λήψη `Tobi-Android-<version>.apk` από το [Εκδόσεις](https://github.com/sailxx/Tobi/releases) σελίδα ( Android 11 ή μεταγενέστερη).
2. Στον υπολογιστή, Tobi 0.2.0 ή νεότερη έκδοση: Ρυθμίσεις &gt; τηλέφωνο Android &gt; ενεργοποίηση *Σύνδεσμος τηλεφώνου*, τότε *Εμφάνιση κωδικού σύζευξης*.
3. Σαρώστε το με την εφαρμογή (ή επικολλήστε το `tobi://pair` σύνδεσμος). Τηλέφωνο και υπολογιστής στο ίδιο Wi-Fi. μακριά από το σπίτι μέσω του δικού σας ρελέ (προαιρετικό).

## Widgets

Δέκα για να διαλέξετε στην αρχική οθόνη, όλα σε μία σκοτεινή κάρτα με λάμψη στο χρώμα της κατάστασης: Σύνοψη πρακτόρων, Tobi με μια ματιά,
Όλοι οι αντιπρόσωποί σας, Tobi , μεγάλος, κατάσταση μιας γραμμής, Αναμονή εγκρίσεων, χρήση σχεδίου, Ολοκληρώθηκε σήμερα, η διάθεση του Tobi και η ομάδα σας. Δείχνουν
μόνο ονόματα πρακτόρων και λέξεις δηλώσεων. ένα αίτημα αποφασίζεται πάντα στην εφαρμογή, πίσω από το δακτυλικό σας αποτύπωμα.

## Κατασκευάστε και δοκιμάστε

JDK 17 ή 21 και το Android SDK (πλατφόρμα 35). Από αυτόν τον φάκελο:

```bash
./gradlew testDebugUnitTest assembleDebug lint
node scripts/gen-strings.mjs --check      # res/values/strings.xml is generated from i18n/app-strings.json
```

`./gradlew assembleRelease` σημάδια με `TOBI_KEYSTORE_FILE`, `TOBI_KEYSTORE_PASSWORD`, `TOBI_KEY_ALIAS` (και `TOBI_KEY_PASSWORD`);
χωρίς αυτά η έκδοση APK είναι ανυπόγραφη. Τα κλειδιά δεν βρίσκονται ποτέ στο αποθετήριο. Χωρίς υπολογιστή: *Δοκιμάστε το demo* στην εφαρμογή ή
`node tools/dev-desktop.mjs --host <LAN IP>` (ένας προσποιούμενος υπολογιστής).

Η πλευρά της επιφάνειας εργασίας είναι `src-tauri/src/phone_link`; το πρωτόκολλο είναι [docs/ ANDROID_LINK.md](../docs/ANDROID_LINK.md), το προαιρετικό
αναμετάδοση [docs/ RELAY_LINK.md](../docs/RELAY_LINK.md).

## Γλώσσες

Αγγλικά, Γαλλικά, Ισπανικά, Πορτογαλικά Βραζιλίας, Απλοποιημένα Κινέζικα, Χίντι, Μπενγκάλι, Ρώσικα, Ινδονησιακά και Αραβικά. Οι Άγγλοι
πηγή είναι `i18n/app-strings.json`; `node scripts/gen-strings.mjs` γράφει τους πόρους.
