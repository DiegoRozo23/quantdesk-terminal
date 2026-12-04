# Quant Desk — Web & PWA de Solo Lectura (PC + Celular, `$0/mes`)

Terminal responsive para monitorear en vivo **Hyperliquid (Perps + `xyz:*`)** y **HyroTrader (`$10k` Eval)**, con:
- **Bloqueo por contraseña + cifrado local AES-256 (`Web Crypto API`)**: cero wallets ni tokens en GitHub.
- **Conexión directa a Hyperliquid** (`0 MB` RAM en tus servidores): equity, curva de PnL, Sharpe, MaxDD, Win Rate, Profit Factor, posiciones (`perp` + `xyz:*`), órdenes abiertas (SL, TP, tramos Limit ALO) y últimos fills.
- **Velas en vivo con TradingView Lightweight Charts** (`15m / 1H / 4H / 1D`) dibujando tus líneas de **ENTRY**, **SL**, **TP** y **Limit ALO** directamente sobre el gráfico.
- **Instalable como App (PWA)** en Android, iOS y Chrome/Edge de escritorio.

---

## 1. Publicar Gratis en GitHub Pages (2 minutos)
1. Crea un repositorio nuevo en GitHub (ej. `quant-desk-pwa`).
2. Sube **únicamente** estos 4 archivos de esta carpeta (NO subas ningún `.env` ni `state.json`):
   - `index.html`
   - `manifest.json`
   - `sw.js`
   - `icon.svg`
3. Ve a **Settings → Pages → Build and deployment**:
   - Source: `Deploy from a branch` → Branch `main` / `/ (root)` → **Save**.
4. En ~1 minuto tendrás tu URL HTTPS gratis: `https://<tu-usuario>.github.io/quant-desk-pwa/`.

## 2. Instalar en Celular y PC
- **Primera vez:** abre la URL, crea tu **contraseña** y pega tu dirección pública de Hyperliquid (`0x...`). Todo queda cifrado con AES-256 en tu dispositivo.
- **Sincronizar PC ↔ Celular:** en *Config & Sync* copia tu **Código Cifrado** y pégalo en el otro dispositivo.
- **Instalar como App (PWA):**
  - **Android (Chrome):** menú `⋮` → *Instalar aplicación* / *Agregar a pantalla principal*.
  - **iPhone (Safari):** botón *Compartir* → *Agregar a pantalla de inicio*.
  - **PC (Chrome/Edge):** ícono de instalación en la barra de direcciones.

## 3. Conectar HyroTrader (Opcional, `~12 MB` RAM en el VPS alemán)
Bybit bloquea consultas directas desde el navegador, por lo que `hyro_readonly_bridge.py` lee el `state.json` local de `hyro_bybit_bot` (0 órdenes, 0 llamadas extra a Bybit) protegido con tu token:
```bash
HYRO_BRIDGE_TOKEN="pon_un_token_largo" \
HYRO_STATE_PATH="/opt/hyro_bybit_bot/data/state.json" \
python3 hyro_readonly_bridge.py
```
Luego expón el puerto `8787` vía HTTPS (ej. Cloudflare Tunnel gratis) y pega la URL + Token en **Config & Sync** dentro de la PWA.
