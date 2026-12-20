---
title: Benzerlik
source: content/A4-rings/10-canonical-forms/04-canf-similarity.md
source_hash: "fcf08a64"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

A2, benzerliği $xI - A$ matrisinin Smith biçimiyle test etmişti (@thm:rcf-similarity). $V_A$ modülü bu testin neden işe yaradığını açıklar: taban değişimi modülü değiştirmez ve modül, kendi değişmez çarpanlarını belirler.

::: theorem thm:canf-similarity (Benzerlik, modüllerin izomorfizmasıdır)
$A$ ve $B$, bir $F$ cismi üzerinde $n \times n$ matrisler olsun. Şunlar denktir:

1. $A$ ve $B$, $F$ üzerinde benzerdir;
2. $F[x]$-modülleri olarak $V_A \cong V_B$;
3. $xI - A$ ve $xI - B$, $F[x]$ üzerinde denktir (@def:snf-equivalent);
4. $xI - A$ ve $xI - B$ aynı Smith normal biçimine sahiptir;
5. $A$ ve $B$ aynı değişmez çarpanlara sahiptir.
:::

::: proof
1 ve 2. $\varphi: V_B \to V_A$ bir dönüşüm olsun ve $S$, standart tabanlardaki matrisi olsun, yani $\varphi(v) = Sv$. $\varphi$ dönüşümü ancak ve ancak $F$-doğrusal ise ve her $v$ için $\varphi(Bv) = A\varphi(v)$, yani $SB = AS$ ise bir $F[x]$-modül homomorfizmasıdır. Dönüşüm ancak ve ancak $S$ tersinir ise birebir ve örtendir. Demek ki bir $V_B \to V_A$ izomorfizması, $B = S^{-1}AS$ olacak biçimde tersinir bir $S$ ile aynı şeydir.

2 ve 5. @thm:canf-rational gereğince, $V_A$ modülünün modül olarak değişmez çarpanları, $A$'nın değişmez çarpanlarıdır. Aynısı $B$ için de geçerlidir. @thm:snf-uniqueness gereğince, sonlu üreteçli iki burulma modülü ancak ve ancak değişmez çarpanları aynı ise izomorftur.

3, 4 ve 5. Denk matrisler, @prop:snf-minors gereğince aynı Smith normal biçimine sahiptir. Aynı $D$ Smith normal biçimine sahip matrislerin ikisi de $D$'ye denktir, dolayısıyla birbirlerine de denktir. $xI - A$ matrisinin Smith normal biçimi, $n - s$ tane birle birlikte $\operatorname{diag}(1, \dots, 1, d_1, \dots, d_s)$ olur. Bu yüzden değişmez çarpanlar ve $n$ boyutu tarafından belirlenir.
:::

$A$'nın $d_1, \dots, d_s$ değişmez çarpanlarına **benzerlik değişmezleri** (similarity invariants) diyoruz. Teorem, bunların benzerlik için tam bir değişmez listesi oluşturduğunu söyler. İki matris ancak ve ancak listeleri aynı ise benzerdir. Ayrıca derecesi en az $1$ olan ve $\deg d_1 + \dots + \deg d_s = n$ koşulunu sağlayan monik polinomların her $d_1 \mid \dots \mid d_s$ listesi, $C(d_1) \oplus \dots \oplus C(d_s)$ matrisinin listesi olarak ortaya çıkar. Böylece $F$ üzerindeki $n \times n$ matrislerin benzerlik sınıfları, bu tür listelerle birebir karşılık gelir.

Karakteristik polinom ve minimal polinom yeterli değildir. Bunlar $d_1 \cdots d_s$ ve $d_s$'dir (@sec:canf-cayley-hamilton) ve farklı listeler ikisini de paylaşabilir.

::: example ex:canf-similar-pair (Aynı polinomlar, ama benzer değil)
$N_1 = J_2(0) \oplus J_2(0)$ ve $N_2 = J_2(0) \oplus J_1(0) \oplus J_1(0)$ olsun, boyutları $4$'tür. İkisi için de $\chi = x^4$ ve $m = x^2$ olur. $xI - J_2(0) = \begin{pmatrix} x & -1 \\ 0 & x \end{pmatrix}$ bloğunun elemanlarından biri $-1$ tersinir elemanıdır ve determinantı $x^2$'dir, bu yüzden $\operatorname{diag}(1, x^2)$ matrisine denktir. Böylece Smith normal biçimleri şunlardır:
$$ xI - N_1 \approx \operatorname{diag}(1, 1, x^2, x^2), \qquad xI - N_2 \approx \operatorname{diag}(1, x, x, x^2) . $$
$x^2, x^2$ ve $x, x, x^2$ değişmez çarpanları farklıdır, bu yüzden $N_1$ ve $N_2$ benzer değildir. Rankları da bunu gösterir: $N_1$'in rankı $2$, $N_2$'nin rankı $1$'dir. @fig:canf-similar-pair içindeki resim iki matrisi gösteriyor.
:::

::: figure fig:canf-similar-pair {fig=a4-canf-similar-pair width=0.9}
@ex:canf-similar-pair içindeki $N_1$ ve $N_2$ matrisleri; ikisinin karakteristik polinomu $x^4$, minimal polinomu $x^2$'dir. Solda: $N_1$ ve $xI - N_1$ matrisinin Smith normal biçimi. Sağda: $N_2$ ve $xI - N_2$ matrisinin Smith normal biçimi. Köşegenler farklıdır, bu yüzden matrisler benzer değildir.
:::

$F$ üzerindeki bir matris, $F$'i içeren daha büyük her $E$ cismi üzerinde de bir matristir. $E$ üzerinde benzerlik daha çok $S$ matrisine izin verir, bu yüzden $F$ üzerinde ayrı olan sınıfları birleştirebilirdi. Birleştirmez.

::: proposition prop:canf-field-extension (Benzerlik cisme bağlı değildir)
$F \subseteq E$ cisimler ve $A$, $B$ de $F$ üzerinde $n \times n$ matrisler olsun.

1. $xI - A$ matrisinin $E[x]$ üzerindeki Smith normal biçimi, $F[x]$ üzerindeki Smith normal biçimidir. Yani $A$'nın değişmez çarpanları $F$ üzerinde ve $E$ üzerinde aynıdır.
2. $A$ ile $B$, ancak ve ancak $F$ üzerinde benzer ise $E$ üzerinde benzerdir.
:::

::: proof
1. $D = P(xI - A)Q$, $F[x]$ üzerindeki Smith normal biçimi olsun; $P$ ve $Q$ da $F[x]$ üzerinde tersinir olsun. $P$ ve $Q$'nun terslerinin elemanları $F[x] \subseteq E[x]$ içindedir, bu yüzden $P$ ve $Q$, $E[x]$ üzerinde de tersinirdir. $D$'nin köşegen elemanları monik olup her biri bir sonrakini $F[x]$ içinde böler, dolayısıyla $E[x]$ içinde de böler. Böylece $D$, $xI - A$ matrisinin $E[x]$ üzerindeki bir Smith normal biçimidir. @prop:snf-minors gereğince, elemanları monik olan tek Smith normal biçimi budur.

2. $A$ ile $B$, $F$ üzerinde benzerse, aynı $S$ ile $E$ üzerinde de benzerdir. Tersine, $E$ üzerinde benzerlerse, $E$ üzerindeki @thm:canf-similarity gereğince $E$ üzerinde aynı değişmez çarpanlara sahiptir. Madde 1 gereğince bunlar $F$ üzerindeki değişmez çarpanlarıdır ve $F$ üzerindeki @thm:canf-similarity onları $F$ üzerinde benzer yapar.
:::

Bu, A2'deki @thm:rcf-field-independent teoremidir. İspat, $F$ üzerinde bir $S$ matrisi vermez. Böyle bir matrisin var olduğunu gösterir: iki matris de $F$ üzerinde aynı rasyonel biçime benzerdir ve rasyonel biçim, $F$ üzerindeki bir hesaplamadan gelir.

::: example ex:canf-field-extension (İki gerçek matris)
$A$ ve $B$ şu matrisler olsun:
$$ A = \begin{pmatrix} 1 & -1 \\ 1 & 1 \end{pmatrix}, \qquad B = \begin{pmatrix} 0 & -2 \\ 1 & 2 \end{pmatrix} = C(x^2 - 2x + 2) . $$
İkisinin de izi $2$, determinantı $2$'dir, yani $\chi_A = \chi_B = x^2 - 2x + 2$. Bu polinomun kökleri $1 \pm i$'dir, bu yüzden $\mathbb{R}$ üzerinde indirgenemezdir. Karakteristik polinomu $\chi$ indirgenemez olan $2 \times 2$ bir matrisin tek değişmez çarpanı $\chi$'dir, çünkü $d_1 \mid d_2$ ve $d_1 d_2 = \chi$ koşulları $d_1 = 1$ olmasını gerektirirdi. Böylece $A$ ve $B$, $\mathbb{R}$ üzerinde ve hatta $\mathbb{Q}$ üzerinde benzerdir. $\mathbb{C}$ üzerinde ikisi de $\operatorname{diag}(1 + i, 1 - i)$ matrisine benzerdir. @sec:canf-jordan bu çifte geri döner.
:::

::: check chk:canf-similarity
1. $\begin{pmatrix} 2 & 1 \\ 0 & 2 \end{pmatrix}$ ve $\begin{pmatrix} 2 & 0 \\ 1 & 2 \end{pmatrix}$ matrisleri $\mathbb{Q}$ üzerinde benzer midir? Değişmez çarpanları kullanın.
2. $\operatorname{diag}(1, 2, 2)$ matrisinin benzerlik değişmezlerini verin.
3. İki $3 \times 3$ matrisin karakteristik polinomu aynı ve minimal polinomu aynıdır. Benzer olmak zorunda mıdırlar?
:::
