---
title: "Özet"
source: content/T3-analytic-number-theory/05-primes-in-progressions/summary.md
source_hash: "dcb3f386"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $\sigma > 1$ için $L(s, \chi)$'nin logaritması $\frac{\chi(p)^k}{k p^{ks}}$'nin toplamıdır ve $k \ge 2$ olan terimlerin toplamı en çok $\frac12$'dir (@lem:anpr-log-l).
- $q$ modülündeki bütün $\chi \ne \chi_0$ için $L(1, \chi) \ne 0$ ise, $q$ ile aralarında asal olan her sınıf sonsuz sayıda asal içerir (@prop:anpr-reduction).
- Bütün $L(s, \chi)$'lerin çarpımı $s > 1$ için en az 1'dir, dolayısıyla karmaşık $\chi$ için $L(1, \chi) \ne 0$'dır (@prop:anpr-complex).
- Gerçek $\chi$ için $r(n) = \sum_{d \mid n} \chi(d)$ sayıları $\ge 0$'dır, karelerde ise $\ge 1$'dir (@lem:anpr-positive). Bu, etkin bir $c$ ile $L(1, \chi) \ge \frac{c}{\sqrt q \log q}$ verir (@thm:anpr-lower-bound), dolayısıyla her zaman $L(1, \chi) \ne 0$'dır (@thm:anpr-nonvanishing).
- $\frac{\log p}{p}$'nin bir sınıf üzerinden toplamı $\frac{\log x}{\varphi(q)} + O_q(1)$'dir (@thm:anpr-dirichlet) ve $\frac1p$'nin toplamının bir $B(q, a)$ sabiti vardır (@cor:anpr-mertens).
- $L(1 + it, \chi) \ne 0$'dır (@thm:anpr-line), dolayısıyla $q$ ile aralarında asal olan bütün sınıfların asallardaki payı limitte aynıdır (@thm:anpr-prime-number).
- Asalların kareleri yalnızca karelerin sınıflarındadır ve büyüklüğü $\frac{\sqrt x}{\log x}$'tir (@prop:anpr-squares).
- Legendre sembolleri nasıl verilirse verilsin, bu sembollere sahip asallar vardır (@prop:anpr-prescribed-symbols). Sonlu sayıda asal dışında bütün asalların modülünde kare olan bir sayı karedir (@cor:anpr-squares).
- Bir elek sınıfları sayar ve bütün lider değişimlerini bulur (@alg:anpr-class-count, @alg:anpr-race).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\pi(x; q, a)$, $\theta(x; q, a)$, $\psi(x; q, a)$ | $q$ modülündeki $a$ sınıfında asalların sayıları | @sec:anpr-opening |
| $r(n)$ | gerçek bir karakterin $n$'nin bölenleri üzerinden toplamı | @sec:anpr-real |
| $B(q, a)$ | $1/p$'nin bir sınıf üzerinden toplamındaki sabit | @sec:anpr-dirichlet |
| $\Pi(x; q, a)$ | bir sınıftaki asal kuvvetleri, $1/k$ ağırlıklarıyla | @sec:anpr-races |
| $N_q(a)$ | $a$'nın $q$ modülündeki kareköklerinin sayısı | @sec:anpr-races |
