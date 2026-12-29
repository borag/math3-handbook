---
title: Özet
source: content/N24-integral-equations/11-index-theorems/summary.md
source_hash: "d6fb84a7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Banach uzayları arasındaki bir $A$ operatörü, ancak ve ancak kompakt operatörler farkıyla bir tersi varsa bir Fredholm operatörüdür (@thm:gkrn-atkinson). Bir Hilbert uzayı için bu, $[A]$ sınıfının Calkin cebirinde tersinir olduğunu söyler. Operatörün indeksi yalnızca sınıfa bağlıdır ve Fredholm operatörlerinden oluşan bir yol boyunca sabittir (@cor:gkrn-calkin).
- @eq:gkrn-essential gereğince $A$'nın esas spektrumu, $A - \lambda$'nın bir Fredholm operatörü olmadığı bütün $\lambda$'ların kümesidir.
- $a$ ya da $b$ sürekliyse $T(a) T(b) - T(ab)$ kompakttır (@prop:gkrn-semicommutator). Kompakt hiçbir $K$ operatörü sembolü gizlemez: $\lVert (T(a) + K)(z^n q) \rVert_2 \to \lVert aq \rVert_2$ (@lem:gkrn-translates).
- Toeplitz cebiri, $a \in C(\mathbb{T})$ ve $K$ kompakt olmak üzere $T(a) + K$ operatörlerinden oluşur. Kompakt operatörler farkıyla $C(\mathbb{T})$'dir (@thm:gkrn-toeplitz-algebra).
- $a \in C(\mathbb{T})$ ve kompakt $K$ için $T(a) + K$ operatörü, ancak ve ancak $a$'nın $\mathbb{T}$ üzerinde sıfırı yoksa bir Fredholm operatörüdür ve indeksi $-\operatorname{wind} a$'dır (@thm:gkrn-gohberg-krein). İspat $a = z^\kappa e^b$'yi $z^\kappa$'ya bağlar.
- $a \ne 0$ için $T(a)$ ve $T(a)^*$'ın sıfır uzaylarından en az biri 0'dır (@lem:gkrn-coburn). Demek ki bir Toeplitz operatörünün indeksi iki boyutu da verir.
- Sürekli bir $a$ için $T(a)$'nın spektrumu, $a(\mathbb{T})$ eğrisi ile, çevrelerinde eğrinin dolanım sayısının 0'dan farklı olduğu bütün noktalardır (@thm:gkrn-spectrum). $T_n(a)$ matrislerinin özdeğerleri spektrumun çoğunu kaçırabilir (@ex:gkrn-ellipse).
- $I - BA$ ve $I - AB$'nin her biri iki Hilbert-Schmidt operatörünün çarpımıysa $\operatorname{ind} A = \operatorname{tr}(I - BA) - \operatorname{tr}(I - AB)$'dir (@thm:gkrn-trace-formula). Pürüzsüz $a$ için bu $-\frac{1}{2\pi i} \int \frac{a'}{a} \, dz$ verir (@cor:gkrn-trace-symbol).
- Kapalı bir $\Gamma$ eğrisi üzerinde, $a$ ve $b$ sürekli olmak üzere $aI + bS + K$ operatörü, ancak ve ancak her yerde $a^2 \ne b^2$ ise $L^2(\Gamma)$ üzerinde bir Fredholm operatörüdür. İndeksi $+\operatorname{wind} \frac{a-b}{a+b}$'dir (@thm:gkrn-noether).
- $\omega \mapsto \frac{\omega - i}{\omega + i}$ dönüşümü, $L^2(0, \infty)$ üzerindeki $W_\sigma$'yı $H^2$ üzerindeki $T(a)$'ya taşır (@prop:gkrn-cayley). Demek ki $W_\sigma$, ancak ve ancak $\sigma$'nın, sonsuzda da olmak üzere, sıfırı yoksa bir Fredholm operatörüdür ve indeksi $-\operatorname{wind} \sigma$'dır (@thm:gkrn-half-line).
- Matris değerli bir sembol için koşul $\det a \ne 0$'dır ve operatörün indeksi $-\operatorname{wind} \det a$'dır (@thm:gkrn-matrix). Coburn lemması matrisler için yanlıştır ve indeksi 0 olan bir operatör tersinir olmayabilir (@ex:gkrn-matrix-null).
- Sıçramaları olan bir sembolün eğrisi doğru parçalarıyla kapatılır. Operatör, ancak ve ancak kapalı eğri 0'ı içermiyorsa $H^2$ üzerinde bir Fredholm operatörüdür (@thm:gkrn-jumps, @ex:gkrn-jump).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\operatorname{ind} A$ | $\dim \ker A - \operatorname{codim} \operatorname{ran} A$ indeksi | @sec:gkrn-opening |
| $\operatorname{wind} a$ | $a$'nın eğrisinin 0'ın çevresindeki dolanım sayısı | @sec:gkrn-opening |
| $S$ | tekil Cauchy operatörü; sağa kaydırma $T(z)$'dir | @sec:gkrn-opening |
| $\mathcal{K}$ | bir Hilbert uzayı üzerindeki kompakt operatörler | @sec:gkrn-atkinson |
| $[A]$ | $A$'nın $B(H) / \mathcal{K}$ Calkin cebirindeki sınıfı | @sec:gkrn-atkinson |
| $\sigma_{\mathrm{ess}}(A)$ | esas spektrum | @sec:gkrn-atkinson |
| $E_0$, $E_{jk}$ | sabitler üzerine izdüşüm ve bütün öteki kuvvetleri 0'a gönderen $z^k \mapsto z^j$ operatörü | @sec:gkrn-commute |
| $T(a)$, $H(a)$, $\tilde a$ | Bölüm 10'daki gibi Toeplitz ve Hankel operatörleri ve $\tilde a(z) = a(z^{-1})$ | @sec:gkrn-commute |
| $\mathcal{T}$ | Toeplitz cebiri | @sec:gkrn-commute |
| $c$ | 4-6. kısımlarda, bir sembolün çarpmaya göre tersi olan $\frac1a$ | @sec:gkrn-gohberg-krein |
| $P$, $Q$ | $L^2(\mathbb{T})$'nin $H^2$ üzerine izdüşümü ve $Q = I - P$ | @sec:gkrn-noether |
| $c$, $d$ | 7. kısımda, bir tekil integral denkleminin $a + b$ ve $a - b$ fonksiyonları | @sec:gkrn-noether |
| $t(\omega)$ | doğrudan çembere giden $\frac{\omega - i}{\omega + i}$ dönüşümü | @sec:gkrn-half-line |
| $W_\sigma$ | $L^2(0, \infty)$ üzerindeki $u \mapsto P_{>} \mathcal{F}^{-1}(\sigma \mathcal{F} u)$ operatörü | @sec:gkrn-half-line |
| $H^2_N$ | $H^2$'deki $N$ fonksiyondan oluşan sütunlar | @sec:gkrn-systems |
| $a^{\#}$ | $a$'nın, her sıçramada bir doğru parçasıyla kapatılmış eğrisi | @sec:gkrn-systems |
