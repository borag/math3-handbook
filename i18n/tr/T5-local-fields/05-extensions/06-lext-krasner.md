---
title: "Krasner lemması"
source: content/T5-local-fields/05-extensions/06-lext-krasner.md
source_hash: "86a27cc7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{Q}_p$ üzerindeki bir polinomun bir katsayısı yalnızca küçük bir hatayla bilinir. Katsayıları biraz değiştirirsek köklere ve bir kökün ürettiği cisme ne olur? Kökler için cevap bir kestirimdir. Bölüm 3'teki gibi, $\lVert g \rVert$, $g(x)$'in katsayılarının mutlak değerlerinin en büyüğüdür.

::: lemma lem:lext-continuity (Kökler katsayılara sürekli olarak bağlıdır) {lean="none: the proof is long and is left to a later pass"}
$M$ Arşimetçi olmayan değerlemeli bir cisim olsun. $g, h \in M[x]$, $n$ dereceli monik polinomlar olsun ve $h(x)$'in $M$ üzerinde doğrusal çarpanların bir çarpımı olduğunu varsayın. $g(x)$'in her $\alpha \in M$ kökü için $h(x)$'in şunu sağlayan bir $\beta$ kökü vardır:
$$ \lvert \alpha - \beta \rvert \leq \bigl( \lVert g - h \rVert \cdot \max(1, \lvert \alpha \rvert)^{n - 1} \bigr)^{1/n} . $$ {#eq:lext-continuity}
:::

::: proof
$h(x) = \prod_i(x - \beta_i)$ olsun. $g - h$ polinomunun derecesi en çok $n - 1$'dir, dolayısıyla şu geçerlidir:
$$ \prod_{i = 1}^{n} \lvert \alpha - \beta_i \rvert = \lvert h(\alpha) \rvert = \lvert h(\alpha) - g(\alpha) \rvert \leq \lVert g - h \rVert \cdot \max(1, \lvert \alpha \rvert)^{n - 1} . $$
Soldaki $n$ çarpandan en az biri, sağ tarafın $n$-inci kökünden büyük değildir.
:::

$\frac1n$ üssü gereklidir. $g = x^n$ ve $h = x^n - \pi$ için $g(x)$'in $0$ kökünün $h(x)$'in her köküne uzaklığı $\lvert \pi \rvert^{1/n}$'dir.

Gerçek sayılar için, $x^2$'nin $x^2 + \varepsilon$'a küçük bir değişimi, bir kökün cismini $\mathbb{R}$'den $\mathbb{C}$'ye değiştirir. Çok katlı bir kökü olan bir polinom için bu, $\mathbb{Q}_p$ üzerinde de olur: $x^2 - \varepsilon$'un kökleri farklı küçük $\varepsilon$'lar için farklı cisimler üretir. Kökler farklı ise cisim kararlıdır. Nedeni sıradaki teoremdir.

::: theorem thm:lext-krasner (Krasner lemması)
$K$ tam olsun ve Arşimetçi olmasın; $a, b \in \bar K$ olsun ve $a$, $K$ üzerinde [[separable-element|ayrılabilir]] olsun. Şunu varsayın:
$$ \lvert b - a \rvert < \lvert a' - a \rvert \quad \text{bütün eşlenikler için: } a' \neq a \text{; bunlar } a \text{'nın şu cisim üzerindeki eşlenikleridir: } K . $$ {#eq:lext-krasner}
O zaman $K(a) \subseteq K(b)$'dir.
:::

::: proof
$a''$, $a$'nın $K(b)$ üzerindeki bir eşleniği olsun. $K(b)$ üzerinde, $\sigma(a) = a''$ olan bir $\sigma \colon K(b, a) \to K(b, a'')$ izomorfizması vardır. Bu, mutlak değeri korur (@cor:lext-conjugates), dolayısıyla şu geçerlidir:
$$ \lvert b - a'' \rvert = \lvert \sigma(b - a) \rvert = \lvert b - a \rvert . $$
O zaman $\lvert a'' - a \rvert \leq \max(\lvert a'' - b \rvert, \lvert b - a \rvert) = \lvert b - a \rvert$ olur. Ayrıca $a''$, $a$'nın $K$ üzerindeki bir eşleniğidir. @eq:lext-krasner gereğince bu yalnızca $a'' = a$ için olanaklıdır. Demek ki $a$'nın $K(b)$ üzerinde başka eşleniği yoktur. $a$, $K(b)$ üzerinde ayrılabilir olduğundan $K(b)$'dedir.
:::

::: lean thm:lext-krasner
:::

**Krasner lemması** (Krasner's lemma), $a$'ya yakın olan bir $b$ noktasının $a$'yı bildiğini söyler: $b$'den ve $K$'nin elemanlarından, $a$'yı cisim işlemleriyle hesaplayabiliriz. @fig:lext-krasner diski gösterir. Disk, içinde başka eşlenik bulunmadan olabileceği kadar büyüktür.

::: figure fig:lext-krasner {fig=t5-lext-krasner width=0.9}
$a = \sqrt[3]2$'nin $\mathbb{Q}_2$ üzerindeki $a$, $a'$, $a''$ eşlenikleri. Herhangi ikisinin uzaklığı $2^{-1/3}$'tür. $a$ çevresindeki, yarıçapı bu olan açık disk başka eşlenik içermez. Bu diskteki her cebirsel $b$ için $K(b)$ cismi $K(a)$'yı içerir. Üçü arasında $K(b)$'nin içermek zorunda olduğu biricik eleman $a$'dır.
:::

::: proposition prop:lext-near-polynomials (Yakın polinomlar aynı cisimleri verir) {lean="none: the proof needs the continuity of the roots, which this library has not stated yet"}
$K$ tam olsun ve Arşimetçi olmasın; $g \in K[x]$, derecesi $n \geq 2$ olan monik, indirgenemez ve ayrılabilir bir polinom olsun. $a$, $g(x)$'in $\bar K$'deki bir kökü, $\rho$, $a$'nın başka bir köke en küçük uzaklığı ve $R = \max(1, \lvert a \rvert)$ olsun. $h \in K[x]$, $n$ dereceli monik bir polinom olsun ve şunu sağlasın:
$$ \lVert g - h \rVert < \frac{\rho^n}{R^{n - 1}} . $$ {#eq:lext-krasner-bound}
O zaman $h(x)$ indirgenemez ve ayrılabilirdir ve $\lvert a - b \rvert < \rho$ ve $K(b) = K(a)$ olan bir $b$ kökü vardır.
:::

::: proof
@lem:lext-continuity gereğince $\bar K$'de, $h(x)$'in $\lvert a - b \rvert < \rho$ olan bir $b$ kökü vardır. Krasner lemması gereğince $K(a) \subseteq K(b)$'dir. Dolayısıyla
$$ n = [K(a) : K] \leq [K(b) : K] \leq n , $$
olur, demek ki $K(a) = K(b)$'dir ve $h(x)$, $b$'nin minimal polinomudur. Ayrılabilir $K(a)$ genişlemesinin bir elemanı ayrılabilirdir, dolayısıyla $h(x)$ ayrılabilirdir.
:::

$\rho$ ve $R$ sayıları $a$ kökünün seçimine bağlı değildir, çünkü eşleniklerin büyüklüğü aynıdır.

::: example ex:lext-near-cubic ($\sqrt[3]2$'ye yakın cisimler)
$\mathbb{Q}_2$ üzerinde $g(x) = x^3 - 2$ olsun. Kökler, $\zeta^2 + \zeta + 1 = 0$ olmak üzere $a$, $a\zeta$ ve $a\zeta^2$'dir. Şimdi $1 - \zeta$ bir birimdir, çünkü normu $3$'tür. Demek ki $\rho = \lvert a \rvert = 2^{-1/3}$ ve $R = 1$'dir ve sınır $\rho^3 = \frac12$'dir. Üç katsayıyı $4$'ün katları kadar değiştirebiliriz ve $\mathbb{Q}_2(\sqrt[3]2)$ cismi aynı kalır. Örneğin $x^3 + 4x + 6$'nın $\mathbb{Q}_2(\sqrt[3]2)$'de, bu cismi üreten bir kökü vardır.

Sınır yeterlidir ama gerekli değildir. @sec:lunr-tame kısmında, Newton çokgeninin eğimi $-\frac13$ olan yalnız bir kenarı bulunan her kübik polinomun aynı cismi verdiğini gösteriyoruz; örneğin $x^3 + 2x + 2$.
:::

::: corollary cor:lext-number-field (Yerel cisimler sayı cisimlerinden gelir) {lean="none: the proof needs the proposition on near polynomials, which this library has not stated yet"}
$E$, $\mathbb{Q}_p$'nin sonlu $n$ dereceli bir genişlemesi olsun. $\mathbb{Q}$ üzerindeki derecesi $n$ olan ve $E$'de yoğun olan bir $F \subseteq E$ sayı cismi vardır. Demek ki $E$, $F$'nin $p$'nin üstündeki bir yerdeki tamlamasıdır.
:::

::: proof
$n = 1$ için $F = \mathbb{Q}$ alın. $n \geq 2$ ve $a$'nın minimal polinomu $g(x)$ olmak üzere $E = \mathbb{Q}_p(a)$ olsun (@thm:sepn-primitive-element). $\mathbb{Q}$, $\mathbb{Q}_p$'de yoğun olduğundan @eq:lext-krasner-bound eşitsizliğini sağlayan $n$ dereceli monik bir $h \in \mathbb{Q}[x]$ vardır. Bunun $\mathbb{Q}_p(b) = E$ olan bir $b$ kökü vardır ve $h$, $\mathbb{Q}_p$ üzerinde, dolayısıyla $\mathbb{Q}$ üzerinde de indirgenemezdir. Dolayısıyla $F = \mathbb{Q}(b)$'nin derecesi $n$'dir. $1, b, \dots, b^{n - 1}$ elemanları $E$'nin $\mathbb{Q}_p$ üzerindeki bir tabanıdır ve $\mathbb{Q}$, $\mathbb{Q}_p$'de yoğundur. Demek ki $F = \bigoplus \mathbb{Q}b^i$, $E$'de yoğundur ve @cor:lcmp-recognize sonucunu uyguluyoruz.
:::

Demek ki karakteristiği $0$ olan her yerel cisim bir sayı cisminin bir tamlamasıdır (@thm:lcdv-classification).

::: check chk:lext-krasner
1. $a = \sqrt3 \in \bar{\mathbb{Q}}_5$ olsun. Krasner lemması hangi yarıçap için uygulanır? Bu diskte $b \neq a$ olan bir $b \in \mathbb{Q}_5(\sqrt3)$ verin.
2. $K = \mathbb{F}_p((t))$, $a^p = t$ ve $b = 0$ olsun. Teoremin hangi varsayımı bozulur ve sonuç geçerli midir?
3. $\mathbb{Q}_2$ üzerinde $x^2 - 5$ için @prop:lext-near-polynomials önermesindeki sınırı hesaplayın. $x^2 - 9$ ile sınırın burada keskin olduğunu gösterin.
:::
