---
title: "Özet"
source: content/D5-coding-theory/03-hamming-golay/summary.md
source_hash: "259c5a7e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Kelimelerinin etrafındaki $t$ yarıçaplı yuvarlar uzayı dolduruyorsa bir kod mükemmeldir. O zaman $M \, V_q(n, t) = q^n$ ve $d = 2t + 1$.
- $\operatorname{Ham}(r, q)$ kodunun, $\mathbb{F}_q^r$'nin orantılı vektörlerinin her sınıfı için bir sütunu vardır. $d = 3$ ile mükemmeldir ve sendrom, hatanın konumunu ve büyüklüğünü adlandırır.
- Genişletme $k$'yi korur ve $d$'si tek sayı olan bir ikili kod için $d + 1$ verir. $d \ge 2$ ile delme $k$'yi korur ve $d$'yi en çok 1 azaltır. Kısaltma $k$'yi en çok 1 azaltır ve $d$'yi korur ya da artırır.
- Simpleks kodu, Hamming kodunun dualidir. Sıfırdan farklı bütün kelimelerinin ağırlığı $q^{r-1}$'dir.
- $\mathcal{G}_{24}$ bir öz-dual $[24, 12, 8]$ kodu, $\mathcal{G}_{12}$ bir öz-dual $[12, 6, 6]_3$ kodudur. Bir konumda delindiklerinde $\mathcal{G}_{23}$ ve $\mathcal{G}_{11}$ mükemmel kodlarını verirler.
- Büyüklüğü bir asal kuvveti olan alfabeler üzerinde her mükemmel kod ya aşikârdır ya da parametreleri bir Hamming ya da bir Golay kodununkilerdir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\operatorname{Ham}(r, q)$ | $\mathbb{F}_q$ üzerinde fazlalığı $r$ olan Hamming kodu | @sec:hgol-hamming |
| $\widehat{C}$ | $C$'nin genişletilmiş kodu | @sec:hgol-modify |
| $\mathcal{G}_{24}$, $\mathcal{G}_{23}$ | genişletilmiş Golay kodu ve ikili Golay kodu | @sec:hgol-golay |
| $B$ | $\mathcal{G}_{24}$'ün kenarlı dolaşımlı matrisi | @sec:hgol-golay |
| $\mathcal{G}_{12}$, $\mathcal{G}_{11}$ | genişletilmiş üçlü Golay kodu ve üçlü Golay kodu | @sec:hgol-ternary |
| $S$ | $\mathcal{G}_{12}$'nin işaret matrisi | @sec:hgol-ternary |
