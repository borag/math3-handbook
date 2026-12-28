---
title: "Üç model"
source: content/G6-riemann-surfaces/09-uniformization/01-unfm-models.md
source_hash: "4d9c2954"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{P}^1$ küresi, $\mathbb{C}$ düzlemi ve $\mathbb{D}$ birim diski, bu bölümün teoreminin gereksindiği yüzeylerdir. Bu kısım bunların farklı olduğunu gösterir ve ispatın planını verir.

## Modeller ve otomorfizmaları

::: proposition prop:unfm-models (Üç model) {lean="none: Mathlib has no complex structure on the Riemann sphere, so the statements about it and part 3 are missing, and Lean does not show that the Cayley map is onto the disc"}
1. $\mathbb{P}^1$, $\mathbb{C}$ ve $\mathbb{D}$ basit bağlantılıdır (@def:fgrp-simply-connected) ve bunların hiçbir ikisi biholomorf değildir.
2. $H = \{ \operatorname{Im} z > 0 \}$ üst yarı düzlemi, $z \mapsto \frac{z - i}{z + i}$ ile $\mathbb{D}$'ye biholomorftur.
3. $\mathbb{P}^1$'in her otomorfizmasının bir sabit noktası vardır. $\mathbb{C}$'nin sabit noktası olmayan otomorfizmaları, $b \neq 0$ olan $z \mapsto z + b$ ötelemeleridir.
:::

::: proof
1. @prop:fgrp-sphere gereğince $S^2$ küresi basit bağlantılıdır. $\mathbb{C}$ ve $\mathbb{D}$ kümeleri dışbükeydir, dolayısıyla basit bağlantılıdır. Yalnızca $\mathbb{P}^1$ kompakttır. Holomorf bir $\mathbb{C} \to \mathbb{D}$ dönüşümü sınırlı bir tam fonksiyondur, dolayısıyla Liouville teoremi (@thm:cif-liouville) gereğince sabittir ve biholomorf değildir.
2. $|z - i| < |z + i|$, ancak ve ancak $z$, $i$'ye $-i$'ye olduğundan daha yakınsa, yani $\operatorname{Im} z > 0$ ise sağlanır. Ters dönüşüm $w \mapsto i \frac{1 + w}{1 - w}$'dir.
3. @thm:rsurf-automorphisms teoremini kullanırız. $\mathbb{P}^1$'in bir otomorfizması bir $\frac{az + b}{cz + d}$ Möbius dönüşümüdür. $c = 0$ ise $\infty$'u sabit bırakır. $c \neq 0$ ise $c z^2 + (d - a) z - b = 0$ denkleminin $\mathbb{C}$'de bir kökü vardır ve bu kök bir sabit noktadır. $\mathbb{C}$'nin bir otomorfizması, $a \neq 0$ olmak üzere $az + b$'dir. $a \neq 1$ ise $\frac{b}{1 - a}$'yı sabit bırakır.
:::

Düzlem ile disk homeomorftur; örneğin $z \mapsto z/(1 + |z|)$ dönüşümü $\mathbb{C}$'den $\mathbb{D}$ üzerine böyle bir homeomorfizmadır. Demek ki topoloji onları birbirinden ayırmaz, ama karmaşık yapı ayırır. Diskin sabit olmayan sınırlı holomorf fonksiyonları vardır, düzlemin ise hiç yoktur. Otomorfizmalar aynı farkı gösterir. $\mathbb{P}^1$'in, $\mathbb{C}$'nin ve $H$'nin otomorfizmaları sırasıyla $3$ karmaşık sayıyla, $2$ karmaşık sayıyla ve $3$ gerçek sayıyla verilir.

## İspatın planı

$X$ basit bağlantılı bir Riemann yüzeyi olsun. $X$'ten $\mathbb{P}^1$'e giden birebir bir holomorf dönüşüm istiyoruz. [[riemann-mapping-theorem|Riemann dönüşüm teoremi]] (@thm:rmt-riemann-mapping) gereğince $\mathbb{C}$'deki basit bağlantılı bölgeleri biliyoruz, dolayısıyla böyle bir dönüşüm sorunu çözer.

Diske giden, bir $p$ noktasında $f(p) = 0$ olan ve başka sıfırı olmayan bir $f$ dönüşümü arayın. O zaman $G = - \log |f|$, $X \setminus \{ p \}$ üzerinde harmonik ve pozitiftir ve $p$'de logaritmik bir kutbu vardır. Fizik diliyle $G$, $X$'in sınırı $0$ potansiyelinde tutulduğunda $p$'deki bir nokta yükün potansiyelidir. $\mathbb{D}$ üzerinde $p = 0$ ile bu $- \log |z|$'dir. Demek ki önce $G$'yi arar, sonra $G$'den $f$'yi buluruz.

Bu yalnızca $G$ varsa işler. $\mathbb{P}^1$ üzerinde yoktur, çünkü kompakt bir yüzey üzerinde tek bir logaritmik kutbu olan bir harmonik fonksiyonun, karşılığı bulunmayan bir yükü olurdu. $\mathbb{C}$ üzerinde de yoktur. $|z| < R$ diskinin potansiyeli $\log(R/|z|)$'dir ve $R \to \infty$ iken $\infty$'a ıraksar. İspatı Kısım 9.4 verir. Bu durumlarda ikinci bir fonksiyon, Kısım 4.6'nın $1/z$ gibi bir kutbu olan dipolünü kullanır ve $\mathbb{P}^1$'e giden bir dönüşümü doğrudan elde ederiz.

$G$'yi bulmak için bir yüzey üzerinde sınır değer problemlerinin çözümlerine ihtiyacımız var. $X$ üzerinde herhangi bir holomorf fonksiyonun var olduğunu varsaymıyoruz. Perron'un fikri, harmonik fonksiyonları, yazılması kolay fonksiyonların üst zarfları olarak kurar. Kısım 9.2 ve 9.3 bunu açıklar.

::: check chk:unfm-models
1. $\{ 0 < \operatorname{Im} z < \pi \}$ şeridinden $\mathbb{D}$ üzerine biholomorf bir dönüşüm bulun.
2. $\mathbb{C} \setminus \{ 0 \}$ ile $\mathbb{D} \setminus \{ 0 \}$'ın biholomorf olmadığını gösterin.
3. $H$'nin, $H$'de sabit noktası olmayan bir otomorfizmasını ve tam olarak bir sabit noktası olan bir otomorfizmasını bulun.
:::
