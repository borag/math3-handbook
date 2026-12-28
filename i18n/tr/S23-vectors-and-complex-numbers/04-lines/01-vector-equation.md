---
title: Bir nokta ve bir doğrultu
source: content/S23-vectors-and-complex-numbers/04-lines/01-vector-equation.md
source_hash: "0ca4a0ab"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Saat 12:00'de @fig:line-opening içindeki gemi, koordinatları 1 ve 1 olan $A$ noktasındadır. Gemi her 10 dakikada, bileşenleri 2 ve 1 olan $\mathbf{d}$ vektörü kadar ilerler. İki adım sonra $A$ artı $2\mathbf{d}$ noktasında, iki buçuk adım sonra, yani 12:25'te, $A$ artı $2.5\,\mathbf{d}$ noktasındadır. Öğleden önceki yerleri ise $A$'ya $\mathbf{d}$'nin negatif bir katı eklenerek bulunur. Adım sayısının bütün gerçek değerleri için bu yerlerin hepsi bir doğru oluşturur. Bu kısımda bir doğruyu bu yolla anlatacağız: bir nokta ve bir doğrultu ile.

## Bir doğrunun vektör denklemi

Bölüm 2'deki gibi bir $O$ noktasını, yani orijini sabitleriz ve bir $P$ noktasının [[position-vector|yer vektörü]] $\mathbf{p} = \overrightarrow{OP}$ olur. Yer vektörlerini noktanın küçük kalın harfiyle adlandırırız: $A$ için $\mathbf{a}$, $B$ için $\mathbf{b}$. Metinde bileşenleri 2 ve 1 olan vektörü, Bölüm 2'deki gibi $(2, 1)$ diye yazarız.

::: definition def:line-vector-equation (Bir doğrunun vektör denklemi)
$A$, yer vektörü $\mathbf{a}$ olan bir nokta ve $\mathbf{d}$ sıfırdan farklı bir vektör olsun. $A$ noktasından geçen ve $\mathbf{d}$ boyunca uzanan doğru, yer vektörleri şu biçimde olan noktaların kümesidir:
$$ \mathbf{r} = \mathbf{a} + t\mathbf{d}, \qquad t \text{ bir gerçek sayı}. $$ {#eq:line-vector}
Bu, doğrunun bir vektör denklemidir. Bu denkleme vektörel denklem, $\mathbf{d}$ vektörüne doğrultman vektörü de denir. $\mathbf{d}$ vektörü doğrunun bir **doğrultu vektörü**dür ve $t$ sayısı [parametre]{.idx sub="doğrunun"}dir.
:::

::: lean def:line-vector-equation
:::

Bu küme, geometrideki anlamıyla bir [[line>|doğrudur]]. $B$, $\overrightarrow{AB} = \mathbf{d}$ olan nokta olsun. @prop:collinear-points gereğince bir $P$ noktası, ancak ve ancak bir $t$ sayısı için $\overrightarrow{AP} = t\mathbf{d}$ ise $AB$ doğrusu üzerindedir. @eq:difference eşitliğinden $\overrightarrow{AP} = \mathbf{p} - \mathbf{a}$ olur. Yani $P$ noktası, ancak ve ancak $\mathbf{p} = \mathbf{a} + t\mathbf{d}$ ise $AB$ doğrusu üzerindedir. @prop:collinear-points önermesindeki sayı tek olduğu için doğrunun her noktası $t$'nin tek bir değerinden gelir.

@fig:line-vector-form içindeki resim doğruyu üç adımda kuruyor. Önce bir nokta ve bir doğrultu gelir. Sonra $t$'nin her değeri bir nokta verir ve bütün değerler birlikte bütün [doğru]{.idx sub="vektör denklemi"}yu verir.

::: figure fig:line-vector-form {fig=s23-line-vector-form width=0.95}
$A$ noktasından geçen ve $\mathbf{d}$ boyunca uzanan doğru. (a) Bir $A$ noktası ve bir $\mathbf{d}$ doğrultu vektörü. (b) $t = 2$ değeri, yer vektörü $\mathbf{a} + 2\mathbf{d}$ olan noktayı verir. (c) $t$'nin bütün gerçek değerleri doğrunun bütün noktalarını verir.
:::

$\mathbf{a} = (a_1, a_2)$, $\mathbf{d} = (d_1, d_2)$ ve $\mathbf{r} = (x, y)$ diye bileşenlerle yazın. O zaman @eq:line-vector eşitliği $(x, y) = (a_1 + t d_1, \; a_2 + t d_2)$ demektir. Bu, sayılarla yazılmış iki denklemdir:
$$ x = a_1 + t d_1, \qquad y = a_2 + t d_2. $$ {#eq:line-parametric}
Bunlar doğrunun **parametrik denklemler**idir. $t$'nin her değeri, doğrunun bir $(x, y)$ noktasını verir.

::: example ex:line-ship
$t$'yi, saat 12:00'den sonra 10 dakikalık adımlarla ölçün. Gemi o zaman $\mathbf{r} = (1, 1) + t(2, 1)$ noktasındadır, yani parametrik denklemleri $x = 1 + 2t$ ve $y = 1 + t$ olur. 12:25'te $t = 2.5$ olur ve gemi $(6, 3.5)$ noktasındadır.

Gemi $(13, 6)$ noktasından geçer mi? $x = 13$ için $1 + 2t = 13$, yani $t = 6$ bulunur. O zaman $y = 1 + 6 = 7$ olur, $6$ değil. Demek ki $(13, 6)$ noktası geminin izlediği yolun üzerinde değildir.

Yolun alışılmış denklemini bulmak için $t$'yi yok edin. İkinci denklem $t = y - 1$ verir, birinci denklem de o zaman $x = 1 + 2(y - 1)$ verir. Buradan $x - 2y = -1$, yani $y = \tfrac{1}{2}x + \tfrac{1}{2}$ bulunur. $\tfrac{1}{2}$ eğimi, $d_2 / d_1$'dir.
:::

@ex:line-ship örneğindeki son adım, $d_1 \ne 0$ olan her doğru için geçerlidir: eğimi $d_2 / d_1$'dir. Tersine, $y = mx + k$ doğrusu $(0, k)$ noktasından geçer ve $(1, m)$ boyunca uzanır, bu yüzden vektör denklemi $\mathbf{r} = (0, k) + t(1, m)$ olur. $x = 3$ gibi bir düşey doğrunun $y = mx + k$ biçiminde bir denklemi yoktur. Vektör denklemi ise hiçbir güçlük olmadan $\mathbf{r} = (3, 0) + t(0, 1)$ olur. Vektör biçiminin bir nedeni de budur.

## İki noktadan geçen doğru

İki farklı nokta bir doğruyu belirler. Birinden ötekine giden vektör bir doğrultu vektörüdür.

::: proposition prop:line-two-points (İki noktadan geçen doğru)
$A$ ve $B$, yer vektörleri $\mathbf{a}$ ve $\mathbf{b}$ olan farklı noktalar olsun. $AB$ doğrusunun bir vektör denklemi şudur:
$$ \mathbf{r} = \mathbf{a} + t(\mathbf{b} - \mathbf{a}). $$ {#eq:line-two-points}
$t = 0$ değeri $A$'yı, $t = 1$ değeri $B$'yi verir ve $0 \le t \le 1$ değerleri $AB$ doğru parçasının noktalarını verir. $t = \tfrac{1}{2}$ değeri $AB$'nin orta noktasını verir.
:::

::: proof
@eq:difference eşitliğinden $\mathbf{b} - \mathbf{a} = \overrightarrow{AB}$ olur ve $A \ne B$ olduğu için bu $\mathbf{0}$ değildir. Böylece @eq:line-two-points, $A$ noktasından geçen ve $\overrightarrow{AB}$ boyunca uzanan doğrudur, yani $AB$ doğrusudur. $t = 0$ için $\mathbf{a}$, $t = 1$ için $\mathbf{a} + \mathbf{b} - \mathbf{a} = \mathbf{b}$ buluruz. Doğrunun bir $P$ noktası için $\overrightarrow{AP} = t\overrightarrow{AB}$ olur. $0 \le t \le 1$ olduğunda bu ok $A$'dan $B$'ye doğru yönelir ve uzunluğu $t \cdot AB \le AB$ olur, bu yüzden $P$ noktası $AB$ doğru parçası üzerindedir. Tersine, doğru parçasının her noktası, 0 ile 1 arasında (uçlar dâhil) bir $t$ için $A$'dan $B$'ye doğru $t \cdot AB$ uzaklıktadır. $t = \tfrac{1}{2}$ için $\mathbf{a} + \tfrac{1}{2}(\mathbf{b} - \mathbf{a}) = \tfrac{1}{2}(\mathbf{a} + \mathbf{b})$ buluruz ve bu, @prop:midpoint-vector gereğince orta noktadır.
:::

::: lean prop:line-two-points
:::

@fig:line-two-points içindeki resim parametrenin bazı değerlerini gösteriyor. $t$'nin 1'den büyük değerleri $B$'nin ötesindeki noktaları, negatif değerleri ise $A$'nın öbür yanındaki noktaları verir. $\mathbf{a} + t(\mathbf{b} - \mathbf{a}) = (1 - t)\mathbf{a} + t\mathbf{b}$ olduğu için doğruyu $\mathbf{r} = (1 - t)\mathbf{a} + t\mathbf{b}$ diye de yazabilirsiniz.

::: figure fig:line-two-points {fig=s23-line-two-points width=0.6}
$A = (2, 1.5)$ ve $B = (5, 3.5)$ noktalarından geçen doğru, $\mathbf{r} = \mathbf{a} + t(\mathbf{b} - \mathbf{a})$ olarak. Kalın çizilen $AB$ doğru parçasında $0 \le t \le 1$ olur ve orta noktası $M$ için $t = \tfrac{1}{2}$ olur.
:::

## Bir doğru, birçok denklem

Bir doğrunun birçok noktası ve birçok doğrultu vektörü vardır, bu yüzden birçok vektör denklemi de vardır. Sıradaki önerme, iki vektör denkleminin ne zaman aynı doğruyu anlattığını söyler.

::: proposition prop:line-same-line (Bir doğrunun iki denklemi)
$\mathbf{r} = \mathbf{a} + t\mathbf{d}$ ve $\mathbf{r} = \mathbf{b} + s\mathbf{e}$ denklemleri, ancak ve ancak $\mathbf{e}$ vektörü $\mathbf{d}$'ye paralel ve $B$ noktası birinci doğru üzerinde ise aynı doğruyu anlatır.
:::

::: proof
İki doğrunun aynı olduğunu varsayın. O zaman $B$ birinci doğru üzerindedir ve yer vektörü $\mathbf{b} + \mathbf{e}$ olan nokta da öyledir. Yani $t_0$ ve $t_1$ gibi iki sayı için $\mathbf{b} = \mathbf{a} + t_0\mathbf{d}$ ve $\mathbf{b} + \mathbf{e} = \mathbf{a} + t_1\mathbf{d}$ olur. Çıkarın: $\mathbf{e} = (t_1 - t_0)\mathbf{d}$. $\mathbf{e} \ne \mathbf{0}$ olduğu için vektörler paraleldir.

Tersine, $k \ne 0$ için $\mathbf{e} = k\mathbf{d}$ ve $\mathbf{b} = \mathbf{a} + t_0\mathbf{d}$ olsun. İkinci doğrunun her noktası için $\mathbf{b} + s\mathbf{e} = \mathbf{a} + (t_0 + sk)\mathbf{d}$ olur, yani nokta birinci doğru üzerindedir. Birinci doğrunun her $\mathbf{a} + t\mathbf{d}$ noktası, $s = (t - t_0)/k$ ile $\mathbf{b} + s\mathbf{e}$ olur, yani ikinci doğru üzerindedir.
:::

::: lean prop:line-same-line
:::

::: pitfall pit:line-many-equations (Bir doğrunun birçok vektör denklemi vardır)
$\mathbf{r} = (0, 1) + t(2, 1)$ ve $\mathbf{r} = (4, 3) + s(-4, -2)$ denklemleri farklı görünür ama aynı doğruyu anlatır (@fig:line-same-line). Burada $(-4, -2) = -2(2, 1)$ ve $(4, 3) = (0, 1) + 2(2, 1)$ olur. Karar vermek için iki denklemdeki sayıları karşılaştırmayın, @prop:line-same-line önermesini kullanın. Parametreler de farklıdır: $s = 1$ değeri $(0, 1)$ noktasını verir ve bu nokta için birinci denklemde $t = 0$ olur.
:::

::: figure fig:line-same-line {fig=s23-line-same-line width=0.95}
İki vektör denklemi olan bir doğru. (a) $A$ noktasından geçen ve $\mathbf{d}$ boyunca uzanan doğru, $t = -1, 0, 1, 2, 3$ işaretli. (b) $B$ noktasından geçen ve $\mathbf{e} = -2\mathbf{d}$ boyunca uzanan doğru, $s = -\tfrac{1}{2}, 0, \tfrac{1}{2}, 1$ işaretli. $s = 1$ olan nokta $A$'dır.
:::

::: pitfall pit:line-parameter-not-distance (Parametre bir uzaklık değildir)
$t$ parametresi uzunluk birimlerini değil, $\mathbf{d}$ adımlarını sayar. $\mathbf{a} + t\mathbf{d}$ noktası, $A$'ya $|t| \, \lVert \mathbf{d} \rVert$ uzaklıktadır. @ex:line-ship örneğinde $\lVert \mathbf{d} \rVert = \sqrt{2^2 + 1^2} = \sqrt{5}$ olur. Yani gemi 12:00'den 12:30'a kadar 3 km değil, $3\sqrt{5} \approx 6.7$ km yol gider. $t$'nin uzunluğu ölçmesini istiyorsanız, uzunluğu 1 olan bir doğrultu vektörü, yani bir [[unit-vector>]] kullanın.
:::

::: check chk:vector-equation
1. $(1, -2)$ noktasından geçen ve $(3, 5)$ boyunca uzanan doğrunun bir vektör denklemini yazın. $t = -1$ hangi noktayı verir?
2. $(0, 4)$ ve $(2, 0)$ noktalarından geçen doğrunun parametrik denklemlerini yazın. $t$'nin hangi değeri $(1, 2)$ noktasını verir?
3. $\mathbf{r} = (1, 1) + t(1, -1)$ ve $\mathbf{r} = (3, -1) + s(-2, 2)$ denklemleri aynı doğruyu anlatır mı?
4. @ex:line-ship örneğindeki gemi 12:00'den 12:20'ye kadar ne kadar yol gider?
:::
