[Uploading gemini-code-17967383932<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>访问验证 · BTC 综合行情看板 / 五线操作建议</title>
  <style>
    :root {
      --bg-page: #F6F3EC;
      --bg-card: #FAF8F3;
      --bg-panel: #FFFFFF;
      --border: #DDD7C8;
      --border-strong: #C9C1AE;
      --text-main: #1F2328;
      --text-muted: #666D75;

      --magenta: #E600A9;
      --magenta-bg: #FCE6F6;
      --red: #E51C23;
      --red-bg: #FDEAEA;
      --blue: #2246C7;
      --blue-bg: #E7ECFB;
      --teal: #0F9D8A;
      --slate: #7A828C;

      --auth-bg: #0A0D12;
      --auth-card: #11151C;
      --auth-border: #232A36;
      --auth-text: #E6EDF3;
      --auth-muted: #8B949E;
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      padding: 16px;
      background: var(--bg-page);
      color: var(--text-main);
      font-family: -apple-system, BlinkMacSystemFont, "PingFang SC", "Hiragino Sans GB", "Microsoft YaHei", "Segoe UI", Roboto, sans-serif;
      font-size: 12px;
      line-height: 1.45;
    }

    body.auth-locked {
      padding: 0;
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      background: radial-gradient(circle at top, #171D28 0%, var(--auth-bg) 65%);
      color: var(--auth-text);
    }

    .auth-gate {
      width: 100%;
      max-width: 390px;
      margin: 16px;
      background: var(--auth-card);
      border: 1px solid var(--auth-border);
      border-radius: 12px;
      padding: 28px 24px 22px;
      box-shadow: 0 18px 48px rgba(0, 0, 0, 0.55);
    }

    .auth-badge-row {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      font-size: 11px;
      color: var(--auth-muted);
      letter-spacing: 0.06em;
      margin-bottom: 14px;
    }

    .auth-btc {
      width: 28px;
      height: 28px;
      border-radius: 50%;
      background: #F7931A;
      color: #fff;
      font-weight: 800;
      font-size: 16px;
      display: inline-flex;
      align-items: center;
      justify-content: center;
    }

    .auth-title {
      margin: 0 0 8px;
      text-align: center;
      font-size: 18px;
      font-weight: 700;
      color: #F0F6FC;
    }

    .auth-desc {
      margin: 0 0 20px;
      text-align: center;
      font-size: 12px;
      color: var(--auth-muted);
    }

    .auth-field {
      margin-bottom: 14px;
    }

    .auth-field label {
      display: block;
      font-size: 12px;
      color: #C9D1D9;
      margin-bottom: 6px;
    }

    .auth-field input {
      width: 100%;
      height: 38px;
      padding: 0 12px;
      border-radius: 8px;
      border: 1px solid #2C3545;
      background: #0D1117;
      color: #F0F6FC;
      font-size: 13px;
      outline: none;
    }

    .auth-field input:focus {
      border-color: #F7931A;
    }

    .auth-submit {
      width: 100%;
      height: 40px;
      margin-top: 4px;
      border: none;
      border-radius: 8px;
      background: #F7931A;
      color: #0A0D12;
      font-size: 13px;
      font-weight: 700;
      cursor: pointer;
    }

    .auth-submit:disabled {
      opacity: 0.55;
      cursor: not-allowed;
    }

    .auth-error {
      min-height: 18px;
      margin-top: 10px;
      font-size: 12px;
      color: #F87171;
      text-align: center;
    }

    .auth-footer {
      margin-top: 16px;
      padding-top: 12px;
      border-top: 1px solid #1E2530;
      font-size: 11px;
      color: #7D8590;
      text-align: center;
      line-height: 1.6;
    }

    .logout-fab {
      position: fixed;
      right: 18px;
      bottom: 18px;
      z-index: 50;
      border: 1px solid var(--border-strong);
      background: #1F2328;
      color: #fff;
      font-size: 11px;
      font-weight: 600;
      padding: 7px 12px;
      border-radius: 999px;
      cursor: pointer;
      box-shadow: 0 6px 18px rgba(0, 0, 0, 0.18);
    }

    .logout-fab:hover {
      background: #11151C;
    }

    .container {
      max-width: 1280px;
      margin: 0 auto;
      background: var(--bg-card);
      border: 1px solid var(--border);
      border-radius: 6px;
      padding: 16px 18px 20px;
      box-shadow: 0 2px 10px rgba(20, 24, 30, 0.04);
    }

    .topbar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 8px;
      font-size: 10.5px;
      letter-spacing: 0.06em;
      color: var(--text-muted);
      margin-bottom: 6px;
      font-weight: 600;
    }

    .status-group {
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .auto-refresh {
      display: inline-flex;
      align-items: center;
      gap: 5px;
      color: #15803D;
      background: #DCFCE7;
      padding: 2px 8px;
      border-radius: 999px;
      font-size: 10px;
    }

    .source-tag {
      background: #EFECE4;
      color: #4B5563;
      padding: 2px 8px;
      border-radius: 999px;
      font-size: 10px;
    }

    .dot {
      width: 6px;
      height: 6px;
      border-radius: 50%;
      background: #16A34A;
      animation: pulse 1.8s infinite;
    }

    @keyframes pulse {
      0%, 100% { opacity: 1; }
      50% { opacity: 0.35; }
    }

    h1 {
      margin: 0;
      font-size: 20px;
      font-weight: 700;
    }

    .subtitle {
      margin: 4px 0 12px;
      color: var(--text-muted);
      font-size: 12px;
    }

    .signal-strip {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 10px 16px;
      padding: 10px 12px;
      background: var(--bg-panel);
      border: 1px solid var(--border);
      border-radius: 5px;
      margin-bottom: 10px;
    }

    .badge-signal {
      background: var(--magenta);
      color: #fff;
      font-weight: 700;
      font-size: 13px;
      padding: 4px 10px;
      border-radius: 4px;
      white-space: nowrap;
    }

    .badge-signal.TOP { background: var(--red); }
    .badge-signal.DCA { background: var(--blue); }
    .badge-signal.ACC { background: var(--teal); }
    .badge-signal.HOLD { background: var(--slate); }

    .meta-grid {
      display: flex;
      flex-direction: column;
      gap: 3px;
      flex: 1;
      min-width: 280px;
      font-size: 11px;
    }

    .meta-row {
      display: flex;
      flex-wrap: wrap;
      gap: 14px;
      align-items: center;
    }

    .btn-refresh {
      border: 1px solid var(--border-strong);
      background: #F4F1EA;
      color: var(--text-main);
      font-size: 11px;
      font-weight: 600;
      padding: 5px 10px;
      border-radius: 4px;
      cursor: pointer;
    }

    .btn-refresh:hover { background: #EAE5D9; }

    .chart-box {
      background: var(--bg-panel);
      border: 1px solid var(--border);
      border-radius: 5px;
      padding: 10px 12px 8px;
      margin-bottom: 10px;
    }

    .chart-header {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 8px;
      margin-bottom: 6px;
    }

    .pair-info {
      display: flex;
      align-items: center;
      gap: 8px;
      font-size: 12px;
      font-weight: 600;
    }

    .btc-icon {
      width: 20px;
      height: 20px;
      border-radius: 50%;
      background: #F7931A;
      color: #fff;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      font-weight: 868.html…]()
