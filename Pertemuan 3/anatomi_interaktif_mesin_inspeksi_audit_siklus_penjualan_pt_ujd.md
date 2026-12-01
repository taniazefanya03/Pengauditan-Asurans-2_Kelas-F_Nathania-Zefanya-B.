<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Anatomi Interaktif Mesin Inspeksi Audit Siklus Penjualan PT UJD</title>
  <style>
    :root {
      --bg-color: #0f172a;
      --card-bg: #1e293b;
      --text-color: #f8fafc;
      --accent-green: #34d399;
      --accent-red: #f87171;
      --accent-amber: #fbbf24;
      --accent-blue: #38bdf8;
      --border-color: #334155;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Segoe UI', system-ui, sans-serif; }
    body { background-color: var(--bg-color); color: var(--text-color); padding: 20px; display: flex; flex-direction: column; gap: 20px; }

    header { text-align: center; padding: 15px; background: var(--card-bg); border: 1px solid var(--border-color); border-radius: 12px; box-shadow: 0 4px 6px -1px rgba(0,0,0,0.1); }
    header h1 { font-size: 1.5rem; color: var(--accent-blue); margin-bottom: 5px; }
    header p { font-size: 0.9rem; color: #94a3b8; }

    .main-container { display: grid; grid-template-columns: 2fr 1fr; gap: 20px; }
    @media (max-width: 900px) { .main-container { grid-template-columns: 1fr; } }

    .interactive-viewport { background: var(--card-bg); border: 1px solid var(--border-color); border-radius: 12px; padding: 20px; display: flex; flex-direction: column; align-items: center; justify-content: center; position: relative; min-height: 480px; }
    
    .controls-panel { background: var(--card-bg); border: 1px solid var(--border-color); border-radius: 12px; padding: 20px; display: flex; flex-direction: column; gap: 15px; }
    .controls-panel h2 { font-size: 1.1rem; color: var(--accent-green); border-bottom: 1px solid var(--border-color); padding-bottom: 8px; }

    .module-card { background: #0f172a; border: 1px solid var(--border-color); border-radius: 8px; padding: 12px; cursor: pointer; transition: all 0.2s ease; }
    .module-card:hover, .module-card.active { border-color: var(--accent-blue); background: #1e293b; transform: translateY(-2px); }
    .module-card h3 { font-size: 0.95rem; color: var(--accent-amber); margin-bottom: 4px; }
    .module-card p { font-size: 0.8rem; color: #94a3b8; }

    .readout-box { background: #020617; border: 1px solid var(--accent-blue); border-radius: 8px; padding: 15px; font-family: monospace; }
    .readout-row { display: flex; justify-content: space-between; margin-bottom: 8px; font-size: 0.85rem; }
    .readout-val { font-weight: bold; }
    .val-green { color: var(--accent-green); }
    .val-red { color: var(--accent-red); }
    .val-amber { color: var(--accent-amber); }
    .val-blue { color: var(--accent-blue); }

    svg { width: 100%; height: auto; max-height: 440px; filter: drop-shadow(0 10px 8px rgba(0,0,0,0.3)); }
    .iso-part { transition: transform 0.3s ease, filter 0.3s ease; cursor: pointer; transform-origin: center; }
    .iso-part:hover { filter: brightness(1.3) drop-shadow(0 0 10px rgba(56,189,248,0.5)); transform: scale(1.02); }
    .laser-beam { stroke: var(--accent-red); stroke-width: 3; stroke-dasharray: 6; animation: laserPulse 1s infinite linear; }
    @keyframes laserPulse { from { stroke-dashoffset: 12; } to { stroke-dashoffset: 0; } }

    .inspector-popup { position: absolute; bottom: 20px; left: 20px; right: 20px; background: rgba(15, 23, 42, 0.95); border: 1px solid var(--accent-blue); border-radius: 8px; padding: 15px; backdrop-filter: blur(5px); animation: fadeIn 0.3s ease; }
    .inspector-popup h4 { color: var(--accent-amber); font-size: 0.95rem; margin-bottom: 5px; }
    .inspector-popup p { font-size: 0.82rem; color: #cbd5e1; line-height: 1.4; }
    @keyframes fadeIn { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: translateY(0); } }
  </style>
</head>
<body>

  <header>
    <h1>MESIN INSPEKSI AUDIT SIKLUS PENJUALAN INTERAKTIF</h1>
    <p>Simulasi Visual Isometrik & Kalkulasi AJE Real-time — PT Utama Jaya Distribusi (PT UJD) | KAP Widjaja & Rekan</p>
  </header>

  <div class="main-container">
    <div class="interactive-viewport">
      <svg viewBox="0 0 800 500" id="anatomySvg">
        <polygon points="100,250 400,100 700,250 400,400" fill="#1e293b" stroke="#334155" stroke-width="4"/>
        <polygon points="100,250 400,400 400,430 100,280" fill="#0f172a"/>
        <polygon points="700,250 400,400 400,430 700,280" fill="#020617"/>
        <path d="M 200,200 L 500,350 M 300,150 L 600,300 M 200,300 L 500,150 M 300,350 L 600,200" stroke="#334155" stroke-width="1" stroke-dasharray="4"/>

        <g id="mod1" class="iso-part" onclick="selectModule(1)">
          <path d="M 220,210 L 280,180 L 320,200 L 260,230 Z" fill="#3b82f6"/>
          <path d="M 220,210 L 260,230 L 260,260 L 220,240 Z" fill="#1d4ed8"/>
          <path d="M 320,200 L 260,230 L 260,260 L 320,230 Z" fill="#1e40af"/>
          <circle cx="270" cy="205" r="12" fill="#fbbf24" id="ledMod1"/>
          <text x="200" y="185" fill="#fbbf24" font-size="11" font-weight="bold">Modul 1: Limit Kredit</text>
        </g>

        <g id="mod2" class="iso-part" onclick="selectModule(2)">
          <path d="M 340,150 L 400,120 L 440,140 L 380,170 Z" fill="#06b6d4"/>
          <path d="M 340,150 L 380,170 L 380,200 L 340,180 Z" fill="#0891b2"/>
          <path d="M 440,140 L 380,170 L 380,200 L 440,170 Z" fill="#0e7490"/>
          <circle cx="390" cy="145" r="10" fill="#34d399" id="ledMod2"/>
          <text x="325" y="108" fill="#06b6d4" font-size="11" font-weight="bold">Modul 2: Caliper Price List</text>
        </g>

        <g id="mod3" class="iso-part" onclick="selectModule(3)">
          <path d="M 450,220 L 530,180 L 580,205 L 500,245 Z" fill="#ef4444"/>
          <path d="M 450,220 L 500,245 L 500,280 L 450,255 Z" fill="#dc2626"/>
          <path d="M 580,205 L 500,245 L 500,280 L 580,240 Z" fill="#b91c1c"/>
          <line x1="515" y1="130" x2="515" y2="210" class="laser-beam"/>
          <text x="485" y="168" fill="#f87171" font-size="11" font-weight="bold">Modul 3: Cutoff & Sham</text>
        </g>

        <g id="mod4" class="iso-part" onclick="selectModule(4)">
          <path d="M 330,280 L 410,240 L 450,260 L 370,300 Z" fill="#8b5cf6"/>
          <path d="M 330,280 L 370,300 L 370,330 L 330,310 Z" fill="#7c3aed"/>
          <path d="M 450,260 L 370,300 L 370,330 L 450,290 Z" fill="#6d28d9"/>
          <circle cx="390" cy="270" r="10" fill="#fbbf24" id="ledMod4"/>
          <text x="315" y="328" fill="#a78bfa" font-size="11" font-weight="bold">Modul 4: Kas & Write-off</text>
        </g>
      </svg>

      <div id="inspectorPopup" class="inspector-popup">
        <h4 id="popupTitle">Pilih Modul Inspeksi di Samping</h4>
        <p id="popupDesc">Klik salah satu modul pada ilustrasi isometrik atau panel kontrol untuk menginspeksi temuan uji substantif siklus penjualan PT Utama Jaya Distribusi (PT UJD) beserta dampak AJE-nya.</p>
      </div>
    </div>

    <div class="controls-panel">
      <h2>Modul Inspeksi Audit (KKP B.100 - B.210)</h2>
      
      <div class="module-card active" id="cardMod1" onclick="selectModule(1)">
        <h3>1. Katup Limit Kredit (CUST-002)</h3>
        <p>Bypass Limit Kredit PT Sumatra Mart (Faktur INV/2024/12-102 Rp 550M; Total Saldo Rp 950M vs Limit Rp 400M).</p>
      </div>

      <div class="module-card" id="cardMod2" onclick="selectModule(2)">
        <h3>2. Caliper Master Price List (INV/2024/12-104)</h3>
        <p>Overpricing PT Celebes Logistik: Billed Rp 410M vs Price List Rp 380M (Overbilled Rp 30 Juta — Usul AJE 2).</p>
      </div>

      <div class="module-card" id="cardMod3" onclick="selectModule(3)">
        <h3>3. Laser Cutoff & Sham Sales Ejector</h3>
        <p>INV/2024/12-103 PT Borneo Grosir Tanpa BL (-Rp 890M, AJE 1) & INV/2025/01-002 PT Jawa Makmur Unbilled (+Rp 630M, AJE 3).</p>
      </div>

      <div class="module-card" id="cardMod4" onclick="selectModule(4)">
        <h3>4. Pewaktu Kas & Write-Off (JV-12-05)</h3>
        <p>Penghapusan piutang PT Nusa Indah Rp 150M tanpa otorisasi CFO & penahanan setoran kas 8 hari (CR-2024-1202).</p>
      </div>

      <h2>Live Audit Readout (KKP B.210 & C.100)</h2>
      <div class="readout-box">
        <div class="readout-row">
          <span>Penjualan Unaudited:</span>
          <span class="readout-val" id="unauditedSalesVal">Rp 12.500.000.000</span>
        </div>
        <div class="readout-row">
          <span>Koreksi AJE Netto Penjualan:</span>
          <span class="readout-val val-red" id="netAjeVal">-Rp 290.000.000</span>
        </div>
        <div class="readout-row" style="border-top: 1px solid #334155; padding-top: 5px; margin-top: 5px;">
          <span>Penjualan Audited:</span>
          <span class="readout-val val-green" id="auditedSalesVal">Rp 12.210.000.000</span>
        </div>
        <div class="readout-row">
          <span>Piutang Usaha Audited:</span>
          <span class="readout-val val-blue" id="auditedArVal">Rp 3.462.100.000</span>
        </div>
        <div class="readout-row">
          <span>Utang PPN Keluaran Audited:</span>
          <span class="readout-val val-amber" id="vatVal">Rp 177.100.000</span>
        </div>
      </div>
    </div>
  </div>

  <script>
    const moduleDetails = {
      1: {
        title: "Modul 1: Katup Limit Kredit — PT Sumatra Mart (CUST-002)",
        desc: "Ditemukan transaksi INV/2024/12-102 sebesar Rp 550.000.000 tetap diproses dan di-approve manual oleh staf penjualan meski saldo piutang PT Sumatra Mart mencapai Rp 950.000.000 (melampaui limit kredit Rp 400.000.000). Dicatat sebagai Defisiensi Pengendalian (TOC) pada KKP B.100 dan evaluasi kolektibilitas.",
        ajeNet: "-Rp 290.000.000",
        auditedSales: "Rp 12.210.000.000",
        auditedAr: "Rp 3.462.100.000",
        vat: "Rp 177.100.000"
      },
      2: {
        title: "Modul 2: Caliper Master Price List — PT Celebes Logistik (INV/2024/12-104)",
        desc: "Pengujian akurasi harga pada INV/2024/12-104 (Rp 410.000.000) menemukan penetapan harga satuan melebihi Master Price List resmi ERP sebesar Rp 30.000.000 (melanggar Asersi Accuracy). Usulan AJE 2: (Dr.) Penjualan Rp 30.000.000 / (Cr.) Piutang Usaha - PT Celebes Logistik Rp 30.000.000.",
        ajeNet: "-Rp 290.000.000",
        auditedSales: "Rp 12.210.000.000",
        auditedAr: "Rp 3.462.100.000",
        vat: "Rp 177.100.000"
      },
      3: {
        title: "Modul 3: Laser Cutoff & Sham Sales Ejector (INV/2024/12-103 & INV/2025/01-002)",
        desc: "Ejeksi penjualan fiktif/prematur INV/2024/12-103 PT Borneo Grosir (Rp 890M + PPN Rp 97,9M = Rp 987,9M) tanpa Surat Jalan/BL (AJE 1), serta pencatatan unbilled shipment INV/2025/01-002 PT Jawa Makmur sebesar Rp 630M yang dikirim 30 Des 2024 syarat FOB Shipping Point (AJE 3). Dampak bersih koreksi penjualan: -Rp 290.000.000.",
        ajeNet: "-Rp 290.000.000",
        auditedSales: "Rp 12.210.000.000",
        auditedAr: "Rp 3.462.100.000",
        vat: "Rp 177.100.000"
      },
      4: {
        title: "Modul 4: Pewaktu Kas & Write-Off Tanpa Otorisasi (JV-12-05 & CR-2024-1202)",
        desc: "Ditemukan penghapusan piutang PT Nusa Indah sebesar Rp 150.000.000 (JV-12-05) tanpa otorisasi tertulis Direktur Keuangan, serta penahanan setoran kas CR-2024-1202 (CV Cahaya Mandiri Rp 180M) selama 8 hari akibat kasir merangkap akses Buku Pembantu Piutang tanpa Prelisting Kas harian.",
        ajeNet: "-Rp 290.000.000",
        auditedSales: "Rp 12.210.000.000",
        auditedAr: "Rp 3.462.100.000",
        vat: "Rp 177.100.000"
      }
    };

    function selectModule(modId) {
      document.querySelectorAll('.module-card').forEach(card => card.classList.remove('active'));
      const card = document.getElementById(`cardMod${modId}`);
      if (card) card.classList.add('active');

      const mod = moduleDetails[modId];
      document.getElementById('popupTitle').innerText = mod.title;
      document.getElementById('popupDesc').innerText = mod.desc;
      document.getElementById('netAjeVal').innerText = mod.ajeNet;
      document.getElementById('auditedSalesVal').innerText = mod.auditedSales;
      document.getElementById('auditedArVal').innerText = mod.auditedAr;
      document.getElementById('vatVal').innerText = mod.vat;
    }

    window.onload = function() {
      selectModule(1);
    };
  </script>
</body>
</html>
