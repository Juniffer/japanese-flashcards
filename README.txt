JAPANESE FLASHCARDS — iOS + ANDROID PWA

FILES
- index.html: the flashcard app
- manifest.webmanifest: install information for phones
- sw.js: offline app shell cache
- icons/: Home Screen icons

DEPLOY / UPDATE
Upload the CONTENTS of this folder to the root of your existing GitHub Pages repository, replacing the older index.html and sw.js. Keep the folder structure unchanged. Then open the hosted URL in Safari or Chrome and reload once while online so the app can update.

VOCABULARY DECK
- The app downloads kanji-containing N5 and N4 vocabulary from OpenJLPT on first launch while online.
- Entries are stored on the device in IndexedDB and remain available offline after the first successful download.
- Use the filter in the top-right corner to switch between All Levels, JLPT N5, JLPT N4, and My Cards.
- Cards that you add yourself can be assigned N5, N4, or Custom.
- Existing user cards are preserved when the new deck is added. A preloaded word that matches one of your existing cards is not duplicated.
- The JLPT has not published official exhaustive vocabulary lists since the 2010 revision; N5/N4 level assignments are community-based approximations.

DATA ATTRIBUTION
The built-in vocabulary is sourced from OpenJLPT (https://github.com/evanclan/OpenJLPT), which documents its dataset under CC BY-SA 4.0 and attributes JMdict/EDRDG, KANJIDIC2, Jonathan Waller's JLPT lists, and Tatoeba. See the OpenJLPT repository and its NOTICE.md for the full attribution and license terms.

STORAGE
Vocabulary is stored locally on each browser/device. It is not automatically synchronized between iPhone, Android, and PC.


N3 UPDATE
The built-in deck now downloads Kanji-containing vocabulary for JLPT N5, N4, and N3 from OpenJLPT. JLPT level labels are community-based estimates, not official JLPT vocabulary lists. Dataset: OpenJLPT, https://github.com/evanclan/OpenJLPT, licensed CC BY-SA 4.0. Upstream sources include JMdict, KANJIDIC2, Jonathan Waller, and Tatoeba.
