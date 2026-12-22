---
title: "Afin varyeteler ve geometride Nullstellensatz"
source: content/G7-algebraic-varieties/01-affine-varieties/index.md
source_hash: "c413a993"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$y^2 = x^3 + x^2$ eğrisi orijinde kendisini keser (@fig:avar-opening). Resmi bir kenara koyun ve yalnızca bir şeyi elinizde tutun: eğri üzerindeki fonksiyonlar olarak, $x$ ve $y$'nin polinomları. Artık hiçbir nokta görmüyorsunuz. Eğri hakkında hâlâ ne biliyorsunuz? Noktalarını yeniden bulabilir, parçalarını sayabilir ve kendisini kestiğini anlayabilir misiniz?

::: figure fig:avar-opening {fig=g7-avar-opening width=0.8}
$y^2 = x^3 + x^2$ eğrisinin, $t \mapsto (t^2 - 1, \, t^3 - t)$ dönüşümüyle çizilen gerçek noktaları. Her noktanın yanındaki sayı, onun $t$ değeridir. $t = 1$ ve $t = -1$ değerlerinin ikisi de aynı noktayı, orijini verir.
:::

Cebirsel kapalı bir cisim üzerinde cevap, her şeyi bildiğinizdir. Bir varyetenin noktaları, onun polinom fonksiyonları halkasının maksimal idealleridir. Kapalı alt kümeleri radikal idealler, indirgenemez kapalı alt kümeleri ise asal ideallerdir. İki varyete arasında polinomlarla verilen bir dönüşüm, onların halkaları arasında ters yönde giden bir homomorfizmayla aynı şeydir. Kesişme de görünür: eğrinin halkası $k[t]$'nin bir alt halkasıdır ve $k[t]$'den küçüktür, çünkü fonksiyonları $t = 1$'i $t = -1$'den ayırt edemez. Bu sözlüğün arkasındaki teorem, A7'nin Nullstellensatz'ıdır. Bu bölüm onu geometri olarak okur.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir varyete, onun ideali ve koordinat halkası arasında geçiş yapmak;
- Zariski topolojisinde kapanışları bulmak ve özdeşlikleri yoğun bir açık küme üzerinde ispatlamak;
- bir varyeteyi indirgenemez bileşenlerine, bir hiperyüzeyi ise denklemini çarpanlara ayırarak parçalamak;
- bir polinom dönüşümünün geri çekmesini hesaplamak ve dönüşümün baskın olup olmadığını ya da kapalı bir alt varyete üzerine bir izomorfizma olup olmadığını ondan okumak;
- çarpımlarla ve esas açık kümelerle çalışmak ve $\mathrm{GL}_n$ ile $\mathrm{SL}_n$'yi afin varyeteler olarak görmek;
- $t$'nin polinomlarıyla verilen bir eğrinin denklemini bulmak ve bir varyetenin $\mathbb{F}_p$ üzerindeki noktalarını bir programla saymak.

## Ön koşullar

A7'den [[prime-spectrum|asal spektrum]], [[zariski-topology|Zariski topolojisi]], [[irreducible-space|indirgenemez uzaylar]] ve [[irreducible-component|bunların bileşenleri]] (Bölüm 1) ve bir $f$ elemanının tersinir yapıldığı $A_f$ halkası (Bölüm 2) gerekir. Bir örnek [[integral-extension|tam genişlemeleri]] (Bölüm 5) kullanır. A7, Bölüm 6'dan [[hilbert-nullstellensatz|Nullstellensatz]] ve [[coordinate-ring|koordinat halkası]] gerekir; ikisi de @sec:avar-dictionary kısmında yeniden ifade edilir. A4'ten [[affine-variety|afin varyeteler]] ve [[noetherian-ring|Noether halkaları]] (Bölüm 11) ile, Gauss lemmasıyla birlikte, [[multivariate-polynomial-ring|çok değişkenli polinom halkalarında]] [[unique-factorization-domain|tek türlü çarpanlara ayırma]] (Bölüm 5) gerekir. A5'ten [[resultant|resültant]] (Bölüm 2) gerekir. A6'dan [[tensor-product-algebras|iki cebirin tensör çarpımı]] (Bölüm 5) gerekir. G1'den [[topological-space|topolojiler]], tabanlar, kapanışlar, sürekli dönüşümler, alt uzaylar, çarpımlar ve bağlantılı uzaylar (Bölüm 1-4) ve Hausdorff uzayları (Kısım 5.2) gerekir.
