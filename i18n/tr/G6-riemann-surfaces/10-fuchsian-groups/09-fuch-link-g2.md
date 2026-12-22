---
title: "Bağlantı: döşemeler"
source: content/G6-riemann-surfaces/10-fuchsian-groups/09-fuch-link-g2.md
source_hash: "2fafa934"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım G2'nin okurları içindir. Cildin geri kalanı onu kullanmaz.

## G2'nin döşemeleri ve grupları {#sec:fuch-link-g2-tilings link=G2}

G2, diski doğruları, açıları ve hareketleri olan bir geometri olarak inceler. Üçgenler için alan formülü (@thm:pdh-area-defect) bizim @prop:fuch-triangle-area önermemizdir. $\mathbb{D}$'nin bizim otomorfizmalarımız, G2'nin yönü koruyan hareketleridir.

@thm:pdh-tilings gereğince @def:pdh-regular-tiling tanımının $\{ p, q \}$ düzgün döşemesi ancak ve ancak $\frac{1}{p} + \frac{1}{q} < \frac{1}{2}$ ise vardır. Bu, @prop:fuch-triangle-groups önermesinin $2$, $p$, $q$ sayıları için koşuludur. Bir karonun merkezinden köşelerine ve kenarlarının orta noktalarına giden doğrular karoyu, açıları $\frac{\pi}{2}$, $\frac{\pi}{p}$, $\frac{\pi}{q}$ olan $2p$ üçgene keser. Demek ki $\Delta(2, p, q)$, $\mathbb{D}$'nin döşemeyi koruyan otomorfizmalarından oluşur. @fig:fuch-opening içindeki sekizgenler, her karoda $16$ üçgenle $\{ 8, 8 \}$'i, yedigenler ise $14$ üçgenle $\{ 7, 3 \}$'ü oluşturur.

@exr:pdh-fuchsian içindeki gruplar yansımalarla üretilir. Bu yansımalardan çift sayıda alınarak oluşturulan çarpımlar, indeksi $2$ olan bir alt grup oluşturur; bu, Kısım 10.4'ün $\Delta(l, m, n)$ grubudur. Demek ki yansımaları olan grup için tek bir üçgen bir karodur, Fuchs grubu için ise iki üçgen gerekir. Duvar kâğıdı gruplarının @def:wpg-fundamental-domain içindeki temel bölgeleri bizimkilerle uyuşur, ama alan başka türlü davranır. Bir duvar kâğıdı grubu ölçeklenebilir, dolayısıyla karosunun alanı herhangi bir değer olabilir. @prop:fuch-least-area gereğince bir Fuchs grubunun kompakt bir karosunun alanı en az $\frac{\pi}{21}$'dir ve @thm:fuch-area gereğince alanlar yalnızca imzaların verdiği değerleri alır.
