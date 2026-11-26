[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · **Ελληνικά** · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

<div align="center">

<img src="src-tauri/icons/128x128@2x.png" width="128" alt="Tobi">

# Tobi

**Ένας μικρός βοηθός που ζει στο επάνω μέρος της οθόνης σας και παρακολουθεί τους πράκτορες κωδικοποίησης AI, στα Windows , Linux και macOS . Η εφαρμογή Android του συνδέει το τηλέφωνό σας μέσω του δικού σας δικτύου.**

Τύπος `Ctrl+Alt+N` και το Tobi εμφανίζεται για να δείξει τι κάνει το Claude Code: σκέψη, ανάγνωση, επεξεργασία αρχείων, εκτέλεση εντολών. Επιτρέψτε ή απορρίψτε το αίτημα ενός πράκτορα με ένα κλικ, αποθέστε ένα αρχείο σε αυτόν, συνομιλήστε με τον Claude, διαβάστε το Telegram , το Gmail και άλλα μηνύματα ηλεκτρονικού ταχυδρομείου χωρίς να αφήσετε αυτό που κάνετε.

**Χωρίς τηλεμετρία, χωρίς λογαριασμό.** Ανοιχτού κώδικα, Apache 2.0 .

<img src="https://img.shields.io/github/v/release/sailxx/Tobi?label=version&color=%232E9BFF" alt="εκδοχή">
<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2E9BFF" alt="Windows 10 | 11">
<img src="https://img.shields.io/badge/macOS-11%2B-2E9BFF" alt="macOS 11+">
<img src="https://img.shields.io/badge/Linux-AppImage%20%7C%20deb%20%7C%20rpm-2E9BFF" alt="Linux AppImage | deb | σ.α.λ">
<img src="https://img.shields.io/badge/Android-11%2B-2E9BFF" alt="Android 11+">
<img src="https://img.shields.io/badge/Tauri-2-2E9BFF" alt="Tauri 2">
<img src="https://img.shields.io/badge/code-Apache%202.0-2E9BFF" alt="Apache 2.0">
<img src="https://img.shields.io/github/stars/sailxx/Tobi?style=flat&logo=github&color=%232E9BFF" alt="αστέρια">

<br>

<img src="assets/readme/hero-en.svg" width="100%" alt="Tobi : το νησί στο επάνω μέρος της οθόνης με αίτημα άδειας αντιπροσώπου">

<a href="https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Windows-setup.exe"><img src="assets/readme/btn-windows-en.svg" height="52" alt="Λήψη για Windows"></a>&nbsp; &nbsp;<a href="https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Linux-x86_64.AppImage"><img src="assets/readme/btn-linux-en.svg" height="52" alt="Λήψη για Linux"></a>&nbsp; &nbsp;<a href="https://github.com/sailxx/Tobi/releases/latest/download/Tobi-macOS-aarch64.dmg"><img src="assets/readme/btn-macos-en.svg" height="52" alt="Λήψη για macOS"></a>&nbsp; &nbsp;<a href="https://github.com/sailxx/Tobi/releases/latest"><img src="assets/readme/btn-new-en.svg" height="52" alt="Τι νέο υπάρχει"></a>

</div>

<br>

<img src="assets/readme/features-en.svg" width="100%" alt="Χαρακτηριστικά: πράκτορες, δικαιώματα, τερματικό και κωδικός VS, GitHub, συνομιλία, χαρακτήρας">

<details>
<summary><b>Περισσότερα για τα χαρακτηριστικά</b></summary>

### 🤖 Ζωντανοί πράκτορες

Claude Code , Codex , Δρομέας, Gemini CLI , Antigravity, Copilot CLI , OpenCode, Amp, Claude Desktop και άλλα. Κάθε βήμα μιας συνεδρίας εμφανίζεται στο παράθυρο: τι διαβάζει, επεξεργάζεται και εκτελεί ο πράκτορας. Μια επεξεργασία αρχείου εμφανίζει το όνομά του με `+N −M`, και ένα κλικ ανοίγει ολόκληρη τη διαφορά. Από το διαφορ, **Κώδικας** ανοίγει το αρχείο σε ένα δικό του παράθυρο: ζωντανό, με τους αριθμούς γραμμών, τα χρώματα και τις νέες γραμμές του πράκτορα επισημασμένες, και μια λειτουργία επεξεργασίας για να το αλλάξει (Ctrl+S αποθηκεύει, αν ο πράκτορας έγραψε το αρχείο στο μεταξύ, τίποτα δεν αντικαθίσταται). Ανοίγει μόνο αρχεία μέσα στο φάκελο της συνεδρίας, ποτέ μυστικά όπως π.χ `.env` ή πλήκτρα και τα εμφανίζει μόνο σε αυτόν τον υπολογιστή. Όταν ολοκληρωθεί η εργασία, το Tobi κάνει ένα χαρούμενο μικρό άλμα.

### ✅ Άδειες και ερωτήσεις

Συνοδεύεται από αίτημα άδειας Claude Code **Επιτρέπω / Άρνηση / Πάντα**. `AskUserQuestion` Οι προτροπές εμφανίζουν τις επιλογές τους απευθείας στο παράθυρο, έως και 4 ερωτήσεις ταυτόχρονα. Η κάρτα μένει μέχρι να απαντήσετε. διπλώστε το και επιστρέψτε με `Ctrl+Alt+A`.

### 🧑Τερματικό 💻 και κωδικός VS

`Ctrl+Alt+T` φέρνει το παράθυρο της συνεδρίας μπροστά. Ένα κουμπί στη διαφορά ανοίγει το επεξεργασμένο αρχείο στον κώδικα VS.

### 🔌 GitHub και υπηρεσίες

Ανοίξτε PR, αιτήματα αναθεώρησης και κατάσταση CI στο GitHub , συν Vercel, Stripe, n8n, Notion, Resend, Cal.com, Spotify και YouTube Music (ένα μίνι πρόγραμμα αναπαραγωγής: αναπαραγωγή και παύση, επόμενο, προηγούμενο, αναζήτηση και ένταση), το καθένα στο δικό του χρωματιστό χάπι με λίγο Tobi. Κλειδιά ζωντανά στο σύστημα αποθήκευσης κλειδιών: Windows Credential Manager, η Secret Service στο Linux ( GNOME Keyring, KWallet) ή το Keychain στο macOS .

### 💬 Συνομιλία και αρχεία

Συνομιλήστε με τους Claude, OpenAI, Gemini, DeepSeek, Qwen, Moonshot ή ένα τοπικό μοντέλο (Ollama, LM Studio) με το δικό σας κλειδί. Ρίξτε ένα αρχείο στο παράθυρο: Το Tobi μετατρέπεται σε κουτί, το καταπίνει και απαντά σε ερωτήσεις σχετικά με αυτό.

### ✈️ Telegram , mail και WhatsApp (πειραματικό)

Οι μη αναγνωσμένες συνομιλίες σας στο νησί: ανοίξτε μια για να διαβάσετε τα τελευταία της μηνύματα και να απαντήσετε (Enter στέλνει, Shift+Enter ξεκινά μια νέα γραμμή). κάντε κλικ σε ένα μήνυμα για να το ανοίξετε σε ένα παράθυρο και μπορείτε να αλλάξετε το μέγεθος, με δυνατότητα επιλογής όλου του κειμένου, τη φωτογραφία του ( Telegram ) και τα κουμπιά για να αντιγράψετε το κείμενο ή τη φωτογραφία. Το Telegram συνδέεται με τον δικό σας λογαριασμό μέσω του δικού σας αναγνωριστικού API (δωρεάν, από το my.telegram.org), του αριθμού τηλεφώνου και του κωδικού που στέλνει το Telegram. Το Gmail συνδέεται με το δικό σας πρόγραμμα-πελάτη Google OAuth (το πρόγραμμα περιήγησης ανοίγει τη σελίδα της Google), παραθέτει τη μη αναγνωσμένη αλληλογραφία σας, ανοίγει ένα μήνυμα ως απλό κείμενο και σας επιτρέπει να απαντήσετε, να γράψετε ένα νέο μήνυμα, να αρχειοθετήσετε ή να διαγράψετε στον κάδο. Οποιοδήποτε άλλο γραμματοκιβώτιο (Yandex, Mail.ru, Yahoo, iCloud ή ο δικός σας διακομιστής) λειτουργεί μέσω IMAP με κωδικό πρόσβασης εφαρμογής. Το WhatsApp περνά από μια πύλη σε αυτόν τον υπολογιστή. Όλα είναι απενεργοποιημένα από προεπιλογή, κρατήστε τα μηνύματα μόνο στη μνήμη και μην τα γράφετε ποτέ πουθενά: **Ρυθμίσεις → Ενσωματώσεις**.

### 🫥 Απόκρυψη όταν είναι σε αδράνεια

Ενώ το Tobi δεν έχει τίποτα να δείξει, τίποτα δεν μένει στην κορυφή της οθόνης. `Ctrl+Alt+N` και τα αιτήματα των πρακτόρων σας τον βγάζουν έξω. Κλείνω **Ρυθμίσεις → Απόκρυψη όταν είναι σε αδράνεια** για να κρυφοκοιτάξει έξω όταν ο δείκτης αγγίζει την επάνω άκρη.

### 🎭 Χαρακτήρας

Το Tobi αναβοσβήνει, ακολουθεί τον κέρσορα σας, ζητωκραυγάζει, αποκοιμιέται, γκρινιάζει όταν το σπρώχνετε και ζαλίζεται αν συνεχίσετε. Σύρετε τον στην επιφάνεια εργασίας ή κάντε δεξί κλικ του για την ντουλάπα. ντύνεται και μόνος του για τις εποχές. Και οι 29 ήχοι συντίθενται σε κώδικα.

</details>

<br>

<img src="assets/readme/keys-en.svg" width="100%" alt="Συντομεύσεις πληκτρολογίου: άνοιγμα Tobi , συνομιλία, αίτημα, τερματικό, χάπια, ήχος">

<br>

<img src="assets/readme/states-en.svg" width="100%" alt="Η κατάσταση του Tobi: αδράνεια, σκέφτεται, δουλεύει, σε χρειάζεται, τελειώνει, κοιμάται">

<br>

<img src="assets/readme/numbers-en.svg" width="100%" alt="Με τους αριθμούς: 9 MB , χωρίς τηλεμετρία, 10+ πράκτορες, 12 γλώσσες, 29 ήχοι">

<br>

<img src="assets/readme/roadmap-en.svg" width="100%" alt="Οδικός χάρτης: τελευταίες εκδόσεις, τι ακολουθεί και τα γνωστά κενά">

<details>
<summary><b>Εγκαθιστώ</b></summary>

**Windows 10 ή 11.** Λήψη [`Tobi-Windows-setup.exe`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Windows-setup.exe) ή [`Tobi-Windows.msi`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Windows.msi). Το πρόγραμμα εγκατάστασης δεν έχει υπογραφεί ακόμα, επομένως το SmartScreen σας προειδοποιεί: **Περισσότερες πληροφορίες → Εκτέλεση ούτως ή άλλως**.

**Linux (x86_64).** Λήψη [`Tobi-Linux-x86_64.AppImage`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Linux-x86_64.AppImage), `chmod +x` και εκτελέστε το ή εγκαταστήστε το `.deb` / `.rpm` από το [ελευθέρωση](https://github.com/sailxx/Tobi/releases/latest). Το νησί βρίσκεται στο επάνω άκρο ως επιφάνεια κελύφους στρώσης σε KDE , COSMIC και wlroots compositors, και μέσω XWayland ή X11 σε GNOME (βλ. [Πλατφόρμες](#platforms)).

**macOS 11 ή μεταγενέστερο.** Λήψη [`Tobi-macOS-aarch64.dmg`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-macOS-aarch64.dmg) (Πυρίτιο μήλου) ή [`Tobi-macOS-x86_64.dmg`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-macOS-x86_64.dmg) (Intel) και σύρετε το Tobi στις Εφαρμογές. Η εφαρμογή είναι ad-hoc υπογεγραμμένη και **μη συμβολαιογραφικά** (που χρειάζεται έναν πληρωμένο λογαριασμό προγραμματιστή Apple), οπότε το macOS αρνείται την πρώτη εκκίνηση: κάντε δεξί κλικ στην εφαρμογή και επιλέξτε **Ανοιχτό**, ή τρέξε `xattr -dr com.apple.quarantine /Applications/Tobi.app` μια φορά.

Στη συνέχεια, ανοίξτε το Tobi (`Ctrl+Alt+N`) → **Ρυθμίσεις → Πράκτορες** και συνδέστε το Claude Code. Δημιουργία αντιγράφων ασφαλείας του Tobi `~/.claude/settings.json` και εμφανίζει τις αλλαγές πριν τις γράψετε. Η διεπαφή είναι στα ρωσικά από προεπιλογή. ενεργοποιήστε το **Ρυθμίσεις → Γλώσσα**.

</details>

<a id="platforms"></a>

<details>
<summary><b>Πλατφόρμες και γνωστά όρια</b></summary>

Το CI δημιουργεί και δοκιμάζει το Tobi σε Windows , Ubuntu και macOS για κάθε αλλαγή, και η έκδοση φέρει και τα τρία. **Η Windows είναι η πλατφόρμα στην οποία αναπτύσσεται και χρησιμοποιείται η Tobi.** Το Linux έχει εκτελεστεί σε πραγματικούς επιτραπέζιους υπολογιστές από τους χρήστες του. **Η έκδοση macOS δεν έχει εκτελεστεί ποτέ σε Mac από τον συγγραφέα της**: μεταγλωττίζει και οι δοκιμές του περνούν σε CI, δεν διεκδικείται τίποτα περισσότερο. Ανοίξτε ένα θέμα για οτιδήποτε φαίνεται λάθος.

| | Windows | Linux | macOS |
|---|---|---|---|
| Νησί, κλικ, μάτια | δημοσκόπηση δρομέα | layer-shell ( KDE , COSMIC , wlroots), XWayland σε GNOME , X11 | δημοσκόπηση δρομέα (μη δοκιμασμένη σε οθόνη εγκοπής) |
| Γάντζοι πράκτορα | με όνομα σωλήνα | Υποδοχή Unix `$XDG_RUNTIME_DIR` | Υποδοχή Unix `~/Library/Application Support/Tobi` |
| Μυστικά | Διαχειριστής Διαπιστευτηρίων | Μυστική υπηρεσία | Μπρελόκ |
| Δίσκος | περιοχή ειδοποιήσεων | εικονίδιο δίσκου (AppIndicator) | γραμμή μενού |
| Άλμα τερματικού / παραθύρου (`Ctrl+Alt+T`) | Ναί | KWin , X11 , γατούλα | όχι: ανοίγει το φάκελο στον κωδικό VS |
| Υπαγόρευση ροής (κρατήστε ένα πλήκτρο) | Ναί | Πύλη X11 και Wayland | όχι: μόνο τα κουμπιά του χαπιού |
| Σημειωματάριο | μικρόφωνο και ήχος συστήματος | μικρόφωνο και ήχος συστήματος | μόνο μικρόφωνο (χωρίς λήψη ήχου συστήματος) |
| Χάπι Spotify | Ναί | MPRIS | Όχι |
| Χάπι YouTube Music | ναι (η εφαρμογή ή μια καρτέλα προγράμματος περιήγησης) | Όχι | Όχι |
| Σύνδεσμος τηλεφώνου, Telegram , mail, WhatsApp , συνομιλία | Ναί | Ναί | ναι (μεταγλωττίστηκε, δεν εκτελείται σε Mac) |
| Ενημερώσεις εντός εφαρμογής | εγκατάσταση από την κάρτα | ανοίγει τη σελίδα έκδοσης | ανοίγει τη σελίδα έκδοσης |
| Υπογραφή | ανυπόγραφο | κανένας | ad-hoc, μη συμβολαιογραφικά |

</details>

<details>
<summary><b>Ανάπτυξη</b></summary>

Tauri 2: Σκουριάζει `src-tauri/`, TypeScript in `src/`, το αγκίστρι των πρακτόρων μέσα `hook/`.

```bash
npm install
npm run tauri dev                       # run with hot reload
npm run pack                            # installers in release/
npm test                                # island tests (Node)
cargo test --release --workspace        # Rust tests
```

Χρειάζεται Node 24 και Rust. Windows: Εργαλεία δημιουργίας MSVC και Visual Studio με C++. Linux : τα πακέτα GTK /WebKit που αναφέρονται στο `.github/workflows/ci.yml`. macOS: Εργαλεία γραμμής εντολών Xcode. ΕΝΑ `vX.Y.Z` εκδόσεις ετικετών? Το CI δημιουργεί τα προγράμματα εγκατάστασης και στα τρία συστήματα.

Το εικονίδιο είναι το λογότυπο μέσα `assets/logo.png` (κομμένο σε `src-tauri/icons/`). Παράγονται οι ήχοι και οι εικόνες README. μην τα επεξεργαστείτε με το χέρι:

```bash
npm run sounds                                     # sounds/
cd tools/readme && npm install && node build.mjs   # assets/readme/
```

Το Tobi βασίζεται στον κωδικό του [Coucou για Windows](https://github.com/louis-cfm/coucou) (MIT , © Louis Raillé, διατηρήθηκε [NOTICE.md](NOTICE.md)). Ο χαρακτήρας, το εικονίδιο και οι ήχοι είναι δικοί του. Τα Golos Text και JetBrains Mono στις εικόνες README είναι υπό την άδεια SIL Open Font License 1.1.

</details>
