---
title: "Alıştırmalar"
source: content/C6-signal-processing/02-sampling/exercises.md
source_hash: "c0a42ba0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:smpl-five-thousand {level=1}
$\sin(2\pi \cdot 5000\, t)$ tonu saniyede $8000$ örnekle örnekleniyor. Hangi tonu, hangi işaretle duyarsınız? Cevabınızı $n = 0, 1, 2$ için örneklerle kontrol edin.
:::

::: exercise exr:smpl-eighty-decibels {level=1}
Tam bir sinüs için en az $80$ dB'lik bir sinyal-gürültü oranı elde etmek üzere düzgün bir niceleyicinin kaç bite ihtiyacı vardır? Bu bit sayısıyla oran ne olur?
:::

::: exercise exr:smpl-every-second {level=1}
Çift sayı olan $n$'ler için $w[n] = 1$ olmak üzere $w = (\dots, 1, 0, 1, 0, \dots)$ ve $x \in \ell^1$ olsun.

1. $w[n]$'yi $(-1)^n$ ile yazın ve $w[n]\, x[n]$ sinyalinin dönüşümünün $\frac12 \big( \hat x(\omega) + \hat x(\omega + \pi) \big)$ olduğunu gösterin.
2. $\frac\pi2 \le |\omega| \le \pi$ için $\hat x(\omega) = 0$ olsun. Hangi filtre $w[n]\, x[n]$'den $x$'i geri verir?
:::

::: exercise exr:smpl-radio-band {level=1}
Frekans modülasyonlu radyo istasyonları $88$ MHz ile $108$ MHz arasındaki bandı kullanır. Bandın tamamı için hızı @sec:smpl-irregular kısmındaki gibi bulun. $100$ MHz'deki bir istasyon hangi frekansa katlanır?
:::

::: exercise exr:smpl-folding {level=2}
@prop:smpl-folding önermesini ispatlayın. Madde 2'de $\nu_0 = \frac F2$ uç durumunu dikkatle ele alın.
:::

::: exercise exr:smpl-folded-phase {level=2}
$\nu_0$ ve $s$, @prop:smpl-folding önermesindeki gibi $\nu$ ve $F$'ye ait olsun.

1. $\cos(2\pi\nu t + \varphi)$'nin $F$ hızındaki örneklerinin $\cos(2\pi\nu_0 t + s\varphi)$'nin örnekleri olduğunu gösterin. Bundan bir sinüsün işareti için kuralı çıkarın.
2. $\sin(2\pi \cdot 3000\, t) + \sin(2\pi \cdot 5000\, t)$'yi $8000$ hızında örnekleyin. Ne elde edersiniz?
3. $\nu = \frac F2$ olduğunda $\cos(2\pi\nu t + \varphi)$'nin örnekleri size $\varphi$ hakkında ne söyler?
:::

::: exercise exr:smpl-hold {level=2}
@prop:smpl-hold önermesini ispatlayın.

1. $[\frac nF, \frac{n+1}{F})$ üzerinde $1$, başka her yerde $0$ olan fonksiyonun dönüşümünü bulun ve toplayın.
2. $\Lambda = \mathbf{1}_{[-1/2, 1/2]} * \mathbf{1}_{[-1/2, 1/2]}$ üçgeniyle $Lx(t) = \sum_n x[n]\, \Lambda(Ft - n)$ olduğunu gösterin ve dönüşümünü bulun.
3. $a = \frac nF$ ve $b = \frac{n+1}{F}$ örneklerinin arasındaki bir $t$ zamanı için $c$'yi, $\varphi(s) = f(s) - Lx(s) - c(s - a)(s - b)$ fonksiyonu $s = t$'de $0$ olacak biçimde seçin. Rolle teoremini iki kez kullanın ve sınırı çıkarın.
:::

::: exercise exr:smpl-lost-sample-three {level=2}
Bir $f$ fonksiyonu $[-\frac16, \frac16]$'ya bant sınırlıdır ve tam sayılarda örnekleniyor, dolayısıyla $\lambda = 3$'tür. $f(0)$ örneği kayıptır.

1. $f(0)$ için formülü yazın.
2. Formülü $f(t) = \operatorname{sinc}(\frac t6)^2$ üzerinde $|n| \le 2$ terimleriyle ve $|n| \le 5$ terimleriyle deneyin.
:::

::: exercise exr:smpl-downsampling {level=2}
@prop:smpl-resampling önermesinin 2. maddesini ispatlayın. Sonra $M = 2$ için formülü, $|a| < 1$ olmak üzere $n \ge 0$ için $x[n] = a^n$ ve $n < 0$ için $x[n] = 0$ olan sinyal üzerinde kontrol edin.
:::

::: exercise exr:smpl-exchange-rates {level=2}
$L, M \ge 1$ olsun. Bütün $x$ sinyalleri için $\downarrow_M \uparrow_L x = \uparrow_L \downarrow_M x$ eşitliğinin, ancak ve ancak $L$ ve $M$'nin $1$'den büyük ortak böleni yoksa geçerli olduğunu gösterin.
:::

::: exercise exr:smpl-sigma-delta-state {level=3}
@lem:smpl-sigma-delta-state lemmasını ispatlayın.

1. $|u[n-1]| \le 1$'den $|u[n]| \le 1$ çıktığını gösterin.
2. $|u[n]| \le 1$ olan $u[n]$ verilsin. $q[n]$'yi $u[n] - x[n]$'nin işaretinden seçin ve $u[n-1]$'i bulun. Sonucu çıkarın.
3. Geriye doğru kurma, @eq:smpl-sigma-delta içindeki $q[n]$ kuralını da sağlar mı? İstisnayı bulun.
:::

::: exercise exr:smpl-nyquist-loss {level=3}
$f$, $[-\frac F2, \frac F2]$'ye bant sınırlı olsun ve $F$ hızında örneklensin, dolayısıyla $\lambda = 1$ olsun.

1. $E \ne \emptyset$ tam sayıların sonlu bir kümesi olsun. $n \notin E$ olan örneklerin, $n \in E$ olanlar hakkında hiçbir şey söylemediğini gösterin.
2. Şimdi $f$ ayrıca, $\sum_n |f(\frac nF)| < \infty$ ile, integrallenebilir olsun. $\sum_n (-1)^n f(\frac nF) = 0$ olduğunu gösterin.
3. $\operatorname{sinc}(t) + \operatorname{sinc}(t - 1)$ ile, integrallenebilir $f$ için bile iki kayıp örneğin bulunamayacağını gösterin.
:::

::: exercise exr:smpl-constant-input {level=3}
$m$ tam sayı ve $0 \le \theta < 1$ olmak üzere $x = (m + \theta)\Delta$ olsun. Bir algılayıcı düzgün bir niceleyiciye $x$'i, her zaman aynı $x$'i gönderir.

1. Titretme gürültüsü olmadan $N$ çıktının ortalaması nedir? Hangi $x$'ler için $x$'e eşittir?
2. $D$, $[-\frac\Delta2, \frac\Delta2)$ üzerinde düzgün dağılmış olsun. Titretme gürültüsü çıkarılmadığı hâlde $Q(x + D)$'nin beklenen değerinin $x$ ve varyansının $\theta(1 - \theta)\Delta^2$ olduğunu gösterin.
3. Ortalamalarının standart sapmasının her $x$ için en çok $\frac{\Delta}{100}$ olması için, bağımsız titretme gürültülü kaç çıktıya ihtiyacınız vardır? Titretme gürültüsü çıkarılırsa cevap nedir?
:::

::: exercise exr:smpl-bad-folding {level=3}
$\psi$, $[-\frac12, \frac12]$ dışında $0$ olan ve özdeş olarak $0$ olmayan pürüzsüz bir fonksiyon olsun. $M \ge 1$ için $f_M$, dönüşümü $\sum_{k=1}^{M} \psi(\xi - k)$ olan fonksiyon olsun. $F = 1$ hızını alın.

1. $P_1 f_M$'yi ve $\lVert f_M - P_1 f_M \rVert$'yi bulun.
2. @prop:smpl-prefilter önermesinin gösterimiyle, $f_M$'nin örneklerini ve $Sf_M$'nin normunu bulun.
3. $\lVert f_M - Sf_M \rVert = \sqrt{1 + M}\, \lVert f_M - P_1 f_M \rVert$ olduğunu gösterin.
:::

::: exercise exr:smpl-second-order {level=4 source=daubechiesdevore2003}
İkinci mertebeden bir sigma-delta dönüştürücünün iki durumu vardır: $u[n] = u[n-1] + x[n] - q[n]$ ve $v[n] = v[n-1] + u[n]$.

1. $x[n] - q[n] = v[n] - 2v[n-1] + v[n-2]$ olduğunu gösterin.
2. Bütün $n \in \mathbb{Z}$'ler için $|v[n]| \le K$ olsun. $g_1$, @thm:smpl-sigma-delta teoremindeki gibi, iki kez sürekli türevlenebilir ve $g_1''$ integrallenebilir olsun. Filtrelenmiş bitlerin $f$'yi en çok $\frac{K}{\lambda^2} \int |g_1''|$ hatasıyla verdiğini gösterin.
3. Bitlerin kuralı şimdi $v$'yi sınırlı tutmak zorundadır. $|x[n]| \le a < 1$ için bitlerin nasıl seçildiğini kaynaktan okuyun ve ispatı açıklayın. Kuralı bir programla deneyin.
:::

::: exercise exr:smpl-landau {level=4 source=landau1967}
@sec:smpl-irregular kısmındaki Landau teoremi üzerine bir rapor yazın. İfadeyi tek bir aralık için ve $\pm[a, b]$ bantları için açıklayın. Sonra ispatın fikrini açıklayın; bu ispat, spektrumu $T$ içinde olan ve enerjisinin neredeyse tamamı uzun bir zaman aralığında bulunan fonksiyonları sayar.
:::

::: exercise exr:smpl-sigma-delta-run {level=2 compute=true}
@alg:smpl-sigma-delta için bir program yazın. @fig:smpl-sigma-delta içindeki $f$ fonksiyonunu, $g_1(s) = 2 \operatorname{sinc}(2s) \operatorname{sinc}(s)$ çekirdeğini, $[-30, 30]$ üzerindeki örnekleri ve $0$ başlangıç durumunu alın. $\lambda = 8, 16, 32, 64, 128$ için $[-4, 4]$ üzerindeki en büyük hatayı bulun ve $\frac C\lambda$ ile karşılaştırın. $q[n]$, $x[n]$'nin işareti olursa ne olur?
:::

::: exercise exr:smpl-lean {level=2 lean=true}
Mathlib'in `Real.sinc x` fonksiyonu, $0$'daki değeri $1$ olmak üzere $\frac{\sin x}{x}$'tir. Bütün $x$'ler için $|\operatorname{sinc} x| \le 1$ olduğunu, $0$'daki değerin $1$ olduğunu ve her $n \ne 0$ tam sayısı için `Real.sinc (π * n)` değerinin $0$ olduğunu Lean'de ifade edin ve ispatlayın.
:::

::: lean exr:smpl-lean
:::

## Konuşalım

- Bir arkadaşınız şöyle diyor: “Saniyede $8000$ örnekle kaydediyorum ve yüksek tonları sonra bir programla temizliyorum.” Neyin yanlış gittiğini açıklayın.
- Yuvarlama bir hatadır, gürültü bir hatadır, yine de yuvarlamadan önceki gürültü sonucu daha iyi yapar. Bunu $0.4$ adımlık sabit bir girdiyle açıklayın.
- Proje: dönen bir tekerleği ya da bir vantilatörü, saniyedeki resim sayısını bildiğiniz bir telefonla filme alın. Uyan gerçek hızları listeleyin ve doğru olanı başka bir hızdaki ikinci bir filmle bulun.
