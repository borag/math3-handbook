---
title: Bölüntüler, alt ve üst toplamlar
source: content/N1-calculus/10-riemann-integral/02-ri-darboux.md
source_hash: "2febd21a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım, @sec:ri-area içindeki basamaklı şekilleri kesin hâle getirir. Baştan sona $a < b$ ve $f$, $[a, b]$ üzerinde sınırlı bir fonksiyondur: öyle bir $B$ sayısı vardır ki her $x \in [a, b]$ için $|f(x)| \le B$ olur.

::: definition def:ri-partition (Bir aralığın bölüntüsü)
$[a, b]$ gibi bir **aralığın bölüntüsü** (partition of an interval), şu koşulu sağlayan noktalardan oluşan sonlu bir $P = \{x_0, x_1, \dots, x_n\}$ kümesidir:
$$ a = x_0 < x_1 < x_2 < \dots < x_n = b . $$
$k = 1, \dots, n$ için $[x_{k-1}, x_k]$ aralıkları $P$'nin parçalarıdır ve $\Delta x_k = x_k - x_{k-1}$, $k$-inci parçanın genişliğidir.
:::

::: lean def:ri-partition
:::

Genişlikler pozitiftir ve toplamları aralığın uzunluğuna eşittir: toplam teleskopik olduğu için $\Delta x_1 + \dots + \Delta x_n = b - a$ olur. Parçalar $[a, b]$ aralığını örter ve birbirine komşu iki parça tek bir uç noktayı paylaşır.

$f$ sınırlı olduğu için her parçada $\{f(x) : x_{k-1} \le x \le x_k\}$ değerler kümesi sınırlıdır. Tamlık özelliğiyle (@def:reals-supremum) bu kümenin bir infimumu ve bir supremumu vardır. Şöyle yazarız:
$$ m_k = \inf \{ f(x) : x \in [x_{k-1}, x_k] \} , \qquad M_k = \sup \{ f(x) : x \in [x_{k-1}, x_k] \} . $$
O zaman $-B \le m_k \le M_k \le B$ olur.

::: definition def:lower-sum (Alt toplam)
$f$ fonksiyonunun $P$ bölüntüsü için **alt toplam**ı (lower sum) şudur:
$$ L(f, P) = \sum_{k=1}^{n} m_k \, \Delta x_k . $$
:::

::: lean def:lower-sum
:::

::: definition def:upper-sum (Üst toplam)
$f$ fonksiyonunun $P$ bölüntüsü için **üst toplam**ı (upper sum) şudur:
$$ U(f, P) = \sum_{k=1}^{n} M_k \, \Delta x_k . $$
:::

::: lean def:upper-sum
:::

Pozitif bir fonksiyon için $m_k \Delta x_k$, $k$-inci parça üzerinde grafiğin altında kalan bir dikdörtgenin alanıdır. $M_k \Delta x_k$ ise parça üzerindeki bölgeyi içine alan bir dikdörtgenin alanıdır. @fig:ri-lower-upper-sums, bir bölüntü için iki basamaklı şekli de gösteriyor.

::: figure fig:ri-lower-upper-sums {fig=n1-lower-upper-sums width=1}
$f(x) = 1 + 1.6x - 1.05x^2 + 0.18x^3$ fonksiyonu, $[0, 4]$ aralığında ve $\{0, 0.7, 1.6, 2.3, 3.3, 4\}$ bölüntüsüyle. (a) Her dikdörtgenin yüksekliği $m_k$, yani $f$'nin kendi parçasındaki infimumudur ve dikdörtgenler $L(f, P) \approx 5.19$ alt toplamını verir. (b) Her dikdörtgenin yüksekliği $M_k$, yani supremumdur ve dikdörtgenler $U(f, P) \approx 6.65$ üst toplamını verir. $[x_1, x_2]$ üzerinde supremuma parçanın içinde ulaşılır, $[x_3, x_4]$ üzerinde ise infimuma parçanın içinde ulaşılır.
:::

::: example ex:ri-sums-parabola (Uç değerlerin içeride olduğu toplamlar)
$[-1, 2]$ üzerinde $f(x) = x^2$ ve $P = \{-1, 0, 1, 2\}$ olsun. $[-1, 0]$ üzerinde $x^2$ değerleri $[0, 1]$ aralığını doldurur, bu yüzden $m_1 = 0$ ve $M_1 = 1$ olur. $[0, 1]$ üzerinde yine $m_2 = 0$ ve $M_2 = 1$, $[1, 2]$ üzerinde ise $m_3 = 1$ ve $M_3 = 4$ olur. Bütün genişlikler 1 olduğu için şunu buluruz:
$$ L(f, P) = 0 + 0 + 1 = 1 , \qquad U(f, P) = 1 + 1 + 4 = 6 . $$
Beklediğimiz değer olan $\tfrac83 - (-\tfrac13) = 3$ bu ikisinin arasındadır. Parçalar kaba olduğu için iki toplam birbirinden uzaktır.
:::

Her $k$ için $m \le m_k \le M_k \le M$ olur. Burada $m$ ve $M$, $f$'nin bütün $[a, b]$ üzerindeki infimumu ve supremumudur. $\Delta x_k > 0$ ile çarpın ve toplayın:
$$ m(b - a) \le L(f, P) \le U(f, P) \le M(b - a) . $$ {#eq:ri-sum-bounds}
Demek ki sınırlı bir fonksiyonun alt toplamları ve üst toplamları, bütün bölüntüler için birlikte sınırlıdır.

## İnceltmeler

@ex:ri-sums-parabola içindeki toplamlar birbirinden uzaktır. Daha çok nokta onları birbirine yaklaştırmalıdır. Sonraki tanım ve lemma bunu kesin hâle getirir.

::: definition def:refinement (İnceltme)
$[a, b]$ aralığının bir $P'$ bölüntüsü, $P \subseteq P'$ olduğunda $P$ bölüntüsünün **inceltme**sidir (refinement): $P$'nin her noktası $P'$'nin de bir noktasıdır. Herhangi iki $P$ ve $Q$ bölüntüsü için $P \cup Q$ birleşimi ikisinin de bir inceltmesidir. Ona ortak inceltme deriz.
:::

::: lean def:refinement
:::

::: lemma lem:ri-refinement (İnceltme toplamları birbirine yaklaştırır)
$P'$, $P$ bölüntüsünün bir inceltmesi ise şu olur:
$$ L(f, P) \le L(f, P') \le U(f, P') \le U(f, P) . $$
:::

::: proof
Ortadaki eşitsizlik, $P'$ için @eq:ri-sum-bounds ifadesinin bir parçasıdır. Dıştaki ikisi için önce $P'$ bölüntüsünün $P$'den bir nokta fazla olduğunu varsayalım: $x_{k-1} < y < x_k$ olan bir $y$ noktası. $P$'nin $k$-inci dışındaki bütün parçaları $P'$'nin de parçalarıdır ve iki toplamda aynı terimleri verir. $P$'nin $k$-inci parçası, $P'$'nin $[x_{k-1}, y]$ ve $[y, x_k]$ olmak üzere iki parçası olur. $M'$ ve $M''$, $f$'nin bu iki parça üzerindeki supremumları olsun. İki parçanın her biri $[x_{k-1}, x_k]$ aralığının bir alt kümesidir ve bir alt kümenin supremumu kümenin supremumundan büyük olamaz, dolayısıyla $M' \le M_k$ ve $M'' \le M_k$ olur. Buradan şu elde edilir:
$$ M'(y - x_{k-1}) + M''(x_k - y) \le M_k (y - x_{k-1}) + M_k (x_k - y) = M_k \Delta x_k , $$
dolayısıyla $U(f, P') \le U(f, P)$ olur. İnfimumlar için aynı biçimde $m' \ge m_k$ ve $m'' \ge m_k$ olur ve $L(f, P') \ge L(f, P)$ bulunur.

Genel bir inceltme sonlu sayıda noktayı birer birer ekler. Her adım iki eşitsizliği de korur, bu yüzden eklenen noktaların sayısı üzerinden tümevarımla eşitsizlikler $P'$ için de geçerlidir.
:::

::: lean lem:ri-refinement
:::

@fig:ri-refinement ispatın bir adımını gösteriyor. $[1, 3]$ parçası üzerinde supremuma $1.5$ noktasında, infimuma ise 3 ucunda ulaşılır. Yeni $2.2$ noktası, parçanın değerlerin düşük olduğu kısmını ayırır ve sol kısımdaki alt dikdörtgeni yükseltir. Sağ kısımda ise üst dikdörtgeni alçaltır.

::: figure fig:ri-refinement {fig=n1-refinement width=1}
$f(x) = 0.8 + 0.9x - 0.3x^2$ fonksiyonu, $[0, 3]$ aralığında. Koyu dikdörtgenler alt toplamı oluşturur, açık dikdörtgenler ise üst toplama kadar uzanır. (a) $\{0, 1, 3\}$ bölüntüsü. (b) $\{0, 1, 2.2, 3\}$ inceltmesi; kesikli çizgiler $[1, 3]$ üzerindeki eski dikdörtgenleri gösterir. Üst toplam $0.1176$ azalır, alt toplam $0.6336$ artar.
:::

Lemma, bir bölüntüyü kendi inceltmeleriyle karşılaştırır. Sonraki lemma ise herhangi iki bölüntüyü karşılaştırır ve bir sonraki kısımdaki integral tanımının işlemesinin nedeni budur.

::: lemma lem:ri-lower-upper (Her alt toplam her üst toplamın altındadır)
$[a, b]$ aralığının herhangi iki $P$ ve $Q$ bölüntüsü için
$$ L(f, P) \le U(f, Q) . $$
:::

::: proof
$R = P \cup Q$ ortak inceltme olsun. Önce $P$ ve $R$ için, sonra $Q$ ve $R$ için @lem:ri-refinement uygulanırsa şu elde edilir:
$$ L(f, P) \le L(f, R) \le U(f, R) \le U(f, Q) . $$
:::

::: lean lem:ri-lower-upper
:::

Bu lemma tanımlardan açıkça görünmez. Pozitif bir fonksiyon için şunu söyler: iki basamaklı şekil $[a, b]$ aralığının birbirinden bağımsız kesimlerinden gelse bile, her iç basamaklı şeklin alanı her dış basamaklı şeklin alanından küçüktür. İspat, ikisinden de daha ince olan üçüncü bir basamaklı şekil üzerinden gider.

::: pitfall pit:ri-infimum-not-value
$m_k$ infimumunun parça üzerinde $f$'nin bir değeri olması gerekmez. $0 < x \le 1$ için $f(x) = x$ ve $f(0) = 1$ olsun. $[0, \tfrac12]$ üzerinde infimum 0'dır ve $f$ hiçbir zaman 0 değerini almaz. Alt toplamın tanımı minimumu değil infimumu kullanır, bu yüzden her sınırlı fonksiyon için işler. Sürekli bir fonksiyonda ise uç değer teoremi (@thm:extreme-value), $m_k$ ve $M_k$ değerlerini $f$'nin değerleri yapar.
:::

::: check chk:ri-darboux
1. $[0, 2]$ üzerinde $f(x) = 3 - x$ ve $P = \{0, \tfrac12, 2\}$ için $L(f, P)$ ve $U(f, P)$ değerlerini hesaplayın.
2. Birinci sorudaki bölüntüye 1 noktasını ekleyin ve @lem:ri-refinement içindeki eşitsizlikleri kontrol edin.
3. $P = \{0, \tfrac12, 1\}$ ve $Q = \{0, \tfrac13, 1\}$ için ortak inceltmeyi yazın.
:::
