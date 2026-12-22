---
title: Tam uzaylar
source: content/N3-real-analysis/03-complete-spaces/02-cmpl-complete.md
source_hash: "cb6f34f9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: definition def:cmpl-complete (Tam metrik uzay)
$X$ metrik uzayındaki her Cauchy dizisi $X$'in bir noktasına yakınsıyorsa $X$ metrik uzayına **tam metrik uzay** (complete metric space) denir; böyle bir uzayın **tam** olduğu da söylenir.
:::

::: lean def:cmpl-complete
:::

“$X$'in” sözü önemlidir. $\sqrt 2$'nin ondalık yaklaşımlarının dizisi $\mathbb{R}$'de yakınsar ama $\mathbb{Q}$'da limiti yoktur, bu yüzden $\mathbb{Q}$ tam değildir. @prop:cmpl-cauchy-bounded gereğince bir uzay, ancak ve ancak Cauchy dizileri yakınsak dizileriyle aynıysa tamdır.

Gerçek sayı doğrusu tamdır. Bu, N1'in Cauchy ölçütüdür (@thm:cauchy-criterion) ve N1 onu, Bolzano ve Weierstrass teoremiyle tamlık aksiyomundan (@def:reals-complete-field) çıkarır. Karşıtı da doğrudur: her Cauchy dizisinin yakınsadığı, Arşimet özelliğine sahip sıralı bir cisim tamlık aksiyomunu sağlar (@exr:cmpl-nested-intervals). Demek ki gerçek sayılar için metrik uzaylar anlamındaki tamlık, N1'deki tamlıktır. Ayrık bir uzay tamdır, bunu @ex:cmpl-cauchy-examples örneğinin 2. maddesi gösterir.

::: proposition prop:cmpl-rm-complete ($\mathbb{R}^m$ uzayı tamdır)
$\mathbb{R}^m$ uzayı $d_1$, $d_2$ ve $d_\infty$ metriklerinin her biri için tamdır.
:::

::: proof
Üç metriğin Cauchy dizileri aynıdır ve yakınsak dizileri de aynıdır, bu yüzden yalnızca $d_\infty$'u ele almak yeter. $(x_n)$, $d_\infty$ için bir Cauchy dizisi olsun ve koordinatları $x_n = (x_{n,1}, \dots, x_{n,m})$ olsun. Her $k$ için $|x_{n,k} - x_{l,k}| \le d_\infty(x_n, x_l)$ olur, bu yüzden $k$. koordinatlar gerçek sayılardan oluşan bir Cauchy dizisi oluşturur. Cauchy ölçütüne göre bu dizinin bir $y_k$ limiti vardır. $y = (y_1, \dots, y_m)$ olsun. $\varepsilon > 0$ verilsin. Her $k$ için, $n \ge N_k$ olduğunda $|x_{n,k} - y_k| < \varepsilon$ olacak biçimde bir $N_k$ vardır. $n \ge \max(N_1, \dots, N_m)$ için $d_\infty(x_n, y) < \varepsilon$ elde ederiz. Demek ki $x_n \to y$.
:::

::: lean prop:cmpl-rm-complete
:::

Sonlu sayıda koordinat üzerinden maksimum almak, diziler için işlemeyen adımdır. @sec:cmpl-function-spaces kısmı ise dizi ve fonksiyon uzaylarını farklı bir akıl yürütmeyle ele alır.

## Kapalı alt uzaylar

Birçok tam uzay, daha büyük bir tam uzayın alt kümesidir. Aşağıdaki teorem hangi alt kümelerin bu özelliği devraldığını söyler.

::: theorem thm:cmpl-closed-subspace (Tam alt uzaylar)
$Y$, bir $X$ metrik uzayının alt kümesi olsun ve alt uzay metriğiyle donatılsın.

1. $Y$ tamsa $Y$, $X$'in kapalı bir kümesidir.
2. $X$ tamsa ve $Y$, $X$'in kapalı bir kümesiyse $Y$ tamdır.

Demek ki tam bir uzayın bir alt kümesi ancak ve ancak kapalıysa tamdır.
:::

::: proof
Madde 1 için $y_n \in Y$ olsun ve $X$'te $y_n \to x$ olsun. @prop:cmpl-cauchy-bounded gereğince $(y_n)$ bir Cauchy dizisidir. $Y$'deki uzaklıklar $X$'teki uzaklıklarla aynıdır, bu yüzden $(y_n)$, $Y$'nin bir Cauchy dizisidir ve $Y$'de bir $y \in Y$ limiti vardır. O hâlde dizi $X$'te de $y$'ye yakınsar ve $X$'te limitler tek olduğundan $x = y \in Y$ olur. @thm:mtop-closed-sequential gereğince $Y$ kapalıdır.

Madde 2 için $(y_n)$, $Y$'nin bir Cauchy dizisi olsun. Bu dizi $X$'in de bir Cauchy dizisidir, bu yüzden $X$'te bir $x$ limiti vardır. $Y$ kapalı olduğundan @thm:mtop-closed-sequential gereğince $x \in Y$ olur. Demek ki $(y_n)$ dizisi $Y$'de yakınsar.
:::

::: lean thm:cmpl-closed-subspace
:::

Madde 1, tam olsun ya da olmasın her $X$ metrik uzayında geçerlidir. Tam bir uzayın, onu aynı uzaklıklarla içeren her uzayda kapalı olduğunu söyler. Madde 2 ise bir anda çok sayıda tam uzay verir.

::: example ex:cmpl-complete-examples (Tam ve tam olmayan alt uzaylar)
1. $[a, b]$, $[0, \infty)$, $\mathbb{Z}$ ve $\{0\} \cup \{ 1/n : n \ge 1 \}$ kümeleri $\mathbb{R}$'nin kapalı kümeleridir, bu yüzden tamdır.
2. $(0, 1]$ ve $\{ 1/n : n \ge 1 \}$ kümeleri $\mathbb{R}$'de kapalı değildir, bu yüzden tam değildir. $1/n$ dizisi bunların her birinde, orada limiti olmayan bir Cauchy dizisidir.
3. $\mathbb{Q}$ kümesi $\mathbb{R}$'de kapalı değildir ve irrasyonel sayıların $\mathbb{R} \setminus \mathbb{Q}$ kümesi de kapalı değildir. Bunların hiçbiri olağan uzaklıkla tam değildir.
4. Kapalı birim yuvar $\{ x : x_1^2 + \dots + x_m^2 \le 1 \}$ ve küre $\{ x : x_1^2 + \dots + x_m^2 = 1 \}$, $\mathbb{R}^m$'nin kapalı kümeleridir, bu yüzden tamdır.
:::

## Tamlık, açık kümelerin bir özelliği değildir

Aynı açık kümelere sahip iki metrik, tamlık konusunda aynı sonucu vermek zorunda değildir. $\mathbb{R}$ üzerinde $d(x, y) = |\arctan x - \arctan y|$ metriği olağan metriğe denktir. Olağan metrik $\mathbb{R}$'yi tam yapar, oysa $d$ için $x_n = n$ dizisi limiti olmayan bir Cauchy dizisidir (@ex:cmpl-cauchy-examples örneğinin 4. maddesi). Öbür yönde, $(0, 1)$ olağan metrikle tam değildir ve @exr:cmpl-open-interval, $(0, 1)$ üzerinde onu tam yapan denk bir metrik verir.

Demek ki tamlık metriğin bir özelliğidir ve açık kümeler onu belirlemez. G1, yalnızca açık kümelere bağlı bir özelliğe topolojik özellik der ve tamlık böyle bir özellik değildir. Öte yandan karşılaştırılabilir metriklerin Cauchy dizileri aynıdır ve yakınsak dizileri de aynıdır. Dolayısıyla $d$ ve $d'$, @eq:ms-comparable koşulunu sağlıyorsa $X$, ancak ve ancak $d'$ için tamsa $d$ için tamdır.

::: check chk:cmpl-complete
1. $\mathbb{R}$'nin şu alt kümelerinden hangileri tamdır: $[1, \infty)$, $\mathbb{N}$, $\{ 1 + 1/n : n \ge 1 \}$, $\mathbb{Q} \cap [0, 1]$?
2. $\{ (x, y) : xy = 1 \}$ kümesi, düzlemin $d_2$ metriğiyle tam mıdır? Açık disk tam mıdır?
3. $Y$, bir metrik uzayın sonlu bir alt kümesi olsun. $Y$'nin tam olduğunu iki yolla gösterin.
:::
