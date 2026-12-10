# Polina
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ORBITA — космический туризм</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;700&display=swap" rel="stylesheet">
<style>
  * { margin: 0; padding: 0; box-sizing: border-box; }

  :root {
    --bg: #05060f;
    --accent: #4fd1ff;
    --accent2: #a06bff;
    --text: #e8ecf5;
    --muted: #8b93a8;
    --card: rgba(255, 255, 255, .04);
    --border: rgba(255, 255, 255, .09);
  }

  html { scroll-behavior: smooth; }

  body {
    font-family: 'Space Grotesk', system-ui, -apple-system, Segoe UI, Roboto, sans-serif;
    background: var(--bg);
    color: var(--text);
    line-height: 1.65;
    overflow-x: hidden;
  }

  /* ---------- Фон со звёздами ---------- */
  #stars {
    position: fixed;
    inset: 0;
    z-index: 0;
    pointer-events: none;
  }

  .glow {
    position: fixed;
    border-radius: 50%;
    filter: blur(120px);
    z-index: 0;
    pointer-events: none;
  }
  .glow-1 { width: 520px; height: 520px; background: rgba(79, 209, 255, .18); top: -180px; left: -140px; }
  .glow-2 { width: 600px; height: 600px; background: rgba(160, 107, 255, .16); bottom: -260px; right: -200px; }

  @keyframes twinkle {
    0%, 100% { opacity: .25; }
    50%      { opacity: 1; }
  }

  /* ---------- Шапка ---------- */
  header {
    position: fixed;
    top: 0; left: 0; right: 0;
    z-index: 50;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 20px;
    padding: 18px clamp(20px, 5vw, 70px);
    background: rgba(5, 6, 15, .55);
    backdrop-filter: blur(14px);
    border-bottom: 1px solid rgba(255, 255, 255, .06);
  }

  .logo {
    display: flex;
    align-items: center;
    gap: 10px;
    font-weight: 700;
    letter-spacing: .18em;
    font-size: 15px;
    text-transform: uppercase;
  }

  .logo-mark {
    width: 26px; height: 26px;
    border-radius: 50%;
    background: radial-gradient(circle at 32% 30%, #bff2ff, var(--accent) 40%, var(--accent2) 75%, #241046 100%);
    box-shadow: 0 0 18px rgba(79, 209, 255, .6);
    flex: none;
  }

  nav { display: flex; gap: 28px; }
  nav a {
    color: var(--muted);
    text-decoration: none;
    font-size: 14px;
    transition: color .25s;
    white-space: nowrap;
  }
  nav a:hover { color: var(--accent); }

  /* ---------- Кнопки ---------- */
  .btn {
    display: inline-block;
    padding: 13px 28px;
    border-radius: 999px;
    font-size: 15px;
    font-weight: 500;
    text-decoration: none;
    cursor: pointer;
    border: 1px solid transparent;
    transition: .3s;
    font-family: inherit;
  }

  .btn-primary {
    background: linear-gradient(120deg, var(--accent), var(--accent2));
    color: #04070f;
    box-shadow: 0 8px 30px rgba(79, 209, 255, .3);
  }
  .btn-primary:hover {
    transform: translateY(-3px);
    box-shadow: 0 14px 40px rgba(120, 150, 255, .5);
  }

  .btn-ghost {
    border-color: var(--border);
    color: var(--text);
    background: rgba(255, 255, 255, .03);
  }
  .btn-ghost:hover { border-color: var(--accent); color: var(--accent); }

  /* ---------- Секции ---------- */
  main { position: relative; z-index: 1; }

  section { padding: clamp(70px, 10vw, 130px) clamp(20px, 5vw, 70px); }
  .inner { max-width: 1120px; margin: 0 auto; }

  .eyebrow {
    display: inline-block;
    font-size: 12px;
    letter-spacing: .28em;
    text-transform: uppercase;
    color: var(--accent);
    margin-bottom: 18px;
  }

  h2 {
    font-size: clamp(28px, 4vw, 44px);
    line-height: 1.15;
    letter-spacing: -.02em;
    margin-bottom: 18px;
  }

  .lead { color: var(--muted); max-width: 600px; font-size: 17px; }

  /* ---------- Hero ---------- */
  .hero {
    min-height: 100vh;
    display: flex;
    align-items: center;
    padding-top: 120px;
    position: relative;
    overflow: hidden;
  }

  .hero .inner { display: grid;
