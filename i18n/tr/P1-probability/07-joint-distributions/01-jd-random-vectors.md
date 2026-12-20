---
title: Rastgele vektörler ve ortak dağılım fonksiyonları
source: content/P1-probability/07-joint-distributions/01-jd-random-vectors.md
source_hash: "755a59d4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir ok tahtaya saplanır. $X$ okun merkezden ölçülen yatay koordinatı, $Y$ de dikey koordinatı olsun. “Ok, yarıçapı $r$ olan tam ortadaki daireye isabet ediyor mu?” sorusu $\{X^2 + Y^2 \le r^2\}$ olayıdır. Bunu cevaplamak için $X$'in dağılımı ve $Y$'nin dağılımı yetmez. $(X, Y)$ ikilisi için düzlemin her bölgesinin ne kadar olası olduğunu bilmemiz gerekir. Bu kısım ikiliyi tek bir nesne yapar ve ona tek bir dağılım verir.

## Rastgele vektörler

::: definition def:random-vector (Rastgele vektör)
$X_1, \ldots, X_n$, tek bir $(\Omega, \mathcal{F}, \mathbb{P})$ olasılık uzayı üzerinde tanımlı rastgele değişkenler olsun. $\Omega$'dan $\mathbb{R}^n$'ye giden şu dönüşüme **rastgele vektör** (random vector) denir:
$$ \omega \mapsto \big(X_1(\omega), \ldots, X_n(\omega)\big) $$
Onu $(X_1, \ldots, X_n)$ diye yazarız. $n = 2$ için $(X, Y)$ yazarız ve rastgele ikiliden söz ederiz.
:::

Başka örnekler, iki zarın üzerindeki sayılar ya da bir kişinin boyu ve kilosudur. Değişkenler tek bir olasılık uzayında yer almalıdır, böylece her $\omega$ sonucu $\mathbb{R}^n$'de bir nokta verir.

Bir rastgele değişkenle ilgili olaylar, doğrunun Borel kümeleri $B$ için $\{X \in B\}$ kümeleridir. Bir ikili için düzlemin Borel kümelerine ihtiyacımız vardır. $(a, b] \times (c, d]$ dikdörtgenleri aralıkların işini görür: düzlemin Borel kümelerinin $\mathcal{B}(\mathbb{R}^2)$ σ-cebiri, bütün dikdörtgenleri içeren ve $\mathbb{R}^2$'nin alt kümelerinden oluşan en küçük σ-cebirdir. Düzlemin her açık kümesi, köşeleri rasyonel olan dikdörtgenlerin sayılabilir birleşimidir. Bu yüzden açık kümeler, kapalı kümeler, daireler, üçgenler ve yarı düzlemler Borel kümeleridir. Aynı kuruluş kutularla yapılırsa $\mathcal{B}(\mathbb{R}^n)$ elde edilir.

::: proposition prop:jd-vector-events (Rastgele vektörün olayları)
$(X, Y)$ bir rastgele vektör ve $B \subseteq \mathbb{R}^2$ bir Borel kümesi olsun. O zaman $\{(X, Y) \in B\}$ bir olaydır. Şu fonksiyon $(\mathbb{R}^2, \mathcal{B}(\mathbb{R}^2))$ üzerinde bir olasılık ölçüsüdür; bu ölçü $X$ ve $Y$'nin ortak dağılımıdır:
$$ \mu_{X,Y}(B) = \mathbb{P}\big((X, Y) \in B\big) , \qquad B \in \mathcal{B}(\mathbb{R}^2) , $$
:::

::: proof
$\mathcal{G}$, $\{(X, Y) \in B\}$ kümesinin bir olay olduğu $B \subseteq \mathbb{R}^2$ kümelerinin ailesi olsun. Bir tümleyenin [[preimage]]sü, ters görüntünün tümleyenidir. Sayılabilir bir birleşimin ters görüntüsü de ters görüntülerin birleşimidir. Böylece $\mathcal{G}$ bir σ-cebirdir. Bir dikdörtgen için şu eşitlik geçerlidir:
$$ \{(X, Y) \in (a, b] \times (c, d]\} = \{a < X \le b\} \cap \{c < Y \le d\} , $$
Bu, iki olayın kesişimidir, dolayısıyla $\mathcal{G}$ bütün dikdörtgenleri içerir. $\mathcal{B}(\mathbb{R}^2)$ bu özelliğe sahip en küçük σ-cebir olduğundan $\mathcal{B}(\mathbb{R}^2) \subseteq \mathcal{G}$ olur. $\mu_{X,Y}$ fonksiyonu bir olasılıktır: $\mu_{X,Y}(\mathbb{R}^2) = \mathbb{P}(\Omega) = 1$ ve ayrık kümelerin ters görüntüleri ayrıktır, bu yüzden sayılabilir toplamsallık $\mathbb{P}$'den $\mu_{X,Y}$'ye geçer.
:::

::: lean prop:jd-vector-events
:::

Bir sonuç: $g : \mathbb{R}^2 \to \mathbb{R}$ sürekliyse $g(X, Y)$ bir rastgele değişkendir. Gerçekten de $\{g(X, Y) \le t\} = \{(X, Y) \in g^{-1}((-\infty, t])\}$ ve $g^{-1}((-\infty, t])$ düzlemin kapalı bir kümesidir. Böylece $X + Y$, $XY$, $X^2 + Y^2$ ve $\max(X, Y)$ rastgele değişkendir ve ok sorusunun bir cevabı vardır: $\mathbb{P}(X^2 + Y^2 \le r^2) = \mu_{X,Y}(\text{yarıçapı } r \text{ olan daire})$.

## Ortak dağılım fonksiyonu

Tek bir değişken için $(-\infty, x]$ yarı doğrularının olasılıkları bütün dağılımı belirler. Bir ikili için $(-\infty, x] \times (-\infty, y]$ bölgeleri aynı işi görür.

::: definition def:joint-cdf (Ortak dağılım fonksiyonu)
$(X, Y)$ rastgele vektörünün **ortak dağılım fonksiyonu** (joint distribution function), şöyle tanımlanan $F_{X,Y} : \mathbb{R}^2 \to [0, 1]$ fonksiyonudur:
$$ F_{X,Y}(x, y) = \mathbb{P}(X \le x, \ Y \le y) . $$
$(X_1, \ldots, X_n)$ rastgele vektörü için bu fonksiyon $F(x_1, \ldots, x_n) = \mathbb{P}(X_1 \le x_1, \ldots, X_n \le x_n)$ olur.
:::

::: example ex:jd-two-dice-cdf (İki zar)
Kırmızı bir zarı ve mavi bir zarı atın. $X$ ve $Y$ bu zarların sayıları olsun. 36 sonuç eşit olasılıklıdır. $1 \le i, j \le 6$ tam sayıları için $\{X \le i, Y \le j\}$ olayının $ij$ sonucu vardır, yani $F_{X,Y}(i, j) = ij / 36$. Tam sayıların arasında fonksiyon sabittir: $F_{X,Y}(2.5, 4) = F_{X,Y}(2, 4) = \frac{8}{36}$. Koordinatlardan biri 1'in altındaysa fonksiyon 0'dır ve $F_{X,Y}(x, 7) = F_{X,Y}(x, 6)$, $X$'in dağılım fonksiyonudur.
:::

::: theorem thm:jd-joint-cdf-properties (Ortak dağılım fonksiyonunun özellikleri)
$F = F_{X,Y}$ olsun. O zaman:

1. $a < b$ ve $c < d$ için $\mathbb{P}(a < X \le b, \ c < Y \le d) = F(b, d) - F(a, d) - F(b, c) + F(a, c)$ olur ve bu sayı en az 0'dır;
2. $F$ her değişkende azalmayandır;
3. $F(x, y)$, $x \to -\infty$ iken (sabit $y$ için) ve $y \to -\infty$ iken (sabit $x$ için) 0'a yakınsar;
4. $y \to \infty$ iken $F(x, y) \to F_X(x)$ ve $x \to \infty$ iken $F(x, y) \to F_Y(y)$ olur;
5. $h, k \ge 0$ olmak üzere $h, k \to 0$ iken $F(x + h, y + k) \to F(x, y)$ olur.
:::

::: proof
1. $\{X \le b, Y \le d\}$ olayı üç olayın ayrık birleşimidir: $\{a < X \le b, c < Y \le d\}$, $\{X \le a, Y \le d\}$ ve $\{a < X \le b, Y \le c\}$. Aynı biçimde $\{X \le b, Y \le c\}$ olayı, $\{X \le a, Y \le c\}$ ile $\{a < X \le b, Y \le c\}$ olaylarının ayrık birleşimidir, yani son olayın olasılığı $F(b, c) - F(a, c)$ olur. Toplamsallık şu eşitliği verir:
$$ F(b, d) = \mathbb{P}(a < X \le b, c < Y \le d) + F(a, d) + F(b, c) - F(a, c) . $$
Bu, istenen formüldür ve bir olasılık en az 0'dır.

2. $x \le x'$ ise $\{X \le x, Y \le y\} \subseteq \{X \le x', Y \le y\}$ olur, yani $F(x, y) \le F(x', y)$. Aynısı $y$ için de geçerlidir.

Madde 3 ile 5 arası. Monotonluk nedeniyle $x = -n$, $y = n$ ya da $h = k = 1/n$ almak yeter. $\{X \le -n, Y \le y\}$ olayları boş kümeye azalır, $\{X \le x, Y \le n\}$ olayları $\{X \le x\}$ olayına artar ve $\{X \le x + 1/n, Y \le y + 1/n\}$ olayları $\{X \le x, Y \le y\}$ olayına azalır. Olasılığın sürekliliği (@thm:continuity-of-probability) limitleri verir.
:::

Madde 1, tek değişkenli duruma göre yenidir: her değişkende monotonluk yeterli değildir. $x + y \ge 0$ iken $F(x, y) = 1$, diğer durumlarda $F(x, y) = 0$ olsun. Bu $F$, her değişkende azalmayandır ve limitleri 0 ve 1'dir. Ama $(-1, 1] \times (-1, 1]$ karesi için madde 1 $F(1, 1) - F(-1, 1) - F(1, -1) + F(-1, -1) = 1 - 1 - 1 + 0 = -1$ verirdi. Demek ki bu $F$ hiçbir rastgele vektörün ortak dağılım fonksiyonu değildir.

Tek değişkende olduğu gibi, ortak dağılım fonksiyonu ortak dağılımı belirler. Dikdörtgenler kesişim altında kapalıdır ve $\mathcal{B}(\mathbb{R}^2)$'yi üretir, bu yüzden @thm:rv-uniqueness için kullandığımız ölçülerin tekliği burada da uygulanır. N6 bunu ispatlar.

::: theorem thm:jd-joint-cdf-determines (Ortak dağılım fonksiyonu ortak dağılımı belirler)
İki rastgele vektör $(X, Y)$ ve $(X', Y')$ aynı ortak dağılım fonksiyonuna sahipse, her Borel kümesi $B \subseteq \mathbb{R}^2$ için $\mathbb{P}((X, Y) \in B) = \mathbb{P}((X', Y') \in B)$ olur. (İspat N6'dadır.)
:::

## Çözümlü bir örnek

::: example ex:jd-min-max-cdf (Çözümlü bir örnek: iki noktanın küçüğü ve büyüğü)
Birim kare $[0, 1]^2$ içinde düzgün biçimde bir $(U, V)$ noktası seçin: karedeki her dikdörtgenin olasılığı alanıdır. Bu nokta, @thm:uniform-interval-exists arkasındaki N6 teoremiyle vardır. Böylece $s, t \in [0, 1]$ için $F_{U,V}(s, t) = st$ olur. $X = \min(U, V)$ ve $Y = \max(U, V)$ olsun. $F_{X,Y}$'yi bulalım.

$0 \le x \le y \le 1$ olsun. Büyük değer ancak ve ancak iki değer de $y$'den küçük ya da ona eşitse en çok $y$'dir, yani $\mathbb{P}(Y \le y) = y^2$. $\{X \le x, Y \le y\}$ olayı, $\{Y \le y\}$ olayından $\{X > x, Y \le y\} = \{x < U \le y, x < V \le y\}$ olayının çıkarılmasıdır. Bu olay, kenarı $y - x$ olan bir karedir. Dolayısıyla şu bulunur:
$$ F_{X,Y}(x, y) = y^2 - (y - x)^2 = 2xy - x^2 , \qquad 0 \le x \le y \le 1 . $$
$x > y$ ise $X \le Y \le y < x$ olur, yani $F_{X,Y}(x, y) = \mathbb{P}(Y \le y) = y^2$. @thm:jd-joint-cdf-properties teoreminin 4. maddesi iki dağılımı verir: $F_X(x) = F_{X,Y}(x, 1) = 2x - x^2$ ve $F_Y(y) = F_{X,Y}(1, y) = y^2$.
:::

::: pitfall pit:jd-marginals-not-enough ($X$'in ve $Y$'nin dağılımları ikilinin dağılımını belirlemez)
$X$, her biri $\frac12$ olasılıkla 0 ya da 1 olsun. Üç ikili alalım: $Y = X$; $Y = 1 - X$; ve $Y$ bağımsız bir adil madenî para atışı. Üçünde de $X$ ve $Y$ aynı dağılıma sahiptir. Ama $\mathbb{P}(X \le 0, Y \le 0)$ sırasıyla $\frac12$, $0$ ve $\frac14$'tür. Yani ortak dağılım, koordinatların iki dağılımından daha fazla bilgi taşır.
:::

::: check chk:jd-random-vectors
1. @ex:jd-two-dice-cdf içindeki iki zar için $F_{X,Y}(3.5, 2)$ değerini ve $\mathbb{P}(2 < X \le 4, \ 1 < Y \le 3)$ olasılığını @thm:jd-joint-cdf-properties teoreminin 1. maddesiyle bulun.
2. Hilesiz bir $X$ zarı için $Y = X$ olsun. $F_{X,Y}(x, y)$ fonksiyonunu $F_X$ ile ifade edin.
3. Bir rastgele vektör için $x, y \ge 0$ iken $F(x, y) = (1 - e^{-x})(1 - e^{-2y})$, diğer durumlarda 0 olsun. $F_X$, $F_Y$ ve $\mathbb{P}(X \le 1, Y > 1)$ değerlerini bulun.
:::
