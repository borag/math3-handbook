---
title: "Birebir olan örtendir"
source: content/F8-model-theory/05-algebraically-closed-fields/09-acfm-ax-grothendieck.md
source_hash: "6e24e338"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

F2, her birebir $\mathbb{C}^n \to \mathbb{C}^n$ polinom dönüşümünün örten olduğunu ispatladı (@prop:dfn-ax-grothendieck). Bu bölümün araçları daha fazlasını verir. Dönüşümün yalnızca tanımlanabilir olması yeter, tanım kümesi herhangi bir tanımlanabilir küme olabilir ve cisim herhangi bir cebirsel kapalı cisim olabilir. Bu, **Ax-Grothendieck teoremi**dir (Ax-Grothendieck theorem). $0$ karakteristiğinde birebir bir polinom dönüşümünün tersini de buluruz.

## Teorem

::: theorem thm:acfm-ax-grothendieck (Ax-Grothendieck teoremi)
$K$ cebirsel kapalı bir cisim, $X \subseteq K^n$ tanımlanabilir ve $f \colon X \to X$ tanımlanabilir ve birebir olsun. O zaman $f$, $X$ üzerine örtendir.
:::

İspat F2'deki planı izler ve yeni olan kısım, sonlu cisimlerdeki adımdır. F2, sonlu bir $F$ cisminin elemanlarının toplamlarının ve çarpımlarının $F$ içinde olduğunu kullandı. Tanımlanabilir bir dönüşüm toplamlardan ve çarpımlardan kurulmaz; bunların yerine @thm:acfm-closure teoremini kullanırız.

::: proof
$\varphi(x, z)$, $X$'i, $\gamma(x, y, z)$ de $f$'nin grafiğini, $z$ yerine $b$ parametreleriyle tanımlasın. $\tau$ şunu söyleyen cümle olsun: her $z$ için, $\gamma(x, y, z)$, $\varphi(K, z)$'den $\varphi(K, z)$'ye birebir bir dönüşümün grafiği ise bu dönüşüm $\varphi(K, z)$ üzerine örtendir. $\tau$, $K$ içinde geçerliyse $z = b$ için de geçerlidir ve bu teoremdir. Her cebirsel kapalı cismin $\tau$'yu sağladığını gösteririz.

*$\overline{\mathbb{F}_p}$ cebirsel kapanışı.* $c$, $\tau$'nun varsayımının sağlandığı bir $z$ değeri olsun; dönüşüm $g$ ve $Y = \varphi(\overline{\mathbb{F}_p}, c)$ olsun. $y \in Y$ olsun. @prop:aclo-fpbar gereğince $\overline{\mathbb{F}_p}$, sonlu cisimlerin bir birleşimidir, dolayısıyla $c$ ile $y$ aynı sonlu $F$ alt cisminin içindedir. $a \in Y \cap F^n$ için $g(a)$ noktası, $\gamma(a, y', c)$ olan tek $y'$'dür, dolayısıyla bileşenleri $\operatorname{dcl}(F)$ içindedir. Sonlu bir cisim mükemmeldir (@thm:sepn-perfect-fields), dolayısıyla @thm:acfm-closure teoreminin 3. maddesi gereğince $\operatorname{dcl}(F) = F$ olur. Demek ki $g$, sonlu $Y \cap F^n$ kümesini kendi içine gönderir ve orada birebirdir. Güvercin yuvası ilkesi gereğince $Y \cap F^n$ üzerine örtendir ve $y$'nin bir ters görüntüsü vardır.

*Bütün cebirsel kapalı cisimler.* Her $p$ asalı için $\overline{\mathbb{F}_p} \models \tau$'dur ve $\operatorname{ACF}_p$ tamdır (@cor:acfm-complete). Demek ki her $p$ için $\operatorname{ACF}_p \models \tau$ ve @thm:acfm-lefschetz gereğince $\operatorname{ACF}_0 \models \tau$ olur.
:::

::: example ex:acfm-ax-grothendieck (Varsayımı sağlayan ve sağlamayan dönüşümler)
1. $K^2$'nin $(x, y) \mapsto (x, xy)$ dönüşümü birebir değildir, çünkü her $(0, y)$'yi $(0, 0)$'a gönderir; örten de değildir: @ex:acfm-shadows gereğince görüntüsü $\{u \neq 0\} \cup \{(0, 0)\}$'dır.
2. $X = \{(x, y) : x \neq 0\}$ üzerinde aynı dönüşüm birebirdir ve $X$'i $X$ üzerine gönderir; tersi, @ex:acfm-functions örneğindeki $(u, v) \mapsto (u, v / u)$'dur. Teorem bu kısıtlamaya uygulanır ve ters bir polinom dönüşümü değildir.
3. $x \mapsto x^3$ dönüşümü, @ex:acfm-lefschetz-limits gereğince $\overline{\mathbb{F}_3}$ üzerinde birebirdir ve başka hiçbir $\overline{\mathbb{F}_p}$ üzerinde birebir değildir. @fig:acfm-cubes içindeki resmin gösterdiği gibi, sonlu bir cisim üzerinde ancak ve ancak birebir ise örtendir.
:::

::: figure fig:acfm-cubes {fig=f8-acfm-cubes width=0.95}
$\mathbb{F}_5$, $\mathbb{F}_7$ ve $\mathbb{F}_{11}$ üzerinde $x \mapsto x^3$ dönüşümü. $\mathbb{F}_5$ ve $\mathbb{F}_{11}$ üzerinde her değerin tam olarak bir ters görüntüsü vardır. $\mathbb{F}_7$ üzerinde değerler yalnızca $0$, $1$ ve $6$'dır ve dört elemanın ters görüntüsü yoktur. Resim, ispatın yine gerek duyduğu, her karakteristikteki daha büyük sonlu cisimleri göstermez.
:::

## Ters dönüşüm

$0$ karakteristiğinde bir polinom dönüşümü için tersin ne olduğunu söyleyebiliriz. Polinomlar hakkında bir olgu kullanırız: sonsuz bir $K$ cismi üzerinde sıfırdan farklı bir $P \in K[x_1, \dots, x_n]$, en az bir noktada $0$ değildir. $n = 1$ için bu @prop:idom-roots önermesidir. $n > 1$ için en az bir $P_i \neq 0$ olmak üzere $P = \sum_i P_i x_n^i$ yazın, tümevarımla $P_i(a) \neq 0$ olan bir $a \in K^{n - 1}$ seçin ve $P(a, x_n)$ için $n = 1$ durumunu kullanın. Demek ki $K^n$'nin her noktasında $0$ olan bir polinom sıfır polinomudur.

::: theorem thm:acfm-inverse (Birebir ve örten bir polinom dönüşümünün tersi)
$K$, karakteristiği $0$ olan cebirsel kapalı bir cisim ve $f \colon K^n \to K^n$ birebir bir polinom dönüşümü olsun. O zaman $f$ örtendir ve tersi bir polinom dönüşümüdür.
:::

::: proof
@thm:acfm-ax-grothendieck gereğince $f$ örtendir. $g$ onun tersi, $k$ da $f$'nin katsayılarının ürettiği alt cisim olsun. $g$'nin grafiği $\{(y, x) : f(x) = y\}$'dir, dolayısıyla $g$, $k$ üzerinde tanımlanabilirdir. Bir $j \leq n$ sabitleyin. $0$ karakteristiğinde $e = 0$ ile @thm:acfm-functions gereğince, birleşimi $K^n$ olan ayrık $X_1, \dots, X_s$ parçaları ve $X_i$ üzerinde $Q_i \neq 0$ ve $g_j = P_i / Q_i$ olan $P_i$ ve $Q_i$ polinomları vardır.

*En az bir parça, $h \neq 0$ olan bir $\{h \neq 0\}$ kümesini içerir.* Her parça, $Z(f_1, \dots, f_r) \cap \{h \neq 0\}$ kümelerinin sonlu bir birleşimidir. Hiçbir parçanın, $h \neq 0$ olan bir $\{h \neq 0\}$ kümesini içermediğini varsayalım. O zaman bu kümelerin her birinde ya en az bir $f_l \neq 0$ vardır ya da küme, $h = 0$ olan $\{h \neq 0\}$, yani boş kümedir. Demek ki $K^n$, sıfırdan farklı bu $f_l$'lerin sıfır kümelerinin birleşiminin içindedir. O zaman bunların çarpımı, $K^n$ üzerinde $0$ olan sıfırdan farklı bir polinomdur ve bu imkânsızdır. Demek ki bir $X_i$ parçası, $h \neq 0$ olan bir $\{h \neq 0\}$ kümesini içerir. $P = P_i$ ve $Q = Q_i$ olsun. O zaman $Q \neq 0$'dır.

*Bir polinom özdeşliği.* $h(f(x)) \neq 0$ ise $f(x) \in X_i$ ve $x_j = g_j(f(x)) = P(f(x)) / Q(f(x))$ olur. Demek ki
$$ x_j \, Q(f(x)) \, h(f(x)) = P(f(x)) \, h(f(x)) $$
eşitliği bütün $x \in K^n$ için geçerlidir, çünkü $h(f(x)) = 0$ ise iki taraf da $0$'dır. İki taraf da $x$'in polinomudur, dolayısıyla polinom olarak eşittir. $f$ örten olduğundan ve $h$ en az bir noktada $0$ olmadığından $h \circ f$ sıfır polinomu değildir. Onu $K[x]$ tamlık bölgesinde sadeleştirir ve $x_j \, Q(f(x)) = P(f(x))$ elde ederiz.

*$Q$ bir sabittir.* $K[y]$ UFD'sinde (@cor:pring-z-ufd) $c$, $P$ ile $Q$'nun bir en büyük ortak böleni olsun. O zaman yukarıdaki gibi $c \circ f \neq 0$'dır ve onu sadeleştirebiliriz. Demek ki $P$ ile $Q$'nun ortak asal çarpanı olmadığını varsayabiliriz. $Q(y) = 0$ ise $y = f(x)$ yazın. O zaman $P(y) = x_j Q(y) = 0$ olur. Demek ki $P$, $Q$'nun sıfır kümesi üzerinde $0$'dır. $Q$'nun sabit olmadığını varsayalım ve $\pi$, $Q$'nun bir asal çarpanı olsun. O zaman $P$, $(\pi)$ idealinin sıfır kümesi üzerinde $0$'dır ve @thm:acfm-nullstellensatz teoreminin 2. maddesi gereğince bir $m$ için $P^m \in (\pi)$ olur. Bir UFD'nin indirgenemez elemanları asaldır (@prop:ufd-ufd-irreducible-prime), dolayısıyla $\pi$, $P$'yi böler. Bu, $P$ ile $Q$'nun seçimiyle çelişir.

Demek ki $Q$ sıfırdan farklı bir sabittir ve bütün $x$'ler için $x_j = (P / Q)(f(x))$ olur. $f$ örten olduğundan $g_j = P / Q$ bir polinomdur.
:::

İfade $p$ karakteristiğinde geçerli değildir. $x \mapsto x^p$ Frobenius dönüşümü, $\overline{\mathbb{F}_p}$'nin birebir bir polinom dönüşümüdür. @ex:acfm-functions gereğince tersi olan $x \mapsto x^{1/p}$ bir polinom değildir. Kısım 5.6'daki teorem $e > 0$ ile $p$ karakteristiğindeki doğru biçimi verir ve @exr:acfm-inverse-p bunu sorar.

::: check chk:acfm-ax-grothendieck
1. $(x, y) \mapsto (x, y + x^2)$'nin $\mathbb{C}^2$'den kendisine birebir ve örten bir dönüşüm olduğunu gösterin ve tersini bulun.
2. @thm:acfm-ax-grothendieck ispatı, sonlu $F$ cisminin mükemmel olduğunu nerede kullanır?
3. Hangi $q \in \{4, 8, 9, 13, 16\}$ için $x \mapsto x^3$, $\mathbb{F}_q$'dan kendisine birebir ve örtendir?
:::
