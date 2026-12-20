---
title: Özet
source: content/A4-rings/09-pid-modules/summary.md
source_hash: "d58459b8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $R$ üzerinde iki matris, tersinir $P$ ve $Q$ ile $B = PAQ$ olduğunda denktir (@def:snf-equivalent). Denk matrisler izomorf modülleri sunar. $F[x]$ üzerindeki $xI - A$ karakteristik matrisi ile tam sayılardan oluşan bir matris, aynı teorinin iki durumudur.
- Bir esas ideal bölgesi üzerinde $R^n$'nin her alt modülü, rankı en çok $n$ olan serbest bir modüldür (@thm:snf-submodule-free) ve sonlu üreteçli her modülün, sütunları bağımsız olan bir sunum matrisi vardır (@prop:snf-presentation-exists). $\mathbb{Z}[x]$ üzerinde $(2, x)$ ideali serbest değildir (@pit:snf-not-pid).
- Bézout adımı, $a, b$ gibi iki elemanı, determinantı $1$ olan bir matrisle bir en büyük ortak bölen ve $0$ ile değiştirir (@lem:snf-bezout-step). Bununla, bir esas ideal bölgesi üzerindeki her matris, $d_1 \mid d_2 \mid \dots \mid d_r$ olacak biçimde $\operatorname{diag}(d_1, \dots, d_r, 0, \dots)$ köşegen matrisine denktir (@thm:snf-smith). $d_1 \cdots d_k$ çarpımları, $k \times k$ minörlerin $\Delta_k(A)$ en büyük ortak bölenleridir, bu yüzden biçim tersinir elemanlar farkıyla tektir (@prop:snf-minors). Bir Öklid bölgesi üzerinde kalanlı bölme bu biçimi hesaplar (@alg:snf-smith).
- $R^n$'nin bir $N$ alt modülünün uyumlu tabanları vardır: $R^n$'nin bir $e_1, \dots, e_n$ tabanı ve $d_1 \mid \dots \mid d_r$ öyle ki $d_1 e_1, \dots, d_r e_r$, $N$'nin bir tabanıdır (@prop:snf-stacked). O zaman $R^n / N \cong R/(d_1) \oplus \dots \oplus R/(d_r) \oplus R^{n - r}$ olur (@cor:snf-quotient-of-stacked).
- Yapı teoremi: bir esas ideal bölgesi üzerinde sonlu üreteçli bir modül, tersinir olmayan $d_1 \mid \dots \mid d_t$ ile $R^s \oplus R/(d_1) \oplus \dots \oplus R/(d_t)$ biçimindedir (@thm:snf-structure) ve ayrıca $R^s$ ile indirgenemez $p$ için $R/(p^e)$ devirli modüllerinin toplamı biçimindedir (@thm:snf-elementary). Burulma kısmının sıfırlayanı $(d_t)$'dir (@prop:snf-annihilator).
- Rank, değişmez çarpanlar ve elemanter bölenler $M$ tarafından belirlenir (@thm:snf-uniqueness). İspat, $R/(p)$ cismi üzerinde $p^{k-1}T / p^kT$ uzayının $c_k(p)$ boyutlarını sayar.
- Sonuçlar. Sonlu üreteçli burulmasız bir modül serbesttir (@cor:snf-torsion-free). Burulma kısmı, tümleyeni tek olmayacak biçimde ayrılır (@cor:snf-torsion-split). $M$'yi üretmek için gereken en az üreteç sayısı $s + t$'dir (@prop:snf-generators). $\mathbb{Z}/m \oplus \mathbb{Z}/n$ ise ancak ve ancak $\gcd(m, n) = 1$ ise devirlidir (@cor:snf-cyclic-test).
- $R = \mathbb{Z}$ için bölüm, A3'teki sonlu üreteçli değişmeli grupların yapısını verir (@cor:snf-abelian-groups). $\mathbb{Z}^2$ düzleminin $n$ indeksli $\sigma(n)$ alt grubu vardır (@prop:snf-sublattice-count).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $a \sim b$ | $a$ ve $b$ ilişkili elemanlardır | @sec:snf-smith |
| $\ell(a)$ | $a \neq 0$ elemanının katlılıklarıyla sayılan indirgenemez çarpanlarının sayısı | @sec:snf-smith |
| $\Delta_k(A)$ | $A$'nın $k \times k$ minörlerinin bir en büyük ortak böleni | @sec:snf-smith |
| $\operatorname{diag}(d_1, \dots, d_r)$ | elemanları $d_1, \dots, d_r$ olan köşegen matris | @sec:snf-smith |
| $M_{\mathrm{tors}}$ | $M$'nin burulma alt modülü | @sec:snf-uniqueness |
| $c_k(p)$ | $p^{k-1}T / p^k T$ uzayının $R/(p)$ üzerindeki boyutu | @sec:snf-uniqueness |
| $\sigma(n)$ | $n$'nin pozitif bölenlerinin toplamı | @sec:snf-abelian |
