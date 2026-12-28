---
title: Bir yoğunluğun entropisi
source: content/P5-information-theory/10-gaussian-channel/02-gchn-entropy.md
source_hash: "ad737250"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Değerleri $x_1, x_2, \ldots$ olan bir rastgele değişken için entropi $-\sum_k p(x_k) \log p(x_k)$'dir. Yoğunluğu olan bir değişken her değeri 0 olasılıkla alır, bu yüzden bu toplam hiçbir şey söylemez. Olasılıkların yerine yoğunluğu, toplamın yerine bir integrali koyuyoruz ve sonucun ne anlama geldiğini daha sonra soruyoruz.

Önceki gibi $0 \log 0 = 0$'dır. O zaman $t \mapsto t \log t$ fonksiyonu $t \ge 0$ için süreklidir.

::: definition def:gchn-differential-entropy (Diferansiyel entropi) {lean="none: a new tie, not in Mathlib"}
$X$'in yoğunluğu $f$ olsun. $f \, |\log f|$ fonksiyonunun $\mathbb{R}$ üzerindeki integrali yakınsaksa $X$'in **diferansiyel entropi**si (differential entropy) şudur:
$$ h(X) = - \int_{-\infty}^{\infty} f(x) \log f(x) \, dx . $$ {#eq:gchn-entropy}
:::

Bu kitabın yoğunlukları, her sınırlı aralıkta sonlu sayıda yer dışında süreklidir. @prop:rv-density-facts, madde 3 gereğince aynı $X$'in böyle iki yoğunluğu, ikisinin de sürekli olduğu her yerde aynıdır. Demek ki aynı integrali verirler ve $h(X)$ yalnızca $X$'in dağılımına bağlıdır.

::: example ex:gchn-three-laws (Üç dağılım)
1. *$[a, b]$ üzerinde düzgün.* Burada aralık üzerinde $f = \frac1{b - a}$'dır, demek ki $h(X) = \log(b - a)$'dır. $[0, \frac18]$ aralığı için bu $-3$'tür.
2. *Ortalaması $m$ olan üstel.* Burada $x \ge 0$ için $f(x) = \frac1m e^{-x/m}$'dir. Demek ki $-\log f(x) = \log m + \frac xm \log e$'dir ve bunun ortalaması $h(X) = \log m + \log e = \log(em)$'dir. $m = 1$ için 1.443'tür.
3. *Normal, $\sigma > 0$ ile $\mathcal{N}(\mu, \sigma^2)$.* Burada $-\log f(x) = \frac12 \log(2 \pi \sigma^2) + \frac{(x - \mu)^2}{2 \sigma^2} \log e$'dir. $(X - \mu)^2$'nin ortalaması $\sigma^2$'dir, bu yüzden
$$ h(X) = \frac12 \log(2 \pi \sigma^2) + \frac12 \log e = \frac12 \log(2 \pi e \sigma^2) . $$ {#eq:gchn-normal-entropy}
$\sigma = 1$ için 2.047'dir.
:::

Negatif bir entropi yenidir. Bir hata değildir ve sonraki önerme bunun nereden geldiğini gösterir.

::: proposition prop:gchn-scaling (Kaydırma ve ölçek) {lean="none: not in Mathlib"}
$h(X)$ var olsun ve $a \ne 0$ ile $b$ gerçek sayılar olsun. O zaman $h(aX + b)$ vardır ve
$$ h(aX + b) = h(X) + \log |a| . $$ {#eq:gchn-scaling}
:::

::: proof
$U = aX + b$ değişkeninin yoğunluğu $f_U(u) = \frac1{|a|} f\big( \frac{u - b}a \big)$'dır. Bu, dağılım fonksiyonunun integrallerinde $u = ax + b$ değişken değiştirmesidir. Aynı değişken değiştirme şunu verir:
$$ - \int f_U(u) \log f_U(u) \, du = - \int f(x) \big( \log f(x) - \log |a| \big) \, dx = h(X) + \log |a| , $$
çünkü $f$'nin integrali 1'dir. İntegralin içine mutlak değerler konunca aynı hesap yakınsaklığı verir.
:::

Demek ki $h$'nin değeri birime bağlıdır. Metre cinsinden bir uzunluğun diferansiyel entropisi, santimetre cinsinden aynı uzunluğunkinden $\log 100 = 6.644$ kadar küçüktür. Harflerin adlarını değiştirirsek harflerin bir entropisi değişmez. Dolayısıyla $h(X)$, $X$'i betimleyen bitlerin sayısı değildir. O sayı sonsuzdur.

## Neyi ölçer

Gerçek sayılar sonlu sayıda basamakla yazılır. Bu yüzden yuvarlamadan sonraki $X$'e bakın. Doğruyu $\Delta$ genişliğinde hücrelere bölün ve $X^\Delta$, $X$'in içinde bulunduğu hücre olsun. Bu, değerlerinin kümesi sonlu ya da sayılabilir olan bir rastgele değişkendir ve @def:entr-entropy anlamında bir entropisi vardır. @fig:gchn-quantization bir yoğunluğu ve yuvarlanmış değerin dağılımını gösteriyor.

::: figure fig:gchn-quantization {fig=p5-gchn-quantization width=1.0 panels=2}
Sol: $[10, 30]$ üzerinde, 2 genişliğinde hücrelere bölünmüş bir yoğunluk. Sağ: yuvarlanmış değerin dağılımı. Her çubuk bir hücrenin alanıdır. Yüksekliği, yoğunluğun yüksekliğinin yaklaşık 2 katıdır ve bu 2 çarpanı $-\log \Delta$ teriminin nedenidir.
:::

::: theorem thm:gchn-quantization (Yuvarlanmış bir değerin entropisi) {lean="none: not in Mathlib"}
$X$'in $f$ yoğunluğu $[a, b]$ üzerinde sürekli, dışında 0 olsun. Her $\Delta > 0$ için $k \in \mathbb{Z}$ olmak üzere $[c + k\Delta, \, c + (k + 1)\Delta)$ hücrelerinden oluşan bir ızgara seçin; burada $c$, $\Delta$'ya bağlı olabilir. O zaman
$$ H(X^\Delta) = h(X) - \log \Delta + r(\Delta) \qquad \text{burada } r(\Delta) \to 0 \text{ olur, şu limitte: } \Delta \to 0 . $$ {#eq:gchn-quantization}
:::

::: proof
$u(t) = -t \log t$ olsun. $u(f(x))$ fonksiyonu $[a, b]$ üzerinde süreklidir, bu yüzden $h(X) = \int_a^b u(f(x)) \, dx$ vardır. $K$, $f$'nin en büyük değeri, $\Delta < b - a$ ve $p_k$, $k$ hücresinin olasılığı olsun.

*İç hücreler.* Bunlar $[a, b]$ içindedir. İntegraller için ortalama değer teoremi gereğince kapalı hücrenin bir $x_k$ noktası için $p_k = \Delta f(x_k)$'dır. Buradan
$$ - p_k \log p_k = \Delta \, u(f(x_k)) - p_k \log \Delta . $$
$\Delta \, u(f(x_k))$'nin iç hücreler üzerinden toplamı, $u(f(x))$'in bu hücrelerin birleşimi üzerindeki integrali için bir Riemann toplamıdır. Bu birleşimin dışında $[a, b]$'nin, her biri $\Delta$'dan kısa olan en çok iki parçası kalır. Demek ki ızgaralar nasıl seçilirse seçilsin toplam, $\Delta \to 0$ için $h(X)$'e yakınsar, çünkü $u(f(x))$, $[a, b]$ üzerinde sınırlı ve düzgün süreklidir.

*Uç hücreler.* Olasılığı pozitif olan en çok iki hücre iç hücre değildir. Bunların her birinin olasılığı en çok $K\Delta$'dır. Demek ki $u(p_k)$ terimleri 0'a yakınsar. İç hücrelerin toplam olasılığı $1 - 2K\Delta$ ile 1 arasındadır, bu yüzden iç hücreler üzerinden $-\log \Delta \sum p_k$'nin $-\log \Delta$'dan farkı en çok $2K\Delta \, |\log \Delta|$'dır. Bu da 0'a yakınsar. Bütün parçaların toplamı @eq:gchn-quantization eşitliğidir.
:::

$\Delta = 2^{-n}$ ile noktadan sonra $n$ ikili basamak tutarız ve entropi yaklaşık $h(X) + n$ bittir. $[0, \frac18]$ üzerindeki düzgün dağılım en basit durumdur. İlk üç basamak her zaman 0'dır, ötekiler hilesizdir. Demek ki $n \ge 3$ basamağın entropisi $n - 3$'tür ve $-3$ entropisi, bilinen basamakları sayar. Teorem bir farkın nasıl okunacağını da söyler: $h(X) - h(Y) = 2$ ise $X$, her ince duyarlıkta $Y$'den yaklaşık 2 bit fazla gerektirir.

::: example ex:gchn-temperature (Bir ondalık basamaklı bir sıcaklık)
Öğle vakti sıcaklık 10 ile 30 derece arasındadır ve yoğunluğu $f(x) = \frac3{40} \big( 1 - \frac{(x - 20)^2}{100} \big)$'dir. Bir program $h(X) = 4.1415$ verir. Bir termometre derecenin onda birine yuvarlar. Teorem bir değer için $4.1415 + \log 10 = 7.4634$ bit öngörür. Yuvarlanmış 201 değerin kesin entropisi 7.4635'tir. Termometre yalnızca tam dereceleri gösterirse tahmin 4.1415, kesin değer 4.1492'dir.
:::

## Bu kitabın yoğunlukları

@eq:gchn-entropy integrali, $f$'nin yüksek bir tepesinde ya da çok uzaklarda ıraksayabilir. Bunun olmadığı bir yoğunluk sınıfını sabitliyoruz. $\mathbb{R}$ üzerinde bir fonksiyon, her sınırlı aralıkta, iki taraftan sonlu limitleri olan en çok sonlu sayıda sıçraması varsa ve başka yerlerde sürekliyse *parçalı sürekli*dir.

::: definition def:gchn-tame (Uysal yoğunluk) {lean="none: a class of densities of this book"}
Bir $f$ yoğunluğuna, şunlar geçerliyse *uysal* deriz:

1. $f$ parçalı süreklidir,
2. $f$ sınırlıdır ve
3. $\int x^2 f(x) \, dx$ ikinci momenti sonludur.
:::

::: lemma lem:gchn-tame (Uysal yoğunlukların entropisi vardır) {lean="none: not in Mathlib"}
$f$ uysal bir yoğunluk olsun.

1. $f \, |\log f|$ fonksiyonunun integrali yakınsaktır. Demek ki uysal bir yoğunluğu olan her $X$ için $h(X)$ vardır.
2. $g$, $a$ ve $b$ sayıları için $|\log g(x)| \le a + b x^2$ olan pozitif, parçalı sürekli bir fonksiyon olsun. O zaman $f \, |\log g|$ fonksiyonunun integrali yakınsaktır.
:::

::: proof
Madde 2, sonlu ikinci momentten çıkar. Madde 1 için $K \ge 1$ ile $f \le K$ olsun. *Tepeler.* $f(x) \ge 1$ olan yerde $0 \le f \ln f \le f \ln K$'dir ve bu kısmın integrali en çok $\ln K$'dir.

*Kuyruklar.* $0 < f(x) < 1$ olsun. İki durum vardır. $f(x) \ge e^{-|x|}$ ise $f \ln \frac1f \le |x| \, f(x)$'tir. $f(x) < e^{-|x|}$ ise $0 < t < 1$ için bir sınır kullanırız. $s = \frac1{\sqrt t}$ ile $\ln s \le s - 1$ eşitsizliği $t \ln \frac1t = 2 t \ln s \le 2 \sqrt t$ verir. Demek ki bu durumda $f \ln \frac1f \le 2 e^{-|x|/2}$ olur. $|x| \le 1 + x^2$ olduğundan iki sınırın da integrali sonludur.
:::

Tanımın birinci maddesi, sınırlı aralıklar üzerindeki integrallerin var olmasını sağlar. Tepeleri sınır, kuyrukları ikinci moment denetler. Buradan kitabın sonuna kadar, başka bir şey söylemedikçe, bütün yoğunluklar uysaldır. Düzgün, üstel ve normal yoğunluklar uysaldır. @exr:gchn-infinite-value uysal olmayan yoğunluklara bakar ve orada $h$, $-\infty$ olabilir.

::: check chk:gchn-entropy
1. $[0, 1]$ üzerindeki düzgün dağılım için $h(X)$'i hesaplayın. Bu değer, noktadan sonra 10 ikili basamağı olan yuvarlanmış bir sayı hakkında ne söyler?
2. Normal bir değişkenin varyansı $4$'tür. $h(X)$'i iki yolla, @eq:gchn-normal-entropy ile ve @prop:gchn-scaling ile hesaplayın.
3. Vidaların milimetre cinsinden ölçülen uzunluklarının yoğunluğu $f$'dir ve $h(X) = -2$'dir. Bu olanaklı mıdır? Mikrometre cinsinden ölçersek değer ne olur?
4. $[1, \infty)$ üzerindeki $\frac1{x^2}$ yoğunluğu, @def:gchn-tame içindeki üç koşuldan hangisini bozar?
:::
