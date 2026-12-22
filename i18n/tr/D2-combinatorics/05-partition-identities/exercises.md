---
title: Alıştırmalar
source: content/D2-combinatorics/05-partition-identities/exercises.md
source_hash: "8599cf8e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:ptid-partitions-of-seven {level=1}
1. 7'nin parçaları birbirinden farklı olan bölüntülerini ve bütün parçaları tek sayı olan bölüntülerini listeleyin.
2. Bütün parçaları tek sayı olan her bölüntüye Glaisher dönüşümü $G_2$'yi ve Sylvester dönüşümünü uygulayın. İki dönüşüm bunlardan herhangi birinde aynı sonucu veriyor mu?
3. Sylvester dönüşümünün her görüntüsü için öbekleri sayın ve farklı parçaların sayısıyla karşılaştırın.
:::

::: exercise exr:ptid-small-numbers {level=1 compute=true}
1. $p(0) = 1$ ile başlayarak @eq:ptid-euler-recurrence ile $n \le 15$ için $p(n)$ değerlerini hesaplayın.
2. `examples/D2/partitions` içindeki `Numbers` programını $n = 15$ ile çalıştırın ve karşılaştırın.
3. Madde 1 kaç toplama ve çıkarma gerektirdi? Bu sayıyı @alg:partition-numbers için gereken sayıyla karşılaştırın.
:::

::: exercise exr:ptid-durfee-small {level=1}
1. $5 + 5 + 2$, $4 + 4 + 4 + 4$, $7 + 1 + 1 + 1$ ve $3 + 3 + 2 + 1$ bölüntülerinin Durfee karelerini bulun.
2. @thm:ptid-durfee ispatını kullanarak 9'un, Durfee karesinin kenarı 2 olan bölüntülerini sayın.
:::

::: exercise exr:ptid-at-most-k {level=2 lean=true}
$p_{\le k}(n)$, $n$'nin en çok $k$ parçalı bölüntülerinin sayısı olsun.

1. $p_{\le 2}(n) = \lfloor n/2 \rfloor + 1$ olduğunu ispatlayın.
2. @eq:ptid-at-most-k-parts ile $n \le 12$ için $p_{\le 3}(n)$ değerlerini hesaplayın.
3. $n \le 12$ için $p_{\le 3}(n)$ değerinin $(n + 3)^2/12$ sayısına en yakın tam sayı olduğunu kontrol edin.
:::

::: lean exr:ptid-at-most-k
:::

::: exercise exr:ptid-twice {level=2}
1. $n$'nin hiçbir parçası ikiden çok kez geçmeyen bölüntülerinin sayısının, $n$'nin hiçbir parçası 3'e bölünmeyen bölüntülerinin sayısına eşit olduğunu ispatlayın.
2. $n = 6$ için iki türü de listeleyin ve hiçbir parçası 3'e bölünmeyen her bölüntüye @thm:ptid-glaisher içindeki $G_3$'ü uygulayın.
3. Hiçbir parçası ikiden çok kez geçmeyen bölüntülerin üreteç fonksiyonunu, $1 + q^j + q^{2j}$ çarpanlarının çarpımı olarak ve $q$-Pochhammer sembollerinin oranı olarak bulun.
:::

::: exercise exr:ptid-franklin-twelve {level=2 compute=true}
1. 12'nin parçaları birbirinden farklı olan 15 bölüntüsünü listeleyin.
2. Her birine Franklin involüsyonu $\varphi$'yi uygulayın ve onları eşleyin. Hangi bölüntü sabit kalır?
3. Sonucu `examples/D2/partitions` içindeki `Franklin` ile ve @eq:ptid-pentagonal içindeki $q^{12}$ katsayısıyla kontrol edin.
:::

::: exercise exr:ptid-sigma-small {level=2 compute=true}
1. @eq:ptid-sigma-recurrence ile $n \le 10$ için $\sigma(n)$ değerlerini hesaplayın.
2. Her değeri bölenleri listeleyerek kontrol edin.
3. İndirgeme bağıntısıyla $n \le 1000$ için $\sigma(n)$ değerlerini hesaplayan bir program yazın ve bölenler toplamlarıyla karşılaştırın.
:::

::: exercise exr:ptid-pentagonal-dots {level=2}
1. $n$'nin ancak ve ancak $24n + 1$ sayısı 6 ile aralarında asal bir tam sayının karesi ise genelleştirilmiş beşgen sayı olduğunu ispatlayın.
2. Madde 1'i kullanarak 70, 80 ve 100'ün genelleştirilmiş beşgen sayı olup olmadığına karar verin.
3. @fig:ptid-pentagonal-numbers içindeki noktaları katman katman sayın ve indisi $k$ olan beşgenin $3k - 2$ nokta eklediğini ispatlayın.
:::

::: exercise exr:ptid-franklin-full {level=3 lean=true}
@prop:ptid-franklin-involution ispatını tamamlayın. $\lambda$ parçaları birbirinden farklı olan bir bölüntü ve $s > t$ olsun ve $t = r$ ile $s = t + 1$ birlikte sağlanmasın. $\mu$, B hamlesinin sonucu olsun.

1. $\mu$ bölüntüsünün parçalarının birbirinden farklı olduğunu, tabanının $t$ olduğunu ve eğiminin en az $t$ olduğunu gösterin.
2. A hamlesinin $\mu$'ye uygulanabildiğini ve $\lambda$'yı geri verdiğini gösterin.
3. $\varphi$'nin bir involüsyon olduğu sonucuna varın ve bundan @thm:ptid-pentagonal teoremini ispatlayın.
:::

::: exercise exr:ptid-gauss {level=3 lean=true}
1. @cor:ptid-gauss-identities içindeki iki özdeşliği de @thm:ptid-triple-product teoreminden türetin ve ispatın her adımını kontrol edin.
2. İlk özdeşliği bölüntüler üzerine bir önerme olarak okuyun: $(q; q)_\infty / (-q; q)_\infty$ içindeki $q^n$ katsayısı, bölüntü ikililerinin işaretli bir sayımıdır. İkilileri ve işaretleri tanımlayın.
3. @eq:ptid-triple-product içinde $x = q$ koyun ve sonucun, @eq:ptid-gauss içindeki ikinci özdeşliğin $q$ yerine $q^2$ yazılmış hâli olduğunu gösterin.
:::

::: exercise exr:ptid-sylvester-bijection {level=3}
$d_1 > d_2 > \dots > d_r \ge 1$ parçaları birbirinden farklı olan bir bölüntü olsun.

1. @thm:odd-equals-distinct içindeki sayımı kullanmadan, $r$ üzerinden tümevarımla $S(\lambda) = d$ olan ve bütün parçaları tek sayı olan bir $\lambda$ bölüntüsü oluşturun. @thm:ptid-sylvester ispatındaki formülleri kullanın ve bunların azalan sırada, tek sayı olan parçalar verdiğini kontrol edin.
2. Bundan @thm:odd-equals-distinct için ikinci bir ispat çıkarın.
3. $S$ altındaki görüntüsü tek bir öbekten oluşan ve bütün parçaları tek sayı olan bölüntülerin hepsini bulun.
:::

::: exercise exr:ptid-self-conjugate {level=3}
$\lambda' = \lambda$ ise bölüntüye kendine eşlenik denir (@ex:ptn-self-conjugate).

1. Kendine eşlenik bir bölüntüyü kenarı $d$ olan Durfee karesinde kesin ve kendine eşlenik bölüntülerin serisinin $\sum_{d \ge 0} q^{d^2} / (q^2; q^2)_d$ olduğunu ispatlayın.
2. @exr:ptn-self-conjugate içindeki eşlemeyi kullanarak aynı serinin $(-q; q^2)_\infty$ olduğunu ispatlayın.
3. $n \le 12$ için $n$'nin kendine eşlenik bölüntülerini sayın.
:::

::: exercise exr:ptid-durfee-rectangle {level=3}
$k \ge 0$ olsun. Bir $\lambda$ bölüntüsünün Durfee dikdörtgeni, diyagramının sol üst köşesindeki $b$ satırlı ve $b + k$ sütunlu en büyük dikdörtgendir.

1. @thm:ptid-durfee ispatındaki gibi her bölüntüyü Durfee dikdörtgeninde keserek @eq:ptid-durfee-rectangle özdeşliğini ispatlayın.
2. Bu kesimi aynı $k$ için Wright dönüşümüyle karşılaştırın ve ikisinin aynı $b$ değerini verdiğini gösterin.
3. @eq:ptid-durfee-rectangle özdeşliğini $k = 1$ için $q^{10}$'a kadar kontrol edin.
:::

::: exercise exr:ptid-no-part-one {level=4 source=franklin1881}
Franklin'in notu, @thm:ptid-pentagonal teoremini @sec:ptid-pentagonal içindeki hamlelerle ispatlar [@franklin1881].

1. $c_n$, $n$'nin parçaları farklı ve hepsi en az 2 olan, çift sayıda parçalı bölüntülerinin sayısından, aynı türden tek sayıda parçalı bölüntülerinin sayısı çıkarılarak elde edilen sayı olsun. $\sum_n c_n q^n = (q; q)_\infty / (1 - q)$ olduğunu ispatlayın.
2. Bir $k \ge 0$ için $k(3k + 1)/2 \le n < (k + 1)(3k + 2)/2$ ise $c_n = (-1)^k$ olduğunu, diğer $n$ için $c_n = 0$ olduğunu çıkarın.
3. Franklin involüsyonu bu bölüntüleri yine bu bölüntülere götürmez. Parçaları farklı ve hepsi en az 2 olan bölüntülerden, $\varphi$'nin 1'e eşit bir parçası olan bir bölüntüye gönderdiklerini bulun.
:::

::: exercise exr:ptid-wright-proof {level=4 source=wright1965}
Wright'ın makalesi @lem:ptid-wright eşlemesini bir sayfada verir [@wright1965].

1. @lem:ptid-wright ispatındaki ters dönüşümün doğru büyüklükte $A$ ve $B$ kümeleri verdiğini ve iki dönüşümün birbirini geri aldığını ispatlayın.
2. $k = 0$ için $(A, B)$ ikilisinin Frobenius gösteriminin satır ikilisi olduğunu gösterin. $d$ Durfee karesinin kenarı ve $i \le d$ olsun. $B_i$'nin $(i, i)$ hücresinin kendi satırında sağındaki hücre sayısı, $A_i - 1$'in de sütununda altındaki hücre sayısı olduğunu gösterin.
3. @eq:ptid-triple-wright özdeşliğinin iki tarafını $x = -1$ için kontrol edin.
:::

::: exercise exr:ptid-sudler {level=4 source=sudler1966}
Sudler, bölüntüleri sayarak üçlü çarpım için iki ispat daha verdi [@sudler1966].

1. $\prod_{n \ge 1} (1 + x q^{2n-1})(1 + x^{-1} q^{2n-1})$ çarpımını tek sayılardan oluşan $(A, B)$ küme ikilileri üzerinden bir toplam olarak açın ve her ikilinin ağırlığını bulun.
2. @eq:ptid-triple-product özdeşliğini doğrudan ispatlayın. $|A| - |B| = k$ olan ikililerden, $\Sigma A + \Sigma B = |\mu| + k^2$ olacak biçimde bütün parçaları çift sayı olan $\mu$ bölüntülerine bir eşleme bulun.
3. Eşlemenizi Sudler'in eşlemelerinden biriyle karşılaştırın.
:::

::: exercise exr:ptid-rogers {level=4 compute=true source=rogers1893}
Rogers, @thm:ptid-rogers-ramanujan özdeşliklerini 1893'te ispatladı [@rogers1893]. $F(x) = \sum_{k \ge 0} x^k q^{k^2} / (q)_k$ olsun; böylece sol taraflar $F(1)$ ve $F(q)$ olur.

1. $F(x) - F(xq) = x q F(x q^2)$ olduğunu ispatlayın.
2. Buradan $F(1) - F(q) = q F(q^2)$ sonucunu çıkarın ve bunu parçaları arasındaki fark en az 2 olan bölüntüler üzerine bir önerme olarak okuyun.
3. `examples/D2/partitions` içindeki `RogersRamanujan` programını $N = 200$ ile çalıştırın ve kontrolü 64 bitlik tam sayılarla $N = 500$'e genişletin. Yeterli oluyorlar mı?
:::

::: exercise exr:ptid-macmahon-mod-six {level=4 compute=true source=pak2006}
1. $n$'nin hiçbir parçası tek bir kez geçmeyen bölüntülerinin sayısının, $n$'nin parçaları 6 modülünde $\pm 1$'e denk olmayan bölüntülerinin sayısına eşit olduğunu ispatlayın.
2. Madde 1'i $n \le 30$ için makineyle kontrol edin.
3. İki sınıf arasında bir eşleme bulun. Pak'ın derlemesi [@pak2006] bu türden pek çok eşlemeyi ve arkasındaki yöntemleri anlatır.
:::
