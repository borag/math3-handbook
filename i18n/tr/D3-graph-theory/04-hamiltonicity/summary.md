---
title: Özet
source: content/D3-graph-theory/04-hamiltonicity/summary.md
source_hash: "3bb4bf5e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Hamilton yolu her köşeden geçer. Bir çizge, Hamilton yolu varsa izlenebilir, Hamilton döngüsü varsa bir Hamilton çizgesidir. Bir $G$ çizgesi ancak ve ancak $G \vee K_1$ bir Hamilton çizgesi ise izlenebilirdir.
- Kesişme lemması, uçlarının derece toplamı en az $n$ olan bir Hamilton yolunu bir döngüye kapatır. Bu lemma Ore teoremini ve kapanışı verir: $G$ ancak ve ancak $\operatorname{cl}(G)$ bir Hamilton çizgesi ise bir Hamilton çizgesidir.
- Sıralanmış derecelere ilişkin Chvátal koşulu, $d_i \le i \implies d_{n-i} \ge n - i$ ($i < n/2$ için), kapanışı tam çizge yapar. Pósa, Ore ve Dirac koşulları bunun özel durumlarıdır.
- $\kappa(G) \ge \alpha(G)$ ise $G$ bir Hamilton çizgesidir; ispat en uzun bir döngü ve bir yelpaze kullanır. $\kappa(G) \ge \alpha(G) - 1$ ise $G$ izlenebilirdir.
- Bir Hamilton çizgesi 1-dayanıklıdır. Petersen çizgesi $4/3$-dayanıklıdır ve Hamilton çizgesi değildir. Dayanıklılığı $9/4$'e yakın olan çizgeler de Hamilton çizgesi olmak zorunda değildir.
- Hamilton döngüsü olmadığını göstermek için iki parçalı bir çizgenin parçalarını sayın, durumları inceleyin ya da bir düzlem çizgesine Grinberg formülünü, $\sum (k - 2)(f'_k - f''_k) = 0$, uygulayın.
- Problem NP-tamdır. Alt kümeler üzerinde dinamik program problemi $2^n n^2$ sürede çözer, Pósa'nın döndürmeleri ise yoğun rastgele çizgelerde döngüleri hızla bulur.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\operatorname{cl}(G)$ | $G$ çizgesinin kapanışı | @sec:ham-closure |
| $t(G)$ | $G$ çizgesinin dayanıklılığı | @sec:ham-toughness |
