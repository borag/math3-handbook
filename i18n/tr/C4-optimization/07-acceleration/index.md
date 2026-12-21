---
title: Nesterov hızlandırması
source: content/C4-optimization/07-acceleration/index.md
source_hash: "05f6b184"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 6 yavaş bir yöntemle bitmişti. $\kappa = 100$ için @eq:gdes-valley vadisinde, yani $f(x, y) = \frac12 (x^2 + 100 y^2)$ fonksiyonunda, $1/L$ adım uzunluklu gradyan inişi, $(1, 1)$ noktasından başlayıp $f$'yi $10^{-6}$'nın altına indirmek için $653$ adım ister. Doğruluğun her ondalık basamağı yaklaşık $\kappa$ adıma mal olur (@cor:gdes-iteration-count).

1964'te B. T. Polyak, yinelemelere bir bellek vermeyi önerdi [@polyak1964]. Yuvarlanan bir top hızını korur; eğim yalnızca bu hızı değiştirir. Aynı biçimde yeni adım, son adımın bir kısmını tekrarlayabilir, $x_{k+1} - x_k \approx \beta (x_k - x_{k-1})$, ve buna bir gradyan adımı ekleyebilir. 1983'te Yu. Nesterov, bu fikrin her pürüzsüz dışbükey fonksiyon için çalışan bir çeşidini buldu [@nesterov1983]. @fig:nest-opening içindeki resmin gösterdiği gibi bu yöntem, her basamak için $\kappa$ yerine yaklaşık $\sqrt{\kappa}$ adım ister.

::: figure fig:nest-opening {fig=c4-nest-opening width=0.8}
$\frac12 (x^2 + 100 y^2)$ vadisinde $(1, 1)$ noktasından başlayan üç yöntem. Hepsi $1/L = 1/100$ uzunluğunda gradyan adımları kullanır. Bu uzunlukta bir adım $y$'yi hemen yok eder; bu yüzden resim $x_k$ birinci koordinatını, yani vadinin tabanı boyunca konumu, $k$'ye karşı çizer. Gradyan inişi sürünür: $x_{100} = 0.99^{100} = 0.366$. @sec:nest-strong kısmındaki sabit $\frac{9}{11}$ momentumlu Nesterov yöntemi hızlı ve düzgün biçimde iner. @sec:nest-method kısmındaki $(t_k - 1)/t_{k+1}$ momentumlu Nesterov yöntemi minimumu aşar, $k = 49$'da $-0.107$'ye kadar iner, sonra yerleşir. Üç yöntem $f$'yi sırasıyla $653$, $84$ ve $100$ adımda $10^{-6}$'nın altına indirir (`TestCounts`).
:::

İki soru ortaya çıkar. Birincisi, yalnızca gradyanları gören bir yöntem en çok ne kadar hızlı olabilir? Böyle hiçbir yöntemin dışbükey $L$-pürüzsüz fonksiyonlarda $1/k^2$ mertebesinden daha iyisini yapamayacağını ispatlıyor ve bunu gösteren fonksiyonu kuruyoruz. İkincisi, hangi yöntem bu mertebeye ulaşır? Nesterov yöntemi, bir sabit çarpan farkıyla ulaşır.

@sec:nest-heavy-ball kısmı Polyak'ın ağır top yöntemini inceler. Kuadratik bir fonksiyonda hızı $(\sqrt{\kappa} - 1)/(\sqrt{\kappa} + 1)$'dir, ama başka fonksiyonlarda yakınsamayabilir. @sec:nest-lower-bounds kısmı yalnızca gradyanları gören yöntemleri tanımlar ve alt sınırları Nesterov'un en kötü fonksiyonuyla ispatlar. @sec:nest-method kısmı Nesterov yöntemini ve hızını verir. @sec:nest-strong kısmı kuvvetli dışbükey fonksiyonları sabit bir momentumla ele alır. @sec:nest-restart kısmı $f$ yükseldiğinde yöntemi yeniden başlatır, gradyandaki hataların etkisini tartışır ve yöntemi bir diferansiyel denklemle ilişkilendirir. @sec:nest-link-c1 kısmı $\sqrt{\kappa}$ hızını C1'in Chebyshev polinomlarıyla açıklar ve yöntemleri eşlenik gradyanlarla karşılaştırır.

Programlar `examples/C4/accel/` içindedir ve Bölüm 6'daki `examples/C4/gradient/` programlarını yeniden kullanır. Her şekil, sayılarını kontrol eden `figs/C4/` içindeki bir programla çizilmiştir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- ağır top yöntemini ve Nesterov yöntemini yazmak ve her adımın neye mal olduğunu söylemek;
- ağır topun kuadratik bir fonksiyondaki hızını $2 \times 2$ bir matrisin özdeğerlerinden bulmak ve parametrelerini seçmek;
- yalnızca gradyanları gören bir yöntemin modelini ifade etmek ve $3L \lVert x_0 - x^* \rVert^2 / (32 (k + 1)^2)$ alt sınırını Nesterov'un en kötü fonksiyonuyla ispatlamak;
- Nesterov yönteminin $2L \lVert x_0 - x^* \rVert^2 / (k + 1)^2$ hızını, yinelemeler boyunca azalan bir fonksiyonla ispatlamak;
- kuvvetli dışbükey fonksiyonlar için $(1 - 1/\sqrt{\kappa})^k$ hızını ispatlamak ve bir tolerans için adımları saymak;
- $f$ yükseldiğinde yöntemi yeniden başlatmak ve hızlandırmanın gradyandaki hatalara neden duyarlı olduğunu açıklamak;
- momentumu Chebyshev polinomlarıyla ve eşlenik gradyanlarla ilişkilendirmek.

## Ön koşullar

Bölüm 2'deki şu konuları bilmeniz gerekir: $L$-pürüzsüz fonksiyonlar (@def:cvxf-l-smooth), kuvvetli dışbükey fonksiyonlar (@def:cvxf-strongly-convex), birinci mertebe koşulu (@thm:cvxf-first-order) ve iniş lemması (@thm:cvxf-descent-lemma) ile onun sonucu olan @eq:cvxf-sufficient-decrease. Bölüm 6'dan şunları bilmeniz gerekir: sabit adımlı gradyan inişi, dışbükey fonksiyonlar için $L \lVert x_0 - x^* \rVert^2 / (2k)$ hızı (@thm:gdes-convex-rate) ve kuvvetli dışbükeylik altında doğrusal hızı (@thm:gdes-strong-rate). A2'den [[spectral-radius|spektral yarıçap]] ile Gelfand formülünü (@thm:man-gelfand) ve [[krylov-subspace|Krylov alt uzayları]]nı (@def:nla-krylov-subspace) bilmeniz gerekir. Bağlantı kısmı N3'teki [[chebyshev-polynomial|Chebyshev polinomları]]nı ve C1'deki @thm:itm-cg-chebyshev sınırını kullanır.
