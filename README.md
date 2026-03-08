<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8" />
    <title>YOUSSEF_OS // Cyberpunk Portfolio</title>
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <style>
        /* ===========================
           YOUSSEF_OS : CORE VARIABLES
           =========================== */
        :root {
            /* Core Palette */
            --bg-main: #020202;
            --bg-alt: #050505;
            --accent-red: #ff003c;
            --accent-cyan: #00f2ff;
            --accent-green: #00ff7f;
            --txt-main: #f5f5f5;
            --txt-muted: #8b8b8b;

            /* Depth */
            --glass-bg: rgba(2, 2, 2, 0.85);
            --glass-border: rgba(255, 255, 255, 0.08);

            /* Typography (responsive with clamp) */
            --font-sans: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
            --font-mono: "Fira Code", "JetBrains Mono", "SF Mono", Menlo, Monaco, Consolas, monospace;

            --fs-xs: clamp(0.65rem, 0.65rem + 0.1vw, 0.75rem);
            --fs-sm: clamp(0.8rem, 0.7rem + 0.2vw, 0.95rem);
            --fs-md: clamp(0.95rem, 0.8rem + 0.35vw, 1.1rem);
            --fs-lg: clamp(1.3rem, 1.1rem + 0.7vw, 1.8rem);
            --fs-xl: clamp(2rem, 1.6rem + 1.3vw, 3rem);
            --fs-xxl: clamp(2.8rem, 2.2rem + 2vw, 4.2rem);

            /* Layout */
            --layout-max-width: 1200px;
            --nav-height: 64px;

            /* Z-index */
            --z-matrix: 0;
            --z-main: 1;
            --z-overlay: 10;
            --z-terminal: 20;

            /* Misc */
            --scanline-color: rgba(255, 255, 255, 0.08);
            --shadow-soft: 0 0 35px rgba(0, 0, 0, 0.9);
            --shadow-strong: 0 0 65px rgba(0, 0, 0, 1);
            --border-radius-soft: 8px;
        }

        /* ===========================
           GLOBAL RESET & BASE
           =========================== */
        *, *::before, *::after {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        html, body {
            width: 100%;
            height: 100%;
            background: radial-gradient(circle at top, #101010 0%, #000 60%, #000 100%);
            color: var(--txt-main);
            font-family: var(--font-sans);
            scroll-behavior: smooth;
            -webkit-font-smoothing: antialiased;
        }

        body {
            position: relative;
            overflow-x: hidden;
        }

        a {
            color: var(--accent-cyan);
            text-decoration: none;
        }

        ul {
            list-style: none;
        }

        img {
            max-width: 100%;
            display: block;
        }

        /* ===========================
           BACKGROUND MATRIX CANVAS
           =========================== */
        #matrix-bg {
            position: fixed;
            inset: 0;
            z-index: var(--z-matrix);
            background: radial-gradient(circle at top, #050505 0%, #000 60%, #000 100%);
        }

        /* Dark overlay for readability */
        .matrix-overlay {
            position: fixed;
            inset: 0;
            pointer-events: none;
            background:
                linear-gradient(to bottom, rgba(0, 0, 0, 0.7), rgba(0, 0, 0, 0.9)),
                repeating-linear-gradient(
                    to bottom,
                    var(--scanline-color) 0,
                    var(--scanline-color) 1px,
                    transparent 1px,
                    transparent 3px
                );
            mix-blend-mode: soft-light;
            z-index: calc(var(--z-matrix) + 1);
        }

        /* Subtle vignette */
        .vignette {
            position: fixed;
            inset: 0;
            pointer-events: none;
            background: radial-gradient(circle at center, transparent 0%, transparent 60%, rgba(0, 0, 0, 0.9) 100%);
            z-index: calc(var(--z-matrix) + 2);
        }

        /* ===========================
           TERMINAL BOOT SEQUENCE
           =========================== */
        .boot-terminal {
            position: fixed;
            inset: 0;
            z-index: var(--z-terminal);
            background: #000;
            color: #00ff7f;
            font-family: var(--font-mono);
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 1.5rem;
        }

        .boot-terminal-inner {
            width: 100%;
            max-width: 720px;
            background: radial-gradient(circle at top left, #02210c 0%, #000 55%, #000 100%);
            border: 1px solid rgba(0, 255, 127, 0.5);
            box-shadow: 0 0 32px rgba(0, 0, 0, 0.9), 0 0 48px rgba(0, 255, 127, 0.3);
            padding: 1.25rem 1.5rem;
            position: relative;
            overflow: hidden;
        }

        .boot-terminal-inner::before {
            content: "YOUSSEF_OS // SYS-BOOT";
            position: absolute;
            top: 4px;
            left: 12px;
            font-size: var(--fs-xs);
            letter-spacing: 0.12em;
            text-transform: uppercase;
            color: rgba(0, 255, 127, 0.7);
        }

        .boot-terminal-inner::after {
            content: "";
            position: absolute;
            inset: 0;
            background: repeating-linear-gradient(
                to bottom,
                rgba(0, 255, 127, 0.06) 0,
                rgba(0, 255, 127, 0.06) 1px,
                transparent 1px,
                transparent 3px
            );
            mix-blend-mode: soft-light;
            pointer-events: none;
        }

        .boot-output {
            font-size: var(--fs-sm);
            line-height: 1.5;
            white-space: pre-wrap;
            max-height: 65vh;
            overflow-y: auto;
        }

        .boot-cursor {
            display: inline-block;
            width: 0.6em;
            background: #00ff7f;
            margin-left: 2px;
            animation: blink 0.7s steps(2, start) infinite;
        }

        @keyframes blink {
            0%, 50% { opacity: 1; }
            50.1%, 100% { opacity: 0; }
        }

        .boot-footer-hint {
            margin-top: 0.75rem;
            font-size: var(--fs-xs);
            color: rgba(0, 255, 127, 0.7);
            text-align: right;
        }

        /* ===========================
           MAIN APP SHELL
           =========================== */
        .app-shell {
            position: relative;
            min-height: 100vh;
            z-index: var(--z-main);
            display: flex;
            flex-direction: column;
        }

        .app-frame {
            position: relative;
            margin: 0.75rem;
            border-radius: 12px;
            border: 1px solid rgba(255, 255, 255, 0.06);
            background:
                linear-gradient(135deg, rgba(255, 255, 255, 0.05), transparent 40%),
                radial-gradient(circle at top left, rgba(255, 0, 60, 0.08), transparent 60%),
                radial-gradient(circle at bottom right, rgba(0, 242, 255, 0.06), transparent 60%),
                rgba(0, 0, 0, 0.93);
            box-shadow: var(--shadow-soft);
            overflow: hidden;
        }

        .app-frame::before,
        .app-frame::after {
            content: "";
            position: absolute;
            inset: 0;
            pointer-events: none;
        }

        /* Outer glow gradient stripe */
        .app-frame::before {
            border-radius: inherit;
            background: linear-gradient(120deg, rgba(255, 0, 60, 0.5), rgba(0, 242, 255, 0.5));
            mix-blend-mode: soft-light;
            opacity: 0.16;
        }

        /* Fine scanlines inside */
        .app-frame::after {
            background: repeating-linear-gradient(
                to bottom,
                rgba(255, 255, 255, 0.03) 0,
                rgba(255, 255, 255, 0.03) 1px,
                transparent 1px,
                transparent 3px
            );
            opacity: 0.4;
        }

        /* ===========================
           TOP NAVIGATION
           =========================== */
        .top-nav {
            position: sticky;
            top: 0;
            z-index: var(--z-overlay);
            display: flex;
            align-items: center;
            justify-content: space-between;
            padding: 0.4rem 1.35rem;
            background: linear-gradient(to bottom, rgba(0, 0, 0, 0.95), rgba(0, 0, 0, 0.75));
            backdrop-filter: blur(8px);
            border-bottom: 1px solid rgba(255, 255, 255, 0.06);
        }

        .nav-brand {
            display: flex;
            align-items: center;
            gap: 0.5rem;
            font-family: var(--font-mono);
        }

        .nav-logo {
            width: 26px;
            height: 26px;
            border-radius: 50%;
            border: 2px solid var(--accent-red);
            display: grid;
            place-items: center;
            position: relative;
            overflow: hidden;
        }

        .nav-logo::before {
            content: "";
            position: absolute;
            width: 200%;
            height: 2px;
            background: linear-gradient(90deg, transparent, var(--accent-cyan), transparent);
            animation: logo-scan 2.4s linear infinite;
        }

        @keyframes logo-scan {
            0% { transform: translateX(-100%) rotate(15deg); }
            100% { transform: translateX(100%) rotate(15deg); }
        }

        .nav-logo-dot {
            width: 10px;
            height: 10px;
            border-radius: 50%;
            background: var(--accent-red);
            box-shadow: 0 0 10px var(--accent-red);
        }

        .nav-title-main {
            font-size: var(--fs-sm);
            text-transform: uppercase;
            letter-spacing: 0.18em;
            color: var(--accent-cyan);
        }

        .nav-title-sub {
            font-size: var(--fs-xs);
            color: var(--txt-muted);
        }

        .nav-links {
            display: flex;
            align-items: center;
            gap: 0.8rem;
            font-size: var(--fs-xs);
            text-transform: uppercase;
            letter-spacing: 0.15em;
        }

        .nav-links a {
            position: relative;
            padding: 0.35rem 0.6rem;
            border-radius: 6px;
            color: var(--txt-muted);
            transition: color 0.2s ease, background 0.2s ease, transform 0.15s ease;
        }

        .nav-links a::before {
            content: "";
            position: absolute;
            inset: 0;
            border-radius: inherit;
            border: 1px solid transparent;
            background: linear-gradient(135deg, rgba(255, 0, 60, 0.9), rgba(0, 242, 255, 0.9));
            opacity: 0;
            transition: opacity 0.2s ease;
            mix-blend-mode: screen;
        }

        .nav-links a span {
            position: relative;
            z-index: 1;
        }

        .nav-links a:hover {
            color: var(--accent-cyan);
            background: rgba(255, 255, 255, 0.02);
            transform: translateY(-1px);
        }

        .nav-links a:hover::before {
            opacity: 0.45;
        }

        .nav-mobile-toggle {
            display: none;
            width: 32px;
            height: 32px;
            border-radius: 50%;
            border: 1px solid rgba(255, 255, 255, 0.2);
            color: var(--txt-main);
            font-size: 1rem;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            background: rgba(0, 0, 0, 0.8);
        }

        @media (max-width: 720px) {
            .nav-links {
                position: fixed;
                right: 0.75rem;
                top: calc(var(--nav-height) + 0.5rem);
                flex-direction: column;
                padding: 0.5rem;
                background: rgba(0, 0, 0, 0.93);
                border-radius: 8px;
                border: 1px solid rgba(255, 255, 255, 0.1);
                box-shadow: 0 10px 25px rgba(0, 0, 0, 0.9);
                transform-origin: top right;
                transform: scale(0.9);
                opacity: 0;
                pointer-events: none;
                transition: opacity 0.15s ease, transform 0.15s ease;
            }

            .nav-links--open {
                opacity: 1;
                transform: scale(1);
                pointer-events: auto;
            }

            .nav-mobile-toggle {
                display: inline-flex;
            }
        }

        /* ===========================
           MAIN CONTENT GRID
           =========================== */
        .app-main {
            padding: 0.5rem 1.35rem 1.5rem;
        }

        .sections-grid {
            display: grid;
            grid-template-columns: minmax(0, 2fr) minmax(0, 1.3fr);
            gap: 1rem;
            align-items: flex-start;
        }

        @media (max-width: 960px) {
            .sections-grid {
                grid-template-columns: minmax(0, 1fr);
            }
        }

        /* ===========================
           SECTION WRAPPER / HEADERS
           =========================== */
        section {
            position: relative;
            margin-bottom: 1rem;
        }

        .panel {
            position: relative;
            border-radius: var(--border-radius-soft);
            background: var(--glass-bg);
            border: 1px solid var(--glass-border);
            padding: 1rem 0.9rem 1rem;
            box-shadow: 0 0 24px rgba(0, 0, 0, 0.9);
            overflow: hidden;
        }

        .panel::before {
            content: "";
            position: absolute;
            inset: 0;
            background:
                radial-gradient(circle at top left, rgba(255, 0, 60, 0.12), transparent 60%),
                radial-gradient(circle at bottom right, rgba(0, 242, 255, 0.1), transparent 60%);
            opacity: 0.6;
            pointer-events: none;
        }

        .panel-inner {
            position: relative;
            z-index: 1;
        }

        .section-label {
            display: flex;
            align-items: center;
            gap: 0.5rem;
            margin-bottom: 0.6rem;
            font-family: var(--font-mono);
            font-size: var(--fs-xs);
            text-transform: uppercase;
            letter-spacing: 0.16em;
            color: var(--accent-cyan);
        }

        .section-label::before {
            content: "";
            width: 12px;
            height: 12px;
            border-radius: 50%;
            border: 1px solid var(--accent-cyan);
            box-shadow: 0 0 12px rgba(0, 242, 255, 0.6);
        }

        .section-label span.section-id {
            color: var(--accent-red);
        }

        .section-divider {
            position: relative;
            height: 1px;
            margin-bottom: 0.6rem;
            background: linear-gradient(90deg, rgba(255, 0, 60, 0.9), rgba(0, 242, 255, 0.9));
            overflow: hidden;
        }

        .section-divider::before {
            content: "";
            position: absolute;
            width: 20%;
            inset-block: 0;
            background: linear-gradient(90deg, transparent, #fff, transparent);
            animation: divider-scan 2s linear infinite;
        }

        @keyframes divider-scan {
            0% { transform: translateX(-100%); opacity: 0; }
            30% { opacity: 0.7; }
            70% { opacity: 0.7; }
            100% { transform: translateX(500%); opacity: 0; }
        }

        .section-heading {
            font-size: var(--fs-xl);
            text-transform: uppercase;
            letter-spacing: 0.18em;
            margin-bottom: 0.4rem;
            position: relative;
            display: inline-flex;
            gap: 0.35rem;
        }

        .section-heading span {
            position: relative;
        }

        .glitch {
            position: relative;
            display: inline-block;
        }

        .glitch::before,
        .glitch::after {
            content: attr(data-text);
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            overflow: hidden;
            clip-path: inset(0 0 0 0);
        }

        .glitch::before {
            left: 1px;
            text-shadow: -1px 0 var(--accent-red);
            animation: glitch-1 2s infinite linear alternate-reverse;
        }

        .glitch::after {
            left: -1px;
            text-shadow: 1px 0 var(--accent-cyan);
            animation: glitch-2 2.2s infinite linear alternate-reverse;
        }

        @keyframes glitch-1 {
            0% { clip-path: inset(0 0 80% 0); transform: translate(-1px, -1px); }
            20% { clip-path: inset(10% 0 60% 0); transform: translate(1px, 1px); }
            40% { clip-path: inset(20% 0 40% 0); transform: translate(-2px, 0); }
            60% { clip-path: inset(40% 0 20% 0); transform: translate(1px, -1px); }
            80% { clip-path: inset(60% 0 10% 0); transform: translate(-1px, 2px); }
            100%{ clip-path: inset(80% 0 0 0); transform: translate(0, 0); }
        }

        @keyframes glitch-2 {
            0% { clip-path: inset(80% 0 0 0); transform: translate(1px, 1px); }
            25%{ clip-path: inset(60% 0 10% 0); transform: translate(-1px, -1px); }
            50%{ clip-path: inset(40% 0 20% 0); transform: translate(2px, 0); }
            75%{ clip-path: inset(20% 0 40% 0); transform: translate(-1px, 1px); }
            100%{ clip-path: inset(0 0 80% 0); transform: translate(0, -1px); }
        }

        .section-subtitle {
            font-size: var(--fs-sm);
            color: var(--txt-muted);
            max-width: 32rem;
        }

        /* ===========================
           01_INIT: HERO
           =========================== */
        #init-hero {
            margin-bottom: 1rem;
        }

        .hero-layout {
            display: grid;
            grid-template-columns: minmax(0, 2.1fr) minmax(0, 1.2fr);
            gap: 1.1rem;
            align-items: stretch;
        }

        @media (max-width: 860px) {
            .hero-layout {
                grid-template-columns: minmax(0, 1fr);
            }
        }

        .hero-main {
            display: flex;
            flex-direction: column;
            gap: 0.8rem;
        }

        .hero-os-tag {
            display: inline-flex;
            align-items: center;
            gap: 0.35rem;
            font-family: var(--font-mono);
            font-size: var(--fs-xs);
            letter-spacing: 0.16em;
            text-transform: uppercase;
            color: var(--accent-green);
        }

        .hero-os-tag-dot {
            width: 6px;
            height: 6px;
            border-radius: 50%;
            background: var(--accent-green);
            box-shadow: 0 0 10px rgba(0, 255, 127, 0.9);
        }

        .hero-title {
            font-size: var(--fs-xxl);
            letter-spacing: 0.22em;
            text-transform: uppercase;
            text-shadow:
                0 0 8px rgba(255, 0, 60, 0.7),
                0 0 24px rgba(0, 242, 255, 0.7);
            line-height: 1.15;
        }

        .hero-meta-grid {
            display: grid;
            grid-template-columns: repeat(3, minmax(0, 1fr));
            gap: 0.6rem;
            margin-top: 0.6rem;
        }

        @media (max-width: 720px) {
            .hero-meta-grid {
                grid-template-columns: repeat(2, minmax(0, 1fr));
            }
        }

        .meta-card {
            position: relative;
            padding: 0.4rem 0.5rem;
            border-radius: 6px;
            background: rgba(0, 0, 0, 0.8);
            border: 1px solid rgba(255, 255, 255, 0.06);
            font-size: var(--fs-xs);
            overflow: hidden;
        }

        .meta-card::before {
            content: "";
            position: absolute;
            width: 140%;
            height: 1px;
            left: -20%;
            top: 0;
            background: linear-gradient(90deg, rgba(255, 0, 60, 0), rgba(255, 0, 60, 0.9), rgba(0, 242, 255, 0));
            opacity: 0.75;
        }

        .meta-label {
            text-transform: uppercase;
            letter-spacing: 0.16em;
            color: var(--txt-muted);
        }

        .meta-value {
            margin-top: 0.15rem;
            color: var(--accent-cyan);
        }

        .hero-status-line {
            margin-top: 0.5rem;
            font-family: var(--font-mono);
            font-size: var(--fs-xs);
            color: var(--accent-green);
        }

        .hero-actions {
            margin-top: 0.7rem;
            display: flex;
            flex-wrap: wrap;
            gap: 0.6rem;
        }

        .btn-ghost,
        .btn-solid {
            position: relative;
            display: inline-flex;
            align-items: center;
            gap: 0.4rem;
            padding: 0.45rem 0.8rem;
            border-radius: 999px;
            font-family: var(--font-mono);
            font-size: var(--fs-xs);
            letter-spacing: 0.18em;
            text-transform: uppercase;
            cursor: pointer;
            overflow: hidden;
        }

        .btn-ghost {
            border: 1px solid rgba(255, 255, 255, 0.3);
            background: radial-gradient(circle at top left, rgba(255, 255, 255, 0.08), transparent 60%);
            color: var(--txt-main);
        }

        .btn-solid {
            border: 1px solid var(--accent-red);
            background: linear-gradient(135deg, var(--accent-red), #ff5b7d);
            color: #fff;
            box-shadow: 0 0 16px rgba(255, 0, 60, 0.6);
        }

        .btn-ghost::before,
        .btn-solid::before {
            content: "";
            position: absolute;
            inset: 0;
            background: linear-gradient(120deg, rgba(255, 255, 255, 0.3), transparent 40%, transparent 60%, rgba(255, 255, 255, 0.2));
            transform: translateX(-120%);
            transition: transform 0.4s ease;
            opacity: 0.7;
        }

        .btn-ghost:hover::before,
        .btn-solid:hover::before {
            transform: translateX(120%);
        }

        .btn-ghost:hover {
            border-color: var(--accent-cyan);
            color: var(--accent-cyan);
        }

        .btn-solid:hover {
            box-shadow: 0 0 24px rgba(255, 0, 60, 0.9);
            transform: translateY(-1px);
        }

        .btn-icon {
            width: 13px;
            height: 13px;
            border-radius: 3px;
            border: 1px solid currentColor;
        }

        .hero-avatar-panel {
            position: relative;
            border-radius: 10px;
            background: radial-gradient(circle at top, #111 0%, #020202 55%, #000 100%);
            border: 1px solid rgba(255, 255, 255, 0.08);
            padding: 0.75rem;
            box-shadow: var(--shadow-soft);
            display: grid;
            grid-template-rows: auto 1fr auto;
            gap: 0.5rem;
        }

        .hero-avatar-top {
            display: flex;
            align-items: center;
            justify-content: space-between;
            font-family: var(--font-mono);
            font-size: var(--fs-xs);
            color: var(--txt-muted);
        }

        .hero-avatar-top span:nth-child(2) {
            color: var(--accent-cyan);
        }

        /* SVG "avatar" / OS node map */
        .hero-avatar-visual {
            position: relative;
            border-radius: 8px;
            border: 1px solid rgba(255, 255, 255, 0.12);
            background: radial-gradient(circle at center, #181818 0%, #050505 60%, #000 100%);
            overflow: hidden;
        }

        .hero-avatar-visual svg {
            display: block;
            width: 100%;
            height: auto;
        }

        .hero-avatar-foot {
            display: flex;
            justify-content: space-between;
            align-items: center;
            font-family: var(--font-mono);
            font-size: var(--fs-xs);
            color: var(--accent-green);
        }

        .hero-avatar-foot span:last-child {
            color: var(--accent-red);
        }

        /* ===========================
           02_DATA: BIO CARDS
           =========================== */
        .bio-grid {
            display: grid;
            grid-template-columns: repeat(3, minmax(0, 1fr));
            gap: 0.75rem;
        }

        @media (max-width: 960px) {
            .bio-grid {
                grid-template-columns: repeat(2, minmax(0, 1fr));
            }
        }
        @media (max-width: 640px) {
            .bio-grid {
                grid-template-columns: minmax(0, 1fr);
            }
        }

        .bio-card {
            position: relative;
            padding: 0.7rem;
            border-radius: 8px;
            background: linear-gradient(140deg, rgba(255, 0, 60, 0.11), rgba(0, 242, 255, 0.06));
            border: 1px solid rgba(255, 255, 255, 0.08);
            box-shadow: 0 0 20px rgba(0, 0, 0, 0.9);
            overflow: hidden;
            transform-style: preserve-3d;
            transform: perspective(600px) rotateX(0) rotateY(0);
            transition: transform 0.25s ease, box-shadow 0.25s ease, border-color 0.2s ease;
        }

        .bio-card::before {
            content: "";
            position: absolute;
            width: 160%;
            height: 40%;
            top: -20%;
            left: -30%;
            background: radial-gradient(circle, rgba(255, 255, 255, 0.25), transparent 60%);
            opacity: 0;
            transform: translateY(20px);
            transition: opacity 0.4s ease, transform 0.4s ease;
            mix-blend-mode: soft-light;
        }

        .bio-card:hover {
            transform: perspective(600px) rotateX(3deg) rotateY(-4deg) translateY(-2px);
            box-shadow: 0 18px 40px rgba(0, 0, 0, 1);
            border-color: rgba(0, 242, 255, 0.9);
        }

        .bio-card:hover::before {
            opacity: 1;
            transform: translateY(0);
        }

        .bio-icon {
            width: 22px;
            height: 22px;
            margin-bottom: 0.35rem;
        }

        .bio-title {
            font-size: var(--fs-sm);
            margin-bottom: 0.2rem;
        }

        .bio-text {
            font-size: var(--fs-xs);
            color: var(--txt-muted);
        }

        /* ===========================
           SKILL MATRIX
           =========================== */
        .skills-wrapper {
            margin-top: 0.75rem;
        }

        .skills-grid {
            display: grid;
            grid-template-columns: minmax(0, 1.4fr) minmax(0, 1fr);
            gap: 0.75rem;
        }

        @media (max-width: 720px) {
            .skills-grid {
                grid-template-columns: minmax(0, 1fr);
            }
        }

        .skill-item {
            margin-bottom: 0.5rem;
        }

        .skill-label-row {
            display: flex;
            justify-content: space-between;
            font-size: var(--fs-xs);
            margin-bottom: 0.15rem;
            font-family: var(--font-mono);
        }

        .skill-bar {
            position: relative;
            width: 100%;
            height: 8px;
            border-radius: 999px;
            background: rgba(255, 255, 255, 0.06);
            overflow: hidden;
        }

        .skill-bar-fill {
            position: absolute;
            inset-block: 0;
            left: 0;
            width: 0;
            border-radius: inherit;
            background: linear-gradient(90deg, var(--accent-red), var(--accent-cyan));
            box-shadow: 0 0 18px rgba(255, 0, 60, 0.7);
            transform-origin: left;
            transition: width 1.4s cubic-bezier(0.19, 1, 0.22, 1);
        }

        .skill-bar-fill[data-skill="python"] { --target: 80%; }
        .skill-bar-fill[data-skill="html"]   { --target: 75%; }
        .skill-bar-fill[data-skill="css"]    { --target: 70%; }

        .skills-matrix-note {
            font-size: var(--fs-xs);
            color: var(--txt-muted);
        }

        /* ===========================
           03_LABS: PROJECT GALLERY
           =========================== */
        .labs-grid {
            display: grid;
            grid-template-columns: repeat(3, minmax(0, 1fr));
            gap: 0.75rem;
            perspective: 1200px;
        }

        @media (max-width: 1024px) {
            .labs-grid {
                grid-template-columns: repeat(2, minmax(0, 1fr));
            }
        }
        @media (max-width: 640px) {
            .labs-grid {
                grid-template-columns: minmax(0, 1fr);
            }
        }

        .project-card {
            position: relative;
            border-radius: 10px;
            height: 220px;
            transform-style: preserve-3d;
            transform: translateZ(0);
        }

        .project-inner {
            position: relative;
            width: 100%;
            height: 100%;
            border-radius: inherit;
            transform-style: preserve-3d;
            transition: transform 0.65s cubic-bezier(0.19, 1, 0.22, 1);
            cursor: pointer;
        }

        .project-front,
        .project-back {
            position: absolute;
            inset: 0;
            border-radius: inherit;
            backface-visibility: hidden;
            padding: 0.8rem;
            display: flex;
            flex-direction: column;
        }

        .project-front {
            background: radial-gradient(circle at top, #1c060b 0%, #050505 60%, #000 100%);
            border: 1px solid rgba(255, 255, 255, 0.1);
            box-shadow: var(--shadow-soft);
        }

        .project-back {
            background: radial-gradient(circle at bottom, #02171b 0%, #050505 60%, #000 100%);
            border: 1px solid rgba(0, 242, 255, 0.2);
            transform: rotateY(180deg);
            box-shadow: var(--shadow-soft);
        }

        .project-card:hover .project-inner {
            transform: rotateY(180deg);
        }

        .project-title {
            font-size: var(--fs-md);
            margin-bottom: 0.2rem;
        }

        .project-tag {
            font-family: var(--font-mono);
            font-size: var(--fs-xs);
            text-transform: uppercase;
            letter-spacing: 0.14em;
            color: var(--accent-red);
            margin-bottom: 0.4rem;
        }

        .project-description {
            font-size: var(--fs-xs);
            color: var(--txt-muted);
            margin-top: auto;
        }

        .project-meta-list {
            font-size: var(--fs-xs);
            margin-top: 0.35rem;
            color: var(--accent-cyan);
        }

        .project-meta-list li::before {
            content: "▸";
            display: inline-block;
            margin-right: 0.2rem;
            color: var(--accent-red);
        }

        .project-link {
            margin-top: 0.45rem;
            font-size: var(--fs-xs);
            color: var(--accent-cyan);
            display: inline-flex;
            align-items: center;
            gap: 0.2rem;
        }

        .project-link::after {
            content: "↗";
            font-size: 0.8em;
        }

        /* ===========================
           04_PY_CORE: PYTHON BLOCK
           =========================== */
        .code-shell {
            border-radius: 8px;
            border: 1px solid rgba(0, 242, 255, 0.4);
            background: radial-gradient(circle at top left, #05141b 0%, #020202 60%, #000 100%);
            overflow: hidden;
            font-family: var(--font-mono);
            font-size: var(--fs-xs);
            line-height: 1.5;
        }

        .code-shell-header {
            display: flex;
            align-items: center;
            justify-content: space-between;
            padding: 0.35rem 0.6rem;
            background: linear-gradient(90deg, rgba(255, 0, 60, 0.6), rgba(0, 242, 255, 0.7));
        }

        .code-shell-dots {
            display: flex;
            gap: 0.25rem;
        }

        .code-shell-dot {
            width: 10px;
            height: 10px;
            border-radius: 50%;
            background: #111;
            box-shadow: 0 0 6px rgba(0, 0, 0, 0.8);
        }

        .code-shell-dot:nth-child(1) { background: #ff5f57; }
        .code-shell-dot:nth-child(2) { background: #febc2e; }
        .code-shell-dot:nth-child(3) { background: #28c840; }

        .code-shell-title {
            font-size: var(--fs-xs);
            letter-spacing: 0.12em;
            text-transform: uppercase;
        }

        .code-shell-body {
            padding: 0.7rem 0.8rem;
            position: relative;
            overflow: auto;
            max-height: 280px;
        }

        .code-shell-body::before {
            content: "";
            position: absolute;
            inset: 0;
            background: repeating-linear-gradient(
                to bottom,
                rgba(0, 0, 0, 0.15) 0,
                rgba(0, 0, 0, 0.15) 1px,
                transparent 1px,
                transparent 3px
            );
            pointer-events: none;
        }

        pre {
            margin: 0;
            white-space: pre;
        }

        .code-line {
            display: block;
        }

        .code-lineno {
            display: inline-block;
            width: 2.2em;
            padding-right: 0.3em;
            color: rgba(255, 255, 255, 0.25);
            user-select: none;
        }

        .token-keyword { color: #ff5c8a; }
        .token-def     { color: #ffd866; }
        .token-name    { color: #a6e22e; }
        .token-number  { color: #ffbc6a; }
        .token-string  { color: #a1efe4; }
        .token-op      { color: #f92672; }
        .token-comment { color: #75715e; font-style: italic; }
        .token-builtin { color: #66d9ef; }

        /* ===========================
           05_PING: CONTACT FORM
           =========================== */
        .contact-grid {
            display: grid;
            grid-template-columns: minmax(0, 1.3fr) minmax(0, 1fr);
            gap: 0.75rem;
        }

        @media (max-width: 960px) {
            .contact-grid {
                grid-template-columns: minmax(0, 1fr);
            }
        }

        .contact-form {
            position: relative;
            padding: 0.7rem;
            border-radius: 8px;
            background: radial-gradient(circle at top, #071219 0%, #010101 60%, #000 100%);
            border: 1px solid rgba(0, 242, 255, 0.3);
            overflow: hidden;
        }

        .contact-form::before {
            content: "";
            position: absolute;
            width: 180%;
            height: 120%;
            left: -40%;
            top: -10%;
            background: conic-gradient(
                from 120deg,
                rgba(255, 0, 60, 0.3),
                transparent,
                rgba(0, 242, 255, 0.35),
                transparent,
                rgba(255, 0, 60, 0.3)
            );
            opacity: 0.18;
            filter: blur(10px);
        }

        .contact-form-inner {
            position: relative;
            z-index: 1;
        }

        .form-row {
            display: grid;
            grid-template-columns: repeat(2, minmax(0, 1fr));
            gap: 0.6rem;
        }

        @media (max-width: 640px) {
            .form-row {
                grid-template-columns: minmax(0, 1fr);
            }
        }

        .field {
            position: relative;
            margin-bottom: 0.6rem;
        }

        .field input,
        .field textarea {
            width: 100%;
            border: none;
            outline: none;
            background: rgba(0, 0, 0, 0.8);
            color: var(--txt-main);
            font-family: var(--font-sans);
            font-size: var(--fs-sm);
            padding: 0.6rem 0.55rem 0.3rem;
            border-radius: 6px;
            border: 1px solid rgba(255, 255, 255, 0.22);
            transition: border-color 0.17s ease, box-shadow 0.17s ease, background 0.2s ease;
        }

        .field textarea {
            resize: vertical;
            min-height: 110px;
        }

        .field-label {
            position: absolute;
            left: 0.55rem;
            top: 0.55rem;
            font-size: var(--fs-xs);
            color: var(--txt-muted);
            pointer-events: none;
            transition: transform 0.18s ease, font-size 0.18s ease, top 0.18s ease, color 0.18s ease;
            background: linear-gradient(180deg, rgba(0, 0, 0, 0.95), rgba(0, 0, 0, 0.7));
            padding: 0 0.2rem;
        }

        .field input:focus,
        .field textarea:focus {
            border-color: var(--accent-cyan);
            box-shadow: 0 0 18px rgba(0, 242, 255, 0.5);
            background: rgba(0, 0, 0, 0.9);
        }

        .field input:focus + .field-label,
        .field textarea:focus + .field-label,
        .field input:not(:placeholder-shown) + .field-label,
        .field textarea:not(:placeholder-shown) + .field-label {
            top: -0.5rem;
            font-size: 0.6rem;
            color: var(--accent-cyan);
        }

        .field input::placeholder,
        .field textarea::placeholder {
            color: transparent;
        }

        .contact-meta {
            font-size: var(--fs-xs);
            color: var(--txt-muted);
            margin-top: 0.4rem;
        }

        .contact-status {
            margin-top: 0.35rem;
            font-family: var(--font-mono);
            font-size: var(--fs-xs);
            color: var(--accent-green);
            min-height: 1em;
        }

        .contact-side {
            border-radius: 8px;
            padding: 0.7rem;
            background: radial-gradient(circle at bottom, #15010b 0%, #020202 60%, #000 100%);
            border: 1px solid rgba(255, 255, 255, 0.12);
        }

        .contact-side-list {
            font-size: var(--fs-xs);
            margin-top: 0.35rem;
        }

        .contact-side-item {
            display: flex;
            justify-content: space-between;
            margin-bottom: 0.3rem;
        }

        .contact-side-item span:first-child {
            color: var(--txt-muted);
        }

        .contact-side-item span:last-child {
            color: var(--accent-cyan);
        }

        /* ===========================
           FOOTER
           =========================== */
        footer {
            padding: 0.5rem 1.35rem 0.9rem;
            font-size: var(--fs-xs);
            color: var(--txt-muted);
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 0.5rem;
        }

        @media (max-width: 640px) {
            footer {
                flex-direction: column;
                align-items: flex-start;
            }
        }

        .footer-badge {
            font-family: var(--font-mono);
            text-transform: uppercase;
            letter-spacing: 0.16em;
        }

        .footer-badge span {
            color: var(--accent-red);
        }

        .footer-meta {
            font-family: var(--font-mono);
        }

        /* ===========================
           REVEAL ANIMATIONS
           =========================== */
        .reveal {
            opacity: 0;
            transform: translateY(12px);
            transition: opacity 0.6s ease, transform 0.6s ease;
        }

        .reveal--visible {
            opacity: 1;
            transform: translateY(0);
        }
    </style>
</head>
<body>
    <!-- MATRIX BACKGROUND -->
    <canvas id="matrix-bg"></canvas>
    <div class="matrix-overlay"></div>
    <div class="vignette"></div>

    <!-- BOOT TERMINAL OVERLAY -->
    <div class="boot-terminal" id="boot-terminal">
        <div class="boot-terminal-inner">
            <div class="boot-output" id="boot-output"></div>
            <span class="boot-cursor" id="boot-cursor">&nbsp;</span>
            <div class="boot-footer-hint" id="boot-footer-hint" style="opacity:0;">
                [HINT] Press ENTER or TAP to override boot and enter YOUSSEF_OS.
            </div>
        </div>
    </div>

    <!-- MAIN APP SHELL -->
    <div class="app-shell" id="app-shell" style="opacity:0; pointer-events:none;">
        <div class="app-frame">
            <!-- TOP NAV -->
            <header class="top-nav">
                <div class="nav-brand">
                    <div class="nav-logo">
                        <div class="nav-logo-dot"></div>
                    </div>
                    <div>
                        <div class="nav-title-main">YOUSSEF_OS</div>
                        <div class="nav-title-sub">Cyberpunk Dev Console</div>
                    </div>
                </div>
                <nav>
                    <div class="nav-mobile-toggle" id="nav-toggle">≡</div>
                    <div class="nav-links" id="nav-links">
                        <a href="#init-hero"><span>Init</span></a>
                        <a href="#data-bio"><span>Data</span></a>
                        <a href="#labs-projects"><span>Labs</span></a>
                        <a href="#py-core"><span>Py_Core</span></a>
                        <a href="#ping-contact"><span>Ping</span></a>
                    </div>
                </nav>
            </header>

            <!-- MAIN CONTENT -->
            <main class="app-main">
                <!-- 01_INIT: HERO -->
                <section id="init-hero" class="reveal">
                    <div class="panel">
                        <div class="panel-inner">
                            <div class="section-label">
                                <span class="section-id">01_INIT</span>
                                <span>// Boot Screen</span>
                            </div>
                            <div class="section-divider"></div>

                            <div class="hero-layout">
                                <!-- LEFT -->
                                <div class="hero-main">
                                    <div class="hero-os-tag">
                                        <span class="hero-os-tag-dot"></span>
                                        <span>System Online</span>
                                        <span>•</span>
                                        <span>Baghdad Node</span>
                                    </div>

                                    <h1 class="hero-title">
                                        <span class="glitch" data-text="YOUSSEF_OS">YOUSSEF_OS</span>
                                    </h1>

                                    <p class="section-subtitle">
                                        A personal cyberpunk operating system for
                                        <strong>Youssef</strong> — a 16-year-old Iraqi developer
                                        crafting Python logic and futuristic web interfaces from
                                        <strong>Baghdad / Al Rusafa</strong>.
                                    </p>

                                    <div class="hero-meta-grid">
                                        <div class="meta-card">
                                            <div class="meta-label">User</div>
                                            <div class="meta-value">Youssef // يوسف</div>
                                        </div>
                                        <div class="meta-card">
                                            <div class="meta-label">Age</div>
                                            <div class="meta-value">16</div>
                                        </div>
                                        <div class="meta-card">
                                            <div class="meta-label">Location</div>
                                            <div class="meta-value">Baghdad – Al Rusafa</div>
                                        </div>
                                        <div class="meta-card">
                                            <div class="meta-label">Status</div>
                                            <div class="meta-value">Grade 4 Scientific</div>
                                        </div>
                                        <div class="meta-card">
                                            <div class="meta-label">Specialty</div>
                                            <div class="meta-value">Python &amp; Web Logic</div>
                                        </div>
                                        <div class="meta-card">
                                            <div class="meta-label">Mode</div>
                                            <div class="meta-value">Cyberpunk / High-Tech UI</div>
                                        </div>
                                    </div>

                                    <div class="hero-status-line">
                                        &gt; STATUS: <span>Ready for incoming missions, collaborations, and game-like web experiences.</span>
                                    </div>

                                    <div class="hero-actions">
                                        <button class="btn-solid" onclick="document.getElementById('labs-projects').scrollIntoView({behavior:'smooth'})">
                                            <span class="btn-icon"></span>
                                            <span>Open Labs</span>
                                        </button>
                                        <button class="btn-ghost" onclick="document.getElementById('ping-contact').scrollIntoView({behavior:'smooth'})">
                                            <span class="btn-icon"></span>
                                            <span>Ping System</span>
                                        </button>
                                    </div>
                                </div>

                                <!-- RIGHT: AVATAR / NETWORK SVG -->
                                <aside class="hero-avatar-panel">
                                    <div class="hero-avatar-top">
                                        <span>Node: YSFX-16</span>
                                        <span>Latency: &lt; 16ms</span>
                                    </div>
                                    <div class="hero-avatar-visual">
                                        <!-- Custom minimal SVG "network map" -->
                                        <svg viewBox="0 0 220 160" xmlns="http://www.w3.org/2000/svg">
                                            <defs>
                                                <linearGradient id="grad-red" x1="0%" y1="0%" x2="100%" y2="100%">
                                                    <stop offset="0%" stop-color="#ff003c" />
                                                    <stop offset="100%" stop-color="#ff9aa7" />
                                                </linearGradient>
                                                <linearGradient id="grad-cyan" x1="0%" y1="0%" x2="100%" y2="0%">
                                                    <stop offset="0%" stop-color="#00f2ff" />
                                                    <stop offset="100%" stop-color="#00ff7f" />
                                                </linearGradient>
                                                <radialGradient id="grad-node" cx="50%" cy="50%" r="50%">
                                                    <stop offset="0%" stop-color="#ffffff" />
                                                    <stop offset="40%" stop-color="#00f2ff" />
                                                    <stop offset="100%" stop-color="transparent" />
                                                </radialGradient>
                                            </defs>

                                            <!-- Background grid -->
                                            <g stroke="#1c1c1c" stroke-width="0.5">
                                                <path d="M10 20 H210" />
                                                <path d="M10 50 H210" />
                                                <path d="M10 80 H210" />
                                                <path d="M10 110 H210" />
                                                <path d="M10 140 H210" />

                                                <path d="M40 10 V150" />
                                                <path d="M80 10 V150" />
                                                <path d="M120 10 V150" />
                                                <path d="M160 10 V150" />
                                                <path d="M200 10 V150" />
                                            </g>

                                            <!-- Connecting lines -->
                                            <g stroke="url(#grad-cyan)" stroke-width="1.4" stroke-linecap="round">
                                                <polyline points="30,130 80,100 120,120 170,60" opacity="0.75"/>
                                                <polyline points="40,40 80,60 130,40 190,80" opacity="0.45"/>
                                                <polyline points="50,120 120,70 190,120" opacity="0.35"/>
                                            </g>

                                            <!-- Nodes -->
                                            <g>
                                                <circle cx="80" cy="100" r="5" fill="url(#grad-node)" />
                                                <circle cx="120" cy="120" r="4" fill="url(#grad-node)" />
                                                <circle cx="170" cy="60" r="6" fill="url(#grad-node)" />
                                                <circle cx="40" cy="40" r="4" fill="url(#grad-node)" />
                                                <circle cx="190" cy="80" r="4" fill="url(#grad-node)" />
                                                <circle cx="50" cy="120" r="4" fill="url(#grad-node)" />
                                                <circle cx="120" cy="70" r="5" fill="url(#grad-node)" />
                                                <circle cx="190" cy="120" r="4" fill="url(#grad-node)" />
                                            </g>

                                            <!-- Central node = "USER" -->
                                            <g>
                                                <circle cx="120" cy="85" r="14" fill="rgba(2,2,2,0.9)" stroke="url(#grad-red)" stroke-width="1.5" />
                                                <circle cx="120" cy="85" r="5" fill="#ff003c" />
                                                <circle cx="120" cy="85" r="9" fill="none" stroke="#ff597a" stroke-width="1" stroke-dasharray="3 3" />
                                                <text x="120" y="87" text-anchor="middle" font-size="7" fill="#ffffff" font-family="monospace">YS</text>
                                            </g>

                                            <!-- Label -->
                                            <g font-family="monospace" font-size="7" fill="#00f2ff">
                                                <text x="14" y="18">USER: YOUSSEF</text>
                                                <text x="14" y="30" fill="#ff708f">MODE: DEV</text>
                                                <text x="120" y="154" text-anchor="middle" fill="#ffffff99">Baghdad / Al Rusafa</text>
                                            </g>
                                        </svg>
                                    </div>
                                    <div class="hero-avatar-foot">
                                        <span>Python • HTML • CSS</span>
                                        <span>SYS-ID: 0x16-IRQ</span>
                                    </div>
                                </aside>
                            </div>
                        </div>
                    </div>
                </section>

                <div class="sections-grid">
                    <!-- LEFT COLUMN: DATA + LABS -->
                    <div>
                        <!-- 02_DATA: BIO -->
                        <section id="data-bio" class="reveal">
                            <div class="panel">
                                <div class="panel-inner">
                                    <div class="section-label">
                                        <span class="section-id">02_DATA</span>
                                        <span>// Identity Matrix</span>
                                    </div>
                                    <div class="section-divider"></div>
                                    <h2 class="section-heading">
                                        <span class="glitch" data-text="PROFILE">PROFILE</span>
                                    </h2>
                                    <p class="section-subtitle">
                                        Behind the neon: Youssef is a self-taught
                                        <strong>Python</strong> and <strong>Web</strong> developer,
                                        learning, experimenting and building at 16 — turning logic into interfaces and interfaces into experiences.
                                    </p>

                                    <div class="bio-grid" style="margin-top:0.75rem;">
                                        <!-- CARD 1: Origin -->
                                        <article class="bio-card">
                                            <div class="bio-icon">
                                                <!-- simple svg icon -->
                                                <svg viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                                                    <circle cx="12" cy="12" r="10" fill="none" stroke="#00f2ff" stroke-width="1.3"/>
                                                    <path d="M12 2a7 7 0 0 0 0 20a7 9 0 0 0 0-20z" fill="none" stroke="#ff003c" stroke-width="1.2"/>
                                                    <path d="M4 9h16M4 15h16" stroke="#00f2ff" stroke-width="1"/>
                                                </svg>
                                            </div>
                                            <div class="bio-title">Origin Node</div>
                                            <div class="bio-text">
                                                Born and based in <strong>Iraq / Baghdad</strong>, running from the
                                                <strong>Al Rusafa</strong> zone — balancing school (4th scientific) with late-night coding sessions.
                                            </div>
                                        </article>

                                        <!-- CARD 2: Mindset -->
                                        <article class="bio-card">
                                            <div class="bio-icon">
                                                <svg viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                                                    <rect x="3" y="3" width="18" height="18" rx="2" fill="none" stroke="#00f2ff" stroke-width="1.3"/>
                                                    <path d="M7 9h4v4H7zM13 7h4v3h-4zM13 13h4v4h-4z" fill="none" stroke="#ff003c" stroke-width="1.2"/>
                                                </svg>
                                            </div>
                                            <div class="bio-title">Logic-First Thinking</div>
                                            <div class="bio-text">
                                                Loves breaking problems into <strong>small logical steps</strong>.
                                                From algorithms to UI states, every part of the system has a reason to exist.
                                            </div>
                                        </article>

                                        <!-- CARD 3: Focus -->
                                        <article class="bio-card">
                                            <div class="bio-icon">
                                                <svg viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                                                    <circle cx="12" cy="12" r="7" fill="none" stroke="#00f2ff" stroke-width="1.4"/>
                                                    <circle cx="12" cy="12" r="3" fill="none" stroke="#ff003c" stroke-width="1.4"/>
                                                    <path d="M12 2v3M12 19v3M2 12h3M19 12h3" stroke="#00f2ff" stroke-width="1.2"/>
                                                </svg>
                                            </div>
                                            <div class="bio-title">Current Focus</div>
                                            <div class="bio-text">
                                                Building <strong>Python</strong> scripts, <strong>web UI</strong> layouts,
                                                and experimenting with <strong>OS-like interfaces</strong> inspired by
                                                games, anime, and sci-fi.
                                            </div>
                                        </article>

                                        <!-- CARD 4: Languages -->
                                        <article class="bio-card">
                                            <div class="bio-icon">
                                                <svg viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                                                    <path d="M4 5h8v6H4zM4 13h8v6H4zM14 7h6M14 11h4M14 15h6M14 19h4" fill="none" stroke="#00f2ff" stroke-width="1.2"/>
                                                </svg>
                                            </div>
                                            <div class="bio-title">Languages</div>
                                            <div class="bio-text">
                                                Comfortable with <strong>Python</strong>, <strong>HTML5</strong>,
                                                and <strong>CSS3</strong>. Always adding new tools to the stack.
                                            </div>
                                        </article>

                                        <!-- CARD 5: Goals -->
                                        <article class="bio-card">
                                            <div class="bio-icon">
                                                <svg viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                                                    <path d="M4 20l3-9l5 3l8-11" fill="none" stroke="#ff003c" stroke-width="1.4"/>
                                                    <circle cx="20" cy="3" r="2" fill="none" stroke="#00f2ff" stroke-width="1.2"/>
                                                </svg>
                                            </div>
                                            <div class="bio-title">Next Goals</div>
                                            <div class="bio-text">
                                                Learn <strong>JavaScript deeply</strong>, explore backend frameworks,
                                                and eventually ship <strong>full web apps &amp; indie tools</strong>.
                                            </div>
                                        </article>

                                        <!-- CARD 6: Philosophy -->
                                        <article class="bio-card">
                                            <div class="bio-icon">
                                                <svg viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                                                    <path d="M5 5h14v6H5zM9 11v8M15 11v8" fill="none" stroke="#00f2ff" stroke-width="1.2"/>
                                                    <path d="M9 19h6" stroke="#ff003c" stroke-width="1.4"/>
                                                </svg>
                                            </div>
                                            <div class="bio-title">Philosophy</div>
                                            <div class="bio-text">
                                                Code should feel like a game UI — <strong>fast</strong>,
                                                <strong>responsive</strong>, and <strong>fun</strong> to interact with.
                                            </div>
                                        </article>
                                    </div>

                                    <!-- SKILLS -->
                                    <div class="skills-wrapper">
                                        <div class="skills-grid">
                                            <div>
                                                <h3 style="font-size:var(--fs-md); margin-bottom:0.3rem;">Skill Matrix</h3>
                                                <div class="skill-item">
                                                    <div class="skill-label-row">
                                                        <span>Python</span>
                                                        <span>Above Beginner</span>
                                                    </div>
                                                    <div class="skill-bar">
                                                        <div class="skill-bar-fill" data-skill="python"></div>
                                                    </div>
                                                </div>
                                                <div class="skill-item">
                                                    <div class="skill-label-row">
                                                        <span>HTML5</span>
                                                        <span>Growing</span>
                                                    </div>
                                                    <div class="skill-bar">
                                                        <div class="skill-bar-fill" data-skill="html"></div>
                                                    </div>
                                                </div>
                                                <div class="skill-item">
                                                    <div class="skill-label-row">
                                                        <span>CSS3</span>
                                                        <span>Growing</span>
                                                    </div>
                                                    <div class="skill-bar">
                                                        <div class="skill-bar-fill" data-skill="css"></div>
                                                    </div>
                                                </div>
                                            </div>
                                            <div>
                                                <div class="skills-matrix-note">
                                                    Each bar represents how comfortable Youssef feels <strong>today</strong>.
                                                    The plan is simple: keep pushing code, keep the progress bars filling.
                                                </div>
                                            </div>
                                        </div>
                                    </div>
                                </div>
                            </div>
                        </section>

                        <!-- 03_LABS: PROJECTS -->
                        <section id="labs-projects" class="reveal">
                            <div class="panel">
                                <div class="panel-inner">
                                    <div class="section-label">
                                        <span class="section-id">03_LABS</span>
                                        <span>// Experiments &amp; Projects</span>
                                    </div>
                                    <div class="section-divider"></div>
                                    <h2 class="section-heading">
                                        <span class="glitch" data-text="LABS">LABS</span>
                                    </h2>
                                    <p class="section-subtitle">
                                        A small collection of experiments — like save slots in a game —
                                        showing how Youssef thinks, structures, and designs.
                                    </p>

                                    <div class="labs-grid" style="margin-top:0.75rem;">
                                        <!-- PROJECT 1 -->
                                        <article class="project-card">
                                            <div class="project-inner">
                                                <!-- Front -->
                                                <div class="project-front">
                                                    <div class="project-tag">PYTHON • CONSOLE</div>
                                                    <div class="project-title">Study Session Timer</div>
                                                    <p class="project-description">
                                                        A Python script that structures study time into focused cycles,
                                                        helping keep school work on track like a mission timer.
                                                    </p>
                                                </div>
                                                <!-- Back -->
                                                <div class="project-back">
                                                    <div class="project-title">Tech Stack</div>
                                                    <ul class="project-meta-list">
                                                        <li>Core: Python</li>
                                                        <li>Concept: Timer, Loops, Input / Output</li>
                                                        <li>Goal: Build discipline &amp; focus</li>
                                                    </ul>
                                                    <a class="project-link" href="#py-core">
                                                        View Logic Snippet
                                                    </a>
                                                </div>
                                            </div>
                                        </article>

                                        <!-- PROJECT 2 -->
                                        <article class="project-card">
                                            <div class="project-inner">
                                                <div class="project-front">
                                                    <div class="project-tag">WEB • UI</div>
                                                    <div class="project-title">Mini HUD Landing</div>
                                                    <p class="project-description">
                                                        A small landing page styled like a game HUD: panels, neon borders,
                                                        and responsive layout built with HTML &amp; CSS only.
                                                    </p>
                                                </div>
                                                <div class="project-back">
                                                    <div class="project-title">Highlights</div>
                                                    <ul class="project-meta-list">
                                                        <li>Pure HTML5 / CSS3</li>
                                                        <li>Responsiveness with flex and clamp()</li>
                                                        <li>Inspired by Konami-style menus</li>
                                                    </ul>
                                                    <span class="project-link">Local project (not deployed yet)</span>
                                                </div>
                                            </div>
                                        </article>

                                        <!-- PROJECT 3 -->
                                        <article class="project-card">
                                            <div class="project-inner">
                                                <div class="project-front">
                                                    <div class="project-tag">EXPERIMENT</div>
                                                    <div class="project-title">Number Guessing Game</div>
                                                    <p class="project-description">
                                                        Simple Python terminal game that asks the user to guess a number,
                                                        with hints and attempt limits.
                                                    </p>
                                                </div>
                                                <div class="project-back">
                                                    <div class="project-title">Concepts</div>
                                                    <ul class="project-meta-list">
                                                        <li>While loops</li>
                                                        <li>Random numbers</li>
                                                        <li>Condition branches</li>
                                                    </ul>
                                                    <span class="project-link">Source: Local script</span>
                                                </div>
                                            </div>
                                        </article>
                                    </div>
                                </div>
                            </div>
                        </section>
                    </div>

                    <!-- RIGHT COLUMN: PY_CORE + PING -->
                    <div>
                        <!-- 04_PY_CORE -->
                        <section id="py-core" class="reveal">
                            <div class="panel">
                                <div class="panel-inner">
                                    <div class="section-label">
                                        <span class="section-id">04_PY_CORE</span>
                                        <span>// Logic Snippet</span>
                                    </div>
                                    <div class="section-divider"></div>
                                    <h2 class="section-heading">
                                        <span class="glitch" data-text="PY_CORE">PY_CORE</span>
                                    </h2>
                                    <p class="section-subtitle">
                                        A simplified Python logic that shows how Youssef might structure
                                        a <strong>study session manager</strong> — using loops, functions, and basic time handling.
                                    </p>

                                    <div class="code-shell" style="margin-top:0.7rem;">
                                        <div class="code-shell-header">
                                            <div class="code-shell-dots">
                                                <div class="code-shell-dot"></div>
                                                <div class="code-shell-dot"></div>
                                                <div class="code-shell-dot"></div>
                                            </div>
                                            <div class="code-shell-title">study_session.py</div>
                                        </div>
                                        <div class="code-shell-body">
<pre>
<span class="code-line"><span class="code-lineno">1</span><span class="token-comment"># Simple study session timer logic</span></span>
<span class="code-line"><span class="code-lineno">2</span><span class="token-comment"># Author: Youssef / Baghdad</span></span>
<span class="code-line"><span class="code-lineno">3</span><span class="token-keyword">import</span> <span class="token-builtin">time</span></span>
<span class="code-line"><span class="code-lineno">4</span></span>
<span class="code-line"><span class="code-lineno">5</span><span class="token-keyword">def</span> <span class="token-def">countdown</span>(<span class="token-name">seconds</span>):</span>
<span class="code-line"><span class="code-lineno">6</span>    <span class="token-string">"""Simple blocking countdown (console version)."""</span></span>
<span class="code-line"><span class="code-lineno">7</span>    <span class="token-keyword">while</span> <span class="token-name">seconds</span> <span class="token-op">&gt;</span> <span class="token-number">0</span>:</span>
<span class="code-line"><span class="code-lineno">8</span>        <span class="token-builtin">print</span>(<span class="token-string">f"&gt; Remaining: </span><span class="token-string">{seconds}</span><span class="token-string"> sec"</span>, end=<span class="token-string">"\r"</span>)</span>
<span class="code-line"><span class="code-lineno">9</span>        <span class="token-builtin">time</span>.<span class="token-name">sleep</span>(<span class="token-number">1</span>)</span>
<span class="code-line"><span class="code-lineno">10</span>        <span class="token-name">seconds</span> <span class="token-op">-=</span> <span class="token-number">1</span></span>
<span class="code-line"><span class="code-lineno">11</span>    <span class="token-builtin">print</span>(<span class="token-string">"\n&gt; Time is up! Take a short break."</span>)</span>
<span class="code-line"><span class="code-lineno">12</span></span>
<span class="code-line"><span class="code-lineno">13</span><span class="token-keyword">def</span> <span class="token-def">study_session</span>(<span class="token-name">focus_minutes</span><span class="token-op">=</span><span class="token-number">25</span>, <span class="token-name">break_minutes</span><span class="token-op">=</span><span class="token-number">5</span>, <span class="token-name">cycles</span><span class="token-op">=</span><span class="token-number">3</span>):</span>
<span class="code-line"><span class="code-lineno">14</span>    <span class="token-comment"># Keep the logic simple &amp; readable</span></span>
<span class="code-line"><span class="code-lineno">15</span>    <span class="token-keyword">for</span> <span class="token-name">cycle</span> <span class="token-keyword">in</span> <span class="token-builtin">range</span>(<span class="token-number">1</span>, <span class="token-name">cycles</span> <span class="token-op">+</span> <span class="token-number">1</span>):</span>
<span class="code-line"><span class="code-lineno">16</span>        <span class="token-builtin">print</span>(<span class="token-string">f"\n=== Cycle </span><span class="token-string">{cycle}</span><span class="token-string"> / </span><span class="token-string">{cycles}</span><span class="token-string"> ==="</span>)</span>
<span class="code-line"><span class="code-lineno">17</span>        <span class="token-builtin">print</span>(<span class="token-string">"&gt; Focus time started. Stay off your phone."</span>)</span>
<span class="code-line"><span class="code-lineno">18</span>        <span class="token-name">countdown</span>(<span class="token-name">focus_minutes</span> <span class="token-op">*</span> <span class="token-number">60</span>)</span>
<span class="code-line"><span class="code-lineno">19</span></span>
<span class="code-line"><span class="code-lineno">20</span>        <span class="token-keyword">if</span> <span class="token-name">cycle</span> <span class="token-op">==</span> <span class="token-name">cycles</span>:</span>
<span class="code-line"><span class="code-lineno">21</span>            <span class="token-builtin">print</span>(<span class="token-string">"&gt; Session complete. Nice work, Youssef!"</span>)</span>
<span class="code-line"><span class="code-lineno">22</span>            <span class="token-keyword">break</span></span>
<span class="code-line"><span class="code-lineno">23</span></span>
<span class="code-line"><span class="code-lineno">24</span>        <span class="token-builtin">print</span>(<span class="token-string">"&gt; Break time. Breathe &amp; move a little."</span>)</span>
<span class="code-line"><span class="code-lineno">25</span>        <span class="token-name">countdown</span>(<span class="token-name">break_minutes</span> <span class="token-op">*</span> <span class="token-number">60</span>)</span>
<span class="code-line"><span class="code-lineno">26</span></span>
<span class="code-line"><span class="code-lineno">27</span><span class="token-keyword">if</span> <span class="token-name">__name__</span> <span class="token-op">==</span> <span class="token-string">"__main__"</span>:</span>
<span class="code-line"><span class="code-lineno">28</span>    <span class="token-builtin">print</span>(<span class="token-string">"Launching YOUSSEF study OS..."</span>)</span>
<span class="code-line"><span class="code-lineno">29</span>    <span class="token-name">study_session</span>(<span class="token-number">15</span>, <span class="token-number">3</span>, <span class="token-number">2</span>)  <span class="token-comment"># shorter test session</span></span>
</pre>
                                        </div>
                                    </div>
                                </div>
                            </div>
                        </section>

                        <!-- 05_PING: CONTACT -->
                        <section id="ping-contact" class="reveal">
                            <div class="panel">
                                <div class="panel-inner">
                                    <div class="section-label">
                                        <span class="section-id">05_PING</span>
                                        <span>// Contact Gateway</span>
                                    </div>
                                    <div class="section-divider"></div>
                                    <h2 class="section-heading">
                                        <span class="glitch" data-text="PING">PING</span>
                                    </h2>
                                    <p class="section-subtitle">
                                        Send a signal to Youssef. Whether it's a project idea, a learning opportunity,
                                        or just to say "keep coding" — the OS is listening.
                                    </p>

                                    <div class="contact-grid" style="margin-top:0.75rem;">
                                        <!-- FORM -->
                                        <form class="contact-form" autocomplete="off" id="contact-form">
                                            <div class="contact-form-inner">
                                                <div class="form-row">
                                                    <div class="field">
                                                        <input type="text" id="name" name="name" placeholder=" " required />
                                                        <label class="field-label" for="name">Name</label>
                                                    </div>
                                                    <div class="field">
                                                        <input type="email" id="email" name="email" placeholder=" " required />
                                                        <label class="field-label" for="email">Email</label>
                                                    </div>
                                                </div>
                                                <div class="field">
                                                    <input type="text" id="subject" name="subject" placeholder=" " />
                                                    <label class="field-label" for="subject">Subject (optional)</label>
                                                </div>
                                                <div class="field">
                                                    <textarea id="message" name="message" placeholder=" " required></textarea>
                                                    <label class="field-label" for="message">Message</label>
                                                </div>
                                                <button type="submit" class="btn-solid">
                                                    <span class="btn-icon"></span>
                                                    <span>Send Ping</span>
                                                </button>
                                                <div class="contact-meta">
                                                    This form is a <strong>front-end demo</strong>. To really send messages,
                                                    connect it to an email API or backend later.
                                                </div>
                                                <div class="contact-status" id="contact-status"></div>
                                            </div>
                                        </form>

                                        <!-- SIDE PANEL -->
                                        <aside class="contact-side">
                                            <div class="section-label" style="margin-bottom:0.3rem;">
                                                <span class="section-id">LINKS</span>
                                                <span>// System Channels</span>
                                            </div>
                                            <div class="contact-side-list">
                                                <div class="contact-side-item">
                                                    <span>Primary Node</span>
                                                    <span>Baghdad / IRQ</span>
                                                </div>
                                                <div class="contact-side-item">
                                                    <span>Preferred Lang</span>
                                                    <span>Arabic / English</span>
                                                </div>
                                                <div class="contact-side-item">
                                                    <span>Focus Time</span>
                                                    <span>Evenings (Baghdad Time)</span>
                                                </div>
                                                <div class="contact-side-item">
                                                    <span>Tech</span>
                                                    <span>Python • HTML • CSS</span>
                                                </div>
                                            </div>
                                            <p class="contact-meta" style="margin-top:0.4rem;">
                                                Replace this block with real links (GitHub, Email, Discord)
                                                once you're ready to share your work publicly.
                                            </p>
                                        </aside>
                                    </div>
                                </div>
                            </div>
                        </section>
                    </div>
                </div>
            </main>

            <!-- FOOTER -->
            <footer>
                <div class="footer-badge">
                    &lt;Youssef_OS/&gt; <span>v1.0</span>
                </div>
                <div class="footer-meta">
                    Built in Iraq • Designed as a Personal Operating System
                </div>
            </footer>
        </div>
    </div>

    <!-- ===========================
         JAVASCRIPT ENGINE
         =========================== -->
    <script>
        // ==============================
        // MATRIX BACKGROUND (CANVAS)
        // ==============================
        (function () {
            const canvas = document.getElementById('matrix-bg');
            const ctx = canvas.getContext('2d');

            let width, height, columns, drops;
            const characters = '01[]{}<>/\\=+-_*#@&%$';
            const charsArray = characters.split('');
            const fontSize = 14;
            const color = '#ff003c'; // cyber red

            function resize() {
                width = canvas.width = window.innerWidth;
                height = canvas.height = window.innerHeight;
                columns = Math.floor(width / fontSize);
                drops = Array(columns).fill(1);
            }

            function draw() {
                // fade effect
                ctx.fillStyle = 'rgba(0, 0, 0, 0.08)';
                ctx.fillRect(0, 0, width, height);

                ctx.fillStyle = color;
                ctx.font = fontSize + 'px monospace';

                for (let i = 0; i < drops.length; i++) {
                    const char = charsArray[Math.floor(Math.random() * charsArray.length)];
                    const x = i * fontSize;
                    const y = drops[i] * fontSize;

                    ctx.fillText(char, x, y);

                    if (y > height && Math.random() > 0.975) {
                        drops[i] = 0;
                    }
                    drops[i]++;
                }

                requestAnimationFrame(draw);
            }

            window.addEventListener('resize', resize);
            resize();
            draw();
        })();

        // ==============================
        // BOOT TERMINAL TYPING EFFECT
        // ==============================
        (function () {
            const lines = [
                'YOUSSEF_OS :: BOOT SEQUENCE INITIATED...',
                '',
                '[META] Name:        Youssef',
                '[META] Age:         16',
                '[META] Location:    Baghdad - Al Rusafa',
                '[META] Status:      Grade 4 Scientific',
                '[META] Specialty:   Python & Web Logic',
                '',
                '[SYS] Loading visual modules...',
                '[SYS] Initializing Matrix background...',
                '[SYS] Mounting portfolio sections: INIT, DATA, LABS, PY_CORE, PING...',
                '[SYS] Scanlines online, glitch engine stable.',
                '',
                '[OK] Boot complete. Welcome to YOUSSEF_OS.'
            ];

            const bootTerminal = document.getElementById('boot-terminal');
            const bootOutput = document.getElementById('boot-output');
            const bootCursor = document.getElementById('boot-cursor');
            const bootFooterHint = document.getElementById('boot-footer-hint');
            const appShell = document.getElementById('app-shell');

            let currentLine = 0;
            let currentChar = 0;
            const typingDelay = 28;
            const lineDelay = 250;
            let skipping = false;

            function typeNextChar() {
                if (skipping) return;

                if (currentLine >= lines.length) {
                    bootFooterHint.style.opacity = '1';
                    enableSkip();
                    return;
                }

                const line = lines[currentLine];

                if (currentChar < line.length) {
                    bootOutput.textContent += line[currentChar];
                    currentChar++;
                    setTimeout(typeNextChar, typingDelay);
                } else {
                    bootOutput.textContent += '\n';
                    currentLine++;
                    currentChar = 0;
                    setTimeout(typeNextChar, lineDelay);
                }
            }

            function showMainUI() {
                // Fade out terminal
                bootTerminal.style.transition = 'opacity 0.7s ease';
                bootTerminal.style.opacity = '0';
                bootCursor.style.display = 'none';
                setTimeout(() => {
                    bootTerminal.style.display = 'none';
                }, 750);

                // Fade in main app
                appShell.style.transition = 'opacity 0.8s ease';
                appShell.style.opacity = '1';
                appShell.style.pointerEvents = 'auto';
            }

            function skipTyping() {
                if (skipping) return;
                skipping = true;

                // Immediately print all lines
                bootOutput.textContent = lines.join('\n') + '\n';
                bootFooterHint.style.opacity = '1';

                // After tiny delay, show main UI
                setTimeout(showMainUI, 350);
            }

            function enableSkip() {
                const handler = (e) => {
                    if (e.type === 'keydown' && e.key !== 'Enter') return;
                    window.removeEventListener('keydown', handler);
                    window.removeEventListener('click', handler);
                    showMainUI();
                };
                window.addEventListener('keydown', handler);
                window.addEventListener('click', handler);
            }

            // Allow user to interrupt anytime with Enter / click
            window.addEventListener('keydown', (e) => {
                if (e.key === 'Enter') skipTyping();
            });
            window.addEventListener('click', skipTyping);

            // Start typing
            typeNextChar();
        })();

        // ==============================
        // NAV MOBILE TOGGLE
        // ==============================
        (function () {
            const toggle = document.getElementById('nav-toggle');
            const links = document.getElementById('nav-links');

            if (!toggle || !links) return;

            toggle.addEventListener('click', () => {
                links.classList.toggle('nav-links--open');
            });

            links.querySelectorAll('a').forEach(a => {
                a.addEventListener('click', () => {
                    links.classList.remove('nav-links--open');
                });
            });
        })();

        // ==============================
        // SECTION REVEAL ON SCROLL
        // ==============================
        (function () {
            const revealEls = document.querySelectorAll('.reveal');

            const observer = new IntersectionObserver((entries) => {
                entries.forEach(entry => {
                    if (entry.isIntersecting) {
                        entry.target.classList.add('reveal--visible');
                        observer.unobserve(entry.target);
                    }
                });
            }, {
                threshold: 0.18
            });

            revealEls.forEach(el => observer.observe(el));
        })();

        // ==============================
        // SKILL BARS ANIMATION ON SCROLL
        // ==============================
        (function () {
            const fills = document.querySelectorAll('.skill-bar-fill');

            const observer = new IntersectionObserver((entries) => {
                entries.forEach(entry => {
                    if (entry.isIntersecting) {
                        const el = entry.target;
                        const target = getComputedStyle(el).getPropertyValue('--target').trim() || '0%';
                        el.style.width = target;
                        observer.unobserve(el);
                    }
                });
            }, {
                threshold: 0.4
            });

            fills.forEach(f => observer.observe(f));
        })();

        // ==============================
        // CONTACT FORM (FRONT-END ONLY)
        // ==============================
        (function () {
            const form = document.getElementById('contact-form');
            const status = document.getElementById('contact-status');

            if (!form) return;

            form.addEventListener('submit', (e) => {
                e.preventDefault();

                const name = form.name.value.trim();
                const email = form.email.value.trim();
                const message = form.message.value.trim();

                if (!name || !email || !message) {
                    status.style.color = '#ff003c';
                    status.textContent = '> ERROR: Please fill all required fields.';
                    return;
                }

                status.style.color = '#00ff7f';
                status.textContent = '> PING SENT (demo): Your message is ready to be wired to a backend later.';

                form.reset();
                setTimeout(() => {
                    status.textContent = '';
                }, 4000);
            });
        })();
    </script>
</body>
</html>
 
