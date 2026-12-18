<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Экологический мониторинг снежного покрова — с. п. Али-Юрт</title>
  <link rel="stylesheet" href="https://unpkg.com" />
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Arial, sans-serif;
      background: #f4f7f6;
      color: #1e293b;
      display: flex;
      flex-direction: column;
      height: 100vh;
    }
    header {
      background: #0f766e;
      color: #ffffff;
      padding: 14px 20px;
      box-shadow: 0 2px 6px rgba(0,0,0,0.15);
      z-index: 1000;
    }
    header h1 { font-size: 18px; font-weight: 700; margin-bottom: 4px; }
    header p { font-size: 13px; opacity: 0.9; }
    .toolbar {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      padding: 10px 20px;
      background: #ffffff;
      border-bottom: 1px solid #e2e8f0;
      align-items: center;
      z-index: 999;
    }
    .toolbar span { font-size: 13px; font-weight: 600; color: #475569; margin-right: 4px; }
    .filter-btn {
      border: 1px solid #cbd5e1;
      background: #f8fafc;
      color: #334155;
      padding: 6px 12px;
      border-radius: 20px;
      font-size: 13px;
      cursor: pointer;
      transition: all 0.2s;
    }
    .filter-btn:hover { background: #e2e8f0; }
    .filter-btn.active {
      background: #0f766e;
      color: #ffffff;
      border-color: #0f766e;
    }
    .main-container {
      display: flex;
      flex: 1;
      overflow: hidden;
    }
    #map { flex: 1; height: 100%; }
    .sidebar {
      width: 340px;
      background: #ffffff;
      border-left: 1px solid #e2e8f0;
      overflow-y: auto;
      padding: 16px;
    }
    .sidebar h2 { font-size: 15px; margin-bottom: 12px; color: #0f172a; }
    .point-card {
      border: 1px solid #e2e8f0;
      border-radius: 10px;
      padding: 12px;
      margin-bottom: 10px;
      cursor: pointer;
      transition: transform 0.15s, box-shadow 0.15s;
    }
    .point-card:hover {
      transform: translateY(-1px);
      box-shadow: 0 4px 10px rgba(0,0,0,0.06);
    }
    .point-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 6px;
    }
    .point-title { font-weight: 700; font-size: 14px; }
    .badge {
      font-size: 11px;
      font-weight: 600;
      padding: 3px 8px;
      border-radius: 12px;
      color: #fff;
    }
    .badge-clean { background: #16a34a; }
    .badge-moderate { background: #d97706; }
    .badge-high { background: #dc2626; }
    .point-desc { font-size: 12.5px; color: #475569; line-height: 1.4; }
    .legend {
      background: #ffffff;
      padding: 10px 12px;
      border-radius: 8px;
      box-shadow: 0 2px 8px rgba(0,0,0,0.15);
      font-size: 12px;
      line-height: 1.6;
    }
    .legend-item { display: flex; align-items: center; gap: 8px; }
    .dot { width: 12px; height: 12px; border-radius: 50%; display: inline-block; }
    .popup-table { width: 100%; border-collapse: collapse; margin-top: 8px; font-size: 12.5px; }
    .popup-table td { padding: 4px 0; border-bottom: 1px solid #f1f5f9; }
    .popup-table td:first-child { font-weight: 600; color: #475569; padding-right: 10px; }
    @media (max-width: 768px) {
      .main-container { flex-direction: column; }
      .sidebar { width: 100%; height: 42%; border-left: none; border-top: 1px solid #e2e8f0; }
    }
  </style>
</head>
<body>

<header>
  <h1>Снежный покров как индикатор загрязнения атмосферного воздуха</h1>
  <p>Интерактивная карта экологического мониторинга • с. п. Али-Юрт (Назрановский район)</p>
</header>

<div class="toolbar">
  <span>Уровень нагрузки:</span>
  <button class="filter-btn active" onclick="filterPoints('all', this)">Все точки (5)</button>
  <button class="filter-btn" onclick="filterPoints('clean', this)">Чистая зона</button>
  <button class="filter-btn" onclick="filterPoints('moderate', this)">Умеренное загрязнение</button>
  <button class="filter-btn" onclick="filterPoints('high', this)">Максимальное загрязнение</button>
</div>

<div class="main-container">
  <div id="map"></div>
  <aside class="sidebar">
    <h2>Точки отбора проб (Т1–Т5)</h2>
    <div id="cards-container"></div>
  </aside>
</div>

<script src="https://unpkg.com"></script>
<script>
  const pointsData = [
    {
      id: "Т1",
      name: "Т1. Частный дом (жилой двор)",
      address: "ул. Ч. Ахриева, с. п. Али-Юрт",
      coords: [43.1430, 44.8542],
      level: "clean",
      levelLabel: "Низкое загрязнение",
      color: "#16a34a",
      ph: "6.8 (нейтральная среда)",
      transparency: "Высокая (вода прозрачная)",
      sediment: "Минимальный (единичные песчинки)",
      conclusion: "Жилой сектор вдали от интенсивного потока машин характеризуется благоприятной экологической обстановкой."
    },
    {
      id: "Т2",
      name: "Т2. Территория школы (рядом с мечетью)",
      address: "ГБОУ «Гимназия Назрановского района», ул. Х. Нурадилова, 15",
      coords: [43.1414, 44.8473],
      level: "moderate",
      levelLabel: "Умеренное загрязнение",
      color: "#d97706",
      ph: "6.5 (слабокислая / близкая к норме)",
      transparency: "Средняя (лёгкая мутность)",
      sediment: "Незначительный тёмный осадок",
      conclusion: "Влияние подъезжающего транспорта в утренние и дневные часы; рекомендуется усиление защитной зелёной полосы."
    },
    {
      id: "Т3",
      name: "Т3. Зелёная (парковая) зона у мечети",
      address: "Фоновый участок, центр с. п. Али-Юрт",
      coords: [43.1422, 44.8482],
      level: "clean",
      levelLabel: "Эталонная чистота",
      color: "#16a34a",
      ph: "7.0 (строго нейтральная среда)",
      transparency: "Максимальная (кристально прозрачная)",
      sediment: "Практически отсутствует",
      conclusion: "Древесно-кустарниковая растительность эффективно задерживает пыль и очищает приземный слой воздуха."
    },
    {
      id: "Т4",
      name: "Т4. Обочина дороги по ул. Ахриева",
      address: "Придорожная полоса, ул. Ч. Ахриева",
      coords: [43.1416, 44.8551],
      level: "high",
      levelLabel: "Максимальное загрязнение",
      color: "#dc2626",
      ph: "6.1 (повышенная кислотность)",
      transparency: "Низкая (мутная талая вода)",
      sediment: "Обильный тёмный осадок, сажа, взвесь",
      conclusion: "Основной источник загрязнения — выхлопные газы автотранспорта и истирание дорожного полотна и шин."
    },
    {
      id: "Т5",
      name: "Т5. Территория у магазина напротив мечети",
      address: "Торговая зона в центре с. п. Али-Юрт",
      coords: [43.1428, 44.8485],
      level: "moderate",
      levelLabel: "Умеренное загрязнение",
      color: "#d97706",
      ph: "6.4 (близкая к нейтральной)",
      transparency: "Ниже средней",
      sediment: "Заметные взвешенные частицы",
      conclusion: "Загрязнение связано с регулярной парковкой автомобилей посетителей и высокой проходимостью."
    }
  ];

  const map = L.map('map').setView([43.1422, 44.8510], 16);

  L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
    maxZoom: 19,
    attribution: '&copy; OpenStreetMap'
  }).addTo(map);

  const markersMap = {};

  function createCustomIcon(color, label) {
    return L.divIcon({
      className: 'custom-pin',
      html: `<div style="
        background:${color};
        color:#fff;
        font-weight:700;
        font-size:12px;
        width:32px;
        height:32px;
        border-radius:50%;
        display:flex;
        align-items:center;
        justify-content:center;
        border:3px solid #fff;
        box-shadow:0 2px 6px rgba(0,0,0,0.35);
      ">${label}</div>`,
      iconSize: [32, 32],
      iconAnchor: [16, 16]
    });
  }

  function renderUI(filter = 'all') {
    const container = document.getElementById('cards-container');
    container.innerHTML = '';

    pointsData.forEach(pt => {
      if (markersMap[pt.id]) {
        map.removeLayer(markersMap[pt.id]);
      }

      if (filter !== 'all' && pt.level !== filter) return;

      const popupHtml = `
        <div style="min-width:230px;">
          <h3 style="font-size:14px; margin-bottom:4px; color:#0f172a;">${pt.name}</h3>
          <div style="font-size:11.5px; color:#64748b; margin-bottom:6px;">${pt.address}</div>
          <span style="display:inline-block; background:${pt.color}; color:#fff; font-size:11px; padding:2px 8px; border-radius:10px; font-weight:600;">
            ${pt.levelLabel}
          </span>
          <table class="popup-table">
            <tr><td>Кислотность (pH):</td><td>${pt.ph}</td></tr>
            <tr><td>Прозрачность:</td><td>${pt.transparency}</td></tr>
            <tr><td>Осадок и взвесь:</td><td>${pt.sediment}</td></tr>
          </table>
          <p style="font-size:12px; margin-top:8px; color:#334155;"><b>Вывод:</b> ${pt.conclusion}</p>
        </div>
      `;

      const marker = L.marker(pt.coords, { icon: createCustomIcon(pt.color, pt.id) })
        .addTo(map)
        .bindPopup(popupHtml);

      markersMap[pt.id] = marker;

      const badgeClass = pt.level === 'clean' ? 'badge-clean' : (pt.level === 'moderate' ? 'badge-moderate' : 'badge-high');
      const card = document.createElement('div');
      card.className = 'point-card';
      card.innerHTML = `
        <div class="point-header">
          <span class="point-title">${pt.name}</span>
          <span class="badge ${badgeClass}">${pt.levelLabel}</span>
        </div>
        <div class="point-desc">
          <b>pH:</b> ${pt.ph}<br/>
          <b>Осадок:</b> ${pt.sediment}
        </div>
      `;
      card.onclick = () => {
        map.setView(pt.coords, 17);
        marker.openPopup();
      };
      container.appendChild(card);
    });
  }

  function filterPoints(level, btn) {
    document.querySelectorAll('.filter-btn').forEach(b => b.classList.remove('active'));
    btn.classList.add('active');
    renderUI(level);
  }

  const legend = L.control({ position: 'bottomleft' });
  legend.onAdd = function () {
    const div = L.DomUtil.create('div', 'legend');
    div.innerHTML = `
      <div style="font-weight:700; margin-bottom:4px;">Шкала загрязнения</div>
      <div class="legend-item"><span class="dot" style="background:#16a34a;"></span> Чистая / фоновая зона</div>
      <div class="legend-item"><span class="dot" style="background:#d97706;"></span> Умеренная нагрузка</div>
      <div class="legend-item"><span class="dot" style="background:#dc2626;"></span> Высокое загрязнение</div>
    `;
    return div;
  };
  legend.addTo(map);

  renderUI('all');
</script>
</body>
</html>
