---
title: Varyasyonel denklem
source: content/N4-ordinary-differential-equations/04-dependence/03-dep-variational.md
source_hash: "0e85f1fd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Süreklilik, başlangıç değerindeki küçük bir değişimin çözümde de küçük bir değişim doğurduğunu söyler. Sıradaki soru, değişimin birinci mertebeden ne kadar büyük olduğudur. $\mathbf{x}(t; \boldsymbol{\xi})$ çözümü $\boldsymbol{\xi}$'ye göre türevlenebilirse, $X(t) = D_{\boldsymbol{\xi}} \mathbf{x}(t; \boldsymbol{\xi})$ Jacobi matrisi için $\mathbf{x}(t; \boldsymbol{\xi} + \mathbf{h}) \approx \mathbf{x}(t; \boldsymbol{\xi}) + X(t) \mathbf{h}$ olur. Bu kısım $X(t)$ için bir denklem bulur. Sonraki kısım türevin var olduğunu ispatlar.

## Biçimsel bir hesap

$\mathbf{f}$, $U$ üzerinde sürekli olsun. $\mathbf{x}$ değişkenine göre Jacobi matrisi $D_{\mathbf{x}} \mathbf{f}$ de var olsun ve $U$ üzerinde sürekli olsun. Bir an için, $\mathbf{x}(t_0; \boldsymbol{\xi}) = \boldsymbol{\xi}$ koşulunu sağlayan $\mathbf{x}(t; \boldsymbol{\xi})$ çözümünün $(t, \boldsymbol{\xi})$ değişkenlerinde $C^2$ sınıfından olduğunu varsayın. Şu denklemin $\boldsymbol{\xi}$'ye göre türevini alın:
$$ \frac{\partial}{\partial t} \mathbf{x}(t; \boldsymbol{\xi}) = \mathbf{f}\big(t, \mathbf{x}(t; \boldsymbol{\xi})\big) $$
Zincir kuralına (@thm:chain-rule-rn) göre sağ taraf $D_{\mathbf{x}} \mathbf{f}(t, \mathbf{x}(t; \boldsymbol{\xi})) \, D_{\boldsymbol{\xi}} \mathbf{x}(t; \boldsymbol{\xi})$ verir. Sol tarafta, $C^2$ sınıfındaki her fonksiyonda olduğu gibi, iki türev sıra değiştirebilir. $\mathbf{x}(t_0; \boldsymbol{\xi}) = \boldsymbol{\xi}$ başlangıç koşulu $D_{\boldsymbol{\xi}} \mathbf{x}(t_0; \boldsymbol{\xi}) = I$ verir. Böylece $X(t) = D_{\boldsymbol{\xi}} \mathbf{x}(t; \boldsymbol{\xi})$, matrisi ve başlangıç değeri verilmiş bir doğrusal sistemin çözümüdür.

::: definition def:dep-variational (Varyasyonel denklem)
$D_{\mathbf{x}} \mathbf{f}$, $U$ üzerinde sürekli olsun ve $\mathbf{x}$, $t_0 \in J$ olan bir $J$ açık aralığında $\mathbf{x}' = \mathbf{f}(t, \mathbf{x})$ denkleminin bir çözümü olsun. Şu doğrusal sisteme $\mathbf{x}$ boyunca **varyasyonel denklem** (variational equation) denir:
$$ X' = A(t) X , \qquad A(t) = D_{\mathbf{x}} \mathbf{f}\big(t, \mathbf{x}(t)\big) , \qquad X(t_0) = I , $$ {#eq:dep-variational}
burada $X(t)$, $n \times n$ boyutunda bir matristir.
:::

::: lean def:dep-variational
:::

$D_{\mathbf{x}} \mathbf{f}$ ve $\mathbf{x}$ sürekli olduğu için $A(t)$ matrisi $J$ üzerinde süreklidir. @eq:dep-variational sistemi, $X$'in $n^2$ elemanı için doğrusal bir sistemdir ve $a = 0$ ile $b = \lVert A(t) \rVert$ için @eq:exu-linear-growth büyüme koşulunu sağlar. Dolayısıyla @prop:exu-linear-growth gereğince $J$'nin tamamında tek bir çözümü vardır. Bu çözümün $j$. sütunu $\mathbf{v}(t) = X(t) \mathbf{e}_j$, $\mathbf{v}(t_0) = \mathbf{e}_j$ ile $\mathbf{v}' = A(t) \mathbf{v}$ sistemini çözer. $X(t) \mathbf{h}$ ise başlangıç değeri $\mathbf{h}$ olan aynı sistemi çözer.

$\mathbf{v}' = A(t) \mathbf{v}$ sistemi, denklemin çözüm boyunca doğrusal kısmıdır. $\mathbf{y} = \mathbf{x} + \mathbf{v}$ ikinci bir çözümse şu eşitlik sağlanır:
$$ \mathbf{v}' = \mathbf{f}(t, \mathbf{x} + \mathbf{v}) - \mathbf{f}(t, \mathbf{x}) = A(t) \mathbf{v} + \mathbf{r}(t) , $$
burada $\mathbf{r}$, türevin tanımı gereğince $\mathbf{v}$'ye kıyasla küçüktür. $\mathbf{r}$'yi atınca varyasyonel denklem elde edilir. Bu ad, bir eğrinin küçük bir değişimine varyasyon denen varyasyonlar hesabından gelir.

Otonom bir sistemin $\mathbf{f}(\mathbf{x}^*) = \mathbf{0}$ koşulunu sağlayan bir denge noktasında çözüm sabittir ve $A = D\mathbf{f}(\mathbf{x}^*)$ de sabittir. O zaman varyasyonel denklem, Bölüm 2'deki $X' = AX$ doğrusal sistemidir ve çözümü $X(t) = e^{(t - t_0) A}$'dır. Bölüm 9, $\mathbf{x}^*$ yakınındaki çözümleri bu doğrusal sistemin çözümleriyle karşılaştırır. Hareket eden bir çözüm boyunca $A(t)$, $t$'ye bağlıdır ve genel olarak daha fazlasını söylemek için Bölüm 5'teki teoriye ihtiyacımız vardır. Aşağıdaki örneklerde denklemi çözebiliriz.

## Örnekler

::: example ex:dep-variational-linear (Doğrusal bir sistem)
$B$ sabit bir matris olmak üzere $\mathbf{x}' = B \mathbf{x}$ için her çözüm boyunca $A(t) = B$ ve $X(t) = e^{(t - t_0) B}$'dir. Burada çözüm $\mathbf{x}(t; \boldsymbol{\xi}) = e^{(t - t_0) B} \boldsymbol{\xi}$'dir; $\boldsymbol{\xi}$'nin doğrusal bir dönüşümüdür ve türevi aynı matristir. $\mathbf{x}(t; \boldsymbol{\xi} + \mathbf{h}) \approx \mathbf{x}(t; \boldsymbol{\xi}) + X(t) \mathbf{h}$ yaklaşımı doğrusal bir sistem için kesindir.
:::

::: example ex:dep-variational-logistic (Lojistik denklem)
$x' = x(1 - x)$ denkleminin akışı ve bu akışın türevi şunlardır:
$$ \varphi_t(\xi) = \frac{\xi e^t}{1 - \xi + \xi e^t} , $$
$$ \frac{\partial \varphi_t}{\partial \xi}(\xi) = \frac{e^t (1 - \xi + \xi e^t) - \xi e^t (e^t - 1)}{(1 - \xi + \xi e^t)^2} = \frac{e^t}{(1 - \xi + \xi e^t)^2} . $$
Varyasyonel denklem $X' = (1 - 2x(t)) X$, $X(0) = 1$'dir ve çözümü $X(t) = \exp \int_0^t (1 - 2x(s)) \, ds$'dir. $\xi = \tfrac12$ için çözüm $x(t) = e^t/(1 + e^t)$'dir ve $\int_0^t (1 - 2x) = t - 2 \log(1 + e^t) + 2 \log 2$ olur. Böylece $X(t) = 4 e^t / (1 + e^t)^2$ bulunur. Bu, yukarıdaki formülün $\xi = \tfrac12$ için değeridir.

Büyük $t$ için $X(t) \approx 4 e^{-t}$'dir. $\tfrac12$ yakınında başlayan iki çözüm $e^{-t}$ hızıyla birbirine yaklaşır, çünkü ikisi de $f'(1) = -1$ olan $1$ denge noktasına yaklaşır. $0$ denge noktasında varyasyonel denklem $X' = X$'tir ve $X(t) = e^t$ olur: yakındaki çözümler uzaklaşır.
:::

::: example ex:dep-variational-velocity (Hız vektörü varyasyonel denklemi çözer)
$\mathbf{f}$, $W$ üzerinde $C^1$ sınıfından ve otonom olsun, ayrıca $\mathbf{x}(t) = \varphi_t(\boldsymbol{\xi})$ olsun. Zincir kuralına göre şu eşitlik sağlanır:
$$ \frac{d}{dt} \mathbf{f}(\mathbf{x}(t)) = D\mathbf{f}(\mathbf{x}(t)) \, \mathbf{x}'(t) = A(t) \, \mathbf{f}(\mathbf{x}(t)) . $$
Böylece $\mathbf{v}(t) = \mathbf{f}(\mathbf{x}(t))$, başlangıç değeri $\mathbf{f}(\boldsymbol{\xi})$ olan doğrusal sistemi çözer ve $X(t) \mathbf{f}(\boldsymbol{\xi}) = \mathbf{f}(\varphi_t(\boldsymbol{\xi}))$ olur. Bunun bir nedeni vardır. Başlangıcın yörünge boyunca $\boldsymbol{\xi}$'den $\varphi_s(\boldsymbol{\xi})$'ye kaydırılması, çözümü yörünge boyunca aynı süre kadar kaydırır: $\varphi_t(\varphi_s(\boldsymbol{\xi})) = \varphi_{t + s}(\boldsymbol{\xi})$. $s = 0$'da $s$'ye göre türev, iki tarafta da hız vektörüdür.

Yörünge $T$ periyoduyla periyodikse $\varphi_T(\boldsymbol{\xi}) = \boldsymbol{\xi}$ ve $X(T) \mathbf{f}(\boldsymbol{\xi}) = \mathbf{f}(\boldsymbol{\xi})$ olur. Yani $\mathbf{f}(\boldsymbol{\xi}) \ne \mathbf{0}$ ise $X(T)$ matrisinin bir özdeğeri $1$'dir. $X(T)$'nin diğer özdeğerleri, yakındaki yörüngelerin periyodik yörüngeye yaklaşıp yaklaşmadığını belirler ve Bölüm 11 bunları kullanır.
:::

::: example ex:dep-variational-pendulum (Sarkaç)
@eq:exu-pendulum sarkacı için varyasyonel denklem şudur:
$$ X' = \begin{bmatrix} 0 & 1 \\ -\cos x_1(t) & 0 \end{bmatrix} X . $$
$(0, 0)$ denge noktası boyunca denklem $X' = \begin{bmatrix} 0 & 1 \\ -1 & 0 \end{bmatrix} X$ olur ve çözümü $X(t) = \begin{bmatrix} \cos t & \sin t \\ -\sin t & \cos t \end{bmatrix}$ dönme matrisidir. $(\pi, 0)$ denge noktası boyunca denklem $X' = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix} X$ olur ve çözümü $X(t) = \begin{bmatrix} \cosh t & \sinh t \\ \sinh t & \cosh t \end{bmatrix}$ matrisidir; bu da $e^t$ gibi büyür. Alt denge noktası yakınında küçük hatalar küçük kalır, üst denge noktası yakınında büyür.

$\mathbf{x}(0) = (1, 0)$ olan çözüm boyunca bir formül yoktur, ama bir bilgisayar varyasyonel denklemi sarkaçla birlikte, $2 + 4 = 6$ denklemlik bir sistem olarak çözer. $3000$ adımlı klasik Runge-Kutta yöntemi $t = 1.5$ için şunu verir:
$$ \varphi_{1.5}(1, 0) \approx (0.167, -0.944) , \qquad X(1.5) \approx \begin{bmatrix} 0.362 & 1.122 \\ -0.828 & 0.197 \end{bmatrix} . $$
$X(1.5)$'in determinantı gösterilen bütün basamaklarda $1$'dir. @sec:dep-liouville bunun nedenini açıklar.
:::

@fig:dep-variational içindeki resim, $X(1.5)$ matrisinin ne anlama geldiğini gösterir. $(1, 0)$ çevresindeki bir başlangıç değerleri karesi, akış tarafından eğri bir bölgeye taşınır. $\mathbf{p} \mapsto \varphi_{1.5}(1, 0) + X(1.5)(\mathbf{p} - (1, 0))$ dönüşümü onu, eğri bölgeyi neredeyse tamamen örten bir paralelkenara taşır. Kenarı $0.6$ olan bir kare için iki görüntü kenarda en çok yaklaşık $0.11$ farklıdır. Boyutu yarıya inen bir kare için fark yaklaşık $4$ kat azalır, çünkü doğrusal bir yaklaşımın hatası ikinci mertebedendir.

::: figure fig:dep-variational {fig=n4-dep-variational width=0.6}
Sarkaç akışının $1.5$ anındaki hâli. $(1, 0)$ çevresindeki kenarı $0.6$ olan gri $Q$ karesi, merkezin yörüngesi (ince eğri) boyunca mavi $\varphi_{1.5}(Q)$ bölgesine taşınır. Kesikli paralelkenar, $Q$'nun varyasyonel denklemden gelen doğrusal yaklaşım altındaki görüntüsüdür. İki görüntü en çok yaklaşık $0.11$ farklıdır ve ikisinin de alanı karenin alanı olan $0.36$'dır.
:::

## Nasıl hesaplanır

Varyasyonel denklem, $A(t)$ matrisinde $\mathbf{x}(t)$ çözümüne ihtiyaç duyar. Bu yüzden bir program ikisini birlikte, $n + n^2$ bilinmeyenli tek bir $(\mathbf{x}, X)$ sistemi olarak çözer:
$$ \mathbf{x}' = \mathbf{f}(t, \mathbf{x}) , \qquad X' = D_{\mathbf{x}} \mathbf{f}(t, \mathbf{x}) X , \qquad \mathbf{x}(t_0) = \boldsymbol{\xi} , \quad X(t_0) = I . $$
@fig:dep-variational için yazılan program bunu yapar ve sonucu $\varepsilon = 10^{-6}$ ile $\big( \varphi_t(\boldsymbol{\xi} + \varepsilon \mathbf{e}_j) - \varphi_t(\boldsymbol{\xi} - \varepsilon \mathbf{e}_j) \big) / (2\varepsilon)$ fark bölümleriyle kontrol eder. İkisi $10^{-5}$ duyarlıkla uyuşur. Varyasyonel denklem, bir fark bölümünün hatası olmadan matrisin tamamını tek bir çalıştırmayla verir.

Tek bir $\mathbf{h}$ yönü için $\mathbf{v}(t_0) = \mathbf{h}$ ile $\mathbf{v}' = A(t) \mathbf{v}$ sistemini çözmek yeterlidir. Bu, toplam $2n$ bilinmeyenli bir sistemdir. Çözümün $\mathbf{h}$ yönündeki türevini verir.

::: check chk:dep-variational
1. $x' = x^2$ denkleminin $x(t) = 1/(1 - t)$ çözümü boyunca varyasyonel denklemini yazın ve çözün.
2. $\mathbf{f}(\mathbf{x}^*) = \mathbf{0}$ olsun. $\mathbf{x}^*$ sabit çözümü boyunca varyasyonel denklemin çözümü nedir?
3. Sistem doğrusal olmasa bile varyasyonel denklem neden doğrusaldır?
:::
