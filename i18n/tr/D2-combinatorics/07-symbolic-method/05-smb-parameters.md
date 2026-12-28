---
title: Parametreler
source: content/D2-combinatorics/07-symbolic-method/05-smb-parameters.md
source_hash: "c1190629"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Büyüklüğe göre yapılan bir sayım, kaç nesne olduğunu söyler. Çoğu zaman tipik bir nesnenin nasıl göründüğünü de bilmek isteriz: bir bileşimin kaç parçası vardır ya da bir ağacın kaç yaprağı vardır. İkinci bir $u$ değişkeni böyle bir parametreyi kaydeder. Yapıların sözlüğü iki değişkenli serilere de geçer ve $u$'ya göre alınan türevler parametrenin ortalamasını ve varyansını verir.

## İki değişkenli üreteç fonksiyonlar

::: definition def:smb-bgf (İki değişkenli üreteç fonksiyon) {lean="none: this library has the series only for a class with finitely many objects in all"}
$\mathcal{A}$ bir sınıf olsun ve $\chi$, $\mathcal{A}$'dan $k \ge 0$ tam sayılarına giden bir fonksiyon, yani bir parametre olsun. $a_{n,k}$, büyüklüğü $n$ ve $\chi = k$ olan nesnelerin sayısı olsun. $\mathcal{A}$ ve $\chi$ için **iki değişkenli üreteç fonksiyon** (bivariate generating function) şudur:
$$ A(x, u) = \sum_{\alpha \in \mathcal{A}} x^{\lvert \alpha \rvert} u^{\chi(\alpha)} = \sum_{n, k \ge 0} a_{n,k} \, x^n u^k . $$ {#eq:smb-bgf}
:::

Büyüklüğü $n$ olan nesnelerin sayısı sonludur, bu yüzden $x^n$'nin katsayısı bir $A_n(u) = \sum_k a_{n,k} u^k$ polinomudur ve $A(x, 1) = A(x)$ olur. $A(x, u)$'yu bulmak için $\chi$'nin saydığı parçaları işaretleyin. Böyle her parça, $x$'inin yanında $u$ ağırlığını alır. $\chi$ bir toplamın, bir çarpımın ya da bir dizinin bileşenleri üzerinde toplanıyorsa, @thm:smb-sum-product ve @thm:smb-sequence ispatları $x^{\lvert \alpha \rvert}$ yerine $x^{\lvert \alpha \rvert} u^{\chi(\alpha)}$ konularak aynen sürer.

Örneğin bir bileşim, parçalardan oluşan bir dizidir. Parçaları saymak için her parçayı $u$ ile işaretleyin:
$$ C(x, u) = \frac{1}{1 - u \frac{x}{1 - x}} = \sum_{k \ge 0} u^k \frac{x^k}{(1 - x)^k} . $$ {#eq:smb-composition-bgf}
$x^n u^k$'nin katsayısı $\binom{n-1}{k-1}$'dir, yani @prop:smb-compositions içindeki sayımdır. Aynı biçimde, her 1 harfi işaretlenmiş $\{0, 1\}$ üzerindeki kelimelerin serisi $1/(1 - x - ux)$'tir ve $x^n u^k$'nin katsayısı $\binom{n}{k}$'dir.

## Narayana sayıları

::: definition def:smb-narayana (Narayana sayıları)
$n \ge 1$ ve $1 \le k \le n$ için **Narayana sayısı** (Narayana number) $N(n, k)$, $n$ ayrıtlı ve $k$ yapraklı düzlem ağaçlarının sayısıdır. Yaprak, çocuğu olmayan bir köşedir.
:::

::: lean def:smb-narayana
:::

@thm:invol-catalan-bijections içindeki kontur eşlemesinde yaprak, hemen ardından geri adımın geldiği bir aşağı adımdır, yani Dyck yolunun bir $UD$ tepesidir. Böylece $N(n, k)$, yarı uzunluğu $n$ olan ve $k$ tepeli Dyck yollarını da sayar, @exr:invol-narayana-count alıştırmasındaki gibi. @fig:smb-narayana içindeki resim, 4 ayrıtlı 14 düzlem ağacını yapraklarına göre sıralar.

::: figure fig:smb-narayana {fig=d2-smb-narayana width=1.0}
4 ayrıtlı 14 düzlem ağacı, yaprak sayısına göre 1'den 4'e kadar dört satırda. Satırlarda $1, 6, 6, 1$ ağaç vardır, bunlar $N(4, k)$ Narayana sayılarıdır. Yapraklar renklidir.
:::

$x$ köşeler için, $u$ yapraklar için alınırsa bir düzlem ağacı, bir yaprak ya da boş olmayan bir ağaç dizisi taşıyan bir köktür. Yani şu eşitlik geçerlidir:
$$ P(x, u) = xu + x \frac{P(x, u)}{1 - P(x, u)} , $$ {#eq:smb-narayana-bgf}
ve ilk satırlar @exr:smb-narayana-bgf alıştırmasında bu denklemden hesaplanır. Bölüm 1'deki devir lemması kapalı bir formül verir.

::: proposition prop:smb-narayana (Narayana formülü) {lean="none: needs a bijection or Lagrange inversion"}
$n \ge 1$ ve $1 \le k \le n$ için şu eşitlik geçerlidir:
$$ N(n, k) = \frac{1}{n} \binom{n}{k} \binom{n}{k-1} . $$ {#eq:smb-narayana}
:::

::: proof
$k$ tepeli Dyck yollarını sayarız. $W$, $n + 1$ tane $U$ ve $n$ tane $D$ harfi olan kelimelerin kümesi olsun ve her kelimeyi $2n + 1$ yerli bir çember boyunca okuyun. Bir dairesel kelimede $U$'lardan oluşan öbeklerin sayısı $D$'lerden oluşan öbeklerin sayısına eşittir ve $U$ öbekleri ile $D$ öbekleri çember boyunca dönüşümlü olarak gelir. Kelimenin dairesel tepeleri, bir $U$ öbeğinin sonraki $D$ öbeğiyle buluştuğu yerlerdir. $W_k$, $k$ dairesel tepeli kelimelerin kümesi olsun.

$W_k$ kümesinden bir kelime ve onun $k$ tane $U$ öbeğinden biri olmak üzere ikilileri sayın. İşaretli öbekten başlayarak çember boyunca okuyun. Bu, $n + 1$'in $k$ parçalı bir bileşimini, yani $U$ öbeklerinin uzunluklarını, ve $n$'nin $k$ parçalı bir bileşimini, yani $D$ öbeklerinin uzunluklarını verir. İşaretli öbeğin 0'dan $2n$'ye kadar olan yeriyle birlikte bu veriler ikiliyi belirler ve verilerin her seçimi ortaya çıkar. Böylece @prop:smb-compositions gereğince şu eşitlik geçerlidir:
$$ k \, \lvert W_k \rvert = (2n + 1) \binom{n}{k-1} \binom{n-1}{k-1} . $$
Bir dönme, dairesel tepeleri korur. Toplam 1 olduğunda devir lemması (@thm:invol-cycle-lemma) gereğince her kelimenin $2n + 1$ dönmesi arasında tek bir iyi dönme vardır. Bu dönmeler farklı kelimelerdir, çünkü kendi dönmelerinden birine eşit olan bir kelimenin birden fazla iyi dönmesi olurdu. @cor:invol-catalan-third-proof ispatındaki gibi, iyi kelimeler $P$ bir Dyck yolu olmak üzere $UP$ kelimeleridir ve $W_k$ kümesindeki iyi kelimelerin sayısı $\lvert W_k \rvert/(2n + 1)$'dir. $UP$ kelimesinin dairesel tepe sayısı, $P$'nin tepe sayısına eşittir. Kelime $U$ ile başlar ve $D$ ile biter, bu yüzden uçlarının birleştiği yer bir tepe değildir ve $P$'nin ilk harfi $U$'dur. Böylece şu eşitlik elde edilir:
$$ N(n, k) = \frac{1}{k} \binom{n}{k-1} \binom{n-1}{k-1} = \frac{1}{n} \binom{n}{k} \binom{n}{k-1} , $$
çünkü $\frac{1}{k} \binom{n-1}{k-1} = \frac{1}{n} \binom{n}{k}$ olur.
:::

Formül, @fig:smb-narayana içindeki $1, 6, 6, 1$ satırları gibi, $k \mapsto n + 1 - k$ altında simetriktir. $n$. satırın toplamı $C_n$'dir.

## Ortalama ve varyans

$a_n > 0$ olan bir $n$ seçin ve büyüklüğü $n$ olan bir nesneyi, her biri $1/a_n$ olasılıkla, rastgele seçin. Bu, D1, Bölüm 15'teki anlamda sonlu bir olasılık uzayıdır ve $\chi$, bu uzayda bir [[random-variable-finite|rastgele değişken]]dir. [[expectation-finite|Beklenen değeri]] ve [[variance-finite|varyansı]], $A(x, u)$'nun $u$'ya göre türevlerinden, her seferinde bir katsayı alınarak elde edilir.

::: theorem thm:smb-mean-variance (Türevlerden ortalama ve varyans) {lean="none: this library has it only for a class with finitely many objects in all"}
$A_u$ ve $A_{uu}$, $A(x, u)$'nun $u$'ya göre birinci ve ikinci türevleri olsun. O zaman şu eşitlikler geçerlidir:
$$ \mathbb{E} \chi = \frac{[x^n] A_u(x, 1)}{a_n} , \qquad \mathbb{E} \bigl( \chi (\chi - 1) \bigr) = \frac{[x^n] A_{uu}(x, 1)}{a_n} , $$ {#eq:smb-mean}
ve $\operatorname{Var} \chi = \mathbb{E} \bigl( \chi(\chi - 1) \bigr) + \mathbb{E} \chi - (\mathbb{E} \chi)^2$ olur.
:::

::: proof
$A_u$ içinde $x^n$'nin katsayısı $A_n'(u) = \sum_k k \, a_{n,k} u^{k-1}$'dir ve bu, $u = 1$'de $\sum_k k \, a_{n,k}$ olur. $\chi = k$ olan her nesnenin olasılığı $1/a_n$'dir, bu yüzden bu toplam $a_n \mathbb{E} \chi$'dir. Aynı biçimde $A_n''(1) = \sum_k k(k - 1) a_{n,k}$ olur. Son olarak $\operatorname{Var} \chi = \mathbb{E}(\chi^2) - (\mathbb{E} \chi)^2$ ve $\chi^2 = \chi(\chi - 1) + \chi$ olur.
:::

Bir bileşimin parça sayısı için @eq:smb-composition-bgf şunu verir:
$$ C_u(x, 1) = \frac{\frac{x}{1 - x}}{\bigl( 1 - \frac{x}{1 - x} \bigr)^2} = \frac{x (1 - x)}{(1 - 2x)^2} , $$
ve bunun $x^n$'nin katsayısı $n 2^{n-1} - (n - 1) 2^{n-2} = (n + 1) 2^{n-2}$'dir. $2^{n-1}$'e bölününce parça sayısının ortalaması $(n + 1)/2$ olur. Varyans @exr:smb-parts-variance alıştırmasında $(n - 1)/4$ olarak bulunur. Yani $n$'nin tipik bir bileşiminin parça sayısı, $\sqrt{n}/2$'nin birkaç katı kadar bir sapmayla yaklaşık $n/2$'dir. @fig:smb-parameter içindeki resim, $n = 20$ için dağılımı gösterir.

::: figure fig:smb-parameter {fig=d2-smb-parameter width=0.8}
20'nin $k$ parçalı bileşimlerinin sayısı $\binom{19}{k-1}$, $k = 1, \dots, 20$ için çubuklar olarak. Kesikli çizgi $10.5$ ortalamasını işaretler ve gölgeli bant her iki yanda $\sqrt{19}/2 \approx 2.18$ kadarlık bir standart sapmayı gösterir.
:::

Çubuklar bir binom dağılımıdır, çünkü bir bileşim, $n - 1$ boşluğun her birinin kesilip kesilmediğine göre yapılan bir kesim seçimidir. @thm:smb-mean-variance içindeki yöntem böyle bir resme ihtiyaç duymaz. Düzlem ağaçlarının yaprakları için de işler (@exr:smb-mean-leaves) ve Bölüm 11'de dağılımının basit bir formülü olmayan parametreler için de işler.

::: check chk:smb-parameters
1. Her $a$ harfi işaretlenmiş $\{a, b, c\}$ üzerindeki kelimelerin iki değişkenli serisini ve $n$ uzunluğundaki bir kelimede $a$ harflerinin ortalama sayısını bulun.
2. @eq:smb-narayana ile $k = 1, \dots, 5$ için $N(5, k)$ satırını hesaplayın ve toplamının $C_5$ olduğunu kontrol edin.
3. Bileşim serisinde $C(x, -1)$ neyi sayar?
:::
