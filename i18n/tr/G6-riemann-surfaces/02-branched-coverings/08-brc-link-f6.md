---
title: "Bağlantı: étalé uzayı"
source: content/G6-riemann-surfaces/02-branched-coverings/08-brc-link-f6.md
source_hash: "d522659a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

F6 her demetten, tabanın üzerinde bir uzay, onun étalé uzayını kurdu. Bu kısım, analitik devamın yüzeylerinin böyle tek bir uzayın parçaları olduğunu gösterir. Sonraki bölümler buna dayanmaz.

## Holomorf filizlerin étalé uzayı {#sec:brc-link-etale link=F6}

$\mathbb{C}$'nin açık kümeleri üzerindeki holomorf fonksiyonlar bir $\mathcal{O}$ demeti oluşturur. $z_0$'daki bir filiz, $z - z_0$'ın, yakınsaklık yarıçapı pozitif olan bir kuvvet serisidir. Étalé uzayı $\operatorname{Et}(\mathcal{O})$, $\mathbb{C}$'ye giden $\pi$ dönüşümü ve @def:shv-etale topolojisiyle birlikte, bütün filizlerin kümesidir. Bir temel açık küme, tek bir $f$ fonksiyonunun bir $U$ diski üzerindeki filizlerinin kümesidir ve $\pi$ onu homeomorfizmayla $U$ üzerine gönderir.

Bu uzay Hausdorff'tur. Farklı noktaların üzerindeki iki filizi $\pi$ ayırır. $f$ ve $g$, $z_0$'ın çevresindeki bir $U$ diski üzerinde holomorf olmak üzere $[f]_{z_0} \ne [g]_{z_0}$ olsun. $f$ ve $g$'nin $U$ üzerindeki temel kümeleri kesişseydi $f$ ve $g$, $U$'nun bir noktasının yakınında uyuşurdu. Özdeşlik teoremi (@thm:cif-identity) gereğince $U$ üzerinde uyuşurlardı ve iki filiz eşit olurdu. $\pi$ yerel bir homeomorfizma olduğundan, temel kümeler üzerindeki $\pi$ haritaları $\operatorname{Et}(\mathcal{O})$'nun her bileşenini bir Riemann yüzeyi yapar. Bir bileşenin sayılabilir bir tabanı olduğu, ispatsız kullandığımız Poincaré-Volterra teoremidir. Onun üzerinde $[f]_z \mapsto f(z)$ değerlendirme dönüşümü holomorftur, çünkü bir temel küme üzerinde $f \circ \pi$'dir.

$\operatorname{Et}(\mathcal{O})$ içindeki bir yol $\mathbb{C}$ içindeki bir yolun üzerindedir ve onun boyunca filizler, o yol boyunca bir analitik devam oluşturur (@def:gz-continuation-path). Tersine, bir yol boyunca her devam filizlerin bir yoludur. Demek ki bir filizin bileşeni onun bütün devamlarının kümesidir; bu, $x$ ve $y$ fonksiyonları olarak $\pi$ ve değerlendirme dönüşümüyle, Weierstrass'ın anlamında filizin Riemann yüzeyidir.

Bir logaritmanın $1$'deki filizi için devamlar, $\log$'un $\mathbb{C} \setminus \{ 0 \}$ içindeki diskler üzerindeki dallarının filizleridir. Değerlendirme dönüşümü bileşeni birebir örten biçimde $\mathbb{C}$ üzerine gönderir ve o zaman $\pi$, $\exp$'tir. Demek ki bileşen, F6, Kısım 12.7'nin söylediği gibi, $\exp$ örtü dönüşümüyle $\mathbb{C} \setminus \{ 0 \}$'ın üzerinde duran düzlemdir.

@eq:brc-algebraic içindeki gibi indirgenemez bir $F(x, y)$ için, bir $x_0 \notin S$ noktasında bir $y_j(x)$ kökünün filizini alın. $\mathbb{C} \setminus S$ üzerinde $[y_j]_x \mapsto (x, y_j(x))$ dönüşümü, onun devamlarını Kısım 2.5'in $X_0$ eğrisiyle özdeşleştirir. @thm:brc-algebraic-function içindeki bağlantılılık gereğince $n$ kökün hepsi tek bir bileşendedir (@fig:brc-etale). O bileşen $S$'nin bazı noktalarının üzerinde, bir kökün holomorf olduğu yerde, filizler içerebilir, ama $y$'nin bir kutbunun ya da bir dal noktasının olduğu noktaları içermez. Orada $y$, $x$'in holomorf bir fonksiyonu değildir, bu yüzden orada $\mathcal{O}$'nun hiçbir filizi bulunmaz. Étalé uzayı, $X$'ten sonlu sayıda noktanın çıkarılmasıyla elde edilen kümeyi verir ve Kısım 2.5'in $t$ haritaları bu noktaları doldurur.

@thm:shv-etale-equivalence gereğince her yerel homeomorfizma, kesitlerinin demetinin étalé uzayıdır. Demek ki @prop:brc-covering-off-branch önermesindeki $X \setminus f^{-1}(B) \to Y \setminus B$ örtüsü, yerel kesitlerinin demetinin étalé uzayıdır; bu yerel kesitler $f$'nin yerel tersleridir.

::: figure fig:brc-etale {fig=g6-brc-etale width=0.8}
$\sqrt{z}$'nin $|z| = 1$ çemberinin üzerindeki filizleri. Her noktanın üstünde iki nokta iki filizi gösterir; yaylar, çember boyunca birbirinin devamı olan filizleri birleştirir. $0$'ın çevresinde bir kez dönmek her filizi ötekine taşır, bu yüzden iki yaprak, delinmiş düzlemin üzerinde tek bir bileşen oluşturur.
:::
