---
title: "Sıfırlar ve sınıflar"
source: content/T5-local-fields/11-hilbert-symbol/07-lqfm-classification.md
source_hash: "6b875c8d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Rank, diskriminant ve Hasse değişmezi bir formun bir sıfırı olup olmadığını belirler ve sınıfını belirler. Rankı $2$ olan bir formun değerleriyle başlıyoruz.

::: lemma lem:lqfm-binary-values (Bir ikili formun değerleri) {lean="none: the proof needs the symbol as a norm condition, which this library has not stated yet"}
$K$, karakteristiği $2$ olmayan bir yerel cisim, $Q$, $K$ üzerinde rankı $2$ olan, dejenere olmayan bir form ve $x \in K^\times$ olsun. O zaman
$$ Q \text{ şunu temsil eder: } x \quad \text{ancak ve ancak şu durumda:} \quad \bigl( x, -d(Q) \bigr) = \varepsilon(Q) . $$ {#eq:lqfm-binary-values}
$d(Q) \neq -1$ ise $Q$'nun temsil ettiği $x$ sayıları, kare sınıflarının tam olarak yarısının birleşimidir.
:::

::: proof
$Q = \langle a, b \rangle$ olsun. $ax_1^2 + bx_2^2 = x$ denkleminin ancak ve ancak $\langle xa, xb \rangle$, $x^2$'yi ya da, aynı şey demek olan, $1$'i temsil ediyorsa bir çözümü vardır. Demek ki koşul $(xa, xb) = 1$'dir. Sembolün kuralları gereğince $(xa, xb) = (x, x)(x, ab)(a, b) = (x, -ab)(a, b)$'dir. Bu, birinci iddiayı ispatlar. $-ab$ bir kare değilse @thm:lqfm-symbol gereğince $x \mapsto (x, -ab)$, $K^\times/K^{\times 2}$ üzerinde iki değeri de eşit sayıda alır.
:::

::: theorem thm:lqfm-isotropy (Bir formun ne zaman bir sıfırı vardır?) {lean="none: the proof needs the values of binary forms and Witt cancellation, which this library has not stated yet"}
$Q$, karakteristiği $2$ olmayan bir $K$ yerel cismi üzerinde rankı $n \geq 1$ olan, dejenere olmayan bir kuadratik form, $d = d(Q)$ ve $\varepsilon = \varepsilon(Q)$ olsun. O zaman $Q$ tam olarak şu durumlarda izotroptur:

- $n = 2$ ve $d = -1$;
- $n = 3$ ve $\varepsilon = (-1, -d)$;
- $n = 4$ ve ayrıca $d \neq 1$ ya da $\varepsilon = (-1, -1)$;
- $n \geq 5$.
:::

::: proof
*Plan.* Rank $3$, bir sembolle yapılan bir hesaptır. Rank $4$'te iki ikili formun ortak bir değeri olup olmadığını soruyoruz ve @lem:lqfm-binary-values bunu $\mathbb{F}_2$ üzerinde doğrusal cebire çevirir. Rank $5$'te bir değişkeni, geri kalan için $d \neq 1$ olacak biçimde ayırıyoruz.

*Rank $1$ ve $2$.* $n = 1$ için hiçbir sıfır yoktur. $n = 2$ için iddia, @prop:lqfm-isotropic önermesinin 2. maddesidir.

*Rank $3$.* $Q = \langle a, b, c \rangle$ olsun. @eq:lqfm-ternary gereğince koşul $(-ac, -bc) = 1$'dir. Çarpıp açıyoruz. $(-1, c)$, $(c, -1)$ ve $(c, c)$ çarpanları eşittir, dolayısıyla bir tane $(-1, c)$ sayılırlar ve şunu elde ederiz:
$$ (-ac, -bc) = (-1, -1)\,(-1, abc)\,(a, b)(a, c)(b, c) = (-1, -d)\,\varepsilon . $$
Bu, ancak ve ancak $\varepsilon = (-1, -d)$ ise $1$'dir.

*Rank $4$, ortak bir değer.* $Q = \langle a_1, a_2, a_3, a_4 \rangle$ olsun ve $R = \langle a_1, a_2 \rangle$ ile $S = \langle -a_3, -a_4 \rangle$ koyun. $Q$'nun ancak ve ancak hem $R$'nin hem $S$'nin temsil ettiği bir $x \in K^\times$ varsa izotrop olduğunu iddia ediyoruz. Böyle bir $x$ varsa $R(y) = x = S(z)$, $Q$'nun $(y, z)$ sıfırını verir. Şimdi $(y, z)$, $Q$'nun bir sıfırı ve $t = R(y) = S(z)$ olsun. $t \neq 0$ ise $x = t$ alın. $t = 0$ ise $R$ ve $S$ formlarından birinin bir sıfırı vardır, çünkü $y$ ve $z$'nin en az biri $0$ değildir. Bu form evrenseldir, dolayısıyla öteki formun her değerini temsil eder.

*Rank $4$, doğrusal cebir.* $r = -d(R) = -a_1a_2$ ve $s = -d(S) = -a_3a_4$ olsun. @lem:lqfm-binary-values gereğince şu koşulları sağlayan bir $x$ arıyoruz:
$$ (x, r) = \varepsilon(R) \quad \text{ve} \quad (x, s) = \varepsilon(S) . $$ {#eq:lqfm-common-value}
Her form bir şeyi temsil ettiğinden iki koşulun her birinin bir çözümü vardır.

- $r = 1$ ise birinci koşul bir $x$ için geçerlidir ve $x$'e bağlı değildir. Demek ki bütün $x$'ler için geçerlidir ve ortak bir çözüm vardır. $s = 1$ durumu aynıdır.
- $r$ ve $s$'nin ikisi de $1$'den farklıysa ve $r \neq s$ ise @cor:lqfm-duality ortak bir çözüm verir.
- $r = s \neq 1$ ise ancak ve ancak $\varepsilon(R) = \varepsilon(S)$ için ortak bir çözüm vardır.

$d \neq 1$ ise $d = a_1a_2a_3a_4 = rs$ olduğundan $r \neq s$'dir. Demek ki $Q$ izotroptur. $d = 1$ olsun, dolayısıyla $r = s$ olur. Bu durumda $Q$ ancak ve ancak $\varepsilon(R) = \varepsilon(S)$ ise izotroptur. Bu, $r = s = 1$ için de doğrudur, çünkü o zaman iki işaret de $1$'dir.

*Rank $4$, işaret.* $d = 1$ ve $D = a_1a_2 = a_3a_4$ olsun. @eq:lqfm-hasse-sum gereğince ve $S$ için $c = -1$ ile @eq:lqfm-hasse-scale gereğince $\varepsilon = \varepsilon(R)(a_3, a_4)(D, D)$ ve $\varepsilon(S) = (a_3, a_4)(-1, -1)(-1, D)$'dir. $(D, D) = (D, -1)$ olduğundan $\varepsilon = \varepsilon(R)\,\varepsilon(S)\,(-1, -1)$ elde ederiz. Demek ki $\varepsilon(R) = \varepsilon(S)$, $\varepsilon = (-1, -1)$ demektir.

*Rank en az $5$.* $n = 5$ için bir sıfır bulmak yeterlidir, çünkü öteki değişkenleri $0$'a eşit koyabiliriz. @lem:lqfm-binary-values gereğince $\langle a_1, a_2 \rangle$ formu kare sınıflarının en az yarısını temsil eder. En az $4$ sınıf vardır, dolayısıyla form en az $2$ sınıfı temsil eder. Bunlardan biri bir $a \neq d(Q)$ sınıfıdır. @eq:lqfm-split gereğince $Q \cong \langle a \rangle \perp Q'$'dür; burada $Q'$'nün rankı $4$'tür ve $d(Q') = a\,d(Q) \neq 1$'dir. Demek ki $Q'$ izotroptur ve $Q$ da öyledir.
:::

İspat kalan sınıfı cisminin hiçbir özelliğini kullanmaz. Demek ki $\mathbb{Q}_2$ ve onun genişlemeleri için de geçerlidir.

::: example ex:lqfm-sums-of-squares (Kareler toplamı)
$\mathbb{Q}_p$ üzerinde $Q_n = x_1^2 + \dots + x_n^2$ olsun. O zaman $d = 1$ ve $\varepsilon = 1$'dir.

- $n = 3$: ancak ve ancak $(-1, -1) = 1$ ise bir sıfır vardır. Bu, tek sayı olan $p$ için doğru, $p = 2$ için yanlıştır.
- $n = 4$: $d = 1$ olduğundan koşul yine $1 = (-1, -1)$'dir. Demek ki $x^2 + y^2 + z^2 + w^2$'nin, tek sayı olan $p$ için bir sıfırı vardır, $\mathbb{Q}_2$'de ise hiç yoktur.
- $n = 5$: her $\mathbb{Q}_p$'de bir sıfır vardır. $\mathbb{Q}_2$'de bir sıfır $(2, 1, 1, 1, \sqrt{-7})$'dir, çünkü $4 + 1 + 1 + 1 = 7$ ve $-7 \equiv 1 \pmod 8$'dir.

$\mathbb{R}$ üzerinde hiçbir $Q_n$'nin bir sıfırı yoktur. Demek ki teoremin son durumu $\mathbb{R}$ için yanlıştır.
:::

::: corollary cor:lqfm-values (Hangi sayılar temsil edilir?) {lean="none: the proof needs the isotropy theorem, which this library has not stated yet"}
$Q$ teoremdeki gibi ve $a \in K^\times$ olsun. O zaman $Q$, $a$'yı tam olarak şu durumlarda temsil eder:

- $n = 1$ ve $a = d$;
- $n = 2$ ve $(a, -d) = \varepsilon$;
- $n = 3$ ve ayrıca $a \neq -d$ ya da $\varepsilon = (-1, -d)$;
- $n \geq 4$.

Özel olarak, rankı en az $4$ olan her form evrenseldir.
:::

::: proof
$n = 1$ durumu açıktır, $n = 2$ ise lemmadır. $n \geq 3$ için @cor:lqfm-represents kullanıyoruz: $Q' = Q \perp \langle -a \rangle$ formunun izotrop olup olmadığını soruyoruz. $n \geq 4$ için $Q'$'nün rankı en az $5$'tir. $n = 3$ için $Q'$ formunda $d(Q') = -ad$ ve $\varepsilon(Q') = \varepsilon \cdot (d, -a)$'dır. $a \neq -d$ ise $d(Q') \neq 1$'dir ve $Q'$ izotroptur. $a = -d$ ise koşul $\varepsilon \cdot (d, d) = (-1, -1)$'dir. Bu, $\varepsilon = (-1, -1)(-1, d) = (-1, -d)$ demektir.
:::

Demek ki rankı $3$ olan bir form bütün sınıfları ya da biri dışında bütün sınıfları temsil eder. Hiçbir sıfırı yoksa eksik olan sınıf $-d$'dir. Örneğin $\mathbb{Q}_2$ üzerinde $x^2 + y^2 + z^2$, $-1$ ile bir karenin çarpımı olmayan her sayıyı temsil eder. Bu eksik sayılar $m \in \mathbb{Z}$ ve $t \in \mathbb{Z}_2$ ile $4^m(8t + 7)$'dir. Bölüm 12'nin ispatladığı, $\mathbb{Z}$'de üç kare üzerine teoremin istisnaları da aynıdır.

::: example ex:lqfm-ternary-places ($\langle 1, 1, -a \rangle$ formları)
Hangi $a$ için $x^2 + y^2 = az^2$'nin bir sıfırı vardır? Koşul $(a, -1) = 1$'dir. @fig:lqfm-ternary beş yerde bu özelliği taşıyan $a$ sınıflarını gösterir. $p = 5$ için dört sınıfın hepsi iyidir, çünkü $-1$ bir karedir. $p = 3$ ve $p = 7$ için değerlemesi çift sayı olan sınıflar iyidir. $p = 2$ için iyi sınıflar $1$, $5$, $2$ ve $10$'dur. Bildiğimiz gibi, $a = 3$ için kötü yerler $2$ ve $3$'tür. $a = 105$ için bunlar $3$ ve $7$'dir. $5$ yeri iyidir ve $105 \equiv 1 \pmod 8$ olduğundan $2$ iyidir.
:::

::: figure fig:lqfm-ternary {fig=t5-lqfm-ternary width=0.95}
$2, 3, 5, 7$ ve $\infty$ yerlerinde $a$ kare sınıfları. Dolu bir kutu, $x^2 + y^2 = az^2$'nin bu cisimde bir sıfırı olduğunu gösterir. $p = 3$ ve $p = 7$ için $-1$ sınıfı, kare olmayan birimlerin sınıfıdır; $p = 5$ için bu sınıf $2$'dir.
:::

## Sınıflandırma

::: theorem thm:lqfm-classification (Rank, diskriminant ve Hasse değişmezi) {lean="none: the proof needs the isotropy theorem, which this library has not stated yet"}
Karakteristiği $2$ olmayan bir $K$ yerel cismi üzerinde dejenere olmayan iki kuadratik form, ancak ve ancak rankları, diskriminantları ve Hasse değişmezleri aynıysa denktir.
:::

::: proof
@def:form-congruent ve @thm:lqfm-hasse-invariant gereğince denk formların değişmezleri aynıdır. Karşıtı için $Q$ ve $Q'$'nün rankı aynı $n$, $d$ ve $\varepsilon$ değerleri de aynı olsun. $n$ üzerinde tümevarım kullanıyoruz. $n = 1$ için iki form da $\langle d \rangle$'dir.

$n \geq 2$ olsun. @cor:lqfm-values gereğince bir formun temsil ettiği sayılar yalnızca $n$, $d$ ve $\varepsilon$'a bağlıdır. Demek ki iki formun da temsil ettiği bir $a \in K^\times$ vardır. @eq:lqfm-split gereğince $Q \cong \langle a \rangle \perp Q_1$ ve $Q' \cong \langle a \rangle \perp Q_1'$'dür. $Q_1$ ve $Q_1'$'nün ikisinin de rankı $n - 1$, diskriminantı $ad$ ve @eq:lqfm-remove-one gereğince Hasse değişmezi aynı $\varepsilon \cdot (a, ad)$'dir. Tümevarım varsayımı gereğince $Q_1 \cong Q_1'$'dür. Demek ki $Q \cong Q'$'dür.
:::

::: proposition prop:lqfm-existence (Hangi değişmezler ortaya çıkar) {lean="none: the proof needs the isotropy theorem, which this library has not stated yet"}
$K$, karakteristiği $2$ olmayan bir yerel cisim olsun. $n \geq 1$, $d \in K^\times/K^{\times 2}$ ve $\varepsilon \in \{1, -1\}$ için, iki durum dışında, değişmezleri bunlar olan, rankı $n$ olan bir form vardır:

- $n = 1$ ve $\varepsilon = -1$;
- $n = 2$, $d = -1$ ve $\varepsilon = -1$.

$K^\times/K^{\times 2}$'nin $N$ elemanı varsa rankı $1$ olan $N$ sınıf, rankı $2$ olan $2N - 1$ sınıf ve her $n \geq 3$ rankı için $2N$ sınıf vardır.
:::

::: proof
$n = 1$ için tanım gereğince $\varepsilon = 1$'dir ve $\langle d \rangle$'nin diskriminantı $d$'dir.

$n = 2$ olsun. $d = -1$ ise form $H$'dir ve $\varepsilon(H) = 1$'dir. $d \neq -1$ ise @thm:lqfm-symbol gereğince $(a, -d) = \varepsilon$ olan bir $a$ vardır. $\langle a, ad \rangle$ formunun diskriminantı $d$'dir ve @eq:lqfm-rules gereğince Hasse değişmezi $(a, ad) = (a, -d) = \varepsilon$'dur.

$n = 3$ olsun. Bir $a \neq -d$ sınıfı seçiyoruz. $n = 2$ durumu gereğince rankı $2$ olan, $d(Q') = ad \neq -1$ ve $\varepsilon(Q') = \varepsilon \cdot (a, ad)$ olan bir $Q'$ formu vardır. O zaman $\langle a \rangle \perp Q'$'nün değişmezleri $d$ ve $\varepsilon$'dur.

$n \geq 4$ için rankı $3$ olan bir forma $n - 3$ tane $1$ elemanı ekliyoruz. $(1, c) = 1$ olduğundan bu ne $d$'yi ne de $\varepsilon$'u değiştirir. Sınıf sayıları @thm:lqfm-classification ile çıkar.
:::

::: example ex:lqfm-counts ($\mathbb{Q}_p$ üzerindeki sınıfların sayısı)
Tek sayı olan $p$ için $N = 4$'tür. Demek ki rankı $1$, $2$, $3$ ve $4$ olan $4$, $7$, $8$ ve $8$ sınıf vardır. $p = 2$ için $N = 8$'dir ve sayılar $8$, $15$, $16$ ve $16$'dır. $\mathbb{R}$ üzerinde @thm:form-sylvester gereğince rankı $n$ olan $n + 1$ sınıf vardır.

@fig:lqfm-classes, $\mathbb{Q}_5$ üzerindeki her sınıf için bir köşegen form gösterir. Rank $1$'den $4$'e kadar $4$, $6$, $4$ ve $1$ anizotrop sınıf vardır. Bunların her biri, $\langle 1 \rangle$, $\langle 2 \rangle$, $\langle 5 \rangle$, $\langle 10 \rangle$ listesinden farklı formların toplamıdır.
:::

::: figure fig:lqfm-classes {fig=t5-lqfm-classes width=1.0}
$\mathbb{Q}_5$ üzerindeki kuadratik formların ranka, $d$ diskriminantına ve $\varepsilon$ Hasse değişmezine göre sınıfları ve her sınıf için bir köşegen form. Dolu kutular anizotrop sınıflardır. Çarpı işaretli kutular, ortaya çıkmayan değerlerdir. Rank $1$'de bu $\varepsilon = -1$, rank $2$'de ise $\varepsilon = -1$ ile $d = -1 = 1$'dir.
:::

::: corollary cor:lqfm-anisotropic (Anizotrop formlar) {lean="none: the proof needs the classification by rank, discriminant and Hasse invariant, which this library has not stated yet"}
$K$ yukarıdaki gibi olsun ve $K^\times/K^{\times 2}$'nin $N$ elemanı olsun. Denklik farkıyla, rankı $1$ olan $N$, rankı $2$ olan $2(N - 1)$, rankı $3$ olan $N$ ve rankı $4$ olan tam olarak bir anizotrop form vardır; rankı $5$ ya da daha büyük olan hiç yoktur. Rankı $4$ olan için $d = 1$ ve $\varepsilon = -(-1, -1)$'dir.
:::

::: proof
Bu, @thm:lqfm-isotropy ve @prop:lqfm-existence ile bir sayımdır. Rank $2$'de $d \neq -1$ olan bütün sınıflar anizotroptur. Rank $3$'te her $d$ için $\varepsilon$'un tek bir değeri vardır. Rank $4$'te yalnızca $\varepsilon = -(-1, -1)$ ile $d = 1$ kalır.
:::

::: check chk:lqfm-classification
1. Şu formlardan hangilerinin $\mathbb{Q}_2$'de bir sıfırı vardır: $\langle 1, 1, 7 \rangle$, $\langle 3, 3, 3 \rangle$, $\langle 1, 1, 1, 5 \rangle$, $\langle 1, 1, 2, 2 \rangle$?
2. $\langle 1, 2, 3 \rangle$ ve $\langle 1, 1, 6 \rangle$ formları $\mathbb{Q}_2$ üzerinde, $\mathbb{Q}_3$ üzerinde ve $\mathbb{Q}_5$ üzerinde denk midir?
3. $\mathbb{Q}_3$ üzerindeki $\langle 1, 3, 3 \rangle$ formu hangi sınıfı temsil etmez?
:::
