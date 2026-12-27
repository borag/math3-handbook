---
title: Sıfırlanmayan bir polinom
source: content/D7-extremal-combinatorics/09-polynomial-method/02-capm-nullstellensatz.md
source_hash: "3ae076b8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Izgara üzerindeki sıfırlar

Derecesi $t$ olan, tek değişkenli ve sıfırdan farklı bir polinomun bir cisimde en çok $t$ sıfırı vardır. Bu yüzden $t + 1$ elemanlı her kümede 0 olmayan bir değer alır. Daha çok değişken varken ne söyleyebiliriz? $xy$ polinomu iki doğrunun tamamında 0'dır, bu yüzden sıfırları saymak işe yaramaz. Değişkenleri bir ızgaraya koyarız.

Sonlu $S_1, \dots, S_m \subseteq F$ kümeleri için $S_1 \times \dots \times S_m$ *ızgarası*, $s_i \in S_i$ olmak üzere bütün $(s_1, \dots, s_m)$ noktalarının kümesidir. Bir $x_1^{t_1} \cdots x_m^{t_m}$ tek terimlisinin [toplam derece]{.idx}si $t_1 + \dots + t_m$ sayısıdır ve bir $f \ne 0$ polinomunun $\deg f$ toplam derecesi, tek terimlilerinin toplam derecelerinin en büyüğüdür. Schwartz-Zippel lemması (@thm:gmx-schwartz-zippel), $\lvert S \rvert > \deg f$ olan bir $S^m$ ızgarasında $f$'nin nadiren 0 olduğunu söyler. Sıradaki teorem daha azını ister: $f$'nin bir katsayısını biliyorsak $S_i$ kümeleri çok daha küçük olabilir. En basit durum, bir katsayının değerlerden nasıl okunabileceğini gösterir.

::: example ex:capm-two-by-two (2'ye 2 ızgarada $xy$'nin katsayısı)
$f(x, y) = a + bx + cy + dxy + ex^2 + gy^2$, toplam derecesi en çok 2 olan bir polinom olsun. O zaman şu eşitlik geçerlidir:
$$ f(1, 1) - f(1, 0) - f(0, 1) + f(0, 0) = d . $$
$a$, $bx$, $cy$, $ex^2$ ve $gy^2$ terimleri birbirini götürür, çünkü her biri değişkenlerden birine bağlı değildir. Demek ki $d \ne 0$ ise $f$, $\{0, 1\}^2$ kümesinin dört noktasının hepsinde birden 0 olamaz. Polinom $x^2$ ve $y^2$ içerebilir ve bunlar hakkında hiçbir bilgiye ihtiyacımız yoktur.
:::

::: theorem thm:capm-nullstellensatz (Kombinatorik Nullstellensatz)
$F$ bir cisim, $m \ge 1$ ve $f \in F[x_1, \dots, x_m]$ olsun. $t_1, \dots, t_m \ge 0$ doğal sayıları için $\deg f = t_1 + \dots + t_m$ olsun ve $x_1^{t_1} \cdots x_m^{t_m}$ tek terimlisinin $f$ içindeki katsayısı 0 olmasın. $S_1, \dots, S_m$, $F$'nin sonlu alt kümeleri olsun ve bütün $i$'ler için $\lvert S_i \rvert > t_i$ olsun. O zaman $f(s) \ne 0$ olan bir $s \in S_1 \times \dots \times S_m$ noktası vardır.
:::

Bu, N. Alon'un **Kombinatorik Nullstellensatz**'ıdır (Combinatorial Nullstellensatz) [@alon1999]. İspat, örnekteki gibi, katsayıyı $f$'nin ızgara üzerindeki değerlerinin sabit ağırlıklı bir toplamı olarak yazar.

::: proof
$S_i$ kümelerinden eleman çıkarabiliriz, bu yüzden $\lvert S_i \rvert = t_i + 1$ olsun.

*Bir değişken.* $S \subseteq F$ kümesinin $t + 1$ elemanı olsun. $a \in S$ için şöyle tanımlayalım:
$$ w_S(a) = \prod_{b \in S, \, b \ne a} \frac{1}{a - b} . $$
İddiamız şudur: $\sum_{a \in S} w_S(a) \, a^k$ toplamı $0 \le k < t$ için 0, $k = t$ için 1'dir. Şu polinomu ele alalım:
$$ g(x) = \sum_{a \in S} a^k \prod_{b \in S, \, b \ne a} \frac{x - b}{a - b} $$
Bu polinomun derecesi en çok $t$'dir ve her $a \in S$ noktasındaki değeri $a^k$'dir. Bu yüzden $g(x) - x^k$ polinomunun derecesi en çok $t$'dir ve $t + 1$ sıfırı vardır, dolayısıyla sıfır polinomudur. $x^t$'nin $g(x)$ içindeki katsayısı $\sum_a w_S(a) a^k$ toplamıdır. $x^k$ içindeki katsayısı ise $k < t$ için 0, $k = t$ için 1'dir.

*Birden çok değişken.* Şunu gösterelim:
$$ \sum_{s \in S_1 \times \dots \times S_m} w_{S_1}(s_1) \cdots w_{S_m}(s_m) \, f(s) = \text{şu tek terimlinin katsayısı: } x_1^{t_1} \cdots x_m^{t_m} \text{, içinde bulunduğu polinom: } f . $$ {#eq:capm-coefficient}
Her iki taraf da $f$'ye göre doğrusaldır, bu yüzden $k_1 + \dots + k_m \le t_1 + \dots + t_m$ olan bir $f = x_1^{k_1} \cdots x_m^{k_m}$ tek terimlisi alabiliriz. Sol taraf, $m$ tane $\sum_{a \in S_i} w_{S_i}(a) a^{k_i}$ toplamının çarpımıdır. Bütün $i$'ler için $k_i = t_i$ ise her çarpan 1'dir. Aksi hâlde en az bir $i$ için $k_i < t_i$ olur, çünkü bütün $i$'ler için $k_i \ge t_i$ olması, toplam üzerindeki sınırla birlikte, bütün $i$'ler için $k_i = t_i$ verir. O zaman bu $i$'ye ait çarpan 0'dır. Böylece @eq:capm-coefficient eşitliği geçerlidir.

Sağ taraf 0 değildir. Demek ki ızgara üzerindeki en az bir $f(s)$ değeri 0 değildir.
:::

@fig:capm-nullstellensatz geriye bir noktanın kaldığı bir durumu gösterir. $\mathbb{R}$ üzerindeki $f = (x^2 + y^2 - 1)(x^2 + y^2 - 2)$ polinomunun toplam derecesi 4'tür ve $x^2 y^2$'nin katsayısı 2'dir. Bu yüzden $\{-1, 0, 1\}^2$ kümesinin tamamında 0 olamaz ve gerçekten $f(0, 0) = 2$'dir. Orijinin @eq:capm-coefficient içindeki ağırlığı $w_S(0)^2 = \big( \frac{1}{(0 + 1)(0 - 1)} \big)^2 = 1$ olur.

::: figure fig:capm-nullstellensatz {fig=d7-capm-nullstellensatz width=1}
$\{-1, 0, 1\}^2$ ızgarası ve $f = (x^2 + y^2 - 1)(x^2 + y^2 - 2)$ polinomunun sıfır kümesi: yarıçapları $1$ ve $\sqrt 2$ olan iki çember. Çemberler ızgaranın sekiz noktasından geçer. İçi boş nokta, $f \ne 0$ olan tek noktadır.
:::

::: pitfall pit:capm-top-degree (Tek terimlinin derecesi en yüksek derece olmalıdır)
Herhangi bir cisim üzerinde $f = x^2 - x$ ve $S = \{0, 1\}$ olsun. $x$ tek terimlisinin katsayısı $-1 \ne 0$'dır ve $\lvert S \rvert > 1$ olur. Ama $f$, $S$ üzerinde 0'dır. Teorem uygulanamaz, çünkü $f$'nin toplam derecesi 1 değil 2'dir. İspatta daha yüksek dereceli tek terimliler denetim altında değildir: burada $k = 2 > t = 1$ olur. Her zaman iki şeyi kontrol edin: $t_i$'lerin toplamı $f$'nin toplam derecesidir ve her $S_i$ kümesinin $t_i$'den çok elemanı vardır.
:::

Teoremi kullanmak için, iddiamız yanlışsa bütün ızgarada 0 olan bir $f$ polinomu ararız. Sonra bir katsayı hesaplarız.

## Küpü örtmek

$\mathbb{R}^3$ içindeki bir küpün sekiz köşesini kaç düzlem örter? İki düzlem yeter: $x_1 = 0$ ve $x_1 = 1$. Şimdi düzlemler yedi köşeyi örtsün ve sonuncusunu dışarıda bıraksın. @fig:capm-cube bunun üç düzlemle iki yolunu gösterir.

::: figure fig:capm-cube {fig=d7-capm-cube width=1}
Küpün orijin dışındaki bütün köşelerini örten üç düzlem. (a) $x_1 = 1$, $x_2 = 1$ ve $x_3 = 1$. (b) $k = 1, 2, 3$ için $x_1 + x_2 + x_3 = k$. Resim, $k = 3$ için düzlemin küçük bir parçasını gösterir.
:::

::: theorem thm:capm-cube-cover (Alon ve Füredi)
$n \ge 1$ olsun. $H_1, \dots, H_m$, $\mathbb{R}^n$ içinde, $\{0, 1\}^n$ küpünün tek bir köşesi dışındaki bütün köşelerini birlikte içeren hiperdüzlemler olsun. O zaman $m \ge n$ olur. Her $n$ için böyle $n$ hiperdüzlem vardır.
:::

::: proof
*Yeterlilik.* $i = 1, \dots, n$ için $x_i = 1$ hiperdüzlemleri $(0, \dots, 0)$ dışındaki her köşeyi örter. $n = 1$ için bu, $\mathbb{R}$ doğrusundaki 1 noktasıdır, yani 0 boyutlu bir hiperdüzlemdir.

*Gereklilik.* $x_i \mapsto 1 - x_i$ dönüşümü küpü korur ve hiperdüzlemleri hiperdüzlemlere gönderir. Bu yüzden dışarıda kalan köşenin $0$ olduğunu varsayabiliriz. O zaman $H_j$'nin, $a_j \in \mathbb{R}^n$ ve $b_j \ne 0$ olmak üzere, $a_j \cdot x = b_j$ biçiminde bir denklemi vardır; burada $a \cdot x$ alışılmış skaler çarpımdır. $b_j$'ye böler ve $b_j = 1$ elde ederiz. $m < n$ olduğunu varsayalım. Şu polinomu alalım:
$$ f(x) = \prod_{j=1}^{m} (1 - a_j \cdot x) - \prod_{i=1}^{n} (1 - x_i) . $$
Birinci çarpımın toplam derecesi en çok $m < n$'dir. Bu yüzden $f$'nin toplam derecesi $n$'dir ve $x_1 x_2 \cdots x_n$'nin $f$ içindeki katsayısı $-(-1)^n \ne 0$'dır. @thm:capm-nullstellensatz gereğince, $t_i = 1$ ve $S_i = \{0, 1\}$ alınırsa, $f(s) \ne 0$ olan bir $s$ köşesi vardır. $s = 0$ için her iki çarpım da 1'dir, bu yüzden $f(0) = 0$ olur. Diğer her köşe için birinci çarpım 0'dır, çünkü $s$ en az bir $H_j$ içindedir; ikinci çarpım da 0'dır, çünkü en az bir $s_i$ 1'dir. Demek ki $f$ bütün küpte 0'dır, bu bir çelişkidir.
:::

Her $n$ için iki hiperdüzlem bütün küpü örter. Demek ki tek bir köşeyi dışarıda bırakmak pahalıdır. N. Alon ve Z. Füredi teoremi 1993'te, daha genel ızgaralar için ispatladı [@alonfuredi1993]. Diğer köşelerin her birinin iki kez örtülmesi gerekiyorsa bir hiperdüzlem daha gerekir (@exr:capm-double-cover).

::: check chk:capm-nullstellensatz
1. $\mathbb{R}$ üzerinde $f = x^2 y + x y^2 + 1$ olsun. @thm:capm-nullstellensatz ile $f \ne 0$ olan bir nokta elde etmek için $S_1$ ve $S_2$ ne kadar büyük olmalıdır?
2. @thm:capm-nullstellensatz için verilen ispat, $F$'nin bir cisim olduğunu nerede kullanır?
3. @thm:capm-cube-cover için verilen ispatta $m = n$ olduğunda ne ters gider?
:::
