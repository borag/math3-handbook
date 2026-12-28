---
title: Uzay üzerine iki teorem
source: content/D7-extremal-combinatorics/08-linear-algebra-method/07-ldim-borsuk.md
source_hash: "b2b34fb4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Daha küçük çaplı parçalar

$\mathbb{R}^d$ içindeki bir kümenin [[set-diameter|çap]]ı, kümenin iki noktası arasındaki uzaklıkların en küçük üst sınırıdır. Sonlu bir küme için bu, en büyük uzaklıktır. Şimdi $X$, $\mathbb{R}^d$ içinde çapı $D > 0$ olan sınırlı bir küme olsun. $X$'in her zaman, çapları $D$'den küçük olan $d + 1$ kümenin birleşimi olup olmadığı sorusuna **Borsuk problemi** (Borsuk's problem) denir. Borsuk bunu 1933'te sordu [@borsuk1933]. Daha az parça genel olarak yetmez. Düzgün bir simpleksin $d + 1$ köşesi arasındaki uzaklıklar eşittir, bu yüzden her parça en çok bir köşe içerir.

$d = 2$ için cevap evettir. Çapı 1 olan her düzlem kümesi, karşılıklı kenarları arasındaki uzaklık 1 olan bir düzgün altıgenin içinde kalır. @fig:ldim-borsuk içindeki sol resim bu altıgeni çapı $\frac12 \sqrt 3$ olan üç parçaya böler. $d = 3$ için de cevap evettir. Her iki olguyu da ispatsız veriyoruz [@aigner2018]. $d \ge 4$ için soru altmış yıl boyunca çözülmemiş kaldı. Sonra Kahn ve Kalai, Frankl ile Wilson'ın teoremini kullanarak yüksek boyutlarda cevabın hayır olduğunu gösterdi [@kahnkalai1993].

::: figure fig:ldim-borsuk {fig=d7-ldim-borsuk width=1}
Solda: karşılıklı kenarları arasındaki uzaklık 1 olan bir düzgün altıgen. Merkezden üç kenarın orta noktalarına giden üç doğru parçası onu üç eş parçaya böler. Kesikli doğru parçası bir parçanın çapını gösterir: $\frac12 \sqrt 3 \approx 0.866$. Ortada ve sağda: düzlemde $x$'i $x \otimes x$'e götüren dönüşüm, birim vektörler için bir ölçekleme farkıyla çizilmiştir. Bir vektörün açısı iki katına çıkar, bu yüzden $x$ ile $-x$ aynı noktaya gider. Birbirine dik $x$ ve $y$ vektörleri karşılıklı noktalara gider ve bu en büyük uzaklıktır.
:::

Her büyük parçası, aralarındaki uzaklık en büyük olan iki nokta içeren sonlu bir kümeye ihtiyacımız var. @thm:ldim-frankl-wilson, büyük bir küme ailesinin kesişimi verilen iki küme içerdiğini söyler. Bu yüzden kümelerden noktalara giden öyle bir dönüşüm arıyoruz ki bu kesişim en büyük uzaklığa dönüşsün.

$p$ bir asal ve $n = 4p$ olsun. *Yarım küme*, $[4p]$'nin $2p$ elemanlı ve $1 \in A$ koşulunu sağlayan bir $A$ alt kümesidir. Bunun *işaret vektörü* $x = x_A \in \mathbb{R}^{4p}$, $A$'daki yerlerde $1$ elemanını, öbür yerlerde $-1$ elemanını taşır. Dolayısıyla $x_1 = 1$ ve $\sum_i x_i = 0$ olur. İki yarım küme $A$ ve $B$ için $c = \lvert A \cap B \rvert$ olsun. O zaman $2p - c$ eleman yalnızca $A$'da, $2p - c$ eleman da yalnızca $B$'dedir. Vektörler bu $4p - 2c$ yerde farklıdır, dolayısıyla şu elde edilir:

$$ x_A \cdot x_B = 4p - 2(4p - 2c) = 4 \lvert A \cap B \rvert - 4p . $$ {#eq:ldim-half-product}

Demek ki iki vektör ancak ve ancak $\lvert A \cap B \rvert = p$ ise birbirine diktir.

::: lemma lem:ldim-half-sets (Dik ikilisi olmayan yarım kümeler)
$p$ bir asal olsun ve $\mathcal{F}$, bütün $A, B \in \mathcal{F}$ için $\lvert A \cap B \rvert \ne p$ olacak şekilde, $[4p]$'nin yarım kümelerinden oluşan bir aile olsun. O zaman $\lvert \mathcal{F} \rvert \le \binom{4p-1}{p-1}$ olur.
:::

::: proof
Her üyeden 1 elemanını çıkaralım. $4p - 1$ elemanlı bir taban kümesinde $k = 2p - 1$ elemanlı kümeler elde ederiz. $A \ne B$ için yeni kesişimin $\lvert A \cap B \rvert - 1$ elemanı vardır. Bu sayı $0$ ile $2p - 2$ arasındadır ve $p - 1$ değildir. Bu aralıkta $p$ modülüne göre $-1$'e denk olan yalnız bir sayı vardır, o da $p - 1$'dir. Dolayısıyla yeni kesişimin eleman sayısının sınıfı $L = \{0, 1, \dots, p - 2\}$ içindedir. $k = 2p - 1$'in sınıfı $-1$'in sınıfıdır, bu yüzden $L$'de değildir. Ayrıca $s = p - 1 \le k$ olur. @thm:ldim-frankl-wilson gereğince en çok $\binom{4p-1}{p-1}$ küme vardır.
:::

$x \in \mathbb{R}^n$ için $x \otimes x \in \mathbb{R}^{n^2}$, $n^2$ elemanı $x_i x_j$ olan vektör olsun. O zaman şu geçerlidir:

$$ (x \otimes x) \cdot (y \otimes y) = \sum_{i,j} x_i x_j y_i y_j = (x \cdot y)^2 . $$ {#eq:ldim-square}

Ana fikir budur. Bir $x \cdot y$ çarpımı negatif olabilir, ama karesi en küçük değerini $x \cdot y = 0$ olduğunda alır. Bütün vektörlerin uzunluğu aynıysa daha küçük bir çarpım daha büyük bir uzaklık demektir. Dolayısıyla dik vektörler, aralarındaki uzaklık en büyük olan noktalara gider.

Sıradaki lemma, bir örneği bir boyuttan bir sonrakine taşır.

::: lemma lem:ldim-apex (Bir boyut daha)
$X \subset \mathbb{R}^d$, çapı $D > 0$ olan ve yarıçapı $\rho \le D / \sqrt 2$ olan bir küre üzerinde bulunan sonlu bir küme olsun. $X$'in, çapı $D$'den küçük olan $m$ kümenin birleşimi olmadığını varsayalım. O zaman $\mathbb{R}^{d+1}$ içinde, çapı $D$ olan, yarıçapı en çok $D / \sqrt 2$ olan bir küre üzerinde bulunan ve çapı $D$'den küçük olan $m + 1$ kümenin birleşimi olmayan sonlu bir $X'$ kümesi vardır.
:::

::: proof
Kürenin merkezi 0 olsun. $h = \sqrt{D^2 - \rho^2}$ koyalım, o hâlde $h \ge D / \sqrt 2 > 0$ olur. $X'$, $x \in X$ olmak üzere $(x, 0)$ noktalarını ve $z = (0, h)$ noktasını içersin. Her $(x, 0)$ noktasının $z$'ye uzaklığı $\sqrt{\rho^2 + h^2} = D$ olur. Dolayısıyla $X'$ kümesinin çapı $D$'dir.

$X'$ kümesinin, çapı daha küçük olan $m + 1$ kümenin birleşimi olduğunu varsayalım. $z$'yi içeren bir küme, $X'$ kümesinin başka hiçbir noktasını içermez. Dolayısıyla öbür $m$ küme $X$'i örter, bu bir çelişkidir.

$t = (h^2 - \rho^2)/(2h)$ olmak üzere $(0, t)$ noktasının $z$'ye uzaklığı $h - t = (h^2 + \rho^2)/(2h) = D^2/(2h)$ olur. $(x, 0)$ noktasına uzaklığı $\sqrt{\rho^2 + t^2}$'dir ve $t$'nin seçimi gereğince $\rho^2 + t^2 = (h - t)^2$ olur. Dolayısıyla $X'$, yarıçapı $D^2/(2h) \le D / \sqrt 2$ olan bir küre üzerinde bulunur.
:::

::: theorem thm:ldim-borsuk (Kahn-Kalai)
Her $d \ge 1325$ tam sayısı için $\mathbb{R}^d$ içinde, çapı $D > 0$ olan ve çapları $D$'den küçük olan $d + 1$ kümenin birleşimi olmayan sonlu bir küme vardır.
:::

::: proof
Önce $p$ herhangi bir asal ve $n = 4p$ olsun. $X$, $[4p]$'nin bütün $A$ yarım kümeleri için $x_A \otimes x_A$ noktalarının kümesi olsun.

*Noktaların sayısı.* $x \otimes x = y \otimes y$ ise $i = 1$ olan elemanlar $x_1 x_j = y_1 y_j$ verir. $x_1 = y_1 = 1$ olduğundan $x = y$ elde ederiz. Dolayısıyla $X$'in $\binom{4p-1}{2p-1}$ noktası vardır.

*Çap.* Her işaret vektörü için $x \cdot x = 4p$ olur. @eq:ldim-square gereğince şu geçerlidir:

$$ \lvert x \otimes x - y \otimes y \rvert^2 = 2 (4p)^2 - 2 (x \cdot y)^2 \le 2 (4p)^2 , $$

ve eşitlik ancak ve ancak $x \cdot y = 0$ ise sağlanır. Bu, $\{1, \dots, 2p\}$ ve $\{1, \dots, p\} \cup \{2p + 1, \dots, 3p\}$ yarım kümeleri için gerçekleşir. Dolayısıyla çap $D = 4p \sqrt 2$ olur.

*Parçalar.* $X$'in çapı daha küçük olan bir alt kümesinde, birbirine dik vektörlerden gelen iki nokta yoktur. @eq:ldim-half-product ve @lem:ldim-half-sets gereğince bu alt kümenin en çok $\binom{4p-1}{p-1}$ noktası vardır. Dolayısıyla $X$ böyle $m$ alt kümenin birleşimiyse şu geçerlidir:

$$ m \ge \binom{4p-1}{2p-1} \Big/ \binom{4p-1}{p-1} . $$ {#eq:ldim-parts}

*Boyut.* $x \otimes x$'in $(i, j)$ ve $(j, i)$ yerlerindeki elemanları eşittir, $(i, i)$ yerlerindeki elemanları ise 1'dir. Dolayısıyla $i < j$ olan $\binom{4p}{2}$ eleman noktayı doğrusal bir yolla belirler. Bunlar bir doğrusal denklemi daha sağlar: $\sum_i x_i = 0$ eşitliğinden $\sum_{i < j} x_i x_j = \frac12 (0 - 4p) = -2p$ elde ederiz. Dolayısıyla $X$, boyutu $\binom{4p}{2} - 1$ olan bir afin alt uzayda bulunur.

*$p = 13$ durumu.* Burada $\binom{52}{2} - 1 = 1325$ olur ve @eq:ldim-parts içindeki oran şudur:

$$ \binom{51}{25} \Big/ \binom{51}{12} = \frac{247\,959\,266\,474\,052}{158\,753\,389\,900} = 1561.9\dots $$

Dolayısıyla $X$, 1325 boyutta, çapı daha küçük olan 1561 kümenin birleşimi olmayan bir kümedir. $X$'in bütün noktalarının uzaklığı $4p = D / \sqrt 2$'dir; bu uzaklık $\mathbb{R}^{n^2}$ uzayının orijininden ölçülür. Dolayısıyla bu noktalar afin alt uzayda, merkezi orijinden inilen dikmenin ayağı olan bir küre üzerinde bulunur ve bu kürenin yarıçapı en çok $D / \sqrt 2$'dir. @lem:ldim-apex uygulanabilir ve sonuca yeniden uygulanabilir. Her $j \ge 0$ için $1325 + j$ boyutta, çapı daha küçük olan $1561 + j$ kümenin birleşimi olmayan bir küme elde ederiz. $1561 + j \ge 1326 + j$ olduğundan teorem $d = 1325 + j$ ile çıkar.
:::

::: example ex:ldim-borsuk-numbers (Neden $p = 13$)
Bir $p$ asalı için $m(p)$, @eq:ldim-parts içindeki oranın yukarı yuvarlanmış hâli olsun. $m(p) > d + 1$ olması gerekir; burada $d = \binom{4p}{2} - 1$'dir.

| $p$ | boyut $d$ | $d + 1$ | $m(p)$ |
|---|---|---|---|
| 7 | 377 | 378 | 68 |
| 11 | 945 | 946 | 549 |
| 13 | 1325 | 1326 | 1562 |
| 17 | 2277 | 2278 | 12 660 |

$p = 11$ için 549 sınırı 946'dan küçüktür, bu yüzden bu durum hiçbir şey ispatlamaz. $p = 13$ için $1562 > 1326$ olur. Buradan sonra parça sayısı $p$'ye göre üstel olarak büyür, boyut ise yalnızca $8 p^2$ gibi büyür. @fig:ldim-borsuk-count iki sayıyı gösterir.
:::

::: figure fig:ldim-borsuk-count {fig=d7-ldim-borsuk-count width=1}
$p = 7, 11, 13, 17$ asalları için, ispatın zorunlu kıldığı parça sayısı $m(p)$ (düz çizgi) ve Borsuk probleminin izin verdiği parça sayısı $d + 1 = \binom{4p}{2}$ (kesikli çizgi). Düşey ölçek logaritmiktir. Zorunlu sayı, izin verilen sayıyı $p = 11$ ile $p = 13$ arasında geçer.
:::

$X$ kümesi daha da küçük bir uzayda bulunur. Her $i$ için $\sum_{j \ne i} x_i x_j = x_i (0 - x_i) = -1$ denklemi sağlanır. $p = 13$ için bunlar 1326 eleman için 52 bağımsız denklemdir, dolayısıyla afin boyut en çok 1274'tür ve teorem bütün $d \ge 1274$ için doğrudur. Daha iyi vektörler çok daha küçük boyutlar verir. Hakemli sonuçlar 64 boyutuna ulaşır [@jenrich2014]. Notlar bu konuda daha fazlasını anlatır.

Büyük $d$ için parça sayısı $d + 1$'den çok daha büyüktür. @eq:ldim-parts içinde $\binom{4p-1}{2p-1}$ sayısı $16^p$, $\binom{4p-1}{p-1}$ sayısı da $(256/27)^p$ kadardır; her ikisi de en çok $p$'nin bir kuvveti olan çarpanlar farkıyla böyledir. Dolayısıyla oran $(27/16)^{(1 + o(1)) p}$ olur, burada $p \approx \sqrt{d/8}$'dir. Bu yaklaşık $1.203^{\sqrt d}$'dir ve aşağıda kullandığımız gibi her büyük sayının yakınında bir $p$ asalı vardır. Bildiğimiz üst sınırlar $\sqrt d$'ye göre değil, $d$'ye göre üsteldir, bu yüzden gerçek büyüme çözülmemiş bir sorudur.

## Uzayın kromatik sayısı

$\mathbb{R}^n$ uzayının bütün noktalarını, aralarındaki uzaklık 1 olan iki noktanın renkleri her zaman farklı olacak şekilde boyayın. En az renk sayısı $\chi(\mathbb{R}^n)$ ile gösterilir. Bu sayı sonludur: uzayı küçük küplere bölün ve sonlu bir renk örüntüsünü tekrarlayın. Düzlemde en az 4 renge ihtiyacımız vardır (@exr:ldim-plane), hatta en az 5 renge ihtiyacımız vardır [@degrey2018]. Bu sayı $n$ ile nasıl büyür?

Bu cildin Bölüm 3'ünde sonlu bir nokta kümesinin birim uzaklık çizgesiyle karşılaştık. $\mathbb{R}^n$ içinde, birim uzaklık çizgesinde büyük bir bağımsız küme bulunmayan sonlu bir nokta kümesi çok renk gerektirir. @thm:ldim-frankl-wilson içindeki kümeler böyle noktalar verir.

::: theorem thm:ldim-chromatic-space (Uzayın kromatik sayısı)
Her $c$ gerçek sayısı için, $0 < c < \frac12 (1 + \sqrt 2) = 1.2071\dots$ ise, yalnızca $c$'ye bağlı öyle bir $n_0$ sayısı vardır ki $\chi(\mathbb{R}^n) \ge c^n$ eşitsizliği bütün $n \ge n_0$ için geçerlidir.
:::

::: proof
*Bir asal için sınır.* $p$, $2p - 1 \le n$ olan bir asal olsun. $[n]$'nin bütün $(2p-1)$ elemanlı $A$ alt kümelerinin $v_A \in \mathbb{R}^n$ geliş vektörlerini alalım. Bunların herhangi ikisi için şu geçerlidir:

$$ \lvert v_A - v_B \rvert^2 = 2 (2p - 1 - \lvert A \cap B \rvert) . $$

Dolayısıyla uzaklık ancak ve ancak $\lvert A \cap B \rvert = p - 1$ ise $\sqrt{2p}$ olur. Bütün vektörleri $\sqrt{2p}$'ye bölelim ve uzayı yukarıdaki gibi $\chi(\mathbb{R}^n)$ renkle boyayalım. O zaman aynı renkteki iki $A \ne B$ kümesi için $\lvert A \cap B \rvert \ne p - 1$ olur. Kesişimin eleman sayısı en çok $2p - 2$'dir, dolayısıyla $p$ modülüne göre $-1$'e denk değildir. $2p - 1$ eleman sayısı ise $-1$'e denktir. @lem:ldim-half-sets içinde olduğu gibi, $s = p - 1$ ile @thm:ldim-frankl-wilson her rengin en çok $\binom{n}{p-1}$ kez geçtiğini gösterir. Dolayısıyla şu geçerlidir:

$$ \chi(\mathbb{R}^n) \ge \binom{n}{2p-1} \Big/ \binom{n}{p-1} . $$ {#eq:ldim-chi-prime}

*Oranın büyüklüğü.* $0 < x < 1$ için, doğal logaritmalarla, $h(x) = -x \log x - (1 - x) \log (1 - x)$ olsun. (Bölüm 7'de $h$ fonksiyonundaki logaritmalar 2 tabanındadır.) $0 < k < n$ için $\bigl( \frac kn + \frac{n-k}{n} \bigr)^n = 1$ ifadesinin binom açılımında $n + 1$ terim vardır ve en büyüğü $\binom{n}{k} (\frac kn)^k (\frac{n-k}{n})^{n-k} = \binom nk e^{-n h(k/n)}$ terimidir. Dolayısıyla $\frac{1}{n+1} e^{n h(k/n)} \le \binom{n}{k} \le e^{n h(k/n)}$ olur ve $\frac1n \log \binom nk = h(k/n) + o(1)$ elde edilir; burada $n \to \infty$'dur.

*$p$'nin seçimi.* $\alpha = \frac14 (2 - \sqrt 2) = 0.1464\dots$ olsun ve $p$, $p \le \alpha n$ olan en büyük asal olsun. @thm:tur-c4 teoreminin ispatında olduğu gibi şunu kullanıyoruz: her $\varepsilon > 0$ ve bütün büyük $x$ için $(1 - \varepsilon) x$ ile $x$ arasında bir asal vardır. Bu, asal sayı teoreminden çıkar ve burada ispatlamıyoruz. Dolayısıyla $p / n \to \alpha$ olur ($n \to \infty$ iken) ve büyük $n$ için $2p - 1 \le n$ sağlanır. $h$ fonksiyonu süreklidir, bu yüzden @eq:ldim-chi-prime şunu verir:

$$ \tfrac1n \log \chi(\mathbb{R}^n) \ge h(2 \alpha) - h(\alpha) + o(1) . $$

*Değer.* $h(x) = -\log(1 - x) + x \log \frac{1-x}{x}$ yazalım. $\alpha$ sayısı $8 \alpha^2 - 8 \alpha + 1 = 0$ denkleminin bir köküdür ve bu, $(1 - 2 \alpha)^2 = 4 \alpha (1 - \alpha)$ olduğunu söyler. $4 \alpha^2$'ye bölüp logaritma alalım: $2 \log \frac{1 - 2\alpha}{2 \alpha} = \log \frac{1 - \alpha}{\alpha}$. Dolayısıyla $2 \alpha \log \frac{1 - 2\alpha}{2\alpha} = \alpha \log \frac{1-\alpha}{\alpha}$ olur ve bu iki terim farkta birbirini götürür:

$$ h(2 \alpha) - h(\alpha) = \log \frac{1 - \alpha}{1 - 2 \alpha} = \log \frac{(2 + \sqrt 2)/4}{\sqrt 2 / 2} = \log \frac{1 + \sqrt 2}{2} . $$

Dolayısıyla $\frac1n \log \chi(\mathbb{R}^n) \ge \log \frac{1 + \sqrt 2}{2} + o(1)$ olur. $0 < c < \frac12 (1 + \sqrt 2)$ için bu, $n$ büyük olduğunda en az $\log c$'dir.
:::

$\alpha$'nın denklemi bir hile değildir. $h(2x) - h(x)$ fonksiyonunun türevinin $x = \alpha$ noktasında 0 olduğunu söyler, dolayısıyla $p$'nin bu seçimi @eq:ldim-chi-prime sınırı için en iyisidir.

Büyüme üsteldir ve üstelden daha hızlı olamaz: $n \to \infty$ iken $\chi(\mathbb{R}^n) \le (3 + o(1))^n$ olur [@larmanrogers1972]. 1.2071 tabanı iyileştirilebilir. Raigorodskii, elemanları $-1, 0, 1$ olan vektörlerle 1.239 tabanına ulaştı [@raigorodskii2000], bkz. @exr:ldim-raigorodskii.

::: pitfall pit:ldim-large (Büyük $n$ için bir önerme)
Teorem, $\chi(\mathbb{R}^n) \ge 1.2^n$ eşitsizliğinin her $n$ için geçerli olduğunu söylemez. $\frac{1}{n+1}$ çarpanı ve $\alpha n$ ile $p \le \alpha n$ olan en büyük asal arasındaki boşluk $o(1)$ içinde kaybolur. Verilen bir $n$ için @eq:ldim-chi-prime sınırını kullanın. $n = 10$ için $p = 2$ asalı $\binom{10}{3} / \binom{10}{1} = 12$ renk verir ve bu $1.2071^{10} \approx 6.6$'dan fazladır, ama küçük boyutlarda başka yöntemler daha iyi sonuç verir.
:::

::: check chk:ldim-borsuk
1. $p = 2$ için $[8]$'in kaç yarım kümesi vardır ve @lem:ldim-half-sets ne söyler?
2. Neden $x$'in kendisini değil de $x \otimes x$'i alıyoruz?
3. @eq:ldim-chi-prime, $n = 5$ ve $p = 2$ için ne verir?
:::
