---
title: Snedecor F dağılımı
source: content/P2-statistics/02-sampling-laws/07-sdist-f.md
source_hash: "d41d6fb0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Tom ve Canan çelik çubuk kesen iki makine çalıştırıyor. Makinelerin duyarlığı aynı mı? Her biri çubuklardan bir örneklem alır ve bir örneklem varyansı hesaplar. @thm:sdist-normal-sample gereğince her örneklem varyansı bir ki-kare değişkeninin katıdır ve ikisi bağımsızdır. Bağımsız iki ki-kare değişkeninin, her biri kendi serbestlik derecesine bölünerek alınan oranı, bu kısmın $F$ dağılımına sahiptir. Bölüm 11 ve 12 aynı oranı kullanır.

## Tanım ve yoğunluk

::: definition def:sdist-f ($F$ dağılımı)
$U$ ve $V$ bağımsız olsun ve $U \sim \chi^2(m)$, $V \sim \chi^2(n)$ olsun.
$$ F = \frac{U / m}{V / n} $$
değişkeninin dağılımına $m$ ve $n$ serbestlik dereceli **F dağılımı** (F distribution) denir. $F \sim F(m, n)$ yazarız ve üst noktasını, $\mathbb{P}(F > F_{m,n,\alpha}) = \alpha$ olacak biçimde, $F_{m,n,\alpha}$ ile gösteririz.
:::

::: lean def:sdist-f
:::

$m$ ile $n$'nin sırası önemlidir: $m$ paya, $n$ paydaya aittir. $\frac Um$ ve $\frac Vn$ değişkenlerinin her birinin ortalaması 1'dir, bu yüzden $m$ ve $n$ büyükken $F$, 1'e yakındır.

::: proposition prop:sdist-f-density ($F$ dağılımının yoğunluğu ve beta dağılımıyla bağı) {lean="none: Mathlib has no F law and no density of a quotient of independent variables; the proof is long"}
$F \sim F(m, n)$ olsun. O zaman $F$'nin yoğunluğu şudur:
$$ f_{m,n}(x) = \frac{(m/n)^{m/2}}{\mathrm{B}(\frac m2, \frac n2)} \, x^{m/2 - 1} \Big(1 + \frac{m}{n}x\Big)^{-(m+n)/2} , \qquad x > 0 , $$ {#eq:sdist-f-density}
ayrıca $Y = \frac{mF}{mF + n}$ değişkeni $\operatorname{Beta}(\frac m2, \frac n2)$ dağılımına sahiptir.
:::

::: proof
Tanımdaki gibi $F = \frac{U/m}{V/n}$ yazın. $(U, V)$ ikilisinin $(0, \infty)^2$ üzerindeki yoğunluğu $g_m(u) g_n(v)$'dir; $g_k$, @eq:sdist-chi-squared-density içindeki gibidir. Değişkenleri $x = \frac{nu}{mv}$ ve $w = v$ olarak değiştirin. Ters dönüşüm $u = \frac mn xw$, $v = w$ olur ve Jacobi determinantı $\frac mn w$'dir. @thm:jd-change-of-variables gereğince $(F, W)$ ikilisinin yoğunluğu $g_m(\frac mn xw) \, g_n(w) \frac mn w$ olur. $w$ üzerinden integral alın:
$$ f_{m,n}(x) = \frac{(m/n)^{m/2} x^{m/2 - 1}}{2^{(m+n)/2} \Gamma(\frac m2)\Gamma(\frac n2)} \int_0^\infty w^{\frac{m+n}{2} - 1} \exp\Big(-\frac w2\Big(1 + \frac mn x\Big)\Big) \, dw . $$
Gama integrali $\Gamma(\frac{m+n}{2}) \, 2^{(m+n)/2} (1 + \frac mn x)^{-(m+n)/2}$ değerini verir ve $\mathrm{B}(a, b) = \frac{\Gamma(a)\Gamma(b)}{\Gamma(a + b)}$ eşitliği (@eq:cl-beta-gamma) ile @eq:sdist-f-density elde edilir.

Beta dağılımı için $Y = \frac{mF}{mF + n} = \frac{U}{U + V}$ olduğunu görün. $x \mapsto y = \frac{mx}{mx + n}$ dönüşümü $(0, \infty)$ aralığından $(0, 1)$ aralığına artan ve örten bir dönüşümdür. Tersi $x = \frac nm \frac{y}{1 - y}$ ve $\frac{dx}{dy} = \frac nm \frac{1}{(1 - y)^2}$ olur. Ayrıca $1 + \frac mn x = \frac{1}{1 - y}$ olur. Böylece $Y$'nin yoğunluğu şudur:
$$ \begin{aligned} f_{m,n}\Big(\frac nm \frac{y}{1 - y}\Big) \frac nm \frac{1}{(1 - y)^2} &= \frac{1}{\mathrm{B}(\frac m2, \frac n2)} \Big(\frac{y}{1 - y}\Big)^{m/2 - 1} (1 - y)^{(m+n)/2} \frac{1}{(1 - y)^2} \\ &= \frac{y^{m/2 - 1}(1 - y)^{n/2 - 1}}{\mathrm{B}(\frac m2, \frac n2)} , \end{aligned} $$
ve bu, $\operatorname{Beta}(\frac m2, \frac n2)$ dağılımının yoğunluğudur (@def:beta-law).
:::

@fig:sdist-f-densities içindeki resim yoğunluklardan dördünü gösterir. $m = 1$ ve $m = 2$ için yoğunluk 0'da en büyüktür. $m \ge 3$ için yoğunluğun, 1'in altında olan $\frac{m - 2}{m} \frac{n}{n + 2}$ noktasında bir tepesi vardır.

::: figure fig:sdist-f-densities {fig=p2-sdist-f-densities width=1}
$F(1, 10)$, $F(3, 20)$, $F(10, 10)$ ve $F(30, 60)$ yoğunlukları, $0 < x \le 5.2$ aralığında. Her dağılımın üst $\%5$ noktası eksen üzerinde işaretlidir: 4.965, 3.098, 2.978 ve 1.649. İki serbestlik derecesi de büyüdükçe dağılım 1'in yakınında yoğunlaşır.
:::

## İki özdeşlik

::: proposition prop:sdist-t-squared-f (Kareler ve çarpmaya göre tersler)
1. $T \sim t(k)$ ise $T^2 \sim F(1, k)$ olur.
2. $F \sim F(m, n)$ ise $\frac1F \sim F(n, m)$ olur.

Böylece $F_{1,k,\alpha} = t_{k,\alpha/2}^2$ ve $F_{m,n,1-\alpha} = \frac{1}{F_{n,m,\alpha}}$ olur.
:::

::: proof
Madde 1 için $T = \frac{Z}{\sqrt{V/k}}$ yazın. O zaman $T^2 = \frac{Z^2/1}{V/k}$ olur; burada $Z^2 \sim \chi^2(1)$ (@prop:sdist-chi-squared-additive) değişkeni $V \sim \chi^2(k)$ değişkeninden bağımsızdır. Bu, $F(1, k)$ tanımıdır. Madde 2 için: $\frac1F = \frac{V/n}{U/m}$, aynı biçimde bir orandır; yalnızca $U$ ile $V$'nin rolleri yer değiştirmiştir.

Noktalar için: $t(k)$ dağılımının simetrisi gereğince $\mathbb{P}(T^2 > t_{k,\alpha/2}^2) = \mathbb{P}(|T| > t_{k,\alpha/2}) = \alpha$ olur. Ayrıca $\mathbb{P}(F < \frac{1}{F_{n,m,\alpha}}) = \mathbb{P}(\frac1F > F_{n,m,\alpha}) = \alpha$ olur, yani $\frac{1}{F_{n,m,\alpha}}$, üstünde $1 - \alpha$ olasılık kalan noktadır.
:::

::: lean prop:sdist-t-squared-f
:::

Örneğin $t_{10,0.025}^2 = 2.2281^2 = 4.965 = F_{1,10,0.05}$. $F$ tabloları yalnızca küçük $\alpha$ için üst noktaları verir; alt noktaları madde 2 verir.

## İki örneklem varyansının oranı

$X_1, \ldots, X_{n_1}$ b.a.d. $\mathcal{N}(\mu_1, \sigma_1^2)$ ve $Y_1, \ldots, Y_{n_2}$ b.a.d. $\mathcal{N}(\mu_2, \sigma_2^2)$ olsun ve iki örneklem bağımsız olsun. @thm:sdist-normal-sample gereğince $\frac{(n_1 - 1)S_1^2}{\sigma_1^2} \sim \chi^2(n_1 - 1)$ ve $\frac{(n_2 - 1)S_2^2}{\sigma_2^2} \sim \chi^2(n_2 - 1)$ olur ve bunlar bağımsızdır. Her birini serbestlik derecesine bölün:
$$ \frac{S_1^2 / \sigma_1^2}{S_2^2 / \sigma_2^2} \sim F(n_1 - 1, n_2 - 1) . $$ {#eq:sdist-variance-ratio}
$\sigma_1 = \sigma_2$ olduğunda, iki örneklem varyansının oranı $\frac{S_1^2}{S_2^2}$, ortak $\sigma$ değeri ve ortalamalar ne olursa olsun $F(n_1 - 1, n_2 - 1)$ dağılımına sahiptir.

::: example ex:sdist-two-machines (İki makineyi karşılaştırmak)
Tom kendi makinesinden 10 çubuk, Canan kendi makinesinden 15 çubuk ölçüyor. $s_1^2 = 0.042$ ve $s_2^2 = 0.020$ milimetrekare buluyorlar; oran 2.10'dur. Makinelerin $\sigma$ değeri aynıysa bu oran $F(9, 14)$ dağılımından bir değerdir. Üst ve alt $\%2.5$ noktaları $F_{9,14,0.025} = 3.209$ ve $F_{9,14,0.975} = \frac{1}{F_{14,9,0.025}} = \frac{1}{3.798} = 0.263$'tür. 2.10 değeri bunların arasındadır: $F \sim F(9, 14)$ için $\mathbb{P}(F > 2.10) = 0.103$.
:::

::: pitfall pit:sdist-f-order (Hangi serbestlik derecesi önce gelir)
$F(9, 14)$ ve $F(14, 9)$ farklı dağılımlardır: üst $\%2.5$ noktaları 3.209 ve 3.798'dir. İlk sayı paydaki varyansa aittir. Sık yapılan bir hata, bir örneklemi paya koyup öbür örneklemin serbestlik derecesini ilk yazmaktır. Bir başkası, bir alt noktayı üst noktalar tablosunda aramaktır; serbestlik dereceleri yer değiştirilmiş olarak $F_{m,n,1-\alpha} = \frac{1}{F_{n,m,\alpha}}$ eşitliğini kullanın. Kuyrukları ağır veriler için oranın dağılımı, @pit:sdist-variance-not-robust içindeki nedenle $F$'den çok uzaktır.
:::

## Dağılım fonksiyonlarını hesaplamak

@prop:sdist-f-density gereğince bir beta değişkeni $Y$ için $\mathbb{P}(F \le x) = \mathbb{P}(Y \le \frac{mx}{mx + n})$ olur. Beta dağılımının dağılım fonksiyonu, düzenlileştirilmiş eksik beta fonksiyonudur:
$$ I_x(a, b) = \frac{1}{\mathrm{B}(a, b)} \int_0^x t^{a-1}(1 - t)^{b-1} \, dt , \qquad 0 \le x \le 1 , $$
yani $\mathbb{P}(F \le x) = I_{mx/(mx+n)}(\frac m2, \frac n2)$ olur. $t$ için @prop:sdist-t-squared-f içindeki madde 1 ve simetri, $x \ge 0$ olmak üzere şunu verir:
$$ \mathbb{P}(T > x) = \frac12 \mathbb{P}(F(1, k) > x^2) = \frac12 I_{k/(k + x^2)}\Big(\frac k2, \frac12\Big) , $$ {#eq:sdist-t-tail}
burada son adımda, $t \mapsto 1 - t$ değişken değiştirmesinden çıkan $1 - I_x(a, b) = I_{1-x}(b, a)$ eşitliği kullanılır.

$I_x(a, b)$ değerini hesaplamak için bir sürekli kesir kullanırız [@olver2026, §8.17(v)]:
$$ I_x(a, b) = \frac{x^a(1 - x)^b}{a \, \mathrm{B}(a, b)} \cdot \cfrac{1}{1 + \cfrac{d_1}{1 + \cfrac{d_2}{1 + \cdots}}} , $$ {#eq:sdist-beta-fraction}
burada $d_{2m+1} = -\frac{(a + m)(a + b + m)x}{(a + 2m)(a + 2m + 1)}$ ve $d_{2m} = \frac{m(b - m)x}{(a + 2m - 1)(a + 2m)}$ olur. Kesir, $x < \frac{a + 1}{a + b + 2}$ için hızlı yakınsar; bu sınır, beta dağılımının ortalamasına yakın bir noktadır. Daha büyük $x$ için bunun yerine $I_{1-x}(b, a)$ hesaplanır; bu, argümanı iyi tarafa getirir.

::: algorithm alg:sdist-incomplete-beta (Düzenlileştirilmiş eksik beta fonksiyonu)
Girdi: $a > 0$, $b > 0$ ve $0 \le x \le 1$. Çıktı: $I_x(a, b)$.

1. $x = 0$ ise 0 döndürün. $x = 1$ ise 1 döndürün.
2. $x \ge \frac{a + 1}{a + b + 2}$ ise $1 - I_{1-x}(b, a)$ değerini döndürün; bu değer, $a$ ile $b$ yer değiştirilerek ve $x$ yerine $1 - x$ alınarak 3. adımdan 5. adıma kadar hesaplanır.
3. $w = \exp\big(\ln\Gamma(a + b) - \ln\Gamma(a) - \ln\Gamma(b) + a\ln x + b\ln(1 - x)\big)$, $C = 1$, $D = \frac{1}{1 + d_1}$ ve $h = D$ olsun.
4. $m = 1, 2, \ldots$ için: önce $d = d_{2m}$, sonra $d = d_{2m+1}$ alarak $D = \frac{1}{1 + dD}$, $C = 1 + \frac dC$ ve $h = hCD$ olsun. $|CD - 1| < \varepsilon$ olunca durun.
5. $\frac{wh}{a}$ değerini döndürün.
:::

`examples/P2/dist/incbeta.go` içindeki Go kodu algoritmayı satır satır izler.

## Noktaları hesaplamak

Bir üst nokta, $\mathbb{P}(T > x) = \alpha$ gibi bir denklemin köküdür. Kuyruk $x$'in azalan bir fonksiyonudur ve türevi yoğunluğun eksisidir, bu yüzden Newton yöntemi uygulanabilir; ancak kötü bir başlangıçtan aralığın dışına sıçrayabilir. İkiye bölme her zaman yakınsar ama yavaştır. Algoritma kökü içeren bir aralığı korur, Newton adımı aralığın içine düşüyorsa bu adımı uygular, düşmüyorsa aralığı ikiye böler.

::: algorithm alg:sdist-quantile (Bir aralık içinde Newton adımlarıyla noktalar)
Girdi: $[\ell, \infty)$ üzerinde, $g(\ell) \le 0$ olan artan sürekli bir $g$ fonksiyonu, türevi $g'$ ve bir başlangıç noktası $h > \ell$. Çıktı: $g$'nin kökü $x$.

1. $g(h) < 0$ iken: $\ell = h$ ve $h = 2h$ olsun. $x = \frac{\ell + h}{2}$ olsun.
2. Tekrarlayın:
3. | $v = g(x)$ hesaplayın. $v = 0$ ise $x$ değerini döndürün. $v < 0$ ise $\ell = x$, değilse $h = x$ olsun.
4. | $x' = x - \frac{v}{g'(x)}$ olsun. $x'$, $(\ell, h)$ aralığının içinde değilse $x' = \frac{\ell + h}{2}$ olsun.
5. | $|x' - x| \le 4 \cdot 10^{-16}|x'|$ ya da $h - \ell \le 4 \cdot 10^{-16} h$ ise $x'$ değerini döndürün. Değilse $x = x'$ olsun.
:::

$t_{k,\alpha}$ üst noktası için program, $[0, \infty)$ üzerinde $g(x) = \alpha - \mathbb{P}(T > x) = 0$ denklemini çözer ve $g' = f_k$ olur. $\chi^2$ ve $F$ için küçük olan kuyruk üzerinde çözer: $\alpha = 10^{-10}$ için $\mathbb{P}(V \le x) = 1 - 10^{-10}$ denklemi kuyruğun yalnızca yaklaşık altı basamağını korur, çünkü $1 - 10^{-10}$ yaklaşık $10^{-16}$ hatayla saklanır. $\mathbb{P}(V > x) = 10^{-10}$ denklemi on altı basamağın hepsini korur. `examples/P2/dist` paketi $t_{10,0.025} = 2.2281388520$, $\chi^2_{1,0.05} = 3.8414588207$ ve $F_{3,20,0.05} = 3.0983912121$ değerlerini verir.

::: check chk:sdist-f
1. $F_{1,20,0.05}$ değerini bulmak için $t_{20,0.025} = 2.086$ değerini kullanın.
2. $F_{10,5,0.05} = 4.735$ verilmiş olsun. $F \sim F(5, 10)$ için $\mathbb{P}(F < c) = 0.05$ olan $c$ noktasını bulun.
3. $Y \sim \operatorname{Beta}(2, 3)$ olsun. $\frac{3Y}{2(1 - Y)}$ hangi $F$ dağılımına sahiptir?
:::
