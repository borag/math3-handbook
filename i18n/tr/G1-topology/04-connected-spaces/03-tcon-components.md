---
title: Bileşenler ve yarı bileşenler
source: content/G1-topology/04-connected-spaces/03-tcon-components.md
source_hash: "5317ddd1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bağlantılı olmayan bir uzay parçalara ayrılır. Onu parçalamanın iki doğal yolu vardır. Biri bağlantılı kümeleri kullanır, N3'teki gibi (@def:mcon-component). Öteki açık-kapalı kümeleri kullanır.

::: definition def:tcon-component (Bileşen)
$X$ bir topolojik uzay ve $x \in X$ olsun. $X$'in $x$'i içeren bütün bağlantılı alt kümelerinin $C(x)$ birleşimine $x$'in **bileşen**i (component) denir.
:::

::: lean def:tcon-component
:::

::: proposition prop:tcon-components-partition (Bileşenler)
$X$ bir topolojik uzay olsun.

1. Her $C(x)$ bileşeni bağlantılı ve kapalıdır; $x$'i içeren $X$'in en büyük bağlantılı alt kümesidir.
2. İki bileşen ya eşittir ya da ayrıktır, yani bileşenler $X$'i bölüntüler.
3. $X$'in sonlu sayıda bileşeni varsa bunların her biri açıktır.
:::

::: proof
$C(x)$ kümesi, $x$'i içeren bağlantılı kümelerin birleşimidir, bu yüzden @thm:tcon-union gereğince bağlantılıdır ve bu kümelerin her birini içerir. Kapanışı @thm:tcon-closure gereğince bağlantılıdır ve $x$'i içerir, yani $\overline{C(x)} \subseteq C(x)$ olur ve $C(x)$ kapalıdır. $C(x)$ ve $C(y)$ kümelerinin ortak bir noktası varsa $C(x) \cup C(y)$ bağlantılıdır ve $x$ ile $y$'yi içerir. Dolayısıyla hem $C(x)$ içinde hem $C(y)$ içinde kalır ve $C(x) = C(y)$ olur. Madde 3'te bir bileşenin tümleyeni sonlu sayıda kapalı kümenin birleşimidir, bu yüzden kapalıdır.
:::

::: lean prop:tcon-components-partition
:::

Her bileşen tek bir noktaysa uzay tümüyle bağlantısızdır (@def:mcon-totally-disconnected). Rasyonel sayılar, Cantor kümesi ve Sorgenfrey doğrusu örneklerdir (@exr:tcon-q-cantor ve @exr:tcon-sorgenfrey).

::: definition def:tcon-quasi-component (Yarı bileşen)
$X$ bir topolojik uzay ve $x \in X$ olsun. $X$'in $x$'i içeren bütün açık-kapalı alt kümelerinin $Q(x)$ kesişimine $x$'in **yarı bileşen**i (quasi-component) denir.
:::

::: lean def:tcon-quasi-component
:::

Hiçbir açık-kapalı küme $x$ ile $y$'den birini içerip ötekini içermiyorsa $y$ noktası $Q(x)$ içindedir. Hem açık hem kapalı bir küme $y$'yi içerip $x$'i içermiyorsa tümleyeni $x$'i içerir ve $y$'yi içermez. Yani bu bir denklik bağıntısıdır ve yarı bileşenler onun sınıflarıdır.

::: proposition prop:tcon-quasi (Bileşenler ve yarı bileşenler)
$X$ bir topolojik uzay olsun.

1. Yarı bileşenler $X$'i bölüntüler ve her biri kapalıdır.
2. Her $x$ için $C(x)$ bileşeni, $Q(x)$ yarı bileşeninin içinde kalır.
3. İkisi farklı olabilir. $S_n = \{ 1/n \} \times [0, 1]$, $p = (0, 0)$ ve $q = (0, 1)$ olmak üzere düzlemin $X = \{ p, q \} \cup \bigcup_{n \ge 1} S_n$ alt uzayında $p$'nin bileşeni $\{ p \}$, yarı bileşeni ise $\{ p, q \}$ olur.
:::

::: proof
Madde 1 ve 2, @exr:tcon-quasi-proof alıştırmasıdır. Madde 3 için her $S_n$ doğru parçası $X$'te kapalıdır. Başka hiçbir doğru parçasıyla kesişmeyen düşey bir şeridin izi olduğu için aynı zamanda açıktır. Böylece her $n$ için $X \setminus S_n$, $p$'yi içeren açık-kapalı bir kümedir ve $Q(p) \subseteq \{ p, q \}$ olur.

$W$, $p$'yi içeren açık-kapalı bir küme olsun. $W$ açık olduğu için $p$ merkezli bir dairedeki $X$ noktalarını içerir, dolayısıyla yeterince büyük her $n$ için $S_n$ ile kesişir. $W \cap S_n$ kümesi bağlantılı $S_n$ içinde açık-kapalıdır, yani $S_n$'ye eşittir. Böylece $W$, yeterince büyük her $n$ için $(1/n, 1)$ noktalarını ve $W$ kapalı olduğu için bunların limiti olan $q$'yu içerir. Demek ki $Q(p) = \{ p, q \}$.

Madde 2 gereğince $C(p)$ bileşeni $\{ p, q \}$ içinde kalır. İki noktanın çevresinde ayrık daireler vardır, bu yüzden $\{ p, q \}$ bağlantılı değildir ve $C(p) = \{ p \}$ olur.
:::

::: lean prop:tcon-quasi
:::

@fig:tcon-quasi içindeki resim uzayı gösterir. $q$ noktası doğru parçalarının üst uçlarının, $p$ noktası ise alt uçlarının limitidir, bu yüzden hiçbir açık-kapalı küme onları ayıramaz. Yine de farklı bileşenlerdedirler.

::: figure fig:tcon-quasi {fig=g1-tcon-quasi width=0.7}
$S_n = \{ 1/n \} \times [0, 1]$ doğru parçaları ve $p$ ile $q$ noktaları. $p$'yi içeren her açık-kapalı küme, sonlu sayıda doğru parçası dışında hepsini içerir, dolayısıyla $q$'yu da içerir. $p$'nin bileşeni $\{ p \}$, yarı bileşeni ise $\{ p, q \}$'dur.
:::

İspattaki uzay kompakt değildir. Kompakt bir Hausdorff uzayında bileşenler ve yarı bileşenler aynıdır (@exr:tcon-compact-quasi).

::: check chk:tcon-components
1. $\mathbb{R}$'nin alt uzayı olan $[0, 1] \cup (2, 3) \cup \{ 4 \}$ kümesinin bileşenlerini bulun.
2. Açık kümeleri $\varnothing$, $\{ 1 \}$, $\{ 1, 2 \}$, $\{ 3 \}$, $\{ 1, 3 \}$, $\{ 1, 2, 3 \}$ olan $\{ 1, 2, 3 \}$ uzayının bileşenlerini bulun.
3. Bir homeomorfizmanın her bileşeni bir bileşenin üzerine gönderdiğini gösterin.
:::
