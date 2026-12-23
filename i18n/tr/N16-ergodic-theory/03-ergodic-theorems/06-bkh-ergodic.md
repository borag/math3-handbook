---
title: "Ergodik sistemler"
source: content/N16-ergodic-theory/03-ergodic-theorems/06-bkh-ergodic.md
source_hash: "53c71770"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Ergodik bir sistemde, hemen hemen her yörünge boyunca, zaman üzerinden ortalama uzay üzerinden ortalamadır.

::: corollary cor:bkh-time-space (Zaman ortalaması ve uzay ortalaması)
Bir $(X, \mathcal{B}, \mu, T)$ sistemi için aşağıdakiler denktir.

1. Sistem ergodiktir.
2. Her $f \in L^1(\mu)$ için hemen her yerde $A_N f \to \int f \, d\mu$ olur.
3. Bütün $A, B \in \mathcal{B}$ için $\frac1N \sum_{n=0}^{N-1} \mu(T^{-n}A \cap B) \to \mu(A) \mu(B)$ olur.
:::

::: proof
Sistem ergodik ise 2, @thm:bkh-birkhoff teoreminden ve @lem:bkh-invariant lemmasının 4. maddesinden çıkar. 2 sağlansın ve $f = 1_A$ alın. O zaman hemen her yerde $1_B \cdot A_N 1_A \to 1_B \, \mu(A)$ olur. Fonksiyonlar $1$ ile sınırlıdır ve integral almak 3'ü verir. 3 sağlansın ve $T^{-1}A = A$ olsun. $B = A$ ile $\mu(A) = \mu(A)^2$ elde ederiz.
:::

$f = 1_A$ için 2. madde, hemen hemen her yörüngenin zamanının $\mu(A)$ oranını $A$'da geçirdiğini söyler. Poincaré'nin teoremi (@thm:prc-poincare) yalnızca yörüngenin geri geldiğini söyler.

## Normal sayılar

$b \ge 2$ olsun. $T_b x = bx \bmod 1$ olmak üzere, bir $x \in [0, 1)$ sayısının basamakları $n \ge 1$ için $d_n = \lfloor b \, T_b^{n-1} x \rfloor$'dir.

::: definition def:bkh-normal (Normal sayı)
$k \ge 1$ basamaklı her $w$ kelimesi $b^{-k}$ sıklığıyla görünüyorsa $x$ sayısına $b$ tabanında bir **normal sayı** (normal number) denir:
$$ \lim_{N \to \infty} \frac1N \, \# \{ 1 \le n \le N : d_n d_{n+1} \cdots d_{n+k-1} = w \} = b^{-k} . $$ {#eq:bkh-normal}
:::

::: corollary cor:bkh-normal (Hemen hemen her sayı normaldir)
$b \ge 2$ olsun. Hemen hemen her $x \in [0, 1)$, $b$ tabanında normaldir.
:::

::: proof
$T_b$ dönüşümü $m$'yi korur. Ergodiktir: $(x_0, x_1, \dots) \mapsto \sum_i x_i b^{-i-1}$ fonksiyonu $([0, 1), m, T_b)$'yi, vektörü $(\frac1b, \dots, \frac1b)$ olan Bernoulli kaydırmasının bir çarpanı yapar. Bu kaydırma ergodiktir (@prop:mps-bernoulli-ergodic) ve her çarpanı da öyledir (@exr:mps-factor-ergodic).

$w = w_1 \cdots w_k$ ve $u = \sum_{i=1}^{k} w_i b^{-i}$ olsun. $x$'in basamakları ancak ve ancak $x$, $J_w = [u, u + b^{-k})$ aralığında ise $w$ ile başlar. Demek ki @eq:bkh-normal içindeki sayı $S_N 1_{J_w}(x)$'tir. @cor:bkh-time-space gereğince, bir $Z_w$ sıfır ölçülü kümesi dışında limit $m(J_w) = b^{-k}$'dir. Sayılabilir çoklukta kelime vardır ve $Z_w$ kümelerinin birleşimi bir sıfır ölçülü kümedir.
:::

Hiçbir rasyonel sayı hiçbir tabanda normal değildir. Basamaklarının, bir yerden sonra bir $p$ periyodu vardır. Demek ki her $k$ uzunluğundaki kelimelerden en çok $p$ tanesinin sıklığı pozitiftir ve $k$ büyükse $b^k > p$ kelime vardır. Teorem hemen hemen her sayının normal olduğunu söyler, ama hiçbirinin adını vermez. @sec:bkh-opening içindeki tablo $\sqrt2 - 1$'in $2$ tabanında normal olduğunu göstermez; $1$ basamağının bir sıklığı olduğunu bile göstermez.

## Bağımsız diziler ve durağan diziler

::: corollary cor:bkh-strong-law (Büyük sayıların güçlü yasası)
$Y_0, Y_1, \dots$, aynı dağılımlı bağımsız gerçek rastgele değişkenler olsun ve $\mathbb{E}[\lvert Y_0 \rvert] < \infty$ olsun. O zaman hemen hemen kesin olarak $\frac1N \sum_{n=0}^{N-1} Y_n \to \mathbb{E}[Y_0]$ olur.
:::

::: proof
$\mu$, $(Y_n)$ dizisinin $y = (y_0, y_1, \dots)$ gerçek dizilerinin uzayı üzerindeki dağılımı olsun. $(\sigma y)_n = y_{n+1}$ kaydırması $\mu$'yü korur, çünkü $(Y_{n+1})$'in dağılımı $(Y_n)$'ninkiyle aynıdır. $\sigma^{-1}A = A$ ise $A = \sigma^{-n}A$, her $n$ için yalnızca $y_n, y_{n+1}, \dots$'e bağlıdır. Demek ki $A$ bir kuyruk olayıdır ve ölçüsü $0$ ya da $1$'dir (@thm:indep-kolmogorov-01). Sistem ergodiktir. $f(y) = y_0$ fonksiyonu integrallenebilirdir ve $S_N f(y) = y_0 + \dots + y_{N-1}$'dir. Demek ki ortalamalar $\mu$'ye göre hemen hemen her $y$ için, yani hemen hemen kesin olarak, $\int f \, d\mu = \mathbb{E}[Y_0]$'a yakınsar.
:::

İspat, bağımsızlığı ve dağılımların aynı olmasını yalnızca bir olgu için kullanır: bütün dizinin dağılımı kaydırma altında değişmez ve ergodiktir. Durağan bir dizi, diziler uzayı üzerindeki dağılımı kaydırma altında değişmez olan bir rastgele değişkenler dizisidir. $\mathbb{E}[\lvert Y_0 \rvert] < \infty$ olan her durağan dizi için ortalamalar hemen hemen kesin olarak $\mathbb{E}[Y_0 \mid \mathcal{I}]$'ye yakınsar. Durağan dağılımıyla başlayan bir Markov zinciri buna bir örnektir. Bütün $n$ için $Y_n = Y_0$ olan bir dizi, limitin rastgele olabileceğini gösterir.

Ortalama sonlu olmalıdır. Ergodik bir sistemde $f \ge 0$ ve $\int f \, d\mu = \infty$ ise hemen her yerde $A_N f \to \infty$ olur (@exr:bkh-infinite). Örneğin $\frac1x$'in ikiye katlama dönüşümü altındaki ortalamaları $\infty$'a ıraksar. $0.1$'in yanında başlayan kesin yörünge (@alg:mps-exact-orbit) boyunca bunlar $N = 10^2$, $10^4$ ve $10^6$ için $2.09$, $6.31$ ve $260.65$, $N = 10^8$ için $20.01$'dir. Üçüncü sayının çoğunu, $0$'a $8.3 \cdot 10^{-9}$ uzaklıktaki tek bir nokta ve ondan sonraki, uzaklığı ikiye katlayan adımlar oluşturur. $\infty$'a büyüme sıçramalarla olur.

## Lojistik dönüşüm

::: example ex:bkh-logistic (Lojistik dönüşümün üssü)
$Tx = 4x(1 - x)$ olsun ve değişmez yoğunluğu @ex:mps-logistic örneğindeki $\rho$ olsun. Sistem ergodiktir, çünkü çadır dönüşümünün bir kopyasıdır ve çadır dönüşümü ergodiktir (@chk:mps-ergodic). Demek ki hemen hemen her $x$'in yörüngesinin yoğunluğu $\rho$'dur: bir $J$ aralığında geçen zamanın oranı $\int_J \rho \, dm$'dir. $\rho > 0$ olduğundan $\rho \, dm$ için bir sıfır ölçülü küme $m$ için de bir sıfır ölçülü kümedir.

Zincir kuralı, $f(x) = \log \lvert 4 - 8x \rvert$ olmak üzere $\log \lvert (T^N)'(x) \rvert = S_N f(x)$ verir. Demek ki $x$'in [[lyapunov-exponent|Lyapunov üssü]], $A_N f(x)$'in limitidir. Onu bulmak için bir integrale ihtiyacımız yoktur. $1 - Tx = (1 - 2x)^2$ ve $T^2x = 4 \, Tx \, (1 - Tx)$ olduğundan
$$ \log \lvert 4 - 8x \rvert = \log 2 + \tfrac12 \log \frac{T^2 x}{Tx} = \log 2 + h(Tx) - h(x) , \qquad h(x) = \tfrac12 \log Tx . $$ {#eq:bkh-logistic}
Demek ki $f - \log 2$ bir eş sınırdır ve $A_N f(x) = \log 2 + \frac1N \big( h(T^N x) - h(x) \big)$ olur. $h$ fonksiyonu $\rho \, dm$ için integrallenebilirdir, çünkü $\int \lvert \log x \rvert \, \rho(x) \, dx < \infty$'dur ve $T$ bu ölçüyü korur. Buradan $\int f \rho \, dm = \log 2$ çıkar ve üs, hemen hemen her $x$ için $\log 2 = 0.6931\ldots$ olur.
:::

@fig:bkh-logistic bunun ne kadar hızlı olduğunu gösterir.

::: figure fig:bkh-logistic {fig=n16-bkh-logistic width=0.95}
Lojistik dönüşümün on yörüngesi boyunca $\log \lvert 4 - 8x \rvert$ ortalamaları. Kesikli çizgi $\log 2$'dir. Aşağı sıçramalar $x = \frac12$ yakınına uğramalardır ve sonraki adımlar onları onarır.
:::

Hemen hemen her nokta, her nokta demek değildir. $x = 0$ sabit noktasında fonksiyon bütün anlarda $\log 4$'tür. $x = \frac34$ sabit noktasının üssü $\log 2$'dir, ama yörüngesinin yoğunluğu $\rho$ değildir.

::: check chk:bkh-ergodic
1. $(\frac12, \frac12)$'nin Bernoulli kaydırmasında $11$ kelimesi hemen hemen her dizide ne sıklıkla görünür? Çift numaralı yerlerde ne sıklıkla görünür?
2. Lojistik dönüşümün hemen hemen her yörüngesi zamanın hangi oranını $[0, \frac14)$ içinde geçirir?
3. İkili basamakları $01$'in yinelenmesi olan bir sayı $4$ tabanında normal midir?
:::
