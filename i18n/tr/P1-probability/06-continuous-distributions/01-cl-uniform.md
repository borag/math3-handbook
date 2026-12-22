---
title: Düzgün dağılım
source: content/P1-probability/06-continuous-distributions/01-cl-uniform.md
source_hash: "9a6ac4cc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir dükkân her fiyatı en yakın sente yuvarlıyor. Yuvarlama hatası $-\frac12$ ile $\frac12$ sent arasındadır ve bu aralığın hiçbir kısmı öbürlerinden daha olası değildir. Bir otobüs her 10 dakikada bir geliyor ve siz durağa rastgele bir zamanda geliyorsunuz. Bekleme süreniz 0 ile 10 dakika arasındadır ve hiçbir kısım öbürlerinden daha olası değildir. İki sonuç da bir aralık üzerinde düzgündür.

## Tanım

Bölüm 1, bir aralık üzerindeki düzgün olasılığı bir olasılık uzayı olarak kurdu (@def:uniform-interval). Burada onu bir rastgele değişkenin dağılımı olarak ele alıyoruz.

::: definition def:uniform-law (Düzgün dağılım)
$a < b$ gerçek sayılar olsun. Bir $X$ rastgele değişkeninin yoğunluğu aşağıdaki fonksiyonsa $X$'in $[a, b]$ üzerinde **düzgün dağılım**ı (uniform distribution) vardır denir:
$$ f(x) = \begin{cases} \dfrac{1}{b - a} , & a \le x \le b , \\[1ex] 0 , & \text{aksi hâlde.} \end{cases} $$
Bunu $X \sim \operatorname{Unif}(a, b)$ diye yazarız.
:::

::: lean def:uniform-law
:::

Yoğunluk $[a, b]$ üzerinde sabittir ve integrali $(b - a) \cdot \frac{1}{b - a} = 1$ olur. Bir yoğunluğun tek tek noktalardaki değerleri hiçbir olasılığı değiştirmez (@prop:rv-density-facts). Bu yüzden açık $(a, b)$ aralığı aynı dağılımı verir ve iki durumu ayırmayız. Yoğunluğu integre etmek dağılım fonksiyonunu verir:
$$ F(x) = \begin{cases} 0 , & x < a , \\ \dfrac{x - a}{b - a} , & a \le x \le b , \\ 1 , & x > b . \end{cases} $$ {#eq:cl-uniform-cdf}
@fig:cl-uniform içindeki resim, $\operatorname{Unif}(1, 4)$ için bu iki fonksiyonu gösteriyor. Aralığın bir parçasının olasılığı, parça nerede olursa olsun, uzunluğunun $b - a$'ya bölümüdür.

::: figure fig:cl-uniform {fig=p1-uniform-density width=1}
$[1, 4]$ üzerinde düzgün dağılım. (a) $[1, 4]$ üzerinde $\frac13$ değerini alan yoğunluk; $[2, 3]$ üzerindeki taralı alan $\mathbb{P}(2 \le X \le 3) = \frac13$'tür. (b) Dağılım fonksiyonu: 1'de 0'dan 4'te 1'e çıkan düz bir rampa; 2'den 3'e kadar $\frac13$ kadar yükselir.
:::

Düzgün değişken örnekleri:

- bir fiyatın yuvarlama hatası, sent cinsinden $\operatorname{Unif}(-\frac12, \frac12)$;
- durağa rastgele bir zamanda geldiğimizde, her 10 dakikada bir gelen bir otobüsü bekleme süresi, $\operatorname{Unif}(0, 10)$;
- bir çarkın ibresinin açısı, $\operatorname{Unif}(0, 2\pi)$;
- bir rastgele sayı üretecinin çıktısı, çok sayıdaki değerinin bir idealleştirmesi olarak $\operatorname{Unif}(0, 1)$.

Örnek olmayan bir durum: bütün $\mathbb{R}$ doğrusu üzerinde düzgün bir dağılım yoktur. $\mathbb{R}$ üzerinde sabit bir $c$ yoğunluğunun integrali $c > 0$ ise $\infty$, $c = 0$ ise $0$ olur, hiçbir zaman 1 olmaz. Aynı biçimde $[0, \infty)$ üzerinde de düzgün bir dağılım yoktur. Bütün değerlerin eşit olasılıklı olduğu bir “rastgele gerçek sayı” yoktur.

## Düzgün dağılımla ilgili olgular

::: proposition prop:cl-uniform-facts (Düzgün dağılımla ilgili olgular)
$X \sim \operatorname{Unif}(a, b)$ olsun.

1. $a \le c \le d \le b$ için $\mathbb{P}(c \le X \le d) = \dfrac{d - c}{b - a}$.
2. $U \sim \operatorname{Unif}(0, 1)$ ise $a + (b - a) U \sim \operatorname{Unif}(a, b)$.
3. $\mathbb{E}[X] = \dfrac{a + b}{2}$ ve $\operatorname{Var}(X) = \dfrac{(b - a)^2}{12}$.
:::

::: proof
1. @prop:rv-density-facts gereğince olasılık $\int_c^d \frac{dx}{b - a} = \frac{d - c}{b - a}$'dır.
2. @thm:density-transform teoremini $I = (0, 1)$ ve $g(u) = a + (b - a) u$ ile uygulayın. $U$'nun yoğunluğu $I$ üzerinde 1'dir ve $g'(u) = b - a \neq 0$'dır. Böylece $J = (a, b)$, ters fonksiyon $h(y) = (y - a)/(b - a)$ ve $h'(y) = 1/(b - a)$ olur. Teorem, $(a, b)$ üzerinde $1 \cdot \frac{1}{b - a}$ yoğunluğunu, başka yerde 0 yoğunluğunu verir.
3. Önce $U \sim \operatorname{Unif}(0, 1)$ olsun. O zaman $\mathbb{E}[U] = \int_0^1 u \, du = \frac12$ ve @thm:lotus gereğince $\mathbb{E}[U^2] = \int_0^1 u^2 \, du = \frac13$'tür. Böylece @prop:variance-formula gereğince $\operatorname{Var}(U) = \frac13 - \frac14 = \frac1{12}$ olur. 2. madde gereğince $X$, $a + (b - a) U$ ile aynı dağılıma sahiptir ve ortalama ile varyans yalnızca dağılıma bağlıdır. Doğrusallık (@thm:linearity-expectation) $\mathbb{E}[X] = a + \frac{b - a}{2} = \frac{a + b}{2}$ sonucunu verir, @prop:variance-formula ise $\operatorname{Var}(X) = (b - a)^2 \cdot \frac1{12}$ sonucunu verir.
:::

::: lean prop:cl-uniform-facts
:::

Ortalama, simetrinin düşündürdüğü gibi orta noktadır. Standart sapma $(b - a)/\sqrt{12} \approx 0.29 \, (b - a)$'dır. Madde 2 ters yönde de işler: $X \sim \operatorname{Unif}(a, b)$ ise $(X - a)/(b - a) \sim \operatorname{Unif}(0, 1)$ olur. Yani her düzgün dağılım, standart düzgün dağılım $\operatorname{Unif}(0, 1)$'in uzatılmış ve kaydırılmış bir kopyasıdır.

::: example ex:cl-uniform-stick (Çözümlü bir örnek: yakın uç)
$X$ noktası, uzunluğu 1 olan, yani $[0, 1]$ olan bir çubuk üzerinde düzgün seçiliyor. $D$, $X$'in yakın uca uzaklığı olsun. $D$'nin dağılımını ve ortalamasını bulun.

Uzaklık $D = \min(X, 1 - X)$'dir ve değerleri $[0, \frac12]$ içindedir. $0 \le d \le \frac12$ için $\{D \le d\}$ olayı $\{X \le d\} \cup \{X \ge 1 - d\}$'dir. Bu, uzunluğu $d$ olan iki ayrık parçanın birleşimidir. Böylece $[0, \frac12]$ üzerinde $F_D(d) = 2d$ olur; altında $F_D = 0$, üstünde $F_D = 1$'dir. Bu, $a = 0$ ve $b = \frac12$ için @eq:cl-uniform-cdf eşitliğidir. Dolayısıyla $D \sim \operatorname{Unif}(0, \frac12)$ ve $\mathbb{E}[D] = \frac14$ olur.
:::

::: pitfall pit:cl-uniform-functions (Düzgün bir değişkenin fonksiyonu nadiren düzgündür)
$U \sim \operatorname{Unif}(0, 1)$ ise $2U$ ve $3 - U$ düzgündür ama $U^2$ düzgün değildir. Dağılım fonksiyonu $0 \le y \le 1$ için $\mathbb{P}(U^2 \le y) = \mathbb{P}(U \le \sqrt y) = \sqrt y$'dir, bu yüzden $U^2$ küçük değerleri büyük değerlerden daha sık alır. Bir dağılımı yalnızca afin dönüşümler düzgün tutar.
:::

::: check chk:cl-uniform
1. Bir fiyatın yuvarlama hatası $E$, sent cinsinden $\operatorname{Unif}(-\frac12, \frac12)$'dir. $\mathbb{P}(\lvert E \rvert > 0.4)$ değerini ve $E$'nin standart sapmasını bulun.
2. Bir otobüs her 15 dakikada bir geliyor ve siz rastgele bir zamanda geliyorsunuz. 10 dakikadan fazla beklemenizin olasılığını ve ortalama bekleme süresini bulun.
3. $X \sim \operatorname{Unif}(0, 2)$ olsun. $\mathbb{E}[X^3]$ değerini ve $1 - X/2$'nin dağılımını bulun.
:::
