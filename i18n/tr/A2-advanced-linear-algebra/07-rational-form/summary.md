---
title: Özet
source: content/A2-advanced-linear-algebra/07-rational-form/summary.md
source_hash: "8739953c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $V$ üzerindeki bir $T$ operatörü, $p \cdot v = p(T)v$ kuralıyla $V$'yi $F[x]$ üzerinde bir $V_T$ modülü yapar (@def:rcf-module-of-operator). Alt modüller değişmez alt uzaylardır, modül dönüşümleri operatörlerle değişmeli olan doğrusal dönüşümlerdir ve bir $V_A \cong V_B$ izomorfizması bir benzerliktir (@prop:rcf-dictionary).
- $Z(v)$ devirli alt uzayının tabanı $v, Tv, \dots, T^{d-1}v$ olur; burada $d = \deg m_{T,v}$ alınır. Bu tabanda $T$'nin matrisi $C(m_{T,v})$ eşlik matrisidir (@thm:rcf-cyclic-companion). $C(p)$ matrisinin karakteristik polinomu ile minimal polinomu ikisi de $p$'dir.
- $F[x]$ üzerindeki satır ve sütun işlemleri, her kare polinom matrisini $d_1 \mid d_2 \mid \dots$ koşuluyla $\operatorname{diag}(d_1, \dots, d_n)$ Smith biçimine getirir. Burada $d_j = D_j / D_{j-1}$ olur ve $D_j$, $j \times j$ minörlerin EBOB'udur (@thm:rcf-smith-form).
- $A$'nın değişmez çarpanları, $xI - A$ matrisinin Smith biçimindeki sabit olmayan elemanlarıdır. Bunların çarpımı $\chi_A$'dır (@eq:rcf-product) ve benzer matrislerin değişmez çarpanları aynıdır (@prop:rcf-similar-same).
- Her $A$ matrisi, $d_1 \mid \dots \mid d_s$ koşuluyla $C(d_1) \oplus \dots \oplus C(d_s)$ biçimindeki tek bir matrise benzerdir. Bu matris $A$'nın rasyonel kanonik biçimidir ve $m_A = d_s$ olur (@thm:rcf-rational-form).
- İki matris, ancak ve ancak $F[x]$ üzerinde $xI - A \approx xI - B$ ise benzerdir; bu da ancak ve ancak değişmez çarpanları aynı ise geçerlidir (@thm:rcf-similarity). Bir operatör, ancak ve ancak $m_T = \chi_T$ ise devirlidir (@cor:rcf-cyclic-test).
- Elemanter bölenler, çarpanlarına ayrılmış değişmez çarpanlardaki $q^e$ asal kuvvetleridir. Her matris, bunların eşlik matrislerinin toplamına benzerdir (@thm:rcf-elementary-form). $\chi_A$ parçalandığında bu toplam Jordan biçimidir (@cor:rcf-jordan-again).
- Cisim büyüdüğünde değişmez çarpanlar değişmez. Bu yüzden $F$ üzerindeki iki matris daha büyük bir $K$ cismi üzerinde benzerse $F$ üzerinde de benzerdir (@thm:rcf-field-independent).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $V_T$ | bir $T$ operatörünün $F[x]$ üzerindeki modülü | @sec:rcf-module |
| $Z(v)$ | bir $v$ vektörünün $T$ altındaki devirli alt uzayı | @sec:rcf-cyclic |
| $C(p)$ | monik bir $p$ polinomunun eşlik matrisi | @sec:rcf-cyclic |
