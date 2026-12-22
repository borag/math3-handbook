---
title: Dağılım fonksiyonları
source: content/P1-probability/03-random-variables/03-rv-distribution-functions.md
source_hash: "8791e870"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir dağılım, bütün Borel kümeleri üzerinde tanımlı bir fonksiyondur ve Borel kümelerinin çoğunu betimlemek zordur. Tek bir gerçek değişkenli fonksiyonla çalışmak çok daha kolaydır: grafiğini çizebilir, onunla hesap yapabilir ve bir tabloda saklayabiliriz. Böyle tek bir fonksiyon bütün dağılımı taşıyabilir mi? $(-\infty, x]$ yarı doğrularını alın. Bunların olasılıkları $\mathbb{P}(X \le x)$, $x$'in tek bir fonksiyonunu oluşturur ve bu kısım, bu fonksiyonun bütün bilgiyi taşıdığını gösterir.

## Tanım ve üç örnek

::: definition def:distribution-function (Dağılım fonksiyonu)
Bir $X$ rastgele değişkeninin **dağılım fonksiyonu** (distribution function), şu eşitlikle verilen $F_X : \mathbb{R} \to [0, 1]$ fonksiyonudur:
$$ F_X(x) = \mathbb{P}(X \le x) = \mu_X\big((-\infty, x]\big) . $$
Birçok kitap buna birikimli dağılım fonksiyonu ya da cdf der. Yalnızca bir rastgele değişken söz konusu olduğunda $F_X$ yerine $F$ yazarız.
:::

::: lean def:distribution-function
:::

$X$, hilesiz bir madenî paranın üç kez atılışında gelen tura sayısı olsun. $x < 0$ için $\{X \le x\}$ olayı boştur, bu yüzden $F(x) = 0$. $0 \le x < 1$ için bu olay $\{X = 0\}$'dır, bu yüzden $F(x) = \frac18$. $1 \le x < 2$ için bu olay $\{X \le 1\}$'dir ve olasılığı $\frac18 + \frac38 = \frac48$'dir. Sonra $[2, 3)$ üzerinde $F(x) = \frac78$ ve $x \ge 3$ için $F(x) = 1$ olur. @fig:rv-cdf-discrete grafiği gösteriyor: $X$'in değerlerinde sıçrayan bir merdiven. Her sıçramanın büyüklüğü, o değerin olasılığıdır.

::: figure fig:rv-cdf-discrete {fig=p1-cdf-discrete width=0.8}
Üç atışta gelen tura sayısının dağılım fonksiyonu. 0, 1, 2 ve 3'te sırasıyla $\frac18$, $\frac38$, $\frac38$ ve $\frac18$ kadar sıçrar. Her sıçramada $F$'nin değeri alttaki (içi boş nokta) değil, üstteki (içi dolu nokta) değerdir.
:::

$[0, 1]$ aralığında düzgün seçilmiş bir $\omega$ noktası ve $X(\omega) = \omega$ için, $0 \le x \le 1$ olduğunda $F(x) = \mathbb{P}([0, x]) = x$ bulunur; solda $F = 0$, sağda $F = 1$'dir. Bir bekleme süresi için aynı $\omega$'yı $[0, 1)$ içinde alın ve $T(\omega) = -\ln(1 - \omega)$ olsun. $t \ge 0$ için $\{T \le t\}$ olayı $\{1 - \omega \ge e^{-t}\} = [0, 1 - e^{-t}]$'dir, bu yüzden şu eşitlikler geçerlidir:
$$ F_T(t) = 1 - e^{-t} \quad (t \ge 0), \qquad F_T(t) = 0 \quad (t < 0) . $$
@fig:rv-cdf-continuous iki grafiği gösteriyor. Tek başına hiçbir değerin olasılığı pozitif olmadığı için grafiklerde sıçrama yoktur. $T$'ye hızı 1 olan bir bekleme süresi diyoruz. Bölüm 6, bunun neden bir Geiger sayacının tıkırtısını beklemek gibi belleksiz bir bekleme süresini modellediğini açıklar.

::: figure fig:rv-cdf-continuous {fig=p1-cdf-continuous width=1.0}
Sıçraması olmayan iki dağılım fonksiyonu. (a) $[0, 1]$ içinde düzgün seçilmiş bir nokta: $[0, 1]$ üzerinde $F(x) = x$. (b) $t \ge 0$ için $F(t) = 1 - e^{-t}$ olan $T$ bekleme süresi; 1'e yaklaşır ama 1'e hiç ulaşmaz.
:::

Üçüncü örnek iki türü karıştırır. Bir trafik ışığı 1 dakika yeşil, 2 dakika kırmızı yanıyor ve siz 3 dakikalık döngü içinde düzgün dağılmış bir anda geliyorsunuz. Işık yeşilse bekleme süreniz $W = 0$ olur. Işık kırmızıysa yeşile dönmesini beklersiniz ve bekleme süresi $[0, 2]$ içinde düzgündür. Böylece $\mathbb{P}(W = 0) = \frac13$ olur ve $0 \le w \le 2$ için, ışık yeşilken ya da kırmızı evrenin bitmesine en çok $w$ dakika kalmışken en çok $w$ dakika beklersiniz:
$$ F_W(w) = \frac13 + \frac{w}{3} \qquad (0 \le w \le 2) . $$
@fig:rv-cdf-mixed, 0'da $\frac13$'lük bir sıçrama, sonra $w = 2$'de 1'e çıkan bir rampa gösteriyor.

::: figure fig:rv-cdf-mixed {fig=p1-cdf-mixed width=0.8}
1 dakika yeşil, 2 dakika kırmızı yanan bir trafik ışığındaki $W$ bekleme süresi. Dağılım fonksiyonu 0'da $\mathbb{P}(W = 0) = \frac13$ kadar sıçrar, sonra $w = 2$'de 1'e kadar bir doğru boyunca yükselir.
:::

## Bir dağılım fonksiyonunun özellikleri

Üç grafik de 0'dan 1'e yükselir ve her sıçramada değer üstteki basamaktadır. Bu özellikler her rastgele değişken için geçerlidir. Azalmayan bir $F$ fonksiyonunun her noktada soldan ve sağdan limitleri vardır (N1, Bölüm 5) ve $F(x-) = \lim_{y \uparrow x} F(y)$ yazarız.

::: theorem thm:cdf-properties (Bir dağılım fonksiyonunun özellikleri)
$F$, bir $X$ rastgele değişkeninin dağılım fonksiyonu olsun. O zaman:

1. $F$ azalmayandır: $x \le y$ ise $F(x) \le F(y)$;
2. $F$ sağdan süreklidir: her $x$ için $\lim_{y \downarrow x} F(y) = F(x)$;
3. $\lim_{x \to -\infty} F(x) = 0$ ve $\lim_{x \to +\infty} F(x) = 1$;
4. $F(x-) = \mathbb{P}(X < x)$, dolayısıyla $F$'nin $x$'teki sıçraması $F(x) - F(x-) = \mathbb{P}(X = x)$'tir.
:::

::: proof
1. $x \le y$ ise $\{X \le x\} \subseteq \{X \le y\}$ olur ve olasılığın monotonluğu (@thm:probability-properties) $F(x) \le F(y)$ verir.

2. $F$ azalmayan olduğu için sağdan limit vardır ve bu limit, $x + \frac1n$ dizisi boyunca alınan limite eşittir. $\{X \le x + \frac1n\}$ olayları $n$ büyüdükçe küçülür ve kesişimleri $\{X \le x\}$'tir: her $n$ için $x + \frac1n$'den büyük olmayan bir sayı $x$'ten büyük değildir. Yukarıdan süreklilik (@thm:continuity-of-probability) $F(x + \frac1n) \to F(x)$ verir.

3. $\{X \le -n\}$ olayları $\varnothing$'e doğru küçülür, çünkü her $X(\omega)$ gerçek sayısı büyük $n$ için $-n$'den büyüktür. Böylece $F(-n) \to \mathbb{P}(\varnothing) = 0$ olur ve $F$ azalmayan olduğu için $x \to -\infty$ iken $F(x) \to 0$ olur. Aynı biçimde $\{X \le n\}$ olayları $\Omega$'ya doğru büyür ve aşağıdan süreklilik $F(n) \to 1$ verir.

4. $\{X \le x - \frac1n\}$ olayları büyür ve birleşimleri $\{X < x\}$'tir. Aşağıdan süreklilik $F(x - \frac1n) \to \mathbb{P}(X < x)$ verir ve bu limit $F(x-)$'tir. O zaman $\mathbb{P}(X = x) = \mathbb{P}(X \le x) - \mathbb{P}(X < x) = F(x) - F(x-)$ olur.
:::

::: lean thm:cdf-properties
:::

Madde 4, $F$'nin ancak ve ancak $\mathbb{P}(X = x) = 0$ ise $x$'te sürekli olduğunu söyler. $T$ bekleme süresinin $F$'si süreklidir, bu yüzden her bir değerin olasılığı 0'dır; Bölüm 1'deki düzgün nokta gibi.

## Aralıkların olasılıkları

Dağılım fonksiyonu, farklar yoluyla ve @thm:cdf-properties ile her aralığın olasılığını verir. $a < b$ için:
$$ \mathbb{P}(a < X \le b) = F(b) - F(a), \qquad \mathbb{P}(X > a) = 1 - F(a), $$
$$ \mathbb{P}(a \le X \le b) = F(b) - F(a-), \qquad \mathbb{P}(a < X < b) = F(b-) - F(a), $$
$$ \mathbb{P}(a \le X < b) = F(b-) - F(a-) . $$
İlki geçerlidir, çünkü $\{X \le b\}$ olayı, $\{X \le a\}$ ve $\{a < X \le b\}$ olaylarının ayrık birleşimidir. Diğerleri madde 4 kullanılarak aynı biçimde çıkar. $F$ sürekli olduğunda, uçları $a$ ve $b$ olan dört aralığın hepsinin olasılığı $F(b) - F(a)$'dır.

::: example ex:rv-traffic-light (Çözümlü bir örnek: trafik ışığı)
@fig:rv-cdf-mixed içindeki $W$ beklemesi için, en çok bir dakika bekleme olasılığını, beklemenin olup en çok bir dakika sürme olasılığını ve 90 saniyeden fazla bekleme olasılığını bulun.

En çok bir dakika: $\mathbb{P}(W \le 1) = F(1) = \frac13 + \frac13 = \frac23$. Beklemek ama en çok bir dakika beklemek: $\mathbb{P}(0 < W \le 1) = F(1) - F(0) = \frac23 - \frac13 = \frac13$. 90 saniyeden fazla: $\mathbb{P}(W > 1.5) = 1 - F(1.5) = 1 - \frac{1 + 1.5}{3} = \frac16$. Sonuncuyu doğrudan kontrol edin: kırmızı evrenin ilk yarım dakikası içinde gelirsiniz, bu da 3 dakikalık bir döngüde 0.5 dakikalık bir zaman aralığıdır.
:::

## Bir dağılım fonksiyonu dağılımı belirler

$F_X$ fonksiyonu her aralığın olasılığını verir. Peki her $B$ Borel kümesi için $\mu_X(B)$'yi de verir mi? Evet. Önce ihtiyaç duyduğumuz ölçü teorisi teoremini belirtelim.

::: theorem thm:rv-uniqueness (Doğru üzerinde bir olasılığın tekliği)
$\mu$ ve $\nu$, $(\mathbb{R}, \mathcal{B}(\mathbb{R}))$ üzerinde olasılık ölçüleri olsun ve her $x \in \mathbb{R}$ için $\mu((-\infty, x]) = \nu((-\infty, x])$ olsun. O zaman her $B$ Borel kümesi için $\mu(B) = \nu(B)$ olur.
:::

::: lean thm:rv-uniqueness
:::

Bu teoremi burada ispatlamıyoruz. Teorem, ölçülerin tekliği üzerine genel bir sonuçtan çıkar, çünkü yarı doğrular kesişim altında kapalıdır ve $\mathcal{B}(\mathbb{R})$'yi üretir; N6 bunu tam olarak ispatlar. Bu, @thm:uniform-interval-exists teoreminin teklik yarısıyla aynı türden bir olgudur. Billingsley (1995) ispatı olasılık çerçevesinde verir [@billingsley1995].

::: theorem thm:cdf-determines-distribution (Bir dağılım fonksiyonu dağılımı belirler)
$X$ ve $Y$, belki farklı olasılık uzaylarında tanımlı, rastgele değişkenler olsun. Her $x \in \mathbb{R}$ için $F_X(x) = F_Y(x)$ ise $\mu_X = \mu_Y$ olur: yani her $B$ Borel kümesi için $\mathbb{P}(X \in B) = \mathbb{P}(Y \in B)$.
:::

::: proof
@prop:rv-distribution-is-probability gereğince $\mu_X$ ve $\mu_Y$ dağılımları $(\mathbb{R}, \mathcal{B}(\mathbb{R}))$ üzerinde olasılık ölçüleridir ve her $x$ için $\mu_X((-\infty, x]) = F_X(x) = F_Y(x) = \mu_Y((-\infty, x])$ olur. Şimdi @thm:rv-uniqueness, $\mu_X = \mu_Y$ verir.
:::

::: lean thm:cdf-determines-distribution
:::

Teklik teoremi olmadan da epey yol alabiliriz: yukarıdaki aralık formülleri, $\mu_X$ ve $\mu_Y$'nin bütün aralıklarda ve ayrık aralıkların bütün sonlu birleşimlerinde uyuştuğunu elle gösterir. @exr:rv-cdf-determines sizden bunu yapmanızı ister. Teorem, bütün öbür Borel kümelerini de ekler.

Bunun bir karşıtı da vardır: @thm:cdf-properties teoremindeki 1, 2 ve 3 özelliklerine sahip her fonksiyon, bir rastgele değişkenin dağılım fonksiyonudur. Bunu @sec:rv-quantiles kısmında kantil fonksiyonuyla ispatlıyoruz. Yani doğru üzerinde bir dağılım, (aynı dağılımlı olanlar bir sayılmak üzere) bir rastgele değişken ve 0'dan 1'e giden azalmayan, sağdan sürekli bir fonksiyon, aynı nesnenin üç görünümüdür.

::: pitfall pit:rv-less-or-equal (Küçük mü, küçük ya da eşit mi?)
$x$'te bir sıçrama varsa $\mathbb{P}(X \le x)$ ve $\mathbb{P}(X < x)$ sayıları birbirinden farklıdır. Üç atışta gelen tura sayısı için $\mathbb{P}(X \le 1) = \frac12$ ama $\mathbb{P}(X < 1) = \frac18$'dir. Bu yüzden her formülü dikkatle okuyun ve sıçrama noktalarında kontrol edin. Bazı kitaplar, çoğunlukla eski olanlar, $F(x) = \mathbb{P}(X < x)$ diye tanımlar. Onların $F$'si soldan süreklidir ve aralıklar için formülleri uçlarda değişir.
:::

::: check chk:rv-distribution-functions
1. Bir rastgele değişken 1, 2 ve 4 değerlerini sırasıyla $\frac12$, $\frac13$ ve $\frac16$ olasılıklarıyla alıyor. Dağılım fonksiyonunu çizin ve $F(3)$, $F(4)$ ile $F(4-)$ değerlerini bulun.
2. $F(t) = 1 - e^{-t}$ olan bekleme süresi için $\mathbb{P}(1 < T \le 2)$ değerini ve $\mathbb{P}(T > t) = \frac12$ olacak şekilde $t$ sayısını bulun.
3. $G(x) = \frac12 + \frac1\pi \arctan x$ bir dağılım fonksiyonu mudur? $H(x) = \frac12 (1 + \sin x)$ bir dağılım fonksiyonu mudur?
:::
