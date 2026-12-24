---
title: Logaritmik Sobolev eşitsizlikleri ve Herbst'in entropi yöntemi
source: content/P8-high-dimensional-probability/05-entropy-method/index.md
source_hash: "24950cde"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$n$ tane bağımsız standart normal değişken alın ve yalnızca en büyüğünü tutun. $n = 10^6$ için bu sayının standart sapması $0.25$'tir, yani bir değişkenin standart sapmasının dörtte biridir. @fig:lsi-maximum içinde $n$ değişkenin en büyüğünün varyansı, $n$ büyüdükçe yavaşça azalır.

::: figure fig:lsi-maximum {fig=p8-lsi-maximum width=0.8 panels=1}
$n$ tane bağımsız $N(0, 1)$ değişkeninin en büyüğünün varyansı (düz çizgi, $10$'un kuvvetlerinde noktalarla) ve @thm:lsi-poincare ile verilen $1$ sınırı (kesikli çizgi). $n$'nin ölçeği logaritmiktir.
:::

Maksimum $1$-Lipschitz'dir ve @thm:cms-gauss, Gauss uzayındaki bütün $1$-Lipschitz fonksiyonların dalgalanmalarının sınırlı olduğunu söyler. Oradaki ispat bir Gauss vektörünü kendisinin bir kopyasına dönüştürür, bu yüzden Gauss dağılımının simetrisine ihtiyaç duyar. Üssündeki sabit de en iyi sabit değildir.

Bu bölümde başka bir yöntem var. Bu yöntem, yalnızca bir koordinat değiştiğinde bir fonksiyonun ne kadar değiştiğini sorar ve cevapları toplar. Yöntem bütün çarpım dağılımları için işe yarar. Gauss uzayında en iyi sabiti verir ve ne dönmeleri ne de izoperimetriyi kullanır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bağımsız değişkenlerin bir fonksiyonunun varyansını, fonksiyonun tek tek koordinatlardaki değişimleriyle sınırlamak;
- bir rastgele değişkenin entropisini hesaplamak ve entropinin dual formülünü kullanmak;
- iki dağılımı göreli entropi, toplam varyasyon ve taşıma maliyeti ile karşılaştırmak;
- logaritmik Sobolev eşitsizliğini küp üzerinde ispatlamak ve merkezî limit teoremiyle Gauss uzayına geçmek;
- entropi için bir eşitsizliği Herbst argümanıyla bir kuyruk sınırına dönüştürmek;
- kendini sınırlayan fonksiyonlar için Poisson türünde kuyruk sınırları ispatlamak;
- verilen bir fonksiyon için Bölüm 3-5'teki yöntemler arasında seçim yapmak.

## Ön koşullar

Bölüm 1: @eq:sgv-h, @eq:sgv-h-lower. Bölüm 3: @lem:cms-smoothing. P1: @thm:chernoff-bound, @lem:lln-hoeffding-lemma, @thm:mgf-moments, @def:total-variation, @def:coupling. P3: @def:wconv-weak, @thm:lind-multivariate, @def:ldev-relative-entropy. N6: @thm:fub-tonelli, @thm:fub-fubini, @thm:mct-dominated, @thm:mct-fatou, @thm:lsp-holder, @thm:radn-radon-nikodym. A1: @thm:spectral-real.

Bu bölümde $X = (X_1, \ldots, X_n)$ vektörünün koordinatları bağımsızdır ve $X_i$, değerlerini bir $S_i$ ölçülebilir uzayında alır. $\varepsilon_i$'ler bağımsız rastgele işaretlerdir, $\varepsilon = (\varepsilon_1, \ldots, \varepsilon_n)$ olur ve $g$ bir standart Gauss vektörüdür. $0 \log 0 = 0$ kabul ederiz ve $\log$ doğal logaritmadır.

Programlar `examples/P8/entropy/` klasöründedir.
