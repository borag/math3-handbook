---
title: "Has dönüşümler"
source: content/N15-several-complex-variables/09-coherent-sheaves/09-ochr-grauert.md
source_hash: "b3a41845"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sonlu bir dönüşüm için koherent bir demetin direkt görüntüsü koherenttir. Lifleri pozitif boyutlu olan has bir dönüşüm için de bu doğrudur ve daha çok demet için geçerlidir. $F : X \to Y$ holomorf bir dönüşüm ve $\mathcal{F}$, $X$ üzerinde koherent bir demet olsun. $q \ge 0$ için $R^qF_\ast\mathcal{F}$, $Y$ üzerinde, $V \mapsto H^q(F^{-1}(V), \mathcal{F})$'ye, yani $\mathcal{F}$'nin $F^{-1}(V)$ üzerindeki [[sheaf-cohomology|kohomolojisine]] (@def:drvf-sheaf-cohomology) eşlik eden demet olsun. $q = 0$ için bu $F_\ast\mathcal{F}$'dir.

::: theorem thm:ochr-grauert (Has dönüşümler altındaki direkt görüntüler) {lean="none: stated without proof, Mathlib has no coherent analytic sheaves"}
$F : X \to Y$ karmaşık analitik uzayların has bir holomorf dönüşümü ve $\mathcal{F}$, $X$ üzerinde koherent bir demet olsun. O zaman $q \ge 0$ olan bütün $R^qF_\ast\mathcal{F}$ demetleri $Y$ üzerinde koherenttir.
:::

Bu, Grauert'in bir teoremidir [@grauert1960] ve ispatsız ifade edilmiştir. Bir durumunu ispatladık: sonlu $F$ ve $q = 0$ için @thm:ochr-finite teoremidir. Genel ispat, kuvvet serileri için kestirimler ve sonsuz boyutlu uzaylarda limitler kullanır.

$Y$ bir nokta olsun. O zaman $\mathcal{O}_Y = \mathbb{C}$'dir, koherent bir demet sonlu boyutlu bir vektör uzayıdır ve $F$ ancak ve ancak $X$ kompaktsa hastır. Demek ki teorem daha eski bir sonucu içerir.

::: theorem thm:ochr-cartan-serre (Sonlu boyut) {lean="none: stated without proof, a case of thm:ochr-grauert"}
$X$ kompakt bir karmaşık analitik uzay ve $\mathcal{F}$, $X$ üzerinde koherent bir demet olsun. O zaman bütün $q \ge 0$'lar için $\dim_{\mathbb{C}} H^q(X, \mathcal{F}) < \infty$'dur.
:::

Bu, Cartan ve Serre'in teoremidir. O da ispatsız ifade edilmiştir; iki teoremi de Demailly'de bulabilirsiniz [@demailly2012, Bölüm IX]. Kompaktlık gereklidir: $H^0(\mathbb{C}, \mathcal{O}) = \mathcal{O}(\mathbb{C})$ sonsuz boyutludur.

Bu ciltteki hiçbir ispat bu iki teoremi kullanmaz. Bölüm 10'da koherent demetlerin kohomolojisini polidiskler üzerinde ve sözde dışbükey bölgeler üzerinde hesaplarız; orada kohomoloji $q \ge 1$ için sıfırdır.

::: check chk:ochr-grauert
1. Basit noktalardan oluşan sonlu bir $X$ kümesi için iki teorem ne söyler?
2. $F(y, x) = y$ olan $F : \mathbb{C} \times \mathbb{C} \to \mathbb{C}$ izdüşümü has değildir. $F_\ast\mathcal{O}$'nun sonlu tipli olmadığını gösterin.
:::
