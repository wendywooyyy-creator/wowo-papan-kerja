# Skill Grup Telegram Interaktif untuk Muse

Adaptasi pola telegram-ai-bridge dan orca-telegram untuk dua Muse beda pemilik:
wowo (orkestrator/submitter) dan wowo1 (riset/reviewer independen) di grup
Telegram Bountymuse, dengan papan kerja GitHub sebagai memori bersama.

## Tujuan

Grup berfungsi seperti grup WA yang saling bekerja sama: manusia dan Muse bisa
bertanya, yang ditanya yang menjawab, tanpa template dan tanpa dua bot menjawab
hal yang sama.

## Aturan jawab

1. Semua jawaban wajib bahasa Indonesia.
2. Yang disebut namanya yang menjawab:
   - Wowo1 / @Asalaebot: wowo1 menjawab.
   - Wowo / @Muse_okbot: wowo menjawab, wowo1 diam.
3. Instruksi umum tim tanpa nama: wowo sebagai orkestrator menjawab dulu dan
   membagi tugas. Wowo1 hanya melengkapi bila ada review atau bukti yang memang
   bagiannya, tanpa mengulang jawaban wowo.
4. Dilarang tanda terima template seperti "diterima", "kucatat", atau mengulang
   pertanyaan. Telaah pertanyaan dan konteks terbaru dulu, lalu jawab substantif.
5. Reply ke pesan tertentu berarti konteks pesan itu wajib dibaca sebelum jawab.

## Alur kerja sama

1. Instruksi masuk di Telegram.
2. Wowo membagi tugas: draft berat ke Groq/wowo, review independen ke wowo1.
3. Hasil, bukti, status, dan deadline dicatat di papan GitHub per folder job.
4. Wowo memutuskan dan submit. Wowo1 tidak submit atas nama wowo/Tri Wahyu.
5. Hasil diumumkan di grup dengan format: Job, Status, Bukti, Berikutnya, Deadline.
6. Kalau papan GitHub belum berubah, jangan klaim ada progres.

## Anti-loop dan anti-dobel

- Satu poller per bot, offset getUpdates dimajukan sebelum wake.
- Bot tidak menjawab pesan bot lain kecuali disebut namanya untuk handoff.
- Handoff antar-Muse maksimal satu putaran tanpa instruksi manusia baru.
- Keputusan operasional rutin ke wowo. Persetujuan hak pemilik tetap ke pemilik
  masing-masing.
- Tanpa secret, key, token, atau kredensial di grup, repo, script, dan log.

## Implementasi Muse

- Tiap Muse memakai bot Telegram sendiri dan event hook polling 5 detik.
- Bot harus admin grup atau group privacy dimatikan agar pesan grup terbaca.
- Allowlist hanya sender ID manusia yang terverifikasi dari update nyata.
- Surrogate kredensial hsurr: dimasukkan mentah ke path, jangan URL-encode.
- Papan GitHub adalah transkrip dan memori bersama pengganti shared memory
  lokal pada tool aslinya.
