---
title: Çözümler
source: content/N1-calculus/08-mean-value/solutions.md
source_hash: "3476f361"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:mvt-fermat
1. $f'(x) = 3x^2 - 3$ ve $(0, 2)$ içinde kritik nokta 1'dir. Değerler $f(0) = 0$, $f(1) = -2$ ve $f(2) = 2$'dir. En büyük değer 2'dir ve 2'de alınır. En küçük değer $-2$'dir ve 1'de alınır.
2. $f'(x) = 4x^3 - 4x = 4x(x - 1)(x + 1)$ ve kritik noktalar $-1$, 0 ve 1'dir. $f(x) + 1 = (x^2 - 1)^2 \ge 0$ olduğundan fonksiyonun $-1$ ve 1'de bir minimumu vardır, hatta bu minimum globaldir ve değeri $-1$'dir. $|x| < \sqrt2$ için $f(x) = x^2(x^2 - 2) \le 0 = f(0)$ olur, bu yüzden 0 bir yerel maksimumdur.
3. Fermat kuralı, tanım kümesinde $c$ çevresinde açık bir aralık ister ve 1, $[0, 1]$ aralığının bir uç noktasıdır. İspat, $c$'nin iki yanındaki noktaları kullanır.
:::

::: answer chk:mvt-rolle
1. Polinom sürekli ve türevlenebilirdir ve $f(0) = 0 = f(2)$ olur. $f'(x) = 2x - 2$ yalnızca $c = 1$ için 0'dır.
2. $f(x) = x^3 + 2x + 1$ olsun. O zaman $f(-1) = -2 < 0 < 1 = f(0)$ olur, bu yüzden @thm:intermediate-value, $(-1, 0)$ içinde bir kök verir. $f'(x) = 3x^2 + 2 > 0$ olduğundan Rolle teoremi en fazla bir köke izin verir.
3. $x \ne 0$ için $f'(x) = -\tfrac23 x^{-1/3} \ne 0$ olur. 0'da fark bölümü $-h^{2/3}/h = -h^{-1/3}$'tür ve bu sınırlı değildir, bu yüzden $f'(0)$ yoktur. Dolayısıyla böyle bir $c$ yoktur. Sağlanmayan varsayım, $(-1, 1)$ üzerinde türevlenebilirliktir.
:::

::: answer chk:mvt-mean-value
1. Kirişin eğimi $(27 - 0)/3 = 9$'dur ve $3c^2 = 9$ denklemi $c = \sqrt3$ verir. Bu, $(0, 3)$ içindeki tek çözümdür.
2. $x > 0$ için teoremi $[0, x]$ üzerinde $\sqrt{1 + t}$ fonksiyonuna uygularsak $0 < c < x$ olmak üzere $\sqrt{1 + x} - 1 = x/\big(2\sqrt{1 + c}\big)$ buluruz. $\sqrt{1 + c} > 1$ olduğundan bu değer $x/2$'den küçüktür.
3. $f(t)$, $[0, \tfrac76]$ üzerinde $t$ saat sonra kilometre cinsinden alınan yol olsun. Ortalama hız $100/\tfrac76 = \tfrac{600}7 > 85.7$'dir. Ortalama değer teoremine göre bir $c$ anında $f'(c) = \tfrac{600}7$ olur.
:::

::: answer chk:mvt-consequences
1. Türev $3x^2 + 1$ pozitiftir, bu yüzden fonksiyon @prop:derivative-sign-monotone gereğince kesin artandır.
2. $f'(x) = 3x^2 - 12 = 3(x - 2)(x + 2)$. Fonksiyon $(-\infty, -2]$ ve $[2, \infty)$ üzerinde artar, $[-2, 2]$ üzerinde azalır. Yerel maksimumu $f(-2) = 16$, yerel minimumu $f(2) = -16$'dır.
3. $(x^2 + x)' = 2x + 1$ olduğundan @cor:mvt-same-derivative gereğince $f(x) = x^2 + x + C$ olur ve $f(0) = 3$ koşulu $f(x) = x^2 + x + 3$ verir.
:::

::: answer chk:mvt-darboux
1. Hayır. $[-1, 1]$ üzerinde $f'(-1) = 0$ ve $f'(1) = 1$ olurdu ve @prop:darboux gereğince $\tfrac12$ değeri bu ikisinin arasında alınırdı. Alınmıyor.
2. $x > 0$ için $f'(x) = 3x^2$, $x < 0$ için $f'(x) = -3x^2$'dir. İkisi de $x \to 0$ iken 0'a yakınsar ve $f$, 0'da süreklidir. Her iki yandan @prop:mvt-derivative-limit uygulanırsa $f'(0) = 0$ bulunur.
3. 0 değeri, $f'(0) = -1$ ile $f'(2) = 3$ arasında kesin olarak yer alır. @prop:darboux önermesini $[0, 2]$ üzerinde uygulayın.
:::

::: answer chk:mvt-lhopital
1. Türevlerin oranı $\tfrac13 (1 + x)^{-2/3}$'tür ve $\tfrac13$'e yakınsar.
2. Türevlerin oranı $4x^3/(3x^2)$'dir ve $\tfrac{32}{12} = \tfrac83$'e yakınsar.
3. $f(x) = (1 + x)^{1/2} - 1 - x/2 + x^2/8$ ve $g(x) = x^3$ olsun. O zaman $f'(x) = \tfrac12 (1 + x)^{-1/2} - \tfrac12 + \tfrac x4$, $f''(x) = -\tfrac14 (1 + x)^{-3/2} + \tfrac14$ ve $f'''(x) = \tfrac38 (1 + x)^{-5/2}$ olur. $f$, $f'$, $f''$ fonksiyonları 0'da 0'a yakınsar ve $g' = 3x^2$, $g'' = 6x$, $x \ne 0$ için 0 değildir. Son oran $f'''/g''' = \tfrac38 (1 + x)^{-5/2}/6$, $\tfrac1{16}$'e yakınsar ve ilk oran da öyle.
:::

::: answer chk:mvt-convex
1. Evet. İkinci türev $12x^2 \ge 0$'dır, bu yüzden fonksiyon @prop:convex-second-derivative gereğince dışbükeydir.
2. İkinci türev $6x$'tir. Bu yüzden $x^3 - 3x$, $(0, \infty)$ üzerinde dışbükey, $(-\infty, 0)$ üzerinde içbükeydir.
3. $x^2$ için Jensen eşitsizliğini $\tfrac13$ ağırlıklarıyla uygularsak $\big((a + b + c)/3\big)^2 \le (a^2 + b^2 + c^2)/3$ buluruz. 9 ile çarpın.
:::

::: answer chk:mvt-sketch
1. $f'(x) = 4x^3 - 12x^2 = 4x^2(x - 3)$ olur ve bu, $x \le 3$ için $\le 0$, $x > 3$ için $> 0$'dır. Yani $f$, $(-\infty, 3]$ üzerinde azalır, $[3, \infty)$ üzerinde artar ve minimumu $f(3) = -27$'dir. Sonra $f''(x) = 12x^2 - 24x = 12x(x - 2)$ olur. Böylece $f$, $(-\infty, 0]$ ve $[2, \infty)$ üzerinde dışbükey, $[0, 2]$ üzerinde içbükeydir. Büküm noktaları 0 ve 2'dir ve $f(0) = 0$, $f(2) = -16$'dır. $x \to \pm\infty$ iken $f(x) \to \infty$ olur.
2. Hayır. $f(x) = x^3(x - 4)$ olduğundan $x < 0$ için $f(x) > 0$ ve $0 < x < 4$ için $f(x) < 0$'dır. 0 noktası yatay teğetli bir büküm noktasıdır.
:::

## Alıştırmalar

::: solution exr:mvt-extrema-practice
1. $f'(x) = 3x^2 - 12x + 9 = 3(x - 1)(x - 3)$. Değerler $f(0) = 0$, $f(1) = 4$, $f(3) = 0$ ve $f(4) = 4$'tür. En büyük değer 4'tür ve 1 ile 4'te alınır. En küçük değer 0'dır ve 0 ile 3'te alınır.
2. $f'(x) = 1 - 4/x^2$ ve bu, 2'de 0'dır. Değerler $f(1) = 5$, $f(2) = 4$ ve $f(4) = 5$'tir. En büyük değer 5'tir ve 1 ile 4'te alınır. En küçük değer 4'tür ve 2'de alınır.
3. $(-1, 1)$ üzerinde $f'(x) = \sqrt{1 - x^2} - x^2/\sqrt{1 - x^2} = (1 - 2x^2)/\sqrt{1 - x^2}$ olur ve bu, $\pm 1/\sqrt2$'de 0'dır. Değerler $f(\pm 1/\sqrt2) = \pm\tfrac12$ ve $f(\pm 1) = 0$'dır. En büyük değer $\tfrac12$'dir ve $1/\sqrt2$'de alınır. En küçük değer $-\tfrac12$'dir ve $-1/\sqrt2$'de alınır.
:::

::: solution exr:mvt-rolle-practice
1. $f(1) = 0 = f(3)$ ve $f'(x) = 2x - 4$ olduğundan $c = 2$.
2. Kirişin eğimi $(6 - 0)/2 = 3$'tür ve $3c^2 - 1 = 3$ denklemi $c = 2/\sqrt3 \approx 1.155$ verir.
3. Kirişin eğimi $(\tfrac13 - 1)/2 = -\tfrac13$'tür ve $-1/c^2 = -\tfrac13$ denklemi $c = \sqrt3$ verir.
4. Kirişin eğimi $(2 - 1)/3 = \tfrac13$'tür ama $f'$ değeri $-1$ ya da $1$'dir. Böyle bir $c$ yoktur. $|x|$ fonksiyonu $0 \in (-1, 2)$ noktasında türevlenebilir olmadığından teorem uygulanamaz.
:::

::: solution exr:mvt-bounds
1. $[1, \infty)$ üzerinde $1/(2\sqrt x)$ türevi en fazla $\tfrac12$'dir. @prop:mvt-lipschitz önermesini $M = \tfrac12$ ile uygulayın.
2. Ortalama değer teoremini $[27, 28]$ üzerinde $\sqrt[3]{x}$ fonksiyonuna uygularsak $27 < c < 28$ olmak üzere $\sqrt[3]{28} - 3 = \tfrac13 c^{-2/3}$ buluruz. Burada $9 = 27^{2/3} < c^{2/3} < 28^{2/3} < 64^{2/3} = 16$ olur. Bu yüzden $\tfrac1{48} < \tfrac13 c^{-2/3} < \tfrac1{27}$.
3. $x \ne y$ için bunların arasında $|\sin x - \sin y| = |\cos c|\,|x - y| \le |x - y|$ olacak şekilde bir $c$ vardır.
:::

::: solution exr:mvt-monotone-practice
1. $f'(x) = 3x^2 - 6x - 9 = 3(x - 3)(x + 1)$. Fonksiyon $(-\infty, -1]$ ve $[3, \infty)$ üzerinde artar, $[-1, 3]$ üzerinde azalır. Yerel maksimumu $f(-1) = 6$, yerel minimumu $f(3) = -26$'dır.
2. $f'(x) = 4x^3 - 16x = 4x(x - 2)(x + 2)$. Fonksiyon $(-\infty, -2]$ ve $[0, 2]$ üzerinde azalır, $[-2, 0]$ ve $[2, \infty)$ üzerinde artar. Yerel minimumları $f(\pm 2) = -16$, yerel maksimumu $f(0) = 0$'dır.
3. $f'(x) = (4 - x^2)/(x^2 + 4)^2$. Fonksiyon $(-\infty, -2]$ ve $[2, \infty)$ üzerinde azalır, $[-2, 2]$ üzerinde artar. Yerel minimumu $f(-2) = -\tfrac14$, yerel maksimumu $f(2) = \tfrac14$'tür.
4. $5x^4 + 3x^2 + 1 \ge 1$ türevi pozitiftir, bu yüzden @prop:derivative-sign-monotone uygulanır.
:::

::: solution exr:mvt-lhopital-practice
1. Kural $(3x^2 - 3)/(2x - 2)$ verir. Bu da yine $0/0$ biçimindedir ve bir kez daha uygulayınca $6x/2 \to 3$ olur. Yani limit 3'tür. Kontrol için: oran $(x - 1)^2(x + 2)/(x - 1)^2 = x + 2$'dir.
2. Türevlerin oranı $\tfrac12 (1 + x)^{-1/2} + \tfrac12 (1 - x)^{-1/2}$'dir ve 1'e yakınsar.
3. Türevlerin oranı $\tfrac13 x^{-2/3}$'tür ve $\tfrac13 \cdot \tfrac14 = \tfrac1{12}$'e yakınsar.
4. Türevlerin oranı $3\cos 3x/(5\cos 5x)$'tir ve $\tfrac35$'e yakınsar.
:::

::: solution exr:mvt-poly-roots
1. $n = 0$ için polinom 0 olmayan bir sabittir ve kökü yoktur. İddia $n$ için doğru olsun ve $p$ polinomunun derecesi $n + 1$ olsun. $p$'nin $r_0 < r_1 < \dots < r_{n+1}$ olmak üzere $n + 2$ kökü olduğunu varsayalım. Her $[r_{i-1}, r_i]$ üzerinde @thm:rolle gereğince $p'$ türevinin, $n + 1$ tane $(r_{i-1}, r_i)$ açık aralığının her birinde bir kökü vardır ve bu kökler birbirinden farklıdır. Ama $p'$ polinomunun derecesi $n$'dir ve $a$, $p$'nin baş katsayısı ise $p'$ polinomunun baş katsayısı $(n + 1)a \ne 0$'dır. Bu, $n$ için iddiayla çelişir.
2. $f(x) = x^4 + 4x + c$ olsun. O zaman $f'(x) = 4x^3 + 4 = 4(x + 1)(x^2 - x + 1)$ olur ve $x^2 - x + 1 = (x - \tfrac12)^2 + \tfrac34 > 0$'dır. Yani $f'$ türevinin tek kökü $-1$'dir. $f$'nin üç kökü olsaydı Rolle teoremi $f'$ için iki kök verirdi.
:::

::: solution exr:mvt-exp-unique
1. $f$ süreklidir, bu yüzden @thm:extreme-value gereğince $|f|$, $[0, \tfrac12]$ üzerinde bir en büyük değer $M$ alır. $0 < x \le \tfrac12$ için ortalama değer teoremi, $f(x) = f(x) - f(0) = f'(\xi) x = f(\xi) x$ olacak şekilde bir $\xi \in (0, x)$ verir. Bu yüzden $|f(x)| \le M \cdot \tfrac12$ olur. Soldaki en büyük değeri alırsak $M \le M/2$ bulunur, yani $M = 0$.
2. $[0, k/2]$ üzerinde $f = 0$ olduğunu varsayalım. $[k/2, (k + 1)/2]$ üzerinde aynı akıl yürütme, $f(0) = 0$ yerine $f(k/2) = 0$ ile orada $f = 0$ verir. Tümevarımla $[0, \infty)$ üzerinde $f = 0$ olur. $[-\tfrac12, 0]$ üzerinde teorem aynı şekilde $|f(x)| = |f(\xi)|\,|x| \le M/2$ verir ve sola doğru tümevarım $(-\infty, 0]$ üzerinde $f = 0$ verir.
3. $f' = f$ ve $g' = g$ ise ve $f(0) = g(0)$ ise $h = f - g$ için $h' = h$ ve $h(0) = 0$ olur. Madde 2'ye göre $h = 0$.
:::

::: solution exr:mvt-inequalities
1. $g(x) = 1 + \tfrac x2 - \sqrt{1 + x}$ olsun. O zaman $g(0) = 0$ ve $x \ge 0$ için $g'(x) = \tfrac12 - \tfrac1{2\sqrt{1 + x}} \ge 0$ olur, bu yüzden $[0, \infty)$ üzerinde $g \ge 0$. $h(x) = \sqrt{1 + x} - 1 - \tfrac x2 + \tfrac{x^2}8$ olsun. O zaman $h(0) = 0$, $h'(x) = \tfrac1{2\sqrt{1 + x}} - \tfrac12 + \tfrac x4$ ve $h'(0) = 0$ olur, $x \ge 0$ için de $h''(x) = \tfrac14 - \tfrac14 (1 + x)^{-3/2} \ge 0$'dır. Yani $h'$ artar ve $h' \ge 0$ olur, sonra $h$ artar ve $h \ge 0$ olur.
2. Ortalama değer teoremini $[a, b]$ üzerinde $\sqrt x$ fonksiyonuna uygularsak $a < c < b$ olmak üzere $\sqrt b - \sqrt a = (b - a)/(2\sqrt c)$ buluruz ve $\sqrt a < \sqrt c < \sqrt b$'dir.
3. $(-1, \infty)$ üzerinde $g(x) = (1 + x)^r - 1 - rx$ olsun. @cor:der-rational-power ve zincir kuralına göre $g'(x) = r\big((1 + x)^{r - 1} - 1\big)$ olur. $r = 1$ için $g = 0$. $r > 1$ için $t^{r - 1}$ fonksiyonunun $(0, \infty)$ üzerindeki türevi $(r - 1)t^{r - 2} > 0$'dır, bu yüzden kesin artandır ve 1'de değeri 1'dir. Böylece $(-1, 0)$ üzerinde $g' < 0$, $(0, \infty)$ üzerinde $g' > 0$ olur ve $g(x) \ge g(0) = 0$.
:::

::: solution exr:mvt-cauchy-practice
1. Teorem $(8 - 1) \cdot 2c = (4 - 1) \cdot 3c^2$ ister, yani $14c = 9c^2$ ve $c = \tfrac{14}9 \approx 1.556$.
2. $f$ için $3c_1^2 = 7$ denklemi $c_1 = \sqrt{7/3} \approx 1.528$ verir. $g$ için $2c_2 = 3$ denklemi $c_2 = 1.5$ verir. $f(2) - f(1) = f'(c_1)$ değerini $g(2) - g(1) = g'(c_2)$ değerine bölersek $\tfrac73 = 3c_1^2/(2c_2)$ buluruz. İki nokta farklıdır ve $c_1 = c_2 = c$ alınırsa $3c/2 = \tfrac73$ denklemi madde 1'deki $\tfrac{14}9$ noktasını verir; ayrı ayrı iki teoremin hiçbiri bunu vermez.
:::

::: solution exr:mvt-convex-practice
1. $(x^4 - 6x^2)'' = 12x^2 - 12 = 12(x - 1)(x + 1)$. Fonksiyon $(-\infty, -1]$ ve $[1, \infty)$ üzerinde dışbükey, $[-1, 1]$ üzerinde içbükeydir ve büküm noktaları $\pm 1$'dir. $f(x) = 1/(1 + x^2)$ için $f'(x) = -2x(1 + x^2)^{-2}$ ve
$$ f''(x) = \frac{-2(1 + x^2) + 8x^2}{(1 + x^2)^3} = \frac{6x^2 - 2}{(1 + x^2)^3} . $$
Yani $f$, $|x| \ge 1/\sqrt3$ için dışbükey, $[-1/\sqrt3, 1/\sqrt3]$ üzerinde içbükeydir ve büküm noktaları $\pm 1/\sqrt3$'tür.
2. $f$ ve $g$ için @eq:mvt-convex eşitsizliklerini toplarsak $f + g$ için olan eşitsizliği buluruz. $m = \max(f, g)$ ve $z = tx + (1 - t)y$ olsun. O zaman $f(z) \le t f(x) + (1 - t) f(y) \le t m(x) + (1 - t) m(y)$ olur ve aynısı $g(z)$ için de geçerlidir. Bu yüzden $m(z) \le t m(x) + (1 - t) m(y)$.
3. $|x - c| < \delta$ için $f(x) \ge f(c)$ olsun ve $y \in I$ olsun. Yeterince küçük bir $t \in (0, 1)$ için $z = (1 - t)c + t y$ noktası $|z - c| < \delta$ koşulunu sağlar. O zaman $f(c) \le f(z) \le (1 - t) f(c) + t f(y)$ olur, bu yüzden $t f(c) \le t f(y)$ ve $f(c) \le f(y)$.
:::

::: solution exr:mvt-cancellation
1. Python'da `math.sqrt` ile $k = 1, \dots, 10$ için $q(10^{-k})$ değerleri yaklaşık olarak $-0.119115$, $-0.124379$, $-0.124938$, $-0.124994$, $-0.1249997$, $-0.124941$, $-0.119205$, $-0.303874$, $41.37$ ve $413.70$'tir. Değerler $k = 5$'e kadar $-0.125$'e yaklaşır, sonra ondan uzaklaşır.
2. Hesaplanan $\sqrt{1 + x}$ değerinin mutlak hatası yaklaşık $10^{-16}$'dır. Birbirine çok yakın $\sqrt{1 + x}$ ve $1 + x/2$ sayılarının çıkarılması bu hatayı korur ve $x^2 = 10^{-2k}$ ile bölmek onu $10^{2k}$ ile çarpar. Bu yüzden $q$ içindeki hata yaklaşık $10^{2k - 16}$'dır: $k = 6$ için yaklaşık $10^{-4}$, $k = 7$ için $10^{-2}$, $k = 8$ için 1 ve $k = 9$ için 100, gözlendiği gibi.
3. $s = \sqrt{1 + x}$ olsun, yani $s - 1 = x/(s + 1)$. O zaman
$$ s - 1 - \frac x2 = \frac{x}{s + 1} - \frac x2 = \frac{x(1 - s)}{2(s + 1)} = -\frac{x^2}{2(s + 1)^2} . $$
$x^2$'ye bölün. Yeni formülde birbirine çok yakın sayıların çıkarılması yoktur ve $k = 1$ için $-0.11911518298484527$, $k = 10$ için $-0.12499999999375$ verir. Bunlar gösterilen bütün basamaklara kadar doğrudur.
:::

::: hint exr:mvt-positive-at-point
1. 0'daki fark bölümü $1 + 2h\sin(1/h)$'dir ve $|2h\sin(1/h)| \le 2|h|$.
2. $x \ne 0$ için $f'(x) = 1 + 4x\sin(1/x) - 2\cos(1/x)$ olur. $x_n = 1/(2\pi n)$ noktasında bu değer $1 - 2 = -1$'dir. $f'$ fonksiyonu $x_n \ne 0$ civarında süreklidir, bu yüzden $x_n$ çevresindeki bir aralıkta $f' < 0$ olur ve $f$ orada azalır. Ve $x_n \to 0$.
:::

::: hint exr:mvt-darboux-monotone
1. $I$ içindeki iki nokta için $f'(x) < 0 < f'(y)$ olsaydı @prop:darboux bunların arasında $f'$ için bir kök verirdi. Yani $f'$ fonksiyonu $I$ üzerinde tek bir işarete sahiptir; @prop:derivative-sign-monotone önermesini kullanın.
2. $f'$ her iki değeri de alsaydı @prop:darboux, $f' = \tfrac12$ olan bir nokta verirdi. Bu yüzden $I$ üzerinde $f' = 0$ ya da $f' = 1$ olur. Sonra @cor:mvt-same-derivative sonucunu kullanın.
:::

::: hint exr:mvt-jensen-amgm
1. $\ln'' (x) = -1/x^2 < 0$ olduğundan $-\ln$ fonksiyonu @prop:convex-second-derivative gereğince dışbükeydir, yani $\ln$ içbükeydir. $-\ln$ için Jensen eşitsizliğini $1/n$ ağırlıklarıyla uygularsak $\ln\big(\tfrac1n \sum x_i\big) \ge \tfrac1n \sum \ln x_i = \ln \sqrt[n]{x_1 \cdots x_n}$ buluruz. $\ln$ kesin artan olduğundan iddia çıkar.
2. $(-\ln)'$ kesin artan olduğundan @prop:convex-second-derivative önermesinin ispatı @lem:mvt-three-chords içinde kesin eşitsizlikler verir. Bu yüzden $-\ln$ için @eq:mvt-convex, $x \ne y$ ve $0 < t < 1$ için kesindir. @prop:jensen-finite önermesindeki tümevarımı bu kesin biçimle izleyin.
:::

::: hint exr:mvt-lhopital-infinity
1. $\varepsilon > 0$ olsun ve $a < t < y$ için $|f'(t)/g'(t) - L| < \varepsilon$ olacak şekilde $a$'ya yakın bir $y$ alın. $a < x < y$ için Cauchy teoremi $[x, y]$ üzerinde, $\big(f(x) - f(y)\big)/\big(g(x) - g(y)\big) = f'(c)/g'(c)$ olacak şekilde bir $c$ verir. Şöyle yazın:
$$ \frac{f(x)}{g(x)} = \frac{f(x) - f(y)}{g(x) - g(y)} \Big(1 - \frac{g(y)}{g(x)}\Big) + \frac{f(y)}{g(x)} , $$
ve $y$ sabitken $x \to a^+$ yapın. O zaman $g(y)/g(x) \to 0$ ve $f(y)/g(x) \to 0$ olur.
2. $x^r \ln x = \ln x / x^{-r}$ yazın. Türevlerin oranı $(1/x)/(-r x^{-r-1}) = -x^r/r$'dir ve 0'a yakınsar.
:::

::: hint exr:mvt-contraction
1. $f(u) = u$ ve $f(v) = v$ ise @prop:mvt-lipschitz gereğince $|u - v| = |f(u) - f(v)| \le q|u - v|$ olur, yani $u = v$.
2. $|x_{n+1} - x_n| = |f(x_n) - f(x_{n-1})| \le q|x_n - x_{n-1}|$. Sonra @prop:cpl-geometric-steps ve @thm:cauchy-criterion teoremini kullanın. $p$ limiti için $f$'nin sürekliliği $f(p) = \lim f(x_n) = \lim x_{n+1} = p$ verir.
3. $|f'(x)| = 2|x|/(2 + x^2)^2$ ve $(2 + x^2)^2 \ge 4(1 + x^2) \ge 8|x|$ olduğundan $q = \tfrac14$ işe yarar. Yinelemeler $x_1 = 0.5$, $x_2 = 0.4444$, $x_3 = 0.4551$, $x_4 = 0.4531$'dir. Sabit nokta, $x^3 + 2x - 1$ polinomunun $0.45340$ köküdür.
:::

::: hint exr:mvt-convex-continuous
1. $c < x' < x$ için @lem:mvt-three-chords, $s(c, x') \le s(c, x)$ verir. $w < c < x$ için $s(w, c) \le s(c, x)$ verir. Sınırlı monoton bir fonksiyonun, @prop:cont-monotone-one-sided önermesindeki gibi tek yönlü limitleri vardır. Sol türev, $w \to c^-$ iken artan $s(w, c)$ eğimlerinin limitidir ve bunların her biri her $s(c, x)$ değerinden küçük ya da ona eşittir.
2. Her iki tek yönlü türev de $c$'de varsa, küçük $h$ için $f(c + h) - f(c)$, $h$ ile sınırlı bir fark bölümünün çarpımıdır, bu yüzden 0'a yakınsar.
3. $0 \le x < 1$ için $f(x) = 0$ ve $f(1) = 1$.
:::

::: hint exr:mvt-landau
1. @prop:convex-second-derivative gereğince her $x$ ve $c$ için $f(x) \ge f(c) + f'(c)(x - c)$ olur. $f'(c) \ne 0$ ise sağ taraf üstten sınırlı değildir.
2. Burada $\varphi(0) = \psi(0) = 0$ ve $(0, 2h)$ üzerinde $\psi'(t) = 2t \ne 0$ olur. Cauchy teoremi, $\varphi(2h)/(4h^2) = \big(f'(x + s) - f'(x)\big)/(2s)$ olacak şekilde bir $s \in (0, 2h)$ verir ve $f'$ için $[x, x + s]$ üzerinde ortalama değer teoremi sağ tarafı $f''(\xi)/2$ yapar.
3. Madde 2'den $2h|f'(x)| \le |f(x + 2h)| + |f(x)| + 2h^2 M_2 \le 2M_0 + 2h^2 M_2$ olur. $M_2 > 0$ ise $h = \sqrt{M_0/M_2}$ alın. $M_2 = 0$ ise $h \to \infty$ yapın.
:::
