---
title: Beş lemması
source: content/A6-modules/02-exact-sequences/02-exsq-five.md
source_hash: "faa619e8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Bir elemanı kovalamak

Diyagram kovalama, bir diyagramın dönüşümleri üzerine bir önermeyi tek bir elemanın peşinden giderek ispatlar. Her adım tek bir olguyu kullanır: bir kare değişmelidir, bir satır bir yerde tamdır ya da bir dönüşüm birebir veya örtendir. Bu türden ilk sonuç, iki kısa tam dizinin orta terimlerini karşılaştırır.

::: proposition prop:exsq-short-five (Kısa beş lemması)
@eq:exsq-ses-map ile verilen kısa tam dizilerin bir dönüşümünde, $a$ ve $c$ izomorfizma ise $b$ de izomorfizmadır.
:::

::: proof
Birebir olduğunu gösterelim: $b(y) = 0$ olsun. O zaman $c(g(y)) = g'(b(y)) = 0$ olur. $c$ birebir olduğu için $g(y) = 0$ bulunur. Tamlıktan dolayı bir $x \in A$ için $y = f(x)$ olur. O zaman $f'(a(x)) = b(f(x)) = 0$ olur. $f'$ ve $a$ birebir olduğundan $x = 0$ ve $y = 0$ bulunur.

Örten olduğunu gösterelim: $y' \in B'$ olsun. $c$ ve $g$ örten olduğu için bir $y \in B$ için $g'(y') = c(g(y))$ olur. O zaman $g'(y' - b(y)) = g'(y') - c(g(y)) = 0$ olur. Bu yüzden bir $x' \in A'$ için $y' - b(y) = f'(x')$ bulunur. $a$ örten olduğu için $x' = a(x)$ yazılır. Böylece $y' = b(y) + f'(a(x)) = b(y + f(x))$ olur.
:::

::: lean prop:exsq-short-five
:::

Lemma $b$ dönüşümüne ihtiyaç duyar. Uç terimleri aynı olan iki kısa tam dizinin orta terimleri izomorf olmayabilir: $0 \to \mathbb{Z}/2 \to \mathbb{Z}/4 \to \mathbb{Z}/2 \to 0$ ve $0 \to \mathbb{Z}/2 \to \mathbb{Z}/2 \oplus \mathbb{Z}/2 \to \mathbb{Z}/2 \to 0$ (A4, @ex:modh-split). Uçlarda birim dönüşümler olan değişmeli bir diyagram oluşturan hiçbir $b$ yoktur.

## Beş lemması

Genel biçim olan **beş lemması** (five lemma), beşer modüllü iki satır içerir.

::: theorem thm:exsq-five (Beş lemması)
Satırları tam olan, sol $R$-modüllerin şu değişmeli diyagramı verilsin:
$$ \begin{array}{ccccccccc} A_1 & \xrightarrow{f_1} & A_2 & \xrightarrow{f_2} & A_3 & \xrightarrow{f_3} & A_4 & \xrightarrow{f_4} & A_5 \\ \downarrow \alpha & & \downarrow \beta & & \downarrow \gamma & & \downarrow \delta & & \downarrow \varepsilon \\ B_1 & \xrightarrow{g_1} & B_2 & \xrightarrow{g_2} & B_3 & \xrightarrow{g_3} & B_4 & \xrightarrow{g_4} & B_5 \end{array} $$

1. $\beta$ ve $\delta$ birebir ve $\alpha$ örten ise $\gamma$ birebirdir.
2. $\beta$ ve $\delta$ örten ve $\varepsilon$ birebir ise $\gamma$ örtendir.

Dolayısıyla $\alpha$, $\beta$, $\delta$ ve $\varepsilon$ izomorfizma ise $\gamma$ da izomorfizmadır.
:::

::: proof
Madde 1, @fig:exsq-five-chase içindeki resimde gösterilen kovalamadır. $\gamma(x) = 0$ olacak şekilde $x \in A_3$ alalım.

1. $\delta(f_3(x)) = g_3(\gamma(x)) = 0$ olur ve $\delta$ birebir olduğu için $f_3(x) = 0$ bulunur.
2. Üst satır $A_3$ teriminde tam olduğundan, bir $y \in A_2$ için $x = f_2(y)$ olur.
3. $g_2(\beta(y)) = \gamma(f_2(y)) = 0$ olur ve alt satır $B_2$ teriminde tam olduğundan, bir $z \in B_1$ için $\beta(y) = g_1(z)$ bulunur. $\alpha$ örten olduğu için bir $w \in A_1$ için $z = \alpha(w)$ olur.
4. $\beta(f_1(w)) = g_1(\alpha(w)) = \beta(y)$ olur ve $\beta$ birebir olduğu için $y = f_1(w)$ bulunur. Üst satır $A_2$ teriminde tam olduğundan $x = f_2(f_1(w)) = 0$ olur.

Madde 2, aynı uzunlukta ve ters yönde bir kovalamadır (@exr:exsq-five-onto).
:::

::: lean thm:exsq-five
:::

::: figure fig:exsq-five-chase {fig=a6-exsq-five-chase width=0.95}
Beş lemmasında $\gamma$ dönüşümünün birebir olduğunu gösteren kovalama. $\gamma x = 0$ olacak şekilde $A_3$ içinden $x$ alın. Adım 1: $\delta(f_3 x) = 0$, yani $f_3 x = 0$. Adım 2: $x = f_2 y$. Adım 3: $z = \alpha w$ olmak üzere $\beta y = g_1 z$. Adım 4: $\beta(f_1 w) = \beta y$, yani $y = f_1 w$ ve $x = f_2 f_1 w = 0$.
:::

Kısa beş lemması, $A_1 = A_5 = B_1 = B_5 = 0$ ve $\beta = a$, $\gamma = b$, $\delta = c$ olan özel durumdur. Her madde koşulların yalnızca yarısını kullanır ve bu iki yarı, dört lemmasının iki maddesidir (@exr:exsq-four-lemma).

::: pitfall pit:exsq-five-hypotheses (İzomorfizma olmayan dış dönüşümler)
Dış dönüşümlerle ilgili koşullar atlanamaz. $0 \to \mathbb{Z} \xrightarrow{1} \mathbb{Z} \to 0 \to 0$ ve $0 \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to \mathbb{Z}/2 \to 0$ satırlarını $a = 1$, $b = 2$ ve $c = 0$ ile alın. İki kare de değişmelidir: $b \cdot 1 = 2 = 2 \cdot a$ olur ve $\mathbb{Z}/2$'ye giden iki yol da sıfırdır. Burada $a$ izomorfizmadır, $c$ birebirdir ama örten değildir ve $b$ örten değildir.
:::

::: check chk:exsq-five
1. Kısa beş lemmasında, $b$'nin örten olduğunun ispatı $a$ ve $c$ üzerindeki hangi koşulları kullanır?
2. Kısa tam dizilerin bir dönüşümünde $a$ ve $b$ izomorfizmadır. $c$ mutlaka izomorfizma mıdır?
3. Tuzak örneğinde $a$, $b$ ve $c$ dönüşümlerinin her birinin çekirdeğini ve koçekirdeğini bulun.
:::
