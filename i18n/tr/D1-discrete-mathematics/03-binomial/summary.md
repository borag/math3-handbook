---
title: Özet
source: content/D1-discrete-mathematics/03-binomial/summary.md
source_hash: "36375f95"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Pascal kuralındaki $\binom{n}{k}$ binom katsayısı, $n$ elemanlı bir kümenin $k$ elemanlı alt kümelerinin sayısını verir (@thm:choose-counts-subsets). İspat bir eleman seçer ve bir alt kümenin bu elemanı içerip içermediğini sorar. Böylece $\binom{n}{k} = n!/(k!\,(n-k)!)$ olur ve $n$. satırın toplamı $2^n$'dir (@cor:bin-row-sum).
- Bir binom katsayısının üç okunuşu vardır: bir sayım, Pascal üçgeninin bir elemanı ve $(1+x)^n$ açılımında $x^k$'nin katsayısı (@prop:bin-expansion). Her okunuş bir ispat biçimi verir.
- Sayarak ispat, simetriyi (@prop:bin-symmetry), hokey sopası özdeşliğini $\sum_{j=k}^{n}\binom{j}{k} = \binom{n+1}{k+1}$ (@thm:hockey-stick) ve Vandermonde özdeşliğini $\sum_j \binom{m}{j}\binom{n}{k-j} = \binom{m+n}{k}$ (@thm:vandermonde) ispatlar. Kareler toplamı $\sum_j \binom{n}{j}^2 = \binom{2n}{n}$ bunun bir özel durumudur.
- $(1 + x)^n$ içinde $x$'in değerleri ve türevler, alterne toplamları (@prop:bin-partial-alternating) ve $\sum_k k\binom{n}{k} = n 2^{n-1}$ eşitliğini (@prop:bin-moments) verir. Bir satırın ağırlığı $n/2$ çevresinde, genişliği yaklaşık $\sqrt{n}$ olan bir pencerededir.
- Her satır ortasına kadar yükselir, sonra alçalır (@prop:bin-unimodal). Merkezî binom katsayısı $\binom{2n}{n}$ (@def:central-binomial), $4^n/(2n+1)$ ile $4^n$ arasındadır (@prop:central-binomial-bounds) ve yaklaşık $4^n/\sqrt{\pi n}$ değerindedir.
- Yansıma ilkesi, $A$'dan $B$'ye giden ve bir doğruya değen kafes yollarını, $A$'nın ayna görüntüsünden $B$'ye giden bütün yollarla eşler (@def:lattice-path, @thm:reflection-principle). Köşegenin altındaki yolları sayar (@cor:bin-paths-below) ve oy sayımı problemini çözer: $A$, $(a - b)/(a + b)$ olasılıkla önde kalır (@thm:ballot).
- Bir $p$ asalı modülünde $(1 + x)^p \equiv 1 + x^p$ olur (@prop:bin-prime-row). 2 modülünde üçgen, $2^j$ satırlık bloklar hâlinde tekrarlanır (@prop:pascal-mod-2) ve $n$. satırda tek sayı olan $2^{s(n)}$ eleman vardır (@cor:bin-odd-entries). Lucas teoremi, $\binom{n}{k}$ değerini $p$ modülünde, $n$ ve $k$'nin $p$ tabanındaki basamaklarından verir (@thm:lucas).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\binom{n}{k}$ | binom katsayısı; $n$ elemanlı bir kümenin $k$ elemanlı alt kümelerinin sayısı, $k < 0$ ya da $k > n$ olduğunda 0 | @sec:two-meanings |
| $\binom{2n}{n}$ | merkezî binom katsayısı | @sec:central-binomial |
| $a \equiv b \pmod{n}$ | $a$ ile $b$, $n$ modülünde denktir; polinomlar için katsayı katsayı | @sec:binomial-mod-p |
