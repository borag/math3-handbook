---
title: "Özet"
source: content/D4-probabilistic-method/03-second-moment/summary.md
source_hash: "7c9e4bba"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $X \ge 0$ ve $\operatorname{Var} X = o((\mathbb{E} X)^2)$ ise $\mathbb{P}(X = 0) \le \operatorname{Var} X / (\mathbb{E} X)^2 \to 0$ olur ve olasılıkta $X / \mathbb{E} X \to 1$ olur. Olayların bir sayımı için $\operatorname{Var} X \le \mu + \Delta$'dır.
- Paley-Zygmund eşitsizliği $\mathbb{P}(X > \theta \, \mathbb{E} X) \ge (1 - \theta)^2 (\mathbb{E} X)^2 / \mathbb{E}[X^2]$, varyans beklenen değerin karesi mertebesinde olduğunda işler. Rastgele bir permütasyonun sabit noktaları için $\mathbb{P}(F \ge 1) \ge 1/2$ verir.
- Her $g(N) \to \infty$ için, hemen hemen bütün $n \le N$ için farklı asal çarpanların sayısı $\omega(n)$ ile $\ln \ln N$ arasındaki fark en çok $g(N) \sqrt{\ln \ln N}$'dir (Hardy ve Ramanujan, Turán'ın ispatıyla). Erdős ve Kac bir normal dağılım yasası ispatladı.
- $[n]$ içinde, alt küme toplamları farklı $k$ tam sayılı bir küme için $n \ge (2^{k + 1} - 3)/(3 \sqrt{3k})$'dir; bu, rastgele bir alt küme toplamı için Chebyshev eşitsizliğinden çıkar.
- $G(n, p)$ içinde bir $K_4$ kopyasının eşiği $n^{-2/3}$'tür.
- $G(n, 1/2)$'nin klik sayısı yüksek olasılıkla ardışık iki değerden birini alır: ya $k_0 - 1$ ve $k_0$ ya da $k_0$ ve $k_0 + 1$. Burada $k_0 = 2 \log_2 n - 2 \log_2 \log_2 n + O(1)$'dir ve $n$'lerin çoğu için klik sayısı yüksek olasılıkla $k_0$'dır.
- Sarkan bir ayrıtı olan $K_4$ ve $p = n^{-a}$, $2/3 < a < 5/7$ için kopyaların beklenen sayısı sonsuza ıraksar, ama yüksek olasılıkla hiç kopya yoktur.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $i \sim j$ | $i$ ve $j$ indisleri bağımlı olaylar verebilir | @sec:smm-opening |
| $\mu$ | $A_i$ olaylarının olasılıklarının toplamı, yani sayımlarının beklenen değeri | @sec:smm-opening |
| $\Delta$ | $i \sim j$ olan sıralı ikililer üzerinden $\mathbb{P}(A_i \cap A_j)$ toplamı | @sec:smm-opening |
| $\Omega(n)$ | $n$'nin katlılıklarıyla sayılan asal çarpanlarının sayısı | @sec:smm-hardy-ramanujan |
| $X_H$ | bir $H$ çizgesinin $G(n, p)$ içindeki kopyalarının sayısı | @sec:smm-k4 |
| $a_H$ | bir $H$ çizgesinin otomorfizmalarının sayısı | @sec:smm-k4 |
| $X_k$ | $G(n, 1/2)$ içindeki $k$ büyüklüğündeki kliklerin sayısı | @sec:smm-clique |
| $f(k)$ | $G(n, 1/2)$ içindeki $k$ büyüklüğündeki kliklerin beklenen sayısı | @sec:smm-clique |
| $k_0$ | $f(k)$ değeri en az 1 olan en büyük $k$ | @sec:smm-clique |
| $\omega(G)$ | bir $G$ çizgesinin klik sayısı | @sec:smm-clique |
