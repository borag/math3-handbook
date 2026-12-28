---
title: İkiye bölme ve yakınsamanın hızı
source: content/N1-calculus/13-numerical/02-num-bisection.md
source_hash: "37549304"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 6, $f(x) = x^3 - x - 1$ fonksiyonunun $p = 1.3247\ldots$ kökünü $[1, 2]$ üzerinde ikiye bölme ile buldu: @alg:bisection algoritmasının 20 adımı, uzunluğu $2^{-20} < 10^{-6}$ olan bir aralık verir. @fig:num-digits içinde orta noktaların hataları düzenli bir biçimde azalmaz: 10 adımdan sonraki orta nokta, 11 adımdan sonraki orta noktadan $p$'ye daha yakındır. Sınır ise düzenli bir biçimde azalır.

::: proposition prop:bisection-rate (İkiye bölmenin hızı)
$f$, $[a, b]$ üzerinde sürekli olsun ve $f(a) < 0 < f(b)$ olsun. $m_n$, @alg:bisection algoritmasının $n$ kez ikiye bölmeden sonra elde ettiği $[a_n, b_n]$ aralığının orta noktası olsun ve $[a_0, b_0] = [a, b]$ olsun. O zaman $[a, b]$ içinde $f$'nin öyle bir $p$ kökü vardır ki
$$ \lvert m_n - p \rvert \le \frac{b - a}{2^{n+1}} \qquad \text{şu değerlerin her biri için: } n \ge 0 . $$ {#eq:num-bisection-rate}
:::

::: proof
Aralıklar iç içedir, $[a_{n+1}, b_{n+1}] \subseteq [a_n, b_n]$, ve $b_n - a_n = (b - a)/2^n$ olur. @thm:intermediate-value teoreminin ispatı, aralıkların tek bir ortak $p$ noktası olduğunu ve $f(p) = 0$ olduğunu gösterir. $p$ ve $m_n$ ikisi de $[a_n, b_n]$ içinde yer aldığı ve $m_n$ bu aralığın orta noktası olduğu için $\lvert m_n - p \rvert \le (b_n - a_n)/2 = (b - a)/2^{n+1}$ olur.
:::

::: lean prop:bisection-rate
:::

$B_n = (b - a)/2^{n+1}$ sınırı $B_{n+1} = B_n/2$ eşitliğini sağlar. Her adımda sabit bir çarpanla küçülen bir sınır, pratikte işe yarayan en yavaş hızdır. Sonraki tanım, bu tür hızları adlandırır. Burada $e_n = x_n - p$, $n$'inci terimin hatasıdır.

::: definition def:order-of-convergence (Yakınsama mertebesi)
$x_n \to p$ ve $e_n = x_n - p$ olsun. Şu eşitsizliği sağlayan bir $C > 0$ sabiti ve bir $N$ indeksi varsa dizinin **yakınsama mertebesi** (order of convergence) $q \ge 1$'dir:
$$ \lvert e_{n+1} \rvert \le C \lvert e_n \rvert^q \qquad \text{şu değerlerin her biri için: } n \ge N , $$ {#eq:num-order}
burada $q = 1$ için $C < 1$ isteriz. Mertebe 1'e $C$ oranıyla **doğrusal yakınsama** (linear convergence), mertebe 2'ye **karesel yakınsama** (quadratic convergence) denir.
:::

::: lean def:order-of-convergence
:::

::: example ex:num-orders (Yakınsama mertebeleri)
1. $x_n = 2^{-n}$, $e_{n+1} = e_n/2$ ile $0$'a yakınsar: doğrusaldır ve oranı $\tfrac12$'dir. İkiye bölmenin $B_n$ sınırları da aynı biçimde davranır.
2. $x_n = 2^{-2^n}$, $e_{n+1} = 2^{-2^{n+1}} = e_n^2$ ile 0'a yakınsar: karesel yakınsamadır ve $C = 1$'dir. Doğru ikili basamak sayısı her adımda ikiye katlanır.
3. Örnek olmayan bir durum: $x_n = 1/n$, 0'a yakınsar ama $e_{n+1}/e_n = n/(n+1) \to 1$ olduğu için yeterince büyük bütün $n$ değerlerinde işe yarayan bir $C < 1$ yoktur. Yakınsama doğrusaldan yavaştır.
:::

$d_n = -\log_{10} \lvert e_n \rvert$, doğru ondalık basamak sayısı olsun. @eq:num-order eşitsizliğinin $-\log_{10}$'unu alınca şu bulunur:
$$ d_{n+1} \ge q \, d_n - \log_{10} C . $$ {#eq:num-digits}
$q = 1$ için her adım en az $-\log_{10} C > 0$ basamak ekler: ikiye bölmenin $\tfrac12$ oranı için $\log_{10} 2 \approx 0.30$ basamak, yani her ondalık basamak için yaklaşık $3.3$ adım. $q = 2$ için her adım basamakları yaklaşık ikiye katlar.

İkiye bölmenin sınırı, işaret değiştiren her sürekli $f$ için ilk adımdan itibaren geçerlidir. Sonraki kısımlardaki daha hızlı yöntemlerde bu özellik yoktur. Kökün yakınında $f(m)$ için hesaplanan değer küçüktür ve yuvarlama hatası değerden büyük olabilir, bu yüzden hesaplanan işaret yanlış olabilir. Sonraki önerme, nelerin doğru kaldığını gösterir.

::: proposition prop:num-bisection-rounding (Hesaplanan fonksiyonla ikiye bölme)
$f$, $[a, b]$ üzerinde sürekli olsun ve $F$, her $x$ için $\lvert F(x) - f(x) \rvert \le \eta$ olacak biçimde $[a, b]$ üzerinde bir fonksiyon olsun. $F$'yi, $f$'yi hesaplayan program olarak düşünün. @alg:bisection algoritmasını, $f$'nin işaretleri yerine $F$'nin işaretleriyle, $F(a) < 0 < F(b)$ durumundan başlayarak çalıştırın ve algoritmanın $n$ adımdan sonraki aralığı $[a_n, b_n]$ olsun.

1. $[a_n, b_n]$ içinde $\lvert f(c) \rvert \le \eta$ olan bir $c$ noktası vardır.
2. Ayrıca $f(a) < 0 < f(b)$ ise ve $f$, $(a, b)$ üzerinde türevlenebilir olup her $x$ için $\lvert f'(x) \rvert \ge \mu > 0$ ise, $f$'nin $[a, b]$ içinde tek bir $p$ kökü vardır ve $[a_n, b_n]$ aralığının orta noktası $m_n$ şu eşitsizliği sağlar:
$$ \lvert m_n - p \rvert \le \frac{b - a}{2^{n+1}} + \frac{\eta}{\mu} . $$ {#eq:num-bisection-computed}
:::

::: proof
1. Döngü $F(a_n) < 0 \le F(b_n)$ koşulunu korur. Dolayısıyla $f(a_n) < F(a_n) + \eta < \eta$ ve $f(b_n) \ge F(b_n) - \eta \ge -\eta$ olur. $\lvert f(a_n) \rvert \le \eta$ ise $c = a_n$ alın. $\lvert f(b_n) \rvert \le \eta$ ise $c = b_n$ alın. Geriye kalan durumda $f(a_n) < -\eta$ ve $f(b_n) > \eta$ olur ve @thm:intermediate-value teoremi, $[a_n, b_n]$ içinde $f(c) = 0$ olan bir $c$ verir.
2. @thm:intermediate-value teoremi bir $p$ kökü verir. $[a, b]$ içinde $x < y$ için ortalama değer teoremi (@thm:mean-value), aralarında $\lvert f(y) - f(x) \rvert = \lvert f'(\xi) \rvert (y - x) \ge \mu (y - x)$ olacak biçimde bir $\xi$ verir. Dolayısıyla $f$ birebirdir ve $p$ onun tek köküdür. Madde 1'deki $c$ noktası için
$$ \mu \lvert c - p \rvert \le \lvert f(c) - f(p) \rvert = \lvert f(c) \rvert \le \eta , $$
yani $\lvert c - p \rvert \le \eta/\mu$ olur. $c$ ve $m_n$ ikisi de $[a_n, b_n]$ içinde olduğu için $\lvert m_n - c \rvert \le (b - a)/2^{n+1}$ olur ve üçgen eşitsizliği sınırı verir.
:::

::: lean prop:num-bisection-rounding
:::

Demek ki yuvarlamalı ikiye bölme kökü $\eta/\mu$ hatası farkıyla bulur, daha iyisini bulamaz. $[1, 2]$ üzerinde $f(x) = x^3 - x - 1$ için $f'(x) = 3x^2 - 1 \ge 2$ olur, yani $\mu = 2$'dir. `x*x*x - x - 1` ifadesindeki dört işlemin yuvarlamalarını saymak, @prop:num-rounding önermesindeki $u = 2^{-53}$ birim yuvarlama ile $\eta = 30u < 4 \cdot 10^{-15}$ sınırını verir. $[1, 2]$ içindeki çok sayıda noktada yapılan bir test, yaklaşık $11.5u$'ya kadar hatalar buldu. Böylece orta noktaların $p$'ye uzaklığı $2 \cdot 10^{-15}$ değerinin altına iner ve sonraki adımlar bu sınırı iyileştirmez. $f$'nin yalnızca hesaplanan değerlerini gören her yöntem aynı sınıra takılır.

$f'$ kökün yakınında küçükse $\eta/\mu$ büyüktür: grafik neredeyse yataydır ve birçok noktanın değeri yuvarlama hatasından küçüktür. $f(p) = f'(p) = 0$ olan bir çift katlı kök en kötü durumdur (@exr:num-double-root).

::: pitfall pit:num-tolerance (Kayan nokta aralığının altında bir tolerans)
$b - a \le 10^{-20}$ olduğunda duran bir döngü, $1.3$ civarındaki bir kök için hiç durmaz. Orada kayan noktalı sayılar birbirinden $2^{-52} \approx 2.2 \cdot 10^{-16}$ uzaklıktadır. Bu yüzden yaklaşık 52 adımdan sonra $a$ ve $b$ komşu olur ve hesaplanan orta nokta $a$'ya ya da $b$'ye eşit çıkar. Güvenli bir döngü, @eq:int-bisection-steps içinde olduğu gibi adımlarını sayar ya da orta nokta bir uç noktaya eşit olunca durur.
:::

::: check chk:num-bisection
1. $[1, 2]$ üzerinde @eq:num-bisection-rate sınırını $10^{-9}$'dan küçük yapmak için kaç ikiye bölme adımı gerekir?
2. Bir dizi $\lvert e_{n+1} \rvert \le 10 \lvert e_n \rvert^2$ ve $\lvert e_0 \rvert = 10^{-2}$ koşullarını sağlıyor. $\lvert e_3 \rvert$ için bir sınır bulun.
3. $x_n = 3^{-n^2}$ dizisi 0'a doğrusal yakınsar mı? Karesel yakınsar mı?
:::
