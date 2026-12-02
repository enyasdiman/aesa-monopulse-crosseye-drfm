# 04 — AESA Monopulse Radar & Retrodirective Cross-Eye DRFM Angle Deception

**16-Element X-Band ULA Monopulse Beamforming, Cross-Eye Angular Glint Pull-Off (11.6x Wingspan), Quadrature ECCM & MATLAB R2025b Validation**

Bu proje, menzil/Doppler aldatmasına ek olarak **açısal izleme (monopulse tracking)** radarlarını hedef alan **Retrodirective Cross-Eye DRFM** tekniğini ve buna karşı **Quadrature Monopulse ECCM** tespit yöntemini Python + MATLAB R2025b çapraz doğrulamasıyla modeller.

## Görsel Çıktılar
![AESA Monopulse & Cross-Eye Dashboard](assets/phase5_aesa_crosseye_dashboard.png)
![MATLAB AESA Cross-Eye Verification](assets/aesa_monopulse_crosseye.png)

## Hızlı Başlangıç
```powershell
pip install -r requirements.txt
python -m unittest discover -s tests -v
python demo.py
```

## Detaylı Mühendislik Raporu
Cross-Eye kazancı $G_C$, monopulse S-eğrisi ve MATLAB doğrulaması için bkz: [docs/PROJECT_REPORT.md](docs/PROJECT_REPORT.md).

---

## Yasal ve Akademik Kullanım Beyanı (Academic & Regulatory Disclaimer)

Bu yazılım ve donanım tanımlama modelleri **yalnızca akademik araştırma, sinyal işleme algoritmalarının matematiksel doğrulaması ve kapalı devre laboratuvar (kablolu/zayıflatıcılı) testleri** amacıyla geliştirilmiştir. Açık radyo frekans (RF) spektrumunda yetkisiz yayın, karıştırma (jamming) veya aldatma yapılması ulusal ve uluslararası spektrum düzenlemelerine (BTK / 5809 sayılı Elektronik Haberleşme Kanunu, FCC, ETSI) aykırıdır; tüm yasal sorumluluk kullanıcıya aittir.

## Lisans

Bu proje [MIT Lisansı](LICENSE) altında lisanslanmıştır (`Copyright (c) 2026 Eda Nur Yasdıman`).
