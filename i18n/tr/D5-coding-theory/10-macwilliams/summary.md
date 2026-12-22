---
title: "Özet"
source: content/D5-coding-theory/10-macwilliams/summary.md
source_hash: "705c6267"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $W_C(x, y) = \sum_i A_i x^{n-i} y^i$ ağırlık sayacı, her ağırlıktan kaç kod kelimesi olduğunu kaydeder. İkili bir doğrusal kod bir hatayı $W_C(1 - p, p) - (1 - p)^n$ olasılıkla gözden kaçırır.
- $\chi(u \cdot v)$'nin doğrusal bir kod üzerinden toplamı $v \in C^{\perp}$ için $|C|$, değilse 0'dır.
- MacWilliams özdeşliği: $W_{C^{\perp}}(x, y) = |C|^{-1} W_C(x + (q - 1)y, x - y)$. Katsayılarla, Krawtchouk polinomları kullanılarak, $A'_k = |C|^{-1} \sum_i A_i K_k(i)$.
- Bir MDS kodunun ağırlıkları yalnızca $n$, $k$ ve $q$'ya bağlıdır. Herhangi bir doğrusal kodun ilk $r$ kuvvet momenti yalnızca $|C|$'ye ve $A'_1, \dots, A'_r$'ye bağlıdır.
- Ağırlıkları 4'e bölünen ikili bir öz-dual kod için $8 \mid n$ ve $d \le 4\lfloor n/24 \rfloor + 4$'tür.
- Doğrusal programlama sınırı: $\beta_k \ge 0$ ile $\beta = 1 + \sum_{k \ge 1} \beta_k K_k$ ve $d \le i \le n$ için $\beta(i) \le 0$ ise $A_q(n, d) \le \beta(0)$'dır.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $A_i$, $A'_i$ | $C$'de ve $C^{\perp}$'te ağırlığı $i$ olan kelimelerin sayıları | @sec:macw-opening |
| $W_C(x, y)$ | $C$'nin ağırlık sayacı | @sec:macw-opening |
| $P_{\mathrm{ud}}(C, p)$ | saptanmayan bir hatanın olasılığı | @sec:macw-opening |
| $\chi_a$ | $\mathbb{F}_q$'nun $x \mapsto \omega^{\operatorname{Tr}(ax)}$ toplamsal karakteri | @sec:macw-characters |
| $K_k(X)$ | derecesi $k$ olan Krawtchouk polinomu | @sec:macw-krawtchouk |
| $L_t$ | $K_0 + \dots + K_t$ toplamı | @sec:macw-krawtchouk |
| $\varphi$, $\xi$ | Gleason teoremindeki iki polinom | @sec:macw-gleason |
