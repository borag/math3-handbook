---
title: İfade
source: content/G1-topology/09-tychonoff/01-tych-statement.md
source_hash: "34bab00e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$(X_i)_{i \in I}$ uzayların bir ailesi olsun ve $\prod_{i \in I} X_i$ kümesine @def:spq-product içindeki çarpım topolojisini verin. Bir temel açık küme, her $U_i$ kümesi $X_i$ içinde açık olan ve sonlu sayıda $i$ dışında $U_i = X_i$ olan bir $\prod_i U_i$ kümesidir. $I$ indis kümesi sonlu, sayılabilir ya da sayılamaz olabilir.

::: theorem thm:tych-tychonoff (Tychonoff teoremi)
Kompakt uzayların çarpımı kompakttır.
:::

::: lean thm:tych-tychonoff
:::

Kısım 2 ispatı verir. $X_i$ kümelerinden biri boşsa çarpım boştur ve dolayısıyla kompakttır. Öbür durumda çarpım boş değildir, ama bu bile seçim aksiyomunu gerektirir: $\prod_i X_i$ kümesinin bir noktası, $(X_i)$ ailesi için bir seçim fonksiyonudur.

## Sonlu durum ve sınırları

İki çarpan için Bölüm 5, teoremi tüp lemmasıyla (@thm:tcpt-tube) ispatladı. $\mathcal{C}$, $X \times Y$ kümesinin bir açık örtüsü olsun. Her $\{ x \} \times Y$ dilimi kompakttır, bu yüzden $\mathcal{C}$ içindeki sonlu sayıda küme onu örter ve tüp lemmasına göre bu kümelerin birleşimi bir $W_x \times Y$ tüpünü içerir. $W_x$ açık kümelerinin sonlu tanesi $X$ kümesini örter, böylece $\mathcal{C}$ içindeki sonlu sayıda küme $X \times Y$ kümesini örter. Sonra tümevarım @thm:tcpt-finite-product sonucunu verir.

Tümevarım sonsuz bir çarpıma ulaşmaz. Her sonlu $X_1 \times \dots \times X_n$ çarpımını verir, ama sonsuz bir çarpım, sonlu çarpımlardan oluşan bir zincirin son adımı değildir. $[0, 1]^{\mathbb{N}}$ kümesini $[0, 1] \times Y$ olarak yazabiliriz; burada $Y$, $n \ge 1$ koordinatlarının çarpımıdır. O zaman tüp lemması $Y$ kümesinin kompakt olmasını ister ve $Y$ yine sonsuz sayıda aralığın çarpımıdır, bu yüzden argüman bir döngüye girer (@fig:tych-tube).

::: figure fig:tych-tube {fig=g1-tych-tube width=1.0}
(a) $Y$ kompakt iken $X \times Y$ içinde tüp lemması: $\{ x \} \times Y$ dilimini içeren bir açık küme, bir $W \times Y$ tüpünü içerir. (b) $[0, 1]^{\mathbb{N}}$ küpü, $[0, 1] \times Y$ olarak; burada $Y$ diğer koordinatların çarpımıdır. Tüp lemması $Y$ kümesinin kompakt olmasını ister ve $Y$ aynı türden bir küptür.
:::

Kısım 2'deki ispat bunun yerine ultrafiltreleri kullanır. Bütün koordinatları aynı anda ele alır, bu yüzden $I$ kümesinin büyüklüğünün bir rolü yoktur.

## Kutu topolojisi

@def:spq-box içindeki kutu topolojisinin açık kümeleri, çarpım topolojisininkinden daha çoktur. Açık küme çoğalınca açık örtüler de çoğalır ve kompaktlık bozulabilir.

::: proposition prop:tych-box (Kutu topolojisi çok incedir)
Kutu topolojisiyle, $\{ 0, 1 \}$ ayrık uzayının kopyalarının çarpımı olan $\{ 0, 1 \}^{\mathbb{N}}$ ayrıktır ve $[0, 1]^{\mathbb{N}}$ kompakt değildir.
:::

::: proof
$x \in \{ 0, 1 \}^{\mathbb{N}}$ için $\prod_n \{ x_n \}$ kutusu açıktır ve $\{ x \}$ kümesine eşittir. Böylece her nokta açıktır ve uzay ayrıktır. Uzay sonsuzdur, bu yüzden noktalarından oluşan örtünün sonlu bir alt örtüsü yoktur. Kapalı kümelerin çarpımı kutu topolojisinde kapalıdır, çünkü tümleyeni kutuların birleşimidir. Böylece $\{ 0, 1 \}^{\mathbb{N}}$, kutu topolojili $[0, 1]^{\mathbb{N}}$ uzayının kapalı bir alt uzayıdır ve bu alt uzayın topolojisi $\{ 0, 1 \}^{\mathbb{N}}$ üzerindeki kutu topolojisidir. $[0, 1]^{\mathbb{N}}$ kompakt olsaydı, bu kapalı alt uzay @thm:tcpt-closed-subset gereğince kompakt olurdu. Kompakt değildir, bu yüzden $[0, 1]^{\mathbb{N}}$ kompakt değildir.
:::

Demek ki çarpım topolojisi iki kez doğru seçimdir. Bir çarpıma giden ve koordinatları sürekli olan dönüşümleri sürekli yapar (@thm:spq-product-universal) ve kompakt uzayların çarpımlarını kompakt yapar. Sonlu sayıda uzayın çarpımında iki topoloji aynıdır.

::: check chk:tych-statement
1. $\prod_n (0, 1)$ kümesi, çarpım topolojisiyle $[0, 1]^{\mathbb{N}}$ içinde açık mıdır? Kutu topolojisiyle açık mıdır?
2. $n$ üzerinde tümevarım, $[0, 1]^{\mathbb{N}}$ kümesinin kompakt olduğunu neden ispatlayamaz?
3. Çarpım topolojisiyle $\{ 0, 1 \}^{\mathbb{N}}$ ayrık mıdır?
:::
