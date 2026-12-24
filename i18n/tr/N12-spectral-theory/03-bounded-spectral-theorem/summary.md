---
title: "Özet"
source: content/N12-spectral-theory/03-bounded-spectral-theorem/summary.md
source_hash: "b1e43a06"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $L^2[0, 1]$ üzerindeki $M_x$'in ve $\ell^2(\mathbb{Z})$ üzerindeki $-\Delta$'nın özvektörü yoktur, ama $\langle \delta_0, p(-\Delta) \delta_0 \rangle$, $p$'nin arksinüs yasasına göre integralidir. Özdeğer ağırlıklarının yerini ölçüler alır.
- Her $x$ vektörünün, $\sigma(A)$ üzerinde, sürekli $f$ için $\langle x, f(A) x \rangle = \int f \, d\mu_x$ olan bir $\mu_x$ spektral ölçüsü vardır; bu, Riesz temsil teoreminden gelir (@def:spbd-spectral-measure, @ex:spbd-matrix-measure).
- Borel hesabı $f \mapsto f(A)$'yı sınırlı Borel fonksiyonlarına genişletir. $\lVert f(A) x \rVert^2 = \int |f|^2 \, d\mu_x$ olan çarpımsal bir $*$-dönüşümdür ve sınırlı noktasal yakınsamayı güçlü yakınsamaya çevirir (@thm:spbd-borel-calculus).
- İzdüşüm değerli bir ölçü Borel kümelerine, güçlü anlamda sayılabilir toplamsal olarak, ortogonal izdüşümler atar ve sınırlı Borel fonksiyonlarının ona göre integrali alınabilir (@def:spbd-pvm, @prop:spbd-pvm-integral).
- Spektral teorem: desteği sınırlı tek bir $E$ izdüşüm değerli ölçüsü için $A = \int \lambda \, dE(\lambda)$'dır; bu ölçü $E(\Omega) = \chi_\Omega(A)$'dır (@thm:spbd-spectral). Desteği $\sigma(A)$'dır ve $E(\{\lambda\})$, $\ker(A - \lambda)$ üzerine izdüşümdür (@prop:spbd-support). $M_x$ için $E(\Omega)$, $\chi_\Omega$ ile çarpmadır (@ex:spbd-position).
- Ayrılabilir bir uzayda $\mathcal{H}$, devirli alt uzayların ortogonal bir toplamıdır (@def:spbd-cyclic, @lem:spbd-cyclic-decomposition) ve $A$, sonlu bir ölçünün $L^2$ uzayı üzerinde gerçek bir fonksiyonla çarpmaya üniter olarak denktir (@thm:spbd-multiplication-form). $-\Delta$ için çift ve tek vektörler iki devirli alt uzay verir (@ex:spbd-laplacian-form).
- Spektral ölçülerin Lebesgue ayrışımı, $\mathcal{H}$'yi indirgeyen $\mathcal{H}_{pp} \oplus \mathcal{H}_{ac} \oplus \mathcal{H}_{sc}$ alt uzaylarına ayırır; bunlar saf nokta, mutlak sürekli ve tekil sürekli spektrumları verir (@thm:spbd-spectral-subspaces, @def:spbd-spectral-types). Cantor ölçüsü tekil süreklidir (@ex:spbd-cantor) ve rankı bir olan bir pertürbasyon bir özdeğer oluşturabilir (@ex:spbd-rank-one).
- Sınırlı normal bir operatör, $\sigma(T) \subseteq \mathbb{C}$ üzerinde izdüşüm değerli bir ölçü için $\int z \, dE(z)$'dir (@thm:spbd-normal). Fourier dönüşümü için dört spektral izdüşüm $\mathcal{F}$'nin polinomlarıdır (@ex:spbd-fourier).
- $\mu_x$'in momentleri $A$'nın kuvvetlerinden hesaplanabilir, ama ölçüyü kötü belirlerler (@alg:spbd-moments). Lanczos süreci, özdeğerleri ve özvektörlerinin birinci bileşenlerinin kareleri $\mu_x$ için Gauss kuralının düğümleri ve ağırlıkları olan bir $J_N$ Jacobi matrisi verir (@alg:spbd-lanczos, @prop:spbd-gauss-quadrature, @ex:spbd-lanczos-laplacian).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mu_x$ | $x$ vektörünün spektral ölçüsü | @sec:spbd-borel |
| $\mu_{x, y}$ | $x$ ve $y$'nin, kutuplamayla, karmaşık spektral ölçüsü | @sec:spbd-borel |
| $B_b(K)$ | $K$ üzerindeki sınırlı Borel fonksiyonları | @sec:spbd-borel |
| $f(A)$ | $A$'nın Borel fonksiyonel hesabı | @sec:spbd-borel |
| $\chi_\Omega$ | $\Omega$ kümesinin gösterge fonksiyonu | @sec:spbd-borel |
| $E(\Omega)$ | $\Omega$ Borel kümesinin spektral izdüşümü | @sec:spbd-pvm |
| $\int f \, dE$ | $f$'nin izdüşüm değerli bir ölçüye göre integrali | @sec:spbd-pvm |
| $\mathcal{H}_x$ | $x$'in devirli alt uzayı | @sec:spbd-multiplication |
| $\mathcal{H}_{pp}, \mathcal{H}_{ac}, \mathcal{H}_{sc}$ | saf nokta, mutlak sürekli ve tekil sürekli alt uzaylar | @sec:spbd-types |
| $\sigma_{pp}, \sigma_{ac}, \sigma_{sc}$ | saf nokta, mutlak sürekli ve tekil sürekli spektrumlar | @sec:spbd-types |
| $J_N$ | $N$ Lanczos adımının Jacobi matrisi | @sec:spbd-computing |
