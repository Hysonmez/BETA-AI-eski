<h1 align="center">🛰️ OxiGuard</h1>

<p align="center"><b>T3 Gemstone O1 üzerinde, uçta çalışan GNSS spoofing tespiti</b><br>
BETA-AI takımı · T3 Gemstone Challenge Edge AI</p>

<p align="center">
<a href="takimlar/beta-ai/docs/KURULUM.md"><b>📘 Kurulum rehberi</b></a> ·
<a href="takimlar/beta-ai/README.md"><b>📄 Proje dokümanı</b></a> ·
<a href="takimlar/beta-ai/docs/oxiguard_demo.mp4"><b>🎬 Demo videosu</b></a>
</p>

---

Sahte bir GPS sinyali İHA'nın konumunu yavaşça kaydırabilir ve alıcı bunu fark etmez. Ama
saldırgan, aracın **gerçekte** yaşadığı ivmeyi değiştiremez. **OxiGuard**, IMU, barometre ve GNSS
akışını birlikte okuyan küçük bir CNN ile bu çelişkiyi yakalar ve saldırının türünü söyler. Çıkarımın
tamamı T3-GEM-O1 kartında, milisaniyeler içinde yapılır.

| | |
|---|---|
| **Tespit edilen saldırılar** | ani konum sıçraması · yavaş sürükleme (drag-off) · meaconing (gecikmeli tekrar) |
| **Girdi** | 6,4 s pencere: IMU (ivme, jiroskop, tutum), barometre, GNSS konum/hız/kalite, 10 Hz |
| **Model** | OxiGuard-CNN, ~90 bin parametre, 0,36 MB ONNX, TIDL uyumlu katmanlar |
| **Başarım** | doğrulama makro-F1 **0,927** (4 sınıf) |
| **Kartta gecikme** | ~2,6 ms / çıkarım (A53, ONNX Runtime) |
| **Veri** | [oxipilot](https://github.com/abcmakine/oxipilot) simülatöründe 180 rastgele görev uçuşu + saldırı enjeksiyonu |

## Nasıl çalışır

```
 PC (yer istasyonu)                                T3-GEM-O1
 ┌───────────────────────────┐  UDP/Ethernet  ┌──────────────────────────────────┐
 │ oxipilot sim-runner uçuşu │ ─────────────▶ │ öznitelik çıkarımı (A53)         │
 │ + canlı saldırı enjeksiyonu│  10 Hz sensör  │ OxiGuard-CNN (ONNX Runtime/TIDL) │
 │ web arayüzü               │ ◀───────────── │ karar + olasılıklar              │
 └───────────────────────────┘ karar+olasılık └──────────────────────────────────┘
```

OxiGuard, ekibin açık kaynak otopilotu **oxipilot**'un eklentisidir. oxipilot T3-GEM-O1'in R5F
çekirdeğinde (embassy-k3) uçuş kontrolcüsü olarak çalışır; OxiGuard A53'teki Linux tarafında, onun
yanında koşar.

## Hızlı başlangıç

```bash
# Kartta
sudo apt install t3-gem-o1-edgeai git
git clone https://github.com/Hysonmez/BETA-AI.git && cd BETA-AI
sudo python3 olcum/calistir.py --takim beta-ai                 # test seti değerlendirmesi
sudo su; source /opt/t3-edgeai-env
python3 takimlar/beta-ai/src/canli.py                          # canlı servis

# PC'de
python takimlar/beta-ai/demo/arayuz.py --ucus <ucus.npy> --kart <kart-ip> --senaryo
```

Tüm adımlar: **[Kurulum rehberi](takimlar/beta-ai/docs/KURULUM.md)**.

## Repo yapısı

| Yol | İçerik |
|---|---|
| [`takimlar/beta-ai/src/`](takimlar/beta-ai/src) | kartta çalışan kod: öznitelikler, çıkarım, canlı servis, değerlendirme |
| [`takimlar/beta-ai/model/`](takimlar/beta-ai/model) | `oxiguard.onnx` |
| [`takimlar/beta-ai/training/`](takimlar/beta-ai/training) | senaryo üretimi, oxipilot uçuşları, saldırı enjeksiyonu, eğitim |
| [`takimlar/beta-ai/test-seti/`](takimlar/beta-ai/test-seti) | eğitimde kullanılmayan 40 uçuştan 400 örnek |
| [`takimlar/beta-ai/demo/`](takimlar/beta-ai/demo) | yer istasyonu web arayüzü |
| [`olcum/`](olcum), [`sablon/`](sablon) | yarışmanın referans değerlendirme betikleri ([t3gemstone/challenge-01](https://github.com/t3gemstone/challenge-01)) |

## Lisans

MIT ([`takimlar/beta-ai/LICENSE`](takimlar/beta-ai/LICENSE)). Referans repo: [t3gemstone/challenge-01](https://github.com/t3gemstone/challenge-01).
