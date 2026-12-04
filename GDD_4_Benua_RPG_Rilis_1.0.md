# GAME DESIGN DOCUMENT — RILIS 1.0

## Project Isekai Empat Benua

**Status:** Baseline rilis offline, siap direview dan dijadikan satu paket handoff implementasi  
**Bahasa:** Indonesia  
**Judul final:** Belum dinamai; “Project Isekai Empat Benua” adalah judul kerja  
**Platform rilis awal:** PC dan perangkat mobile berbasis layar sentuh  
**Mode rilis awal:** Single-player offline  
**Sasaran:** GDD yang mengikat visi, sistem, konten, batas fitur, kriteria penerimaan, dan urutan implementasi.

> **Konvensi keputusan** — “Ditetapkan pengguna” berarti berasal langsung dari brief/wawancara. “Baseline desain” berarti keputusan operasional yang disusun untuk menutup celah agar dokumen ini bisa dipakai; angka dan usulan tersebut dapat diubah pada review, tetapi bukan bagian kosong yang boleh diabaikan implementer.

---

## 1. Ringkasan produk

Game ini adalah RPG aksi pixel-art offline tentang orang dewasa yang bereinkarnasi ke dunia fantasi tanpa berkah khusus. Pemain memulai dari nol di desa pada benua Barat. Ia berburu monster, bergabung dengan guild, menjaga kebutuhan hidup, menambang, memancing, berkebun, berdagang, menjalin relasi dengan warga, lalu menjelajah empat kekaisaran manusia yang saling berdagang tetapi berada dalam ketegangan dingin.

### Pilar desain
1. **Mulai dari nol, kemajuan diperoleh.** Tidak ada cheat skill atau berkah dewi yang menyelesaikan masalah pemain.
2. **Setiap monster dan wilayah punya masa relevan.** Tingkat monster sengaja berjeda; pemain tidak dipaksa mengganti sasaran setiap naik satu level.
3. **Dunia luas dan fungsional.** Desa, kota, pelabuhan, klinik, toko, guild, tambang, rumah, dan distrik punya fungsi permainan yang nyata.
4. **Warga adalah orang tetap, bukan kerumunan acak.** Warga memiliki identitas, rumah tangga, pekerjaan, jadwal, relasi, dan dialog.
5. **Ramah kontrol, tegas pada sistem.** Battle menggunakan target-lock dan resolusi hit berbasis stat; tidak menggunakan proyektil bebas atau AoE pada rilis awal.
6. **Pixel art dengan bentuk karakter terjaga.** Kepala tidak berubah proporsi saat rambut dipendekkan, dicukur, atau diganti.

### Bukan bagian dari rilis awal
- PvP, co-op, server online, guild antarpemain, serta pernikahan antarpemain.
- NPC procedural yang muncul tanpa identitas.
- Peta dunia yang dibuat acak setiap kali dimainkan.
- Pertarungan dengan free-aim projectile, hitbox AoE, atau dodge aktif berbasis gerakan.

Fitur online dapat dirancang sebagai ekspansi kemudian; jangan membangun fitur online setengah jadi dalam rilis offline.

---

## 2. Cerita dan urutan pembukaan

### Premis
Pemain bereinkarnasi sebagai orang dewasa di dunia lain dan tetap mengingat kehidupan sebelumnya. Dewi menjelaskan dunia, tetapi tidak memberi berkah, senjata, kelas spesial, atau kekuatan gratis. Identitas, gender, penampilan, dan kemajuan karakter ditentukan pemain dan permainan.

### Prolog (urutan wajib)
1. Main menu menampilkan **“Tap Screen to Continue”**; di PC dapat dilengkapi petunjuk input keyboard/mouse.
2. Pemain memilih gender karakter dan membuat tampilan dasar.
3. Cutscene sinematik: pemain berdialog dengan dewi. Dewi menjelaskan konteks reinkarnasi dan dunia secukupnya; ia tidak memberi kekuatan khusus.
4. Pemain muncul di pepohonan di sekitar desa Barat.
5. Patroli penjaga desa menemukan dan menginterogasi pemain.
6. Pilihan dialog: **mengaku sebagai utusan dewi** atau **berpura-pura kehilangan ingatan**. Keduanya menuju pertemuan dengan kepala desa/ketua guild yang sama; yang berubah adalah dialog dan respons roleplay, bukan akses konten atau hasil utama.
7. Pemain ditempatkan sementara di desa untuk pulih. Ketua guild membuka permintaan berburu slime Lv. 3.
8. Tutorial memperkenalkan jalan, HUD, status kebutuhan, percakapan, guild, klinik, toko, dan peta tanpa memaksa semua kegiatan dilakukan sekaligus.

### Arah kampanye baseline
Ketegangan dingin antar-kekaisaran dan persaingan dagang memburuk ketika rute perdagangan serta wilayah berburu mengalami gangguan monster. Pemain mulai dari pekerjaan lokal, lalu menemukan bahwa gangguan lintas benua mengancam kestabilan politik. Ia membangun reputasi melalui guild, warga, pedagang, dan pemerintahan—bukan karena ramalan bahwa ia “pahlawan terpilih”. Boss perbatasan menjadi puncak tantangan tiap benua dan membuka perjalanan laut ke benua berikutnya.

Dewi diperlakukan sebagai figur yang dikenal di empat benua; tradisi dan upacara tiap kekaisaran dapat berbeda. Misteri di balik pola monster menjadi misteri utama kampanye; jawabannya ditahan sampai klimaks benua Timur.

---

## 3. Dunia, progresi, dan peta

### Empat kekaisaran
Semua bangsa berakal adalah manusia. Setiap benua memiliki kekaisaran, ibu kota, minimal empat desa, tambang, dan pelabuhan. Kekaisaran berdagang, memiliki sejarah konflik, dan pada masa permainan berada dalam ketegangan dingin—bukan perang total. Nama resmi kekaisaran, kota, dan desa dapat ditetapkan pada pass penamaan; label di bawah adalah nama geografis fungsional.

| Benua | Identitas | Rentang progresi | Akses berikutnya |
|---|---|---:|---|
| Barat | Tropis, hutan, rawa, padang, monster alamiah | Pemain mulai Lv. 1; hunt Lv. 3–47 | Boss Lv. 50 → kapal ke Utara |
| Utara | Salju, es, tundra, gletser | Hunt Lv. 53–97 | Boss Lv. 100 → kapal ke Selatan |
| Selatan | Gurun, oasis, ngarai, bukit kaca | Hunt Lv. 103–147 | Boss Lv. 150 → kapal ke Timur |
| Timur | Pegunungan berbatu, industri awal, besi/baja dan mesin uap | Hunt Lv. 153–197 | Boss Lv. 200 → akhir kampanye utama |

Kapal antarbenua berangkat dari pelabuhan tetap dan memerlukan ongkos. Rute utama dibuka setelah boss batas benua dikalahkan; ini menjaga urutan cerita dan mencegah pemain masuk ke area yang jauh melampaui levelnya. Pelabuhan juga memiliki jadwal, loket, papan rute, dan NPC staf.

### Aturan map hunt
- Satu map hunt memiliki **satu spesies monster utama**. Varian ukuran/elite boleh ada, tetapi tidak memperkenalkan spesies hunt lain pada map tersebut.
- Tingkat monster: `3, 5, 7; 13, 15, 17; 23, 25, 27; 33, 35, 37; 43, 45, 47`, lalu boss 50. Pola yang sama diteruskan pada benua berikutnya.
- Setiap spesies memiliki habitat dan masa relevan tersendiri. Monster tidak ditingkatkan tiap kali pemain naik level.
- Peta dibuat tangan dan terstruktur, bukan layout acak. “Dinamis” berarti terrain, air, high ground, jalur, landmark, objek, NPC, dan interaksi dapat dikomposisikan serta berkembang tanpa memaksa map berbentuk persegi atau satu layar.
- Kamera mengikuti pemain dan dapat menggulir antarbagian; batas map mengikuti kontur alam/gerbang, bukan kotak visual yang tampak sebagai batas buatan.

### Peta hunt benua Barat (tropis)
| Lv. | Map / habitat | Spesies utama |
|---:|---|---|
| 3 | Pinggiran Desa Rimba | Slime |
| 5 | Rawa Buluh | Snail rawa |
| 7 | Padang Rumput Emas | Ular rumput |
| 13 | Dataran Perbatasan Kekaisaran | Kelinci liar |
| 15 | Jalur Bambu | Babi hutan berduri |
| 17 | Kanopi Hijau | Kera kanopi |
| 23 | Hutan Anggrek | Belalang sembah anggrek |
| 25 | Rimba Kunang-Kunang | Kumbang bara |
| 27 | Muara Air Hitam | Buaya rawa |
| 33 | Tebing Akar Angin | Burung paruh pisau |
| 35 | Belukar Daun Dalam | Panther liar |
| 37 | Labirin Akar | Laba-laba akar berbisa |
| 43 | Kuil Tenggelam | Golem batu purba |
| 45 | Bukit Abu | Salamander bara |
| 47 | Kanopi Puncak | Wyvern kanopi |
| 50 | Arena Boss: Jantung Rimba | Colossus Rimba (boss) |

Rute awal yang sudah ditetapkan: desa → pinggiran slime → rawa snail → padang rumput snake → area kelinci di luar gerbang kekaisaran → ke utara menuju ibu kota. Wilayah hunt level lebih tinggi bercabang dari pusat wilayah Barat dan dibuka melalui izin guild/cerita.

### Layout desa awal
Desa awal dibuat sebagai area luas berliku yang dapat dijelajahi melewati beberapa layar, bukan layar tunggal atau grid kotak. Susunan baseline:
- Balai guild/kepala desa di jalur pusat; klinik dokter desa berada dekat balai agar rute pemulihan mudah ditemukan.
- Rumah pemain di tepi desa dengan plot kebun kosong yang terlihat dan dapat ditanami.
- Danau/kolam berada pada lekukan terrain di sisi desa; rumah NPC pemancing menghadap danau.
- Pasar kecil menghubungkan restaurant, blacksmith, toko umum dan area warga.
- Lahan perkebunan NPC berada di luar permukiman dan memiliki jalur ke rute rawa/padang.
- Entrance tambang di utara desa, pada high ground berbatu; jalur ke sana berliku dan diberi landmark.
- Rumah warga mengikuti kontur air, pohon dan bukit; pagar tidak membuat batas map persegi. Jembatan dan jalan tanah menghubungkan zona tanpa memblokir jalur eksplorasi.

### Peta hunt benua Utara (salju dan es)
| Lv. | Map / habitat | Spesies utama |
|---:|---|---|
| 53 | Hutan Batas Salju | Serigala beku |
| 55 | Ladang Salju | Kelinci salju |
| 57 | Kolam Beku | Kumbang es |
| 63 | Hutan Pinus Putih | Beruang putih |
| 65 | Lembah Kupu Badai | Ngengat badai salju |
| 67 | Ngarai Troll | Troll es |
| 73 | Retakan Gletser | Ular gletser |
| 75 | Tambang Kristal Terbuka | Golem kristal |
| 77 | Lereng Kucing Salju | Lynx salju |
| 83 | Gua Jaring Beku | Laba-laba gletser |
| 85 | Punggung Badai | Gagak badai |
| 87 | Tundra Mammoth | Mammoth tundra |
| 93 | Tebing Aurora | Harpy es |
| 95 | Laut Es Retak | Drake kutub |
| 97 | Hutan Yeti | Yeti purba |
| 100 | Arena Boss: Mahkota Gletser | Penjaga Boreal (boss) |

### Peta hunt benua Selatan (gurun)
| Lv. | Map / habitat | Spesies utama |
|---:|---|---|
| 103 | Bukit Kalajengking | Kalajengking pasir |
| 105 | Wadi Kadal Kaca | Kadal kaca |
| 107 | Padang Scarab | Scarab bukit pasir |
| 113 | Jalur Ular Pasir | Ular pasir |
| 115 | Oasis Pinggir | Jackal gurun |
| 117 | Lembah Fatamorgana | Ngengat fatamorgana |
| 123 | Gerbang Dune | Golem pasir |
| 125 | Cekungan Penggali | Cacing penggali |
| 127 | Bukit Kaca | Kumbang cermin |
| 133 | Ngarai Gema | Kelelawar ngarai |
| 135 | Oasis Dalam | Buaya oasis |
| 137 | Pusaran Pasir | Jin pasir |
| 143 | Dataran Obsidian | Rusa obsidian |
| 145 | Jalur Drake Merah | Drake gurun |
| 147 | Reruntuhan Sphinx | Sphinx penjaga |
| 150 | Arena Boss: Mahkota Matahari | Tiran Matahari (boss) |

### Peta hunt benua Timur (industrial awal)
| Lv. | Map / habitat | Spesies utama |
|---:|---|---|
| 153 | Kuburan Besi Tua | Anjing rongsok |
| 155 | Kebun Roda Gigi | Kumbang clockwork |
| 157 | Tambang Wisp | Wisp besi |
| 163 | Hutan Pipa Uap | Laba-laba uap |
| 165 | Lorong Bor | Mole pengebor |
| 167 | Pos Ksatria Kuningan | Ksatria kuningan |
| 173 | Bukit Magnet | Babi magnet |
| 175 | Ruang Ketel | Golem ketel |
| 177 | Jalur Rel Tinggi | Elang rel |
| 183 | Lembah Tungku | Salamander tungku |
| 185 | Jurang Rantai | Ular roda gigi |
| 187 | Benteng Pengecoran | Penjaga foundry |
| 193 | Badai Mesin | Mesin badai |
| 195 | Dataran Otomaton | Otomaton titan |
| 197 | Inti Pabrik Tua | Colossus aether |
| 200 | Arena Boss: Jantung Mesin | Penjaga Inti (boss) |

### Struktur kampanye utama
| Bab | Fokus wilayah | Tujuan pemain | Perkembangan cerita |
|---|---|---|---|
| Prolog | Desa awal Barat | Bertahan hidup, mengenal guild, membuka akses hunt | Pilihan jujur/bohong berbeda dialog, tetapi keduanya berujung ke kepala desa/ketua guild |
| I — Rute Barat | Kekaisaran Barat | Naik peringkat guild, menyelesaikan kontrak slime dan membuka jalur dagang | Monster mulai mengganggu rute dagang; pemain mendapat kepercayaan warga dan ibu kota |
| II — Perbatasan Utara | Kekaisaran Utara | Menyelesaikan kontrak hunt dan mengamankan suplai musim dingin | Persaingan dagang dan sejarah konflik muncul melalui dua pihak, tanpa memaksa pemain memilih perang |
| III — Jalur Selatan | Kekaisaran Selatan | Membuka rute oasis dan membantu permukiman gurun | Gangguan monster memperbesar sengketa sumber daya; bukti menunjukkan pola gangguan tidak lokal |
| IV — Mesin Timur | Kekaisaran Timur | Menyelidiki rel, tambang, dan mesin yang terganggu | Pola monster terhubung dengan aktivitas/artefak di pusat industri; pemain mencegah eskalasi konflik |
| Epilog | Empat kekaisaran | Menyelesaikan krisis utama dan memilih aktivitas pascaklimaks | Boss Lv. 200 dikalahkan; jalur dagang/perjanjian dipulihkan, dunia tetap dapat dijelajahi |

Semua bab dapat dikembangkan melalui quest utama, kontrak guild, pekerjaan militer, cerita keluarga/NPC, dan permintaan dagang. Pemain bukan “chosen one”; perubahan politik datang dari reputasi dan tindakan yang diperoleh selama bermain. Boss batas benua adalah penjaga/puncak ancaman setempat dan tidak otomatis menjadi penjahat politik.

### Lokasi wajib per benua
- Satu ibu kota dengan distrik militer, ekonomi/perdagangan, katedral suci, permukiman, bangsawan, dan istana di benteng dalam. Istana dijaga ketat dan aksesnya dikunci cerita/pangkat.
- Empat desa minimum; fungsi dan bioma tiap desa berbeda, bukan salinan visual.
- Satu tambang dengan beberapa lantai/segmen, bijih bertingkat, node yang dapat ditambang, dan monster hanya pada map/lantai yang secara eksplisit menentukannya.
- Pelabuhan kapal berbayar. Pada baseline peta pelabuhan adalah distrik/area ibu kota, bukan map berburu.
- Untuk empat benua: sedikitnya 60 map hunt + 4 arena boss + 16 map desa + 4 map ibu kota + 4 map tambang = **88 area inti**. Jika pelabuhan atau distrik kota dipisah sebagai map tersendiri, jumlah bertambah.

---

## 4. Pemain, kontrol, dan penyajian

### Kamera dan map
Baseline kamera adalah tampilan 2D pixel-art top-down/3⁄4 yang mengikuti karakter dan menggulir. Map tidak dibatasi satu layar. Terrain disusun secara modular: tanah, rumput, air, tebing/high ground, jembatan, jalan, pagar, bangunan, pohon, dan landmark. Jalur navigasi harus selalu jelas; dekorasi tidak boleh menutup collision atau pintu layanan.

### Kontrol
- **PC:** WASD/arrows untuk bergerak, mouse/keyboard untuk memilih target/interaksi/skill, tombol aksi dapat di-remap.
- **Mobile:** virtual analog untuk gerak; tombol serang, skill, interaksi, inventory, peta, status dan target-lock yang cukup besar untuk sentuhan.
- Tata letak input dipisahkan dari aturan gameplay; aksi yang sama dapat dicapai dengan mouse/keyboard maupun touch.
- Menu pembuka memakai teks Tap Screen to Continue pada touch dan padanan keyboard/mouse pada PC.

### Karakter dan kostumisasi
- **Karakter dasar sudah ada di fondasi proyek dan saat ini sudah memiliki rambut.** Karakter itu adalah sumber kebenaran visual; jangan menggambar ulang kepala/tubuh dari nol atau mengganti proporsi tanpa persetujuan.
- Kepala memiliki bentuk dan ukuran dasar yang stabil. Menghapus/mengganti rambut tidak boleh mengubah proporsi tengkorak atau membuat kepala gepeng.
- Rambut diperlakukan sebagai layer/silhouette yang dapat diganti terpisah dari kepala. Gaya pendek, botak, panjang, ikal, dan rambut NPC tua mengubah rambut, bukan bentuk kepala.
- Pilihan pemain: gender, warna/model rambut, baju, serta opsi wajah sesuai sistem asset dasar. Kumis/janggut tersedia bagi karakter/NPC dewasa yang sesuai.
- NPC memakai pipeline base-character yang sama, dengan variasi usia, warna, pakaian, rambut, janggut, profesi, dan siluet. Variasi harus menjaga proporsi kepala dan konsistensi pixel art.
- Animasi dan efek battle menjaga siluet pixel, keterbacaan target, dan proporsi sprite pada semua skala UI.

---

## 5. Battle dan progres karakter

### Aturan battle
- Battle real-time dengan pilihan target otomatis **musuh terdekat dalam jangkauan**; target dapat dikunci/dipilih ulang manual.
- Semua serangan dan skill membutuhkan target terkunci. Tidak ada free-aim projectile.
- Skill single-target memberi satu hit pada satu target.
- Skill multi-target memilih hingga **5 target yang memenuhi syarat dalam jangkauan**; setiap target menerima resolusi hit tersendiri. Ini **bukan AoE**: tidak ada radius ledakan atau splash damage.
- Contoh Warrior: pedang/tebasan energi muncul tepat pada target terkunci; skill multi-target dapat memunculkan efek pedang pada beberapa target terkunci.
- Tidak ada tombol/animasi dodge aktif. Dodge, hit, critical, armor, damage reduction, resistansi, dan pengurangan damage adalah stat/rumus.
- Monster memilih target dalam aggro range dan menjalankan serangan terkunci; tidak menggunakan proyektil fisika bebas.
- Gerak dipakai untuk navigasi dan penempatan posisi, bukan untuk menghindari serangan dengan timing. Setelah serangan terkunci/diproses, keberhasilan hit ditentukan oleh roll stat Hit vs Dodge; tidak ada i-frame, sidestep, atau dodge berbasis gerakan.

### Stat dan formula baseline
Stat inti: Level, HP/MaxHP, MP/MaxMP, Attack, Defense, Hit, Dodge, CritChance, CritDamage, DamageReduction, resistansi, Hunger, Thirst.
- Hit check dilakukan pada server hanya untuk online nanti; rilis offline menjalankan rumus lokal deterministik.
- `HitChance = clamp(100% + HitAttacker - DodgeDefender, 50%, 100%)`.
- Jika hit berhasil, `RawDamage = max(1, Attack + SkillPower - Defense)`; kalikan critical jika roll CritChance berhasil, lalu terapkan resistansi/damage reduction. DamageReduction dibatasi 75%; CritChance dibatasi 60%; Dodge dibatasi 50% agar boss selalu masih dapat dilawan.
- Stat tumbuh dari level, gear, skill/passive dan buff. Tidak ada sistem menghindar berbasis gerakan.

### Level, XP, dan kalah
- Level pemain 1–200. Monster hunt mengikuti tabel benua; boss level batas membuka perjalanan.
- Baseline XP: XP ke level berikutnya `100 + 25 × (level saat ini − 1)`. XP monster ditetapkan per spesies di data map, dengan reward terbesar untuk monster yang mendekati level pemain; monster jauh di bawah level memberi XP rendah.
- Boss memberi XP besar, material unik, dan membuka route/izin cerita ke benua selanjutnya.
- Saat kalah, pemain pingsan dan bangun di klinik desa/ibu kota terdekat yang sudah dibuka.
- Penalti baseline rilis: kehilangan 10% XP pada bar menuju level berikutnya, bukan 10% dari seluruh XP kumulatif; tidak turun level. Ini menafsirkan persetujuan “ya” pada rekomendasi penalti agar kekalahan bermakna tanpa menghapus banyak progres.
- Pemulihan klinik tidak boleh membuat death loop: pemain kembali dengan HP aman serta makanan/minuman minimum. Porridge klinik adalah item pemulihan dasar gratis ketika uang dan bekal habis.

### Skill dan perlengkapan
- Skill berbasis weapon discipline/guild training; tidak ada kelas terkunci yang dipilih permanen pada awal permainan.
- Senjata menentukan keluarga skill (contoh awal: Warrior/pedang). Skill memiliki target tunggal atau multi-target, biaya MP, cooldown, jangkauan, animasi, dan data power.
- Gear memiliki Attack/Defense serta bonus stat; rarity tidak menggantikan progres skill.
- Papan guild mengajarkan skill awal secara bertahap. Respec dapat dibuka dengan biaya agar build tidak menjadi jebakan permanen.

---

## 6. Survival, ekonomi, dan kegiatan sampingan

### Lapar dan haus
- Hunger dan Thirst masing-masing 0–1000; offline pause: tidak berkurang ketika game ditutup.
- Setiap 10 langkah pemain: −1 Hunger dan −1 Thirst. Satu langkah adalah satu unit jarak gerak gameplay (bukan satu frame); input kontinu mengakumulasi jarak dan idle tidak mengurangi kebutuhan.
- Setiap hit/serangan yang dilakukan pemain: −1 Hunger dan −1 Thirst. Multi-target menghitung tiap hit yang benar-benar diproses; pemanggilan skill tanpa hit tidak mengurangi bar.
- Pada 0, pemain pingsan dan dipulihkan di klinik. Tidak ada game over permanen.
- Air/makanan harus dapat dibeli atau didapat tanpa softlock. Klinik memberi bekal minimal untuk kembali ke desa/restaurant.
- Restaurant menjual makanan siap makan; minuman tersedia dari restaurant, sumur/sumber air yang dirancang aman, atau toko. Item memiliki nilai pemulihan tercantum di tooltip.

### Uang dan toko
- Mata uang tunggal untuk rilis awal.
- Sumber uang: guild hunt, menjual hasil berburu, ikan, panen, dan bijih; hadiah quest.
- Pengeluaran: makanan/minuman, joran, umpan, sekop, alat tambang, benih, gear, biaya layanan, kapal.
- Harga ditampilkan sebelum transaksi; transaksi offline tidak memakai premium currency, lootbox, atau timer online.
- Harga dasar dibuat konsisten lintas benua; variasi lokal hanya melalui supply, kualitas, dan item regional.

### Memancing
- Rumah NPC pemancing di dekat danau menjual joran dan umpan.
- Pemain dapat membeli umpan atau menggali cacing dengan sekop yang dibeli di blacksmith.
- Fishing adalah aktivitas aktif singkat yang dapat dimainkan dengan tombol/indikator sederhana di PC dan touch; tidak mengandalkan gerak mouse presisi.
- Ikan punya habitat, waktu/umpan yang disukai, nilai jual, dan kemungkinan kegunaan makanan/quest. Map kolam/danau dapat dijelajahi.

### Berkebun
- NPC pemilik lahan/perkebunan menjual benih.
- Pemain menanam pada plot kosong di sekitar rumahnya; plot menampilkan status tanah, benih, air, hari tumbuh, dan hasil.
- Pertumbuhan memakai hari dunia 30 menit gameplay; offline freeze. Panen dapat dimakan, dijual, diberikan sebagai hadiah, atau dipakai quest.
- Perkebunan NPC adalah lokasi layanan/quest, bukan pengganti kebun pribadi pemain.

### Menambang dan kerajinan
- Satu entrance tambang per benua; tambang terdiri atas lantai/segmen dengan bijih dan kesulitan yang meningkat sesuai rentang level benua.
- Pickaxe dibeli/diperbaiki melalui blacksmith. Node tambang punya tipe, jumlah, dan waktu respawn berbasis hari dunia.
- Hasil bijih dipakai untuk gear/upgrade di blacksmith atau dijual. Mine bukan satu ruangan dekoratif: ada loot, jalur, checkpoint, pintu terkunci, dan tujuan eksplorasi.

---

## 7. NPC, rumah, dan romansa

### Penduduk tetap
- Tidak ada NPC baru yang muncul acak. Setiap NPC memiliki ID persisten dan rumah/household yang ditetapkan.
- Desa awal menargetkan 20 warga total, termasuk pemilik toko, petualang, guild, keluarga, dan warga biasa. Rumah boleh dihuni beberapa orang secara masuk akal: pasangan, orang tua/anak, atau keluarga.
- Setiap ibu kota memakai baseline 120 warga persisten (20 per enam distrik utama) yang disesuaikan dengan fasilitas final. Setiap NPC minimum memiliki nama, usia, gender, profesi, rumah, jadwal, trait kepribadian, sapaan, dan relasi. NPC penting memiliki quest/dialog lebih dalam.
- Jadwal hari dunia 30 menit: rumah → kerja → makan/rekreasi → rumah. Jadwal boleh berubah oleh quest, cuaca, festival, sakit, atau status hubungan.
- Layanan bangunan benar-benar dioperasikan NPC dan mengikuti jadwal buka; bila pemilik tidak ada, ada petugas pengganti atau jam layanan yang terlihat.

### Fasilitas ibu kota
Enam distrik wajib: militer, ekonomi/perdagangan, katedral suci, permukiman, bangsawan, istana dalam benteng. Kota juga menyediakan guild petualang, klinik, restaurant/inn, blacksmith, pasar, hunian dan pelabuhan sebagai layanan/district subarea. Setiap fasilitas memiliki fungsi interaksi/quest, bukan hanya dekorasi.
- **Militer:** rekrutmen, latihan stat/skill, papan misi, pangkat, patroli, barak dan akses ke gerbang/arsenal.
- **Ekonomi/perdagangan:** pasar, pedagang berbagai barang, gudang/karavan, kontrak pasokan, penukaran hasil panen/ikan/bijih, serta informasi tarif kapal.
- **Katedral:** dialog/cerita kepercayaan, layanan pemulihan atau berkah non-cheat yang berbiaya/berbatas, kalender/festival, dan quest sosial. Tidak memberi kekuatan gratis yang melanggar premise “from zero”.
- **Permukiman:** rumah tangga warga, layanan harian, restaurant/inn/klinik/toko, rumor, hubungan keluarga dan quest lokal.
- **Bangsawan:** audiensi, reputasi, urusan pajak/dagang, undangan dan konflik diplomasi.
- **Istana dalam benteng:** ruang pemerintahan dan klimaks cerita; penjagaan/izin/pangkat menjadi gerbang gameplay.
- **Guild petualang:** lisensi, quest hunt, peringkat, reward, informasi level rekomendasi dan akses izin map.
- **Pelabuhan:** jadwal kapal, tujuan, tarif, tiket, NPC pekerja dan quest karavan laut.
- Jumlah NPC diturunkan dari service counter, jadwal shift, keluarga dan rumah yang benar-benar dihuni. Minimal satu pemilik/petugas untuk setiap fungsi layanan; fungsi vital harus memiliki petugas pengganti atau jadwal buka jelas.
- Pemain dapat melamar/bergabung dengan militer; pangkat memberi akses misi, latihan, dan distrik terbatas.
- Istana selalu dijaga; akses diberikan oleh quest/pangkat/izin, bukan karena pemain datang pertama kali.

### Relasi dan romansa
- Hanya NPC dewasa 18+ dapat memiliki jalur romansa. Anak/remaja hanya memiliki interaksi keluarga/non-romantis.
- Kandidat romansa adalah roster tetap, bukan hasil undian ulang pada tiap save. Status menikah, lajang, atau janda/duda diketahui melalui informasi/percakapan dan pengenalan yang cukup.
- Aturan rilis: pemain memilih gender; romansa NPC hanya dengan gender berlawanan sesuai aturan yang ditetapkan pengguna.
- Relasi naik melalui percakapan atau hadiah yang disukai. Per NPC: maksimum satu percakapan dan satu hadiah per hari dunia; setiap hari dunia 30 menit gameplay, berhenti saat offline. Cooldown berlaku per NPC dan per kategori aksi.
- Hadiah yang disukai memberi poin lebih besar; hadiah netral memberi poin kecil; hadiah yang jelas tidak disukai tidak memberi poin. Spam tidak mempercepat gauge.
- Jika NPC sudah menikah, indikator relasi menampilkan **“Sudah menikah”**; NPC tersebut bukan kandidat kecuali ditetapkan sebagai janda/duda atau alur khusus.
- Pemain hanya memiliki satu pasangan. Setelah menikah, pemain dapat tinggal di rumah sendiri dengan pasangan pindah masuk atau pindah ke rumah pasangan. Sistem rumah memperbarui penghuni dan kapasitas; tidak menduplikasi NPC.
- Pernikahan pemain–pemain adalah fitur ekspansi online, bukan rilis ini.

---

## 8. Main menu, HUD, audio-visual, dan kualitas

- Menu: Continue/New Game, Settings, Credits, Exit. “Tap Screen to Continue” adalah pintu masuk dari splash/cinematic sesuai kontrol platform.
- HUD: HP, MP, Hunger, Thirst, level/XP, target, skill, uang, quest tracker, mini-map/kompas, interaksi kontekstual.
- Target-lock menandai target tunggal; multi-target menampilkan setiap target yang terpilih dan indikator jumlah target.
- Semua bar menampilkan angka/ikon/warna; kebutuhan 0 memiliki peringatan yang jelas sebelum pingsan.
- Pixel art: konsistensi grid, palet per benua, silhouette monster/NPC terbaca, lighting berlapis yang tidak mengaburkan collision atau target.
- Lighting: siklus hari, lampu rumah/jalan, cahaya indoor, efek cuaca; dapat dimatikan/diturunkan untuk keterbacaan dan performa.
- Soundscape berbeda per bioma dan distrik. Audio indikator menyampaikan target-lock, hit/crit, kebutuhan rendah, layanan toko, kapal, dan boss.
- Accessibility: skala UI, rebind key, opsi kontras/high-contrast target, kontrol touch yang bisa diatur, pengurangan flash/shake, volume terpisah.

---

## 9. Struktur implementasi rilis offline

1. **Fondasi:** audit proyek/arsip game dasar, identifikasi engine, entry scene, karakter, aset dan sistem yang sudah ada. Pertahankan karakter dasar yang sudah ada beserta rambut yang telah terpasang; jangan menggambar ulang kepala/tubuh atau menimpa aset asli tanpa backup dan alasan terverifikasi.
   - Ukur/identifikasi siluet dan proporsi kepala sebelum membuat variasi. Rambut botak/pendek/panjang mengganti layer rambut saja; bentuk, tinggi, dan lebar kepala tidak boleh berubah atau gepeng.
   - Gunakan base character untuk varian NPC melalui variasi rambut/warna/pakaian/janggut modular. Jika asset tidak mendukung pemisahan layer, pilih perubahan sekecil mungkin dan laporkan keterbatasannya.
2. **Vertical slice desa:** menu, prolog, desa Barat, NPC tetap, guild, klinik, toko, hunger/thirst, satu map slime, combat lock-on, save/load.
3. **Loop desa lengkap:** fishing, farming, mining, rumah, keluarga NPC, relasi, uang, gear, quest, kota awal.
4. **Konten Barat:** 15 hunt maps, boss Lv. 50, ibu kota dan empat desa, port/kapal.
5. **Konten Utara, Selatan, Timur:** seluruh map hunt, desa, capital districts, tambang, boss, dan perjalanan berbayar.
6. **Polish:** kontrol PC/touch, UI, lighting, audio, balancing, save migration, optimisasi, regression test.

Urutan di atas adalah urutan implementasi internal, bukan pemangkasan visi; semua empat benua termasuk dalam target offline GDD. Implementer harus menyelesaikan setiap tahap dan menguji hasil sebelum berpindah, tetapi tetap bekerja dalam satu rangkaian run yang sama dan tidak berhenti pada mockup/stub.

### Save dan pause
- Save lokal persisten; autosave setelah transisi map, tidur/istirahat, quest penting, boss, transaksi besar, dan perubahan rumah/pernikahan.
- Waktu dunia dan cooldown sosial berhenti saat game ditutup atau pause. Hunger/thirst tidak berkurang offline.
- New Game menghasilkan satu roster NPC yang sama dan konsisten; status rumah/relasi tersimpan.

---

## 10. Kriteria penerimaan GDD untuk satu run

Rilis dianggap memenuhi baseline jika:
1. Menu dan prolog lengkap, termasuk pilihan gender dan cabang jujur/bohong yang kembali ke alur utama.
2. Pemain dapat menyelesaikan loop desa: quest slime, makan/minum, fishing, farming, mining, jual-beli, interaksi NPC, klinik.
3. Battle memakai target lock; single-target dan multi-target terpisah; multi-target tidak menghasilkan AoE; dodge dan damage/crit berasal dari stat.
4. Kekalahan mengirim pemain ke klinik, XP loss mengikuti aturan baseline dan tidak menimbulkan death loop.
5. Waktu sehari = 30 menit gameplay; offline membekukan waktu/kebutuhan.
6. NPC tetap terikat pada rumah/keluarga/jadwal; layanan kota dapat digunakan; relasi harian dan pernikahan NPC bekerja tanpa NPC duplikat.
7. Peta berbentuk organik, dapat digulir, punya terrain/air/high ground dan tidak dipaksa menjadi satu layar/kotak.
8. Keempat benua, level bands, 60 spesies hunt, empat boss, ibu kota, empat desa, tambang dan pelabuhan berbayar tercermin dalam content data/map.
9. Dapat dimainkan melalui input PC dan touch HUD; UI memberi petunjuk jelas.
10. Save/load mempertahankan pemain, inventori, level, kebutuhan, kalender aktif, NPC, rumah, quest dan relasi.
11. Tidak ada implementasi fitur online/PvP di rilis awal; dokumen online expansion terpisah.
12. Tidak ada layanan yang hanya dekoratif/stub tanpa interaksi, kecuali objek yang secara eksplisit ditandai dekorasi.

---

## 11. Prompt handoff untuk Arena.ai

```text
Tugas: Implementasikan GDD “Project Isekai Empat Benua — Rilis 1.0” secara lengkap dalam SATU run kerja. Jangan berhenti setelah rencana, mockup, atau vertical slice jika waktu/run masih tersedia.

Sumber proyek: https://github.com/overture24php/dragonwarriorsuperRPG
Prioritas arsip dasar: deepseek-pixel-revamp.zip.

Langkah wajib:
1. Audit arsip/proyek dasar terlebih dahulu: engine, struktur scene, aset, karakter dasar, sistem dan batas yang ada. Jangan mengarang path atau engine sebelum memeriksa. Pertahankan base character yang sudah ada beserta rambut yang telah terpasang; jangan menggambar ulang atau mengubah proporsi kepala. Perubahan botak/pendek/panjang hanya boleh mengubah rambut, tidak boleh membuat kepala gepeng. Jangan menimpa aset asli tanpa backup dan alasan terverifikasi.
2. Cocokkan proyek dengan GDD ini. Buat daftar gap singkat untuk dirimu, lalu langsung implementasikan sistem dan konten yang dibutuhkan tanpa menunggu klarifikasi untuk hal yang telah diputuskan di GDD.
3. Jika detail teknis tidak ditentukan, pilih opsi paling sederhana yang sesuai engine dan GDD; catat asumsi, tetapi jangan meninggalkan fitur inti sebagai stub.
4. Implementasikan sebagai offline single-player PC + mobile-touch. Jangan membangun server, PvP atau multiplayer dalam rilis ini.
5. Selesaikan sistem, map, data NPC, empat benua, boss, UI, input, save/load dan validasi berdasarkan kriteria penerimaan GDD. Gunakan data-driven tables untuk monster, NPC, item, skill, map, rumah, jadwal dan quest agar konten konsisten.
6. Uji project dengan tooling yang tersedia: launch/build, jalur prolog sampai desa, combat target-lock, kebutuhan, kematian/klinik, transaksi, kalender, interaksi relasi, save/load, transisi map dan kontrol touch/PC. Perbaiki error nyata sebelum menyatakan selesai.
7. Jangan menyatakan fitur selesai jika hanya UI kosong. Untuk fitur yang mustahil diwujudkan pada fondasi yang ada, laporkan blocker spesifik dan implementasikan alternatif terdekat yang tetap memenuhi perilaku GDD.
8. Akhiri dengan ringkasan perubahan, cara menjalankan/menguji, hasil test aktual, dan daftar batasan yang benar-benar tersisa. Jangan melakukan perubahan yang tidak diminta di luar proyek game.
```

---

## 12. Register keputusan

### Ditetapkan pengguna
- Rilis pertama offline; PC dan mobile touch menjadi sasaran. Fitur online/PvP/pernikahan antarpemain ditunda.
- Empat benua masing-masing memiliki kekaisaran manusia sendiri; ada sejarah konflik, hubungan dagang, dan ketegangan dingin.
- Protagonis dewasa bereinkarnasi tanpa berkah khusus dan mengingat hidup sebelumnya.
- Satu hari dunia berlangsung 30 menit gameplay; waktu/kebutuhan membeku saat offline.
- Battle target-lock; single-target dan multi-target dibedakan; semua target skill harus berada dalam jangkauan; tidak ada AoE atau free-fly projectile.
- Dodge, damage reduction, crit, dan akurasi adalah stat, bukan tombol/gerakan dodge aktif.
- Lapar/haus maksimum 1000; −1 tiap 10 langkah dan −1 per hit yang dilakukan pemain; pada 0 pingsan ke klinik.
- Monster hunt mengikuti pola level dan satu spesies utama per map; boss batas benua Lv. 50/100/150/200.
- Setiap benua memiliki satu ibu kota, minimal empat desa, tambang dan pelabuhan; kapal antarbenua berbayar dan progresi mengikuti boss.
- Desa awal sekitar 20 warga, rumah tangga dapat berbagi rumah; roster tetap dan tidak ada NPC baru acak.
- Romansa dewasa saja, mengikuti aturan pasangan berlawanan gender, gauge melalui percakapan/hadiah, satu pasangan, pilihan tempat tinggal setelah menikah.

### Baseline desain yang diisi agar implementasi tidak memiliki lubang
- Judul kerja, kamera top-down/3⁄4, urutan akses Barat → Utara → Selatan → Timur, dan cerita gangguan monster yang mengancam jalur dagang.
- Dewi dikenal di semua benua dengan tradisi regional; misteri pola monster terungkap pada klimaks Timur.
- Satu percakapan dan satu hadiah per NPC per hari dunia; kandidat romansa ditetapkan pada roster, bukan diundi ulang.
- Skill multi-target dibatasi maksimum lima target eligible per cast; hit dihitung terpisah dan tetap bukan AoE.
- XP loss saat kalah sebesar 10% XP pada bar level aktif tanpa de-level; rumus XP/kerusakan dan jumlah 120 warga ibu kota adalah nilai baseline untuk balancing.
- Empat arena boss dan layout fasilitas desa/kota dirancang sebagai konten terpisah. Nama resmi benua, kota, desa, dewi, dan boss tetap dapat diganti pada tahap naming tanpa mengubah sistem.

## 13. Referensi konseptual

- Ringkasan konvensi isekai—perpindahan/reinkarnasi ke dunia lain, latar fantasi, serta variasi penggunaan sistem RPG: [Isekai](https://en.wikipedia.org/wiki/Isekai).
- Ringkasan genre fantasy dan pembangunan dunia sekunder: [Fantasy](https://en.wikipedia.org/wiki/Fantasy).

Referensi dipakai sebagai konteks genre, bukan daftar kewajiban atau alasan menyalin cerita/karakter karya tertentu. Identitas akhir, nama, dialog, desain monster, dan lore harus orisinal.
