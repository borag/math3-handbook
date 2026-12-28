---
title: "Projektif özel doğrusal gruplar"
source: content/A15-finite-group-theory/08-projective-special-linear/index.md
source_hash: "e627f8d5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Fano düzleminin yedi noktası ve yedi doğrusu vardır; her doğrunun üzerinde üç nokta bulunur ve herhangi iki noktadan tam olarak bir doğru geçer. Noktalarını, her doğru bir doğruya gidecek biçimde permüte edin. Bunun 168 yolu vardır. Şimdi $0, 1, \dots, 6, \infty$ sekiz noktasını ve $ad - bc$ sayısı 0'dan farklı bir kare olmak üzere, 7 modülünde $x \mapsto (ax + b)/(cx + d)$ dönüşümlerini alın. Bu dönüşümler de 168 tanedir. @fig:pslq-opening iki nokta kümesini de gösterir.

::: figure fig:pslq-opening {fig=a15-pslq-opening width=0.95}
168 elemanlı iki grup. Solda: $\mathbb{F}_2^3$'ün sıfırdan farklı yedi vektörüyle Fano düzlemi. Yedi doğrusu, altı doğru parçası ile çemberdir. Sağda: $\mathbb{F}_7$ üzerindeki projektif doğrunun sekiz noktası. Kesintisiz oklar $x \mapsto x + 1$'i, kesikli çizgiler $x \mapsto -1/x$'i gösterir.
:::

Birinci grup iki elemanlı bir cisim üzerindeki $3 \times 3$ matrislerden oluşur, ikincisi yedi elemanlı bir cisim üzerindeki $2 \times 2$ matrislerden gelir. Yine de izomorfturlar ve 168 elemanlı başka hiçbir basit grup yoktur. İkisi de $\mathrm{PSL}_n(q)$ ailesindendir. Mertebesi asal olan devirli gruplardan ve alterne gruplardan sonra bu, sonlu basit grupların bu kitaptaki üçüncü ailesidir. Başka birçok aile benzer bir yolla kurulur.

Kısım 8.1 iki grubu karşılaştırır. Kısım 8.2 grupları tanımlar ve mertebelerini hesaplar. Kısım 8.3 basit üreteçleri, yani transveksiyonları bulur; Kısım 8.4, grupların basit olduğunu Iwasawa'nın bir lemmasından çıkarır. Kısım 8.5, Sylow $p$-alt gruplarını betimlemek ve grubu hücrelere ayırmak için alt uzay zincirleri kullanır. Kısım 8.6 küçük grupları karşılaştırır. Kısım 8.7, $n = 2$ için alt grupları inceler ve Galois'nın bir teoremini ispatlar. Kısım 8.8, $n = 2$ için otomorfizmaları bulur ve Kısım 8.9, permütasyon olarak ele alınan matrislerle hesap yapar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $\mathrm{SL}_n(q)$ ve $\mathrm{PSL}_n(q)$ gruplarının mertebelerini hesaplamak ve determinantı 1 olan bir matrisi transveksiyonların bir çarpımı olarak yazmak;
- bir grubun basit olduğunu Iwasawa lemması ile ispatlamak;
- bir matrisin $BwB$ hücresini ve bu hücrenin eleman sayısını bulmak;
- küçük $\mathrm{PSL}_n(q)$ gruplarını alterne gruplarla özdeşleştirmek ve mertebesi 168 olan bir basit grubu tanımak;
- $\mathrm{PSL}_2(q)$ grubunun elemanlarını sabit noktalarına göre ayırmak ve bunu alt grupları incelemek için kullanmak;
- $\mathrm{PSL}_2(q)$ grubunun bütün otomorfizmalarını betimlemek.

## Ön koşullar

A3'ten yan kümeler üzerindeki etkiler (@prop:act-coset-action), Sylow teoremleri (@thm:syl-second, @thm:syl-third), $\mathrm{GL}_n(p)$ grubunun mertebesi (@prop:syl-gl-order) ve çözülebilir gruplar (@thm:solv-sn, @thm:solv-closure) gerekir. Basit alterne gruplar (@thm:alt-an-simple) ve Schreier-Sims algoritması (@alg:alt-schreier-sims) da gerekir. A8'den bir çift yan kümenin eleman sayısı (@prop:mck-double-coset-size) ve Bruhat ayrışımının $n = 2$ durumu (@prop:mck-bruhat) gerekir. Kısım 8.2, A4'ten bir cismin karakteristiğini (@thm:idom-characteristic), $x \mapsto x^p$ dönüşümünü (@prop:idom-frobenius-hom) ve $\mathbb{F}_p$ üzerindeki indirgenemez polinomları (@cor:irrt-exists) kullanır. A3 gereğince bir cismin birimlerinden oluşan sonlu bir grup devirlidir (@prop:fab-field-cyclic).

Bölüm 1'den ilkel ve 2 kat geçişli etkiler (@lem:prim-transitive, @thm:prim-normal-transitive, @prop:prim-two-transitive) ile $\mathrm{PGL}_2(q)$ grubu ve bu grubun @eq:prim-fractional etkisi (@prop:prim-pgl2) gerekir. Bölüm 4'ten Burnside'ın normal tümleyenler üzerine teoremi (@thm:tnsf-burnside) ve mertebesi küçük olan basit gruplar (@thm:tnsf-below-168, @eq:tnsf-survivors, @prop:tnsf-a5-cover) gerekir. Kısım 8.8, sonuçları Kısım 7.7'nin $S_n$ ve $A_6$ üzerine sonuçlarıyla (@thm:gfit-aut-symmetric, @thm:gfit-s6, @ex:gfit-a6) karşılaştırır.
