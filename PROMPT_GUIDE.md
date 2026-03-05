# 3D Parçacık Animasyonu — Prompt & Teknoloji Rehberi

## Kullanılan Teknolojiler

| Teknoloji | Ne İçin? | Alternatifler |
|---|---|---|
| **Three.js** | 3D sahne, kamera, parçacık sistemi | Babylon.js, PixiJS (2D), raw WebGL |
| **GLSL Shaders** | GPU üzerinde parçacık pozisyon/renk/boyut hesaplama | ShaderToy referansları |
| **GSAP + ScrollTrigger** | Scroll pozisyonuna göre animasyon kontrolü | Lenis, Locomotive Scroll, Framer Motion |
| **WebGL** | Tarayıcıda GPU-hızlandırılmış render | Canvas 2D (daha basit ama yavaş) |

### Opsiyonel Eklemeler

- **Lenis** — Daha smooth scroll deneyimi
- **Post-processing** (Three.js EffectComposer) — Bloom, glow gibi efektler
- **dat.GUI** — Geliştirme sırasında parametreleri canlı ayarlamak için

---

## Prompt Nasıl Yazılmalı?

İyi bir prompt **5 katmanlı** olmalı:

### 1. 🎯 Genel Amaç

> "Scroll-driven 3D parçacık animasyonu yap."

### 2. 🔧 Teknoloji Stack

> "Three.js, GLSL custom shaders, GSAP ScrollTrigger kullan. Tek bir index.html dosyasında, CDN'lerle."

### 3. 🎬 Animasyon Akışı (En Önemli Kısım)

> "Parçacıklar şu formasyonlar arasında morph etsin:
> - Başlangıç: Yatay dalga (wave)
> - Scroll ile: Tek küre (sphere)
> - Devam: Küre 3'e bölünsün
> - Son: Tekrar dalgaya dönsün"

### 4. 🎨 Görsel Stil

> "Koyu arka plan (#0a0a0a), turuncu/altın tonlarında parlayan parçacıklar, additive blending, organik noise displacement."

### 5. ⚙️ Teknik Detaylar

> "45.000 parçacık, vertex shader'da morphing (mix fonksiyonu), fragment shader'da radial glow + renk gradyanı, size attenuation."

---

## Örnek Tam Prompt

```
3D scroll-driven parçacık animasyonu yap.

Teknoloji: Three.js (r152), GLSL custom vertex/fragment shader,
GSAP ScrollTrigger. Tek index.html dosyası, CDN'lerle.

Animasyon akışı (scroll ile):
1. Başlangıç → yatay sinüs dalga formasyonu
2. Scroll → dalga tek küreye morph olsun
3. Devam → küre dönsün
4. Devam → küre 3 küçük küreye bölünsün
5. Son → tekrar dalga formasyonuna dönsün

Parçacık sayısı: ~40-50k
Her parçacık için 3 farklı pozisyon set'i (wave, sphere, triSphere)
önceden hesaplansın, shader'da mix() ile interpolasyon yapılsın.

Görsel stil:
- Koyu gradient arka plan (lacivert → koyu kahve)
- Parçacıklar turuncu/altın tonlarında
- Additive blending ile parlama efekti
- Simplex noise ile organik titreşim
- Fragment shader'da radial soft glow

UI: Her aşama için section-based scroll container,
başlıklar fade-in/out, sağda phase indicator dots,
üstte progress bar.
```

---

## Pro İpuçları

1. **"Morphing" kelimesini kullan** — AI'ya `mix(posA, posB, t)` GLSL pattern'ini tetikler
2. **Parçacık sayısını belirt** — 5k vs 50k çok farklı sonuç verir
3. **Blending mode belirt** — `AdditiveBlending` olmadan parçacıklar mat görünür
4. **Shader detayı ver** — "GLSL vertex shader'da pozisyon, fragment shader'da renk" dersen AI ayrı shader yazar
5. **Referans site ver** — "izum.study gibi" demek bile çok işe yarar

> **Kural:** Ne kadar spesifik olursan, sonuç o kadar iyi olur. Genel "3D animasyon yap" dersen basit bir şey çıkar; ama shader tipi, parçacık sayısı, morphing mantığı ve renk paleti belirtirsen bu seviyede bir sonuç alırsın.

---

## Bu Projede Kullanılan Teknik Mimari

```
index.html (tek dosya, ~600 satır)
├── CSS — Dark theme, Space Grotesk font, section layout
├── HTML — Canvas container + 5 scroll section + UI elemanları
└── JavaScript
    ├── Three.js scene/camera/renderer setup
    ├── Pozisyon hesaplama (wave, sphere, triSphere)
    ├── GLSL Vertex Shader
    │   ├── Simplex noise fonksiyonu
    │   ├── Morphing: mix(posA, posB, uniform)
    │   ├── Noise displacement
    │   └── Size attenuation
    ├── GLSL Fragment Shader
    │   ├── Circular point (discard if > 0.5)
    │   ├── Soft glow (smoothstep)
    │   ├── Color gradient (orange → gold → white)
    │   ├── Depth-based brightness
    │   └── Pulsing animation
    ├── GSAP ScrollTrigger (5 phase timeline)
    └── Animation loop (requestAnimationFrame)
```

### Önemli Shader Uniform'ları

| Uniform | Tip | Açıklama |
|---|---|---|
| `uMorphWaveToSphere` | float 0→1 | Dalga → küre geçişi |
| `uMorphSphereToTri` | float 0→1 | Küre → 3 küre geçişi |
| `uMorphTriToWave` | float 0→1 | 3 küre → dalga geçişi |
| `uTime` | float | Animasyon zamanı (noise + pulse) |
| `uPointSize` | float | Parçacık boyutu |

### Referans

- İlham: [izum.study](https://izum.study)
- Three.js: [threejs.org](https://threejs.org)
- GSAP: [gsap.com](https://gsap.com)
- GLSL: [thebookofshaders.com](https://thebookofshaders.com)
