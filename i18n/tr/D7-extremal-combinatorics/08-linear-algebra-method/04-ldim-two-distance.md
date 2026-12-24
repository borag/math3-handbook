---
title: İki uzaklıklı kümeler
source: content/D7-extremal-combinatorics/08-linear-algebra-method/04-ldim-two-distance.md
source_hash: "4139965a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Soru

$\mathbb{R}^n$ içindeki sonlu bir nokta kümesi için, kümenin farklı her iki noktası arasındaki uzaklık $a$ ya da $b$ olacak şekilde iki $a > b > 0$ sayısı varsa, bu kümeye **iki uzaklıklı küme** (two-distance set) denir. Böyle bir kümenin kaç noktası olabilir?

Bir uzaklık için cevap $n + 1$'dir ve bu sayıya düzgün bir simpleksin köşeleriyle ulaşılır (@exr:ldim-one-distance). İki uzaklık için düzlemde 5 noktalı düzgün beşgen vardır. Kenarları ve köşegenleri iki uzaklığı verir. Uzayda oktahedronun 6 noktası vardır ve bir ayrıtın uzunluğu 1 ise uzaklıklar 1 ve $\sqrt 2$ olur. @fig:ldim-two-distance her ikisini de gösteriyor.

::: figure fig:ldim-two-distance {fig=d7-ldim-two-distance width=1}
Üç tane iki uzaklıklı küme. Vurgu rengindeki doğru parçaları bir uzunluktadır, gri doğru parçaları öbür uzunluktadır. Solda: düzgün beşgen, düzlemde 5 nokta. Ortada: oktahedron, uzayda 6 nokta. Bu, @ex:ldim-pairs içindeki kümenin $n = 3$ için hâlidir. Sağda: aynı inşa $n = 2$ için $x_1 + x_2 + x_3 = 2$ düzleminde $e_1 + e_2$, $e_1 + e_3$, $e_2 + e_3$ noktalarını, yani üç noktayı verir. Bu yalnızca bir üçgendir ve bir uzaklık ortaya çıkar.
:::

::: example ex:ldim-pairs ($\binom{n+1}{2}$ noktalı bir inşa)
$e_1, \dots, e_{n+1}$, $\mathbb{R}^{n+1}$ uzayının standart tabanı olsun ve $i < j$ olmak üzere $e_i + e_j$ noktalarını alalım. Bu $\{i, j\}$ ikililerinden ikisinin ortak bir elemanı varsa noktalar iki koordinatta farklıdır ve uzaklıkları $\sqrt 2$'dir. Yoksa dört koordinatta farklıdırlar ve uzaklık 2'dir. Bütün noktalar $x_1 + \dots + x_{n+1} = 2$ hiperdüzleminde bulunur ve bu hiperdüzlem $\mathbb{R}^n$'nin bir kopyasıdır. Demek ki her $n \ge 3$ için $\binom{n+1}{2}$ noktalı bir iki uzaklıklı küme $\mathbb{R}^n$ içinde vardır. $n = 3$ için bu küme oktahedrondur.
:::

Bu örnekteki nokta sayısı $n^2/2$ gibi büyür. Sıradaki teorem, hiçbir iki uzaklıklı kümenin bundan çok daha büyük olmadığını gösterir. Bu türden ilk sınır $\frac12 (n+1)(n+4)$ idi [@larman1977]. Blokhuis, aşağıdaki sınırı veren bir adım ekledi [@blokhuis1984].

::: theorem thm:ldim-two-distance (İki uzaklık)
$n \ge 1$ olsun. $\mathbb{R}^n$ içindeki bir iki uzaklıklı kümenin en çok $\binom{n+2}{2}$ noktası vardır.
:::

Fikir, kümenin her $x$ noktasına, $x$'te sıfır olmayan ve bütün diğer noktalarda sıfır olan bir polinom vermektir. Böyle polinomlar bağımsızdır. Sonra hepsini içeren küçük bir uzay ararız.

::: proof
$X$, uzaklıkları $a$ ve $b$ olan küme olsun. $x \in X$ için $y = (y_1, \dots, y_n)$ değişkenlerine bağlı bir polinomu şöyle tanımlayalım:

$$ f_x(y) = \bigl( \lvert y - x \rvert^2 - a^2 \bigr) \bigl( \lvert y - x \rvert^2 - b^2 \bigr) . $$ {#eq:ldim-fx}

O zaman $f_x(x) = a^2 b^2 \ne 0$ olur ve her $x' \in X$, $x' \ne x$ için $f_x(x') = 0$ olur.

*Uzay.* $q = y_1^2 + \dots + y_n^2$ olsun. O zaman $\lvert y - x \rvert^2 = q - 2 x \cdot y + \lvert x \rvert^2$ olur. @eq:ldim-fx içindeki çarpımı açalım. $r = 2 \lvert x \rvert^2 - a^2 - b^2$ ve bir $s$ gerçek sayısı ile şunu buluruz:

$$ f_x(y) = q^2 - 4 q \, (x \cdot y) + 4 (x \cdot y)^2 + r \, q - 2 r \, (x \cdot y) + s . $$ {#eq:ldim-expand}

Demek ki her $f_x$; $q^2$, $q y_i$, $i \le j$ olmak üzere $y_i y_j$, $y_i$ ve $1$ polinomlarının gerdiği $W$ uzayındadır. $r q$ terimi, $y_i y_i$ terimlerinin bir toplamıdır. Bunlar $1 + n + \binom{n+1}{2} + n + 1$ polinomdur, dolayısıyla

$$ \dim W \le \tbinom{n+1}{2} + 2n + 2 = \tbinom{n+2}{2} + n + 1 . $$

*Daha fazla bağımsız polinom.* $x \in X$ olmak üzere $f_x$ polinomlarının ve $n + 1$ tane $1, y_1, \dots, y_n$ polinomunun birlikte doğrusal bağımsız olduğunu gösterelim. $c_x$, $\alpha$ gerçek sayıları ve bir $\beta \in \mathbb{R}^n$ vektörü için şunu varsayalım:

$$ \sum_{x \in X} c_x f_x(y) = \alpha + \beta \cdot y $$ {#eq:ldim-relation}

@eq:ldim-expand içindeki 4. dereceden ve 3. dereceden terimleri karşılaştıralım. @eq:ldim-relation eşitliğinin sağ tarafında böyle terimler yoktur, dolayısıyla

$$ q^2 \sum_x c_x = 0 \quad \text{ve} \quad -4 q \Bigl( \sum_x c_x x \Bigr) \cdot y = 0 . $$

Demek ki $\sum_x c_x = 0$ ve $\sum_x c_x x = 0$. Şimdi bir $x \in X$ noktası için @eq:ldim-relation eşitliğinde $y = x$ koyalım. Soldaki terimlerden yalnız biri 0 değildir ve $c_x a^2 b^2 = \alpha + \beta \cdot x$ buluruz. $c_x$ ile çarpalım ve bütün $x \in X$ üzerinden toplayalım:

$$ a^2 b^2 \sum_x c_x^2 = \alpha \sum_x c_x + \beta \cdot \sum_x c_x x = 0 . $$

Demek ki bütün $c_x$ sayıları 0'dır. O zaman $\alpha + \beta \cdot y$ sıfır polinomudur, dolayısıyla $\alpha = 0$ ve $\beta = 0$ olur.

*Sayım.* Artık $W$, $\lvert X \rvert + n + 1$ bağımsız polinom içerir, dolayısıyla $\lvert X \rvert + n + 1 \le \dim W \le \binom{n+2}{2} + n + 1$ olur.
:::

Ek polinomların kullanıldığı adım, akılda tutmaya değer bir yöntemdir. Bağımsız nesneler uzayı doldurmuyorsa, uzaydan yeni nesneler eklemeyi deneyin. Boyut aynı kalır ve sınır küçülür.

## Sınır ne kadar iyi?

$n = 1$ için sınır 3'tür. Bir doğru üzerindeki $0, 1, 2$ noktalarının uzaklıkları 1 ve 2'dir, dolayısıyla sınıra ulaşılır. $n = 2$ için sınır 6'dır ve en büyük kümenin 5 noktası vardır: düzgün beşgen. $n = 8$ için sınır 45'tir ve 45 noktalı bir küme vardır [@lisonek1997]. Demek ki teorem 8 boyutta kesindir. Genel olarak yalnızca, $n \ge 3$ için en büyük nokta sayısının $\binom{n+1}{2}$ ile $\binom{n+2}{2}$ arasında olduğunu biliyoruz. Bu iki sayının farkı $n + 1$'dir. Düzlem için 5 değeri ve $n = 8$ için küme burada ispatsız verilmiştir.

::: pitfall pit:ldim-span (Bağımsız, ama nerede?)
$f_x$ polinomlarının bağımsızlığı işin kolay yarısıdır. Sınır, onları içeren bir uzayın boyutudur. $n$ değişkenli, derecesi en çok 4 olan bütün polinomlar $\binom{n+4}{4}$ boyutlu bir uzay oluşturur ve bu yalnızca $n^4$ mertebesinde bir sınır verir. Kazanç @eq:ldim-expand eşitliğinden gelir: 4. ve 3. dereceden terimler her zaman $q^2$ ve $q y_i$ terimleridir.
:::

Kümenin bütün noktaları merkezi 0 olan bir küre üzerindeyse $q$, küme üzerinde bir sabittir. Polinomlar sadeleşir ve sınır $\frac12 n(n+3)$ olur, bkz. @exr:ldim-sphere. @ex:ldim-pairs içindeki küme bir küre üzerindedir, dolayısıyla bir küre için sınır, örnekteki sayıdan tam $n$ fazladır.

::: check chk:ldim-two-distance
1. @thm:ldim-two-distance ile verilen sınır $n = 3$ için kaçtır ve örneğin kaç noktası vardır?
2. $a^2 b^2$ neden 0 olamaz?
3. Bir karenin dört köşesi iki uzaklıklı bir küme midir?
:::
