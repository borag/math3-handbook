---
title: Alıştırmalar
source: content/P2-statistics/02-sampling-laws/exercises.md
source_hash: "17c04287"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:sdist-die-sample {level=1}
Ana hileli olmayan bir zarı $n = 4$ kez atıyor. Dört sonucun ortalaması $\overline{X}$, örneklem varyansı $S^2$ olsun.

1. $\mathbb{E}[\overline{X}]$, $\operatorname{Var}(\overline{X})$ ve $\mathbb{E}[S^2]$ değerlerini verin.
2. $S^2$'nin alabileceği en büyük değer nedir ve bu değer hangi sonuçlar için elde edilir?
3. $\overline{X}$ normal midir? $\frac{3S^2}{\sigma^2}$, $\chi^2(3)$ değişkeni midir? Açıklayın.
:::

::: exercise exr:sdist-t-table {level=1}
$T \sim t(10)$ olsun. Tablo $t_{10,0.05} = 1.812$, $t_{10,0.025} = 2.228$ ve $t_{10,0.01} = 2.764$ değerlerini veriyor. Şunları bulun:

1. $\mathbb{P}(T > 2.228)$ ve $\mathbb{P}(|T| \le 1.812)$;
2. $\mathbb{P}(T < -2.764)$ ve $\mathbb{P}(-1.812 < T < 2.764)$;
3. $\mathbb{P}(|T| > c) = 0.05$ olacak biçimdeki $c$ sayısı.
:::

::: exercise exr:sdist-chi-squared-mgf {level=2}
$Z$ standart normal olsun.

1. $t < \frac12$ için $\mathbb{E}[e^{tZ^2}]$ değerini doğrudan, normal yoğunluktan hesaplayın.
2. $Z_1^2 + \cdots + Z_k^2$ değişkeninin moment üreten fonksiyonunu çıkarın ve bunun @prop:sdist-chi-squared-mgf ile uyuştuğunu kontrol edin.
3. Moment üreten fonksiyondan yararlanarak $V \sim \chi^2(k)$ için $\mathbb{E}[V^3]$ değerini bulun.
:::

::: exercise exr:sdist-pairs-variance {level=2}
$X_1, \ldots, X_n$ değişkenleri $\sigma^2$ varyanslı b.a.d. değişkenler olsun.

1. $\sum_{i<j} (X_i - X_j)^2 = n \sum_i (X_i - \overline{X})^2$ olduğunu ve dolayısıyla $S^2 = \frac{1}{n(n - 1)} \sum_{i<j} (X_i - X_j)^2$ olduğunu gösterin.
2. Madde 1'i kullanarak, $\mu$'yü hiç kullanmadan $\mathbb{E}[S^2] = \sigma^2$ eşitliğinin ikinci bir ispatını verin.
:::

::: exercise exr:sdist-t1-cauchy {level=2}
$Z$ ve $Z'$ bağımsız ve standart normal olsun.

1. $T = \frac{Z}{|Z'|}$ değişkeninin dağılımının $t(1)$ olduğunu gösterin.
2. $(Z', Z) = (R\cos\Theta, R\sin\Theta)$ yazın (kutupsal koordinatlar). P1'deki, $\Theta$'nın düzgün dağıldığını ve $R$'den bağımsız olduğunu söyleyen sonucu kullanarak $\frac{Z}{Z'} = \tan\Theta$ değişkeninin Cauchy dağılımına sahip olduğunu gösterin (@prop:cl-cauchy-tangent).
3. $\frac{Z}{|Z'|}$ ile $\frac{Z}{Z'}$ değişkenlerinin neden aynı dağılıma sahip olduğunu açıklayın.
:::

::: exercise exr:sdist-helmert-three {level=2}
1. Mertebesi 3 olan $H$ Helmert matrisini yazın ve $HH^{\mathsf T} = I$ olduğunu kontrol edin.
2. Lan'ın verileri $\mathbf{x} = (4, 7, 10)^{\mathsf T}$ olsun. $\mathbf{y} = H\mathbf{x}$ vektörünü hesaplayın ve $y_2^2 + y_3^2 = \sum_i (x_i - \overline{x})^2$ olduğunu kontrol edin.
3. $\mathbf{X} \sim \mathcal{N}_3(\mu\mathbf{1}, \sigma^2 I)$ için $(Y_1, Y_2, Y_3)$'ün ortak dağılımını verin.
:::

::: exercise exr:sdist-delta-log {level=2}
1. $X_1, X_2, \ldots$ ortalaması $\mu$ olan b.a.d. üstel değişkenler olsun. $\sqrt n(\ln\overline{X} - \ln\mu) \xrightarrow{d} \mathcal{N}(0, 1)$ olduğunu gösterin. Bu limit $\mu$'ye bağlı değildir.
2. Aynısını ortalaması $\mu$ olan b.a.d. Poisson değişkenleri için yapın. Hangi $g$ fonksiyonu, limit varyansı $\mu$'ye bağlı olmayan bir sonuç verir?
:::

::: exercise exr:sdist-normal-sample-helmert {level=3}
@thm:sdist-normal-sample teoremini, $P$ izdüşümü yerine @def:sdist-helmert-matrix içindeki $H$ Helmert matrisiyle ispatlayın. $\mathbf{Y} = H\mathbf{X}$, @prop:sdist-orthogonal-invariance ve @eq:sdist-helmert-split eşitliğini kullanın. $\overline{X}$'i $\mathbf{Y}$'nin hangi koordinatı taşır?
:::

::: exercise exr:sdist-slutsky-quotient {level=3}
1. $Y_n \xrightarrow{\mathbb{P}} c$ olsun ve $h$, $c$ noktasında sürekli bir fonksiyon olsun. $h(Y_n) \xrightarrow{\mathbb{P}} h(c)$ olduğunu ispatlayın.
2. @thm:sdist-slutsky teoremindeki madde 3'ü madde 2'den çıkarın.
3. $X_n \xrightarrow{d} X$ ve bir $c$ sabiti için $Y_n \xrightarrow{d} c$ olsun. $Y_n \xrightarrow{\mathbb{P}} c$ olduğunu ispatlayın. Böylece Slutsky teoremi bu koşulla geçerli olur.
:::

::: exercise exr:sdist-t-density-conditional {level=3}
$t(k)$ dağılımının yoğunluğunu ikinci bir yolla türetin. $V = v$ verildiğinde $T = \frac{Z}{\sqrt{V/k}}$ değişkeni $\mathcal{N}(0, \frac kv)$ dağılımına sahiptir. Buradan $f_k(t) = \int_0^\infty \sqrt{\frac{v}{2\pi k}} e^{-t^2v/(2k)} g_k(v) \, dv$ olur. Burada $g_k$, $\chi^2(k)$ yoğunluğudur. İntegrali hesaplayın ve bunun neden @prop:sdist-t-density ispatındaki hesabın aynısı olduğunu açıklayın.
:::

::: exercise exr:sdist-var-s2 {level=3}
$X_1, \ldots, X_n$ değişkenleri ortalaması $\mu$, varyansı $\sigma^2$ olan b.a.d. değişkenler olsun. $\mu_3 = \mathbb{E}[(X - \mu)^3]$ ve $\mu_4 = \mathbb{E}[(X - \mu)^4]$ merkezî momentlerinin hepsi sonlu olsun.

1. Normal bir örneklem için @thm:sdist-normal-sample teoreminden $\operatorname{Var}(S^2) = \frac{2\sigma^4}{n - 1}$ olduğunu ispatlayın.
2. Genel durumda $\operatorname{Cov}(\overline{X}, S^2) = \frac{\mu_3}{n}$ olduğunu ispatlayın.
3. Genel durumda $\operatorname{Var}(S^2) = \frac{\mu_4}{n} - \frac{(n - 3)\sigma^4}{n(n - 1)}$ olduğunu ispatlayın ve bunu @pit:sdist-variance-not-robust içindeki gibi fazla basıklıkla yazın.
:::

::: exercise exr:sdist-median {level=3}
Simetrik bir dağılımın $m$ merkezi için kestirici olarak örneklem ortalamasını ve örneklem ortancasını karşılaştırmak için @prop:sdist-quantile-asymptotic önermesini kullanın. Her dağılım için $\sqrt n(\overline{X} - m)$ ve $\sqrt n(\hat\xi_{1/2} - m)$ değişkenlerinin asimptotik varyanslarını verin ya da birinin var olmadığını söyleyin.

1. Normal dağılım $\mathcal{N}(m, \sigma^2)$.
2. Yoğunluğu $\frac12 e^{-|x - m|}$ olan Laplace dağılımı.
3. Yoğunluğu $\frac{1}{\pi(1 + (x - m)^2)}$ olan Cauchy dağılımı.
4. $m$ kadar kaydırılmış, yoğunluğu $f_3(x - m)$ olan $t(3)$ dağılımı.
:::

::: exercise exr:sdist-student-z {level=4 source=student1908}
Gosset, $z = \frac{\overline{x} - \mu}{s}$ ile çalıştı. Burada $s^2 = \frac1n\sum_i (x_i - \overline{x})^2$ ifadesinin böleni $n$'dir [@student1908; @hanley2008].

1. $z = \frac{t}{\sqrt{n - 1}}$ olduğunu gösterin. Buradaki $t$, @eq:sdist-studentized içindeki studentlaştırılmış ortalamadır. Ayrıca Gosset'in bulduğu gibi $z$'nin yoğunluğunun $(1 + z^2)^{-n/2}$ ile orantılı olduğunu gösterin.
2. Gosset, normal örneklemler için $s^2$'nin ilk dört momentini hesapladı ve bunları Pearson'ın III. tip eğrisiyle eşleştirdi. $\chi^2(n - 1)$ dağılımından $j = 1, 2, 3, 4$ için $\mathbb{E}[(\frac{ns^2}{\sigma^2})^j]$ değerlerini hesaplayın ve bunların bir gama dağılımının momentleri olduğunu, yani eşleşmenin kesin olduğunu kontrol edin.
3. Gosset, büyüklüğü 4 olan 750 örneklem üretti ve $z$'nin histogramını eğrisiyle karşılaştırdı. Deneyi Go'da normal örneklemlerle tekrarlayın. $|z| > 1$ olan örneklemlerin oranını `TSF` ile bulunan kesin değerle karşılaştırın.
:::

::: exercise exr:sdist-fisher-geometry {level=4 source=fisher1915}
Fisher'ın $t$ dağılımı ispatı, örneklem uzayının geometrisini kullandı [@fisher1915]. $\mathbf{X} \sim \mathcal{N}_n(\mu\mathbf{1}, \sigma^2 I)$ ve $\mathbf{D} = \mathbf{X} - \mu\mathbf{1}$ olsun.

1. $\theta$, $\mathbf{D}$ ile $\mathbf{1}$ arasındaki açı olsun. Studentlaştırılmış ortalamanın $\sqrt{n - 1}\cot\theta$ olduğunu gösterin.
2. $\mathbf{D}$'nin dağılımı yalnızca $\lVert \mathbf{D} \rVert$'ye bağlı olduğundan, $\frac{\mathbf{D}}{\lVert \mathbf{D} \rVert}$ vektörünün dağılımı $\mathbb{R}^n$'nin birim küresi üzerinde düzgündür. $\mathbf{1}$ ile yapılan açının $[\theta, \theta + d\theta]$ aralığında kaldığı küre parçasının alanının $\sin^{n-2}\theta \, d\theta$ ile orantılı olduğunu kabul edin. $\theta$'nın $(0, \pi)$ üzerindeki yoğunluğunu bulun.
3. Değişkeni $t = \sqrt{n - 1}\cot\theta$ olarak değiştirin ve $t(n - 1)$ yoğunluğunu bir sabit farkıyla elde edin.
:::

::: exercise exr:sdist-tables-compute {level=2 compute=true}
Go'daki `examples/P2/dist` paketini kullanın.

1. $k = 1, \ldots, 10, 20, 30, 60, 120$ ve $\alpha = 0.05, 0.025, 0.005$ için $t_{k,\alpha}$ tablosunu üç ondalıkla yazdırın. $t_{10,0.025} = 2.228$ olduğunu kontrol edin.
2. $k = 1, \ldots, 10$ için $\chi^2_{k,0.05}$ ve $\chi^2_{k,0.95}$ değerlerini yazdırın. $\chi^2_{1,0.05} = 3.841$ olduğunu kontrol edin ve $\chi^2_{2,\alpha}$ değerini $-2\ln\alpha$ ile karşılaştırın.
3. $m = 1, 2, 3, 5, 10$ ve $n = 5, 10, 20$ için $F_{m,n,0.05}$ değerlerini yazdırın. $F_{3,20,0.05} = 3.098$ ve $F_{1,n,0.05} = t_{n,0.025}^2$ olduğunu kontrol edin.
4. $t_{k,0.025}$ değerinin $1.96$'ya yuvarlanması için $k$ en az ne kadar büyük olmalıdır?
:::

## Konuşalım

- Normal bir örneklemin ortalamasının ve yayılımının neden bağımsız olduğunu, @fig:sdist-helmert içindeki resimle ve hiç formül kullanmadan bir arkadaşınıza açıklayın. Resim üstel veriler için neden bozulur?
- Bir meslektaşınız şöyle diyor: “İki varyans için $F$ testi ile iki ortalama için $t$ testi aynı varsayımları ister, bu yüzden aynı ölçüde güvenlidir.” Yanıt vermek için @pit:sdist-variance-not-robust ve @fig:sdist-slutsky kullanın.
