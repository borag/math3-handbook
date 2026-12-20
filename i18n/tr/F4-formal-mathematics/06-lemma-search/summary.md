---
title: Özet
source: content/F4-formal-mathematics/06-lemma-search/summary.md
source_hash: "3dd1afa0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- @fig:srch-opening içindeki sırayla arayın: adın bir tahmini, bir kütüphane araması, bir kalıp, sözcükler ve en sonda kendi ispatınız. Her adım bir öncekinden daha pahalıdır.
- Bir tahmin, Kısım 5.5'teki adlandırma kurallarına uyar. Tahmini `#check` ile, örtük argümanlar için `#check @` ile, üzerine gelmeyle, otomatik tamamlamayla ve tanıma gitmeyle kontrol edin. Bir adın, bir sözcüğü değişmiş komşuları çoğu zaman vardır.
- Bir kütüphane araması (@def:srch-library-search), her adayın sonucunu hedefle birleştirir ve kalan hipotezleri bağlamdan kapatır. İlk çağrıda kurulan bir sonuç dizini onu hızlı yapar. `exact?` hedefi kapatır, `apply?` kısmi cevapları listeler ve `rw?` yeniden yazmaları listeler. Hiçbiri aynı ağırlıktaki lemmaları bir araya getirmez ve hedef üzerinde cebir yapmaz.
- Bir aramanın bulduğu terim, diğer her terim gibi çekirdekten geçer, bu yüzden aramaya güvenmek gerekmez (@prop:srch-exact-question). Aramayı değil, yazdırılan satırı dosyada tutun.
- Kalıpla arama (@def:srch-type-search), `_` ve `?a` boşlukları olan bir kalıbı içeren bildirimleri bulur. Loogle önce bütün sabitleri kullanan bildirimleri seçer, sonra birleştirir. Yerleri bağlamak için `?a`, sonuç için `⊢` ve Mathlib'in biçimlerini kullanın.
- Bir web hizmeti kendi Mathlib sürümünü çalıştırır ve bu sürüm sizin sabitlediğiniz sürümden farklı olabilir. Her adı kendi projenizde kontrol edin. `#find` kendi içe aktarmalarınızda arar ve yalnızca küçük içe aktarmalarla kullanışlıdır.
- LeanSearch gibi sözcüklerle arama, sözcükleri değil anlamları karşılaştırır. Hizmetler çökebilir ya da kapanabilir; belgeler, modül docstring'leri ve `.lake/packages/mathlib` içindeki kaynak her zaman yerindedir.
- Bir olgu eksikse onu ispatlayın, ispatın izin verdiği en genel tipte ifade edin, kendi ad alanınızda kurallara göre adlandırın ve ait olduğu yere koyun.
- Hedef bir lemmanın kaymış bir biçimiyse arama başarısız olur. Hedefi kütüphanenin biçimine çevirin, gerisini arama yapar.
