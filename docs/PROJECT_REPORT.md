# Proje Raporu 04: AESA Monopulse Radar ve Cross-Eye DRFM Açı Aldatma

## 1. Geliştirme Amacı ve Problem Tanımı
Modern füze arayıcı başlıkları ve atış kontrol radarları tek darbede açı kestirimi yapan **Monopulse** ($\Sigma$ Toplam ve $\Delta$ Fark kanalları) mimarisini kullandığından klasik genlik modülasyonlu açı karıştırmalarına bağışıktır. **Cross-Eye Jamming**, platformun iki ucuna (örn. 15 m kanat uçlarına) yerleştirilmiş retrodirective DRFM antenleriyle yapay faz cephesi bükülmesi yaratarak monopulse radarın hedefi fiziksel uçak boyutlarının çok dışında görmesini sağlar.

## 2. Repo İçeriği
- `src/aegis_aesa/monopulse.py`: 16 elemanlı $\lambda/2$ aralıklı X-Band ULA, $\Sigma/\Delta$ hüzmeleri, $M(	heta) = \Delta / (j\Sigma)$ oranı ve monopulse eğimi ($k_m = 0.2193/	ext{deg}$).
- `src/aegis_aesa/crosseye.py`: Cross-Eye kazancı $G_C = (1 - a e^{j\phi}) / (1 + a e^{j\phi})$, 2 antenli retrodirective simülasyon ve quadrature kanalı ($|	ext{Im}(M)|$) ECCM dedektörü.
- `matlab/aesa_crosseye/aesa_monopulse_crosseye_design.m`: MATLAB R2025b altın referans modeli.

## 3. MATLAB R2025b ↔ Python Doğrulama Sonuçları
- **Senaryo:** 15 m kanat açıklığı, 3 km menzil ($	heta_e = 0.1432^\circ$), $a = 0.90$, $\phi = 178^\circ$, $J/S = 25	ext{ dB}$.
- **MATLAB R2025b:** `k_m = 0.2193 / deg`, `Apparent Angle = -1.663 deg`, `Quad = 0.0794`.
- **Python `aegis_aesa`:** 4 ondalık basamakta birebir eşleşme (**11.6x kanat açıklığı** açı sapması) + Quadrature ECCM alarmı aktif.
