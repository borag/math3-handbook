---
title: Bessel denklemi
source: content/N4-ordinary-differential-equations/06-series-solutions/06-frob-bessel.md
source_hash: "cf28f775"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\nu \ge 0$ bir sabit olmak üzere şu denkleme $\nu$ mertebesinden **Bessel denklemi** (Bessel's equation) denir:
$$ x^2 y'' + x y' + (x^2 - \nu^2) \, y = 0 , \qquad x > 0 , $$ {#eq:frob-bessel}
Bu denklemde değişken için $x$ yazmak olağandır. Laplace operatörü kutupsal ya da silindirik koordinatlarda değişkenlerine ayrıldığında ortaya çıkar: @sec:frob-bessel-zeros kısmındaki titreşen davul, bir silindirdeki ısı ve bir borudaki dalgalar için. $\mathbb{R}$ içindeki tek tekil noktası $0$'dır. @ex:frob-singular-kinds gereğince bu nokta düzgün bir tekil noktadır, indis polinomu $F(r) = r^2 - \nu^2$ ve üsleri $\pm \nu$'dür.

## Birinci tür Bessel fonksiyonları

Burada $p = 1$ ve $q = x^2 - \nu^2$ olur, bu yüzden $p_0$ ve $q_0$ dışındaki tek katsayı $q_2 = 1$'dir. $r$ üssü için @eq:frob-frobenius-recurrence indirgeme bağıntısı şudur:
$$ F(r + k) \, a_k = -a_{k-2} , \qquad F(r + k) = (r + k)^2 - \nu^2 , $$
burada $a_{-1} = 0$'dır. $r = \nu$ için $F(\nu + 1) a_1 = 0$ elde ederiz ve $F(\nu + 1) = 2\nu + 1 > 0$ olduğundan $a_1 = 0$ olur, bütün tek indisli katsayılar sıfırdır. Çift indisliler için $F(\nu + 2m) = 4m(m + \nu)$ olduğundan
$$ a_{2m} = -\frac{a_{2m-2}}{4 m (m + \nu)} = \frac{(-1)^m \, a_0}{4^m \, m! \, (\nu + 1)(\nu + 2) \cdots (\nu + m)} . $$
$\Gamma(s + 1) = s \Gamma(s)$ olduğundan $(\nu + 1) \cdots (\nu + m)$ çarpımı $\Gamma(\nu + m + 1)/\Gamma(\nu + 1)$'e eşittir. $a_0 = 1/(2^\nu \Gamma(\nu + 1))$ seçimi formülü sadeleştirir.

::: definition def:frob-bessel (Birinci tür Bessel fonksiyonu)
Gerçek $\nu$ için $\nu$ mertebesinden birinci tür **Bessel fonksiyonu** (Bessel function) şudur:
$$ J_\nu(x) = \sum_{m \ge 0} \frac{(-1)^m}{m! \, \Gamma(m + \nu + 1)} \Big( \frac{x}{2} \Big)^{2m + \nu} , \qquad x > 0 , $$ {#eq:frob-bessel-series}
burada $m + \nu + 1$ sıfır ya da negatif bir tam sayı olduğunda $1/\Gamma(m + \nu + 1)$ değeri $0$ olarak okunur.
:::

::: lean def:frob-bessel
:::

$1/\Gamma$ için bu kabul limitle uyumludur, çünkü $s$, $0$'a ya da negatif bir tam sayıya yakınsarken $|\Gamma(s)| \to \infty$ olur. $\nu = 0$ ve $\nu = 1$ için
$$ J_0(x) = 1 - \frac{x^2}{4} + \frac{x^4}{64} - \frac{x^6}{2304} + \cdots , \qquad J_1(x) = \frac{x}{2} - \frac{x^3}{16} + \frac{x^5}{384} - \cdots . $$

::: theorem thm:frob-bessel-series (Bessel fonksiyonlarının serisi)
Her gerçek $\nu$ için @eq:frob-bessel-series serisi bütün $x > 0$ değerlerinde yakınsar ve $J_\nu$, $|\nu|$ mertebesinden @eq:frob-bessel Bessel denklemini çözer. $\nu \ge 0$ tam sayı değilse $J_\nu$ ve $J_{-\nu}$, $(0, \infty)$ üzerinde bir temel sistem oluşturur. Bir $n$ tam sayısı için $J_{-n} = (-1)^n J_n$ olur.
:::

::: proof
$J_\nu = \sum_m d_m x^{2m + \nu}$ yazalım, burada $d_m = (-1)^m / (2^{2m + \nu} m! \, \Gamma(m + \nu + 1))$'dir. $d_m \ne 0$ ve $d_{m+1} \ne 0$ olduğunda $|d_{m+1}/d_m| = 1/(4(m + 1)(m + \nu + 1))$ olur ve bu $0$'a yakınsar, bu yüzden seri oran testiyle bütün $x$ için yakınsar. Terim terim,
$$ x^2 J_\nu'' + x J_\nu' - \nu^2 J_\nu = \sum_m \big( (2m + \nu)^2 - \nu^2 \big) d_m x^{2m + \nu} = \sum_m 4m(m + \nu) \, d_m x^{2m+\nu} , $$
ve $x^2 J_\nu = \sum_m d_{m-1} x^{2m + \nu}$ olur. Dolayısıyla $m \ge 1$ için $4m(m + \nu) d_m = -d_{m-1}$ ise denklem sağlanır. $m + \nu \ne 0$ için bu, $\Gamma(m + \nu + 1) = (m + \nu) \Gamma(m + \nu)$ eşitliğinden çıkar. $m + \nu = 0$ ise $1/\Gamma(m + \nu) = 0$ olur, yani $d_{m-1} = 0$ ve iki taraf da $0$'dır. Denklemde yalnızca $\nu^2$ göründüğünden denklemin mertebesi $|\nu|$'dür.

$\nu > 0$ tam sayı olmasın. O zaman $\Gamma(1 - \nu)$ sonlu ve sıfırdan farklıdır ve $x \to 0$ iken
$$ J_\nu(x) \sim \frac{(x/2)^\nu}{\Gamma(\nu + 1)} \to 0 , \qquad J_{-\nu}(x) \sim \frac{(x/2)^{-\nu}}{\Gamma(1 - \nu)} \to \pm \infty . $$
Sınırlı bir fonksiyon ile sınırsız bir fonksiyon birbirinin katı olamaz, bu yüzden iki çözüm bağımsızdır. $\nu = -n$ için $m < n$ olan terimler sıfırdır ve $m = n + l$ ile
$$ J_{-n}(x) = \sum_{l \ge 0} \frac{(-1)^{n + l}}{(n + l)! \, l!} \Big( \frac{x}{2} \Big)^{2l + n} = (-1)^n J_n(x) . $$
:::

Üsleri $\pm\nu$ bir tam sayı kadar farklı olan, yani $\nu = \frac12, \frac32, \dots$ olan tam sayı olmayan $\nu$ için teorem, logaritmasız iki bağımsız çözüm verir. Bu, @prop:frob-log-case önermesindeki $c = 0$ durumudur: tek indisli katsayılar sıfırdır ve tek olan $k = 2\nu$ adımında iki tarafta da $0$ vardır. Tam sayı $\nu = n$ için teorem yalnızca bir çözüm verir ve ikincisi için bir logaritma gerekir.

$\nu = \frac12$ durumu basittir. @exr:lvar-normal-form, $x^{-1/2} \sin x$ ve $x^{-1/2} \cos x$ çözümlerini bulmuştu ve seri çarpanları verir.

::: proposition prop:frob-bessel-half (Yarım mertebeli Bessel fonksiyonları)
$x > 0$ için
$$ J_{1/2}(x) = \sqrt{\frac{2}{\pi x}} \, \sin x , \qquad J_{-1/2}(x) = \sqrt{\frac{2}{\pi x}} \, \cos x . $$
:::

::: proof
Birinci formülü ispatlarız; ikincisi @exr:frob-bessel-half alıştırmasındadır. $\Gamma(\frac12) = \sqrt{\pi}$ ve $\Gamma(s + 1) = s \Gamma(s)$ eşitliklerinden şu bulunur:
$$ \Gamma\big( m + \tfrac32 \big) = \tfrac{2m + 1}{2} \cdot \tfrac{2m - 1}{2} \cdots \tfrac12 \sqrt{\pi} = \frac{(2m + 1)!}{2^{2m+1} \, m!} \sqrt{\pi} , $$
çünkü $(2m + 1)(2m - 1) \cdots 1 = (2m + 1)!/(2^m m!)$'dir. Böylece $m! \, \Gamma(m + \frac32) = (2m + 1)! \sqrt{\pi} / 2^{2m+1}$ olur ve @eq:frob-bessel-series içinde $\nu = \frac12$ için $m$. terim şudur:
$$ \frac{(-1)^m \, 2^{2m+1}}{(2m + 1)! \sqrt{\pi}} \cdot \frac{x^{2m + 1/2}}{2^{2m + 1/2}} = \sqrt{\frac{2}{\pi x}} \cdot \frac{(-1)^m x^{2m+1}}{(2m + 1)!} . $$
$m$ üzerinden toplam $\sqrt{2/(\pi x)} \sin x$'tir.
:::

## İndirgeme bağıntıları

Komşu mertebelerin Bessel fonksiyonları türevlerle birbirine bağlanır.

::: proposition prop:frob-bessel-recurrence (Bessel fonksiyonlarının indirgeme bağıntıları)
Gerçek $\nu$ ve $x > 0$ için
$$ \big( x^\nu J_\nu(x) \big)' = x^\nu J_{\nu - 1}(x) , \qquad \big( x^{-\nu} J_\nu(x) \big)' = -x^{-\nu} J_{\nu + 1}(x) . $$ {#eq:frob-bessel-derivative}
Sonuç olarak
$$ J_{\nu - 1} + J_{\nu + 1} = \frac{2\nu}{x} J_\nu , \qquad J_{\nu - 1} - J_{\nu + 1} = 2 J_\nu' , $$ {#eq:frob-bessel-three-term}
ve özellikle $J_0' = -J_1$ olur.
:::

::: proof
@eq:frob-bessel-series gereğince $x^\nu J_\nu = \sum_m (-1)^m x^{2m + 2\nu} / (2^{2m + \nu} m! \, \Gamma(m + \nu + 1))$'dir. $m$. terimin türevi $2(m + \nu)$ çarpanını verir ve $m + \nu = 0$ olduğunda da $(m + \nu)/\Gamma(m + \nu + 1) = 1/\Gamma(m + \nu)$ olur. Böylece
$$ \big( x^\nu J_\nu \big)' = \sum_m \frac{(-1)^m \, x^{2m + 2\nu - 1}}{2^{2m + \nu - 1} \, m! \, \Gamma(m + \nu)} = x^\nu \sum_m \frac{(-1)^m}{m! \, \Gamma(m + \nu)} \Big( \frac{x}{2} \Big)^{2m + \nu - 1} = x^\nu J_{\nu - 1} . $$
Aynı biçimde $x^{-\nu} J_\nu = \sum_m (-1)^m x^{2m} / (2^{2m + \nu} m! \, \Gamma(m + \nu + 1))$'dir. $m = 0$ terimi sabittir ve $m \ge 1$ için terimin türevi şudur:
$$ \frac{(-1)^m \, x^{2m - 1}}{2^{2m + \nu - 1} (m - 1)! \, \Gamma(m + \nu + 1)} = -x^{-\nu} \frac{(-1)^{m-1}}{(m - 1)! \, \Gamma(m - 1 + \nu + 2)} \Big( \frac{x}{2} \Big)^{2(m-1) + \nu + 1} , $$
bu da $-x^{-\nu} J_{\nu + 1}$ ifadesinin $m - 1$. terimidir. @eq:frob-bessel-derivative içindeki türevleri açınca $J_\nu' + \frac{\nu}{x} J_\nu = J_{\nu - 1}$ ve $J_\nu' - \frac{\nu}{x} J_\nu = -J_{\nu + 1}$ bulunur. Bu iki denklemin toplamı ve farkı @eq:frob-bessel-three-term eşitlikleridir. $\nu = 0$ için ikincisi $J_0' = -J_1$ verir.
:::

@eq:frob-bessel-three-term içindeki birinci bağıntı, $J_{n+1}$'i $J_n$ ve $J_{n-1}$'den hesaplar. @prop:frob-bessel-half ile birlikte bütün $J_{n + 1/2}$ fonksiyonlarını $\sin$, $\cos$ ve $x$'in kuvvetleri cinsinden verir. @fig:frob-bessel-j, $J_0$, $J_1$ ve $J_2$'yi çiziyor. Sönümlü dalgalar gibi salınırlar ve $J_0$ ile $J_1$'in sıfırları sırayla gelir.

::: figure fig:frob-bessel-j {fig=n4-frob-bessel-j width=0.9}
$0 \le x \le 20$ için $J_0$ (sürekli çizgi), $J_1$ (kesikli çizgi) ve $J_2$ (noktalı çizgi) Bessel fonksiyonları. $J_0(0) = 1$ iken $n \ge 1$ için $J_n$, $(x/2)^n / n!$ gibi başlar. Genlikler $x^{-1/2}$ gibi azalır ve ardışık sıfırlar arasındaki uzaklık $\pi$'ye yakınsar.
:::

## Üreteç fonksiyon

Tam sayı mertebeli $J_n$ fonksiyonları, iki değişkenli tek bir fonksiyonun katsayılarıdır.

::: example ex:frob-generating (Üreteç fonksiyon)
$x > 0$ ve $z \ne 0$ için
$$ \exp\Big( \frac{x}{2} \Big( z - \frac{1}{z} \Big) \Big) = \sum_{n = -\infty}^{\infty} J_n(x) \, z^n . $$ {#eq:frob-generating}
Bunu görmek için $e^{xz/2} = \sum_{j \ge 0} (x/2)^j z^j / j!$ ve $e^{-x/(2z)} = \sum_{m \ge 0} (-1)^m (x/2)^m z^{-m} / m!$ serilerini çarpın. İkisi de mutlak yakınsaktır, bu yüzden çarpım $z$'nin kuvvetlerine göre sıralanabilir. $n \ge 0$ için $z^n$ kuvveti $j = n + m$'den gelir ve katsayısı şudur:
$$ \sum_{m \ge 0} \frac{(-1)^m}{m! \, (n + m)!} \Big( \frac{x}{2} \Big)^{n + 2m} = J_n(x) . $$
$n < 0$ için $z$ yerine $-1/z$ yazmak sol tarafı değiştirmez, bu yüzden $z^{n}$ katsayısı $(-1)^n J_{-n} = J_n$ olur. $z = 1$ için sol taraf $1$'dir. Tek $n$ için $J_{-n} = -J_n$ olduğundan tek terimler ikişer ikişer sadeleşir ve
$$ 1 = J_0(x) + 2 J_2(x) + 2 J_4(x) + 2 J_6(x) + \cdots . $$ {#eq:frob-bessel-sum}
:::

[@watson1922, Kısım 2.1], @eq:frob-generating eşitliğini $J_n$'nin tanımı olarak alır ve seriyi ve denklemi ondan türetir.

## $J_n$'nin hesaplanması

@eq:frob-bessel-series serisi küçük $x$ için iyidir. $x = 20$ için en büyük terimi yaklaşık $7.6 \cdot 10^6$ iken $J_0(20) = 0.167$ olduğundan kayan noktalı hesap yaklaşık yedi basamak kaybeder. @eq:frob-bessel-three-term indirgeme bağıntısı bunu önler ama doğru yönde işletilmelidir.

::: pitfall pit:frob-forward-recurrence (Bağıntıyı yukarı doğru işletmek)
$J_{n+1} = \frac{2n}{x} J_n - J_{n-1}$ bağıntısı $n$ bakımından ikinci mertebeden doğrusal bir indirgeme bağıntısıdır ve aşağıdaki ikinci tür Bessel fonksiyonları da onu sağlar. $n > x$ için $J_n(x)$ fonksiyonları $n$ büyüdükçe hızla azalırken ikinci türden çözümler büyür. $J_0$ ve $J_1$ içindeki bir hata, büyüyen bir çözümün küçük bir katıdır ve $J_n$'yi bastırır. $x = 1$ için, $J_0(1)$ ve $J_1(1)$'in kesin değerlerinden çift duyarlıkla başlayınca yukarı doğru bağıntı $J_8(1)$'i yalnızca üç doğru basamakla verir ve $J_{10}(1)$ için $2.6 \cdot 10^{-10}$ yerine yanlış işaretli $-6.9 \cdot 10^{-9}$ bulur.
:::

Aşağı doğru roller değişir: $n$ azalırken $J_n$ büyür, diğerleri azalır. Bu yüzden büyük bir $m$ için $J_{m+1} = 0$ ve $J_m$ çok küçük bir sayı olarak başlanır, bağıntı $n = 0$'a kadar aşağı işletilir ve $J_m(x), \dots, J_0(x)$ ile hemen hemen orantılı sayılar elde edilir. Bilinmeyen çarpan @eq:frob-bessel-sum eşitliğinden bulunur.

::: algorithm alg:frob-bessel (Aşağı doğru indirgemeyle Bessel fonksiyonları)
1. girdi: $n \ge 0$ mertebesi ve $x > 0$
2. $x^2 < 4(n + 1)$ ise: yuvarlama hatasının altına inen bir terime kadar @eq:frob-bessel-series toplamını döndürün
3. $\max(n, x)$'ten epey büyük çift bir $m$ seçin ve $f_{m+1} = 0$, $f_m = 10^{-300}$ olsun
4. $k = m, m - 1, \dots, 1$ için: $f_{k-1} = \frac{2k}{x} f_k - f_{k+1}$ olsun ve sayılar $10^{250}$'den büyük olursa saklanan bütün sayıları $10^{250}$'e bölün
5. $f_n / (f_0 + 2 f_2 + 2 f_4 + \cdots + 2 f_m)$ değerini döndürün
:::

`series` paketinin `BesselJ` fonksiyonu, yukarı doğru çift sayıya yuvarlanmış $m = \max(n, x) + 20 + \sqrt{40 \max(n, x)}$ alır ve yalnızca son iki değeri, $f_n$ değerini ve biriken toplamı saklar:

```go file=examples/N4/series/series.go region=bessel
m := int(math.Max(float64(n), x)) + 20 + int(math.Sqrt(40*math.Max(float64(n), x)))
m += m % 2
next, cur := 0.0, 1e-300
norm, jn := 0.0, 0.0
for k := m; k > 0; k-- {
    prev := 2*float64(k)/x*cur - next
    next, cur = cur, prev
    if k-1 == n {
        jn = cur
    }
    if (k-1)%2 == 0 && k-1 > 0 {
        norm += 2 * cur
    }
    if math.Abs(cur) > 1e250 {
        next, cur, norm, jn = next*1e-250, cur*1e-250, norm*1e-250, jn*1e-250
    }
}
norm += cur
return jn / norm
```

Fonksiyonun testleri, $n \le 5$ ve $x \le 20$ için $J_n(x)$ değerlerini $60$ basamaklı kesin aritmetikle hesaplanan seri değerleriyle karşılaştırır. Hepsi $10^{-14}$ içinde uyuşur.

## Tam sayı mertebe için ikinci çözüm

$\nu = n$ tam sayı için $\pm n$ üsleri $2n$ tam sayısı kadar farklıdır ve $n = 0$ için çakışır. @prop:frob-log-case gereğince ikinci çözüm $J_n(x) \ln x$ içerir. $n = 0$ için biçim $y_2 = J_0 \ln x + \sum_{k \ge 1} b_k x^k$'dir ve @exr:frob-bessel-y0, $b_2 = \frac14$ ve $b_4 = -\frac{3}{128}$ değerlerini bulur. Olağan seçim, $J_0$'ın bir katını ve bir çarpanı ekler:
$$ Y_0(x) = \frac{2}{\pi} \Big[ \Big( \ln \frac{x}{2} + \gamma \Big) J_0(x) + \sum_{m \ge 1} \frac{(-1)^{m+1} H_m}{(m!)^2} \Big( \frac{x}{2} \Big)^{2m} \Big] , $$ {#eq:frob-y0}
burada $H_m = 1 + \frac12 + \cdots + \frac1m$ ve $\gamma = 0.5772\ldots$ Euler sabitidir [@olver2026, 10.8.2]. Bu sabitler, büyük $x$ için $Y_0(x)$'i $\sqrt{2/(\pi x)} \sin(x - \pi/4)$'e yaklaştırır. Bu, @sec:frob-bessel-zeros kısmındaki $J_0$'ın büyük $x$ biçiminin kaydırılmış bir kopyasıdır.

$0$ mertebeli bir çözümün türevi, $1$ mertebeli denklemi çözer. Gerçekten, $x y'' + y' + x y = 0$ ise türev almak $x y''' + 2 y'' + x y' + y = 0$ verir ve $u = y'$ ile denklemin kendisinden $y = -u' - u/x$ alınca şu denklem elde edilir:
$$ x u'' + u' + \Big( x - \frac{1}{x} \Big) u = 0 , $$
bu, $\nu = 1$ için $x$'e bölünmüş @eq:frob-bessel denklemidir. $y = J_0$ için bu yine $-J_1$ verir. $Y_1 = -Y_0'$ fonksiyonu, $1$ mertebeli ikinci bir çözümdür. $0$ yakınında $-2/(\pi x)$ gibi davranır, bu yüzden $J_1$'den bağımsızdır. Genel olarak $Y_n$, @eq:frob-y0 gibi bir formülle tanımlanır ve $Y_n$ fonksiyonları $J_n$ ile aynı indirgeme bağıntılarını sağlar [@olver2026, 10.8]. Bunlar ikinci tür Bessel fonksiyonlarıdır. @fig:frob-bessel-y, $Y_0$ ve $Y_1$'i gösteriyor.

::: figure fig:frob-bessel-y {fig=n4-frob-bessel-y width=0.9}
$0 < x \le 20$ için $Y_0$ (sürekli çizgi) ve $Y_1$ (kesikli çizgi) ikinci tür Bessel fonksiyonları. $0$ yakınında $Y_0$, $\frac{2}{\pi} \ln x$ gibi ve $Y_1$, $-\frac{2}{\pi x}$ gibi $-\infty$'a ıraksar. Daha büyük $x$ için çeyrek periyot kaymış olarak $J_0$ ve $J_1$ gibi salınırlar.
:::

::: check chk:frob-bessel
1. @eq:frob-bessel-series ile $J_2$'nin ilk üç terimini bulun ve $J_0 + J_2 = \frac{2}{x} J_1$ eşitliğini $x^2$ mertebesine kadar kontrol edin.
2. @eq:frob-bessel-derivative ile $\int x J_0(x) \, dx = x J_1(x) + C$ olduğunu gösterin.
3. $J_{1/2}$ ve $J_{-1/2}$ fonksiyonlarının bütün pozitif sıfırlarını bulun ve sırayla geldiklerini kontrol edin.
:::
