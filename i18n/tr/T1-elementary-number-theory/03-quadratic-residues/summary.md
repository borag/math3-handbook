---
title: Özet
source: content/T1-elementary-number-theory/03-quadratic-residues/summary.md
source_hash: "057d795c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Tek sayı olan bir $p$ asalı modülünde bir $a$ tersinir elemanı, $x^2 \equiv a$ denkliğinin çözümü varsa karesel kalan, yoksa kalan olmayandır. Tersinir elemanların tam olarak yarısı kalandır (@prop:qres-half): bir ilkel kökün çift kuvvetleri.
- Legendre sembolü $\left(\frac{a}{p}\right)$, $1$, $-1$ ya da $0$'dır. Euler ölçütü $\left(\frac{a}{p}\right) \equiv a^{(p-1)/2} \pmod p$ verir (@thm:qres-euler-criterion); bu yüzden sembol yaklaşık $2 \log_2 p$ çarpmaya mal olur (@alg:qres-legendre) ve $\left(\frac{ab}{p}\right) = \left(\frac{a}{p}\right)\left(\frac{b}{p}\right)$ olur (@prop:qres-multiplicative).
- $-1$ ancak ve ancak $p \equiv 1 \pmod 4$ ise, 2 ise ancak ve ancak $p \equiv \pm 1 \pmod 8$ ise kalandır (@thm:qres-supplements). Gauss lemması sembolü, katların bir sayımından $(-1)^{\mu}$ olarak verir (@thm:qres-gauss-lemma). Sonsuz sayıda $p \equiv 1 \pmod 4$ asalı vardır (@prop:qres-primes-4k1).
- $p \equiv 3 \pmod 4$ için $a^{(p+1)/4}$, $a$'nın bir kareköküdür. Tonelli-Shanks algoritması, bir kalan olmayan verildiğinde, tek sayı olan her asal modülünde karekökleri yaklaşık $(\log_2 p)^2$ çarpmayla bulur (@thm:qres-tonelli-shanks).
- Tam kareye tamamlama $ax^2 + bx + c \equiv 0$ denkliğini çözer; çözüm sayısı $1 + \left(\frac{D}{p}\right)$'dir. Kökler $p^k$ modülüne yükselir; $d$ tek sayı ise bu sayı $k \geq 3$ için $2^k$ modülünde ancak ve ancak $d \equiv 1 \pmod 8$ ise bir karedir (@prop:qres-mod-2k). $n$ modülündeki kök sayısı, asal kuvvetleri üzerinden bir çarpımdır (@prop:qres-mod-n-count).
- $p \nmid a$ için $\sum_x \left(\frac{x^2 + a}{p}\right) = -1$ olur (@prop:qres-quadratic-sum), bu yüzden $x^2 + y^2 \equiv a$ denkliğinin $p - \left(\frac{-1}{p}\right)$ çözümü vardır (@prop:qres-circle-count). En küçük kalan olmayan, $\sqrt p + 1$'den küçük bir asaldır (@prop:qres-least-nonresidue).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\left(\frac{a}{p}\right)$ | $a$'nın tek sayı olan bir $p$ asalı modülündeki Legendre sembolü: kalan için 1, kalan olmayan için $-1$, $p$, $a$'yı bölüyorsa 0 | @sec:qres-euler |
