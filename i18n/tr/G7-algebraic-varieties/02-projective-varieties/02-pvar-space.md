---
title: "n boyutlu projektif uzay"
source: content/G7-algebraic-varieties/02-projective-varieties/02-pvar-space.md
source_hash: "9f04546a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Doğrular olarak noktalar

Kısım 1'deki $0$'dan geçen doğrular her boyutta ve her cisim üzerinde anlamlıdır.

::: definition def:pvar-space (Projektif uzay)
$k^{n + 1}$'in bir boyutlu alt uzaylarının $\mathbb{P}^n$ kümesine $k$ üzerinde **$n$ boyutlu projektif uzay** (projective n-space) denir. $k^{n + 1}$'deki $a = (a_0, \dots, a_n) \ne 0$ için, $a$'nın gerdiği doğruyu $[a]$ ya da $[a_0 : \dots : a_n]$ ile yazarız. $a_0, \dots, a_n$ sayıları $[a]$ noktasının homojen koordinatlarıdır.
:::

::: lean def:pvar-space
:::

Demek ki bir noktanın birçok koordinat vektörü vardır. Tanım gereğince
$$ [a] = [b] \iff b = \lambda a \text{, şu sayılardan biri için: } \lambda \in k, \ \lambda \ne 0 , $$
ve $[0 : \dots : 0]$ bir nokta değildir. $\mathbb{C}$ üzerindeki $\mathbb{P}^2$'de $[2 : 4 : 1] = [4 : 8 : 2] = [1 : 2 : \tfrac12]$'dir. Tek tek koordinatların anlamı yoktur, ama oranlarının ve $a_i = 0$ önermesinin anlamı vardır. $\mathbb{P}^0$ uzayı tek bir noktadır. Aynı kümeyi başka bir $K$ cismi, örneğin $\mathbb{R}$ ya da sonlu bir $\mathbb{F}_q$ cismi üzerinde $\mathbb{P}^n(K)$ ile yazarız. $n = 1$, $2$ ve $3$ için çoğu zaman $[s : t]$, $[x : y : z]$ ve $[x : y : z : w]$ yazarız.

## Standart afin parçalar

Bir $i$ indisini sabit tutun. $a_i \ne 0$ ise ona bölün. O zaman $[a]$ noktasının, $i$ yerinde $1$ olan yalnız bir koordinat vektörü vardır ve öteki $n$ bileşen serbesttir.

::: definition def:pvar-piece (Standart afin parça)
$i = 0, \dots, n$ için, $a_i \ne 0$ olan $[a] \in \mathbb{P}^n$ noktalarının $U_i$ kümesine **standart afin parça** (standard affine piece) denir.
$$ \varphi_i : U_i \to \mathbb{A}^n , \qquad [a_0 : \dots : a_n] \longmapsto \left( \frac{a_0}{a_i}, \dots, \frac{a_{i - 1}}{a_i}, \frac{a_{i + 1}}{a_i}, \dots, \frac{a_n}{a_i} \right) , $$
dönüşümü bir birebir eşlemedir. Tersi, $i$ yerine $1$ sayısını koyar.
:::

::: lean def:pvar-piece
:::

Her noktanın sıfırdan farklı en az bir koordinatı vardır, dolayısıyla $\mathbb{P}^n = U_0 \cup \dots \cup U_n$'dir. Tek bir parça neyi kaçırır? $a_i = 0$ olan noktaları. Bunlar, $n$ boyutlu bir uzayda $0$'dan geçen doğrulardır, dolayısıyla $\mathbb{P}^{n - 1}$'in bir kopyasını oluştururlar. Başka bir şey söylemedikçe $\mathbb{A}^n$'yi $U_0$ ile şöyle özdeşleştiririz:
$$ (a_1, \dots, a_n) \longleftrightarrow [1 : a_1 : \dots : a_n] , $$ {#eq:pvar-embedding}
ve $H_\infty = \{ x_0 = 0 \}$'a *sonsuzdaki hiperdüzlem* deriz. O zaman
$$ \mathbb{P}^n = \mathbb{A}^n \sqcup H_\infty = \mathbb{A}^n \sqcup \mathbb{A}^{n - 1} \sqcup \dots \sqcup \mathbb{A}^0 . $$ {#eq:pvar-cells}
$x, y, z$ harfleriyle yazılan düzlemde ise Kısım 1'in resimlerini izleriz: $(x, y)$, $[x : y : 1]$'dir ve $z = 0$ sonsuzdaki doğrudur. Hangi koordinatı sonsuza koyacağımız bir seçimdir ve @fig:pvar-pieces bunun tek bir eğriye ne yaptığını gösterir.

::: figure fig:pvar-pieces {fig=g7-pvar-pieces width=0.98}
Düzlemin üç standart afin parçasında $x^2 = yz$ eğrisi. (a) $z = 1$ için $y = x^2$ parabolüdür. (b) $y = 1$ için $z = x^2$ parabolüdür. (c) $x = 1$ için $yz = 1$ hiperbolüdür. $P = [1 : 1 : 1]$ ve $Q = [2 : 4 : 1]$ noktaları üç resimde de görünür.
:::

::: example ex:pvar-pieces (Üç parçada tek bir eğri)
$x$, $y$ ve $z$'yi $\lambda$ ile çarptığımızda $x^2 = yz$ denkleminin doğruluğu değişmez, çünkü iki taraf da $\lambda^2$ çarpanını alır. Demek ki $\mathbb{P}^2$'de bir noktalar kümesi tanımlar. Şimdi $k = \mathbb{C}$ olsun. $Q = [2 : 4 : 1]$ noktası eğrinin üzerindedir. $z \ne 0$ parçasında $(x, y) = (2, 4)$'tür. $y \ne 0$ parçasında $4$'e böleriz ve $Q$, $(x, z) = (\tfrac12, \tfrac14)$ olur. $x \ne 0$ parçasında $(y, z) = (2, \tfrac12)$'dir. Birinci parça eğrinin $[0 : 1 : 0]$ noktasını kaçırır; bu, ikinci resmin orijinidir. Üçüncü parça $[0 : 1 : 0]$ ve $[0 : 0 : 1]$'i kaçırır.
:::

## Doğrusal alt uzaylar

$k^{n + 1}$'in boyutu $r + 1$ olan bir $W$ alt uzayı için, $\mathbb{P}^n$'nin $W$'de olan noktaları, $\mathbb{P}^n$'nin boyutu $r$ olan bir *doğrusal alt uzayını* oluşturur. Onu $\mathbb{P}(W)$ ile yazarız. $\mathbb{P}^r$'nin bir kopyasıdır: $W$'nin bir tabanı homojen koordinatlar verir. $r = 0, 1, 2$ için bir nokta, bir doğru ve bir düzlemdir, $r = n - 1$ için ise bir hiperdüzlem, yani sıfırdan farklı tek bir doğrusal formun sıfır kümesidir. Boş küme, boyutu $-1$ olan $\mathbb{P}(0)$'dır. İki farklı $[a]$ ve $[b]$ noktası yalnız bir doğrunun, $\mathbb{P}(\operatorname{span}(a, b))$ doğrusunun üzerindedir. Onun noktaları, $(s, t) \ne (0, 0)$ olmak üzere $[sa + tb]$'dir.

::: proposition prop:pvar-linear (Doğrusal alt uzaylar kesişir) {lean="none: Mathlib has the dimension formula for subspaces, but no linear subspaces of P^n with the projective dimension and the line through a point that meets two of them"}
$L$ ve $M$, $\mathbb{P}^n$'nin boyutları $r$ ve $s$ olan doğrusal alt uzayları olsun.

1. $r + s \ge n$ ise $L \cap M$, boyutu en az $r + s - n$ olan bir doğrusal alt uzaydır. Özel olarak boş değildir.
2. $r + s = n - 1$ ve $L \cap M = \emptyset$ ise $L \cup M$ dışındaki her noktadan, hem $L$'yi hem $M$'yi kesen yalnız bir doğru geçer.
:::

::: proof
@exr:pvar-linear 2. maddeyi ispatlar. 1\. madde için $L = \mathbb{P}(V)$ ve $M = \mathbb{P}(W)$ olsun. $k^{n + 1}$'in bir doğrusu ancak ve ancak $V \cap W$'de ise hem $V$'de hem $W$'dedir, dolayısıyla $L \cap M = \mathbb{P}(V \cap W)$'dir. Boyut formülü gereğince (A1, @thm:dimension-of-sum)
$$ \dim(V \cap W) = \dim V + \dim W - \dim(V + W) \ge (r + 1) + (s + 1) - (n + 1) = r + s - n + 1 . $$
Demek ki $L \cap M$'nin boyutu en az $r + s - n$'dir.
:::

$1 + 1 \ge 2$ olduğundan $\mathbb{P}^2$'de iki doğru kesişir. $\mathbb{P}^3$'te bir doğru ile bir düzlem kesişir ve $\mathbb{P}^3$'te iki düzlemin ortak bir doğrusu vardır. $\mathbb{P}^3$'te iki doğru kesişmek zorunda değildir ve kesişmeyen doğrulara *aykırı* denir. 2\. madde, iki aykırı doğrunun dışındaki her noktadan, ikisine de değen tek bir doğru geçtiğini söyler.

::: pitfall pit:pvar-coordinates (Koordinatlar fonksiyon değildir)
$k = \mathbb{C}$ alın. $x$'in $[1 : 2 : 3]$'teki değeri $1$ değildir, çünkü $[1 : 2 : 3] = [2 : 4 : 6]$'dır. $x/z$ oranı $z \ne 0$ parçası üzerinde bir fonksiyondur. $x + 1$ gibi bir polinomun projektif uzayda sıfır kümesi yoktur: $(-1, 0, 0)$ vektöründe $0$'dır, $(1, 0, 0)$'da değildir, oysa ikisi aynı noktadır.
:::

::: check chk:pvar-space
1. $[0 : 3 : 6]$ noktası $\mathbb{C}$ üzerindeki $\mathbb{P}^2$'nin hangi standart afin parçalarındadır ve oradaki koordinatları nelerdir?
2. $\mathbb{P}^2$'nin $x + y = z$ ve $x + y = 2z$ doğrularının ortak noktasını bulun.
3. $\mathbb{P}^4$'te iki düzlem her zaman kesişir. En az kaç noktada? @prop:pvar-linear, $\mathbb{P}^5$'te iki düzlem hakkında ne söyler?
:::
