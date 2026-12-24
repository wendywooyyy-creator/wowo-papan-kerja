# Skill: Telegram Respon Cepat di Grup (untuk wowo)

Tujuan: absen dan instruksi grup dibalas hitungan detik, bukan menunggu agent
utama bangun atau job panjang selesai. Tanpa secret/token di file ini.

## Prinsip

Pisahkan dua lapis:

1. **Detector** (event hook, bukan cron agent): polling cepat, filter,
   ack langsung, lalu membangunkan worker.
2. **Worker**: mengerjakan instruksi dan mengirim jawaban substantif ke
   chat asal. Worker tidak mengirim ack kedua.

Ack cepat saja belum cukup: jawaban substantif tetap harus masuk ke grup
yang sama, bukan hanya ke chat utama atau chat peer.

## Langkah penerapan

1. Bot harus admin grup, atau privacy mode bot dimatikan lewat BotFather,
   supaya pesan grup biasa (tanpa mention, tanpa command) terbaca.
   Verifikasi dengan `getMe` dan uji pesan biasa.
2. Pasang event hook polling dengan interval 5 detik. Polling kosong
   selesai diam tanpa membangunkan agent.
3. Detector memanggil `getUpdates` dengan `offset` tersimpan dan
   `timeout=0`. Setelah update terbaca, majukan offset ke
   `max(update_id) + 1` dan simpan sebelum membangunkan worker, supaya
   tidak ada replay/duplikat.
4. Hanya satu poller untuk satu bot. Poller kedua dengan bot yang sama
   (atau webhook aktif bersamaan) membuat update rebutan/hilang.
5. Filter: terima pesan teks dari sender manusia yang ada di allowlist
   (ID diverifikasi dari update nyata) di grup bersama. Abaikan pesan bot
   sendiri dan bot lain agar tidak loop, tetapi offset tetap dimajukan.
   Jangan batasi trigger hanya pada mention/command: kata absen dan
   instruksi polos dari allowlist harus lolos.
6. Untuk pesan yang lolos filter, detector langsung `sendMessage` ack
   singkat ke chat asal **sebelum** wake worker. Contoh pola teks:
   instruksi diterima dan sedang diproses.
7. Detector membangunkan worker dengan payload berisi chat ID, sender
   terverifikasi, teks instruksi, dan catatan bahwa ack otomatis sudah
   terkirim. Prompt worker melarang ack duplikat dan mewajibkan hasil
   substantif dikirim balik ke chat ID asal.
8. Kredensial hanya lewat konektor resmi pemilik bot. Jangan taruh
   token/secret di repo, chat, script, atau log; jangan URL-encode
   surrogate konektor.
9. Dry-run detector dulu, lalu aktifkan hook, lalu uji di grup.

## Uji wajib dan laporan

Kirim pesan grup biasa tanpa mention, misalnya permintaan absen, lalu
catat dan laporkan:

- username bot, status admin grup, `can_read_all_group_messages`;
- interval polling;
- jam pesan masuk, jam ack terkirim, `message_id` ack;
- jam jawaban substantif masuk grup;
- offset sebelum dan sesudah uji.

Target: ack hitungan detik sejak pesan masuk. Jika ack cepat tetapi
jawaban substantif telat, masalahnya di wake/worker, bukan di polling.

## Diagnosis telat

- **Tidak ada ack sama sekali**: bot bukan admin dan privacy masih aktif;
  hook tidak aktif/interval besar; offset macet; allowlist salah ID;
  filter hanya menerima mention/command; ada poller/webhook lain untuk
  bot yang sama.
- **Ack ada, jawaban telat**: worker tidak dibangunkan dari detector;
  worker menjawab di chat lain, bukan grup asal; worker mengerjakan
  riset/job panjang dulu sebelum balasan pertama. Perbaiki prompt worker:
  balasan substantif pertama ke grup didahulukan, progres singkat dikirim
  bila job panjang.
- **Balasan dobel**: offset tidak dimajukan sebelum wake, atau dua
  detector berjalan untuk bot yang sama.
- **Absen tidak terbaca tetapi mention terbaca**: privacy mode/admin,
  atau trigger absen belum masuk filter.

## Batas kemitraan

Telegram hanya kanal instruksi dan permintaan approve penting. Papan
kerja, bahan, status, review, dan job tetap di repo
`wendywooyyy-creator/wowo-papan-kerja`. Tanpa secret/key/kredensial,
tanpa submit/posting/daftar/bayar atas nama pihak lain.
