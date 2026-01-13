<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kuis Pengetahuan Umum Dasar</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            background-color: #f0f0f0;
            margin: 0;
            padding: 20px;
            box-sizing: border-box;
        }

        .quiz-container {
            background-color: white;
            padding: 30px;
            border-radius: 10px;
            box-shadow: 0 0 15px rgba(0, 0, 0, 0.2);
            width: 100%;
            max-width: 600px;
            text-align: center;
        }

        h1 {
            color: #333;
            margin-bottom: 10px;
        }

        #completion-message {
            color: #28a745;
            font-size: 1.2em;
            font-weight: bold;
            margin-top: 5px;
            margin-bottom: 20px;
        }

        .question-counter-text {
            font-size: 0.9em;
            color: #666;
            margin-bottom: 20px;
        }

        #question-container {
            margin-bottom: 20px;
        }

        #question {
            font-size: 1.5em;
            font-weight: bold;
            margin-bottom: 25px;
            color: #444;
        }

        .btn-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 10px;
            margin-bottom: 20px;
        }

        .btn {
            background-color: #007bff;
            color: white;
            border: none;
            padding: 12px 15px;
            border-radius: 5px;
            cursor: pointer;
            font-size: 1em;
            transition: background-color 0.2s ease, box-shadow 0.2s ease;
            word-wrap: break-word;
            min-height: 50px;
            display: flex;
            align-items: center;
            justify-content: center;
            outline: none;
            font-weight: bold;
        }

        .btn:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q) { background-color: #007bff; }
        .btn:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):focus {
            background-color: #007bff;
            box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.5);
        }
        .btn:not([disabled]):not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):hover {}
        .btn:not([disabled]):not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):focus:hover {
            background-color: #007bff;
            box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.5);
        }

        .btn.correct { background-color: #28a745 !important; box-shadow: none; }
        .btn.correct:hover { background-color: #218838 !important; }
        .btn.correct:focus {
            background-color: #28a745 !important;
            box-shadow: 0 0 0 3px rgba(40, 167, 69, 0.6) !important;
        }

        .btn.wrong { background-color: #dc3545 !important; box-shadow: none; }
        .btn.wrong:hover { background-color: #c82333 !important; }
        .btn.wrong:focus {
            background-color: #dc3545 !important;
            box-shadow: 0 0 0 3px rgba(220, 53, 69, 0.6) !important;
        }

        .btn:disabled {
            cursor: not-allowed;
            opacity: 0.65;
        }
        /* Adjusted to not conflict with new button's disabled state if it's not a skip-btn or answer btn */
        .btn:disabled:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q) {
            background-color: #6c757d !important;
            color: #ccc !important;
        }


        .controls {
            display: flex;
            justify-content: center;
            gap: 10px;
        }

        #skip-navigation-controls {
            justify-content: space-between; /* Adjusted to space-around or similar if needed for 3 buttons */
            margin-top: 40px;
            margin-bottom: 10px;
        }

        .skip-btn { /* This style is for prev-50 and next-50 */
            background-color: #28a745; /* Green */
            color: white;
            padding: 8px 12px;
            font-size: 0.9em;
            min-width: 80px; /* Ensures same width for all skip-type buttons */
        }
        .skip-btn:hover {
            background-color: #218838; /* Darker Green */
            color: white;
        }
        .skip-btn:disabled { /* Default disabled for green skip buttons */
            background-color: #a3d8b0 !important;
            color: #e9f5ec !important;
            /* cursor: not-allowed; is inherited from .btn:disabled */
            /* opacity: 0.65; is inherited from .btn:disabled */
        }

        /* New button style for "Previous Question" */
        .btn-prev-q {
            background-color: #5F9EA0; /* CadetBlue - "biru terang" */
            color: white; /* Text color */
            padding: 8px 12px; /* Same padding as skip-btn */
            font-size: 0.9em; /* Same font size as skip-btn */
            min-width: 80px; /* Same min-width as skip-btn */
        }
        .btn-prev-q:hover:not([disabled]) {
            background-color: #4682B4; /* SteelBlue - darker for hover */
            color: white;
        }
        .btn-prev-q:disabled {
            background-color: #B0C4DE !important; /* LightSteelBlue - for disabled state */
            color: #666666 !important; /* Darker text for readability on light blue */
            /* opacity will be applied by .btn:disabled */
        }


        .hide { display: none !important; }
    </style>
</head>
<body>
    <div class="quiz-container">
        <h1>Pengetahuan Umum Dasar</h1>
        <p id="completion-message" class="hide">Selamat Kuis Sudah Selesai 🎉</p>
        <div id="initial-controls" class="controls">
            <button id="start-btn" class="btn">Mulai</button>
            <button id="continue-btn" class="btn hide">Lanjutkan</button>
        </div>
        <div id="question-counter" class="question-counter-text hide">0/0</div>
        <div id="question-container" class="hide">
            <div id="question">Kata Bahasa Inggris</div>
            <div id="answer-buttons" class="btn-grid">
            </div>
            <div id="skip-navigation-controls" class="controls hide">
                <button id="prev-50-btn" class="btn skip-btn">&laquo; 50</button>
                <button id="prev-question-btn" class="btn btn-prev-q">&lt;</button> <button id="next-50-btn" class="btn skip-btn">50 &raquo;</button>
            </div>
        </div>
    </div>

    <script>
        const startButton = document.getElementById('start-btn');
        const continueButton = document.getElementById('continue-btn');
        const initialControls = document.getElementById('initial-controls');
        const completionMessageElement = document.getElementById('completion-message');
        const questionContainerElement = document.getElementById('question-container');
        const questionElement = document.getElementById('question');
        const answerButtonsElement = document.getElementById('answer-buttons');
        const questionCounterElement = document.getElementById('question-counter');

        const skipNavigationControls = document.getElementById('skip-navigation-controls');
        const prev50Button = document.getElementById('prev-50-btn');
        const prevQuestionButton = document.getElementById('prev-question-btn'); // Referensi untuk tombol baru
        const next50Button = document.getElementById('next-50-btn');
        const JUMP_AMOUNT = 50;

        let orderedQuestions, currentQuestionIndex;
        let score = 0;
        let questionTimeout;

        // Daftar kata mentah dari PDF (Inggris: Indonesia) - Total 1580 kata
        const rawVocabularyList = [


  { "en": "Apa Itu 'I2C' (Inter-Integrated Circuit)?", "id": "Cara Kirim Data Pakai Dua Kabel." },
  { "en": "Apa Itu 'SPI' (Serial Peripheral Interface)?", "id": "Kirim Data Cepat Lewat Empat Kabel." },
  { "en": "Apa Itu 'UART' (Universal Asynchronous Receiver-Transmitter)?", "id": "Kirim Data Tanpa Kabel Detak Waktu." },
  { "en": "Apa Itu 'GPIO' (General Purpose Input/Output)?", "id": "Colokan Serbaguna Untuk Masuk Keluar Data." },
  { "en": "Apa Itu 'Interrupt' (Interupsi)?", "id": "Perintah Berhenti Sebentar Untuk Tugas Penting." },
  { "en": "Apa Itu 'DMA' (Direct Memory Access)?", "id": "Pindah Data Tanpa Ganggu Otak Prosesor." },
  { "en": "Apa Itu 'Bootloader'?", "id": "Program Pertama Saat Alat Baru Nyala." },
  { "en": "Apa Itu 'JTAG'?", "id": "Colokan Untuk Tes Dan Perbaiki Chip." },
  { "en": "Apa Itu 'Bitrate'?", "id": "Kecepatan Kirim Data Per Detik." },
  { "en": "Apa Itu 'Latency' (Latensi)?", "id": "Waktu Tunggu Sampai Data Sampai." },
  { "en": "Apa Itu 'Throughput'?", "id": "Jumlah Data Yang Berhasil Terkirim." },
  { "en": "Apa Itu 'Half-Duplex'?", "id": "Bicara Gantian Seperti Radio HT." },
  { "en": "Apa Itu 'Full-Duplex'?", "id": "Bicara Bersamaan Seperti Telepon Biasa." },
  { "en": "Apa Itu 'Simplex'?", "id": "Komunikasi Cuma Satu Arah Saja." },
  { "en": "Apa Itu 'Packet Loss'?", "id": "Data Hilang Di Tengah Jalan." },
  { "en": "Apa Itu 'Protocol Overhead'?", "id": "Data Tambahan Untuk Atur Pengiriman." },
  { "en": "Apa Itu 'IoT' (Internet of Things)?", "id": "Benda Mati Yang Terhubung Internet." },
  { "en": "Apa Itu 'Edge Computing'?", "id": "Olah Data Di Dekat Alatnya Langsung." },
  { "en": "Apa Itu 'Cloud Computing'?", "id": "Sewa Komputer Lewat Jaringan Internet." },
  { "en": "Apa Itu 'Big Data'?", "id": "Data Sangat Banyak Dan Rumit." },
  { "en": "Apa Itu 'Silicon Carbide' (SiC)?", "id": "Bahan Chip Tahan Tegangan Tinggi." },
  { "en": "Apa Itu 'Gallium Nitride' (GaN)?", "id": "Bahan Chip Yang Kerjanya Sangat Cepat." },
  { "en": "Apa Itu 'Dead Time'?", "id": "Jeda Aman Biar Tidak Korslet." },
  { "en": "Apa Itu 'Gate Driver'?", "id": "Penguat Sinyal Untuk Buka Tutup Transistor." },
  { "en": "Apa Itu 'Bootstrap Circuit'?", "id": "Rangkaian Pemicu Transistor Bagian Atas." },
  { "en": "Apa Itu 'Decoupling Capacitor'?", "id": "Penstabil Listrik Biar Arus Tenang." },
  { "en": "Apa Itu 'Ferrite Bead'?", "id": "Manik Manik Peredam Gangguan Frekuensi." },
  { "en": "Apa Itu 'Varistor' (MOV)?", "id": "Pelindung Alat Dari Lonjakan Listrik." },
  { "en": "Apa Itu 'TVS Diode'?", "id": "Dioda Penahan Lonjakan Listrik Cepat." },
  { "en": "Apa Itu 'Resettable Fuse' (PTC)?", "id": "Sekring Yang Bisa Nyambung Sendiri." },
  { "en": "Apa Itu 'Relay Solid State' (SSR)?", "id": "Sakelar Listrik Tanpa Gerak Fisik." },
  { "en": "Apa Itu 'Contactor'?", "id": "Sakelar Besar Untuk Mesin Pabrik." },
  { "en": "Apa Itu 'Solenoid'?", "id": "Kumparan Yang Bisa Mendorong Benda." },
  { "en": "Apa Itu 'Toroidal Transformer'?", "id": "Trafo Bulat Bentuk Donat Efisien." },
  { "en": "Apa Itu 'Accelerometer'?", "id": "Alat Ukur Percepatan Atau Guncangan." },
  { "en": "Apa Itu 'Gyroscope'?", "id": "Alat Ukur Putaran Atau Rotasi." },
  { "en": "Apa Itu 'Magnetometer'?", "id": "Alat Ukur Kekuatan Magnet Bumi." },
  { "en": "Apa Itu 'IMU' (Inertial Measurement Unit)?", "id": "Gabungan Sensor Gerak Dan Putaran." },
  { "en": "Apa Itu 'Strain Gauge'?", "id": "Sensor Untuk Ukur Regangan Benda." },
  { "en": "Apa Itu 'Piezoelectric Effect'?", "id": "Tekan Benda Keluar Listriknya." },
  { "en": "Apa Itu 'NTC Thermistor'?", "id": "Sensor Suhu, Panas Hambatan Turun." },
  { "en": "Apa Itu 'PTC Thermistor'?", "id": "Sensor Suhu, Panas Hambatan Naik." },
  { "en": "Apa Itu 'Photodiode'?", "id": "Komponen Yang Ubah Cahaya Jadi Listrik." },
  { "en": "Apa Itu 'LDR'?", "id": "Sensor Cahaya Yang Berubah Hambatannya." },
  { "en": "Apa Itu 'Depth of Discharge'?", "id": "Sisa Kapasitas Baterai Yang Terpakai." },
  { "en": "Apa Itu 'C-Rate'?", "id": "Kecepatan Isi Atau Kuras Baterai." },
  { "en": "Apa Itu 'Cell Balancing'?", "id": "Menyamakan Isi Semua Baterai Pack." },
  { "en": "Apa Itu 'Thermal Runaway'?", "id": "Baterai Panas Sekali Sampai Terbakar." },
  { "en": "Apa Itu 'LiFePO4' (LFP)?", "id": "Jenis Baterai Lithium Yang Lebih Aman." },
  { "en": "Apa Itu 'NMC Battery'?", "id": "Baterai Tenaga Besar Untuk Kendaraan." },
  { "en": "Apa Itu 'Anode'?", "id": "Kutub Tempat Arus Keluar Baterai." },
  { "en": "Apa Itu 'Cathode'?", "id": "Kutub Tempat Arus Masuk Baterai." },
  { "en": "Apa Itu 'Electrolyte'?", "id": "Cairan Penghantar Listrik Di Baterai." },
  { "en": "Apa Itu 'Separator'?", "id": "Penyekat Tipis Antar Kutub Baterai." },
  { "en": "Apa Itu 'Vector Control' (FOC)?", "id": "Cara Pintar Mengatur Putaran Motor." },
  { "en": "Apa Itu 'Cogging'?", "id": "Gerakan Tersendat Sendat Pada Motor." },
  { "en": "Apa Itu 'Gear Ratio'?", "id": "Perbandingan Gigi Depan Dan Belakang." },
  { "en": "Apa Itu 'Torque Constant'?", "id": "Kekuatan Putar Per Ampere Arus." },
  { "en": "Apa Itu 'Kv Rating'?", "id": "Kecepatan Putar Motor Per Volt." },
  { "en": "Apa Itu 'Substation'?", "id": "Gardu Besar Penurun Tegangan Listrik." },
  { "en": "Apa Itu 'Switchgear'?", "id": "Alat Pemutus Dan Pelindung Listrik Besar." },
  { "en": "Apa Itu 'Smart Meter'?", "id": "Meteran Listrik Pintar Digital Otomatis." },
  { "en": "Apa Itu 'Net Metering'?", "id": "Jual Beli Listrik Rumah Ke PLN." },
  { "en": "Apa Itu 'Islanding'?", "id": "Rumah Tetap Nyala Saat PLN Mati." },
  { "en": "Apa Itu 'Nyquist Rate'?", "id": "Kecepatan Minimal Rekam Sinyal Digital." },
  { "en": "Apa Itu 'Fourier Transform'?", "id": "Ubah Grafik Waktu Jadi Grafik Frekuensi." },
  { "en": "Apa Itu 'Bode Plot'?", "id": "Grafik Respon Alat Terhadap Frekuensi." },
  { "en": "Apa Itu 'Step Response'?", "id": "Reaksi Alat Saat Dinyalakan Mendadak." },
  { "en": "Apa Itu 'Modulation'?", "id": "Menitipkan Data Ke Gelombang Radio." },
  { "en": "Apa Itu 'AM' (Amplitude Modulation)?", "id": "Radio Yang Ubah Tinggi Gelombang." },
  { "en": "Apa Itu 'FM' (Frequency Modulation)?", "id": "Radio Yang Ubah Rapat Gelombang." },
  { "en": "Apa Itu 'Phase Modulation'?", "id": "Ubah Fase Gelombang Untuk Kirim Data." },
  { "en": "Apa Itu 'IP67'?", "id": "Tahan Debu Dan Masuk Air." },
  { "en": "Apa Itu 'IP68'?", "id": "Tahan Rendam Air Lebih Dalam." },
  { "en": "Apa Itu 'ISO 9001'?", "id": "Sertifikat Standar Kualitas Internasional." },
  { "en": "Apa Itu 'Six Sigma'?", "id": "Cara Kurangi Cacat Produksi Pabrik." },
  { "en": "Apa Itu 'Root Cause Analysis'?", "id": "Cari Biang Kerok Masalah Utama." },
  { "en": "Apa Itu 'FMEA'?", "id": "Analisis Kemungkinan Alat Bakal Rusak." },
  { "en": "Apa Itu 'Open Circuit'?", "id": "Kabel Putus Arus Tak Mengalir." },
  { "en": "Apa Itu 'Parallel Circuit'?", "id": "Pasang Komponen Secara Berjejer." },
  { "en": "Apa Itu 'Series Circuit'?", "id": "Pasang Komponen Secara Sambung Menyambung." },
  { "en": "Apa Itu 'Voltage Drop'?", "id": "Tegangan Turun Karena Kabel Panjang." },
  { "en": "Apa Itu 'Heat Sink'?", "id": "Logam Pendingin Komponen Elektronik." },
  { "en": "Apa Itu 'Thermal Paste'?", "id": "Krim Penghantar Panas Ke Pendingin." },
  { "en": "Apa Itu 'Soldering Iron'?", "id": "Alat Pemanas Untuk Lelehkan Timah." },
  { "en": "Apa Itu 'Flux'?", "id": "Cairan Pembersih Agar Timah Menempel." },
  { "en": "Apa Itu 'Desoldering Pump'?", "id": "Alat Sedot Timah Yang Cair." },
  { "en": "Apa Itu 'Breadboard'?", "id": "Papan Coba Rangkaian Tanpa Solder." },
  { "en": "Apa Itu 'Jumper Wire'?", "id": "Kabel Kecil Penghubung Jalur Rangkaian." },
  { "en": "Apa Itu 'Schematic Diagram'?", "id": "Gambar Peta Jalur Listrik." },
  { "en": "Apa Itu 'Bill of Materials'?", "id": "Daftar Belanja Komponen Proyek." },
  { "en": "Apa Itu 'Datasheet'?", "id": "Buku Manual Spesifikasi Komponen." },
  { "en": "Apa Itu 'Footprint'?", "id": "Bentuk Kaki Komponen Di Papan." },
  { "en": "Apa Itu 'Gerber File'?", "id": "File Gambar Untuk Cetak PCB." },
  { "en": "Apa Itu 'Via'?", "id": "Lubang Tembus Antar Lapisan PCB." },
  { "en": "Apa Itu 'Trace'?", "id": "Jalur Tembaga Penghantar Listrik Di Papan." },
  { "en": "Apa Itu 'Ground Plane'?", "id": "Area Tembaga Luas Untuk Ground." },
  { "en": "Apa Itu 'Test Point'?", "id": "Titik Logam Untuk Cek Tegangan." },
  { "en": "Apa Itu 'Multilayer PCB'?", "id": "Papan Sirkuit Berlapis Lapis." },
  { "en": "Apa Itu 'Resistor'?", "id": "Penghambat Aliran Arus Listrik." },
  { "en": "Apa Itu 'Variable Resistor' (Potensiometer)?", "id": "Hambatan Yang Bisa Diubah Putar." },
  { "en": "Apa Itu 'Capacitor' (Kapasitor)?", "id": "Penyimpan Setrum Listrik Sementara." },
  { "en": "Apa Itu 'Inductor' (Induktor)?", "id": "Gulungan Kawat Penyimpan Medan Magnet." },
  { "en": "Apa Itu 'Diode' (Dioda)?", "id": "Katup Listrik Cuma Satu Arah." },
  { "en": "Apa Itu 'LED' (Light Emitting Diode)?", "id": "Dioda Yang Bisa Mengeluarkan Cahaya." },
  { "en": "Apa Itu 'Transistor'?", "id": "Sakelar Elektronik Dan Penguat Sinyal." },
  { "en": "Apa Itu 'Integrated Circuit' (IC)?", "id": "Ribuan Komponen Dalam Satu Chip Kecil." },
  { "en": "Apa Itu 'PCB' (Printed Circuit Board)?", "id": "Papan Tempat Menaruh Komponen Elektronik." },
  { "en": "Apa Itu 'Fuse' (Sekring)?", "id": "Pemutus Arus Kalau Ada Korslet." },
  { "en": "Apa Itu 'Switch' (Sakelar)?", "id": "Alat Sambung Putus Aliran Listrik." },
  { "en": "Apa Itu 'Relay'?", "id": "Sakelar Yang Digerakkan Oleh Magnet." },
  { "en": "Apa Itu 'Battery' (Baterai)?", "id": "Tabung Penyimpan Energi Listrik Kimia." },
  { "en": "Apa Itu 'Transformer' (Trafo)?", "id": "Alat Naik Turunkan Tegangan Listrik." },
  { "en": "Apa Itu 'Motor DC'?", "id": "Mesin Putar Pakai Arus Searah." },
  { "en": "Apa Itu 'Motor AC'?", "id": "Mesin Putar Pakai Arus Bolak Balik." },
  { "en": "Apa Itu 'Generator'?", "id": "Mesin Pembuat Listrik Dari Gerakan." },
  { "en": "Apa Itu 'Solar Panel'?", "id": "Alat Ubah Cahaya Matahari Jadi Listrik." },
  { "en": "Apa Itu 'Inverter'?", "id": "Pengubah Arus Searah Jadi Bolak Balik." },
  { "en": "Apa Itu 'Rectifier' (Adaptor)?", "id": "Pengubah Arus Bolak Balik Jadi Searah." },
  { "en": "Apa Itu 'Multimeter'?", "id": "Alat Ukur Listrik Serba Bisa." },
  { "en": "Apa Itu 'Oscilloscope'?", "id": "Alat Lihat Bentuk Gelombang Listrik." },
  { "en": "Apa Itu 'Solder'?", "id": "Timah Cair Untuk Sambung Kabel." },
  { "en": "Apa Itu 'Wire Stripper'?", "id": "Tang Pengupas Kulit Kabel." },
  { "en": "Apa Itu 'Crimping Tool'?", "id": "Tang Penjepit Kepala Kabel." },
  { "en": "Apa Itu 'Voltage' (Tegangan)?", "id": "Tekanan Yang Mendorong Listrik Jalan." },
  { "en": "Apa Itu 'Current' (Arus)?", "id": "Aliran Listrik Yang Sedang Lewat." },
  { "en": "Apa Itu 'Resistance' (Hambatan)?", "id": "Tingkat Sulitnya Listrik Untuk Lewat." },
  { "en": "Apa Itu 'Power' (Daya)?", "id": "Tenaga Listrik Yang Dipakai Alat." },
  { "en": "Apa Itu 'Frequency' (Frekuensi)?", "id": "Banyaknya Getaran Listrik Per Detik." },
  { "en": "Apa Itu 'Wavelength' (Panjang Gelombang)?", "id": "Jarak Antara Dua Puncak Gelombang." },
  { "en": "Apa Itu 'Amplitude'?", "id": "Tinggi Rendahnya Suatu Gelombang." },
  { "en": "Apa Itu 'Phase' (Fasa)?", "id": "Posisi Awal Suatu Gelombang." },
  { "en": "Apa Itu 'Signal' (Sinyal)?", "id": "Listrik Yang Membawa Informasi." },
  { "en": "Apa Itu 'Noise' (Derau)?", "id": "Gangguan Suara Atau Sinyal Kotor." },
  { "en": "Apa Itu 'Analog'?", "id": "Sinyal Yang Berubah Secara Halus." },
  { "en": "Apa Itu 'Digital'?", "id": "Sinyal Putus Putus Angka Nol Satu." },
  { "en": "Apa Itu 'Binary' (Biner)?", "id": "Bahasa Mesin Cuma Nol Dan Satu." },
  { "en": "Apa Itu 'Bit'?", "id": "Satu Angka Biner Terkecil." },
  { "en": "Apa Itu 'Byte'?", "id": "Kumpulan Delapan Angka Bit." },
  { "en": "Apa Itu 'Hexadecimal'?", "id": "Sistem Hitungan Berbasis Enam Belas." },
  { "en": "Apa Itu 'Logic Gate' (Gerbang Logika)?", "id": "Pengolah Keputusan Sinyal Digital." },
  { "en": "Apa Itu 'AND Gate'?", "id": "Output Nyala Jika Semua Input Nyala." },
  { "en": "Apa Itu 'OR Gate'?", "id": "Output Nyala Jika Salah Satu Nyala." },
  { "en": "Apa Itu 'NOT Gate' (Inverter)?", "id": "Pembalik Kondisi, Nyala Jadi Mati." },
  { "en": "Apa Itu 'NAND Gate'?", "id": "Kebalikan Dari Gerbang AND." },
  { "en": "Apa Itu 'NOR Gate'?", "id": "Kebalikan Dari Gerbang OR." },
  { "en": "Apa Itu 'XOR Gate'?", "id": "Nyala Jika Input Beda Kondisi." },
  { "en": "Apa Itu 'Truth Table' (Tabel Kebenaran)?", "id": "Daftar Hasil Logika Benar Salah." },
  { "en": "Apa Itu 'Flip-Flop'?", "id": "Penyimpan Memori Satu Bit." },
  { "en": "Apa Itu 'Counter'?", "id": "Alat Penghitung Pulsa Listrik." },
  { "en": "Apa Itu 'Timer'?", "id": "Alat Pengatur Waktu Otomatis." },
  { "en": "Apa Itu 'Register'?", "id": "Tempat Simpan Data Di Prosesor." },
  { "en": "Apa Itu 'Memory' (Memori)?", "id": "Gudang Penyimpan Data Elektronik." },
  { "en": "Apa Itu 'RAM' (Random Access Memory)?", "id": "Memori Kerja Yang Hilang Saat Mati." },
  { "en": "Apa Itu 'ROM' (Read Only Memory)?", "id": "Memori Tetap Yang Tidak Bisa Diubah." },
  { "en": "Apa Itu 'Flash Memory'?", "id": "Memori Simpan Data Seperti Flashdisk." },
  { "en": "Apa Itu 'Hard Drive' (HDD)?", "id": "Penyimpan Data Pakai Piringan Magnet." },
  { "en": "Apa Itu 'Solid State Drive' (SSD)?", "id": "Penyimpan Data Cepat Tanpa Gerak." },
  { "en": "Apa Itu 'CPU' (Processor)?", "id": "Otak Utama Dari Komputer." },
  { "en": "Apa Itu 'Microcontroller'?", "id": "Komputer Kecil Pengendali Alat." },
  { "en": "Apa Itu 'Sensor'?", "id": "Indra Perasa Untuk Mesin." },
  { "en": "Apa Itu 'Actuator' (Aktuator)?", "id": "Alat Penggerak Fisik Pada Robot." },
  { "en": "Apa Itu 'Transducer'?", "id": "Pengubah Energi Jadi Sinyal Listrik." },
  { "en": "Apa Itu 'Thermocouple'?", "id": "Sensor Suhu Dari Dua Logam." },
  { "en": "Apa Itu 'Microphone'?", "id": "Pengubah Suara Jadi Listrik." },
  { "en": "Apa Itu 'Speaker'?", "id": "Pengubah Listrik Jadi Suara." },
  { "en": "Apa Itu 'Antenna'?", "id": "Penangkap Atau Pengirim Gelombang Radio." },
  { "en": "Apa Itu 'Bluetooth'?", "id": "Koneksi Nirkabel Jarak Dekat." },
  { "en": "Apa Itu 'Wi-Fi'?", "id": "Jaringan Internet Tanpa Kabel." },
  { "en": "Apa Itu 'NFC'?", "id": "Komunikasi Tempel Jarak Sangat Dekat." },
  { "en": "Apa Itu 'RFID'?", "id": "Label Elektronik Yang Bisa Discan." },
  { "en": "Apa Itu 'GPS'?", "id": "Penentu Lokasi Lewat Satelit." },
  { "en": "Apa Itu 'Radar'?", "id": "Pendeteksi Benda Pakai Gelombang Radio." },
  { "en": "Apa Itu 'Sonar'?", "id": "Pendeteksi Benda Pakai Gelombang Suara." },
  { "en": "Apa Itu 'Fiber Optic'?", "id": "Kabel Kaca Pengirim Cahaya Data." },
  { "en": "Apa Itu 'Coaxial Cable'?", "id": "Kabel Antena TV Tembaga Tunggal." },
  { "en": "Apa Itu 'Ethernet Cable' (LAN)?", "id": "Kabel Jaringan Komputer Biasa." },
  { "en": "Apa Itu 'Grounding' (Arde)?", "id": "Kabel Pembuang Listrik Ke Tanah." },
  { "en": "Apa Itu 'Short Circuit' (Korslet)?", "id": "Kabel Positif Negatif Bertemu Langsung." },
  { "en": "Apa Itu 'Overload' (Beban Lebih)?", "id": "Pemakaian Listrik Melebihi Kapasitas." },
  { "en": "Apa Itu 'Blackout'?", "id": "Mati Lampu Total Satu Wilayah." },
  { "en": "Apa Itu 'Brownout'?", "id": "Tegangan Listrik Turun Redup Sesaat." },
  { "en": "Apa Itu 'Surge' (Lonjakan)?", "id": "Tegangan Listrik Naik Tiba Tiba." },
  { "en": "Apa Itu 'Harmonics' (Harmonisa)?", "id": "Gelombang Listrik Cacat Bikin Panas." },
  { "en": "Apa Itu 'Efficiency' (Efisiensi)?", "id": "Hemat Tidaknya Pemakaian Energi." },
  { "en": "Apa Itu 'Renewable Energy'?", "id": "Energi Alam Yang Tidak Habis." },
  { "en": "Apa Itu 'Fossil Fuel'?", "id": "Bahan Bakar Dari Sisa Makhluk Hidup." },
  { "en": "Apa Itu 'Nuclear Power'?", "id": "Listrik Dari Pemecahan Inti Atom." },
  { "en": "Apa Itu 'Hydro Power'?", "id": "Listrik Dari Tenaga Air Mengalir." },
  { "en": "Apa Itu 'Wind Power'?", "id": "Listrik Dari Tenaga Angin Berhembus." },
  { "en": "Apa Itu 'Geothermal'?", "id": "Listrik Dari Panas Dalam Bumi." },
  { "en": "Apa Itu 'Biomass'?", "id": "Energi Dari Sisa Tanaman Organik." },
  { "en": "Apa Itu 'Grid' (Jaringan)?", "id": "Sistem Distribusi Listrik Skala Besar." },
  { "en": "Apa Itu 'Off-Grid'?", "id": "Mandiri Tidak Sambung Ke PLN." },
  { "en": "Apa Itu 'Schematic' (Skema)?", "id": "Gambar Rancangan Jalur Elektronik." },
  { "en": "Apa Itu 'Simulation'?", "id": "Tes Rangkaian Di Komputer Dulu." },
  { "en": "Apa Itu 'Prototype'?", "id": "Contoh Barang Jadi Pertama Kali." },
  { "en": "Apa Itu 'Debugging'?", "id": "Proses Cari Dan Perbaiki Kesalahan." },
  { "en": "Apa Itu 'Router'?", "id": "Pengatur Lalu Lintas Data Jaringan." },
  { "en": "Apa Itu 'Switch' (Network)?", "id": "Pencabang Kabel Jaringan Banyak Port." },
  { "en": "Apa Itu 'Access Point'?", "id": "Pemancar Sinyal Wi-Fi Tambahan." },
  { "en": "Apa Itu 'Modem'?", "id": "Penyambung Internet Dari Kabel Telepon." },
  { "en": "Apa Itu 'Firewall'?", "id": "Tembok Keamanan Penangkis Serangan Siber." },
  { "en": "Apa Itu 'Server'?", "id": "Komputer Pelayan Data Untuk Pengguna." },
  { "en": "Apa Itu 'Client'?", "id": "Komputer Yang Minta Data Server." },
  { "en": "Apa Itu 'Bandwidth'?", "id": "Lebar Jalan Untuk Data Lewat." },
  { "en": "Apa Itu 'IP Address'?", "id": "Alamat Identitas Komputer Di Jaringan." },
  { "en": "Apa Itu 'MAC Address'?", "id": "Nomor Seri Unik Kartu Jaringan." },
  { "en": "Apa Itu 'DNS' (Domain Name System)?", "id": "Buku Telepon Internet Penerjemah Alamat." },
  { "en": "Apa Itu 'DHCP'?", "id": "Pemberi Alamat IP Secara Otomatis." },
  { "en": "Apa Itu 'VPN' (Virtual Private Network)?", "id": "Jalur Pribadi Aman Di Internet." },
  { "en": "Apa Itu 'LAN' (Local Area Network)?", "id": "Jaringan Komputer Lokal Satu Gedung." },
  { "en": "Apa Itu 'WAN' (Wide Area Network)?", "id": "Jaringan Komputer Luas Antar Kota." },
  { "en": "Apa Itu 'Optical Fiber'?", "id": "Kabel Kaca Pengirim Cahaya Data." },
  { "en": "Apa Itu 'Coaxial Cable'?", "id": "Kabel Antena Tembaga Tunggal Tebal." },
  { "en": "Apa Itu 'Ethernet Cable' (UTP)?", "id": "Kabel Jaringan Komputer Delapan Warna." },
  { "en": "Apa Itu 'Encryption' (Enkripsi)?", "id": "Pengacak Data Agar Tidak Dibaca." },
  { "en": "Apa Itu 'Decryption' (Dekripsi)?", "id": "Pembuka Kode Data Yang Diacak." },
  { "en": "Apa Itu 'Malware'?", "id": "Program Jahat Perusak Sistem Komputer." },
  { "en": "Apa Itu 'Virus'?", "id": "Program Perusak Yang Menular Sendiri." },
  { "en": "Apa Itu 'Phishing'?", "id": "Penipuan Online Pencuri Data Pribadi." },
  { "en": "Apa Itu 'Hacker'?", "id": "Ahli Pembobol Sistem Keamanan Komputer." },
  { "en": "Apa Itu 'Bug'?", "id": "Cacat Atau Kesalahan Dalam Program." },
  { "en": "Apa Itu 'Patch'?", "id": "Obat Perbaikan Untuk Program Rusak." },
  { "en": "Apa Itu 'Algorithm' (Algoritma)?", "id": "Langkah Logis Penyelesaian Masalah." },
  { "en": "Apa Itu 'Flowchart'?", "id": "Gambar Alur Logika Suatu Program." },
  { "en": "Apa Itu 'Pseudocode'?", "id": "Kode Program Dalam Bahasa Manusia." },
  { "en": "Apa Itu 'Compiler'?", "id": "Penerjemah Kode Ke Bahasa Mesin." },
  { "en": "Apa Itu 'Operating System' (OS)?", "id": "Perangkat Lunak Pengendali Utama Komputer." },
  { "en": "Apa Itu 'Driver'?", "id": "Penerjemah Antara Hardware Dan Software." },
  { "en": "Apa Itu 'Application' (App)?", "id": "Program Khusus Untuk Tugas Tertentu." },
  { "en": "Apa Itu 'Interface' (Antarmuka)?", "id": "Tampilan Penghubung Manusia Dan Mesin." },
  { "en": "Apa Itu 'Pixel'?", "id": "Titik Cahaya Terkecil Di Layar." },
  { "en": "Apa Itu 'Resolution' (Resolusi)?", "id": "Jumlah Titik Pixel Pada Layar." },
  { "en": "Apa Itu 'Refresh Rate'?", "id": "Kecepatan Layar Ganti Gambar." },
  { "en": "Apa Itu 'Frame Rate' (FPS)?", "id": "Jumlah Gambar Tampil Per Detik." },
  { "en": "Apa Itu 'Aspect Ratio'?", "id": "Perbandingan Lebar Dan Tinggi Layar." },
  { "en": "Apa Itu 'Contrast Ratio'?", "id": "Beda Warna Terang Dan Gelap." },
  { "en": "Apa Itu 'OLED'?", "id": "Layar Yang Bisa Nyala Sendiri." },
  { "en": "Apa Itu 'LCD'?", "id": "Layar Cair Butuh Lampu Belakang." },
  { "en": "Apa Itu 'Touchscreen'?", "id": "Layar Sentuh Pengganti Mouse Keyboard." },
  { "en": "Apa Itu 'Scanner'?", "id": "Pemindai Kertas Jadi Gambar Digital." },
  { "en": "Apa Itu 'Printer'?", "id": "Pencetak Dokumen Digital Ke Kertas." },
  { "en": "Apa Itu '3D Printer'?", "id": "Pencetak Benda Padat Tiga Dimensi." },
  { "en": "Apa Itu 'USB'?", "id": "Colokan Standar Sambung Data Listrik." },
  { "en": "Apa Itu 'USB Type-C'?", "id": "Colokan USB Baru Bisa Bolak Balik." },
  { "en": "Apa Itu 'HDMI'?", "id": "Kabel Gambar Suara Kualitas Tinggi." },
  { "en": "Apa Itu 'VGA'?", "id": "Kabel Gambar Model Lama Analog." },
  { "en": "Apa Itu 'Power Bank'?", "id": "Baterai Cadangan Portabel Buat HP." },
  { "en": "Apa Itu 'Wireless Charging'?", "id": "Cas HP Tanpa Colok Kabel." },
  { "en": "Apa Itu 'Earphone'?", "id": "Pengeras Suara Kecil Masuk Telinga." },
  { "en": "Apa Itu 'Headphone'?", "id": "Pengeras Suara Besar Tutup Telinga." },
  { "en": "Apa Itu 'Subwoofer'?", "id": "Speaker Khusus Suara Bass Rendah." },
  { "en": "Apa Itu 'Tweeter'?", "id": "Speaker Khusus Suara Tinggi Cring." },
  { "en": "Apa Itu 'Amplifier'?", "id": "Penguat Sinyal Suara Biar Keras." },
  { "en": "Apa Itu 'Equalizer'?", "id": "Alat Atur Nada Bass Treble." },
  { "en": "Apa Itu 'Mixer Audio'?", "id": "Alat Campur Aduk Sumber Suara." },
  { "en": "Apa Itu 'Microphone Dynamic'?", "id": "Mic Biasa Kuat Tahan Banting." },
  { "en": "Apa Itu 'Microphone Condenser'?", "id": "Mic Peka Butuh Daya Tambahan." },
  { "en": "Apa Itu 'Phantom Power'?", "id": "Daya Listrik Tambahan Mic Condenser." },
  { "en": "Apa Itu 'Mono Audio'?", "id": "Suara Kiri Kanan Sama Saja." },
  { "en": "Apa Itu 'Stereo Audio'?", "id": "Suara Kiri Kanan Bisa Beda." },
  { "en": "Apa Itu 'Surround Sound'?", "id": "Suara Keliling Seperti Di Bioskop." },
  { "en": "Apa Itu 'Compression'?", "id": "Memperkecil Ukuran File Data." },
  { "en": "Apa Itu 'Lossless'?", "id": "Kecilkan File Tanpa Buang Kualitas." },
  { "en": "Apa Itu 'MP3'?", "id": "Format Lagu Digital Paling Populer." },
  { "en": "Apa Itu 'Streaming'?", "id": "Nonton Langsung Tanpa Simpan File." },
  { "en": "Apa Itu 'Buffering'?", "id": "Jeda Sebentar Untuk Muat Data." },
  { "en": "Apa Itu 'Download'?", "id": "Ambil Data Internet Ke Komputer." },
  { "en": "Apa Itu 'Upload'?", "id": "Kirim Data Komputer Ke Internet." },
  { "en": "Apa Itu 'Cloud Storage'?", "id": "Simpan File Di Internet Aman." },
  { "en": "Apa Itu 'Data Cap'?", "id": "Batas Kuota Pemakaian Internet." },
  { "en": "Apa Itu 'Signal Strength'?", "id": "Kuat Lemahnya Sinyal Yang Diterima." },
  { "en": "Apa Itu 'Roaming'?", "id": "Pakai Kartu HP Luar Negeri." },
  { "en": "Apa Itu 'SIM Card'?", "id": "Kartu Identitas Pelanggan Seluler." },
  { "en": "Apa Itu 'eSIM'?", "id": "Kartu SIM Tanam Tanpa Fisik." },
  { "en": "Apa Itu 'IMEI'?", "id": "Nomor KTP Khusus Setiap HP." },
  { "en": "Apa Itu 'Factory Reset'?", "id": "Hapus Semua Data Seperti Baru." },
  { "en": "Apa Itu 'Rooting'?", "id": "Membuka Akses Penuh Sistem Android." },
  { "en": "Apa Itu 'Jailbreak'?", "id": "Membuka Akses Penuh Sistem iPhone." },
  { "en": "Apa Itu 'Multitasking'?", "id": "Kerja Banyak Hal Bersamaan." },
  { "en": "Apa Itu 'Backup'?", "id": "Salinan Data Cadangan Keamanan." },
  { "en": "Apa Itu 'Restore'?", "id": "Balikin Data Dari Salinan Cadangan." },
  { "en": "Apa Itu 'Open Source'?", "id": "Kode Program Boleh Dilihat Siapapun." },
  { "en": "Apa Itu 'Closed Source'?", "id": "Kode Program Rahasia Milik Perusahaan." },
  { "en": "Apa Itu 'Binary Code'?", "id": "Kode Mesin Cuma Nol Satu." },
  { "en": "Apa Itu 'Hex Code'?", "id": "Kode Warna Atau Data Komputer." },
  { "en": "Apa Itu 'ASCII'?", "id": "Standar Kode Huruf Di Komputer." },
  { "en": "Apa Itu 'Unicode'?", "id": "Kode Huruf Untuk Semua Bahasa." },
  { "en": "Apa Itu 'QR Code'?", "id": "Barcode Kotak Bisa Discan HP." },
  { "en": "Apa Itu 'Captcha'?", "id": "Tes Membedakan Manusia Atau Robot." },
  { "en": "Apa Itu 'Biometrics'?", "id": "Kunci Pakai Sidik Jari Wajah." },
  { "en": "Apa Itu 'Two-Factor Authentication' (2FA)?", "id": "Keamanan Ganda Password Dan Kode." },
  { "en": "Apa Itu 'Cookies' (Internet)?", "id": "Data Jejak Kunjungan Website." },
  { "en": "Apa Itu 'Cache'?", "id": "Simpanan Data Biar Loading Cepat." },
  { "en": "Apa Itu 'Incognito Mode'?", "id": "Mode Rahasia Tanpa Simpan Riwayat." },
  { "en": "Apa Itu 'Dark Mode'?", "id": "Tampilan Gelap Biar Mata Nyaman." },
  { "en": "Apa Itu 'Blue Light'?", "id": "Cahaya Layar Bikin Mata Lelah." },
  { "en": "Apa Itu 'Drill' (Bor)?", "id": "Alat Pembuat Lubang Pada Benda." },
  { "en": "Apa Itu 'Saw' (Gergaji)?", "id": "Alat Pemotong Kayu Atau Besi." },
  { "en": "Apa Itu 'Hammer' (Palu)?", "id": "Alat Pemukul Paku Atau Benda." },
  { "en": "Apa Itu 'Wrench' (Kunci Pas)?", "id": "Alat Pengencang Baut Dan Mur." },
  { "en": "Apa Itu 'Pliers' (Tang)?", "id": "Alat Penjepit Atau Pemotong Kabel." },
  { "en": "Apa Itu 'Screwdriver' (Obeng)?", "id": "Alat Putar Sekrup Plus Minus." },
  { "en": "Apa Itu 'Tape Measure' (Meteran)?", "id": "Alat Ukur Panjang Model Gulung." },
  { "en": "Apa Itu 'Level' (Waterpas)?", "id": "Alat Cek Rata Tidaknya Permukaan." },
  { "en": "Apa Itu 'Caliper' (Jangka Sorong)?", "id": "Alat Ukur Ketebalan Sangat Teliti." },
  { "en": "Apa Itu 'Micrometer'?", "id": "Alat Ukur Benda Sangat Kecil." },
  { "en": "Apa Itu 'Vise' (Ragum)?", "id": "Alat Penjepit Benda Di Meja." },
  { "en": "Apa Itu 'Lathe' (Mesin Bubut)?", "id": "Mesin Putar Pemotong Benda Bulat." },
  { "en": "Apa Itu 'Milling Machine'?", "id": "Mesin Pemotong Logam Presisi Tinggi." },
  { "en": "Apa Itu 'CNC'?", "id": "Mesin Potong Otomatis Kendali Komputer." },
  { "en": "Apa Itu 'Welding' (Las)?", "id": "Sambung Logam Pakai Panas Tinggi." },
  { "en": "Apa Itu 'Electrode' (Kawat Las)?", "id": "Kawat Pemicu Api Las Listrik." },
  { "en": "Apa Itu 'Grinder' (Gerinda)?", "id": "Mesin Penghalus Atau Pemotong Logam." },
  { "en": "Apa Itu 'Sandpaper' (Amplas)?", "id": "Kertas Kasar Penghalus Permukaan Kayu." },
  { "en": "Apa Itu 'Lubricant' (Pelumas)?", "id": "Cairan Pelicin Gesekan Mesin." },
  { "en": "Apa Itu 'Grease' (Gemuk)?", "id": "Pelumas Kental Untuk Roda Gigi." },
  { "en": "Apa Itu 'Bearing' (Laher)?", "id": "Bantalan Bola Biar Putaran Lancar." },
  { "en": "Apa Itu 'Gear' (Roda Gigi)?", "id": "Roda Bergerigi Penerus Tenaga Putar." },
  { "en": "Apa Itu 'Belt' (Sabuk)?", "id": "Karet Penghubung Dua Roda Putar." },
  { "en": "Apa Itu 'Chain' (Rantai)?", "id": "Logam Penghubung Dua Roda Gigi." },
  { "en": "Apa Itu 'Piston'?", "id": "Komponen Bergerak Naik Turun Mesin." },
  { "en": "Apa Itu 'Cylinder' (Silinder)?", "id": "Tabung Tempat Piston Bergerak." },
  { "en": "Apa Itu 'Valve' (Klep)?", "id": "Pintu Masuk Keluar Udara Mesin." },
  { "en": "Apa Itu 'Spark Plug' (Busi)?", "id": "Pemantik Api Di Mesin Bensin." },
  { "en": "Apa Itu 'Carburetor'?", "id": "Pencampur Bensin Dan Udara Mekanis." },
  { "en": "Apa Itu 'Fuel Injection'?", "id": "Penyemprot Bensin Otomatis Ke Mesin." },
  { "en": "Apa Itu 'Radiator'?", "id": "Pendingin Air Mesin Biar Awet." },
  { "en": "Apa Itu 'Exhaust' (Knalpot)?", "id": "Saluran Buang Gas Sisa Bakar." },
  { "en": "Apa Itu 'Suspension' (Suspensi)?", "id": "Peredam Guncangan Jalan Yang Rusak." },
  { "en": "Apa Itu 'Brake Pad' (Kampas Rem)?", "id": "Bahan Penjepit Piringan Rem Cakram." },
  { "en": "Apa Itu 'Clutch' (Kopling)?", "id": "Pemutus Sambungan Tenaga Ke Roda." },
  { "en": "Apa Itu 'Transmission' (Transmisi)?", "id": "Pengatur Gigi Kecepatan Mobil Motor." },
  { "en": "Apa Itu 'Axle' (As Roda)?", "id": "Batang Besi Pemegang Roda Kendaraan." },
  { "en": "Apa Itu 'Differential' (Gardan)?", "id": "Pengatur Putaran Roda Saat Belok." },
  { "en": "Apa Itu 'Chassis' (Sasis)?", "id": "Rangka Tulang Utama Badan Mobil." },
  { "en": "Apa Itu 'Bodywork'?", "id": "Kulit Luar Penutup Rangka Mobil." },
  { "en": "Apa Itu 'Aerodynamics'?", "id": "Ilmu Aliran Udara Lewati Benda." },
  { "en": "Apa Itu 'Thermodynamics'?", "id": "Ilmu Tentang Panas Dan Energi." },
  { "en": "Apa Itu 'Fluid Dynamics'?", "id": "Ilmu Tentang Aliran Zat Cair." },
  { "en": "Apa Itu 'Kinetics'?", "id": "Ilmu Tentang Benda Yang Bergerak." },
  { "en": "Apa Itu 'Statics'?", "id": "Ilmu Benda Diam Dan Seimbang." },
  { "en": "Apa Itu 'Gravity' (Gravitasi)?", "id": "Gaya Tarik Bumi Ke Bawah." },
  { "en": "Apa Itu 'Friction' (Gesekan)?", "id": "Gaya Hambat Antara Dua Permukaan." },
  { "en": "Apa Itu 'Inertia'?", "id": "Benda Malas Berubah Posisi Awal." },
  { "en": "Apa Itu 'Momentum'?", "id": "Kekuatan Benda Yang Sedang Melaju." },
  { "en": "Apa Itu 'Density' (Massa Jenis)?", "id": "Kepadatan Suatu Benda Per Volume." },
  { "en": "Apa Itu 'Viscosity' (Viskositas)?", "id": "Kekentalan Suatu Cairan Saat Mengalir." },
  { "en": "Apa Itu 'Elasticity'?", "id": "Kemampuan Kembali Ke Bentuk Asal." },
  { "en": "Apa Itu 'Plasticity'?", "id": "Kemampuan Berubah Bentuk Tanpa Patah." },
  { "en": "Apa Itu 'Malleability'?", "id": "Mudah Ditempa Jadi Lembaran Tipis." },
  { "en": "Apa Itu 'Ductility'?", "id": "Mudah Ditarik Jadi Kawat Panjang." },
  { "en": "Apa Itu 'Hardness' (Kekerasan)?", "id": "Ketahanan Benda Terhadap Goresan Luar." },
  { "en": "Apa Itu 'Toughness' (Ketangguhan)?", "id": "Ketahanan Benda Terhadap Benturan Keras." },
  { "en": "Apa Itu 'Brittleness' (Getas)?", "id": "Mudah Pecah Saat Kena Benturan." },
  { "en": "Apa Itu 'Conductivity'?", "id": "Kemampuan Menghantarkan Listrik Atau Panas." },
  { "en": "Apa Itu 'Alloy'?", "id": "Campuran Dua Logam Atau Lebih." },
  { "en": "Apa Itu 'Steel' (Baja)?", "id": "Logam Besi Campur Karbon Kuat." },
  { "en": "Apa Itu 'Stainless Steel'?", "id": "Baja Tahan Karat Mengkilap Bersih." },
  { "en": "Apa Itu 'Aluminum'?", "id": "Logam Ringan Tahan Karat Putih." },
  { "en": "Apa Itu 'Copper' (Tembaga)?", "id": "Logam Merah Penghantar Listrik Bagus." },
  { "en": "Apa Itu 'Brass' (Kuningan)?", "id": "Logam Campuran Tembaga Dan Seng." },
  { "en": "Apa Itu 'Bronze' (Perunggu)?", "id": "Logam Campuran Tembaga Dan Timah." },
  { "en": "Apa Itu 'Titanium'?", "id": "Logam Sangat Kuat Tapi Ringan." },
  { "en": "Apa Itu 'Carbon Fiber'?", "id": "Serat Karbon Ringan Sangat Kuat." },
  { "en": "Apa Itu 'Fiberglass'?", "id": "Serat Kaca Penguat Plastik Resin." },
  { "en": "Apa Itu 'Polymer' (Plastik)?", "id": "Bahan Sintetis Dari Minyak Bumi." },
  { "en": "Apa Itu 'Rubber' (Karet)?", "id": "Bahan Elastis Dari Getah Pohon." },
  { "en": "Apa Itu 'Ceramic' (Keramik)?", "id": "Bahan Tanah Liat Bakar Keras." },
  { "en": "Apa Itu 'Composite'?", "id": "Gabungan Dua Bahan Sifat Beda." },
  { "en": "Apa Itu 'Corrosion' (Karat)?", "id": "Kerusakan Logam Akibat Reaksi Kimia." },
  { "en": "Apa Itu 'Oxidation'?", "id": "Reaksi Benda Terkena Udara Oksigen." },
  { "en": "Apa Itu 'Galvanization'?", "id": "Pelapisan Seng Biar Tidak Karat." },
  { "en": "Apa Itu 'Anodizing'?", "id": "Pelapisan Warna Logam Aluminium Listrik." },
  { "en": "Apa Itu 'Painting' (Pengecatan)?", "id": "Pelapisan Warna Pakai Cat Cair." },
  { "en": "Apa Itu 'Coating'?", "id": "Lapisan Pelindung Tipis Di Permukaan." },
  { "en": "Apa Itu 'Pixel Density' (PPI)?", "id": "Kerapatan Titik Warna Di Layar." },
  { "en": "Apa Itu 'Retina Display'?", "id": "Layar Sangat Tajam Mata Manusia." },
  { "en": "Apa Itu '4K Resolution'?", "id": "Layar Kualitas Empat Kali HD." },
  { "en": "Apa Itu '8K Resolution'?", "id": "Layar Super Tajam Masa Depan." },
  { "en": "Apa Itu 'VR' (Virtual Reality)?", "id": "Dunia Maya Terasa Seperti Nyata." },
  { "en": "Apa Itu 'AR' (Augmented Reality)?", "id": "Gabungan Dunia Nyata Dan Digital." },
  { "en": "Apa Itu 'Metaverse'?", "id": "Dunia Virtual Tempat Orang Berkumpul." },
  { "en": "Apa Itu 'AI' (Artificial Intelligence)?", "id": "Kecerdasan Buatan Mirip Otak Manusia." },
  { "en": "Apa Itu 'Machine Learning'?", "id": "Mesin Belajar Sendiri Dari Data." },
  { "en": "Apa Itu 'Deep Learning'?", "id": "Mesin Belajar Cara Berpikir Otak." },
  { "en": "Apa Itu 'Neural Network'?", "id": "Jaringan Tiruan Syaraf Otak Manusia." },
  { "en": "Apa Itu 'Chatbot'?", "id": "Robot Penjawab Pesan Otomatis Pintar." },
  { "en": "Apa Itu 'Voice Assistant'?", "id": "Asisten Suara Pintar Di HP." },
  { "en": "Apa Itu 'Facial Recognition'?", "id": "Kunci HP Pakai Wajah Kita." },
  { "en": "Apa Itu 'Fingerprint Sensor'?", "id": "Pembaca Sidik Jari Untuk Keamanan." },
  { "en": "Apa Itu 'Iris Scanner'?", "id": "Pembaca Pola Mata Untuk Keamanan." },
  { "en": "Apa Itu 'Smart Home'?", "id": "Rumah Pintar Kendali Lewat HP." },
  { "en": "Apa Itu 'Smart City'?", "id": "Kota Canggih Terhubung Internet Semua." },
  { "en": "Apa Itu 'Drone'?", "id": "Pesawat Kecil Terbang Tanpa Pilot." },
  { "en": "Apa Itu 'Voltage Divider' (Pembagi Tegangan)?", "id": "Rangkaian Penurun Tegangan Pakai Resistor." },
  { "en": "Apa Itu 'Current Divider' (Pembagi Arus)?", "id": "Arus Terbagi Ke Cabang Paralel." },
  { "en": "Apa Itu 'Wheatstone Bridge'?", "id": "Alat Ukur Hambatan Sangat Teliti." },
  { "en": "Apa Itu 'Superconductor' (Superkonduktor)?", "id": "Penghantar Listrik Tanpa Hambatan Sama Sekali." },
  { "en": "Apa Itu 'Electrostatic' (Elektrostatik)?", "id": "Listrik Diam Tidak Mengalir Sementara." },
  { "en": "Apa Itu 'Electromagnet' (Elektromagnet)?", "id": "Magnet Dibuat Dari Aliran Listrik." },
  { "en": "Apa Itu 'Power Plant' (Pembangkit)?", "id": "Pabrik Pembuat Listrik Skala Besar." },
  { "en": "Apa Itu 'Substation' (Gardu Induk)?", "id": "Tempat Mengatur Tegangan Listrik Besar." },
  { "en": "Apa Itu 'Transmission Line'?", "id": "Kabel Listrik Tegangan Tinggi Jarak Jauh." },
  { "en": "Apa Itu 'Distribution Line'?", "id": "Kabel Listrik Menuju Rumah Warga." },
  { "en": "Apa Itu 'Busbar'?", "id": "Batang Tembaga Pembagi Arus Besar." },
  { "en": "Apa Itu 'Insulator' (Isolator)?", "id": "Bahan Penahan Arus Biar Tidak Bocor." },
  { "en": "Apa Itu 'Ground Wire' (Kabel Arde)?", "id": "Kabel Pelindung Dari Sambaran Petir." },
  { "en": "Apa Itu 'Circuit Breaker' (MCB)?", "id": "Sakelar Otomatis Pelindung Beban Lebih." },
  { "en": "Apa Itu 'ELCB' (Earth Leakage Circuit Breaker)?", "id": "Pelindung Manusia Dari Sengatan Listrik." },
  { "en": "Apa Itu 'Surge Arrester'?", "id": "Penangkal Lonjakan Petir Masuk Rumah." },
  { "en": "Apa Itu 'Contactor' (Kontaktor)?", "id": "Sakelar Magnet Untuk Motor Besar." },
  { "en": "Apa Itu 'Push Button'?", "id": "Tombol Tekan Sesaat Untuk Mulai Mesin." },
  { "en": "Apa Itu 'Limit Switch'?", "id": "Sakelar Pembatas Gerakan Mesin Otomatis." },
  { "en": "Apa Itu 'Proximity Sensor'?", "id": "Pendeteksi Benda Tanpa Disentuh Fisik." },
  { "en": "Apa Itu 'Rotary Encoder'?", "id": "Penghitung Putaran Poros Motor Presisi." },
  { "en": "Apa Itu 'VFD' (Variable Frequency Drive)?", "id": "Pengatur Kecepatan Motor Listrik AC." },
  { "en": "Apa Itu 'Soft Starter'?", "id": "Pengasut Halus Motor Daya Besar." },
  { "en": "Apa Itu 'Star-Delta Starter'?", "id": "Cara Nyalakan Motor Biar Hemat Listrik." },
  { "en": "Apa Itu 'DOL Starter' (Direct On Line)?", "id": "Cara Nyalakan Motor Secara Langsung." },
  { "en": "Apa Itu 'Thermal Overload Relay'?", "id": "Pelindung Motor Saat Beban Berat." },
  { "en": "Apa Itu 'Solenoid Valve'?", "id": "Kran Air Buka Tutup Pakai Listrik." },
  { "en": "Apa Itu 'Thermostat'?", "id": "Sakelar Otomatis Berdasarkan Suhu Panas." },
  { "en": "Apa Itu 'HMI' (Human Machine Interface)?", "id": "Layar Sentuh Pengendali Mesin Pabrik." },
  { "en": "Apa Itu 'PLC' (Programmable Logic Controller)?", "id": "Otak Komputer Pengendali Mesin Industri." },
  { "en": "Apa Itu 'SCADA'?", "id": "Sistem Monitor Listrik Jarak Jauh." },
  { "en": "Apa Itu 'PID Control'?", "id": "Cara Mengatur Sistem Agar Stabil Presisi." },
  { "en": "Apa Itu 'Setpoint'?", "id": "Nilai Target Yang Ingin Dicapai." },
  { "en": "Apa Itu 'Feedback' (Umpan Balik)?", "id": "Laporan Hasil Kerja Ke Pengendali." },
  { "en": "Apa Itu 'Error Signal'?", "id": "Beda Antara Target Dan Kenyataan." },
  { "en": "Apa Itu 'Calibration' (Kalibrasi)?", "id": "Menyetel Alat Ukur Biar Pas Akurat." },
  { "en": "Apa Itu 'Analog Multimeter'?", "id": "Alat Ukur Listrik Pakai Jarum Tunjuk." },
  { "en": "Apa Itu 'Digital Multimeter'?", "id": "Alat Ukur Listrik Pakai Layar Angka." },
  { "en": "Apa Itu 'Clamp Meter' (Tang Ampere)?", "id": "Ukur Arus Tanpa Potong Kabel." },
  { "en": "Apa Itu 'Megger Test'?", "id": "Tes Kekuatan Isolasi Kabel Listrik." },
  { "en": "Apa Itu 'Earth Tester'?", "id": "Alat Ukur Tahanan Tanah Arde." },
  { "en": "Apa Itu 'Tachometer'?", "id": "Alat Ukur Kecepatan Putaran Mesin." },
  { "en": "Apa Itu 'Lux Meter'?", "id": "Alat Ukur Terang Cahaya Lampu." },
  { "en": "Apa Itu 'Wattmeter'?", "id": "Alat Ukur Daya Listrik Terpakai." },
  { "en": "Apa Itu 'KWh Meter'?", "id": "Alat Hitung Tagihan Listrik Rumah." },
  { "en": "Apa Itu 'Test Pen' (Tespen)?", "id": "Obeng Cek Ada Setrum Tidak." },
  { "en": "Apa Itu 'Flux' (Pasta Solder)?", "id": "Krim Pembersih Agar Timah Lengket." },
  { "en": "Apa Itu 'Jumper Wire'?", "id": "Kabel Pendek Penghubung Titik Rangkaian." },
  { "en": "Apa Itu 'PCB Etching'?", "id": "Melarutkan Tembaga Papan Pakai Kimia." },
  { "en": "Apa Itu 'Schematic Diagram'?", "id": "Gambar Peta Jalur Kabel Listrik." },
  { "en": "Apa Itu 'PCB Layout'?", "id": "Tata Letak Komponen Di Papan Sirkuit." },
  { "en": "Apa Itu 'Simulation'?", "id": "Coba Rangkaian Di Komputer Dulu." },
  { "en": "Apa Itu 'Troubleshooting'?", "id": "Melacak Kerusakan Pada Alat Listrik." },
  { "en": "Apa Itu 'Maintenance'?", "id": "Menjaga Alat Agar Tetap Bagus." },
  { "en": "Apa Itu 'High Voltage'?", "id": "Listrik Sangat Kuat Dan Berbahaya." },
  { "en": "Apa Itu 'Low Voltage'?", "id": "Listrik Aman Untuk Rumah Tangga." },
  { "en": "Apa Itu 'Extra Low Voltage'?", "id": "Listrik Sangat Aman Baterai Kecil." },
  { "en": "Apa Itu 'AC Current'?", "id": "Listrik Bolak Balik Dari PLN." },
  { "en": "Apa Itu 'DC Current'?", "id": "Listrik Searah Dari Baterai Aki." },
  { "en": "Apa Itu 'Phase Wire' (Fasa)?", "id": "Kabel Yang Ada Setrumnya Bahaya." },
  { "en": "Apa Itu 'Neutral Wire' (Netral)?", "id": "Kabel Balik Tanpa Setrum Tegangan." },
  { "en": "Apa Itu 'Single Phase'?", "id": "Sistem Listrik Dua Kabel Rumahan." },
  { "en": "Apa Itu 'Three Phase'?", "id": "Sistem Listrik Empat Kabel Pabrik." },
  { "en": "Apa Itu 'Voltage Drop'?", "id": "Listrik Melemah Di Ujung Kabel." },
  { "en": "Apa Itu 'Short Circuit' (Korslet)?", "id": "Pertemuan Langsung Kabel Positif Negatif." },
  { "en": "Apa Itu 'Overcurrent'?", "id": "Arus Mengalir Melebihi Batas Kabel." },
  { "en": "Apa Itu 'Overvoltage'?", "id": "Tegangan Naik Merusak Alat Elektronik." },
  { "en": "Apa Itu 'Undervoltage'?", "id": "Tegangan Turun Alat Tidak Kuat." },
  { "en": "Apa Itu 'Power Factor' (Faktor Daya)?", "id": "Efisiensi Penggunaan Daya Listrik Nyata." },
  { "en": "Apa Itu 'Capacitor Bank'?", "id": "Alat Perbaiki Kualitas Daya Pabrik." },
  { "en": "Apa Itu 'Harmonics' (Harmonisa)?", "id": "Gelombang Cacat Bikin Kabel Panas." },
  { "en": "Apa Itu 'Electrical Noise'?", "id": "Gangguan Sinyal Pada Kabel Data." },
  { "en": "Apa Itu 'Interference'?", "id": "Gangguan Sinyal Dari Alat Lain." },
  { "en": "Apa Itu 'Cable Shielding'?", "id": "Bungkus Logam Penahan Sinyal Luar." },
  { "en": "Apa Itu 'Conductor'?", "id": "Bahan Yang Mudah Alirkan Listrik." },
  { "en": "Apa Itu 'Semiconductor'?", "id": "Bahan Utama Pembuat Chip Elektronik." },
  { "en": "Apa Itu 'Resistance' (Resistansi)?", "id": "Nilai Hambatan Suatu Bahan Listrik." },
  { "en": "Apa Itu 'Conductance'?", "id": "Kemudahan Bahan Mengalirkan Arus Listrik." },
  { "en": "Apa Itu 'Inductance' (Induktansi)?", "id": "Kemampuan Simpan Energi Medan Magnet." },
  { "en": "Apa Itu 'Capacitance' (Kapasitansi)?", "id": "Kemampuan Simpan Energi Medan Listrik." },
  { "en": "Apa Itu 'Impedance' (Impedansi)?", "id": "Total Hambatan Pada Listrik AC." },
  { "en": "Apa Itu 'Reactance' (Reaktansi)?", "id": "Hambatan Listrik Akibat Frekuensi Gelombang." },
  { "en": "Apa Itu 'Resonance' (Resonansi)?", "id": "Frekuensi Getar Yang Paling Kuat." },
  { "en": "Apa Itu 'Frequency Filter'?", "id": "Pemilih Sinyal Yang Boleh Lewat." },
  { "en": "Apa Itu 'Signal Amplifier'?", "id": "Pembesar Sinyal Kecil Jadi Kuat." },
  { "en": "Apa Itu 'Oscillator'?", "id": "Pembangkit Gelombang Sinyal Listrik Teratur." },
  { "en": "Apa Itu 'Modulator'?", "id": "Penumpuk Sinyal Data Ke Gelombang." },
  { "en": "Apa Itu 'Demodulator'?", "id": "Pengambil Sinyal Data Dari Gelombang." },
  { "en": "Apa Itu 'Bridge Rectifier' (Kiprok)?", "id": "Penyearah Arus AC Jadi DC." },
  { "en": "Apa Itu 'Voltage Regulator'?", "id": "Penstabil Tegangan Agar Tetap Rata." },
  { "en": "Apa Itu 'Heat Sink'?", "id": "Logam Penyerap Panas Komponen Aktif." },
  { "en": "Apa Itu 'Load' (Beban)?", "id": "Alat Yang Memakai Daya Listrik." },
  { "en": "Apa Itu 'Inductive Load'?", "id": "Beban Berupa Gulungan Kawat Magnet." },
  { "en": "Apa Itu 'Resistive Load'?", "id": "Beban Panas Murni Tanpa Magnet." },
  { "en": "Apa Itu 'Capacitive Load'?", "id": "Beban Yang Menyimpan Muatan Listrik." },
  { "en": "Apa Itu 'Joule Heating'?", "id": "Panas Muncul Saat Arus Lewat Kabel." },
  { "en": "Apa Itu 'Dielectric'?", "id": "Penyekat Listrik Di Dalam Kapasitor." },
  { "en": "Apa Itu 'Permittivity'?", "id": "Kemampuan Bahan Simpan Medan Listrik." },
  { "en": "Apa Itu 'Permeability'?", "id": "Kemampuan Bahan Simpan Medan Magnet." },
  { "en": "Apa Itu 'Kirchhoff's Current Law' (KCL)?", "id": "Total Arus Masuk Sama Dengan Keluar." },
  { "en": "Apa Itu 'Kirchhoff's Voltage Law' (KVL)?", "id": "Total Tegangan Dalam Lingkaran Adalah Nol." },
  { "en": "Apa Itu 'Ohm's Law' (Hukum Ohm)?", "id": "Hubungan Antara Tegangan Arus Dan Hambatan." },
  { "en": "Apa Itu 'Faraday's Law'?", "id": "Perubahan Magnet Hasilkan Listrik Induksi." },
  { "en": "Apa Itu 'Lenz's Law'?", "id": "Arah Arus Lawan Penyebab Perubahan Magnet." },
  { "en": "Apa Itu 'Coulomb's Law'?", "id": "Gaya Tarik Tolak Antara Muatan Listrik." },
  { "en": "Apa Itu 'Joule's Law'?", "id": "Listrik Lewat Kabel Berubah Jadi Panas." },
  { "en": "Apa Itu 'Thevenin Theorem'?", "id": "Sederhanakan Rangkaian Jadi Satu Sumber Tegangan." },
  { "en": "Apa Itu 'Norton Theorem'?", "id": "Sederhanakan Rangkaian Jadi Satu Sumber Arus." },
  { "en": "Apa Itu 'Superposition Theorem'?", "id": "Hitung Rangkaian Banyak Sumber Satu Satu." },
  { "en": "Apa Itu 'Nodal Analysis'?", "id": "Cara Hitung Tegangan Di Titik Percabangan." },
  { "en": "Apa Itu 'Mesh Analysis'?", "id": "Cara Hitung Arus Di Dalam Loop." },
  { "en": "Apa Itu 'Transient Response'?", "id": "Reaksi Sesaat Saat Sakelar Baru Ditekan." },
  { "en": "Apa Itu 'Steady State'?", "id": "Kondisi Stabil Setelah Alat Lama Nyala." },
  { "en": "Apa Itu 'Time Constant' (Tau)?", "id": "Lama Waktu Pengisian Kapasitor Sampai Penuh." },
  { "en": "Apa Itu 'Active Power' (Daya Aktif)?", "id": "Daya Nyata Yang Menghasilkan Kerja Fisik." },
  { "en": "Apa Itu 'Reactive Power' (Daya Reaktif)?", "id": "Daya Bolak Balik Di Dalam Kumparan." },
  { "en": "Apa Itu 'Apparent Power' (Daya Semu)?", "id": "Total Gabungan Daya Aktif Dan Reaktif." },
  { "en": "Apa Itu 'Lagging Power Factor'?", "id": "Arus Tertinggal Di Belakang Gelombang Tegangan." },
  { "en": "Apa Itu 'Leading Power Factor'?", "id": "Arus Mendahului Di Depan Gelombang Tegangan." },
  { "en": "Apa Itu 'Star Connection' (Y)?", "id": "Sambungan Tiga Fasa Ada Titik Netral." },
  { "en": "Apa Itu 'Delta Connection' (Segitiga)?", "id": "Sambungan Tiga Fasa Tanpa Kabel Netral." },
  { "en": "Apa Itu 'Balanced Load'?", "id": "Beban Listrik Tiap Fasa Sama Besar." },
  { "en": "Apa Itu 'Unbalanced Load'?", "id": "Beban Listrik Tiap Fasa Beda Besar." },
  { "en": "Apa Itu 'Neutral Current'?", "id": "Arus Sisa Mengalir Di Kabel Netral." },
  { "en": "Apa Itu 'Ground Fault'?", "id": "Kebocoran Arus Listrik Masuk Ke Tanah." },
  { "en": "Apa Itu 'Line Voltage'?", "id": "Tegangan Antara Dua Kabel Fasa Berbeda." },
  { "en": "Apa Itu 'Phase Voltage'?", "id": "Tegangan Antara Kabel Fasa Dan Netral." },
  { "en": "Apa Itu 'Step Voltage'?", "id": "Tegangan Bahaya Di Antara Langkah Kaki." },
  { "en": "Apa Itu 'Touch Voltage'?", "id": "Tegangan Bahaya Saat Menyentuh Body Alat." },
  { "en": "Apa Itu 'Arc Flash'?", "id": "Ledakan Api Listrik Melalui Udara." },
  { "en": "Apa Itu 'Corona Effect'?", "id": "Suara Desis Listrik Di Kabel SUTET." },
  { "en": "Apa Itu 'Skin Effect'?", "id": "Arus AC Cuma Lewat Kulit Kabel." },
  { "en": "Apa Itu 'Proximity Effect'?", "id": "Gangguan Arus Antar Kabel Yang Berdekatan." },
  { "en": "Apa Itu 'Ferranti Effect'?", "id": "Tegangan Ujung Lebih Tinggi Dari Sumber." },
  { "en": "Apa Itu 'Voltage Sag'?", "id": "Tegangan Turun Sesaat Lalu Normal Lagi." },
  { "en": "Apa Itu 'Voltage Swell'?", "id": "Tegangan Naik Sesaat Lalu Normal Lagi." },
  { "en": "Apa Itu 'Flicker'?", "id": "Lampu Kedip Kedip Karena Tegangan Goyang." },
  { "en": "Apa Itu 'Load Shedding'?", "id": "Pemadaman Bergilir Karena Kekurangan Daya Listrik." },
  { "en": "Apa Itu 'Peak Load'?", "id": "Beban Puncak Pemakaian Listrik Tertinggi." },
  { "en": "Apa Itu 'Base Load'?", "id": "Beban Dasar Listrik Yang Selalu Ada." },
  { "en": "Apa Itu 'Spinning Reserve'?", "id": "Cadangan Pembangkit Siap Pakai Segera." },
  { "en": "Apa Itu 'Grid Tie Inverter'?", "id": "Inverter Surya Yang Sinkron Sama PLN." },
  { "en": "Apa Itu 'MPPT' (Solar)?", "id": "Pelacak Daya Maksimal Dari Panel Surya." },
  { "en": "Apa Itu 'Battery Capacity' (Ah)?", "id": "Ukuran Tampungan Arus Baterai Per Jam." },
  { "en": "Apa Itu 'State of Charge'?", "id": "Persentase Sisa Isi Baterai Sekarang." },
  { "en": "Apa Itu 'Cycle Life'?", "id": "Umur Baterai Dihitung Berapa Kali Cas." },
  { "en": "Apa Itu 'Galvanic Isolation'?", "id": "Pisah Listrik Tapi Sinyal Tetap Lewat." },
  { "en": "Apa Itu 'Optocoupler'?", "id": "Pemisah Sinyal Listrik Pakai Cahaya Lampu." },
  { "en": "Apa Itu 'Relay NO' (Normally Open)?", "id": "Kondisi Awal Sakelar Terbuka Atau Mati." },
  { "en": "Apa Itu 'Relay NC' (Normally Closed)?", "id": "Kondisi Awal Sakelar Tertutup Atau Nyala." },
  { "en": "Apa Itu 'Latching Relay'?", "id": "Relay Yang Mengunci Posisi Terakhir." },
  { "en": "Apa Itu 'Time Delay Relay'?", "id": "Sakelar Tunda Waktu Baru Bisa Nyala." },
  { "en": "Apa Itu 'Magnetic Contactor'?", "id": "Sakelar Raksasa Untuk Kendali Motor Besar." },
  { "en": "Apa Itu 'Fuse Rating'?", "id": "Batas Arus Sekring Sebelum Putus Meleleh." },
  { "en": "Apa Itu 'Breaking Capacity'?", "id": "Kemampuan Memutus Arus Hubung Singkat Besar." },
  { "en": "Apa Itu 'IP Rating'?", "id": "Kode Standar Tahan Air Dan Debu." },
  { "en": "Apa Itu 'NEMA Standard'?", "id": "Standar Kotak Listrik Dari Amerika Serikat." },
  { "en": "Apa Itu 'IEC Standard'?", "id": "Standar Listrik Internasional Eropa Dan Dunia." },
  { "en": "Apa Itu 'PUIL' (Indonesia)?", "id": "Peraturan Umum Instalasi Listrik Di Indonesia." },
  { "en": "Apa Itu 'ANSI Standard'?", "id": "Standar Nasional Industri Amerika Serikat." },
  { "en": "Apa Itu 'IEEE'?", "id": "Organisasi Insinyur Elektro Seluruh Dunia." },
  { "en": "Apa Itu 'Single Line Diagram'?", "id": "Gambar Satu Garis Simpel Sistem Listrik." },
  { "en": "Apa Itu 'Wiring Diagram'?", "id": "Gambar Kabel Rinci Sambungan Antar Alat." },
  { "en": "Apa Itu 'Ladder Diagram'?", "id": "Bahasa Program PLC Mirip Tangga Listrik." },
  { "en": "Apa Itu 'Block Diagram'?", "id": "Gambar Kotak Kotak Alur Kerja Sistem." },
  { "en": "Apa Itu 'Boolean Algebra'?", "id": "Matematika Logika Biner Nol Dan Satu." },
  { "en": "Apa Itu 'Karnaugh Map'?", "id": "Cara Sederhanakan Gerbang Logika Yang Rumit." },
  { "en": "Apa Itu 'Flip-Flop D'?", "id": "Memori Penahan Data Digital Satu Bit." },
  { "en": "Apa Itu 'Flip-Flop JK'?", "id": "Memori Logika Digital Yang Bisa Toggle." },
  { "en": "Apa Itu 'Shift Register'?", "id": "Rangkaian Geser Data Bit Ke Samping." },
  { "en": "Apa Itu 'Digital Counter'?", "id": "Penghitung Jumlah Pulsa Masuk Secara Otomatis." },
  { "en": "Apa Itu 'ADC Resolution'?", "id": "Ketelitian Ubah Sinyal Analog Ke Digital." },
  { "en": "Apa Itu 'Sampling Rate'?", "id": "Kecepatan Ambil Sampel Sinyal Per Detik." },
  { "en": "Apa Itu 'Aliasing'?", "id": "Sinyal Palsu Akibat Sampling Terlalu Lambat." },
  { "en": "Apa Itu 'Nyquist Frequency'?", "id": "Batas Frekuensi Minimal Untuk Sampling Data." },
  { "en": "Apa Itu 'Bandwidth' (Signal)?", "id": "Lebar Pita Frekuensi Yang Bisa Dipakai." },
  { "en": "Apa Itu 'Noise Floor'?", "id": "Batas Bawah Sinyal Terganggu Suara Desis." },
  { "en": "Apa Itu 'SNR' (Signal to Noise Ratio)?", "id": "Perbandingan Sinyal Bersih Lawan Gangguan Berisik." },
  { "en": "Apa Itu 'Attenuation'?", "id": "Pelemahan Sinyal Saat Lewat Kabel Panjang." },
  { "en": "Apa Itu 'Amplification'?", "id": "Penguatan Sinyal Agar Menjadi Lebih Besar." },
  { "en": "Apa Itu 'Gain' (dB)?", "id": "Besaran Penguatan Dalam Satuan Decibel." },
  { "en": "Apa Itu 'Feedback Loop'?", "id": "Sinyal Keluar Dibalikkan Ke Pintu Masuk." },
  { "en": "Apa Itu 'Positive Feedback'?", "id": "Umpan Balik Yang Bikin Sinyal Membesar." },
  { "en": "Apa Itu 'Negative Feedback'?", "id": "Umpan Balik Yang Bikin Sinyal Stabil." },
  { "en": "Apa Itu 'Oscillator Circuit'?", "id": "Pembuat Gelombang Listrik Sinus Atau Kotak." },
  { "en": "Apa Itu 'Multivibrator'?", "id": "Rangkaian Kedip Atau Pembangkit Pulsa Listrik." },
  { "en": "Apa Itu 'Astable Multivibrator'?", "id": "Rangkaian Kedip Terus Menerus Tanpa Henti." },
  { "en": "Apa Itu 'Monostable Multivibrator'?", "id": "Rangkaian Satu Denyut Saat Dipicu Sekali." },
  { "en": "Apa Itu 'Bistable Multivibrator'?", "id": "Rangkaian Dua Kondisi Stabil Seperti Sakelar." },
  { "en": "Apa Itu 'Schmitt Trigger'?", "id": "Pembersih Sinyal Berisik Menjadi Gelombang Kotak." },
  { "en": "Apa Itu 'Op-Amp' (Operational Amplifier)?", "id": "Chip Penguat Sinyal Analog Serba Bisa." },
  { "en": "Apa Itu 'Comparator'?", "id": "Pembanding Dua Tegangan Masukan Yang Berbeda." },
  { "en": "Apa Itu 'Hysteresis'?", "id": "Beda Batas Nyala Dan Batas Mati." },
  { "en": "Apa Itu 'Common Mode Rejection'?", "id": "Kemampuan Tolak Gangguan Pada Dua Kabel." },
  { "en": "Apa Itu 'Slew Rate'?", "id": "Kecepatan Op Amp Merespon Perubahan Tegangan." },
  { "en": "Apa Itu 'Bias Current'?", "id": "Arus Kecil Yang Masuk Kaki Transistor." },
  { "en": "Apa Itu 'Offset Voltage'?", "id": "Tegangan Error Kecil Pada Keluaran Opamp." },
  { "en": "Apa Itu 'Virtual Ground'?", "id": "Titik Nol Semu Pada Rangkaian Opamp." },
  { "en": "Apa Itu 'Antenna'?", "id": "Alat Kirim Terima Gelombang Radio." },
  { "en": "Apa Itu 'Dipole Antenna'?", "id": "Antena Dua Kutub Kawat Lurus." },
  { "en": "Apa Itu 'Yagi Antenna'?", "id": "Antena Tulang Ikan Pengarah Sinyal." },
  { "en": "Apa Itu 'Parabolic Antenna'?", "id": "Antena Piringan Cekung Sinyal Satelit." },
  { "en": "Apa Itu 'Omnidirectional Antenna'?", "id": "Antena Pancar Ke Segala Arah." },
  { "en": "Apa Itu 'Directional Antenna'?", "id": "Antena Pancar Ke Satu Arah." },
  { "en": "Apa Itu 'Antenna Gain'?", "id": "Kekuatan Antena Fokuskan Sinyal." },
  { "en": "Apa Itu 'Waveguide'?", "id": "Pipa Logam Pemandu Gelombang Mikro." },
  { "en": "Apa Itu 'Frequency Spectrum'?", "id": "Peta Pembagian Jalur Frekuensi Radio." },
  { "en": "Apa Itu 'UHF' (Ultra High Frequency)?", "id": "Frekuensi TV Dan Sinyal HP." },
  { "en": "Apa Itu 'VHF' (Very High Frequency)?", "id": "Frekuensi Radio Komunikasi Jarak Jauh." },
  { "en": "Apa Itu 'HF' (High Frequency)?", "id": "Frekuensi Radio Amatir Antar Benua." },
  { "en": "Apa Itu 'Microwave'?", "id": "Gelombang Radio Frekuensi Sangat Tinggi." },
  { "en": "Apa Itu 'Radar'?", "id": "Pendeteksi Benda Pakai Pantulan Sinyal." },
  { "en": "Apa Itu 'Core' (Fiber Optic)?", "id": "Inti Kaca Tempat Cahaya Lewat." },
  { "en": "Apa Itu 'Cladding'?", "id": "Lapisan Pemantul Cahaya Serat Optik." },
  { "en": "Apa Itu 'Refraction' (Pembiasan)?", "id": "Pembelokan Cahaya Saat Pindah Medium." },
  { "en": "Apa Itu 'Reflection' (Pemantulan)?", "id": "Pemantulan Balik Cahaya Atau Sinyal." },
  { "en": "Apa Itu 'Total Internal Reflection'?", "id": "Cahaya Terpantul Sempurna Dalam Kaca." },
  { "en": "Apa Itu 'Dispersion'?", "id": "Penyebaran Sinyal Cahaya Jadi Lemah." },
  { "en": "Apa Itu 'Splicing' (Fiber Optic)?", "id": "Penyambungan Dua Kabel Serat Optik." },
  { "en": "Apa Itu 'OTDR'?", "id": "Alat Pelacak Putusnya Kabel Optik." },
  { "en": "Apa Itu 'GSM'?", "id": "Jaringan Seluler Jadul Generasi Kedua." },
  { "en": "Apa Itu 'LTE' (4G)?", "id": "Internet Cepat Seluler Generasi Keempat." },
  { "en": "Apa Itu '5G'?", "id": "Jaringan Seluler Super Cepat Terbaru." },
  { "en": "Apa Itu 'Base Station' (BTS)?", "id": "Menara Pemancar Sinyal Telepon Seluler." },
  { "en": "Apa Itu 'Handover'?", "id": "Pindah Menara Sinyal Tanpa Putus." },
  { "en": "Apa Itu 'Roaming'?", "id": "Pakai Kartu Di Luar Wilayah." },
  { "en": "Apa Itu 'Uplink'?", "id": "Kirim Data Dari HP Ke Menara." },
  { "en": "Apa Itu 'Downlink'?", "id": "Terima Data Dari Menara Ke HP." },
  { "en": "Apa Itu 'Satellite'?", "id": "Alat Pemancar Di Luar Angkasa." },
  { "en": "Apa Itu 'Transponder'?", "id": "Pengulang Sinyal Di Dalam Satelit." },
  { "en": "Apa Itu 'Orbit GEO'?", "id": "Satelit Diam Di Satu Titik." },
  { "en": "Apa Itu 'Orbit LEO'?", "id": "Satelit Terbang Rendah Dekat Bumi." },
  { "en": "Apa Itu 'Azimuth'?", "id": "Arah Putar Kiri Kanan Antena." },
  { "en": "Apa Itu 'Elevation'?", "id": "Sudut Dongak Antena Ke Langit." },
  { "en": "Apa Itu 'Polarization'?", "id": "Arah Getaran Medan Gelombang Radio." },
  { "en": "Apa Itu 'Carrier Wave'?", "id": "Gelombang Pembawa Titipan Sinyal Data." },
  { "en": "Apa Itu 'Demodulation'?", "id": "Mengambil Data Dari Gelombang Pembawa." },
  { "en": "Apa Itu 'Resistor Color Code'?", "id": "Kode Gelang Warna Nilai Resistor." },
  { "en": "Apa Itu 'SMD' (Surface Mount Device)?", "id": "Komponen Tempel Tanpa Kaki Tembus." },
  { "en": "Apa Itu 'Through-Hole Component'?", "id": "Komponen Berkaki Tembus Papan PCB." },
  { "en": "Apa Itu 'DIP' (Dual In-line Package)?", "id": "Chip Kaki Dua Baris Sejajar." },
  { "en": "Apa Itu 'SOIC'?", "id": "Chip Tempel Kaki Kecil Rapat." },
  { "en": "Apa Itu 'BGA' (Ball Grid Array)?", "id": "Chip Kaki Bola Di Bawah." },
  { "en": "Apa Itu 'Solder Mask'?", "id": "Cat Pelindung Jalur Tembaga PCB." },
  { "en": "Apa Itu 'Silkscreen'?", "id": "Tulisan Putih Penanda Komponen PCB." },
  { "en": "Apa Itu 'Via' (PCB)?", "id": "Lubang Tembus Antar Lapisan PCB." },
  { "en": "Apa Itu 'Gerber File'?", "id": "File Gambar Desain Cetak PCB." },
  { "en": "Apa Itu 'Etching'?", "id": "Kikis Tembaga PCB Pakai Kimia." },
  { "en": "Apa Itu 'Soldering Wick'?", "id": "Pita Tembaga Penyerap Timah Cair." },
  { "en": "Apa Itu 'Cold Solder Joint'?", "id": "Solderan Kusam Gampang Lepas." },
  { "en": "Apa Itu 'Tinning'?", "id": "Melapisi Ujung Kabel Dengan Timah." },
  { "en": "Apa Itu 'Wire Gauge' (AWG)?", "id": "Ukuran Ketebalan Kawat Kabel Listrik." },
  { "en": "Apa Itu 'Stranded Wire'?", "id": "Kabel Serabut Banyak Lentur." },
  { "en": "Apa Itu 'Solid Wire'?", "id": "Kabel Kawat Tunggal Kaku." },
  { "en": "Apa Itu 'Terminal Block'?", "id": "Kotak Sambungan Kabel Pakai Sekrup." },
  { "en": "Apa Itu 'Bus' (Data)?", "id": "Jalan Raya Data Dalam Komputer." },
  { "en": "Apa Itu 'Address Bus'?", "id": "Jalur Penunjuk Alamat Memori." },
  { "en": "Apa Itu 'Data Bus'?", "id": "Jalur Lewatnya Data Bolak Balik." },
  { "en": "Apa Itu 'Control Bus'?", "id": "Jalur Sinyal Perintah Kendali Prosesor." },
  { "en": "Apa Itu 'Clock Speed'?", "id": "Kecepatan Detak Kerja Prosesor." },
  { "en": "Apa Itu 'Instruction Set'?", "id": "Daftar Perintah Bahasa Mesin Prosesor." },
  { "en": "Apa Itu 'Assembly Language'?", "id": "Bahasa Kode Mesin Paling Dasar." },
  { "en": "Apa Itu 'Volatile Memory'?", "id": "Data Hilang Kalau Listrik Mati." },
  { "en": "Apa Itu 'Non-Volatile Memory'?", "id": "Data Awet Walau Listrik Mati." },
  { "en": "Apa Itu 'SRAM'?", "id": "Memori Cepat Mahal Tanpa Refresh." },
  { "en": "Apa Itu 'DRAM'?", "id": "Memori Murah Butuh Refresh Terus." },
  { "en": "Apa Itu 'Cache Memory'?", "id": "Memori Kilat Pembantu Prosesor Utama." },
  { "en": "Apa Itu 'SoC' (System on Chip)?", "id": "Satu Chip Isi Komputer Lengkap." },
  { "en": "Apa Itu 'Thermal Throttling'?", "id": "Chip Melambat Karena Kepanasan." },
  { "en": "Apa Itu 'ESD' (Electrostatic Discharge)?", "id": "Listrik Statis Perusak Chip Sensitif." },
  { "en": "Apa Itu 'Clean Room'?", "id": "Ruang Steril Debu Pembuat Chip." },
  { "en": "Apa Itu 'Wafer' (Silicon)?", "id": "Piringan Silikon Bahan Dasar Chip." },
  { "en": "Apa Itu 'Doping' (Semiconductor)?", "id": "Menambah Zat Asing Ke Silikon." },
  { "en": "Apa Itu 'N-Type Semiconductor'?", "id": "Silikon Kelebihan Elektron Negatif." },
  { "en": "Apa Itu 'P-Type Semiconductor'?", "id": "Silikon Kekurangan Elektron Positif." },
  { "en": "Apa Itu 'PN Junction'?", "id": "Pertemuan Silikon Positif Dan Negatif." },
  { "en": "Apa Itu 'Depletion Region'?", "id": "Daerah Kosong Muatan Di Sambungan." },
  { "en": "Apa Itu 'Forward Bias'?", "id": "Arus Mengalir Maju Lewat Dioda." },
  { "en": "Apa Itu 'Reverse Bias'?", "id": "Arus Ditahan Mundur Oleh Dioda." },
  { "en": "Apa Itu 'Breakdown Voltage'?", "id": "Batas Tegangan Tahan Mundur Dioda." },
  { "en": "Apa Itu 'Load Line'?", "id": "Garis Kerja Transistor Pada Grafik." },
  { "en": "Apa Itu 'Q-Point'?", "id": "Titik Kerja Stabil Suatu Transistor." },
  { "en": "Apa Itu 'Cutoff Mode'?", "id": "Transistor Mati Total Tidak Mengantar." },
  { "en": "Apa Itu 'Saturation Mode'?", "id": "Transistor Nyala Penuh Seperti Sakelar." },
  { "en": "Apa Itu 'Active Mode'?", "id": "Transistor Bekerja Sebagai Penguat Sinyal." },
  { "en": "Apa Itu 'Common Emitter'?", "id": "Rangkaian Penguat Transistor Paling Umum." },
  { "en": "Apa Itu 'Common Collector'?", "id": "Rangkaian Penguat Arus Penyangga." },
  { "en": "Apa Itu 'Darlington Pair'?", "id": "Dua Transistor Gabung Jadi Kuat." },
  { "en": "Apa Itu 'Heat Dissipation'?", "id": "Pembuangan Panas Dari Komponen." },
  { "en": "Apa Itu 'Junction Temperature'?", "id": "Suhu Inti Di Dalam Chip." },
  { "en": "Apa Itu 'Silicon'?", "id": "Bahan Pasir Pembuat Chip Elektronik." },
  { "en": "Apa Itu 'Germanium'?", "id": "Bahan Semikonduktor Jadul Sebelum Silikon." },
  { "en": "Apa Itu 'Volt'?", "id": "Satuan Tekanan Atau Tegangan Listrik." },
  { "en": "Apa Itu 'Ampere'?", "id": "Satuan Besar Aliran Arus Listrik." },
  { "en": "Apa Itu 'Watt'?", "id": "Satuan Daya Atau Tenaga Listrik." },
  { "en": "Apa Itu 'Ohm'?", "id": "Satuan Hambatan Atau Tahanan Listrik." },
  { "en": "Apa Itu 'Hertz' (Hz)?", "id": "Satuan Jumlah Getaran Per Detik." },
  { "en": "Apa Itu 'Farad'?", "id": "Satuan Kapasitas Penyimpanan Muatan Kapasitor." },
  { "en": "Apa Itu 'Henry'?", "id": "Satuan Nilai Induksi Magnetik Induktor." },
  { "en": "Apa Itu 'Joule'?", "id": "Satuan Energi Atau Usaha Fisika." },
  { "en": "Apa Itu 'Coulomb'?", "id": "Satuan Jumlah Muatan Elektron Listrik." },
  { "en": "Apa Itu 'Tesla'?", "id": "Satuan Kekuatan Medan Magnet." },
  { "en": "Apa Itu 'Weber'?", "id": "Satuan Jumlah Garis Gaya Magnet." },
  { "en": "Apa Itu 'Siemens'?", "id": "Satuan Kemudahan Menghantarkan Arus Listrik." },
  { "en": "Apa Itu 'Lumen'?", "id": "Satuan Total Cahaya Yang Keluar." },
  { "en": "Apa Itu 'Lux'?", "id": "Satuan Terang Cahaya Di Permukaan." },
  { "en": "Apa Itu 'Candela'?", "id": "Satuan Kekuatan Sinar Ke Satu Arah." },
  { "en": "Apa Itu 'Kabel NYA'?", "id": "Kabel Rumah Engkel Bungkus Satu Lapis." },
  { "en": "Apa Itu 'Kabel NYM'?", "id": "Kabel Rumah Bungkus Putih Isi Banyak." },
  { "en": "Apa Itu 'Kabel NYY'?", "id": "Kabel Hitam Kuat Tanam Dalam Tanah." },
  { "en": "Apa Itu 'Kabel NYAF'?", "id": "Kabel Serabut Lentur Tunggal Warna Warni." },
  { "en": "Apa Itu 'Kabel Coaxial'?", "id": "Kabel Antena TV Tembaga Tunggal." },
  { "en": "Apa Itu 'Kabel UTP' (LAN)?", "id": "Kabel Data Komputer Delapan Warna." },
  { "en": "Apa Itu 'Kabel Fiber Optic'?", "id": "Kabel Kaca Kirim Data Cahaya." },
  { "en": "Apa Itu 'Busbar'?", "id": "Plat Tembaga Pembagi Arus Di Panel." },
  { "en": "Apa Itu 'Cable Tray'?", "id": "Rak Besi Penyangga Jalur Kabel." },
  { "en": "Apa Itu 'Conduit'?", "id": "Pipa Pelindung Kabel Di Tembok." },
  { "en": "Apa Itu 'Skun Kabel'?", "id": "Sepatu Kabel Untuk Sambungan Baut." },
  { "en": "Apa Itu 'Heat Shrink'?", "id": "Selongsong Bakar Pelindung Sambungan Kabel." },
  { "en": "Apa Itu 'Incandescent Bulb'?", "id": "Bohlam Pijar Boros Listrik Panas." },
  { "en": "Apa Itu 'Fluorescent Lamp' (TL)?", "id": "Lampu Tabung Neon Putih Panjang." },
  { "en": "Apa Itu 'CFL Lamp'?", "id": "Lampu Hemat Energi Model Jari." },
  { "en": "Apa Itu 'LED Lamp'?", "id": "Lampu Paling Hemat Dan Awet." },
  { "en": "Apa Itu 'Halogen Lamp'?", "id": "Lampu Sorot Terang Tapi Panas." },
  { "en": "Apa Itu 'Ballast' (Trafo Balast)?", "id": "Alat Penstabil Arus Lampu Neon." },
  { "en": "Apa Itu 'Starter' (Lampu)?", "id": "Pemicu Nyala Awal Lampu Neon." },
  { "en": "Apa Itu 'LED Driver'?", "id": "Adaptor Khusus Untuk Lampu LED." },
  { "en": "Apa Itu 'Dimmer'?", "id": "Alat Pengatur Terang Redup Lampu." },
  { "en": "Apa Itu 'Color Temperature'?", "id": "Warna Cahaya Lampu Kuning Atau Putih." },
  { "en": "Apa Itu 'Warm White'?", "id": "Cahaya Lampu Kuning Hangat Santai." },
  { "en": "Apa Itu 'Cool Daylight'?", "id": "Cahaya Lampu Putih Terang Siang." },
  { "en": "Apa Itu 'Solar Cell' (PV)?", "id": "Keping Pengubah Cahaya Jadi Listrik." },
  { "en": "Apa Itu 'Solar Charge Controller' (SCC)?", "id": "Pengatur Pengisian Aki Dari Matahari." },
  { "en": "Apa Itu 'PWM Controller'?", "id": "Pengatur Solar Panel Murah Sederhana." },
  { "en": "Apa Itu 'MPPT Controller'?", "id": "Pengatur Solar Panel Canggih Efisien." },
  { "en": "Apa Itu 'Off-Grid System'?", "id": "Sistem Surya Mandiri Pakai Baterai." },
  { "en": "Apa Itu 'On-Grid System'?", "id": "Sistem Surya Gabung Jaringan PLN." },
  { "en": "Apa Itu 'Hybrid System'?", "id": "Gabungan Listrik Surya PLN Dan Baterai." },
  { "en": "Apa Itu 'Wind Turbine'?", "id": "Kincir Angin Pembangkit Listrik." },
  { "en": "Apa Itu 'Hydro Power'?", "id": "Pembangkit Listrik Tenaga Air Mengalir." },
  { "en": "Apa Itu 'Geothermal'?", "id": "Pembangkit Listrik Tenaga Panas Bumi." },
  { "en": "Apa Itu 'Biomass'?", "id": "Listrik Dari Pembakaran Sampah Organik." },
  { "en": "Apa Itu 'Microgrid'?", "id": "Jaringan Listrik Kecil Mandiri Desa." },
  { "en": "Apa Itu 'Smart Grid'?", "id": "Jaringan Listrik Cerdas Komunikasi Dua Arah." },
  { "en": "Apa Itu 'Lead Acid Battery'?", "id": "Baterai Aki Basah Atau Kering Biasa." },
  { "en": "Apa Itu 'Lithium Ion Battery'?", "id": "Baterai Ringan Tenaga Besar HP." },
  { "en": "Apa Itu 'NiMH Battery'?", "id": "Baterai Isi Ulang Ukuran AA." },
  { "en": "Apa Itu 'Electrolyte' (Aki)?", "id": "Air Zuur Penghantar Listrik Aki." },
  { "en": "Apa Itu 'CCA' (Cold Cranking Amps)?", "id": "Kekuatan Aki Saat Starter Dingin." },
  { "en": "Apa Itu 'Cycle Life'?", "id": "Umur Pakai Baterai Berapa Kali Cas." },
  { "en": "Apa Itu 'Self Discharge'?", "id": "Baterai Habis Sendiri Saat Disimpan." },
  { "en": "Apa Itu 'Deep Cycle Battery'?", "id": "Aki Tahan Kuras Sampai Habis." },
  { "en": "Apa Itu 'BMS' (Battery Management)?", "id": "Sirkuit Pengaman Dan Penyeimbang Baterai." },
  { "en": "Apa Itu 'Stator'?", "id": "Bagian Diam Pada Motor Listrik." },
  { "en": "Apa Itu 'Rotor'?", "id": "Bagian Berputar Pada Motor Listrik." },
  { "en": "Apa Itu 'Armature' (Angker)?", "id": "Lilitan Kawat Di Bagian Berputar." },
  { "en": "Apa Itu 'Commutator'?", "id": "Cincin Belah Penyearah Arus Motor." },
  { "en": "Apa Itu 'Carbon Brush' (Sikat)?", "id": "Arang Penghantar Listrik Ke Rotor." },
  { "en": "Apa Itu 'Slip Ring'?", "id": "Cincin Gesek Penyalur Arus AC." },
  { "en": "Apa Itu 'Bearing' (Laher)?", "id": "Bantalan Agar Poros Berputar Lancar." },
  { "en": "Apa Itu 'Shaft' (Poros)?", "id": "Batang Besi Utama Yang Berputar." },
  { "en": "Apa Itu 'Winding' (Gulungan)?", "id": "Lilitan Kawat Tembaga Dalam Motor." },
  { "en": "Apa Itu 'RPM'?", "id": "Hitungan Putaran Mesin Per Menit." },
  { "en": "Apa Itu 'Torque' (Torsi)?", "id": "Kekuatan Putar Atau Tenaga Awal." },
  { "en": "Apa Itu 'Efficiency' (Efisiensi)?", "id": "Perbandingan Daya Masuk Dan Keluar." },
  { "en": "Apa Itu 'Nameplate'?", "id": "Plat Label Spesifikasi Mesin Listrik." },
  { "en": "Apa Itu 'Frame Size'?", "id": "Ukuran Standar Rangka Motor Listrik." },
  { "en": "Apa Itu 'Insulation Class'?", "id": "Kelas Ketahanan Panas Bahan Isolasi." },
  { "en": "Apa Itu 'Induction Motor'?", "id": "Motor Listrik Paling Umum Di Industri." },
  { "en": "Apa Itu 'Synchronous Motor'?", "id": "Motor Kecepatan Tetap Dan Stabil." },
  { "en": "Apa Itu 'Stepper Motor'?", "id": "Motor Gerak Patah Patah Presisi." },
  { "en": "Apa Itu 'Servo Motor'?", "id": "Motor Pintar Bisa Diatur Sudutnya." },
  { "en": "Apa Itu 'BLDC Motor'?", "id": "Motor DC Tanpa Sikat Arang." },
  { "en": "Apa Itu 'Dynamo'?", "id": "Pembangkit Listrik DC Sepeda Jadul." },
  { "en": "Apa Itu 'Alternator'?", "id": "Pembangkit Listrik AC Di Mobil." },
  { "en": "Apa Itu 'Genset'?", "id": "Mesin Diesel Pembangkit Listrik Darurat." },
  { "en": "Apa Itu 'ATS' (Automatic Transfer Switch)?", "id": "Sakelar Otomatis Pindah Ke Genset." },
  { "en": "Apa Itu 'LOTO' (Lock Out Tag Out)?", "id": "Gembok Pengaman Saat Perbaikan Listrik." },
  { "en": "Apa Itu 'PPE' (APD)?", "id": "Alat Pelindung Diri Saat Kerja." },
  { "en": "Apa Itu 'Safety Shoes'?", "id": "Sepatu Isolator Tahan Gencetan Benda." },
  { "en": "Apa Itu 'Insulated Gloves'?", "id": "Sarung Tangan Karet Tahan Setrum." },
  { "en": "Apa Itu 'Hard Hat' (Helm)?", "id": "Helm Pelindung Kepala Proyek." },
  { "en": "Apa Itu 'Multimeter Probe'?", "id": "Jarum Kabel Merah Hitam Tester." },
  { "en": "Apa Itu 'Crocodile Clip'?", "id": "Jepit Buaya Untuk Sambungan Sementara." },
  { "en": "Apa Itu 'Banana Plug'?", "id": "Colokan Bulat Kabel Alat Ukur." },
  { "en": "Apa Itu 'Breadboard'?", "id": "Papan Tusuk Rangkaian Tanpa Solder." },
  { "en": "Apa Itu 'PCB' Polos?", "id": "Papan Tembaga Belum Ada Jalur." },
  { "en": "Apa Itu 'Ferric Chloride'?", "id": "Cairan Kimia Pelarut Tembaga PCB." },
  { "en": "Apa Itu 'Soldering Iron'?", "id": "Alat Pemanas Untuk Melelehkan Timah." },
  { "en": "Apa Itu 'Solder Sucker'?", "id": "Pompa Penyedot Sisa Timah Cair." },
  { "en": "Apa Itu 'Wire Stripper'?", "id": "Tang Kupas Kabel Paling Rapi." },
  { "en": "Apa Itu 'Crimping Tool'?", "id": "Tang Press Skun Kabel Jaringan." },
  { "en": "Apa Itu 'Test Pen'?", "id": "Obeng Cek Tegangan Ada Lampunya." },
  { "en": "Apa Itu 'PWM' (Pulse Width Modulation)?", "id": "Teknik Atur Daya Pakai Pulsa." },
  { "en": "Apa Itu 'Duty Cycle'?", "id": "Lama Waktu Sinyal Hidup Dalam Persen." },
  { "en": "Apa Itu 'Microcontroller'?", "id": "Komputer Kecil Otak Peralatan Elektronik." },
  { "en": "Apa Itu 'Microprocessor'?", "id": "Otak Utama Komputer Yang Canggih." },
  { "en": "Apa Itu 'Datasheet'?", "id": "Buku Panduan Teknis Komponen Elektronik." },
  { "en": "Apa Itu 'Breadboard'?", "id": "Papan Rakit Coba Tanpa Solder." },
  { "en": "Apa Itu 'Jumper Wire'?", "id": "Kabel Penghubung Sementara Rangkaian Listrik." },
  { "en": "Apa Itu 'Schematic'?", "id": "Gambar Simbol Hubungan Antar Komponen." },
  { "en": "Apa Itu 'PCB Layout'?", "id": "Tata Letak Komponen Di Papan." },
  { "en": "Apa Itu 'Footprint'?", "id": "Pola Kaki Komponen Di PCB." },
  { "en": "Apa Itu 'Via' (PCB)?", "id": "Lubang Penghubung Antar Lapisan PCB." },
  { "en": "Apa Itu 'Trace' (Jalur)?", "id": "Jalur Tembaga Penghantar Listrik PCB." },
  { "en": "Apa Itu 'Solder Mask'?", "id": "Lapisan Pelindung Jalur Tembaga PCB." },
  { "en": "Apa Itu 'Silkscreen'?", "id": "Gambar Tulisan Putih Di PCB." },
  { "en": "Apa Itu 'Etching'?", "id": "Proses Kikis Tembaga Pakai Kimia." },
  { "en": "Apa Itu 'Multimeter'?", "id": "Alat Ukur Tegangan Arus Hambatan." },
  { "en": "Apa Itu 'Probe'?", "id": "Jarum Ukur Alat Tes Listrik." },
  { "en": "Apa Itu 'Calibration'?", "id": "Menyetel Alat Agar Ukuran Pas." },
  { "en": "Apa Itu 'Precision'?", "id": "Tingkat Ketelitian Hasil Pengukuran Alat." },
  { "en": "Apa Itu 'Accuracy'?", "id": "Tingkat Ketepatan Sesuai Nilai Sebenarnya." },
  { "en": "Apa Itu 'Resolution'?", "id": "Nilai Perubahan Terkecil Yang Terbaca." },
  { "en": "Apa Itu 'Sensitivity'?", "id": "Kemampuan Baca Sinyal Sangat Lemah." },
  { "en": "Apa Itu 'Error'?", "id": "Selisih Nilai Baca Dan Sebenarnya." },
  { "en": "Apa Itu 'Noise'?", "id": "Gangguan Sinyal Yang Tidak Diinginkan." },
  { "en": "Apa Itu 'Distortion'?", "id": "Perubahan Bentuk Sinyal Asli Rusak." },
  { "en": "Apa Itu 'Harmonics'?", "id": "Gelombang Liar Kelipatan Frekuensi Asli." },
  { "en": "Apa Itu 'Filter'?", "id": "Penyaring Frekuensi Yang Tidak Perlu." },
  { "en": "Apa Itu 'Low Pass Filter'?", "id": "Penyaring Loloskan Frekuensi Rendah Saja." },
  { "en": "Apa Itu 'High Pass Filter'?", "id": "Penyaring Loloskan Frekuensi Tinggi Saja." },
  { "en": "Apa Itu 'Band Pass Filter'?", "id": "Penyaring Loloskan Frekuensi Tengah Saja." },
  { "en": "Apa Itu 'Notch Filter'?", "id": "Pembuang Frekuensi Tertentu Saja." },
  { "en": "Apa Itu 'Amplifier'?", "id": "Penguat Sinyal Listrik Jadi Besar." },
  { "en": "Apa Itu 'Gain'?", "id": "Nilai Kelipatan Penguatan Sinyal." },
  { "en": "Apa Itu 'Attenuation'?", "id": "Pelemahan Sinyal Saat Lewat Kabel." },
  { "en": "Apa Itu 'Impedance Matching'?", "id": "Menyamakan Hambatan Agar Sinyal Maksimal." },
  { "en": "Apa Itu 'Ground Loop'?", "id": "Masalah Arus Putar Di Kabel Tanah." },
  { "en": "Apa Itu 'Isolation'?", "id": "Memisahkan Dua Sirkuit Secara Listrik." },
  { "en": "Apa Itu 'Coupling'?", "id": "Penghubung Sinyal Antar Dua Tahap." },
  { "en": "Apa Itu 'Decoupling'?", "id": "Mencegah Gangguan Masuk Ke Chip." },
  { "en": "Apa Itu 'Bypass Capacitor'?", "id": "Kapasitor Pembuang Noise Ke Ground." },
  { "en": "Apa Itu 'Rectifier'?", "id": "Penyearah Arus Bolak Balik." },
  { "en": "Apa Itu 'Half Wave Rectifier'?", "id": "Penyearah Setengah Gelombang Saja." },
  { "en": "Apa Itu 'Full Wave Rectifier'?", "id": "Penyearah Gelombang Penuh Lebih Halus." },
  { "en": "Apa Itu 'Bridge Rectifier'?", "id": "Empat Dioda Penyearah Paling Efisien." },
  { "en": "Apa Itu 'Smoothing Capacitor'?", "id": "Kapasitor Perata Tegangan Hasil Penyearah." },
  { "en": "Apa Itu 'Regulator'?", "id": "Penstabil Tegangan Agar Tetap Rata." },
  { "en": "Apa Itu 'Linear Regulator'?", "id": "Penstabil Tegangan Buang Panas." },
  { "en": "Apa Itu 'Switching Regulator'?", "id": "Penstabil Tegangan Efisien Tanpa Panas." },
  { "en": "Apa Itu 'Buck Converter'?", "id": "Penurun Tegangan DC Yang Efisien." },
  { "en": "Apa Itu 'Boost Converter'?", "id": "Penaik Tegangan DC Yang Efisien." },
  { "en": "Apa Itu 'Inverter'?", "id": "Pengubah DC Menjadi Listrik AC." },
  { "en": "Apa Itu 'UPS'?", "id": "Baterai Cadangan Saat Listrik Mati." },
  { "en": "Apa Itu 'Genset'?", "id": "Mesin Pembangkit Listrik Bahan Bakar." },
  { "en": "Apa Itu 'Solar Panel'?", "id": "Pembangkit Listrik Tenaga Sinar Matahari." },
  { "en": "Apa Itu 'Wind Turbine'?", "id": "Pembangkit Listrik Tenaga Angin." },
  { "en": "Apa Itu 'Hydro Power'?", "id": "Pembangkit Listrik Tenaga Air." },
  { "en": "Apa Itu 'Biomass'?", "id": "Pembangkit Listrik Tenaga Sampah." },
  { "en": "Apa Itu 'Nuclear Power'?", "id": "Pembangkit Listrik Tenaga Reaksi Atom." },
  { "en": "Apa Itu 'Grid'?", "id": "Jaringan Listrik Utama Negara." },
  { "en": "Apa Itu 'Off Grid'?", "id": "Sistem Listrik Mandiri Tanpa PLN." },
  { "en": "Apa Itu 'On Grid'?", "id": "Sistem Listrik Terkoneksi Ke PLN." },
  { "en": "Apa Itu 'Smart Meter'?", "id": "Meteran Listrik Digital Catat Otomatis." },
  { "en": "Apa Itu 'Token Listrik'?", "id": "Kode Isi Ulang Listrik Prabayar." },
  { "en": "Apa Itu 'MCB'?", "id": "Sekring Otomatis Pembatas Daya Rumah." },
  { "en": "Apa Itu 'ELCB'?", "id": "Pengaman Anti Setrum Manusia." },
  { "en": "Apa Itu 'Grounding'?", "id": "Pembuangan Arus Bocor Ke Tanah." },
  { "en": "Apa Itu 'Lightning Arrester'?", "id": "Penangkal Petir Lindungi Alat Elektronik." },
  { "en": "Apa Itu 'Surge Protector'?", "id": "Pelindung Dari Lonjakan Tegangan Tiba Tiba." },
  { "en": "Apa Itu 'Short Circuit'?", "id": "Kabel Positif Negatif Nempel Langsung." },
  { "en": "Apa Itu 'Overload'?", "id": "Beban Listrik Melebihi Kapasitas Alat." },
  { "en": "Apa Itu 'Overvoltage'?", "id": "Tegangan Terlalu Tinggi Merusak Alat." },
  { "en": "Apa Itu 'Undervoltage'?", "id": "Tegangan Terlalu Rendah Alat Mati." },
  { "en": "Apa Itu 'Phase Failure'?", "id": "Hilangnya Satu Fasa Listrik Industri." },
  { "en": "Apa Itu 'Motor Starter'?", "id": "Alat Bantu Nyalakan Motor Besar." },
  { "en": "Apa Itu 'Contactor'?", "id": "Sakelar Magnet Untuk Daya Besar." },
  { "en": "Apa Itu 'Relay'?", "id": "Sakelar Magnet Untuk Daya Kecil." },
  { "en": "Apa Itu 'Solenoid'?", "id": "Kumparan Penarik Besi Saat Dialiri." },
  { "en": "Apa Itu 'Transformer'?", "id": "Alat Ubah Besar Tegangan AC." },
  { "en": "Apa Itu 'Step Up Trafo'?", "id": "Trafo Penaik Tegangan Listrik." },
  { "en": "Apa Itu 'Step Down Trafo'?", "id": "Trafo Penurun Tegangan Listrik." },
  { "en": "Apa Itu 'Isolation Trafo'?", "id": "Trafo Pemisah Untuk Keamanan Manusia." },
  { "en": "Apa Itu 'Autotransformer'?", "id": "Trafo Satu Gulungan Hemat Tembaga." },
  { "en": "Apa Itu 'CT' (Current Transformer)?", "id": "Trafo Sensor Ukur Arus Besar." },
  { "en": "Apa Itu 'PT' (Potential Transformer)?", "id": "Trafo Sensor Ukur Tegangan Tinggi." },
  { "en": "Apa Itu 'Inductor'?", "id": "Gulungan Kawat Simpan Medan Magnet." },
  { "en": "Apa Itu 'Capacitor'?", "id": "Komponen Simpan Muatan Listrik Statis." },
  { "en": "Apa Itu 'Resistor'?", "id": "Komponen Hambat Arus Listrik Lewat." },
  { "en": "Apa Itu 'Diode'?", "id": "Komponen Satu Arah Arus Listrik." },
  { "en": "Apa Itu 'Zener Diode'?", "id": "Dioda Penstabil Tegangan Balik." },
  { "en": "Apa Itu 'LED'?", "id": "Dioda Pemancar Cahaya Hemat Energi." },
  { "en": "Apa Itu 'Transistor'?", "id": "Komponen Penguat Dan Sakelar Elektronik." },
  { "en": "Apa Itu 'Mosfet'?", "id": "Transistor Sakelar Cepat Efisiensi Tinggi." },
  { "en": "Apa Itu 'IGBT'?", "id": "Transistor Daya Besar Untuk Industri." },
  { "en": "Apa Itu 'Thyristor'?", "id": "Sakelar Elektronik Pengendali Daya AC." },
  { "en": "Apa Itu 'Triac'?", "id": "Sakelar Elektronik AC Dua Arah." },
  { "en": "Apa Itu 'Diac'?", "id": "Komponen Pemicu Triac Agar Stabil." },
  { "en": "Apa Itu 'Varistor'?", "id": "Resistor Berubah Nilai Saat Lonjakan." },
  { "en": "Apa Itu 'Thermistor'?", "id": "Resistor Berubah Nilai Kena Suhu." },
  { "en": "Apa Itu 'Logic Gate'?", "id": "Gerbang Logika Pengolah Sinyal Digital." },
  { "en": "Apa Itu 'NOT Gate'?", "id": "Pembalik Sinyal Nyala Jadi Mati." },
  { "en": "Apa Itu 'NAND Gate'?", "id": "Kebalikan Hasil Dari Gerbang AND." },
  { "en": "Apa Itu 'NOR Gate'?", "id": "Kebalikan Hasil Dari Gerbang OR." },
  { "en": "Apa Itu 'XOR Gate'?", "id": "Nyala Jika Input Saling Berbeda." },
  { "en": "Apa Itu 'XNOR Gate'?", "id": "Nyala Jika Input Semuanya Sama." },
  { "en": "Apa Itu 'Truth Table'?", "id": "Tabel Daftar Kemungkinan Input Dan Output." },
  { "en": "Apa Itu 'Boolean'?", "id": "Sistem Logika Benar Atau Salah." },
  { "en": "Apa Itu 'Binary'?", "id": "Bahasa Mesin Nol Dan Satu." },
  { "en": "Apa Itu 'Hexadecimal'?", "id": "Sistem Angka Basis Enam Belas." },
  { "en": "Apa Itu 'Decimal'?", "id": "Sistem Angka Biasa Sehari Hari." },
  { "en": "Apa Itu 'Bit'?", "id": "Satuan Terkecil Data Digital." },
  { "en": "Apa Itu 'Byte'?", "id": "Kumpulan Delapan Bit Data Digital." },
  { "en": "Apa Itu 'LSB' (Least Significant Bit)?", "id": "Bit Paling Kecil Di Posisi Kanan." },
  { "en": "Apa Itu 'MSB' (Most Significant Bit)?", "id": "Bit Paling Besar Di Posisi Kiri." },
  { "en": "Apa Itu 'GPIO'?", "id": "Pin Masuk Keluar Data Mikrokontroler." },
  { "en": "Apa Itu 'ADC' (Analog to Digital)?", "id": "Pengubah Sinyal Gelombang Jadi Angka." },
  { "en": "Apa Itu 'DAC' (Digital to Analog)?", "id": "Pengubah Angka Jadi Sinyal Gelombang." },
  { "en": "Apa Itu 'UART'?", "id": "Komunikasi Serial Dua Kabel Sederhana." },
  { "en": "Apa Itu 'I2C'?", "id": "Komunikasi Banyak Chip Dua Kabel." },
  { "en": "Apa Itu 'SPI'?", "id": "Komunikasi Data Cepat Empat Kabel." },
  { "en": "Apa Itu 'Baud Rate'?", "id": "Kecepatan Kirim Data Per Detik." },
  { "en": "Apa Itu 'Interrupt'?", "id": "Selaan Prioritas Untuk Prosesor." },
  { "en": "Apa Itu 'Polling'?", "id": "Cek Status Berulang Ulang Terus." },
  { "en": "Apa Itu 'Bootloader'?", "id": "Program Awal Menyalakan Sistem." },
  { "en": "Apa Itu 'Firmware'?", "id": "Software Yang Ditanam Di Chip." },
  { "en": "Apa Itu 'Arduino'?", "id": "Papan Mikrokontroler Pemula Paling Populer." },
  { "en": "Apa Itu 'Raspberry Pi'?", "id": "Komputer Mini Seukuran Kartu Kredit." },
  { "en": "Apa Itu 'Sensor Suhu'?", "id": "Alat Ukur Panas Dingin Lingkungan." },
  { "en": "Apa Itu 'LDR' (Sensor Cahaya)?", "id": "Resistor Peka Terhadap Terang Cahaya." },
  { "en": "Apa Itu 'Ultrasonic Sensor'?", "id": "Pengukur Jarak Pakai Pantulan Suara." },
  { "en": "Apa Itu 'PIR Sensor'?", "id": "Pendeteksi Gerakan Tubuh Makhluk Hidup." },
  { "en": "Apa Itu 'Infrared Sensor'?", "id": "Pendeteksi Halangan Pakai Sinar Merah." },
  { "en": "Apa Itu 'Gas Sensor'?", "id": "Pendeteksi Kebocoran Gas Berbahaya." },
  { "en": "Apa Itu 'Soil Moisture Sensor'?", "id": "Pengukur Kelembaban Tanah Tanaman." },
  { "en": "Apa Itu 'Rain Sensor'?", "id": "Pendeteksi Turunnya Air Hujan." },
  { "en": "Apa Itu 'Load Cell'?", "id": "Sensor Berat Untuk Timbangan Digital." },
  { "en": "Apa Itu 'Strain Gauge'?", "id": "Sensor Regangan Benda Logam." },
  { "en": "Apa Itu 'Accelerometer'?", "id": "Pendeteksi Percepatan Dan Kemiringan Benda." },
  { "en": "Apa Itu 'Gyroscope'?", "id": "Pendeteksi Putaran Sudut Benda." },
  { "en": "Apa Itu 'Magnetometer'?", "id": "Pendeteksi Arah Mata Angin Kompas." },
  { "en": "Apa Itu 'Hall Effect Sensor'?", "id": "Pendeteksi Medan Magnet Tanpa Sentuh." },
  { "en": "Apa Itu 'Rotary Encoder'?", "id": "Tombol Putar Digital Tanpa Batas." },
  { "en": "Apa Itu 'Limit Switch'?", "id": "Sakelar Pembatas Gerak Mekanik." },
  { "en": "Apa Itu 'Relay Module'?", "id": "Sakelar Listrik Kendali Mikrokontroler." },
  { "en": "Apa Itu 'SSR' (Solid State Relay)?", "id": "Relay Awet Tanpa Bunyi Klik." },
  { "en": "Apa Itu 'Seven Segment'?", "id": "Layar Angka Delapan Garis Merah." },
  { "en": "Apa Itu 'LCD 16x2'?", "id": "Layar Teks Sederhana Dua Baris." },
  { "en": "Apa Itu 'OLED Display'?", "id": "Layar Grafis Tajam Hemat Daya." },
  { "en": "Apa Itu 'Dot Matrix'?", "id": "Layar Titik Titik Lampu LED." },
  { "en": "Apa Itu 'Buzzer'?", "id": "Komponen Pembuat Suara Beep." },
  { "en": "Apa Itu 'Speaker'?", "id": "Pengubah Sinyal Listrik Jadi Suara." },
  { "en": "Apa Itu 'Microphone'?", "id": "Pengubah Suara Jadi Sinyal Listrik." },
  { "en": "Apa Itu 'Potentiometer'?", "id": "Putaran Pengatur Nilai Hambatan." },
  { "en": "Apa Itu 'Trimpot'?", "id": "Potensiometer Kecil Setel Pakai Obeng." },
  { "en": "Apa Itu 'Encoder Disk'?", "id": "Piringan Berlubang Sensor Kecepatan Motor." },
  { "en": "Apa Itu 'Servo Motor'?", "id": "Motor Penggerak Sudut Yang Presisi." },
  { "en": "Apa Itu 'Stepper Motor'?", "id": "Motor Berputar Langkah Demi Langkah." },
  { "en": "Apa Itu 'DC Motor'?", "id": "Motor Putar Biasa Mainan Mobil." },
  { "en": "Apa Itu 'Brushless Motor' (BLDC)?", "id": "Motor Drone Cepat Tanpa Sikat." },
  { "en": "Apa Itu 'Solenoid'?", "id": "Pendorong Magnetik Gerak Maju Mundur." },
  { "en": "Apa Itu 'Linear Actuator'?", "id": "Pendorong Benda Gerak Lurus Kuat." },
  { "en": "Apa Itu 'Battery 18650'?", "id": "Baterai Laptop Umum Dipakai Robot." },
  { "en": "Apa Itu 'Li-Po Battery'?", "id": "Baterai Drone Tipis Tenaga Besar." },
  { "en": "Apa Itu 'NiMH Battery'?", "id": "Baterai Cas Pengganti Baterai Biasa." },
  { "en": "Apa Itu 'Coin Cell'?", "id": "Baterai Pipih Jam Tangan." },
  { "en": "Apa Itu 'Battery Holder'?", "id": "Kotak Tempat Menaruh Baterai." },
  { "en": "Apa Itu 'USB Cable'?", "id": "Kabel Data Ke Komputer." },
  { "en": "Apa Itu 'Header Pin'?", "id": "Jarum Emas Konektor Di PCB." },
  { "en": "Apa Itu 'Female Header'?", "id": "Lubang Colokan Kabel Jumper." },
  { "en": "Apa Itu 'Terminal Block'?", "id": "Sambungan Kabel Jepit Pakai Obeng." },
  { "en": "Apa Itu 'DC Jack'?", "id": "Lubang Colokan Adaptor Listrik." },
  { "en": "Apa Itu 'Push Button'?", "id": "Tombol Tekan Balik Sendiri." },
  { "en": "Apa Itu 'Tactile Switch'?", "id": "Tombol Kecil Klik Di PCB." },
  { "en": "Apa Itu 'DIP Switch'?", "id": "Deretan Sakelar Kecil Pengatur Mode." },
  { "en": "Apa Itu 'Slide Switch'?", "id": "Sakelar Geser Kiri Kanan." },
  { "en": "Apa Itu 'Toggle Switch'?", "id": "Sakelar Batang Cetek Cetok." },
  { "en": "Apa Itu 'Rocker Switch'?", "id": "Sakelar Besar Biasa Di Tembok." },
  { "en": "Apa Itu 'Fuse Holder'?", "id": "Rumah Tempat Sekring Kaca." },
  { "en": "Apa Itu 'Heat Shrink'?", "id": "Selang Bakar Pelindung Sambungan Kabel." },
  { "en": "Apa Itu 'Cable Tie'?", "id": "Tali Plastik Pengikat Rapikan Kabel." },
  { "en": "Apa Itu 'Spacer' (Standoff)?", "id": "Kaki Penyangga Papan PCB." },
  { "en": "Apa Itu 'Enclosure'?", "id": "Kotak Wadah Pelindung Alat Elektronik." },
  { "en": "Apa Itu 'Soldering Mat'?", "id": "Alas Tahan Panas Meja Solder." },
  { "en": "Apa Itu 'Third Hand'?", "id": "Alat Pemegang Papan Saat Nyolder." },
  { "en": "Apa Itu 'Magnifying Glass'?", "id": "Kaca Pembesar Lihat Komponen Kecil." },
  { "en": "Apa Itu 'Flux Pen'?", "id": "Spidol Cairan Pembersih Solder." },
  { "en": "Apa Itu 'Desoldering Pump'?", "id": "Penyedot Timah Saat Bongkar Komponen." },
  { "en": "Apa Itu 'Solder Wick'?", "id": "Pita Tembaga Isap Sisa Timah." },
  { "en": "Apa Itu 'Logic Analyzer'?", "id": "Alat Cek Sinyal Digital Banyak." },
  { "en": "Apa Itu 'Frequency Counter'?", "id": "Alat Hitung Jumlah Getaran Sinyal." },
  { "en": "Apa Itu 'Function Generator'?", "id": "Alat Pembuat Gelombang Sinyal Uji." },
  { "en": "Apa Itu 'Power Supply'?", "id": "Sumber Listrik Untuk Coba Alat." },
  { "en": "Apa Itu 'Variac'?", "id": "Trafo Pengatur Tegangan AC Manual." },
  { "en": "Apa Itu 'Isolation Transformer'?", "id": "Trafo Pemisah Listrik Biar Aman." },
  { "en": "Apa Itu 'SMT' (Surface Mount Technology)?", "id": "Teknologi Pasang Komponen Tempel Permukaan." },
  { "en": "Apa Itu 'THT' (Through Hole Technology)?", "id": "Teknologi Komponen Kaki Tembus Papan." },
  { "en": "Apa Itu 'Reflow Oven'?", "id": "Oven Pemanas Timah Cair PCB." },
  { "en": "Apa Itu 'Wave Soldering'?", "id": "Mesin Solder Ombak Timah Panas." },
  { "en": "Apa Itu 'Pick and Place Machine'?", "id": "Robot Pemasang Komponen Chip Otomatis." },
  { "en": "Apa Itu 'Solder Paste'?", "id": "Timah Kental Seperti Krim Gigi." },
  { "en": "Apa Itu 'Stencil'?", "id": "Cetakan Pola Oles Timah PCB." },
  { "en": "Apa Itu 'Flux Residue'?", "id": "Sisa Kotoran Kimia Bekas Solder." },
  { "en": "Apa Itu 'Conformal Coating'?", "id": "Lapisan Anti Air Pelindung PCB." },
  { "en": "Apa Itu 'Reverse Polarity'?", "id": "Terbalik Pasang Kutub Positif Negatif." },
  { "en": "Apa Itu 'Regenerative Braking'?", "id": "Pengereman Yang Mengisi Ulang Baterai." },
  { "en": "Apa Itu 'Charging Station' (SPKLU)?", "id": "Tempat Isi Listrik Mobil Listrik." },
  { "en": "Apa Itu 'On-Board Charger'?", "id": "Alat Cas Di Dalam Mobil." },
  { "en": "Apa Itu 'Range Anxiety'?", "id": "Takut Baterai Habis Di Jalan." },
  { "en": "Apa Itu 'Battery Pack'?", "id": "Gabungan Banyak Sel Baterai Besar." },
  { "en": "Apa Itu 'Thermal Management'?", "id": "Sistem Pendingin Baterai Agar Awet." },
  { "en": "Apa Itu 'Traction Motor'?", "id": "Motor Utama Penggerak Roda Mobil." },
  { "en": "Apa Itu 'Inverter Motor'?", "id": "Pengubah Arus Baterai Ke Motor." },
  { "en": "Apa Itu 'Hybrid Vehicle'?", "id": "Mobil Pakai Bensin Dan Listrik." },
  { "en": "Apa Itu 'Plug-in Hybrid'?", "id": "Mobil Hybrid Bisa Dicas Kabel." },
  { "en": "Apa Itu 'Fuel Cell'?", "id": "Penghasil Listrik Dari Gas Hidrogen." },
  { "en": "Apa Itu 'Arc Flash'?", "id": "Ledakan Api Listrik Sangat Panas." },
  { "en": "Apa Itu 'Arc Blast'?", "id": "Gelombang Kejut Ledakan Listrik." },
  { "en": "Apa Itu 'Lock Out Tag Out' (LOTO)?", "id": "Gembok Pengaman Saat Perbaikan Mesin." },
  { "en": "Apa Itu 'Ground Fault'?", "id": "Arus Bocor Masuk Ke Tanah." },
  { "en": "Apa Itu 'Insulation Resistance'?", "id": "Kekuatan Bahan Tahan Bocor Listrik." },
  { "en": "Apa Itu 'Continuity Test'?", "id": "Tes Kabel Putus Atau Sambung." },
  { "en": "Apa Itu 'Live Wire'?", "id": "Kabel Yang Ada Setrumnya." },
  { "en": "Apa Itu 'Dead Wire'?", "id": "Kabel Mati Tidak Ada Setrum." },
  { "en": "Apa Itu 'Hot Stick'?", "id": "Tongkat Isolator Kerja Tegangan Tinggi." },
  { "en": "Apa Itu 'Safety Switch'?", "id": "Sakelar Pemutus Arus Darurat." },
  { "en": "Apa Itu 'Emergency Stop'?", "id": "Tombol Merah Stop Mesin Seketika." },
  { "en": "Apa Itu 'Open Loop Control'?", "id": "Sistem Kendali Tanpa Koreksi Otomatis." },
  { "en": "Apa Itu 'Closed Loop Control'?", "id": "Sistem Kendali Dengan Koreksi Otomatis." },
  { "en": "Apa Itu 'PID Controller'?", "id": "Rumus Matematika Penstabil Gerakan Mesin." },
  { "en": "Apa Itu 'Proportional Control'?", "id": "Kendali Sesuai Besar Kecilnya Error." },
  { "en": "Apa Itu 'Integral Control'?", "id": "Kendali Koreksi Akumulasi Error Lama." },
  { "en": "Apa Itu 'Derivative Control'?", "id": "Kendali Prediksi Error Masa Depan." },
  { "en": "Apa Itu 'Set Point'?", "id": "Nilai Target Yang Diinginkan Sistem." },
  { "en": "Apa Itu 'Process Variable'?", "id": "Nilai Hasil Ukur Saat Ini." },
  { "en": "Apa Itu 'Disturbance'?", "id": "Gangguan Luar Yang Merusak Kestabilan." },
  { "en": "Apa Itu 'Hysteresis Loop'?", "id": "Kurva Keterlambatan Respon Bahan Magnet." },
  { "en": "Apa Itu 'Eddy Current'?", "id": "Arus Liar Panaskan Inti Besi." },
  { "en": "Apa Itu 'Skin Effect'?", "id": "Arus AC Lewat Kulit Kabel." },
  { "en": "Apa Itu 'Corona Discharge'?", "id": "Listrik Bocor Ke Udara Berdesis." },
  { "en": "Apa Itu 'Dielectric Strength'?", "id": "Batas Tegangan Tembus Bahan Isolator." },
  { "en": "Apa Itu 'Permeability'?", "id": "Kemampuan Bahan Menyerap Medan Magnet." },
  { "en": "Apa Itu 'Permittivity'?", "id": "Kemampuan Bahan Menyerap Medan Listrik." },
  { "en": "Apa Itu 'Ferromagnetic'?", "id": "Bahan Yang Sangat Kuat Ditarik Magnet." },
  { "en": "Apa Itu 'Paramagnetic'?", "id": "Bahan Yang Lemah Ditarik Magnet." },
  { "en": "Apa Itu 'Diamagnetic'?", "id": "Bahan Yang Ditolak Oleh Magnet." },
  { "en": "Apa Itu 'Superconductivity'?", "id": "Aliran Listrik Tanpa Hambatan Dingin." },
  { "en": "Apa Itu 'Piezoelectric'?", "id": "Kristal Hasilkan Listrik Jika Ditekan." },
  { "en": "Apa Itu 'Thermoelectric'?", "id": "Beda Panas Hasilkan Listrik Langsung." },
  { "en": "Apa Itu 'Photoelectric'?", "id": "Cahaya Hasilkan Listrik Pada Logam." },
  { "en": "Apa Itu 'Zigbee'?", "id": "Radio Jarak Dekat Hemat Baterai." },
  { "en": "Apa Itu 'LoRaWAN'?", "id": "Radio Jarak Jauh Hemat Daya." },
  { "en": "Apa Itu 'NB-IoT'?", "id": "Internet Barang Lewat Sinyal Seluler." },
  { "en": "Apa Itu 'Bluetooth Low Energy'?", "id": "Bluetooth Hemat Baterai Untuk Sensor." },
  { "en": "Apa Itu 'Mesh Network'?", "id": "Jaringan Saling Sambung Banyak Titik." },
  { "en": "Apa Itu 'Gateway'?", "id": "Pintu Gerbang Data Ke Internet." },
  { "en": "Apa Itu 'Smart Home Hub'?", "id": "Otak Pengendali Rumah Pintar Terpusat." },
  { "en": "Apa Itu 'Actuator'?", "id": "Alat Penggerak Mekanik Hasil Perintah." },
  { "en": "Apa Itu 'Solenoid Valve'?", "id": "Kran Buka Tutup Pakai Listrik." },
  { "en": "Apa Itu 'Relay Shield'?", "id": "Papan Tambahan Relay Untuk Arduino." },
  { "en": "Apa Itu 'Motor Driver'?", "id": "Modul Pengendali Kecepatan Motor DC." },
  { "en": "Apa Itu 'H-Bridge'?", "id": "Rangkaian Pembalik Arah Putar Motor." },
  { "en": "Apa Itu 'Optoisolator'?", "id": "Pemisah Sinyal Listrik Cahaya Aman." },
  { "en": "Apa Itu 'Voltage Divider'?", "id": "Penurun Tegangan Pakai Dua Resistor." },
  { "en": "Apa Itu 'Pull-up Resistor'?", "id": "Resistor Penjaga Logika Satu Stabil." },
  { "en": "Apa Itu 'Pull-down Resistor'?", "id": "Resistor Penjaga Logika Nol Stabil." },
  { "en": "Apa Itu 'Debounce'?", "id": "Penghilang Sinyal Getar Tombol Mekanik." },
  { "en": "Apa Itu 'Analog Signal'?", "id": "Sinyal Gelombang Halus Tanpa Putus." },
  { "en": "Apa Itu 'Digital Signal'?", "id": "Sinyal Kotak Putus Putus Biner." },
  { "en": "Apa Itu 'Frequency'?", "id": "Banyaknya Getaran Dalam Satu Detik." },
  { "en": "Apa Itu 'Period'?", "id": "Waktu Untuk Satu Getaran Penuh." },
  { "en": "Apa Itu 'Amplitude'?", "id": "Tinggi Rendahnya Puncak Gelombang Sinyal." },
  { "en": "Apa Itu 'Phase Shift'?", "id": "Pergeseran Waktu Mulai Gelombang Sinyal." },
  { "en": "Apa Itu 'Impedance'?", "id": "Hambatan Total Pada Arus AC." },
  { "en": "Apa Itu 'Resonance'?", "id": "Getaran Paling Kuat Pada Frekuensi Pas." },
  { "en": "Apa Itu 'Bandwidth'?", "id": "Lebar Jalur Frekuensi Yang Dipakai." },
  { "en": "Apa Itu 'Noise Figure'?", "id": "Ukuran Seberapa Berisik Suatu Alat." },
  { "en": "Apa Itu 'Signal to Noise'?", "id": "Perbandingan Sinyal Bagus Lawan Berisik." },
  { "en": "Apa Itu 'Multilayer PCB'?", "id": "Papan Sirkuit Tumpuk Banyak Lapis." },
  { "en": "Apa Itu 'Blind Via'?", "id": "Lubang PCB Tidak Tembus Sampai Bawah." },
  { "en": "Apa Itu 'Buried Via'?", "id": "Lubang PCB Terkubur Di Dalam." },
  { "en": "Apa Itu 'Fiducial Mark'?", "id": "Tanda Titik Acuan Mesin Robot." },
  { "en": "Apa Itu 'Panelization'?", "id": "Menggabung Banyak PCB Jadi Satu Lembar." },
  { "en": "Apa Itu 'V-Cut'?", "id": "Garis Potong PCB Biar Mudah Patah." },
  { "en": "Apa Itu 'Gerber Viewer'?", "id": "Software Melihat Desain Cetak PCB." },
  { "en": "Apa Itu 'BOM' (Bill of Materials)?", "id": "Daftar Belanja Komponen Yang Lengkap." },
  { "en": "Apa Itu 'CPL' (Component Placement)?", "id": "File Koordinat Letak Komponen Robot." },
  { "en": "Apa Itu 'Silicon Wafer'?", "id": "Piringan Bahan Dasar Chip Prosesor." },
  { "en": "Apa Itu 'Lithography'?", "id": "Proses Cetak Pola Chip Cahaya." },
  { "en": "Apa Itu 'Etching' (Chip)?", "id": "Proses Kikis Bahan Bikin Transistor." },
  { "en": "Apa Itu 'Doping' (Chip)?", "id": "Suntik Zat Asing Ke Silikon." },
  { "en": "Apa Itu 'Cleanroom'?", "id": "Ruang Pabrik Chip Bebas Debu." },
  { "en": "Apa Itu 'Resistor Fixed'?", "id": "Resistor Dengan Nilai Hambatan Tetap." },
  { "en": "Apa Itu 'Resistor Variable'?", "id": "Resistor Yang Nilainya Bisa Diubah." },
  { "en": "Apa Itu 'LDR' (Light Dependent Resistor)?", "id": "Resistor Yang Berubah Kena Cahaya." },
  { "en": "Apa Itu 'Thermistor NTC'?", "id": "Hambatan Turun Jika Suhu Naik." },
  { "en": "Apa Itu 'Thermistor PTC'?", "id": "Hambatan Naik Jika Suhu Naik." },
  { "en": "Apa Itu 'Capacitor Ceramic'?", "id": "Kapasitor Kecil Tahan Frekuensi Tinggi." },
  { "en": "Apa Itu 'Capacitor Electrolytic' (Elco)?", "id": "Kapasitor Tabung Punya Kutub Plus Minus." },
  { "en": "Apa Itu 'Capacitor Tantalum'?", "id": "Kapasitor Stabil Ukuran Kecil Mahal." },
  { "en": "Apa Itu 'Inductor Core'?", "id": "Inti Besi Di Dalam Gulungan." },
  { "en": "Apa Itu 'Air Core Inductor'?", "id": "Induktor Tanpa Inti Besi Kosong." },
  { "en": "Apa Itu 'Toroid Inductor'?", "id": "Induktor Bentuk Cincin Donat Efisien." },
  { "en": "Apa Itu 'Ferrite Bead'?", "id": "Manik Magnet Peredam Sinyal Berisik." },
  { "en": "Apa Itu 'Transformer Step-Up'?", "id": "Trafo Penaik Tegangan Listrik AC." },
  { "en": "Apa Itu 'Transformer Step-Down'?", "id": "Trafo Penurun Tegangan Listrik AC." },
  { "en": "Apa Itu 'Isolation Transformer'?", "id": "Trafo Pemisah Sirkuit Biar Aman." },
  { "en": "Apa Itu 'Autotransformer'?", "id": "Trafo Satu Gulungan Hemat Tempat." },
  { "en": "Apa Itu 'Center Tap Transformer'?", "id": "Trafo Dengan Titik Tengah Netral." },
  { "en": "Apa Itu 'Rectifier Diode'?", "id": "Dioda Penyearah Arus Listrik Besar." },
  { "en": "Apa Itu 'Signal Diode'?", "id": "Dioda Pemroses Sinyal Kecil Cepat." },
  { "en": "Apa Itu 'Schottky Diode'?", "id": "Dioda Penyearah Cepat Tegangan Rendah." },
  { "en": "Apa Itu 'Zener Diode'?", "id": "Dioda Penstabil Tegangan Mundur." },
  { "en": "Apa Itu 'LED RGB'?", "id": "Lampu LED Tiga Warna Dasar." },
  { "en": "Apa Itu 'Photodiode'?", "id": "Sensor Cahaya Jadi Arus Listrik." },
  { "en": "Apa Itu 'Laser Diode'?", "id": "Dioda Pemancar Sinar Laser Fokus." },
  { "en": "Apa Itu 'Transistor NPN'?", "id": "Transistor Aktif Dengan Arus Positif." },
  { "en": "Apa Itu 'Transistor PNP'?", "id": "Transistor Aktif Dengan Arus Negatif." },
  { "en": "Apa Itu 'Darlington Pair'?", "id": "Dua Transistor Gabung Penguatan Ganda." },
  { "en": "Apa Itu 'MOSFET N-Channel'?", "id": "Sakelar Cepat Aktif Tegangan Positif." },
  { "en": "Apa Itu 'MOSFET P-Channel'?", "id": "Sakelar Cepat Aktif Tegangan Negatif." },
  { "en": "Apa Itu 'IGBT'?", "id": "Gabungan Transistor Dan Mosfet Kuat." },
  { "en": "Apa Itu 'Thyristor (SCR)'?", "id": "Sakelar Arus Searah Daya Besar." },
  { "en": "Apa Itu 'Triac'?", "id": "Sakelar Arus Bolak Balik AC." },
  { "en": "Apa Itu 'Diac'?", "id": "Pemicu Triac Agar Bekerja Stabil." },
  { "en": "Apa Itu 'Crystal Oscillator'?", "id": "Pembangkit Detak Jantung Chip Digital." },
  { "en": "Apa Itu 'Resonator'?", "id": "Komponen Getar Pengganti Kristal Murah." },
  { "en": "Apa Itu 'Fuse Fast Blow'?", "id": "Sekring Putus Cepat Saat Korslet." },
  { "en": "Apa Itu 'Fuse Slow Blow'?", "id": "Sekring Tahan Lonjakan Sesaat Awal." },
  { "en": "Apa Itu 'Thermal Fuse'?", "id": "Sekring Putus Jika Suhu Panas." },
  { "en": "Apa Itu 'Relay SPDT'?", "id": "Relay Satu Induk Dua Cabang." },
  { "en": "Apa Itu 'Relay DPDT'?", "id": "Relay Dua Induk Dua Cabang." },
  { "en": "Apa Itu 'Reed Switch'?", "id": "Sakelar Kaca Aktif Kena Magnet." },
  { "en": "Apa Itu 'Micro Switch'?", "id": "Sakelar Kecil Peka Tekanan Ringan." },
  { "en": "Apa Itu 'DIP Switch'?", "id": "Sakelar Baris Kecil Di PCB." },
  { "en": "Apa Itu 'Push Button NC'?", "id": "Tombol Tekan Malah Memutus Arus." },
  { "en": "Apa Itu 'Push Button NO'?", "id": "Tombol Tekan Baru Mengalirkan Arus." },
  { "en": "Apa Itu 'Breadboard Power Module'?", "id": "Penyuplai Listrik Khusus Papan Rakit." },
  { "en": "Apa Itu 'Jumper Male-Male'?", "id": "Kabel Tusuk Ujung Ke Ujung." },
  { "en": "Apa Itu 'Jumper Male-Female'?", "id": "Kabel Tusuk Ujung Ke Lubang." },
  { "en": "Apa Itu 'Jumper Female-Female'?", "id": "Kabel Lubang Ke Lubang Konektor." },
  { "en": "Apa Itu 'IC Socket'?", "id": "Dudukan Chip Agar Mudah Bongkar." },
  { "en": "Apa Itu 'Heatsink Compound'?", "id": "Pasta Pendingin Olesan Logam Panas." },
  { "en": "Apa Itu 'Solder Wire'?", "id": "Kawat Timah Untuk Menyambung Komponen." },
  { "en": "Apa Itu 'Soldering Iron Tip'?", "id": "Mata Solder Tempat Panas Kumpul." },
  { "en": "Apa Itu 'Multimeter Analog'?", "id": "Alat Ukur Pakai Jarum Penunjuk." },
  { "en": "Apa Itu 'Multimeter Digital'?", "id": "Alat Ukur Pakai Layar Angka." },
  { "en": "Apa Itu 'Clamp Meter'?", "id": "Tang Ukur Arus Tanpa Potong." },
  { "en": "Apa Itu 'Oscilloscope Probe'?", "id": "Kabel Tusuk Alat Lihat Gelombang." },
  { "en": "Apa Itu 'Signal Generator'?", "id": "Alat Pembuat Gelombang Sinus Kotak." },
  { "en": "Apa Itu 'Power Supply Variable'?", "id": "Sumber Listrik Bisa Diatur Tegangan." },
  { "en": "Apa Itu 'Logic Probe'?", "id": "Pena Cek Logika High Low." },
  { "en": "Apa Itu 'Frequency Counter'?", "id": "Penghitung Jumlah Getaran Per Detik." },
  { "en": "Apa Itu 'LCR Meter'?", "id": "Pengukur Induktor Kapasitor Dan Resistor." },
  { "en": "Apa Itu 'ESR Meter'?", "id": "Pengukur Kesehatan Kapasitor Elco Lama." },
  { "en": "Apa Itu 'Transistor Tester'?", "id": "Alat Cek Kaki Dan Jenis Transistor." },
  { "en": "Apa Itu 'IC Tester'?", "id": "Alat Cek Kondisi Chip Rusak." },
  { "en": "Apa Itu 'Battery Tester'?", "id": "Alat Cek Sisa Isi Baterai." },
  { "en": "Apa Itu 'Continuity Tester'?", "id": "Alat Cek Kabel Putus Bunyi." },
  { "en": "Apa Itu 'Phase Sequence Tester'?", "id": "Cek Urutan Kabel Listrik 3 Fasa." },
  { "en": "Apa Itu 'Earth Tester'?", "id": "Alat Ukur Tahanan Tanah Grounding." },
  { "en": "Apa Itu 'Insulation Tester' (Megger)?", "id": "Alat Cek Kebocoran Isolasi Kabel." },
  { "en": "Apa Itu 'Lux Meter'?", "id": "Alat Ukur Kekuatan Cahaya Lampu." },
  { "en": "Apa Itu 'Sound Level Meter'?", "id": "Alat Ukur Kebisingan Suara dB." },
  { "en": "Apa Itu 'Tachometer'?", "id": "Alat Ukur Kecepatan Putaran Motor." },
  { "en": "Apa Itu 'Thermometer Infrared'?", "id": "Pengukur Suhu Tembak Tanpa Sentuh." },
  { "en": "Apa Itu 'Thermal Camera'?", "id": "Kamera Melihat Panas Pada Alat." },
  { "en": "Apa Itu 'Anemometer'?", "id": "Alat Ukur Kecepatan Angin Kipas." },
  { "en": "Apa Itu 'Distance Meter'?", "id": "Meteran Laser Pengukur Jarak Ruangan." },
  { "en": "Apa Itu 'Microcontroller 8-bit'?", "id": "Chip Sederhana Data Delapan Jalur." },
  { "en": "Apa Itu 'Microcontroller 32-bit'?", "id": "Chip Canggih Data Tiga Dua." },
  { "en": "Apa Itu 'Processor Core'?", "id": "Inti Otak Pemroses Dalam Chip." },
  { "en": "Apa Itu 'Clock Speed'?", "id": "Kecepatan Kerja Prosesor Per Detik." },
  { "en": "Apa Itu 'RAM Internal'?", "id": "Memori Kerja Di Dalam Chip." },
  { "en": "Apa Itu 'Flash Memory'?", "id": "Memori Simpan Program Di Chip." },
  { "en": "Apa Itu 'EEPROM'?", "id": "Memori Data Awet Bisa Dihapus." },
  { "en": "Apa Itu 'Watchdog Timer'?", "id": "Penjaga Reset Jika Sistem Macet." },
  { "en": "Apa Itu 'Analog Input'?", "id": "Pin Baca Tegangan Naik Turun." },
  { "en": "Apa Itu 'Digital Output'?", "id": "Pin Kirim Sinyal Nyala Mati." },
  { "en": "Apa Itu 'PWM Output'?", "id": "Pin Pengatur Daya Lampu Motor." },
  { "en": "Apa Itu 'Serial Port'?", "id": "Pintu Komunikasi Data Berurutan." },
  { "en": "Apa Itu 'USB Port'?", "id": "Colokan Standar Data Ke Komputer." },
  { "en": "Apa Itu 'Ethernet Port'?", "id": "Colokan Kabel Internet Jaringan LAN." },
  { "en": "Apa Itu 'Wi-Fi Module'?", "id": "Alat Sambung Internet Tanpa Kabel." },
  { "en": "Apa Itu 'Bluetooth Module'?", "id": "Alat Sambung HP Jarak Dekat." },
  { "en": "Apa Itu 'GSM Module'?", "id": "Alat Pasang Kartu HP Seluler." },
  { "en": "Apa Itu 'GPS Module'?", "id": "Alat Pelacak Lokasi Dari Satelit." },
  { "en": "Apa Itu 'Camera Module'?", "id": "Mata Kamera Kecil Untuk Robot." },
  { "en": "Apa Itu 'OLED Display'?", "id": "Layar Kecil Tajam Hemat Listrik." },
  { "en": "Apa Itu 'LCD Display'?", "id": "Layar Kristal Cair Tampilan Huruf." },
  { "en": "Apa Itu 'Touch Sensor'?", "id": "Tombol Sentuh Jari Tanpa Tekan." },
  { "en": "Apa Itu 'Fingerprint Sensor'?", "id": "Pembaca Sidik Jari Untuk Kunci." },
  { "en": "Apa Itu 'RFID Reader'?", "id": "Pembaca Kartu Tempel Tanpa Kontak." },
  { "en": "Apa Itu 'Servo Controller'?", "id": "Pengendali Banyak Motor Servo Sekaligus." },
  { "en": "Apa Itu 'Motor Driver'?", "id": "Penguat Arus Untuk Putar Motor." },
  { "en": "Apa Itu 'Step Down Module'?", "id": "Modul Penurun Tegangan DC Praktis." },
  { "en": "Apa Itu 'Step Up Module'?", "id": "Modul Penaik Tegangan DC Praktis." },
  { "en": "Apa Itu 'Battery Charger Module'?", "id": "Alat Cas Baterai Lithium Otomatis." },
  { "en": "Apa Itu 'Active High'?", "id": "Sinyal Nyala Saat Tegangan Tinggi." },
  { "en": "Apa Itu 'Active Low'?", "id": "Sinyal Nyala Saat Tegangan Rendah." },
  { "en": "Apa Itu 'Floating Pin'?", "id": "Kaki Chip Tidak Terhubung Apapun." },
  { "en": "Apa Itu 'Pull-up Resistor'?", "id": "Resistor Penarik Ke Tegangan Positif." },
  { "en": "Apa Itu 'Pull-down Resistor'?", "id": "Resistor Penarik Ke Tegangan Negatif." },
  { "en": "Apa Itu 'Debouncing'?", "id": "Pencegah Sinyal Getar Tombol Mekanis." },
  { "en": "Apa Itu 'Clock Cycle'?", "id": "Satu Putaran Detak Kerja Prosesor." },
  { "en": "Apa Itu 'Instruction Cycle'?", "id": "Waktu Proses Satu Perintah Mesin." },
  { "en": "Apa Itu 'Pipeline'?", "id": "Proses Antrian Perintah Dalam Chip." },
  { "en": "Apa Itu 'Interrupt Vector'?", "id": "Alamat Memori Penangan Sinyal Interupsi." },
  { "en": "Apa Itu 'Open Collector'?", "id": "Output Transistor Tanpa Resistor Internal." },
  { "en": "Apa Itu 'Push-Pull Output'?", "id": "Output Bisa Dorong Dan Tarik Arus." },
  { "en": "Apa Itu 'Differential Pair'?", "id": "Dua Kabel Sinyal Saling Berlawanan." },
  { "en": "Apa Itu 'Twisted Pair'?", "id": "Kabel Dipelintir Kurangi Gangguan Sinyal." },
  { "en": "Apa Itu 'Shielded Wire'?", "id": "Kabel Dengan Lapisan Logam Pelindung." },
  { "en": "Apa Itu 'Ground Loop'?", "id": "Arus Putar Bikin Dengung Audio." },
  { "en": "Apa Itu 'Common Ground'?", "id": "Satu Titik Tanah Untuk Semua Alat." },
  { "en": "Apa Itu 'Star Ground'?", "id": "Semua Ground Kumpul Satu Titik." },
  { "en": "Apa Itu 'Daisy Chain'?", "id": "Sambungan Alat Berderet Satu Satu." },
  { "en": "Apa Itu 'Buck-Boost Converter'?", "id": "Pengatur Tegangan Naik Turun Otomatis." },
  { "en": "Apa Itu 'LDO Regulator'?", "id": "Penstabil Tegangan Selisih Sangat Rendah." },
  { "en": "Apa Itu 'Heat Dissipation'?", "id": "Cara Komponen Membuang Panas Lebih." },
  { "en": "Apa Itu 'Thermal Resistance'?", "id": "Hambatan Aliran Panas Pada Benda." },
  { "en": "Apa Itu 'Thermal Paste'?", "id": "Krim Penghantar Panas Ke Heatsink." },
  { "en": "Apa Itu 'Mica Insulator'?", "id": "Plastik Tahan Panas Isolator Transistor." },
  { "en": "Apa Itu 'Soldering Flux'?", "id": "Cairan Pemudah Timah Menempel Rapi." },
  { "en": "Apa Itu 'Rosin Core'?", "id": "Flux Di Dalam Kawat Timah." },
  { "en": "Apa Itu 'Cold Joint'?", "id": "Solderan Matang Tidak Sempurna Retak." },
  { "en": "Apa Itu 'Dry Joint'?", "id": "Solderan Kering Tidak Nempel Kaki." },
  { "en": "Apa Itu 'Short Circuit'?", "id": "Hubungan Pendek Arus Listrik Besar." },
  { "en": "Apa Itu 'Open Circuit'?", "id": "Rangkaian Putus Arus Tidak Mengalir." },
  { "en": "Apa Itu 'Closed Circuit'?", "id": "Rangkaian Nyambung Arus Bisa Mengalir." },
  { "en": "Apa Itu 'Series Circuit'?", "id": "Rangkaian Berderet Arus Sama Rata." },
  { "en": "Apa Itu 'Parallel Circuit'?", "id": "Rangkaian Sejajar Tegangan Sama Rata." },
  { "en": "Apa Itu 'Voltage Drop'?", "id": "Tegangan Hilang Di Tengah Kabel." },
  { "en": "Apa Itu 'Current Limit'?", "id": "Batas Maksimal Arus Yang Lewat." },
  { "en": "Apa Itu 'Power Rating'?", "id": "Batas Kemampuan Daya Suatu Komponen." },
  { "en": "Apa Itu 'Tolerance'?", "id": "Batas Kewajaran Nilai Melenceng Komponen." },
  { "en": "Apa Itu 'Temperature Coefficient'?", "id": "Perubahan Nilai Akibat Perubahan Suhu." },
  { "en": "Apa Itu 'Anode'?", "id": "Kutub Positif Pada Komponen Dioda." },
  { "en": "Apa Itu 'Cathode'?", "id": "Kutub Negatif Pada Komponen Dioda." },
  { "en": "Apa Itu 'Gate' (Mosfet)?", "id": "Kaki Pemicu Sakelar Transistor Mosfet." },
  { "en": "Apa Itu 'Drain' (Mosfet)?", "id": "Kaki Tempat Masuk Arus Mosfet." },
  { "en": "Apa Itu 'Source' (Mosfet)?", "id": "Kaki Tempat Keluar Arus Mosfet." },
  { "en": "Apa Itu 'Base' (BJT)?", "id": "Kaki Pengendali Arus Transistor Biasa." },
  { "en": "Apa Itu 'Collector' (BJT)?", "id": "Kaki Penampung Arus Transistor Biasa." },
  { "en": "Apa Itu 'Emitter' (BJT)?", "id": "Kaki Pembuang Arus Transistor Biasa." },
  { "en": "Apa Itu 'Primary Winding'?", "id": "Gulungan Masukan Pada Trafo Listrik." },
  { "en": "Apa Itu 'Secondary Winding'?", "id": "Gulungan Keluaran Pada Trafo Listrik." },
  { "en": "Apa Itu 'Multimeter Probe'?", "id": "Kabel Tusuk Merah Hitam Tester." },
  { "en": "Apa Itu 'Alligator Clip'?", "id": "Jepit Buaya Sambung Kabel Sementara." },
  { "en": "Apa Itu 'Banana Jack'?", "id": "Lubang Colokan Kabel Alat Ukur." },
  { "en": "Apa Itu 'Test Point'?", "id": "Titik Logam Untuk Cek Sinyal." },
  { "en": "Apa Itu 'Dummy Load'?", "id": "Beban Buatan Untuk Tes Alat." },
  { "en": "Apa Itu 'Safety Fuse'?", "id": "Sekring Pengaman Kebakaran Alat Listrik." },
  { "en": "Apa Itu 'Circuit Breaker'?", "id": "Sakelar Otomatis Pemutus Arus Lebih." },
  { "en": "Apa Itu 'Earth Leakage'?", "id": "Kebocoran Listrik Ke Tanah Bahaya." },
  { "en": "Apa Itu 'Insulation Tape'?", "id": "Solasi Plastik Pembungkus Sambungan Kabel." },
  { "en": "Apa Itu 'Cable Gland'?", "id": "Pengunci Kabel Masuk Kotak Panel." },
  { "en": "Apa Itu 'Conduit Pipe'?", "id": "Pipa Pelindung Kabel Di Dinding." },
  { "en": "Apa Itu 'Cable Tray'?", "id": "Rak Penyangga Jalur Kabel Banyak." },
  { "en": "Apa Itu 'Wiring Duct'?", "id": "Jalur Kabel Kotak Berlubang Panel." },
  { "en": "Apa Itu 'Terminal Block'?", "id": "Konektor Sambung Kabel Pakai Baut." },
  { "en": "Apa Itu 'Din Rail'?", "id": "Rel Besi Dudukan Komponen Panel." },
  { "en": "Apa Itu 'Pilot Lamp'?", "id": "Lampu Indikator Status Mesin Panel." },
  { "en": "Apa Itu 'Push Button'?", "id": "Tombol Tekan Operasi Mesin Panel." },
  { "en": "Apa Itu 'Selector Switch'?", "id": "Sakelar Putar Pilih Mode Mesin." },
  { "en": "Apa Itu 'Emergency Stop'?", "id": "Tombol Jamur Stop Mesin Darurat." },
  { "en": "Apa Itu 'Limit Switch'?", "id": "Sakelar Pembatas Gerak Mekanik Mesin." },
  { "en": "Apa Itu 'Inverter Welding'?", "id": "Mesin Las Listrik Hemat Daya." },
  { "en": "Apa Itu 'Spot Welding'?", "id": "Las Titik Sambung Plat Baterai." },
  { "en": "Apa Itu 'Soldering Station'?", "id": "Alat Solder Dengan Pengatur Suhu." },
  { "en": "Apa Itu 'Hot Air Gun'?", "id": "Pemanas Udara Untuk Lepas Chip." },
  { "en": "Apa Itu 'Desoldering Wick'?", "id": "Pita Tembaga Penyerap Timah Cair." },
  { "en": "Apa Itu 'Flux Paste'?", "id": "Krim Pembersih Oksidasi Kaki Komponen." },
  { "en": "Apa Itu 'Magnifying Lamp'?", "id": "Lampu Baca Plus Kaca Pembesar." },
  { "en": "Apa Itu 'Helping Hand'?", "id": "Penjepit PCB Tangan Ketiga Solder." },
  { "en": "Apa Itu 'Smoke Absorber'?", "id": "Kipas Penyedot Asap Solder Beracun." },
  { "en": "Apa Itu 'Anti-Static Mat'?", "id": "Alas Meja Tahan Listrik Statis." },
  { "en": "Apa Itu 'Ground Strap'?", "id": "Gelang Pembuang Listrik Statis Tubuh." },
  { "en": "Apa Itu 'ESD Tweezers'?", "id": "Pinset Anti Listrik Statis Aman." },
  { "en": "Apa Itu 'Wire Stripper'?", "id": "Tang Pengupas Kulit Kabel Rapi." },
  { "en": "Apa Itu 'Crimping Tool'?", "id": "Tang Press Skun Kepala Kabel." },
  { "en": "Apa Itu 'Cable Tester'?", "id": "Alat Cek Kabel Putus Nyambung." },
  { "en": "Apa Itu 'Punch Down Tool'?", "id": "Alat Tekan Kabel Soket Jaringan." },
  { "en": "Apa Itu 'Fiber Cleaver'?", "id": "Alat Potong Kaca Serat Optik." },
  { "en": "Apa Itu 'Optical Power Meter'?", "id": "Alat Ukur Kekuatan Cahaya Fiber." },
  { "en": "Apa Itu 'Visual Fault Locator'?", "id": "Senter Laser Cek Kabel Putus." },
  { "en": "Apa Itu 'Fusion Splicer'?", "id": "Mesin Sambung Kabel Serat Optik." },
  { "en": "Apa Itu 'Servo Motor'?", "id": "Motor Pintar Bisa Atur Sudut." },
  { "en": "Apa Itu 'Stepper Motor'?", "id": "Motor Gerak Langkah Demi Langkah." },
  { "en": "Apa Itu 'Brushless Motor'?", "id": "Motor Cepat Tanpa Sikat Arang." },
  { "en": "Apa Itu 'Gearbox Motor'?", "id": "Motor Dengan Gigi Penambah Torsi." },
  { "en": "Apa Itu 'Vibration Motor'?", "id": "Motor Pembuat Getar Stik Game." },
  { "en": "Apa Itu 'Water Pump'?", "id": "Motor Pompa Air Kecil Elektronik." },
  { "en": "Apa Itu 'Solenoid Lock'?", "id": "Kunci Pintu Listrik Gerak Magnet." },
  { "en": "Apa Itu 'Relay Module'?", "id": "Modul Sakelar Listrik Untuk Arduino." },
  { "en": "Apa Itu 'Mosfet Module'?", "id": "Modul Sakelar Cepat Untuk Arduino." },
  { "en": "Apa Itu 'Motor Shield'?", "id": "Papan Pengendali Motor Untuk Arduino." },
  { "en": "Apa Itu 'Shift Register'?", "id": "Chip Penggeser Data Bit Berurutan." },
  { "en": "Apa Itu 'Flip-Flop D'?", "id": "Penyimpan Data Satu Bit Sementara." },
  { "en": "Apa Itu 'Flip-Flop JK'?", "id": "Penyimpan Data Dengan Fitur Toggle." },
  { "en": "Apa Itu 'Counter Up'?", "id": "Penghitung Naik Jumlah Pulsa Masuk." },
  { "en": "Apa Itu 'Counter Down'?", "id": "Penghitung Mundur Jumlah Pulsa Masuk." },
  { "en": "Apa Itu 'Decoder'?", "id": "Penerjemah Kode Biner Ke Desimal." },
  { "en": "Apa Itu 'Encoder'?", "id": "Pengubah Tombol Jadi Kode Biner." },
  { "en": "Apa Itu 'Multiplexer' (Mux)?", "id": "Pemilih Satu Data Dari Banyak." },
  { "en": "Apa Itu 'Demultiplexer' (Demux)?", "id": "Pembagi Satu Data Ke Banyak." },
  { "en": "Apa Itu 'Seven Segment Common Anode'?", "id": "Kaki Positif Digabung Jadi Satu." },
  { "en": "Apa Itu 'Seven Segment Common Cathode'?", "id": "Kaki Negatif Digabung Jadi Satu." },
  { "en": "Apa Itu 'Dot Matrix Display'?", "id": "Layar Titik Titik Lampu Led." },
  { "en": "Apa Itu 'LCD I2C'?", "id": "Layar Teks Hemat Kabel Data." },
  { "en": "Apa Itu 'Keypad Matrix'?", "id": "Papan Tombol Susunan Baris Kolom." },
  { "en": "Apa Itu 'Rotary Switch'?", "id": "Sakelar Putar Pilih Banyak Posisi." },
  { "en": "Apa Itu 'Toggle Switch'?", "id": "Sakelar Tuas Cetek Cetok Manual." },
  { "en": "Apa Itu 'Rocker Switch'?", "id": "Sakelar Jungkit Biasa Di Tembok." },
  { "en": "Apa Itu 'Limit Switch'?", "id": "Sakelar Pembatas Gerakan Mesin Mekanik." },
  { "en": "Apa Itu 'Reed Switch'?", "id": "Sakelar Kaca Aktif Dekat Magnet." },
  { "en": "Apa Itu 'Tilt Switch'?", "id": "Sakelar Aktif Jika Benda Miring." },
  { "en": "Apa Itu 'Vibration Sensor'?", "id": "Sensor Pendeteksi Getaran Atau Guncangan." },
  { "en": "Apa Itu 'Flame Sensor'?", "id": "Sensor Pendeteksi Api Kebakaran Dini." },
  { "en": "Apa Itu 'Gas Sensor MQ'?", "id": "Sensor Pendeteksi Kebocoran Gas Udara." },
  { "en": "Apa Itu 'Water Level Sensor'?", "id": "Sensor Tinggi Air Dalam Tangki." },
  { "en": "Apa Itu 'Soil Moisture Sensor'?", "id": "Sensor Kelembaban Tanah Untuk Tanaman." },
  { "en": "Apa Itu 'Rain Sensor'?", "id": "Sensor Deteksi Turunnya Air Hujan." },
  { "en": "Apa Itu 'Sound Sensor'?", "id": "Sensor Pendeteksi Suara Atau Tepukan." },
  { "en": "Apa Itu 'Light Sensor' (LDR)?", "id": "Sensor Cahaya Gelap Jadi Terang." },
  { "en": "Apa Itu 'Infrared Obstacle Sensor'?", "id": "Sensor Halangan Jarak Dekat Murah." },
  { "en": "Apa Itu 'Ultrasonic Distance Sensor'?", "id": "Sensor Jarak Pakai Gelombang Suara." },
  { "en": "Apa Itu 'PIR Motion Sensor'?", "id": "Sensor Gerak Tubuh Manusia Hangat." },
  { "en": "Apa Itu 'Accelerometer Gyroscope'?", "id": "Sensor Gerak Dan Kemiringan Benda." },
  { "en": "Apa Itu 'Magnetometer Compass'?", "id": "Sensor Arah Mata Angin Digital." },
  { "en": "Apa Itu 'Barometric Pressure Sensor'?", "id": "Sensor Tekanan Udara Dan Ketinggian." },
  { "en": "Apa Itu 'Temperature Humidity Sensor'?", "id": "Sensor Suhu Dan Kelembaban Udara." },
  { "en": "Apa Itu 'Thermocouple Type K'?", "id": "Sensor Suhu Tinggi Tahan Panas." },
  { "en": "Apa Itu 'Load Cell Weight'?", "id": "Sensor Berat Untuk Timbangan Digital." },
  { "en": "Apa Itu 'Strain Gauge'?", "id": "Sensor Regangan Benda Akibat Tekanan." },
  { "en": "Apa Itu 'Flex Sensor'?", "id": "Sensor Tekuk Jari Tangan Robot." },
  { "en": "Apa Itu 'Heart Rate Sensor'?", "id": "Sensor Detak Jantung Jari Tangan." },
  { "en": "Apa Itu 'Fingerprint Scanner'?", "id": "Pemindai Sidik Jari Kunci Pintu." },
  { "en": "Apa Itu 'RFID Tag'?", "id": "Kartu Chip Identitas Tanpa Kabel." },
  { "en": "Apa Itu 'NFC Sticker'?", "id": "Stiker Chip Tempel Jarak Dekat." },
  { "en": "Apa Itu 'Bluetooth HC-05'?", "id": "Modul Komunikasi HP Jarak Dekat." },
  { "en": "Apa Itu 'WiFi ESP8266'?", "id": "Modul Internet Murah Untuk Alat." },
  { "en": "Apa Itu 'GSM SIM800L'?", "id": "Modul Kartu HP Kirim SMS." },
  { "en": "Apa Itu 'GPS Module Neo'?", "id": "Modul Pelacak Lokasi Dari Satelit." },
  { "en": "Apa Itu 'LoRa Module'?", "id": "Modul Radio Jarak Jauh Hemat." },
  { "en": "Apa Itu 'NRF24L01 Module'?", "id": "Modul Radio Murah Jarak Menengah." },
  { "en": "Apa Itu 'Ethernet Shield'?", "id": "Modul Kabel LAN Untuk Arduino." },
  { "en": "Apa Itu 'Relay 1 Channel'?", "id": "Sakelar Listrik Satu Jalur Kontrol." },
  { "en": "Apa Itu 'Relay 4 Channel'?", "id": "Sakelar Listrik Empat Jalur Kontrol." },
  { "en": "Apa Itu 'Solid State Relay'?", "id": "Relay Awet Tanpa Suara Cetek." },
  { "en": "Apa Itu 'Mosfet Driver Module'?", "id": "Modul Sakelar Cepat Arus DC." },
  { "en": "Apa Itu 'Motor Driver L298N'?", "id": "Pengendali Motor DC Maju Mundur." },
  { "en": "Apa Itu 'Motor Driver L293D'?", "id": "Chip Pengendali Motor Kecil Murah." },
  { "en": "Apa Itu 'Servo Motor SG90'?", "id": "Motor Kecil Penggerak Sudut Tepat." },
  { "en": "Apa Itu 'Stepper Motor 28BYJ'?", "id": "Motor Langkah Pelan Tapi Pasti." },
  { "en": "Apa Itu 'DC Gearbox Motor'?", "id": "Motor DC Kuning Robot Mobil." },
  { "en": "Apa Itu 'Brushless Motor Drone'?", "id": "Motor Putaran Sangat Tinggi Kuat." },
  { "en": "Apa Itu 'Solenoid Door Lock'?", "id": "Kunci Pintu Elektrik Gerak Magnet." },
  { "en": "Apa Itu 'Water Pump Mini'?", "id": "Pompa Air Kecil Celup Akuarium." },
  { "en": "Apa Itu 'Peristaltic Pump'?", "id": "Pompa Selang Untuk Cairan Kimia." },
  { "en": "Apa Itu 'Fan Cooling 12V'?", "id": "Kipas Pendingin Alat Elektronik Panas." },
  { "en": "Apa Itu 'Heat Sink Aluminum'?", "id": "Logam Sirip Pembuang Panas Komponen." },
  { "en": "Apa Itu 'Thermal Paste Grease'?", "id": "Pasta Penghantar Panas Ke Pendingin." },
  { "en": "Apa Itu 'Insulating Mica'?", "id": "Plastik Penyekat Listrik Transistor Panas." },
  { "en": "Apa Itu 'PCB Standoff Spacer'?", "id": "Baut Kaki Penyangga Papan Sirkuit." },
  { "en": "Apa Itu 'Enclosure Box Plastic'?", "id": "Kotak Wadah Plastik Pelindung Alat." },
  { "en": "Apa Itu 'Terminal Block Screw'?", "id": "Konektor Kabel Jepit Pakai Obeng." },
  { "en": "Apa Itu 'DC Barrel Jack'?", "id": "Lubang Colokan Adaptor Listrik Bundar." },
  { "en": "Apa Itu 'USB Type-B Port'?", "id": "Colokan Kabel Printer Pada Arduino." },
  { "en": "Apa Itu 'Micro USB Port'?", "id": "Colokan Kabel Cas HP Lama." },
  { "en": "Apa Itu 'USB Type-C Port'?", "id": "Colokan Kabel Cas HP Baru." },
  { "en": "Apa Itu 'Pin Header Male'?", "id": "Jarum Konektor Keras Di PCB." },
  { "en": "Apa Itu 'Pin Header Female'?", "id": "Lubang Konektor Plastik Di PCB." },
  { "en": "Apa Itu 'Jumper Wire Male-Male'?", "id": "Kabel Tusuk Ke Tusuk Breadboard." },
  { "en": "Apa Itu 'Jumper Wire Male-Female'?", "id": "Kabel Tusuk Ke Lubang Sensor." },
  { "en": "Apa Itu 'Jumper Wire Female-Female'?", "id": "Kabel Lubang Ke Lubang Modul." },
  { "en": "Apa Itu 'Battery 18650 Holder'?", "id": "Kotak Tempat Baterai Laptop Silinder." },
  { "en": "Apa Itu 'Battery 9V Clip'?", "id": "Kancing Jepit Baterai Kotak Sembilan." },
  { "en": "Apa Itu 'AA Battery Holder'?", "id": "Kotak Tempat Baterai Jam Dinding." },
  { "en": "Apa Itu 'Coin Cell Holder'?", "id": "Tempat Baterai Pipih Jam Tangan." },
  { "en": "Apa Itu 'Solar Panel Mini'?", "id": "Panel Surya Kecil Mainan Edukasi." },
  { "en": "Apa Itu 'Dynamo DC Motor'?", "id": "Generator Listrik Kecil Putar Tangan." },
  { "en": "Apa Itu 'Peltier Thermoelectric'?", "id": "Keramik Pendingin Sisi Satu Panas." },
  { "en": "Apa Itu 'Piezo Buzzer'?", "id": "Speaker Kecil Bunyi Beep Nyaring." },
  { "en": "Apa Itu 'Electret Microphone'?", "id": "Mic Kecil Bulat Perekam Suara." },
  { "en": "Apa Itu 'Audio Amplifier Module'?", "id": "Papan Penguat Suara Speaker Kecil." },
  { "en": "Apa Itu 'Step Up Boost'?", "id": "Modul Penaik Tegangan DC Adjustable." },
  { "en": "Apa Itu 'Step Down Buck'?", "id": "Modul Penurun Tegangan DC Adjustable." },
  { "en": "Apa Itu 'Battery Charging Board'?", "id": "Modul Cas Baterai Lithium Otomatis." },
  { "en": "Apa Itu 'BMS Protection Board'?", "id": "Papan Pengaman Baterai Biar Awet." },
  { "en": "Apa Itu 'Power Bank Module'?", "id": "Modul Pembuat Power Bank Sendiri." },
  { "en": "Apa Itu 'Wireless Charging Module'?", "id": "Modul Cas Tanpa Kabel Tempel." },
  { "en": "Apa Itu 'USB to TTL'?", "id": "Alat Sambung Chip Ke Komputer." },
  { "en": "Apa Itu 'Logic Level Converter'?", "id": "Penyelaras Tegangan Sinyal 5V 3V." },
  { "en": "Apa Itu 'Breadboard Power Supply'?", "id": "Modul Listrik Tusuk Papan Rakit." },
  { "en": "Apa Itu 'Prototyping Perfboard'?", "id": "Papan PCB Bolong Siap Solder." },
  { "en": "Apa Itu 'VCC'?", "id": "Sumber Tegangan Positif Pada Rangkaian." },
  { "en": "Apa Itu 'GND' (Ground)?", "id": "Titik Nol Atau Negatif Rangkaian." },
  { "en": "Apa Itu 'VIN'?", "id": "Lubang Masuk Tegangan Ke Modul." },
  { "en": "Apa Itu 'VOUT'?", "id": "Lubang Keluar Tegangan Dari Modul." },
  { "en": "Apa Itu 'High Logic' (1)?", "id": "Kondisi Nyala Atau Tegangan Positif." },
  { "en": "Apa Itu 'Low Logic' (0)?", "id": "Kondisi Mati Atau Tegangan Nol." },
  { "en": "Apa Itu 'Rising Edge'?", "id": "Perubahan Sinyal Dari Mati Ke Nyala." },
  { "en": "Apa Itu 'Falling Edge'?", "id": "Perubahan Sinyal Dari Nyala Ke Mati." },
  { "en": "Apa Itu 'Pulse Width'?", "id": "Lebar Waktu Sinyal Saat Menyala." },
  { "en": "Apa Itu 'Clock Signal'?", "id": "Detak Jantung Pengatur Kecepatan Chip." },
  { "en": "Apa Itu 'Reset Pin'?", "id": "Kaki Untuk Mulai Ulang Sistem." },
  { "en": "Apa Itu 'Enable Pin'?", "id": "Kaki Untuk Mengaktifkan Fungsi Chip." },
  { "en": "Apa Itu 'Chip Select'?", "id": "Kaki Memilih Chip Yang Diajak Bicara." },
  { "en": "Apa Itu 'MISO' (SPI)?", "id": "Data Masuk Ke Master Dari Slave." },
  { "en": "Apa Itu 'MOSI' (SPI)?", "id": "Data Keluar Dari Master Ke Slave." },
  { "en": "Apa Itu 'SCK' (SPI)?", "id": "Kabel Detak Waktu Komunikasi SPI." },
  { "en": "Apa Itu 'SDA' (I2C)?", "id": "Kabel Data Pada Komunikasi I2C." },
  { "en": "Apa Itu 'SCL' (I2C)?", "id": "Kabel Detak Waktu Komunikasi I2C." },
  { "en": "Apa Itu 'TX' (Transmit)?", "id": "Kaki Pengirim Data Komunikasi Serial." },
  { "en": "Apa Itu 'RX' (Receive)?", "id": "Kaki Penerima Data Komunikasi Serial." },
  { "en": "Apa Itu 'Analog Reference' (AREF)?", "id": "Batas Atas Tegangan Pembacaan Sensor." },
  { "en": "Apa Itu 'Pull-up Internal'?", "id": "Resistor Dalam Chip Penarik Ke Positif." },
  { "en": "Apa Itu 'Watchdog Timer'?", "id": "Alarm Reset Jika Program Macet." },
  { "en": "Apa Itu 'Brown-out Detection'?", "id": "Reset Otomatis Jika Tegangan Drop." },
  { "en": "Apa Itu 'Bootloader'?", "id": "Program Awal Penerima Kode Baru." },
  { "en": "Apa Itu 'Firmware'?", "id": "Program Tetap Di Dalam Alat." },
  { "en": "Apa Itu 'Sketch' (Arduino)?", "id": "Sebutan Untuk Kode Program Arduino." },
  { "en": "Apa Itu 'Library' (Coding)?", "id": "Kumpulan Kode Siap Pakai Praktis." },
  { "en": "Apa Itu 'Variable'?", "id": "Wadah Penyimpan Data Dalam Program." },
  { "en": "Apa Itu 'Constant'?", "id": "Nilai Data Tetap Tidak Berubah." },
  { "en": "Apa Itu 'Loop'?", "id": "Perintah Berulang Ulang Tanpa Henti." },
  { "en": "Apa Itu 'If Statement'?", "id": "Perintah Logika Jika Maka Terjadi." },
  { "en": "Apa Itu 'Array'?", "id": "Barisan Data Sejenis Dalam Satu Wadah." },
  { "en": "Apa Itu 'Function'?", "id": "Blok Kode Tugas Khusus Tertentu." },
  { "en": "Apa Itu 'Debug'?", "id": "Mencari Kesalahan Pada Kode Program." },
  { "en": "Apa Itu 'Compile'?", "id": "Mengubah Kode Jadi Bahasa Mesin." },
  { "en": "Apa Itu 'Upload'?", "id": "Mengirim Program Ke Dalam Chip." },
  { "en": "Apa Itu 'Serial Monitor'?", "id": "Layar Pesan Komunikasi Di Komputer." },
  { "en": "Apa Itu 'Baud Rate'?", "id": "Kecepatan Ngobrol Data Per Detik." },
  { "en": "Apa Itu 'ASCII Code'?", "id": "Kode Angka Untuk Huruf Keyboard." },
  { "en": "Apa Itu 'Hex Code'?", "id": "Kode Bilangan Basis Enam Belas." },
  { "en": "Apa Itu 'Binary Code'?", "id": "Kode Bilangan Basis Dua Biner." },
  { "en": "Apa Itu 'Breadboard Mini'?", "id": "Papan Rakit Kecil Tempel Robot." },
  { "en": "Apa Itu 'PCB Dot Matrix'?", "id": "Papan Lubang Siap Solder Permanen." },
  { "en": "Apa Itu 'Flux Pen'?", "id": "Spidol Cairan Pembersih Kaki Komponen." },
  { "en": "Apa Itu 'Desoldering Pump'?", "id": "Alat Sedot Timah Solder Cair." },
  { "en": "Apa Itu 'Wire Cutter'?", "id": "Tang Potong Kaki Komponen Tajam." },
  { "en": "Apa Itu 'Needle Nose Pliers'?", "id": "Tang Lancip Penjepit Benda Kecil." },
  { "en": "Apa Itu 'Tweezers'?", "id": "Pinset Penjepit Komponen Chip Kecil." },
  { "en": "Apa Itu 'Magnifying Glass'?", "id": "Kaca Pembesar Melihat Jalur PCB." },
  { "en": "Apa Itu 'Third Hand Tool'?", "id": "Penjepit Papan PCB Saat Nyolder." },
  { "en": "Apa Itu 'Solder Mat'?", "id": "Alas Karet Tahan Panas Solder." },
  { "en": "Apa Itu 'Multimeter Probe'?", "id": "Kabel Jarum Merah Hitam Tester." },
  { "en": "Apa Itu 'Alligator Clip'?", "id": "Kabel Jepit Buaya Sambungan Cepat." },
  { "en": "Apa Itu 'Battery Snap'?", "id": "Kancing Kabel Baterai Kotak Sembilan." },
  { "en": "Apa Itu 'USB Cable'?", "id": "Kabel Data Penghubung Ke Komputer." },
  { "en": "Apa Itu 'DC Jack Male'?", "id": "Colokan Listrik Bulat Jantan." },
  { "en": "Apa Itu 'DC Jack Female'?", "id": "Lubang Colokan Listrik Bulat Betina." },
  { "en": "Apa Itu 'Terminal Screw'?", "id": "Lubang Kabel Jepit Pakai Obeng." },
  { "en": "Apa Itu 'Header Pin Male'?", "id": "Jarum Emas Konektor Papan Sirkuit." },
  { "en": "Apa Itu 'Header Pin Female'?", "id": "Lubang Konektor Hitam Papan Sirkuit." },
  { "en": "Apa Itu 'IC Socket'?", "id": "Dudukan Chip Agar Mudah Diganti." },
  { "en": "Apa Itu 'ZIF Socket'?", "id": "Dudukan Chip Tuas Jepit Nol." },
  { "en": "Apa Itu 'Fuse Holder'?", "id": "Rumah Tempat Sekring Kaca Pengaman." },
  { "en": "Apa Itu 'Switch Toggle'?", "id": "Sakelar Batang Besi Cetek Cetok." },
  { "en": "Apa Itu 'Switch Push Button'?", "id": "Tombol Tekan Balik Sendiri." },
  { "en": "Apa Itu 'Switch Slide'?", "id": "Sakelar Geser Kiri Kanan Kecil." },
  { "en": "Apa Itu 'Switch Rocker'?", "id": "Sakelar Lampu Besar Ada Lampunya." },
  { "en": "Apa Itu 'Switch Dip'?", "id": "Sakelar Baris Kecil Pengatur Mode." },
  { "en": "Apa Itu 'Potentiometer Knob'?", "id": "Tutup Putaran Pengatur Volume Plastik." },
  { "en": "Apa Itu 'Spacer Nylon'?", "id": "Baut Penyangga Papan PCB Plastik." },
  { "en": "Apa Itu 'Screw M3'?", "id": "Baut Kecil Standar Rakit Elektronik." },
  { "en": "Apa Itu 'Nut M3'?", "id": "Mur Kecil Pasangan Baut M3." },
  { "en": "Apa Itu 'Heat Shrink Tube'?", "id": "Selang Bakar Pembungkus Sambungan Kabel." },
  { "en": "Apa Itu 'Box Project'?", "id": "Kotak Plastik Wadah Alat Elektronik." },
  { "en": "Apa Itu 'Relay 5V'?", "id": "Sakelar Listrik Kendali Tegangan Rendah." },
  { "en": "Apa Itu 'Relay 12V'?", "id": "Sakelar Listrik Kendali Tegangan Sedang." },
  { "en": "Apa Itu 'Optocoupler'?", "id": "Pemisah Sinyal Pakai Cahaya Aman." },
  { "en": "Apa Itu 'Transistor NPN'?", "id": "Sakelar Aktif Sinyal Positif." },
  { "en": "Apa Itu 'Transistor PNP'?", "id": "Sakelar Aktif Sinyal Negatif." },
  { "en": "Apa Itu 'Mosfet Logic Level'?", "id": "Sakelar Kuat Bisa Langsung Arduino." },
  { "en": "Apa Itu 'Voltage Regulator 5V'?", "id": "Penstabil Tegangan Jadi Lima Volt." },
  { "en": "Apa Itu 'Voltage Regulator 3.3V'?", "id": "Penstabil Tegangan Jadi Tiga Koma Tiga." },
  { "en": "Apa Itu 'Diode Rectifier'?", "id": "Dioda Penyearah Arus Besar Hitam." },
  { "en": "Apa Itu 'Diode Zener'?", "id": "Dioda Penstabil Tegangan Balik Kaca." },
  { "en": "Apa Itu 'LED Red'?", "id": "Lampu Indikator Warna Merah Kecil." },
  { "en": "Apa Itu 'LED Green'?", "id": "Lampu Indikator Warna Hijau Kecil." },
  { "en": "Apa Itu 'LED Blue'?", "id": "Lampu Indikator Warna Biru Terang." },
  { "en": "Apa Itu 'Resistor 220 Ohm'?", "id": "Penahan Arus Untuk Lampu LED." },
  { "en": "Apa Itu 'Resistor 10K Ohm'?", "id": "Penahan Arus Untuk Tombol Input." },
  { "en": "Apa Itu 'Capacitor 100nF'?", "id": "Kapasitor Kecil Pembuang Sinyal Berisik." },
  { "en": "Apa Itu 'Capacitor 1000uF'?", "id": "Kapasitor Besar Penampung Daya Sesaat." },
  { "en": "Apa Itu 'Inductor Coil'?", "id": "Gulungan Kawat Tembaga Penyimpan Magnet." },
  { "en": "Apa Itu 'Crystal 16MHz'?", "id": "Jantung Detak Waktu Arduino Uno." },
  { "en": "Apa Itu 'Micro USB Socket'?", "id": "Lubang Cas HP Android Lama." },
  { "en": "Apa Itu 'Type C Socket'?", "id": "Lubang Cas HP Android Baru." },
  { "en": "Apa Itu 'Memory Card Slot'?", "id": "Tempat Masuk Kartu Memori SD." },
  { "en": "Apa Itu 'SIM Card Slot'?", "id": "Tempat Masuk Kartu HP GSM." },
  { "en": "Apa Itu 'IC 555 Timer'?", "id": "Chip Pengatur Waktu Paling Legendaris." },
  { "en": "Apa Itu 'IC 741 Op-Amp'?", "id": "Chip Penguat Sinyal Analog Jadul." },
  { "en": "Apa Itu 'IC 7805'?", "id": "Penstabil Tegangan Jadi Lima Volt." },
  { "en": "Apa Itu 'IC 7812'?", "id": "Penstabil Tegangan Jadi Dua Belas Volt." },
  { "en": "Apa Itu 'IC LM317'?", "id": "Penstabil Tegangan Yang Bisa Diatur." },
  { "en": "Apa Itu 'IC ULN2003'?", "id": "Chip Pengendali Motor Stepper Kecil." },
  { "en": "Apa Itu 'IC L293D'?", "id": "Chip Pengendali Dua Motor DC." },
  { "en": "Apa Itu 'IC Atmega328'?", "id": "Otak Utama Papan Arduino Uno." },
  { "en": "Apa Itu 'IC ESP8266'?", "id": "Chip Wifi Murah Untuk Iot." },
  { "en": "Apa Itu 'IC ESP32'?", "id": "Chip Wifi Dan Bluetooth Canggih." },
  { "en": "Apa Itu 'Optocoupler PC817'?", "id": "Pemisah Sinyal Listrik Paling Umum." },
  { "en": "Apa Itu 'Transistor BC547'?", "id": "Transistor Kecil NPN Serba Guna." },
  { "en": "Apa Itu 'Transistor 2N2222'?", "id": "Transistor Sakelar Arus Kecil Logam." },
  { "en": "Apa Itu 'Mosfet IRFZ44N'?", "id": "Sakelar Elektronik Daya Besar Umum." },
  { "en": "Apa Itu 'Triac BT136'?", "id": "Sakelar Lampu Listrik AC Rumahan." },
  { "en": "Apa Itu 'Connector JST'?", "id": "Soket Kabel Putih Baterai Kecil." },
  { "en": "Apa Itu 'Connector XT60'?", "id": "Soket Kuning Kuat Baterai Drone." },
  { "en": "Apa Itu 'Connector Dupont'?", "id": "Kabel Tusuk Hitam Papan Rakit." },
  { "en": "Apa Itu 'Connector Molex'?", "id": "Soket Kabel Putih Komputer Lama." },
  { "en": "Apa Itu 'Connector RJ45'?", "id": "Kepala Kabel Internet Jaringan LAN." },
  { "en": "Apa Itu 'Connector USB-A'?", "id": "Colokan Standar Flashdisk Di Komputer." },
  { "en": "Apa Itu 'Connector USB-B'?", "id": "Colokan Kotak Kabel Printer Scanner." },
  { "en": "Apa Itu 'Connector Micro-USB'?", "id": "Colokan Pipih Cas HP Lama." },
  { "en": "Apa Itu 'Connector USB-C'?", "id": "Colokan Lonjong Cas HP Baru." },
  { "en": "Apa Itu 'Connector HDMI'?", "id": "Colokan Kabel Gambar Ke TV." },
  { "en": "Apa Itu 'Connector VGA'?", "id": "Colokan Biru Kabel Monitor Lama." },
  { "en": "Apa Itu 'Connector Audio 3.5mm'?", "id": "Colokan Bulat Headset Kabel Biasa." },
  { "en": "Apa Itu 'Screw Terminal'?", "id": "Lubang Kabel Jepit Pakai Obeng." },
  { "en": "Apa Itu 'Ribbon Cable'?", "id": "Kabel Pipih Lebar Banyak Jalur." },
  { "en": "Apa Itu 'Twisted Pair Cable'?", "id": "Kabel Pelintir Kurangi Gangguan Sinyal." },
  { "en": "Apa Itu 'Shielded Cable'?", "id": "Kabel Bungkus Logam Anti Berisik." },
  { "en": "Apa Itu 'Enamel Wire'?", "id": "Kawat Tembaga Lilitan Dinamo Motor." },
  { "en": "Apa Itu 'Switching Power Supply'?", "id": "Adaptor Ringan Efisien Tanpa Trafo." },
  { "en": "Apa Itu 'Linear Power Supply'?", "id": "Adaptor Berat Pakai Trafo Besi." },
  { "en": "Apa Itu 'Variable Power Supply'?", "id": "Adaptor Bisa Diatur Voltasenya." },
  { "en": "Apa Itu 'AC Adapter'?", "id": "Pengubah Listrik Tembok Jadi DC." },
  { "en": "Apa Itu 'Battery Eliminator'?", "id": "Alat Pengganti Baterai Pakai Listrik." },
  { "en": "Apa Itu 'Inverter Pure Sine Wave'?", "id": "Pengubah DC Ke AC Gelombang Halus." },
  { "en": "Apa Itu 'Inverter Modified Sine Wave'?", "id": "Pengubah DC Ke AC Gelombang Kasar." },
  { "en": "Apa Itu 'UPS Offline'?", "id": "Baterai Cadangan Ada Jeda Pindah." },
  { "en": "Apa Itu 'UPS Online'?", "id": "Baterai Cadangan Tanpa Jeda Pindah." },
  { "en": "Apa Itu 'Isolation Transformer'?", "id": "Trafo Pemisah Keamanan Anti Setrum." },
  { "en": "Apa Itu 'Variac' (Variable AC)?", "id": "Alat Putar Pengatur Tegangan PLN." },
  { "en": "Apa Itu 'Load Bank'?", "id": "Alat Pembuang Daya Untuk Tes." },
  { "en": "Apa Itu 'Dummy Load'?", "id": "Beban Palsu Untuk Cek Pemancar." },
  { "en": "Apa Itu 'Test Bench'?", "id": "Meja Kerja Lengkap Alat Ukur." },
  { "en": "Apa Itu 'Workbench Mat'?", "id": "Alas Karet Meja Kerja Elektronik." },
  { "en": "Apa Itu 'ESD Strap'?", "id": "Gelang Anti Listrik Statis Tubuh." },
  { "en": "Apa Itu 'Fume Extractor'?", "id": "Kipas Penyedot Asap Timah Solder." },
  { "en": "Apa Itu 'Soldering Station'?", "id": "Solder Canggih Ada Pengatur Suhu." },
  { "en": "Apa Itu 'Hot Air Rework'?", "id": "Pemanas Udara Lepas Chip Tempel." },
  { "en": "Apa Itu 'Solder Sucker'?", "id": "Pompa Sedot Timah Solder Cair." },
  { "en": "Apa Itu 'PCB Holder'?", "id": "Penjepit Papan PCB Saat Nyolder." },
  { "en": "Apa Itu 'Magnifying Lamp'?", "id": "Lampu Meja Ada Kaca Pembesar." },
  { "en": "Apa Itu 'Wire Stripper'?", "id": "Tang Kupas Kulit Kabel Otomatis." },
  { "en": "Apa Itu 'Flush Cutter'?", "id": "Tang Potong Kaki Komponen Rata." },
  { "en": "Apa Itu 'Needle Nose Pliers'?", "id": "Tang Cucut Lancip Penjepit Kabel." },
  { "en": "Apa Itu 'Precision Screwdriver'?", "id": "Obeng Kecil Untuk Baut Halus." },
  { "en": "Apa Itu 'Digital Multimeter'?", "id": "Alat Ukur Listrik Layar Angka." },
  { "en": "Apa Itu 'Analog Multimeter'?", "id": "Alat Ukur Listrik Jarum Tunjuk." },
  { "en": "Apa Itu 'Clamp Meter'?", "id": "Tang Ukur Arus Tanpa Putus." },
  { "en": "Apa Itu 'Oscilloscope'?", "id": "Layar Melihat Bentuk Gelombang Listrik." },
  { "en": "Apa Itu 'Signal Generator'?", "id": "Pembuat Sinyal Gelombang Untuk Tes." },
  { "en": "Apa Itu 'Logic Analyzer'?", "id": "Perekam Sinyal Digital Banyak Kanal." },
  { "en": "Apa Itu 'LCR Meter'?", "id": "Pengukur Komponen Pasif Sangat Akurat." },
  { "en": "Apa Itu 'Component Tester'?", "id": "Alat Cek Jenis Kaki Komponen." },
  { "en": "Apa Itu 'Battery Tester'?", "id": "Alat Cek Sisa Daya Baterai." },
  { "en": "Apa Itu 'Voltage Detector'?", "id": "Pendeteksi Kabel Ada Setrumnya Tidak." },
  { "en": "Apa Itu 'Phase Sequence'?", "id": "Alat Cek Urutan Kabel 3 Fasa." },
  { "en": "Apa Itu 'Megger Test'?", "id": "Tes Kekuatan Isolasi Kabel Besar." },
  { "en": "Apa Itu 'Continuity Mode'?", "id": "Mode Cek Sambungan Kabel Bunyi." },
  { "en": "Apa Itu 'Diode Mode'?", "id": "Mode Cek Kondisi Komponen Dioda." },
  { "en": "Apa Itu 'Hold Button'?", "id": "Tombol Tahan Angka Di Layar." },
  { "en": "Apa Itu 'Backlight'?", "id": "Lampu Layar Alat Ukur Gelap." },
  { "en": "Apa Itu 'Auto Range'?", "id": "Alat Ukur Pilih Skala Otomatis." },
  { "en": "Apa Itu 'True RMS'?", "id": "Pengukuran Akurat Gelombang Tidak Murni." },
  { "en": "Apa Itu 'Sine Wave'?", "id": "Gelombang Halus Seperti Riak Air." },
  { "en": "Apa Itu 'Square Wave'?", "id": "Gelombang Kotak Sinyal Digital Komputer." },
  { "en": "Apa Itu 'Triangle Wave'?", "id": "Gelombang Segitiga Naik Turun Tajam." },
  { "en": "Apa Itu 'Sawtooth Wave'?", "id": "Gelombang Gigi Gergaji Miring Sebelah." },
  { "en": "Apa Itu 'PWM Signal'?", "id": "Sinyal Kotak Lebar Bisa Diatur." },
  { "en": "Apa Itu 'Analog Signal'?", "id": "Sinyal Nyambung Terus Tanpa Putus." },
  { "en": "Apa Itu 'Digital Signal'?", "id": "Sinyal Putus Putus Nol Satu." },
  { "en": "Apa Itu 'Noise Signal'?", "id": "Sinyal Gangguan Semut Di Layar." },
  { "en": "Apa Itu 'DC Offset'?", "id": "Geser Sinyal Ke Atas Bawah." },
  { "en": "Apa Itu 'Frequency'?", "id": "Kecepatan Getar Sinyal Per Detik." },
  { "en": "Apa Itu 'Period'?", "id": "Waktu Satu Gelombang Penuh Lewat." },
  { "en": "Apa Itu 'Phase Shift'?", "id": "Beda Waktu Mulai Dua Gelombang." },
  { "en": "Apa Itu 'Duty Cycle'?", "id": "Persen Waktu Sinyal Sedang Nyala." },
  { "en": "Apa Itu 'Op-Amp Inverting'?", "id": "Penguat Sinyal Dengan Fasa Terbalik." },
  { "en": "Apa Itu 'Op-Amp Non-Inverting'?", "id": "Penguat Sinyal Tanpa Membalik Fasa." },
  { "en": "Apa Itu 'Voltage Follower'?", "id": "Penyangga Tegangan Agar Sinyal Stabil." },
  { "en": "Apa Itu 'Comparator Circuit'?", "id": "Pembanding Nilai Dua Tegangan Masukan." },
  { "en": "Apa Itu 'Differential Amplifier'?", "id": "Penguat Selisih Dua Sinyal Masukan." },
  { "en": "Apa Itu 'Instrumentation Amplifier'?", "id": "Penguat Sinyal Sensor Sangat Presisi." },
  { "en": "Apa Itu 'Summing Amplifier'?", "id": "Penguat Penjumlah Beberapa Sinyal Masukan." },
  { "en": "Apa Itu 'Integrator Circuit'?", "id": "Rangkaian Matematika Pengubah Bentuk Gelombang." },
  { "en": "Apa Itu 'Differentiator Circuit'?", "id": "Rangkaian Pendeteksi Perubahan Cepat Sinyal." },
  { "en": "Apa Itu 'Active Filter'?", "id": "Penyaring Frekuensi Pakai Sumber Listrik." },
  { "en": "Apa Itu 'Passive Filter'?", "id": "Penyaring Frekuensi Tanpa Sumber Listrik." },
  { "en": "Apa Itu 'Butterworth Filter'?", "id": "Penyaring Frekuensi Dengan Respon Rata." },
  { "en": "Apa Itu 'Chebyshev Filter'?", "id": "Penyaring Frekuensi Dengan Potongan Tajam." },
  { "en": "Apa Itu 'Band Stop Filter'?", "id": "Penyaring Yang Membuang Frekuensi Tertentu." },
  { "en": "Apa Itu 'All Pass Filter'?", "id": "Penyaring Pengubah Fasa Tanpa Redaman." },
  { "en": "Apa Itu 'TTL Logic'?", "id": "Logika Digital Standar Lima Volt." },
  { "en": "Apa Itu 'CMOS Logic'?", "id": "Logika Digital Hemat Daya Modern." },
  { "en": "Apa Itu 'Open Collector'?", "id": "Output Mengambang Butuh Resistor Tarik." },
  { "en": "Apa Itu 'Tri-State Buffer'?", "id": "Gerbang Logika Dengan Tiga Kondisi." },
  { "en": "Apa Itu 'Schmitt Trigger'?", "id": "Pembersih Sinyal Berisik Jadi Kotak." },
  { "en": "Apa Itu 'Clock Pulse'?", "id": "Detak Jantung Pengatur Kecepatan Chip." },
  { "en": "Apa Itu 'Rising Edge'?", "id": "Sinyal Naik Dari Nol Ke Satu." },
  { "en": "Apa Itu 'Falling Edge'?", "id": "Sinyal Turun Dari Satu Ke Nol." },
  { "en": "Apa Itu 'Propagation Delay'?", "id": "Waktu Tunda Sinyal Lewat Gerbang." },
  { "en": "Apa Itu 'Fan-Out'?", "id": "Kemampuan Chip Menggerakkan Chip Lain." },
  { "en": "Apa Itu 'Flip-Flop RS'?", "id": "Penyimpan Memori Paling Sederhana." },
  { "en": "Apa Itu 'Latch Circuit'?", "id": "Rangkaian Pengunci Data Sementara." },
  { "en": "Apa Itu 'Shift Register'?", "id": "Rangkaian Geser Data Bit Berurutan." },
  { "en": "Apa Itu 'Binary Counter'?", "id": "Penghitung Angka Biner Secara Urut." },
  { "en": "Apa Itu 'Decade Counter'?", "id": "Penghitung Angka Sampai Sepuluh Saja." },
  { "en": "Apa Itu 'Multiplexer 8-to-1'?", "id": "Pemilih Satu Data Dari Delapan." },
  { "en": "Apa Itu 'Demultiplexer 1-to-8'?", "id": "Penyebar Satu Data Ke Delapan." },
  { "en": "Apa Itu 'Encoder Priority'?", "id": "Pemilih Tombol Penting Paling Dulu." },
  { "en": "Apa Itu 'Decoder 7-Segment'?", "id": "Penerjemah Biner Ke Layar Angka." },
  { "en": "Apa Itu 'MQTT Protocol'?", "id": "Bahasa Komunikasi Ringan Untuk Iot." },
  { "en": "Apa Itu 'HTTP Protocol'?", "id": "Bahasa Komunikasi Website Di Internet." },
  { "en": "Apa Itu 'CoAP Protocol'?", "id": "Bahasa Komunikasi Untuk Alat Kecil." },
  { "en": "Apa Itu 'Broker MQTT'?", "id": "Server Perantara Pesan Data Iot." },
  { "en": "Apa Itu 'Topic MQTT'?", "id": "Judul Pesan Dalam Komunikasi Iot." },
  { "en": "Apa Itu 'Publish Subscribe'?", "id": "Sistem Kirim Terima Pesan Langganan." },
  { "en": "Apa Itu 'JSON Format'?", "id": "Format Data Teks Mudah Dibaca." },
  { "en": "Apa Itu 'API' (Application Interface)?", "id": "Jembatan Penghubung Antar Dua Software." },
  { "en": "Apa Itu 'Gateway IoT'?", "id": "Pintu Gerbang Data Sensor Ke Cloud." },
  { "en": "Apa Itu 'Node Sensor'?", "id": "Titik Alat Pengambil Data Lingkungan." },
  { "en": "Apa Itu 'Mesh Topology'?", "id": "Jaringan Saling Sambung Banyak Titik." },
  { "en": "Apa Itu 'Star Topology'?", "id": "Jaringan Satu Pusat Banyak Cabang." },
  { "en": "Apa Itu 'Bus Topology'?", "id": "Jaringan Satu Kabel Utama Bersama." },
  { "en": "Apa Itu 'Ring Topology'?", "id": "Jaringan Melingkar Cincin Tanpa Ujung." },
  { "en": "Apa Itu 'IP Address Static'?", "id": "Alamat Jaringan Tetap Tidak Berubah." },
  { "en": "Apa Itu 'IP Address Dynamic'?", "id": "Alamat Jaringan Berubah Ubah Otomatis." },
  { "en": "Apa Itu 'Subnet Mask'?", "id": "Pemisah Alamat Jaringan Dan Alat." },
  { "en": "Apa Itu 'MAC Address'?", "id": "Nomor Seri Fisik Kartu Jaringan." },
  { "en": "Apa Itu 'Packet Data'?", "id": "Bungkusan Kecil Informasi Di Internet." },
  { "en": "Apa Itu 'Latency Network'?", "id": "Waktu Tunda Kirim Data Jaringan." },
  { "en": "Apa Itu 'Jitter Network'?", "id": "Ketidakstabilan Waktu Kedatangan Data." },
  { "en": "Apa Itu 'Snubber Circuit'?", "id": "Peredam Lonjakan Tegangan Pada Sakelar." },
  { "en": "Apa Itu 'Crowbar Circuit'?", "id": "Pengaman Korslet Paksa Saat Overvoltage." },
  { "en": "Apa Itu 'Flyback Diode'?", "id": "Dioda Pelindung Balikan Arus Induktor." },
  { "en": "Apa Itu 'Bleeder Resistor'?", "id": "Resistor Penguras Muatan Kapasitor Sisa." },
  { "en": "Apa Itu 'Inrush Current Limiter'?", "id": "Penahan Lonjakan Arus Awal Nyala." },
  { "en": "Apa Itu 'Soft Start'?", "id": "Fitur Nyala Pelan Agar Aman." },
  { "en": "Apa Itu 'Over Current Protection'?", "id": "Pelindung Alat Dari Arus Berlebih." },
  { "en": "Apa Itu 'Short Circuit Protection'?", "id": "Pelindung Alat Dari Hubungan Pendek." },
  { "en": "Apa Itu 'Thermal Shutdown'?", "id": "Mati Otomatis Jika Terlalu Panas." },
  { "en": "Apa Itu 'Reverse Polarity Protection'?", "id": "Pelindung Salah Pasang Kutub Baterai." },
  { "en": "Apa Itu 'Fuse' (Sekring)?", "id": "Kawat Putus Jika Arus Lebih." },
  { "en": "Apa Itu 'Circuit Breaker'?", "id": "Sakelar Trip Jika Beban Lebih." },
  { "en": "Apa Itu 'Ground Fault Interrupter'?", "id": "Pemutus Arus Bocor Ke Tanah." },
  { "en": "Apa Itu 'Stepper Unipolar'?", "id": "Motor Stepper Lima Atau Enam Kabel." },
  { "en": "Apa Itu 'Stepper Bipolar'?", "id": "Motor Stepper Empat Kabel Kuat." },
  { "en": "Apa Itu 'Microstepping'?", "id": "Teknik Gerak Motor Sangat Halus." },
  { "en": "Apa Itu 'Holding Torque'?", "id": "Kekuatan Motor Menahan Posisi Diam." },
  { "en": "Apa Itu 'Detent Torque'?", "id": "Tahanan Putar Saat Motor Mati." },
  { "en": "Apa Itu 'Back EMF Motor'?", "id": "Tegangan Balik Dari Putaran Motor." },
  { "en": "Apa Itu 'Encoder Optical'?", "id": "Sensor Putaran Pakai Sinar Cahaya." },
  { "en": "Apa Itu 'Encoder Magnetic'?", "id": "Sensor Putaran Pakai Medan Magnet." },
  { "en": "Apa Itu 'PID Tuning'?", "id": "Menyetel Nilai Kontrol Agar Stabil." },
  { "en": "Apa Itu 'Overshoot Control'?", "id": "Nilai Bablas Melebihi Target Awal." },
  { "en": "Apa Itu 'Steady State Error'?", "id": "Selisih Target Saat Kondisi Stabil." },
  { "en": "Apa Itu 'Settling Time'?", "id": "Waktu Sampai Nilai Menjadi Stabil." },
  { "en": "Apa Itu 'Solder Paste'?", "id": "Timah Kental Untuk Komponen Tempel." },
  { "en": "Apa Itu 'Reflow Profile'?", "id": "Grafik Suhu Pemanasan Oven Solder." },
  { "en": "Apa Itu 'Stencil PCB'?", "id": "Cetakan Logam Oles Timah Pasta." },
  { "en": "Apa Itu 'Pick and Place'?", "id": "Mesin Taruh Komponen Chip Otomatis." },
  { "en": "Apa Itu 'Fiducial Mark'?", "id": "Titik Acuan Kamera Robot PCB." },
  { "en": "Apa Itu 'Mouse Bites' (PCB)?", "id": "Lubang Kecil Garis Potong PCB." },
  { "en": "Apa Itu 'V-Score' (PCB)?", "id": "Garis Parit Untuk Mematahkan PCB." },
  { "en": "Apa Itu 'Gerber File'?", "id": "Data Gambar Cetak Pabrik PCB." },
  { "en": "Apa Itu 'Bill of Materials'?", "id": "Daftar Belanja Komponen Yang Lengkap." },
  { "en": "Apa Itu 'Desoldering Braid'?", "id": "Pita Tembaga Isap Timah Cair." },
  { "en": "Apa Itu 'Spectrum Analyzer'?", "id": "Alat Cek Kekuatan Frekuensi Radio." },
  { "en": "Apa Itu 'Network Analyzer'?", "id": "Alat Ukur Kualitas Jaringan Kabel." },
  { "en": "Apa Itu 'LCR Meter'?", "id": "Alat Ukur Komponen Pasif Akurat." },
  { "en": "Apa Itu 'ESR Meter'?", "id": "Alat Cek Kesehatan Kapasitor Elco." },
  { "en": "Apa Itu 'Function Generator'?", "id": "Pembuat Gelombang Sinyal Untuk Uji." },
  { "en": "Apa Itu 'Dummy Load RF'?", "id": "Beban Buatan Tes Pemancar Radio." },
  { "en": "Apa Itu 'Coaxial Connector'?", "id": "Colokan Kabel Antena Bulat Berulir." },
  { "en": "Apa Itu 'BNC Connector'?", "id": "Colokan Kabel CCTV Putar Kunci." },
  { "en": "Apa Itu 'RCA Connector'?", "id": "Colokan Kabel Audio Video Warna." },
  { "en": "Apa Itu 'XLR Connector'?", "id": "Colokan Mic Panggung Tiga Kaki." },
  { "en": "Apa Itu 'Jack Akai 6.5mm'?", "id": "Colokan Besar Kabel Gitar Listrik." },
  { "en": "Apa Itu 'Speakon Connector'?", "id": "Colokan Kabel Speaker Sound System." },
  { "en": "Apa Itu 'Terminal Lug'?", "id": "Sepatu Kabel Cincin Baut Aki." },
  { "en": "Apa Itu 'Ferrule Terminal'?", "id": "Selongsong Besi Ujung Kabel Serabut." },
  { "en": "Apa Itu 'Splice Connector'?", "id": "Klem Sambung Kabel Tanpa Kupas." },
  { "en": "Apa Itu 'Busbar Insulator'?", "id": "Dudukan Plastik Penahan Batang Tembaga." },
  { "en": "Apa Itu 'Cable Gland'?", "id": "Pengunci Kabel Masuk Box Panel." },
  { "en": "Apa Itu 'Spiral Wrap'?", "id": "Plastik Spiral Pelindung Bundel Kabel." },
  { "en": "Apa Itu 'Cable Marker'?", "id": "Angka Penanda Kode Ujung Kabel." },
  { "en": "Apa Itu 'MCB 1 Phase'?", "id": "Sekring Rumah Tangga Satu Tuas." },
  { "en": "Apa Itu 'MCB 3 Phase'?", "id": "Sekring Listrik Pabrik Tiga Tuas." },
  { "en": "Apa Itu 'MCCB' (Molded Case)?", "id": "Sekring Kotak Besar Daya Tinggi." },
  { "en": "Apa Itu 'ACB' (Air Circuit Breaker)?", "id": "Pemutus Arus Udara Gardu Induk." },
  { "en": "Apa Itu 'VCB' (Vacuum Circuit Breaker)?", "id": "Pemutus Arus Ruang Hampa Udara." },
  { "en": "Apa Itu 'SF6 Circuit Breaker'?", "id": "Pemutus Arus Pakai Gas SF6." },
  { "en": "Apa Itu 'Isolator Switch'?", "id": "Sakelar Pemisah Tanpa Beban Listrik." },
  { "en": "Apa Itu 'Changeover Switch' (COS)?", "id": "Sakelar Pindah Sumber PLN Genset." },
  { "en": "Apa Itu 'Cam Switch'?", "id": "Sakelar Putar Pengatur Mode Panel." },
  { "en": "Apa Itu 'Pilot Lamp'?", "id": "Lampu Indikator Panel Warna Warni." },
  { "en": "Apa Itu 'Annunciator Panel'?", "id": "Papan Lampu Peringatan Alarm Banyak." },
  { "en": "Apa Itu 'Horn / Siren'?", "id": "Toa Bunyi Alarm Peringatan Bahaya." },
  { "en": "Apa Itu 'Limit Switch Roller'?", "id": "Sakelar Batas Gerak Roda Putar." },
  { "en": "Apa Itu 'Float Switch'?", "id": "Sakelar Pelampung Otomatis Toren Air." },
  { "en": "Apa Itu 'Pressure Switch'?", "id": "Sakelar Aktif Karena Tekanan Angin." },
  { "en": "Apa Itu 'Flow Switch'?", "id": "Sakelar Aktif Karena Aliran Air." },
  { "en": "Apa Itu 'Temperature Switch'?", "id": "Sakelar Putus Jika Suhu Panas." },
  { "en": "Apa Itu 'Vibration Switch'?", "id": "Sakelar Putus Jika Mesin Bergetar." },
  { "en": "Apa Itu 'Tilt Switch'?", "id": "Sakelar Bola Logam Deteksi Miring." },
  { "en": "Apa Itu 'Magnetic Reed Switch'?", "id": "Sakelar Kaca Aktif Dekat Magnet." },
  { "en": "Apa Itu 'Proximity Inductive'?", "id": "Sensor Deteksi Logam Jarak Dekat." },
  { "en": "Apa Itu 'Proximity Capacitive'?", "id": "Sensor Deteksi Benda Non Logam." },
  { "en": "Apa Itu 'Photoelectric Sensor'?", "id": "Sensor Deteksi Benda Potong Cahaya." },
  { "en": "Apa Itu 'Fiber Optic Sensor'?", "id": "Sensor Cahaya Lewat Kabel Serat." },
  { "en": "Apa Itu 'Encoder Absolute'?", "id": "Sensor Posisi Sudut Ingat Lokasi." },
  { "en": "Apa Itu 'Encoder Incremental'?", "id": "Sensor Posisi Sudut Hitung Pulsa." },
  { "en": "Apa Itu 'Load Cell Beam'?", "id": "Batang Besi Sensor Timbangan Barang." },
  { "en": "Apa Itu 'Strain Gauge Rosette'?", "id": "Sensor Regangan Tiga Arah Sekaligus." },
  { "en": "Apa Itu 'Thermocouple Type J'?", "id": "Sensor Suhu Besi Tahan Panas." },
  { "en": "Apa Itu 'Thermocouple Type K'?", "id": "Sensor Suhu Paling Umum Industri." },
  { "en": "Apa Itu 'RTD PT100'?", "id": "Sensor Suhu Platina Sangat Akurat." },
  { "en": "Apa Itu 'Thermistor NTC'?", "id": "Sensor Suhu Murah Alat Elektronik." },
  { "en": "Apa Itu 'Bimetal Strip'?", "id": "Dua Logam Lengkung Saat Panas." },
  { "en": "Apa Itu 'Fuse Glass'?", "id": "Sekring Tabung Kaca Peralatan Kecil." },
  { "en": "Apa Itu 'Fuse Ceramic'?", "id": "Sekring Tabung Keramik Tahan Ledak." },
  { "en": "Apa Itu 'Fuse Blade' (Sekring Tancap)?", "id": "Sekring Plastik Warna Warni Mobil." },
  { "en": "Apa Itu 'Fuse Link'?", "id": "Kawat Sekring Tegangan Menengah Tiang." },
  { "en": "Apa Itu 'Thermal Fuse'?", "id": "Sekring Putus Karena Panas Setrika." },
  { "en": "Apa Itu 'Resettable Fuse' (Polyfuse)?", "id": "Sekring Sembuh Sendiri Setelah Dingin." },
  { "en": "Apa Itu 'Varistor' (MOV)?", "id": "Komponen Pemakan Lonjakan Tegangan Petir." },
  { "en": "Apa Itu 'Gas Discharge Tube'?", "id": "Tabung Gas Pelindung Petir Telekomunikasi." },
  { "en": "Apa Itu 'TVS Diode'?", "id": "Dioda Cepat Tahan Lonjakan Listrik." },
  { "en": "Apa Itu 'Spark Gap'?", "id": "Celah Udara Loncat Bunga Api." },
  { "en": "Apa Itu 'Ground Rod'?", "id": "Batang Tembaga Tanam Ke Tanah." },
  { "en": "Apa Itu 'Ground Clamp'?", "id": "Klem Pengikat Kabel Ke Batang." },
  { "en": "Apa Itu 'Busbar Grounding'?", "id": "Plat Tembaga Kumpul Kabel Arde." },
  { "en": "Apa Itu 'Lightning Rod'?", "id": "Tombak Penangkal Petir Di Atap." },
  { "en": "Apa Itu 'Antenna Yagi'?", "id": "Antena Tulang Ikan TV Analog." },
  { "en": "Apa Itu 'Antenna Parabola'?", "id": "Piringan Cekung Tangkap Sinyal Satelit." },
  { "en": "Apa Itu 'Antenna Grid'?", "id": "Antena Jaring Tangkap Wifi Jauh." },
  { "en": "Apa Itu 'Antenna Omni'?", "id": "Antena Tongkat Sinyal Segala Arah." },
  { "en": "Apa Itu 'Antenna Panel'?", "id": "Antena Kotak Sinyal Satu Arah." },
  { "en": "Apa Itu 'Antenna Rubber Duck'?", "id": "Antena Karet Pendek Radio HT." },
  { "en": "Apa Itu 'Antenna Telescopic'?", "id": "Antena Radio Bisa Dipanjang Pendekkan." },
  { "en": "Apa Itu 'Coaxial Splitter'?", "id": "Pembagi Sinyal Antena Ke TV." },
  { "en": "Apa Itu 'Signal Booster'?", "id": "Alat Penguat Sinyal Antena Lemah." },
  { "en": "Apa Itu 'Attenuator RF'?", "id": "Alat Pelema Sinyal Radio Kuat." },
  { "en": "Apa Itu 'SWR Meter'?", "id": "Alat Ukur Kualitas Pancaran Antena." },
  { "en": "Apa Itu 'Spectrum Analyzer'?", "id": "Layar Melihat Grafik Frekuensi Radio." },
  { "en": "Apa Itu 'Oscilloscope Digital'?", "id": "Layar Gelombang Listrik Bisa Simpan." },
  { "en": "Apa Itu 'Logic Analyzer'?", "id": "Alat Baca Data Sinyal Digital." },
  { "en": "Apa Itu 'Function Generator'?", "id": "Pembuat Gelombang Sinus Kotak Segitiga." },
  { "en": "Apa Itu 'Frequency Counter'?", "id": "Alat Hitung Getaran Sinyal Cepat." },
  { "en": "Apa Itu 'LCR Meter'?", "id": "Alat Ukur Komponen Sangat Akurat." },
  { "en": "Apa Itu 'ESR Meter'?", "id": "Alat Cek Kualitas Elco Bekas." },
  { "en": "Apa Itu 'Transistor Tester'?", "id": "Alat Cek Kaki Transistor Otomatis." },
  { "en": "Apa Itu 'Cable Tester'?", "id": "Alat Cek Sambungan Kabel LAN." },
  { "en": "Apa Itu 'Tone Generator'?", "id": "Alat Pelacak Kabel Dalam Tembok." },
  { "en": "Apa Itu 'Multimeter True RMS'?", "id": "Tester Akurat Ukur Listrik Kotor." },
  { "en": "Apa Itu 'Clamp Meter DC'?", "id": "Tang Ampere Bisa Ukur Aki." },
  { "en": "Apa Itu 'Megohmmeter'?", "id": "Alat Ukur Tahanan Isolasi Kabel." },
  { "en": "Apa Itu 'Phase Rotation Meter'?", "id": "Alat Cek Putaran Fasa Listrik." },
  { "en": "Apa Itu 'Tachometer Laser'?", "id": "Ukur Putaran Mesin Pakai Sinar." },
  { "en": "Apa Itu 'Thermometer Infrared'?", "id": "Tembakan Ukur Suhu Tanpa Sentuh." },
  { "en": "Apa Itu 'Thermal Imaging Camera'?", "id": "Kamera Melihat Panas Kabel Konslet." },
  { "en": "Apa Itu 'Trimpot' (Trimmer Potentiometer)?", "id": "Potensiometer Kecil Setel Pakai Obeng." },
  { "en": "Apa Itu 'Rheostat'?", "id": "Resistor Geser Pengatur Arus Besar." },
  { "en": "Apa Itu 'Varicap Diode'?", "id": "Kapasitas Berubah Sesuai Tegangan Masuk." },
  { "en": "Apa Itu 'Tunnel Diode'?", "id": "Dioda Sakelar Cepat Efek Kuantum." },
  { "en": "Apa Itu 'Phototransistor'?", "id": "Transistor Yang Aktif Kena Cahaya." },
  { "en": "Apa Itu 'Photocell'?", "id": "Resistor Peka Cahaya Lampu Jalan." },
  { "en": "Apa Itu 'Thermopile'?", "id": "Gabungan Banyak Thermocouple Hasilkan Listrik." },
  { "en": "Apa Itu 'Peltier Module'?", "id": "Keramik Pendingin Sisi Satu Panas." },
  { "en": "Apa Itu 'Piezo Element'?", "id": "Penghasil Getaran Suara Atau Listrik." },
  { "en": "Apa Itu 'Crystal 32kHz'?", "id": "Detak Waktu Jam Tangan Akurat." },
  { "en": "Apa Itu 'Ferrite Core'?", "id": "Inti Magnet Hitam Trafo Frekuensi." },
  { "en": "Apa Itu 'Iron Core'?", "id": "Inti Besi Lembaran Trafo Biasa." },
  { "en": "Apa Itu 'Air Core'?", "id": "Gulungan Kosong Tanpa Inti Besi." },
  { "en": "Apa Itu 'Laminated Core'?", "id": "Inti Besi Berlapis Kurangi Panas." },
  { "en": "Apa Itu 'Bobbin'?", "id": "Rumah Plastik Tempat Gulung Kawat." },
  { "en": "Apa Itu 'Enamel Copper Wire'?", "id": "Kawat Tembaga Lapis Isolasi Tipis." },
  { "en": "Apa Itu 'Busbar Copper'?", "id": "Batang Tembaga Penyalur Arus Panel." },
  { "en": "Apa Itu 'Heat Sink Compound'?", "id": "Pasta Putih Penghantar Panas Chip." },
  { "en": "Apa Itu 'Thermal Pad'?", "id": "Karet Penghantar Panas Pengganti Pasta." },
  { "en": "Apa Itu 'Insulating Washer'?", "id": "Cincin Plastik Baut Anti Korslet." },
  { "en": "Apa Itu 'Nylon Spacer'?", "id": "Kaki Penyangga PCB Bahan Plastik." },
  { "en": "Apa Itu 'Brass Standoff'?", "id": "Kaki Penyangga PCB Bahan Kuningan." },
  { "en": "Apa Itu 'Grommet'?", "id": "Karet Pelindung Lubang Kabel Box." },
  { "en": "Apa Itu 'Cable Gland'?", "id": "Pengunci Kabel Anti Air Debu." },
  { "en": "Apa Itu 'Strain Relief'?", "id": "Penahan Tarikan Kabel Agar Awet." },
  { "en": "Apa Itu 'Buck Converter'?", "id": "Modul Penurun Tegangan DC Efisien." },
  { "en": "Apa Itu 'Boost Converter'?", "id": "Modul Penaik Tegangan DC Efisien." },
  { "en": "Apa Itu 'Buck-Boost Converter'?", "id": "Modul Stabilizer Tegangan Naik Turun." },
  { "en": "Apa Itu 'Inverter DC-AC'?", "id": "Pengubah Aki Jadi Listrik PLN." },
  { "en": "Apa Itu 'Rectifier AC-DC'?", "id": "Pengubah Listrik PLN Jadi Aki." },
  { "en": "Apa Itu 'Cycloconverter'?", "id": "Pengubah Frekuensi Listrik AC Langsung." },
  { "en": "Apa Itu 'Chopper DC'?", "id": "Pemotong Arus DC Jadi Pulsa." },
  { "en": "Apa Itu 'Snubber Network'?", "id": "Rangkaian Peredam Kejut Sakelar Listrik." },
  { "en": "Apa Itu 'Crowbar Protection'?", "id": "Pengaman Korslet Paksa Saat Overvoltage." },
  { "en": "Apa Itu 'Soft Start Circuit'?", "id": "Penahan Lonjakan Arus Saat Nyala." },
  { "en": "Apa Itu 'Active Power Filter'?", "id": "Penyaring Harmonisa Listrik Secara Elektronik." },
  { "en": "Apa Itu 'Passive Power Filter'?", "id": "Penyaring Harmonisa Pakai Kapasitor Induktor." },
  { "en": "Apa Itu 'Harmonic Distortion'?", "id": "Cacat Gelombang Listrik Bikin Panas." },
  { "en": "Apa Itu 'Total Harmonic Distortion' (THD)?", "id": "Persentase Total Cacat Gelombang Listrik." },
  { "en": "Apa Itu 'Power Factor Correction' (PFC)?", "id": "Teknik Memperbaiki Efisiensi Daya Listrik." },
  { "en": "Apa Itu 'Wheatstone Bridge'?", "id": "Rangkaian Ukur Hambatan Sangat Teliti." },
  { "en": "Apa Itu 'Kelvin Bridge'?", "id": "Rangkaian Ukur Hambatan Sangat Rendah." },
  { "en": "Apa Itu 'Maxwell Bridge'?", "id": "Rangkaian Ukur Induktansi Kumparan Kawat." },
  { "en": "Apa Itu 'Schering Bridge'?", "id": "Rangkaian Ukur Kapasitansi Dan Isolasi." },
  { "en": "Apa Itu 'Wien Bridge'?", "id": "Rangkaian Ukur Frekuensi Gelombang Audio." },
  { "en": "Apa Itu 'Hay Bridge'?", "id": "Rangkaian Ukur Induktor Kualitas Tinggi." },
  { "en": "Apa Itu 'Anderson Bridge'?", "id": "Modifikasi Maxwell Bridge Lebih Akurat." },
  { "en": "Apa Itu 'De Sauty Bridge'?", "id": "Rangkaian Ukur Kapasitor Sempurna Murni." },
  { "en": "Apa Itu 'Instrumentation Amplifier'?", "id": "Penguat Sinyal Sensor Tahan Gangguan." },
  { "en": "Apa Itu 'Isolation Amplifier'?", "id": "Penguat Sinyal Terpisah Secara Listrik." },
  { "en": "Apa Itu 'Operational Amplifier' (Op-Amp)?", "id": "Chip Penguat Matematika Sinyal Analog." },
  { "en": "Apa Itu 'Voltage Follower'?", "id": "Penyangga Tegangan Agar Tidak Drop." },
  { "en": "Apa Itu 'Integrator'?", "id": "Rangkaian Pengubah Kotak Jadi Segitiga." },
  { "en": "Apa Itu 'Differentiator'?", "id": "Rangkaian Pendeteksi Perubahan Sinyal Cepat." },
  { "en": "Apa Itu 'Comparator'?", "id": "Pembanding Mana Tegangan Lebih Tinggi." },
  { "en": "Apa Itu 'Schmitt Trigger'?", "id": "Pembersih Sinyal Rusak Jadi Kotak." },
  { "en": "Apa Itu 'Multivibrator Astable'?", "id": "Rangkaian Kedip Lampu Terus Menerus." },
  { "en": "Apa Itu 'Multivibrator Monostable'?", "id": "Rangkaian Timer Satu Kali Jalan." },
  { "en": "Apa Itu 'Multivibrator Bistable'?", "id": "Rangkaian Sakelar Sentuh Dua Kondisi." },
  { "en": "Apa Itu 'Oscillator Crystal'?", "id": "Pembangkit Frekuensi Stabil Dari Kuarsa." },
  { "en": "Apa Itu 'Oscillator RC'?", "id": "Pembangkit Frekuensi Murah Resistor Kapasitor." },
  { "en": "Apa Itu 'Oscillator LC'?", "id": "Pembangkit Frekuensi Radio Induktor Kapasitor." },
  { "en": "Apa Itu 'VCO' (Voltage Controlled Oscillator)?", "id": "Frekuensi Berubah Sesuai Tegangan Masuk." },
  { "en": "Apa Itu 'PLL' (Phase Locked Loop)?", "id": "Pengunci Frekuensi Agar Sangat Stabil." },
  { "en": "Apa Itu 'Mixer RF'?", "id": "Pencampur Dua Frekuensi Sinyal Radio." },
  { "en": "Apa Itu 'Filter Low Pass'?", "id": "Penyaring Loloskan Suara Bass Rendah." },
  { "en": "Apa Itu 'Filter High Pass'?", "id": "Penyaring Loloskan Suara Treble Tinggi." },
  { "en": "Apa Itu 'Filter Band Pass'?", "id": "Penyaring Loloskan Suara Tengah Saja." },
  { "en": "Apa Itu 'Filter Band Stop'?", "id": "Penyaring Buang Suara Tengah Saja." },
  { "en": "Apa Itu 'Notch Filter'?", "id": "Penyaring Buang Satu Frekuensi Gangguan." },
  { "en": "Apa Itu 'Crossover Passive'?", "id": "Pembagi Suara Speaker Tanpa Listrik." },
  { "en": "Apa Itu 'Crossover Active'?", "id": "Pembagi Suara Speaker Pakai Listrik." },
  { "en": "Apa Itu 'Impedance Matching'?", "id": "Penyamaan Hambatan Agar Suara Maksimal." },
  { "en": "Apa Itu 'Ground Loop Isolator'?", "id": "Penghilang Suara Dengung Audio Mobil." },
  { "en": "Apa Itu 'Pre-Amplifier'?", "id": "Penguat Awal Sinyal Mic Lemah." },
  { "en": "Apa Itu 'Power Amplifier'?", "id": "Penguat Akhir Penggerak Daun Speaker." },
  { "en": "Apa Itu 'Class A Amplifier'?", "id": "Penguat Suara Paling Jernih Boros." },
  { "en": "Apa Itu 'Class B Amplifier'?", "id": "Penguat Suara Cacat Tapi Dingin." },
  { "en": "Apa Itu 'Class AB Amplifier'?", "id": "Gabungan Suara Jernih Dan Efisien." },
  { "en": "Apa Itu 'Class D Amplifier'?", "id": "Penguat Digital Kecil Tenaga Badak." },
  { "en": "Apa Itu 'Gain Control'?", "id": "Pengatur Kekuatan Penguatan Sinyal Masuk." },
  { "en": "Apa Itu 'Volume Control'?", "id": "Pengatur Besar Kecil Suara Keluar." },
  { "en": "Apa Itu 'Tone Control'?", "id": "Pengatur Nada Bass Treble Audio." },
  { "en": "Apa Itu 'Equalizer'?", "id": "Pengatur Detail Banyak Pita Frekuensi." },
  { "en": "Apa Itu 'Feedback Loop'?", "id": "Sinyal Keluar Masuk Lagi Kedalam." },
  { "en": "Apa Itu 'Negative Feedback'?", "id": "Umpan Balik Penstabil Kualitas Suara." },
  { "en": "Apa Itu 'Positive Feedback'?", "id": "Umpan Balik Pembuat Suara Melengking." },
  { "en": "Apa Itu 'Solder Station'?", "id": "Alat Solder Canggih Atur Suhu." },
  { "en": "Apa Itu 'Desoldering Gun'?", "id": "Pistol Penyedot Timah Otomatis Mahal." },
  { "en": "Apa Itu 'Hot Tweezers'?", "id": "Pinset Panas Pencabut Komponen Chip." },
  { "en": "Apa Itu 'Reflow Oven'?", "id": "Oven Pemanas Papan PCB Otomatis." },
  { "en": "Apa Itu 'Ultrasonic Cleaner'?", "id": "Mesin Cuci PCB Pakai Getaran." },
  { "en": "Apa Itu 'Microscope Digital'?", "id": "Kamera Pembesar Lihat Jalur PCB." },
  { "en": "Apa Itu 'Fume Extractor'?", "id": "Kipas Penyaring Asap Timah Solder." },
  { "en": "Apa Itu 'ESD Mat'?", "id": "Karpet Meja Anti Listrik Statis." },
  { "en": "Apa Itu 'Wrist Strap'?", "id": "Gelang Kabel Grounding Tangan Teknisi." },
  { "en": "Apa Itu 'Safety Glasses'?", "id": "Kacamata Pelindung Mata Dari Timah." }



        ];

        let questions = [];

        rawVocabularyList.sort((a, b) => {
            const enA = a.en.toLowerCase();
            const enB = b.en.toLowerCase();
            if (enA < enB) return -1;
            if (enA > enB) return 1;
            return 0;
        });

        function generateQuestions() {
            const allIndonesianTranslations = rawVocabularyList.map(item => item.id);
            questions = [];
            rawVocabularyList.forEach(vocabItem => {
                const correctAnswer = vocabItem.id;
                const distractors = [];
                let attempts = 0;
                while (distractors.length < 3 && attempts < allIndonesianTranslations.length * 2) {
                    const randomIndex = Math.floor(Math.random() * allIndonesianTranslations.length);
                    const potentialDistractor = allIndonesianTranslations[randomIndex];
                    if (potentialDistractor !== correctAnswer && !distractors.includes(potentialDistractor)) {
                        distractors.push(potentialDistractor);
                    }
                    attempts++;
                }
                while (distractors.length < 3) {
                    const fallbackOptions = ["opsi lain A", "opsi lain B", "opsi lain C", "opsi lain D", "opsi lain E", "opsi lain F"];
                    let fallbackIndex = 0;
                    let safetyNet = 0;
                    while(distractors.length < 3 && safetyNet < fallbackOptions.length * 3) {
                        const fbOption = fallbackOptions[fallbackIndex % fallbackOptions.length] + `_${distractors.length}${Math.floor(Math.random()*100)}`;
                        if (fbOption !== correctAnswer && !distractors.includes(fbOption)) {
                             distractors.push(fbOption);
                        }
                        fallbackIndex++;
                        safetyNet++;
                    }
                     if(distractors.length < 3) {
                        for(let i=0; i < (3-distractors.length); i++){
                            distractors.push("pilihan default " + (i+1+distractors.length) + Math.random().toString(36).substring(7));
                        }
                     }
                }
                const answerOptions = [
                    { text: correctAnswer, correct: true },
                    { text: distractors[0], correct: false },
                    { text: distractors[1], correct: false },
                    { text: distractors[2], correct: false }
                ];
                questions.push({
                    question: vocabItem.en,
                    answers: answerOptions
                });
            });
        }

        generateQuestions();

        function saveProgress() {
            if (!questionContainerElement.classList.contains('hide') && orderedQuestions && currentQuestionIndex < orderedQuestions.length) {
                 const progress = {
                    currentQuestionIndex: currentQuestionIndex,
                    score: score,
                    orderedQuestions: orderedQuestions
                };
                localStorage.setItem('quizProgress', JSON.stringify(progress));
            }
        }

        function loadProgress() {
            const savedProgress = localStorage.getItem('quizProgress');
            if (savedProgress) {
                try {
                    const progressData = JSON.parse(savedProgress);
                    if (progressData && typeof progressData.currentQuestionIndex === 'number' &&
                        typeof progressData.score === 'number' && Array.isArray(progressData.orderedQuestions) &&
                        progressData.orderedQuestions.length > 0 &&
                        progressData.currentQuestionIndex < progressData.orderedQuestions.length &&
                        progressData.orderedQuestions.length === questions.length) { // Validasi tambahan: jumlah soal harus sama
                        return progressData;
                    } else {
                        clearProgress();
                        return null;
                    }
                } catch (e) {
                    console.error("Error parsing saved progress:", e);
                    clearProgress();
                    return null;
                }
            }
            return null;
        }

        function clearProgress() {
            localStorage.removeItem('quizProgress');
        }

        prev50Button.addEventListener('click', () => navigateQuestions(-JUMP_AMOUNT));
        prevQuestionButton.addEventListener('click', () => navigateQuestions(-1)); // Event listener untuk tombol baru
        next50Button.addEventListener('click', () => navigateQuestions(JUMP_AMOUNT));

        function navigateQuestions(amount) {
            clearTimeout(questionTimeout);
            if (!orderedQuestions || orderedQuestions.length === 0) return;

            let newIndex = currentQuestionIndex + amount;
            if (newIndex < 0) newIndex = 0;
            else if (newIndex >= orderedQuestions.length) newIndex = orderedQuestions.length - 1;

            if (newIndex !== currentQuestionIndex) {
                currentQuestionIndex = newIndex;
                setNextQuestion();
            } else {
                updateSkipButtonStates();
            }
        }

        function updateSkipButtonStates() {
            if (!orderedQuestions || orderedQuestions.length === 0 || questionContainerElement.classList.contains('hide')) {
                skipNavigationControls.classList.add('hide');
                if(prev50Button) prev50Button.disabled = true;
                if(prevQuestionButton) prevQuestionButton.disabled = true; // Nonaktifkan tombol baru
                if(next50Button) next50Button.disabled = true;
                return;
            }
            skipNavigationControls.classList.remove('hide');
            const isFirstQuestion = currentQuestionIndex === 0;
            const isLastQuestion = currentQuestionIndex === (orderedQuestions.length - 1);

            if(prev50Button) prev50Button.disabled = isFirstQuestion;
            if(prevQuestionButton) prevQuestionButton.disabled = isFirstQuestion; // Atur status disabled tombol baru
            if(next50Button) next50Button.disabled = isLastQuestion;

            if (orderedQuestions.length <= 1) {
                if(prev50Button) prev50Button.disabled = true;
                if(prevQuestionButton) prevQuestionButton.disabled = true; // Atur status disabled tombol baru
                if(next50Button) next50Button.disabled = true;
            }
        }


        window.addEventListener('load', () => {
            const savedData = loadProgress();
            startButton.innerText = 'Mulai';
            completionMessageElement.classList.add('hide');
            if (savedData) {
                continueButton.classList.remove('hide');
            } else {
                continueButton.classList.add('hide');
            }
            if (questionContainerElement.classList.contains('hide')) {
                initialControls.classList.remove('hide');
                skipNavigationControls.classList.add('hide');
            } else {
                 initialControls.classList.add('hide');
                 // Mungkin juga perlu updateSkipButtonStates() di sini jika kuis dilanjutkan
                 // dan langsung menampilkan soal.
            }
        });

        startButton.addEventListener('click', () => startGame(false));
        continueButton.addEventListener('click', () => startGame(true));

        function startGame(isContinuing = false) {
            clearTimeout(questionTimeout);
            completionMessageElement.classList.add('hide');
            if (!isContinuing) {
                startButton.innerText = 'Mulai';
            }
            initialControls.classList.add('hide');
            questionContainerElement.classList.remove('hide');
            questionCounterElement.classList.remove('hide');

            const savedData = loadProgress();
            if (isContinuing && savedData && savedData.orderedQuestions && savedData.orderedQuestions.length === questions.length) {
                orderedQuestions = savedData.orderedQuestions;
                currentQuestionIndex = savedData.currentQuestionIndex;
                score = savedData.score;
            } else {
                clearProgress();
                orderedQuestions = [...questions];
                currentQuestionIndex = 0;
                score = 0;
            }

            if (!orderedQuestions || orderedQuestions.length === 0) {
                showResults();
                completionMessageElement.innerText = "Tidak ada soal untuk ditampilkan.";
                completionMessageElement.style.color = "#dc3545";
                completionMessageElement.classList.remove('hide');
                startButton.innerText = 'Mulai';
                return;
            }
            setNextQuestion();
        }

        function setNextQuestion() {
            resetState();
            if (orderedQuestions && currentQuestionIndex < orderedQuestions.length) {
                questionCounterElement.innerText = `${currentQuestionIndex + 1} / ${orderedQuestions.length}`;
                showQuestion(orderedQuestions[currentQuestionIndex]);
                saveProgress();
                if (document.activeElement && typeof document.activeElement.blur === 'function') {
                    document.activeElement.blur();
                }
            } else {
                showResults();
            }
            updateSkipButtonStates(); // Panggil di sini untuk memastikan state tombol selalu update
        }

        function showQuestion(questionData) {
            questionElement.innerText = questionData.question;
            answerButtonsElement.innerHTML = '';
            const shuffledAnswers = [...questionData.answers].sort(() => Math.random() - 0.5);
            shuffledAnswers.forEach(answer => {
                const button = document.createElement('button');
                button.innerText = answer.text;
                button.classList.add('btn');
                if (answer.correct) {
                    button.dataset.correct = answer.correct;
                }
                button.addEventListener('click', selectAnswer);
                answerButtonsElement.appendChild(button);
            });
        }

        function resetState() {
            clearTimeout(questionTimeout);
            while (answerButtonsElement.firstChild) {
                answerButtonsElement.removeChild(answerButtonsElement.firstChild);
            }
        }

        function selectAnswer(e) {
            const selectedButton = e.target;
            const correct = selectedButton.dataset.correct === 'true';
            if (correct) { score++; }
            Array.from(answerButtonsElement.children).forEach(button => {
                setStatusClass(button, button.dataset.correct === 'true');
                button.disabled = true;
            });
            saveProgress();
            questionTimeout = setTimeout(() => {
                if (orderedQuestions && currentQuestionIndex < orderedQuestions.length -1) {
                    currentQuestionIndex++;
                    setNextQuestion();
                } else if (orderedQuestions && currentQuestionIndex === orderedQuestions.length -1) {
                    showResults();
                }
            }, 7000);
        }

        function setStatusClass(element, correct) {
            clearStatusClass(element);
            if (correct) { element.classList.add('correct'); }
            else { element.classList.add('wrong'); }
        }

        function clearStatusClass(element) {
            element.classList.remove('correct');
            element.classList.remove('wrong');
        }

        function showResults() {
            clearTimeout(questionTimeout);
            questionContainerElement.classList.add('hide');
            questionCounterElement.classList.add('hide');
            skipNavigationControls.classList.add('hide');
            clearProgress();
            completionMessageElement.innerText = "Selamat Kuis Sudah Selesai 🎉";
            completionMessageElement.style.color = "#28a745";
            completionMessageElement.classList.remove('hide');
            startButton.innerText = 'Ulangi Kuis';
            initialControls.classList.remove('hide');
            continueButton.classList.add('hide');
        }
    </script>
</body>
</html>
