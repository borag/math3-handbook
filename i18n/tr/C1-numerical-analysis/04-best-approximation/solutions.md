---
title: Çözümler
source: content/C1-numerical-analysis/04-best-approximation/solutions.md
source_hash: "607fe600"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:bap-normed
1. $\lVert x \rVert_1 = 1$, $\lVert x \rVert_2 = \sqrt{2/3} \approx 0.816$ ve $\lVert x \rVert_\infty = 1$. Zincir şöyle okunur: $1 \le \sqrt{2} \cdot 0.816 \approx 1.155 \le 2$.
2. İspat, $\{ w \in W : \lVert w \rVert \le 2 \lVert f \rVert \}$ kapalı ve sınırlı kümesinin kompakt olmasını gerektirir. Sonsuz boyutta kapalı ve sınırlı bir küme kompakt olmak zorunda değildir ve bir minimize eden dizi yakınsak bir alt diziye sahip olmayabilir.
3. 2-normunda en iyi sabit, $\frac{1}{2} \int_{-1}^{1} x^2 \, dx = \frac{1}{3}$ ortalama değeridir.
:::

::: answer chk:bap-least-squares
1. Denklemler $c_0 + \frac{1}{2} c_1 = \frac{1}{3}$ ve $\frac{1}{2} c_0 + \frac{1}{3} c_1 = \frac{1}{4}$'tür. Çözümleri $c_1 = 1$, $c_0 = -\frac{1}{6}$'dır, yani doğru $x - \frac{1}{6}$'dır.
2. $p_0 = 1$, $p_1 = x - \frac{1}{2}$ ve $p_2 = x^2 - x + \frac{1}{6}$.
3. $\int_{-1}^{1} \frac{1}{2}(3x^2 - 1) \, dx = \frac{1}{2}(2 - 2) = 0$.
:::

::: answer chk:bap-chebyshev
1. $T_5 = 16 x^5 - 20 x^3 + 5x$ ve $T_5(\cos \frac{\pi}{5}) = \cos \pi = -1$.
2. $x = 1 + t$ koyun. $x$ cinsinden monik bir kübik, $t \in [-1, 1]$ cinsinden monik bir kübiktir. Bu yüzden en küçük norm $2^{-2} \lVert T_3 \rVert_\infty = \frac{1}{4}$'tür ve $\frac{1}{4} T_3(x - 1)$ ile elde edilir.
3. $n = 5$ ve $\lVert \sin^{(6)} \rVert_\infty \le 1$ ile sınır $1/(2^5 \cdot 6!) = 1/23040 \approx 4.3 \cdot 10^{-5}$ olur.
:::

::: answer chk:bap-minimax
1. $f - c$ hatası $\min f - c$ ile $\max f - c$ arasındaki bütün değerleri alır. Bu yüzden maksimum normu, bu iki değer aynı büyüklükte ve zıt işaretli olduğunda en küçüktür. O zaman hata, iki noktada zıt işaretlerle $\pm (\max f - \min f)/2$ değerine ulaşır. Bu, $n = 0$ için $n + 2$ noktadır.
2. İşaretler $n + 2 = 3$ noktada dönüşümlü olur. Bu yüzden @prop:bap-de-la-vallee-poussin $0.09 \le E_1(f)$ verir ve bu hatanın maksimum normu, en az $0.12$, bir üst sınırdır.
3. Bilinmeyenler $p$'nin $n + 1$ katsayısı ve $E$ düzeyidir, bu yüzden doğrusal sistem $n + 2$ denklem ister. Ayrıca @thm:bap-equioscillation, $n + 2$ noktada dönüşümlü olmayı ister.
:::

::: answer chk:bap-series
1. $x^3 = \frac{3}{4} T_1 + \frac{1}{4} T_3$, yani $a_1 = \frac{3}{4}$, $a_3 = \frac{1}{4}$ ve diğer katsayılar $0$'dır.
2. Kutup $2 = \frac{1}{2}(\rho + \rho^{-1})$ noktasındadır, yani $\rho = 2 + \sqrt{3} \approx 3.73$. Her derece $\log_{10} \rho \approx 0.57$ basamak verir.
3. $\operatorname{sign} x$ fonksiyonunun büyüklüğü $2$ olan bir sıçraması vardır, yani $V = 2$ ve $\lvert a_k \rvert \le 4/(\pi k)$. Gerçek tek numaralı katsayılar $\frac{4}{\pi} (-1)^{(k - 1)/2}/k$'dır, bu yüzden sınır keskindir. İntegrali olan $\lvert x \rvert$ fonksiyonunun katsayıları, $k$'nin bir kuvveti kadar daha hızlı azalır.
:::

::: answer chk:bap-near-best
1. $b_3 = b_4 = 0$, $b_2 = 3$, $b_1 = 2 + 2 \cdot \frac{1}{2} \cdot 3 = 5$, yani $p(\frac{1}{2}) = 1 + \frac{1}{2} \cdot 5 - 3 = \frac{1}{2}$. Doğrudan hesapla, $1 + 2 \cdot \frac{1}{2} + 3 (2 \cdot \frac{1}{4} - 1) = \frac{1}{2}$.
2. @eq:bap-degree ile $n \approx 12 \log 10/\log 2 \approx 40$.
3. Formül $2/(1 - 4) = -\frac{2}{3}$ verir ve $\int_{-1}^{1} (2x^2 - 1) \, dx = \frac{4}{3} - 2 = -\frac{2}{3}$.
:::

## Alıştırmalar

::: hint exr:bap-t4-t5
$T_2 = 2x^2 - 1$ ve $T_3 = 4x^3 - 3x$ ile başlayarak $T_{n + 1} = 2x T_n - T_{n - 1}$ bağıntısını iki kez kullanın.
:::

::: solution exr:bap-t4-t5
1. $T_4 = 2x(4x^3 - 3x) - (2x^2 - 1) = 8x^4 - 8x^2 + 1$ ve $T_5 = 2x T_4 - T_3 = 16 x^5 - 20 x^3 + 5x$.
2. $T_4(\frac{1}{2}) = \frac{1}{2} - 2 + 1 = -\frac{1}{2}$ ve $\cos \frac{4\pi}{3} = -\frac{1}{2}$.
3. $T_4 = 8x^4 - 8x^2 + 1$ ve $x^2 = \frac{1}{2}(T_0 + T_2)$ ile $x^4 = \frac{1}{8}(3 T_0 + 4 T_2 + T_4)$ bulunur.
:::

::: hint exr:bap-zeros-t3
Sıfırlar $\cos \frac{(2j - 1)\pi}{6}$, ekstrem noktalar ise $\cos \frac{j \pi}{3}$'tür.
:::

::: solution exr:bap-zeros-t3
1. Sıfırlar $\frac{\sqrt{3}}{2}$, $0$ ve $-\frac{\sqrt{3}}{2}$'dir. Ekstrem noktalar $1, \frac{1}{2}, -\frac{1}{2}, -1$'dir ve bu noktalarda $T_3 = 1, -1, 1, -1$ olur.
2. $\frac{1}{4} T_3 = x^3 - \frac{3}{4} x$ moniktir ve maksimum normu $\frac{1}{4} \lVert T_3 \rVert_\infty = \frac{1}{4}$'tür.
3. $x(x^2 - 1)$ fonksiyonunun uç değerleri $\pm 1/\sqrt{3}$ noktalarındadır ve büyüklükleri $2/(3\sqrt{3}) \approx 0.385$'tir. Bu, $\frac{1}{4}$'ün yaklaşık $1.54$ katıdır.
:::

::: hint exr:bap-ls-line
Gram matrisi $H_2$'dir ve sağ taraf $(\int_0^1 e^{x} \, dx, \int_0^1 x e^{x} \, dx) = (e - 1, 1)$'dir. 3. madde için, minimax doğrusunun hatası, türevinin sıfır olduğu yerde çift katlı bir ekstrem noktaya sahiptir.
:::

::: solution exr:bap-ls-line
1. $c_1 = 12 \bigl( 1 - \frac{1}{2}(e - 1) \bigr) = 1.6903$ ve $c_0 = e - 1 - \frac{1}{2} c_1 = 0.8731$.
2. Hata en büyük $x = 1$ noktasındadır ve orada $e - 0.8731 - 1.6903 = 0.1548$'dir.
3. $e^{x} - c - (e - 1)x$ hatası her iki uçta $1 - c$'ye eşittir ve $x^* = \log(e - 1) = 0.5413$ noktasında en küçüktür. Eşit büyüklükler ve dönüşümlü işaretler $c = 0.8941$ ve $E_1 = 0.1059$ verir. En küçük kareler doğrusunun maksimum hatası bunun $1.46$ katıdır.
:::

::: hint exr:bap-check-alternation
Her hatanın uç değerlerini bulun ve dönüşümlü olduğu noktaları sayın. Bir doğru için 3 nokta, 2. derece için 4 nokta gerekir.
:::

::: solution exr:bap-check-alternation
1. Doğru. $x^2 - \frac{1}{2}$ hatası $-1, 0, 1$ noktalarında $\frac{1}{2}, -\frac{1}{2}, \frac{1}{2}$ değerlerini alır, yani üç nokta vardır.
2. Doğru. $x^3 - \frac{3}{4} x = \frac{1}{4} T_3$ hatası, $T_3$'ün dört ekstrem noktasında dönüşümlü olur.
3. Yanlış. $x^2 - x$ hatası $-\frac{1}{4}$ uç değerine yalnızca $\frac{1}{2}$ noktasında ulaşır. En iyi doğru, @sec:bap-minimax içindeki gibi $x - \frac{1}{8}$'dir.
:::

::: hint exr:bap-strict-convex
$p \ne q$ ikisi de $d > 0$ uzaklığında en iyi olsun ve tanımı $(f - p)/d$ ile $(f - q)/d$ için uygulayın.
:::

::: solution exr:bap-strict-convex
1. $d = 0$ ise $f \in W$ olur ve $f$ kendisinin tek en iyi yaklaşımıdır. Aksi hâlde $u = (f - p)/d$ ve $v = (f - q)/d$ birim normludur ve $u \ne v$'dir. O zaman $\lVert f - \frac{1}{2}(p + q) \rVert = d \lVert \frac{1}{2}(u + v) \rVert < d$ olur ve $\frac{1}{2}(p + q) \in W$ elemanı en iyi yaklaşımdan daha yakındır. Bu imkânsızdır.
2. Paralelkenar yasasıyla, normu $1$ olan $u \ne v$ için $\lVert \frac{1}{2}(u + v) \rVert_2^2 = 1 - \lVert \frac{1}{2}(u - v) \rVert_2^2 < 1$ olur.
3. $\lVert 1 \rVert_\infty = \lVert x \rVert_\infty = 1$ ve $\frac{1}{2}(1 + x)$ da $x = 1$ noktasında $1$ değerine ulaşır.
:::

::: hint exr:bap-nonhaar
Hataya $x = 0$ ve $x = \pm 1$ noktalarında bakın.
:::

::: solution exr:bap-nonhaar
1. $1 - \lvert x \rvert - cx$ hatası $x = 0$ için $1$, $x = 1$ için $-c$ ve $x = -1$ için $c$'dir. Hata $[-1, 0]$ ve $[0, 1]$ üzerinde doğrusaldır, bu yüzden maksimum normu $\max(1, \lvert c \rvert)$'dir.
2. $\lvert c \rvert \le 1$ olan her $cx$ için hata $1$'dir ve $W$'nin hiçbir elemanı daha iyisini yapamaz, çünkü her eleman $0$ noktasında $0$'dır.
3. Teklik ispatı, iki en iyi yaklaşımın farkı olan $q$'yu alır ve onun çok fazla sıfıra sahip olduğunu gösterir. $\mathcal{P}_n$ için sıfırdan farklı bir $q$'nun en çok $n$ sıfırı vardır. $W$ içinde sıfırdan farklı $x$ elemanı, hatanın tek ekstrem noktası olan $0$ noktasında sıfır olur, bu yüzden bir çelişki çıkmaz. Haar koşulu [@haar1918] buna izin vermez.
:::

::: hint exr:bap-legendre-rec
$\alpha_k = \langle x p_k, p_k \rangle / \langle p_k, p_k \rangle$ ve $\beta_k = \langle p_k, p_k \rangle / \langle p_{k - 1}, p_{k - 1} \rangle$.
:::

::: solution exr:bap-legendre-rec
1. Tümevarımla $p_k$, $x^{k}$ gibi çifttir ya da tektir, bu yüzden $x p_k^2$ tek fonksiyondur ve $[-1, 1]$ üzerindeki integrali $0$'dır.
2. $\langle 1, 1 \rangle = 2$ ve $\langle x, x \rangle = \frac{2}{3}$, yani $\beta_1 = \frac{1}{3}$ ve $p_2 = x^2 - \frac{1}{3}$. Sonra $\langle p_2, p_2 \rangle = \frac{2}{5} - \frac{4}{9} + \frac{2}{9} = \frac{8}{45}$, yani $\beta_2 = \frac{4}{15}$ ve $p_3 = x p_2 - \frac{4}{15} x = x^3 - \frac{3}{5} x$.
3. $P_2 = \frac{1}{2}(3x^2 - 1) = \frac{3}{2} p_2$ ve $P_3 = \frac{1}{2}(5x^3 - 3x) = \frac{5}{2} p_3$.
:::

::: hint exr:bap-best-constant
1-normunda, $c$ küçük bir miktar kaydığında $\int \lvert f - c \rvert$ ifadesinin nasıl değiştiğini düşünün.
:::

::: solution exr:bap-best-constant
1. Maksimum normunda en iyi sabit, @sec:bap-minimax içindeki gibi $\frac{1}{2}(e + e^{-1}) = \cosh 1 \approx 1.543$'tür. 2-normunda ortalama olan $\frac{1}{2}(e - e^{-1}) = \sinh 1 \approx 1.175$'tir. 1-normunda 2. madde gereğince $1 = e^{0}$'dır.
2. $\int_{-1}^{1} \lvert f - c \rvert \, dx$ ifadesinin $c$'ye göre türevi, $\{ f < c \}$ kümesinin uzunluğu eksi $\{ f > c \}$ kümesinin uzunluğudur. İki uzunluk eşit olduğunda türev sıfır olur ve ancak ve ancak $x > 0$ ise $e^{x} > 1$ olur.
3. $1 < 1.175 < 1.543$. Fonksiyon dışbükeydir ve $x = 1$ yakınında hızla yükselir. Maksimum normu oradaki büyük değerlere en çok, 1-normu en az tepki verir.
:::

::: hint exr:bap-sqrt-line
Hata içbükeydir, bu yüzden dönüşümlü olduğu noktalar $0$, bir iç nokta ve $1$'dir.
:::

::: solution exr:bap-sqrt-line
1. Hata $\sqrt{x} - a - bx$ olsun. $0$ ve $1$ noktalarındaki eşit değerler $b = 1$ verir. İçteki ekstrem nokta $1/(2\sqrt{x}) = 1$ olan yerdir, yani $x = \frac{1}{4}$. Sonra $-a = -E$ ve $\frac{1}{4} - a = E$ denklemleri $a = E = \frac{1}{8}$ verir.
2. $c_0 + \frac{1}{2} c_1 = \frac{2}{3}$, $\frac{1}{2} c_0 + \frac{1}{3} c_1 = \frac{2}{5}$ normal denklemleri $\frac{4}{15} + \frac{4}{5} x$ verir. En büyük hatası $x = 0$ noktasında $\frac{4}{15}$'tir, yani $\frac{1}{8}$'in iki katından fazladır.
3. $x = t^2$ için hata $t - \frac{1}{8} - t^2$'dir ve $t = 0, \frac{1}{2}, 1$ noktalarında $-\frac{1}{8}, \frac{1}{8}, -\frac{1}{8}$ değerlerini alır. $\operatorname{span}\{1, t^2\}$ uzayı $[0, 1]$ üzerinde Haar koşulunu sağlar, bu yüzden üç dönüşümlü nokta yine cevabın en iyi olduğunu ispatlar.
:::

::: hint exr:bap-abs-coeffs
Simetri nedeniyle tek numaralı katsayılar sıfırdır. $k = 2m$ için $[0, \frac{\pi}{2}]$ üzerinde $2 \cos \theta \cos 2m\theta = \cos(2m + 1)\theta + \cos(2m - 1)\theta$ özdeşliğini kullanın.
:::

::: solution exr:bap-abs-coeffs
1. $a_{2m} = \frac{2}{\pi} \int_0^{\pi/2} \bigl( \cos(2m + 1)\theta + \cos(2m - 1)\theta \bigr) d\theta = \frac{2}{\pi} \Bigl( \frac{(-1)^{m}}{2m + 1} + \frac{(-1)^{m + 1}}{2m - 1} \Bigr) = \frac{4}{\pi} \cdot \frac{(-1)^{m + 1}}{4m^2 - 1}$ ve $a_0 = \frac{1}{2} \cdot \frac{4}{\pi}$.
2. $\lvert T_k \rvert \le 1$ olduğundan hata en çok $\frac{4}{\pi} \sum_{m > M} \frac{1}{4m^2 - 1} = \frac{2}{\pi} \sum_{m > M} \Bigl( \frac{1}{2m - 1} - \frac{1}{2m + 1} \Bigr) = \frac{2}{\pi (2M + 1)}$'dir ($n = 2M$ ya da $2M + 1$ için). $x = 0$ noktasında atılan bütün terimlerin işareti aynıdır, bu yüzden sınıra ulaşılır.
3. Kesme hatası yaklaşık $2/(\pi n) \approx 0.64/n$'dir ve $E_n(\lvert x \rvert) \approx 0.28/n$'dir, yani kesme hatası en iyi hatanın yaklaşık $2.3$ katıdır.
:::

::: hint exr:bap-remez-exp
$e^{x} - f_n$ hatası $a_{n + 1} T_{n + 1}$'e yakındır ve büyük $k$ için $I_k(1) \approx 2^{-k}/k!$'dir.
:::

::: solution exr:bap-remez-exp
1. Program, $E_n \cdot 2^{n} (n + 1)!$ değerini $n = 1$ için yaklaşık $1.12$'den $n = 4$ için $1.0496$'ya ve $n = 8$ için $1.0278$'e düşerek yazdırır.
2. $e^{x} - f_n$ kesme hatası, $a_{n + 1} T_{n + 1}$ ile çok daha küçük terimlerin toplamıdır. Bu yüzden $T_{n + 1}$'in $n + 2$ ekstrem noktasında $a_{n + 1}$ büyüklüğüyle neredeyse eşit salınım yapar. @prop:bap-de-la-vallee-poussin ile $E_n$, $a_{n + 1} = 2 I_{n + 1}(1) \approx 2^{-n}/(n + 1)!$ değerine yakındır ve oran $1$'e yakınsar.
3. İnterpolasyon hatasının $E_n$'ye oranı, @sec:bap-near-best içindeki çıktının gösterdiği gibi $2$'ye yakınsar.
:::

::: hint exr:bap-weak-alternation
1\. madde için toplam, $q[x_0, \dots, x_n]$ bölünmüş farkıdır. 3. madde için sonucu $2^{1 - n} T_n - p$ fonksiyonuna, $T_n$'in $n + 1$ ekstrem noktasında uygulayın.
:::

::: solution exr:bap-weak-alternation
1. Lagrange biçimi $q[x_0, \dots, x_n] = \sum_j q(x_j)/\ell'(x_j)$ verir, bu da $n$. dereceden interpolasyon polinomunun baş katsayısıdır. Bu polinom, derecesi $n$'den küçük olan $q$'nun kendisidir, bu yüzden toplam $0$'dır.
2. $\ell'(x_j) = \prod_{i \ne j} (x_j - x_i)$ çarpımında $n - j$ negatif çarpan vardır, yani işareti $(-1)^{n - j}$'dir. O zaman her $q(x_j)/\ell'(x_j)$ terimi $(-1)^{n}$ işaretlidir ya da $0$'dır. Toplam $0$ olduğundan her terim $0$'dır ve $q$'nun $n + 1$ sıfırı vardır. Dolayısıyla $q = 0$.
3. $p$, derecesi $n$ olan monik bir polinom olsun ve $\lVert p \rVert_\infty \le 2^{1 - n}$ olsun. $q = 2^{1 - n} T_n - p \in \mathcal{P}_{n - 1}$ alın. $\cos(j\pi/n)$ ekstrem noktalarında, artan sırayla, $T_n$ dönüşümlü işaretlerle $\pm 1$ değerlerini alır, bu yüzden tek bir sabit işaretle $\pm (-1)^{j} q(x_j) = 2^{1 - n} \mp (-1)^{j} p(x_j) \ge 0$ olur. 2. madde $q = 0$ verir.
4. $p^*$ ve $p$ en iyi yaklaşımlar olsun ve $f - p^*$, $x_0 < \dots < x_{n + 1}$ noktalarında $\sigma (-1)^{j} E_n(f)$'ye eşit olsun. O zaman $q = p - p^* \in \mathcal{P}_n$ için $\sigma (-1)^{j} q(x_j) = E_n(f) - \sigma (-1)^{j} (f - p)(x_j) \ge 0$ olur. 2. madde, $n$ yerine $n + 1$ ile $q = 0$ verir.
:::

::: hint exr:bap-gauss-nodes
1\. madde için sıfırlar üzerindeki Lagrange tabanıyla $w_j = \int_a^b \ell_j \, w \, dx$ alın. 2. madde için $q = s p_n + r$ yazın ($s, r \in \mathcal{P}_{n - 1}$).
:::

::: solution exr:bap-gauss-nodes
1. Her $q \in \mathcal{P}_{n - 1}$, kendi interpolasyon polinomu olan $\sum_j q(x_j) \ell_j$'ye eşittir, bu yüzden $\int q w = \sum_j q(x_j) \int \ell_j w$.
2. $q = s p_n + r$ ile $\int s p_n w$ integrali $0$'dır, çünkü $p_n$, $\mathcal{P}_{n - 1}$'e ortogonaldir. Ayrıca $p_n(x_j) = 0$ olduğundan $q(x_j) = r(x_j)$'dir. Böylece $\int q w = \int r w = \sum_j w_j r(x_j) = \sum_j w_j q(x_j)$.
3. $\ell_j^2 \in \mathcal{P}_{2n - 2}$ ve $i \ne j$ için $\ell_j(x_i) = 0$'dır, bu yüzden $w_j = \sum_i w_i \ell_j(x_i)^2 = \int \ell_j^2 w \, dx > 0$.
:::

::: hint exr:bap-hilbert-cond
2\. madde için $x = \frac{1}{2}(1 + t)$ koyun ve $[-1, 1]$ üzerinde @thm:bap-chebyshev-minimal kullanın.
:::

::: solution exr:bap-hilbert-cond
1. $\lambda_{\max} \ge e_0^{\mathsf T} H_n e_0 = 1$ ve herhangi bir $c$ için Rayleigh oranı $\lambda_{\min}$ ile $\lambda_{\max}$ arasındadır.
2. $x$ cinsinden $m$. dereceden monik bir polinom, $t$ cinsinden monik bir polinomun $2^{-m}$ katıdır, bu yüzden en küçük norm $2^{-m} \cdot 2^{1 - m} = 2 \cdot 4^{-m}$'dir. $m = n - 1$ ile bu $2 \cdot 4^{1 - n}$ olur.
3. Bu katsayılar için $c^{\mathsf T} H_n c = \int_0^1 p^2 \, dx \le 4 \cdot 16^{1 - n}$'dir ve baş katsayı $1$ olduğundan $c^{\mathsf T} c \ge 1$'dir. Böylece $\lambda_{\min} \le 64/16^{n}$ ve $\kappa_2(H_n) \ge 16^{n}/64$ olur. $n = 10$ için bu $1.7 \cdot 10^{10}$ verir, gerçek değer ise $1.6 \cdot 10^{13}$'tür. Gerçek büyüme, $n = 10$ yakınında satır başına $16$ değil, yaklaşık $33$'tür.
:::

::: hint exr:bap-bv-one
$f' = \sum b_k T_k$ ifadesini özdeşlikle terim terim integre edin ya da @eq:bap-cheb-coeff ifadesini $\theta$ üzerinden kısmi integrasyonla integre edin.
:::

::: solution exr:bap-bv-one
1. @eq:bap-cheb-coeff ifadesinde kısmi integrasyon, sınır terimleri sıfır olduğundan $a_k = \frac{2}{\pi k} \int_0^{\pi} f'(\cos \theta) \sin \theta \sin k\theta \, d\theta$ verir. $2 \sin \theta \sin k\theta = \cos(k - 1)\theta - \cos(k + 1)\theta$ ile bu, $k \ge 2$ için $(b_{k - 1} - b_{k + 1})/(2k)$ olur.
2. $\nu = 0$ durumu $\lvert b_j \rvert \le 2V/(\pi j)$ verir, bu yüzden $\lvert a_k \rvert \le \frac{V}{\pi k} \Bigl( \frac{1}{k - 1} + \frac{1}{k + 1} \Bigr) = \frac{2V}{\pi (k^2 - 1)}$.
3. $\lvert x \rvert$ için $f' = \operatorname{sign} x$ ve $V = 2$'dir, bu yüzden sınır $4/(\pi (k^2 - 1))$'dir. @exr:bap-abs-coeffs alıştırmasına göre bu, çift $k$ için tam olarak $\lvert a_k \rvert$'dir.
:::
