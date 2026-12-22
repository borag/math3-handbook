---
title: Çözümler
source: content/N1-calculus/13-numerical/solutions.md
source_hash: "7ac5a051"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:num-floating
1. $10^6$, $[2^{19}, 2^{20})$ aralığındadır, bu yüzden komşu sayılar arasındaki uzaklık $2^{19 - 52} = 2^{-33} \approx 1.16 \cdot 10^{-10}$ olur. $2^{-10} \approx 9.77 \cdot 10^{-4}$ olduğundan $10^{-3}$, $[2^{-10}, 2^{-9})$ aralığındadır, bu yüzden uzaklık $2^{-62} \approx 2.17 \cdot 10^{-19}$ olur.
2. Evet: $1 + 2^{-52} = (2^{52} + 1) \cdot 2^{-52}$. $1 + 3 \cdot 2^{-54} = 1 + 0.75 \cdot 2^{-52}$ sayısı $1$ ile $1 + 2^{-52}$ komşuları arasındadır ve ikinciye daha yakındır, bu yüzden $\operatorname{fl}(1 + 3 \cdot 2^{-54}) = 1 + 2^{-52}$.
3. $2u/h = 2 \cdot 1.11 \cdot 10^{-16}/10^{-12} \approx 2.2 \cdot 10^{-4}$, gözlenen $2.7 \cdot 10^{-4}$ değerine yakındır.
:::

::: answer chk:num-bisection
1. $1/2^{n+1} < 10^{-9}$, yani $2^{n+1} > 10^9$ olmalıdır. $2^{29} \approx 5.4 \cdot 10^8$ ve $2^{30} \approx 1.07 \cdot 10^9$ olduğundan cevap $n = 29$'dur.
2. $\lvert e_1 \rvert \le 10 \cdot 10^{-4} = 10^{-3}$, $\lvert e_2 \rvert \le 10^{-5}$ ve $\lvert e_3 \rvert \le 10^{-9}$.
3. $e_{n+1}/e_n = 3^{-(2n + 1)} \to 0$, bu yüzden yakınsama her $C > 0$ oranıyla doğrusaldır. Karesel değildir: $e_{n+1}/e_n^2 = 3^{n^2 - 2n - 1} \to \infty$.
:::

::: answer chk:num-fixed-point
1. $\cos$, $[0, 1]$ üzerinde azalır ve $\cos 1 \approx 0.540$ olduğundan $[0, 1]$ aralığını $[0.540, 1]$ aralığına dönüştürür. Türevi için $\lvert -\sin x \rvert \le \sin 1 \approx 0.842$ olur, bu yüzden @prop:num-derivative-contraction ile $L = 0.85$ bulunur.
2. $0.9^n/0.1 \le 10^{-6}$, yani $n \ge 7/\log_{10}(1/0.9) \approx 152.98$ olmalıdır, bu yüzden $n = 153$.
3. $x^2 = x$ denklemi $0$ ve $1$ değerlerini verir. $g'(0) = 0$ olduğundan 0 noktası çeker. $g'(1) = 2$ olduğundan 1 noktası iter.
:::

::: answer chk:num-newton
1. $x_{n+1} = x_n - (x_n^2 - 5)/(2 x_n) = (x_n + 5/x_n)/2$. Böylece $x_1 = \tfrac94$ ve $x_2 = \tfrac{161}{72}$.
2. $K \lvert e_3 \rvert \le (K \lvert e_0 \rvert)^8 = 0.2^8$, bu yüzden $\lvert e_3 \rvert \le 0.2^8/2 \approx 1.3 \cdot 10^{-6}$.
3. $x_1 = 1 - 2/2 = 0$ ve $f'(0) = 0$ olduğundan bir sonraki adım tanımlı değildir. Bulunacak gerçek kök yoktur.
:::

::: answer chk:num-quadrature
1. $h = 1$ ile $T_2 = 0/2 + 1 + 8/2 = 5$ ve $S_2 = \tfrac13 (0 + 4 + 8) = 4$. Simpson kuralı kesin sonucu verir, çünkü üçüncü derece polinomlar için kesindir.
2. $h^2 \cdot 2/12 \le 10^{-4}$, yani $n \ge \sqrt{1/(6 \cdot 10^{-4})} \approx 40.8$ olmalıdır, bu yüzden $n = 41$.
3. Hayır. $[0, \pi]$ üzerinde $\sin'' = -\sin \le 0$ olduğundan @lem:num-trapezoid-panel içindeki her $\int w f''$ en az 0'dır ve $T_n(f) \le \int_0^\pi \sin$.
:::

::: answer chk:num-richardson
1. $(4 \cdot \tfrac{17}{24} - \tfrac34)/3 = \tfrac{25}{36} = S_2$.
2. $p = 1$ ile @eq:num-richardson, $2 A(h/2) - A(h)$ verir.
3. $h = \tfrac12$, bu yüzden $T_2 - h^2/16 = \tfrac{17}{24} - \tfrac1{64} = \tfrac{133}{192} \approx 0.692708$ olur. Hata $-4.4 \cdot 10^{-4}$'tür, $T_2$ için ise $1.5 \cdot 10^{-2}$'dir.
:::

## Alıştırmalar

::: solution exr:num-float-facts
1. $[1024, 2048) = [2^{10}, 2^{11})$, bu yüzden komşu sayılar arasındaki uzaklık $2^{10 - 52} = 2^{-42} \approx 2.3 \cdot 10^{-13}$ olur.
2. $0.375 = 3 \cdot 2^{-3}$ bir kayan noktalı sayıdır, $m = 3 \cdot 2^{51}$ ve $e = -54$ ile. $0.2$ değildir, çünkü ikili açılımı bitmez. $10^{20} = 5^{20} \cdot 2^{20}$ ve $5^{20} \approx 9.5 \cdot 10^{13}$ sayısı $2^{46}$ ile $2^{47}$ arasındadır, bu yüzden $m = 5^{20} \cdot 2^6$ ve $e = 14$ uyar: bir kayan noktalı sayıdır. $2^{-1050}$ değildir, çünkü tanımdaki en küçük pozitif sayı $2^{-1022}$'dir. Biçim onu daha az basamaklı küçük sayılardan biri olarak saklar.
:::

::: solution exr:num-contraction-check
1. $I$ üzerinde $g'(x) = \tfrac12 - 1/x^2$, $[-\tfrac12, \tfrac14]$ aralığındadır. $g$'nin minimumu $g(\sqrt 2) = \sqrt 2$, maksimumu $g(1) = g(2) = \tfrac32$ olduğundan $g(I) \subseteq I$. $L = \tfrac12$ ile bir büzülme dönüşümüdür. Sabit nokta $\sqrt 2$'dir. Bu, Heron yinelemesidir.
2. $g$, $I$ aralığını $[0, \tfrac19]$ aralığına dönüştürür ve $\lvert g' \rvert = 2x \le \tfrac23$. $L = \tfrac23$ ile bir büzülme dönüşümüdür ve sabit nokta 0'dır.
3. $g$ azalır, $g(\tfrac32) = \tfrac53$ ve $g(2) = \tfrac32$ olduğundan $g(I) \subseteq I$ ve $\lvert g'(x) \rvert = 1/x^2 \le \tfrac49$. $L = \tfrac49$ ile bir büzülme dönüşümüdür. Sabit nokta $(1 + \sqrt 5)/2 \approx 1.618$'dir.
4. Büzülme dönüşümü değildir. $g$, $I$ aralığını $[-\tfrac38, \tfrac38]$ aralığına dönüştürür ama $y = 0$ ve $x = 1/n$ için $\lvert g(x) - g(0) \rvert / \lvert x \rvert = 1 - 1/n^2$ olur. Bu değer, büyük $n$ için her $L < 1$ sayısını aşar.
:::

::: solution exr:num-trapezoid-hand
1. $T_2 = \tfrac{31}{40} = 0.775$, $T_4 = \tfrac{5323}{6800} \approx 0.782794$ ve $S_4 = \tfrac{8011}{10200} \approx 0.785392$.
2. Hatalar $-1.04 \cdot 10^{-2}$, $-2.60 \cdot 10^{-3}$ ve $-6.0 \cdot 10^{-6}$'dır. Sınırlar şunlardır: $T_2$ için $h^2/6 = \tfrac1{24} \approx 4.2 \cdot 10^{-2}$, $T_4$ için $\tfrac1{96} \approx 1.0 \cdot 10^{-2}$, $S_4$ için $24 h^4/180 \approx 5.2 \cdot 10^{-4}$.
:::

::: solution exr:num-panels
$[1, 3]$ üzerinde $1/x$ için $M_2 = 2$ ve $M_4 = 24$. Yamuk kuralının sınırı $2 h^2 \cdot 2/12 = h^2/3$'tür ve $h = 2/n$ ile $h^2/3 \le 10^{-8}$ koşulu $n^2 \ge 4/(3 \cdot 10^{-8})$, yani $n \ge 11\,548$ ister. Simpson sınırı $2 h^4 \cdot 24/180 = 4h^4/15$'tir ve $h \le 0.013916$, yani $n \ge 144$ ister.
:::

::: solution exr:num-heron-newton
1. $f'(x) = -1/x^2$, bu yüzden $x - (1/x - a)/(-1/x^2) = x + x - a x^2 = x(2 - ax)$.
2. $1 - a x (2 - a x) = 1 - 2ax + a^2 x^2 = (1 - ax)^2$. Böylece $r_n = 1 - a x_n$ için $r_n = r_0^{2^n}$ olur. Bu, ancak ve ancak $\lvert r_0 \rvert < 1$, yani $0 < x_0 < 2/a$ ise 0'a yakınsar. $e_n = -r_n/a$ olduğundan $e_{n+1} = -a e_n^2$.
:::

::: solution exr:num-exactness
1. $t \mapsto t - c$ değişken değiştirmesi dereceyi korur, bu yüzden $c = 0$ alın. $1$ için: $\int_{-h}^h 1 = 2h = \tfrac{h}{3}(1 + 4 + 1)$. $t$ için: iki taraf da 0'dır. $t^2$ için: $\int_{-h}^h t^2 = \tfrac{2h^3}{3} = \tfrac{h}{3}(h^2 + 0 + h^2)$. İki taraf da fonksiyonun doğrusal bir ifadesidir, bu yüzden formül her $q = \alpha + \beta t + \gamma t^2$ için geçerlidir.
2. $t^3$ için iki taraf da 0'dır, çünkü $t^3$ tek fonksiyondur. $t^4$ için sol taraf $\tfrac{2h^5}{5}$, sağ taraf $\tfrac{2h^5}{3}$'tür.
:::

::: solution exr:num-cube-root
1. $x - (x^3 - 2)/(3x^2) = (2x^3 + 2)/(3x^2) = \tfrac13 (2x + 2/x^2)$.
2. $x_1 = \tfrac43$, $x_2 = \tfrac{91}{72}$, $x_3 = \tfrac{1126819}{894348}$ ve hatalar $7.3 \cdot 10^{-2}$, $4.0 \cdot 10^{-3}$ ve $1.2 \cdot 10^{-5}$'tir. Bir sonraki yinelemenin hatası $1.2 \cdot 10^{-10}$'dur.
3. $(0, \infty)$ üzerinde $f'(x) = 3x^2 > 0$ ve $f''(x) = 6x > 0$. $x_0 \ge \sqrt[3]{2}$ için $[\sqrt[3]{2}, x_0]$ üzerinde @prop:num-newton-convex yakınsaklığı verir. $0 < x_0 < \sqrt[3]{2}$ için aritmetik-geometrik ortalama eşitsizliği $x_1 = \tfrac13 (x_0 + x_0 + 2/x_0^2) \ge \sqrt[3]{x_0 \cdot x_0 \cdot 2/x_0^2} = \sqrt[3]{2}$ verir ve $x_1$'den itibaren ilk durum geçerlidir.
:::

::: solution exr:num-richardson-difference
1. Beşinci mertebeden kalanlı Taylor teoremi, türevler $x$ noktasında olmak üzere $f(x \pm h) = f \pm h f' + \tfrac{h^2}{2} f'' \pm \tfrac{h^3}{6} f''' + \tfrac{h^4}{24} f^{(4)} \pm \tfrac{h^5}{120} f^{(5)}(\xi_\pm)$ verir. Farkta çift terimler sadeleşir ve $D(h) = f'(x) + \tfrac{h^2}{6} f'''(x) + \tfrac{h^4}{240} (f^{(5)}(\xi_+) + f^{(5)}(\xi_-))$ olur.
2. $D(0.1) = -1.0101010$, $D(0.05) = -1.0025063$ ve $(4 D(0.05) - D(0.1))/3 = -0.9999747$. Hatalar $1.0 \cdot 10^{-2}$, $2.5 \cdot 10^{-3}$ ve $2.5 \cdot 10^{-5}$'tir.
:::

::: solution exr:num-compute
1. Yinelemeler $2.1$, $2.094568121104185$, $2.094551481698199$, $2.0945514815423265$'tir ve beşinci adım hiçbir şeyi değiştirmez: dört adım bütün basamakları verir. $[2, 3]$ üzerinde ikiye bölme yöntemi, uçlar komşu olana kadar 51 adım ister.
2. $T_n$ için hata birçok basamağa kadar $-1/(6n^2)$'dir, bu yüzden yaklaşık 41 000 dilim gerekir. $S_n$ için $n = 28$ yeter ve hata $-8.2 \cdot 10^{-11}$'dir. $f'''(0) = f'''(1) = 0$ olduğundan yamuk hatasının $h^4$ terimi 0 olur ve $n$ her ikiye katlandığında hatalar 64'e bölünür. Romberg yöntemi hedefe 5. satırda, $f$'nin 33 değerinden ulaşır. $R(5, 3)$ değerinin hatası $2.4 \cdot 10^{-13}$'tür.
:::

::: solution exr:num-simpson-sharp
$h = 1$ ile $S_2 = \tfrac13 (1 + 0 + 1) = \tfrac23$ ve $\int_{-1}^1 x^4\,dx = \tfrac25$, bu yüzden hata $\tfrac4{15}$'tir. Sınır $(b - a) h^4 M_4/180 = 2 \cdot 24/180 = \tfrac4{15}$'tir.
:::

::: hint exr:num-double-root
Madde 1 için $f' = (x - p)(2q + (x - p) q')$ olmak üzere $N(x) = x - f(x)/f'(x)$ hesaplayın ve $(N(x) - p)/(x - p)$ ifadesini bulun. Madde 2 için aynısını 2 çarpanıyla yapın. Madde 3 için $f$, $p$ yakınında işaret değiştirmez ve $(x - p)^2 \lvert q(x) \rvert \le \eta$ olan her $x$ için $\lvert f(x) \rvert \le \eta$ olur. Bu, yarı genişliği yaklaşık $\sqrt{\eta/\lvert q(p) \rvert}$ olan bir aralıktır.
:::

::: hint exr:num-midpoint
Orta noktası $\bar t$ olan tek bir $[c, d]$ diliminde, $[c, \bar t]$ üzerinde $v(t) = (t - c)^2/2$, $[\bar t, d]$ üzerinde $(t - d)^2/2$ ağırlığını kullanın ve @lem:num-trapezoid-panel içindeki gibi iki kez kısmi integrasyon uygulayın. Madde 3 için iki tarafı da düğümlerdeki ve orta noktalardaki değerlerle yazın.
:::

::: hint exr:num-secant
Madde 2 için adımı, $f[x, y] = (f(y) - f(x))/(y - x)$ ve $f[x, y, z] = (f[y, z] - f[x, y])/(z - x)$ bölünmüş farklarıyla $x_{n+1} - p = (x_n - p)(x_{n-1} - p) \cdot \dfrac{f[x_{n-1}, x_n, p]}{f[x_{n-1}, x_n]}$ biçiminde yazın ve @thm:mean-value iki kez kullanın. Madde 3 için $d_n = \alpha^n$ deneyin.
:::

::: hint exr:num-kantorovich
Madde 1 için $\phi$, $\phi(0) = \eta > 0$ olan dışbükey bir ikinci dereceden polinomdur ve $\kappa \le \tfrac12$ olduğundan bir kökü vardır. $[-t^*, 0]$ üzerinde $s_0 = 0$ noktasından başlayarak $\psi(s) = \phi(-s)$ için @prop:num-newton-convex kullanın. $\psi$ için Newton yöntemi $-t_n$ yinelemelerini verir. Madde 2 için $f(x_{n+1}) = f(x_{n+1}) - f(x_n) - f'(x_n)(x_{n+1} - x_n)$ ve $\lvert f'(x_{n+1}) \rvert \ge (1 - \beta\gamma t_{n+1})/\beta$.
:::
