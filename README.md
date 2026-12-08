<!DOCTYPE html>
<html>
<head>
    <meta charset='utf-8'>
    <title>APLIKASI UJIAN QQ (QUALITY QUESTIONS)</title>
    <!-- Memuat Chart.js untuk Visualisasi Grafik -->
    <script src='https://cdn.jsdelivr.net/npm/chart.js'></script>
    <style>
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #1e3c72 0%, #2a5298 100%);
            margin: 0;
            padding: 20px;
            color: #333;
            min-height: 100vh;
            display: flex; 
            align-items: center;
            justify-content: center;
            box-sizing: border-box;
        }
        .container {
            width: 100%;
            max-width: 900px;
            background: rgba(255, 255, 255, 0.95);
            padding: 40px 30px;
            border-radius: 20px;
            box-shadow: 0 15px 35px rgba(0,0,0,0.2);
            position: relative;
            backdrop-filter: blur(10px);
        }
        h1, h2, h3 {
            color: #1e3c72;
            margin-top: 0;
        }
        .brand-subtitle {
            color: #555;
            font-size: 15px;
            letter-spacing: 1.5px;
            text-transform: uppercase;
            margin-bottom: 25px;
        }
        .btn {
            background: linear-gradient(135deg, #1e3c72 0%, #2a5298 100%);
            color: white;
            border: none;
            padding: 12px 24px;
            border-radius: 8px;
            cursor: pointer;
            font-size: 16px;
            font-weight: 600;
            margin: 5px;
            transition: all 0.3s ease;
            box-shadow: 0 4px 10px rgba(30, 60, 114, 0.2);
        }
        .btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 15px rgba(30, 60, 114, 0.4);
        }
        .btn-success {
            background: linear-gradient(135deg, #2ecc71 0%, #27ae60 100%);
            box-shadow: 0 4px 10px rgba(46, 204, 113, 0.2);
        }
        .btn-success:hover {
            box-shadow: 0 6px 15px rgba(46, 204, 113, 0.4);
        }
        .btn-danger {
            background: linear-gradient(135deg, #e74c3c 0%, #c0392b 100%);
            box-shadow: 0 4px 10px rgba(231, 76, 60, 0.2);
        }
        .btn-danger:hover {
            box-shadow: 0 6px 15px rgba(231, 76, 60, 0.4);
        }
        .btn-secondary {
            background: linear-gradient(135deg, #7f8c8d 0%, #95a5a6 100%);
        }
        .form-group { 
            margin-bottom: 20px;
            text-align: left;
        }
        label {
            display: block;
            font-weight: bold;
            margin-bottom: 8px;
            color: #444;
        }
        input[type='text'], input[type='datetime-local'], input[type='number'], input[type='password'], textarea, select {
            width: 100%;
            padding: 12px 15px;
            border: 2px solid #e0e0e0;
            border-radius: 8px;
            box-sizing: border-box;
            font-size: 15px;
            transition: border-color 0.3s ease;
            outline: none;
        }
        input:focus, textarea:focus, select:focus {
            border-color: #1e3c72;
        }
        .panel {
            border: 1px solid #e2e8f0;
            padding: 25px;
            border-radius: 12px;
            margin-bottom: 20px;
            background: #ffffff;
            box-shadow: 0 4px 6px rgba(0,0,0,0.02);
        }
        .flex {
            display: flex;
            gap: 15px;
            flex-wrap: wrap;
        }
        .flex > div {
            flex: 1;
            min-width: 200px;
        }
        #timer {
            font-size: 24px;
            font-weight: bold;
            color: #d9534f;
            background: #ffebeb;
            padding: 10px 20px;
            border-radius: 8px;
            display: inline-block;
            margin-bottom: 20px;
            box-shadow: inset 0 2px 4px rgba(0,0,0,0.05);
        }
        .log-box {
            background: #1e1e1e;
            color: #00ff66;
            padding: 15px;
            font-family: 'Consolas', monospace;
            border-radius: 8px;
            height: 150px;
            overflow-y: auto;
            box-shadow: inset 0 2px 8px rgba(0,0,0,0.5);
            font-size: 13px;
        }
        .question {
            margin-bottom: 25px;
            padding: 20px;
            border-left: 6px solid #1e3c72;
            background: #f8fafc;
            border-radius: 4px 12px 12px 4px;
            text-align: left;
        }
        .options label {
            display: block;
            margin: 12px 0;
            font-weight: normal;
            cursor: pointer;
            padding: 10px 15px;
            background: #fff;
            border: 1px solid #e2e8f0;
            border-radius: 8px;
            transition: all 0.2s;
        }
        .options label:hover {
            background: #f1f5f9;
            border-color: #cbd5e1;
        }
        .validation-indicator {
            font-weight: bold;
            margin-top: 5px;
            font-size: 14px;
        }
        .valid { color: #2ecc71; }
        .invalid { color: #e74c3c; }

        /* DESAIN PORTAL LOGIN UNIK & KEREN */
        .login-gateway-container {
            display: flex;
            gap: 25px;
            margin-top: 20px;
            flex-wrap: wrap;
        }
        .login-card {
            flex: 1;
            min-width: 250px;
            background: #ffffff;
            border: 2px solid #f1f5f9;
            border-radius: 16px;
            padding: 30px 20px;
            cursor: pointer;
            transition: all 0.3s cubic-bezier(0.25, 0.8, 0.25, 1);
            position: relative;
            overflow: hidden;
            box-shadow: 0 4px 6px rgba(0,0,0,0.02);
        } 
        .login-card:hover {
            transform: translateY(-8px);
            border-color: #1e3c72;
            box-shadow: 0 12px 24px rgba(30, 60, 114, 0.15);
        }
        .login-card .icon {
            font-size: 45px;
            margin-bottom: 15px;
            display: block;
        }
        .login-card h3 {
            margin: 0 0 10px 0;
            font-size: 20px;
            color: #1e3c72;
        }
        .login-card p {
            color: #64748b;
            font-size: 13px;
            line-height: 1.5;
            margin: 0;
        }
        .login-card::after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 0;
            width: 100%;
            height: 4px;
            background: linear-gradient(90deg, #1e3c72, #2a5298);
            transform: scaleX(0);
            transition: transform 0.3s ease;
        }
        .login-card:hover::after {
            transform: scaleX(1);
        }
        .back-to-portal {
            background: none;
            border: none;
            color: #1e3c72;
            cursor: pointer;
            font-weight: bold;
            display: inline-flex;
            align-items: center;
            gap: 8px;
            margin-bottom: 20px;
            font-size: 14px;
        }
        .back-to-portal:hover {
            text-decoration: underline;
        }
        .chart-container {
            width: 100%;
            height: 350px;
            margin-top: 15px;
            background: #fff;
            padding: 15px;
            border-radius: 8px;
            border: 1px solid #ddd;
            box-sizing: border-box;
        }
    </style>
</head>
<body>
    <div class='container'>
        <center>
            <h1 style='margin-bottom: 5px;'>🏆 APLIKASI UJIAN QQ</h1>
            <div class='brand-subtitle'>Quality Questions Platform</div>
        </center>
        <hr style='border: 0; border-top: 1px solid #e2e8f0; margin-bottom: 30px;'>

        <!-- GERBANG PORTAL UTAMA -->
        <div id='portal-gateway'>
            <center><h2 style='color: #475569; font-weight: 600; font-size: 18px; margin-bottom: 20px;'>Silakan Pilih Gerbang Masuk Anda</h2></center>
            <div class='login-gateway-container'>
                <div class='login-card' onclick='bukaFormSiswa()'>
                    <span class='icon'>👨‍🎓</span>
                    <h3>Portal Siswa</h3>
                    <p>Masuk ke ruang pengerjaan ujian interaktif dengan pengawasan anti-curang otomatis.</p>
                </div>
                <div class='login-card' onclick='bukaFormAdmin()'>
                    <span class='icon'>⚙️</span>
                    <h3>Portal Admin</h3>
                    <p>Kelola bank soal, pantau aktivitas log secara real-time, dan unduh data hasil ujian.</p>
                </div>
            </div>
        </div>

        <!-- PORTAL FORM SISWA -->
        <div id='login-panel' style='display:none;' class='panel'>
            <button class='back-to-portal' onclick='kembaliKePortal()'>← Kembali ke Portal Utama</button>
            <h2>👨‍🎓 Masuk Sebagai Peserta Ujian</h2>
            <p style='color: #64748b; font-size: 14px; margin-bottom: 20px;'>Pilih nama Anda yang telah didaftarkan oleh Admin untuk memulai sesi ujian.</p>
            <div class='form-group'>
                <label>Pilih Nama Anda:</label>
                <select id='pilih-siswa'>
                    <option value=''>-- Silakan Minta Admin Mengisi Data Siswa Terlebih Dahulu --</option>
                </select> 
            </div>
            <button class='btn' style='width: 100%; padding: 14px;' onclick='mulaiUjianSiswa()'>Mulai Ujian Sekarang</button>
        </div>

        <!-- PORTAL FORM ADMIN -->
        <div id='admin-auth-panel' style='display:none;' class='panel'>
            <button class='back-to-portal' onclick='kembaliKePortal()'>← Kembali ke Portal Utama</button>
            <h2>⚙️ Autentikasi Keamanan Admin</h2>
            <p style='color: #64748b; font-size: 14px; margin-bottom: 20px;'>Gunakan PIN akses administrator Anda untuk membuka panel pengaturan.</p>
            <div class='form-group'>
                <label>Masukkan PIN Admin:</label>
                <input type='password' id='admin-pin-input' placeholder='••••••••'> 
            </div>
            <button class='btn' style='width: 100%; padding: 14px;' onclick='verifikasiAdmin()'>Verifikasi & Masuk</button>
        </div>

        <!-- PANEL KONTROL ADMIN -->
        <div id='admin-panel' class='panel' style='display:none;'>
            <h2>⚙️ Panel Kontrol Ujian (Admin)</h2>
            <div class='flex'>
                <div class='form-group'>
                    <label>📅 Atur Jadwal Mulai Ujian:</label>
                    <input type='datetime-local' id='exam-start'>
                </div>
                <div class='form-group'>
                    <label>⏱️ Durasi Ujian (Menit):</label>
                    <input type='number' id='exam-duration' value='30' min='1'>
                </div>
            </div>

            <div class='form-group'>
                <label>📋 Upload Bank Soal (Format JSON):</label>
                <textarea id='soal-json' rows='6' placeholder='[
  {
    "tanya": "Apa ibukota Indonesia?",
    "pilihan": ["Jakarta", "Bandung", "Surabaya", "Medan"],
    "kunci": 0
  }
]'></textarea>
                <div id='soal-validation-msg' class='validation-indicator'></div>
            </div>

            <div class='form-group'>
                <label>👥 Upload Nama Siswa:</label>
                <textarea id='siswa-list' rows='3' placeholder='Budi Santoso\nSiti Aminah\nAndi Wijaya'></textarea>
            </div>

            <button class='btn' onclick='simpanPengaturan()'>Simpan & Aktifkan Ujian</button>
            <button class='btn btn-success' onclick='eksporKeCSV()'>📥 Ekspor Hasil Ujian (CSV)</button>
            <button class='btn btn-secondary' onclick='kunciAdminPanel()'>🔒 Keluar Admin</button>

            <div style='margin-top:30px;'>
                <h3>📊 Grafik Hasil Ujian Siswa</h3>
                <div class='chart-container'>
                    <canvas id='chartHasilUjian'></canvas>
                </div>
            </div>
        </div>

        <!-- PANEL PENGERJAAN SOAL -->
        <div id='ujian-panel' style='display:none;'>
            <div style='display: flex; justify-content: space-between; align-items: center; margin-bottom: 20px;'>
                <h3 style='margin:0;'>Peserta: <span id='nama-peserta-aktif' style='color:#1e3c72;'>-</span></h3>
                <div id='timer'>Sisa Waktu: 00:00</div>
            </div>

            <div id='area-soal'></div>

            <button class='btn btn-danger' style='width: 100%; padding: 14px;' onclick='selesaiUjian()'>Selesaikan & Kirim Jawaban</button>
        </div>

        <!-- LOG MONITORING -->
        <div class='panel' style='margin-top: 30px;'>
            <h3 style='margin-bottom: 10px;'>🛡️ Log Pengawasan Real-time (Anti-Curang)</h3>
            <p style='color: #666; font-size:13px; margin-bottom: 15px;'>Sistem otomatis mengunggah data ke Google Sheets atau database cadangan saat ujian dikirim.</p>
            <div id='log-aktivitas' class='log-box'>Sistem Ujian QQ aktif...</div>
        </div>
    </div>

    <script>
        const PIN_ADMIN = 'admin123';
        let bankSoal = [];
        let daftarSiswa = [];
        let soalAktifYangDiacak = [];
        let waktuSelesai;
        let intervalTimer;
        let jumlahPelanggaran = 0;
        let namaSiswaAktif = '';
        let hasilUjianSiswa = [];
        let grafikSiswa = null;

        function acakArray(array) {
            let currentIndex = array.length, randomIndex;
            while (currentIndex !== 0) {
                randomIndex = Math.floor(Math.random() * currentIndex);
                currentIndex--;
                [array[currentIndex], array[randomIndex]] = [array[randomIndex], array[currentIndex]];
            }
            return array;
        }

        function bukaFormSiswa() {
            document.getElementById('portal-gateway').style.display = 'none';
            document.getElementById('login-panel').style.display = 'block';
        }

        function bukaFormAdmin() {
            document.getElementById('portal-gateway').style.display = 'none';
            document.getElementById('admin-pin-input').value = '';
            document.getElementById('admin-auth-panel').style.display = 'block';
        }

        function kembaliKePortal() {
            document.getElementById('login-panel').style.display = 'none';
            document.getElementById('admin-auth-panel').style.display = 'none';
            document.getElementById('portal-gateway').style.display = 'block';
        }

        function verifikasiAdmin() {
            const pinInput = document.getElementById('admin-pin-input').value;
            if (pinInput === PIN_ADMIN) {
                document.getElementById('admin-auth-panel').style.display = 'none';
                document.getElementById('admin-panel').style.display = 'block';
                tambahLog('🔑 Akses Admin berhasil dibuka.');
                updateGrafik();
            } else {
                alert('❌ PIN Salah!');
            }
        }

        function kunciAdminPanel() {
            document.getElementById('admin-panel').style.display = 'none';
            kembaliKePortal();
        }

        // Validasi JSON
        document.getElementById('soal-json').addEventListener('input', function(e) {
            const val = e.target.value.trim();
            const msgDiv = document.getElementById('soal-validation-msg');
            if (val === '') { msgDiv.innerHTML = ''; return; }
            try {
                const parsed = JSON.parse(val);
                if (!Array.isArray(parsed)) throw new Error('Harus berupa Array JSON');
                msgDiv.innerHTML = '✅ Format JSON Valid!';
                msgDiv.className = 'validation-indicator valid';
            } catch (err) {
                msgDiv.innerHTML = '❌ Error: ' + err.message;
                msgDiv.className = 'validation-indicator invalid';
            }
        });

        // Deteksi Anti-Curang
        window.addEventListener('blur', function() {
            if (namaSiswaAktif !== '') {
                jumlahPelanggaran++;
                tambahLog(`⚠️ PERINGATAN [${namaSiswaAktif}]: Meninggalkan area ujian! (Pelanggaran ke-${jumlahPelanggaran})`);
                alert(`🚨 PERINGATAN! Jangan berpindah halaman!`);
            }
        });

        function tambahLog(pesan) {
            const logBox = document.getElementById('log-aktivitas');
            const waktu = new Date().toLocaleTimeString();
            logBox.innerHTML += `[${waktu}] ${pesan}<br>`;
            logBox.scrollTop = logBox.scrollHeight;
        }

        function simpanPengaturan() {
            const soalRaw = document.getElementById('soal-json').value;
            const siswaRaw = document.getElementById('siswa-list').value;
            try {
                bankSoal = JSON.parse(soalRaw || '[]');
            } catch(e) {
                alert('Format JSON Salah!');
                return;
            }
            daftarSiswa = siswaRaw.split(/[\n,]+/).map(s => s.trim()).filter(s => s !== '');
            
            const selectSiswa = document.getElementById('pilih-siswa');
            selectSiswa.innerHTML = '';
            daftarSiswa.forEach(siswa => {
                let opt = document.createElement('option');
                opt.value = siswa;
                opt.innerText = siswa;
                selectSiswa.appendChild(opt);
            });
            document.getElementById('admin-panel').style.display = 'none';
            kembaliKePortal();
            tambahLog('Sistem Ujian diaktifkan Admin.');
        }

        function mulaiUjianSiswa() {
            if (daftarSiswa.length === 0) { alert('Admin belum mengatur ujian!'); return; }
            namaSiswaAktif = document.getElementById('pilih-siswa').value;
            if (!namaSiswaAktif) { alert('Pilih nama terlebih dahulu!'); return; }

            document.getElementById('nama-peserta-aktif').innerText = namaSiswaAktif;
            document.getElementById('login-panel').style.display = 'none';
            document.getElementById('ujian-panel').style.display = 'block';
            tambahLog(`Siswa [${namaSiswaAktif}] memulai ujian.`);

            soalAktifYangDiacak = acakArray([...bankSoal]);
            const areaSoal = document.getElementById('area-soal');
            areaSoal.innerHTML = '';
            soalAktifYangDiacak.forEach((s, idx) => {
                let htmlSoal = `
                    <div class='question'>
                        <p><strong>Soal ${idx+1}.</strong> ${s.tanya}</p>
                        <div class='options'>
                `;
                s.pilihan.forEach((pil, pIdx) => {
                    htmlSoal += `
                        <label>
                            <input type='radio' name='soal-${idx}' value='${pIdx}'> ${pil}
                        </label>
                    `;
                });
                htmlSoal += `</div></div>`;
                areaSoal.innerHTML += htmlSoal;
            });

            const durasiMenit = parseInt(document.getElementById('exam-duration').value);
            waktuSelesai = new Date().getTime() + (durasiMenit * 60 * 1000);
            intervalTimer = setInterval(updateTimer, 1000);
        }

        function updateTimer() {
            const sekarang = new Date().getTime();
            const selisih = waktuSelesai - chrome || waktuSelesai - sekarang;
            if (selisih <= 0) {
                clearInterval(intervalTimer);
                selesaiUjian();
            } else {
                const menit = Math.floor((selisih % (1000 * 60 * 60)) / (1000 * 60));
                const detik = Math.floor((selisih % (1000 * 60)) / 1000);
                document.getElementById('timer').innerText = `Sisa Waktu: ${menit.toString().padStart(2, '0')}:${detik.toString().padStart(2, '0')}`;
            }
        }

        function selesaiUjian() {
            clearInterval(intervalTimer);
            let skor = 0;
            soalAktifYangDiacak.forEach((s, idx) => {
                const terpilih = document.querySelector(`input[name='soal-${idx}']:checked`);
                if (terpilih && parseInt(terpilih.value) === s.kunci) { skor++; }
            });

            const nilaiAkhir = Math.round((skor / soalAktifYangDiacak.length) * 100) || 0;
            tambahLog(`✅ HASIL UJIAN [${namaSiswaAktif}]: Nilai ${nilaiAkhir}/100.`);

            hasilUjianSiswa.push({
                nama: namaSiswaAktif,
                nilai: nilaiAkhir,
                pelanggaran: jumlahPelanggaran,
                waktu: new Date().toLocaleString()
            });

            // --- INTEGRASI PENTING PYTHON-COLAB BACKEND ---
            tambahLog(`📤 Mengirim data ${namaSiswaAktif} ke backend Python...`);
            google.colab.kernel.invokeFunction('notebook.simpan_hasil_ujian', [namaSiswaAktif, nilaiAkhir, jumlahPelanggaran], {})
                .then(response => {
                    tambahLog(`🌐 Respon Backend: Berhasil diproses.`);
                }).catch(err => {
                    tambahLog(`⚠️ Jembatan Kernel gagal, data tetap aman di lokal UI.`);
                });

            alert(`Ujian Selesai! Nilai: ${nilaiAkhir}`);
            updateGrafik();

            namaSiswaAktif = '';
            jumlahPelanggaran = 0;
            document.getElementById('ujian-panel').style.display = 'none';
            kembaliKePortal();
        }

        function updateGrafik() {
            const ctx = document.getElementById('chartHasilUjian').getContext('2d');
            const labels = hasilUjianSiswa.map(item => item.nama);
            const dataNilai = hasilUjianSiswa.map(item => item.nilai);
            const dataPelanggaran = hasilUjianSiswa.map(item => item.pelanggaran);

            if (grafikSiswa) { grafikSiswa.destroy(); }
            grafikSiswa = new Chart(ctx, {
                type: 'bar',
                data: {
                    labels: labels,
                    datasets: [
                        {
                            label: 'Nilai Ujian',
                            data: dataNilai,
                            backgroundColor: 'rgba(30, 60, 114, 0.7)',
                            borderColor: 'rgba(30, 60, 114, 1)',
                            borderWidth: 1
                        },
                        {
                            label: 'Pelanggaran',
                            data: dataPelanggaran,
                            backgroundColor: 'rgba(231, 76, 60, 0.7)',
                            borderColor: 'rgba(231, 76, 60, 1)',
                            borderWidth: 1
                        }
                    ]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    scales: { y: { beginAtZero: true, max: 100 } }
                }
            });
        }

        function eksporKeCSV() {
            if (hasilUjianSiswa.length === 0) { alert('Tidak ada data!'); return; }
            let csvContent = "data:text/csv;charset=utf-8,Waktu Selesai,Nama Siswa,Nilai Akhir,Jumlah Pelanggaran\n";
            hasilUjianSiswa.forEach(function(row) {
                csvContent += `"${row.waktu}","${row.nama}",${row.nilai},${row.pelanggaran}\n`;
            });
            const encodedUri = encodeURI(csvContent);
            const link = document.createElement("a");
            link.setAttribute("href", encodedUri);
            link.setAttribute("download", "hasil_ujian_qq.csv");
            document.body.appendChild(link);
            link.click();
            document.body.removeChild(link);
        }
    </script>
</body>
</html>
