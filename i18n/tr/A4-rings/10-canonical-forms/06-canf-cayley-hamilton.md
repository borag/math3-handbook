---
title: Cayley-Hamilton ve minimal polinom
source: content/A4-rings/10-canonical-forms/06-canf-cayley-hamilton.md
source_hash: "bd6e6eec"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

A2, Bölüm 5'teki iki polinom değişmez çarpanlardan okunur. Karakteristik polinom değişmez çarpanların çarpımıdır, minimal polinom ise sonuncusudur. Cayley-Hamilton teoremi bundan hemen çıkar.

::: theorem thm:canf-cayley-hamilton (Değişmez çarpanlardan Cayley-Hamilton)
$A$, $F$ cismi üzerinde bir $n \times n$ matris olsun ve değişmez çarpanları $d_1 \mid \dots \mid d_s$ olsun. O zaman

1. $\chi_A = d_1 d_2 \cdots d_s$;
2. $m_A = d_s$;
3. $\chi_A(A) = 0$.
:::

::: proof
1. $P$ ve $Q$, $F[x]$ üzerinde tersinir olmak üzere $P(xI - A)Q = \operatorname{diag}(1, \dots, 1, d_1, \dots, d_s)$ olsun. $P$ ve $Q$'nun determinantları $F[x]$'in tersinir elemanlarıdır, yani sıfırdan farklı sabitlerdir. Böylece $\chi_A = \det(xI - A)$, $d_1 \cdots d_s$ çarpımının sıfırdan farklı bir sabit katıdır. İki polinom da moniktir, bu yüzden sabit $1$'dir.

2. @prop:canf-annihilator-minpoly gereğince $\operatorname{Ann}(V_A) = (m_A)$ olur. @thm:canf-rational gereğince $V_A$, değişmez çarpanları $d_1, \dots, d_s$ olan bir burulma modülüdür, bu yüzden @prop:snf-annihilator gereğince $\operatorname{Ann}(V_A) = (d_s)$ olur. Bir idealin iki monik üreteci eşittir, dolayısıyla $m_A = d_s$.

3. Madde 1 ve 2'den $m_A$, $\chi_A$'yı böler. $m_A(A) = 0$ olduğundan $\chi_A(A) = 0$ olur.
:::

Bu, A2'nin Cayley-Hamilton teoremidir (@thm:minp-cayley-hamilton). İspat, matrislerden oluşan bir matrisin determinantını kullanmaz ve üçgen biçime de başvurmaz. Yapı teoremini ve $\det(xI - A)$ ifadesinin Smith normal biçiminin köşegeninin çarpımı olduğunu kullanır. @prop:snf-annihilator ayrıca sıfırlayanı $(d_s)$ olan bir eleman verir, yani bir $v$ vektörü için $m_{A,v} = m_A$ olur. Bu, @exr:rcf-max-vector içindeki vektördür.

Değişmez çarpanlar iki polinomdan fazlasını verir. Her $d_i$, $d_s$'yi böler ve $d_1$ tersinir eleman değildir.

::: corollary cor:canf-char-min (Karakteristik ve minimal polinom)
$A$, $F$ üzerinde $s$ değişmez çarpanlı bir $n \times n$ matris olsun. O zaman
$$ m_A \mid \chi_A \mid m_A^{\,s}, \qquad s \leq n . $$
Dolayısıyla $\chi_A$ ile $m_A$'nın indirgenemez çarpanları aynıdır ve ancak ve ancak $s = 1$, yani $V_A$ devirli ise $\chi_A = m_A$ olur.
:::

::: proof
$m_A = d_s$, $\chi_A = d_1 \cdots d_s$ çarpımının bir çarpanıdır. Her $d_i$, $d_s$'yi böler, bu yüzden çarpım $d_s^{\,s}$'yi böler. Her $d_i$'nin derecesi en az $1$'dir ve dereceler toplamı $n$'dir, bu yüzden $s \leq n$ olur. $\chi_A$'nın bir indirgenemez çarpanı $m_A^{\,s}$'yi böler, dolayısıyla $m_A$'yı böler. Son olarak ancak ve ancak $d_1 \cdots d_{s-1} = 1$, yani $s = 1$ ise $\chi_A = m_A$ olur. @thm:canf-rational gereğince $s = 1$, $V_A \cong F[x]/(d_1)$ demektir, bu da devirli bir modüldür.
:::

Son iddia, A2'nin devirlilik testidir (@cor:rcf-cyclic-test). $A$'nın elemanter bölenleri, $A$'nın ne zaman köşegenleştirilebilir olduğunu da gösterir.

::: proposition prop:canf-diagonalizable (Köşegenleştirilebilir matrisler)
$F$ üzerinde $n \times n$ bir $A$ matrisi, ancak ve ancak $m_A$, $\lambda \in F$ olmak üzere birbirinden farklı $x - \lambda$ çarpanlarının çarpımı ise $F$ üzerinde köşegenleştirilebilirdir.
:::

::: proof
$A$, $\operatorname{diag}(\lambda_1, \dots, \lambda_n)$ matrisine benzer olsun. O zaman $V_A \cong \bigoplus_i F[x]/(x - \lambda_i)$ olur, dolayısıyla $A$'nın elemanter bölenleri $x - \lambda_i$ polinomlarıdır (@thm:snf-uniqueness). @thm:snf-elementary teoreminin 2. maddesi gereğince $d_s$ içinde $x - \lambda$'nın üssü, $x - \lambda$'nın kuvvetleri olan elemanter bölenlerin üsleri arasındaki en büyüğüdür. Böylece $m_A = d_s$ içindeki her üs $1$'dir.

Tersine, $m_A = (x - \lambda_1) \cdots (x - \lambda_k)$ olsun ve $\lambda_j$ değerleri farklı olsun. Her elemanter bölen, bir $d_i$'nin indirgenemez çarpanının bir kuvvetidir ve $d_i \mid m_A$ olur. Bu yüzden her elemanter bölen, bir $x - \lambda_j$ polinomunun birinci kuvvetidir. @thm:snf-elementary gereğince $V_A$, her biri $1$ boyutlu ve $x$'in $\lambda_j$ olarak etki ettiği $F[x]/(x - \lambda_j)$ modüllerinin direkt toplamıdır. Her toplam teriminden alınan bir taban vektörü, özvektörlerden oluşan bir taban verir.
:::

Bu, A2'nin @thm:minp-diagonalizable teoremidir; artık elemanter bölenlerin bir başka okumasıdır. Jordan biçimi diliyle, $A$ ancak ve ancak $\chi_A$ doğrusal çarpanlara ayrılıyorsa ve her Jordan bloğunun boyutu $1$ ise köşegenleştirilebilirdir.

::: example ex:canf-cayley-hamilton (Polinomları okumak)
1. @ex:canf-rational içindeki $B$ matrisinin değişmez çarpanları $x - 1$ ve $(x - 1)(x^2 + 1)$'dir. Böylece $\chi_B = (x - 1)^2 (x^2 + 1)$ ve $m_B = (x - 1)(x^2 + 1)$ olur. $\mathbb{Q}$ ve $\mathbb{R}$ üzerinde $m_B$'nin $x^2 + 1$ indirgenemez çarpanı vardır, bu yüzden $B$ köşegenleştirilebilir değildir. $\mathbb{C}$ üzerinde $m_B = (x - 1)(x - i)(x + i)$ polinomunun kökleri birbirinden farklıdır, bu yüzden $B$ orada köşegenleştirilebilirdir.
2. @ex:canf-module içindeki $A$ matrisinin tek bir değişmez çarpanı vardır: $(x - 1)^2(x - 2)$. Böylece $\chi_A = m_A$ olur ve $e_3$'ün gösterdiği gibi $V_A$ devirlidir. $(x - 1)^2$ çarpanı yüzünden $A$ hiçbir cisim üzerinde köşegenleştirilebilir değildir.
3. @ex:canf-ranks içindeki matriste $s = 2$ ve $\chi = (x - 2)^3(x + 1)$ olur, bu da $m^2 = (x - 2)^4(x + 1)^2$ polinomunu böler.
:::

::: check chk:canf-cayley-hamilton
1. $6 \times 6$ bir $A$ matrisi için $m_A = (x - 1)^2$ olsun. Değişmez çarpanların olası listelerini yazın.
2. $3 \times 3$ bir matris için $\chi_A = x^3$ ve $m_A = x^3 - x$ olabilir mi?
3. @prop:canf-diagonalizable ile $A^2 = A$ olan bir matrisin köşegenleştirilebilir olduğunu gösterin.
:::
