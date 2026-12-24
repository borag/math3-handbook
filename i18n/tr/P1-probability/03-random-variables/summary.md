---
title: Özet
source: content/P1-probability/03-random-variables/summary.md
source_hash: "9f59d4b9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Rastgele değişken, $B$ bir Borel kümesi olmak üzere her $\{X \in B\}$ kümesinin bir olay olduğu bir $X : \Omega \to \mathbb{R}$ fonksiyonudur (@def:random-variable). $\{X \le x\}$ kümelerini denetlemek yeter (@prop:rv-halflines). Rastgele değişkenlerin toplamları, çarpımları, maksimumları ve sürekli ya da monoton fonksiyonları da rastgele değişkendir.
- $\mu_X(B) = \mathbb{P}(X \in B)$ dağılımı, $\mathbb{R}$'nin Borel kümeleri üzerinde bir olasılıktır (@def:distribution). Farklı rastgele değişkenler aynı dağılıma sahip olabilir ve $\mathbb{R}$ üzerindeki her olasılık, bir rastgele değişkenin dağılımıdır.
- $F_X(x) = \mathbb{P}(X \le x)$ dağılım fonksiyonu azalmayandır, sağdan süreklidir ve 0'dan 1'e gider (@thm:cdf-properties). $x$ noktasındaki sıçraması $\mathbb{P}(X = x)$'tir. Bu özelliklere sahip her fonksiyon bir dağılım fonksiyonudur (@thm:quantile-transform).
- Dağılım fonksiyonu dağılımı belirler (@thm:cdf-determines-distribution). İspat, yarı doğrular üzerinde aynı değerleri alan olasılıklar için tekliği veren teoremi kullanır.
- Kesikli rastgele değişken, sayılabilir bir küme üzerinde yaşar. $p_X(x) = \mathbb{P}(X = x)$ olasılık kütle fonksiyonu negatif değildir ve toplamı 1'dir. $\mathbb{P}(X \in B)$, $p_X$'in $B$ üzerindeki toplamıdır (@prop:pmf-sums-to-one).
- Bir $f_X$ yoğunluğu $F_X(x) = \int_{-\infty}^{x} f_X$ eşitliğini verir (@def:density). Olasılıklar alanlardır, tek noktaların olasılığı 0'dır ve $f_X$'in sürekli olduğu yerde $F_X' = f_X$ olur. Bir yoğunluk değeri bir olasılık değildir ve 1'i aşabilir.
- Bazı rastgele değişkenler ne kesiklidir ne de yoğunluğa sahiptir: trafik ışığındaki bekleme gibi bir karışım ya da dağılım fonksiyonu sürekli olan Cantor dağılımı.
- $Y = g(X)$ için $F_Y$'yi $\{g(X) \le y\}$ olaylarından bulun. Tersi $h$ olan pürüzsüz ve birebir bir $g$ için $f_Y(y) = f_X(h(y)) \lvert h'(y) \rvert$ olur (@thm:density-transform).
- $F^{-1}(u) = \inf \{ x : F(x) \ge u \}$ kantil fonksiyonu için ancak ve ancak $u \le F(x)$ ise $F^{-1}(u) \le x$ olur (@prop:rv-quantile-switch). $U$, $(0, 1)$ üzerinde düzgün ise $F^{-1}(U)$ rastgele değişkeninin dağılım fonksiyonu $F$'dir. Bu, bir rastgele değişkeni simüle etmenin ilk yöntemidir.
- Bir örneklemin ampirik dağılım fonksiyonu gerçek dağılım fonksiyonuna yaklaşır ve en büyük uzaklık $D_n$, @sec:rv-quantiles kısmındaki deneyde $\frac{1}{\sqrt n}$ gibi küçülür.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mu_X$ | $X$ rastgele değişkeninin dağılımı, Borel kümeleri üzerindeki $B \mapsto \mathbb{P}(X \in B)$ olasılığı | @sec:rv-distributions |
| $X \sim \mu$ | $X$ rastgele değişkeninin dağılımı $\mu$'dür | @sec:rv-distributions |
| $F_X(x)$ | $X$'in dağılım fonksiyonu, $x \mapsto \mathbb{P}(X \le x)$ fonksiyonu | @sec:rv-distribution-functions |
| $p_X(x)$ | $X$'in olasılık kütle fonksiyonu, $x \mapsto \mathbb{P}(X = x)$ fonksiyonu | @sec:rv-discrete |
| $f_X(x)$ | $X$'in bir yoğunluğu | @sec:rv-densities |
| $F_X^{-1}(u)$ | $X$'in kantil fonksiyonu, $(0, 1)$ üzerinde $u \mapsto \inf \{ x : F_X(x) \ge u \}$ fonksiyonu | @sec:rv-quantiles |
