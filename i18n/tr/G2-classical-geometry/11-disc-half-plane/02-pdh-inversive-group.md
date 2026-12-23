---
title: Evirtim grubu
source: content/G2-classical-geometry/11-disc-half-plane/02-pdh-inversive-group.md
source_hash: "9e7b3154"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İki doğruya göre yansıma bir dönme ya da bir öteleme verir (@prop:ipl-two-reflections). Bu kısımda iki evirtimin ne verdiğini soruyoruz ve evirtimlerin ürettiği bütün dönüşümleri buluyoruz.

::: definition def:pdh-inversive-group (Evirtim grubu) {lean="none: the definition uses inversions of the extended complex plane, which this library has not defined yet"}
Bütün genelleştirilmiş çemberlere göre evirtimlerin ürettiği, $\mathbb{C} \cup \{ \infty \}$'un birebir örten dönüşümlerinden oluşan gruba **evirtim grubu** (inversive group) denir; burada doğrulara göre evirtimler, doğrulara göre yansımalardır (@def:cos-generated).
:::

Düzlemin her izometrisi yansımaların çarpımı olduğundan (@thm:ipl-three-reflections), grup düzlemin her izometrisini içerir. Grup, $k > 0$ olmak üzere her $z \mapsto k z$ homotetisini de içerir, çünkü
$$\iota_{0,\sqrt{k}}(\iota_{0,1}(z)) = \frac{k}{\overline{1 / \overline{z}}} = k z.$$
Dolayısıyla grup bütün benzerlik dönüşümlerini içerir.

## İki evirtim

@sec:pdh-inversion kısmındaki formül gereğince her evirtim $z \mapsto M(\overline{z})$ biçimindedir; burada
$$M(w) = \frac{a w + b}{c w + d}, \qquad \begin{pmatrix} a & b \\ c & d \end{pmatrix} = \begin{pmatrix} -B & -C \\ A & \overline{B} \end{pmatrix}.$$
Bu matrisin determinantı $AC - |B|^2 < 0$'dır. Karmaşık katsayılı ve $ad - bc \ne 0$ olan bir $z \mapsto (az + b)/(cz + d)$ dönüşümüne Möbius dönüşümü denir. Biri ötekinin bir katı olan iki matris aynı dönüşümü verir ve iki Möbius dönüşümünün bileşkesi, matrislerin çarpımının Möbius dönüşümüdür. Böylece Möbius dönüşümleri $\mathbb{C} \cup \{ \infty \}$ üzerinde, $\mathrm{PGL}_2(\mathbb{C})$ projektif grubunun $\mathbf{P}^1(\mathbb{C})$ projektif doğrusu üzerinde etki ettiği gibi etki eder (@def:pmap-pgl); burada $z$, $[z : 1]$ noktasıdır ve $\infty = [1 : 0]$'dır. $M$ bir Möbius dönüşümü olmak üzere $z \mapsto M(\overline{z})$ dönüşümüne anti-Möbius dönüşümü denir.

::: theorem thm:pdh-inversive-mobius (Evirtim grubu) {lean="none: the statement uses the inversive group, which this library has not defined yet"}
Evirtim grubu, Möbius dönüşümlerinden ve anti-Möbius dönüşümlerinden oluşur. Möbius dönüşümleri, çift sayıda evirtimin çarpımlarıdır ve yönü korurlar.
:::

::: proof
$f(z) = M(\overline{z})$ ve $g(z) = N(\overline{z})$ olsun. Matrisinin elemanları $N$'ninkilerin eşlenikleri olan Möbius dönüşümüne $\overline{N}$ deyin; böylece $\overline{N(w)} = \overline{N}(\overline{w})$ olur. O zaman
$$f(g(z)) = M\big(\overline{N(\overline{z})}\big) = M(\overline{N}(z)),$$
ve bu bir Möbius dönüşümüdür. Aynı biçimde, bir anti-Möbius dönüşümünden sonra uygulanan bir Möbius dönüşümü anti-Möbius'tur ve öteki durumlar da benzerdir. Demek ki Möbius ve anti-Möbius dönüşümleri bir grup oluşturur, çift sayıda evirtimin çarpımları Möbius dönüşümleridir ve tek sayıda evirtimin çarpımları anti-Möbius dönüşümleridir.

Tersine, her Möbius dönüşümü evirtimlerin bir çarpımıdır. Yukarıda gördüğümüz gibi, bir $z \mapsto a z + b$ benzerlik dönüşümü böyledir. $z \mapsto 1/z$ dönüşümü, önce $\iota_{0,1}$, ardından $z \mapsto \overline{z}$ yansımasıdır. $c \ne 0$ ise
$$\frac{a z + b}{c z + d} = \frac{a}{c} - \frac{ad - bc}{c} \cdot \frac{1}{cz + d},$$
ve bu, önce bir benzerlik dönüşümü, sonra $w \mapsto 1/w$, sonra yine bir benzerlik dönüşümüdür. Bir anti-Möbius dönüşümü, $z \mapsto \overline{z}$ yansımasından sonra uygulanan bir Möbius dönüşümüdür. @thm:pdh-inversion-angles gereğince her evirtim yönü ters çevirir, bu yüzden çift sayıda evirtimin çarpımı yönü korur.
:::

Grubun her dönüşümü genelleştirilmiş çemberleri genelleştirilmiş çemberlere götürür (@thm:pdh-inversion-circles) ve açıları korur (@thm:pdh-inversion-angles).

::: example ex:pdh-two-inversions (İki eş merkezli evirtim)
Önce $|z| = 1$ çemberine, sonra $|z| = 2$ çemberine göre evirtim $z \mapsto 4 z$ verir. Önce $|z| = 1$ çemberine, sonra yansıması $z \mapsto 1 - \overline{z}$ olan $\operatorname{Re} z = 1/2$ doğrusuna göre evirtim $z \mapsto 1 - 1/z = (z - 1)/z$ verir. Bu dönüşümün matrisinin satırları $(1, -1)$ ve $(1, 0)$'dır ve izi $1$'dir. Küpü $-I$ olduğundan mertebesi $3$'tür ve $0$, $\infty$, $1$ noktalarını bir devir içinde permüte eder.
:::

## Üç nokta ve çapraz oran

::: proposition prop:pdh-three-points (Üç nokta bir Möbius dönüşümünü belirler) {lean="none: the statement uses Möbius maps of the extended complex plane, which this library has not defined yet"}
$\mathbb{C} \cup \{ \infty \}$'un farklı noktalarından oluşan iki $(z_1, z_2, z_3)$ ve $(w_1, w_2, w_3)$ üçlüsü için $T(z_i) = w_i$ olan tek bir $T$ Möbius dönüşümü vardır. Farklı dört nokta, ancak ve ancak çapraz oranları gerçek ise aynı bir genelleştirilmiş çember üzerindedir.
:::

::: proof
İlk iddia, $\mathbb{C}$ cismi için @thm:pmap-three-points teoremidir. Möbius dönüşümleri çapraz oranı korur (@thm:pmap-cross-ratio-invariant). $z_1, z_2, z_3, z_4$ birbirinden farklı olsun ve $T$, $z_2$, $z_3$, $z_4$ noktalarını $1$, $0$, $\infty$ noktalarına gönderen Möbius dönüşümü olsun. Bir koordinatta,
$$(z_1, z_2; z_3, z_4) = (T z_1, 1; 0, \infty) = \frac{0 - T z_1}{0 - 1} = T z_1.$$
$T$ dönüşümü, $z_2$, $z_3$, $z_4$ noktalarından geçen genelleştirilmiş çemberi, $1$, $0$, $\infty$ noktalarından geçen genelleştirilmiş çembere, yani $\infty$ ile birlikte gerçek eksene götürür. Dolayısıyla $z_1$ ancak ve ancak $T z_1$ gerçek ise birinci çember üzerindedir.
:::

$z \mapsto \overline{z}$ dönüşümü gibi, bir anti-Möbius dönüşümü de çapraz oranı karmaşık eşleniğine gönderir. Bu yüzden evirtimler gerçek çapraz oranları ve onlarla birlikte genelleştirilmiş çemberleri korur.

::: check chk:pdh-inversive-group
1. $|z - 1| = 1$ çemberine göre evirtimi $z \mapsto M(\overline{z})$ biçiminde yazın ve $M$'nin matrisini verin.
2. $0$, $1$, $\infty$ noktalarını $1$, $i$, $-1$ noktalarına gönderen Möbius dönüşümünü bulun.
3. $1$, $i$, $-1$ ve $2i$ noktaları aynı çember üzerinde midir?
:::
