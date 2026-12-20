---
title: Ayrışımlar ve bağlantılı kümeler
source: content/N3-real-analysis/06-connectedness/01-mcon-connected.md
source_hash: "64f2aa3a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir küme, her parçasını kendi açık kümesine koyabildiğimizde ve hiçbir nokta ikisinde birden bulunmadığında iki parçaya ayrılır. Bu kısım bu resmi bir tanıma dönüştürür.

::: definition def:mcon-separation (Ayrışım)
Bir $X$ metrik uzayının ayrık ve boş olmayan, $U \cup V = X$ koşulunu sağlayan açık kümelerinden oluşan bir $(U, V)$ ikilisine $X$'in bir **ayrışım**ı (separation) denir.
:::

::: lean def:mcon-separation
:::

Bir ayrışımın iki kümesi birbirinin tümleyenidir, bu yüzden her biri hem açık hem kapalıdır. Dolayısıyla bir ayrışım, hem açık hem kapalı olan, $U \ne \emptyset$ ve $U \ne X$ koşulunu sağlayan bir $U$ kümesi ile onun tümleyeni $V = X \setminus U$ ile aynı şeydir.

::: definition def:mcon-connected (Bağlantılı küme)
Bir $X$ metrik uzayının ayrışımı yoksa $X$'e **bağlantılı** denir. Bir metrik uzayın bir $A$ alt kümesi, alt uzay metriğiyle birlikte bağlantılı bir uzay ise $A$'ya **bağlantılı küme** (connected set) denir.
:::

::: lean def:mcon-connected
:::

Boş uzay bağlantılıdır, tek noktalı her uzay da öyledir. @prop:mtop-relatively-open gereğince, $A$ alt uzayının açık kümeleri, $X$'te açık olan $U$ için $A \cap U$ biçimindeki kümelerdir. Bu yüzden $A$, ancak ve ancak $X$'in şu koşulları sağlayan $U$ ve $V$ açık kümeleri varsa bağlantılı değildir:
$$ A \subseteq U \cup V , \qquad A \cap U \cap V = \emptyset , \qquad A \cap U \ne \emptyset , \qquad A \cap V \ne \emptyset . $$
$U$ ve $V$ kümeleri $A$'nın dışında kesişebilir. @fig:mcon-opening içindeki resimde hiç kesişmezler.

::: example ex:mcon-not-connected (Bağlantılı olmayan uzaylar)
1. $\mathbb{R}$'nin $A = [0, 1] \cup [2, 3]$ kümesi bağlantılı değildir. $U = (-\infty, \tfrac32)$ ve $V = (\tfrac32, \infty)$ açık kümeleri onu ayırır.
2. $\mathbb{Q}$ uzayı bağlantılı değildir. $\{ x \in \mathbb{Q} : x < \sqrt 2 \}$ ve $\{ x \in \mathbb{Q} : x > \sqrt 2 \}$ kümeleri $\mathbb{Q}$'da açıktır, ayrıktır ve boş değildir. $\sqrt 2$ irrasyonel olduğu için birleşimleri $\mathbb{Q}$'dur.
3. Ayrık metrikli ve en az iki noktalı bir uzay bağlantılı değildir. Her $U$ kümesi açıktır, çünkü her noktasının etrafındaki $B(x, 1) = \{ x \}$ yuvarını içerir. Bu yüzden herhangi bir $x$ noktası $(\{ x \}, X \setminus \{ x \})$ ayrışımını verir.
4. $H = \{ (x, y) \in \mathbb{R}^2 : xy = 1 \}$ hiperbolü bağlantılı değildir. $x > 0$ ve $x < 0$ açık yarı düzlemleri onu ayırır.
:::

Her örnekte uzay, aralarında biraz boşluk bulunan iki parçaya ayrılır. Bu boşluk, $\mathbb{Q}$'daki gibi eksik tek bir nokta kadar küçük olabilir. Ultrametrikli bir uzayda her yuvar hem açık hem kapalıdır. Bu yüzden, $\mathbb{Q}$'da olduğu gibi, iki ya da daha fazla noktalı böyle bir uzay bağlantılı değildir. @sec:mcon-components kısmında bu konuya geri dönülür.

Sonraki önerme tanımın iki başka biçimini verir. $\{ 0, 1 \}$ kümesine giden dönüşümlerle verilen ikinci biçim, bu bölümün birçok ispatını kısaltır.

::: proposition prop:mcon-two-values (Kümelerle ve fonksiyonlarla bağlantılılık)
Bir $X$ metrik uzayı için aşağıdakiler denktir.

1. $X$ uzayı bağlantılıdır.
2. $X$'in hem açık hem kapalı olan tek alt kümeleri $\emptyset$ ve $X$'tir.
3. Her sürekli $f \colon X \to \{ 0, 1 \}$ dönüşümü sabittir. Burada $\{ 0, 1 \}$, $\mathbb{R}$'nin metriğini taşır.
:::

::: proof
*(1) ile (2) denktir.* Hem açık hem kapalı olan bir $U \ne \emptyset, X$ kümesi $(U, X \setminus U)$ ayrışımını verir. Her $(U, V)$ ayrışımı da böyle bir $U$ kümesi verir.

*(2)'den (3) çıkar.* $\{ 0 \}$ ve $\{ 1 \}$ kümeleri $\{ 0, 1 \}$'de açıktır, çünkü iki noktanın etrafındaki $\tfrac12$ yarıçaplı yuvarlar noktaların kendisidir. Bu yüzden @thm:mcont-open-preimage gereğince $f^{-1}(\{ 0 \})$ ve $f^{-1}(\{ 1 \})$ açıktır ve birbirinin tümleyenidir. Dolayısıyla $f^{-1}(\{ 0 \})$ hem açık hem kapalıdır. (2) gereğince bu küme $X$ ya da $\emptyset$'dir ve $f$ sabittir.

*(3)'ten (1) çıkar.* $(U, V)$ bir ayrışım olsun. $U$ üzerinde $0$, $V$ üzerinde $1$ olan dönüşüm süreklidir, çünkü $\{ 0, 1 \}$'in her alt kümesinin ters görüntüsü $\emptyset$, $U$, $V$ ve $X$ açık kümelerinden biridir. Bu dönüşüm sabit değildir, bu da (3) ile çelişir.
:::

::: lean prop:mcon-two-values
:::

Madde 3, ayrık metrikli herhangi bir uzaya giden dönüşümler için de geçerlidir. Bağlantılı bir uzaydan böyle bir uzaya giden sürekli dönüşüm sabittir: $f$ iki değer alsaydı, bunlardan birinin ters görüntüsü hem açık hem kapalı olurdu.

::: check chk:mcon-connected
1. $\{ x \in \mathbb{R} : x^2 > 1 \}$ kümesinin bir ayrışımını bulun.
2. $\mathbb{R}$'nin $\{ 1/n : n \ge 1 \}$ kümesinin bağlantılı olmadığını gösterin. $\{ 0 \} \cup \{ 1/n : n \ge 1 \}$ kümesi bağlantılı mıdır?
3. $U$ ve $V$, $X$'in bir $A$ alt kümesini ayıran açık kümeler olsun. $U$ ve $V$ ayrık olmak zorunda mıdır?
:::
