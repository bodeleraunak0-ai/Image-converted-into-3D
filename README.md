```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>3D Image Transformer</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@300;500;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css">
    <script src="https://cdn.tailwindcss.com"></script>
    <script type="importmap">
    {
        "imports": {
            "three": "https://unpkg.com/three@0.160.0/build/three.module.js",
            "three/addons/": "https://unpkg.com/three@0.160.0/examples/jsm/"
        }
    }
    </script>
    <style>
        :root {
            --bg: #060606;
            --fg: #ece4d6;
            --muted: #6b6560;
            --accent: #d4912a;
            --accent-glow: rgba(212,145,42,0.35);
            --card: rgba(14,12,10,0.88);
            --border: rgba(255,255,255,0.07);
        }
        *{margin:0;padding:0;box-sizing:border-box;}
        body{
            font-family:'Space Grotesk',sans-serif;
            background:var(--bg);
            color:var(--fg);
            overflow:hidden;
            width:100vw;height:100vh;
        }
        #canvas-container{position:fixed;inset:0;z-index:1;}
        #canvas-container canvas{display:block;width:100%;height:100%;}

        /* Loading */
        #loading{
            position:fixed;inset:0;z-index:100;background:var(--bg);
            display:flex;align-items:center;justify-content:center;flex-direction:column;gap:20px;
            transition:opacity .6s ease,visibility .6s ease;
        }
        #loading.hidden{opacity:0;visibility:hidden;pointer-events:none;}
        .loader{
            width:52px;height:52px;border:3px solid var(--border);
            border-top-color:var(--accent);border-radius:50%;
            animation:spin .75s linear infinite;
        }
        @keyframes spin{to{transform:rotate(360deg);}}
        .loader-text{font-size:.9rem;color:var(--muted);letter-spacing:.04em;}

        /* Control panel */
        #controls{
            position:fixed;top:16px;left:16px;z-index:10;width:270px;
            background:var(--card);backdrop-filter:blur(24px);
            border:1px solid var(--border);border-radius:18px;
            padding:22px;display:flex;flex-direction:column;gap:18px;
            max-height:calc(100vh - 32px);overflow-y:auto;
            animation:panelIn .7s cubic-bezier(.22,1,.36,1) both;
        }
        @keyframes panelIn{from{opacity:0;transform:translateX(-30px);}to{opacity:1;transform:translateX(0);}}
        #controls::-webkit-scrollbar{width:4px;}
        #controls::-webkit-scrollbar-thumb{background:var(--border);border-radius:4px;}
        #controls h2{font-weight:700;font-size:1.15rem;letter-spacing:-.02em;}
        #controls h2 span{color:var(--accent);}
        .ctrl-label{
            font-size:.68rem;font-weight:600;text-transform:uppercase;
            letter-spacing:.1em;color:var(--muted);margin-bottom:7px;
        }

        /* Upload area */
        .upload-area{
            border:2px dashed rgba(255,255,255,.1);border-radius:12px;
            padding:18px 12px;text-align:center;cursor:pointer;
            transition:all .3s ease;position:relative;overflow:hidden;
        }
        .upload-area:hover{border-color:var(--accent);background:rgba(212,145,42,.04);}
        .upload-area.dragover{border-color:var(--accent);background:rgba(212,145,42,.08);transform:scale(1.02);}
        .upload-area i{font-size:1.4rem;color:var(--accent);margin-bottom:6px;display:block;}
        .upload-area p{font-size:.78rem;color:var(--muted);line-height:1.4;}
        #file-input{display:none;}

        /* Mode toggle */
        .mode-toggle{display:flex;background:rgba(255,255,255,.04);border-radius:10px;padding:3px;gap:3px;}
        .mode-btn{
            flex:1;padding:8px 10px;border-radius:8px;border:none;
            background:transparent;color:var(--muted);font-family:inherit;
            font-size:.78rem;font-weight:600;cursor:pointer;transition:all .3s ease;
        }
        .mode-btn.active{background:var(--accent);color:#0a0800;}
        .mode-btn:hover:not(.active){color:var(--fg);}
        .mode-btn:focus-visible{outline:2px solid var(--accent);outline-offset:2px;}

        /* Sliders */
        .slider-wrap{display:flex;flex-direction:column;gap:7px;}
        .slider-head{display:flex;justify-content:space-between;align-items:center;}
        .slider-val{font-size:.78rem;color:var(--accent);font-weight:600;font-variant-numeric:tabular-nums;}
        input[type=range]{
            -webkit-appearance:none;width:100%;height:4px;
            background:rgba(255,255,255,.08);border-radius:2px;outline:none;
        }
        input[type=range]::-webkit-slider-thumb{
            -webkit-appearance:none;width:16px;height:16px;
            background:var(--accent);border-radius:50%;cursor:pointer;
            box-shadow:0 0 12px var(--accent-glow);transition:transform .2s ease;
        }
        input[type=range]::-webkit-slider-thumb:hover{transform:scale(1.2);}
        input[type=range]:focus-visible{outline:2px solid var(--accent);outline-offset:4px;border-radius:4px;}

        /* Toggle */
        .toggle-row{display:flex;align-items:center;justify-content:space-between;}
        .toggle-row span{font-size:.85rem;}
        .toggle-sw{
            width:42px;height:24px;background:rgba(255,255,255,.08);
            border-radius:12px;cursor:pointer;position:relative;transition:background .3s ease;
            flex-shrink:0;
        }
        .toggle-sw.on{background:var(--accent);}
        .toggle-sw::after{
            content:'';position:absolute;top:3px;left:3px;width:18px;height:18px;
            background:#fff;border-radius:50%;transition:transform .3s ease;
        }
        .toggle-sw.on::after{transform:translateX(18px);}

        /* Action btn */
        .act-btn{
            padding:10px 14px;border-radius:10px;border:1px solid var(--border);
            background:rgba(255,255,255,.02);color:var(--fg);font-family:inherit;
            font-size:.8rem;font-weight:500;cursor:pointer;transition:all .3s ease;
            display:flex;align-items:center;justify-content:center;gap:8px;
        }
        .act-btn:hover{background:rgba(255,255,255,.06);border-color:rgba(255,255,255,.14);}
        .act-btn:focus-visible{outline:2px solid var(--accent);outline-offset:2px;}

        /* Drop overlay */
        #drop-overlay{
            position:fixed;inset:0;z-index:50;background:rgba(6,6,6,.92);
            display:flex;align-items:center;justify-content:center;
            opacity:0;pointer-events:none;transition:opacity .3s ease;
        }
        #drop-overlay.active{opacity:1;pointer-events:all;}
        .drop-inner{
            border:3px dashed var(--accent);border-radius:28px;
            padding:56px 72px;text-align:center;
        }
        .drop-inner i{font-size:2.8rem;color:var(--accent);margin-bottom:14px;display:block;}
        .drop-inner p{font-size:1.15rem;font-weight:500;}

        /* Toast */
        #toast-box{position:fixed;bottom:20px;right:20px;z-index:60;display:flex;flex-direction:column;gap:8px;}
        .toast{
            padding:11px 20px;background:var(--card);backdrop-filter:blur(10px);
            border:1px solid var(--border);border-radius:10px;
            font-size:.82rem;color:var(--fg);
            animation:tIn .3s ease,tOut .3s ease 2.7s forwards;
        }
        @keyframes tIn{from{opacity:0;transform:translateY(10px);}to{opacity:1;transform:translateY(0);}}
        @keyframes tOut{to{opacity:0;transform:translateY(-6px);}}

        .hint{font-size:.68rem;color:var(--muted);line-height:1.6;}

        /* Vignette */
        #vignette{
            position:fixed;inset:0;z-index:2;pointer-events:none;
            background:radial-gradient(ellipse at center,transparent 50%,rgba(6,6,6,.6) 100%);
        }

        /* Responsive */
        @media(max-width:700px){
            #controls{
                width:calc(100% - 32px);top:auto;bottom:16px;left:16px;
                max-height:48vh;padding:16px;gap:13px;border-radius:16px;
            }
        }
        @media(prefers-reduced-motion:reduce){
            *{transition-duration:.01s!important;animation-duration:.01s!important;}
        }
    </style>
</head>
<body>
    <div id="loading">
        <div class="loader"></div>
        <p class="loader-text">Preparing 3D scene</p>
    </div>

    <div id="drop-overlay">
        <div class="drop-inner">
            <i class="fas fa-cloud-upload-alt"></i>
            <p>Drop your image here</p>
        </div>
    </div>

    <div id="vignette"></div>
    <div id="canvas-container"></div>

    <nav id="controls" aria-label="3D controls">
        <h2>3D Image <span>Transformer</span></h2>

        <div>
            <div class="ctrl-label">Upload Image</div>
            <div class="upload-area" id="upload-area" tabindex="0" role="button" aria-label="Upload image">
                <i class="fas fa-image"></i>
                <p>Click or drag an image here</p>
            </div>
            <input type="file" id="file-input" accept="image/*">
        </div>

        <div>
            <div class="ctrl-label">Display Mode</div>
            <div class="mode-toggle" role="radiogroup">
                <button class="mode-btn active" id="mode-relief" role="radio" aria-checked="true">Relief</button>
                <button class="mode-btn" id="mode-particles" role="radio" aria-checked="false">Particles</button>
            </div>
        </div>

        <div class="slider-wrap">
            <div class="slider-head">
                <div class="ctrl-label" style="margin-bottom:0">Depth Intensity</div>
                <span class="slider-val" id="depth-val">0.50</span>
            </div>
            <input type="range" id="depth-slider" min="-1.5" max="2" step="0.01" value="0.5" aria-label="Depth intensity">
        </div>

        <div class="slider-wrap" id="rough-section">
            <div class="slider-head">
                <div class="ctrl-label" style="margin-bottom:0">Surface Roughness</div>
                <span class="slider-val" id="rough-val">0.50</span>
            </div>
            <input type="range" id="rough-slider" min="0" max="1" step="0.01" value="0.5" aria-label="Surface roughness">
        </div>

        <div class="slider-wrap" id="metal-section">
            <div class="slider-head">
                <div class="ctrl-label" style="margin-bottom:0">Metalness</div>
                <span class="slider-val" id="metal-val">0.05</span>
            </div>
            <input type="range" id="metal-slider" min="0" max="1" step="0.01" value="0.05" aria-label="Metalness">
        </div>

        <div class="toggle-row">
            <span>Auto Rotate</span>
            <div class="toggle-sw on" id="toggle-rotate" tabindex="0" role="switch" aria-checked="true" aria-label="Auto rotate"></div>
        </div>

        <div class="toggle-row">
            <span>Wireframe</span>
            <div class="toggle-sw" id="toggle-wire" tabindex="0" role="switch" aria-checked="false" aria-label="Wireframe"></div>
        </div>

        <button class="act-btn" id="btn-reset" aria-label="Reset camera">
            <i class="fas fa-undo"></i> Reset Camera
        </button>

        <p class="hint">Drag to orbit, scroll to zoom. Move your cursor over the image to shift the light. Brighter areas protrude in 3D.</p>
    </nav>

    <div id="toast-box"></div>

    <script type="module">
        import * as THREE from 'three';
        import { OrbitControls } from 'three/addons/controls/OrbitControls.js';

        /* ── Toast ────────────────────────────────────────── */
        function toast(msg) {
            const box = document.getElementById('toast-box');
            const el = document.createElement('div');
            el.className = 'toast';
            el.textContent = msg;
            box.appendChild(el);
            setTimeout(() => el.remove(), 3100);
        }

        /* ── Scene ────────────────────────────────────────── */
        const scene = new THREE.Scene();
        scene.background = new THREE.Color(0x060606);

        const camera = new THREE.PerspectiveCamera(50, innerWidth / innerHeight, 0.1, 100);
        camera.position.set(0, 0.4, 4.8);

        const renderer = new THREE.WebGLRenderer({ antialias: true });
        renderer.setSize(innerWidth, innerHeight);
        renderer.setPixelRatio(Math.min(devicePixelRatio, 2));
        renderer.toneMapping = THREE.ACESFilmicToneMapping;
        renderer.toneMappingExposure = 1.3;
        document.getElementById('canvas-container').appendChild(renderer.domElement);

        /* ── Controls ─────────────────────────────────────── */
        const orbit = new OrbitControls(camera, renderer.domElement);
        orbit.enableDamping = true;
        orbit.dampingFactor = 0.06;
        orbit.autoRotate = true;
        orbit.autoRotateSpeed = 1.2;
        orbit.minDistance = 1.5;
        orbit.maxDistance = 14;

        /* ── Lights ───────────────────────────────────────── */
        scene.add(new THREE.AmbientLight(0xffffff, 0.35));

        const keyLight = new THREE.DirectionalLight(0xfff4e0, 1.6);
        keyLight.position.set(4, 5, 5);
        scene.add(keyLight);

        const fillLight = new THREE.DirectionalLight(0xb0c4ff, 0.35);
        fillLight.position.set(-5, 0, -4);
        scene.add(fillLight);

        const rimLight = new THREE.PointLight(0xd4912a, 1.2, 18);
        rimLight.position.set(0, -3, 3);
        scene.add(rimLight);

        /* Mouse-follow light for interactive depth visibility */
        const mouseLight = new THREE.PointLight(0xffffff, 0.9, 12);
        mouseLight.position.set(0, 0, 3);
        scene.add(mouseLight);

        window.addEventListener('mousemove', e => {
            const nx = (e.clientX / innerWidth - 0.5) * 6;
            const ny = -(e.clientY / innerHeight - 0.5) * 5;
            mouseLight.position.set(nx, ny, 2.5);
        });

        /* ── State ────────────────────────────────────────── */
        let mode = 'relief';
        let depth = 0.5;
        let rough = 0.5;
        let metal = 0.05;
        let tex = null;
        let imgData = null;
        let aspect = 4 / 3;
        let reliefMesh = null;
        let particleSys = null;
        let bgPts = null;
        let wireOn = false;

        /* ── Background particles ─────────────────────────── */
        (function makeBgParticles() {
            const N = 900;
            const pos = new Float32Array(N * 3);
            const sz = new Float32Array(N);
            for (let i = 0; i < N; i++) {
                pos[i * 3]     = (Math.random() - 0.5) * 32;
                pos[i * 3 + 1] = (Math.random() - 0.5) * 32;
                pos[i * 3 + 2] = (Math.random() - 0.5) * 32;
                sz[i] = Math.random() * 0.04 + 0.008;
            }
            const geo = new THREE.BufferGeometry();
            geo.setAttribute('position', new THREE.BufferAttribute(pos, 3));
            geo.setAttribute('aSize', new THREE.BufferAttribute(sz, 1));

            const mat = new THREE.ShaderMaterial({
                uniforms: {
                    uTime: { value: 0 },
                    uPR: { value: Math.min(devicePixelRatio, 2) }
                },
                vertexShader: `
                    attribute float aSize;
                    uniform float uTime;
                    uniform float uPR;
                    varying float vA;
                    void main(){
                        vec3 p=position;
                        p.y+=sin(uTime*.18+p.x*.4)*.35;
                        p.x+=cos(uTime*.14+p.z*.3)*.25;
                        vec4 mv=modelViewMatrix*vec4(p,1.);
                        gl_PointSize=aSize*uPR*280./-mv.z;
                        gl_PointSize=max(1.,gl_PointSize);
                        gl_Position=projectionMatrix*mv;
                        vA=smoothstep(35.,4.,-mv.z)*.35;
                    }
                `,
                fragmentShader: `
                    varying float vA;
                    void main(){
                        float d=length(gl_PointCoord-vec2(.5));
                        if(d>.5)discard;
                        float a=(1.-smoothstep(.05,.5,d))*vA;
                        gl_FragColor=vec4(.83,.57,.16,a);
                    }
                `,
                transparent: true, depthWrite: false,
                blending: THREE.AdditiveBlending
            });
            bgPts = new THREE.Points(geo, mat);
            scene.add(bgPts);
        })();

        /* ── Image processing ─────────────────────────────── */
        function processImage(src) {
            const cv = document.createElement('canvas');
            const MAX = 1024;
            let w, h;
            if (src instanceof HTMLImageElement) { w = src.naturalWidth || src.width; h = src.naturalHeight || src.height; }
            else { w = src.width; h = src.height; }
            if (Math.max(w, h) > MAX) { const s = MAX / Math.max(w, h); w = Math.floor(w * s); h = Math.floor(h * s); }
            w = Math.max(1, w); h = Math.max(1, h);
            cv.width = w; cv.height = h;
            const cx = cv.getContext('2d');
            cx.drawImage(src, 0, 0, w, h);
            imgData = cx.getImageData(0, 0, w, h);
            aspect = Math.max(0.1, w / h);

            if (tex) tex.dispose();
            tex = new THREE.CanvasTexture(cv);
            tex.colorSpace = THREE.SRGBColorSpace;
            tex.minFilter = THREE.LinearFilter;

            buildRelief();
            buildParticles();
            setMode(mode);
            document.getElementById('loading').classList.add('hidden');
            toast('Image loaded — drag to explore');
        }

        /* ── Relief mesh ──────────────────────────────────── */
        function buildRelief() {
            if (reliefMesh) { scene.remove(reliefMesh); reliefMesh.geometry.dispose(); reliefMesh.material.dispose(); }
            const pw = 4, ph = pw / aspect;
            const geo = new THREE.PlaneGeometry(pw, ph, 220, Math.round(220 / aspect));
            const mat = new THREE.MeshStandardMaterial({
                map: tex,
                displacementMap: tex,
                displacementScale: depth,
                roughness: rough,
                metalness: metal,
                side: THREE.DoubleSide,
                wireframe: wireOn,
                envMapIntensity: 0.4
            });
            reliefMesh = new THREE.Mesh(geo, mat);
            scene.add(reliefMesh);
        }

        /* ── Particle system ──────────────────────────────── */
        function buildParticles() {
            if (particleSys) { scene.remove(particleSys); particleSys.geometry.dispose(); particleSys.material.dispose(); }
            if (!imgData) return;

            const { width: w, height: h, data: px } = imgData;
            const MAX_P = 65000;
            const step = Math.max(1, Math.floor(Math.sqrt(w * h / MAX_P)));
            const pw = 4, ph = pw / aspect;

            const pos = [], col = [], bri = [], siz = [];
            for (let y = 0; y < h; y += step) {
                for (let x = 0; x < w; x += step) {
                    const i = (y * w + x) * 4;
                    const r = px[i] / 255, g = px[i + 1] / 255, b = px[i + 2] / 255, a = px[i + 3] / 255;
                    if (a < 0.25) continue;
                    const lum = r * .299 + g * .587 + b * .114;
                    pos.push((x / w - .5) * pw, -(y / h - .5) * ph, 0);
                    col.push(r, g, b);
                    bri.push(lum);
                    siz.push(1.2 + lum * 3.2);
                }
            }

            const geo = new THREE.BufferGeometry();
            geo.setAttribute('position', new T
