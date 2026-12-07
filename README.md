# malinche-reservas

<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>La Malinche · Cantina de Hacienda</title>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>
  <style>
    :root {
      --bg-canvas: #f3ece1;
      --bg-surface: #fbf8f3;
      --bg-card: #ffffff;
      --wood-dark: #452917;
      --wood-mid: #784828;
      --wood-soft: #efe3d2;
      --stone: #dfd7cb;
      --stone-dark: #887e71;
      --terracotta: #b84e29;
      --terracotta-dark: #8e3718;
      --terracotta-soft: #f8e6df;
      --avail-bg: #edf5eb;
      --avail-border: #55884e;
      --avail-text: #2a5224;
      --busy-bg: #f1eae6;
      --busy-border: #b3a499;
      --busy-text: #73665d;
      --ink: #231811;
      --ink-muted: #5e5046;
      --border: #ddd1c1;
      --radius-lg: 16px;
      --radius-md: 10px;
      --radius-sm: 8px;
      --shadow: 0 10px 28px rgba(35, 24, 17, 0.07);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
      background-color: var(--bg-canvas);
      color: var(--ink);
      line-height: 1.45;
      padding: 16px;
    }

    .app-shell {
      max-width: 1280px;
      margin: 0 auto;
      background: var(--bg-surface);
      border: 1px solid var(--border);
      border-radius: var(--radius-lg);
      box-shadow: var(--shadow);
      overflow: hidden;
    }

    /* Header compacto */
    .module-header {
      padding: 16px 24px;
      border-bottom: 1px solid var(--border);
      background: linear-gradient(90deg, #f8f1e6 0%, #ede0ce 100%);
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
    }

    .brand-title {
      font-size: 1.2rem;
      font-weight: 800;
      color: var(--wood-dark);
      letter-spacing: 0.02em;
    }

    .brand-subtitle {
      font-size: 0.84rem;
      color: var(--ink-muted);
    }

    .header-controls {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 10px;
    }

    .role-tabs {
      display: inline-flex;
      background: var(--bg-card);
      border: 1px solid var(--border);
      border-radius: 999px;
      padding: 3px;
    }

    .role-tab {
      border: none;
      background: transparent;
      color: var(--ink-muted);
      font-size: 0.8rem;
      font-weight: 700;
      padding: 6px 14px;
      border-radius: 999px;
      cursor: pointer;
      transition: all 0.15s ease;
    }

    .role-tab.active {
      background: var(--wood-dark);
      color: #ffffff;
    }

    .date-pill {
      display: inline-flex;
      align-items: center;
      gap: 7px;
      background: var(--bg-card);
      border: 1px solid var(--border);
      padding: 6px 12px;
      border-radius: 999px;
      font-size: 0.8rem;
      font-weight: 700;
      color: var(--wood-dark);
    }

    .live-dot {
      width: 8px;
      height: 8px;
      border-radius: 50%;
      background: var(--avail-border);
    }

    /* Vista Verificación QR (cuando se abre desde enlace escaneado) */
    .verify-banner {
      display: none;
      padding: 24px;
      background: #fffcf7;
      border-bottom: 2px solid var(--wood-mid);
    }

    .verify-banner.active {
      display: block;
    }

    .verify-card {
      max-width: 680px;
      margin: 0 auto;
      background: var(--bg-card);
      border: 2px solid var(--avail-border);
      border-radius: var(--radius-lg);
      padding: 22px;
      box-shadow: var(--shadow);
    }

    .verify-badge {
      display: inline-block;
      background: var(--avail-bg);
      color: var(--avail-text);
      border: 1px solid var(--avail-border);
      font-size: 0.78rem;
      font-weight: 800;
      padding: 4px 10px;
      border-radius: 999px;
      margin-bottom: 10px;
      letter-spacing: 0.03em;
    }

    .verify-title {
      font-size: 1.3rem;
      font-weight: 800;
      color: var(--wood-dark);
      margin-bottom: 14px;
    }

    .verify-grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 12px;
      margin-bottom: 16px;
    }

    @media (max-width: 560px) {
      .verify-grid {
        grid-template-columns: 1fr;
      }
    }

    .verify-item {
      background: var(--bg-surface);
      border: 1px solid var(--border);
      border-radius: var(--radius-sm);
      padding: 10px 12px;
    }

    .verify-label {
      font-size: 0.74rem;
      font-weight: 700;
      color: var(--ink-muted);
      text-transform: uppercase;
      letter-spacing: 0.03em;
    }

    .verify-value {
      font-size: 0.96rem;
      font-weight: 800;
      color: var(--ink);
      margin-top: 2px;
    }

    /* Vistas principales */
    .view-section {
      display: none;
    }

    .view-section.active {
      display: block;
    }

    .split-grid {
      display: grid;
      grid-template-columns: 1.2fr 1fr;
      gap: 20px;
      padding: 20px;
      align-items: start;
    }

    @media (max-width: 960px) {
      .split-grid {
        grid-template-columns: 1fr;
      }
    }

    .panel {
      background: var(--bg-card);
      border: 1px solid var(--border);
      border-radius: var(--radius-lg);
      padding: 18px;
      display: flex;
      flex-direction: column;
      gap: 14px;
    }

    .panel-top {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
    }

    .panel-heading {
      font-size: 1.02rem;
      font-weight: 800;
      color: var(--wood-dark);
    }

    .legend {
      display: flex;
      flex-wrap: wrap;
      gap: 12px;
      font-size: 0.78rem;
      color: var(--ink-muted);
    }

    .legend-item {
      display: inline-flex;
      align-items: center;
      gap: 6px;
    }

    .swatch {
      width: 13px;
      height: 13px;
      border-radius: 4px;
      border: 1.5px solid transparent;
    }

    .swatch.avail {
      background: var(--avail-bg);
      border-color: var(--avail-border);
    }

    .swatch.busy {
      background: var(--busy-bg);
      border-color: var(--busy-border);
    }

    .swatch.selected {
      background: var(--terracotta);
      border-color: var(--terracotta-dark);
    }

    /* Croquis interactivo */
    .floorplan {
      background: #ede4d6;
      border: 2px solid var(--wood-mid);
      border-radius: var(--radius-md);
      padding: 14px;
      display: flex;
      flex-direction: column;
      gap: 12px;
    }

    .hacienda-vista {
      background: #e1d2bc;
      border: 1px dashed var(--wood-mid);
      border-radius: var(--radius-sm);
      padding: 8px 10px;
      text-align: center;
      font-size: 0.78rem;
      font-weight: 800;
      color: var(--wood-dark);
      letter-spacing: 0.04em;
    }

    .zones-row {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 10px;
    }

    @media (max-width: 720px) {
      .zones-row {
        grid-template-columns: 1fr;
      }
    }

    .zone-box {
      background: var(--bg-surface);
      border: 1.5px solid var(--stone-dark);
      border-radius: var(--radius-md);
      padding: 10px;
      display: flex;
      flex-direction: column;
      gap: 8px;
    }

    .zone-box.active-zone {
      border-color: var(--terracotta);
      box-shadow: 0 0 0 2px rgba(184, 78, 41, 0.15);
    }

    .zone-title {
      font-size: 0.85rem;
      font-weight: 800;
      color: var(--wood-dark);
      padding-bottom: 6px;
      border-bottom: 1px solid var(--border);
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 6px;
    }

    .zone-count {
      font-size: 0.72rem;
      font-weight: 700;
      padding: 2px 7px;
      border-radius: 999px;
      background: var(--stone);
      color: var(--ink);
      white-space: nowrap;
    }

    .spots-grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 7px;
    }

    .spot-btn {
      border-radius: var(--radius-sm);
      padding: 8px 6px;
      font-size: 0.76rem;
      font-weight: 700;
      text-align: center;
      cursor: pointer;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 2px;
      transition: transform 0.12s ease;
    }

    .spot-btn.available {
      background: var(--avail-bg);
      border: 1.5px solid var(--avail-border);
      color: var(--avail-text);
    }

    .spot-btn.available:hover {
      transform: translateY(-1px);
    }

    .spot-btn.occupied {
      background: var(--busy-bg);
      border: 1.5px solid var(--busy-border);
      color: var(--busy-text);
      cursor: not-allowed;
      opacity: 0.82;
    }

    .spot-btn.selected {
      background: var(--terracotta);
      border: 1.5px solid var(--terracotta-dark);
      color: #ffffff;
    }

    .spot-cap {
      font-size: 0.68rem;
      opacity: 0.92;
    }

    .stone-core {
      background: var(--stone);
      border: 1px solid var(--stone-dark);
      border-radius: var(--radius-sm);
      padding: 8px 12px;
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      gap: 8px;
      font-size: 0.78rem;
      color: var(--ink-muted);
    }

    /* Formulario de reservación */
    .mode-switch {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 10px;
    }

    .mode-btn {
      padding: 10px 12px;
      border-radius: var(--radius-md);
      border: 1.5px solid var(--border);
      background: var(--bg-surface);
      color: var(--ink);
      font-size: 0.84rem;
      font-weight: 700;
      cursor: pointer;
    }

    .mode-btn.active {
      background: var(--terracotta-soft);
      border-color: var(--terracotta);
      color: var(--terracotta-dark);
    }

    .mode-note {
      background: var(--bg-surface);
      border-left: 3px solid var(--wood-mid);
      padding: 9px 12px;
      border-radius: 0 var(--radius-sm) var(--radius-sm) 0;
      font-size: 0.8rem;
      color: var(--ink-muted);
    }

    .form-row-2 {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 12px;
    }

    @media (max-width: 520px) {
      .form-row-2 {
        grid-template-columns: 1fr;
      }
    }

    .field {
      display: flex;
      flex-direction: column;
      gap: 5px;
    }

    label {
      font-size: 0.8rem;
      font-weight: 700;
      color: var(--wood-dark);
    }

    select,
    input[type="date"],
    input[type="text"],
    input[type="password"] {
      width: 100%;
      padding: 9px 12px;
      border-radius: var(--radius-sm);
      border: 1.5px solid var(--border);
      background: var(--bg-surface);
      color: var(--ink);
      font-size: 0.88rem;
      font-family: inherit;
    }

    select:focus,
    input:focus {
      outline: none;
      border-color: var(--terracotta);
    }

    .guests-control {
      display: flex;
      align-items: center;
      justify-content: space-between;
      border: 1.5px solid var(--border);
      border-radius: var(--radius-sm);
      background: var(--bg-surface);
      padding: 5px 10px;
    }

    .step-btn {
      width: 30px;
      height: 30px;
      border-radius: var(--radius-sm);
      border: 1px solid var(--border);
      background: var(--bg-card);
      color: var(--wood-dark);
      font-size: 1rem;
      font-weight: 800;
      cursor: pointer;
    }

    .guests-val {
      font-weight: 800;
      font-size: 0.92rem;
    }

    .tolerance-box {
      display: flex;
      align-items: flex-start;
      gap: 10px;
      background: #fbf2ec;
      border: 1px solid #e6c6b6;
      border-radius: var(--radius-sm);
      padding: 10px 12px;
      font-size: 0.8rem;
      cursor: pointer;
    }

    .tolerance-box input[type="checkbox"] {
      margin-top: 2px;
      width: 16px;
      height: 16px;
      accent-color: var(--terracotta);
      flex-shrink: 0;
    }

    .summary-box {
      border-top: 1px solid var(--border);
      padding-top: 12px;
      display: flex;
      flex-direction: column;
      gap: 6px;
      font-size: 0.84rem;
    }

    .summary-line {
      display: flex;
      justify-content: space-between;
      gap: 10px;
    }

    .summary-total {
      font-size: 0.95rem;
      font-weight: 800;
      color: var(--wood-dark);
    }

    .cta-btn {
      width: 100%;
      padding: 13px 16px;
      border: none;
      border-radius: var(--radius-md);
      background: var(--terracotta);
      color: #ffffff;
      font-size: 0.9rem;
      font-weight: 800;
      letter-spacing: 0.02em;
      cursor: pointer;
      transition: background-color 0.15s ease;
    }

    .cta-btn:hover {
      background: var(--terracotta-dark);
    }

    .secondary-btn {
      padding: 8px 12px;
      border-radius: var(--radius-sm);
      border: 1px solid var(--border);
      background: var(--bg-surface);
      color: var(--wood-dark);
      font-size: 0.78rem;
      font-weight: 700;
      cursor: pointer;
    }

    .feedback-msg {
      font-size: 0.8rem;
      font-weight: 600;
      color: var(--terracotta-dark);
      min-height: 18px;
    }

    /* Boleto QR real */
    .ticket-modal {
      border: 2px solid var(--wood-mid);
      background: #fffdf9;
      border-radius: var(--radius-md);
      padding: 14px;
      display: none;
    }

    .ticket-modal.visible {
      display: block;
    }

    .ticket-head {
      display: flex;
      justify-content: space-between;
      align-items: center;
      border-bottom: 1px dashed var(--border);
      padding-bottom: 8px;
      margin-bottom: 10px;
    }

    .ticket-code {
      font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
      font-size: 0.8rem;
      font-weight: 800;
      background: var(--terracotta-soft);
      color: var(--terracotta-dark);
      padding: 3px 8px;
      border-radius: 6px;
    }

    .ticket-body {
      display: flex;
      gap: 14px;
      align-items: center;
      flex-wrap: wrap;
    }

    .qr-box {
      background: #ffffff;
      padding: 8px;
      border: 1px solid var(--border);
      border-radius: var(--radius-sm);
      display: inline-flex;
      align-items: center;
      justify-content: center;
      min-width: 136px;
      min-height: 136px;
    }

    .ticket-details {
      flex: 1;
      min-width: 180px;
      font-size: 0.82rem;
      display: flex;
      flex-direction: column;
      gap: 4px;
    }

    .share-url-row {
      margin-top: 10px;
      padding-top: 10px;
      border-top: 1px dashed var(--border);
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      align-items: center;
    }

    /* Panel Propietario */
    .owner-wrap {
      padding: 20px;
      display: flex;
      flex-direction: column;
      gap: 18px;
    }

    .owner-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 18px;
      align-items: start;
    }

    @media (max-width: 900px) {
      .owner-grid {
        grid-template-columns: 1fr;
      }
    }

    .spot-toggle-list {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(125px, 1fr));
      gap: 8px;
    }

    .toggle-spot-btn {
      padding: 9px 10px;
      border-radius: var(--radius-sm);
      border: 1.5px solid var(--border);
      font-size: 0.78rem;
      font-weight: 800;
      cursor: pointer;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .toggle-spot-btn.is-busy {
      background: var(--busy-bg);
      border-color: var(--busy-border);
      color: var(--busy-text);
    }

    .toggle-spot-btn.is-free {
      background: var(--avail-bg);
      border-color: var(--avail-border);
      color: var(--avail-text);
    }

    .bookings-list {
      display: flex;
      flex-direction: column;
      gap: 10px;
    }

    .booking-item {
      border: 1px solid var(--border);
      background: var(--bg-surface);
      border-radius: var(--radius-sm);
      padding: 10px 12px;
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
      font-size: 0.82rem;
    }

    .booking-actions {
      display: flex;
      gap: 6px;
      flex-wrap: wrap;
    }

    .scanner-video-wrap {
      display: none;
      margin-top: 8px;
      border-radius: var(--radius-sm);
      overflow: hidden;
      border: 1.5px solid var(--wood-mid);
      background: #1a120d;
    }

    .scanner-video-wrap.active {
      display: block;
    }

    video {
      width: 100%;
      max-height: 240px;
      object-fit: cover;
      display: block;
    }

    .owner-verify-result {
      background: var(--bg-surface);
      border: 1px solid var(--border);
      border-radius: var(--radius-sm);
      padding: 10px 12px;
      font-size: 0.82rem;
      display: none;
    }

    .owner-verify-result.visible {
      display: block;
    }
  </style>
</head>
<body>
  <main class="app-shell">
    <header class="module-header">
      <div>
        <h1 class="brand-title">LA MALINCHE · CANTINA DE HACIENDA</h1>
        <p class="brand-subtitle">Reservación en tiempo real y control de acceso QR</p>
      </div>
      <div class="header-controls">
        <div class="role-tabs" role="tablist" aria-label="Selector de vista">
          <button type="button" class="role-tab active" id="tabClient">Vista Cliente</button>
          <button type="button" class="role-tab" id="tabOwner">Panel Propietario</button>
        </div>
        <div class="date-pill">
          <span class="live-dot"></span>
          <span id="liveDateLabel">7 de diciembre de 2026</span>
        </div>
      </div>
    </header>

    <!-- PANTALLA AUTOMÁTICA AL ESCANEAR UN BOLETO QR -->
    <section class="verify-banner" id="verifyBanner" aria-live="polite">
      <div class="verify-card">
        <span class="verify-badge">PASE DE RESERVACIÓN VERIFICADO</span>
        <h2 class="verify-title" id="vTitle">Reservación Confirmada</h2>
        <div class="verify-grid" id="vGrid"></div>
        <button type="button" class="cta-btn" id="closeVerifyBtn">
          IR AL MÓDULO DE RESERVACIONES
        </button>
      </div>
    </section>

    <!-- VISTA CLIENTE -->
    <section class="view-section active" id="clientSection">
      <div class="split-grid">
        <!-- Mitad izquierda: Croquis interactivo -->
        <div class="panel">
          <div class="panel-top">
            <h2 class="panel-heading">Croquis de Disponibilidad</h2>
            <div class="legend">
              <span class="legend-item"><span class="swatch avail"></span>Disponible</span>
              <span class="legend-item"><span class="swatch busy"></span>Ocupado</span>
              <span class="legend-item"><span class="swatch selected"></span>Seleccionado</span>
            </div>
          </div>

          <div class="floorplan">
            <div class="hacienda-vista">VISTA HACIA LA HACIENDA · ACCESO PRINCIPAL</div>
            <div class="zones-row">
              <div class="zone-box" id="box-salon">
                <div class="zone-title">
                  <span>Salón Flexible</span>
                  <span class="zone-count" id="count-salon">0 disp.</span>
                </div>
                <div class="spots-grid" id="spots-salon"></div>
              </div>

              <div class="zone-box" id="box-barra">
                <div class="zone-title">
                  <span>Barra Larga</span>
                  <span class="zone-count" id="count-barra">0 disp.</span>
                </div>
                <div class="spots-grid" id="spots-barra"></div>
              </div>

              <div class="zone-box" id="box-terraza">
                <div class="zone-title">
                  <span>Terraza Abierta</span>
                  <span class="zone-count" id="count-terraza">0 disp.</span>
                </div>
                <div class="spots-grid" id="spots-terraza"></div>
              </div>
            </div>
            <div class="stone-core">
              <span>Muros de piedra y madera · Servicio de hacienda</span>
              <strong id="selectedSpotSummary">Sin lugar seleccionado</strong>
            </div>
          </div>
        </div>

        <!-- Mitad derecha: Panel de reserva -->
        <div class="panel">
          <h2 class="panel-heading">Configura tu Reservación</h2>

          <div class="field">
            <label>Modalidad</label>
            <div class="mode-switch">
              <button type="button" class="mode-btn active" id="modeRegular">Mesa Regular</button>
              <button type="button" class="mode-btn" id="modePrepaid">Experiencia con Prepago</button>
            </div>
            <div class="mode-note" id="modeDescription">
              Reserva de mesa o lugar sin cargo anticipado; consumo directo en cantina.
            </div>
          </div>

          <div class="form-row-2">
            <div class="field">
              <label for="zoneSelect">Zona</label>
              <select id="zoneSelect">
                <option value="salon">Salón Flexible</option>
                <option value="barra">Barra Larga</option>
                <option value="terraza">Terraza Abierta</option>
              </select>
            </div>

            <div class="field">
              <label for="spotSelect">Lugar / Mesa</label>
              <select id="spotSelect"></select>
            </div>
          </div>

          <div class="form-row-2">
            <div class="field">
              <label for="dateInput">Fecha</label>
              <input type="date" id="dateInput" />
            </div>

            <div class="field">
              <label for="timeSelect">Hora</label>
              <select id="timeSelect">
                <option value="13:30">13:30 hrs</option>
                <option value="15:00">15:00 hrs</option>
                <option value="17:30" selected>17:30 hrs</option>
                <option value="20:00">20:00 hrs</option>
                <option value="21:30">21:30 hrs</option>
              </select>
            </div>
          </div>

          <div class="form-row-2">
            <div class="field">
              <label>Número de personas</label>
              <div class="guests-control">
                <button type="button" class="step-btn" id="minusGuest" aria-label="Restar persona">−</button>
                <span class="guests-val" id="guestsLabel">2 personas</span>
                <button type="button" class="step-btn" id="plusGuest" aria-label="Sumar persona">+</button>
              </div>
            </div>

            <div class="field">
              <label for="guestName">Nombre completo del titular</label>
              <input type="text" id="guestName" placeholder="Ej. Valeria Mendoza" />
            </div>
          </div>

          <label class="tolerance-box" for="toleranceCheck">
            <input type="checkbox" id="toleranceCheck" checked />
            <span>
              Acepto la tolerancia máxima de llegada de <strong>30 minutos</strong> sobre la hora reservada.
            </span>
          </label>

          <div class="summary-box">
            <div class="summary-line">
              <span>Modalidad:</span>
              <strong id="sumMode">Mesa Regular</strong>
            </div>
            <div class="summary-line">
              <span>Fecha y hora:</span>
              <strong id="sumDateTime">7 dic 2026 · 17:30 hrs</strong>
            </div>
            <div class="summary-line summary-total">
              <span>Cargo / Prepago estimado:</span>
              <span id="sumAmount">$0 MXN</span>
            </div>
          </div>

          <div class="feedback-msg" id="feedbackMsg"></div>

          <button type="button" class="cta-btn" id="reserveBtn">
            RESERVAR Y OBTENER BOLETO QR
          </button>

          <!-- Boleto QR emitido -->
          <div class="ticket-modal" id="ticketBox" aria-live="polite">
            <div class="ticket-head">
              <strong>Boleto de Acceso Confirmado</strong>
              <span class="ticket-code" id="ticketFolio">LM-0000</span>
            </div>
            <div class="ticket-body">
              <div class="qr-box" id="qrContainer"></div>
              <div class="ticket-details" id="ticketDetails"></div>
            </div>
            <div class="share-url-row">
              <button type="button" class="secondary-btn" id="copyTicketLinkBtn">Copiar enlace del pase</button>
              <button type="button" class="secondary-btn" id="openTicketLinkBtn">Abrir en navegador</button>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- PANEL PROPIETARIO -->
    <section class="view-section" id="ownerSection">
      <div class="owner-wrap">
        <div class="panel" id="ownerLockCard">
          <h2 class="panel-heading">Acceso del Propietario</h2>
          <p class="brand-subtitle">Ingresa tu PIN de control operativo (PIN inicial: <strong>1234</strong>).</p>
          <div class="form-row-2" style="max-width: 420px;">
            <input type="password" id="ownerPinInput" placeholder="PIN de propietario" />
            <button type="button" class="cta-btn" id="unlockOwnerBtn">Entrar al Panel</button>
          </div>
          <div class="feedback-msg" id="ownerPinFeedback"></div>
        </div>

        <div id="ownerDashboard" style="display: none; flex-direction: column; gap: 18px;">
          <div class="owner-grid">
            <!-- Control de disponibilidad -->
            <div class="panel">
              <div class="panel-top">
                <h2 class="panel-heading">Disponibilidad por Horario</h2>
                <select id="ownerTimeSelect" style="max-width: 140px;">
                  <option value="13:30">13:30 hrs</option>
                  <option value="15:00">15:00 hrs</option>
                  <option value="17:30" selected>17:30 hrs</option>
                  <option value="20:00">20:00 hrs</option>
                  <option value="21:30">21:30 hrs</option>
                </select>
              </div>
              <p class="brand-subtitle">Toca cualquier mesa o banco para cambiar entre Disponible y Ocupado.</p>
              <div class="spot-toggle-list" id="ownerSpotsList"></div>
            </div>

            <!-- Verificador / Escáner de QR para propietario -->
            <div class="panel">
              <h2 class="panel-heading">Verificar Código QR de Cliente</h2>
              <p class="brand-subtitle">Escanea con la cámara o pega el enlace/folio del QR para ver el área asignada.</p>
              <div class="form-row-2">
                <input type="text" id="ownerVerifyInput" placeholder="Pega enlace QR o folio (ej. LM-4821)" />
                <button type="button" class="cta-btn" id="verifyManualBtn">Verificar Pase</button>
              </div>
              <div style="display: flex; gap: 8px; flex-wrap: wrap;">
                <button type="button" class="secondary-btn" id="startCameraBtn">Escanear con Cámara</button>
                <button type="button" class="secondary-btn" id="stopCameraBtn" style="display: none;">Detener Cámara</button>
              </div>
              <div class="scanner-video-wrap" id="scannerWrap">
                <video id="scannerVideo" playsinline></video>
              </div>
              <div class="owner-verify-result" id="ownerVerifyResult"></div>
            </div>
          </div>

          <!-- Listado de reservaciones -->
          <div class="panel">
            <div class="panel-top">
              <h2 class="panel-heading">Reservaciones Registradas</h2>
              <button type="button" class="secondary-btn" id="clearBookingsBtn">Limpiar historial</button>
            </div>
            <div class="bookings-list" id="bookingsList"></div>
          </div>
        </div>
      </div>
    </section>
  </main>

  <script>
    // =========================================================================
    // CONFIGURACIÓN EDITABLE DEL PROPIETARIO
    // =========================================================================
    // Si publicas en GitHub Pages, coloca aquí tu enlace fijo, por ejemplo:
    // const BASE_PUBLIC_URL = "https://ifredo0357-cpu.github.io/malinche-reservas/";
    // Si lo dejas vacío "", tomará automáticamente la URL actual del navegador.
    const BASE_PUBLIC_URL = "";
    const OWNER_PIN = "1234";
    const PREPAID_PER_GUEST = 650;
    const TOLERANCE_MINUTES = 30;

    const ZONES = {
      salon: {
        name: "Salón Flexible",
        spots: [
          { id: "SF-01", label: "Mesa SF-01", cap: 4 },
          { id: "SF-02", label: "Mesa SF-02", cap: 4 },
          { id: "SF-03", label: "Mesa SF-03", cap: 6 },
          { id: "SF-04", label: "Mesa SF-04", cap: 2 }
        ]
      },
      barra: {
        name: "Barra Larga",
        spots: [
          { id: "BL-01", label: "Banco BL-01", cap: 1 },
          { id: "BL-02", label: "Banco BL-02", cap: 1 },
          { id: "BL-03", label: "Banco BL-03", cap: 2 },
          { id: "BL-04", label: "Banco BL-04", cap: 2 },
          { id: "BL-05", label: "Banco BL-05", cap: 2 },
          { id: "BL-06", label: "Banco BL-06", cap: 2 }
        ]
      },
      terraza: {
        name: "Terraza Abierta",
        spots: [
          { id: "TA-01", label: "Mesa TA-01", cap: 4 },
          { id: "TA-02", label: "Mesa TA-02", cap: 4 },
          { id: "TA-03", label: "Mesa TA-03", cap: 6 },
          { id: "TA-04", label: "Mesa TA-04", cap: 2 }
        ]
      }
    };

    const DEFAULT_BUSY = {
      "13:30": ["SF-02", "BL-01", "TA-03"],
      "15:00": ["SF-01", "SF-02", "BL-03", "TA-01"],
      "17:30": ["SF-03", "BL-02", "BL-04", "TA-02"],
      "20:00": ["SF-01", "SF-03", "BL-01", "BL-05", "TA-03", "TA-04"],
      "21:30": ["SF-04", "BL-02", "TA-01"]
    };

    function getTodayISO() {
      const now = new Date();
      const y = now.getFullYear();
      const m = String(now.getMonth() + 1).padStart(2, "0");
      const d = String(now.getDate()).padStart(2, "0");
      return `${y}-${m}-${d}`;
    }

    let busyBySlot = JSON.parse(localStorage.getItem("malinche_busy_v2") || "null") || JSON.parse(JSON.stringify(DEFAULT_BUSY));
    let bookings = JSON.parse(localStorage.getItem("malinche_bookings_v2") || "[]");
    let ownerUnlocked = false;
    let lastGeneratedUrl = "";
    let cameraStream = null;
    let scanInterval = null;

    let state = {
      mode: "regular",
      zone: "salon",
      spotId: "SF-01",
      date: getTodayISO(),
      time: "17:30",
      guests: 2
    };

    const zoneSelect = document.getElementById("zoneSelect");
    const spotSelect = document.getElementById("spotSelect");
    const dateInput = document.getElementById("dateInput");
    const timeSelect = document.getElementById("timeSelect");
    const guestsLabel = document.getElementById("guestsLabel");
    const guestName = document.getElementById("guestName");
    const toleranceCheck = document.getElementById("toleranceCheck");
    const feedbackMsg = document.getElementById("feedbackMsg");
    const ticketBox = document.getElementById("ticketBox");

    dateInput.value = state.date;

    function saveStorage() {
      try {
        localStorage.setItem("malinche_busy_v2", JSON.stringify(busyBySlot));
        localStorage.setItem("malinche_bookings_v2", JSON.stringify(bookings));
      } catch (e) {}
    }

    function formatSpanishDate(isoStr) {
      if (!isoStr) return "";
      const [y, m, d] = isoStr.split("-").map(Number);
      const dt = new Date(Date.UTC(y, (m || 1) - 1, d || 1));
      return dt.toLocaleDateString("es-MX", {
        day: "numeric",
        month: "long",
        year: "numeric",
        timeZone: "UTC"
      });
    }

    function formatShortDate(isoStr) {
      if (!isoStr) return "";
      const [y, m, d] = isoStr.split("-").map(Number);
      const dt = new Date(Date.UTC(y, (m || 1) - 1, d || 1));
      return dt.toLocaleDateString("es-MX", {
        day: "numeric",
        month: "short",
        year: "numeric",
        timeZone: "UTC"
      });
    }

    function getBusySpots(slot = state.time) {
      return busyBySlot[slot] || [];
    }

    function isSpotBusy(spotId, slot = state.time) {
      return getBusySpots(slot).includes(spotId);
    }

    function ensureValidSpot() {
      const zoneSpots = ZONES[state.zone].spots;
      const current = zoneSpots.find((s) => s.id === state.spotId);
      if (current && !isSpotBusy(current.id)) return;
      const firstAvail = zoneSpots.find((s) => !isSpotBusy(s.id));
      state.spotId = firstAvail ? firstAvail.id : "";
    }

    function buildReservationUrl(data) {
      const rawBase = BASE_PUBLIC_URL.trim() || window.location.href.split("?")[0];
      const params = new URLSearchParams({
        ver: "1",
        folio: data.folio,
        titular: data.titular,
        zona: data.zona,
        mesa: data.mesa,
        fecha: data.fecha,
        hora: data.hora,
        personas: String(data.personas),
        modalidad: data.modalidad,
        tolerancia: String(TOLERANCE_MINUTES)
      });
      return `${rawBase}?${params.toString()}`;
    }

    function renderRealQr(containerEl, urlText) {
      containerEl.innerHTML = "";
      if (typeof QRCode !== "undefined") {
        new QRCode(containerEl, {
          text: urlText,
          width: 128,
          height: 128,
          colorDark: "#231811",
          colorLight: "#ffffff",
          correctLevel: QRCode.CorrectLevel.M
        });
      } else {
        containerEl.innerHTML = `<div style="font-size:0.74rem;padding:8px;text-align:center;">QR listo:<br><strong>${urlText.slice(0, 28)}...</strong></div>`;
      }
    }

    function checkUrlVerification() {
      const params = new URLSearchParams(window.location.search);
      if (params.get("ver") !== "1") return;

      const folio = params.get("folio") || "LM-0000";
      const titular = params.get("titular") || "Invitado";
      const zona = params.get("zona") || "Salón Flexible";
      const mesa = params.get("mesa") || "SF-01";
      const fecha = params.get("fecha") || formatShortDate(getTodayISO());
      const hora = params.get("hora") || "17:30";
      const personas = params.get("personas") || "2";
      const modalidad = params.get("modalidad") || "Mesa Regular";
      const tolerancia = params.get("tolerancia") || String(TOLERANCE_MINUTES);

      document.getElementById("vTitle").textContent = `${titular} · Folio ${folio}`;
      document.getElementById("vGrid").innerHTML = `
        <div class="verify-item">
          <div class="verify-label">Área / Zona Asignada</div>
          <div class="verify-value">${zona}</div>
        </div>
        <div class="verify-item">
          <div class="verify-label">Lugar / Mesa</div>
          <div class="verify-value">${mesa}</div>
        </div>
        <div class="verify-item">
          <div class="verify-label">Fecha y Hora</div>
          <div class="verify-value">${fecha} · ${hora} hrs</div>
        </div>
        <div class="verify-item">
          <div class="verify-label">Comensales y Modalidad</div>
          <div class="verify-value">${personas} pers. · ${modalidad}</div>
        </div>
        <div class="verify-item" style="grid-column: 1 / -1;">
          <div class="verify-label">Regla de Tolerancia</div>
          <div class="verify-value">Máximo ${tolerancia} minutos después de las ${hora} hrs</div>
        </div>
      `;
      document.getElementById("verifyBanner").classList.add("active");
    }

    function renderMap() {
      const busy = getBusySpots();
      ["salon", "barra", "terraza"].forEach((zKey) => {
        const container = document.getElementById(`spots-${zKey}`);
        const countBadge = document.getElementById(`count-${zKey}`);
        const box = document.getElementById(`box-${zKey}`);
        box.classList.toggle("active-zone", state.zone === zKey);

        const spots = ZONES[zKey].spots;
        const availCount = spots.filter((s) => !busy.includes(s.id)).length;
        countBadge.textContent = `${availCount} disp.`;

        container.innerHTML = "";
        spots.forEach((spot) => {
          const isBusy = busy.includes(spot.id);
          const isSel = state.spotId === spot.id && !isBusy;

          const btn = document.createElement("button");
          btn.type = "button";
          btn.className = `spot-btn ${isBusy ? "occupied" : "available"} ${isSel ? "selected" : ""}`;
          btn.disabled = isBusy;
          btn.innerHTML = `<span>${spot.id}</span><span class="spot-cap">${isBusy ? "Ocupado" : `${spot.cap} pers.`}</span>`;
          btn.addEventListener("click", () => {
            state.zone = zKey;
            state.spotId = spot.id;
            zoneSelect.value = zKey;
            feedbackMsg.textContent = "";
            syncAll();
          });
          container.appendChild(btn);
        });
      });

      const summaryEl = document.getElementById("selectedSpotSummary");
      summaryEl.textContent = state.spotId
        ? `${ZONES[state.zone].name} · ${state.spotId}`
        : "Sin disponibilidad en esta zona a esta hora";
    }

    function renderSpotSelect() {
      const spots = ZONES[state.zone].spots;
      spotSelect.innerHTML = "";
      spots.forEach((spot) => {
        const busy = isSpotBusy(spot.id);
        const opt = document.createElement("option");
        opt.value = spot.id;
        opt.disabled = busy;
        opt.textContent = busy
          ? `${spot.label} (Ocupado)`
          : `${spot.label} · Hasta ${spot.cap} pers.`;
        if (spot.id === state.spotId && !busy) opt.selected = true;
        spotSelect.appendChild(opt);
      });
    }

    function renderSummary() {
      document.getElementById("liveDateLabel").textContent = formatSpanishDate(state.date);
      guestsLabel.textContent = `${state.guests} ${state.guests === 1 ? "persona" : "personas"}`;

      const isPrepaid = state.mode === "prepaid";
      document.getElementById("modeRegular").classList.toggle("active", !isPrepaid);
      document.getElementById("modePrepaid").classList.toggle("active", isPrepaid);
      document.getElementById("modeDescription").textContent = isPrepaid
        ? `Degustación de mezcal y cocina de hacienda ($${PREPAID_PER_GUEST} MXN por persona con prepago).`
        : "Reserva de mesa o lugar sin cargo anticipado; consumo directo en cantina.";

      document.getElementById("sumMode").textContent = isPrepaid
        ? "Experiencia con Prepago"
        : "Mesa Regular";
      document.getElementById("sumDateTime").textContent = `${formatShortDate(state.date)} · ${state.time} hrs`;
      const total = isPrepaid ? state.guests * PREPAID_PER_GUEST : 0;
      document.getElementById("sumAmount").textContent = `$${total.toLocaleString("es-MX")} MXN`;
    }

    function showTicketCard(bookingObj) {
      const qrUrl = buildReservationUrl(bookingObj);
      lastGeneratedUrl = qrUrl;

      document.getElementById("ticketFolio").textContent = bookingObj.folio;
      document.getElementById("ticketDetails").innerHTML = `
        <div><strong>Titular:</strong> ${bookingObj.titular}</div>
        <div><strong>Zona y lugar:</strong> ${bookingObj.zona} · ${bookingObj.mesa}</div>
        <div><strong>Fecha y hora:</strong> ${bookingObj.fecha} · ${bookingObj.hora} hrs</div>
        <div><strong>Personas:</strong> ${bookingObj.personas} · <strong>Modalidad:</strong> ${bookingObj.modalidad}</div>
        <div><strong>Tolerancia:</strong> ${TOLERANCE_MINUTES} min máx.</div>
      `;
      renderRealQr(document.getElementById("qrContainer"), qrUrl);
      ticketBox.classList.add("visible");
    }

    function renderOwnerPanel() {
      if (!ownerUnlocked) return;
      const ownerSlot = document.getElementById("ownerTimeSelect").value;
      const listEl = document.getElementById("ownerSpotsList");
      listEl.innerHTML = "";

      Object.values(ZONES).forEach((z) => {
        z.spots.forEach((sp) => {
          const busy = isSpotBusy(sp.id, ownerSlot);
          const btn = document.createElement("button");
          btn.type = "button";
          btn.className = `toggle-spot-btn ${busy ? "is-busy" : "is-free"}`;
          btn.innerHTML = `<span>${sp.id}</span><span>${busy ? "Ocupado" : "Disponible"}</span>`;
          btn.addEventListener("click", () => {
            const set = new Set(busyBySlot[ownerSlot] || []);
            if (set.has(sp.id)) set.delete(sp.id);
            else set.add(sp.id);
            busyBySlot[ownerSlot] = Array.from(set);
            saveStorage();
            renderOwnerPanel();
            syncAll();
          });
          listEl.appendChild(btn);
        });
      });

      const bookingsEl = document.getElementById("bookingsList");
      if (!bookings.length) {
        bookingsEl.innerHTML = `<p class="brand-subtitle">Aún no hay reservaciones registradas.</p>`;
      } else {
        bookingsEl.innerHTML = "";
        bookings.forEach((b, idx) => {
          const row = document.createElement("div");
          row.className = "booking-item";
          row.innerHTML = `
            <div>
              <strong>${b.folio}</strong> · ${b.titular} (${b.personas} pers.)<br/>
              <span><strong>${b.zona}</strong> · ${b.mesa} · ${b.fecha} ${b.hora} hrs · ${b.modalidad}</span>
            </div>
            <div class="booking-actions">
              <button type="button" class="secondary-btn" data-reprint="${idx}">Ver QR</button>
              <button type="button" class="secondary-btn" data-release="${idx}">Liberar</button>
            </div>
          `;
          row.querySelector("[data-reprint]").addEventListener("click", () => {
            switchTab("client");
            showTicketCard(b);
          });
          row.querySelector("[data-release]").addEventListener("click", () => {
            const slotSet = new Set(busyBySlot[b.hora] || []);
            slotSet.delete(b.mesa);
            busyBySlot[b.hora] = Array.from(slotSet);
            bookings.splice(idx, 1);
            saveStorage();
            renderOwnerPanel();
            syncAll();
          });
          bookingsEl.appendChild(row);
        });
      }
    }

    function parseAndShowOwnerVerification(rawText) {
      const box = document.getElementById("ownerVerifyResult");
      const clean = (rawText || "").trim();
      if (!clean) {
        box.innerHTML = "Ingresa un enlace QR o un folio válido.";
        box.classList.add("visible");
        return;
      }

      if (clean.includes("?") && clean.includes("folio=")) {
        try {
          const queryPart = clean.split("?")[1];
          const p = new URLSearchParams(queryPart);
          box.innerHTML = `
            <strong>Pase Válido (${p.get("folio") || "S/F"})</strong><br/>
            <strong>Área escogida:</strong> ${p.get("zona") || "N/D"} · <strong>Lugar:</strong> ${p.get("mesa") || "N/D"}<br/>
            <strong>Titular:</strong> ${p.get("titular") || "N/D"} (${p.get("personas") || "1"} pers.)<br/>
            <strong>Horario:</strong> ${p.get("fecha") || ""} · ${p.get("hora") || ""} hrs (Tolerancia ${p.get("tolerancia") || TOLERANCE_MINUTES} min)
          `;
          box.classList.add("visible");
          return;
        } catch (e) {}
      }

      const found = bookings.find((b) => b.folio.toLowerCase() === clean.toLowerCase());
      if (found) {
        box.innerHTML = `
          <strong>Reservación Encontrada (${found.folio})</strong><br/>
          <strong>Área escogida:</strong> ${found.zona} · <strong>Lugar:</strong> ${found.mesa}<br/>
          <strong>Titular:</strong> ${found.titular} (${found.personas} pers.)<br/>
          <strong>Horario:</strong> ${found.fecha} · ${found.hora} hrs (Tolerancia ${TOLERANCE_MINUTES} min)
        `;
      } else {
        box.innerHTML = `No se encontró una reserva local con "${clean}". Si escaneaste un QR externo, pega la URL completa que contiene los datos del pase.`;
      }
      box.classList.add("visible");
    }

    function stopCamera() {
      if (scanInterval) {
        clearInterval(scanInterval);
        scanInterval = null;
      }
      if (cameraStream) {
        cameraStream.getTracks().forEach((t) => t.stop());
        cameraStream = null;
      }
      document.getElementById("scannerWrap").classList.remove("active");
      document.getElementById("stopCameraBtn").style.display = "none";
      document.getElementById("startCameraBtn").style.display = "inline-block";
    }

    async function startCameraScanner() {
      const resultBox = document.getElementById("ownerVerifyResult");
      if (!("BarcodeDetector" in window)) {
        resultBox.innerHTML = "Tu navegador no soporta lectura directa desde la página. Usa la cámara normal de tu teléfono o Google Lens para escanear el QR y abrirá la ficha automáticamente.";
        resultBox.classList.add("visible");
        return;
      }
      try {
        cameraStream = await navigator.mediaDevices.getUserMedia({ video: { facingMode: "environment" } });
        const video = document.getElementById("scannerVideo");
        video.srcObject = cameraStream;
        await video.play();

        document.getElementById("scannerWrap").classList.add("active");
        document.getElementById("startCameraBtn").style.display = "none";
        document.getElementById("stopCameraBtn").style.display = "inline-block";

        const detector = new BarcodeDetector({ formats: ["qr_code"] });
        scanInterval = setInterval(async () => {
          try {
            const codes = await detector.detect(video);
            if (codes.length > 0) {
              const raw = codes[0].rawValue;
              document.getElementById("ownerVerifyInput").value = raw;
              parseAndShowOwnerVerification(raw);
              stopCamera();
            }
          } catch (e) {}
        }, 500);
      } catch (err) {
        resultBox.innerHTML = "No se pudo acceder a la cámara. Verifica los permisos o pega el enlace del QR arriba.";
        resultBox.classList.add("visible");
      }
    }

    function switchTab(target) {
      const isClient = target === "client";
      document.getElementById("tabClient").classList.toggle("active", isClient);
      document.getElementById("tabOwner").classList.toggle("active", !isClient);
      document.getElementById("clientSection").classList.toggle("active", isClient);
      document.getElementById("ownerSection").classList.toggle("active", !isClient);
      if (isClient) stopCamera();
      else renderOwnerPanel();
    }

    function syncAll() {
      ensureValidSpot();
      renderMap();
      renderSpotSelect();
      renderSummary();
    }

    // Eventos UI
    document.getElementById("tabClient").addEventListener("click", () => switchTab("client"));
    document.getElementById("tabOwner").addEventListener("click", () => switchTab("owner"));

    document.getElementById("closeVerifyBtn").addEventListener("click", () => {
      document.getElementById("verifyBanner").classList.remove("active");
      if (window.history && window.history.replaceState) {
        window.history.replaceState({}, document.title, window.location.pathname);
      }
    });

    document.getElementById("modeRegular").addEventListener("click", () => {
      state.mode = "regular";
      syncAll();
    });

    document.getElementById("modePrepaid").addEventListener("click", () => {
      state.mode = "prepaid";
      syncAll();
    });

    zoneSelect.addEventListener("change", (e) => {
      state.zone = e.target.value;
      state.spotId = "";
      feedbackMsg.textContent = "";
      syncAll();
    });

    spotSelect.addEventListener("change", (e) => {
      state.spotId = e.target.value;
      feedbackMsg.textContent = "";
      syncAll();
    });

    dateInput.addEventListener("change", (e) => {
      if (e.target.value) {
        state.date = e.target.value;
        syncAll();
      }
    });

    timeSelect.addEventListener("change", (e) => {
      state.time = e.target.value;
      state.spotId = "";
      feedbackMsg.textContent = "";
      syncAll();
    });

    document.getElementById("minusGuest").addEventListener("click", () => {
      if (state.guests > 1) {
        state.guests -= 1;
        renderSummary();
      }
    });

    document.getElementById("plusGuest").addEventListener("click", () => {
      if (state.guests < 12) {
        state.guests += 1;
        renderSummary();
      }
    });

    document.getElementById("reserveBtn").addEventListener("click", () => {
      if (!state.spotId || isSpotBusy(state.spotId)) {
        feedbackMsg.textContent = "Selecciona un lugar disponible en el croquis o cambia de zona/hora.";
        return;
      }
      if (!toleranceCheck.checked) {
        feedbackMsg.textContent = "Debes aceptar la tolerancia máxima de llegada de 30 minutos.";
        return;
      }

      const titularVal = guestName.value.trim() || "Invitado Hacienda";
      const folio = `LM-${Math.floor(1000 + Math.random() * 9000)}`;
      const modalidadLabel = state.mode === "prepaid" ? "Experiencia con Prepago" : "Mesa Regular";

      const newBooking = {
        folio,
        titular: titularVal,
        zona: ZONES[state.zone].name,
        mesa: state.spotId,
        fecha: formatShortDate(state.date),
        hora: state.time,
        personas: state.guests,
        modalidad: modalidadLabel
      };

      bookings.unshift(newBooking);

      const slotSet = new Set(busyBySlot[state.time] || []);
      slotSet.add(state.spotId);
      busyBySlot[state.time] = Array.from(slotSet);
      saveStorage();

      feedbackMsg.textContent = "";
      showTicketCard(newBooking);
      syncAll();
      renderOwnerPanel();
    });

    document.getElementById("copyTicketLinkBtn").addEventListener("click", async () => {
      if (!lastGeneratedUrl) return;
      try {
        await navigator.clipboard.writeText(lastGeneratedUrl);
        feedbackMsg.textContent = "Enlace del pase copiado al portapapeles.";
      } catch (e) {
        feedbackMsg.textContent = "No se pudo copiar automáticamente; abre el pase en el navegador para compartir su URL.";
      }
    });

    document.getElementById("openTicketLinkBtn").addEventListener("click", () => {
      if (lastGeneratedUrl) {
        window.open(lastGeneratedUrl, "_blank");
      }
    });

    // Eventos Propietario
    document.getElementById("unlockOwnerBtn").addEventListener("click", () => {
      const pin = document.getElementById("ownerPinInput").value.trim();
      if (pin === OWNER_PIN) {
        ownerUnlocked = true;
        document.getElementById("ownerLockCard").style.display = "none";
        document.getElementById("ownerDashboard").style.display = "flex";
        document.getElementById("ownerPinFeedback").textContent = "";
        renderOwnerPanel();
      } else {
        document.getElementById("ownerPinFeedback").textContent = "PIN incorrecto.";
      }
    });

    document.getElementById("ownerTimeSelect").addEventListener("change", renderOwnerPanel);
    document.getElementById("verifyManualBtn").addEventListener("click", () => {
      parseAndShowOwnerVerification(document.getElementById("ownerVerifyInput").value);
    });
    document.getElementById("startCameraBtn").addEventListener("click", startCameraScanner);
    document.getElementById("stopCameraBtn").addEventListener("click", stopCamera);

    document.getElementById("clearBookingsBtn").addEventListener("click", () => {
      bookings = [];
      saveStorage();
      renderOwnerPanel();
    });

    checkUrlVerification();
    syncAll();
  </script>
</body>
</html>
