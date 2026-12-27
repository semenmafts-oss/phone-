# phone-
<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>CASE LAB — Minimal 3D Custom Studio</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600&display=swap" rel="stylesheet" />
  <style>
    :root {
      --bg: #FAFAFA;
      --surface: #FFFFFF;
      --text: #111111;
      --muted: #6E6E73;
      --border: #E5E5E7;
      --accent: #111111;
      --radius: 20px;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
      background: var(--bg);
      color: var(--text);
      -webkit-font-smoothing: antialiased;
      line-height: 1.5;
    }
    header {
      position: sticky;
      top: 0;
      z-index: 40;
      background: rgba(250, 250, 250, 0.85);
      backdrop-filter: blur(18px);
      border-bottom: 1px solid var(--border);
      padding: 16px 32px;
      display: flex;
      align-items: center;
      justify-content: space-between;
    }
    .logo {
      font-size: 16px;
      font-weight: 600;
      letter-spacing: 0.14em;
      text-transform: uppercase;
    }
    .header-actions {
      display: flex;
      align-items: center;
      gap: 12px;
    }
    .currency-select, .btn-outline, .btn-dark {
      font-family: inherit;
      font-size: 13px;
      font-weight: 500;
      border-radius: 999px;
      cursor: pointer;
      transition: all 0.2s ease;
    }
    .currency-select {
      background: var(--surface);
      border: 1px solid var(--border);
      padding: 8px 14px;
      color: var(--text);
    }
    .btn-outline {
      background: var(--surface);
      border: 1px solid var(--border);
      padding: 8px 16px;
      color: var(--text);
    }
    .btn-outline:hover { border-color: var(--text); }
    .btn-dark {
      background: var(--accent);
      color: #fff;
      border: 1px solid var(--accent);
      padding: 10px 20px;
    }
    .btn-dark:hover { opacity: 0.88; }
    .container {
      max-width: 1280px;
      margin: 0 auto;
      padding: 36px 24px 80px;
    }
    .studio-grid {
      display: grid;
      grid-template-columns: 1.35fr 0.65fr;
      gap: 24px;
      align-items: start;
    }
    @media (max-width: 960px) {
      .studio-grid { grid-template-columns: 1fr; }
    }
    .viewer-card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      overflow: hidden;
      position: relative;
      height: 580px;
      display: flex;
      flex-direction: column;
    }
    #canvas-wrap {
      flex: 1;
      width: 100%;
      height: 100%;
      cursor: grab;
      background: radial-gradient(circle at 50% 35%, #FFFFFF 0%, #EFEFF2 100%);
    }
    #canvas-wrap:active { cursor: grabbing; }
    .viewer-overlay-top {
      position: absolute;
      top: 18px;
      left: 20px;
      right: 20px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      pointer-events: none;
    }
    .badge {
      pointer-events: auto;
      background: rgba(255,255,255,0.85);
      backdrop-filter: blur(10px);
      border: 1px solid var(--border);
      padding: 6px 14px;
      border-radius: 999px;
      font-size: 12px;
      font-weight: 500;
      color: var(--text);
    }
    .viewer-controls {
      position: absolute;
      bottom: 20px;
      left: 50%;
      transform: translateX(-50%);
      display: flex;
      gap: 10px;
      background: rgba(255,255,255,0.88);
      backdrop-filter: blur(14px);
      border: 1px solid var(--border);
      padding: 8px;
      border-radius: 999px;
      box-shadow: 0 12px 30px rgba(0,0,0,0.06);
    }
    .panel {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 24px;
      display: flex;
      flex-direction: column;
      gap: 20px;
    }
    .panel h1 {
      font-size: 22px;
      font-weight: 600;
      letter-spacing: -0.02em;
    }
    .subtitle {
      font-size: 13px;
      color: var(--muted);
      margin-top: 2px;
    }
    .field label {
      display: block;
      font-size: 11px;
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.08em;
      color: var(--muted);
      margin-bottom: 8px;
    }
    .device-pills {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
    }
    .pill {
      padding: 8px 14px;
      border-radius: 10px;
      border: 1px solid var(--border);
      background: #fff;
      font-size: 13px;
      font-weight: 500;
      cursor: pointer;
      transition: all 0.15s ease;
    }
    .pill.active {
      background: var(--text);
      color: #fff;
      border-color: var(--text);
    }
    select.model-select, input.text-input {
      width: 100%;
      padding: 10px 14px;
      border: 1px solid var(--border);
      border-radius: 10px;
      font-family: inherit;
      font-size: 13px;
      background: #fff;
      color: var(--text);
    }
    .swatches {
      display: flex;
      gap: 10px;
      flex-wrap: wrap;
    }
    .swatch {
      width: 28px;
      height: 28px;
      border-radius: 50%;
      border: 2px solid transparent;
      cursor: pointer;
      box-shadow: inset 0 0 0 1px rgba(0,0,0,0.1);
      transition: transform 0.15s ease;
    }
    .swatch.active {
      border-color: var(--text);
      transform: scale(1.12);
    }
    .range-row {
      display: flex;
      align-items: center;
      gap: 12px;
    }
    .range-row input[type="range"] {
      flex: 1;
      accent-color: var(--text);
    }
    .price-row {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding-top: 14px;
      border-top: 1px solid var(--border);
    }
    .price {
      font-size: 24px;
      font-weight: 600;
      letter-spacing: -0.02em;
    }
    .upload-label {
      display: block;
      text-align: center;
      padding: 10px;
      border: 1px dashed var(--border);
      border-radius: 10px;
      font-size: 13px;
      cursor: pointer;
      color: var(--muted);
    }
    .upload-label:hover { border-color: var(--text); color: var(--text); }
    input[type="file"] { display: none; }
    .drawer {
      position: fixed;
      top: 0;
      right: -380px;
      width: 360px;
      max-width: 100%;
      height: 100vh;
      background: #fff;
      border-left: 1px solid var(--border);
      z-index: 60;
      padding: 24px;
      display: flex;
      flex-direction: column;
      transition: right 0.28s ease;
      box-shadow: -20px 0 40px rgba(0,0,0,0.06);
    }
    .drawer.open { right: 0; }
    .drawer-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding-bottom: 16px;
      border-bottom: 1px solid var(--border);
    }
    .cart-items {
      flex: 1;
      overflow-y: auto;
      padding: 16px 0;
      display: flex;
      flex-direction: column;
      gap: 12px;
    }
    .cart-item {
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 12px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 13px;
    }
  </style>
  <script type="importmap">
    {
      "imports": {
        "three": "https://unpkg.com/three@0.160.0/build/three.module.js",
        "three/addons/": "https://unpkg.com/three@0.160.0/examples/jsm/"
      }
    }
  </script>
</head>
<body>
  <header>
    <div class="logo">CASE LAB</div>
    <div class="header-actions">
      <select class="currency-select" id="currency">
        <option value="EUR">€ EUR</option>
        <option value="RUB">₽ RUB</option>
        <option value="USD">$ USD</option>
      </select>
      <button class="btn-outline" id="open-cart">Корзина (<span id="cart-count">0</span>)</button>
    </div>
  </header>

  <main class="container">
    <div class="studio-grid">
      <div class="viewer-card">
        <div class="viewer-overlay-top">
          <div class="badge" id="active-label">AirPods Max • 3D PBR</div>
          <div class="badge">Тяни мышкой для вращения 360°</div>
        </div>
        <div id="canvas-wrap"></div>
        <div class="viewer-controls">
          <button class="btn-dark" id="toggle-case">Снять чехол</button>
          <button class="btn-outline" id="reset-cam">Сбросить вид</button>
        </div>
      </div>

      <aside class="panel">
        <div>
          <h1>Custom Studio</h1>
          <p class="subtitle">Минималистичная защита с PBR-материалами</p>
        </div>

        <div class="field">
          <label>Устройство</label>
          <div class="device-pills" id="device-pills">
            <button class="pill active" data-device="airpodsmax">AirPods Max</button>
            <button class="pill" data-device="jbl">JBL</button>
            <button class="pill" data-device="macbook">MacBook</button>
            <button class="pill" data-device="iphone">iPhone</button>
            <button class="pill" data-device="airpods">AirPods</button>
          </div>
        </div>

        <div class="field">
          <label>Модель</label>
          <select class="model-select" id="model-select"></select>
        </div>

        <div class="field">
          <label>Цвет чехла</label>
          <div class="swatches" id="swatches"></div>
        </div>

        <div class="field">
          <label>Прозрачность: <span id="opacity-val">85%</span></label>
          <div class="range-row">
            <input type="range" id="opacity-range" min="15" max="100" value="85" />
          </div>
        </div>

        <div class="field">
          <label>Своё фото / принт (для iPhone и MacBook)</label>
          <label class="upload-label" for="photo-upload">Загрузить изображение (JPG/PNG)</label>
          <input type="file" id="photo-upload" accept="image/*" />
        </div>

        <div class="price-row">
          <div>
            <div style="font-size:11px;color:var(--muted);">ИТОГО</div>
            <div class="price" id="price-display">€49</div>
          </div>
          <button class="btn-dark" id="add-to-cart">В корзину</button>
        </div>
      </aside>
    </div>
  </main>

  <div class="drawer" id="cart-drawer">
    <div class="drawer-header">
      <strong>Корзина</strong>
      <button class="btn-outline" id="close-cart">Закрыть</button>
    </div>
    <div class="cart-items" id="cart-items"></div>
    <div style="border-top:1px solid var(--border);padding-top:16px;">
      <div style="display:flex;justify-content:space-between;margin-bottom:12px;">
        <span>Сумма</span>
        <strong id="cart-total">€0</strong>
      </div>
      <button class="btn-dark" style="width:100%;" id="checkout-btn">Оформить демо-заказ</button>
    </div>
  </div>

  <script type="module">
    import * as THREE from 'three';
    import { OrbitControls } from 'three/addons/controls/OrbitControls.js';
    import { RoomEnvironment } from 'three/addons/environments/RoomEnvironment.js';

    const MODELS = {
      airpodsmax: { label: 'AirPods Max', price: 49, items: ['AirPods Max (USB-C)', 'AirPods Max (Lightning)'] },
      jbl: { label: 'JBL', price: 39, items: ['JBL Tour One M2', 'JBL Live 770NC', 'JBL Tune 720BT'] },
      macbook: { label: 'MacBook', price: 59, items: ['MacBook Pro 14"', 'MacBook Pro 16"', 'MacBook Air 13"', 'MacBook Air 15"'] },
      iphone: { label: 'iPhone', price: 35, items: ['iPhone 18 Pro Max', 'iPhone 17 Pro', 'iPhone 16 Pro Max', 'iPhone 15', 'iPhone 14'] },
      airpods: { label: 'AirPods', price: 29, items: ['AirPods Pro 4', 'AirPods Pro 2', 'AirPods 5', 'AirPods 4', 'AirPods 3', 'AirPods 2'] }
    };

    const COLORS = ['#18181B', '#2563EB', '#059669', '#D97706', '#DC2626', '#7C3AED', '#E5E7EB'];
    const RATES = { EUR: { sym: '€', mul: 1 }, RUB: { sym: '₽', mul: 105 }, USD: { sym: '$', mul: 1.08 } };

    let state = {
      device: 'airpodsmax',
      color: '#2563EB',
      opacity: 0.85,
      caseOn: true,
      currency: 'EUR',
      cart: [],
      uploadedTexture: null
    };

    // Three.js Setup
    const wrap = document.getElementById('canvas-wrap');
    const scene = new THREE.Scene();
    const camera = new THREE.PerspectiveCamera(38, wrap.clientWidth / wrap.clientHeight, 0.1, 100);
    camera.position.set(3.2, 2.0, 4.6);

    const renderer = new THREE.WebGLRenderer({ antialias: true, alpha: true });
    renderer.setSize(wrap.clientWidth, wrap.clientHeight);
    renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
    renderer.toneMapping = THREE.ACESFilmicToneMapping;
    renderer.toneMappingExposure = 1.1;
    wrap.appendChild(renderer.domElement);

    const pmrem = new THREE.PMREMGenerator(renderer);
    scene.environment = pmrem.fromScene(new RoomEnvironment(), 0.04).texture;

    const controls = new OrbitControls(camera, renderer.domElement);
    controls.enableDamping = true;
    controls.dampingFactor = 0.06;
    controls.minDistance = 2.2;
    controls.maxDistance = 8.5;

    const dirLight = new THREE.DirectionalLight(0xffffff, 1.4);
    dirLight.position.set(5, 8, 5);
    scene.add(dirLight);
    scene.add(new THREE.AmbientLight(0xffffff, 0.45));

    let rootGroup = new THREE.Group();
    let caseMeshes = [];
    scene.add(rootGroup);

    function roundedRectShape(w, h, r) {
      const s = new THREE.Shape();
      s.moveTo(-w/2 + r, -h/2);
      s.lineTo(w/2 - r, -h/2);
      s.quadraticCurveTo(w/2, -h/2, w/2, -h/2 + r);
      s.lineTo(w/2, h/2 - r);
      s.quadraticCurveTo(w/2, h/2, w/2 - r, h/2);
      s.lineTo(-w/2 + r, h/2);
      s.quadraticCurveTo(-w/2, h/2, -w/2, h/2 - r);
      s.lineTo(-w/2, -h/2 + r);
      s.quadraticCurveTo(-w/2, -h/2, -w/2 + r, -h/2);
      return s;
    }

    function getCaseMaterial() {
      const mat = new THREE.MeshPhysicalMaterial({
        color: new THREE.Color(state.color),
        transparent: true,
        opacity: state.opacity,
        roughness: 0.22,
        metalness: 0.05,
        clearcoat: 0.65,
        clearcoatRoughness: 0.15
      });
      if (state.uploadedTexture && (state.device === 'iphone' || state.device === 'macbook')) {
        mat.map = state.uploadedTexture;
      }
      return mat;
    }

    function buildModel() {
      scene.remove(rootGroup);
      rootGroup = new THREE.Group();
      caseMeshes = [];

      const aluminum = new THREE.MeshStandardMaterial({ color: 0xD4D4D8, metalness: 0.88, roughness: 0.22 });
      const darkMetal = new THREE.MeshStandardMaterial({ color: 0x27272A, metalness: 0.6, roughness: 0.35 });
      const fabric = new THREE.MeshStandardMaterial({ color: 0x3F3F46, metalness: 0.05, roughness: 0.9 });
      const caseMat = getCaseMaterial();

      if (state.device === 'airpodsmax') {
        // Mesh headband
        const bandCurve = new THREE.CatmullRomCurve3([
          new THREE.Vector3(-1.18, 0.35, 0),
          new THREE.Vector3(-1.05, 1.35, 0),
          new THREE.Vector3(0, 1.68, 0),
          new THREE.Vector3(1.05, 1.35, 0),
          new THREE.Vector3(1.18, 0.35, 0)
        ]);
        const band = new THREE.Mesh(new THREE.TubeGeometry(bandCurve, 64, 0.09, 20, false), fabric);
        rootGroup.add(band);

        // Telescopic arms + elongated oval cups
        [-1, 1].forEach(side => {
          const arm = new THREE.Mesh(new THREE.CylinderGeometry(0.045, 0.045, 0.72, 24), aluminum);
          arm.position.set(side * 1.18, 0.08, 0);
          rootGroup.add(arm);

          const cupGeo = new THREE.ExtrudeGeometry(roundedRectShape(0.88, 1.18, 0.38), {
            depth: 0.38, bevelEnabled: true, bevelThickness: 0.09, bevelSize: 0.08, bevelSegments: 8
          });
          cupGeo.center();
          const cup = new THREE.Mesh(cupGeo, aluminum);
          cup.rotation.y = Math.PI / 2;
          cup.position.set(side * 1.05, -0.58, 0);
          rootGroup.add(cup);

          // Ear cushion
          const padGeo = new THREE.ExtrudeGeometry(roundedRectShape(0.82, 1.1, 0.35), {
            depth: 0.18, bevelEnabled: true, bevelThickness: 0.05, bevelSize: 0.05, bevelSegments: 6
          });
          padGeo.center();
          const pad = new THREE.Mesh(padGeo, fabric);
          pad.rotation.y = Math.PI / 2;
          pad.position.set(side * 0.78, -0.58, 0);
          rootGroup.add(pad);

          // Case shell
          const shellGeo = new THREE.ExtrudeGeometry(roundedRectShape(0.95, 1.25, 0.41), {
            depth: 0.42, bevelEnabled: true, bevelThickness: 0.09, bevelSize: 0.08, bevelSegments: 8
          });
          shellGeo.center();
          const shell = new THREE.Mesh(shellGeo, caseMat);
          shell.rotation.y = Math.PI / 2;
          shell.position.set(side * 1.08, -0.58, 0);
          shell.userData = { targetOn: new THREE.Vector3(side * 1.08, -0.58, 0), targetOff: new THREE.Vector3(side * 1.9, -0.58, 0) };
          rootGroup.add(shell);
          caseMeshes.push(shell);
        });

        // Digital Crown
        const crown = new THREE.Mesh(new THREE.CylinderGeometry(0.11, 0.11, 0.12, 24), aluminum);
        crown.position.set(1.05, 0.08, 0.25);
        rootGroup.add(crown);

      } else if (state.device === 'jbl') {
        const bandCurve = new THREE.CatmullRomCurve3([
          new THREE.Vector3(-1.12, 0.2, 0),
          new THREE.Vector3(-0.98, 1.25, 0),
          new THREE.Vector3(0, 1.55, 0),
          new THREE.Vector3(0.98, 1.25, 0),
          new THREE.Vector3(1.12, 0.2, 0)
        ]);
        const band = new THREE.Mesh(new THREE.TubeGeometry(bandCurve, 64, 0.11, 20, false), darkMetal);
        rootGroup.add(band);

        [-1, 1].forEach(side => {
          const cup = new THREE.Mesh(new THREE.CylinderGeometry(0.55, 0.55, 0.36, 48), darkMetal);
          cup.rotation.z = Math.PI / 2;
          cup.position.set(side * 0.96, -0.5, 0);
          rootGroup.add(cup);

          const shell = new THREE.Mesh(new THREE.CylinderGeometry(0.6, 0.6, 0.39, 48), caseMat);
          shell.rotation.z = Math.PI / 2;
          shell.position.set(side * 0.99, -0.5, 0);
          shell.userData = { targetOn: new THREE.Vector3(side * 0.99, -0.5, 0), targetOff: new THREE.Vector3(side * 1.85, -0.5, 0) };
          rootGroup.add(shell);
          caseMeshes.push(shell);
        });

      } else if (state.device === 'macbook') {
        // Bottom base
        const baseGeo = new THREE.ExtrudeGeometry(roundedRectShape(3.0, 2.05, 0.14), { depth: 0.08, bevelEnabled: true, bevelThickness: 0.02, bevelSize: 0.02, bevelSegments: 4 });
        baseGeo.center();
        const base = new THREE.Mesh(baseGeo, aluminum);
        base.rotation.x = Math.PI / 2;
        base.position.set(0, -0.05, 0);
        rootGroup.add(base);

        // Top lid
        const lidGeo = new THREE.ExtrudeGeometry(roundedRectShape(3.0, 2.0, 0.14), { depth: 0.05, bevelEnabled: true, bevelThickness: 0.02, bevelSize: 0.02, bevelSegments: 4 });
        lidGeo.center();
        const lid = new THREE.Mesh(lidGeo, aluminum);
        lid.position.set(0, 0.96, -0.98);
        lid.rotation.x = -0.15;
        rootGroup.add(lid);

        // Dual hardshell case (TOP + BOTTOM)
        const botShellGeo = new THREE.ExtrudeGeometry(roundedRectShape(3.08, 2.13, 0.16), { depth: 0.09, bevelEnabled: true, bevelThickness: 0.02, bevelSize: 0.02, bevelSegments: 4 });
        botShellGeo.center();
        const botShell = new THREE.Mesh(botShellGeo, caseMat);
        botShell.rotation.x = Math.PI / 2;
        botShell.position.set(0, -0.11, 0);
        botShell.userData = { targetOn: new THREE.Vector3(0, -0.11, 0), targetOff: new THREE.Vector3(0, -0.85, 0) };
        rootGroup.add(botShell);
        caseMeshes.push(botShell);

        const topShellGeo = new THREE.ExtrudeGeometry(roundedRectShape(3.08, 2.08, 0.16), { depth: 0.06, bevelEnabled: true, bevelThickness: 0.02, bevelSize: 0.02, bevelSegments: 4 });
        topShellGeo.center();
        const topShell = new THREE.Mesh(topShellGeo, caseMat);
        topShell.position.set(0, 0.97, -1.03);
        topShell.rotation.x = -0.15;
        topShell.userData = { targetOn: new THREE.Vector3(0, 0.97, -1.03), targetOff: new THREE.Vector3(0, 1.55, -1.55) };
        rootGroup.add(topShell);
        caseMeshes.push(topShell);

      } else if (state.device === 'iphone') {
        const phoneGeo = new THREE.ExtrudeGeometry(roundedRectShape(1.35, 2.75, 0.22), { depth: 0.14, bevelEnabled: true, bevelThickness: 0.03, bevelSize: 0.03, bevelSegments: 6 });
        phoneGeo.center();
        const phone = new THREE.Mesh(phoneGeo, aluminum);
        rootGroup.add(phone);

        const shellGeo = new THREE.ExtrudeGeometry(roundedRectShape(1.44, 2.84, 0.25), { depth: 0.16, bevelEnabled: true, bevelThickness: 0.03, bevelSize: 0.03, bevelSegments: 6 });
        shellGeo.center();
        const shell = new THREE.Mesh(shellGeo, caseMat);
        shell.position.set(0, 0, -0.04);
        shell.userData = { targetOn: new THREE.Vector3(0, 0, -0.04), targetOff: new THREE.Vector3(0, 0, -1.1) };
        rootGroup.add(shell);
        caseMeshes.push(shell);

      } else {
        const podGeo = new THREE.ExtrudeGeometry(roundedRectShape(1.55, 1.15, 0.35), { depth: 0.55, bevelEnabled: true, bevelThickness: 0.1, bevelSize: 0.08, bevelSegments: 8 });
        podGeo.center();
        const pod = new THREE.Mesh(podGeo, new THREE.MeshStandardMaterial({ color: 0xFFFFFF, roughness: 0.15 }));
        rootGroup.add(pod);

        const shellGeo = new THREE.ExtrudeGeometry(roundedRectShape(1.66, 1.26, 0.38), { depth: 0.62, bevelEnabled: true, bevelThickness: 0.1, bevelSize: 0.08, bevelSegments: 8 });
        shellGeo.center();
        const shell = new THREE.Mesh(shellGeo, caseMat);
        shell.userData = { targetOn: new THREE.Vector3(0, 0, 0), targetOff: new THREE.Vector3(0, -1.1, 0) };
        rootGroup.add(shell);
        caseMeshes.push(shell);
      }

      scene.add(rootGroup);
    }

    function updateUI() {
      const m = MODELS[state.device];
      const sel = document.getElementById('model-select');
      sel.innerHTML = m.items.map(i => `<option value="${i}">${i}</option>`).join('');
      document.getElementById('active-label').textContent = `${m.label} • 3D PBR`;
      updatePrice();
    }

    function updatePrice() {
      const r = RATES[state.currency];
      const base = MODELS[state.device].price;
      document.getElementById('price-display').textContent = `${r.sym}${Math.round(base * r.mul)}`;
    }

    // Swatches
    const swatchesEl = document.getElementById('swatches');
    COLORS.forEach(c => {
      const el = document.createElement('button');
      el.className = 'swatch' + (c === state.color ? ' active' : '');
      el.style.background = c;
      el.onclick = () => {
        state.color = c;
        document.querySelectorAll('.swatch').forEach(s => s.classList.remove('active'));
        el.classList.add('active');
        caseMeshes.forEach(m => m.material.color.set(c));
      };
      swatchesEl.appendChild(el);
    });

    document.querySelectorAll('.pill').forEach(btn => {
      btn.onclick = () => {
        state.device = btn.dataset.device;
        state.caseOn = true;
        document.getElementById('toggle-case').textContent = 'Снять чехол';
        document.querySelectorAll('.pill').forEach(b => b.classList.remove('active'));
        btn.classList.add('active');
        updateUI();
        buildModel();
      };
    });

    document.getElementById('opacity-range').oninput = e => {
      state.opacity = e.target.value / 100;
      document.getElementById('opacity-val').textContent = `${e.target.value}%`;
      caseMeshes.forEach(m => m.material.opacity = state.opacity);
    };

    document.getElementById('toggle-case').onclick = e => {
      state.caseOn = !state.caseOn;
      e.target.textContent = state.caseOn ? 'Снять чехол' : 'Надеть чехол';
    };

    document.getElementById('reset-cam').onclick = () => {
      camera.position.set(3.2, 2.0, 4.6);
      controls.target.set(0, 0, 0);
    };

    document.getElementById('currency').onchange = e => {
      state.currency = e.target.value;
      updatePrice();
      renderCart();
    };

    document.getElementById('photo-upload').onchange = e => {
      const file = e.target.files[0];
      if (!file) return;
      const url = URL.createObjectURL(file);
      new THREE.TextureLoader().load(url, tex => {
        state.uploadedTexture = tex;
        buildModel();
      });
    };

    function renderCart() {
      const r = RATES[state.currency];
      document.getElementById('cart-count').textContent = state.cart.length;
      const wrapCart = document.getElementById('cart-items');
      wrapCart.innerHTML = state.cart.map((it, idx) => `
        <div class="cart-item">
          <div><strong>${it.model}</strong><div style="color:var(--muted);font-size:12px;">Цвет: ${it.color} • ${Math.round(it.opacity*100)}%</div></div>
          <div>${r.sym}${Math.round(it.price * r.mul)}</div>
        </div>
      `).join('');
      const total = state.cart.reduce((s, i) => s + i.price, 0);
      document.getElementById('cart-total').textContent = `${r.sym}${Math.round(total * r.mul)}`;
    }

    document.getElementById('add-to-cart').onclick = () => {
      state.cart.push({
        model: document.getElementById('model-select').value,
        color: state.color,
        opacity: state.opacity,
        price: MODELS[state.device].price
      });
      renderCart();
      document.getElementById('cart-drawer').classList.add('open');
    };
    document.getElementById('open-cart').onclick = () => document.getElementById('cart-drawer').classList.add('open');
    document.getElementById('close-cart').onclick = () => document.getElementById('cart-drawer').classList.remove('open');
    document.getElementById('checkout-btn').onclick = () => {
      if (!state.cart.length) return;
      alert('Демо-заказ успешно оформлен!');
      state.cart = [];
      renderCart();
      document.getElementById('cart-drawer').classList.remove('open');
    };

    window.addEventListener('resize', () => {
      camera.aspect = wrap.clientWidth / wrap.clientHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(wrap.clientWidth, wrap.clientHeight);
    });

    function animate() {
      requestAnimationFrame(animate);
      controls.update();
      caseMeshes.forEach(m => {
        const target = state.caseOn ? m.userData.targetOn : m.userData.targetOff;
        if (target) m.position.lerp(target, 0.08);
      });
      renderer.render(scene, camera);
    }

    updateUI();
    buildModel();
    animate();
  </script>
</body>
</html>