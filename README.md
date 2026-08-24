# STL → STEP Dönüştürücü

Tamamen tarayıcıda çalışan (client-side) STL → STEP dönüştürücü. Dosyanız hiçbir sunucuya yüklenmez.

**Canlı sayfa:** GitHub Pages'i etkinleştirdikten sonra `https://<kullanıcı-adı>.github.io/<repo-adı>/` adresinde çalışır.

## Özellikler
- STL yükleme (ASCII ve binary desteklenir), sürükle-bırak
- Basit 3B önizleme (sürükleyerek döndürme)
- STL üçgen ağını geçerli bir **faset (tessellated) B-rep** STEP dosyasına (ISO 10303, AP214) çevirir
- Ortak köşe/kenar dikişiyle manifold katı (solid) veya açık kabuk (open shell) üretimi
- Milimetre / metre / santimetre / inç birim seçimi
- Harici kütüphane yok — tek `index.html` dosyası

## Nasıl çalışır
STL yalnızca üçgen ağından (mesh) oluşur; STEP ise katı/yüzey (B-rep) modeli ister. Bu araç her üçgeni bir
düzlem yüzeye çevirip komşu üçgenleri paylaşılan köşe ve kenarlar üzerinden dikerek geçerli bir STEP dosyası
üretir. FreeCAD, Fusion 360, SolidWorks gibi programlarda açılır.

> **Not:** Bu bir yeniden-modelleme (reverse engineering) değildir. Düzlem/silindir gibi temiz analitik yüzeyler
> yerine üçgen fasetler elde edersiniz. Çok yoğun mesh'ler çok büyük STEP dosyaları üretebilir.

## Yerel çalıştırma
`index.html` dosyasını doğrudan tarayıcıda açmanız yeterli.

## Lisans
MIT
