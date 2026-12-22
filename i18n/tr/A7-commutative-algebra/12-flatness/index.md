---
title: "Düzlük"
source: content/A7-commutative-algebra/12-flatness/index.md
source_hash: "8a178f6c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir $A \to B$ halka homomorfizması bir halkalar ailesi, yani $A$'nın her $\mathfrak{p}$ asalı için bir tane olmak üzere $B \otimes_A k(\mathfrak{p})$ liflerini verir. $xy = t$ eğrileri, $t$-doğrusu üzerinde böyle bir aile oluşturur. $t \ne 0$ için eğri bir hiperboldür, $t = 0$'da ise bir doğru çiftidir ve hâlâ bir eğridir (@fig:flt-opening). Düzlemin orijindeki patlatmasında lifler noktalardır, ta ki bunlardan biri bütün bir doğru oluncaya kadar. Şekil, $b \neq 0$ için $(0, b)$ üzerindeki lifleri boş olan bir haritayı gösterir. $A \to B$ üzerindeki hangi koşul birinci aileye izin verir ve ikinciyi yasaklar?

::: figure fig:flt-opening {fig=a7-flt-opening width=0.95}
Solda: $t = -1$ (kesikli), $t = 0$ (kalın) ve $t = 1$ (ince) için $xy = t$ eğrileri. Ailenin her üyesi bir eğridir. Sağda: $(x, u) \mapsto (x, xu)$ dönüşümüyle birlikte $(x, u)$-düzlemi. Kalın $x = 0$ doğrusu orijin üzerindeki liftir, $(1, 1)$ üzerindeki lif ise tek noktadır.
:::

Koşul, $B$'nin düz bir $A$-modülü olmasıdır: $B$ ile tensörlemek birebir dönüşümleri birebir bırakır. Bu bölüm düzlüğü ideallerle ve doğrusal denklemlerle test eder ve sonlu sunumlu bir modülün ancak ve ancak yerel serbest ise düz olduğunu gösterir. Sonra halka homomorfizmalarına döner. Düz bir homomorfizmanın aşağı inme özelliği vardır ve taban ile lifin boyutlarının toplamı toplam uzayın boyutudur; bu, Bölüm 7'nin açık bıraktığı eşitlik durumunu çözer.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir modülün düzlüğünü halkanın idealleriyle ve modülün doğrusal bağıntılarıyla test etmek;
- sonlu sunumlu bir modülün ne zaman düz olduğuna, yerel serbestlikle ve Fitting idealleriyle karar vermek;
- düz homomorfizmaları sadık düz homomorfizmalardan ayırt etmek ve düz bir yerel homomorfizmanın spektrumlar üzerinde örten olduğunu ispatlamak;
- düz homomorfizmalar için aşağı inmeyi ispatlamak ve $\dim B = \dim A + \dim B/\mathfrak{m}B$ ile boyut hesaplamak;
- bir Noether halkasının tamlamasının o halka üzerinde düz olduğunu göstermek;
- bir esas ideal bölgesi üzerinde düzlüğe burulmayla karar vermek ve bunu eğri aileleri üzerinde kontrol etmek.

## Ön koşullar

A6'dan [[tensor-product-modules|tensör çarpımı]] ile onun sağdan tamlığı (Bölüm 5) ve [[flat-module|düz modüller]], [[injective-module|injektif modüller]] ile [[character-module|karakter modülleri]] (Bölüm 7) gerekir. Ayrıca [[projective-module|projektif modüller]] (Bölüm 3), [[fitting-ideal|Fitting idealleri]] (Bölüm 8) ve Nakayama lemması (Bölüm 12) gerekir. @exr:flt-local-criterion sonlu uzunluklu modülleri (Bölüm 9) kullanır. A4'ten burulmasız modüller ve Smith normal biçimi (Bölüm 9) gerekir. Bu kitaptan [[prime-spectrum|spektrum]] (Bölüm 1) ile [[ring-localization|yerelleştirme]], [[local-property|yerel özellikler]] ve [[ring-map-fibre|lifler]] (Bölüm 2) gerekir. Sonraki kısımlar [[going-down|aşağı inmeyi]] (Bölüm 5), lifler için eşitsizliği (Bölüm 7) ve [[adic-completion|tamlamayı]] (Bölüm 8) kullanır. Bir örnek [[hilbert-polynomial|Hilbert polinomunu]] (Bölüm 9), bir ispat da Dedekind bölgelerini (Bölüm 10) kullanır.
