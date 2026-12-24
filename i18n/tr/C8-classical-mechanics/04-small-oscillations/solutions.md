---
title: "Çözümler"
source: content/C8-classical-mechanics/04-small-oscillations/solutions.md
source_hash: "3a8c234c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:sosc-opening
1. Burada $U = \frac14(q^2 - 1)^2$ ve $U' = q(q^2 - 1)$'dir, dolayısıyla denge noktaları $0$, $1$ ve $-1$'dir. $U'' = 3q^2 - 1$'dir. $\pm1$'de bu $2$'dir, dolayısıyla bunlar kesin minimumdur ve kararlıdır. $0$'da $-1$'dir, dolayısıyla @prop:sosc-maximum-unstable gereğince $0$ kararsızdır.
2. Hayır. Potansiyel enerji masa üzerinde sabittir, dolayısıyla minimum kesin değildir. Küçük bir itme $q = a + bt$ verir ve top her sınırlı komşuluğu terk eder. Sürtünme onu durdururdu, ama doğal bir sistemde sürtünme yoktur.
3. Burada $p = v$'dir, dolayısıyla $V = qv$'dir. Denklem $q'' = \sin q$'dur, dolayısıyla $\dot{V} = v^2 + q\sin q$'dur. Bu, $\lvert q\rvert < \pi$ ve $(q, v) \ne (0, 0)$ için pozitiftir.
:::

::: answer chk:sosc-linearization
1. $T = \frac12m(1 + 4k^2x^2)x'^2$ ve $U = mgkx^2$'dir. Demek ki $T_0 = m$ ve $U_0 = 2mgk$'dir ve frekans $\sqrt{U_0/T_0} = \sqrt{2gk}$'dir.
2. @eq:sosc-congruence gereğince koordinat değiştiğinde her iki sayı da aynı $J^2$ çarpanını alır, dolayısıyla $U_0/T_0$ oranı aynı kalır.
3. Hiçbir şey. Burada $U_0 = 0$'dır ve @pit:sosc-flat, $L_2$'si bu olan bir kararlı ve bir kararsız sistem verir.
:::

::: answer chk:sosc-normal-modes
1. $(2 - \lambda)^2 - 1 = 0$, $(1, -1)$ biçimiyle $\lambda_1 = 1$'i ve $(1, 1)$ biçimiyle $\lambda_2 = 3$'ü verir.
2. $a$, $b$, $A$, $\delta$ sayılarıyla $q(t) = (a + bt)s_1 + A\cos(2t - \delta)\,s_2$. Hareket ancak ve ancak $b = 0$ ise periyodiktir.
3. Matrisler simetriktir, dolayısıyla $s_j \cdot U_0s_k = s_k \cdot U_0s_j$'dir. Sol taraf $\lambda_k\,s_j \cdot T_0s_k$, sağ taraf $\lambda_j\,s_k \cdot T_0s_j = \lambda_j\,s_j \cdot T_0s_k$'dir. Demek ki $(\lambda_k - \lambda_j)\,s_j \cdot T_0s_k = 0$'dır ve birinci çarpan $0$ değildir.
:::

::: answer chk:sosc-examples
1. Saniye cinsinden frekans $0.765367\sqrt{g/\ell}$'dir. Demek ki periyot $2\pi/(0.765367\sqrt{9.81}) \approx 2.62$ s'dir.
2. Hayır. $(A, A)$ başlangıcı birinci biçimin bir katıdır, dolayısıyla yalnızca birinci mod hareket eder. Her iki sarkaç da sabit $A$ genliğiyle salınır ve yay hiç gerilmez.
3. $U_2 = \frac12k\sum(q_{j+1} - q_j)^2$ yalnızca bütün farklar $0$ ise $0$'dır. O zaman bütün $q_j$'ler $q_0 = 0$'a eşittir. Demek ki $U_0$ pozitif tanımlıdır ve bütün kökler pozitiftir.
:::

::: answer chk:sosc-rayleigh
1. $R(1, 1) = (2 + 1)/(2 + 1 + 1 + 1) = \frac35$'tir, dolayısıyla $\nu_1 \le \sqrt{3/5} = 0.774597$'dir. Gerçek değer $0.765367$'dir.
2. $i$ ve $j$ kütleleri arasındaki yeni yay, $q \cdot U_0q$'ya $k'(q_i - q_j)^2$ ekler. Bu form pozitif yarı tanımlıdır, dolayısıyla @prop:sosc-stiffer gereğince hiçbir frekans düşmez. $q_i = q_j$ olan bir mod frekansını korur.
3. Hiçbiri. $q_1 = 0$ ile denklem $(2 - r\lambda)(1 - \lambda) - 1 = r\lambda^2 - (2 + r)\lambda + 1 = 0$'dır. Sol taraf $\lambda = 0$'da $1$, $\lambda = 1$'de $-1$ ve $\lambda = 1 + \frac2r = \frac{11}{3}$'te $1$'dir.
:::

::: answer chk:sosc-forced
1. $f_1 = \sqrt2$ ve $f_2 = 0$'dır. Demek ki tek rezonans $\Omega = 1$'dedir. İkinci mod kuvveti hissetmez.
2. Birinci biçim $s_1 = (1, 1, 1)/\sqrt{2 + r}$'dir, dolayısıyla $f_1 = 1/\sqrt{2 + r}$'dir. $y_1'' = f_1\cos\Omega t$ denklemi $y_1 = -f_1\cos(\Omega t)/\Omega^2 + a + bt$ verir. Kuvvete yanıt, her $\Omega > 0$ için bütün molekülün sınırlı bir hareketidir. $a + bt$ kısmı başlangıçtan gelir.
3. @eq:sosc-amplitude gereğince genlik $1/\sqrt{(1 - \Omega^2)^2 + 0.01\,\Omega^2}$'dir. $\Omega = 1$'de $10$'dur. $\Omega = 0$'a yakınken $1$'e yakındır.
:::

::: answer chk:sosc-parametric
1. Başlangıçları $(1, 0)$ ve $(0, 1)$ olan çözümler $\cos\nu t$ ve $\sin(\nu t)/\nu$'dür. Demek ki
$$ M = \begin{pmatrix} \cos\nu\tau & \sin(\nu\tau)/\nu \\ -\nu\sin\nu\tau & \cos\nu\tau \end{pmatrix} , \qquad \det M = \cos^2\nu\tau + \sin^2\nu\tau = 1 . $$
2. Yarı periyotla, $1.5$ s. Katsayı, salıncağın frekansının iki katıyla değişmelidir.
3. Tahmin, saniyede $\Omega = \sqrt{2g\ell}/d = \sqrt{2 \cdot 9.81 \cdot 0.2}/0.003 \approx 660$ radyandır. Bu, dakikada $660 \cdot 60/(2\pi) \approx 6300$ devirdir. Burada $d/\ell = 0.015$ küçüktür, dolayısıyla limit koşulu doğrusal denklem için iyi bir tahmindir.
:::

## Alıştırmalar

::: solution exr:sosc-two-masses
Potansiyel enerji $\frac12k\bigl( q_1^2 + (q_2 - q_1)^2 + q_2^2 \bigr)$'dir. Demek ki $T_0 = mI$ ve $U_0 = k\begin{pmatrix} 2 & -1 \\ -1 & 2 \end{pmatrix}$'dir. $\mu = m\lambda/k$ ile denklem $(2 - \mu)^2 - 1 = 0$'dır, dolayısıyla $\mu = 1$ ya da $\mu = 3$'tür.

Normal frekanslar $(1, 1)$ biçimiyle $\sqrt{k/m}$ ve $(1, -1)$ biçimiyle $\sqrt{3k/m}$'dir. Birinci modda ortadaki yayın uzunluğu değişmez. İkincide kütleler birbirine karşı hareket eder.
:::

::: solution exr:sosc-free-chain
Bu, $r = 1$ ile @ex:sosc-co2 örneğidir. $k/m$ biriminde kökler $0$, $1$ ve $1 + 2 = 3$'tür. Biçimler $(1, 1, 1)$, $(1, 0, -1)$ ve $(1, -2, 1)$'dir.

Sonuncuyu kontrol edin: $U_0(1, -2, 1) = (3, -6, 3) = 3\,(1, -2, 1)$. Sıfır mod $(1, 1, 1)$'dir; bu, bütün zincirin doğru boyunca bir hareketidir.
:::

::: solution exr:sosc-peak
@eq:sosc-amplitude gereğince genlik $1/\sqrt{(1 - \Omega^2)^2 + 0.01\,\Omega^2}$'dir. Şunları verir:

| $\Omega$ | $0.9$ | $1$ | $1.1$ | $2$ |
| --- | --- | --- | --- | --- |
| genlik | $4.76$ | $10$ | $4.22$ | $0.333$ |

En büyük genlik $\Omega = \sqrt{1 - 0.005} = 0.997497$'dedir. Orada $(1 - \Omega^2)^2 = 0.000025$ ve $0.01\,\Omega^2 = 0.00995$'tir, dolayısıyla genlik $1/\sqrt{0.009975} = 10.0125$'tir. Tepe, $1$'in biraz solunda ve $10$'dan biraz daha yüksektir.
:::

::: solution exr:sosc-well
$U = \frac12q^2 + \frac1q$ ve $U' = q - \frac{1}{q^2}$'dir; bu, $q > 0$ üzerinde yalnızca $q = 1$'de $0$'dır. Orada $U'' = 1 + \frac{2}{q^3} = 3 > 0$'dır. Demek ki $1$ kesin bir minimumdur ve @thm:sosc-lagrange-dirichlet gereğince kararlıdır. $T_0 = 1$ ve $U_0 = 3$ ile frekans $\sqrt3$'tür.
:::

::: solution exr:sosc-equilibria
Sabit bir $q(t) = p$ eğrisi için $q' = 0$ ve $q'' = 0$'dır. O zaman @eq:lagm-natural-equations denklemlerinin sol tarafı $0$'dır. Demek ki eğri, ancak ve ancak bütün $i$'ler için $\partial U/\partial q^i(p) = 0$, yani $dU(p) = 0$ ise bir harekettir.

Bir haritada alan $Z(q, v) = (v, a(q, v))$'dir; burada $a(q, v)$, @eq:lagm-natural-equations denklemlerinin ivmeler için çözümüdür. $Z(q, v) = 0$ ise $v = 0$ ve $a(q, 0) = 0$'dır. $v = 0$ için denklemler $\sum_jg_{ij}(q)\,a^j(q, 0) = -\partial U/\partial q^i(q)$ der. $(g_{ij})$ matrisi tersinirdir, dolayısıyla $a(q, 0) = 0$, ancak ve ancak $dU(q) = 0$ ise geçerlidir.
:::

::: solution exr:sosc-double
$(0, 0)$ yakınında $\cos\Delta = 1$ ve $\sin\theta_i = \theta_i$ koyar ve üçüncü mertebeden olan $\sin\Delta\,\theta_i'^2$'li terimleri atarız. Denklemler $2\theta_1'' + \theta_2'' = -2\theta_1$ ve $\theta_1'' + \theta_2'' = -\theta_2$ olur. Bunlar @eq:sosc-double-matrices matrisleridir ve $\lambda^2 - 4\lambda + 2 = 0$, $\nu^2 = 2 \mp \sqrt2$ verir.

$(0, \pi)$'de $\theta_2 = \pi + \phi$ koyun. Şimdi birinci mertebeye kadar $\cos\Delta = -1$ ve $\sin\theta_2 = -\phi$'dir. Denklemler $2\theta_1'' - \phi'' = -2\theta_1$ ve $-\theta_1'' + \phi'' = \phi$ olur, dolayısıyla
$$ T_0 = \begin{pmatrix} 2 & -1 \\ -1 & 1 \end{pmatrix} , \qquad U_0 = \begin{pmatrix} 2 & 0 \\ 0 & -1 \end{pmatrix} , \qquad \det(U_0 - \lambda T_0) = (2 - 2\lambda)(-1 - \lambda) - \lambda^2 = \lambda^2 - 2 . $$
Kökler $\lambda = \pm\sqrt2$'dir. $s = (u, w)$ için ikinci satır $-w = \lambda(w - u)$ der, dolayısıyla $w/u = \lambda/(1 + \lambda)$'dır. Bu, $\sqrt2$ için $2 - \sqrt2$, $-\sqrt2$ için $2 + \sqrt2$'dir.

$\kappa = 2^{1/4}$ olsun. Doğrusallaştırılmış sistemin her hareketi $A\cos(\kappa t - \delta)\,(1, 2 - \sqrt2) + (ae^{\kappa t} + be^{-\kappa t})\,(1, 2 + \sqrt2)$'dir. Modlardan biri bir salınımdır. Öbür kısım, $a \ne 0$ olan her başlangıç için büyür.
:::

::: solution exr:sosc-beat-period
Birinci sarkacın $t$ anındaki genliği $A\lvert\cos\frac12(\nu_2 - \nu_1)t\rvert$'dir. Yavaş çarpanın işaretinin değişmesi, sarkacın ne kadar uzağa salındığını değiştirmez. $\lvert\cos x\rvert$ fonksiyonunun periyodu $\pi$'dir, dolayısıyla genliğin $T$ periyodu için $\frac12(\nu_2 - \nu_1)T = \pi$, yani $T = 2\pi/(\nu_2 - \nu_1)$'dir. Aynısı $\lvert\sin x\rvert$ ve ikinci sarkaç için de geçerlidir.

$\nu_2^2 - \nu_1^2 = 2\eta$ olduğundan $\nu_2 - \nu_1 = 2\eta/(\nu_1 + \nu_2)$'dir. Demek ki $T = \pi(\nu_1 + \nu_2)/\eta$'dır. $\eta \to 0$ iken $\nu_2$, $\nu_1 = \sqrt{g/\ell}$'ye yakınsar ve $T$'nin $2\pi\sqrt{g/\ell}/\eta$'ya oranı $1$'e yakınsar. $g/\ell = 1$ ve $\eta = 0.1$ için iki değer $65.83$ ve $62.83$'tür.
:::

::: solution exr:sosc-co2-modes
$s = (u_1, u_2, u_3)$ için $U_0s = \lambda T_0s$ denklemleri şunlardır:
$$ (1 - \lambda)u_1 = u_2 , \qquad (2 - r\lambda)u_2 = u_1 + u_3 , \qquad (1 - \lambda)u_3 = u_2 . $$
Birincisi ve üçüncüsü $(1 - \lambda)(u_1 - u_3) = 0$ verir.

$\lambda = 1$ ise $u_2 = 0$ ve $u_3 = -u_1$'dir. Bu, $(1, 0, -1)$ biçimidir.

$\lambda \ne 1$ ise $u_1 = u_3$'tür ve bu $0$ değildir, çünkü aksi hâlde $s = 0$ olurdu. $u_1 = 1$ alın. O zaman $u_2 = 1 - \lambda$ ve $(2 - r\lambda)(1 - \lambda) = 2$, yani $\lambda(r\lambda - r - 2) = 0$'dır. $\lambda = 0$ kökünün biçimi $(1, 1, 1)$, $\lambda = 1 + \frac2r$'ninki $(1, -\frac2r, 1)$'dir.

$r \to \infty$ iken ilk iki mod oldukları gibi kalır. Üçüncü kök $1$'e, biçimi de $(1, 0, 1)$'e yakınsar. Demek ki ağır orta atom durur ve dıştaki atomların her biri, bir duvara bağlıymış gibi, yayının ucunda $1$ frekansıyla salınır.
:::

::: solution exr:sosc-stiffer
1. $R'$, $(T_0, U_0')$ için oran olsun. Her $x \ne 0$ için $x \cdot U_0'x \ge x \cdot U_0x$'tir, dolayısıyla $R'(x) \ge R(x)$'tir. O zaman her $S$ alt uzayı için $R'$'nün $S$ üzerindeki maksimumu, $R$'nin $S$ üzerindeki maksimumundan küçük değildir. Boyutu $k$ olan bütün $S$'ler üzerinden minimum alın. @eq:sosc-minmax gereğince $\lambda_k' \ge \lambda_k$'dir.

2. $T_0'$ matrisi, pozitif tanımlı bir matris ile pozitif yarı tanımlı bir matrisin toplamı olarak pozitif tanımlıdır. $x \ne 0$ için $x \cdot T_0'x \ge x \cdot T_0x > 0$ ve $x \cdot U_0x \ge 0$'dır, dolayısıyla $R'(x) \le R(x)$'tir. Yine @eq:sosc-minmax, $\lambda_k' \le \lambda_k$ verir.

Örnek için $U_0 = -1$, $T_0 = 1$ ve $T_0' = 2$ alın. O zaman $\lambda_1 = -1$ ve $\lambda_1' = -\frac12 > \lambda_1$'dir.
:::

::: solution exr:sosc-two-forms
$e = (e_1, e_2)$ ve $f = (f_1, f_2)$, her iki formun da köşegen olduğu bir taban olsun. Formların matrisleri $\frac12\begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}$ ve $\frac12\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$'dir. Köşegen olmak, $e$ ile $f$'nin her iki formdaki çarpımlarının $0$ olması demektir:
$$ e_1f_1 - e_2f_2 = 0 , \qquad e_2f_1 + e_1f_2 = 0 . $$
Bunlar $(f_1, f_2)$ için, determinantı $e_1^2 + e_2^2 > 0$ olan iki doğrusal denklemdir. Demek ki $f = 0$'dır; bu ise bir taban vektörü için olanaksızdır. Formların hiçbiri pozitif tanımlı değildir, dolayısıyla @thm:sosc-normal-modes uygulanamaz.
:::

::: solution exr:sosc-normal-modes
$T_0$ matrisi pozitif tanımlıdır, dolayısıyla tersinir bir $C$ matrisiyle $T_0 = CC^{\mathsf T}$'dir. $U_0$ simetrik olduğundan $A = C^{-1}U_0C^{-\mathsf T}$ matrisi de simetriktir. @thm:spectral-real gereğince $\lambda_1 \le \dots \le \lambda_n$ gerçek özdeğerleri ve $Ax_k = \lambda_kx_k$ olan ortonormal bir $x_1, \dots, x_n$ tabanı vardır. $s_k = C^{-\mathsf T}x_k$ koyun. $C^{-\mathsf T}$ tersinir olduğundan bu sütunlar bir tabandır.

@eq:sosc-orthogonal eşitliklerini kontrol ediyoruz. Önce $s_j \cdot T_0s_k = (C^{\mathsf T}s_j) \cdot (C^{\mathsf T}s_k) = x_j \cdot x_k$'dir; bu, $j = k$ için $1$, aksi hâlde $0$'dır. Ayrıca $U_0 = CAC^{\mathsf T}$'dir, dolayısıyla $U_0s_k = CAx_k = \lambda_kCx_k = \lambda_kCC^{\mathsf T}s_k = \lambda_kT_0s_k$'dir.

Kökler: $U_0 - \lambda T_0 = C(A - \lambda I)C^{\mathsf T}$'dir, dolayısıyla $\det(U_0 - \lambda T_0) = (\det C)^2\det(A - \lambda I)$'dır. Sol tarafın kökleri, katlılıklarıyla birlikte, $A$'nın özdeğerleridir.

$q = \sum_ky_ks_k$ olsun. O zaman $q' \cdot T_0q' = \sum_{j,k}y_j'y_k'\,s_j \cdot T_0s_k = \sum_k(y_k')^2$ ve $q \cdot U_0q = \sum_{j,k}y_jy_k\lambda_k\,s_j \cdot T_0s_k = \sum_k\lambda_ky_k^2$'dir. Bu, @eq:sosc-diagonal formülüdür. $T_0q'' + U_0q = 0$ denklemi $\sum_k(y_k'' + \lambda_ky_k)\,T_0s_k = 0$ olur. $T_0s_k$ sütunları doğrusal bağımsızdır, dolayısıyla her parantez $0$'dır.

$U_0$ pozitif tanımlıysa $\lambda_k = s_k \cdot U_0s_k > 0$'dır.
:::

::: solution exr:sosc-lagrange-dirichlet
$p$ çevresinde bir harita ve bu haritada $p$'nin, bütün $q \in W$, $q \ne p$ için $U(q) > U(p)$ olan açık bir $W$ komşuluğunu alın. $p$ kesin bir yerel minimum olduğundan böyle bir komşuluk vardır. Bir yerel minimum bir kritik nokta olduğundan, @prop:sosc-equilibria gereğince $(p, 0)$ noktası $Z$'nin bir denge noktasıdır. $W \times \mathbb{R}^n$ açık kümesi üzerinde, @eq:sosc-lyapunov içindeki gibi, $V = E - U(p)$ olsun. @def:lyap-function tanımının iki koşulunu kontrol ediyoruz.

1. $V(p, 0) = 0$'dır. $(q, v) \ne (p, 0)$ olsun. $q \ne p$ ise $U(q) - U(p) > 0$ ve $T \ge 0$'dır. $q = p$ ise $v \ne 0$'dır ve kinetik enerji pozitif tanımlı olduğundan $T(p, v) > 0$'dır. Demek ki $V(q, v) > 0$'dır.
2. Enerji her hareket boyunca sabittir (@thm:lagm-energy), dolayısıyla $\dot{V} = 0 \le 0$'dır.

Demek ki $V$, $(p, 0)$'da bir Lyapunov fonksiyonudur ve @thm:lyap-stability gereğince denge noktası kararlıdır.

Minimumun kesin olması 1. koşulda kullanılır. $p$'ye istediğiniz kadar yakın $q \ne p$ noktaları için $U(q) = U(p)$ ise orada $V(q, 0) = 0$'dır ve koşul bozulur. Bir komşuluk yeter, çünkü bir Lyapunov fonksiyonunun tanımı bütün uzayı değil, denge noktası çevresinde açık bir küme ister. Teorem o zaman, $(p, 0)$ yakınında başlayan bir hareketi bütün $t \ge 0$ için küçük bir yuvarın içinde tutar.
:::

::: solution exr:sosc-chain
$\theta = j\pi/(n + 1)$ ve $i = 0, \dots, n + 1$ için $u_i = \sin i\theta$ olsun. O zaman, sabit uçların istediği gibi, $u_0 = 0$ ve $u_{n+1} = \sin j\pi = 0$'dır. $1 \le i \le n$ için $\sin(i - 1)\theta + \sin(i + 1)\theta = 2\cos\theta\sin i\theta$ formülü şunu verir:
$$ k(-u_{i-1} + 2u_i - u_{i+1}) = 2k(1 - \cos\theta)\,u_i = 4k\sin^2\tfrac{\theta}{2}\;u_i . $$
Demek ki $s = (u_1, \dots, u_n)$ sütunu, $\lambda = 4\frac km\sin^2\frac{\theta}{2}$ ile $U_0s = \lambda\,ms$ eşitliğini sağlar. $0 < \theta < \pi$ için $u_1 = \sin\theta > 0$ olduğundan sütun $0$ değildir. $\lambda$'nın karekökü @eq:sosc-chain-frequencies formülüdür.

$j = 1, \dots, n$ için $\theta/2$ açıları farklıdır ve sinüsün arttığı $(0, \frac{\pi}{2})$'de bulunur. Demek ki $n$ farklı kökümüz vardır. @eq:sosc-secular polinomunun derecesi $n$'dir, dolayısıyla köklerin hepsi bunlardır.

İki biçim farklı köklere aittir, dolayısıyla @chk:sosc-normal-modes içindeki üçüncü soru gereğince $j \ne k$ için $s_j \cdot T_0s_k = 0$'dır. Burada $T_0 = mI$'dır, dolayısıyla $s_j \cdot s_k = 0$'dır.
:::

::: solution exr:sosc-interlace
$H$'nin bir tabanını seçin. Bu tabanda $T_2$ ve $U_2$'nin kısıtlamalarının matrisleri $n - 1$ boyutlu simetrik matrislerdir ve birincisi pozitif tanımlıdır. Demek ki @thm:sosc-normal-modes ve @prop:sosc-minmax, $H$ üzerinde geçerlidir ve oradaki oran $R$'nin kısıtlamasıdır. $s_1', \dots, s_{n-1}' \in H$, $H$ üzerindeki biçimler olsun.

$H$ üzerindeki birinci formül, $\lambda_k'$'nün, boyutu $k$ olan $S \subseteq H$'ler üzerinden $\max_SR$'nin minimumu olduğunu söyler. Bunlar $\mathbb{R}^n$'nin boyutu $k$ olan alt uzaylarından bazılarıdır, dolayısıyla $\lambda_k' \ge \lambda_k$'dir. $H$ üzerindeki ikinci formülde alt uzayların boyutu $(n - 1) - k + 1 = n - k$'dir. Demek ki $\lambda_k'$, boyutu $n - k$ olan $S \subseteq H$'ler üzerinden $\min_SR$'nin maksimumudur. Boyutu $n - k = n - (k + 1) + 1$ olan bütün $S \subseteq \mathbb{R}^n$'ler üzerinden maksimum $\lambda_{k+1}$'dir. Demek ki $\lambda_k' \le \lambda_{k+1}$'dir.

$s_k \in H$ olsun. $U_0s_k = \lambda_kT_0s_k$'den, bütün $h \in H$ için $h \cdot U_0s_k = \lambda_k\,h \cdot T_0s_k$ elde ederiz. Bu, kısıtlanmış formlar için, biçimi $s_k$ olan ve aynı $\lambda_k$'li bir modun denklemidir.

Şimdi $\lambda_i$'lerin hepsi farklı olsun ve $\lambda_k' = \lambda_k$ olduğunu varsayalım. $s_1', \dots, s_k'$'nün germesinin boyutu $k$, $s_k, \dots, s_n$'nin germesinin boyutu $n - k + 1$'dir. Toplam $n + 1$'dir, dolayısıyla ortak bir $x \ne 0$ vektörleri vardır. O zaman $R(x) \le \lambda_k' = \lambda_k$'dir. $x = \sum_{i \ge k}y_is_i$ yazın. O zaman $R(x)$, $i \ge k$ olan $\lambda_i$ sayılarının $y_i^2$ ağırlıklı bir ortalamasıdır. Yalnızca $i > k$ için $y_i = 0$ ise en çok bunların en küçüğü kadardır. Demek ki $x$, $s_k$'nin bir katıdır ve $s_k \in H$'dir.

$\lambda_k' = \lambda_{k+1}$ olduğunu varsayalım. $s_k', \dots, s_{n-1}'$'nün germesinin boyutu $n - k$, $s_1, \dots, s_{k+1}$'in germesinin boyutu $k + 1$'dir. Ortak bir $x \ne 0$ vektörü için $R(x) \ge \lambda_{k+1}$'dir ve $R(x)$, $\lambda_1, \dots, \lambda_{k+1}$'in bir ortalamasıdır. Demek ki $x$, $s_{k+1}$'in bir katıdır ve $s_{k+1} \in H$'dir. Hiçbir biçim $H$'de bulunmuyorsa iki eşitlik de olanaksızdır.
:::

::: solution exr:sosc-rayleigh1877
1. $u = 2\lvert x\rvert/l$ ile iki integral şunlardır:
$$ \int y^2\,dx = l\int_0^1(1 - u^n)^2\,du = l\Bigl( 1 - \frac{2}{n + 1} + \frac{1}{2n + 1} \Bigr) = \frac{2n^2\,l}{(n + 1)(2n + 1)} , $$
$$ \int y_x^2\,dx = l \cdot \frac{4n^2}{l^2}\int_0^1u^{2n-2}\,du = \frac{4n^2}{(2n - 1)\,l} . $$
Frekansın karesi, $F\int y_x^2\,dx$'in $\rho\int y^2\,dx$'e oranıdır; bu da formülün kendisidir.

2. $h(n) = 2(2n^2 + 3n + 1)/(2n - 1)$ olsun. $h'$'nün payı, $(4n + 3)(2n - 1) - 2(2n^2 + 3n + 1) = 4n^2 - 4n - 5$'in $2$ katıdır. $n \ge 1$ için bu, $n = \frac12(1 + \sqrt6) = 1.72474$'te eksiden artıya işaret değiştirir, dolayısıyla minimum oradadır. Bu $n$'de türevlerin oranı $h = 2(4n + 3)/2 = 4n + 3 = 5 + 2\sqrt6 = 9.8990$ verir. $n = 1$ ve $n = 2$ için çarpanlar $12$ ve $10$'dur ve $\pi^2 = 9.8696$'dır. Bütün tahminler fazla yüksektir, en iyisi $\%0.3$ kadar.

3. $y$ sürekli, türevi parçalı sürekli ve $y(\pm l/2) = 0$ olsun. $(-l/2, l/2)$ üzerinde $c(x) = \cos(\pi x/l)$ ve $y = cw$ koyun. O zaman $y' = cw' + c'w$'dir ve $c'' = -(\pi/l)^2c$ olduğundan
$$ (y')^2 = c^2(w')^2 + \bigl( cc'w^2 \bigr)' - cc''w^2 = c^2(w')^2 + \bigl( cc'w^2 \bigr)' + \Bigl( \frac{\pi}{l} \Bigr)^2y^2 . $$
$cc'w^2 = -\frac{\pi}{l}\tan\frac{\pi x}{l}\;y^2$'dir. Bir uç yakınında $\lvert y\rvert$, en çok uca uzaklığın sabit bir katı, tanjant ise en çok bir sabitin bu uzaklığa oranı kadardır. Demek ki her iki uçta da $cc'w^2 \to 0$'dır. $[-l/2 + \delta, l/2 - \delta]$ üzerinde integral alın ve $\delta \to 0$ olsun. Sonuç $\int(y')^2\,dx \ge (\pi/l)^2\int y^2\,dx$'tir. Demek ki çarpan en az $\pi^2$'dir ve $y = \cos(\pi x/l)$ için $\pi^2$'dir.
:::

::: solution exr:sosc-kapitza1951
1. $\xi'' = \frac{d\,\Omega^2}{\ell}\cos\Omega t\,\sin\bar{q}$'nun, $\bar{q}$ sabit tutularak iki kez integralini alın. Ortalaması $0$ olan periyodik çözüm $\xi = -\frac d\ell\cos\Omega t\,\sin\bar{q}$'dur. $d/\ell$ küçük olduğunda bu küçüktür.

2. Denklemde $\sin q \approx \sin\bar{q} + \xi\cos\bar{q}$ koyun. $\cos\Omega t$'nin ve $\xi$'nin ortalamaları $0$, $\cos^2\Omega t$'nin ortalaması $\frac12$'dir. Demek ki $-\frac g\ell(\sin\bar{q} + \xi\cos\bar{q})$'nun ortalaması $-\frac g\ell\sin\bar{q}$, $\frac{d\,\Omega^2}{\ell}\cos\Omega t\,(\sin\bar{q} + \xi\cos\bar{q})$'nun ortalaması ise $-\frac{d^2\Omega^2}{2\ell^2}\sin\bar{q}\cos\bar{q}$'dur. Toplam, $\bar{q}$'nun denklemidir.

3. Potansiyel şudur:
$$ V(\bar{q}) = -\frac g\ell\cos\bar{q} + \frac{d^2\Omega^2}{4\ell^2}\sin^2\bar{q} , \qquad V'(\bar{q}) = \sin\bar{q}\,\Bigl( \frac g\ell + \frac{d^2\Omega^2}{2\ell^2}\cos\bar{q} \Bigr) . $$
Denge noktaları $0$, $\pi$ ve, $d^2\Omega^2 > 2g\ell$ ise, $\cos\bar{q} = -2g\ell/(d^2\Omega^2)$ olan açılardır. İkinci türev $V'' = \frac g\ell\cos\bar{q} + \frac{d^2\Omega^2}{2\ell^2}\cos2\bar{q}$'dur. $0$'da pozitiftir, dolayısıyla en alçak konum kararlıdır.

$\pi$'de $\frac{d^2\Omega^2}{2\ell^2} - \frac g\ell$'dir. Demek ki dik konum $d^2\Omega^2 > 2g\ell$ için kararlı, $d^2\Omega^2 < 2g\ell$ için kararsızdır. $d^2\Omega^2 = 2g\ell$ için $V' = \frac g\ell\sin\bar{q}\,(1 + \cos\bar{q})$'dur. Bu, $\pi$'den önce pozitif, sonra negatiftir, dolayısıyla $\pi$ kesin bir maksimumdur ve kararsızdır. Bu, @prop:sosc-kapitza önermesinin koşuludur. Aradaki açılarda $B = \frac{d^2\Omega^2}{2\ell^2}$ koyun. O zaman $\frac g\ell = -B\cos\bar{q}$ ve $V'' = B(-\cos^2\bar{q} + 2\cos^2\bar{q} - 1) = -B\sin^2\bar{q} < 0$'dır, dolayısıyla bu denge noktaları kararsızdır.

Bunlar, $\pi$ çevresindeki çukurun duvarlarının tepeleridir. $\psi$, $\cos\psi = 2g\ell/(d^2\Omega^2)$ ve $0 < \psi < \frac\pi2$ olan açı olsun. Yavaş harekette durgun hâlden, dik konumdan $\psi$'den daha az eğik başlayan bir çubuk bu konum çevresinde salınır. Daha çok eğikse düşer.

4. İki adım ispatlanmamıştır. $\xi$'nin denkleminde daha küçük terimleri attık ve hızlı terimlerin yerine bir periyot üzerinden ortalamalarını koyduk. Bunu kesinleştirmek için, uzun süreler boyunca $q$ ile $\bar{q}$ arasındaki fark sınırlanmalıdır. Bölüm 11 bu soruyu ele alır.
:::

::: solution exr:sosc-compute
$21$ frekans için `Inverted(0.1, w, 2000)`'i çağırın. Tablo, $14$'e kadar frekansları birer atlayarak, sonra eşik çevresindeki frekansları ve sonuncuyu gösterir.

| $\Omega$ | $10$ | $11$ | $12$ | $13$ | $14$ | $14.5$ | $15$ | $20$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $\operatorname{tr}M$ | $2.206$ | $2.134$ | $2.080$ | $2.038$ | $2.005$ | $1.991$ | $1.979$ | $1.901$ |

$\lvert\operatorname{tr}M\rvert < 2$ olan ilk frekans $14.5$'tir. $\kappa\alpha^2 = g/(\ell\Omega^2) = 1/\Omega^2$ olduğundan formül @eq:sosc-kapitza-trace formülünden gelir. $\Omega = 10$'da $2.197$, $14$'te $2.004$, $14.5$'te $1.990$ ve $20$'de $1.901$ verir. Demek ki $\Omega = 10$'da yaklaşık $0.008$ kadar düşüktür ve eşik yakınında çok daha yakındır.
:::

::: solution exr:sosc-lean
Birinci önerme Mathlib'in bir lemmasıdır. İkincisi için $U_0x = \lambda T_0x$'in $x$ ile iç çarpımını alın. O zaman $\lambda\,(x \cdot T_0x) = x \cdot U_0x > 0$ ve $x \cdot T_0x > 0$'dır, dolayısıyla $\lambda > 0$'dır.

```lean
import Mathlib.Analysis.Matrix.PosDef

open Matrix

example {n : Type*} [Fintype n] [DecidableEq n] (A : Matrix n n ℝ) (hA : A.PosDef) (i : n) :
    0 < hA.isHermitian.eigenvalues i :=
  hA.eigenvalues_pos i

example {n : Type*} [Fintype n] (T U : Matrix n n ℝ) (hT : T.PosDef) (hU : U.PosDef)
    (x : n → ℝ) (hx : x ≠ 0) (c : ℝ) (h : U *ᵥ x = c • (T *ᵥ x)) : 0 < c := by
  have h1 := hU.dotProduct_mulVec_pos hx
  have h2 := hT.dotProduct_mulVec_pos hx
  rw [h, dotProduct_smul, smul_eq_mul] at h1
  exact pos_of_mul_pos_left h1 h2.le
```
:::
