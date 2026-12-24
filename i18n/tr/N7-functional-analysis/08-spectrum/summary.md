---
title: "Özet"
source: content/N7-functional-analysis/08-spectrum/summary.md
source_hash: "a7b97d13"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $V$, $S$ ve $M$ operatörlerinin özdeğeri yoktur, ama bazı $z$'ler için $z - T$'nin sınırlı bir tersi yoktur (@sec:sptr-examples).
- Hilbert uzayı eşleniği $\langle T^* y, x \rangle = \langle y, T x \rangle$ eşitliğini sağlar (@def:sptr-hilbert-adjoint) ve $\lVert T^* \rVert = \lVert T \rVert$, $\lVert T^* T \rVert = \lVert T \rVert^2$ olur (@thm:sptr-adjoint). $T^*$'ın çekirdeği, $T$'nin görüntü kümesinin ortogonal tümleyenidir (@prop:sptr-kernel-range). Bir Banach uzayında eşlenik, $T'$ dual dönüşümüdür (@def:sptr-banach-adjoint).
- Spektrum kapalıdır ve $\lVert T \rVert$ yarıçaplı diskin içindedir (@thm:sptr-closed-bounded). Nokta spektrumuna, sürekli spektruma ve artık spektruma ayrılır (@def:sptr-parts) ve sınırı yaklaşık özdeğerlerden oluşur (@prop:sptr-boundary). Kaydırmaların spektrumu kapalı disktir, $M$'ninki $[0, 1]$'dir (@prop:sptr-shift, @prop:sptr-left-shift, @prop:sptr-multiplication).
- Rezolvent özdeşliği ve Cauchy-Riemann denklemleri gereğince $f(R(z) x)$'in çemberler üzerindeki ortalamaları yarıçapa bağlı değildir (@lem:sptr-cauchy-riemann). Demek ki karmaşık bir $X \ne \{0\}$ Banach uzayı üzerindeki bir operatörün spektrumu boş değildir (@thm:sptr-nonempty).
- Spektral yarıçap $r(T) = \lim_n \lVert T^n \rVert^{1/n}$'dir (@thm:sptr-gelfand) ve $p$ polinomları için $\sigma(p(T)) = p(\sigma(T))$ olur (@prop:sptr-polynomial-mapping). Volterra operatörü için $\sigma(V) = \{ 0 \}$'dır (@prop:sptr-volterra).
- Öz-eşlenik bir operatörün spektrumu, $\langle x, T x \rangle$'in birim vektörler üzerindeki infimumu ile supremumu arasındadır ve ikisini de içerir (@thm:sptr-self-adjoint). Öz-eşlenik bir $T$ için $|\langle x, T x \rangle|$'in birim vektörler üzerindeki supremumu $\lVert T \rVert$'dir (@prop:sptr-numerical-norm). Normal bir operatörün artık spektrumu yoktur ve $r(T) = \lVert T \rVert$ olur (@thm:sptr-normal-radius).
- $H^2$ Hardy uzayı üzerinde kaydırma $z$ ile çarpmadır ve sola kaydırmanın özvektörleri $1/(1 - w z)$'dir. Disk üzerinde özdeş olarak $0$ olmayan sınırlı bir holomorf fonksiyon, bir Blaschke çarpımı ile sıfırı olmayan sınırlı bir fonksiyonun çarpımıdır (@prop:sptr-blaschke-factorization).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $T^{*}$ | $T$'nin Hilbert uzayı eşleniği | @sec:sptr-adjoint |
| $T'$ | $T$'nin Banach uzayı eşleniği, yani dual dönüşümü | @sec:sptr-adjoint |
| $\sigma(T)$ | $T$'nin spektrumu | @sec:sptr-spectrum |
| $R(z)$ | $(z - T)^{-1}$ rezolventi | @sec:sptr-spectrum |
| $\sigma_p(T)$ | $T$'nin nokta spektrumu | @sec:sptr-spectrum |
| $\sigma_c(T)$ | $T$'nin sürekli spektrumu | @sec:sptr-spectrum |
| $\sigma_r(T)$ | $T$'nin artık spektrumu | @sec:sptr-spectrum |
| $r(T)$ | $T$'nin spektral yarıçapı | @sec:sptr-radius |
| $W(T)$ | $T$'nin sayısal değer kümesi | @sec:sptr-self-adjoint |
