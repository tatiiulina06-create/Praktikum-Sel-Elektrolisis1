<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Simulasi Praktikum Sel Elektrolisis</title>
    <style>
        :root {
            --bg-color: #0f172a;
            --card-bg: #1e293b;
            --text-main: #f8fafc;
            --text-muted: #94a3b8;
            --accent: #38bdf8;
            --cathode-color: #ef4444;
            --anode-color: #3b82f6;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: var(--bg-color);
            color: var(--text-main);
            margin: 0;
            padding: 20px;
            display: flex;
            flex-direction: column;
            align-items: center;
        }

        h1 {
            color: var(--accent);
            margin-bottom: 5px;
            text-align: center;
        }

        p.subtitle {
            color: var(--text-muted);
            margin-top: 0;
            margin-bottom: 25px;
            text-align: center;
        }

        .container {
            display: grid;
            grid-template-columns: 1fr 1.2fr;
            gap: 20px;
            max-width: 1000px;
            width: 100%;
        }

        @media (max-width: 768px) {
            .container {
                grid-template-columns: 1fr;
            }
        }

        .card {
            background-color: var(--card-bg);
            border-radius: 12px;
            padding: 20px;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.3);
        }

        .control-group {
            margin-bottom: 15px;
        }

        label {
            display: block;
            margin-bottom: 6px;
            font-weight: 600;
            color: var(--accent);
        }

        select, button {
            width: 100%;
            padding: 10px 12px;
            border-radius: 8px;
            border: 1px solid #334155;
            background-color: #0f172a;
            color: white;
            font-size: 1rem;
            cursor: pointer;
        }

        .btn-group {
            display: flex;
            gap: 10px;
            margin-top: 20px;
        }

        button.primary {
            background-color: #10b981;
            border: none;
            font-weight: bold;
            transition: 0.2s;
        }

        button.primary:hover {
            background-color: #059669;
        }

        button.reset {
            background-color: #64748b;
            border: none;
            font-weight: bold;
        }

        button.reset:hover {
            background-color: #475569;
        }

        /* Visualisasi Tabung U */
        .lab-bench {
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            position: relative;
            min-height: 360px;
        }

        .battery {
            width: 120px;
            height: 45px;
            background: #334155;
            border: 2px solid #94a3b8;
            border-radius: 6px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 0 15px;
            font-weight: bold;
            margin-bottom: 10px;
            position: relative;
        }

        .battery::before {
            content: "SUMBER DC 6V";
            position: absolute;
            top: -20px;
            left: 50%;
            transform: translateX(-50%);
            font-size: 0.75rem;
            color: var(--text-muted);
            white-space: nowrap;
        }

        .wires {
            width: 180px;
            height: 30px;
            border-left: 3px solid var(--cathode-color);
            border-right: 3px solid var(--anode-color);
            display: flex;
            justify-content: space-between;
        }

        .u-tube-wrapper {
            position: relative;
            width: 240px;
            height: 220px;
        }

        /* Tabung U bentuk CSS */
        .u-tube {
            width: 200px;
            height: 200px;
            border: 6px solid rgba(255, 255, 255, 0.4);
            border-top: none;
            border-radius: 0 0 100px 100px;
            margin: 0 auto;
            position: relative;
            overflow: hidden;
            background: rgba(255, 255, 255, 0.05);
        }

        /* Larutan di lengan kiri (Katoda) dan kanan (Anoda) */
        .liquid-left, .liquid-right {
            position: absolute;
            bottom: 0;
            width: 50%;
            height: 80%;
            transition: background-color 2.5s ease;
            background-color: rgba(203, 213, 225, 0.25); /* Bening awal */
        }

        .liquid-left {
            left: 0;
            border-bottom-left-radius: 90px;
        }

        .liquid-right {
            right: 0;
            border-bottom-right-radius: 90px;
        }

        /* Batang Elektroda */
        .electrode {
            width: 14px;
            height: 130px;
            background: #1e293b;
            border: 2px solid #64748b;
            position: absolute;
            top: -15px;
            border-radius: 4px;
            z-index: 2;
        }

        .electrode.cathode {
            left: 43px;
            border-color: var(--cathode-color);
        }

        .electrode.anode {
            right: 43px;
            border-color: var(--anode-color);
        }

        .electrode-label {
            position: absolute;
            top: 10px;
            font-size: 0.8rem;
            font-weight: bold;
        }

        .label-katoda { left: -10px; color: var(--cathode-color); }
        .label-anoda { right: -10px; color: var(--anode-color); }

        /* Animasi Gelembung & Endapan */
        .bubble-container {
            position: absolute;
            width: 40px;
            height: 110px;
            top: 25px;
            z-index: 3;
            pointer-events: none;
        }
        .bubble-left { left: 30px; }
        .bubble-right { right: 30px; }

        .bubble {
            position: absolute;
            bottom: 0;
            background: rgba(255, 255, 255, 0.8);
            border-radius: 50%;
            animation: rise 1.5s infinite ease-in;
        }

        @keyframes rise {
            0% { transform: translateY(0) scale(0.5); opacity: 0; }
            50% { opacity: 1; }
            100% { transform: translateY(-90px) scale(1.2); opacity: 0; }
        }

        .deposit {
            position: absolute;
            bottom: 0;
            left: -2px;
            width: 14px;
            height: 0px;
            background-color: #b45309; /* Warna tembaga */
            transition: height 2.5s ease;
            border-radius: 2px;
        }

        /* Bagian Persamaan Reaksi */
        .reaction-box {
            margin-top: 20px;
            max-width: 1000px;
            width: 100%;
        }

        .eq-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 15px;
            margin-top: 10px;
        }

        @media (max-width: 768px) {
            .eq-grid { grid-template-columns: 1fr; }
        }

        .eq-card {
            background: #0f172a;
            padding: 15px;
            border-radius: 8px;
            border-left: 4px solid var(--accent);
        }

        .eq-card.katoda { border-left-color: var(--cathode-color); }
        .eq-card.anoda { border-left-color: var(--anode-color); }

        .chem-formula {
            font-family: 'Courier New', Courier, monospace;
            font-size: 1.05rem;
            background: #1e293b;
            padding: 8px 12px;
            border-radius: 6px;
            margin: 8px 0;
            color: #fde047;
        }

        .obs-note {
            font-size: 0.9rem;
            color: #cbd5e1;
            line-height: 1.4;
        }

        .badge {
            display: inline-block;
            padding: 3px 8px;
            border-radius: 4px;
            font-size: 0.75rem;
            font-weight: bold;
            margin-top: 5px;
        }
    </style>
</head>
<body>

    <h1>⚗️ Virtual Lab: Praktikum Sel Elektrolisis</h1>
    <p class="subtitle">Simulasi Reaksi Redoks, Elektroda Inert/Aktif, dan Perubahan Warna Indikator</p>

    <div class="container">
        <!-- Panel Kontrol -->
        <div class="card">
            <div class="control-group">
                <label for="solutionSelect">1. Pilih Larutan Elektrolit:</label>
                <select id="solutionSelect" onchange="updatePreview()">
                    <option value="ki">Larutan Kalium Iodida (KI) 0,5 M</option>
                    <option value="na2so4">Larutan Natrium Sulfat (Na₂SO₄) 0,5 M</option>
                    <option value="cuso4">Larutan Tembaga(II) Sulfat (CuSO₄) 0,5 M</option>
                </select>
            </div>

            <div class="control-group">
                <label for="electrodeSelect">2. Pilih Jenis Elektroda:</label>
                <select id="electrodeSelect" onchange="updatePreview()">
                    <option value="inert">Karbon / Grafit (C) - Inert</option>
                    <option value="cu">Tembaga (Cu) - Aktif (Non-inert)</option>
                </select>
            </div>

            <div class="control-group">
                <label for="indicatorSelect">3. Pilih Indikator / Uji Tambahan:</label>
                <select id="indicatorSelect" onchange="updatePreview()">
                    <option value="pp">Fenolftalein (PP) - Uji Basa (OH⁻)</option>
                    <option value="amilum">Amilum / Kanji - Uji Iodin (I₂)</option>
                    <option value="none">Tanpa Indikator (Warna Alami Larutan)</option>
                </select>
            </div>

            <div class="btn-group">
                <button class="primary" onclick="startElectrolysis()">⚡ Nyalakan Arus Listrik</button>
                <button class="reset" onclick="resetLab()">🔄 Reset Tabung</button>
            </div>

            <div style="margin-top: 20px; font-size: 0.85rem; color: var(--text-muted);">
                <strong>Catatan Praktikum:</strong>
                <ul style="padding-left: 18px; margin-top: 5px;">
                    <li><strong>Katoda (-):</strong> Terjadi reaksi <em>Reduksi</em>.</li>
                    <li><strong>Anoda (+):</strong> Terjadi reaksi <em>Oksidasi</em>.</li>
                    <li>Indikator PP berubah menjadi <strong>merah muda (pink)</strong> jika terbentuk ion OH⁻.</li>
                    <li>Amilum berubah menjadi <strong>biru tua/ungu</strong> jika terbentuk molekul I₂.</li>
                </ul>
            </div>
        </div>

        <!-- Visualisasi Tabung U -->
        <div class="card lab-bench">
            <div class="battery">
                <span style="color: var(--cathode-color);">[-]</span>
                <span style="font-size: 0.8rem;">DC</span>
                <span style="color: var(--anode-color);">[+]</span>
            </div>
            <div class="wires"></div>

            <div class="u-tube-wrapper">
                <span class="electrode-label label-katoda">Katoda (-)</span>
                <span class="electrode-label label-anoda">Anoda (+)</span>

                <!-- Elektroda -->
                <div class="electrode cathode" id="cathodeRod">
                    <div class="deposit" id="cathodeDeposit"></div>
                </div>
                <div class="electrode anode" id="anodeRod"></div>

                <!-- Gelembung -->
                <div class="bubble-container bubble-left" id="bubblesLeft"></div>
                <div class="bubble-container bubble-right" id="bubblesRight"></div>

                <!-- Tabung U -->
                <div class="u-tube">
                    <div class="liquid-left" id="liquidLeft"></div>
                    <div class="liquid-right" id="liquidRight"></div>
                </div>
            </div>
            <div id="statusText" style="margin-top: 15px; font-weight: bold; color: var(--accent);">
                Status: Siap melakukan praktikum
            </div>
        </div>
    </div>

    <!-- Panel Persamaan Reaksi -->
    <div class="card reaction-box">
        <h3 style="margin-top: 0; color: var(--accent);">📝 Persamaan Reaksi & Pengamatan</h3>
        <div class="eq-grid">
            <div class="eq-card katoda">
                <strong style="color: var(--cathode-color);">KATODA (-) — Reaksi Reduksi</strong>
                <div class="chem-formula" id="cathodeEq">2H₂O(l) + 2e⁻ → H₂(g) + 2OH⁻(aq)</div>
                <div class="obs-note" id="cathodeObs">Pilih kombinasi dan nyalakan arus listrik untuk melihat hasil pengamatan.</div>
            </div>

            <div class="eq-card anoda">
                <strong style="color: var(--anode-color);">ANODA (+) — Reaksi Oksidasi</strong>
                <div class="chem-formula" id="anodeEq">2I⁻(aq) → I₂(aq) + 2e⁻</div>
                <div class="obs-note" id="anodeObs">Pilih kombinasi dan nyalakan arus listrik untuk melihat hasil pengamatan.</div>
            </div>
        </div>

        <div class="eq-card" style="margin-top: 15px; border-left-color: #10b981;">
            <strong style="color: #10b981;">REAKSI SEL TOTAL (REDOKS)</strong>
            <div class="chem-formula" id="totalEq">2H₂O(l) + 2I⁻(aq) → H₂(g) + 2OH⁻(aq) + I₂(aq)</div>
        </div>
    </div>

    <script>
        let bubbleIntervalLeft = null;
        let bubbleIntervalRight = null;

        // Data reaksi dan ilustrasi warna
        const experiments = {
            "ki_inert": {
                initialColor: "rgba(203, 213, 225, 0.25)", // Bening
                cathodeEq: "2H₂O(l) + 2e⁻ → H₂(g) + 2OH⁻(aq)",
                anodeEq: "2I⁻(aq) → I₂(aq) + 2e⁻",
                totalEq: "2H₂O(l) + 2I⁻(aq) → H₂(g) + 2OH⁻(aq) + I₂(aq)",
                cathodeGas: true,
                anodeGas: false,
                deposit: false,
                colors: {
                    pp: { left: "rgba(236, 72, 153, 0.75)", right: "rgba(180, 83, 9, 0.75)" }, // Pink di katoda (OH-), kuning kecokelatan di anoda (I2)
                    amilum: { left: "rgba(203, 213, 225, 0.25)", right: "rgba(30, 27, 75, 0.9)" }, // Biru tua pekat di anoda (I2 + amilum)
                    none: { left: "rgba(203, 213, 225, 0.25)", right: "rgba(180, 83, 9, 0.75)" }
                },
                obs: {
                    pp: {
                        left: "Terbentuk gelembung gas H₂ dan larutan berubah menjadi MERAH MUDA (pink) karena ion OH⁻ bersifat basa.",
                        right: "Tidak ada gelembung gas. Larutan berubah menjadi KUNING KECOKELATAN karena terbentuk molekul I₂."
                    },
                    amilum: {
                        left: "Terbentuk gelembung gas H₂. Larutan tetap bening karena amilum tidak bereaksi dengan OH⁻.",
                        right: "Larutan berubah menjadi BIRU TUA / UNGU PEKAT karena molekul I₂ bereaksi positif dengan indikator amilum."
                    },
                    none: {
                        left: "Terbentuk gelembung gas H₂ di sekitar batang karbon. Warna larutan tetap bening.",
                        right: "Larutan menguning hingga kecokelatan secara alami akibat terbentuknya iodin (I₂)."
                    }
                }
            },
            "na2so4_inert": {
                initialColor: "rgba(203, 213, 225, 0.25)",
                cathodeEq: "2H₂O(l) + 2e⁻ → H₂(g) + 2OH⁻(aq)",
                anodeEq: "2H₂O(l) → O₂(g) + 4H⁺(aq) + 4e⁻",
                totalEq: "2H₂O(l) → 2H₂(g) + O₂(g)  (Elektrolisis Air)",
                cathodeGas: true,
                anodeGas: true,
                deposit: false,
                colors: {
                    pp: { left: "rgba(236, 72, 153, 0.75)", right: "rgba(203, 213, 225, 0.25)" }, // Pink di katoda, bening asam di anoda
                    amilum: { left: "rgba(203, 213, 225, 0.25)", right: "rgba(203, 213, 225, 0.25)" },
                    none: { left: "rgba(203, 213, 225, 0.25)", right: "rgba(203, 213, 225, 0.25)" }
                },
                obs: {
                    pp: {
                        left: "Terbentuk banyak gelembung gas H₂ dan larutan menjadi MERAH MUDA karena terbentuk ion OH⁻ (basa).",
                        right: "Terbentuk gelembung gas O₂ (lebih sedikit dari katoda). Larutan tetap BENING karena ion H⁺ (asam) tidak memerahkan PP."
                    },
                    amilum: {
                        left: "Terbentuk gelembung gas H₂. Tidak terjadi perubahan warna dengan amilum.",
                        right: "Terbentuk gelembung gas O₂. Tidak terjadi perubahan warna dengan amilum."
                    },
                    none: {
                        left: "Terbentuk gelembung gas H₂ (volume 2x lebih banyak dibanding anoda).",
                        right: "Terbentuk gelembung gas O₂ di sekitar elektroda."
                    }
                }
            },
            "cuso4_inert": {
                initialColor: "rgba(56, 189, 248, 0.45)", // Biru muda Cu2+
                cathodeEq: "Cu²⁺(aq) + 2e⁻ → Cu(s)",
                anodeEq: "2H₂O(l) → O₂(g) + 4H⁺(aq) + 4e⁻",
                totalEq: "2Cu²⁺(aq) + 2H₂O(l) → 2Cu(s) + O₂(g) + 4H⁺(aq)",
                cathodeGas: false,
                anodeGas: true,
                deposit: true,
                colors: {
                    pp: { left: "rgba(56, 189, 248, 0.2)", right: "rgba(56, 189, 248, 0.2)" }, // Warna biru memudar
                    amilum: { left: "rgba(56, 189, 248, 0.2)", right: "rgba(56, 189, 248, 0.2)" },
                    none: { left: "rgba(56, 189, 248, 0.2)", right: "rgba(56, 189, 248, 0.2)" }
                },
                obs: {
                    pp: {
                        left: "Terbentuk ENDAPAN COKELAT KEMERAHAN (logam Cu) menempel di katoda. Warna biru larutan memudar.",
                        right: "Terbentuk gelembung gas O₂ dan ion H⁺ (asam). Warna biru larutan memudar dan tetap bening terhadap PP."
                    },
                    amilum: {
                        left: "Terbentuk endapan logam Cu berwarna cokelat kemerahan pada batang katoda.",
                        right: "Terbentuk gelembung gas O₂. Amilum tidak mengubah warna larutan."
                    },
                    none: {
                        left: "Ion Cu²⁺ tereduksi membentuk endapan logam Cu (cokelat kemerahan) di katoda. Warna biru CuSO₄ perlahan memudar.",
                        right: "Air teroksidasi menghasilkan gelembung gas O₂ di anoda."
                    }
                }
            },
            "cuso4_cu": {
                initialColor: "rgba(56, 189, 248, 0.45)",
                cathodeEq: "Cu²⁺(aq) + 2e⁻ → Cu(s)",
                anodeEq: "Cu(s) → Cu²⁺(aq) + 2e⁻",
                totalEq: "Cu(s) [Anoda] → Cu(s) [Katoda]  (Penyepuhan / Pemurnian)",
                cathodeGas: false,
                anodeGas: false,
                deposit: true,
                colors: {
                    pp: { left: "rgba(56, 189, 248, 0.45)", right: "rgba(56, 189, 248, 0.45)" }, // Biru tetap konstan
                    amilum: { left: "rgba(56, 189, 248, 0.45)", right: "rgba(56, 189, 248, 0.45)" },
                    none: { left: "rgba(56, 189, 248, 0.45)", right: "rgba(56, 189, 248, 0.45)" }
                },
                obs: {
                    pp: {
                        left: "Terbentuk endapan logam Cu di katoda (katoda bertambah tebal). Warna biru larutan TETAP KONSTAN.",
                        right: "Elektroda Cu (anoda) teroksidasi melarut menjadi ion Cu²⁺ (anoda terkikis). Tidak ada gas."
                    },
                    amilum: {
                        left: "Logam Cu mengendap di katoda. Konsentrasi ion Cu²⁺ tetap sehingga warna biru tidak pudar.",
                        right: "Batang tembaga anoda perlahan menipis/terkikis menjadi ion Cu²⁺."
                    },
                    none: {
                        left: "Terjadi pengendapan tembaga (Cu) pada katoda. Warna biru larutan tetap konstan karena jumlah Cu²⁺ yang tereduksi sama dengan yang teroksidasi.",
                        right: "Anoda tembaga (elektroda aktif) ikut bereaksi/melarut menjadi ion Cu²⁺ tanpa menghasilkan gas."
                    }
                }
            }
        };

        function getExperimentKey() {
            const sol = document.getElementById("solutionSelect").value;
            const elec = document.getElementById("electrodeSelect").value;

            // Jika elektroda Cu dipilih pada KI atau Na2SO4, anoda Cu tetap teroksidasi
            if (elec === "cu" && sol !== "cuso4") {
                return "custom_cu";
            }
            return `${sol}_${elec}`;
        }

        function getExperimentData() {
            const sol = document.getElementById("solutionSelect").value;
            const elec = document.getElementById("electrodeSelect").value;
            const key = getExperimentKey();

            if (key !== "custom_cu") {
                return experiments[key];
            }

            // Kasus khusus jika user memilih elektroda Cu pada larutan KI atau Na2SO4
            return {
                initialColor: "rgba(203, 213, 225, 0.25)",
                cathodeEq: "2H₂O(l) + 2e⁻ → H₂(g) + 2OH⁻(aq)",
                anodeEq: "Cu(s) → Cu²⁺(aq) + 2e⁻  (Anoda Aktif Ikut Bereaksi!)",
                totalEq: "2H₂O(l) + Cu(s) → H₂(g) + 2OH⁻(aq) + Cu²⁺(aq)",
                cathodeGas: true,
                anodeGas: false,
                deposit: false,
                colors: {
                    pp: { left: "rgba(236, 72, 153, 0.75)", right: "rgba(56, 189, 248, 0.5)" },
                    amilum: { left: "rgba(203, 213, 225, 0.25)", right: "rgba(56, 189, 248, 0.5)" },
                    none: { left: "rgba(203, 213, 225, 0.25)", right: "rgba(56, 189, 248, 0.5)" }
                },
                obs: {
                    pp: {
                        left: "Terbentuk gelembung gas H₂ dan larutan menjadi MERAH MUDA (ion OH⁻).",
                        right: "Karena menggunakan elektroda aktif (Cu), anoda teroksidasi menghasilkan ion Cu²⁺ sehingga larutan di kanan membiru!"
                    },
                    amilum: {
                        left: "Terbentuk gelembung gas H₂.",
                        right: "Anoda Cu larut menghasilkan ion Cu²⁺ (larutan berubah biru muda)."
                    },
                    none: {
                        left: "Air tereduksi menghasilkan gas H₂ dan ion OH⁻.",
                        right: "Elektroda Cu teroksidasi menghasilkan ion Cu²⁺ (warna biru muda muncul di ruang anoda)."
                    }
                }
            };
        }

        function updatePreview() {
            resetLab();
            const data = getExperimentData();
            document.getElementById("liquidLeft").style.backgroundColor = data.initialColor;
            document.getElementById("liquidRight").style.backgroundColor = data.initialColor;
            document.getElementById("cathodeEq").innerText = data.cathodeEq;
            document.getElementById("anodeEq").innerText = data.anodeEq;
            document.getElementById("totalEq").innerText = data.totalEq;

            const elec = document.getElementById("electrodeSelect").value;
            const rodColor = elec === "cu" ? "#b45309" : "#1e293b";
            document.getElementById("cathodeRod").style.backgroundColor = rodColor;
            document.getElementById("anodeRod").style.backgroundColor = rodColor;
        }

        function createBubbles(containerId) {
            const container = document.getElementById(containerId);
            return setInterval(() => {
                const bubble = document.createElement("div");
                bubble.className = "bubble";
                const size = Math.random() * 6 + 4 + "px";
                bubble.style.width = size;
                bubble.style.height = size;
                bubble.style.left = Math.random() * 25 + "px";
                container.appendChild(bubble);

                setTimeout(() => {
                    bubble.remove();
                }, 1500);
            }, 250);
        }

        function startElectrolysis() {
            resetLab();
            const data = getExperimentData();
            const ind = document.getElementById("indicatorSelect").value;

            document.getElementById("statusText").innerText = "⚡ Arus listrik mengalir! Reaksi redoks berlangsung...";
            document.getElementById("statusText").style.color = "#10b981";

            // Ubah warna larutan
            document.getElementById("liquidLeft").style.backgroundColor = data.colors[ind].left;
            document.getElementById("liquidRight").style.backgroundColor = data.colors[ind].right;

            // Tampilkan gelembung gas jika ada
            if (data.cathodeGas) {
                bubbleIntervalLeft = createBubbles("bubblesLeft");
            }
            if (data.anodeGas) {
                bubbleIntervalRight = createBubbles("bubblesRight");
            }

            // Tampilkan endapan logam di katoda jika ada
            if (data.deposit) {
                document.getElementById("cathodeDeposit").style.height = "85px";
            }

            // Update teks pengamatan
            document.getElementById("cathodeObs").innerText = data.obs[ind].left;
            document.getElementById("anodeObs").innerText = data.obs[ind].right;
        }

        function resetLab() {
            clearInterval(bubbleIntervalLeft);
            clearInterval(bubbleIntervalRight);
            document.getElementById("bubblesLeft").innerHTML = "";
            document.getElementById("bubblesRight").innerHTML = "";
            document.getElementById("cathodeDeposit").style.height = "0px";

            const data = getExperimentData();
            document.getElementById("liquidLeft").style.backgroundColor = data.initialColor;
            document.getElementById("liquidRight").style.backgroundColor = data.initialColor;

            document.getElementById("statusText").innerText = "Status: Siap melakukan praktikum";
            document.getElementById("statusText").style.color = "#38bdf8";
            document.getElementById("cathodeObs").innerText = "Klik 'Nyalakan Arus Listrik' untuk mengamati reaksi di katoda.";
            document.getElementById("anodeObs").innerText = "Klik 'Nyalakan Arus Listrik' untuk mengamati reaksi di anoda.";
        }

        // Inisialisasi awal
        updatePreview();
    </script>
</body>
</html>
