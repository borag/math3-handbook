---
title: "Özet"
source: content/D4-probabilistic-method/09-janson/summary.md
source_hash: "c812647d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $R$ sonlu bir kümenin rastgele bir alt kümesi, $A_i$, $B_i \subseteq R$ olayı, $\mu$ beklenen değer ve $\Delta$ bağımlı sıralı ikililer üzerinden alınan toplam olsun. O zaman $\prod_i (1 - \mathbb{P}(A_i)) \le \mathbb{P}(\text{hiçbir } A_i \text{ gerçekleşmez}) \le e^{-\mu + \Delta/2}$ olur. Alt sınır Harris eşitsizliği, üst sınır Janson eşitsizliğidir.
- $\Delta \ge \mu > 0$ ise genişletilmiş biçim $\mathbb{P}(\text{hiçbir } A_i \text{ gerçekleşmez}) \le e^{-\mu^2/(2\Delta)}$ verir. İki biçim birlikte, bütün $\mu > 0$ için $\exp(-\frac12 \min(\mu, \mu^2/\Delta))$ verir.
- $G(n, p)$'nin hiç üçgen içermemesi olasılığı, $p n^{1/2} \to 0$ ve $p > 0$ olduğunda $e^{-(1 + o(1))\mu}$, $3(n - 3)p^2 \ge 1$ olduğunda ise en çok $e^{-n^2 p/36}$'dır.
- Brun kalburu $\mathbb{P}(X = 0)$'ı $S_r = \mathbb{E}\binom{X}{r}$'nin alterne kısmi toplamlarıyla sınırlar. Her $r$ için $S_r \to \lambda^r/r!$ ise $X$ dağılımda, beklenen değeri $\lambda$ olan Poisson dağılımına yakınsar. Bu, kesin dengeli bir çizgenin eşiğindeki kopyaları ve $G(n, (\ln n + c)/n)$'nin yalıtılmış köşeleri için Poisson limitlerini verir.
- Bütün büyük $n$'ler için $\mathbb{P}(\omega(G(n, 1/2)) < k_0 - 3) \le \exp(-n^2/(6(2\log_2 n + 1)^8))$'dir. Bölüm 3'ün ikinci momenti, yalnızca $n$'nin bir kuvveti gibi azalan bir sınır verir.
- Bollobás teoremi: yüksek olasılıkla $\chi(G(n, 1/2)) = (1 + o(1))\, n/(2\log_2 n)$'dir. Üst sınır, alt kuyruk ve birleşim sınırıyla, $n/\log_2^2 n$ köşeli her kümeden büyüklüğü $2\log_2 n$'ye yakın bir bağımsız küme çıkarır.
- $[n]$'nin $p$ yoğunluklu rastgele bir alt kümesi, $p \le 1/(3\sqrt{n})$ için $e^{-\Theta(p^3 n^2)}$, $1/(3\sqrt{n}) \le p \le 1/2$ için $e^{-\Theta(np)}$ olasılıkla $3$ terimli hiçbir dizi içermez.
- Janson eşitsizliği bir sayımın alt kuyruğunu sınırlar. Üçgen sayısının üst kuyruğu farklı davranır. $0 < a < 1$ olan $p = n^{-a}$ için, üssünün $n^2 p^2 \ln n$ mertebesi 2012'de bulundu.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $i \sim j$ | $i \ne j$ olmak üzere $B_i$ ve $B_j$ kümelerinin kesişimi boş değildir | @sec:jsn-opening |
| $\mu$ | $A_i$ olaylarının olasılıklarının toplamı | @sec:jsn-opening |
| $\Delta$ | $i \sim j$ olan sıralı ikililer üzerinden $\mathbb{P}(A_i \cap A_j)$ toplamı | @sec:jsn-opening |
| $S_r$ | $X$'in $r$'li binom katsayısının beklenen değeri | @sec:jsn-poisson |
| $\omega(G)$ | bir $G$ çizgesinin klik sayısı | @sec:jsn-clique |
| $\alpha(G)$ | bir $G$ çizgesinin bağımsızlık sayısı | @sec:jsn-clique |
| $\chi(G)$ | bir $G$ çizgesinin kromatik sayısı | @sec:jsn-chromatic |
