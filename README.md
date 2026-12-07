<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Springfield, MO // 7-Day Weather Telemetry</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&family=Orbitron:wght@600;700&family=Rajdhani:wght@600;700&display=swap" rel="stylesheet" />
  <style>
    :root {
      --bg-base: #0b0e14;
      --bg-panel: #111622;
      --bg-card: #161d2c;
      --bg-card-hover: #1c2538;
      --border-subtle: rgba(111, 195, 223, 0.16);
      --border-glow: rgba(111, 195, 223, 0.45);
      --cyan-primary: #6fc3df;
      --papaya-accent: #ff8000;
      --text-primary: #e6f0f7;
      --text-secondary: #8397ad;
      --text-muted: #536478;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html, body {
      width: 100%;
      height: 100%;
      background-color: transparent;
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
      color: var(--text-primary);
      overflow-x: hidden;
    }

    .widget-shell {
      width: 100%;
      min-height: 100%;
      background: linear-gradient(160deg, var(--bg-base) 0%, var(--bg-panel) 100%);
      border: 1px solid var(--border-subtle);
      border-radius: 12px;
      padding: 12px 14px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: 10px;
      position: relative;
      box-shadow: inset 0 0 24px rgba(111, 195, 223, 0.04);
    }

    .widget-shell::before {
      content: "";
      position: absolute;
      top: 0;
      left: 16px;
      right: 16px;
      height: 2px;
      background: linear-gradient(90deg, transparent, var(--cyan-primary), var(--papaya-accent), transparent);
      opacity: 0.85;
    }

    .header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      padding-bottom: 6px;
      border-bottom: 1px solid rgba(111, 195, 223, 0.12);
    }

    .location-group {
      display: flex;
      align-items: center;
      gap: 8px;
      min-width: 0;
    }

    .status-dot {
      width: 7px;
      height: 7px;
      border-radius: 50%;
      background-color: var(--cyan-primary);
      box-shadow: 0 0 8px var(--cyan-primary);
      flex-shrink: 0;
    }

    .status-dot.error {
      background-color: var(--papaya-accent);
      box-shadow: 0 0 8px var(--papaya-accent);
    }

    .location-title {
      font-family: 'Orbitron', sans-serif;
      font-size: clamp(0.72rem, 1.8vw, 0.88rem);
      font-weight: 700;
      letter-spacing: 0.08em;
      text-transform: uppercase;
      color: var(--text-primary);
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    .location-sub {
      font-family: 'Rajdhani', sans-serif;
      font-size: 0.72rem;
      font-weight: 600;
      letter-spacing: 0.06em;
      color: var(--cyan-primary);
      text-transform: uppercase;
      opacity: 0.85;
    }

    .current-pill {
      display: flex;
      align-items: center;
      gap: 8px;
      background: rgba(111, 195, 223, 0.08);
      border: 1px solid var(--border-subtle);
      border-radius: 6px;
      padding: 3px 9px;
      flex-shrink: 0;
    }

    .current-temp {
      font-family: 'Rajdhani', sans-serif;
      font-size: 1.05rem;
      font-weight: 700;
      color: var(--papaya-accent);
      line-height: 1;
    }

    .current-desc {
      font-size: 0.7rem;
      font-weight: 500;
      color: var(--text-secondary);
      white-space: nowrap;
    }

    .forecast-grid {
      display: grid;
      grid-template-columns: repeat(7, minmax(0, 1fr));
      gap: 6px;
      width: 100%;
    }

    .day-card {
      background: var(--bg-card);
      border: 1px solid rgba(111, 195, 223, 0.1);
      border-radius: 8px;
      padding: 8px 4px;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: space-between;
      gap: 5px;
      transition: transform 0.18s ease, border-color 0.18s ease, background-color 0.18s ease;
      position: relative;
      overflow: hidden;
    }

    .day-card:hover {
      background: var(--bg-card-hover);
      border-color: var(--border-glow);
      transform: translateY(-1px);
    }

    .day-card.today {
      border-color: rgba(255, 128, 0, 0.45);
      background: linear-gradient(180deg, rgba(255, 128, 0, 0.09) 0%, var(--bg-card) 100%);
    }

    .day-name {
      font-family: 'Rajdhani', sans-serif;
      font-size: 0.78rem;
      font-weight: 700;
      letter-spacing: 0.06em;
      text-transform: uppercase;
      color: var(--text-secondary);
    }

    .day-card.today .day-name {
      color: var(--papaya-accent);
    }

    .day-date {
      font-size: 0.62rem;
      color: var(--text-muted);
      margin-top: -4px;
    }

    .weather-icon {
      width: 24px;
      height: 24px;
      margin: 2px 0;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .weather-icon svg {
      width: 100%;
      height: 100%;
      filter: drop-shadow(0 0 4px rgba(111, 195, 223, 0.25));
    }

    .temps {
      display: flex;
      flex-direction: column;
      align-items: center;
      font-family: 'Rajdhani', sans-serif;
      line-height: 1.05;
    }

    .temp-high {
      font-size: 0.96rem;
      font-weight: 700;
      color: var(--text-primary);
    }

    .temp-low {
      font-size: 0.76rem;
      font-weight: 600;
      color: var(--text-secondary);
    }

    .precip-badge {
      font-family: 'Rajdhani', sans-serif;
      font-size: 0.66rem;
      font-weight: 700;
      color: var(--cyan-primary);
      background: rgba(111, 195, 223, 0.1);
      border-radius: 4px;
      padding: 1px 5px;
      letter-spacing: 0.03em;
      min-height: 16px;
      display: flex;
      align-items: center;
      gap: 2px;
    }

    .precip-badge.none {
      opacity: 0.35;
      background: transparent;
      color: var(--text-muted);
    }

    .footer {
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 0.62rem;
      color: var(--text-muted);
      letter-spacing: 0.04em;
    }

    .footer span.tag {
      color: var(--cyan-primary);
      opacity: 0.75;
      font-family: 'Rajdhani', sans-serif;
      font-weight: 600;
      text-transform: uppercase;
    }

    @media (max-width: 480px) {
      .widget-shell {
        padding: 10px;
      }
      .forecast-grid {
        grid-template-columns: repeat(4, minmax(0, 1fr));
      }
    }

    @media (max-width: 310px) {
      .header {
        flex-direction: column;
        align-items: flex-start;
      }
      .current-pill {
        width: 100%;
        justify-content: space-between;
      }
      .forecast-grid {
        grid-template-columns: 1fr;
        gap: 4px;
      }
      .day-card {
        flex-direction: row;
        padding: 6px 10px;
      }
      .day-meta {
        display: flex;
        align-items: baseline;
        gap: 6px;
        min-width: 68px;
      }
      .day-date {
        margin-top: 0;
      }
      .temps {
        flex-direction: row;
        gap: 6px;
      }
    }

    .status-box {
      grid-column: 1 / -1;
      text-align: center;
      padding: 16px 10px;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 8px;
    }

    .status-msg {
      font-family: 'Rajdhani', sans-serif;
      font-size: 0.85rem;
      font-weight: 700;
      letter-spacing: 0.06em;
      color: var(--papaya-accent);
      text-transform: uppercase;
    }

    .status-detail {
      font-size: 0.7rem;
      color: var(--text-secondary);
      max-width: 420px;
      line-height: 1.35;
    }

    .retry-btn {
      font-family: 'Rajdhani', sans-serif;
      font-size: 0.75rem;
      font-weight: 700;
      letter-spacing: 0.08em;
      text-transform: uppercase;
      color: var(--bg-base);
      background: var(--cyan-primary);
      border: none;
      border-radius: 5px;
      padding: 5px 12px;
      cursor: pointer;
    }

    .retry-btn:hover {
      background: #a6e8ff;
    }
  </style>
</head>
<body>
  <div class="widget-shell" id="widget">
    <div class="header">
      <div class="location-group">
        <span class="status-dot" id="status-dot"></span>
        <div>
          <div class="location-title">Springfield, MO</div>
          <div class="location-sub">7-Day Forecast // Meal Prep Outlook</div>
        </div>
      </div>
      <div class="current-pill" id="current-pill">
        <span class="current-temp" id="cur-temp">--°</span>
        <span class="current-desc" id="cur-desc">Syncing...</span>
      </div>
    </div>

    <div class="forecast-grid" id="forecast-grid">
      <div class="status-box">
        <div class="status-msg" style="color: var(--cyan-primary);">Acquiring Atmospheric Telemetry...</div>
      </div>
    </div>

    <div class="footer">
      <span class="tag">SGF // 37.21°N 93.29°W</span>
      <span id="updated-time">Updating...</span>
    </div>
  </div>

  <script>
    const LAT = 37.2090;
    const LON = -93.2923;
    const API_URL = `https://api.open-meteo.com/v1/forecast?latitude=${LAT}&longitude=${LON}&current=temperature_2m,weather_code&daily=weather_code,temperature_2m_max,temperature_2m_min,precipitation_probability_max&temperature_unit=fahrenheit&timezone=America%2FChicago`;

    const ICONS = {
      clear: `<svg viewBox="0 0 24 24" fill="none" stroke="#ff8000" stroke-width="2" stroke-linecap="round"><circle cx="12" cy="12" r="4.5" fill="rgba(255,128,0,0.2)"/><path d="M12 2v2M12 20v2M4.93 4.93l1.41 1.41M17.66 17.66l1.41 1.41M2 12h2M20 12h2M4.93 19.07l1.41-1.41M17.66 6.34l1.41-1.41"/></svg>`,
      partlyCloudy: `<svg viewBox="0 0 24 24" fill="none" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><circle cx="9.5" cy="9.5" r="3.5" stroke="#ff8000" fill="rgba(255,128,0,0.15)"/><path d="M9.5 3v1.2M4.9 4.9l.85.85M3 9.5h1.2M14.1 4.9l-.85.85" stroke="#ff8000"/><path d="M17.5 19H9a4 4 0 1 1 .8-7.92A5.5 5.5 0 0 1 20.3 13a3.2 3.2 0 0 1-2.8 6Z" stroke="#6fc3df" fill="#161d2c"/></svg>`,
      cloudy: `<svg viewBox="0 0 24 24" fill="none" stroke="#6fc3df" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M17.5 19H7a4.5 4.5 0 1 1 .9-8.9A6 6 0 0 1 19.6 12a3.5 3.5 0 0 1-2.1 7Z" fill="rgba(111,195,223,0.12)"/></svg>`,
      fog: `<svg viewBox="0 0 24 24" fill="none" stroke="#8397ad" stroke-width="1.8" stroke-linecap="round"><path d="M4 9h16M3 13h18M5 17h14"/></svg>`,
      rain: `<svg viewBox="0 0 24 24" fill="none" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M17.5 15H7a4.5 4.5 0 1 1 .9-8.9A6 6 0 0 1 19.6 8a3.5 3.5 0 0 1-2.1 7Z" stroke="#6fc3df" fill="rgba(111,195,223,0.12)"/><path d="M8 18l-1 3M12 18l-1 3M16 18l-1 3" stroke="#a6e8ff"/></svg>`,
      snow: `<svg viewBox="0 0 24 24" fill="none" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M17.5 15H7a4.5 4.5 0 1 1 .9-8.9A6 6 0 0 1 19.6 8a3.5 3.5 0 0 1-2.1 7Z" stroke="#6fc3df" fill="rgba(111,195,223,0.12)"/><circle cx="8.5" cy="19" r="1" fill="#a6e8ff"/><circle cx="12.5" cy="20" r="1" fill="#a6e8ff"/><circle cx="16.5" cy="19" r="1" fill="#a6e8ff"/></svg>`,
      storm: `<svg viewBox="0 0 24 24" fill="none" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M17.5 15H7a4.5 4.5 0 1 1 .9-8.9A6 6 0 0 1 19.6 8a3.5 3.5 0 0 1-2.1 7Z" stroke="#6fc3df" fill="rgba(111,195,223,0.12)"/><path d="M13 13l-2.5 4h3l-1.5 4" stroke="#ff8000"/></svg>`
    };

    function decodeWeather(code) {
      if (code === 0) return { label: "Clear", icon: ICONS.clear };
      if (code === 1 || code === 2) return { label: "Partly Cloudy", icon: ICONS.partlyCloudy };
      if (code === 3) return { label: "Overcast", icon: ICONS.cloudy };
      if (code === 45 || code === 48) return { label: "Fog", icon: ICONS.fog };
      if ([51, 53, 55, 56, 57, 61, 63, 65, 66, 67, 80, 81, 82].includes(code)) {
        return { label: "Rain", icon: ICONS.rain };
      }
      if ([71, 73, 75, 77, 85, 86].includes(code)) {
        return { label: "Snow", icon: ICONS.snow };
      }
      if ([95, 96, 99].includes(code)) {
        return { label: "Storms", icon: ICONS.storm };
      }
      return { label: "Cloudy", icon: ICONS.cloudy };
    }

    function renderError(reason) {
      document.getElementById("status-dot").classList.add("error");
      document.getElementById("cur-desc").textContent = "Offline";
      document.getElementById("forecast-grid").innerHTML = `
        <div class="status-box">
          <div class="status-msg">Telemetry Offline</div>
          <div class="status-detail">${reason}</div>
          <button class="retry-btn" onclick="loadForecast()">Retry Sync</button>
        </div>
      `;
    }

    async function loadForecast() {
      const controller = new AbortController();
      const timer = setTimeout(() => controller.abort(), 10000);

      try {
        document.getElementById("status-dot").classList.remove("error");
        const res = await fetch(API_URL, { signal: controller.signal });
        clearTimeout(timer);

        if (!res.ok) throw new Error(`HTTP ${res.status} from Open-Meteo`);
        const data = await res.json();

        const curTemp = Math.round(data.current.temperature_2m);
        const curInfo = decodeWeather(data.current.weather_code);
        document.getElementById("cur-temp").textContent = `${curTemp}°F`;
        document.getElementById("cur-desc").textContent = curInfo.label;

        const grid = document.getElementById("forecast-grid");
        grid.innerHTML = "";

        const days = data.daily.time;
        const highs = data.daily.temperature_2m_max;
        const lows = data.daily.temperature_2m_min;
        const codes = data.daily.weather_code;
        const precips = data.daily.precipitation_probability_max;

        days.forEach((dateStr, idx) => {
          const [y, m, d] = dateStr.split("-").map(Number);
          const dateObj = new Date(y, m - 1, d);
          const dayLabel = idx === 0 ? "Today" : dateObj.toLocaleDateString("en-US", { weekday: "short" });
          const dateShort = `${m}/${d}`;
          const info = decodeWeather(codes[idx]);
          const high = Math.round(highs[idx]);
          const low = Math.round(lows[idx]);
          const pop = precips[idx] ?? 0;

          const card = document.createElement("div");
          card.className = `day-card${idx === 0 ? " today" : ""}`;
          card.title = `${dayLabel} (${dateShort}): ${info.label}, High ${high}°F / Low ${low}°F, Precip ${pop}%`;

          card.innerHTML = `
            <div class="day-meta">
              <div class="day-name">${dayLabel}</div>
              <div class="day-date">${dateShort}</div>
            </div>
            <div class="weather-icon">${info.icon}</div>
            <div class="temps">
              <span class="temp-high">${high}°</span>
              <span class="temp-low">${low}°</span>
            </div>
            <div class="precip-badge ${pop < 15 ? "none" : ""}">
              ${pop >= 15 ? `💧${pop}%` : "—"}
            </div>
          `;
          grid.appendChild(card);
        });

        const now = new Date();
        document.getElementById("updated-time").textContent =
          `Synced ${now.toLocaleTimeString("en-US", { hour: "numeric", minute: "2-digit" })}`;
      } catch (err) {
        clearTimeout(timer);
        const detail = err.name === "AbortError"
          ? "Request timed out after 10s (check iframe network access or blockers)."
          : `${err.message || "Network/CORS block"} — verify HTTPS GitHub Pages URL & ad/tracker shields.`;
        renderError(detail);
      }
    }

    loadForecast();
    setInterval(loadForecast, 30 * 60 * 1000);
  </script>
</body>
</html>
