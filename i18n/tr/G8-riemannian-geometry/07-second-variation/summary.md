---
title: "Özet"
source: content/G8-riemannian-geometry/07-second-variation/summary.md
source_hash: "b9b9153a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Hızı $\ell$ olan bir jeodezik için enerjinin ikinci varyasyonu $I(V, V) + \langle Z, \gamma' \rangle |_a^b$'dir. Uzunluk için, $\frac{1}{\ell}$ çarpanıyla, yalnızca $V^\perp$ sayılır (@thm:svar-second-variation). $V(a) = 0$ ve $V(b) = 0$ olan bir alan için $I(V, V) < 0$ ise $\gamma$'nın yakınında daha kısa eğriler vardır (@cor:svar-minimum).
- Eşlenik nokta yoksa Jacobi alanları, uçlarda verilen değerler için $I$'yı en küçük yapar (@lem:svar-index-lemma). İlk eşlenik noktadan sonra bir jeodezik yakındaki eğriler arasında en kısa değildir (@thm:svar-jacobi). Ondan önce en kısadır (@prop:svar-near).
- Bir jeodeziğin indeksi, içerideki eşlenik noktaların katlılıkla sayısıdır (@thm:svar-morse-index).
- Bir kesim noktası ya bir ilk eşlenik noktadır ya da iki en kısa jeodeziğin ucudur (@thm:svar-cut-characterization). $M \setminus \operatorname{Cut}(p)$ kümesi $\mathbb{R}^n$'ye difeomorftur ve $\operatorname{Cut}(p)$'nin ölçüsü $0$'dır (@thm:svar-cut-domain). Eşlenik olmayan bir en yakın kesim noktasına giden iki en kısa jeodezik karşı karşıya buluşur (@lem:svar-klingenberg).
- $M$ tam ve $\operatorname{Ric} \ge (n-1)k > 0$ ise $M$ kompakttır, $\operatorname{diam} M \le \pi/\sqrt{k}$'dir ve $\pi_1(M)$ sonludur (@thm:svar-bonnet-myers, @cor:svar-finite-group). Demek ki $S^1 \times S^{n-1}$ ve $T^n$'nin $\operatorname{Ric} > 0$ olan bir metriği yoktur.
- $M$ kompakt ve $K > 0$ olsun. $n$ çift sayı ve $M$ yönlendirilebilir ise $M$ basit bağlantılıdır. $n$ tek sayı ise $M$ yönlendirilebilirdir (@thm:svar-synge). $\dim A + \dim B \ge n$ olan kompakt ve tamamen jeodezik altmanifoldlar kesişir (@thm:svar-frankel).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $I(V, W)$ | bir jeodeziğin indeks formu | @sec:svar-second |
| $\mathcal{V}$ | $\gamma$ boyunca, uçlarda $0$ olan normal alanlar | @sec:svar-second |
| $i(\gamma)$ | bir jeodeziğin indeksi | @sec:svar-index |
| $c(\xi)$ | $\xi$ yönündeki kesim uzaklığı | @sec:svar-cut |
| $\operatorname{Cut}(p)$ | $p$'nin kesim noktaları kümesi | @sec:svar-cut |
| $\Omega_p$ | $T_pM$'de kesim noktaları kümesinin içindeki bölge | @sec:svar-cut |
| $\operatorname{diam} M$ | çap | @sec:svar-bonnet-myers |
