---
title: "Fredholm operatörleri ve indeks"
source: content/N7-functional-analysis/09-compact-fredholm/07-fred-index.md
source_hash: "04d4c478"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$F$, $\mathbb{K}^m$'den $\mathbb{K}^n$'ye, rankı $r$ olan bir doğrusal dönüşüm olsun. Çekirdeğinin boyutu $m - r$, görüntü kümesinin koboyutu $n - r$'dir. $(m - r) - (n - r) = m - n$ farkı $F$'ye bağlı değildir. İki uzay arasındaki bütün dönüşümler için aynıdır ve bu yüzden $F$'deki her değişiklikte korunur. Sonsuz boyutta aynı fark, bir operatör sınıfı için tanımlanır ve küçük değişikliklerde ve kompakt değişikliklerde korunur. $S$ sağa kaydırmasının çekirdeği $\{0\}$, görüntü kümesinin koboyutu $1$'dir, dolayısıyla fark $-1$'dir. @fig:fred-index içindeki resim $S$'yi ve $S^*$ eşleniğini gösteriyor.

::: figure fig:fred-index {fig=n7-fred-index width=0.95}
Solda: $S$ sağa kaydırması $e_n$'yi $e_{n+1}$'e gönderir. Çekirdeği $\{0\}$'dır ve görüntü kümesinde $e_1$ yönü eksiktir, dolayısıyla koçekirdeğinin boyutu $1$'dir. Sağda: $S^*$ sola kaydırması $e_{n+1}$'i $e_n$'ye, $e_1$'i $0$'a gönderir. Çekirdeği $e_1$ ile gerilir ve kendisi örtendir.
:::

## İndeks

::: definition def:fred-operator (Fredholm operatörü)
$X$ ve $Y$ Banach uzayları olsun. Bir $F \in B(X, Y)$ operatörünün $\ker F$ çekirdeği sonlu boyutlu ve $\operatorname{ran} F$ görüntü kümesinin $Y$ içindeki koboyutu sonlu ise $F$'ye **Fredholm operatörü** (Fredholm operator) denir.
:::

::: lean def:fred-operator
:::

::: definition def:fred-index (İndeks)
$F \in B(X, Y)$'nin koçekirdeği $\operatorname{coker} F = Y / \operatorname{ran} F$ bölüm uzayıdır. $F$ ile verilen **Fredholm operatörünün indeksi** (index of a Fredholm operator) şudur:
$$ \operatorname{ind} F = \dim \ker F - \dim \operatorname{coker} F . $$
:::

::: lean def:fred-index
:::

Tanımdaki koboyut, koçekirdeğin, topolojisiz bir vektör uzayı olarak boyutudur. Sıradaki lemma, görüntü kümesinin o zaman kapalı olduğunu gösterir.

::: lemma lem:fred-closed-range (Koboyutu sonlu bir görüntü kümesi kapalıdır)
$X$ ve $Y$ Banach uzayları olsun ve $F \in B(X, Y)$'nin görüntü kümesinin koboyutu sonlu olsun. O zaman $\operatorname{ran} F$ kapalıdır.
:::

::: proof
Sınıfları $Y / \operatorname{ran} F$'nin bir tabanını oluşturan $y_1, \dots, y_c \in Y$ alın. $F$'nin çekirdeği kapalıdır, dolayısıyla $X / \ker F$ bir Banach uzayıdır (@thm:bsp-quotient-banach) ve $F$ onun üzerinde, $\tilde F(x + \ker F) = F x$ olan birebir sınırlı bir $\tilde F$ operatörü belirler. $\Phi \colon (X / \ker F) \times \mathbb{K}^c \to Y$ dönüşümünü, çarpım üzerinde $\lVert \xi \rVert + \sum_i |a_i|$ normuyla, $\Phi(\xi, a) = \tilde F \xi + \sum_i a_i y_i$ olarak tanımlayın. $\Phi$ sınırlı, doğrusal ve birebir örtendir. @thm:omap-bounded-inverse gereğince tersi sınırlıdır. Demek ki $\operatorname{ran} F = \Phi \big( (X / \ker F) \times \{0\} \big)$, kapalı bir kümenin sınırlı $\Phi^{-1}$ dönüşümü altındaki ters görüntüsüdür ve kapalıdır.
:::

::: lean lem:fred-closed-range
:::

Demek ki bir Fredholm operatörünün koçekirdeği sonlu boyutlu normlu bir uzaydır. İlk örnekler şunlardır.

1. Tersinir bir operatörün indeksi $0$'dır. Sonlu boyutlu uzaylar arasındaki bir operatör, indeksi $\dim X - \dim Y$ olan bir Fredholm operatörüdür.
2. $T \in B(X)$ kompakt ve $z \ne 0$ olsun. @thm:fred-riesz ve @prop:fred-solvability gereğince $z - T$ bir Fredholm operatörüdür ve indeksi $0$'dır.
3. $X_1$, $X$'in, koboyutu sonlu bir $c$ olan kapalı bir alt uzayı olsun. $X_1$'in $X$'e içerme dönüşümü, indeksi $-c$ olan bir Fredholm operatörüdür.

::: proposition prop:fred-shift-index (Kaydırmaların indeksi)
$1 \le p \le \infty$ olmak üzere $\ell^p$ üzerinde $S$ sağa kaydırması $\operatorname{ind} S = -1$ olan bir Fredholm operatörü, $S^*$ sola kaydırması $\operatorname{ind} S^* = 1$ olan bir Fredholm operatörüdür.
:::

::: proof
$S$ birebirdir ve görüntü kümesi $x_1 = 0$ olan $x$'lerin kümesidir. Bu görüntü kümesi $x \mapsto x_1$'in çekirdeğidir, dolayısıyla koboyutu $1$'dir. $S^* S = I$ olduğundan $S^*$ örtendir ve çekirdeği, $k \ge 2$ için $x_k = 0$ olan $x$'lerin, $e_1$ ile gerilen kümesidir.
:::

::: lean prop:fred-shift-index
:::

## Çarpım ve küçük değişiklikler

::: proposition prop:fred-index-product (Bir çarpımın indeksi)
$X$, $Y$ ve $Z$ Banach uzayları, $F \in B(X, Y)$ ve $G \in B(Y, Z)$ Fredholm operatörleri olsun. O zaman $G F$ bir Fredholm operatörüdür ve $\operatorname{ind} (G F) = \operatorname{ind} F + \operatorname{ind} G$ olur.
:::

::: proof
$d = \dim(\ker G \cap \operatorname{ran} F)$ olsun. $G F$'nin çekirdeği $F x \in \ker G$ olan $x$'lerin kümesidir. $F$ dönüşümü, çekirdeği $\ker F$ olmak üzere, bu kümeyi $\ker G \cap \operatorname{ran} F$ üzerine gönderir. Demek ki $\dim \ker (G F) = \dim \ker F + d$ olur. Görüntü kümesi için, $Z / \operatorname{ran} (G F)$'nin boyutu $\dim \operatorname{coker} G + \dim \big( \operatorname{ran} G / G(\operatorname{ran} F) \big)$'dir. $G$ dönüşümü, $Y / (\operatorname{ran} F + \ker G)$'den $\operatorname{ran} G / G(\operatorname{ran} F)$ üzerine birebir örten bir dönüşüm belirler. $(\operatorname{ran} F + \ker G) / \operatorname{ran} F$ uzayının boyutu $\dim \ker G - d$'dir. Demek ki şu geçerlidir:
$$ \dim \operatorname{coker} (G F) = \dim \operatorname{coker} G + \dim \operatorname{coker} F - \dim \ker G + d . $$
İki boyut da sonludur ve fark $\operatorname{ind} F + \operatorname{ind} G$'dir.
:::

::: lean prop:fred-index-product
:::

::: proposition prop:fred-open (Fredholm operatörleri açık bir küme oluşturur)
$X$ ve $Y$ Banach uzayları ve $F \in B(X, Y)$ bir Fredholm operatörü olsun. Öyle bir $\delta > 0$ vardır ki $\lVert G - F \rVert < \delta$ olan her $G \in B(X, Y)$, $\operatorname{ind} G = \operatorname{ind} F$ olan bir Fredholm operatörüdür.
:::

::: proof
$X_1$ kapalı olmak üzere $X = \ker F \oplus X_1$ (@prop:hahn-finite-complemented) ve $\dim Y_1 = \dim \operatorname{coker} F$ olmak üzere $Y = \operatorname{ran} F \oplus Y_1$ yazın. $G \in B(X, Y)$ için $\Phi_G \colon X_1 \times Y_1 \to Y$ dönüşümünü $\Phi_G(x, y) = G x + y$ olarak tanımlayın. $\Phi_F$ dönüşümü sınırlı ve birebir örtendir, dolayısıyla @thm:omap-bounded-inverse gereğince sınırlı bir tersi vardır. Ayrıca $\lVert \Phi_G - \Phi_F \rVert \le \lVert G - F \rVert$ olur. @cor:cmap-invertible-open sonucunun ispatındaki gibi, $\lVert G - F \rVert < \delta = 1 / \lVert \Phi_F^{-1} \rVert$ ise $\Phi_G = \Phi_F \big( I - \Phi_F^{-1} (\Phi_F - \Phi_G) \big)$ tersinirdir. Böyle bir $G$'yi sabitleyin ve $\iota$, $X_1$'in $X$'e içerme dönüşümü olsun. O zaman $G \iota$ birebirdir ve $G(X_1) = \Phi_G(X_1 \times \{0\})$ görüntü kümesinin tümleyeni $Y_1$'dir. Demek ki $G \iota$, indeksi $-\dim Y_1 = -\dim \operatorname{coker} F$ olan bir Fredholm operatörüdür. $G$'nin görüntü kümesi $G(X_1)$'i içerir, dolayısıyla koboyutu sonludur. $G$'nin çekirdeği $X_1$ ile yalnızca $0$'da kesişir, dolayısıyla $\dim \ker G \le \dim \ker F$ olur. Böylece $G$ bir Fredholm operatörüdür. Yukarıdaki 3. madde gereğince $\iota$'nın indeksi $-\dim \ker F$'dir. @prop:fred-index-product gereğince $\operatorname{ind} G = \operatorname{ind} (G \iota) - \operatorname{ind} \iota = \operatorname{ind} F$ olur.
:::

::: lean prop:fred-open
:::

::: theorem thm:fred-index-stable (Kompakt pertürbasyonlar indeksi korur)
$X$ ve $Y$ Banach uzayları, $F \in B(X, Y)$ bir Fredholm operatörü ve $T \in B(X, Y)$ kompakt olsun. O zaman $F + T$ bir Fredholm operatörüdür ve $\operatorname{ind} (F + T) = \operatorname{ind} F$ olur.
:::

::: proof
$X_1$ ve $Y_1$'i son ispattaki gibi alın. $F$ dönüşümü $X_1$'i, @lem:fred-closed-range gereğince kapalı olan $\operatorname{ran} F$ Banach uzayı üzerine birebir örten olarak gönderir, dolayısıyla orada sınırlı bir tersi vardır. $Q$, $Y$'nin $Y_1$ boyunca $\operatorname{ran} F$ üzerine, @thm:omap-complemented gereğince sınırlı olan izdüşümü olsun ve $G = (F|_{X_1})^{-1} Q \in B(Y, X)$ koyun. O zaman şunlar geçerlidir:
$$ G F = I - P_1 , \qquad F G = I - P_2 , $$
burada $P_1$, $X$'in $X_1$ boyunca $\ker F$ üzerine izdüşümüdür ve $P_2 = I - Q$'dur. İkisi de sonlu ranklıdır. Demek ki $T_1 = P_1 - G T$ ve $T_2 = P_2 - T G$ kompakt olmak üzere (@prop:fred-ideal) $G (F + T) = I - T_1$ ve $(F + T) G = I - T_2$ olur. Şimdi $\ker (F + T) \subseteq \ker (I - T_1)$'dir ve bu, @thm:fred-riesz gereğince sonlu boyutludur. $\operatorname{ran} (F + T) \supseteq \operatorname{ran} (I - T_2)$'dir ve bunun koboyutu @prop:fred-solvability gereğince sonludur. Demek ki $F + T$ bir Fredholm operatörüdür.

Aynısı $0 \le t \le 1$ için $F + t T$ hakkında geçerlidir. $\lVert (F + s T) - (F + t T) \rVert = |s - t| \lVert T \rVert$ olduğundan, @prop:fred-open gereğince $t \mapsto \operatorname{ind} (F + t T)$ fonksiyonu $[0, 1]$ üzerinde yerel sabittir. O zaman bu fonksiyonun $\operatorname{ind} F$ değerini aldığı $t$'lerin kümesi $[0, 1]$ içinde açık ve kapalıdır ve $0$'ı içerir. $[0, 1]$ bağlantılı olduğundan bu küme $[0, 1]$'in tamamıdır.
:::

::: lean thm:fred-index-stable
:::

İspat, Atkinson teoreminin iki yarısını da içerir: bir $F \in B(X, Y)$ operatörü, ancak ve ancak $G F - I$ ve $F G - I$ kompakt olacak biçimde bir $G \in B(Y, X)$ varsa bir Fredholm operatörüdür. Birinci paragraf bir $F$ Fredholm operatörü için $G$'yi kurar, sonra da $T = 0$ ile, böyle bir $G$'nin $F$'yi Fredholm olmaya zorladığını gösterir. Teorem $F = I$ ile, $I - T$'nin indeksinin $0$ olduğunu yeniden verir.

::: check chk:fred-index
1. $P$, $\ell^2$'nin $e_1$'in germesi üzerine ortogonal izdüşümü olsun. $P$ bir Fredholm operatörü müdür? $I - P$ öyle midir? İndeksi, var olduğu yerde bulun.
2. $F \in B(X)$, indeksi $0$ olan birebir bir Fredholm operatörü olsun. $F$ tersinir midir?
3. $F \in B(X, Y)$ bir Fredholm operatörü ve $X_1 \subseteq X$, koboyutu sonlu bir $c$ olan kapalı bir alt uzay olsun. $F$'nin $X_1$'e kısıtlaması bir Fredholm operatörü müdür? İndeksi nedir?
:::
