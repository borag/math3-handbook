---
title: "Sonlu dönüşümler"
source: content/N15-several-complex-variables/09-coherent-sheaves/07-ochr-finite.md
source_hash: "faf1d4f5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$F : X \to Y$ karmaşık analitik uzayların holomorf bir dönüşümü ve $\mathcal{F}$ bir $\mathcal{O}_X$-modülleri demeti olsun. $F_\ast\mathcal{F}$ [[direct-image-sheaf|direkt görüntüsünün]] $V \subseteq Y$ üzerindeki kesitleri $\mathcal{F}(F^{-1}(V))$'dir (@def:shv-images). Bu bir $\mathcal{O}_Y$-modülleri demetidir: $V$ üzerindeki bir $g$ fonksiyonu $F^{\#}(g)$ ile etki eder. $X = \mathbb{C}$ ve $Y$ bir nokta ise $F_\ast\mathcal{O}_X$, sonsuz boyutlu $\mathcal{O}(\mathbb{C})$ vektör uzayıdır, dolayısıyla koherent değildir. Sonlu dönüşümler için bu olamaz.

@def:aset-finite tanımındaki gibi, karmaşık analitik uzayların holomorf bir dönüşümü [[proper-map|has]] ise ve lifleri sonluysa *sonludur*.

::: theorem thm:ochr-finite (Sonlu dönüşümler) {lean="none: rests on lem:ochr-projection"}
$F : X \to Y$ karmaşık analitik uzayların sonlu bir holomorf dönüşümü olsun.

1. Her $\mathcal{F}$ $\mathcal{O}_X$-modülleri demeti ve her $y \in Y$ için filizler şu izomorfizmayı verir:
$$ (F_\ast\mathcal{F})_y \cong \prod_{x \in F^{-1}(y)} \mathcal{F}_x . $$ {#eq:ochr-finite-stalk}
Demek ki $F_\ast$ tam dizileri tam dizilere gönderir.
2. $\mathcal{F}$, $X$ üzerinde koherent bir demetse $F_\ast\mathcal{F}$, $Y$ üzerinde koherent bir demettir.
:::

Ana durum, $\mathcal{F}$'nin bir polinomun sıfırları üzerinde bulunduğu, bir değişken boyunca bir izdüşümdür. Önce 1. maddeyi, sonra bu durumu ispatlar, ardından 2. maddeyi ona indirgeriz.

::: proof
*Madde 1.* $F^{-1}(y) = \{x_1, \dots, x_s\}$ olsun ve $U_1, \dots, U_s$ bu noktaların ayrık açık komşulukları olsun. $K$, $y$'nin kompakt bir komşuluğu olsun. O zaman $F^{-1}(K)$ kompakttır, $L = F^{-1}(K) \setminus \bigcup_i U_i$ de öyledir. Kompakt $F(L)$ kümesi $y$'yi içermez. Demek ki $y$'nin, şunu sağlayan açık bir $V$ komşuluğu vardır:

$$ F^{-1}(V) \subseteq U_1 \cup \dots \cup U_s . $$ {#eq:ochr-tube}

Buna göre küçük $V$ için $\mathcal{F}$'nin $F^{-1}(V)$ üzerindeki bir kesiti, ayrık $F^{-1}(V) \cap U_i$ kümeleri üzerindeki kesitlerin bir sıralı listesidir. @eq:ochr-tube gereğince $V$ ve $U_i$ değişirken bu kümeler $x_i$'nin komşuluklarının bir tabanını oluşturur. Demek ki $y$'deki filizler, $x_i$'lerdeki filizlerin sıralı listeleridir. Bir demet dizisi, saplar üzerinde tamsa tamdır ve tam dizilerin çarpımı tamdır.
:::

2\. madde için izdüşümler üzerine iki olguya ihtiyacımız var. $E \subseteq \mathbb{C}^m$ açık bir küme olmak üzere $(y, t) \in E \times D$ ve $p(y, t) = y$ yazarız.

::: lemma lem:ochr-projection (İzdüşümler) {lean="none: rests on prop:wprp-free and part 1 of thm:ochr-finite"}
1. $D$, $\mathbb{C}$'de bir disk ya da $D = \mathbb{C}$ olsun. $W \in \mathcal{O}(E)[t]$, $k$. dereceden monik bir polinom olsun ve bütün $y \in E$'ler için $W(y, \cdot)$'nin bütün sıfırları $D$'de olsun. $E \times D$ üzerinde $\mathcal{Q} = \mathcal{O}/(W)$ olsun. O zaman $W$'nin sıfır kümesi $E$ üzerinde sonludur ve $p_\ast\mathcal{Q}$, tabanı $1, t, \dots, t^{k - 1}$ olan serbest bir $\mathcal{O}_E$-modülleri demetidir.
2. $\mathcal{G}$, $\mathbb{C}^m \times \mathbb{C}^n$'de $0$ yakınında, $(y, x)$ koordinatlarıyla, koherent bir demet olsun; $0$ yakınındaki $(0, x)$ noktalarından $\mathcal{G}$'nin desteğinde olan yalnızca $(0, 0)$ olsun ya da hiçbiri olmasın. O zaman merkezi $0$ olan, istediğimiz kadar küçük öyle $E \subseteq \mathbb{C}^m$ ve $B \subseteq \mathbb{C}^n$ polidiskleri vardır ki, $p(y, x) = y$ olmak üzere, $p_\ast(\mathcal{G}|_{E \times B})$, $E$ üzerinde koherenttir.
:::

::: proof
*1.* $K \subseteq E$ kompakt olsun. $W$'nin katsayıları $K$ üzerinde sınırlı olduğundan $y \in K$ için $W(y, \cdot)$'nin sıfırları sınırlıdır. Demek ki $\{(y, t) : y \in K, \; W(y, t) = 0\}$ kümesi kompakttır ve $K \times D$'nin içindedir. Buna göre $\{W = 0\} \to E$ hastır ve her lifinde en çok $k$ nokta vardır.

$\sum_{j < k} b_jt^j$ toplamları bir $\theta : \mathcal{O}_E^k \to p_\ast\mathcal{Q}$ homomorfizması verir. $c \in E$ olsun ve $t_1, \dots, t_l$, $W(c, \cdot)$'nin birbirinden farklı sıfırları, $k_1, \dots, k_l$ de mertebeleri olsun. O zaman $k_1 + \dots + k_l = k$'dir. @eq:ochr-finite-stalk gereğince $(p_\ast\mathcal{Q})_c$, $\mathcal{O}_{(c, t_i)}/(W)$ halkalarının çarpımıdır.

@prop:wprp-free gereğince $i$ numaralı çarpan, $R = \mathcal{O}_{E, c}$ üzerinde $k_i$ ranklı serbest bir modüldür. Demek ki $\theta_c$, aynı $k$ ranklı serbest modüller arasında bir homomorfizmadır. Ancak ve ancak determinantı $R$'de tersinirse, yani $\theta_c$, $\mathfrak{m}_c$ modülünde bir izomorfizmaysa bir izomorfizmadır. $\mathfrak{m}_c$ modülünde $\theta_c$ şu dönüşümdür:

$$ \{\text{polinomlar, değişken } t \text{, derece} < k\} \to \prod_{i = 1}^{l} \mathbb{C}\{t - t_i\}/(t - t_i)^{k_i} . $$ {#eq:ochr-chinese}

Çekirdekteki bir polinom, derecesi $k$ olan $\prod_i (t - t_i)^{k_i}$ ile bölünür. Demek ki $0$'dır. İki tarafın da boyutu $k$'dir ve dönüşüm birebir örtendir.

*2. Bir değişken.* $n = 1$ olsun ve $x$ yerine $t$ yazalım. @prop:ochr-support gereğince destek, $\operatorname{Ann}(\mathcal{G})$'deki fonksiyonların ortak sıfırlarının kümesidir. Bütün $h \in (\operatorname{Ann}(\mathcal{G}))_0$ filizleri için bütün küçük $t$'lerde $h(0, t) = 0$ olsaydı, $\operatorname{Ann}(\mathcal{G})$'nin $0$ yakınındaki sonlu sayıda üreteci bütün küçük $t$'ler için $(0, t)$'de sıfır olurdu. Varsayıma aykırı olarak bu noktalar destekte olurdu. Demek ki $t$'ye göre düzenli bir $h \in (\operatorname{Ann}(\mathcal{G}))_0$ vardır. $W$, bunun derecesi $k \ge 0$ olan Weierstrass polinomu olsun. O zaman $W \in (\operatorname{Ann}(\mathcal{G}))_0$ da geçerlidir.

$W$ için iyi olan ve üzerinde $W \cdot \mathcal{G} = 0$ olan küçük bir $E \times B$ polidiski seçeriz. Orada $\mathcal{Q} = \mathcal{O}/(W)$ olsun. O zaman $\mathcal{G}$ bir $\mathcal{Q}$-modülleri demetidir. @lem:ochr-quotient gereğince $\mathcal{Q}$ üzerinde koherenttir. Demek ki küçük $E \times B$ için, @eq:ochr-presentation içindeki gibi, bir $\mathcal{Q}^r \to \mathcal{Q}^s \to \mathcal{G} \to 0$ tam dizisi vardır.

Üç demetin de desteği, $E$ üzerinde sonlu olan $\{W = 0\}$ kümesinin içindedir. @thm:ochr-finite teoreminin 1. maddesi gereğince direkt görüntüler bir $p_\ast\mathcal{Q}^r \to p_\ast\mathcal{Q}^s \to p_\ast\mathcal{G} \to 0$ tam dizisi oluşturur. Lemmanın 1. maddesi gereğince ilk iki demet $\mathcal{O}_E^{kr}$ ve $\mathcal{O}_E^{ks}$'dir. Demek ki $p_\ast\mathcal{G}$, @cor:ochr-calculus gereğince koherenttir.

*Daha çok değişken.* $n > 1$ olsun ve ifade, $n - 1$ ve bütün $m$'ler için geçerli olsun. $t = x_n$ ile $x = (x', t)$ yazar ve önce, parametreler $(y, x')$ olmak üzere, $t$ boyunca izdüşürürüz. Bir değişken durumu gereğince öyle küçük $E_1 \subseteq \mathbb{C}^{m + n - 1}$ ve $D$ polidiskleri vardır ki $\mathcal{G}_1 = p_{1\ast}(\mathcal{G}|_{E_1 \times D})$, $E_1$ üzerinde koherenttir. $(0, x')$, $\mathcal{G}_1$'in desteğindeyse @thm:ochr-finite teoreminin ispatının birinci kısmı gereğince bir $(0, x', t)$, $\mathcal{G}$'nin desteğindedir. Demek ki $x' = 0$'dır. Tümevarım gereğince öyle $E \times B' \subseteq E_1$ polidiskleri vardır ki $\mathcal{G}_1|_{E \times B'}$'nin $p_2(y, x') = y$ altındaki direkt görüntüsü koherenttir. $B = B' \times D$ için bu direkt görüntü $p_\ast(\mathcal{G}|_{E \times B})$'dir, çünkü $p = p_2 \circ p_1$'dir.
:::

::: proof
*@thm:ochr-finite teoreminin 2. maddesi.* İfade $Y$ üzerinde yereldir. Demek ki $y \in Y$ olsun ve $Y$, açık bir $U' \subseteq \mathbb{C}^m$ kümesinde, $y = 0$ olan bir yerel model olsun. @lem:ochr-quotient gereğince bir $\mathcal{O}_Y$-modülleri demeti, ancak ve ancak sıfırla genişletilmişi $\mathcal{O}_{U'}$ üzerinde koherentse koherenttir. Demek ki $Y$ yerine $U'$'yu, $F$ yerine de $Y \to U'$ ile bileşkesini koyarız. Bu da sonludur.

*Bir nokta.* $F^{-1}(0) = \{x_1, \dots, x_s\}$ olsun ve $x_i$'lerin, yerel modellere izomorf olan ayrık açık $U_i$ komşuluklarını alalım. @lem:ochr-ambient gereğince bunları o kadar küçük seçebiliriz ki $F|_{U_i}$, modelin açık kümesi üzerinde tanımlı ve $\mathbb{C}^m$'ye giden holomorf bir $\tilde F_i$ dönüşümünden gelir. @eq:ochr-tube içindeki küçük bir $V$ için $F_\ast\mathcal{F}$, $V$ üzerinde, $X_i = F^{-1}(V) \cap U_i$ olmak üzere, $\mathcal{F}|_{X_i}$'lerin direkt görüntülerinin doğrudan toplamıdır. $X_i$ kümesi $F^{-1}(V)$'de kapalıdır, dolayısıyla $X_i \to V$ de sonludur. $X_i$, $\tilde F_i^{-1}(V)$'de bir yerel modeldir. $s = 0$ için $V$ üzerinde $F_\ast\mathcal{F} = 0$'dır. Demek ki şu durumu ele almak yeterlidir: $X$, açık bir $U \subseteq \mathbb{C}^n$ kümesinde bir yerel modeldir, sonlu $F : X \to V$ dönüşümü holomorf bir $\tilde F : U \to V$ dönüşümünden gelir ve $F^{-1}(0)$, $0 \in U$ noktasıdır.

*Grafik.* $\mathcal{F}$'ye, $U$ üzerinde, desteği $X$'in içinde olan koherent bir demet olarak bakarız. $\gamma : U \to V \times U$, $\gamma(x) = (\tilde F(x), x)$ ve $\mathcal{G} = \gamma_\ast\mathcal{F}$ olsun. Bir $h(y, x)$ fonksiyonu $\mathcal{G}$ üzerinde $h(\tilde F(x), x)$ ile etki eder. Biholomorf $(y, x) \mapsto (y - \tilde F(x), x)$ dönüşümü $\tilde F$'nin grafiğini $y = 0$ kümesine gönderir. Orada $\mathcal{O}/(y_1, \dots, y_m)$, $\mathcal{O}_U$ demetidir. Demek ki $\mathcal{G}$, @lem:ochr-quotient gereğince $\mathcal{O}_{V \times U}$ üzerinde koherent bir demettir. $p(y, x) = y$ izdüşümü için $p_\ast\mathcal{G} = F_\ast\mathcal{F}$'dir: bir $g(y)$ fonksiyonu iki tarafta da $g \circ \tilde F$ ile etki eder.

*İzdüşüm.* $\mathcal{G}$'nin desteğindeki bir $(0, x)$ noktası için $x \in X$ ve $F(x) = 0$'dır, dolayısıyla $x = 0$'dır. $E \times B$, @lem:ochr-projection lemmasının 2. maddesindeki gibi olsun. @eq:ochr-tube gereğince $0$'ın, $F^{-1}(E') \subseteq B$ olan açık bir $E' \subseteq E$ komşuluğu vardır. $E'$ üzerinde $\mathcal{G}$'nin direkt görüntüsü $\mathcal{G}|_{E' \times B}$'nin direkt görüntüsüdür ve bu koherenttir. Demek ki $F_\ast\mathcal{F}$, $0$ yakınında koherenttir.
:::

$\mathcal{O}_{X, x}$'te $1 \ne 0$ olduğundan $(F_\ast\mathcal{O}_X)_y$ sapı ancak ve ancak $y$ üzerindeki lif boşsa $0$'dır. Demek ki bir $Y$ karmaşık manifoldu için $F(X)$ görüntüsü koherent bir demetin desteğidir ve @prop:ochr-support gereğince analitiktir. Bu, görüntünün analitik olduğunun ikinci bir ispatıdır (@thm:aset-finite).

## Liflerin sayıları

::: proposition prop:ochr-count (Bir lifin sayısı) {lean="none: rests on thm:ochr-finite"}
$F : X \to Y$, bir karmaşık analitik uzaydan bağlantılı bir karmaşık manifolda sonlu bir holomorf dönüşüm olsun. $y \in Y$ için şu tanımı yapalım:
$$ \nu(y) = \sum_{x \in F^{-1}(y)} \dim_{\mathbb{C}} \mathcal{O}_{X, x}/\mathfrak{m}_y\mathcal{O}_{X, x} . $$ {#eq:ochr-count}

1. $\nu(y) = \dim (F_\ast\mathcal{O}_X)(y) < \infty$'dur ve $\{y : \nu(y) \ge s\}$ kümeleri $Y$'de analitiktir.
2. $r$, $\nu$'nün en küçük değeri olsun. O zaman, iç noktası olmayan analitik bir kümenin dışında, $\nu = r$'dir.
3. $\nu$ ancak ve ancak $F_\ast\mathcal{O}_X$ yerel serbestse sabittir.
:::

::: proof
@eq:ochr-finite-stalk gereğince $F_\ast\mathcal{O}_X$'in $y$'deki sapı, $x \in F^{-1}(y)$ olan $\mathcal{O}_{X, x}$ halkalarının çarpımıdır. $\mathfrak{m}_y$'ye göre bölüm alır ve $\nu(y) = \dim (F_\ast\mathcal{O}_X)(y)$'yi elde ederiz. Demet @thm:ochr-finite gereğince koherenttir. Geri kalanı @prop:ochr-support ve @prop:ochr-free önermeleridir.
:::

::: example ex:ochr-fibers (Üç sonlu dönüşüm)
*Kare alma.* $F(z) = z^2$ için grafik $W = t^2 - y = 0$ kümesidir. $D = \mathbb{C}$ ile @lem:ochr-projection lemmasının 1. maddesi gereğince $F_\ast\mathcal{O} = \mathcal{O} \oplus z\mathcal{O}$'dur. Merkezi $0$ olan diskler üzerinde bu, $f(z) = g(z^2) + z \, h(z^2)$'dir: $f$'nin derecesi çift sayı ve derecesi tek sayı olan kısımları. $F(z, w) = (z^2, w^2)$ için bunu iki kez, önce $z$ için, sonra $w$ için kullanırız. Direkt görüntü, tabanı $1, z, w, zw$ olan serbest bir demettir. Demek ki her noktada $\nu = 4$'tür. $(0, 0)$ üzerinde, halkası 4 boyutlu $\mathbb{C}\{z, w\}/(z^2, w^2)$ olan bir nokta vardır.

*4\. dereceden bir dönüşüm.* $F(z, w) = (z^2 - w, w^2 - z) = (a, b)$ olsun. $w = z^2 - a$'yı yok eder ve şunu elde ederiz:

$$ W(a, b, z) = z^4 - 2az^2 - z + a^2 - b = 0 . $$ {#eq:ochr-quartic}

$(z, w) \mapsto (a, b, z)$ dönüşümü, $\mathbb{C}^2$'nin $\mathbb{C}^3$'teki $W = 0$ karmaşık analitik uzayıyla bir izomorfizmasıdır. Demek ki $F$ sonludur, $F_\ast\mathcal{O}$, tabanı $1, z, z^2, z^3$ olan serbest bir demettir ve her yerde $\nu = 4$'tür. $(0, 0)$ üzerinde $z^4 - z = 0$'dır; dört basit sıfırı $0, 1$ ve $\frac12(-1 \pm i\sqrt{3})$'tür. $(-\frac14, -\frac14)$ üzerinde polinom şudur:

$$ z^4 + \tfrac12 z^2 - z + \tfrac{5}{16} = (z - \tfrac12)^2 (z^2 + z + \tfrac54) . $$ {#eq:ochr-double-fiber}

Demek ki üç nokta vardır: $z = \frac12$ iki kez, $z = -\frac12 \pm i$ ise birer kez sayılır. @fig:ochr-fiber iki lifi gösteriyor.

*Sıçraması olan bir dönüşüm.* $X \subseteq \mathbb{C}^4$, indirgenmiş yapıyla, $z = w = 0$ ve $u = v = 0$ düzlemlerinin birleşimi ve $F(z, w, u, v) = (z + u, w + v)$ olsun. Her düzlem $\mathbb{C}^2$'ye birebir örten biçimde gider. Demek ki $F$ sonludur ve $y \ne 0$ için $\nu(y) = 2$'dir. $0$'da $X$'in ideali $(zu, zv, wu, wv)$'dir: bir kuvvet serisi ancak ve ancak tek terimlilerinin her biri $z, w$'den en az birini ve $u, v$'den en az birini içeriyorsa iki düzlem üzerinde de sıfırdır. Lifte $u = -z$ ve $v = -w$'dir, dolayısıyla halkası $\mathbb{C}\{z, w\}/(z^2, zw, w^2)$'dir ve $\nu(0) = 3$'tür. $X$ üzerinde $0$ yakınındaki bir fonksiyon, iki düzlem üzerinde $f(0) = g(0)$ olan $f, g$ fonksiyonlarının bir ikilisidir. Demek ki $F_\ast\mathcal{O}_X$, $0$'da serbest değildir ve $(1, 1)$, $(y_1, 0)$, $(y_2, 0)$ üreteçlerinin üçünü de gerektirir.
:::

::: figure fig:ochr-fiber {fig=n15-ochr-fiber width=1.0 panels=2}
$(z, w) \mapsto (z^2 - w, w^2 - z)$'nin lifleri, $z$-düzleminde çizilmiş olarak. Solda: $(0, 0)$ üzerinde dört basit nokta vardır. Sağda: $(-\frac14, -\frac14)$ üzerinde üç noktadan biri iki kez sayılır.
:::

::: check chk:ochr-finite
1. $\Delta = \{|z| < 1\}$ diskinin $\mathbb{C}$'ye içerme dönüşümü neden sonlu değildir? $\mathcal{O}_\Delta$'nın direkt görüntüsünün $1$'deki sapını bulun ve sonlu üreteçli olmadığını gösterin.
2. $X = \{w^2 = z^3\}$ üzerinde ve $X = \{zw = 0, \; w^2 = 0\}$ üzerinde $F : X \to \mathbb{C}$, $F(z, w) = z$ için $\nu(y)$'yi bulun.
:::
