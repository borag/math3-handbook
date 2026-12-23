---
title: "Aşırı örnekleme"
source: content/C6-signal-processing/02-sampling/04-smpl-oversampling.md
source_hash: "04d290cc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Gerçek örneklerin küçük hataları vardır ve bazen bir örnek kaybolur. Nyquist hızında birinci sorun ciddidir, ikincisinin ise çaresi yoktur. Biraz daha yüksek bir hız ikisini de çözer.

## sinc fonksiyonunun zayıflığı

Hız $1$ olsun ve her örneğin büyüklüğü en çok $\varepsilon$ olan bir hatası bulunsun. Bir $t$ noktasında örnekleme serisi en çok $\varepsilon \sum_n |\operatorname{sinc}(t - n)|$ kadar değişir. $t$ tam sayı değilse her $n$ için $|\sin \pi(t - n)| = |\sin \pi t|$'dir. Demek ki bu toplam $\frac{|\sin \pi t|}{\pi} \sum_n \frac{1}{|t - n|} = \infty$'dur. $t = \frac12$'de $|n| \le 10$ olan terimler $2.75$, $|n| \le 1000$ olanlar $5.65$ verir. Her hata, $\operatorname{sinc}(\frac12 - n)$'nin işaretiyle $\varepsilon$ ise hatalar sınırsız birikir.

::: definition def:smpl-oversampling (Aşırı örnekleme)
$f$, $[-\frac W2, \frac W2]$'ye bant sınırlı olsun. $f$'yi, $\lambda > 1$ ile bir $F = \lambda W$ hızında örneklemeye $\lambda$ çarpanıyla **aşırı örnekleme** (oversampling) denir.
:::

::: lean def:smpl-oversampling
:::

$\lambda > 1$ için spektrumun kopyaları arasında genişliği $F - W$ olan boşluklar vardır. O zaman tek bir kopyayı kesip çıkaran kutunun, boşlukların içinde eğik kenarları olabilir ve çekirdeği daha hızlı azalır.

::: proposition prop:smpl-fast-kernel (Hızlı çekirdekler) {lean="none: the formula with a fast kernel needs the sampling theorem with oversampling and Fourier inversion for the kernel, which Mathlib does not give in this form"}
$f$ sürekli ve $[-\frac W2, \frac W2]$'ye bant sınırlı olsun ve $\lambda > 1$ ile $F = \lambda W$ olsun. $\hat g$, $|\xi| \le \frac W2$ için $1$ ve $|\xi| \ge F - \frac W2$ için $0$ olan sınırlı ölçülebilir bir fonksiyon ve $g(t) = \int \hat g(\xi)\, e^{2\pi i t\xi} \, d\xi$ olsun.

1. Her gerçek $t$ için
$$ f(t) = \frac1F \sum_n f(n/F)\, g(t - n/F) , $$ {#eq:smpl-kernel-series}
olur ve $|n| \le N$ üzerinden toplamlar $t$'ye göre düzgün yakınsar.
2. $\hat g$ her iki yanda bir doğru boyunca $1$'den $0$'a inerse $g(t) = F \operatorname{sinc}(Ft) \operatorname{sinc}((F - W)t)$ olur. $|x[n] - f(\frac nF)| \le \varepsilon$ sağlayan $x[n]$ örnekleriyle, madde 1'deki seri $f(t)$'den her $t$'de en çok $\varepsilon \sqrt{\frac{\lambda}{\lambda - 1}}$ kadar farklıdır.
3. $\hat g$'nin her mertebeden türevi varsa her $m$ için, $|g(t)| \le C_m (1 + |t|)^{-m}$ olan bir $C_m$ sabiti vardır.
:::

::: proof
*Madde 1.* $T_N(\xi) = \frac1F \sum_{|n| \le N} f(\frac nF)\, e^{-2\pi i n\xi/F}$ olsun. @thm:smpl-spectrum gereğince $T_N$, her sınırlı aralığın $L^2$'sinde $\sum_k \hat f(\xi + kF)$'ye yakınsar. $k \ne 0$ olan kopyalar, sıfır ölçülü bir küme farkıyla, $|\xi| < F - \frac W2$ için $0$'dır ve başka yerlerde $\hat g$ fonksiyonu $0$'dır. $\hat f \ne 0$ olan yerde $\hat g = 1$'dir. Demek ki $L^2(\mathbb{R})$ içinde $\hat g\, T_N \to \hat f$ olur. Bütün bu fonksiyonlar $|\xi| > F$ için $0$'dır, dolayısıyla Cauchy-Schwarz eşitsizliği gereğince yakınsama $L^1(\mathbb{R})$ içinde de geçerlidir. $\hat g\, T_N$'nin ters dönüşümü $\frac1F \sum_{|n| \le N} f(\frac nF)\, g(t - \frac nF)$'dir. Bu, $f(t)$'den her $t$'de en çok $\int |\hat g\, T_N - \hat f| \to 0$ kadar farklıdır.

*Madde 2.* $c = F - W$ olsun. $\mathbf{1}_{[-F/2, F/2]}$ ve $\frac1c \mathbf{1}_{[-c/2, c/2]}$ kutularının evrişiminin $\xi$'deki değeri, $\xi$'nin çevresindeki $c$ uzunluğundaki aralığın $[-\frac F2, \frac F2]$ içinde kalan kesridir. Bu, $|\xi| \le \frac W2$ için $1$, $|\xi| \ge F - \frac W2$ için $0$'dır ve arada doğrusaldır. Demek ki $\hat g$'dir ve $g$, iki ters dönüşümün, yani $F \operatorname{sinc}(Ft)$ ile $\operatorname{sinc}(ct)$'nin çarpımıdır (@ex:ftr-four, @thm:ftr-convolution).

$u = Ft$ ve $a = \frac cF = 1 - \frac1\lambda$ koyun. Hata en çok $\varepsilon \sum_n |\operatorname{sinc}(u - n) \operatorname{sinc}(a(u - n))|$'dir. Cauchy-Schwarz eşitsizliği gereğince bu toplam en çok, $\sum_n \operatorname{sinc}(u - n)^2$ ile $\sum_n \operatorname{sinc}(a(u - n))^2$ çarpımının karekökü kadardır. Birinci toplam @eq:psum-sinc-squares gereğince $1$'dir. $s$'nin $\operatorname{sinc}(a(u - s))$ fonksiyonu $[-\frac12, \frac12]$'ye bant sınırlıdır. Demek ki @eq:psum-sampling-energy gereğince ikinci toplam $\int \operatorname{sinc}(as)^2 \, ds = \frac1a = \frac{\lambda}{\lambda - 1}$'dir.

*Madde 3.* $t \ne 0$ için $m$ kez kısmi integral alın. Bu, $|g(t)|$'nin en çok bir sabit çarpı $|t|^{-m}$ olduğunu gösterir. $|t| \le 1$ için $|g(t)| \le \int |\hat g|$ kullanın.
:::

@fig:smpl-kernels içindeki resim iki çekirdeği $\lambda = 2$ için karşılaştırır.

::: figure fig:smpl-kernels {fig=c6-smpl-kernels width=0.95}
(a) $u = Ft$ ile, $\operatorname{sinc}(u)$ çekirdeği (kesikli) ve $\operatorname{sinc}(u) \operatorname{sinc}(\frac u2)$ hızlı çekirdeği (düz). (b) Bunların $\frac1F$ çarpanı farkıyla dönüşümleri: bir kutu ve bir yamuk.
:::

$\lambda = 2$'de hata sabiti en çok $\sqrt2$'dir; Nyquist hızında ise $\infty$'dur.

## Kayıp bir örnek

$f(\frac nF)$ örnekleri, sonlu bir $E$ kümesindekiler dışında bütün $n$'ler için bilinsin. Nyquist hızında bunlar herhangi bir değer alabilir. $\lambda > 1$ için alamazlar.

::: theorem thm:smpl-missing (Kayıp örnekler) {lean="none: the linear system for lost samples needs the oversampled sampling formula and the invertibility of an operator on band-limited functions, which Mathlib does not have"}
$f$ sürekli ve $[-\frac W2, \frac W2]$'ye bant sınırlı, $\lambda > 1$ ile $F = \lambda W$ ve $E \subset \mathbb{Z}$ sonlu olsun. O zaman $n \notin E$ olan $f(\frac nF)$ sayıları bütün ötekileri belirler. $m \in E$ için $v_m = f(\frac mF)$ sayıları şu doğrusal sistemin biricik çözümüdür:
$$ v_m - \frac1\lambda \sum_{n \in E} \operatorname{sinc}\Big( \frac{m - n}{\lambda} \Big) v_n = \frac1\lambda \sum_{n \notin E} \operatorname{sinc}\Big( \frac{m - n}{\lambda} \Big) f(n/F) \qquad (m \in E) , $$ {#eq:smpl-missing}
ve sistemin matrisi simetrik ve pozitif tanımlıdır.
:::

::: proof
@prop:smpl-fast-kernel önermesinde $\hat g = \mathbf{1}_{[-W/2, W/2]}$ alın. O zaman @eq:smpl-kernel-series, $t = \frac mF$'de $f(\frac mF) = \frac1\lambda \sum_n \operatorname{sinc}(\frac{m - n}{\lambda})\, f(\frac nF)$ biçimini alır. Seri mutlak yakınsar, çünkü iki çarpanın da karelerinin toplamı sonludur. $n \in E$ olan terimleri sola geçirin. Bu, @eq:smpl-missing sistemidir.

$A$, elemanları $\frac1\lambda \operatorname{sinc}(\frac{m - n}{\lambda}) = \frac{1}{2\pi} \int_{-\pi/\lambda}^{\pi/\lambda} e^{i(m - n)\omega} \, d\omega$ olan matris olsun; o zaman $I - A$ sistemin matrisidir. $n \in E$ için $v_n$ karmaşık sayıları verildiğinde $V(\omega) = \sum_{n \in E} v_n e^{-in\omega}$ olsun. O zaman $\sum_{m,n} \overline{v_m} A_{mn} v_n$, $\frac{1}{2\pi} |V|^2$'nin $|\omega| \le \frac\pi\lambda$ üzerindeki integralidir ve $\sum_n |v_n|^2$ aynı integralin $|\omega| \le \pi$ üzerindeki değeridir. Demek ki $\sum_{m,n} \overline{v_m} (I - A)_{mn} v_n$, geri kalan $\frac\pi\lambda < |\omega| \le \pi$ üzerindeki integraldir ve en az $0$'dır. Ama $V$, $z = e^{-i\omega}$'nın bir kuvveti çarpı $z$'nin bir polinomudur. $v \ne 0$ ise $|z| = 1$ çemberi üzerinde sonlu sayıda sıfırı vardır, dolayısıyla geri kalan üzerindeki integral pozitiftir. Demek ki matris pozitif tanımlıdır ve sistemin tek bir çözümü vardır.
:::

Tek bir kayıp örnek için, yani $E = \{0\}$ için, sistem tek bir denklemdir ve şunu verir:
$$ f(0) = \frac{1}{\lambda - 1} \sum_{n \ne 0} \operatorname{sinc}\Big( \frac n\lambda \Big) f(n/F) . $$ {#eq:smpl-one-lost}

::: example ex:smpl-lost-sample (Nyquist hızının iki katında tek bir kayıp örnek)
$\lambda = 2$ ve $F = 1$ olsun; o zaman $f$, $[-\frac14, \frac14]$'e bant sınırlıdır. Çift sayı olan $n \ne 0$ için $\operatorname{sinc}(\frac n2)$ çarpanı $0$'dır. Demek ki $f(0) = \frac2\pi ( f(1) + f(-1) ) - \frac{2}{3\pi} ( f(3) + f(-3) ) + \cdots$ olur. Bunu $f(0) = 1$ olan $f(t) = \operatorname{sinc}(\frac t4)^2$ üzerinde deneyin. Örnekler $f(\pm1) = \frac{8}{\pi^2}$ ve $f(\pm3) = \frac{8}{9\pi^2}$'dir. $|n| = 1$ olan terimler $1.0320$, $|n| \le 3$ olanlar $0.9938$, $|n| \le 5$ olanlar $1.0021$ verir.
:::

::: pitfall pit:smpl-many-lost
$I - A$'nın en küçük özdeğeri, öteki örneklerin hatalarının ne kadar büyüyebileceğini söyler. $\lambda = 2$ için bu, tek bir kayıp örnekte $0.5$, art arda on kayıp örnekte $5.4 \cdot 10^{-7}$'dir. On örnek için formül doğrudur ve işe yaramaz.
:::

::: check chk:smpl-oversampling
1. @ex:smpl-lost-sample örneğinde, indisi tek sayı olan her örneğin büyüklüğü en çok $\varepsilon$ olan bir hatası var. $f(0)$ formülünün hatası istenildiği kadar büyük olabilir mi?
2. @thm:smpl-missing teoreminin ispatı sonsuz bir $E$ kümesi için neden bozulur?
:::
