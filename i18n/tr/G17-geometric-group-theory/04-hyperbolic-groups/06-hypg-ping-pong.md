---
title: Pinpon
source: content/G17-geometric-group-theory/04-hyperbolic-groups/06-hypg-ping-pong.md
source_hash: "b2006b1d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İki $a, b$ elemanının bir serbest grubun tabanı olduğunu ispatlamak için $a$ ve $b$ cinsinden her indirgenmiş kelimeye bakmak gerekir. Sıradaki lemma bunu bir etki ve iki kümeyle yapar. Elemanlar bir noktayı, iki oyuncu arasındaki bir top gibi, bir kümeden öbürüne atar.

::: lemma lem:hypg-ping-pong (Pinpon lemması)
Bir grup bir $X$ kümesi üzerinde etki etsin ve $a, b$ bu grubun iki elemanı olsun. $A, B \subseteq X$ ayrık olsun, boş olmasın ve şunu sağlasın:
$$ a^n(B) \subseteq A \quad \text{ve} \quad b^n(A) \subseteq B \qquad \text{bütün şu değerler için: } n \neq 0 . $$
O zaman $a$ ve $b$, rankı $2$ olan bir serbest grubun tabanıdır.
:::

Bu, iki eleman için **pinpon lemması**dır (ping-pong lemma).

::: proof
$w$, $a, b$ cinsinden boş olmayan bir indirgenmiş kelime olsun. $w \neq 1$ olduğunu gösterelim. Önce $w = a^{n_1}b^{n_2}a^{n_3} \cdots a^{n_k}$ kelimesi $a$'nın bir kuvvetiyle başlasın ve bitsin, bütün $n_i \neq 0$ olsun. Son kuvvet $B$'yi $A$'nın içine, ondan önceki bunu $B$'nin içine gönderir ve bu böyle sürer. Demek ki $w(B) \subseteq A$ ve $w \neq 1$ olur. $w$ başka bir biçimdeyse, $n$'yi $w$ içindeki bütün üslerin mutlak değerlerinden büyük alalım. O zaman $a^nwa^{-n}$ ilk biçimdedir, dolayısıyla $1$ değildir ve $w \neq 1$ olur.
:::

::: example ex:hypg-sanov (İki matris)
$a = \begin{pmatrix} 1 & 2 \\ 0 & 1 \end{pmatrix}$ ve $b = \begin{pmatrix} 1 & 0 \\ 2 & 1 \end{pmatrix}$ matrisleri rankı $2$ olan bir serbest grup üretir. Bunlar $\mathbb{R}^2$ üzerinde $a^n(x, y) = (x + 2ny, y)$ ve $b^n(x, y) = (x, y + 2nx)$ ile etki eder. $A$, $|x| > |y|$ olan bütün $(x, y)$'lerin kümesi, $B$ de $|x| < |y|$ olanların kümesi olsun. $(x, y) \in B$ ve $n \neq 0$ için $|x + 2ny| \geq 2|y| - |x| > |y|$ olur, dolayısıyla $a^n(B) \subseteq A$. Aynı şekilde $b^n(A) \subseteq B$ olur. $\mathbb{H}^2$ üzerinde matrisler $z \mapsto z + 2$ ve $z \mapsto \frac{z}{2z + 1}$ ile etki eder (@fig:hypg-pingpong).
:::

::: figure fig:hypg-pingpong {fig=g17-hypg-pingpong width=0.62}
@ex:hypg-sanov içindeki $a$ ve $b$ hareketleri diskte. Dört yarım disk, dört ideal noktada, $-1, 0, 1, \infty$ noktalarında birbirine değer. $a$, $A_-$'nin dışını $A_+$ üzerine, $b$ de $B_-$'nin dışını $B_+$ üzerine örten olarak gönderir. Aralarındaki parçayı, $n \neq 0$ olan her $a^n$, $A_- \cup A_+$ içine, $b^n$ ise $B_- \cup B_+$ içine gönderir.
:::

::: pitfall
Varsayım bütün $n \neq 0$ için sağlanmalıdır, dolayısıyla $a$ ve $b$ sonsuz mertebelidir. Sonlu mertebeli elemanlar için bu koşul bütün $a^n \neq 1$ ve $b^n \neq 1$ için istenebilir. Bu, iki mertebeden biri en az $3$ ise $\langle a \rangle$ ile $\langle b \rangle$'nin serbest çarpımını verir. Mertebesi $2$ olan iki eleman için bu doğru değildir. $a$ ve $b$'nin her ikisi de $1$ ve $2$ gibi iki noktanın yer değiştirmesi olsun; $A = \{ 1 \}$ ve $B = \{ 2 \}$ alalım. Kapsamalar sağlanır ama $ab = 1$ olur.
:::

## Hiperbolik grupların serbest alt grupları

::: theorem thm:hypg-free-subgroup (Serbest alt gruplar)
$G$ bir hiperbolik grup olsun, $g \in G$ sonsuz mertebeli olsun, $x \in G$ elemanı $x \notin E(g)$ koşulunu sağlasın ve $h = xgx^{-1}$ olsun. O zaman bütün büyük $N$'ler için $g^N$ ve $h^N$, rankı $2$ olan bir serbest grubun tabanıdır. Demek ki bir hiperbolik grup ya sonludur, ya $\mathbb{Z}$'ye izomorf olan sonlu indeksli bir alt grubu vardır, ya da rankı $2$ olan bir serbest grup içerir.
:::

::: proof
$\delta$'yı sabit tutalım ve $R$, $s \mapsto g^{\lfloor s \rfloor}$ ve $s \mapsto h^{\lfloor s \rfloor}$ kuazi jeodezikleri için @thm:hypg-morse ile verilen sayı olsun.

*$i, j \neq 0$ olmak üzere $(g^i \mid h^j)_1$ sayıları sınırlıdır.* Böyle olmadığını varsayalım. O zaman bu sayılar, $i$ ve $j$'nin sabit tutulan bazı işaretleri için sınırsızdır. Her ikisi de pozitif olsun, çünkü öbür durumlar benzerdir. $l \geq 0$ olsun. $i, j > 0$ sayılarını öyle seçelim ki $(g^i \mid h^j)_1$, bütün $j' \leq l$ için $|h^{j'}|$'den büyük ve $2|x| + |g^l| + R + 2\delta$'dan büyük olsun. O zaman $j > l$ olur, çünkü $(g^i \mid h^j)_1 \leq |h^j|$. $x, xg, \dots, xg^j$ kuazi jeodeziği $xg^l$'den geçer, dolayısıyla bir $u \in [x, xg^j]$ noktasının $xg^l$'ye uzaklığı en çok $R$'dir. $1, x, xg^j, h^j$ dörtgeninde iki kenarın uzunluğu $|x|$'tir, çünkü $h^j = xg^jx^{-1}$. Demek ki $u$'nun bir $u' \in [1, h^j]$ noktasına uzaklığı en çok $|x| + 2\delta$'dır. Şimdi $|u'| \leq |x| + 2\delta + R + |xg^l| < (g^i \mid h^j)_1$ olur. @lem:hypg-product gereğince $u'$'nün $[1, g^i]$'nin bir noktasına uzaklığı en çok $4\delta$'dır, bu noktanın da $g$'nin bir kuvvetine uzaklığı en çok $R$'dir. Demek ki $xg^l$'nin $\langle g \rangle$'ye uzaklığı en çok $T_0 = 2R + |x| + 6\delta$'dır.

Dolayısıyla her $l \geq 0$ için $xg^l = g^{a_l}b_l$ olacak şekilde bir $a_l$ tam sayısı ve bir $b_l \in B(T_0)$ vardır. Yuvar sonlu olduğundan, bazı $l < l'$ için $b_l = b_{l'}$ olur. O zaman $xg^{l' - l}x^{-1} = (xg^{l'})(xg^l)^{-1} = g^{a_{l'} - a_l}$ olur. Bu eleman $1$ değildir, çünkü $g$ sonsuz mertebelidir. Demek ki $x \in E(g)$ olur, bu da bir çelişkidir.

*Serbest grup.* $m \geq R$, $i, j \neq 0$ olmak üzere bütün $(g^i \mid h^j)_1$ sayıları için bir sınır olsun. $i > 0$ için $1$ noktasının $g^{-i}$'den $g^i$'ye giden her jeodeziğe uzaklığı en çok $R$'dir, dolayısıyla @lem:hypg-product gereğince $(g^{-i} \mid g^i)_1 \leq R \leq m$ olur ve aynısı $h$ için de geçerlidir. @thm:hypg-centralizer içindeki madde 1 gereğince, bütün büyük $N$'ler için $|g^N|$ ve $|h^N|$, $2m + 6\delta$'dan büyüktür. $w = s_1s_2 \cdots s_n$, $n \geq 1$ olmak üzere, $g^N$ ve $h^N$ cinsinden bir indirgenmiş kelime olsun; burada her $s_i$ bu iki elemandan biri ya da birinin tersidir. $x_i = s_1 \cdots s_i$ noktaları şunu sağlar:
$$ (x_{i-1} \mid x_{i+1})_{x_i} = (s_i^{-1} \mid s_{i+1})_1 \leq m , $$
çünkü $s_{i+1} \neq s_i^{-1}$. $\eta = 3\delta$ ile @lem:hypg-broken gereğince $x_n \neq x_0$ olur, dolayısıyla $w \neq 1$.

*Üç durum.* $G$ sonsuzsa, $g$'yi @prop:hypg-infinite-order ile verilen eleman olarak alalım. $E(g) = G$ ise $\langle g \rangle$, $G$ içinde sonlu indekslidir (@thm:hypg-centralizer). Değilse, yukarıdaki gibi bir $x$ vardır.
:::

$g$'nin kuvvetleri bir jeodezik doğrunun yakınında kalır, $h$'ninkiler de öyle. $x \notin E(g)$ koşulu, iki doğrunun yalnızca sınırlı bir parça üzerinde birbirine yakın olduğunu söyler (@fig:hypg-axes).

::: figure fig:hypg-axes {fig=g17-hypg-axes width=0.62}
Sekizgen grubunun iki hareketi ve bunların diskteki eksenleri. Her hareket kendi eksenini kendisi boyunca kaydırır. Eksenler dört farklı noktada biter. $u$'nun ekseninin uçlarındaki iki boyalı disk, $n \neq 0$ olan her $u^n$'nin diskin geri kalanını nereye gönderdiğini gösterir.
:::

::: check chk:hypg-ping-pong
1. $\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ ve $\begin{pmatrix} 1 & 0 \\ 1 & 1 \end{pmatrix}$ matrisleri rankı $2$ olan bir serbest grup üretir mi? $ab^{-1}a$'yı ve kuvvetlerini hesaplayın.
2. @thm:hypg-free-subgroup içindeki üç durumdan hangisi $\mathbb{Z}/2 * \mathbb{Z}/2$ için, hangisi $\pi_1(M_2)$ için geçerlidir?
:::
