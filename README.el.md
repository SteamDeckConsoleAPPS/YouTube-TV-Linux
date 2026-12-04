# YouTube TV για Linux

Η αυθεντική τηλεοπτική διεπαφή του YouTube σε fullscreen Linux host για χρήση κονσόλας.

**Λειτουργικό preview.** Αυθεντική πλοήγηση Guest, Search και δημόσιο βίντεο δοκιμάστηκαν σε Linux research runs. Πακετάρισμα και φυσικά handhelds ελέγχονται χωριστά.

[English](README.md) · [Όλα τα apps](https://github.com/SteamDeckConsoleAPPS) · [Releases](https://github.com/SteamDeckConsoleAPPS/YouTube-TV-Linux/releases)

<!-- release-status:start -->
**AppImage:** [Λήψη 0.1.0-preview.1](https://github.com/SteamDeckConsoleAPPS/YouTube-TV-Linux/releases/tag/v0.1.0-preview.1) για Linux x86_64. Το release περιλαμβάνει το αρχείο, τις πληροφορίες build, το υλικό πηγών του runtime και SHA-256 checksums. Οι έλεγχοι πακέτου ολοκληρώθηκαν· η αναπαραγωγή σε πραγματικό Steam Deck παραμένει χωριστή δοκιμή.
<!-- release-status:end -->

## Δυνατότητες

- Αυθεντικό απομακρυσμένο TV UI, μενού υπηρεσίας και αναζήτηση.
- Ιδιωτικό προφίλ εφαρμογής· η σύνδεση γίνεται στις οθόνες του παρόχου.
- Πληκτρολόγιο, ποντίκι και μετάφραση standard χειριστηρίου.
- Αναλογικό 1280×720 TV layout, F11 και αυτόματο fullscreen στο Steam Gaming Mode.
- Renderer με sandbox, isolated preload και περιορισμένη πλοήγηση.

## Εικόνες εφαρμογής

<table>
<tr><td width="50%"><img src="docs/screenshots/youtube-tv-search.png" alt="Αυθεντικό Guest Search και πληκτρολόγιο οθόνης." width="480" /><br />Αυθεντικό Guest Search και πληκτρολόγιο οθόνης.</td><td width="50%"><img src="docs/screenshots/youtube-tv-public-playback.png" alt="Πραγματικό καρέ δημόσιου βίντεο από δοκιμή χαμηλής ανάλυσης." width="480" /><br />Πραγματικό καρέ δημόσιου βίντεο από δοκιμή χαμηλής ανάλυσης.</td></tr>
</table>

## Δοκιμή σε Steam Deck / Linux

Κατέβασε το AppImage από τα Releases όταν υπάρχει ελεγμένο asset, κάνε το εκτελέσιμο και άνοιξέ το πρώτα στο Desktop Mode. Πρόσθεσέ το στο Steam ως native Linux non-Steam game, **χωρίς Proton**. Ακολούθησε τις κανονικές οθόνες σύνδεσης της υπηρεσίας. Για το πρώτο setup χρειάζεται internet· ορισμένα playback runtimes ζητούν μία επανεκκίνηση.

Αν δεν υπάρχει FUSE, το `--appimage-extract-and-run` είναι η εναλλακτική των AppImages που το υποστηρίζουν. Κράτησε ενεργό το sandbox. Η φυσική δοκιμή κάθε app/έκδοσης/handheld παραμένει ξεχωριστή από την επιβεβαίωση λειτουργίας σε development PC.

## Χειρισμός

D-pad / αριστερός μοχλός → βελάκια · A → Enter · B → πίσω όπου υποστηρίζεται · F11 → fullscreen. Η συμπεριφορά φυσικού χειριστηρίου εξαρτάται από app και build.

## Έλεγχοι και όρια

Η καταγεγραμμένη ανώνυμη δοκιμή “Me at the zoo” ολοκληρώθηκε στα 320×240 με αποκωδικοποιημένα video/audio bytes, αλλά ήταν σε σίγαση. Δεν αποδεικνύει από μόνη της ακουστό ήχο, HD/4K, protected media, σύνδεση λογαριασμού ή πλήρη ισοδυναμία source/runtime. Ο host χρησιμοποιεί ονομασμένο Cobalt compatibility token, όχι ταυτότητα LG hardware.

[Research](docs/research.md) · [Playback measurements](docs/playback.md)

<details>
<summary>Ανάπτυξη από τον πηγαίο κώδικα</summary>

Χρησιμοποίησε την έκδοση runtime που ορίζει το repository και Node.js 22.12+.

```sh
npm ci
npm test
npm run check
npm start
```

Το `--fullscreen` ζητά πλήρη οθόνη. Το `--native-input` απενεργοποιεί τον πρόσθετο translator χειριστηρίου όταν το χειρίζεται η ίδια η υπηρεσία. Τα source checks δεν αποδεικνύουν streaming session.

</details>

## Άδεια και αναφορές

Ο κώδικας της εφαρμογής και του χειριστηρίου διατίθεται με MIT από τους συντελεστές SteamDeckConsoleAPPS. Η διεπαφή, το περιεχόμενο και τα εμπορικά σήματα του YouTube ανήκουν στους αντίστοιχους δικαιούχους. Το στιγμιότυπο τεκμηριώνει δημόσια αναπαραγωγή· το περιεχόμενό του δεν καλύπτεται από την άδεια του κώδικα του host. Το ανεξάρτητο αυτό έργο δεν συνδέεται επίσημα με την Google.
