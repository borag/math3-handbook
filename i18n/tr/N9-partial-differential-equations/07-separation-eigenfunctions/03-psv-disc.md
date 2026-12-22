---
title: "Disk ve davul"
source: content/N9-partial-differential-equations/07-separation-eigenfunctions/03-psv-disc.md
source_hash: "3fb7a025"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bessel denklemi

$B$, $\mathbb{R}^2$'nin birim diski olsun. Kutupsal koordinatlarda şu geçerlidir:
$$ \Delta u = u_{rr} + \frac1r u_r + \frac{1}{r^2} u_{\theta\theta} . $$ {#eq:psv-polar}
$-\Delta u = \lambda u$ olan ve $r = 1$ için $u = 0$ olan $u = R(r) \Theta(\theta)$ çarpımlarını arıyoruz. $\frac{r^2}{R\Theta}$ ile çarpın ve ayırın:
$$ \frac{r^2 R'' + r R'}{R} + \lambda r^2 = -\frac{\Theta''}{\Theta} = m^2 . $$
$\Theta$'nın periyodu $2\pi$ olduğundan $m$, $\ge 0$ olan bir tam sayıdır ve $\Theta$, $\cos m\theta$ ile $\sin m\theta$'nın bir bileşimidir. $R$ için denklem şudur:
$$ r^2 R'' + r R' + (\lambda r^2 - m^2) R = 0 . $$ {#eq:psv-radial}
$\lambda > 0$ ve $x = \sqrt\lambda \, r$ için bu, $m$ mertebeli Bessel denklemidir. Demek ki @sec:frob-bessel kısmının denklemi diskten gelir ve $R(r) = J_m(\sqrt\lambda \, r)$ bir çözümdür. Kenar, $J_m(\sqrt\lambda) = 0$ olmasını ister. $j_{m,1} < j_{m,2} < \cdots$, $J_m$'nin pozitif sıfırları olsun. Bunlardan sonsuz çoklukta vardır (@sec:frob-bessel-zeros) ve @fig:psv-bessel ilklerini gösteriyor.

::: figure fig:psv-bessel {fig=n9-psv-bessel width=0.8}
$[0, 12]$ üzerinde $J_0$, $J_1$ ve $J_2$ Bessel fonksiyonları, sıfırlarıyla birlikte. İlk sıfırlar $j_{0,1} = 2.40483$, $j_{1,1} = 3.83171$ ve $j_{2,1} = 5.13562$'dir.
:::

::: theorem thm:psv-disc (Diskin özfonksiyonları) {lean="none: Mathlib has no Bessel functions and no zeros of them"}
1. Her $m \ge 0$ tam sayısı için $R_{m,k}(r) = J_m(j_{m,k} r)$, $k \ge 1$, fonksiyonları, $(0, 1)$ üzerinde $\int_0^1 f^2 \, r \, dr < \infty$ olan $f$ fonksiyonlarının, iç çarpımı $\int_0^1 f g \, r \, dr$ olan $H$ uzayında ortogonal ve tamdır. Ayrıca şu geçerlidir:
$$ \int_0^1 J_m(j_{m,k} r)^2 \, r \, dr = \tfrac12 J_{m+1}(j_{m,k})^2 . $$ {#eq:psv-bessel-norm}
2. $k \ge 1$ olmak üzere, $m \ge 0$ için $J_m(j_{m,k} r) \cos m\theta$ ve $m \ge 1$ için $J_m(j_{m,k} r) \sin m\theta$ fonksiyonları $L^2(B)$'de ortogonal ve tamdır.
3. Madde 2'deki her $u$ fonksiyonunun $\mathbb{R}^2$ üzerinde her mertebeden türevi vardır. $u$, $\partial B$ üzerinde sıfırdır ve $-\Delta u = j_{m,k}^2 u$ denklemini sağlar.
:::

@eq:psv-radial denklemi $r = 0$'da tekildir, dolayısıyla @sec:strm-expansion kısmının açılım teoremi uygulanmaz. $0$'daki sınır koşulunun yerini “$R$ sınırlıdır” koşulu alır. İspat uzundur, dolayısıyla planı şöyledir.

1. $R$ sınırlı ve $R(1) = 0$ olmak üzere $-(rR')' + \frac{m^2}{r} R = r f$ problemini, bir integral operatörüyle $R = A_m f$ olarak yazın.
2. $A_m$'nin $H$ üzerinde kompakt, öz-eşlenik ve birebir olduğunu gösterin.
3. Özfonksiyonlarını bulun: bunlar $R_{m,k}$'lerdir. Spektral teorem 1. maddeyi verir.
4. $\theta$'ya göre Fourier katsayılarıyla diske geçin.

::: proof
*Adım 1.* $(rR')' = \frac{m^2}{r} R$ denkleminin çözümleri $r^m$ ve $r^{-m}$'dir; $m = 0$ için $1$ ve $\log r$'dir. Bunların biri $0$'da sınırlıdır ve bir bileşimleri $1$'de sıfırdır. $0 < r, s < 1$ için $a = \min(r, s)$, $b = \max(r, s)$ ve şu olsun:
$$ G_m(r, s) = \frac{1}{2m} a^m ( b^{-m} - b^m ) \quad (m \ge 1) , \qquad G_0(r, s) = -\log b . $$ {#eq:psv-disc-green}
$f \in H$ için $(A_m f)(r) = \int_0^1 G_m(r, s) f(s) \, s \, ds$ olsun. Cauchy-Schwarz eşitsizliği gereğince $\int_0^r s |f| \, ds \le \frac{r}{\sqrt2} \lVert f \rVert$'dir, dolayısıyla aşağıdaki integraller vardır. $u = A_m f$ ve $m \ge 1$ için şu geçerlidir:
$$ u(r) = \frac{r^{-m} - r^m}{2m} \int_0^r s^{m+1} f(s) \, ds + \frac{r^m}{2m} \int_r^1 (s^{-m} - s^m) \, s f(s) \, ds , $$ {#eq:psv-disc-solve}
$m = 0$ için ise $u(r) = -\log r \int_0^r s f \, ds - \int_r^1 s \log s \, f \, ds$'dir. Türev alın. $u'$'de $f(r)$'li terimler, hemen her $r$ için, birbirini götürür. Geri kalanı süreklidir ve $u$ onun integralidir, dolayısıyla $u$, $C^1$ sınıfındandır. Hemen her $r$ için ikinci bir türev vardır:
$$ (r u')' = \frac{m^2}{r} u - r f , \qquad u(1) = 0 . $$ {#eq:psv-disc-ode}

*$0$'daki davranış.* $u$ fonksiyonu sınırlıdır. $m \ge 1$ için @eq:psv-disc-solve içindeki birinci integral en çok $r^{m+1} \lVert f \rVert$'dir. İkincisi en çok $\big( \int_r^1 s^{1-2m} ds \big)^{1/2} \lVert f \rVert$'dir; bu da $m \ge 2$ için en çok $r^{1-m} \lVert f \rVert$, $m = 1$ için en çok $|\log r|^{1/2} \lVert f \rVert$'dir. $m = 0$ için $r |\log r| \le 1$ ve $\int_0^1 s \log^2 s \, ds < \infty$'u kullanın.

*Adım 2.* $m \ge 1$ için $0 \le G_m \le \frac{1}{2m}$'dir ve $\int_0^1 \int_0^1 \log^2 (\max(r, s)) \, r s \, dr \, ds < \infty$'dur. $f \mapsto \sqrt r f$ dönüşümü $H$'yi $L^2(0, 1)$'in üzerine gönderir ve normu korur. $A_m$'yi, çekirdeği $\sqrt{rs} \, G_m(r, s)$ olan integral operatörüne çevirir; bu çekirdeğin karesi integrallenebilirdir, çekirdek gerçek ve simetriktir. Demek ki $A_m$ öz-eşleniktir ve @thm:cst-hilbert-schmidt-kernel ile @prop:cst-hs-compact gereğince kompakttır. $A_m f = 0$ ise @eq:psv-disc-ode hemen her yerde $r f = 0$ verir, dolayısıyla $f = 0$'dır. Buradan $A_m$ birebirdir.

*Adım 3, her özfonksiyon bir $R_{m,k}$'dir.* $f \ne 0$ ile $A_m f = \mu f$ olsun. O zaman $\mu \ne 0$'dır ve $f = \frac1\mu A_m f$ sınırlı ve süreklidir. @eq:psv-disc-ode gereğince $f$, $(0, 1]$ üzerinde $C^2$ sınıfındandır, $\lambda = \frac1\mu$ ile @eq:psv-radial denklemini çözer ve $f(1) = 0$'dır. @eq:psv-radial denkleminin bir çözümü şu kuvvet serisidir:
$$ f_1(r) = r^m \sum_{i=0}^\infty \frac{m!}{i! \, (i + m)!} \Big( -\frac{\lambda r^2}{4} \Big)^i . $$ {#eq:psv-regular-solution}
$f_1$'den bağımsız başka bir $f_2$ çözümü için Wronskiyen, $c \ne 0$ ile $f_1 f_2' - f_1' f_2 = \frac{c}{r}$'dir. Demek ki $0$'ın yakınında $\big( \frac{f_2}{f_1} \big)' = \frac{c}{r f_1^2}$'dir. Burada $f_1$, $r^m$'ye yakındır, dolayısıyla $\frac{f_2}{f_1}$, $r^{-2m}$ gibi, $m = 0$ için ise $|\log r|$ gibi büyür. Buradan $f_2$ her iki durumda da sınırsızdır. Bu nedenle $f$, $f_1$'in bir katıdır. $\lambda < 0$ ise @eq:psv-regular-solution serisinin bütün terimleri $\ge 0$'dır ve birincisi pozitiftir, dolayısıyla $f_1(1) > 0$'dır; bu ise olamaz. Demek ki $\lambda > 0$'dır, $f_1$, $J_m(\sqrt\lambda \, r)$'nin bir katıdır ve $\sqrt\lambda$, $J_m$'nin bir sıfırıdır.

*Adım 3, her $R_{m,k}$ bir özfonksiyondur.* $j = j_{m,k}$, $R = R_{m,k}$ ve $v = j^2 A_m R - R$ olsun. @eq:psv-disc-ode ve @eq:psv-radial gereğince $(rv')' = \frac{m^2}{r} v$'dir. $v$ fonksiyonu sınırlıdır, dolayısıyla $v = C r^m$'dir ve $v(1) = 0$, $v = 0$ verir. Demek ki $A_m R = j^{-2} R$'dir. Farklı özdeğerlere ait özfonksiyonlar ortogonaldir, her özuzayın boyutu $1$'dir ve $A_m$ birebirdir. @thm:cst-spectral gereğince $R_{m,k}$'ler $H$'de tamdır.

*Norm.* $r(rR')' + (j^2 r^2 - m^2) R = 0$ denklemini $2R'$ ile çarpın. Bu, $\big( (rR')^2 \big)' + (j^2 r^2 - m^2)(R^2)' = 0$ verir. $0$'dan $1$'e integral alın; ikinci terimde kısmi integrasyon yapın. $R^2$'li sınır terimleri sıfırdır, çünkü $R(1) = 0$ ve $m R(0) = 0$'dır. Demek ki $R'(1)^2 = 2 j^2 \int_0^1 R^2 \, r \, dr$'dir. @eq:frob-bessel-derivative gereğince $J_m$'nin bir $j$ sıfırında $J_m'(j) = -J_{m+1}(j)$'dir, dolayısıyla $R'(1)^2 = j^2 J_{m+1}(j)^2$'dir.

*Adım 4.* Ortogonallik, $\theta$ üzerindeki integrallerden ve 1. maddeden çıkar. $f \in L^2(B)$, 2. maddedeki bütün fonksiyonlara ortogonal olsun. Kutupsal koordinatlarda Fubini teoremi gereğince $\alpha_m(r) = \int_0^{2\pi} f(r, \theta) \cos m\theta \, d\theta$ hemen her $r$ için vardır. Cauchy-Schwarz eşitsizliği gereğince $H$'dedir. Bütün $R_{m,k}$'lere ortogonaldir, dolayısıyla hemen her yerde $\alpha_m = 0$'dır. $\sin m\theta$ ile de aynısı geçerlidir. Demek ki hemen her $r$ için $f(r, \cdot) \in L^2(0, 2\pi)$'nin bütün Fourier katsayıları sıfırdır. @thm:hilb-trig-complete gereğince hemen her yerde $f(r, \cdot) = 0$'dır ve $L^2(B)$'de $f = 0$'dır.

*Madde 3.* $r^m \cos m\theta$ fonksiyonu $(x + iy)^m$'nin gerçek kısmı, $r^m \sin m\theta$ ise sanal kısmıdır. @eq:frob-bessel-series gereğince $J_m(jr)$, $r^m$ ile $r^2 = x^2 + y^2$'nin her yerde yakınsayan bir kuvvet serisinin çarpımıdır. Demek ki $u$, $\mathbb{R}^2$ üzerinde pürüzsüzdür. Denklem $r > 0$ için ayırma gereğince, $0$'da süreklilik gereğince geçerlidir.
:::

Düzlemdeki veriler bir açıklama daha gerektirir. $\lambda = 0$ için çarpımlar $r^m \cos m\theta$ ve $r^m \sin m\theta$'dır; bunlar harmoniktir. @exr:psv-disc-data alıştırmasının gösterdiği gibi, bunlarla diskte $\Delta u = 0$, sınır değerlerinin Fourier serisiyle çözülür. Bu yine Poisson formülüdür.

## Bir davulun tonları

Yarıçapı $a$, dalga hızı $c$ olan bir davul $u_{tt} = c^2 \Delta u$ denklemine göre, kenarda $u = 0$ ile hareket eder. $J_m\big( j_{m,k} \frac ra \big) \cos m\theta \, \cos \omega t$ çarpımları bunu $\omega = \frac{c}{a} \, j_{m,k}$ için çözer. @fig:psv-drum bunların en düşük altısını gösteriyor. Resimdeki $m$ çap ve $k - 1$ çember, düğüm kümesidir.

::: figure fig:psv-drum {fig=n9-psv-drum width=0.95}
Birim diskin altı $J_m(j_{m,k} r) \cos m\theta$ modu, tonlarının sırasıyla, $(m, k) = (0,1)$, $(1,1)$, $(2,1)$, $(0,2)$, $(3,1)$, $(1,2)$ için. Sayı $\frac{j_{m,k}}{j_{0,1}}$ oranıdır. Koyu parçalar pozitif, açık renkli parçalar negatiftir.
:::

::: example ex:psv-drum (Bir davulun belirgin bir perdesi yoktur)
En düşük dört tonun frekansları, en düşüğü olan $\frac{2.40483 \, c}{2\pi a}$ birim alındığında, $1$, $1.5933$, $2.1355$ ve $2.2954$'tür. Bir tel için sayılar $1, 2, 3, 4$'tür. Bir telin hareketi periyodiktir, ama bir davulun oranları basit kesirler değildir, dolayısıyla kulak ortak bir periyot bulamaz. $1$ tonu, düğüm çizgisi olmayan bir moddan gelir. Merkeze yapılan bir vuruş yalnızca $m = 0$ olan modları uyarır, çünkü ötekiler orada sıfırdır.
:::

## Sıfırların hesaplanması

::: algorithm alg:psv-bessel-zeros (Bir Bessel fonksiyonunun sıfırları)
Girdi: bir $m \ge 0$ tam sayısı ve bir $x_{\max}$ sınırı. Çıktı: $J_m$'nin $(0, x_{\max}]$ içindeki bütün sıfırları, artan sırada.

1. $x = 0$'dan başlayarak $1$ uzunluğunda adımlarla ilerleyin ve her noktada $J_m$'yi hesaplayın. $0$'ın yakınında $J_m$'nin işareti pozitiftir.
2. İşaret değişikliği olan her adımda, uzunluğu $10^{-13} x$'in altına inene dek aralığı ikiye bölün ve değişikliğin olduğu yarıyı tutun. Orta noktayı listeye ekleyin.
:::

$1$ uzunluğundaki bir adım en çok bir sıfır içerir. $m \ge 1$ için sıfırlar arasındaki uzaklık en az $\pi$'dir (@sec:frob-bessel-zeros). $m = 0$ için seri, $(0, 2]$ üzerinde $J_0 > 1 - \frac{x^2}{4} \ge 0$ verir. $x > 2$ için @eq:frob-bessel-normal içindeki katsayı en çok $1 + \frac{1}{16}$'dır, dolayısıyla aynı karşılaştırma gereğince sıfırlar arasındaki uzaklık $3$'ten büyüktür.

```go file=examples/N9/eigen/eigen.go region=zeros
// Zeros returns the zeros of the Bessel function J_m in (0, max].
func Zeros(m int, max float64) []float64 {
    var zeros []float64
    for a := 0.0; a < max; a++ {
        l, r := a, math.Min(a+1, max)
        positive := math.Jn(m, l) >= 0
        if (math.Jn(m, r) >= 0) == positive {
            continue
        }
        for r-l > 1e-13*r {
            c := (l + r) / 2
            if (math.Jn(m, c) >= 0) == positive {
                l = c
            } else {
                r = c
            }
        }
        zeros = append(zeros, (l+r)/2)
    }
    return zeros
}
```

::: check chk:psv-disc
1. Yarıçapı $2$ olan bir diskin birbirinden farklı en düşük üç özdeğeri hangileridir ve bunların katlılıkları nedir?
2. “$R$, $0$'ın yakınında sınırlıdır” koşulu neden gereklidir ve ispat onu nerede kullanır?
3. $f = 1$'i $J_0(j_{0,k} r)$ fonksiyonlarıyla açın. $\big( x J_1(x) \big)' = x J_0(x)$ eşitliğini kullanın.
4. En düşük tonu $100$ Hz olan bir davulun yerine, yarıçapı iki katı ve $c$'si aynı olan bir davul konuyor. Bunun en düşük iki tonunu bulun.
:::
