---
title: Değişmezler
source: content/D11-olympiad-combinatorics/02-invariants/index.md
source_hash: "78bffc2f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

On beş bulmacasında, numaralı on beş taş ve bir boş kare dörde dört bir kutuyu doldurur ve bir hamle, bir taşı boş kareye kaydırır. 1880'de bu bulmaca önce Amerika Birleşik Devletleri'ni, sonra Avrupa'yı sardı. Kutuların birçoğu, @fig:ivt-opening içinde sağda görüldüğü gibi, 14 ve 15 numaralı taşları yer değiştirmiş olarak satıldı ve amaç taşları sıraya dizmekti. Binlerce kişi saatlerce denedi. Hiç kimse başaramadı ve Kısım 5 kimsenin başaramayacağını gösterir.

::: figure fig:ivt-opening {fig=d11-ivt-opening}
On beş bulmacası. Solda: çözülmüş konum. Sağda: 14 ve 15 numaralı taşları yer değiştirmiş aynı konum. Hiçbir hamle dizisi sağdaki tahtayı soldakine çevirmez.
:::

Bir konuma ulaşılabileceğini göstermek için hamleleri gösteririz. Ulaşılamayacağını göstermek için başka bir şeye ihtiyacımız var, çünkü her hamle dizisini deneyemeyiz. Olağan araç bir değişmezdir: hiçbir hamlenin değiştirmediği bir nicelik. Bu nicelik başlangıçta bir değere, hedefte başka bir değere sahipse hedefe ulaşılamaz.

Kısım 1 dili kurar: bir sürecin durumları, durumlar arasındaki hamleler ve bunların oluşturduğu çizge. Kısım 2-4 üç türden değişmez bulur: bir parite, bir kalan ya da ağırlıklı bir toplam ve çarpım gibi bir cebirsel ifade. Kısım 5 bir permütasyonun paritesini bulur ve on beş bulmacasını çözüme kavuşturur. Kısım 6 karşıt soruyu sorar: bir değişmez iki durumda aynı değere sahipse birinden ötekine gidebilir miyiz?

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir süreci durumları ve hamleleriyle betimlemek ve durum çizgesini çizmek;
- bir durumu başlangıçtan ayıran bir değişmez bularak o duruma ulaşılamayacağını ispatlamak;
- pariteler, kalanlar, ağırlıklı toplamlar, kareler toplamı ve çarpımlar arasında bir değişmez aramak;
- bir permütasyonun inversiyonlarını saymak ve bunların paritesini kullanmak;
- on beş bulmacasının ve 8 bulmacasının hangi konumlarının çözülebileceğine karar vermek;
- aynı değere sahip herhangi iki durum arasında hamleler vererek bir değişmezin tam olduğunu ispatlamak.

## Ön koşullar

F1 Bölüm 6'dan [[equivalence-relation|denklik bağıntıları]] ve [[equivalence-class|sınıfları]], F1 Bölüm 7'den [[proof-by-induction|tümevarımla ispat]], F1 Bölüm 9'dan [[congruence|denklikler]] ve [[residue-class|kalan sınıfları]] gerekir. D1'den [[permutation|permütasyonlar]] (Bölüm 2) ve bir permütasyonun [[cycle-decomposition|devir ayrışımı]] (Bölüm 8) gerekir. Ayrıca D1'deki çizge dilini de bilmeniz gerekir: bir köşenin [[vertex-degree|derecesi]] ve el sıkışma lemması, @thm:handshake (Bölüm 9), [[walk|yürüyüşler]], [[connected-component|bağlantılı bileşenler]] ve [[breadth-first-search|genişlik öncelikli arama]] (Bölüm 10). Kısım 1, değişmezleri D1 Bölüm 16'daki [[loop-invariant|döngü değişmezlerine]] bağlar.
