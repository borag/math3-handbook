---
title: Tek adımlı bir yöntemin hatası
source: content/N4-ordinary-differential-equations/04-dependence/06-dep-one-step.md
source_hash: "35d26605"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sayısal bir yöntem, denklemi bir ağın bir noktasından bir sonrakine geçen bir kuralla değiştirir. Her adımda küçük bir hata yapar: yerel hata. Denklem bu hatayı aralığın sonuna kadar taşır ve hata orada büyümüş ya da küçülmüş olabilir. Grönwall eşitsizliğinin ayrık bir biçimi, sondaki global hatayı sınırlar. Bu kısım sınırı ispatlar ve bir programla kontrol eder.

## Tek adımlı yöntemler

$\mathbf{f}$, $[t_0, T] \times \mathbb{R}^n$ üzerinde sürekli olsun. $N$ adım sayısı, $h = (T - t_0)/N$ ve $t_k = t_0 + kh$ olsun. Euler yöntemi, Heun yöntemi ve @alg:foe-rk4 ile verilen klasik Runge-Kutta yönteminin hepsi şu biçimdedir:
$$ \mathbf{y}_{k+1} = \mathbf{y}_k + h \, \boldsymbol{\Phi}(t_k, \mathbf{y}_k, h) , \qquad k = 0, 1, \dots, N - 1 , $$ {#eq:dep-one-step}
burada $\boldsymbol{\Phi}$, yöntemin $\mathbf{f}$ değerlerinden hesapladığı bir fonksiyondur. Euler yöntemi için $\boldsymbol{\Phi}(t, \mathbf{y}, h) = \mathbf{f}(t, \mathbf{y})$ olur. Heun yöntemi için şu eşitlik geçerlidir:
$$ \boldsymbol{\Phi}(t, \mathbf{y}, h) = \tfrac12 \big( \mathbf{f}(t, \mathbf{y}) + \mathbf{f}\big(t + h, \mathbf{y} + h \mathbf{f}(t, \mathbf{y})\big) \big) . $$
Klasik Runge-Kutta yöntemi için $\boldsymbol{\Phi} = \tfrac16(\mathbf{s}_1 + 2\mathbf{s}_2 + 2\mathbf{s}_3 + \mathbf{s}_4)$ ve burada dört eğim @alg:foe-rk4 içindeki eğimlerdir. Yeni değer yalnızca son değere bağlıdır; bu tür yöntemlere bu yüzden tek adımlı yöntem denir.

::: definition def:dep-increment (Artım fonksiyonu)
@eq:dep-one-step içindeki gibi bir $\boldsymbol{\Phi}$ fonksiyonu, yöntemin artım fonksiyonudur. Her $t \in [t_0, T]$, her $\mathbf{u}, \mathbf{v} \in \mathbb{R}^n$ ve her $h \in (0, h_0]$ için
$$ \lVert \boldsymbol{\Phi}(t, \mathbf{u}, h) - \boldsymbol{\Phi}(t, \mathbf{v}, h) \rVert \le \Lambda \lVert \mathbf{u} - \mathbf{v} \rVert $$
ise $\boldsymbol{\Phi}$, $\Lambda$ sabitiyle bir Lipschitz koşulu sağlar.
:::

::: lean def:dep-increment
:::

$\mathbf{f}$, $L$ sabitiyle bir Lipschitz koşulu sağladığında, üç yöntemin her birinin artım fonksiyonu da sağlar. Euler yöntemi için $\Lambda = L$ olur. Heun yöntemi için üçgen eşitsizliği şunu verir:
$$ \lVert \boldsymbol{\Phi}(t, \mathbf{u}, h) - \boldsymbol{\Phi}(t, \mathbf{v}, h) \rVert \le \tfrac12 L \lVert \mathbf{u} - \mathbf{v} \rVert + \tfrac12 L \big( \lVert \mathbf{u} - \mathbf{v} \rVert + hL \lVert \mathbf{u} - \mathbf{v} \rVert \big) , $$
dolayısıyla $\Lambda = L(1 + \tfrac12 hL)$ olur. Runge-Kutta yönteminin dört eğimi için aynı hesap $\Lambda = L\big(1 + \tfrac12 hL + \tfrac16 h^2L^2 + \tfrac1{24} h^3L^3\big)$ verir (@exr:dep-rk4-lipschitz). $hL \le 1$ için ikisi de $2L$'den küçüktür.

## Yerel hata ve mertebe

$\mathbf{x}$, $[t_0, T]$ üzerindeki kesin çözüm olsun. Yerel hata, kesin çözümün üzerinden başlayan bir adımın kesin çözümü ne kadar iyi izlediğini ölçer.

::: definition def:dep-order (Yerel hata ve mertebe)
Yöntemin $t$ zamanında ve $h$ adımıyla yerel hatası şudur:
$$ \boldsymbol{\tau}(t, h) = \mathbf{x}(t + h) - \mathbf{x}(t) - h \, \boldsymbol{\Phi}\big(t, \mathbf{x}(t), h\big) . $$ {#eq:dep-local-error}
$C^p$ sınıfından her $\mathbf{f}$ için, her $t \in [t_0, T - h]$ ve her $h \in (0, h_0]$ için $\lVert \boldsymbol{\tau}(t, h) \rVert \le C h^{p+1}$ olacak şekilde $C$ ve $h_0 > 0$ sayıları varsa, yöntemin mertebesi $p$'dir.
:::

::: lean def:dep-order
:::

Üs $p$ değil, $p + 1$'dir. Bir yöntem $N = (T - t_0)/h$ adım atar ve büyüklüğü $h^{p+1}$ olan $N$ yerel hata toplanınca büyüklük $h^p$ olur. Aşağıdaki teorem bu sayımı kesinleştirir.

Mertebe, Taylor teoreminden gelir. Euler yöntemi için şu eşitlik geçerlidir:
$$ \boldsymbol{\tau}(t, h) = \mathbf{x}(t + h) - \mathbf{x}(t) - h \mathbf{x}'(t) , $$
ve her koordinatın birinci dereceden Taylor polinomu $\lVert \boldsymbol{\tau}(t, h) \rVert_\infty \le \tfrac12 h^2 \max \lVert \mathbf{x}'' \rVert_\infty$ verir. Demek ki Euler yönteminin mertebesi $1$'dir. Heun yöntemi için çözümün iki türevine ihtiyacımız vardır. $\mathbf{f}$, $C^2$ sınıfından olduğunda zincir kuralı şunu verir:
$$ \mathbf{x}'' = \partial_t \mathbf{f}(t, \mathbf{x}) + D_{\mathbf{x}} \mathbf{f}(t, \mathbf{x}) \, \mathbf{f}(t, \mathbf{x}) , $$
böylece $\mathbf{x}(t + h) = \mathbf{x} + h \mathbf{f} + \tfrac12 h^2 (\partial_t \mathbf{f} + D_{\mathbf{x}} \mathbf{f} \, \mathbf{f}) + O(h^3)$ olur ve bütün terimler $(t, \mathbf{x}(t))$ noktasındadır. Heun yönteminin ikinci eğimi şudur:
$$ \mathbf{f}\big(t + h, \mathbf{x} + h\mathbf{f}\big) = \mathbf{f} + h \, \partial_t \mathbf{f} + h \, D_{\mathbf{x}} \mathbf{f} \, \mathbf{f} + O(h^2) , $$
dolayısıyla $h \boldsymbol{\Phi} = h \mathbf{f} + \tfrac12 h^2 (\partial_t \mathbf{f} + D_{\mathbf{x}} \mathbf{f} \, \mathbf{f}) + O(h^3)$ olur. $h^2$'ye kadar olan terimler @eq:dep-local-error içinde birbirini götürür ve Heun yönteminin mertebesi $2$ olur.

Dördüncü mertebe için açılımda çok daha fazla terim vardır. $s$ eğimli bir yöntem, $c_i = \sum_j a_{ij}$ olmak üzere $a_{ij}$, $b_i$ ve $c_i$ sayılarıyla şöyle tanımlanır:
$$ \mathbf{s}_i = \mathbf{f}\Big( t + c_i h, \; \mathbf{y} + h \sum_{j < i} a_{ij} \mathbf{s}_j \Big) , \qquad \boldsymbol{\Phi} = \sum_{i = 1}^{s} b_i \mathbf{s}_i $$
Butcher, her mertebe için bu sayılara getirilen koşulları, her köklü ağaca bir koşul düşecek biçimde listelemenin bir yolunu buldu. Dördüncü mertebe için sekiz ağaç ve sekiz koşul vardır [@hairer1993, Kısım II.2].

::: proposition prop:dep-rk4-order (Klasik yöntemin mertebesi 4'tür)
$c_i = \sum_j a_{ij}$ olan bir yöntem, şu koşullar sağlandığında dördüncü mertebedendir:
$$ \begin{aligned} & \textstyle\sum_i b_i = 1 , && \textstyle\sum_i b_i c_i = \frac12 , && \textstyle\sum_i b_i c_i^2 = \frac13 , && \textstyle\sum_{i,j} b_i a_{ij} c_j = \frac16 , \\ & \textstyle\sum_i b_i c_i^3 = \frac14 , && \textstyle\sum_{i,j} b_i c_i a_{ij} c_j = \frac18 , && \textstyle\sum_{i,j} b_i a_{ij} c_j^2 = \frac1{12} , && \textstyle\sum_{i,j,k} b_i a_{ij} a_{jk} c_k = \frac1{24} . \end{aligned} $$
Klasik Runge-Kutta yöntemi bu koşulları sağlar, bu yüzden mertebesi $4$'tür.
:::

::: proof
Sekiz koşulun dördüncü mertebeyi verdiği, [@hairer1993, Kısım II.2] içindeki Butcher teoremidir ve burada ispatlamayız. Klasik yöntem için $b = (\tfrac16, \tfrac13, \tfrac13, \tfrac16)$, $c = (0, \tfrac12, \tfrac12, 1)$ ve sıfırdan farklı $a_{ij}$ değerleri yalnızca $a_{21} = a_{32} = \tfrac12$ ile $a_{43} = 1$'dir. O zaman $\sum b_i c_i = \tfrac16 + \tfrac16 + \tfrac16 = \tfrac12$, $\sum b_i a_{ij} c_j = b_3 a_{32} c_2 + b_4 a_{43} c_3 = \tfrac16$ olur ve son toplamın tek terimi $b_4 a_{43} a_{32} c_2 = \tfrac1{24}$'tür. Diğer beş toplam da aynı biçimde kontrol edilir.
:::

İlk dört koşul üçüncü mertebenin koşullarıdır, ilk ikisi ise ikinci mertebenin koşullarıdır. $y' = \lambda y$ skaler denklemi için yöntem $y_{k+1} = R(h\lambda) y_k$ verir ve burada $R(z) = 1 + z + \tfrac12 z^2 + \tfrac16 z^3 + \tfrac1{24} z^4$, $e^z$ fonksiyonunun dördüncü dereceden Taylor polinomudur. Bu mertebeyle uyuşur ama onu ispatlamaz, çünkü doğrusal bir denklem bütün koşulları görmez.

## Ayrık bir Grönwall eşitsizliği

Bir yöntemin hatası, adımdan adıma bir eşitsizliği sağlar. Bu eşitsizlik, @cor:dep-gronwall-affine sonucundaki varsayımın ayrık biçimidir.

::: proposition prop:dep-discrete-gronwall (Diziler için Grönwall eşitsizliği)
$e_0, e_1, \dots$ sayıları, her $k$ için $e_{k+1} \le (1 + a) e_k + b$ eşitsizliğini sağlasın; burada $a > 0$ ve $b \ge 0$ olsun. O zaman şu eşitsizlik sağlanır:
$$ e_k \le e^{ka} e_0 + \frac{b}{a} \big( e^{ka} - 1 \big) \qquad \text{eğer } e_0 \ge 0 . $$ {#eq:dep-discrete-gronwall}
:::

::: proof
$k$ üzerinden tümevarımla şu eşitsizlik elde edilir:
$$ e_k \le (1 + a)^k e_0 + b \big( 1 + (1 + a) + \dots + (1 + a)^{k-1} \big) = (1 + a)^k e_0 + \frac{b}{a} \big( (1 + a)^k - 1 \big) . $$
Gerçekten de $k$'den $k + 1$'e geçiş bu sınırı $1 + a$ ile çarpar ve $b$ ekler, bu da $k + 1$ için sınırı verir. $1 + a \le e^a$ olduğundan $(1 + a)^k \le e^{ka}$ olur ve $(1 + a)^k$ büyüdükçe sağ taraf da büyür.
:::

::: lean prop:dep-discrete-gronwall
:::

Sınır, @eq:dep-gronwall-affine ile aynı biçimdedir; yalnızca $L(t - a)$ yerine $ka$ vardır. Sürekli sürüm, ayrık sürümden bir limitle çıkar ve ayrık sürüm yöntemler için kullanılan araçtır.

## Global hata

::: theorem thm:dep-global-error (Tek adımlı bir yöntemin global hatası)
@eq:dep-one-step yönteminin artım fonksiyonu $\Lambda$ Lipschitz sabitine sahip olsun ve $\mathbf{x}$ çözümü boyunca yerel hatası $\lVert \boldsymbol{\tau}(t, h) \rVert \le C h^{p+1}$ eşitsizliğini sağlasın. O zaman $h \le h_0$ ve her $k \le N$ için şu eşitsizlik sağlanır:
$$ \lVert \mathbf{y}_k - \mathbf{x}(t_k) \rVert \le e^{\Lambda(t_k - t_0)} \lVert \mathbf{y}_0 - \mathbf{x}(t_0) \rVert + \frac{C h^p}{\Lambda} \big( e^{\Lambda (t_k - t_0)} - 1 \big) . $$ {#eq:dep-global-error}
:::

::: proof
$e_k = \lVert \mathbf{y}_k - \mathbf{x}(t_k) \rVert$ olsun. @eq:dep-local-error gereğince $\mathbf{x}(t_{k+1}) = \mathbf{x}(t_k) + h \boldsymbol{\Phi}(t_k, \mathbf{x}(t_k), h) + \boldsymbol{\tau}(t_k, h)$ olur. Bunu @eq:dep-one-step eşitliğinden çıkarın:
$$ \mathbf{y}_{k+1} - \mathbf{x}(t_{k+1}) = \mathbf{y}_k - \mathbf{x}(t_k) + h \big( \boldsymbol{\Phi}(t_k, \mathbf{y}_k, h) - \boldsymbol{\Phi}(t_k, \mathbf{x}(t_k), h) \big) - \boldsymbol{\tau}(t_k, h) . $$
Böylece $e_{k+1} \le (1 + h\Lambda) e_k + C h^{p+1}$ olur. @prop:dep-discrete-gronwall önermesi $a = h\Lambda$ ve $b = Ch^{p+1}$ ile @eq:dep-global-error eşitsizliğini verir, çünkü $b/a = Ch^p/\Lambda$ ve $ka = \Lambda(t_k - t_0)$.
:::

::: lean thm:dep-global-error
:::

Başlangıç kesin olduğunda, $p$ mertebeden bir yöntemin sabit bir aralıkta global hatası en çok bir sabit çarpı $h^p$ kadardır. Adımı yarıya indirmek hatayı yaklaşık $2^p$ kat azaltır. Sabit, @thm:dep-continuous içindeki gibi $e^{\Lambda (T - t_0)}$ çarpanını içerir ve uzun bir aralıkta çok büyük olabilir. Teorem, hatayı küçük yapan adım hakkında bir şey söylemez. Adım küçüldüğünde hatanın nasıl azaldığını söyler.

Global Lipschitz koşulu çoğu denklem için fazla güçlüdür, ama @lem:dep-near ispatı bunu ortadan kaldırır. $\mathbf{x}$'in grafiğinin etrafında $r$ yarıçaplı kompakt bir tüp ve onun üzerinde $\boldsymbol{\Phi}$ için bir $\Lambda$ sabiti alın. $\mathbf{y}_k$ noktaları tüpte kaldığı sürece ispat @eq:dep-global-error eşitsizliğini verir. Küçük $h$ için bu sınır $r$'den küçüktür, bu yüzden tümevarımla bütün noktalar tüpte kalır.

@fig:dep-local-global içindeki resim, ispatı $y' = y$ üzerinde Euler yöntemi için gösterir; hataların görülebilmesi için adım çok büyük seçilmiştir. Her $(t_k, y_k)$ noktasından bir kesin çözüm geçer. Bir sonraki adımın yerel hatası, bu çözümle $y_{k+1}$ arasındaki aralıktır. Denklem her aralığı kesin çözümler boyunca sona taşır ve onu $e^{T - t_{k+1}}$ ile çarpar. Sonda taşınan aralıklar yan yana durur ve toplamları global hatayı verir. Hairer, Nørsett ve Wanner bu resme Lady Windermere'in yelpazesi der [@hairer1993].

::: figure fig:dep-local-global {fig=n4-dep-local-global width=0.55}
$y' = y$, $y(0) = 1$ için $[0, 2]$ üzerinde $h = 0.5$ ile Euler yöntemi $y_k = 1.5^k$ verir (noktalar). Kesikli eğriler, $(t_k, y_k)$ noktalarından geçen kesin çözümlerdir. Her kısa renkli parça bir adımın yerel hatasıdır. Denklem onu $t = 2$'ye taşır ve orada iki komşu kesikli eğri arasındaki aralık olur. Dört aralığın toplamı $e^2 - 1.5^4 \approx 2.33$ olan global hatayı verir.
:::

## Mertebeyi ölçmek

Bir program, kesin çözümü bilmeden mertebeyi ölçebilir. $\mathbf{y}^{(n)}$, $n$ adımdan sonra $T$ anındaki değer olsun. Hata, bir $\mathbf{C}$ sabit vektörü için $\mathbf{C} h^p$ gibi davranıyorsa $\mathbf{y}^{(n)} - \mathbf{y}^{(2n)} \approx \mathbf{C} h^p (1 - 2^{-p})$ ve $\mathbf{y}^{(2n)} - \mathbf{y}^{(4n)} \approx \mathbf{C} (h/2)^p (1 - 2^{-p})$ olur. İki farkın oranı yaklaşık $2^p$'dir.

::: algorithm alg:dep-order (Mertebeyi ölçmek)
1. girdi: tek adımlı bir yöntem, $\mathbf{f}$ alanı, $[t_0, T]$ aralığı, $\mathbf{y}_0$ değeri ve bir $n$ sayısı
2. $m = n, 2n, 4n$ için: yöntemi $m$ adımla çalıştırın ve son değeri $\mathbf{y}^{(m)}$ olarak saklayın
3. $d_1 = \lVert \mathbf{y}^{(n)} - \mathbf{y}^{(2n)} \rVert_\infty$ ve $d_2 = \lVert \mathbf{y}^{(2n)} - \mathbf{y}^{(4n)} \rVert_\infty$ olsun
4. $\log_2 (d_1 / d_2)$ değerini döndürün
:::

`rk` paketinin `Order` fonksiyonu bu algoritmadır. Adım 2 için Bölüm 1'deki `Solve` fonksiyonunu kullanır.

```go file=examples/N4/rk/adaptive.go region=order
end := func(k int) []float64 {
    _, ys := Solve(m, f, t0, t1, y0, k)
    return ys[k]
}
y1, y2, y4 := end(n), end(2*n), end(4*n)
d1, d2 := 0.0, 0.0
for i := range y1 {
    d1 = math.Max(d1, math.Abs(y1[i]-y2[i]))
    d2 = math.Max(d2, math.Abs(y2[i]-y4[i]))
}
return math.Log2(d1 / d2)
```

$[0, 2]$ üzerinde $(x, v)(0) = (1, 0)$ ile $x' = v$, $v' = -x$ yayı için program şu sayıları verir. Dördüncü yöntem, @sec:dep-step-control kısmındaki çözücünün içindeki beşinci mertebeden yöntemdir.

| $n$ | Euler | Heun | Runge-Kutta | 5. mertebe |
| --- | --- | --- | --- | --- |
| 10 | 1.134 | 2.039 | 4.038 | 5.058 |
| 20 | 1.078 | 2.024 | 4.024 | 5.043 |
| 40 | 1.041 | 2.013 | 4.013 | 5.025 |
| 80 | 1.021 | 2.007 | 4.007 | 5.019 |

$n$ büyüdükçe ölçülen mertebeler $1$, $2$, $4$ ve $5$'e yaklaşır. Küçük $n$ için hatanın büyüklüğü $h^{p+1}$ olan sonraki terimi hâlâ etkilidir. Bir tam sayı civarına oturmayan ölçülmüş bir mertebe, programda bir hatanın ya da yeterince pürüzsüz olmayan bir alanın işaretidir.

@fig:dep-order içindeki resim, Bölüm 1'in üç yöntemini maliyetlerine göre karşılaştırır. Bir yöntemin işi, $\mathbf{f}$ hesaplarının sayısıdır: Euler yönteminde adım başına bir, Heun yönteminde iki, Runge-Kutta yönteminde dört. Logaritmik ölçeklerde hatanın işe göre grafiği eğimi $-p$ olan bir doğrudur. $[0, 10]$ üzerindeki sarkaç için $1600$ hesaplı Runge-Kutta yöntemi, $6400$ hesaplı Euler yönteminden $10^5$'ten fazla bir çarpanla daha doğrudur. Yüksek mertebeli bir yöntem adım başına daha pahalıdır ama çözüm pürüzsüz olduğu sürece verilen bir doğruluk için daha ucuzdur.

::: figure fig:dep-order {fig=n4-dep-order width=0.8}
$x' = v$, $v' = -\sin x$, $(x, v)(0) = (1, 0)$ sarkacı için $t = 10$ anındaki hata, alan hesaplarının sayısına göre, her ikisi de logaritmik ölçeklerde. Çalıştırmalar $n = 100, 200, \dots, 6400$ adım kullanır. Euler yönteminin, Heun yönteminin ve Runge-Kutta yönteminin doğrularının eğimleri $-1$, $-2$ ve $-4$'tür.
:::

::: check chk:dep-one-step
1. Bir yöntemin yerel hatası $Ch^3$'tür. Mertebesi kaçtır ve $h$, $10$'a bölündüğünde global hatası nasıl değişir?
2. $[0, 1]$ üzerinde $y' = -2y$, $y(0) = 1$ için Euler yönteminde $\Lambda = 2$ alabiliriz ve $|y''| \le 4$ koşulu $C = 2$ verir. $t = 1$ anındaki global hatayı sınırlayın.
3. Bir program, kesin çözümü bilmeden bir yöntemin mertebesini neden ölçebilir?
:::
