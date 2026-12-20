---
title: İç, kapanış ve sınır
source: content/N3-real-analysis/02-open-closed/04-mtop-closure.md
source_hash: "8d5aa5ca"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Her küme bir açık küme ile bir kapalı küme arasında yer alır. Kümenin içindeki en büyük açık küme onun içidir, kümeyi saran en küçük kapalı küme ise onun kapanışıdır. N2, bu kümeleri $\mathbb{R}^n$ içinde yuvarlarla tanımladı ve aynı tanımlar her metrik uzayda geçerlidir.

::: definition def:mtop-interior (İç)
$A \subseteq X$ olsun. $A$ içinde kalan bir $B(x, r)$ yuvarı varsa $x$ noktasına $A$'nın bir iç noktası denir. $A$'nın iç noktalarının kümesine $A$'nın **iç**i (interior) denir ve $\operatorname{int} A$ ile yazılır.
:::

::: lean def:mtop-interior
:::

::: definition def:mtop-closure (Kapanış)
$A \subseteq X$ olsun. $A$'nın **kapanış**ı (closure), $d(x, A) = 0$ olan $x \in X$ noktalarının kümesi $\overline{A}$'dır. Başka bir deyişle, her $B(x, r)$ yuvarı $A$'nın bir noktasını içeriyorsa $x \in \overline{A}$ olur.
:::

::: lean def:mtop-closure
:::

::: definition def:mtop-boundary (Sınır)
$A \subseteq X$ kümesinin **sınır**ı (boundary), $\partial A = \overline{A} \setminus \operatorname{int} A$ kümesidir. $x$ merkezli her yuvar $A$'nın bir noktasını ve $X \setminus A$'nın bir noktasını içeriyorsa $x$ noktası $\partial A$ içindedir.
:::

::: lean def:mtop-boundary
:::

Kapanışın iki biçimi birbiriyle uyuşur, çünkü $d(x, A) = \inf_{a \in A} d(x, a)$ değeri ancak ve ancak $A$'nın $x$'e istediğimiz kadar yakın noktaları varsa 0 olur (@def:ms-distance-to-set). Sınırın iki biçimi de uyuşur, çünkü $x \notin \operatorname{int} A$ olması, $x$ merkezli her yuvarın $X \setminus A$ ile kesiştiği anlamına gelir. Düzlemdeki bir küme için bu üç küme @fig:mtop-interior-closure-boundary içindeki resimde çizilmiştir.

::: figure fig:mtop-interior-closure-boundary {fig=n3-mtop-interior-closure-boundary width=1}
Düzlemde bir $A$ kümesi ve ondan elde edilen üç küme. Birincisi $A$: üst kenarı $A$ içinde (düz çizgi) ve alt kenarı $A$ dışında (kesikli çizgi) olan bir bölge ile, $A$'nın dışındaki bir $p$ noktasına yakınsayan, $A$'ya ait bir nokta dizisi. İkincisi iç: kenarın içinde kalan açık bölge. Üçüncüsü kapanış: bütün kenarıyla bölge, nokta dizisi ve $p$. Dördüncüsü sınır: bütün kenar, nokta dizisi ve $p$.
:::

::: theorem thm:mtop-closure-limits (Kapanış, iç ve limitler)
$A \subseteq X$ olsun.

1. $\overline{A}$ kapanışı, $A$'nın noktalarından oluşan yakınsak dizilerin limitlerinin kümesidir. Aynı zamanda $A$ ile yığılma noktalarının birleşimidir.
2. $\overline{A}$ kapanışı kapalıdır ve $A$'yı içeren her kapalı kümenin içinde kalır. Bu yüzden $A$ ancak ve ancak $A = \overline{A}$ ise kapalıdır.
3. $\operatorname{int} A$ içi açıktır ve $A$'nın içinde kalan her açık kümeyi içerir. Bu yüzden $A$ ancak ve ancak $A = \operatorname{int} A$ ise açıktır.
4. Kapanışın tümleyeni, tümleyenin içidir: $X \setminus \overline{A} = \operatorname{int} (X \setminus A)$.
:::

::: proof
Madde 1 için, $x \in \overline{A}$ ise $d(a_n, x) < 1/n$ olacak biçimde $a_n \in A$ seçin; o zaman $a_n \to x$ olur. Tersine, $a_n \in A$ ve $a_n \to x$ ise $x$ merkezli her yuvar bir $a_n$ içerir, dolayısıyla $x \in \overline{A}$ olur. $\overline{A}$'nın bir noktası ya $A$ içindedir ya da onun çevresindeki her yuvar $A$'nın kendisinden farklı bir noktasını içerir ve bu durumda nokta bir yığılma noktasıdır.

Madde 4 tanımlardan çıkar. $x$ noktası ancak ve ancak $x$ merkezli bir yuvar $A$ ile kesişmiyorsa, yani $X \setminus A$ içinde kalıyorsa $\overline{A}$ içinde değildir.

Madde 3 için $x \in \operatorname{int} A$ olsun ve $B(x, r) \subseteq A$ olsun. $B(x, r)$ yuvarının her $y$ noktası için @prop:mtop-ball-open gereğince $B(x, r)$ içinde kalan bir $B(y, s)$ yuvarı vardır, dolayısıyla $y$, $A$'nın bir iç noktasıdır. Böylece $B(x, r) \subseteq \operatorname{int} A$ olur ve $\operatorname{int} A$ açıktır. $U \subseteq A$ açıksa, $U$'nun her noktasının $U$ içinde, dolayısıyla $A$ içinde kalan bir yuvarı vardır ve $U \subseteq \operatorname{int} A$ olur.

Madde 2, madde 3 ve 4'ten tümleyenler alınarak çıkar. $\overline{A}$ kümesi, açık $\operatorname{int}(X \setminus A)$ kümesinin tümleyenidir, dolayısıyla kapalıdır. $F \supseteq A$ kapalıysa $X \setminus F$, $X \setminus A$ içinde kalan açık bir kümedir, dolayısıyla $\operatorname{int}(X \setminus A) = X \setminus \overline{A}$ içinde kalır ve $\overline{A} \subseteq F$ olur.
:::

::: lean thm:mtop-closure-limits
:::

Madde 2'ye göre $A$'nın kapanışı, $A$'yı içeren bütün kapalı kümelerin kesişimidir; madde 3'e göre iç ise $A$ içinde kalan bütün açık kümelerin birleşimidir. $\partial A = \overline{A} \cap \overline{X \setminus A}$ sınırı, iki kapalı kümenin kesişimi olarak kapalıdır.

::: example ex:mtop-closure-examples (İçler, kapanışlar ve sınırlar)
1. $\mathbb{R}$ içinde $A = [0, 1)$ kümesinin içi $(0, 1)$, kapanışı $[0, 1]$ ve sınırı $\{0, 1\}$'dir.
2. $\mathbb{R}$ içinde $\mathbb{Q}$ kümesinin içi boştur, çünkü her aralık irrasyonel sayılar içerir. Kapanışı $\mathbb{R}$'dir, çünkü her aralık rasyonel sayılar içerir. Sınırı bütün $\mathbb{R}$'dir.
3. $\mathbb{R}^2$ içinde $A = \{ (x, y) : y > 0 \} \cup \{ (0, -1) \}$ kümesinin içi açık üst yarı düzlemdir. Kapanışı, kapalı üst yarı düzlem ile $(0, -1)$ noktasının birleşimidir. Sınırı, $x$ ekseni ile $(0, -1)$ noktasının birleşimidir.
4. $d_\infty$ ile $C[0, 1]$ içinde, @ex:mtop-closed-depends içindeki $F$ kümesi kapalıdır ve içi boştur. $f \in F$ merkezli her yuvar, $F$ içinde olmayan $f + \tfrac{r}{2}$ fonksiyonunu içerir.
:::

## Bir yuvarın kapanışı

$\mathbb{R}^n$ içinde $B(x, r)$ açık yuvarının kapanışı $\overline{B}(x, r)$ kapalı yuvarıdır. Gösterim buradan gelir, ama genel bir metrik uzayda bu bozulabilir. Bir açık yuvarın kapanışı her zaman aynı yarıçaplı kapalı yuvarın içinde kalır, çünkü kapalı yuvar, açık yuvarı içeren kapalı bir kümedir (madde 2). Bu iki küme farklı olabilir.

::: example ex:mtop-discrete-closure (Kapanışı kapalı yuvar olmayan bir yuvar)
$X$ ayrık metriğe sahip olsun ve en az iki noktası olsun. $B(x, 1)$ açık yuvarı $\{x\}$'tir ve kapalıdır, dolayısıyla kapanışı $\{x\}$'tir. $\overline{B}(x, 1)$ kapalı yuvarı ise bütün $X$'tir (@ex:ms-ball-gallery). İkinci bir örnek için, $X = [0, 1] \cup \{2\}$ olsun ve uzaklık $\mathbb{R}$'deki uzaklık olsun. $B(1, 1)$ yuvarı $(0, 1]$'dir, kapanışı $[0, 1]$'dir ve $\overline{B}(1, 1)$ kapalı yuvarı $[0, 1] \cup \{2\}$'dir (@fig:mtop-discrete-closure).
:::

::: figure fig:mtop-discrete-closure {fig=n3-mtop-discrete-closure width=0.85}
Solda: ayrık metriğe sahip, beş noktalı bir $X$ kümesi. $x$ merkezli 1 yarıçaplı açık yuvar $\{x\}$'tir ve kapanışı da öyledir, 1 yarıçaplı kapalı yuvar ise bütün $X$'tir. Sağda: $X = [0, 1] \cup \{2\}$ uzayı. $B(1, 1)$ yuvarının kapanışı $[0, 1]$'dir ve $\overline{B}(1, 1)$ kapalı yuvarı ayrıca $2$ noktasını da içerir.
:::

Bu yüzden bir açık yuvarın kapanışı için $\overline{B(x, r)}$, kapalı yuvar için $\overline{B}(x, r)$ yazarız ve ikisi farklı olabilir. $\mathbb{R}^n$, $\ell^\infty$ veya $C[a, b]$ gibi normlu bir uzayda ise ikisi aynıdır. $d(x, y) = r$ ise $0 < t < 1$ için $y_t = x + t(y - x)$ noktaları $B(x, r)$ içindedir ve $t \to 1$ iken $y$'ye yakınsar.

::: check chk:mtop-closure
1. $\mathbb{R}$ içinde $\{1/n : n \ge 1\}$ kümesinin içini, kapanışını ve sınırını bulun.
2. Düzlemde $\{ (x, y) : 0 < x^2 + y^2 \le 1 \}$ kümesinin içini, kapanışını ve sınırını bulun.
3. $X$'in $A$ ve $B$ alt kümeleri için $\overline{A \cup B} = \overline{A} \cup \overline{B}$ olduğunu gösterin.
:::
