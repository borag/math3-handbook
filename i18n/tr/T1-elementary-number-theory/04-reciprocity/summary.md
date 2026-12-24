---
title: Özet
source: content/T1-elementary-number-theory/04-reciprocity/summary.md
source_hash: "31ad5a27"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Birbirinden farklı ve tek sayı olan $p$ ve $q$ asalları için $\left(\frac{p}{q}\right) \left(\frac{q}{p}\right) = (-1)^{\frac{p-1}{2} \cdot \frac{q-1}{2}}$ olur (@thm:rcp-reciprocity). $p \equiv q \equiv 3 \pmod 4$ olmadıkça iki sembol birbirine eşittir. $-1$ ve 2 için olan tamamlayıcı yasalarla birlikte bu yasa her Legendre sembolünü hesaplar. $a$'nın $p$ modülünde bir kare olup olmadığı yalnızca $p$'nin $4|a|$ modülündeki sınıfına bağlıdır.
- Eisenstein lemması, tek sayı olan $a$ için $\left(\frac{a}{p}\right)$ değerini $T = \sum_k \lfloor ka/p \rfloor$ olmak üzere $(-1)^T$ biçiminde yazar (@thm:rcp-eisenstein). $p$ ve $q$ için olan iki toplam, $\frac{p-1}{2} \cdot \frac{q-1}{2}$ noktalı bir dikdörtgenin köşegeninin altında ve üstünde kalan kafes noktalarını sayar (@prop:rcp-lattice-count). Bu da yasayı ispatlar.
- $g = \sum_a \left(\frac{a}{p}\right) \zeta^a$ Gauss toplamı için $g^2 = \left(\frac{-1}{p}\right) p$ olur (@thm:rcp-gauss-sum-square). $g$'nin $q$. kuvvetini, $q$ ve $\Phi_p$ modülünde polinomlarla iki yoldan hesaplamak ikinci bir ispat verir.
- Jacobi sembolü, Legendre sembolünü tek sayı olan pozitif modüllere genişletir (@def:rcp-jacobi). Aynı yasaya uyar (@thm:rcp-jacobi-reciprocity). Bu yüzden @alg:rcp-jacobi onu ve her Legendre sembolünü çarpanlara ayırmadan, Öklid algoritmasındakiyle hemen hemen aynı sayıda adımda hesaplar. Jacobi sembolünün 1 olması $a$'nın bir kare olduğunu göstermez (@pit:rcp-jacobi-not-square).
- Karşılıklılık, $n^2 + 1$, $n^2 - 2$ ve $n^2 + n + 1$ değerlerini hangi asalların böldüğüne karar verir (@prop:rcp-primes-n2-plus-1) ve Fermat sayıları için Pépin testini verir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\left(\frac{a}{n}\right)$ | $a$'nın, pozitif bir tek sayı olan $n$ modülündeki Jacobi sembolü; $n$'nin asal çarpanları üzerinden Legendre sembollerinin çarpımı | @sec:rcp-jacobi |
| $\Phi_p(x)$ | bir $p$ asalı için $1 + x + \dots + x^{p - 1}$ siklotomik polinomu; kökleri 1 dışındaki $p$. dereceden birim köklerdir | @sec:rcp-gauss-sums |
