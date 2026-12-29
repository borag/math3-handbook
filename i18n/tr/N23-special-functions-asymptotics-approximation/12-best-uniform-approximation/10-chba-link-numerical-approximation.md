---
title: "Bağlantı: sayısal çalışmada yaklaşım"
source: content/N23-special-functions-asymptotics-approximation/12-best-uniform-approximation/10-chba-link-numerical-approximation.md
source_hash: "e8c2f7e2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sayısal analiz en iyi polinoma nadiren gerek duyar. İyi bir polinoma ve hatanın güvenilir bir tahminine gerek duyar. Bu bölümün alt sınırları, ucuz bir tahminin ne zaman gerçeğe yakın olduğunu gösterir.

## Katsayılar ve en iyi hata {#sec:chba-link-coefficients link=C1}

C1, $f = \sum_{k \ge 0} a_k T_k$ [[chebyshev-series|Chebyshev serileriyle]] (@def:bap-chebyshev-series) ve [[chebyshev-points|Chebyshev noktalarında]] interpolasyonla hesap yapar. $\eta_j = \cos \frac{j\pi}{N}$ noktalarında $N$. dereceden interpolasyon polinomu $\sum_{k=0}^N c_k T_k$'dir ve @eq:bap-coeff-sum bunun son katsayısını verir:
$$ c_N = \frac1N \Big( \tfrac12 f(\eta_0) - f(\eta_1) + f(\eta_2) - \dots + \tfrac12 (-1)^N f(\eta_N) \Big) . $$
$N = n + 1$ için bu, @eq:chba-chebyshev-bound içindeki toplamdır. Demek ki $n + 1$. dereceden interpolasyonun son katsayısı, $n$. dereceden en iyi hata için bir alt sınırdır:
$$ |c_{n+1}| \le E_n(f) . $$ {#eq:chba-link-last}

Serinin $a_k$ katsayıları iki yandan da sınır verir. $p$, $n$. dereceden en iyi polinom olsun. $T_{n+1}$'in $p$ içindeki katsayısı 0'dır, dolayısıyla
$$ |a_{n+1}| = \frac2\pi \Big| \int_0^\pi (f - p)(\cos \theta) \cos (n+1) \theta \, d\theta \Big| \le \frac2\pi \, E_n(f) \int_0^\pi |\cos (n+1) \theta| \, d\theta = \frac4\pi \, E_n(f) . $$
Öteki yandan, serinin ilk $n + 1$ terimi derecesi en çok $n$ olan bir polinomdur ve $|T_k| \le 1$'dir. $\sum |a_k|$ yakınsaksa
$$ \frac\pi4 \, |a_{n+1}| \le E_n(f) \le \sum_{k > n} |a_k| . $$ {#eq:chba-link-coefficients}
$f = e^x$ için sayılar şöyledir.

| $n$ | $\frac\pi4 \lvert a_{n+1} \rvert$ | $\lvert c_{n+1} \rvert$ | $E_n(e^x)$ | $\sum_{k > n} \lvert a_k \rvert$ |
| --- | --- | --- | --- | --- |
| 2 | $0.0348221$ | $0.0443369$ | $0.0450174$ | $0.0504024$ |
| 4 | $4.26413 \cdot 10^{-4}$ | $5.42926 \cdot 10^{-4}$ | $5.46668 \cdot 10^{-4}$ | $5.91313 \cdot 10^{-4}$ |
| 6 | $2.51205 \cdot 10^{-6}$ | $3.19844 \cdot 10^{-6}$ | $3.21088 \cdot 10^{-6}$ | $3.40926 \cdot 10^{-6}$ |
| 8 | $8.66826 \cdot 10^{-9}$ | $1.10368 \cdot 10^{-8}$ | $1.10643 \cdot 10^{-8}$ | $1.16134 \cdot 10^{-8}$ |

Katsayılar hızla küçülüyorsa, dışarıda bırakılan ilk katsayı neredeyse en iyi hatadır. Derece seçmek için alışılmış kural budur: bir $N$ için katsayıları hesaplayın, toleransın altına nerede düştüklerine bakın ve toplamı orada kesin. @eq:chba-link-coefficients gereğince aynı dereceden başka hiçbir polinom çok daha iyi değildir.

*Kuralın sınırları.* @eq:chba-link-last sınırı işe yaramayabilir. Çift bir fonksiyon için $n$ çift sayı ise $c_{n+1}$ sayısı 0'dır. $\frac{1}{1 + 25x^2}$ ve $n = 10$ için $E_{10} = E_{11}$ ve $|c_{12}| = 0.0364558$'i kullanmak gerekir; gerçek değer ise $0.0659229$'dur (@ex:chba-pole). Katsayılar yavaş küçülüyorsa, @eq:chba-link-coefficients eşitsizliğinin iki yanı birbirinden uzaktır. $|x|$ için, $n$ tek sayı ise, sol yanın büyüklüğü $n^{-2}$, sağ yanın büyüklüğü $n^{-1}$'dir.

C1'deki [[remez-algorithm|Remez algoritması]], @alg:chba-exchange algoritmasının bütün noktaları birden değiştiren biçimidir. @eq:chba-near-best içindeki $\Lambda$ sayısı, noktaların [[lebesgue-constant|Lebesgue sabitidir]] ve @prop:bap-near-best içinde onun için $\ln n$ gibi büyüyen bir sınır vardır. C1'deki [[minimax-approximation|minimax yaklaşımı]] bizim en iyi polinomumuzdur.

Sonraki hiçbir şey bu kısma bağlı değildir.

::: check chk:chba-link-numerical-approximation
1. $f = T_{n+1}$ olsun. @eq:chba-link-last ve @eq:chba-link-coefficients içindeki dört sayı nedir? $\frac\pi4$ çarpanı burada gerekli midir?
2. $f$'nin bütün katsayıları $\rho = 1.5$ ile $|a_k| \le 2 \rho^{-k}$'yı sağlıyor. $10^{-6}$'lık bir hata için hangi derece yeterlidir?
:::
