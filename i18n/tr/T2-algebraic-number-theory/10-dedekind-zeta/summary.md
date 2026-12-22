---
title: "Özet"
source: content/T2-algebraic-number-theory/10-dedekind-zeta/summary.md
source_hash: "3f28a757"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $0 \leq b < 1$ ile $a_1 + \dots + a_m = cm + O(m^b)$ ise $\sum a_mm^{-s}$'nin $s = 1$'de rezidüsü $c$ olan bir basit kutbu vardır ya da $c = 0$ olduğunda hiçbir kutbu yoktur (@thm:dzet-tauberian-easy).
- Lipschitz sınırı olan sınırlı bir $D \subset \mathbb{R}^n$ kümesi için $tD$'de $\Lambda$'nın $\frac{v(D)}{\operatorname{covol}(\Lambda)}t^n + O(t^{n-1})$ noktası vardır (@thm:dzet-lattice-count).
- Bir $F$ konisi, birimlerin her yörüngesinden $w_K$ eleman içerir ve normu en çok $1$ olan parçasının hacmi $2^{r_1}\pi^{r_2}R_K$'dir (@lem:dzet-cone).
- Her ideal sınıfında normu en çok $X$ olan $\kappa_KX + O(X^{1-1/n})$ ideal vardır (@thm:dzet-ideal-count).
- $\zeta_K(s)$'nin $s = 1$'deki rezidüsü $\dfrac{2^{r_1}(2\pi)^{r_2}h_KR_K}{w_K\sqrt{\lvert d_K\rvert}}$'dir (@thm:dzet-class-number-formula).
- $\mathbb{Q}(\zeta_m)$'nin zeta fonksiyonu, $m$ modülündeki karakterler üzerinden $L(s, \chi^*)$'ların çarpımıdır (@thm:dzet-factorization). Demek ki $\chi \neq 1$ için $L(1, \chi) \neq 0$'dır (@cor:dzet-nonvanishing) ve $m$ ile aralarında asal olan her sınıf sonsuz sayıda asal içerir (@thm:dzet-dirichlet).
- $d < -4$ için, $0 < a < \lvert d\rvert$ üzerinden $h = -\frac{1}{\lvert d\rvert}\sum a\chi_d(a)$'dır. $d > 0$ için sinüslerin logaritmalarının bir toplamı $h\log\varepsilon$'u verir (@thm:dzet-finite-formula). $\chi_d$'nin Gauss toplamı $\sqrt d$'dir (@thm:dzet-gauss-sum).
- $\mathbb{Q}$'nun derecesi $n$ olan bir Galois genişlemesinde tam parçalanan asalların Dirichlet yoğunluğu $\frac1n$'dir (@thm:dzet-split-density) ve bu asallar cismi belirler (@cor:dzet-bauer).
- İspatsız ifade edildi: $\zeta_K$, bir fonksiyonel denklemle $\mathbb{C} \setminus \{1\}$'e devam eder (@thm:dzet-functional-equation).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathcal{N}(x)$ | $\mathbb{R}^{r_1} \times \mathbb{C}^{r_2}$'nin bir noktasının normu | @sec:dzet-ideals |
| $F$, $F_1$ | birimler için koni ve onun $\mathcal{N}(x) \leq 1$ olan parçası | @sec:dzet-ideals |
| $I_K(X)$, $I_C(X)$ | $K$'de ve $C$ sınıfında normu en çok $X$ olan ideallerin sayısı | @sec:dzet-ideals |
| $\kappa_K$ | $\zeta_K$'nin rezidüsünün $h_K$'ye bölünmüş hâli | @sec:dzet-ideals |
| $\zeta_K(s)$ | $K$'nin Dedekind zeta fonksiyonu | @sec:dzet-formula |
| $\chi^*$ | $\chi$'nin ardındaki ilkel karakter | @sec:dzet-l-functions |
| $L(s, \chi)$ | $\chi$'nin Dirichlet L-fonksiyonu | @sec:dzet-l-functions |
| $G_d(k)$ | $\chi_d$'nin Gauss toplamı | @sec:dzet-quadratic |
| $\Lambda_K(s)$ | $K$'nin tamlanmış Dedekind zeta fonksiyonu | @sec:dzet-functional-equation |
