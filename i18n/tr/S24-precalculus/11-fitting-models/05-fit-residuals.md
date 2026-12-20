---
title: "Uyum ne kadar iyi?"
source: content/S24-precalculus/11-fitting-models/05-fit-residuals.md
source_hash: "5dc94bb0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Gerçek veriler hiçbir zaman tam olarak bir eğri üzerinde durmaz. Bir model seçtikten sonra modelin veriye ne kadar uyduğunu ve modeli verilerin dışında kullanıp kullanamayacağımızı sorarız.

## Artıklar

::: definition def:fit-residual (Artık)
$y = f(x)$ bir model ve $(x_i, y_i)$ verinin bir noktası olsun. Noktanın *artığı*, ölçülen değerden modelin değerinin çıkarılmasıyla bulunur:
$$ r_i = y_i - f(x_i). $$
:::

[[trend-line|Eğilim doğrusu]] için bu, S14'teki bir noktanın hatasıdır. Nokta modelin grafiğinin üstünde kalıyorsa artık pozitif, altında kalıyorsa negatiftir. $r_i$ artıklarının $x_i$ değerlerine karşı çizilmiş grafiğine artık grafiği denir. Bu grafik, modelin neyi kaçırdığını görülebilecek kadar büyük bir ölçekte gösterir.

İyi bir model küçük ve örüntüsüz artıklar bırakır: işaretleri karışıktır ve gürültüye benzerler. Artıklarda bir örüntü olması, modelin biçiminin yanlış olduğu anlamına gelir.

## Elle bir doğru

::: example ex:fit-line-stopping (Durma mesafelerinden geçen bir doğru)
@ex:fit-stopping örneğindeki durma mesafelerinde eğriyi fark etmediğimizi ve iki grup yöntemiyle (@prop:trd-groups) bir doğru uydurduğumuzu varsayın. Sol yarının ortalamalar noktası $\left(40, \frac{64}{3}\right)$, sağ yarının ortalamalar noktası $\left(100, \frac{244}{3}\right)$'tür. Bu iki noktadan geçen doğrunun eğimi $\frac{180/3}{60} = 1$'dir, yani doğru şudur:
$$ d = v - \tfrac{56}{3}. $$
Doğru, altı noktanın tamamının ortalamalar noktası olan $\left(70, \frac{154}{3}\right)$'ten geçer. Bu yüzden @prop:trd-means gereğince artıklarının toplamı 0'dır. Artıklar şunlardır:
$$ \tfrac{20}{3}, \quad -\tfrac{4}{3}, \quad -\tfrac{16}{3}, \quad -\tfrac{16}{3}, \quad -\tfrac{4}{3}, \quad \tfrac{20}{3}. $$
Bunlar küçük değildir ve belirgin bir biçimi vardır: uçlarda pozitif, ortada negatif.
:::

@fig:fit-residuals içindeki resim doğruyu ve artık grafiğini gösteriyor. Artıklardaki U biçimi, doğrunun kaçırdığı eğridir.

::: figure fig:fit-residuals {fig=s24-fit-residuals width=0.9}
(a) Durma mesafelerinden geçen iki grup doğrusu ve her noktadan doğruya çizilmiş düşey bir doğru parçası. (b) Artık grafiği. Artıklar bir U oluşturur, yani veriler doğrudan uzaklaşarak kıvrılır.
:::

U biçimi bir rastlantı değildir. Veriler bir parabol üzerinde olduğunda, her doğrunun artıkları da bir parabol üzerinde olur.

::: proposition prop:fit-u-shape (Bir parabole uydurulan doğru)
Veriler $a > 0$ olmak üzere $y = ax^2 + bx + c$ parabolü üzerinde olsun ve $y = mx + k$ herhangi bir doğru olsun. O zaman artıklar, $r(x) = ax^2 + (b - m)x + (c - k)$ ikinci dereceden fonksiyonunun değerleridir. Artıkların işareti tablo boyunca en fazla iki kez değişir. İki kez değişirse artıklar iki uçta pozitif, ortada negatiftir.
:::

::: proof
$x_i$ noktasındaki artık $ax_i^2 + bx_i + c - (mx_i + k) = r(x_i)$ olur. $r$ ikinci dereceden fonksiyonunun en fazla iki sıfırı vardır. Komşu iki sıfırın arasında ve sıfırların dışında $r$ işaretini korur, çünkü sürekli bir fonksiyondur. Dolayısıyla $x_i$ büyürken $r(x_i)$ değerinin işareti en fazla iki kez değişir. $a > 0$ olduğundan, yeterince sola ya da yeterince sağa giden her $x$ için $r(x)$ pozitiftir. Yani işaret iki kez değişiyorsa işaretler $+, -, +$ olur.
:::

Demek ki U biçiminde, ya da $a < 0$ iken ters U biçiminde bir artık grafiği şunu söyler: ikinci dereceden bir model deneyin, ya da üstel bir model. Verileri @sec:fit-ratios ya da @sec:fit-power-laws kısımlarındaki yolla yeniden çizin ve doğrulaşıp doğrulaşmadığına bakın.

## Logaritmik ölçekte artıklar

@ex:fit-cooling örneğindeki kahve için $\log(T - 20)$ grafiğinde artıkların büyüklüğü en fazla $0.003$'tür ve işaretleri karışıktır. Logaritmik ölçekte bir artığın kendine özgü bir anlamı vardır.

::: proposition prop:fit-log-residual (Logaritmik artık bir çarpandır)
Bir model $\log y \approx \ell(x)$ versin ve bir noktanın artığı $\rho = \log y_i - \ell(x_i)$ olsun. O zaman şu eşitlik vardır:
$$ y_i = 10^{\rho} \cdot 10^{\ell(x_i)}. $$
Yani ölçülen değer, modelin değerinin $10^{\rho}$ katıdır. $0.01$ artık, modelin yaklaşık yüzde $2.3$ üstünde bir değer demektir. $-0.01$ artık ise yaklaşık yüzde $2.3$ altında demektir.
:::

::: proof
Üs kuralları gereğince $y_i = 10^{\log y_i} = 10^{\ell(x_i) + \rho} = 10^{\rho} \cdot 10^{\ell(x_i)}$ olur. Ayrıca $10^{0.01} \approx 1.023$ ve $10^{-0.01} \approx 0.977$'dir.
:::

Yani yarı logaritmik ya da log-log çizimde eşit artıklar, eşit miktarları değil eşit yüzdeleri gösterir.

## Ekstrapolasyon

Bir modeli verilerin aralığı içinde kullanmaya interpolasyon denir. Aralığın dışında kullanmak ise ekstrapolasyondur ve risklidir. Veriler, kendi aralıklarının dışında ne olduğu hakkında hiçbir şey söylemez.

@ex:fit-census örneğindeki $P = 3.929 \cdot 1.346^n$ üstel modeli 1790 ile 1860 arasındaki nüfus sayımlarına yüzde 2 içinde uyar. Sonraki yıllar için şu değerleri verir:

| Yıl | 1870 | 1900 | 1950 | 2000 |
|---|---|---|---|---|
| Model, milyon olarak | 42.3 | 103.2 | 456 | 2015 |
| Nüfus sayımı, milyon olarak | 38.6 | 76.2 | 151.3 | 281.4 |

@fig:fit-extrapolate içindeki resim, modelin ve nüfus sayımlarının nasıl ayrıldığını gösteriyor. 1861 ile 1865 arasındaki İç Savaş büyümeyi yavaşlattı ve sonra doğum oranı düştü. On yılda yüzde 35'lik büyüme sürmedi.

::: figure fig:fit-extrapolate {fig=s24-fit-extrapolate width=0.85}
1790 ile 1860 arasındaki nüfus sayımlarına (dolu noktalar) uydurulan üstel model ve 1870 ile 1950 arasındaki nüfus sayımları (içi boş noktalar). Verilerin aralığının dışında model, sayımlardan koparak uzaklaşır.
:::

::: pitfall pit:fit-extrapolate (İyi bir uyum bir yasa değildir)
Verilerine iyi uyan bir model, verilerin dışında yine de başarısız olabilir. Ekstrapolasyon yapmadan önce modelin arkasında bir yasa olup olmadığını sorun. Nüfus sayımı modelinin arkasında bir yasa yoktu, yalnızca bir büyüme alışkanlığı vardı ve 40 yıl içinde başarısız oldu. Kepler'in $T = a^{3/2}$ yasası altı gezegenden bulundu, yine de Uranüs için $84.06$ yıl verir, ölçülen değer $84.01$'dir. Neptün için $164.9$ yıl verir, ölçülen değer $164.8$'dir. Newton bunu daha sonra kütle çekimiyle açıkladı. Verilerden bulunan bir yasa, yeni verilerde de işlemeyi sürdürdüğünde güveni hak eder.
:::

## En küçük kareler yöntemi

Bir doğruyu gözle uyduran iki kişi iki farklı doğru çizer. Anlaşmak için hangi doğrunun en iyi olduğunu söyleyen bir kurala ihtiyacımız var. Yaklaşık 1800'den beri kullanılan kural, artıkların karelerinin toplamını,
$$ S = r_1^2 + r_2^2 + \dots + r_n^2, $$
mümkün olduğunca küçük yapmaktır. Adrien-Marie Legendre bu en küçük kareler yöntemini 1805'te yayımladı [@legendre1805]. Carl Friedrich Gauss da 1809'da gezegenlerin yörüngeleri üzerine bir kitapta yayımladı [@gauss1809]. Kareler her artığı pozitif sayar ve büyük sapmaları küçüklerden daha çok cezalandırır. En basit durum bile yöntemin nasıl işlediğini gösterir.

::: proposition prop:fit-mean-best (Aritmetik ortalama en iyi sabittir)
$y_1, \dots, y_n$ sayılarının [[mean|aritmetik ortalaması]] $q$ olsun. Bir $c$ sayısı için şu toplamı alın:
$$ S(c) = (y_1 - c)^2 + (y_2 - c)^2 + \dots + (y_n - c)^2. $$
O zaman $S(c) = S(q) + n(q - c)^2$ olur. Yani $S(c)$ en küçük değerini $c = q$ iken alır ve yalnızca orada alır.
:::

::: proof
$y_i - c = (y_i - q) + (q - c)$ yazın. Kare alınca şu bulunur:
$$ (y_i - c)^2 = (y_i - q)^2 + 2(q - c)(y_i - q) + (q - c)^2. $$
Bunları $i = 1, \dots, n$ üzerinden toplayın. İlk terimler $S(q)$'yu, son terimler $n(q - c)^2$'yi verir. Ortadaki terimler $2(q - c)\left((y_1 + \dots + y_n) - nq\right) = 0$ verir, çünkü $y_1 + \dots + y_n = nq$'dur. Böylece $S(c) = S(q) + n(q - c)^2$ olur. Son terim en az 0'dır ve yalnızca $c = q$ iken 0'dır.
:::

::: corollary cor:fit-through-mean (En iyi doğru ortalamalar noktasından geçer)
$(x_1, y_1), \dots, (x_n, y_n)$ noktalarının ortalamalar noktası $(p, q)$ olsun ve bir $m$ eğimi sabitleyin. Bu eğimli $y = mx + k$ doğruları arasında artıkların kareleri toplamı, $(p, q)$ noktasından geçen doğru için en küçüktür.
:::

::: proof
Doğrunun artıkları, $z_i = y_i - mx_i$ olmak üzere $z_i - k$ sayılarıdır. $z_i$ sayılarının aritmetik ortalaması $q - mp$'dir. @prop:fit-mean-best gereğince $z_i - k$ sayılarının kareleri toplamı $k = q - mp$ iken en küçüktür, yani $q = mp + k$ iken ve doğru $(p, q)$ noktasından geçerken.
:::

Demek ki en iyi doğru, iki grup doğrusu gibi ortalamalar noktasından geçer. Geriye eğimi seçmek kalır. İstatistik kitapları eğimi aynı türden bir cebirle bulur. Durma mesafeleri için en iyi eğim, iki grup doğrusunda olduğu gibi 1'dir ve en iyi doğru bile bir U bırakır.

::: check chk:fit-residuals
1. Model $y = 2x + 1$ ve veriler $(1, 3.4)$, $(2, 4.8)$ ve $(3, 7.3)$'tür. Artıkları bulun.
2. Bir doğrunun artıklarının $x$ sırasına göre işaretleri $+, +, -, -, -, +, +$'dır. Bu size ne söylüyor ve bundan sonra ne denerdiniz?
3. Yarı logaritmik bir çizimde bir noktanın artığı $-0.02$'dir. Ölçülen değer modelden yaklaşık yüzde kaç eksiktir?
4. $(2 - c)^2 + (5 - c)^2 + (8 - c)^2 + (9 - c)^2$ ifadesini en küçük yapan $c$ sayısını ve en küçük değeri bulun.
:::
