---
title: Mertebe gereklidir
source: content/G9-differential-topology/01-sard-theorem/05-msrd-sharp.md
source_hash: "6f77e394"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Teorem, düzlem üzerindeki bir fonksiyonun iki türevini ister. Şimdi, bir sürekli türevi olan ve kritik değerleri bir aralık içeren bir fonksiyon kuruyoruz.

## Uzunluğu sıfır olan, boşlukları yavaş küçülen bir Cantor kümesi

Ortadaki üçte birlerin atıldığı $K$ kümesine benzeyen, ama başka uzunluklarla kurulan bir $C \subseteq [0, 1]$ kümesi kuruyoruz. $n = 0, 1, 2, \dots$ adımında, aynı uzunlukta $2^n$ ayrık kapalı aralığımız vardır. Bu uzunluk şudur:
$$ \ell_n = \frac{2^{-n}}{n + 1} . $$
Adım $0$, $[0, 1]$ aralığıdır. Adım $n$'nin her aralığının ortasından bir açık aralık çıkarırız, öyle ki geriye $\ell_{n+1}$ uzunluğunda iki aralık kalır. Çıkarılan aralıklar, adım $n$'nin boşluklarıdır. Uzunlukları şudur:
$$ \ell_n - 2\ell_{n+1} = 2^{-n}\Bigl( \frac{1}{n+1} - \frac{1}{n+2} \Bigr) = \frac{2^{-n}}{(n+1)(n+2)} . $$ {#eq:msrd-gap}
$C$, bütün adımların aralıklarında bulunan noktaların kümesi olsun. Bu küme kompakttır. Adım $n$'nin aralıklarının toplam uzunluğu $1/(n + 1)$'dir ve bu $0$'a gider. Demek ki $C$ sıfır ölçülüdür. $C$'nin her noktası adresiyle, yani sol ya da sağ seçimlerinin dizisiyle verilir. Aynısı $K$ için de doğrudur; orada adım $n$'nin aralıklarının uzunluğu $3^{-n}$, boşlukların uzunluğu $3^{-n-1}$'dir. $C$'nin her noktasını ve her boşluğunu, $K$'nin aynı adresli noktasına ve boşluğuna göndeririz. Adım $n$'nin bir boşluğu üzerindeki eğim, iki uzunluğun oranıdır:
$$ s_n = \frac{3^{-n-1}}{2^{-n}/\bigl((n+1)(n+2)\bigr)} = \Bigl( \frac{2}{3} \Bigr)^n \frac{(n+1)(n+2)}{3} . $$ {#eq:msrd-slope}
Eğimler $0$'a gider. $\ell_n$ içindeki $1/(n + 1)$ çarpanının iki etkisi vardır: $C$ sıfır ölçülüdür ve büyük $n$ için $C$'nin boşlukları $K$'nin boşluklarından çok daha uzundur.

| $n$ | $0$ | $1$ | $2$ | $3$ | $4$ | $5$ | $10$ | $20$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $s_n$ | $0.667$ | $1.333$ | $1.778$ | $1.975$ | $1.975$ | $1.844$ | $0.763$ | $0.046$ |

$s_{n+1}/s_n = \frac{2(n + 3)}{3(n + 1)}$ oranı $n < 3$ için $1$'den büyüktür, $n = 3$ için $1$'e eşittir ve $n > 3$ için $1$'den küçüktür. Demek ki en büyük eğim $s_3 = s_4 = 160/81$'dir.

::: lemma lem:msrd-cantor-function (Bir Cantor kümesi üzerinde yükselen bir fonksiyon) {lean="none: Mathlib has the Cantor set, and no function of this kind"}
$C^1$ sınıfından öyle bir artan $g \colon \mathbb{R} \to [0, 1]$ fonksiyonu vardır ki $g(C) = K$ olur ve her $x \in C$ için $g'(x) = 0$ olur.
:::

::: proof
$h$, @eq:pou-step ile verilen pürüzsüz basamak fonksiyonu olsun. Bu fonksiyon, $t \leq 0$ için aldığı $0$ değerinden $t \geq 1$ için aldığı $1$ değerine artar. Demek ki $h' \geq 0$'dır ve $h'$, $0$'da ve $1$'de $0$'dır. $c$, $h'$ fonksiyonunun maksimumu olsun. Önce türevi kurarız. Tanım şudur:
$$ G(x) = s_n \, h'\Bigl( \frac{x - a}{b - a} \Bigr) \quad \text{her } (a, b) \text{ boşluğunda, adım } n , $$ {#eq:msrd-gap-function}
ve $C$ üzerinde ve $[0, 1]$ dışında $G = 0$ olsun. O zaman boşluk üzerinde $0 \leq G \leq cs_n$ olur ve $G$'nin boşluk üzerindeki integrali $s_n(b - a) = 3^{-n-1}$'dir. Bu, $K$'nin aynı adresli boşluğunun uzunluğudur.

*$G$ süreklidir.* Yalnızca $C$'nin noktalarına bakmamız gerekir. $x \in C$ ve $\varepsilon > 0$ olsun. Yalnızca sonlu sayıda boşluk $G \geq \varepsilon$ olan noktalar içerir, çünkü büyük $n$ için $cs_n < \varepsilon$'dur. Her boşlukta bu noktalar kompakt bir küme oluşturur, çünkü $G$ her iki uçta $0$'a gider. Demek ki $G \geq \varepsilon$ kümesi kompakttır ve $x$'i içermez. Dolayısıyla $x$'in yakınında $0 \leq G < \varepsilon$ olur.

$g(x) = \int_{0}^x G(t) \, dt$ olsun. Bu fonksiyon artandır ve $C^1$ sınıfındandır; $g' = G$ de $C$ üzerinde $0$'dır.

*$C$ üzerindeki değerler.* $x \in C$ olsun. $G$'nin adım $n$'nin bütün aralıkları üzerindeki integrali en çok $\max G/(n + 1)$'dir ve bu $0$'a gider. Demek ki $g(x)$, $C$'nin $x$'in solundaki boşlukları üzerindeki integrallerin toplamıdır. $y \in K$, $x$ ile aynı adrese sahip olsun. $K$ kümesinin uzunluğu da $0$'dır, bu yüzden $y$, $K$'nin $y$'nin solundaki boşluklarının uzunluklarının toplamıdır. İki toplamın terimleri aynıdır. Demek ki $g(x) = y$ ve $g(C) = K$ olur.
:::

@fig:msrd-cantor ilk adımları gösterir. $h'$ fonksiyonunun maksimumu $c = 2$'dir ve $t = \frac12$ noktasında alınır (@chk:msrd-sharp). Dolayısıyla $g' \leq 2s_3 = 320/81$ olur.

::: figure fig:msrd-cantor {fig=g9-msrd-cantor width=0.95}
İki Cantor kümesi arasındaki $g$ fonksiyonu. Yatay eksenin altındaki şeritler $C$'nin ilk adımlarının aralıklarıdır, düşey eksenin yanındaki şeritler de $K$'nin ilk adımlarının aralıklarıdır. $C$'nin her boşluğu üzerinde grafik, $K$'nin aynı adresli boşluğunu bir kez tırmanarak geçer.
:::

## Düzlem üzerinde bir fonksiyon

::: theorem thm:msrd-whitney-example (Düzlemde bir türev yetmez) {lean="none: Mathlib has no example of this kind"}
$\mathbb{R}^2$ üzerindeki $f(x, y) = g(x) + g(y)$ fonksiyonu $C^1$ sınıfındandır. $C \times C$ kümesinin her noktası kritiktir ve $f(C \times C) = [0, 2]$'dir. Demek ki $f$'nin kritik değerleri sıfır ölçülü değildir.
:::

::: proof
$f$'nin kısmi türevleri $g'(x)$ ve $g'(y)$'dir. Bunlar süreklidir ve $x, y \in C$ için sıfır olur. $f(C \times C) = K + K$'dir. Demek ki $K + K = [0, 2]$ olduğunu göstermek yeter. $c \in [0, 2]$ olsun ve $c/2$'yi üç tabanında, basamakları $a_j \in \{0, 1, 2\}$ olmak üzere $c/2 = \sum_{j \geq 1} a_j 3^{-j}$ biçiminde yazalım. $a_j = b_j + b'_j$ olacak şekilde $b_j, b'_j \in \{0, 1\}$ seçelim. O zaman şu elde edilir:
$$ c = \sum_{j \geq 1} 2b_j 3^{-j} + \sum_{j \geq 1} 2b'_j 3^{-j} . $$
Her iki toplamın yalnızca $0$ ve $2$ basamakları vardır, bu yüzden toplamlar $K$'de bulunur (@prop:cpt-cantor-digits).
:::

@fig:msrd-sum ikinci bir ispat gösterir. $K \times K$ kümesi, birim karenin köşelerindeki, kenarı $\frac13$ olan dört karede bulunur. Bu karelerde $x + y$, $[0, \frac23]$, $[\frac23, \frac43]$ ve $[\frac43, 2]$ içindeki bütün değerleri alır. Demek ki $0 \leq c \leq 2$ olan her $x + y = c$ doğrusu karelerden biriyle kesişir ve orada resim tekrarlanır. İç içe karelerin ortak noktası hem doğrunun üzerinde hem de $K \times K$ içindedir.

::: figure fig:msrd-sum {fig=g9-msrd-sum width=0.95}
$K \times K$ kümesinin adım $1$'deki kareleri (a) ve adım $2$'deki kareleri (b), ve üç $x + y = c$ doğrusu. Dört karenin doğrular yönündeki gölgeleri, $0$'dan $2$'ye kadar olan aralığın tamamını örter. Demek ki her doğru, her adımın bir karesiyle kesişir.
:::

@thm:msrd-morse-sard gereğince, düzlem üzerinde $C^2$ sınıfından hiçbir fonksiyon bu özelliğe sahip değildir.

$m - n + 1$ mertebesi bütün $m > n \geq 1$ için keskindir. $q = m - n + 1 \geq 2$ olsun. @exr:msrd-sum-of-m, $m$ yerine $q$ alındığında, $\mathbb{R}^q$ üzerinde $C^{q-1}$ sınıfından, kritik değerleri bir aralık içeren bir fonksiyon kurar. Bu fonksiyonun $\mathbb{R}^{n-1}$ uzayının özdeşlik dönüşümü ile çarpımı, $\mathbb{R}^m$'den $\mathbb{R}^n$'ye $C^{m-n}$ sınıfından bir dönüşümdür. Bu dönüşümün kritik değerleri, iç noktaları olan bir küme içerir. Teorem bir türev daha ister.

## Kritik noktalardan oluşan bir yay

Böyle bir kritik noktalar kümesi bağlantılı olabilir mi? Whitney 1935 yılında bir örnek verdi: düzlem üzerinde $C^1$ sınıfından bir fonksiyon ve kritik noktalardan oluşan, üzerinde fonksiyonun sabit olmadığı bir yay (@fig:msrd-whitney-arc) [@whitney1935b]. @exr:msrd-connected gereğince böyle bir yayın uzunluğu sonsuzdur.

::: figure fig:msrd-whitney-arc {fig=g9-msrd-whitney-arc width=0.95}
Whitney'nin yayına doğru üç adım. (a) Karenin içinde, kenarı onun kenarının üçte biri olan dört kare vardır ve kısa doğru parçaları bunları birleştirir. (b), (c) Sonraki adımlarda her küçük karenin yerine (a) resminin küçük bir kopyası konur. Yolların limiti bir yaydır.
:::

Fonksiyonun değeri yayın başında $0$, sonunda $1$'dir. Fonksiyon dört karenin her birinde $\frac14$ yükselir ve karelerin arasında sabittir. $x$ ve $y$, yayın bütün adımların karelerinde bulunan iki noktası olsun ve $n$, bu noktaların aynı karede bulunduğu son adım olsun. O zaman değerleri arasındaki fark en çok $4^{-n}$'dir ve aralarındaki uzaklık en az bir sabit çarpı $3^{-n}$'dir. Demek ki değerlerin farkı en çok bir sabit çarpı $|x - y|^{\log 4/\log 3}$'tür ve üs $1$'den büyüktür. Birleştiren doğru parçalarının üzerindeki noktalar için de benzer bir kestirim geçerlidir. Whitney'nin bir genişleme teoremi bundan sonra, düzlem üzerinde $C^1$ sınıfından, yay üzerinde $df = 0$ olan bir fonksiyon verir.

## Bir türev ile bir sonraki arasında

$m > n$ olsun. Bates, $C^{m-n}$ sınıfından olan ve $m - n$ mertebeli türevleri yerel Lipschitz olan dönüşümler için teoremin hâlâ doğru olduğunu ispatladı [@bates1993]. Norton, görüntüsü sıfır ölçülü bir küme olmayan bir kritik noktalar kümesinin Hausdorff boyutunun büyük olması gerektiğini gösterdi [@norton1986]. @exr:msrd-hoelder bunun bir durumunu ispatlar.

::: check chk:msrd-sharp
1. $C$ için ve $K$ için adım $2$'nin aralıklarının ve boşluklarının uzunlukları nedir?
2. $K$'nin toplamı $1$ olan iki noktasını ve toplamı $\frac54$ olan iki noktasını bulun.
3. $\ell_n = 3^{-n}$ ile yapılan aynı kuruluş neden işe yaramaz?
4. $f(x, y) = g(x) + g(y)$ fonksiyonunun kritik kümesi $C \times C$'ye eşit midir?
5. Basamak fonksiyonunu, $w = \frac1t - \frac{1}{1 - t}$ olmak üzere $h = 1/(1 + e^w)$ biçiminde yazın. $h' \leq 2$ olduğunu ve $t = \frac12$ noktasında eşitlik bulunduğunu gösterin.
:::
