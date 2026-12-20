---
title: Lemma bulmak
source: content/F4-formal-mathematics/06-lemma-search/index.md
source_hash: "8ddc950c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Lean'de bir ispatın adımlarının çoğu, Mathlib'de zaten bulunan bir lemmayı kullanır. Zor olan çoğu zaman onu bulmaktır. Bölüm 5 bir önermeden ad üreten kuralları verdi, bu yüzden birçok adı tahmin edebilirsiniz. Bu bölüm öbür yolları verir: hedefi kapatan bir lemmayı kütüphanede arayan taktikler, bir önermenin biçimine göre arama ve sözcüklerle arama. Lemma kütüphanede olmadığı için arama başarısız olduğunda ne yapacağınızı da söyler. @fig:srch-opening bunları hangi sırayla deneyeceğinizi gösteriyor.

::: figure fig:srch-opening {fig=f4-srch-opening width=1.0}
Bu bölümdeki aramaların sırası. Her adım bir öncekinden daha çok zaman alır ve her başarısızlık sizi bir adım aşağı gönderir. Bir adı tahmin etmek birkaç saniye, `exact?` ise birkaç saniyeden bir dakikaya kadar sürer. Loogle ve sözcüklerle arama bir web tarayıcısı ister. En sonda olguyu kendiniz ispatlarsınız.
:::

Kısım 6.1 bir adı tahmin eder ve tahmini kontrol eder. Kısım 6.2 `exact?`, `apply?` ve `rw?` taktiklerini açıklar: neyi aradıklarını, ne yazdırdıklarını ve neye mal olduklarını. Kısım 6.3 Loogle ve `#find` komutuyla bir kalıba göre arar. Kısım 6.4 LeanSearch, belgeler ve kaynak kodla sözcüklerle arar. Kısım 6.5 lemma Mathlib'de olmadığında ne yapılacağını söyler. Kısım 6.6, N1'deki bir logaritma eşitsizliği için bir aramayı ilk tahminden son ispata kadar izler.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir lemmanın adını tahmin etmek ve tahmini `#check`, üzerine gelme ve otomatik tamamlama ile kontrol etmek;
- `exact?`, `apply?` ve `rw?` taktiklerini kullanmak, çıktılarını okumak ve neyi aradıklarını söylemek;
- `exact?` taktiğinin bulduğu bir ispatın, sizin yazdığınız bir ispat kadar güvenli olduğunu açıklamak;
- Loogle sorgularını sabite, ada, kalıba ve sonuca göre yazmak;
- sözcüklerle aramak ve cevabı belgelerde ve kaynak kodda kontrol etmek;
- eksik bir olguyu ispatlamak, ona genel biçimini ve Mathlib'in vereceği adı vermek.

## Ön koşullar

Bu kitabın Bölüm 1 ile 5 arasına, en çok da Kısım 5.5'teki adlandırma kurallarına ve Kısım 5.2'deki düzene ihtiyacınız var. F1'in @sec:finding-lemmas kısmı `exact?` ve belgeleri ilk kez tanıttı, Kısım 3.4 de `exact?` ile `apply?` taktiklerini kullandı; bu bölüm daha da ileri gider. Kısım 6.6'daki çözümlü örnek N1'den gelir: @exr:elem-exp-inequalities alıştırmasındaki $\ln(1 + x) < x$ eşitsizliği.
