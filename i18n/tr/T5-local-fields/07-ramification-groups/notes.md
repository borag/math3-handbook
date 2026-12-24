---
title: "Notlar"
source: content/T5-local-fields/07-ramification-groups/notes.md
source_hash: "32a3e841"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Hilbert, eylemsizlik grubunu ve dallanma gruplarının zincirini sayı cisimleri için 1894'te, Galois genişlemeleri teorisinde tanıttı [@hilbert1894a]. Bölüm grupları sorusu uzun süre çözülmeden kaldı. Herbrand onu 1931'de, bugün onun adını taşıyan fonksiyonla cevapladı [@herbrand1931]. Aynı yıl, $23$ yaşında, dağlarda bir kazada öldü.

Hasse, sınıf cismi teorisindeki kondüktörü betimlemek için 1930'da değişmeli genişlemelerin sıçramalarını inceledi ve üst sıçramaların tam sayı olduğunu buldu [@hasse1930]. Arf, sonlu kalan sınıfı cismi varsayımını 1940'ta yayımlanan tezinde kaldırdı [@arf1940].

Kalan sınıfı cismi genişlemesi ayrılabilir değilse tek başına yeten bir üreteç bulunmayabilir ve alt numaralama bozulur. Abbes ve Saito bu durumda 2002'de, geometriden gelen yöntemlerle bir üst numaralama tanımladı [@abbessaito2002].

## Buradan nereye

Bölüm 8, $L/K$'nin diferentinin üssünü $\lvert G_i \rvert - 1$ sayılarının toplamı olarak hesaplar. Bölüm 10'da $p$ karakteristikli yerel cisimler vardır; bunlarda derecesi $p$ olan genişlemelerin sıçramaları sınırlı değildir. Bölüm 11, Hilbert sembolü için kuadratik genişlemelerin norm gruplarını kullanır. T6'da karşılıklılık dönüşümü $U_K^{(m)}$ birimler grubunu, üst numarası $m$ olan gruba gönderir. Bu, @thm:lrmg-hasse-arf teoremini yerel cisimler için açıklar, çünkü birimlerin filtrasyonunda yalnızca tam sayılar vardır. T12'de dallanma grupları, bir Galois grubunun bir temsilinin ne kadar vahşi olduğunu ölçer.

Mathlib'de bir değerleme halkasının ayrışma grubu ve eylemsizlik grubu vardır (`ValuationSubring.decompositionSubgroup`, `ValuationSubring.inertiaSubgroup`). 16 Kasım 2026 tarihli sürümde, dallanma grupları üzerine olan dosyası daha yüksek grupları yapılacak iş olarak anar [@mathlib2026].

## Başka kitaplar

[@serre1979, Bölüm III-V] bu bölüm için standart metindir ve Hasse ve Arf teoremini ispatlar. [@neukirch1999, Bölüm II, Kısım 9 ve 10] dallanma gruplarını, Herbrand teoremine giden biraz farklı bir yolla içerir.
