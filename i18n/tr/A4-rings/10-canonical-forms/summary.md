---
title: Özet
source: content/A4-rings/10-canonical-forms/summary.md
source_hash: "a6f3b9c0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Sonlu boyutlu bir $V$ uzayı üzerindeki bir $T$ operatörü, $V$'yi $F[x]$ üzerinde sonlu üreteçli bir burulma modülü olan $V_T$ yapar (@def:canf-module-of-operator). Alt modülleri $T$-değişmez alt uzaylardır, devirli alt modülleri devirli alt uzaylardır ve sıfırlayanı $(m_T)$'dir (@prop:canf-submodules-invariant, @prop:canf-annihilator-minpoly).
- Her cisim için, birinci dönüşümü $xI - A$ olan $0 \to F[x]^n \to F[x]^n \to V_A \to 0$ dizisi tamdır, bu yüzden $xI - A$ matrisi $V_A$ modülünü sunar (@thm:canf-presentation).
- $xI - A$ matrisinin Smith normal biçimi $\operatorname{diag}(1, \dots, 1, d_1, \dots, d_s)$'dir. Yapı teoremi $V_A \cong \bigoplus F[x]/(d_i)$ sonucunu verir ve her toplam terimindeki $1, x, \dots$ tabanı, tek olan $C(d_1) \oplus \dots \oplus C(d_s)$ rasyonel kanonik biçimini verir (@thm:canf-rational, @alg:canf-rational).
- $A$ ile $B$ ancak ve ancak $V_A \cong V_B$ ise benzerdir; bu da ancak ve ancak $xI - A$ ile $xI - B$ matrislerinin Smith normal biçimleri aynı ise doğrudur. Değişmez çarpanlar benzerlik değişmezlerinin tam bir listesidir ve cisim büyütüldüğünde aynı kalırlar (@thm:canf-similarity, @prop:canf-field-extension).
- $\chi_A$ doğrusal çarpanlara ayrıldığında her $(x - \lambda)^e$ elemanter böleni bir $J_e(\lambda)$ Jordan bloğu verir; Jordan biçimi vardır ve tektir (@thm:canf-jordan). $\lambda$ için boyutu en az $k$ olan blokların sayısı $\operatorname{rank}(A - \lambda I)^{k-1} - \operatorname{rank}(A - \lambda I)^k$'dir (@prop:canf-block-count, @alg:canf-jordan).
- $\chi_A = d_1 \cdots d_s$ ve $m_A = d_s$'dir, bu yüzden $\chi_A(A) = 0$ olur (@thm:canf-cayley-hamilton). $m_A \mid \chi_A \mid m_A^{\,s}$ olur (@cor:canf-char-min) ve $A$ ancak ve ancak $m_A$ birbirinden farklı doğrusal çarpanların çarpımı ise köşegenleştirilebilirdir (@prop:canf-diagonalizable).
- $\mathbb{Z}$ üzerindeki ve $F[x]$ üzerindeki yapı teoremi tek bir teoremdir. Asallar indirgenemez polinomlara, devirli gruplar eşlik matrislerine, mertebe $\chi_T$'ye, üs $m_T$'ye karşılık gelir; mertebesi $p^n$ olan gruplar da $n \times n$ nilpotent matrislere karşılık gelir (@sec:canf-dictionary).
- $q$ elemanlı bir cisim üzerinde $2 \times 2$ matrislerin $q^2 + q$ benzerlik sınıfı vardır ve $\mathrm{GL}_2$ grubunun $q^2 - 1$ eşlenik sınıfı vardır (@prop:canf-classes-gl2).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $V_T$ | bir $T$ operatörünün $F[x]$ üzerindeki modülü | @sec:canf-module |
| $m_T$ | $T$'nin minimal polinomu, $V_T$'nin sıfırlayanının üreteci | @sec:canf-module |
| $\chi_A$ | karakteristik polinom $\det(xI - A)$, değişmez çarpanların çarpımı | @sec:canf-cayley-hamilton |
| $J_k(\lambda)$ | $\lambda$ özdeğerli, boyutu $k$ olan Jordan bloğu | @sec:canf-jordan |
| $\mathrm{GL}_n(F)$ | $F$ üzerindeki tersinir $n \times n$ matrislerin grubu | @sec:canf-finite-fields |
