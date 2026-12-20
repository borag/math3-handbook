---
title: Kapalı kümeler, yığılma noktaları ve yalıtılmış noktalar
source: content/N3-real-analysis/02-open-closed/03-mtop-closed-sets.md
source_hash: "ae15ccfc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: definition def:mtop-closed-set (Kapalı küme)
$X \setminus F$ tümleyeni açık olduğunda, $F \subseteq X$ kümesine $X$'in **kapalı küme**si (closed set) denir. Bu durumda $F$'nin $X$ içinde **kapalı** olduğunu da söyleriz.
:::

::: lean def:mtop-closed-set
:::

$[a, b]$ aralığı $\mathbb{R}$'nin kapalı bir kümesidir, çünkü tümleyeni $(-\infty, a)$ ve $(b, \infty)$ açık kümelerinin birleşimidir. Her $\overline{B}(x, r)$ kapalı yuvarı kapalı bir kümedir. $d(x, y) > r$ ise $y$ merkezli ve $s = d(x, y) - r$ yarıçaplı yuvar $\overline{B}(x, r)$ ile kesişmez: $d(y, z) < s$ olan bir $z$ noktası için $d(x, z) \ge d(x, y) - d(y, z) > r$ olur. Aynı akıl yürütme $r = 0$ için de geçerlidir, bu yüzden tek noktalı her $\{x\}$ kümesi kapalıdır.

Açık ve kapalı birbirinin karşıtı değildir. $[0, 1)$ aralığı $\mathbb{R}$ içinde ne açıktır ne kapalıdır. $\emptyset$ ve $X$ kümeleri hem açık hem kapalıdır. Ayrık metrikte her küme hem açık hem kapalıdır, çünkü her kümenin tümleyeni açıktır. @thm:mtop-open-set-algebra içindeki kümelerin De Morgan kurallarıyla (@prop:sets-de-morgan-families) tümleyenleri alınırsa kapalı kümelerin kuralları elde edilir.

::: corollary cor:mtop-closed-set-algebra (Kapalı kümelerin kesişimleri ve birleşimleri)
$\emptyset$ ve $X$ kümeleri kapalıdır. Kapalı kümelerden oluşan herhangi bir ailenin kesişimi kapalıdır ve sonlu sayıda kapalı kümenin birleşimi kapalıdır.
:::

::: lean cor:mtop-closed-set-algebra
:::

Burada da “sonlu” sözcüğü önemlidir: $[1/n, 1]$ kapalı aralıklarının birleşimi $(0, 1]$'dir ve bu küme kendi yığılma noktası $0$'ı içermez. Her sonlu küme, tek noktalı kümelerin sonlu birleşimi olarak kapalıdır.

## Kapalı kümeler ve limitler

$[0, 1]$ kapalı aralığı kendi dizilerinin limitlerini içinde tutar. Tümleyenle verilen tanım bu özelliği yakalar.

::: theorem thm:mtop-closed-sequential (Kapalı kümeler limitlerini içinde tutar)
$F \subseteq X$ kümesi ancak ve ancak şu özelliğe sahipse kapalıdır: her $n$ için $x_n \in F$ ise ve $X$ içinde $x_n \to x$ ise $x \in F$ olur.
:::

::: proof
$F$ kapalı olsun ve $x_n \in F$, $x_n \to x$ olsun. $x \notin F$ olduğunu varsayalım. $F$'nin tümleyeni açıktır, bu yüzden bir $B(x, r)$ yuvarı $F$ ile kesişmez. Ama büyük $n$ için $x_n \in B(x, r)$ ve $x_n \in F$ olur. Bu bir çelişkidir, dolayısıyla $x \in F$.

Tersine, $F$ bu özelliğe sahip olsun ve $x \notin F$ olsun. $x$ merkezli bir yuvarın $F$ ile kesişmediğini gösteririz. Aksi hâlde her $B(x, 1/n)$ yuvarı $F$'den bir $x_n$ noktası içerir. O zaman $d(x_n, x) < 1/n$ olur, yani $x_n \to x$ ve özellik $x \in F$ verir. Bu bir çelişkidir. Demek ki $F$'nin tümleyeni açıktır ve $F$ kapalıdır.
:::

::: lean thm:mtop-closed-sequential
:::

Teorem, tümleyenin bütün noktaları hakkındaki bir soruyu dizilerle ilgili bir soruya çevirir ve ikinci biçimi kontrol etmek çoğu zaman daha kolaydır (@fig:mtop-closed-limit). Bir kümenin kapalı olup olmadığı sorusunun cevabı metriğe bağlı olabilir, sonraki örnek bunu gösterir.

::: figure fig:mtop-closed-limit {fig=n3-mtop-closed-limit width=0.55}
Düzlemin kapalı bir $F$ kümesi. Kenarı $F$'ye ait olduğu için düz çizgiyle çizilmiştir. $F$ içindeki bir $x_n$ dizisi kenardaki $x$ noktasına yakınsar ve $x$ noktası $F$ içindedir. $F$ dışındaki bir $y$ noktasının, $F$ ile kesişmeyen bir yuvarı vardır.
:::

::: example ex:mtop-closed-depends (Bir metrik için kapalı, başka bir metrik için kapalı olmayan küme)
$F$, $[0, 1]$ üzerinde $f(0) = 0$ olan sürekli $f$ fonksiyonlarının kümesi olsun. $d_\infty$ düzgün uzaklığıyla $F$ kapalı bir kümedir. $f_n \in F$ ve $d_\infty(f_n, f) \to 0$ ise $|f(0)| = |f(0) - f_n(0)| \le d_\infty(f_n, f) \to 0$ olur, yani $f(0) = 0$. @prop:ms-l1-distance içindeki $L^1$ uzaklığı $d_1$ ile $F$ kapalı değildir. $f_n(x) = \min(nx, 1)$ fonksiyonları $F$ içindedir, sabit $1$ fonksiyonu ise değildir. Grafikleri arasındaki alan bir üçgendir, bu yüzden $d_1(f_n, 1) = \tfrac{1}{2n} \to 0$.
:::

## Yığılma noktaları ve yalıtılmış noktalar

::: definition def:mtop-limit-point (Yığılma noktası)
$A \subseteq X$ olsun. Her $B(x, r)$ yuvarı $A$'nın $x$'ten farklı bir noktasını içeriyorsa, $x \in X$ noktasına $A$'nın **yığılma noktası** (limit point) denir.
:::

::: lean def:mtop-limit-point
:::

::: definition def:mtop-isolated-point (Yalıtılmış nokta)
Bir $B(a, r)$ yuvarı $A$'nın $a$'dan başka hiçbir noktasını içermiyorsa, $a \in A$ noktasına $A$'nın **yalıtılmış nokta**sı (isolated point) denir.
:::

::: lean def:mtop-isolated-point
:::

$A$'nın bir yığılma noktası $A$ içinde olmak zorunda değildir ve $A$'nın her noktası ya $A$'nın bir yığılma noktasıdır ya da $A$'nın bir yalıtılmış noktasıdır. $\mathbb{R}$ içinde $[0, 1]$'in her noktası $(0, 1)$'in bir yığılma noktasıdır. $\mathbb{Z}$'nin her noktası $\mathbb{Z}$'nin bir yalıtılmış noktasıdır ve $\mathbb{Z}$'nin yığılma noktası yoktur. Her gerçek sayı $\mathbb{Q}$'nun bir yığılma noktasıdır. Ayrık metrikte hiçbir kümenin yığılma noktası yoktur.

::: example ex:mtop-limit-isolated (Bir kümenin yığılma noktaları ve yalıtılmış noktaları)
$\mathbb{R}$ içinde $A = [0, 1) \cup \{2\} \cup \{ 4 - \tfrac1n : n \ge 1 \}$ olsun. $A$'nın yığılma noktaları $[0, 1]$'in noktaları ve $4$ noktasıdır. $A$'nın yalıtılmış noktaları $2$ ve $3, 3\tfrac12, 3\tfrac23, \dots$ noktalarıdır (@fig:mtop-limit-isolated). $1$ noktası ve $4$ noktası $A$ içinde olmayan yığılma noktalarıdır.
:::

::: figure fig:mtop-limit-isolated {fig=n3-mtop-limit-isolated width=0.85}
Doğru üzerinde $A = [0, 1) \cup \{2\} \cup \{ 4 - 1/n : n \ge 1 \}$ kümesi. Yığılma noktaları $[0, 1]$'in noktaları ve $4$ noktasıdır, bunlar doğrunun altında çizilmiştir. Dolu noktalarla çizilen yalıtılmış noktaları $2$ ve $4$'e doğru sıkışan $4 - 1/n$ noktalarıdır.
:::

::: proposition prop:mtop-limit-point-sequence (Dizilerle yığılma noktaları)
$A \subseteq X$ ve $x \in X$ için şunlar denktir:

1. $x$, $A$'nın bir yığılma noktasıdır;
2. $A \setminus \{x\}$ içinde $x$'e yakınsayan bir nokta dizisi vardır;
3. $x$ merkezli her yuvar $A$'nın sonsuz sayıda noktasını içerir.
:::

::: proof
1'den 2'ye: $a_n \ne x$ olacak şekilde $a_n \in A \cap B(x, 1/n)$ seçin; o zaman $a_n \to x$. 2'den 3'e: $A \setminus \{x\}$ içinde $a_n \to x$ olsun ve $r > 0$ olsun. $B(x, r)$ yuvarı $A$'nın yalnızca sonlu sayıda noktasını içerseydi, pozitif $d(a_n, x)$ sayıları yalnızca sonlu sayıda değer alırdı ve 0'a yakınsayamazlardı. 3'ten 1'e: $A$'nın sonsuz sayıda noktasını içeren bir yuvar, $x$'ten farklı bir nokta içerir.
:::

::: lean prop:mtop-limit-point-sequence
:::

@thm:mtop-closed-sequential ve madde 2 gereğince, kapalı bir küme bütün yığılma noktalarını içerir. Tersine, yığılma noktalarını içeren bir $F$ kümesi kapalıdır: $x_n \in F$ ve $x_n \to x$ ise ya bir $n$ için $x_n = x$ olur ya da madde 2 gereğince $x$, $F$'nin bir yığılma noktasıdır. Her iki durumda da $x \in F$. Demek ki bir küme ancak ve ancak bütün yığılma noktalarını içeriyorsa kapalıdır. Kapalı kümenin ilk tanımı buydu; Cantor bu tanımı 1884'te sayı kümeleri için vermişti.

::: check chk:mtop-closed-sets
1. $\mathbb{Z}$, $\{1/n : n \ge 1\}$ ve $\{0\} \cup \{1/n : n \ge 1\}$ kümelerinden hangileri $\mathbb{R}$ içinde kapalıdır? Her birinin yığılma noktalarını bulun.
2. $\{ x \in \mathbb{R}^2 : x_1^2 + x_2^2 = 1 \}$ birim çemberinin düzlemde kapalı olduğunu dizilerle gösterin.
3. $\ell^\infty$ içinde, her $k$ için $x_k \ge 0$ olan dizilerin kümesinin kapalı olduğunu gösterin.
:::
