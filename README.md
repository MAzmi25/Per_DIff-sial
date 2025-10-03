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


  { "en": "Apa Definisi Dari Persamaan Diferensial?", "id": "Persamaan Yang Mengandung Turunan Suatu Fungsi." },
  { "en": "Apa Yang Dimaksud Dengan Orde Persamaan Diferensial?", "id": "Turunan Tertinggi Dalam Suatu Persamaan Diferensial." },
  { "en": "Apa Yang Dimaksud Derajat Persamaan Diferensial?", "id": "Pangkat Turunan Tertinggi Dalam Suatu Persamaan." },
  { "en": "Kapan Persamaan Diferensial Disebut Linear?", "id": "Jika Variabel Dependen Berpangkat Satu." },
  { "en": "Kapan Persamaan Diferensial Disebut Non-Linear?", "id": "Jika Variabel Dependen Tidak Berpangkat Satu." },
  { "en": "Apa Itu Solusi Persamaan Diferensial?", "id": "Fungsi Yang Memenuhi Persamaan Diferensial Tersebut." },
  { "en": "Apa Nama Lain Untuk Variabel Bebas?", "id": "Variabel Independen Pada Suatu Persamaan." },
  { "en": "Apa Nama Lain Untuk Variabel Terikat?", "id": "Variabel Dependen Pada Suatu Persamaan." },
  { "en": "Apa Itu Ordinary Differential Equation (ODE)?", "id": "Persamaan Dengan Satu Variabel Independen Saja." },
  { "en": "Apa Itu Partial Differential Equation (PDE)?", "id": "Persamaan Dengan Beberapa Variabel Independen." },
  { "en": "Apa Persamaan Diferensial Untuk Rangkaian Resistor-Kapasitor (RC)?", "id": "Persamaan Diferensial Linear Orde Pertama." },
  { "en": "Apa Persamaan Diferensial Untuk Rangkaian Resistor-Induktor (RL)?", "id": "Persamaan Diferensial Linear Orde Pertama." },
  { "en": "Apa Persamaan Diferensial Rangkaian Resistor-Induktor-Kapasitor (RLC)?", "id": "Persamaan Diferensial Linear Orde Kedua." },
  { "en": "Apa Itu Solusi Umum Persamaan Diferensial?", "id": "Solusi Yang Masih Mengandung Konstanta Sembarang." },
  { "en": "Apa Itu Solusi Khusus Persamaan Diferensial?", "id": "Solusi Yang Tidak Mengandung Konstanta Sembarang." },
  { "en": "Apa Yang Dibutuhkan Untuk Mencari Solusi Khusus?", "id": "Kondisi Awal Atau Kondisi Batas." },
  { "en": "Apa Itu Initial Value Problem (IVP)?", "id": "Persamaan Diferensial Dengan Kondisi Awal." },
  { "en": "Bagaimana Hukum Kirchhoff Tegangan Membentuk Persamaan Diferensial?", "id": "Dengan Menjumlahkan Tegangan Dalam Loop Tertutup." },
  { "en": "Bagaimana Hukum Kirchhoff Arus Membentuk Persamaan Diferensial?", "id": "Dengan Menjumlahkan Arus Pada Simpul Tertentu." },
  { "en": "Apa Bentuk Umum Persamaan Diferensial Orde Satu?", "id": "dy/dx + P(x)y = Q(x)." },
  { "en": "Apa Itu Persamaan Diferensial Homogen?", "id": "Persamaan Yang Semua Sukunya Mengandung Variabel Dependen." },
  { "en": "Apa Itu Persamaan Diferensial Non-Homogen?", "id": "Memiliki Suku Yang Tidak Mengandung Variabel Dependen." },
  { "en": "Suku Non-Homogen Sering Disebut Apa?", "id": "Fungsi Pemaksa Atau Fungsi Input Sistem." },
  { "en": "Apa Itu Konstanta Waktu Pada Rangkaian RC?", "id": "Tau Sama Dengan Perkalian Resistor Kapasitor." },
  { "en": "Apa Itu Konstanta Waktu Pada Rangkaian RL?", "id": "Tau Sama Dengan Induktor Dibagi Resistor." },
  { "en": "Apa Nama Respon Rangkaian Saat Awal?", "id": "Respon Transien Atau Respon Peralihan Sistem." },
  { "en": "Apa Nama Respon Rangkaian Setelah Lama?", "id": "Respon Steady-State Atau Keadaan Tunak." },
  { "en": "Solusi Total Rangkaian Terdiri Dari Apa?", "id": "Jumlah Dari Respon Transien Dan Steady-State." },
  { "en": "Respon Transien Akan Menuju Angka Berapa?", "id": "Respon Transien Akan Mereda Menuju Nol." },
  { "en": "Apa Yang Terjadi Pada Kapasitor Saat Steady-State DC?", "id": "Kapasitor Berperilaku Seperti Rangkaian Terbuka." },
  { "en": "Apa Yang Terjadi Pada Induktor Saat Steady-State DC?", "id": "Induktor Berperilaku Seperti Rangkaian Terhubung Singkat." },
  { "en": "Apa Itu Persamaan Karakteristik Persamaan Diferensial Orde Dua?", "id": "Persamaan Kuadratik Untuk Mencari Akar-Akar." },
  { "en": "Akar-Akar Persamaan Karakteristik Menentukan Apa?", "id": "Bentuk Dari Respon Alami Suatu Sistem." },
  { "en": "Sebutkan Tiga Jenis Respon Alami RLC?", "id": "Overdamped, Critically Damped, Dan Underdamped." },
  { "en": "Kapan Respon Rangkaian RLC Disebut Overdamped?", "id": "Ketika Akar-Akar Persamaan Adalah Riil Berbeda." },
  { "en": "Kapan Respon Rangkaian RLC Disebut Critically Damped?", "id": "Ketika Akar-Akar Persamaan Adalah Riil Kembar." },
  { "en": "Kapan Respon Rangkaian RLC Disebut Underdamped?", "id": "Ketika Akar-Akar Persamaan Adalah Kompleks Konjugat." },
  { "en": "Respon Manakah Yang Paling Cepat Mencapai Kestabilan?", "id": "Respon Critically Damped Tanpa Osilasi." },
  { "en": "Respon Manakah Yang Mengalami Osilasi Mereda?", "id": "Respon Underdamped Karena Adanya Komponen Imajiner." },
  { "en": "Apa Itu Faktor Redaman Atau Damping Ratio?", "id": "Parameter Yang Menentukan Jenis Respon Alami." },
  { "en": "Apa Itu Frekuensi Natural Tak Teredam?", "id": "Frekuensi Osilasi Sistem Tanpa Adanya Redaman." },
  { "en": "Apa Peran Metode Pemisahan Variabel?", "id": "Menyelesaikan Persamaan Diferensial Orde Satu Tertentu." },
  { "en": "Apa Itu Faktor Integrasi Dalam Persamaan Diferensial?", "id": "Fungsi Untuk Mengubah Persamaan Menjadi Eksak." },
  { "en": "Apa Kegunaan Transformasi Laplace Pada Persamaan Diferensial?", "id": "Mengubah Persamaan Diferensial Menjadi Persamaan Aljabar." },
  { "en": "Variabel Apa Yang Digunakan Dalam Domain Laplace?", "id": "Variabel Kompleks 's' Sebagai Pengganti Waktu." },
  { "en": "Apa Hasil Transformasi Laplace Dari Turunan Pertama?", "id": "sF(s) Dikurangi Dengan Kondisi Awal f(0)." },
  { "en": "Apa Hasil Transformasi Laplace Dari Turunan Kedua?", "id": "s²F(s) - sf(0) - f'(0)." },
  { "en": "Bagaimana Cara Kembali Dari Domain Laplace?", "id": "Menggunakan Metode Invers Transformasi Laplace." },
  { "en": "Apa Itu Fungsi Transfer Dalam Sistem Kontrol?", "id": "Rasio Output Terhadap Input Domain Laplace." },
  { "en": "Solusi Partikular Disebut Juga Respon Apa?", "id": "Respon Paksa Karena Adanya Input Sistem." },
  { "en": "Solusi Homogen Disebut Juga Respon Apa?", "id": "Respon Alami Karena Karakteristik Sistem Internal." },
  { "en": "Apa Persamaan Diferensial Tegangan Pada Kapasitor?", "id": "I(t) Sama Dengan C dv(t)/dt." },
  { "en": "Apa Persamaan Diferensial Tegangan Pada Induktor?", "id": "V(t) Sama Dengan L di(t)/dt." },
  { "en": "Apa Itu Persamaan Diferensial Eksak?", "id": "Persamaan Yang Dapat Langsung Diintegralkan Langsung." },
  { "en": "Apakah Superposisi Berlaku Untuk Persamaan Diferensial Linear?", "id": "Ya Prinsip Superposisi Selalu Berlaku." },
  { "en": "Apakah Superposisi Berlaku Untuk Persamaan Non-Linear?", "id": "Tidak Prinsip Superposisi Tidak Berlaku." },
  { "en": "Apa Itu Kondisi Batas Atau Boundary Condition?", "id": "Kondisi Yang Diberikan Pada Batas Domain." },
  { "en": "Apa Perbedaan Kondisi Awal Dan Kondisi Batas?", "id": "Kondisi Awal Diberikan Pada Satu Titik." },
  { "en": "Apa Yang Diwakili Oleh Suku e^-at?", "id": "Suku Yang Mengalami Peluruhan Secara Eksponensial." },
  { "en": "Apa Yang Diwakili Suku Sinusoidal?", "id": "Suku Yang Mengalami Osilasi Terus Menerus." },
  { "en": "Apa Bentuk Persamaan Diferensial Cauchy-Euler?", "id": "Persamaan Dengan Koefisien Variabel Berbentuk x^n." },
  { "en": "Bagaimana Orde Sistem Ditentukan Dalam Rangkaian?", "id": "Jumlah Elemen Penyimpan Energi Independen." },
  { "en": "Rangkaian RC Memiliki Berapa Elemen Penyimpan Energi?", "id": "Satu Elemen Penyimpan Energi Yaitu Kapasitor." },
  { "en": "Rangkaian RLC Memiliki Berapa Elemen Penyimpan Energi?", "id": "Dua Elemen Yaitu Induktor Dan Kapasitor." },
  { "en": "Apa Metode Untuk Solusi Partikular Non-Homogen?", "id": "Metode Koefisien Tak Tentu." },
  { "en": "Apa Metode Lain Solusi Partikular Non-Homogen?", "id": "Metode Variasi Parameter Untuk Kasus Umum." },
  { "en": "Apa Syarat Penggunaan Metode Koefisien Tak Tentu?", "id": "Fungsi Pemaksa Harus Berbentuk Polinomial Eksponensial." },
  { "en": "Apa Itu Wronskian Dalam Persamaan Diferensial?", "id": "Determinan Untuk Menguji Kebebasan Linear Solusi." },
  { "en": "Kapan Solusi Dikatakan Bebas Secara Linear?", "id": "Ketika Nilai Wronskian Tidak Sama Dengan Nol." },
  { "en": "Apa Frekuensi Osilasi Pada Respon Underdamped?", "id": "Frekuensi Teredam Yang Lebih Rendah." },
  { "en": "Apa Satuan Dari Konstanta Waktu Tau?", "id": "Satuan Konstanta Waktu Adalah Detik (Second)." },
  { "en": "Bagaimana Arus Kapasitor Saat Tegangan Konstan?", "id": "Arus Kapasitor Akan Bernilai Nol." },
  { "en": "Bagaimana Tegangan Induktor Saat Arus Konstan?", "id": "Tegangan Induktor Akan Bernilai Nol." },
  { "en": "Apa Sumber Error Numerik Metode Euler?", "id": "Error Pemotongan Karena Aproksimasi Linear." },
  { "en": "Apa Metode Numerik Yang Lebih Akurat?", "id": "Metode Runge-Kutta Orde Keempat." },
  { "en": "Apa Nama Persamaan Diferensial Bernoulli?", "id": "Persamaan Diferensial Non-Linear Orde Satu." },
  { "en": "Apa Yang Direpresentasikan oleh dy/dt?", "id": "Laju Perubahan y Terhadap Waktu t." },
  { "en": "Apa Itu Sistem Waktu Kontinu?", "id": "Sistem Yang Sinyalnya Terdefinisi Setiap Saat." },
  { "en": "Apa Sifat Energi Pada Kapasitor?", "id": "Energi Disimpan Dalam Bentuk Medan Listrik." },
  { "en": "Apa Sifat Energi Pada Induktor?", "id": "Energi Disimpan Dalam Bentuk Medan Magnet." },
  { "en": "Apa Itu Sistem Otonom?", "id": "Persamaan Diferensial Yang Tidak Bergantung Eksplisit." },
  { "en": "Apa Itu Ruang Fasa (Phase Space)?", "id": "Plot Antara Variabel Dan Turunannya." },
  { "en": "Persamaan Diferensial Orde Berapa Hukum Pendinginan Newton?", "id": "Persamaan Diferensial Biasa Orde Pertama." },
  { "en": "Apakah Solusi Persamaan Diferensial Selalu Unik?", "id": "Ya Jika Teorema Eksistensi Terpenuhi." },
  { "en": "Apa Nama Lain Persamaan Karakteristik?", "id": "Persamaan Tambahan Atau Auxiliary Equation." },
  { "en": "Apa Itu Titik Ekuilibrium Sistem Dinamis?", "id": "Titik Di Mana Turunannya Nol." },
  { "en": "Apa Yang Terjadi Saat Resonansi Rangkaian RLC?", "id": "Amplitudo Respon Mencapai Nilai Maksimumnya." },
  { "en": "Apa Hubungan Faktor Redaman dan Kualitas (Q)?", "id": "Faktor Kualitas Berbanding Terbalik Dengan Redaman." },
  { "en": "Apa Itu Persamaan Diferensial Legendre?", "id": "Persamaan Penting Dalam Masalah Medan Elektrostatik." },
  { "en": "Apa Itu Persamaan Diferensial Bessel?", "id": "Persamaan Penting Dalam Masalah Gelombang Silindris." },
  { "en": "Bagaimana Karakteristik Sistem Stabil?", "id": "Respon Transien Mereda Seiring Waktu." },
  { "en": "Bagaimana Karakteristik Sistem Tidak Stabil?", "id": "Respon Transien Tumbuh Tanpa Batas." },
  { "en": "Di Mana Letak Pole Sistem Stabil?", "id": "Di Sebelah Kiri Bidang Kompleks-s." },
  { "en": "Di Mana Letak Pole Sistem Tidak Stabil?", "id": "Di Sebelah Kanan Bidang Kompleks-s." },
  { "en": "Apa Fungsi Dirac Delta Dalam Persamaan Diferensial?", "id": "Mewakili Input Impuls Sesaat." },
  { "en": "Apa Respon Sistem Terhadap Input Impuls?", "id": "Respon Impuls Yang Mencirikan Sistem." },
  { "en": "Apa Sifat Tegangan Kapasitor Secara Waktu?", "id": "Tegangan Pada Kapasitor Tidak Berubah Sesaat." },
  { "en": "Apa Sifat Arus Induktor Secara Waktu?", "id": "Arus Pada Induktor Tidak Berubah Sesaat." },
  { "en": "Apa Definisi Respon Frekuensi Suatu Sistem?", "id": "Respon Steady-State Terhadap Input Sinusoidal." },
  { "en": "Apa Itu Fungsi Anak Tangga Satuan (Unit Step)?", "id": "Sinyal Yang Bernilai Satu Setelah t=0." },
  { "en": "Apa Itu Fungsi Impuls Satuan (Unit Impulse)?", "id": "Sinyal Dengan Luas Satu Pada t=0." },
  { "en": "Apa Itu Fungsi Ramp Satuan (Unit Ramp)?", "id": "Sinyal Yang Naik Linear Seiring Waktu." },
  { "en": "Bagaimana Respon Sistem Terhadap Fungsi Anak Tangga?", "id": "Disebut Sebagai Respon Anak Tangga (Step Response)." },
  { "en": "Apa Itu Variabel Keadaan (State Variables)?", "id": "Set Variabel Terkecil Mendeskripsikan Dinamika Sistem." },
  { "en": "Apa Contoh Variabel Keadaan Rangkaian RLC?", "id": "Tegangan Kapasitor Dan Arus Pada Induktor." },
  { "en": "Apa Bentuk Representasi Ruang Keadaan (State-Space)?", "id": "Sistem Persamaan Diferensial Orde Pertama." },
  { "en": "Apa Itu Matriks Transisi Keadaan?", "id": "Matriks Yang Menghubungkan Keadaan Awal Dan Akhir." },
  { "en": "Apa Kegunaan Teorema Nilai Awal (Initial Value)?", "id": "Mencari Nilai f(0+) Dari F(s)." },
  { "en": "Apa Kegunaan Teorema Nilai Akhir (Final Value)?", "id": "Mencari Nilai f(∞) Dari F(s)." },
  { "en": "Apa Syarat Penggunaan Teorema Nilai Akhir?", "id": "Semua Pole Harus Di Setengah Bidang Kiri." },
  { "en": "Apa Itu Konvolusi Dalam Domain Waktu?", "id": "Operasi Matematis Untuk Respon Sistem LTI." },
  { "en": "Apa Padanan Operasi Konvolusi Di Domain Laplace?", "id": "Perkalian Biasa Antara Dua Fungsi F(s)." },
  { "en": "Apa Itu Impedansi Dalam Domain-s?", "id": "Rasio Tegangan Terhadap Arus Domain Laplace." },
  { "en": "Berapa Impedansi Kapasitor Dalam Domain-s?", "id": "Nilainya Adalah 1 Dibagi sC (1/sC)." },
  { "en": "Berapa Impedansi Induktor Dalam Domain-s?", "id": "Nilainya Adalah s Dikali L (sL)." },
  { "en": "Apa Itu Admitansi Dalam Domain-s?", "id": "Kebalikan Dari Nilai Impedansi (1/Z(s))." },
  { "en": "Apa Itu Zero Dalam Fungsi Transfer?", "id": "Nilai 's' Yang Membuat Fungsi Transfer Nol." },
  { "en": "Apa Itu Pole Dalam Fungsi Transfer?", "id": "Nilai 's' Yang Membuat Fungsi Transfer Tak-Hingga." },
  { "en": "Pole Fungsi Transfer Menentukan Respon Apa?", "id": "Pole Menentukan Respon Alami Atau Transien." },
  { "en": "Zero Fungsi Transfer Mempengaruhi Respon Apa?", "id": "Zero Mempengaruhi Amplitudo Dari Setiap Respon." },
  { "en": "Apa Itu Sistem Linear Time-Invariant (LTI)?", "id": "Sistem Linear Yang Karakternya Tidak Berubah." },
  { "en": "Apa Syarat Stabilitas Sistem Linear Time-Invariant (LTI)?", "id": "Bagian Riil Semua Pole Harus Negatif." },
  { "en": "Apa Yang Dimaksud Dengan Frekuensi Resonansi?", "id": "Frekuensi Yang Menghasilkan Respon Amplitudo Maksimum." },
  { "en": "Apa Yang Terjadi Pada Impedansi RLC Seri Resonansi?", "id": "Impedansi Mencapai Nilai Minimum Sama Dengan R." },
  { "en": "Apa Itu Faktor Kualitas (Q) Rangkaian RLC?", "id": "Ukuran Ketajaman Puncak Kurva Resonansi." },
  { "en": "Apa Hubungan Faktor Q Dengan Energi?", "id": "Rasio Energi Tersimpan Terhadap Energi Terdisipasi." },
  { "en": "Apa Itu Lebar Pita Atau Bandwidth?", "id": "Rentang Frekuensi Di Mana Daya Setengah Maksimum." },
  { "en": "Bagaimana Hubungan Bandwidth Dengan Faktor Q?", "id": "Bandwidth Berbanding Terbalik Dengan Faktor Kualitas Q." },
  { "en": "Apa Itu Diagram Bode Dalam Analisis Sistem?", "id": "Plot Respon Frekuensi (Magnitudo Dan Fasa)." },
  { "en": "Sumbu Horizontal Diagram Bode Merepresentasikan Apa?", "id": "Sumbu Horizontal Adalah Frekuensi Skala Logaritmik." },
  { "en": "Sumbu Vertikal Diagram Bode Merepresentasikan Apa?", "id": "Magnitudo Dalam Desibel (dB) Dan Fasa." },
  { "en": "Berapa Kemiringan Plot Bode Untuk Integrator?", "id": "Kemiringan Minus Dua Puluh Desibel Per Dekade." },
  { "en": "Berapa Kemiringan Plot Bode Untuk Diferensiator?", "id": "Kemiringan Plus Dua Puluh Desibel Per Dekade." },
  { "en": "Apa Itu Dekade Dalam Diagram Bode?", "id": "Peningkatan Frekuensi Sepuluh Kali Lipat." },
  { "en": "Apa Itu Oktaf Dalam Diagram Bode?", "id": "Peningkatan Frekuensi Dua Kali Lipat." },
  { "en": "Apa Itu Kriteria Stabilitas Routh-Hurwitz?", "id": "Metode Menentukan Stabilitas Tanpa Mencari Pole." },
  { "en": "Apa Yang Diperiksa Oleh Kriteria Routh-Hurwitz?", "id": "Koefisien Polinomial Persamaan Karakteristik Sistem." },
  { "en": "Sistem Stabil Jika Semua Elemen Kolom Pertama?", "id": "Semua Elemen Harus Memiliki Tanda Yang Sama." },
  { "en": "Apa Itu Persamaan Diferensial Riccati?", "id": "Persamaan Diferensial Non-Linear Orde Satu." },
  { "en": "Apa Itu Metode Euler Untuk Solusi Numerik?", "id": "Metode Aproksimasi Solusi Dengan Garis Lurus." },
  { "en": "Bagaimana Metode Euler Bekerja?", "id": "Menggunakan Garis Singgung Untuk Mengekstrapolasi Nilai." },
  { "en": "Apa Kelemahan Utama Dari Metode Euler?", "id": "Akurasi Rendah Dan Bisa Menjadi Tidak Stabil." },
  { "en": "Apa Itu Persamaan Diferensial Laguerre?", "id": "Terkait Dengan Masalah Mekanika Kuantum Hidrogen." },
  { "en": "Apa Itu Persamaan Diferensial Hermite?", "id": "Terkait Dengan Osilator Harmonik Kuantum." },
  { "en": "Apa Peran Kondisi Awal Nol?", "id": "Menyederhanakan Analisis Respon Paksa Suatu Sistem." },
  { "en": "Apa Itu Ortogonalitas Fungsi?", "id": "Integral Perkalian Dua Fungsi Adalah Nol." },
  { "en": "Apa Sifat Sistem Kausal?", "id": "Output Sistem Tidak Mendahului Inputnya." },
  { "en": "Apa Arti Fisis Bagian Riil Pole?", "id": "Menentukan Laju Peluruhan Eksponensial Respon Transien." },
  { "en": "Apa Arti Fisis Bagian Imajiner Pole?", "id": "Menentukan Frekuensi Osilasi Respon Transien." },
  { "en": "Apa Itu Sistem Orde Minimum?", "id": "Sistem Dengan Jumlah Variabel Keadaan Minimum." },
  { "en": "Apa Itu Persamaan Lyapunov Dalam Teori Kontrol?", "id": "Digunakan Untuk Menganalisis Stabilitas Sistem Dinamis." },
  { "en": "Apa Itu Bidang Kompleks-s (s-Plane)?", "id": "Representasi Grafis Tempat Kedudukan Pole Zero." },
  { "en": "Sumbu Real Bidang-s Merepresentasikan Apa?", "id": "Komponen Peluruhan Atau Pertumbuhan Eksponensial." },
  { "en": "Sumbu Imajiner Bidang-s Merepresentasikan Apa?", "id": "Komponen Osilasi Sinusoidal Dari Suatu Sinyal." },
  { "en": "Apa Itu Sistem Fasa Minimum?", "id": "Sistem Stabil Dengan Invers Yang Stabil." },
  { "en": "Apa Ciri Sistem Fasa Minimum?", "id": "Semua Pole Dan Zero Di Bidang Kiri." },
  { "en": "Apa Itu Penundaan Fasa (Phase Delay)?", "id": "Ukuran Penundaan Waktu Setiap Komponen Frekuensi." },
  { "en": "Apa Itu Penundaan Grup (Group Delay)?", "id": "Ukuran Penundaan Waktu Amplop Sinyal." },
  { "en": "Apa Hubungan Antara Respon Impuls Dan Step?", "id": "Respon Step Adalah Integral Respon Impuls." },
  { "en": "Apa Hubungan Antara Respon Impuls Dan Ramp?", "id": "Respon Ramp Adalah Integral Respon Step." },
  { "en": "Apa Arti Fisik Dari Persamaan Diferensial Linear?", "id": "Merepresentasikan Sistem Yang Memenuhi Prinsip Superposisi." },
  { "en": "Apa Itu Solusi Trivial Persamaan Diferensial?", "id": "Solusi Di Mana y(x) Selalu Nol." },
  { "en": "Apa Yang Dimaksud Dengan Titik Singular?", "id": "Titik Di Mana Koefisien Persamaan Divergen." },
  { "en": "Kapan Respon Overdamped Dipilih Dalam Desain?", "id": "Ketika Ingin Menghindari Osilasi Sama Sekali." },
  { "en": "Kapan Respon Underdamped Diinginkan Dalam Desain?", "id": "Ketika Kecepatan Respon Lebih Penting." },
  { "en": "Apa Itu Medan Arah (Direction Field)?", "id": "Visualisasi Grafis Kemiringan Solusi Persamaan Diferensial." },
  { "en": "Bagaimana Cara Menemukan Frekuensi Sudut Teredam?", "id": "Akar Dari Satu Kurang Zeta Kuadrat." },
  { "en": "Apa Efek Penambahan Zero Pada Respon Sistem?", "id": "Meningkatkan Overshoot Pada Respon Anak Tangga." },
  { "en": "Apa Efek Penambahan Pole Pada Respon Sistem?", "id": "Memperlambat Respon Sistem Secara Keseluruhan." },
  { "en": "Apa Itu Diagram Nyquist Untuk Analisis Stabilitas?", "id": "Plot Respon Frekuensi Dalam Koordinat Polar." },
  { "en": "Apa Itu Gain Margin Dalam Diagram Bode?", "id": "Ukuran Seberapa Jauh Dari Ketidakstabilan Gain." },
  { "en": "Apa Itu Phase Margin Dalam Diagram Bode?", "id": "Ukuran Seberapa Jauh Dari Ketidakstabilan Fasa." },
  { "en": "Apa Sifat Dasar Dari Transformasi Fourier?", "id": "Menguraikan Sinyal Menjadi Komponen Frekuensi Sinusoidal." },
  { "en": "Apa Perbedaan Utama Fourier Dan Laplace?", "id": "Laplace Lebih Umum Untuk Analisis Transien." },
  { "en": "Apa Itu Deret Pangkat (Power Series)?", "id": "Metode Solusi Untuk Persamaan Diferensial Tertentu." },
  { "en": "Apa Itu Metode Frobenius?", "id": "Generalisasi Metode Deret Pangkat Titik Singular." },
  { "en": "Apa Arti Dari Eigenvalue Matriks Sistem A?", "id": "Pole Dari Fungsi Transfer Sistem Tersebut." },
  { "en": "Apa Arti Dari Eigenvector Matriks Sistem A?", "id": "Mode Respon Alami Dari Sistem." },
  { "en": "Apa Itu Controllability Dalam Teori Kontrol?", "id": "Kemampuan Input Untuk Mengendalikan Keadaan Sistem." },
  { "en": "Apa Itu Observability Dalam Teori Kontrol?", "id": "Kemampuan Mengamati Keadaan Internal Dari Output." },
  { "en": "Apa Itu Sistem SISO?", "id": "Sistem Single-Input Single-Output." },
  { "en": "Apa Itu Sistem MIMO?", "id": "Sistem Multiple-Input Multiple-Output." },
  { "en": "Apa Yang Dimaksud Dengan Disipasi Energi?", "id": "Energi Yang Hilang Menjadi Panas." },
  { "en": "Komponen Apa Yang Bersifat Disipatif?", "id": "Resistor Adalah Komponen Pasif Disipatif." },
  { "en": "Apa Sifat Sistem Konservatif Energi?", "id": "Total Energi Dalam Sistem Tetap Konstan." },
  { "en": "Rangkaian Apa Yang Bersifat Konservatif?", "id": "Rangkaian Induktor-Kapasitor (LC) Ideal." },
  { "en": "Apa Hasil Transformasi Laplace Fungsi Anak Tangga?", "id": "Hasilnya Adalah Satu Dibagi s (1/s)." },
  { "en": "Apa Hasil Transformasi Laplace Fungsi Impuls?", "id": "Hasilnya Adalah Satu (1)." },
  { "en": "Apa Hasil Transformasi Laplace Dari Sinus?", "id": "a Dibagi (s Kuadrat Tambah a Kuadrat)." },
  { "en": "Apa Hasil Transformasi Laplace Dari Kosinus?", "id": "s Dibagi (s Kuadrat Tambah a Kuadrat)." },
  { "en": "Apa Itu Teorema Pergeseran Waktu Laplace?", "id": "Pergeseran Waktu Menjadi Perkalian Eksponensial." },
  { "en": "Apa Itu Teorema Pergeseran Frekuensi Laplace?", "id": "Perkalian Eksponensial Menjadi Pergeseran Domain-s." },
  { "en": "Mengapa Analisis Keadaan Tunak AC Penting?", "id": "Karena Sebagian Besar Daya Listrik Sinusoidal." },
  { "en": "Apa Itu Metode Fasor?", "id": "Metode Menyelesaikan Rangkaian AC Keadaan Tunak." },
  { "en": "Apa Itu Stabilitas Bounded-Input Bounded-Output (BIBO)?", "id": "Setiap Input Terbatas Menghasilkan Output Terbatas." },
  { "en": "Apa Syarat Stabilitas Bounded-Input Bounded-Output (BIBO)?", "id": "Respon Impuls Harus Terintegralkan Secara Absolut." },
  { "en": "Apa Itu Sistem Dengan Memori (Memoryless)?", "id": "Output Hanya Bergantung Pada Input Saat Ini." },
  { "en": "Apa Contoh Komponen Sistem Tanpa Memori?", "id": "Resistor Ideal Adalah Komponen Tanpa Memori." },
  { "en": "Apa Itu Sistem Dengan Memori?", "id": "Output Bergantung Pada Input Masa Lalu." },
  { "en": "Apa Contoh Komponen Sistem Dengan Memori?", "id": "Kapasitor Dan Induktor Adalah Komponen Memori." },
  { "en": "Apa Itu Deret Fourier (Fourier Series)?", "id": "Representasi Sinyal Periodik Sebagai Jumlah Sinusoida." },
  { "en": "Sinyal Apa Yang Dapat Direpresentasikan Deret Fourier?", "id": "Hanya Sinyal Periodik Yang Memenuhi Syarat Dirichlet." },
  { "en": "Apa Yang Direpresentasikan Koefisien a0 Deret Fourier?", "id": "Nilai Rata-Rata Atau Komponen DC Sinyal." },
  { "en": "Apa Yang Direpresentasikan Koefisien an Deret Fourier?", "id": "Amplitudo Dari Setiap Komponen Cosinus Genap." },
  { "en": "Apa Yang Direpresentasikan Koefisien bn Deret Fourier?", "id": "Amplitudo Dari Setiap Komponen Sinus Ganjil." },
  { "en": "Apa Itu Spektrum Frekuensi Sinyal Periodik?", "id": "Plot Amplitudo Koefisien Fourier Terhadap Frekuensi." },
  { "en": "Apa Bentuk Spektrum Frekuensi Sinyal Periodik?", "id": "Spektrum Diskrit Terdiri Dari Garis-Garis Harmonik." },
  { "en": "Apa Itu Fenomena Gibbs Dalam Deret Fourier?", "id": "Overshoot Pada Titik Diskontinuitas Sinyal." },
  { "en": "Apa Itu Persamaan Gelombang (Wave Equation)?", "id": "Persamaan Diferensial Parsial Menjelaskan Perambatan Gelombang." },
  { "en": "Apa Itu Persamaan Panas (Heat Equation)?", "id": "Persamaan Diferensial Parsial Menjelaskan Distribusi Panas." },
  { "en": "Apa Itu Persamaan Laplace Dalam Elektrostatika?", "id": "Persamaan Diferensial Parsial Untuk Potensial Listrik." },
  { "en": "Di Daerah Mana Persamaan Laplace Berlaku?", "id": "Daerah Ruang Hampa Tanpa Adanya Muatan." },
  { "en": "Apa Itu Persamaan Poisson Dalam Elektrostatika?", "id": "Generalisasi Persamaan Laplace Dengan Sumber Muatan." },
  { "en": "Apa Peran Operator Del Kuadrat (Nabla²)?", "id": "Operator Laplacian Yang Digunakan Dalam Persamaan PDE." },
  { "en": "Apa Bentuk Persamaan Diferensial Filter Low-Pass RC?", "id": "Persamaan Diferensial Orde Pertama." },
  { "en": "Bagaimana Perilaku Filter Low-Pass Pada Frekuensi Tinggi?", "id": "Filter Meredam Sinyal Dengan Frekuensi Tinggi." },
  { "en": "Apa Bentuk Persamaan Diferensial Filter High-Pass RC?", "id": "Persamaan Diferensial Orde Pertama." },
  { "en": "Bagaimana Perilaku Filter High-Pass Pada Frekuensi Rendah?", "id": "Filter Meredam Sinyal Dengan Frekuensi Rendah." },
  { "en": "Filter RLC Seri Adalah Jenis Filter Apa?", "id": "Filter Band-Pass Yang Meloloskan Frekuensi Tertentu." },
  { "en": "Filter RLC Paralel Adalah Jenis Filter Apa?", "id": "Filter Band-Stop Yang Menolak Frekuensi Tertentu." },
  { "en": "Apa Itu Frekuensi Cutoff Pada Sebuah Filter?", "id": "Frekuensi Di Mana Daya Sinyal Setengah." },
  { "en": "Apa Itu Stabilitas Asimtotik?", "id": "Sistem Stabil Yang Konvergen Ke Ekuilibrium." },
  { "en": "Apa Itu Stabilitas Marginal?", "id": "Sistem Yang Berosilasi Terus Tanpa Mereda." },
  { "en": "Di Mana Letak Pole Sistem Stabil Marginal?", "id": "Tepat Di Sumbu Imajiner Bidang-s." },
  { "en": "Apa Yang Terjadi Jika Pole Di Kanan?", "id": "Menyebabkan Respon Tumbuh Eksponensial Tidak Stabil." },
  { "en": "Apa Kriteria Stabilitas Nyquist?", "id": "Menentukan Stabilitas Loop Tertutup Dari Loop Terbuka." },
  { "en": "Apa Itu Plot Polar?", "id": "Plot Magnitudo Dan Fasa Dalam Koordinat Polar." },
  { "en": "Apa Itu Sistem Non-Minimum Phase?", "id": "Sistem Yang Memiliki Zero Di Bidang Kanan." },
  { "en": "Apa Efek Zero Di Bidang Kanan?", "id": "Menyebabkan Respon Awal Undershoot Yang Negatif." },
  { "en": "Apa Itu Persamaan Diferensial Terkait (Coupled)?", "id": "Sistem Di Mana Setiap Persamaan Saling Bergantung." },
  { "en": "Bagaimana Cara Menyelesaikan Persamaan Diferensial Terkait?", "id": "Menggunakan Metode Matriks Atau Eliminasi Variabel." },
  { "en": "Apa Itu Error Keadaan Tunak (Steady-State Error)?", "id": "Perbedaan Antara Input Dan Output." },
  { "en": "Apa Tipe Sistem Dalam Teori Kontrol?", "id": "Jumlah Integrator Murni Dalam Loop Terbuka." },
  { "en": "Bagaimana Tipe Sistem Mempengaruhi Error Keadaan Tunak?", "id": "Tipe Sistem Lebih Tinggi Mengurangi Error." },
  { "en": "Apa Error Keadaan Tunak Sistem Tipe 1?", "id": "Nol Untuk Input Step Dan Konstan Ramp." },
  { "en": "Apa Itu Persamaan Diferensial Stokastik?", "id": "Persamaan Diferensial Yang Mengandung Komponen Acak." },
  { "en": "Apa Contoh Derau (Noise) Dalam Rangkaian?", "id": "Derau Termal Yang Dihasilkan Oleh Resistor." },
  { "en": "Apa Perbedaan Deterministik Dan Stokastik?", "id": "Sistem Deterministik Tidak Memiliki Keacakan." },
  { "en": "Apa Itu Linearization Persamaan Non-Linear?", "id": "Aproksimasi Sistem Non-Linear Dengan Model Linear." },
  { "en": "Di Mana Linearization Dilakukan?", "id": "Di Sekitar Titik Operasi Atau Ekuilibrium." },
  { "en": "Apa Itu Siklus Batas (Limit Cycle)?", "id": "Osilasi Stabil Dalam Sistem Non-Linear." },
  { "en": "Apa Itu Teori Bifurkasi?", "id": "Studi Perubahan Kualitatif Perilaku Sistem Dinamis." },
  { "en": "Apa Sirkuit Elektronik Yang Menunjukkan Chaos?", "id": "Sirkuit Chua Adalah Contoh Sirkuit Chaotic." },
  { "en": "Apa Sifat Sistem Chaotic?", "id": "Sangat Sensitif Terhadap Perubahan Kondisi Awal." },
  { "en": "Apa Itu Error Pemotongan Lokal (Local Error)?", "id": "Error Yang Dibuat Dalam Satu Langkah Iterasi." },
  { "en": "Apa Itu Error Pemotongan Global (Global Error)?", "id": "Akumulasi Error Lokal Selama Seluruh Proses." },
  { "en": "Mengapa Ukuran Langkah (Step Size) Penting Numerik?", "id": "Mempengaruhi Akurasi Dan Stabilitas Solusi Numerik." },
  { "en": "Apa Metode Runge-Kutta Orde Keempat?", "id": "Metode Numerik Populer Dengan Akurasi Tinggi." },
  { "en": "Apa Itu Persamaan Maxwell Dalam Bentuk Diferensial?", "id": "Set Empat Persamaan Diferensial Parsial Fundamental." },
  { "en": "Persamaan Maxwell Apa Yang Berhubungan Dengan Hukum Gauss?", "id": "Divergensi D Sama Dengan Kerapatan Muatan." },
  { "en": "Persamaan Maxwell Apa Yang Berhubungan Dengan Monopol Magnet?", "id": "Divergensi B Selalu Sama Dengan Nol." },
  { "en": "Persamaan Maxwell Apa Yang Berhubungan Dengan Hukum Faraday?", "id": "Curl E Sama Dengan Minus Turunan B." },
  { "en": "Persamaan Maxwell Apa Yang Berhubungan Dengan Hukum Ampere?", "id": "Curl H Sama Dengan J Ditambah Turunan D." },
  { "en": "Apa Itu Arus Perpindahan (Displacement Current)?", "id": "Suku Turunan D Dalam Hukum Ampere-Maxwell." },
  { "en": "Apa Itu Solusi Analitik Persamaan Diferensial?", "id": "Solusi Eksak Dalam Bentuk Ekspresi Matematis." },
  { "en": "Apa Itu Solusi Numerik Persamaan Diferensial?", "id": "Aproksimasi Solusi Pada Titik-Titik Diskrit." },
  { "en": "Apa Itu Metode Beda Hingga (Finite Difference)?", "id": "Metode Numerik Mengaproksimasi Turunan Dengan Beda." },
  { "en": "Apa Itu Metode Elemen Hingga (Finite Element)?", "id": "Metode Numerik Membagi Domain Menjadi Elemen Kecil." },
  { "en": "Apa Itu Persamaan Adjoint?", "id": "Persamaan Linear Terkait Dengan Persamaan Aslinya." },
  { "en": "Apa Itu Fungsi Green?", "id": "Respon Impuls Dari Operator Diferensial Linear." },
  { "en": "Apa Itu Ruang Hilbert?", "id": "Ruang Vektor Dengan Produk Dalam (Inner Product)." },
  { "en": "Apa Itu Operator Diferensial?", "id": "Operator Yang Memetakan Fungsi Ke Turunannya." },
  { "en": "Apa Itu Nilai Eigen (Eigenvalue) Operator Diferensial?", "id": "Skalar Lambda Yang Memenuhi Persamaan Eigen." },
  { "en": "Apa Itu Fungsi Eigen (Eigenfunction)?", "id": "Fungsi Tak Nol Yang Memenuhi Persamaan Eigen." },
  { "en": "Apa Hubungan Eigenvalue Dengan Frekuensi Natural?", "id": "Akar Kuadrat Eigenvalue Adalah Frekuensi Natural." },
  { "en": "Apa Itu Persamaan Diferensial Delay (DDE)?", "id": "Persamaan Yang Bergantung Pada Keadaan Masa Lalu." },
  { "en": "Apa Itu Persamaan Integro-Diferensial?", "id": "Persamaan Yang Melibatkan Integral Dan Turunan." },
  { "en": "Apa Itu Teorema Parseval Untuk Deret Fourier?", "id": "Menghubungkan Daya Sinyal Waktu Dan Frekuensi." },
  { "en": "Apa Sifat Simetri Fungsi Genap?", "id": "Fungsi Genap Hanya Memiliki Suku Cosinus." },
  { "en": "Apa Sifat Simetri Fungsi Ganjil?", "id": "Fungsi Ganjil Hanya Memiliki Suku Sinus." },
  { "en": "Apa Itu Sistem Causal?", "id": "Output Sistem Tidak Bergantung Pada Input Masa Depan." },
  { "en": "Apakah Sirkuit Fisik Selalu Causal?", "id": "Ya Semua Sirkuit Fisik Bersifat Causal." },
  { "en": "Apa Itu Transformasi-Z?", "id": "Alat Matematis Untuk Analisis Sistem Waktu-Diskrit." },
  { "en": "Apa Padanan Transformasi-Z Untuk Waktu-Kontinu?", "id": "Transformasi Laplace Adalah Padanan Waktu-Kontinu." },
  { "en": "Apa Itu Aliasing Dalam Pemrosesan Sinyal?", "id": "Efek Frekuensi Tinggi Menyamar Frekuensi Rendah." },
  { "en": "Apa Syarat Menghindari Aliasing?", "id": "Frekuensi Sampling Harus Lebih Dari Dua Kali." },
  { "en": "Apa Itu Overshoot Dalam Respon Sistem?", "id": "Nilai Puncak Respon Melebihi Nilai Akhir." },
  { "en": "Apa Itu Waktu Naik (Rise Time)?", "id": "Waktu Respon Naik Dari 10% ke 90%." },
  { "en": "Apa Itu Waktu Tunda (Delay Time)?", "id": "Waktu Respon Mencapai 50% Nilai Akhir." },
  { "en": "Apa Itu Waktu Tunak (Settling Time)?", "id": "Waktu Respon Masuk Dalam Batas Error." },
  { "en": "Apa Arti Fisis Dari Kondisi Awal Nol?", "id": "Sistem Dalam Keadaan Diam Sebelum Input Diberikan." },
  { "en": "Apa Arti Fisis Kapasitor Korsleting Sesaat?", "id": "Tegangan Kapasitor Tidak Dapat Berubah Seketika." },
  { "en": "Apa Arti Fisis Induktor Terbuka Sesaat?", "id": "Arus Induktor Tidak Dapat Berubah Seketika." },
  { "en": "Apa Hubungan Persamaan Diferensial Dan Memori Sistem?", "id": "Orde Persamaan Menunjukkan Tingkat Memori Sistem." },
  { "en": "Apa Itu Diagram Blok?", "id": "Representasi Grafis Dari Sistem Dan Sinyalnya." },
  { "en": "Apa Itu Jalur Umpan Maju (Feedforward)?", "id": "Jalur Sinyal Dari Input Ke Output." },
  { "en": "Apa Itu Jalur Umpan Balik (Feedback)?", "id": "Jalur Sinyal Dari Output Kembali Ke Input." },
  { "en": "Apa Fungsi Umpan Balik Negatif?", "id": "Meningkatkan Stabilitas Dan Mengurangi Error Sistem." },
  { "en": "Apa Fungsi Umpan Balik Positif?", "id": "Dapat Menyebabkan Ketidakstabilan Dan Osilasi." },
  { "en": "Apa Itu Operator Gradien (Gradient)?", "id": "Vektor Yang Menunjukkan Arah Kenaikan Maksimum." },
  { "en": "Apa Hasil Gradien Dari Medan Skalar?", "id": "Hasilnya Adalah Sebuah Medan Vektor." },
  { "en": "Apa Itu Operator Divergensi (Divergence)?", "id": "Ukuran Sumber Atau Sungap Medan Vektor." },
  { "en": "Apa Arti Fisis Divergensi Medan Listrik?", "id": "Kerapatan Muatan Listrik Sebagai Sumber Medan." },
  { "en": "Apa Itu Operator Curl?", "id": "Ukuran Rotasi Atau Sirkulasi Medan Vektor." },
  { "en": "Apa Arti Fisis Curl Medan Magnet?", "id": "Arus Listrik Sebagai Sumber Rotasi Medan." },
  { "en": "Operator Vektor Apa Yang Digunakan Dalam Hukum Gauss?", "id": "Operator Divergensi Diterapkan Pada Medan Listrik." },
  { "en": "Operator Vektor Apa Yang Digunakan Dalam Hukum Faraday?", "id": "Operator Curl Diterapkan Pada Medan Listrik." },
  { "en": "Apa Itu Potensial Vektor Magnetik (A)?", "id": "Medan Vektor Yang Curl-nya Adalah Medan B." },
  { "en": "Apa Itu Potensial Skalar Listrik (V)?", "id": "Medan Skalar Yang Gradiennya Medan E." },
  { "en": "Apa Nama Persamaan Diferensial Saluran Transmisi?", "id": "Persamaan Telegrafer (Telegrapher's Equations)." },
  { "en": "Persamaan Telegrafer Adalah Jenis Persamaan Apa?", "id": "Sepasang Persamaan Diferensial Parsial Linear." },
  { "en": "Apa Parameter Primer Saluran Transmisi?", "id": "Resistansi, Induktansi, Kapasitansi, Dan Konduktansi." },
  { "en": "Apa Itu Impedansi Karakteristik Saluran Transmisi?", "id": "Rasio Tegangan Dan Arus Gelombang Berjalan." },
  { "en": "Apa Itu Konstanta Propagasi?", "id": "Ukuran Atenuasi Dan Pergeseran Fasa Gelombang." },
  { "en": "Apa Bagian Riil Konstanta Propagasi?", "id": "Konstanta Atenuasi Yang Menyebabkan Pelemahan Sinyal." },
  { "en": "Apa Bagian Imajiner Konstanta Propagasi?", "id": "Konstanta Fasa Yang Menyebabkan Pergeseran Fasa." },
  { "en": "Apa Itu Saluran Transmisi Tanpa Rugi (Lossless)?", "id": "Saluran Ideal Dengan Resistansi Nol." },
  { "en": "Apa Itu Distorsi Pada Saluran Transmisi?", "id": "Perubahan Bentuk Sinyal Selama Proses Transmisi." },
  { "en": "Apa Syarat Saluran Transmisi Tanpa Distorsi?", "id": "RC Harus Sama Dengan LG (RC=LG)." },
  { "en": "Apa Itu Analisis Root Locus?", "id": "Metode Grafis Menganalisis Pergerakan Pole." },
  { "en": "Apa Yang Divariasikan Dalam Analisis Root Locus?", "id": "Gain Sistem (K) Dari Nol Hingga Tak-Hingga." },
  { "en": "Di Mana Root Locus Dimulai?", "id": "Root Locus Dimulai Dari Pole Loop Terbuka." },
  { "en": "Di Mana Root Locus Berakhir?", "id": "Root Locus Berakhir Pada Zero Loop Terbuka." },
  { "en": "Apa Itu Asimtot Dalam Root Locus?", "id": "Garis Yang Didekati Locus Untuk Gain Besar." },
  { "en": "Apa Itu Titik Pisah (Breakaway Point)?", "id": "Titik Di Mana Locus Meninggalkan Sumbu Riil." },
  { "en": "Apa Fungsi Kompensator Lead Dalam Sistem Kontrol?", "id": "Memperbaiki Respon Transien Dan Stabilitas." },
  { "en": "Apa Fungsi Kompensator Lag Dalam Sistem Kontrol?", "id": "Memperbaiki Error Keadaan Tunak (Steady-State)." },
  { "en": "Apa Fungsi Kompensator Lead-Lag?", "id": "Gabungan Untuk Memperbaiki Respon Transien Dan Tunak." },
  { "en": "Apa Persamaan Diferensial Rangkaian Op-Amp Integrator Ideal?", "id": "Output Adalah Integral Dari Sinyal Input." },
  { "en": "Apa Persamaan Diferensial Rangkaian Op-Amp Differentiator Ideal?", "id": "Output Adalah Turunan Dari Sinyal Input." },
  { "en": "Mengapa Differentiator Ideal Jarang Digunakan?", "id": "Sangat Rentan Terhadap Derau Frekuensi Tinggi." },
  { "en": "Apa Analog Diskrit Dari Persamaan Diferensial?", "id": "Persamaan Beda Atau Difference Equation." },
  { "en": "Apa Analog Diskrit Dari Operasi Turunan?", "id": "Operasi Beda Hingga (Finite Difference)." },
  { "en": "Apa Analog Diskrit Dari Operasi Integral?", "id": "Operasi Akumulasi Atau Penjumlahan." },
  { "en": "Apa Hubungan Transformasi-Z Dengan Persamaan Beda?", "id": "Mengubah Persamaan Beda Menjadi Persamaan Aljabar." },
  { "en": "Apa Itu Teori Sturm-Liouville?", "id": "Teori Umum Mengenai Persamaan Diferensial Orde Dua." },
  { "en": "Apa Sifat Fungsi Eigen Sturm-Liouville?", "id": "Fungsi Eigennya Bersifat Ortogonal Satu Sama Lain." },
  { "en": "Apa Itu Masalah Nilai Batas (Boundary Value Problem)?", "id": "Persamaan Diferensial Dengan Kondisi Pada Batas." },
  { "en": "Apa Itu Kondisi Batas Dirichlet?", "id": "Nilai Fungsi Ditetapkan Pada Batas Domain." },
  { "en": "Apa Itu Kondisi Batas Neumann?", "id": "Nilai Turunan Fungsi Ditetapkan Pada Batas." },
  { "en": "Apa Itu Persamaan Helmholtz?", "id": "Persamaan Diferensial Parsial Untuk Analisis Gelombang." },
  { "en": "Apa Aplikasi Persamaan Helmholtz Di Elektro?", "id": "Analisis Perambatan Gelombang Pada Pemandu Gelombang." },
  { "en": "Apa Itu Pemandu Gelombang (Waveguide)?", "id": "Struktur Yang Memandu Perambatan Gelombang Elektromagnetik." },
  { "en": "Apa Itu Frekuensi Cutoff Pemandu Gelombang?", "id": "Frekuensi Minimum Agar Gelombang Dapat Merambat." },
  { "en": "Apa Itu Mode Transverse Electric (TE)?", "id": "Medan Listrik Tegak Lurus Arah Rambat." },
  { "en": "Apa Itu Mode Transverse Magnetic (TM)?", "id": "Medan Magnet Tegak Lurus Arah Rambat." },
  { "en": "Apa Itu Mode Transverse Electro-Magnetic (TEM)?", "id": "Medan Listrik Magnet Tegak Lurus Rambat." },
  { "en": "Apa Itu Persamaan Diferensial Abel?", "id": "Persamaan Diferensial Biasa Non-Linear Orde Satu." },
  { "en": "Apa Itu Persamaan Diferensial Clairaut?", "id": "Solusinya Berbentuk Keluarga Garis Lurus." },
  { "en": "Apa Itu Singularitas Esensial?", "id": "Titik Singular Yang Bukan Pole." },
  { "en": "Apa Itu Teorema Residu Cauchy?", "id": "Menghitung Integral Garis Fungsi Analitik Kompleks." },
  { "en": "Apa Itu Pemetaan Konformal?", "id": "Transformasi Yang Mempertahankan Sudut Antar Kurva." },
  { "en": "Apa Aplikasi Pemetaan Konformal Di Elektro?", "id": "Menyelesaikan Masalah Elektrostatik Dua Dimensi." },
  { "en": "Apa Itu Metode Pencitraan (Method of Images)?", "id": "Teknik Menyelesaikan Masalah Elektrostatika Dengan Simetri." },
  { "en": "Apa Itu Stabilitas Lyapunov?", "id": "Metode Menganalisis Stabilitas Sistem Non-Linear." },
  { "en": "Apa Itu Fungsi Lyapunov?", "id": "Fungsi Skalar Untuk Membuktikan Stabilitas Sistem." },
  { "en": "Apa Syarat Fungsi Lyapunov?", "id": "Harus Positif Definit Dan Turunannya Negatif." },
  { "en": "Apa Itu Observer Keadaan (State Observer)?", "id": "Sistem Dinamis Untuk Mengestimasi Keadaan Internal." },
  { "en": "Apa Contoh Observer Keadaan Yang Populer?", "id": "Observer Luenberger Untuk Sistem Linear." },
  { "en": "Apa Itu Kontrol Umpan Balik Keadaan (State Feedback)?", "id": "Skema Kontrol Menggunakan Semua Variabel Keadaan." },
  { "en": "Apa Itu Masalah Regulasi Dalam Sistem Kontrol?", "id": "Menjaga Output Sistem Tetap Konstan." },
  { "en": "Apa Itu Masalah Pelacakan (Tracking Problem)?", "id": "Membuat Output Sistem Mengikuti Sinyal Referensi." },
  { "en": "Apa Itu Persamaan Aljabar Matriks Riccati?", "id": "Persamaan Penting Dalam Teori Kontrol Optimal." },
  { "en": "Apa Itu Kontroler Linear-Quadratic Regulator (LQR)?", "id": "Jenis Kontrol Optimal Dengan Kriteria Kuadratik." },
  { "en": "Apa Itu Filter Kalman?", "id": "Algoritma Estimasi Keadaan Optimal Untuk Sistem Stokastik." },
  { "en": "Apa Yang Diestimasi Oleh Filter Kalman?", "id": "Keadaan Sistem Dengan Meminimalkan Error Kovariansi." },
  { "en": "Apa Itu Sistem Adaptif?", "id": "Sistem Yang Parameternya Dapat Berubah Otomatis." },
  { "en": "Apa Itu Sistem Robust (Kuat)?", "id": "Sistem Yang Kinerjanya Tetap Baik." },
  { "en": "Apa Itu Persamaan Diferensial Matriks?", "id": "Persamaan Diferensial Di Mana Variabelnya Matriks." },
  { "en": "Apa Itu Eksponensial Matriks (e^At)?", "id": "Solusi Untuk Sistem Persamaan Diferensial Homogen." },
  { "en": "Apa Itu Teorema Cayley-Hamilton?", "id": "Setiap Matriks Memenuhi Persamaan Karakteristiknya Sendiri." },
  { "en": "Apa Kegunaan Teorema Cayley-Hamilton?", "id": "Menghitung Pangkat Matriks Dan Eksponensial Matriks." },
  { "en": "Apa Itu Dekomposisi Nilai Singular (SVD)?", "id": "Faktorisasi Matriks Menjadi Tiga Matriks Khusus." },
  { "en": "Apa Itu Modulasi Dalam Komunikasi?", "id": "Proses Menumpangkan Sinyal Informasi Ke Pembawa." },
  { "en": "Apa Itu Demodulasi?", "id": "Proses Memisahkan Sinyal Informasi Dari Pembawa." },
  { "en": "Apa Itu Koherensi Fasa?", "id": "Hubungan Fasa Yang Konstan Antar Sinyal." },
  { "en": "Apa Itu Persamaan Van der Pol?", "id": "Model Osilator Non-Linear Dengan Redaman." },
  { "en": "Apa Itu Sistem Hamiltonian?", "id": "Sistem Fisik Yang Energinya Tetap Terjaga." },
  { "en": "Apa Itu Persamaan Lagrange?", "id": "Formulasi Ulang Mekanika Klasik Dalam Energi." },
  { "en": "Apa Peran Jacobian Dalam Analisis Sistem?", "id": "Matriks Turunan Parsial Untuk Analisis Stabilitas." },
  { "en": "Apa Itu Bifurkasi Pitchfork?", "id": "Satu Titik Ekuilibrium Bercabang Menjadi Tiga." },
  { "en": "Apa Itu Bifurkasi Hopf?", "id": "Titik Ekuilibrium Stabil Berubah Menjadi Siklus Batas." },
  { "en": "Apa Itu Derau Putih (White Noise)?", "id": "Sinyal Acak Dengan Kerapatan Spektral Datar." },
  { "en": "Apa Itu Fungsi Autokorelasi?", "id": "Korelasi Sinyal Dengan Versi Dirinya Sendiri." },
  { "en": "Apa Itu Fungsi Cross-Korelasi?", "id": "Korelasi Antara Dua Sinyal Yang Berbeda." },
  { "en": "Apa Itu Sistem Ergodik?", "id": "Sistem Di Mana Rata-Rata Waktu Sama." },
  { "en": "Apa Itu Analisis Domain Waktu?", "id": "Studi Perilaku Sistem Sebagai Fungsi Waktu." },
  { "en": "Apa Itu Analisis Domain Frekuensi?", "id": "Studi Perilaku Sistem Sebagai Fungsi Frekuensi." },
  { "en": "Apa Itu Prinsip Ketidakpastian Waktu-Frekuensi?", "id": "Sinyal Tidak Bisa Terlokalisasi Sempurna." },
  { "en": "Apa Itu Gelombang Berdiri (Standing Wave)?", "id": "Superposisi Dua Gelombang Arah Berlawanan." },
  { "en": "Apa Itu Koefisien Refleksi?", "id": "Rasio Amplitudo Gelombang Pantul Terhadap Datang." },
  { "en": "Apa Itu Voltage Standing Wave Ratio (VSWR)?", "id": "Rasio Tegangan Maksimum Dan Minimum Gelombang Berdiri." },
  { "en": "Apa Arti Fisis VSWR Sama Dengan Satu?", "id": "Tidak Ada Refleksi Gelombang Sama Sekali." },
  { "en": "Apa Itu Pencocokan Impedansi (Impedance Matching)?", "id": "Membuat Impedansi Beban Sama Dengan Sumber." },
  { "en": "Mengapa Pencocokan Impedansi Penting?", "id": "Untuk Transfer Daya Maksimum Dan Menghindari Refleksi." },
  { "en": "Apa Ciri Utama Filter Jenis Butterworth?", "id": "Respon Frekuensi Yang Maksimal Datar (Flat)." },
  { "en": "Apa Ciri Utama Filter Jenis Chebyshev?", "id": "Memiliki Riak (Ripple) Di Passband." },
  { "en": "Apa Kelebihan Filter Chebyshev Dibanding Butterworth?", "id": "Transisi Dari Passband Ke Stopband Curam." },
  { "en": "Apa Ciri Utama Filter Jenis Bessel?", "id": "Memiliki Penundaan Grup (Group Delay) Konstan." },
  { "en": "Kapan Filter Bessel Lebih Dipilih?", "id": "Ketika Ingin Mempertahankan Bentuk Sinyal." },
  { "en": "Apa Ciri Utama Filter Eliptik (Cauer)?", "id": "Memiliki Riak Di Passband Dan Stopband." },
  { "en": "Apa Kelebihan Filter Eliptik?", "id": "Filter Dengan Transisi Paling Tajam." },
  { "en": "Apa Itu Filter All-Pass?", "id": "Filter Yang Hanya Mengubah Fasa Sinyal." },
  { "en": "Apa Itu Ekualiser (Equalizer)?", "id": "Filter Untuk Mengompensasi Distorsi Amplitudo." },
  { "en": "Apa Itu Filter Adaptif?", "id": "Filter Yang Koefisiennya Dapat Berubah." },
  { "en": "Persamaan Apa Yang Menjelaskan Arus Semikonduktor?", "id": "Persamaan Arus Drift Dan Arus Difusi." },
  { "en": "Apa Itu Arus Drift?", "id": "Pergerakan Pembawa Muatan Akibat Medan Listrik." },
  { "en": "Apa Itu Arus Difusi?", "id": "Pergerakan Pembawa Muatan Akibat Gradien Konsentrasi." },
  { "en": "Apa Itu Persamaan Kontinuitas Pembawa Muatan?", "id": "Menjelaskan Konservasi Jumlah Pembawa Muatan." },
  { "en": "Bagaimana Persamaan Poisson Digunakan Di Semikonduktor?", "id": "Menghubungkan Potensial Dengan Distribusi Muatan Ruang." },
  { "en": "Apa Itu Daerah Deplesi (Depletion Region)?", "id": "Daerah Minim Pembawa Muatan Di Sambungan PN." },
  { "en": "Persamaan Apa Yang Menjelaskan Radiasi Elektromagnetik?", "id": "Persamaan Gelombang Inhomogen Dengan Sumber Arus." },
  { "en": "Apa Itu Potensial Vektor Retarded?", "id": "Solusi Persamaan Gelombang Memperhitungkan Waktu Tunda." },
  { "en": "Apa Itu Antena Dipol Setengah Gelombang?", "id": "Antena Resonan Dengan Panjang Setengah Lambda." },
  { "en": "Apa Itu Pola Radiasi Antena?", "id": "Plot Grafis Kekuatan Radiasi Antena." },
  { "en": "Apa Itu Gain Antena?", "id": "Kemampuan Antena Memfokuskan Daya Arah Tertentu." },
  { "en": "Apa Itu Direktivitas Antena?", "id": "Gain Maksimum Antena Ideal Tanpa Rugi." },
  { "en": "Apa Itu Impedansi Input Antena?", "id": "Impedansi Yang Terlihat Pada Terminal Antena." },
  { "en": "Apa Itu Polarisasi Gelombang Elektromagnetik?", "id": "Orientasi Arah Getar Vektor Medan Listrik." },
  { "en": "Apa Nama Persamaan Dinamika Generator Sinkron?", "id": "Persamaan Ayunan Atau Swing Equation." },
  { "en": "Persamaan Ayunan Adalah Persamaan Diferensial Jenis Apa?", "id": "Persamaan Diferensial Biasa Non-Linear Orde Dua." },
  { "en": "Apa Yang Direpresentasikan Sudut Rotor?", "id": "Posisi Sudut Rotor Terhadap Referensi Sinkron." },
  { "en": "Apa Itu Stabilitas Transien Sistem Tenaga?", "id": "Kemampuan Sistem Sinkron Setelah Gangguan Besar." },
  { "en": "Apa Itu Stabilitas Keadaan Tunak Sistem Tenaga?", "id": "Kemampuan Sistem Sinkron Setelah Gangguan Kecil." },
  { "en": "Apa Itu Kriteria Luas Sama (Equal-Area Criterion)?", "id": "Metode Grafis Analisis Stabilitas Transien." },
  { "en": "Apa Itu Ringing Pada Sinyal Digital?", "id": "Osilasi Yang Tidak Diinginkan Pada Tepi Sinyal." },
  { "en": "Apa Penyebab Ringing Dalam Saluran Transmisi?", "id": "Refleksi Gelombang Akibat Impedansi Tidak Cocok." },
  { "en": "Apa Itu Crosstalk Dalam Sinyal Integritas?", "id": "Gangguan Antar Sinyal Pada Jalur Berdekatan." },
  { "en": "Apa Penyebab Crosstalk?", "id": "Kopling Kapasitif Dan Induktif Antar Jalur." },
  { "en": "Apa Itu Jitter Dalam Sinyal Digital?", "id": "Deviasi Sinyal Dari Posisi Temporal Idealnya." },
  { "en": "Apa Prinsip Metode Finite-Difference Time-Domain (FDTD)?", "id": "Menyelesaikan Persamaan Curl Maxwell Secara Langsung." },
  { "en": "Bagaimana FDTD Bekerja?", "id": "Mendiskritisasi Ruang Dan Waktu Menjadi Grid." },
  { "en": "Apa Itu Sel Yee (Yee Cell)?", "id": "Struktur Grid Terhuyung Untuk Komponen E Dan H." },
  { "en": "Apa Itu Kondisi Batas Absorbing?", "id": "Mensimulasikan Ruang Terbuka Tak Terbatas." },
  { "en": "Apa Contoh Kondisi Batas Absorbing?", "id": "Perfectly Matched Layer (PML)." },
  { "en": "Apa Itu Metode Momen (Method of Moments)?", "id": "Metode Numerik Domain Frekuensi Untuk Radiasi." },
  { "en": "Metode Momen Mengubah Persamaan Apa?", "id": "Mengubah Persamaan Integral Menjadi Sistem Matriks." },
  { "en": "Apa Itu Basis Function Dalam Metode Momen?", "id": "Fungsi Untuk Mengaproksimasi Distribusi Arus." },
  { "en": "Apa Itu Teori Perturbasi?", "id": "Metode Menemukan Solusi Aproksimasi Persamaan Rumit." },
  { "en": "Apa Itu Analisis Asimtotik?", "id": "Mendeskripsikan Perilaku Fungsi Pada Nilai Limit." },
  { "en": "Apa Efek Penambahan Pole Berulang (Repeated Pole)?", "id": "Menghasilkan Suku t Dikalikan Eksponensial." },
  { "en": "Apa Itu Mode Dominan Dalam Sistem?", "id": "Pole Yang Paling Dekat Dengan Sumbu Imajiner." },
  { "en": "Mengapa Mode Dominan Penting?", "id": "Karena Paling Lambat Mereda Dan Mendominasi Respon." },
  { "en": "Apa Itu Pembatalan Pole-Zero (Pole-Zero Cancellation)?", "id": "Ketika Pole Dan Zero Berada Posisi Sama." },
  { "en": "Apa Efek Pembatalan Pole-Zero?", "id": "Mode Terkait Pole Tersebut Tidak Terlihat." },
  { "en": "Apa Itu Sistem Tak Teramati (Unobservable)?", "id":"Mode Internal Tidak Dapat Dilihat Dari Output."},
  { "en": "Apa Itu Sistem Tak Terkontrol (Uncontrollable)?", "id": "Mode Internal Tidak Dapat Dikendalikan Input." },
  { "en": "Apa Itu Dekomposisi Kalman?", "id": "Memisahkan Sistem Menjadi Bagian Terkontrol Tak Terkontrol." },
  { "en": "Apa Itu Persamaan Diferensial Aljabar (DAE)?", "id": "Sistem Yang Menggabungkan Persamaan Diferensial Aljabar." },
  { "en": "Apa Itu Indeks Persamaan Diferensial Aljabar (DAE)?", "id": "Ukuran Kesulitan Untuk Menyelesaikan Sistem DAE." },
  { "en": "Apa Itu Teorema Floquet?", "id": "Menganalisis Stabilitas Sistem Linear Periodik." },
  { "en": "Apa Itu Teori Rangkaian Terdistribusi?", "id": "Analisis Rangkaian Di Mana Ukuran Fisik Penting." },
  { "en": "Kapan Analisis Rangkaian Terdistribusi Diperlukan?", "id": "Saat Panjang Gelombang Sinyal Sebanding Ukuran." },
  { "en": "Apa Itu Parameter-S (Scattering Parameters)?", "id": "Mendeskripsikan Perilaku Jaringan RF/Microwave." },
  { "en": "Apa Yang Diukur Oleh Parameter-S?", "id": "Gelombang Daya Yang Dipantulkan Dan Ditransmisikan." },
  { "en": "Apa Arti S11 Dalam Parameter-S?", "id": "Koefisien Refleksi Pada Port Satu." },
  { "en": "Apa Arti S21 Dalam Parameter-S?", "id": "Gain Transmisi Maju Dari Port Satu Kedua." },
  { "en": "Apa Itu Diagram Smith (Smith Chart)?", "id": "Alat Grafis Untuk Analisis Saluran Transmisi." },
  { "en": "Apa Yang Dapat Diplot Di Diagram Smith?", "id": "Impedansi, Koefisien Refleksi, Dan Admitansi." },
  { "en": "Apa Itu Persamaan Diferensial Mathieu?", "id": "Persamaan Hill Dengan Fungsi Pemaksa Sinusoidal." },
  { "en": "Apa Itu Gelombang Lambat (Slow Wave)?", "id": "Gelombang Dengan Kecepatan Fasa Kurang Dari Cahaya." },
  { "en": "Apa Itu Gelombang Cepat (Fast Wave)?", "id": "Gelombang Dengan Kecepatan Fasa Lebih Dari Cahaya." },
  { "en": "Apa Itu Efek Kulit (Skin Effect)?", "id": "Kecenderungan Arus AC Mengalir Di Permukaan." },
  { "en": "Bagaimana Efek Kulit Mempengaruhi Resistansi?", "id": "Meningkatkan Resistansi Efektif Konduktor Frekuensi Tinggi." },
  { "en": "Apa Itu Kedalaman Kulit (Skin Depth)?", "id": "Ukuran Seberapa Jauh Arus Menembus Konduktor." },
  { "en": "Apa Itu Efek Proksimitas (Proximity Effect)?", "id": "Distribusi Arus Terganggu Akibat Konduktor Berdekatan." },
  { "en": "Apa Itu Osilator Relaksasi?", "id": "Osilator Non-Sinusoidal Berbasis Waktu Pengisian Pengosongan." },
  { "en": "Apa Persamaan Diferensial Osilator Harmonik?", "id": "Persamaan Diferensial Linear Homogen Orde Dua." },
  { "en": "Apa Itu Kopling Kritis Dalam Rangkaian Resonansi?", "id": "Kopling Yang Memberikan Transfer Daya Maksimum." },
  { "en": "Apa Itu Soliton?", "id": "Gelombang Tunggal Yang Menjaga Bentuknya." },
  { "en": "Apa Persamaan Korteweg-De Vries (KdV)?", "id": "Persamaan Diferensial Parsial Non-Linear Mendeskripsikan Soliton." },
  { "en": "Apa Itu Teorema Sampling Nyquist-Shannon?", "id": "Menetapkan Tingkat Sampling Minimum Untuk Rekonstruksi." },
  { "en": "Apa Itu Transformasi Hilbert?", "id": "Operator Linear Untuk Mendapatkan Sinyal Analitik." },
  { "en": "Apa Itu Sinyal Analitik?", "id": "Sinyal Bernilai Kompleks Tanpa Komponen Frekuensi Negatif." },
  { "en": "Apa Itu Teorema Wiener-Khinchin?", "id": "Menghubungkan Kerapatan Spektral Daya Dan Autokorelasi." },
  { "en": "Apa Itu Proses Gaussian?", "id": "Proses Stokastik Di Mana Setiap Kombinasi Linear." },
  { "en": "Apa Itu Gerak Brown (Brownian Motion)?", "id": "Gerakan Acak Partikel Dalam Fluida." },
  { "en": "Apa Persamaan Diferensial Untuk Gerak Brown?", "id": "Persamaan Langevin Menggambarkan Pergerakan Partikel." },
  { "en": "Apa Itu Persamaan Fokker-Planck?", "id": "Persamaan Diferensial Parsial Mendeskripsikan Evolusi Probabilitas." },
  { "en": "Apa Itu Kondisi Batas Periodik?", "id": "Kondisi Di Mana Domain Terhubung Ujung-Ke-Ujung." },
  { "en": "Apa Itu Teori Potensial?", "id": "Studi Fungsi Harmonik Terkait Persamaan Laplace." },
  { "en": "Apa Itu Fungsi Harmonik?", "id": "Fungsi Yang Memenuhi Persamaan Laplace." },
  { "en": "Apa Itu Masalah Dirichlet?", "id": "Menemukan Solusi Persamaan Laplace Dengan Kondisi Batas." },
  { "en": "Apa Itu Prinsip Maksimum Untuk Fungsi Harmonik?", "id": "Nilai Maksimum Terjadi Pada Batas Domain." },
  { "en": "Apa Itu Persamaan Eikonal?", "id": "Persamaan Diferensial Parsial Non-Linear Untuk Gelombang." },
  { "en": "Apa Itu Teori Ray (Ray Tracing)?", "id": "Aproksimasi Perambatan Gelombang Menggunakan Sinar." },
  { "en": "Apa Itu Ruang Vektor?", "id": "Koleksi Objek (Vektor) Yang Dapat Dijumlahkan." },
  { "en": "Apa Itu Basis Ruang Vektor?", "id": "Set Vektor Bebas Linear Merentang Ruang." },
  { "en": "Apa Itu Dimensi Ruang Vektor?", "id": "Jumlah Vektor Dalam Basis Ruang Vektor." },
  { "en": "Apa Itu Transformasi Linear?", "id": "Pemetaan Antar Ruang Vektor Mempertahankan Operasi." },
  { "en": "Apa Persamaan Yang Mendeskripsikan Perilaku Elektron Kuantum?", "id": "Persamaan Schrödinger Yang Merupakan Persamaan Gelombang." },
  { "en": "Persamaan Schrödinger Adalah Jenis Persamaan Diferensial Apa?", "id": "Persamaan Diferensial Parsial Linear." },
  { "en": "Apa Yang Direpresentasikan Oleh Fungsi Gelombang (Ψ)?", "id": "Amplitudo Probabilitas Menemukan Partikel." },
  { "en": "Apa Itu Efek Terobosan Kuantum (Quantum Tunneling)?", "id": "Partikel Melewati Penghalang Potensial." },
  { "en": "Perangkat Apa Yang Bekerja Berdasarkan Quantum Tunneling?", "id": "Tunnel Diode Dan Floating Gate Memori." },
  { "en": "Apa Itu Sumur Potensial Kuantum (Quantum Well)?", "id": "Daerah Potensial Yang Mengurung Partikel." },
  { "en": "Apa Konsekuensi Dari Sumur Potensial Kuantum?", "id": "Tingkat Energi Partikel Menjadi Terkuantisasi (Diskrit)." },
  { "en": "Apa Itu Persamaan Vlasov Dalam Fisika Plasma?", "id": "Persamaan Diferensial Parsial Mendeskripsikan Fungsi Distribusi." },
  { "en": "Apa Yang Dijelaskan Oleh Persamaan Vlasov?", "id": "Evolusi Fungsi Distribusi Partikel Dalam Plasma." },
  { "en": "Apa Itu Debye Shielding Dalam Plasma?", "id": "Pelemahan Medan Listrik Akibat Partikel Bermuatan." },
  { "en": "Apa Itu Panjang Debye (Debye Length)?", "id": "Skala Jarak Terjadinya Efek Debye Shielding." },
  { "en": "Apa Itu Frekuensi Plasma?", "id": "Frekuensi Osilasi Alami Elektron Dalam Plasma." },
  { "en": "Apa Persamaan Yang Menjelaskan Dispersi Dalam Fiber Optik?", "id": "Persamaan Schrödinger Non-Linear Untuk Selubung Pulsa." },
  { "en": "Apa Itu Dispersi Kromatik?", "id": "Kecepatan Grup Cahaya Bergantung Pada Panjang Gelombang." },
  { "en": "Apa Itu Aproksimasi Paraksial Dalam Optik?", "id": "Asumsi Sinar Cahaya Berpropagasi Dekat Sumbu." },
  { "en": "Persamaan Apa Yang Menggunakan Aproksimasi Paraksial?", "id": "Persamaan Gelombang Paraksial Untuk Laser." },
  { "en": "Apa Itu Sistem Micro-Electro-Mechanical-Systems (MEMS)?", "id": "Perangkat Miniatur Menggabungkan Komponen Mekanik Elektronik." },
  { "en": "Persamaan Apa Yang Memodelkan Gerak Balok Mikro (Microcantilever)?", "id": "Persamaan Balok Euler-Bernoulli." },
  { "en": "Apa Persamaan Diferensial Untuk Kecepatan Motor DC?", "id": "Persamaan Diferensial Biasa Linear Orde Pertama." },
  { "en": "Apa Persamaan Diferensial Untuk Arus Motor DC?", "id": "Persamaan Diferensial Biasa Linear Orde Pertama." },
  { "en": "Apa Itu Konstanta Elektromekanis Motor?", "id": "Menghubungkan Tegangan Dengan Kecepatan Dan Torsi." },
  { "en": "Persamaan Apa Yang Mendeskripsikan Distribusi Panas?", "id": "Persamaan Panas Yang Merupakan Persamaan Difusi." },
  { "en": "Apa Peran Konduktivitas Termal Dalam Persamaan Panas?", "id": "Menentukan Seberapa Cepat Panas Dapat Mengalir." },
  { "en": "Apa Itu Resistansi Termal Dalam Elektronika?", "id": "Ukuran Hambatan Terhadap Aliran Panas." },
  { "en": "Apa Analog Listrik Dari Aliran Panas?", "id": "Aliran Arus Listrik Dalam Suatu Rangkaian." },
  { "en": "Apa Analog Listrik Dari Perbedaan Suhu?", "id": "Perbedaan Tegangan Atau Beda Potensial." },
  { "en": "Apa Itu Kalkulus Fraksional?", "id": "Generalisasi Operasi Turunan Dan Integral." },
  { "en": "Apa Aplikasi Kalkulus Fraksional Di Elektro?", "id": "Memodelkan Kapasitor Super Dan Sistem Kompleks." },
  { "en": "Apa Itu Persamaan Diferensial Stokastik Itô?", "id": "Persamaan Diferensial Dengan Komponen Derau Acak." },
  { "en": "Apa Peran Satuan Imajiner 'j' Dalam Analisis AC?", "id": "Merepresentasikan Pergeseran Fasa Sembilan Puluh Derajat." },
  { "en": "Mengapa Eksponensial Kompleks (e^jωt) Digunakan?", "id": "Memudahkan Manipulasi Aljabar Dibanding Sinus Cosinus." },
  { "en": "Apa Itu Ruang Vektor Dual?", "id": "Ruang Semua Fungsional Linear Pada Ruang Vektor." },
  { "en": "Apa Itu Tensor?", "id": "Objek Geometris Generalisasi Skalar Dan Vektor." },
  { "en": "Di Mana Tensor Digunakan Dalam Elektro?", "id": "Permitivitas Anisotropik Dan Permeabilitas." },
  { "en": "Apa Itu Permitivitas Anisotropik?", "id": "Permitivitas Bervariasi Tergantung Arah Medan Listrik." },
  { "en": "Apa Itu Prinsip Variasional?", "id": "Metode Formulasi Ulang Hukum Fisika." },
  { "en": "Apa Itu Lagrangian Dalam Mekanika?", "id": "Fungsi Skalar Energi Kinetik Dikurangi Potensial." },
  { "en": "Apa Itu Aksi (Action) Dalam Fisika?", "id": "Integral Lagrangian Terhadap Waktu." },
  { "en": "Apa Itu Prinsip Aksi Terkecil?", "id": "Lintasan Sebenarnya Meminimalkan Nilai Aksi." },
  { "en": "Apa Itu Simetri Gauge Dalam Elektromagnetisme?", "id": "Invarian Persamaan Maxwell Terhadap Transformasi Potensial." },
  { "en": "Apa Itu Invarian Lorentz?", "id": "Hukum Fisika Tetap Sama Semua Kerangka Inersia." },
  { "en": "Apa Itu Transformasi Fourier Cepat (FFT)?", "id": "Algoritma Efisien Menghitung Transformasi Fourier Diskrit." },
  { "en": "Apa Kompleksitas Komputasi Algoritma FFT?", "id": "N Dikalikan Log N (N log N)." },
  { "en": "Apa Itu Jendela (Windowing) Dalam Analisis Spektral?", "id": "Mengalikan Sinyal Untuk Mengurangi Kebocoran Spektral." },
  { "en": "Apa Contoh Fungsi Jendela?", "id": "Jendela Hamming, Hanning, Atau Blackman." },
  { "en": "Apa Itu Zero-Padding Dalam FFT?", "id": "Menambahkan Sampel Nol Untuk Meningkatkan Resolusi." },
  { "en": "Apa Itu Teorema Green?", "id": "Menghubungkan Integral Garis Dan Integral Luas." },
  { "en": "Apa Itu Teorema Stokes?", "id": "Menghubungkan Integral Permukaan Dari Curl." },
  { "en": "Apa Itu Teorema Divergensi (Gauss)?", "id": "Menghubungkan Fluks Permukaan Dengan Integral Volume." },
  { "en": "Apa Itu Persamaan Kontinuitas Muatan?", "id": "Menyatakan Bahwa Muatan Listrik Bersifat Kekal." },
  { "en": "Apa Hubungan Persamaan Kontinuitas Dan Persamaan Maxwell?", "id": "Dapat Diturunkan Langsung Dari Persamaan Maxwell." },
  { "en": "Apa Itu Vektor Poynting?", "id": "Menunjukkan Arah Dan Besaran Transfer Energi." },
  { "en": "Apa Satuan Dari Vektor Poynting?", "id": "Daya Per Satuan Luas (Watt/m²)." },
  { "en": "Apa Itu Teorema Poynting?", "id": "Menyatakan Hukum Konservasi Energi Medan Elektromagnetik." },
  { "en": "Apa Itu Tekanan Radiasi?", "id": "Tekanan Yang Diberikan Gelombang Elektromagnetik." },
  { "en": "Apa Itu Diagram Fasor?", "id": "Representasi Vektor Besaran Sinusoidal." },
  { "en": "Apa Yang Direpresentasikan Panjang Vektor Fasor?", "id": "Amplitudo Atau Nilai RMS Dari Sinyal." },
  { "en": "Apa Yang Direpresentasikan Sudut Vektor Fasor?", "id": "Sudut Fasa Sinyal Terhadap Referensi." },
  { "en": "Apa Keuntungan Menggunakan Diagram Fasor?", "id": "Mengubah Penjumlahan Sinusoida Menjadi Penjumlahan Vektor." },
  { "en": "Apa Itu Daya Kompleks?", "id": "Besaran Kompleks Mengandung Daya Aktif Reaktif." },
  { "en": "Apa Bagian Riil Dari Daya Kompleks?", "id": "Daya Aktif Atau Daya Rata-Rata (P)." },
  { "en": "Apa Bagian Imajiner Dari Daya Kompleks?", "id": "Daya Reaktif (Q)." },
  { "en": "Apa Satuan Daya Aktif?", "id": "Watt (W)." },
  { "en": "Apa Satuan Daya Reaktif?", "id": "Volt-Ampere Reactive (VAR)." },
  { "en": "Apa Itu Daya Semu (Apparent Power)?", "id": "Magnitudo Dari Vektor Daya Kompleks." },
  { "en": "Apa Satuan Daya Semu?", "id": "Volt-Ampere (VA)." },
  { "en": "Apa Itu Faktor Daya (Power Factor)?", "id": "Rasio Daya Aktif Terhadap Daya Semu." },
  { "en": "Apa Nilai Faktor Daya Ideal?", "id": "Satu (1), Menunjukkan Tidak Ada Daya Reaktif." },
  { "en": "Apa Itu Koreksi Faktor Daya?", "id": "Menambahkan Komponen Reaktif Untuk Mengompensasi." },
  { "en": "Mengapa Koreksi Faktor Daya Penting?", "id": "Mengurangi Rugi-Rugi Daya Pada Saluran Transmisi." },
  { "en": "Komponen Apa Yang Menghasilkan Daya Reaktif?", "id": "Induktor Dan Kapasitor Menyerap Menyuplai." },
  { "en": "Apa Itu Segitiga Daya?", "id": "Representasi Grafis Hubungan P, Q, S." },
  { "en": "Apa Itu Sistem Tiga Fasa?", "id": "Sistem Kelistrikan Menggunakan Tiga Sumber AC." },
  { "en": "Berapa Perbedaan Fasa Antar Tegangan?", "id": "Seratus Dua Puluh Derajat (120°)." },
  { "en": "Apa Keuntungan Sistem Tiga Fasa?", "id": "Lebih Efisien Dalam Transmisi Daya." },
  { "en": "Apa Itu Hubungan Bintang (Wye/Star)?", "id": "Salah Satu Ujung Terhubung Ke Titik Netral." },
  { "en": "Apa Itu Hubungan Delta?", "id": "Ujung-Ujung Terhubung Membentuk Loop Tertutup." },
  { "en": "Apa Itu Tegangan Fasa?", "id": "Tegangan Antara Satu Fasa Dan Titik Netral." },
  { "en": "Apa Itu Tegangan Jala-Jala (Line Voltage)?", "id": "Tegangan Antara Dua Fasa Yang Berbeda." },
  { "en": "Apa Hubungan Tegangan Pada Hubungan Bintang?", "id": "Tegangan Jala-Jala Akar Tiga Tegangan Fasa." },
  { "en": "Apa Hubungan Arus Pada Hubungan Delta?", "id": "Arus Jala-Jala Akar Tiga Arus Fasa." },
  { "en": "Apa Itu Transformator atau Trafo?", "id": "Perangkat Untuk Mengubah Level Tegangan AC." },
  { "en": "Apa Prinsip Kerja Transformator?", "id": "Induksi Elektromagnetik Antara Dua Kumparan." },
  { "en": "Apa Itu Transformator Ideal?", "id": "Transformator Tanpa Adanya Rugi-Rugi Energi." },
  { "en": "Apa Persamaan Dasar Transformator Ideal?", "id": "Rasio Tegangan Sebanding Dengan Rasio Lilitan." },
  { "en": "Apa Itu Rugi Tembaga (Copper Loss)?", "id": "Disipasi Daya Akibat Resistansi Pada Kumparan." },
  { "en": "Apa Itu Rugi Inti (Core Loss)?", "id": "Rugi Akibat Histeresis Dan Arus Eddy." },
  { "en": "Apa Itu Arus Eddy (Eddy Current)?", "id": "Arus Sirkulasi Yang Diinduksi Dalam Inti." },
  { "en": "Bagaimana Cara Mengurangi Arus Eddy?", "id": "Menggunakan Inti Besi Berlaminasi (Berlapis)." },
  { "en": "Apa Itu Histeresis Magnetik?", "id": "Keterlambatan Magnetisasi Terhadap Medan Magnet Luar." },
  { "en": "Apa Itu Rangkaian Ekuivalen Transformator?", "id": "Model Rangkaian Listrik Merepresentasikan Trafo Nyata." },
  { "en": "Apa Model Persamaan Diferensial Rata-Rata Konverter Buck?", "id": "Sistem Persamaan Diferensial Linear Waktu Invarian." },
  { "en": "Apa Fungsi Utama Konverter Buck (Step-Down)?", "id": "Menurunkan Level Tegangan DC Rata-Rata." },
  { "en": "Apa Fungsi Utama Konverter Boost (Step-Up)?", "id": "Menaikkan Level Tegangan DC Rata-Rata." },
  { "en": "Apa Fungsi Konverter Buck-Boost?", "id": "Dapat Menaikkan Atau Menurunkan Tegangan DC." },
  { "en": "Apa Itu Riak Tegangan (Voltage Ripple)?", "id": "Variasi Periodik Kecil Pada Tegangan DC." },
  { "en": "Apa Penyebab Riak Tegangan Pada Konverter?", "id": "Proses Pengisian Dan Pengosongan Kapasitor." },
  { "en": "Apa Itu Riak Arus (Current Ripple)?", "id": "Variasi Periodik Kecil Pada Arus Induktor." },
  { "en": "Apa Itu Mode Konduksi Kontinu (CCM)?", "id": "Arus Induktor Tidak Pernah Mencapai Nol." },
  { "en": "Apa Itu Mode Konduksi Diskontinu (DCM)?", "id": "Arus Induktor Mencapai Nol Selama Periode." },
  { "en": "Apa Itu Siklus Kerja (Duty Cycle)?", "id": "Rasio Waktu 'On' Saklar Terhadap Periode." },
  { "en": "Bagaimana Siklus Kerja Mengontrol Tegangan Output Buck?", "id": "Tegangan Output Proposional Dengan Siklus Kerja." },
  { "en": "Apa Itu Pulse Width Modulation (PWM)?", "id": "Teknik Mengubah Lebar Pulsa Sinyal." },
  { "en": "Persamaan Apa Yang Memodelkan Potensial Aksi Saraf?", "id": "Model Hodgkin-Huxley Yang Merupakan Empat ODE." },
  { "en": "Apa Yang Dideskripsikan Oleh Model Hodgkin-Huxley?", "id": "Aliran Ion Melintasi Membran Sel Saraf." },
  { "en": "Apa Itu Persamaan Kabel (Cable Equation)?", "id": "Persamaan Diferensial Parsial Memodelkan Potensial Neuron." },
  { "en": "Apa Kerangka Acuan Untuk Analisis Motor Induksi?", "id": "Kerangka Acuan dq0 Yang Berputar Sinkron." },
  { "en": "Apa Manfaat Transformasi dq0?", "id": "Mengubah Besaran AC Menjadi Besaran DC." },
  { "en": "Apa Itu Slip Pada Motor Induksi?", "id": "Perbedaan Relatif Antara Kecepatan Rotor Sinkron." },
  { "en": "Bagaimana Persamaan Diferensial Torsi Motor Induksi?", "id": "Persamaan Non-Linear Terkait Arus Dan Slip." },
  { "en": "Apa Itu Medan Magnet Berputar?", "id": "Medan Magnet Dengan Magnitudo Konstan Berputar." },
  { "en": "Bagaimana Medan Magnet Berputar Dihasilkan?", "id": "Oleh Belitan Stator Tiga Fasa." },
  { "en": "Apa Itu Transformasi Bilinear Dalam Desain Filter?", "id": "Metode Mengubah Filter Analog Ke Digital." },
  { "en": "Apa Masalah Utama Transformasi Bilinear?", "id": "Penyimpangan Frekuensi Atau Frequency Warping." },
  { "en": "Apa Itu Metode Invariansi Impuls?", "id": "Metode Desain Filter Digital Lainnya." },
  { "en": "Apa Prinsip Metode Invariansi Impuls?", "id": "Membuat Respon Impuls Digital Menyamai Analog." },
  { "en": "Apa Yang Dipelajari Dalam Magnetohydrodynamics (MHD)?", "id": "Dinamika Fluida Yang Konduktif Secara Elektrik." },
  { "en": "Persamaan Apa Yang Digabungkan Dalam MHD?", "id": "Persamaan Maxwell Dan Persamaan Navier-Stokes." },
  { "en": "Apa Itu Angka Reynolds Magnetik?", "id": "Rasio Adveksi Medan Magnet Terhadap Difusi." },
  { "en": "Apa Itu Teorema Alfven?", "id": "Garis Medan Magnet Bergerak Bersama Fluida." },
  { "en": "Apa Itu Eksponen Lyapunov?", "id": "Ukuran Laju Divergensi Trajektori Sistem Dinamis." },
  { "en": "Apa Arti Eksponen Lyapunov Positif?", "id": "Sistem Menunjukkan Perilaku Chaotic Atau Kacau." },
  { "en": "Apa Itu Bentuk Normal Jordan?", "id": "Representasi Matriks Dalam Bentuk Blok Jordan." },
  { "en": "Kapan Bentuk Normal Jordan Digunakan?", "id": "Ketika Matriks Tidak Dapat Didigonalisasi." },
  { "en": "Apa Itu Vektor Eigen Umum?", "id": "Vektor Terkait Dengan Blok Jordan." },
  { "en": "Apa Itu Kontrol Mode Geser (Sliding Mode Control)?", "id": "Jenis Kontrol Non-Linear Yang Sangat Kuat." },
  { "en": "Apa Itu Permukaan Geser (Sliding Surface)?", "id": "Permukaan Di Ruang Keadaan." },
  { "en": "Apa Fenomena Yang Tidak Diinginkan Dalam SMC?", "id": "Fenomena Chattering Atau Getaran Frekuensi Tinggi." },
  { "en": "Apa Itu Model Predictive Control (MPC)?", "id": "Kontroler Menggunakan Model Untuk Memprediksi Masa Depan." },
  { "en": "Apa Yang Dioptimalkan Oleh MPC?", "id": "Sinyal Kontrol Selama Horizon Prediksi." },
  { "en": "Apa Itu Entropi Diferensial?", "id": "Ukuran Ketidakpastian Untuk Variabel Acak Kontinu." },
  { "en": "Apa Itu Kapasitas Kanal Shannon-Hartley?", "id": "Batas Atas Laju Informasi Tanpa Error." },
  { "en": "Kapasitas Kanal Tergantung Pada Apa?", "id": "Bandwidth Dan Rasio Sinyal Terhadap Derau." },
  { "en": "Apa Itu Rangkaian Phase-Locked Loop (PLL)?", "id": "Sistem Kontrol Umpan Balik Sinkronisasi Sinyal." },
  { "en": "Apa Persamaan Diferensial Yang Mengatur PLL?", "id": "Persamaan Diferensial Non-Linear Orde Kedua." },
  { "en": "Apa Itu Detektor Fasa?", "id": "Komponen Yang Menghasilkan Sinyal Error Fasa." },
  { "en": "Apa Itu Voltage-Controlled Oscillator (VCO)?", "id": "Osilator Yang Frekuensinya Dikontrol Oleh Tegangan." },
  { "en": "Apa Itu Rentang Tangkap (Capture Range) PLL?", "id": "Rentang Frekuensi Di Mana PLL Mengunci." },
  { "en": "Apa Itu Rentang Kunci (Lock Range) PLL?", "id": "Rentang Frekuensi Di Mana PLL Tetap Terkunci." },
  { "en": "Apa Itu Persamaan Diferensial Van der Waals?", "id": "Model Gas Nyata Memperhitungkan Volume Interaksi." },
  { "en": "Apa Itu Efek Josephson?", "id": "Fenomena Arus Superkonduktor Melintasi Sambungan." },
  { "en": "Persamaan Apa Yang Mengatur Efek Josephson?", "id": "Dua Persamaan Diferensial Sederhana Terkait Fasa." },
  { "en": "Apa Itu Superkonduktor?", "id": "Material Dengan Resistansi Listrik Nol." },
  { "en": "Apa Itu Kuantisasi Fluks Magnetik?", "id": "Fluks Magnetik Melalui Cincin Superkonduktor Terkuantisasi." },
  { "en": "Apa Itu SQUID?", "id": "Superconducting Quantum Interference Device." },
  { "en": "Apa Fungsi SQUID?", "id": "Sensor Sangat Sensitif Untuk Mengukur Medan Magnet." },
  { "en": "Apa Itu Teori BCS?", "id": "Teori Mikroskopis Yang Menjelaskan Superkonduktivitas." },
  { "en": "Apa Itu Pasangan Cooper?", "id": "Pasangan Elektron Yang Memediasi Superkonduktivitas." },
  { "en": "Apa Itu Teori Ginzburg-Landau?", "id": "Teori Fenomenologis Yang Mendeskripsikan Superkonduktor." },
  { "en": "Apa Itu Parameter Orde Dalam Teori Ginzburg-Landau?", "id": "Fungsi Gelombang Kompleks Mendeskripsikan Kerapatan Pasangan." },
  { "en": "Apa Itu Efek Hall Kuantum?", "id": "Kuantisasi Resistansi Hall Pada Suhu Rendah." },
  { "en": "Apa Itu Giroskop Serat Optik?", "id": "Sensor Rotasi Menggunakan Prinsip Efek Sagnac." },
  { "en": "Apa Itu Efek Sagnac?", "id": "Perbedaan Waktu Tempuh Cahaya Berlawanan Arah." },
  { "en": "Apa Itu Efek Kerr?", "id": "Perubahan Indeks Bias Akibat Medan Listrik." },
  { "en": "Apa Itu Efek Pockels?", "id": "Efek Kerr Yang Proposional Dengan Medan Listrik." },
  { "en": "Apa Itu Modulator Elektro-Optik?", "id": "Perangkat Mengubah Sifat Cahaya Dengan Medan Listrik." },
  { "en": "Apa Itu Persamaan Diferensial Parametrik?", "id": "Persamaan Di Mana Koefisien Bergantung Parameter." },
  { "en": "Apa Itu Osilator Parametrik?", "id": "Osilator Harmonik Di Mana Parameter Divariasikan." },
  { "en": "Apa Itu Konversi Turun Parametrik Spontan?", "id": "Proses Optik Kuantum Menghasilkan Pasangan Foton." },
  { "en": "Apa Itu Foton Terjerat (Entangled Photons)?", "id": "Pasangan Foton Yang Keadaannya Saling Terkait." },
  { "en": "Apa Itu Teorema Bell?", "id": "Menunjukkan Mekanika Kuantum Tidak Sesuai Realisme Lokal." },
  { "en": "Apa Itu Komputasi Kuantum?", "id": "Komputasi Menggunakan Fenomena Mekanika Kuantum." },
  { "en": "Apa Itu Qubit?", "id": "Unit Dasar Informasi Kuantum." },
  { "en": "Apa Itu Superposisi Kuantum?", "id": "Kemampuan Qubit Berada Dalam Kombinasi Keadaan." },
  { "en": "Apa Itu Keterjeratan Kuantum (Quantum Entanglement)?", "id": "Korelasi Kuat Antara Beberapa Qubit." },
  { "en": "Apa Itu Algoritma Shor?", "id": "Algoritma Kuantum Untuk Faktorisasi Bilangan." },
  { "en": "Apa Itu Algoritma Grover?", "id": "Algoritma Kuantum Untuk Pencarian Database." },
  { "en": "Apa Itu Dekohorensi Kuantum?", "id": "Hilangnya Sifat Kuantum Akibat Interaksi Lingkungan." },
  { "en": "Apa Persamaan Yang Mengatur Evolusi Sistem Kuantum?", "id": "Persamaan Schrödinger Atau Persamaan Liouville-von Neumann." },
  { "en": "Apa Itu Matriks Kepadatan (Density Matrix)?", "id": "Mendeskripsikan Keadaan Statistik Sistem Kuantum." },
  { "en": "Apa Itu Sistem Kuantum Terbuka?", "id": "Sistem Kuantum Yang Berinteraksi Dengan Lingkungannya." },
  { "en": "Apa Itu Persamaan Master Lindblad?", "id": "Persamaan Diferensial Menggambarkan Dinamika Sistem Terbuka." },
  { "en": "Apa Itu Termodinamika Kuantum?", "id": "Studi Termodinamika Dalam Sistem Skala Kuantum." },
  { "en": "Apa Itu Efek Zeeman?", "id": "Pemisahan Garis Spektrum Akibat Medan Magnet." },
  { "en": "Apa Itu Efek Stark?", "id": "Pemisahan Garis Spektrum Akibat Medan Listrik." },
  { "en": "Apa Itu Teori Fungsional Kerapatan (DFT)?", "id": "Metode Komputasi Kuantum Untuk Sistem Multi-Elektron." },
  { "en": "Apa Persamaan Dasar DFT?", "id": "Persamaan Kohn-Sham Yang Mirip Schrödinger." },
  { "en": "Apa Itu Analisis Komponen Utama (PCA)?", "id": "Teknik Statistik Untuk Mereduksi Dimensi Data." },
  { "en": "Apa Hubungan PCA Dengan Eigenvalue?", "id": "Komponen Utama Adalah Eigenvector Matriks Kovariansi." },
  { "en": "Apa Itu Jaringan Saraf Tiruan (Artificial Neural Network)?", "id": "Model Komputasi Terinspirasi Dari Otak Biologis." },
  { "en": "Apa Itu Proses Aktivasi Dalam Jaringan Saraf?", "id": "Fungsi Non-Linear Yang Diterapkan Pada Output Neuron." },
  { "en": "Apa Itu Propagasi Balik (Backpropagation)?", "id": "Algoritma Melatih Jaringan Saraf Menggunakan Turunan." },
  { "en": "Apa Itu Jaringan Saraf Rekuren (RNN)?", "id": "Jaringan Saraf Dengan Koneksi Umpan Balik." },
  { "en": "Persamaan Diferensial Apa Yang Mirip RNN?", "id": "Sistem Persamaan Diferensial Biasa Berpasangan." },
  { "en": "Apa Itu Long Short-Term Memory (LSTM)?", "id": "Arsitektur RNN Khusus Untuk Mempelajari Dependensi Jangka Panjang." },
  { "en": "Apa Itu Fisika Statistik?", "id": "Cabang Fisika Menggunakan Probabilitas Untuk Sistem Makroskopik." },
  { "en": "Apa Itu Ansambel Statistik?", "id": "Kumpulan Besar Salinan Sistem Yang Serupa." },
  { "en": "Apa Itu Persamaan Boltzmann?", "id": "Persamaan Diferensial Parsial Mendeskripsikan Gas." },
  { "en": "Persamaan Apa Yang Mendeskripsikan Dinamika Magnetisasi?", "id": "Persamaan Landau-Lifshitz-Gilbert (LLG)." },
  { "en": "Apa Saja Komponen Dalam Persamaan LLG?", "id": "Suku Presesi Dan Suku Redaman Magnetik." },
  { "en": "Apa Itu Presesi Larmor?", "id": "Gerak Presesi Momen Magnetik Mengelilingi Medan." },
  { "en": "Apa Itu Spintronik?", "id": "Elektronik Yang Memanfaatkan Sifat Spin Elektron." },
  { "en": "Apa Itu Efek Giant Magnetoresistance (GMR)?", "id": "Perubahan Resistansi Drastis Akibat Medan Magnet." },
  { "en": "Perangkat Apa Yang Menggunakan Efek GMR?", "id": "Hard Disk Drive (HDD) Read Heads." },
  { "en": "Apa Itu Analisis Simpul Termodifikasi (Modified Nodal Analysis)?", "id": "Metode Sistematis Membentuk Persamaan Rangkaian." },
  { "en": "Apa Hasil Dari Analisis Simpul Termodifikasi?", "id": "Sistem Persamaan Diferensial Aljabar (DAE)." },
  { "en": "Apa Itu Teorema Tellegen?", "id": "Jumlah Daya Sesaat Semua Komponen Nol." },
  { "en": "Apa Konsekuensi Dari Teorema Tellegen?", "id": "Menyatakan Konservasi Daya Dalam Rangkaian Listrik." },
  { "en": "Apa Itu Teorema Resiprositas?", "id": "Posisi Sumber Tegangan Dan Amperemeter Ditukar." },
  { "en": "Apa Itu Graf Rangkaian?", "id": "Representasi Topologi Rangkaian Dengan Simpul Cabang." },
  { "en": "Apa Itu Pohon (Tree) Dalam Graf Rangkaian?", "id": "Subgraph Terhubung Tanpa Adanya Loop Tertutup." },
  { "en": "Apa Itu Cut-Set Dalam Graf Rangkaian?", "id": "Set Cabang Yang Memisahkan Graf." },
  { "en": "Hukum Apa Yang Terkait Dengan Cut-Set?", "id": "Hukum Arus Kirchhoff (KCL)." },
  { "en": "Apa Persamaan Yang Mendeskripsikan Gelombang Suara?", "id": "Persamaan Gelombang Akustik." },
  { "en": "Apa Itu Transduser Elektro-Akustik?", "id": "Perangkat Mengubah Energi Listrik Menjadi Suara." },
  { "en": "Apa Contoh Transduser Elektro-Akustik?", "id": "Loudspeaker, Mikrofon, Dan Headphone." },
  { "en": "Apa Itu Efek Piezoelektrik?", "id": "Material Menghasilkan Tegangan Ketika Ditekan." },
  { "en": "Apa Persamaan Yang Mengatur Efek Piezoelektrik?", "id": "Sepasang Persamaan Diferensial Terkait Medan." },
  { "en": "Bagaimana Persamaan Maxwell Ditulis Dalam Bentuk Kovarian?", "id": "Menggunakan Tensor Medan Elektromagnetik Fμν." },
  { "en": "Apa Itu Tensor Medan Elektromagnetik?", "id": "Tensor Peringkat Dua Menggabungkan Medan E Dan B." },
  { "en": "Apa Itu Empat-Arus (Four-Current)?", "id": "Empat-Vektor Menggabungkan Kerapatan Muatan Arus." },
  { "en": "Bagaimana Hukum Gauss Dan Ampere Dalam Bentuk Kovarian?", "id": "Satu Persamaan Diferensial Parsial Menggunakan Tensor." },
  { "en": "Bagaimana Hukum Faraday Dan Monopol Dalam Bentuk Kovarian?", "id": "Satu Persamaan Diferensial Parsial Identitas Bianchi." },
  { "en": "Apa Itu Transformasi Lorentz?", "id": "Transformasi Koordinat Antar Kerangka Acuan Inersia." },
  { "en": "Bagaimana Medan E Dan B Bertransformasi?", "id": "Medan E Dan B Bercampur Satu Sama Lain." },
  { "en": "Apa Konsekuensi Relativistik Dari Elektromagnetisme?", "id": "Medan Magnet Adalah Efek Relativistik." },
  { "en": "Bagaimana Komunikasi Berbasis Chaos (Chaotic Communication) Bekerja?", "id": "Sinkronisasi Dua Sistem Chaotic Untuk Komunikasi." },
  { "en": "Mengapa Komunikasi Berbasis Chaos Dianggap Aman?", "id": "Sinyal Terlihat Seperti Derau Acak." },
  { "en": "Apa Itu Atractor Lorenz?", "id": "Struktur Chaotic Yang Muncul Dari Tiga ODE." },
  { "en": "Prinsip Fisika Apa Yang Terkandung Dalam Linearitas ODE?", "id": "Prinsip Superposisi Untuk Sebab Dan Akibat." },
  { "en": "Apa Implikasi Fisik Dari Solusi Kompleks?", "id": "Merepresentasikan Amplitudo Dan Fasa Gelombang." },
  { "en": "Apa Implikasi Fisik Dari Nilai Eigen?", "id": "Frekuensi Natural Atau Mode Respon Sistem." },
  { "en": "Apa Implikasi Fisik Dari Vektor Eigen?", "id": "Bentuk Atau Pola Dari Setiap Mode." },
  { "en": "Apa Implikasi Fisik Dari Wronskian Tak Nol?", "id": "Solusi-Solusi Bebas Linear Merepresentasikan Mode Berbeda." },
  { "en": "Apa Implikasi Fisik Dari Persamaan Difusi?", "id": "Proses Ireversibel Menuju Kesetimbangan." },
  { "en": "Apa Implikasi Fisik Dari Persamaan Gelombang?", "id": "Proses Reversibel Propagasi Energi." },
  { "en": "Bagaimana Persamaan Maxwell Di Ruang Waktu Melengkung?", "id": "Turunan Parsial Digantikan Oleh Turunan Kovarian." },
  { "en": "Apa Itu Lensa Gravitasi (Gravitational Lensing)?", "id": "Pembelokan Cahaya Akibat Kelengkungan Ruang Waktu." },
  { "en": "Apa Itu Radiasi Hawking?", "id": "Radiasi Termal Yang Dipancarkan Oleh Lubang Hitam." },
  { "en": "Apa Itu Teori Medan Kuantum (Quantum Field Theory)?", "id": "Kerangka Teoritis Menggabungkan Medan Klasik Kuantum." },
  { "en": "Apa Itu Elektrodinamika Kuantum (Quantum Electrodynamics - QED)?", "id": "Teori Medan Kuantum Untuk Interaksi Elektromagnetik." },
  { "en": "Apa Partikel Pembawa Gaya Elektromagnetik?", "id": "Foton Adalah Kuantum Dari Medan Elektromagnetik." },
  { "en": "Apa Itu Diagram Feynman?", "id": "Representasi Grafis Interaksi Partikel." },
  { "en": "Apa Itu Normalisasi Ulang (Renormalization)?", "id": "Teknik Menangani Ketakhinggaan Dalam Teori Medan Kuantum." },
  { "en": "Apa Itu Efek Casimir?", "id": "Gaya Tarik Antara Dua Pelat Konduktor." },
  { "en": "Apa Penyebab Efek Casimir?", "id": "Fluktuasi Kuantum Dari Medan Elektromagnetik Vakum." },
  { "en": "Apa Itu Batas Greisen-Zatsepin-Kuzmin (GZK)?", "id": "Batas Atas Energi Sinar Kosmik." },
  { "en": "Apa Itu Teori Yang (Yang-Mills)?", "id": "Generalisasi Teori Maxwell Untuk Gaya Lain." },
  { "en": "Apa Itu Model Standar Fisika Partikel?", "id": "Teori Yang Mendeskripsikan Partikel Gaya Fundamental." },
  { "en": "Apa Itu Persamaan Dirac?", "id": "Persamaan Gelombang Relativistik Untuk Partikel Spin-1/2." },
  { "en": "Apa Yang Diprediksi Oleh Persamaan Dirac?", "id": "Keberadaan Antimateri (Positron)." },
  { "en": "Apa Itu Persamaan Klein-Gordon?", "id": "Versi Relativistik Dari Persamaan Schrödinger." },
  { "en": "Apa Itu Efek Aharonov-Bohm?", "id": "Partikel Bermuatan Dipengaruhi Potensial Di Daerah Nol." },
  { "en": "Apa Itu Fasa Berry (Berry Phase)?", "id": "Fasa Geometris Yang Diperoleh Sistem Kuantum." },
  { "en": "Apa Itu Monopol Magnetik?", "id": "Partikel Hipotetis Dengan Muatan Magnetik Tunggal." },
  { "en": "Apa Implikasi Keberadaan Monopol Magnetik?", "id": "Menjelaskan Kuantisasi Muatan Listrik." },
  { "en": "Apa Itu Persamaan London?", "id": "Persamaan Fenomenologis Mendeskripsikan Superkonduktor." },
  { "en": "Apa Itu Kedalaman Penetrasi London?", "id": "Jarak Medan Magnet Menembus Superkonduktor." },
  { "en": "Apa Itu Teori Fungsional Kerapatan Waktu-Dependen (TDDFT)?", "id": "Metode Menganalisis Respon Elektronik Terhadap Medan." },
  { "en": "Apa Itu Jaringan Saraf Konvolusional (CNN)?", "id": "Jenis Jaringan Saraf Untuk Pemrosesan Gambar." },
  { "en": "Apa Operasi Kunci Dalam CNN?", "id": "Operasi Konvolusi Yang Mirip Integral Konvolusi." },
  { "en": "Apa Itu Persamaan Diferensial Parsial Eliptik?", "id": "Mendeskripsikan Sistem Dalam Keadaan Setimbang (Steady-State)." },
  { "en": "Apa Contoh Persamaan Eliptik?", "id": "Persamaan Laplace Dan Persamaan Poisson." },
  { "en": "Apa Itu Persamaan Diferensial Parsial Parabolik?", "id": "Mendeskripsikan Proses Evolusi Waktu Yang Ireversibel." },
  { "en": "Apa Contoh Persamaan Parabolik?", "id": "Persamaan Panas Dan Persamaan Difusi." },
  { "en": "Apa Itu Persamaan Diferensial Parsial Hiperbolik?", "id": "Mendeskripsikan Fenomena Perambatan Gelombang." },
  { "en": "Apa Contoh Persamaan Hiperbolik?", "id": "Persamaan Gelombang Dan Persamaan Telegrafer." },
  { "en": "Apa Itu Karakteristik Persamaan Diferensial Parsial?", "id": "Kurva Di Mana Solusi Dapat Singular." },
  { "en": "Apa Itu Kondisi Well-Posed?", "id": "Solusi Ada, Unik, Dan Stabil." },
  { "en": "Apa Itu Analisis Fourier Spasial?", "id": "Menguraikan Fungsi Spasial Menjadi Gelombang Bidang." },
  { "en": "Apa Itu Vektor Gelombang (k-vector)?", "id": "Vektor Yang Menunjukkan Arah Propagasi Gelombang." },
  { "en": "Apa Itu Ruang Resiprokal (k-space)?", "id": "Ruang Abstrak Di Mana Vektor Gelombang Berada." },
  { "en": "Apa Itu Zona Brillouin?", "id": "Sel Unit Primitif Dalam Ruang Resiprokal." },
  { "en": "Apa Kegunaan Zona Brillouin?", "id": "Menganalisis Perambatan Gelombang Dalam Struktur Periodik." },
  { "en": "Apa Itu Kristal Fotonik?", "id": "Struktur Periodik Yang Mempengaruhi Propagasi Cahaya." },
  { "en": "Apa Itu Celah Pita Fotonik (Photonic Band Gap)?", "id": "Rentang Frekuensi Cahaya Yang Dilarang." },
  { "en": "Persamaan Apa Yang Digunakan Untuk Menganalisis Kristal Fotonik?", "id": "Persamaan Maxwell Dalam Bentuk Masalah Eigenvalue." },
  { "en": "Apa Itu Metamaterial?", "id": "Material Buatan Dengan Sifat Elektromagnetik Unik." },
  { "en": "Apa Sifat Unik Metamaterial?", "id": "Dapat Memiliki Permitivitas Dan Permeabilitas Negatif." },
  { "en": "Apa Konsekuensi Dari Indeks Bias Negatif?", "id": "Cahaya Dibelokkan Ke Arah Yang Berlawanan." },
  { "en": "Apa Itu Lensa Sempurna (Perfect Lens)?", "id": "Lensa Hipotetis Dengan Resolusi Tak Terbatas." },
  { "en": "Apa Itu Transformasi Optik (Transformation Optics)?", "id": "Metode Mendesain Perangkat Elektromagnetik." },
  { "en": "Apa Aplikasi Dari Transformasi Optik?", "id": "Desain Jubah Gaib (Invisibility Cloak)." },
  { "en": "Apa Itu Efek Doppler Relativistik?", "id": "Perubahan Frekuensi Gelombang Akibat Gerak Relativistik." },
  { "en": "Apa Itu Aberasi Cahaya?", "id": "Perubahan Posisi Tampak Bintang Akibat Gerak." },
  { "en": "Apa Itu Resonator Celah Mikro (Microstrip Resonator)?", "id": "Struktur Resonansi Berbasis Saluran Transmisi Cetak." },
  { "en": "Apa Itu Resonator Rongga (Cavity Resonator)?", "id": "Rongga Konduktif Untuk Menyimpan Energi Elektromagnetik." },
  { "en": "Apa Aplikasi Resonator Rongga?", "id": "Filter Frekuensi Microwave Dan Osilator." },
  { "en": "Apa Itu Persamaan Integral Medan Listrik (EFIE)?", "id": "Formulasi Integral Untuk Masalah Radiasi." },
  { "en": "Apa Itu Persamaan Integral Medan Magnet (MFIE)?", "id": "Formulasi Integral Untuk Masalah Hamburan." },
  { "en": "Persamaan Apa Yang Mendeskripsikan Elektron Di Graphene?", "id": "Persamaan Dirac Untuk Fermion Tanpa Massa." },
  { "en": "Apa Bentuk Kurva Dispersi Energi Graphene?", "id": "Berbentuk Kerucut Linear Yang Disebut Kerucut Dirac." },
  { "en": "Apa Itu Fermion Dirac?", "id": "Partikel Yang Dideskripsikan Oleh Persamaan Dirac." },
  { "en": "Apa Sifat Unik Dari Topological Insulator?", "id": "Konduktif Di Permukaan Tetapi Insulator Di Dalam." },
  { "en": "Bagaimana Sifat Keadaan Permukaan (Surface States)?", "id": "Keadaan Permukaan Dilindungi Secara Topologis." },
  { "en": "Apa Artinya Dilindungi Secara Topologis?", "id": "Kuat Terhadap Gangguan Dan Ketidaksempurnaan Material." },
  { "en": "Apa Itu Model Jaynes-Cummings?", "id": "Model Interaksi Atom Dua-Tingkat Dengan Cahaya." },
  { "en": "Apa Aplikasi Model Jaynes-Cummings Di Elektro?", "id": "Sirkuit Quantum Electrodynamics (QED) Dengan Qubit." },
  { "en": "Apa Itu Osilasi Rabi?", "id": "Osilasi Populasi Periodik Antara Dua Keadaan." },
  { "en": "Apa Itu Strong Coupling Regime Di Sirkuit QED?", "id": "Interaksi Qubit-Resonator Lebih Cepat Dari Peluruhan." },
  { "en": "Apa Itu Material Girotropik?", "id": "Material Anisotropik Yang Dipengaruhi Medan Magnet." },
  { "en": "Apa Contoh Material Girotropik?", "id": "Ferit Dan Plasma Termagnetisasi." },
  { "en": "Apa Bentuk Tensor Permeabilitas Material Girotropik?", "id": "Tensor Non-Diagonal Yang Menyebabkan Efek Non-Resiprokal." },
  { "en": "Apa Itu Efek Faraday (Faraday Rotation)?", "id": "Rotasi Polarisasi Cahaya Dalam Material Girotropik." },
  { "en": "Apa Perangkat Yang Menggunakan Efek Faraday?", "id": "Isolator Faraday Dan Sirkulator Optik." },
  { "en": "Apa Itu Masalah Invers (Inverse Problem)?", "id": "Menentukan Penyebab Internal Dari Pengamatan Eksternal." },
  { "en": "Apa Contoh Masalah Invers Di Elektro?", "id": "Pencitraan Medis Seperti Tomografi Impedansi Listrik." },
  { "en": "Apa Itu Teori Distribusi (Distributions)?", "id": "Generalisasi Konsep Fungsi Dalam Matematika." },
  { "en": "Apa Contoh Distribusi Yang Paling Terkenal?", "id": "Fungsi Delta Dirac Adalah Sebuah Distribusi." },
  { "en": "Dalam Ruang Abstrak Apa Solusi ODE Berada?", "id": "Ruang Fungsi Seperti Ruang Hilbert Atau Banach." },
  { "en": "Apa Itu Operator Linear?", "id": "Pemetaan Yang Mempertahankan Penjumlahan Dan Perkalian Skalar." },
  { "en": "Apa Itu Operator Adjoint?", "id": "Generalisasi Transpos Konjugat Matriks Untuk Operator." },
  { "en": "Apa Itu Operator Self-Adjoint (Hermitian)?", "id": "Operator Yang Sama Dengan Adjoint-nya Sendiri." },
  { "en": "Apa Sifat Nilai Eigen Operator Hermitian?", "id": "Semua Nilai Eigennya Adalah Bilangan Riil." },
  { "en": "Apa Itu Spektrum Operator?", "id": "Himpunan Semua Nilai Eigen Dari Operator." },
  { "en": "Apa Itu Persamaan Diferensial Fungsional?", "id": "Turunan Bergantung Pada Nilai Fungsi Masa Lalu." },
  { "en": "Apa Itu Metode Integrasi Geometris?", "id": "Metode Numerik Yang Mempertahankan Sifat Geometris." },
  { "en": "Struktur Apa Yang Dipertahankan Integrator Simplektik?", "id": "Struktur Simplektik Dari Sistem Hamiltonian." },
  { "en": "Apa Manfaat Integrator Geometris?", "id": "Stabilitas Jangka Panjang Yang Lebih Baik." },
  { "en": "Apa Itu Termodinamika Stokastik?", "id": "Studi Termodinamika Untuk Sistem Fluktuatif Kecil." },
  { "en": "Apa Itu Produksi Entropi?", "id": "Ukuran Ireversibilitas Dan Disipasi Energi." },
  { "en": "Apa Itu Efek Fotovoltaik?", "id": "Pembangkitan Tegangan Dalam Material Akibat Cahaya." },
  { "en": "Perangkat Apa Yang Bekerja Berdasarkan Efek Fotovoltaik?", "id": "Sel Surya Atau Solar Cell." },
  { "en": "Apa Itu Efisiensi Konversi Daya?", "id": "Rasio Daya Listrik Output Terhadap Daya Cahaya." },
  { "en": "Apa Itu Persamaan Dioda Shockley?", "id": "Model Hubungan Arus-Tegangan (I-V) Dioda." },
  { "en": "Apa Itu Arus Saturasi Balik (Reverse Saturation)?", "id": "Arus Kecil Yang Mengalir Saat Dioda Dibias Mundur." },
  { "en": "Apa Itu Tegangan Tembus (Breakdown Voltage)?", "id": "Tegangan Mundur Maksimum Sebelum Dioda Rusak." },
  { "en": "Apa Itu Zener Breakdown?", "id": "Mekanisme Tembus Akibat Medan Listrik Tinggi." },
  { "en": "Apa Itu Avalanche Breakdown?", "id": "Mekanisme Tembus Akibat Ionisasi Tumbukan." },
  { "en": "Apa Fungsi Dioda Zener?", "id": "Stabilisator Tegangan Yang Bekerja Di Daerah Tembus." },
  { "en": "Apa Itu Light Emitting Diode (LED)?", "id": "Dioda Yang Memancarkan Cahaya Saat Dibias Maju." },
  { "en": "Apa Itu Rekombinasi Radiatif?", "id": "Elektron Dan Lubang Bergabung Memancarkan Foton." },
  { "en": "Apa Itu Fotodioda?", "id": "Dioda Yang Menghasilkan Arus Saat Terkena Cahaya." },
  { "en": "Apa Itu Efek Seebeck?", "id": "Tegangan Timbul Akibat Perbedaan Suhu." },
  { "en": "Apa Itu Termokopel?", "id": "Sensor Suhu Yang Bekerja Berdasarkan Efek Seebeck." },
  { "en": "Apa Itu Efek Peltier?", "id": "Transfer Panas Timbul Akibat Aliran Arus." },
  { "en": "Apa Aplikasi Efek Peltier?", "id": "Pendingin Termoelektrik Tanpa Bagian Bergerak." },
  { "en": "Apa Itu Efek Thomson?", "id": "Pembangkitan Panas Akibat Arus Dan Gradien Suhu." },
  { "en": "Apa Itu Angka Manfaat Termoelektrik (ZT)?", "id": "Ukuran Efisiensi Material Termoelektrik." },
  { "en": "Apa Itu Persamaan Diferensial Konveksi-Difusi?", "id": "Mendeskripsikan Transportasi Kuantitas Fisik." },
  { "en": "Apa Itu Angka Peclet?", "id": "Rasio Laju Transportasi Konveksi Terhadap Difusi." },
  { "en": "Apa Itu Persamaan Navier-Stokes?", "id": "Persamaan Diferensial Parsial Mendeskripsikan Aliran Fluida." },
  { "en": "Apa Itu Turbulensi?", "id": "Aliran Fluida Kacau Yang Ditandai Pusaran." },
  { "en": "Apa Itu Elektrolit?", "id": "Zat Yang Menghasilkan Larutan Konduktif Listrik." },
  { "en": "Apa Itu Persamaan Poisson-Boltzmann?", "id": "Mendeskripsikan Distribusi Ion Dalam Larutan Elektrolit." },
  { "en": "Apa Itu Lapisan Ganda Listrik (Electrical Double Layer)?", "id": "Struktur Yang Muncul Pada Antarmuka." },
  { "en": "Apa Itu Sel Bahan Bakar (Fuel Cell)?", "id": "Perangkat Mengubah Energi Kimia Menjadi Listrik." },
  { "en": "Apa Itu Baterai?", "id": "Perangkat Menyimpan Energi Kimia Untuk Listrik." },
  { "en": "Apa Itu Proses Interkalasi Dalam Baterai?", "id": "Penyisipan Reversibel Ion Ke Dalam Material Host." },
  { "en": "Apa Jenis Baterai Yang Paling Umum?", "id": "Baterai Lithium-Ion." },
  { "en": "Apa Itu Kapasitor Super (Ultracapacitor)?", "id": "Kapasitor Dengan Kepadatan Energi Sangat Tinggi." },
  { "en": "Bagaimana Kapasitor Super Menyimpan Energi?", "id": "Menggunakan Mekanisme Lapisan Ganda Listrik." },
  { "en": "Apa Itu Teori Graf?", "id": "Studi Matematika Tentang Graf Atau Jaringan." },
  { "en": "Apa Itu Matriks Adjasensi?", "id": "Matriks Merepresentasikan Koneksi Antar Simpul." },
  { "en": "Apa Itu Matriks Insidensi?", "id": "Matriks Menghubungkan Simpul Dengan Cabang." },
  { "en": "Apa Itu Matriks Laplacian Graf?", "id": "Ukuran Seberapa Berbeda Nilai Di Simpul." },
  { "en": "Apa Sifat Nilai Eigen Matriks Laplacian?", "id": "Nilai Eigen Terkecil Selalu Nol." },
  { "en": "Apa Itu Teori Perkulator?", "id": "Studi Tentang Jaringan Acak Dan Konektivitasnya." },
  { "en": "Apa Itu Ambang Perkulator?", "id": "Titik Kritis Di Mana Cluster Raksasa Muncul." },
  { "en": "Apa Itu Jaringan Dunia Kecil (Small-World Network)?", "id": "Jaringan Di Mana Jarak Antar Simpul Pendek." },
  { "en": "Apa Itu Jaringan Bebas Skala (Scale-Free Network)?", "id": "Jaringan Dengan Distribusi Derajat Hukum Pangkat." },
  { "en": "Apa Itu Teori Informasi Algoritmik?", "id": "Mendefinisikan Kompleksitas Suatu Objek." },
  { "en": "Apa Itu Kompleksitas Kolmogorov?", "id": "Panjang Program Komputer Terpendek Menghasilkan Objek." },
  { "en": "Apa Itu Teori Otomata?", "id": "Studi Mesin Abstrak Dan Masalah Komputasi." },
  { "en": "Apa Itu Finite Automaton (Mesin Keadaan Terhingga)?", "id": "Model Komputasi Dengan Jumlah Keadaan Terbatas." },
  { "en": "Apa Itu Mesin Turing?", "id": "Model Komputasi Universal Mendefinisikan Komputabilitas." },
  { "en": "Apa Itu Hipotesis Church-Turing?", "id": "Menyatakan Semua Model Komputasi Sama Kuatnya." },
  { "en": "Apa Itu Teorema Inkomplit Gödel?", "id": "Pernyataan Tentang Batas Sistem Formal." },
  { "en": "Apa Itu Fraktal?", "id": "Objek Geometris Yang Mirip Diri Sendiri." },
  { "en": "Apa Itu Dimensi Fraktal?", "id": "Ukuran Statistik Kompleksitas Fraktal." },
  { "en": "Apa Itu Himpunan Mandelbrot?", "id": "Fraktal Terkenal Dari Bidang Kompleks." },
  { "en": "Apa Itu Teori Bencana (Catastrophe Theory)?", "id": "Studi Bagaimana Perubahan Kecil Menyebabkan Perubahan Besar." },
  { "en": "Apa Itu Persamaan Diferensial Universal?", "id": "Satu Persamaan Diferensial Dapat Mengaproksimasi Lainnya." },
  { "en": "Apa Itu Teori Homotopi?", "id": "Studi Tentang Deformasi Kontinu Antar Bentuk." },
  { "en": "Apa Itu Grup Fundamental?", "id": "Grup Matematis Mendeskripsikan Loop Dalam Ruang." },
  { "en": "Apa Itu Homologi Dan Kohomologi?", "id": "Alat Mengukur Sifat Topologis Suatu Ruang." },
  { "en": "Apa Itu Geometri Diferensial?", "id": "Studi Geometri Menggunakan Alat Dari Kalkulus." },
  { "en": "Apa Itu Manifold?", "id": "Ruang Topologis Yang Secara Lokal Mirip Euclidean." },
  { "en": "Apa Itu Serat Bundel (Fibre Bundle)?", "id": "Konstruksi Matematis Penting Dalam Geometri Fisika." },
  { "en": "Apa Itu Koneksi (Connection) Dalam Geometri Diferensial?", "id": "Cara Untuk Mengangkut Vektor Sepanjang Kurva." },
  { "en": "Apa Itu Kelengkungan (Curvature)?", "id": "Ukuran Seberapa Jauh Manifold Dari Datar." },
  { "en": "Apa Itu Geodesik?", "id": "Jalur Terpendek Antara Dua Titik." },
  { "en": "Apa Itu Tensor Metrik?", "id": "Tensor Mendefinisikan Jarak Dan Sudut." },
  { "en": "Apa Itu Persamaan Medan Einstein?", "id": "Menghubungkan Geometri Ruang Waktu Dengan Materi." },
  { "en": "Persamaan Apa Yang Memodelkan Harga Opsi Saham?", "id": "Persamaan Black-Scholes Yang Merupakan PDE Parabolik." },
  { "en": "Apa Jenis Proses Stokastik Untuk Harga Saham?", "id": "Gerak Brown Geometris (Geometric Brownian Motion)." },
  { "en": "Apa Itu Volatilitas Implisit Dalam Model Black-Scholes?", "id": "Parameter Volatilitas Yang Membuat Harga Cocok." },
  { "en": "Apa Itu Persamaan Diferensial Parsial Stochastic (SPDE)?", "id": "PDE Yang Mengandung Suku Acak." },
  { "en": "Persamaan Apa Yang Memodelkan Dinamika Predator-Mangsa?", "id": "Sistem Persamaan Lotka-Volterra." },
  { "en": "Apa Perilaku Khas Solusi Lotka-Volterra?", "id": "Populasi Berosilasi Secara Periodik." },
  { "en": "Persamaan Apa Yang Memodelkan Penyebaran Epidemi?", "id": "Model SIR (Susceptible-Infected-Recovered)." },
  { "en": "Model SIR Adalah Jenis Persamaan Apa?", "id": "Sistem Persamaan Diferensial Biasa Non-Linear." },
  { "en": "Apa Itu Angka Reproduksi Dasar (R0)?", "id": "Jumlah Rata-Rata Infeksi Sekunder." },
  { "en": "Apa Arti R0 Lebih Besar Dari Satu?", "id": "Epidemi Akan Menyebar Dalam Populasi." },
  { "en": "Apa Itu Sistem Reaksi-Difusi?", "id": "Model Matematis Mendeskripsikan Transformasi Dan Transportasi." },
  { "en": "Apa Itu Pola Turing (Turing Pattern)?", "id": "Pola Spasial Stabil Dari Sistem Reaksi-Difusi." },
  { "en": "Apa Syarat Terbentuknya Pola Turing?", "id": "Koefisien Difusi Harus Sangat Berbeda." },
  { "en": "Apa Itu Reaksi Belousov-Zhabotinsky?", "id": "Reaksi Kimia Berosilasi Klasik." },
  { "en": "Apa Itu Grup Lie (Lie Group)?", "id": "Grup Yang Juga Merupakan Manifold Diferensiabel." },
  { "en": "Apa Itu Aljabar Lie (Lie Algebra)?", "id": "Ruang Vektor Terkait Dengan Grup Lie." },
  { "en": "Apa Hubungan Grup Lie Dengan Persamaan Diferensial?", "id": "Mendeskripsikan Simetri Kontinu Dari Persamaan Diferensial." },
  { "en": "Apa Itu Teorema Noether?", "id": "Menghubungkan Simetri Kontinu Dengan Hukum Konservasi." },
  { "en": "Simetri Apa Yang Menghasilkan Konservasi Energi?", "id": "Simetri Invariansi Waktu (Time-Invariance)." },
  { "en": "Simetri Apa Yang Menghasilkan Konservasi Momentum?", "id": "Simetri Invariansi Translasi Ruang." },
  { "en": "Apa Itu Solusi Lemah (Weak Solution) PDE?", "id": "Solusi Yang Memenuhi Persamaan Secara Integral." },
  { "en": "Apa Keuntungan Konsep Solusi Lemah?", "id": "Memungkinkan Solusi Yang Tidak Dapat Diturunkan." },
  { "en": "Apa Itu Ruang Sobolev?", "id": "Ruang Fungsi Dengan Turunan Lemah." },
  { "en": "Apa Itu Teorema Lax-Milgram?", "id": "Menjamin Keberadaan Solusi Lemah." },
  { "en": "Apa Itu Atractor Aneh (Strange Attractor)?", "id": "Atractor Yang Memiliki Struktur Fraktal." },
  { "en": "Apa Sifat Sistem Dengan Atractor Aneh?", "id": "Sistem Menunjukkan Perilaku Chaotic." },
  { "en": "Apa Itu Basin of Attraction?", "id": "Himpunan Kondisi Awal Menuju Atractor Sama." },
  { "en": "Apa Itu Bifurkasi Saddle-Node?", "id": "Dua Titik Ekuilibrium Bertabrakan Dan Hilang." },
  { "en": "Apa Itu Bifurkasi Transkritis?", "id": "Dua Titik Ekuilibrium Bertukar Stabilitas." },
  { "en": "Apa Itu Rute Menuju Chaos Period-Doubling?", "id": "Siklus Batas Stabil Menggandakan Periodenya." },
  { "en": "Siapa Yang Pertama Kali Menggunakan Notasi dy/dx?", "id": "Gottfried Wilhelm Leibniz Salah Satu Penemu Kalkulus." },
  { "en": "Siapa Yang Mengembangkan Kalkulus Secara Independen?", "id": "Isaac Newton Menggunakan Notasi Titik (Dot Notation)." },
  { "en": "Siapa Yang Mengembangkan Persamaan Gerak Klasik?", "id": "Isaac Newton Dengan Hukum Keduanya F=ma." },
  { "en": "Siapa Yang Mengembangkan Deret Fourier?", "id": "Jean-Baptiste Joseph Fourier Untuk Persamaan Panas." },
  { "en": "Siapa Yang Mengembangkan Transformasi Laplace?", "id": "Pierre-Simon Laplace Untuk Teori Probabilitas." },
  { "en": "Siapa Yang Memformulasikan Ulang Mekanika Klasik?", "id": "Joseph-Louis Lagrange Menggunakan Energi." },
  { "en": "Siapa Yang Memberikan Kontribusi Besar Pada ODE?", "id": "Leonhard Euler (Metode Euler, Rumus Euler)." },
  { "en": "Siapa Yang Menyatukan Listrik Magnetisme Dan Optik?", "id": "James Clerk Maxwell Dengan Empat Persamaannya." },
  { "en": "Siapa Pelopor Teori Sistem Kontrol?", "id": "Harry Nyquist Dan Hendrik Wade Bode." },
  { "en": "Siapa Yang Mengembangkan Analisis Stabilitas Non-Linear?", "id": "Aleksandr Lyapunov Dengan Metode Keduanya." },
  { "en": "Apa Itu Persamaan Korteweg-de Vries (KdV)?", "id": "Model Matematis Untuk Gelombang Air Dangkal." },
  { "en": "Apa Solusi Khusus Dari Persamaan KdV?", "id": "Gelombang Soliter Atau Soliton." },
  { "en": "Apa Itu Persamaan Sine-Gordon?", "id": "Persamaan Gelombang Non-Linear Relativistik." },
  { "en": "Apa Solusi Dari Persamaan Sine-Gordon?", "id": "Soliton Dan Kink." },
  { "en": "Apa Itu Masalah Hilbert Keenam?", "id": "Aksiomatisasi Fisika Menggunakan Matematika." },
  { "en": "Apa Itu Teorema Eksistensi Dan Keunikan Picard-Lindelöf?", "id": "Menjamin Adanya Solusi Unik Untuk IVP." },
  { "en": "Apa Itu Kondisi Lipschitz?", "id": "Syarat Penting Untuk Keunikan Solusi ODE." },
  { "en": "Apa Itu Lema Grönwall?", "id": "Pertidaksamaan Integral Untuk Ketergantungan Solusi." },
  { "en": "Apa Itu Sistem Dinamis?", "id": "Sistem Yang Berevolusi Seiring Waktu." },
  { "en": "Apa Itu Peta Poincare?", "id": "Teknik Menganalisis Sistem Dinamis." },
  { "en": "Apa Itu Sistem Gradien?", "id": "Sistem Di Mana Vektor Medan Gradien." },
  { "en": "Apa Sifat Sistem Gradien?", "id": "Tidak Dapat Memiliki Siklus Batas (Osilasi)." },
  { "en": "Apa Itu Teorema Poincare-Bendixson?", "id": "Menjelaskan Perilaku Jangka Panjang Sistem Planar." },
  { "en": "Apa Itu Indeks Poincare-Hopf?", "id": "Konsep Topologi Terkait Medan Vektor." },
  { "en": "Apa Itu Masalah Millennium Prize?", "id": "Tujuh Masalah Matematika Paling Sulit." },
  { "en": "Masalah Millennium Prize Apa Terkait PDE?", "id": "Eksistensi Dan Kehalusan Solusi Navier-Stokes." },
  { "en": "Apa Itu Regularitas Solusi PDE?", "id": "Seberapa Halus Atau Mulus Solusi Tersebut." },
  { "en": "Apa Itu Persamaan Diferensial Biasa Kaku (Stiff)?", "id": "Memiliki Skala Waktu Yang Sangat Berbeda." },
  { "en": "Apa Tantangan Menyelesaikan Persamaan Kaku?", "id": "Membutuhkan Metode Numerik Yang Sangat Stabil." },
  { "en": "Apa Itu Metode Implisit Untuk Persamaan Kaku?", "id": "Metode Euler Mundur (Backward Euler)." },
  { "en": "Apa Itu Daerah Stabilitas Absolut?", "id": "Daerah Di Bidang Kompleks." },
  { "en": "Apa Itu Metode Multilangkah Linear?", "id": "Metode Numerik Menggunakan Informasi Beberapa Langkah." },
  { "en": "Apa Contoh Metode Multilangkah?", "id": "Metode Adams-Bashforth Dan Adams-Moulton." },
  { "en": "Apa Itu Metode Prediktor-Korektor?", "id": "Menggabungkan Metode Eksplisit Dan Implisit." },
  { "en": "Apa Itu Interpolasi Polinomial?", "id": "Mengaproksimasi Fungsi Menggunakan Polinomial." },
  { "en": "Apa Itu Polinomial Lagrange?", "id": "Dasar Polinomial Untuk Interpolasi." },
  { "en": "Apa Itu Fenomena Runge?", "id": "Osilasi Besar Pada Tepi Interval Interpolasi." },
  { "en": "Apa Itu Spline?", "id": "Fungsi Polinomial Potongan-Potongan Untuk Interpolasi." },
  { "en": "Apa Keuntungan Menggunakan Spline?", "id": "Menghindari Fenomena Runge Dan Lebih Halus." },
  { "en": "Apa Itu Kuadratur Gauss?", "id": "Metode Aproksimasi Integral Numerik." },
  { "en": "Apa Ide Utama Kuadratur Gauss?", "id": "Memilih Titik-Titik Evaluasi Secara Optimal." },
  { "en": "Apa Itu Polinomial Ortogonal?", "id": "Polinomial Yang Ortogonal Terhadap Produk Dalam." },
  { "en": "Apa Contoh Polinomial Ortogonal?", "id": "Polinomial Legendre, Hermite, Dan Laguerre." },
  { "en": "Apa Itu Teori Spektral Graf?", "id": "Studi Sifat Graf Melalui Matriksnya." },
  { "en": "Apa Itu Konduktansi Graf?", "id": "Ukuran Seberapa Baik Konektivitas Suatu Graf." },
  { "en": "Apa Itu Perambatan Opini (Opinion Dynamics)?", "id": "Model Penyebaran Opini Dalam Jaringan Sosial." },
  { "en": "Apa Itu Model DeGroot?", "id": "Model Klasik Mencapai Konsensus Rata-Rata." },
  { "en": "Apa Itu Teorema spektral?", "id": "Menyatakan Matriks Hermitian Dapat Didigonalisasi." },
  { "en": "Apa Itu Dekomposisi Schur?", "id": "Faktorisasi Matriks Menjadi Matriks Segitiga Atas." },
  { "en": "Apa Itu Ruang Banach?", "id": "Ruang Vektor Bernorma Yang Lengkap." },
  { "en": "Apa Itu Ruang Metrik?", "id": "Himpunan Dengan Konsep Jarak Antar Elemen." },
  { "en": "Apa Itu Ruang Topologis?", "id": "Generalisasi Ruang Metrik Tanpa Konsep Jarak." },
  { "en": "Apa Itu Kepadatan (Density) Dalam Topologi?", "id": "Himpunan Bilangan Rasional Padat Dalam Riil." },
  { "en": "Apa Itu Kelengkapan (Completeness) Ruang Metrik?", "id": "Setiap Barisan Cauchy Konvergen." },
  { "en": "Apa Itu Teorema Titik Tetap Banach?", "id": "Menjamin Keberadaan Titik Tetap Unik." },
  { "en": "Apa Itu Pemetaan Kontraksi?", "id": "Pemetaan Yang Mengecilkan Jarak Antar Titik." },
  { "en": "Bagaimana Teorema Titik Tetap Membuktikan Solusi ODE?", "id": "Dengan Mendefinisikan Operator Integral Yang Kontraksi." },
  { "en": "Apa Itu Analisis Fungsional?", "id": "Cabang Matematika Studi Ruang Vektor." },
  { "en": "Apa Itu Fungsional (Functional)?", "id": "Pemetaan Dari Ruang Vektor Ke Skalar." },
  { "en": "Apa Itu Kalkulus Variasi?", "id": "Cabang Analisis Berurusan Dengan Fungsional." },
  { "en": "Apa Persamaan Kunci Dalam Kalkulus Variasi?", "id": "Persamaan Euler-Lagrange." },
  { "en": "Apa Masalah Brakistokron?", "id": "Menemukan Kurva Waktu Tempuh Tercepat." },
  { "en": "Apa Solusi Dari Masalah Brakistokron?", "id": "Kurva Sikloid (Cycloid)." },
  { "en": "Apa Itu Teori Ukuran (Measure Theory)?", "id": "Dasar Matematis Yang Ketat Untuk Integral." },
  { "en": "Apa Itu Integral Lebesgue?", "id": "Generalisasi Dari Integral Riemann." },
  { "en": "Apa Itu Himpunan Ukuran Nol?", "id": "Himpunan Yang Dapat Diabaikan Dalam Integrasi." },
  { "en": "Apa Itu Probabilitas?", "id": "Ukuran Kemungkinan Terjadinya Suatu Peristiwa." },
  { "en": "Apakah Model Persamaan Diferensial Mewakili Realitas Sempurna?", "id": "Tidak Hanya Aproksimasi Ideal Dari Suatu Sistem." },
  { "en": "Apa Itu Prinsip Pisau Ockham (Occam's Razor)?", "id": "Model Paling Sederhana Biasanya Yang Paling Benar." },
  { "en": "Apa Itu Determinisme Dalam Konteks Persamaan Diferensial?", "id": "Kondisi Awal Unik Menentukan Seluruh Masa Depan." },
  { "en": "Apakah Sistem Kuantum Bersifat Deterministik?", "id": "Tidak Evolusi Fungsi Gelombang Probabilistik." },
  { "en": "Mengapa Asumsi Linearitas Sering Digunakan Dalam Model?", "id": "Karena Menghasilkan Persamaan Yang Dapat Dipecahkan." },
  { "en": "Apa Batasan Utama Model Linear?", "id": "Tidak Dapat Menangkap Fenomena Non-Linear Kompleks." },
  { "en": "Apa Arti 'Keberadaan' Solusi Secara Fisik?", "id": "Sistem Fisik Memiliki Perilaku Yang Konsisten." },
  { "en": "Apa Arti 'Keunikan' Solusi Secara Fisik?", "id": "Satu Penyebab Hanya Menghasilkan Satu Akibat." },
  { "en": "Teorema Apa Yang Digunakan Untuk Analisis Dimensi?", "id": "Teorema Pi Buckingham Untuk Variabel Tak Berdimensi." },
  { "en": "Apa Manfaat Analisis Dimensi?", "id": "Mengurangi Jumlah Variabel Dalam Suatu Masalah." },
  { "en": "Apa Itu Hukum Pangkat (Power Law)?", "id": "Hubungan Di Mana Satu Kuantitas Bervariasi." },
  { "en": "Bagaimana Hukum Pangkat Terkait Dengan Persamaan Diferensial?", "id": "Seringkali Muncul Sebagai Solusi Asimtotik." },
  { "en": "Apa Itu Teori Kategori?", "id": "Studi Abstrak Struktur Matematika Dan Transformasinya." },
  { "en": "Apa Itu Objek Dalam Teori Kategori?", "id": "Representasi Abstrak Dari Himpunan Atau Ruang." },
  { "en": "Apa Itu Morfisme Dalam Teori Kategori?", "id": "Panah Abstrak Antar Objek (Seperti Fungsi)." },
  { "en": "Apa Itu Functor?", "id": "Pemetaan Antara Kategori Yang Mempertahankan Struktur." },
  { "en": "Apa Itu Transformasi Natural?", "id": "Transformasi Antara Dua Functor." },
  { "en": "Apa Itu Aljabar Homologis?", "id": "Alat Mengukur Kegagalan Sifat Matematis Tertentu." },
  { "en": "Apa Itu Kompleks Rantai?", "id": "Urutan Grup Abelian Terhubung Oleh Homomorfisme." },
  { "en": "Apa Itu Grup Homologi?", "id": "Mengukur Lubang Topologis Dari Berbagai Dimensi." },
  { "en": "Apa Itu Geometri Informasi?", "id": "Aplikasi Geometri Diferensial Pada Statistika." },
  { "en": "Apa Itu Manifold Statistik?", "id": "Ruang Di Mana Setiap Titik Model Probabilitas." },
  { "en": "Apa Itu Metrik Informasi Fisher?", "id": "Metrik Riemann Pada Manifold Statistik." },
  { "en": "Apa Yang Diukur Metrik Informasi Fisher?", "id": "Jarak Antara Dua Distribusi Probabilitas." },
  { "en": "Apa Itu Stabilitas Numerik?", "id": "Sifat Metode Numerik Di Mana Error Terkendali." },
  { "en": "Apa Perbedaan Stabilitas Sistem Dan Stabilitas Numerik?", "id": "Stabilitas Sistem Sifat Fisik Modelnya." },
  { "en": "Apa Itu Metode Elemen Batas (Boundary Element Method)?", "id": "Metode Numerik Mengubah PDE Menjadi Integral." },
  { "en": "Apa Keuntungan Metode Elemen Batas?", "id": "Hanya Membutuhkan Diskritisasi Pada Batas." },
  { "en": "Apa Itu Mesh Dalam Metode Elemen Hingga?", "id": "Diskritisasi Domain Menjadi Bentuk Geometris Kecil." },
  { "en": "Apa Sifat Mesh Yang Baik?", "id": "Elemen Tidak Terdistorsi Dan Ukurannya Sesuai." },
  { "en": "Mengapa Masalah Tiga Benda (Three-Body Problem) Sulit?", "id": "Tidak Memiliki Solusi Analitik Umum." },
  { "en": "Siapa Yang Pertama Menemukan Sifat Kacau Tiga Benda?", "id": "Henri Poincaré Menemukan Dependensi Sensitif." },
  { "en": "Apa Itu Bencana Ultraviolet (Ultraviolet Catastrophe)?", "id": "Prediksi Klasik Radiasi Benda Hitam Divergen." },
  { "en": "Bagaimana Bencana Ultraviolet Dipecahkan?", "id": "Oleh Max Planck Dengan Hipotesis Kuantum." },
  { "en": "Apa Itu Eter Luminiferous?", "id": "Medium Hipotetis Untuk Perambatan Cahaya." },
  { "en": "Eksperimen Apa Yang Membantah Keberadaan Eter?", "id": "Eksperimen Michelson-Morley." },
  { "en": "Apa Itu Solvabilitas Persamaan Diferensial?", "id": "Apakah Solusi Dapat Dinyatakan Dalam Fungsi Elementer." },
  { "en": "Apa Itu Teori Galois Diferensial?", "id": "Studi Solvabilitas Persamaan Diferensial Linear." },
  { "en": "Apa Itu Fungsi Hipergeometrik?", "id": "Solusi Dari Persamaan Diferensial Hipergeometrik." },
  { "en": "Apa Itu Fungsi Mathieu?", "id": "Solusi Dari Persamaan Diferensial Mathieu." },
  { "en": "Apa Itu Fungsi Airy?", "id": "Solusi Dari Persamaan Diferensial Airy." },
  { "en": "Apa Aplikasi Fungsi Airy?", "id": "Optik, Mekanika Kuantum, Dan Efek Pelangi." },
  { "en": "Apa Itu Fungsi Sferis Harmonik?", "id": "Solusi Bagian Sudut Persamaan Laplace." },
  { "en": "Di Mana Fungsi Sferis Harmonik Muncul?", "id": "Elektrostatika, Gravitasi, Dan Orbital Atom." },
  { "en": "Apa Itu Persamaan Diferensial Fungsional Netral?", "id": "Turunan Bergantung Pada Turunan Masa Lalu." },
  { "en": "Apa Itu Jaringan Kohonen (Self-Organizing Map)?", "id": "Jenis Jaringan Saraf Untuk Visualisasi Data." },
  { "en": "Apa Itu Aljabar Geometris (Clifford Algebra)?", "id": "Kerangka Menggabungkan Aljabar Vektor Dan Kompleks." },
  { "en": "Bagaimana Aljabar Geometris Menyederhanakan Persamaan Maxwell?", "id": "Menggabungkan Empat Persamaan Menjadi Satu Persamaan." },
  { "en": "Apa Itu Teori Twistor?", "id": "Pendekatan Matematis Menyatukan Gravitasi Kuantum." },
  { "en": "Apa Itu Teori String?", "id": "Partikel Adalah Getaran Dari String." },
  { "en": "Apa Itu Teori-M?", "id": "Usulan Teori Terpadu Menyatukan Semua Teori String." },
  { "en": "Apa Itu Dualitas AdS/CFT?", "id": "Konjektur Hubungan Teori Gravitasi Dan Kuantum." },
  { "en": "Apa Itu Prinsip Holografik?", "id": "Deskripsi Volume Ruang Terkode Batasnya." },
  { "en": "Apa Itu Geometri Non-Komutatif?", "id": "Generalisasi Geometri Di Mana Koordinat Tidak Komutatif." },
  { "en": "Apa Itu Bilangan p-adic?", "id": "Sistem Bilangan Alternatif Dari Bilangan Riil." },
  { "en": "Apa Itu Analisis Wavelet?", "id": "Representasi Sinyal Dalam Skala Waktu Bervariasi." },
  { "en": "Apa Perbedaan Wavelet Dan Fourier?", "id": "Wavelet Terlokalisasi Dalam Waktu Dan Frekuensi." },
  { "en": "Apa Itu Kompresi Wavelet?", "id": "Teknik Kompresi Data Seperti JPEG 2000." },
  { "en": "Apa Itu Teori Kestabilan Struktural?", "id": "Studi Kapan Perilaku Sistem Tetap Sama." },
  { "en": "Apa Itu Sistem Morse-Smale?", "id": "Sistem Dinamis Yang Stabil Secara Struktural." },
  { "en": "Apa Itu Teori Ergodik?", "id": "Studi Sistem Dinamis Dengan Ukuran Invarian." },
  { "en": "Apa Itu Hipotesis Ergodik?", "id": "Rata-Rata Waktu Sama Dengan Rata-Rata Ansambel." },
  { "en": "Apa Itu Peta Logistik?", "id": "Contoh Sederhana Bagaimana Chaos Dapat Muncul." },
  { "en": "Apa Itu Konstanta Feigenbaum?", "id": "Konstanta Universal Terkait Penggandaan Periode." },
  { "en": "Apa Itu Universalitas Dalam Sistem Dinamis?", "id": "Sistem Berbeda Menunjukkan Perilaku Kualitatif Sama." },
  { "en": "Apa Itu Teori RAM (Random Matrix Theory)?", "id": "Studi Matriks Dengan Entri Acak." },
  { "en": "Apa Aplikasi Teori Matriks Acak?", "id": "Fisika Nuklir, Teori Bilangan, Dan Nirkabel." },
  { "en": "Apa Konjektur Riemann?", "id": "Masalah Terkenal Tentang Distribusi Bilangan Prima." },
  { "en": "Apa Hubungan Teori Matriks Acak Dan Riemann?", "id": "Distribusi Zero Zeta Mirip Eigenvalue." },
  { "en": "Apa Itu Kondisi Batas Campuran (Robin)?", "id": "Kombinasi Linear Kondisi Dirichlet Dan Neumann." },
  { "en": "Apa Itu Masalah Stefan?", "id": "Masalah Nilai Batas Bergerak." },
  { "en": "Apa Contoh Masalah Stefan?", "id": "Model Pelelehan Es Menjadi Air." },
  { "en": "Apa Itu Persamaan Diferensial Abstrak?", "id": "Persamaan Diferensial Di Ruang Vektor Abstrak." },
  { "en": "Apa Itu Teori Semigrup?", "id": "Alat Menganalisis Persamaan Diferensial Abstrak." },
  { "en": "Apa Itu Generator Infinitesimal?", "id": "Operator Turunan Terkait Dengan Semigrup." },
  { "en": "Apa Itu Teorema Hille-Yosida?", "id": "Menentukan Kapan Operator Menghasilkan Semigrup Kontraksi." },
  { "en": "Apa Itu Persamaan Diferensial Volterra?", "id": "Bentuk Persamaan Integro-Diferensial." },
  { "en": "Apa Itu Model Kerner-Konhäuser?", "id": "Model Arus Lalu Lintas Tiga Fasa." },
  { "en": "Apa Itu Persamaan Liénard?", "id": "Persamaan Diferensial Biasa Orde Dua." },
  { "en": "Apa Contoh Sistem Liénard?", "id": "Osilator Van der Pol." },
  { "en": "Apa Itu Persamaan Emden-Fowler?", "id": "Persamaan Diferensial Non-Linear." },
  { "en": "Apa Itu Persamaan Lane-Emden?", "id": "Persamaan Poisson Untuk Potensial Gravitasi." },
  { "en": "Apa Itu Teori Bifurkasi Global?", "id": "Studi Bagaimana Solusi Bercabang." },
  { "en": "Apa Itu Alternatif Fredholm?", "id": "Teorema Tentang Solvabilitas Persamaan Linear." },
  { "en": "Apa Itu Invarian Adiabatik?", "id": "Kuantitas Yang Berubah Lambat." },
  { "en": "Apa Itu Teori KAM?", "id": "Kolmogorov-Arnold-Moser, Mendeskripsikan Gerak Kuasi-Periodik." },
  { "en": "Apa Itu Resonansi Sekuler?", "id": "Efek Jangka Panjang Dalam Sistem Perbintangan." },
  { "en": "Apa Itu Titik Lagrange?", "id": "Titik Keseimbangan Gravitasi." },
  { "en": "Apa Itu Permukaan Energi Potensial?", "id": "Plot Energi Sebagai Fungsi Koordinat." },
  { "en": "Apa Itu Keadaan Transisi?", "id": "Titik Pelana Pada Permukaan Energi Potensial." },
  { "en": "Apa Itu Persamaan Arrhenius?", "id": "Mendeskripsikan Ketergantungan Laju Reaksi Terhadap Suhu." },
  { "en": "Apa Itu Energi Aktivasi?", "id": "Energi Minimum Yang Dibutuhkan." },
  { "en": "Apa Itu Katalis?", "id": "Zat Yang Mempercepat Reaksi." },
  { "en": "Bagaimana Katalis Bekerja?", "id": "Dengan Menurunkan Energi Aktivasi Reaksi." }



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
