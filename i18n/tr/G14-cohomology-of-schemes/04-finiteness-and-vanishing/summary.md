---
title: "Özet"
source: content/G14-cohomology-of-schemes/04-finiteness-and-vanishing/summary.md
source_hash: "b50185be"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $X$, bir $A$ Noether halkası üzerinde projektif ve $\mathcal{F}$ koherent olsun. O zaman bütün $H^i(X, \mathcal{F})$'ler sonlu $A$-modülleridir ve $i > 0$ ve bütün büyük $m$'ler için $H^i(X, \mathcal{F}(m)) = 0$'dır (@thm:sfin-serre). İspat $i = n + 1$'den aşağı iner.
- $n \geq 2$ ve bir $X \subseteq \mathbb{P}^n_k$ kapalı alt şeması için $H^1(\mathcal{I}_X(m))$ grubu, $\mathcal{O}_X(m)$'nin kesitlerinin, formların kısıtlamaları modülündeki uzayıdır (@eq:sfin-gap).
- $\mathbb{P}^n_A$ üzerindeki koherent demetler, sonlu sayıda derece farkıyla, sonlu dereceli modüllerdir (@thm:sfin-gamma-star).
- Boyutu pozitif olan, normal bir tamlık şeması olan bir $X \subseteq \mathbb{P}^n_k$, ancak ve ancak bütün $m$'ler için $H^1(\mathcal{I}_X(m)) = 0$ ise projektif olarak normaldir (@prop:sfin-projectively-normal).
- Bir Noether halkası üzerinde has bir şema üzerinde $\mathcal{L}$, ancak ve ancak her $\mathcal{F}$ koherent demeti, $i > 0$ ve büyük $m$ için $H^i(\mathcal{F} \otimes \mathcal{L}^m) = 0$ ise boldur (@thm:sfin-ample). Buna, indirgenmiş yapılarıyla bileşenler karar verir (@cor:sfin-ample-reduced).
- Dévissage: üçte iki kuralını sağlayan bir koherent demetler sınıfı, tamlık şeması olan her kapalı alt şema üzerinde rankı $1$ olan bir demet içeriyorsa, bütün koherent demetleri içerir (@lem:sfin-devissage).
- $f$ has ve $Y$ yerel Noether ise $R^if_\ast\mathcal{F}$ demetleri koherenttir (@thm:sfin-proper).
- $\chi$ tam dizilerde toplamsal, çarpımlar için çarpımsaldır ve cisim genişlemeleri altında değişmez (@prop:sfin-euler). Aritmetik cins $p_a = (-1)^n(\chi(\mathcal{O}_X) - 1)$'dir ve derecesi $d$ olan bir düzlem eğrisi için $p_a = \binom{d-1}{2}$'dir.
- Bütün $i > 0$ için $H^i(\mathcal{F}(m - i)) = 0$ ise aynısı bütün daha büyük $m$'ler için de geçerlidir. Ayrıca $\mathcal{F}(m)$ global üreteçlidir ve derecesi $1$ olan formlar daha yüksek derecelerdeki bütün kesitleri üretir (@thm:sfin-mumford).
- $\mathcal{I}_X$'in düzenliliği, $X$'in denklemlerinin derecelerini ve son boşluğu sınırlar (@cor:sfin-equations). Kısım 4.1'in $C_d$ eğrisi için bu $d - 1$'dir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $S_m$ | $x_0, \dots, x_n$'ye göre derecesi $m$ olan formların uzayı | @sec:sfin-opening |
| $h^i(\mathcal{F})$ | $H^i(X, \mathcal{F})$'nin $k$ cismi üzerindeki boyutu | @sec:sfin-opening |
| $\mathcal{F}(m)$ | $\mathcal{F} \otimes \mathcal{O}_X(m)$ burgusu | @sec:sfin-serre |
| $M_{\geq e}$ | bir dereceli modülün $m \geq e$ derecelerindeki parçası | @sec:sfin-graded |
| $\Gamma_{\geq e}(\mathcal{F})$ | $m \geq e$ olan bütün $H^0(P, \mathcal{F}(m))$'lerin toplamı, bir dereceli modül | @sec:sfin-graded |
| $\chi(X, \mathcal{F})$ | $\sum_i (-1)^ih^i(X, \mathcal{F})$ Euler karakteristiği | @sec:sfin-euler |
| $p_a(X)$ | $(-1)^n(\chi(X, \mathcal{O}_X) - 1)$ aritmetik cinsi, $n = \dim X$ | @sec:sfin-euler |
| $\operatorname{reg}\mathcal{F}$ | $\mathbb{P}^n_k$ üzerindeki bir demetin Castelnuovo-Mumford düzenliliği | @sec:sfin-regularity |
