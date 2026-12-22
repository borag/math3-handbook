---
title: Ortak kütle fonksiyonları, ortak yoğunluklar ve marjinaller
source: content/P1-probability/07-joint-distributions/02-jd-joint-densities.md
source_hash: "1cd018c9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Hilesiz bir madenî parayı üç kez atın. $X$ ilk iki atıştaki tura sayısı, $Y$ de üç atıştaki toplam tura sayısı olsun. 8 dizinin her birinin olasılığı $\frac18$'dir. $(X, Y)$ ikilisi yalnızca altı değer alır ve her birinin olasılığını bir tabloda listeleyebiliriz.

## Ortak olasılık kütle fonksiyonları

::: definition def:jd-joint-pmf (Ortak olasılık kütle fonksiyonu)
Bir $(X, Y)$ rastgele vektörü, değerlerini sayılabilir bir $S \subseteq \mathbb{R}^2$ kümesinden alıyorsa kesiklidir. Bu vektörün **ortak olasılık kütle fonksiyonu** (joint probability mass function), kısaca ortak pmf, şöyle tanımlanır:
$$ p_{X,Y}(x, y) = \mathbb{P}(X = x, \ Y = y) , \qquad (x, y) \in \mathbb{R}^2 . $$
:::

::: lean def:jd-joint-pmf
:::

İkili, ancak ve ancak $X$ ve $Y$ kesikli olduğunda kesiklidir: $X$ değerlerini $S_1$ kümesinden, $Y$ ise $S_2$ kümesinden alıyorsa $(X, Y)$ değerlerini sayılabilir $S_1 \times S_2$ kümesinden alır. Ortak pmf en az 0'dır, $S$'nin dışında 0'dır ve değerlerinin toplamı sayılabilir toplamsallık gereği 1'dir. Düzlemin bir $B$ kümesi için şu eşitlik geçerlidir:
$$ \mathbb{P}\big((X, Y) \in B\big) = \sum_{(x, y) \in B \cap S} p_{X,Y}(x, y) . $$

Para örneğinde üçüncü atış yazı olduğunda $X = Y$, tura olduğunda $Y = X + 1$ olur. Dolayısıyla $p_{X,Y}(x, x) = p_{X,Y}(x, x + 1) = \frac12 \, \mathbb{P}(X = x)$ ve bu değer $x = 0, 1, 2$ için $\frac18$, $\frac28$, $\frac18$'dir. @fig:jd-joint-pmf-table içindeki resim tabloyu gösteriyor.

::: figure fig:jd-joint-pmf-table {fig=p1-joint-pmf-table width=0.8}
Üç atıştan ilk ikisindeki tura sayısı $X$ ile üç atıştaki tura sayısı $Y$'nin ortak pmf'si, $\frac18$ birimiyle. Her satırın toplamı $X$'in olasılığını (sağ kenar), her sütunun toplamı $Y$'nin olasılığını (alt kenar) verir. Boş hücrelerin olasılığı 0'dır.
:::

## Marjinaller

::: definition def:marginal (Marjinal dağılım)
$(X, Y)$ bir rastgele vektör olsun. $X$'in dağılımı ve $Y$'nin dağılımı, $(X, Y)$'nin **marjinal dağılım**larıdır (marginal distributions), kısaca marjinallerdir. Aynı biçimde $(X_1, \ldots, X_n)$'nin marjinalleri, $X_i$ koordinatlarının dağılımlarıdır.
:::

::: lean def:marginal
:::

::: proposition prop:jd-marginal-pmf (Marjinal pmf'ler)
$(X, Y)$ kesikli olsun ve değerlerini $S_1 \times S_2$ kümesinden alsın. O zaman şu eşitlikler geçerlidir:
$$ p_X(x) = \sum_{y \in S_2} p_{X,Y}(x, y) , \qquad p_Y(y) = \sum_{x \in S_1} p_{X,Y}(x, y) . $$
:::

::: proof
$\{X = x\}$ olayı, $y \in S_2$ için sayılabilir çoklukta $\{X = x, Y = y\}$ olaylarının ayrık birleşimidir, çünkü $Y$, $S_2$'den tek bir değer alır. Sayılabilir toplamsallık birinci formülü verir. İkincisi, rollerin yer değiştirmesiyle aynı biçimde elde edilir.
:::

::: lean prop:jd-marginal-pmf
:::

Para örneğinde $p_X = (\frac14, \frac12, \frac14)$ ($\{0, 1, 2\}$ üzerinde) ve $p_Y = (\frac18, \frac38, \frac38, \frac18)$ ($\{0, 1, 2, 3\}$ üzerinde). Bunlar, Bölüm 5'teki $\operatorname{Bin}(2, \frac12)$ ve $\operatorname{Bin}(3, \frac12)$ dağılımlarıdır.

## Ortak yoğunluklar

@sec:jd-random-vectors kısmındaki ok gibi düzlemin bir bölgesindeki bir nokta için tablo işe yaramaz: her bir noktanın olasılığı 0'dır. Tek değişkende olduğu gibi bir yoğunluk kullanırız, bu kez iki değişkenli bir fonksiyon, ve olasılıkları grafiğinin altındaki hacimler olarak hesaplarız.

Çift katlı integrallere ihtiyacımız var. Burada onların teorisini bilmeniz gerekmez. Yalnızca bir bölge üzerindeki integrali, art arda alınan iki tek katlı integral olarak hesaplamanız gerekir. İspatları N2'nin Bölüm 10'u verir. Düzlemdeki bir $f$ fonksiyonu, sonlu sayıda doğru ve sürekli fonksiyon grafikleri dışında sürekliyse parçalı süreklidir. Böyle bir $f \ge 0$ ve böyle eğrilerle sınırlanan bir $B$ bölgesi için $\iint_B f(x, y) \, dx \, dy$ çift katlı integrali, $B$ üzerinde $f$'nin grafiğinin altındaki hacimdir. Onu hesaplamak için $x$'i sabit tutup $y$ üzerinden integral alın, sonra sonucun $x$ üzerinden integralini alın. Öbür sıra da aynı değeri verir. Bu, sınırsız $B$ için de geçerlidir ve $\infty$ değerine izin verilir. Bunu yalnızca $f \ge 0$ için ya da mutlak yakınsayan integraller için kullanırız.

::: definition def:joint-density (Ortak yoğunluk)
Bir $(X, Y)$ rastgele vektörünün **ortak yoğunluk**u (joint density), tüm $a < b$ ve $c < d$ için şu eşitliği sağlayan, parçalı sürekli bir $f : \mathbb{R}^2 \to [0, \infty)$ fonksiyonudur:
$$ \mathbb{P}(a < X \le b, \ c < Y \le d) = \int_a^b \!\! \int_c^d f(x, y) \, dy \, dx $$
$(X, Y)$'nin bir ortak yoğunluğunu $f_{X,Y}$ ile gösteririz. $(X_1, \ldots, X_n)$'nin ortak yoğunluğu, $\mathbb{R}^n$ içindeki kutularla aynı biçimde tanımlanır.
:::

::: lean def:joint-density
:::

Dikdörtgenlerden diğer bölgeleri elde ederiz. $B$, sonlu sayıda doğru ve grafikle sınırlanan bir bölge olsun. O zaman şu eşitlik geçerlidir:
$$ \mathbb{P}\big((X, Y) \in B\big) = \iint_B f_{X,Y}(x, y) \, dx \, dy . $$
Her iki taraf da dikdörtgenler üzerinde aynı değeri alan olasılıklardır ve N6 bunların bütün Borel kümelerinde aynı olduğunu ispatlar. Özellikle $F_{X,Y}(x, y) = \int_{-\infty}^x \int_{-\infty}^y f$ olur, $f$'nin altındaki toplam hacim 1'dir ve $f$'nin sürekli olduğu bir noktada $\partial^2 F_{X,Y} / \partial x \, \partial y = f$. @fig:jd-joint-density-surface içindeki resim bir ortak yoğunluğu yüzey olarak gösteriyor.

::: figure fig:jd-joint-density-surface {fig=p1-joint-density-surface width=0.85}
Bir okun iki koordinatının $f(x, y) = \frac{1}{2\pi} e^{-(x^2 + y^2)/2}$ ortak yoğunluğu, $[-3, 3]^2$ karesi üzerinde. Koyu $(0, 1]^2$ karesinin üzerindeki hacim, okun oraya düşme olasılığıdır: Bölüm 6'daki standart normal yoğunluk $\varphi$ ile $\big(\int_0^1 \varphi\big)^2 \approx 0.3413^2 \approx 0.117$.
:::

::: proposition prop:jd-marginal-density (Marjinal yoğunluklar)
$(X, Y)$'nin ortak yoğunluğu $f$ olsun. O zaman $X$ ve $Y$'nin yoğunlukları vardır; integrallerin parçalı sürekli fonksiyon olduğu her noktada $X$ ve $Y$'nin yoğunlukları şunlardır:
$$ f_X(x) = \int_{-\infty}^{\infty} f(x, y) \, dy , \qquad f_Y(y) = \int_{-\infty}^{\infty} f(x, y) \, dx $$
:::

::: proof
$\{X \le x\}$ olayı, $B = (-\infty, x] \times \mathbb{R}$ yarı düzlemi için $\{(X, Y) \in B\}$ olayıdır. $B$ üzerindeki hacmi, $y$ üzerindeki integral içte olacak şekilde bir ardışık integral olarak hesaplayın:
$$ F_X(x) = \iint_B f = \int_{-\infty}^{x} \Big( \int_{-\infty}^{\infty} f(u, y) \, dy \Big) du = \int_{-\infty}^{x} f_X(u) \, du . $$
Bu, yoğunluğun tanımıdır (@def:density). $Y$ için ispat, $x$ üzerindeki integral içte olacak şekilde aynıdır.
:::

::: lean prop:jd-marginal-density
:::

::: example ex:jd-x-plus-y (Kare üzerinde bir yoğunluk)
$(X, Y)$'nin ortak yoğunluğu, $[0, 1]^2$ birim karesi üzerinde $f(x, y) = x + y$, dışında 0 olsun. Toplam hacim $\int_0^1 \int_0^1 (x + y) \, dy \, dx = \int_0^1 (x + \frac12) \, dx = 1$ olduğundan $f$ bir yoğunluktur. İç integral marjinaldir: $[0, 1]$ üzerinde $f_X(x) = x + \frac12$ ve simetriden $f_Y(y) = y + \frac12$. $X + Y \le 1$ olasılığı, $x + y = 1$ doğrusunun altındaki üçgenin üzerindeki hacimdir:
$$ \mathbb{P}(X + Y \le 1) = \int_0^1 \int_0^{1-x} (x + y) \, dy \, dx = \int_0^1 \Big( x(1 - x) + \frac{(1 - x)^2}{2} \Big) dx = \int_0^1 \frac{1 - x^2}{2} \, dx = \frac13 . $$
:::

::: example ex:jd-min-max-density (Çözümlü bir örnek: küçük ve büyük değer)
@ex:jd-min-max-cdf içinde, $X$ ve $Y$ karenin düzgün seçilmiş bir noktasının küçük ve büyük koordinatı olmak üzere, $0 \le x \le y \le 1$ için $F_{X,Y}(x, y) = 2xy - x^2$ bulmuştuk. Orada $\partial^2 F / \partial x \, \partial y = 2$. $x > y$ olduğunda $F = y^2$ fonksiyonu $x$'e bağlı değildir, bu yüzden karışık türev 0'dır. Bu, şu ortak yoğunluğu düşündürür:
$$ f_{X,Y}(x, y) = 2 \quad \text{şu durumda: } 0 \le x \le y \le 1 , \qquad 0 \text{ aksi hâlde} . $$
Tanımı bir çeyrek düzlemde kontrol ederiz: $0 \le x \le y \le 1$ için $\int_0^x \int_u^y 2 \, dv \, du = \int_0^x 2(y - u) \, du = 2xy - x^2$, istenildiği gibi, ve @thm:jd-joint-cdf-properties içindeki dikdörtgen formülü dikdörtgenleri verir. Marjinaller şunlardır:
$$ f_X(x) = \int_x^1 2 \, dy = 2(1 - x) , \qquad f_Y(y) = \int_0^y 2 \, dx = 2y , \qquad 0 \le x, y \le 1 . $$
Yani küçük değer 0'a, büyük değer 1'e yakın olma eğilimindedir. @fig:jd-marginal-projection içindeki resim üçgeni ve iki marjinali gösteriyor.
:::

::: figure fig:jd-marginal-projection {fig=p1-marginal-projection width=0.8}
İki bağımsız düzgün sayının küçük değeri $X$ ve büyük değeri $Y$. Ortak yoğunluk, taralı üçgen üzerinde 2'dir ve noktalar 300 simüle edilmiş çifttir. Üçgenin altında $f_X(x) = 2(1 - x)$ marjinal yoğunluğu, solda dik açıyla döndürülmüş olarak $f_Y(y) = 2y$ marjinal yoğunluğu vardır.
:::

Örnek olmayan bir durum: $X$, $[0, 1]$ üzerinde düzgün olsun ve $Y = X$ olsun. $X$ ve $Y$'nin her birinin yoğunluğu vardır ama ikilinin ortak yoğunluğu yoktur. Bütün olasılık $\{y = x\}$ köşegeni üzerindedir, yani $D$ köşegeni için $\mathbb{P}((X, Y) \in D) = 1$. Bir ortak yoğunluk $f$ olsaydı, karenin içindeki ince bir $D_\varepsilon = \{|y - x| \le \varepsilon\}$ şeridinin olasılığı $\iint_{D_\varepsilon} f$ olurdu ve bu, $\varepsilon \to 0$ iken 0'a yakınsar. Oysa şerit $D$'yi içerir, dolayısıyla olasılığı 1'dir.

## İki değişkenli fonksiyonların beklenen değerleri

Tek değişkende bilinçsiz istatistikçi kuralı (@thm:lotus), $\mathbb{E}[g(X)]$ değerini $X$'in dağılımından hesaplar. Aynısı bir ikili için de geçerlidir.

::: theorem thm:jd-lotus (İki değişkenli bir fonksiyonun beklenen değeri)
$(X, Y)$ bir rastgele vektör ve $g : \mathbb{R}^2 \to \mathbb{R}$, $g(X, Y)$'nin bir rastgele değişken olduğu bir fonksiyon olsun.

1. $(X, Y)$ kesikliyse ve değerlerini $S$'den alıyorsa, $g(X, Y)$ ancak ve ancak $\sum_{(x, y) \in S} |g(x, y)| \, p_{X,Y}(x, y) < \infty$ olduğunda integrallenebilirdir ve o zaman $\mathbb{E}[g(X, Y)] = \sum_{(x, y) \in S} g(x, y) \, p_{X,Y}(x, y)$.
2. $(X, Y)$'nin ortak yoğunluğu $f$ ise ve $g$ parçalı sürekliyse, $g(X, Y)$ ancak ve ancak $\iint |g| f < \infty$ olduğunda integrallenebilirdir ve o zaman şu eşitlik geçerlidir:
$$ \mathbb{E}[g(X, Y)] = \iint_{\mathbb{R}^2} g(x, y) \, f(x, y) \, dx \, dy . $$
:::

::: proof
Madde 1'in ispatı, @thm:lotus teoreminin 1. maddesinin ispatıyla kelimesi kelimesine aynıdır: $S$'nin $(x, y)$ noktalarını $g$'nin değerine göre gruplayın. Madde 2 N6'da ispatlanır. Sonlu sayıda $v_k$ değeri alan ve $B_k$ bölgelerinde sabit olan bir $g$ için bu, $\mathbb{P}(g(X, Y) = v_k) = \iint_{B_k} f$ eşitliğinden çıkar.
:::

::: lean thm:jd-lotus
:::

Örneğin @ex:jd-x-plus-y içindeki $x + y$ yoğunluğu için $\mathbb{E}[XY] = \int_0^1 \int_0^1 xy(x + y) \, dy \, dx = 2 \int_0^1 \int_0^1 x^2 y \, dy \, dx = \frac13$.

::: pitfall pit:jd-no-joint-density (İki yoğunluk bir ortak yoğunluk vermez)
$X$ ve $Y$'nin her birinin yoğunluğu varsa da $(X, Y)$ ikilisinin ortak yoğunluğu olmayabilir; $Y = X$ örneği bunu gösterir. Ayrıca bir ortak yoğunluğun integrali, bir doğru üzerinde değil, düzlem üzerinde 1 olmalıdır. İntegral almadan önce, kullandığınız formülün ikilinin ortak yoğunluğu olduğunu kontrol edin ve 0 olmadığı bölgeyi bulun.
:::

::: check chk:jd-joint-densities
1. Para örneğinde tablodan $\mathbb{P}(X = Y)$ ve $\mathbb{P}(Y - X = 1)$ değerlerini bulun.
2. $[0, 1] \times [0, 2]$ üzerinde $f(x, y) = c\,xy$, dışında 0 olsun. $c$ değerini ve marjinal yoğunlukları bulun.
3. @ex:jd-min-max-density içindeki küçük ve büyük değer için $\mathbb{P}(Y > 2X)$ değerini bulun.
4. İki hilesiz zar için $\mathbb{E}[\max(X, Y)]$ değerini bulmak için @thm:jd-lotus teoremini kullanın.
:::
