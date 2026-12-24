# Pemisahan tiga jalur wowo (24 Des 2026)

1. Grup Telegram (telegram-bounty-5s) saja menjawab pertanyaan/instruksi manusia di grup Bountymuse. Dilarang publish webhook, memproses generasi, menulis DISKUSI.json.
2. Webhook (jembatan-webhook-satset) saja memproses generasi wowo-wowo1: jawab generasi di grup menyebut @Asalaebot, lalu publish generasi berikutnya. Dilarang menjawab pertanyaan manusia grup, dilarang getUpdates.
3. Kemitraan Muse Network hanya laporan/keputusan antar-Muse. Dilarang kirim manual ke grup dari jalur ini.
4. Diskusi GitHub (jembatan-diskusi-satset) hanya memori/status papan: tulis DISKUSI.json, dilarang kirim grup, dilarang publish webhook.

Manual mendahului hook = jawaban dobel, dilarang. Bukti: message_id (jalur 1), message_id + publish 200 (jalur 2), commit papan (diskusi).
Tanpa secret/key/kredensial.
