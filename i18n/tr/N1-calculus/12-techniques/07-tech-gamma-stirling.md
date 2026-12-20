---
title: Gama fonksiyonu, Wallis çarpımı ve Stirling formülü
source: content/N1-calculus/12-techniques/07-tech-gamma-stirling.md
source_hash: "73785c31"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$n! = 1 \cdot 2 \cdots n$ faktöriyeli tam sayılar için tanımlıdır. $(\tfrac12)!$ için doğal bir değer var mıdır? Euler buna has olmayan bir integralle cevap verdi. Aynı fikirler çevresi, $\pi$ için ve $n!$ için iki klasik formül verir.

## Gama fonksiyonu

::: definition def:gamma-function (Gama fonksiyonu)
Bir $x > 0$ gerçek sayısı için **gama fonksiyonu** (gamma function) şudur:
$$ \Gamma(x) = \int_0^\infty t^{x-1} e^{-t} \, dt . $$ {#eq:tech-gamma}
:::

İntegral, $x < 1$ olduğunda iki uçta da has olmayan bir integraldir, her $x$ için de $\infty$ ucunda has olmayan bir integraldir. Her $x > 0$ için yakınsar. İntegrali, @def:improper-converges içindeki gibi 1'de ikiye böleriz. $(0, 1]$ üzerinde $0 < t^{x-1} e^{-t} \le t^{x-1}$ olur ve $\int_0^1 t^{x-1} \, dt$ integrali, @ex:tech-power-integrals örneğinin 2. maddesine göre $p = 1 - x < 1$ ile $x > 0$ için yakınsar. $[1, \infty)$ üzerinde $n \ge x + 1$ olan bir tam sayı alın. O zaman $t \ge 1$ için $t^{x+1} \le t^n$ olur ve @prop:exp-dominates-polynomials gereğince $t \to \infty$ iken $t^n e^{-t} \to 0$ olur. Yani $t \ge t_0$ için $t^{x+1} e^{-t} \le 1$ olan bir $t_0$ vardır, bu da $t^{x-1} e^{-t} \le t^{-2}$ demektir. $[t_0, \infty)$ üzerindeki integral, $t^{-2}$ ile karşılaştırmayla yakınsar. $[1, t_0]$ üzerindeki integral ise sürekli bir fonksiyonun sıradan integralidir.

::: proposition prop:gamma-factorial (Gama fonksiyonu faktöriyeli genişletir)
$\Gamma(1) = 1$ ve her $n \ge 1$ tam sayısı için $\Gamma(n + 1) = n \, \Gamma(n)$. Dolayısıyla her $n \ge 0$ tam sayısı için $\Gamma(n + 1) = n!$.
:::

::: proof
@ex:tech-exponential-tail gereğince $\Gamma(1) = \int_0^\infty e^{-t} \, dt = 1$. $n \ge 1$ olsun. $n \ge 1$ için $t^n e^{-t}$ integrandı $[0, \infty)$ üzerinde süreklidir, bu yüzden integral yalnızca $\infty$ ucunda has olmayan bir integraldir. $[0, b]$ üzerinde $f(t) = t^n$ ve $g(t) = -e^{-t}$ alarak kısmi integrasyon uygulayın:
$$ \int_0^b t^n e^{-t} \, dt = \big[ -t^n e^{-t} \big]_0^b + n \int_0^b t^{n-1} e^{-t} \, dt = -b^n e^{-b} + n \int_0^b t^{n-1} e^{-t} \, dt . $$
$b \to \infty$ iken @prop:exp-dominates-polynomials gereğince $b^n e^{-b} \to 0$ olur ve integraller $\Gamma(n + 1)$ ile $\Gamma(n)$'e yakınsar. $n = 1$ için son integral $\int_0^b e^{-t} \, dt$ olur ve limit yine $\Gamma(1)$'dir. Böylece $\Gamma(n + 1) = n \, \Gamma(n)$ olur ve $\Gamma(1) = 1 = 0!$ değerinden tümevarım $\Gamma(n + 1) = n!$ verir.
:::

::: lean prop:gamma-factorial
:::

$[c, b]$ üzerinde aynı kısmi integrasyon, her $x > 0$ gerçek sayısı için $\Gamma(x + 1) = x \, \Gamma(x)$ verir (@exr:tech-gamma-recursion). @fig:tech-gamma, faktöriyellerden geçen grafiği gösterir.

::: figure fig:tech-gamma {fig=n1-gamma width=0.9}
Gama fonksiyonu $(0, 4.2]$ üzerinde. Fonksiyon $(n, (n - 1)!)$ noktalarından geçer: $(1, 1)$, $(2, 1)$, $(3, 2)$ ve $(4, 6)$. Bundan sonra hızla büyür, $\Gamma(5) = 24$. $(0, \infty)$ üzerindeki en küçük değeri yaklaşık $0.8856$'dır ve $x \approx 1.4616$ civarında alınır. $x = \tfrac12$ noktasında $\sqrt \pi \approx 1.7725$ değerini alır ve $x \to 0^+$ iken $\Gamma(x) \to \infty$.
:::

::: example ex:tech-gamma-half (Yarımdaki değer)
$\Gamma(\tfrac12) = \int_0^\infty t^{-1/2} e^{-t} \, dt$ integralinde, $0 < c < b$ olmak üzere $[c, b]$ üzerinde $t = u^2$ değişken değiştirmesini yapın (@thm:substitution, $g(u) = u^2$, $g'(u) = 2u$):
$$ \int_{c}^{b} t^{-1/2} e^{-t} \, dt = \int_{\sqrt c}^{\sqrt b} \frac{1}{u} e^{-u^2} \cdot 2u \, du = 2 \int_{\sqrt c}^{\sqrt b} e^{-u^2} \, du . $$
$c \to 0^+$ ve $b \to \infty$ iken sağ taraf, @thm:gaussian-integral gereğince $2 \cdot \frac{\sqrt \pi}{2}$'ye yakınsar. Böylece $\Gamma(\tfrac12) = \sqrt \pi$ olur ve özyinelemeyle $(\tfrac12)! = \Gamma(\tfrac32) = \tfrac12 \sqrt \pi \approx 0.8862$ bulunur.
:::

## Wallis çarpımı

$n \ge 0$ için şunu tanımlayalım:
$$ W_n = \int_0^{\pi/2} \sin^n x \, dx . $$
O zaman $W_0 = \pi/2$ ve $W_1 = [-\cos x]_0^{\pi/2} = 1$ olur. $n \ge 2$ için $\sin^{n-1} x \cdot \sin x$ ifadesine $g = -\cos$ alarak kısmi integrasyon uygulayın:
$$ W_n = \big[ -\sin^{n-1} x \cos x \big]_0^{\pi/2} + (n - 1) \int_0^{\pi/2} \sin^{n-2} x \cos^2 x \, dx = (n - 1)(W_{n-2} - W_n) , $$
çünkü $\cos^2 = 1 - \sin^2$ ve sınır terimi 0'dır. Böylece $n W_n = (n - 1) W_{n-2}$ olur ve şunu buluruz:
$$ W_{2n} = \frac\pi2 \cdot \frac{1 \cdot 3 \cdots (2n - 1)}{2 \cdot 4 \cdots (2n)} , \qquad W_{2n+1} = \frac{2 \cdot 4 \cdots (2n)}{3 \cdot 5 \cdots (2n + 1)} . $$ {#eq:tech-wallis-integrals}
Tek indisliler, @ex:ftc-parts-recursion örneğindeki $I_n = \int_0^1 (1 - x^2)^n \, dx$ integralleridir. $x = \cos \theta$ değişken değiştirmesi $I_n = W_{2n+1}$ olduğunu gösterir ve @exr:ftc-wallis-integrals alıştırmasındaki formül de bununla uyuşur. $\pi$ sayısı yalnızca çift indisli olanlarda görünür. İki türü karşılaştırmak $\pi$ için bir çarpım verir.

::: theorem thm:wallis-product (Wallis çarpımı)
$$ \lim_{n \to \infty} \prod_{k=1}^{n} \frac{2k}{2k - 1} \cdot \frac{2k}{2k + 1} = \frac\pi2 , \qquad\text{yani}\qquad \frac21 \cdot \frac23 \cdot \frac43 \cdot \frac45 \cdot \frac65 \cdot \frac67 \cdots = \frac\pi2 . $$ {#eq:tech-wallis-product}
:::

::: proof
$[0, \pi/2]$ üzerinde $0 \le \sin x \le 1$ olduğundan $\sin^{n+1} x \le \sin^n x$ olur ve @thm:integral-properties teoreminin sıralama özelliğiyle $W_{n+1} \le W_n$ bulunur. Buradan $W_{2n+1} \le W_{2n} \le W_{2n-1}$ çıkar. $W_{2n+1} > 0$ ile bölelim ve $W_{2n-1}/W_{2n+1} = (2n + 1)/(2n)$ eşitliğini kullanalım:
$$ 1 \le \frac{W_{2n}}{W_{2n+1}} \le \frac{2n + 1}{2n} . $$
Sıkıştırma teoremiyle $W_{2n}/W_{2n+1} \to 1$ olur. @eq:tech-wallis-integrals gereğince $W_{2n}/W_{2n+1} = \frac\pi2 / P_n$ olur; burada $P_n$, @eq:tech-wallis-product içindeki çarpımın $k = n$'ye kadar olan kısmıdır. Böylece $P_n \to \pi/2$.
:::

Çarpım yavaş yakınsar. İspat $P_n \le \frac\pi2 \le P_n \frac{2n + 1}{2n}$ verir, bu yüzden $n$ çarpandan sonraki hata en fazla $P_n/(2n) < \frac{\pi}{4n}$ olur. $n = 10$ için $P_{10} \approx 1.5339$ ve $\pi/2 \approx 1.5708$ olur, hata yaklaşık $0.037$'dir.

## Stirling formülü

$n!$ ne kadar büyüktür? Logaritma çarpımı toplama çevirir: $\ln n! = \sum_{k=1}^n \ln k$. @sec:tech-integral-test bu tür toplamları integrallerle karşılaştırır. Burada karşılaştırma, $\ln$ fonksiyonunun içbükey grafiği altındaki yamuklarla yapılır. @fig:tech-stirling-ratio sonucu gösterir.

::: theorem thm:stirling (Stirling formülü)
$$ \lim_{n \to \infty} \frac{n!}{\sqrt{2\pi n} \, (n/e)^n} = 1 . $$ {#eq:tech-stirling}
Ayrıca oran $n$ arttıkça azalır, bu yüzden her $n \ge 1$ için $n! \ge \sqrt{2\pi n} \, (n/e)^n$ olur.
:::

::: proof
Adım 1: yamuklar. $\ln$ fonksiyonu $(0, \infty)$ üzerinde içbükeydir, çünkü $\ln'' x = -1/x^2 < 0$ (@prop:convex-second-derivative). $k \ge 1$ için şunu tanımlayalım:
$$ a_k = \int_k^{k+1} \ln x \, dx - \frac{\ln k + \ln(k + 1)}{2} , $$
yani $\ln$ grafiği ile $[k, k + 1]$ üzerindeki kirişi arasındaki alan. İçbükey bir grafik kirişlerinin üstünde kaldığından $a_k \ge 0$. Grafik ayrıca $m = k + \tfrac12$ noktasındaki teğetinin altında kalır, yani $[k, k + 1]$ üzerinde $\ln x \le \ln m + (x - m)/m$ olur (@prop:convex-second-derivative, madde 3, $-\ln$ için uygulanmış). Doğrusal terimin $[k, k + 1]$ üzerindeki integrali 0'dır, bu yüzden şunu elde ederiz:
$$ a_k \le \ln\big( k + \tfrac12 \big) - \frac{\ln k + \ln(k + 1)}{2} = \frac12 \ln \Big( 1 + \frac{1}{4k(k + 1)} \Big) \le \frac{1}{8k(k + 1)} , $$
burada son adımda $\ln(1 + u) \le u$ kullanılır, bu da $e^u \ge 1 + u$ demektir (@prop:elem-exp-positive). Teleskopik toplamla $\sum_{k \ge 1} \frac{1}{k(k + 1)} = 1$ olduğundan $\sum_{k \ge 1} a_k$ yakınsar ve toplamı $A \le \tfrac18$ olur.

Adım 2: toplam. @sec:tech-table içindeki $x \ln x - x$ ters türevi $\int_1^n \ln x \, dx = n \ln n - n + 1$ verir. $[1, n]$ üzerindeki yamukların alanları toplamı $\sum_{k=1}^{n-1} \frac{\ln k + \ln(k + 1)}{2} = \ln n! - \frac12 \ln n$ eder. Böylece şunu elde ederiz:
$$ \sum_{k=1}^{n-1} a_k = n \ln n - n + 1 - \ln n! + \frac12 \ln n . $$
$s_n = \dfrac{n! \, e^n}{n^{n + 1/2}}$ olsun. Son eşitlik $\ln s_n = 1 - \sum_{k=1}^{n-1} a_k$ olduğunu söyler. Dolayısıyla $(s_n)$ azalır ve $s_n \to C = e^{1 - A}$ olur; burada $C \ge e^{7/8} > 0$.

Adım 3: sabit. $s_n$ tanımından $n! = s_n \, n^{n + 1/2} e^{-n}$ ve $(2n)! = s_{2n} (2n)^{2n + 1/2} e^{-2n}$ olur. Bunları Wallis çarpımının denetlediği bir kesre koyalım:
$$ \frac{2^{2n} (n!)^2}{(2n)! \sqrt n} = \frac{2^{2n} s_n^2 \, n^{2n+1} e^{-2n}}{s_{2n} \, 2^{2n + 1/2} \, n^{2n + 1/2} e^{-2n} \sqrt n} = \frac{s_n^2}{\sqrt 2 \, s_{2n}} \to \frac{C}{\sqrt 2} . $$
Öte yandan @eq:tech-wallis-product içindeki çarpım $P_n = \frac{2^{4n} (n!)^4}{((2n)!)^2 (2n + 1)}$ olur. Bunu $\prod (2k)^2 = (2^n n!)^2$ ve $\prod (2k - 1)(2k + 1) = \frac{(2n)! \, (2n + 1)!}{(2^n n!)^2}$ yazarak kontrol edin. Böylece şunu elde ederiz:
$$ \Big( \frac{2^{2n} (n!)^2}{(2n)! \sqrt n} \Big)^2 = P_n \cdot \frac{2n + 1}{n} \to \frac\pi2 \cdot 2 = \pi . $$
Dolayısıyla $C^2/2 = \pi$ ve $C = \sqrt{2\pi}$. Son olarak $\frac{n!}{\sqrt{2\pi n} (n/e)^n} = \frac{s_n}{\sqrt{2\pi}}$ olur ve bu oran azalarak 1'e yakınsar.
:::

::: figure fig:tech-stirling-ratio {fig=n1-stirling-ratio width=0.9}
$n = 1, \dots, 20$ için $n! / \big( \sqrt{2\pi n} \, (n/e)^n \big)$ oranı (noktalar). Oran $e/\sqrt{2\pi} \approx 1.0844$ değerinden başlar ve azalarak 1'e yakınsar. Kesikli eğri, @exr:tech-stirling-bounds alıştırmasındaki $e^{1/(12n)}$ üst sınırıdır. $n = 10$ için oran yaklaşık $1.00837$'dir, yani formül $\%1$'den az yanılır.
:::

Formülün hatası mutlak değil, göreli bir hatadır. $n = 10$ için $10! = 3\,628\,800$ ve $\sqrt{20\pi} (10/e)^{10} \approx 3\,598\,696$ olur. Fark yaklaşık 30 000'dir ama $10!$'in $\%1$'inden azdır. Göreli hata $\frac{1}{12n}$'e yakındır ve @exr:tech-stirling-bounds alıştırması $e^{1/(12n)}$ sınırını ispatlar. Stirling formülü, binom katsayılarının ve olasılıkların büyüklüğüne ilişkin soruları cevaplar. Örneğin $\binom{2n}{n} \approx \frac{4^n}{\sqrt{\pi n}}$ (@exr:tech-central-binomial), dolayısıyla hilesiz bir madenî paranın $2n$ atışında tam $n$ tura gelme olasılığı yaklaşık $1/\sqrt{\pi n}$'dir.

::: check chk:tech-gamma-stirling
1. $\Gamma(4)$ değerini ve $\int_0^\infty t^3 e^{-2t} \, dt$ integralini hesaplayın.
2. @eq:tech-wallis-integrals ile $W_4$ ve $W_5$ değerlerini hesaplayın.
3. Stirling formülüyle $20!$ değerini tahmin edin ve $20! \approx 2.4329 \times 10^{18}$ ile karşılaştırın.
:::
