---
title: Merkezler ve sabit noktalar
source: content/G17-geometric-group-theory/09-cat-zero-spaces/03-catz-centres.md
source_hash: "8bba5a27"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Aynı yarıçaplı iki yuvar bir $Y$ kümesini içeriyorsa, merkezlerinin orta noktası etrafındaki daha küçük bir yuvar da onu içerir (@fig:catz-centre). CN eşitsizliği gereğince, $Y \subseteq B(x, r) \cap B(x', r)$ ise ve $m$, $[x, x']$ parçasının orta noktasıysa, şu geçerlidir:
$$ d(m, y)^2 \leq r^2 - \tfrac14 d(x, x')^2 \qquad \text{şu noktaların hepsi için: } y \in Y . $$ {#eq:catz-smaller-ball}

::: figure fig:catz-centre {fig=g17-catz-centre width=0.8}
Yarıçapı $1.5$ olan ve $x, x'$ merkezleri arasındaki uzaklık $1.8$ olan iki çember ile her ikisinin de içinde kalan bir $Y$ kümesi. Bu küme, $m$ orta noktası etrafındaki $1.2$ yarıçaplı yuvarın da içindedir.
:::

::: proposition prop:catz-centre (Sınırlı bir kümenin merkezi)
$X$ bir tam CAT(0) uzayı olsun, $Y \subseteq X$ sınırlı olsun ve boş olmasın, $r_Y$ de bir $x \in X$ için $Y \subseteq B(x, r)$ olan bütün $r$ sayılarının en büyük alt sınırı olsun. $Y \subseteq B(c_Y, r_Y)$ olan tek bir $c_Y$ noktası vardır.
:::

::: proof
$Y \subseteq B(x, r) \cap B(x', r)$ ise, @eq:catz-smaller-ball eşitsizliği ve $r_Y$'nin seçimi $r_Y^2 \leq r^2 - \frac14 d(x, x')^2$ verir, yani
$$ d(x, x')^2 \leq 4(r^2 - r_Y^2) . $$
$r = r_Y$ için bu, en çok bir merkez olduğunu gösterir. Şimdi $Y \subseteq B(x_n, r_n)$ ve $r_n \to r_Y$ olacak şekilde $x_n$ noktaları ve $r_n$ yarıçapları seçelim. $k, n \geq N$ için $d(x_k, x_n)^2 \leq 4(\max(r_k, r_n)^2 - r_Y^2)$ olur ve bu, büyük $N$ için küçüktür. Demek ki $(x_n)$ bir Cauchy dizisidir. $X$ tam olduğundan dizinin bir $c_Y$ limiti vardır ve her $y \in Y$ için $d(c_Y, y) = \lim d(x_n, y) \leq r_Y$ olur.
:::

$c_Y$ noktasına $Y$ için **sınırlı kümenin çevrel merkezi** (circumcentre of a bounded set) denir, $r_Y$ ise $Y$'nin çevrel yarıçapıdır. Bir hiperbolik uzayda merkezler yalnızca sınırlı bir hata farkıyla biriciktir (@lem:hypg-quasi-centre). Burada ise $Y$'nin her simetrisi merkezi sabit bırakmak zorundadır.

::: theorem thm:catz-fixed-point (Sabit nokta teoremi)
Bir $G$ grubu bir $X$ tam CAT(0) uzayı üzerinde etki etsin ve bir $Gx$ yörüngesinin sınırlı olduğunu varsayalım. O zaman $G$'nin bütün elemanlarının sabit bıraktığı noktaların kümesi boş değildir, kapalıdır ve dışbükeydir. Özel olarak, $X$ üzerinde etki eden her sonlu grubun bir sabit noktası vardır.
:::

::: proof
$Y = Gx$ olsun ve $c$ onun merkezi olsun. $g \in G$ için $gY = Y$ olur, dolayısıyla $Y = gY \subseteq B(gc, r_Y)$. Biriciklik gereğince $gc = c$ olur. Her $g$ sürekli olduğundan sabit noktaların kümesi kapalıdır. $g$, $y$ ve $z$ noktalarını sabit bırakıyorsa, $[y, z]$ jeodeziğini $y$'den $z$'ye giden bir jeodeziğe gönderir. Bu aynı jeodeziktir, dolayısıyla $g$ onun her noktasını sabit bırakır.
:::

Tamlık gereklidir. Yalnızca sonlu sayıda terimi $0$'dan farklı olan bütün gerçek dizilerin $X$ uzayının bir iç çarpımı vardır, ama bu uzay tam değildir. $G$, $v_n$ terimi yerine $2 \cdot 2^{-n} - v_n$ yazan $g_n$ dönüşümleri tarafından üretilsin. $0$'ın yörüngesi sınırlıdır. Bir sabit noktada her $n$ için $v_n = 2^{-n}$ olurdu ve bu dizi $X$'te değildir.

::: lemma lem:catz-proper (Geometrik etkiler has uzaylar gerektirir)
Bir $G$ grubu bir $X$ metrik uzayı üzerinde geometrik olarak etki ediyorsa, $X$ hastır, dolayısıyla tamdır da.
:::

::: proof
$K$, $X = \bigcup_{g \in G} gK$ olan kompakt bir küme olsun ve $B$ bir kapalı yuvar olsun. Daha büyük bir $B'$ yuvarı $B$ ve $K$ kümelerini içerir. $gK \cap B \neq \emptyset$ ise $gB' \cap B' \neq \emptyset$ olur ve bu yalnızca sonlu sayıda $g$ için geçerlidir. Demek ki $B$, sonlu sayıda kompakt $gK$ kümesinin birleşiminin kapalı bir alt kümesidir ve kompakttır.
:::

::: corollary cor:catz-finite-subgroups (Sonlu alt gruplar)
Bir $G$ grubu bir $X$ CAT(0) uzayı üzerinde geometrik olarak etki etsin. O zaman $G$'nin sonlu alt gruplarının yalnızca sonlu sayıda eşlenik sınıfı vardır.
:::

::: proof
$K$, $X = \bigcup gK$ olan kompakt bir küme olsun ve $B$, $K$'yi içeren bir yuvar olsun. $E = \{ g \in G : gB \cap B \neq \emptyset \}$ kümesi sonludur. @lem:catz-proper ve @thm:catz-fixed-point gereğince sonlu bir $F$ alt grubu bir $x \in X$ noktasını sabit bırakır. $g \in G$ ve $y \in K$ olmak üzere $x = gy$ olsun. O zaman $g^{-1}Fg$, $y$'yi sabit bırakır, dolayısıyla $g^{-1}Fg \subseteq E$ olur. Sonlu bir kümenin yalnızca sonlu sayıda alt kümesi vardır.
:::

## İzdüşümler

Aynı akıl yürütme, dışbükey bir kümenin verilen bir noktaya en yakın noktasını bulur.

::: proposition prop:catz-projection (En yakın nokta)
$X$ bir CAT(0) uzayı olsun ve $C \subseteq X$ dışbükey ve tam olsun, boş olmasın.

1. Her $x \in X$ için $d(x, \pi(x)) = \inf_{y \in C} d(x, y)$ olan tek bir $\pi(x) \in C$ noktası vardır.
2. $y \in C$ için $d(x, y)^2 \geq d(x, \pi(x))^2 + d(\pi(x), y)^2$ olur.
3. Her $x, x' \in X$ için $d(\pi(x), \pi(x')) \leq d(x, x')$ olur.
:::

::: proof
1. $\rho$ bu en büyük alt sınır olsun. $y, y' \in C$ noktaları $d(x, y), d(x, y') \leq r$ koşulunu sağlıyorsa, orta noktaları $C$'nin içindedir. Dolayısıyla @eq:catz-cn eşitsizliği $\rho^2 \leq r^2 - \frac14 d(y, y')^2$ verir ve @prop:catz-centre için yaptığımız gibi devam ederiz.
2. $c \colon [0, L] \to C$, $\pi(x)$'ten $y$'ye giden jeodezik olsun ve $f(s) = d(x, c(s))^2 - s^2$ olsun. Bu fonksiyon dışbükeydir ve $\pi(x)$ en yakın nokta olduğundan $f(s) \geq f(0) - s^2$ olur. $0 < s \leq L$ için dışbükeylik $\frac{f(L) - f(0)}{L} \geq \frac{f(s) - f(0)}{s} \geq -s$ verir. $s \to 0$ olsun. O zaman $f(L) \geq f(0)$ olur ve iddia budur.
3. $p = \pi(x)$ ve $p' = \pi(x')$ diyelim. Madde 2 gereğince $x, p, p', x'$ dörtgeninin köşegenleri şunu sağlar:
$$ d(x, p')^2 + d(x', p)^2 \geq d(x, p)^2 + d(x', p')^2 + 2d(p, p')^2 . $$
@eq:catz-four-points eşitsizliği gereğince sol taraf en çok $d(x, p)^2 + d(p, p')^2 + d(p', x')^2 + d(x', x)^2$ olur. Dolayısıyla $d(p, p')^2 \leq d(x, x')^2$ olur.
:::

$C$ bir Hilbert uzayının kapalı bir alt uzayıysa, @thm:hilb-decomposition madde 1 ve 2'yi içerir ve madde 2 bir eşitliktir.

::: check chk:catz-centres
1. Düzlemde bir karenin dört köşesinin ve bacakları $1$, $2$ ve $3$ olan bir üçayağın üç ucunun merkezini ve çevrel yarıçapını bulun.
2. $C$ bir ağaçta bir jeodezik doğru, $x$ de onun dışında bir nokta olsun. $\pi(x)$'i betimleyin. Hangi $y \in C$ için @prop:catz-projection önermesinin 2 numaralı maddesi bir eşitliktir?
:::
