# TA1RJV / Profile v2

1. Mevcut profil README dosyanızı yedekleyin.
2. `README.md` ve `assets/` klasörünü profil reposunun kök dizinine yükleyin. Diğer mevcut dosyaları silmek gerekmez.
3. GitHub üzerinde önizlemeyi kontrol edin ve commit edin.

`preview.html` dosyasını yerel tarayıcıda açarak animasyonları izleyebilirsiniz; GitHub'a yüklemek zorunlu değildir.

## Bileşenler

- `identity.svg`, `architecture.svg`, `domains.svg`, `method.svg`, `divider.svg`: önceki tasarımın korunan bileşenleri.
- `osi.svg`: 10.5 saniyelik L7→L1 vurgulama; L5–L7 eşlemesi kavramsaldır.
- `bgp.svg`: 12 saniyelik UPDATE yayılımı ve örnek LOCAL_PREF tercihi; özel AS numaraları ve dokümantasyon prefix'i kullanılır.
- `packet-anatomy.svg`: 10 saniyelik alan taraması; Ethernet II 14 + IPv4 20 + TCP 20 + payload 32 + FCS 4 = 90 B. IP total length 72 B; VLAN ve header options yoktur.
- `rf-to-network.svg`: 12 saniyelik örnek RF/IP alıcı zinciri; QPSK sembolleri ve I/Q şekilleri temsili, FEC/CRC link protokolüne bağlıdır.

Repo kartları ve repo/stars bağlantıları çıkarıldı. Tüm SVG'ler bağımsızdır; JavaScript, harici API veya font servisi gerektirmez. SMIL animasyonları ve reduced-motion için CSS fallback bulunur. Animasyonlar kapalıyken çizimler okunabilir. Gösterilen ağlar, paketler ve sinyaller eğitim amaçlı örneklerdir; gerçek sistem veya canlı veri iddiası taşımaz.
