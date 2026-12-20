---
title: Rasyonel ve Jordan biçimleri elle bulmak
source: content/A6-modules/04-pid-modules-at-work/05-pidm-canonical.md
source_hash: "d186614f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarif

$A$, bir $F$ cismi üzerinde $n \times n$ boyutlu bir matris olsun. @thm:canf-presentation gereğince $xI - A$ matrisi, $x$'in $A$ gibi etki ettiği $V_A$ modülünü $F[x]$ üzerinde sunar. Bu yüzden $xI - A$ matrisinin $F[x]$ üzerindeki Smith normal biçimi her şeyi verir:

1. derecesi en az $1$ olan monik köşegen elemanları değişmez çarpanlar $d_1 \mid \dots \mid d_s$'dir ve $A$, $C(d_1) \oplus \dots \oplus C(d_s)$ matrisine benzerdir (@thm:canf-rational);
2. $d_i$ polinomlarının çarpanlarına ayrılışındaki $(x - \lambda)^e$ asal kuvvetleri elemanter bölenlerdir. Bunların hepsi bu biçimdeyse $A$, $J_e(\lambda)$ Jordan bloklarının toplamına benzerdir (@thm:canf-jordan);
3. iki matris, ancak ve ancak $xI - A$ ve $xI - B$ matrislerinin Smith normal biçimi aynıysa benzerdir (@thm:canf-similarity).

$d_1 \cdots d_s$ çarpımı karakteristik polinom $\chi_A$'dır ve $d_s$ minimal polinomdur. Jordan biçimini kontrol etmek için şunu kullanın: $e \geq k$ olan $J_e(\lambda)$ bloklarının sayısı $\operatorname{rank}(A - \lambda I)^{k-1} - \operatorname{rank}(A - \lambda I)^k$ değerine eşittir (@prop:canf-block-count). @fig:pidm-jordan köşegenden bloklara geçişi gösterir.

::: figure fig:pidm-jordan {fig=a6-pidm-jordan width=0.95}
$xI - C$ matrisinin Smith normal biçiminden $C$ matrisinin Jordan biçimine geçiş. Solda: $1, 1, x - 1, (x - 1)^2(x + 1)$ köşegeni. Ortada: özdeğere göre sıralanmış $x - 1$, $(x - 1)^2$ ve $x + 1$ elemanter bölenleri. Sağda: her elemanter bölen için bir blok içeren $J_1(1) \oplus J_2(1) \oplus J_1(-1)$ Jordan biçimi.
:::

## Üç boyutlu bir matris

::: example ex:pidm-canonical-three (Tek özdeğer, iki blok)
Şu matrisleri alın:
$$ B = \begin{pmatrix} 3 & 1 & -1 \\ 0 & 2 & 0 \\ 1 & 1 & 1 \end{pmatrix}, \qquad xI - B = \begin{pmatrix} x - 3 & -1 & 1 \\ 0 & x - 2 & 0 \\ -1 & -1 & x - 1 \end{pmatrix} . $$
$(1, 2)$ konumundaki $-1$ elemanı tersinirdir. Onu köşeye getirmek için $C_1$ ile $C_2$'yi değiştirin, sonra sütununu $R_2 + (x - 2)R_1$ ve $R_3 - R_1$ ile, satırını da $C_2 + (x - 3)C_1$ ve $C_3 + C_1$ ile temizleyin:
$$ \begin{pmatrix} -1 & x - 3 & 1 \\ x - 2 & 0 & 0 \\ -1 & -1 & x - 1 \end{pmatrix} \to \begin{pmatrix} -1 & 0 & 0 \\ 0 & (x - 2)(x - 3) & x - 2 \\ 0 & -(x - 2) & x - 2 \end{pmatrix} . $$
Geriye kalan blok, $M = \begin{pmatrix} x - 3 & 1 \\ -1 & 1 \end{pmatrix}$ olmak üzere $(x - 2)M$ biçimindedir. $M$ matrisinin $1$ elemanı tersinirdir ve $\det M = (x - 3) + 1 = x - 2$ olur. Bu yüzden Smith normal biçimi $\operatorname{diag}(1, x - 2)$'dir ve $M$ üzerindeki işlemler $(x - 2)M$ üzerindeki işlemlerdir. $R_1$'in işaretini değiştirince $xI - B$ matrisinin Smith normal biçimi şöyle olur:
$$ \operatorname{diag}\bigl(1, \ x - 2, \ (x - 2)^2\bigr) . $$
Demek ki $B$ matrisinin değişmez çarpanları $x - 2$ ve $(x - 2)^2$'dir; $\chi_B = (x - 2)^3$ ve $m_B = (x - 2)^2$ olur. Rasyonel biçimi $C(x - 2) \oplus C(x^2 - 4x + 4)$, Jordan biçimi $J_1(2) \oplus J_2(2)$'dir. Kontrol: $B - 2I = \begin{pmatrix} 1 & 1 & -1 \\ 0 & 0 & 0 \\ 1 & 1 & -1 \end{pmatrix}$ matrisinin rankı $1$'dir, bu yüzden $3 - 1 = 2$ blok vardır ve $(B - 2I)^2 = 0$ olur.
:::

## Dört boyutlu iki matris

::: example ex:pidm-canonical-four (Aynı karakteristik polinom, benzer değil)
Şu matrisleri alın:
$$ C = \begin{pmatrix} 0 & 1 & 0 & 0 \\ -1 & 2 & 0 & 0 \\ 0 & 0 & 1 & 0 \\ 3 & -1 & 2 & -1 \end{pmatrix}, \qquad D = \begin{pmatrix} 0 & 1 & 0 & 0 \\ 0 & 1 & 1 & 0 \\ 1 & -1 & 2 & 0 \\ 3 & -1 & 2 & -1 \end{pmatrix} . $$
İkisi için de $\chi = (x - 1)^3(x + 1)$ olur. İkisinin de son sütunu $-e_4$'tür. Bu yüzden $\chi$, sol üstteki $3 \times 3$ bloğun karakteristik polinomunun $x + 1$ ile çarpımıdır ve iki bloğun karakteristik polinomu da $(x - 1)^3$'tür.

$C$ için, $-1$ elemanını köşeye getirmek üzere $xI - C$ matrisinin $C_1$ ile $C_2$'sini değiştirin ve $R_2 + (x - 2)R_1$, $R_4 + R_1$ ve $C_2 + xC_1$ ile temizleyin. $1 + x(x - 2) = (x - 1)^2$ olduğundan satır 2, $(0, (x - 1)^2, 0, 0)$ olur. Geriye kalan $3 \times 3$ blok şudur:
$$ \begin{pmatrix} (x - 1)^2 & 0 & 0 \\ 0 & x - 1 & 0 \\ x - 3 & -2 & x + 1 \end{pmatrix} . $$
Bloğun $-2$ elemanı $\mathbb{Q}[x]$ içinde tersinir bir elemandır. Sütununu ve satırını $\tfrac{x - 1}{2}$, $\tfrac{x - 3}{2}$ ve $\tfrac{x + 1}{2}$ çarpanlarıyla temizlerseniz tersinir $-2$ elemanı ve şu $2 \times 2$ blok kalır:
$$ (x - 1) \begin{pmatrix} x - 1 & 0 \\ \tfrac{x - 3}{2} & \tfrac{x + 1}{2} \end{pmatrix} . $$
İçteki matriste sütun 2'yi sütun 1'den çıkarırsanız $(2, 1)$ elemanı tersinir olan $-2$ olur ve determinantı $\tfrac{1}{2}(x - 1)(x + 1)$'dir. Böylece bu matrisin Smith normal biçimi $\operatorname{diag}(1, (x - 1)(x + 1))$ ve $xI - C$ matrisinin Smith normal biçimi şudur:
$$ \operatorname{diag}\bigl(1, \ 1, \ x - 1, \ (x - 1)^2(x + 1)\bigr) . $$
Elemanter bölenler $x - 1$, $(x - 1)^2$ ve $x + 1$'dir. Bu yüzden @fig:pidm-jordan içinde olduğu gibi $C$, $J_1(1) \oplus J_2(1) \oplus J_1(-1)$ matrisine benzerdir. Kontrol: $C - I$ matrisinin rankı $2$'dir, bu yüzden $1$ özdeğerinin $4 - 2 = 2$ bloğu vardır.

$D$ için minörleri kullanırız. $xI - D$ matrisinin $1, 2, 3$ numaralı satırları ve $1, 2, 3$ numaralı sütunları üzerindeki $3 \times 3$ minörü $(x - 1)^3$'tür; $1, 2, 4$ numaralı satırları ve $2, 3, 4$ numaralı sütunları üzerindeki minörü ise $x + 1$'dir:
$$ \det \begin{pmatrix} x & -1 & 0 \\ 0 & x - 1 & -1 \\ -1 & 1 & x - 2 \end{pmatrix} = (x - 1)^3, \qquad \det \begin{pmatrix} -1 & 0 & 0 \\ x - 1 & -1 & 0 \\ 1 & -2 & x + 1 \end{pmatrix} = x + 1 . $$
Bunlar aralarında asaldır, bu yüzden $\Delta_3 = 1$ olur ve Smith normal biçimi $\operatorname{diag}(1, 1, 1, (x - 1)^3(x + 1))$'dir. Demek ki $D$ matrisinin tek bir değişmez çarpanı vardır, $V_D$ devirlidir ve $D$, $J_3(1) \oplus J_1(-1)$ matrisine benzerdir. Kontrol: $D - I$ matrisinin rankı $3$'tür, bu yüzden $1$ özdeğerinin bir bloğu vardır.

@thm:canf-similarity gereğince $C$ ve $D$ benzer değildir, oysa karakteristik polinomları aynıdır. Minimal polinomları bile aynı değildir: $m_C = (x - 1)^2(x + 1)$ ve $m_D = (x - 1)^3(x + 1)$.
:::

İki örnek, çalışmanın iki yolunu gösterir. Satır ve sütun işlemleri $P$ ve $Q$ matrislerini verir, bunları burada kaydetmedik ama tersinir elemanlar konusunda dikkat ister. Minörler, bir minör tersinir olduğunda ya da iki minör aralarında asal olduğunda köşegeni hızla verir, ama $k$ boyutlu $\binom{n}{k}^2$ minör vardır. `examples/A6/pidwork` testleri, `examples/A4/canonical` ile $B$, $C$ ve $D$ matrislerinin değişmez çarpanlarını hesaplar, bunları bu sonuçlarla karşılaştırır ve $C$ ile $D$'nin benzer olmadığını kontrol eder.

::: check chk:pidm-canonical
1. $xI - J_2(5)$ ve $xI - 5I_2$ matrislerinin Smith normal biçimini bulun ve bu iki matrisin benzer olmadığı sonucuna varın.
2. $3 \times 3$ boyutlu bir matrisin değişmez çarpanları $x$ ve $x^2$'dir. Rasyonel biçimini ve Jordan biçimini yazın.
3. $3 \times 3$ boyutlu bir matrisin değişmez çarpanları $x - 1$ ve $(x - 2)^2$ olabilir mi?
:::
