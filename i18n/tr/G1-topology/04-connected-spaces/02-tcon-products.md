---
title: Çarpımlar
source: content/G1-topology/04-connected-spaces/02-tcon-products.md
source_hash: "681cd948"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Düzlem bağlantılıdır ve her $\mathbb{R}^n$ de öyledir. Bunun nedeni çarpımların bir özelliğidir ve bu özellik, @def:spq-product içindeki çarpım topolojisinde bağlantılı uzayların her ailesi için geçerlidir.

::: theorem thm:tcon-products (Bağlantılı uzayların çarpımları)
$(X_i)_{i \in I}$ bağlantılı uzaylar olsun. O zaman $\prod_i X_i$ bağlantılıdır.
:::

::: proof
Bir $X_i$ boşsa çarpım boştur ve bağlantılıdır. Aksi durumda $X = \prod_i X_i$ olsun.

*İki çarpan.* Bir $b \in X_2$ seçin. $x \in X_1$ için $T_x = (X_1 \times \{ b \}) \cup (\{ x \} \times X_2)$ kümesi, $(x, b)$ noktasında kesişen iki bağlantılı kümenin birleşimidir. Bunların her biri bir çarpanın homeomorf kopyasıdır, çünkü $y \mapsto (x, y)$ dönüşümü bir gömmedir. Böylece @thm:tcon-union gereğince $T_x$ bağlantılıdır. Bütün $T_x$ kümeleri $X_1 \times \{ b \}$ doğrusunu içerir ve birleşimleri $X_1 \times X_2$'dir. Böylece $X_1 \times X_2$ bağlantılıdır. Tümevarımla her sonlu çarpım bağlantılıdır.

*Herhangi bir aile.* Bir $a \in X$ noktası seçin. Sonlu bir $F \subseteq I$ kümesi için $X_F$, her $i \notin F$ için $x_i = a_i$ olan $x \in X$ noktalarının kümesi olsun. Bu küme $\prod_{i \in F} X_i$ uzayının homeomorf kopyasıdır, bu yüzden bağlantılıdır ve $a$'yı içerir. @thm:tcon-union gereğince bütün $X_F$ kümelerinin $D$ birleşimi bağlantılıdır. Bir $\prod_i U_i$ temel açık kümesi, sonlu bir $F$ kümesindeki koordinatları kısıtlar ve $X_F$ ile kesişir, dolayısıyla $D$ ile de kesişir. Böylece $D$, $X$ içinde yoğundur ve @thm:tcon-closure gereğince $X = \overline{D}$ bağlantılıdır.
:::

::: lean thm:tcon-products
:::

Son adımda çarpım topolojisini kullandık: temel bir açık küme yalnızca sonlu sayıda koordinatı kısıtlar. @def:spq-box içindeki kutu topolojisinde bu bozulur, teorem de bozulur.

::: proposition prop:tcon-box (Kutu topolojisi)
Kutu topolojisiyle $\mathbb{R}^\omega$ uzayı bağlantılı değildir.
:::

::: proof
$U$ sınırlı dizilerin kümesi, $V$ sınırsız dizilerin kümesi olsun. Bu kümeler ayrıktır, boş değildir ve $\mathbb{R}^\omega$'yı örter. $x \in \mathbb{R}^\omega$ için $B = \prod_n (x_n - 1, x_n + 1)$ kutusu açıktır. Her $y \in B$ için bütün $n$ değerlerinde $\lvert y_n - x_n \rvert < 1$ olur, bu yüzden ancak ve ancak $x$ sınırlı ise $y$ sınırlıdır. Böylece $x \in U$ iken $B \subseteq U$, $x \in V$ iken $B \subseteq V$ olur ve $U$ ile $V$ açıktır.
:::

Çarpım topolojisinde aynı kümeler açık değildir: $0$ çevresindeki temel bir açık küme sınırsız diziler içerir, çünkü sonlu sayıda koordinat dışındakilerin hepsini serbest bırakır.

::: check chk:tcon-products
1. Sierpiński uzayının $[0, 1]$ ile çarpımının bağlantılı olduğunu gösterin.
2. $X$ bağlantılı ve $Y$ iki noktalı bir ayrık uzay ise $X \times Y$ bağlantılı mıdır?
3. Bir indeksten itibaren $0$ olan dizilerin kümesinin, çarpım topolojisiyle $\mathbb{R}^\omega$ içinde yoğun olduğunu, kutu topolojisiyle ise yoğun olmadığını gösterin.
:::
