---
title: "Çözümler"
source: content/F8-model-theory/05-algebraically-closed-fields/solutions.md
source_hash: "5f74fb18"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:acfm-opening
1. Burada $a = 0$, $b = -1$, $c = 1$ ve $d = 0$'dır. Demek ki $b - d = -1$, $a - c = -1$ ve $bc - ad = -1$, dolayısıyla $R = 1 - (-1)(-1) = 0$ olur. $a \neq c$ olduğundan ispat $r_0 = (d - b)/(a - c) = -1$ verir. Gerçekten de $f(-1) = g(-1) = 0$'dır.
2. $f = g = x^2 - 2$ alın. O zaman $R = 0$'dır ve $f$'nin $\mathbb{Q}$ içinde kökü yoktur. Bu, 2. maddenin ikinci durumudur.
3. Dilde $+$, $-$, $\cdot$, $0$ ve $1$ sembolleri vardır. $-((1 + 1) \cdot t)$ terimi $-2 t$ yerine geçer. Demek ki tam sayı katsayılı her polinom bir terimin değeridir.
:::

::: answer chk:acfm-elimination
1. $b$ elemanı, sıfırdan farklı bir $g \in A[x]$'in köküdür, dolayısıyla $A$ üzerinde cebirseldir. Lemma, $M$'nin $A$ üzerinde cebirsel olan her elemanını içeren bir $C$ cismi verir.
2. $a \neq 0$ formülü. $a \neq 0$ ise $x^2 - a$'nın bir kökü vardır ve bu kök $0$ değildir. $a = 0$ ise tek kök $x = 0$'dır.
3. Evet: $\overline{\mathbb{Q}}$ cebirsel kapalıdır, dolayısıyla @cor:acfm-complete sonucunun 2. maddesi gereğince $\overline{\mathbb{Q}} \preccurlyeq \mathbb{C}$ olur. Hayır: $\exists x \, (x^2 + 1 = 0)$ cümlesi $\mathbb{C}$ içinde doğru, $\mathbb{Q}$ içinde yanlıştır.
:::

::: answer chk:acfm-constructible
1. Burada $P = \{x^2 - y\}$, $q = x$, $d = 2$ ve $c = 1$'dir. 4. adım $\operatorname{prem}(x^2, x^2 - y) = y$ verir, dolayısıyla $F$, $y \neq 0$'dır. Çıktı $(1 = 0 \wedge \dots) \vee (1 \neq 0 \wedge y \neq 0)$'dır ve bu $y \neq 0$'a denktir.
2. $p = x^2$ ve $q = x$ alın. $p$'nin tek kökü $q$'nun köküdür, ama $p$, $q$'yu bölmez. $q^2$'yi böler. $c \neq 0$ ise ve $p$'nin her kökü $q$'nun köküyse $p$'nin her $(x - r)^k$ çarpanında $k \leq d$'dir, dolayısıyla $p$, $q^d$'yi böler.
3. $x \neq 0$ ise ikinci dereceden polinomun bir kökü vardır. $x = 0$ ise $y z + 1 = 0$'ın ancak ve ancak $y \neq 0$ ise bir kökü vardır. Demek ki küme $\mathbb{C}^2 \setminus \{(0, 0)\}$'dır. Açıktır ve kapalı değildir.
:::

::: answer chk:acfm-nullstellensatz
1. İkisi de aynı adımda, @cor:acfm-complete gereğince $K \preccurlyeq L$ olmasında kullanılır. O sonuç iki cebirsel kapalı cisim gerektirir. $L$ cismi, $L_0$'ın bir cebirsel kapanışı olduğu için cebirsel kapalıdır.
2. $f \notin I$ ve $f^2 = x^2 + 2 x y + y^2$'dir. $I$ ideali, bütün tek terimlileri $x^2$ ile ya da $y^2$ ile bölünen polinomları ve yalnızca bunları içerir. Demek ki ancak ve ancak $K$ içinde $2 = 0$ ise $f^2 \in I$ olur. $f^3$'ün her tek terimlisi $x^2$ ya da $y^2$ ile bölünür, dolayısıyla $f^3 \in I$'dır. Cevap, $2$ karakteristiğinde $m = 2$, diğer karakteristiklerde $m = 3$'tür.
3. $\mathfrak{m}$ bir maksimal ideal olsun. Has idealdir, dolayısıyla 1. madde gereğince bir $(a, b)$ sıfırı vardır. O zaman $\mathfrak{m}$, $(a, b)$'de $0$ olan polinomların idealinin içindedir. Bu ideal $1$'i içermediğinden has idealdir, dolayısıyla ikisi eşittir.
:::

::: answer chk:acfm-closures
1. Karakteristiği $0$ olan bir cisim mükemmel olduğundan @thm:acfm-closure gereğince $\operatorname{dcl}(A) = \mathbb{Q}(i)$'dir. $\operatorname{acl}(A)$ ise $\mathbb{Q}(i)$ üzerinde cebirsel olan elemanların kümesidir ve bu $\overline{\mathbb{Q}}$'dur.
2. $x^2 - t$ polinomu, $s^2 = t$ olmak üzere $(x - s)^2$'dir ve $s$, $k$'nin mükemmel kapanışındadır. Demek ki $s \in \operatorname{dcl}(k)$ olur. $x^2 + x + t$ polinomunun türevi $1$'dir, dolayısıyla iki kökü farklıdır. $k$ içinde kökü yoktur: $x \in k$ için $x^2 + x$'in $t$'ye göre derecesi çift sayıdır ya da en çok $0$'dır. Bir kök, $k$ üzerinde derecesi $2$ olan ayrılabilir bir elemandır, dolayısıyla saf ayrılamaz değildir ve $\operatorname{dcl}(k)$ içinde değildir. İki kök de $\operatorname{acl}(k)$ içindedir.
3. $A$ üzerinde $\varphi(x)$, $\{a\}$'yı, $\psi(x)$ de $\{b\}$'yi tanımlasın. O zaman $\exists u \, \exists v \, (\varphi(u) \wedge \psi(v) \wedge x = u + v)$, $A$ üzerinde $\{a + b\}$'yi tanımlar.
:::

::: answer chk:acfm-functions
1. Burada $e = 0$'dır ve parçalar, $\mathbb{Q}$ üzerinde tek değişkenli niceleyicisiz formüllerle tanımlanır. Demek ki @cor:acfm-line ispatındaki gibi her parça sonlu ya da sonlu tümleyenlidir. Sonlu sayıda parça vardır ve $\mathbb{C}$ sonsuzdur, dolayısıyla parçalardan biri sonlu tümleyenlidir. Onun üzerinde $g, h \in \mathbb{Q}[x]$ olmak üzere $f = g / h$'dir.
2. $\mathfrak{N}$, $\operatorname{ACF}$'nin $\Sigma$ içinde olan aksiyomlarını sağlar. İspat bunu, @thm:acfm-closure teoremini $N$ içinde uygularken kullanır.
3. $g_1 = x$ ve $h_1 = 1$ ile $X_1 = \{y = 0\}$, $g_2 = 1$ ve $h_2 = y$ ile $X_2 = \{y \neq 0\}$. Burada $e = 0$'dır.
:::

::: answer chk:acfm-imaginaries
1. $G_F = (t - u_1 - 2 u_2)(t - 3 u_1 - 4 u_2) = t^2 - 4 t u_1 - 6 t u_2 + 3 u_1^2 + 10 u_1 u_2 + 8 u_2^2$. Demek ki $d_F = (-4, -6, 3, 10, 8)$'dir.
2. $a_1 - a_2$ elemanı. Sınıf $\{(y_1, y_2) : y_1 - y_2 = a_1 - a_2\}$'dir, dolayısıyla $a_1 - a_2$ üzerinde tanımlanır. Farkı aynı olan iki sınıf eşittir, dolayısıyla onu bu biçimde başka hiçbir eleman tanımlamaz.
3. $n = 1$ durumunda: @cor:acfm-line gereğince $K$'nin tanımlanabilir bir alt kümesi sonlu ya da sonlu tümleyenlidir. İspat ayrıca cebirsel kapalı $Q$ cisminin sonsuz olduğunu ve $\operatorname{acl}(\emptyset)$'ye eşit olduğunu kullanır.
:::

::: answer chk:acfm-lefschetz
1. Her cebirsel kapalı cisim onu sağladığından ikisinde de doğrudur. Bu, teoremle uyuşur: cümle bütün $p$'ler için $\operatorname{ACF}_p$'nin bir sonucudur.
2. $\mathbb{R}$ içinde $x^2 + 1$ polinomunun sıfırı yoktur, ama $1 \notin (x^2 + 1)$'dir. Demek ki sonuç “$K$ içinde ortak sıfır yok” koşuluyla yanlıştır.
3. $D = 0$. Bir $f_i$ sıfırdan farklı bir $c$ sabitiyse $g_i = 1/c$, ötekini $0$ alın. Bir $f_i = 0$ ise ötekinin sıfırı yoktur, dolayısıyla o böyle bir sabittir. Aksi hâlde $f_1 = a x + b$ ve $f_2 = c x + d$'nin dereceleri $1$'dir ve kökleri farklıdır, dolayısıyla $a d - b c \neq 0$'dır. O zaman $\alpha a + \beta c = 0$, $\alpha b + \beta d = 1$ doğrusal sisteminin bir çözümü vardır ve $\alpha f_1 + \beta f_2 = 1$ olur.
:::

::: answer chk:acfm-ax-grothendieck
1. $(u, v) \mapsto (u, v - u^2)$ dönüşümü iki yanlı bir terstir: $(x, y + x^2)$'yi $(x, y)$'ye gönderir, verilen dönüşüm de $(u, v - u^2)$'yi $(u, v)$'ye gönderir.
2. $\operatorname{dcl}(F) = F$ elde etmek için @thm:acfm-closure teoreminin 3. maddesini kullanır. Böylece $g$, $Y \cap F^n$'yi kendi içine gönderir.
3. $x \mapsto x^3$ dönüşümü, mertebesi $q - 1$ olan $\mathbb{F}_q^{\times}$ grubunun bir homomorfizmasıdır ve orada ancak ve ancak $3$, $q - 1$'i bölmüyorsa birebirdir. Demek ki $q = 8$ ve $q = 9$ için birebir ve örtendir, $q = 4$, $13$ ve $16$ için ise değildir.
:::

## Alıştırmalar

::: solution exr:acfm-resultant-values
Burada $a = 0$, $b = -1$, $c = t$ ve $d = 1$'dir. O zaman $b - d = -2$ ve $(a - c)(bc - ad) = (-t)(-t) = t^2$, dolayısıyla $R = 4 - t^2$ olur. @prop:acfm-common-root önermesinin 1. maddesi gereğince ortak bir kök $t^2 = 4$ verir. $t^2 = 4$ ise 2. madde ya ortak bir kök ya da $f = g$ verir. Ama $f = g$, $t = 0$ ve $-1 = 1$ gerektirir; oysa $K$ içinde $2 \neq 0$'dır. $t = 2$ için $g = (x + 1)^2$'dir ve ortak kök $-1$'dir. $t = -2$ için $g = (x - 1)^2$'dir ve ortak kök $1$'dir.
:::

::: solution exr:acfm-neither
$x = 0 \vee \neg \, y = 0$ formülü $S$'yi tanımlar. $S$'nin bir $T$ kümesinin sıfır kümesi olduğunu varsayalım. $(1, 0) \notin S$ olduğundan $h(1, 0) \neq 0$ olan bir $h \in T$ vardır. Ama her $y \neq 0$ için $h(1, y)$, $0$'dır, dolayısıyla @prop:idom-roots gereğince $y$'nin sıfır polinomudur ve $h(1, 0) = 0$ olur.

Tümleyen $\{(x, 0) : x \neq 0\}$'dır. Onun $T$'nin sıfır kümesi olduğunu varsayalım. $(0, 0)$ onun içinde olmadığından $h(0, 0) \neq 0$ olan bir $h \in T$ vardır. Ama her $x \neq 0$ için $h(x, 0)$, $0$'dır, dolayısıyla sıfır polinomudur ve $h(0, 0) = 0$ olur.
:::

::: solution exr:acfm-integers
@cor:acfm-line gereğince $\mathbb{C}$'nin her tanımlanabilir alt kümesi sonlu ya da sonlu tümleyenlidir. $\mathbb{Z}$ kümesi sonsuzdur ve tümleyeni sonsuz $\{1/2 + n : n \in \mathbb{Z}\}$ kümesini içerir.
:::

::: solution exr:acfm-all-but-two
1. $\sigma$, $\neg \, 1 + 1 = 0$ olsun. Karakteristiği $p \neq 2$ olan her cisimde $1 + 1 \neq 0$'dır, $2$ karakteristiğinde ise $1 + 1 = 0$'dır. Cümle $\mathbb{C}$ içinde doğrudur.
2. $\operatorname{ACF}_0 \models \sigma$ olduğunu varsayalım. @thm:acfm-lefschetz gereğince her $p > N$ için $\operatorname{ACF}_p \models \sigma$ olur, dolayısıyla küme sonlu tümleyenlidir. Aksi hâlde $\operatorname{ACF}_0$ tam olduğundan $\operatorname{ACF}_0 \models \neg \sigma$ olur. O zaman her $p > N$ için $\operatorname{ACF}_p \models \neg \sigma$ olur. $\operatorname{ACF}_p$ teorisinin $\overline{\mathbb{F}_p}$ modeli vardır, dolayısıyla $p > N$ için $\operatorname{ACF}_p \not\models \sigma$ olur ve küme sonludur.
:::

::: solution exr:acfm-two-curves
$x y = 1$ ise $x \neq 0$ ve $y = 1/x$'tir. O zaman $x^2 + y^2 = 1$, $x^2 + x^{-2} = 1$ der; bu da $x^4 - x^2 + 1 = 0$'dır. Tersine, $x^4 - x^2 + 1$'in bir $x$ kökü $0$ değildir ve $y = 1/x$ bir çözümdür. Demek ki formül $x^4 - x^2 + 1 = 0$'a denktir. Bu akıl yürütme her cisimde geçerlidir. $\mathbb{R}$ içinde hiçbir $x$ formülü sağlamaz, çünkü $x^4 - x^2 + 1 = (x^2 - 1/2)^2 + 3/4 > 0$'dır.
:::

::: solution exr:acfm-real-squares
$\exists y \, (y \cdot y = x)$ formülü karelerin $[0, \infty)$ kümesini tanımlar ve $(-\infty, 0)$ tümleyeni sonsuzdur. $x$ değişkeninde, parametreleri $\mathbb{R}$ içinde olan bir atomik formül, $f \in \mathbb{R}[x]$ olmak üzere $f(x) = 0$'a denktir. $f \neq 0$ ise sonlu bir küme, $f = 0$ ise $\mathbb{R}$'yi tanımlar. Demek ki niceleyicisiz bir formül sonlu ya da sonlu tümleyenli bir küme tanımlar. Teoride niceleyici eleme olsaydı $\exists y \, (y \cdot y = x)$ niceleyicisiz bir formüle denk olurdu ve bu imkânsızdır.
:::

::: solution exr:acfm-one-variable
$K[x]$ halkası bir esas ideal bölgesidir, dolayısıyla $g$, $g_i$'lerin bir en büyük ortak böleni olmak üzere $(g_1, \dots, g_m) = (g)$'dir. $g_i$'lerin her ortak sıfırı $g = \sum_i h_i g_i$'nin bir sıfırıdır ve $g$, $g_i$'yi böldüğünden $g$'nin her sıfırı her $g_i$'nin bir sıfırıdır. $g = 0$ ise $f$, sonsuz $K$ cismi üzerinde $0$'dır, dolayısıyla $f = 0$ olur. $g$ sıfırdan farklı bir sabitse $(g) = K[x]$'tir. Her iki durumda da $e = 1$ işe yarar. Aksi hâlde $K$ cebirsel kapalı olduğundan, birbirinden farklı $a_j$'ler ile $g = c \, (x - a_1)^{e_1} \cdots (x - a_s)^{e_s}$ olur. $f(a_j) = 0$ olduğundan her $x - a_j$, $f$'yi böler. $e = \max_j e_j$ olsun. O zaman $(x - a_1)^e \cdots (x - a_s)^e$, $f^e$'yi böler, dolayısıyla $g$ de $f^e$'yi böler. $f = (x - a_1) \cdots (x - a_s)$ için $f^{e'}$ kuvveti ancak bütün $j$'ler için $e' \geq e_j$ olduğunda $(g)$ içindedir. Demek ki bütün $f$'ler için en küçük $e$, $g$'nin bir kökünün en büyük katlılığı olan $\max_j e_j$'dir.
:::

::: solution exr:acfm-prime-points
$P$ asal olduğundan $R = k[x] / P$ halkası bir tamlık bölgesidir. $F$ onun kesirler cismi, $L$ de $F$'nin bir cebirsel kapanışı olsun (@thm:aclo-existence). $k \to R$ dönüşümü birebirdir, çünkü çekirdeği $k$'nin $1$'i içermeyen bir idealidir. Demek ki $k \subseteq R \subseteq F \subseteq L$ olur. $a = (x_1 + P, \dots, x_n + P)$ olsun. $a$'da değer alma, $x_i$'yi $x_i + P$'ye gönderen $k[x] \to R$ halka homomorfizmasıdır, dolayısıyla $f(a) = f + P$ olur. Böylece ancak ve ancak $f \in P$ ise $f(a) = 0$ olur.
:::

::: solution exr:acfm-no-root-function
$s$'nin sonlu bir küme üzerinde tanımlanabilir olduğunu varsayalım ve $k$, bu kümenin ürettiği cisim olsun. $e = 0$ ile @thm:acfm-functions gereğince, niceleyicisiz formüllerle tanımlanan sonlu sayıda parça $\mathbb{C}$'yi örter. Her biri sonlu ya da sonlu tümleyenlidir, dolayısıyla bir $X$ parçası sonlu tümleyenlidir. Onun üzerinde $h \neq 0$ olmak üzere $s = g / h$'dir. O zaman her $a \in X$ için $g(a)^2 = a \, h(a)^2$'dir, dolayısıyla @prop:idom-roots gereğince polinom olarak $g^2 = x h^2$ olur. Burada $h$ sıfır polinomu değildir, dolayısıyla $g$ de değildir. $2 \deg g$ derecesi çift sayı, $1 + 2 \deg h$ derecesi tek sayıdır. Bu bir çelişkidir.
:::

::: solution exr:acfm-automorphisms
Bir önceki çözümdeki gibi, sonlu tümleyenli bir $U$ kümesi ve $U$ üzerinde $h \neq 0$ ve $\sigma = g / h$ olan $g, h \in \mathbb{C}[x]$ vardır. $g$ ile $h$'yi bir en büyük ortak bölenleriyle sadeleştiririz, dolayısıyla $g$ ile $h$'nin ortak kökü yoktur.

*$h$ bir sabittir.* Sonlu sayıda $a$ dışında hem $a$ hem de $a + 1$, $U$ içindedir ve $\sigma(a + 1) = \sigma(a) + 1$'dir. Demek ki
$$ g(x + 1) \, h(x) = (g(x) + h(x)) \, h(x + 1) $$
eşitliği sonsuz sayıda noktada, dolayısıyla polinom olarak geçerlidir. $b$, $h$'nin bir kökü olsun. $x = b$'de sol taraf $0$'dır, dolayısıyla $g(b) h(b + 1) = 0$ olur. $g(b) \neq 0$ olduğundan $b + 1$, $h$'nin bir köküdür. O zaman $b, b + 1, b + 2, \dots$ sonsuz sayıda köktür ve bu imkânsızdır.

*$U$ üzerinde $\sigma(a) = a$'dır.* Demek ki bir $r$ polinomu için $U$ üzerinde $\sigma = r$'dir ve yukarıdaki gibi $r(x + 1) = r(x) + 1$ olur. O zaman $q = r - x$, bütün $n \geq 0$ tam sayıları için $q(n) = q(0)$ koşulunu sağlar, dolayısıyla $q$ bir $d$ sabitidir. Sonlu sayıda $a$ dışında hem $a$ hem de $a^2$, $U$ içindedir. O zaman $\sigma(a^2) = \sigma(a)^2$, $a^2 + d = a^2 + 2 a d + d^2$ verir. $a$'ya göre bir polinom özdeşliği olarak bu $2 d = 0$ verir, dolayısıyla $d = 0$ olur.

*Bütün $a$'lar.* Her $a$ için $a + n \in U$ olan bir $n$ tam sayısı vardır. O zaman $\sigma(a) = \sigma(a + n) - n = a$ olur.
:::

::: solution exr:acfm-lines
$v = (a, b)$ için $\ell_v = b x - a y$ olsun. $\ell_v$'nin $K^2$ içindeki sıfır kümesi $K v$ doğrusudur. $n$ farklı doğru veren bir $w = (v_1, \dots, v_n)$ sıralısı için $H_w = \ell_{v_1} \cdots \ell_{v_n}$ olsun. Bunun $x^n, x^{n - 1} y, \dots, y^n$'ye ait katsayıları $K^{n + 1}$ içinde sıfırdan farklı bir sıralıdır. $d_w$, bu sıralının sıfırdan farklı ilk bileşenine bölünmüş hâli olsun. Öteki sınıf için kod $0 \in K^{n + 1}$ olsun.

$v'$, $c \neq 0$ ile $c v$ ise $\ell_{v'} = c \, \ell_v$ olur. Demek ki aynı doğru kümesini veren sıralılar orantılı çarpımlar ve aynı $d_w$'yi verir. Tersine, $H_w$'nin sıfır kümesi $w$'nin doğrularının birleşimidir. $d_w = d_{w'}$ ise iki çarpımın sıfır kümesi aynıdır. $0$'dan geçen sonlu sayıda doğrunun birleşimi içindeki, $0$'dan geçen bir doğru bunlardan biridir, çünkü farklı iki böyle doğru yalnızca $0$'da kesişir. Demek ki $w$ ile $w'$ aynı doğru kümesini verir.

$\psi(w, z)$ şu iki şeyden birini söylesin. Ya $w$, $n$ farklı doğru verir, $z$'nin sıfırdan farklı ilk bileşeni $1$'dir ve $H_w$'nin katsayıları bir $c \neq 0$ için $c z$'dir. Ya da $w$, $n$ farklı doğru vermez ve $z = 0$'dır. Bu bir formüldür ve $\psi(K, d_w)$, $w$'nin sınıfıdır. $\psi(K, z)$, $w$'nin sınıfıysa $z = d_w$'dir: $n$ farklı doğru için $z$, $d_w$'nin sıfırdan farklı ilk bileşeni $1$ olan bir katıdır, öteki sınıf için ise $z = 0$'dır. @lem:mstr-codes gereğince $d_w$ bir koddur.
:::

::: solution exr:acfm-rational-cube
$x < y$ ise $y^3 - x^3 = (y - x)(x^2 + x y + y^2)$'dir ve $x = y = 0$ olmadıkça $x^2 + x y + y^2 = (x + y/2)^2 + 3 y^2 / 4 > 0$'dır. Demek ki dönüşüm birebirdir. $p$ ile $q$ aralarında asal olmak üzere $(p/q)^3 = 2$ olduğunu varsayalım. O zaman $p^3 = 2 q^3$'tür, dolayısıyla $p$ çift sayıdır, $8$, $2 q^3$'ü böler ve $q$ da çift sayıdır. Demek ki $2$'nin ters görüntüsü yoktur.

İspat $\operatorname{ACF}_0 \models \tau$ olduğunu gösterir, sonra $K$'nin $\operatorname{ACF}_0$'ın bir modeli olduğunu kullanır. $\mathbb{Q}$ cismi böyle bir model değildir ve $\tau$ onda yanlıştır.
:::

::: solution exr:acfm-real-line
Sabit bir dönüşüm birebir değildir, dolayısıyla $f$ sabit değildir. $\deg f$'nin çift sayı olduğunu varsayalım ve baş katsayı pozitif olsun. O zaman $f(M) > f(0)$ ve $f(-M) > f(0)$ olan bir $M > 0$ vardır. $v = \min(f(M), f(-M))$ olsun. Ara değer teoremi gereğince $f$, $v$ değerini hem $[-M, 0)$ üzerinde hem de $(0, M]$ üzerinde alır ve bu, birebir olmasıyla çelişir. Negatif bir baş katsayı durumu $-f$ ile aynıdır. Demek ki $\deg f$ tek sayıdır. O zaman $f(x)$ bir uçta $+\infty$'a, öteki uçta $-\infty$'a gider. Her $c$ için $f(x_1) < c < f(x_2)$ olan $x_1, x_2$ vardır ve ara değer teoremi gereğince $f(x) = c$ olan bir $x$ vardır. $\mathbb{Q}$ için ifade @exr:acfm-rational-cube gereğince yanlıştır.
:::

::: solution exr:acfm-five
`acf` paketinin `IsBijection` fonksiyonu, bir polinomun $\mathbb{F}_p$ üzerindeki değer tablosunu hesaplar.

```go file=examples/F8/acf/acfm_example_test.go region=five
for p := int64(2); p < 50; p++ {
    if big.NewInt(p).ProbablyPrime(0) && acf.IsBijection([]int64{0, 1, 0, 0, 0, 1}, p) {
        fmt.Println(p)
    }
}
```

Program $3$ ve $5$ yazdırır. $\overline{\mathbb{F}_p}$ üzerinde $x^5 + x = x (x^4 + 1)$'dir. $x^4 + 1$ polinomunun cebirsel kapalı cisimde bir $r$ kökü vardır ve $r \neq 0$'dır. O zaman $r^5 + r = 0 = 0^5 + 0$ olur, dolayısıyla dönüşüm birebir değildir.
:::

::: solution exr:acfm-onto-only
Cebirsel kapalı bir cisimde her $c$'nin bir karekökü vardır ve karakteristik $2$ değilken $1 \neq -1$'dir. Demek ki $x \mapsto x^2$, $\mathbb{C}$ içinde ve $p$ tek sayı iken $\overline{\mathbb{F}_p}$ içinde örtendir ve birebir değildir. “Örten ise birebirdir” cümlesi daha $\overline{\mathbb{F}_p}$ içinde yanlıştır, dolayısıyla ispat orada bozulmak zorundadır.

İspat sonlu $F$ cisminde bozulur. “$g$, $Y$ üzerine örtendir”den $g$'nin $Y \cap F^n$'yi $Y \cap F^n$ üzerine gönderdiği sonucunu çıkaramayız, çünkü $F^n$'nin bir noktasının ters görüntüsü $F^n$ içinde olmayabilir. Örneğin $-1 \in \mathbb{F}_3$'ün ters görüntüleri $\pm i \in \mathbb{F}_9 \setminus \mathbb{F}_3$'tür.
:::

::: solution exr:acfm-degree-one
1. Bütün $f_i$'ler $0$ ise her nokta bir ortak sıfırdır. Aksi hâlde $u$, $f_i$'lerin $K[x]$ içindeki bir en büyük ortak böleni olsun. $u$'nun $\overline{K}$ içindeki bir kökü bir ortak sıfırdır, dolayısıyla $u$ bir sabittir ve bazı $h_i$'ler için $1 = \sum_i h_i f_i$ olur. $f_1$'in derecesi en büyük olan $d_1$ olsun. $d_1 = 0$ ise $g_1 = 1/f_1$ alın. $d_1 \geq 1$ olsun. $i \geq 2$ için bölün: $\deg g_i < d_1$ olmak üzere $h_i = q_i f_1 + g_i$. O zaman $g_1 = h_1 + \sum_{i \geq 2} q_i f_i$ ile $1 = g_1 f_1 + \sum_{i \geq 2} g_i f_i$ olur. $g_1 f_1 = 1 - \sum_{i \geq 2} g_i f_i$ eşitliğinin sağ tarafının derecesi en çok $2 d_1 - 1$'dir, dolayısıyla $\deg g_1 \leq d_1 - 1 \leq d - 1$ olur.
2. $d \geq 2$ olsun ve $\deg g_2 \leq d - 2$ ile $g_1 x^d + g_2 (x - 1) = 1$ olduğunu varsayalım. O zaman $x^d$, derecesi en çok $d - 1$ olan $g_2 (x - 1) - 1$'i böler. Demek ki $g_2 (x - 1) = 1$ olur ve bu imkânsızdır. $d = 1$ için $0$ sınırı mümkün olan en küçük sınırdır.
:::

::: solution exr:acfm-fixed-point
$g_1, \dots, g_N$, $G$'nin elemanları olsun ve $\delta$, $u \mapsto g_i u$ dönüşümlerinin dereceleri için bir sınır olsun. Derecesi en çok $\delta$ olan bir polinom dönüşümü sonlu sayıda katsayıyla verilir. $\sigma$ şu cümle olsun: $\phi_1, \dots, \phi_N$ gibi $N$ tane böyle dönüşümün bütün katsayıları için, $g_i g_j = g_k$ olduğunda her noktada $\phi_i \circ \phi_j = \phi_k$ ise ve $g_i = 1$ için $\phi_i$ birim dönüşüm ise bütün $\phi_i$'lerin sabit bıraktığı bir nokta vardır. Asal ya da $0$ olan her $\ell \neq p$ için $\operatorname{ACF}_\ell \models \sigma$ olduğunu gösteririz.

$\ell \neq p$ asal olsun ve $\overline{\mathbb{F}_\ell}$ içinde varsayımı sağlayan katsayılar alın. @prop:aclo-fpbar gereğince bunlar sonlu bir $\mathbb{F}_{q_0}$ cisminin içindedir. $q = q_0^{p - 1}$ olsun. O zaman $\mathbb{F}_{q_0} \subseteq \mathbb{F}_q$'dur ve $p$, $q_0$'ı bölmediğinden Fermat'nın küçük teoremi gereğince $q \equiv 1 \pmod p$ olur. Dönüşümler $\mathbb{F}_q^n$'yi kendi içine gönderir, dolayısıyla $G$ bu sonlu küme üzerinde etki eder. Bir yörüngenin $|G| / |G_u|$ noktası vardır ve bu $p$'nin bir kuvvetidir. Demek ki sabit noktaların sayısı $\equiv q^n \equiv 1 \pmod p$'dir ve en az bir nokta sabittir. Demek ki $\overline{\mathbb{F}_\ell} \models \sigma$ ve @cor:acfm-complete gereğince $\operatorname{ACF}_\ell \models \sigma$ olur. Bu, sonsuz sayıda asal için geçerli olduğundan @thm:acfm-lefschetz gereğince $\operatorname{ACF}_0 \models \sigma$ olur.
:::

::: solution exr:acfm-inverse-p
1. @thm:acfm-inverse ispatını izleyin. $g$ tersi @thm:acfm-ax-grothendieck gereğince vardır. Her $j$ için @thm:acfm-functions, $e_j$'yi ve $g_j^{p^{e_j}} = P_i / Q_i$ olan parçaları verir. Aynı adımlar polinom olarak $x_j^{p^{e_j}} Q(f(x)) = P(f(x))$ verir ve $P$ ile $Q$'nun ortak asal çarpanı olmadığını varsayabiliriz. $Q(y) = 0$ ise $P(y) = 0$'dır ve Nullstellensatz, $Q$'nun bir sabit olduğunu gösterir. Demek ki $g_j^{p^{e_j}}$, $P / Q$ polinomudur. $e = \max_j e_j$ olsun. O zaman her $j$ için $g_j^{p^e} = (P/Q)^{p^{e - e_j}}$ bir polinomdur.
2. $y^p + x = y'^p + x$ ise $(y - y')^p = 0$'dır, dolayısıyla $f$ birebirdir. Tersi $g(u, v) = (u, (v - u)^{1/p})$'dir ve $g_2^p = v - u$'dur, dolayısıyla $e = 1$ olur. $e = 0$ durumu imkânsızdır. $g_2$ bir $P(u, v)$ polinomu olsaydı bütün $v$'ler için, dolayısıyla polinom olarak $P(0, v)^p = v$ olurdu. Sol tarafın derecesi $p$'nin bir katıdır.
:::

::: solution exr:acfm-lean
$f - c$'nin derecesi $0$ olsaydı bir sabit olurdu ve $f(0) = f(1)$ olurdu. $0 \neq 1$ olduğundan bu, birebir olmasıyla çelişir. Demek ki $f - c$'nin bir $x$ kökü vardır ve $f(x) = c$ olur.

```lean
import Mathlib.FieldTheory.IsAlgClosed.Basic

theorem surjective_of_injective_eval {K : Type*} [Field K] [IsAlgClosed K]
    (f : Polynomial K) (hf : Function.Injective fun x => f.eval x) :
    Function.Surjective fun x => f.eval x := by
  intro c
  have hdeg : (f - Polynomial.C c).degree ≠ 0 := by
    intro h0
    have h := Polynomial.eq_C_of_degree_eq_zero h0
    have h01 : f.eval 0 = f.eval 1 := by
      have e0 := congrArg (Polynomial.eval (0 : K)) h
      have e1 := congrArg (Polynomial.eval (1 : K)) h
      simp only [Polynomial.eval_sub, Polynomial.eval_C] at e0 e1
      linear_combination e0 - e1
    exact zero_ne_one (hf h01)
  obtain ⟨x, hx⟩ := IsAlgClosed.exists_root (f - Polynomial.C c) hdeg
  refine ⟨x, ?_⟩
  simpa [Polynomial.IsRoot, sub_eq_zero] using hx
```

`h` adımı, $f - c$'yi, $0$ dereceli katsayısıyla sabit polinom olarak yazar. `e0` ve `e1` satırları bunun $0$'daki ve $1$'deki değerini hesaplar, `linear_combination` da bunları birbirinden çıkarır. Son iki satır kökü alır ve $f(x) - c = 0$'ı $f(x) = c$'ye dönüştürür. İspat, kullandığımız Mathlib sürümünde doğrulanır.
:::
