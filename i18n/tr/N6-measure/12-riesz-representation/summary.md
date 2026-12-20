---
title: Özet
source: content/N6-measure/12-riesz-representation/summary.md
source_hash: "9a8fe7dd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $X$ yerel kompakt bir Hausdorff uzayıdır. $X$ üzerinde bir Radon ölçüsü, kompakt kümelerde sonlu, bütün Borel kümelerinde dıştan düzenli ve açık kümelerde içten düzenli olan bir Borel ölçüsüdür (@def:rmk-radon).
- $C_c(X)$, kompakt destekli sürekli fonksiyonların uzayıdır (@def:rmk-cc). Bir $K$ kompakt kümesi ile $U \supseteq K$ açık kümesi arasında $K \prec f \prec U$ koşulunu sağlayan bir fonksiyon vardır ve $K$'nin sonlu açık örtüleri birimin ayrışımlarını taşır (@thm:rmk-urysohn-lch, @prop:rmk-partition-unity).
- $C_c(X)$ üzerindeki bir pozitif doğrusal fonksiyonel, negatif olmayan fonksiyonlarda negatif olmayan değerler alır (@def:rmk-positive-functional). Desteği sabit bir kompakt kümede olan fonksiyonlar üzerinde sınırlıdır (@eq:rmk-bound).
- Her pozitif doğrusal fonksiyonel, tek bir Radon ölçüsüne göre integraldir ve $\mu(U) = \sup \{\Lambda f : f \prec U\}$ ile $\mu(K) = \inf \{\Lambda f : K \prec f\}$ eşitlikleri geçerlidir (@thm:rmk-riesz, @eq:rmk-formulas). @alg:rmk-measure, bir aralığın ölçüsünü bu formüllerden bulur.
- $\mathbb{R}^n$'de olduğu gibi her açık küme $\sigma$-kompaktsa, kompakt kümelerde sonlu her Borel ölçüsü bir Radon ölçüsüdür ve bütün Borel kümelerinde içten düzenlidir (@thm:rmk-regular). Bir Radon ölçüsü için $C_c(X)$, $1 \le p < \infty$ olmak üzere $L^p(\mu)$ içinde yoğundur (@thm:rmk-cc-dense). Bir Borel fonksiyonu, küçük ölçülü bir küme üzerinde değiştirildikten sonra süreklidir (@prop:rmk-lusin).
- $C_0(X)$ üzerindeki sınırlı doğrusal fonksiyoneller, işaretli Radon ölçülerine göre integrallerdir ve $\lVert \Lambda \rVert = |\nu|(X)$ olur (@thm:rmk-dual). Sonlu ölçüler, bütün sınırlı sürekli fonksiyonların integralleri yakınsadığında zayıf yakınsar (@def:rmk-weak-convergence). Riemann toplamları da böyle yakınsar (@prop:rmk-riemann-sums).
- Yerel kompakt bir grup üzerindeki Haar ölçüsü, sol ötelemeye göre değişmeyen bir Radon ölçüsüdür. Vardır ve bir sabit çarpan farkıyla tektir (@thm:rmk-haar). Örnekler $m_n$, $\mathbb{T}$ üzerinde yay uzunluğu, $(0, \infty)$ üzerinde $dx/x$ ve $\mathrm{GL}_n(\mathbb{R})$ üzerinde $|\det X|^{-n} \, dX$ ölçüleridir (@prop:rmk-haar-examples).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $C_c(X)$ | $X$ üzerinde kompakt destekli sürekli fonksiyonların uzayı | @sec:rmk-cc |
| $K \prec f$, $f \prec U$ | $f \in C_c(X)$, $0 \le f \le 1$ ve $K$ üzerinde $f = 1$, ya da $\operatorname{supp} f \subseteq U$ | @sec:rmk-cc |
| $\Lambda$ | $C_c(X)$ üzerinde bir pozitif doğrusal fonksiyonel ya da $C_0(X)$ üzerinde bir sınırlı doğrusal fonksiyonel | @sec:rmk-functionals |
| $\lVert f \rVert_X$ | $f$'nin $X$ üzerindeki düzgün normu | @sec:rmk-functionals |
| $C_0(X)$ | $X$ üzerinde sonsuzda sıfıra giden sürekli fonksiyonların uzayı | @sec:rmk-dual |
| $\mathbb{T}$ | modülü 1 olan karmaşık sayıların çember grubu | @sec:rmk-haar |
| $\mathrm{GL}_n(\mathbb{R})$ | tersinir gerçek $n \times n$ matrisler, genel doğrusal grup | @sec:rmk-haar |
