---
title: 1/Γ için bir kontur
source: content/N23-special-functions-asymptotics-approximation/01-gamma-and-beta/07-gmfn-hankel.md
source_hash: "c6d705ae"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Hankel integrali

Euler integrali $\Gamma(z)$'yi yalnızca $\operatorname{Re} z > 0$ için verir, çünkü integrandın 0'da bir tekil noktası vardır. Hankel integral yolunu 0'dan uzağa taşıdı. Onun integrali her karmaşık $z$ için yakınsar ve $1/\Gamma$ tam fonksiyonunu verir.

Bu kısımda $t^{-z} = e^{-z \operatorname{Log} t}$, $\mathbb{C} \setminus (-\infty, 0]$ yarıklı düzlemindeki esas kuvvettir. $\rho > 0$ ve $|\theta| < \pi$ ile $t = \rho e^{i\theta}$ için
$$ |t^{-z}| = \rho^{-\operatorname{Re} z} \, e^{\theta \operatorname{Im} z} \le \rho^{-\operatorname{Re} z} \, e^{\pi |\operatorname{Im} z|} . $$ {#eq:gmfn-power-bound}

$r > 0$ ve $0 < \delta < \frac\pi2$ olsun. $H_{r,\delta}$ konturunun üç parçası vardır. Kontur, $\operatorname{Arg} t = -(\pi - \delta)$ ışını üzerinde sonsuzdan $|t| = r$ çemberine gelir. Sonra bu çember üzerinde pozitif yönde $\operatorname{Arg} t = \pi - \delta$ ışınına kadar gider. Bu ışın üzerinde sonsuza geri döner. $\delta = 0$ için iki ışın da $(-\infty, 0]$ kesiminin üzerindedir. Orada $t^{-z}$'nin iki taraftan limitlerini kullanırız: $\rho > 0$ için $t = -\rho$'daki değer, birinci ışın üzerinde (kesimin altında) $\rho^{-z} e^{i\pi z}$, son ışın üzerinde (kesimin üstünde) $\rho^{-z} e^{-i\pi z}$'dir. Bu konturların her birine ve teoremin 2. maddesindeki türden her kontura **Hankel konturu** (Hankel contour) denir. @fig:gmfn-contour bunlardan ikisini gösterir.

::: figure fig:gmfn-contour {fig=n23-gmfn-contour width=0.5}
$r = 1$ ve $\delta = 0.35$ için bir $H_{r,\delta}$ Hankel konturu (düz çizgi) ve $\mu = 1.6$ için $t = \mu (iu + 1)^2$ parabolü (kesikli). İkisi de $(-\infty, 0]$ kesiminin (kalın) altında sonsuzdan gelir ve üstünde sonsuza döner.
:::

::: theorem thm:gmfn-hankel (Hankel integrali) {lean="none: Mathlib does not have this integral"}
$z \in \mathbb{C}$ olsun.

1. Her $r > 0$ ve $0 \le \delta < \frac\pi2$ için
$$ \frac{1}{\Gamma(z)} = \frac{1}{2\pi i} \int_{H_{r,\delta}} e^t \, t^{-z} \, dt , $$ {#eq:gmfn-hankel}
ve integral mutlak yakınsar. $z = 0, -1, -2, \dots$ için sol taraf 0'dır.
2. $c \colon \mathbb{R} \to \mathbb{C} \setminus (-\infty, 0]$, $|u| \to \infty$ iken $|c(u)| \to \infty$ olan parçalı pürüzsüz bir eğri olsun. $u \ge U$ için $\operatorname{Arg} c(u) \ge \beta$ ve $u \le -U$ için $\operatorname{Arg} c(u) \le -\beta$ olacak biçimde $\beta \in (\frac\pi2, \pi)$ ve $U > 0$ sayılarının bulunduğunu varsayın. O zaman @eq:gmfn-hankel, $H_{r,\delta}$ yerine $c$ konduğunda da geçerlidir; burada $c$ üzerindeki integral, $c|_{[-T, T']}$ üzerindeki integrallerin $T, T' \to \infty$ iken limitidir.
:::

Planın üç adımı vardır. Önce bütün bu konturların aynı sayıyı verdiğini gösteririz. Sonra bu sayının $z$'nin bir tam fonksiyonu olduğunu gösteririz. Son olarak onu $\operatorname{Re} z < 1$ için hesaplarız: orada kontur, kesimin iki tarafına büzülebilir ve Euler integrali ortaya çıkar.

::: proof
*Yakınsaklık.* $H_{r,\delta}$'nın ışınları üzerinde $|t| = \rho$ için $|e^t| = e^{-\rho \cos \delta}$'dır. @eq:gmfn-power-bound ile integrand mutlak değerce en çok $e^{-\rho \cos \delta} \rho^{-\operatorname{Re} z} e^{\pi |\operatorname{Im} z|}$'dir ve bu, $(r, \infty)$ üzerinde integrallenebilirdir.

*$\delta > 0$ için aynı değer.* $\delta > 0$ olan her $H_{r,\delta}$, $\beta = \pi - \delta$ ile 2. maddenin hipotezini sağlar. Demek ki $c$, 2. maddedeki gibi bir eğri olsun, $\delta > 0$ ile $H = H_{r,\delta}$ olsun ve $\beta' = \min(\beta, \pi - \delta) > \frac\pi2$ koyun. Büyük $T$ ve $T'$ için $R = |c(T')|$ ve $R_- = |c(-T)|$ olsun. $c$ boyunca $c(-T)$'den $c(T')$'ye, $|t| = R$ çemberi üzerinde $\operatorname{Arg} t = \pi - \delta$ ışınına, sonra $H$ boyunca geriye doğru $|t| = R_-$ çemberine ve bu çember üzerinde $c(-T)$'ye gideriz. Bu, yarıklı düzlemde kapalı bir eğridir ve yarıklı düzlem basit bağlantılıdır. Demek ki $e^t t^{-z}$'nin bu eğri üzerindeki integrali 0'dır (@thm:cint-simply-connected). İki yay üzerinde $\beta' \le |\operatorname{Arg} t| < \pi$'dir, dolayısıyla birincisi üzerinde $|e^t| \le e^{-R |\cos \beta'|}$'dür. Onun üzerindeki integral mutlak değerce en çok şudur:
$$ \pi R \cdot e^{-R |\cos \beta'|} \, R^{-\operatorname{Re} z} \, e^{\pi |\operatorname{Im} z|} , $$ {#eq:gmfn-arc-bound}
ve bu, $R \to \infty$ iken 0'a yakınsar. Aynısı $R_-$ için de geçerlidir. Demek ki $c|_{[-T, T']}$ üzerindeki integraller yakınsar ve limit, $H$ üzerindeki integraldir. Özel olarak, $\delta > 0$ olan bütün $H_{r,\delta}$'lar aynı sayıyı verir. Ona $2\pi i \, I(z)$ deriz.

*$\delta = 0$ durumu.* $r$'yi sabit tutar ve $\delta \to 0$ alırız. Işınlar üzerinde, $\delta \le \frac\pi3$ için, integrand mutlak değerce en çok $e^{-\rho/2} \rho^{-\operatorname{Re} z} e^{\pi |\operatorname{Im} z|}$'dir ve her $\rho$'da, kesimin ilgili tarafındaki değerine yakınsar. Demek ki ışınlar üzerindeki integraller @thm:mct-dominated gereğince yakınsar. Yaylar üzerindeki integraller de yakınsar, çünkü integrand çember üzerinde sınırlıdır. Buna göre $H_{r,0}$ üzerindeki integral $2\pi i \, I(z)$'dir.

*$I$ bir tam fonksiyondur.* $r = 1$ ve $\delta = 0$ alırız. Çember üzerindeki integral @prop:cif-integral-holomorphic gereğince $z$'ye göre holomorftur. $K$, üzerinde $|z| \le M$ olan kompakt bir küme olsun. $z \in K$ için integrand, her ışın üzerinde, $\rho \ge 1$ için mutlak değerce en çok $e^{-\rho} \rho^{M} e^{\pi M}$'dir. Demek ki ışınlar üzerindeki integraller @lem:gmfn-parameter gereğince holomorftur.

*$\operatorname{Re} z < 1$ için değer.* Yeniden $H_{r,0}$'ı kullanır ve ışınlar üzerinde $t = -\rho$ yazarız. Birinci ışın üzerinde $\rho$, $\infty$'dan $r$'ye, son ışın üzerinde $r$'den $\infty$'a gider ve $dt = -d\rho$'dur. İki ışın birlikte şunu verir:
$$ \int_r^\infty e^{-\rho} \rho^{-z} \big( e^{i\pi z} - e^{-i\pi z} \big) \, d\rho = 2i \sin \pi z \int_r^\infty e^{-\rho} \rho^{-z} \, d\rho . $$
Çember üzerindeki integral mutlak değerce en çok $2\pi r \cdot e^r r^{-\operatorname{Re} z} e^{\pi |\operatorname{Im} z|}$'dir. $\operatorname{Re} z < 1$ için bu, $r \to 0$ iken 0'a yakınsar. $(r, \infty)$ üzerindeki integral $\Gamma(1 - z)$'ye yakınsar. Demek ki
$$ I(z) = \frac{\sin \pi z}{\pi} \, \Gamma(1 - z) , \qquad \operatorname{Re} z < 1 . $$
$z$ bir tam sayı değilse bu, yansıma formülü (@thm:gz-reflection) gereğince $1/\Gamma(z)$'dir. $I$ ve $1/\Gamma$'nın ikisi de tam fonksiyondur ve açık bir küme üzerinde eşittirler. @thm:cif-identity gereğince $\mathbb{C}$ üzerinde eşittirler.
:::

::: example ex:gmfn-hankel-integer (Tam sayılar)
$z = n$ bir tam sayı olsun. O zaman $t^{-n}$'nin kesimin iki tarafındaki değeri aynıdır ve $H_{r,0}$'ın iki ışını üzerindeki integraller birbirini götürür. Geriye $e^t t^{-n}$'nin 0 etrafında bir çember üzerindeki integrali kalır. Rezidü teoremi gereğince bu, $e^t$'deki $t^{n-1}$'in katsayısının $2\pi i$ katıdır. Bu katsayı, olması gerektiği gibi, $n \ge 1$ için $\frac{1}{(n - 1)!}$, $n \le 0$ için $0$'dır.
:::

::: example ex:gmfn-parabola (Gerçek sayı doğrusu üzerinde bir integral)
$\mu > 0$ ve $c(u) = \mu (1 + iu)^2 = \mu (1 - u^2) + 2i\mu u$ olsun. Bu parabol kesimle kesişmez: $c(u)$ gerçekse $u = 0$ ve $c(0) = \mu > 0$'dır. $1 + iu$'nun $(-\frac\pi2, \frac\pi2)$ içinde bir argümanı olduğundan $\operatorname{Arg} c(u) = 2 \arctan u$'dur ve bu, $\pm \pi$'ye yakınsar. Demek ki teoremin 2. maddesi uygulanır. $c(u)^{-z} = \mu^{-z} (1 + iu)^{-2z}$ ve $c'(u) = 2i\mu (1 + iu)$'dur; buna göre her $z \in \mathbb{C}$ ve $\mu > 0$ için
$$ \frac{1}{\Gamma(z)} = \frac{\mu^{1-z}}{\pi} \int_{-\infty}^{\infty} e^{\mu (1 + iu)^2} (1 + iu)^{1 - 2z} \, du . $$ {#eq:gmfn-parabola}
Üstel çarpanın modülü $e^{\mu (1 - u^2)}$'dir. Demek ki integrand bir Gauss fonksiyonu gibi azalır ve bir bilgisayara yalnızca kısa bir aralık gerekir. $z = \frac12$ için kuvvet 1'dir ve formül $\frac{1}{\sqrt\pi} = \frac{\sqrt\mu}{\pi} \int e^{\mu (1 + iu)^2} \, du$ olur.
:::

## Cauchy'nin beta integrali

Hankel konturu, düşey bir doğruya açıldığında da işe yarar. Bunun için $\operatorname{Re} a > 1$ gerekir, çünkü üstel fonksiyon düşey bir doğru üzerinde azalmaz.

::: proposition prop:gmfn-cauchy-beta (Cauchy'nin beta integrali) {lean="none: Mathlib does not have this integral"}
$a, b \in \mathbb{C}$, $\operatorname{Re}(a + b) > 1$ olsun. O zaman, esas kuvvetlerle,
$$ \int_{-\infty}^{\infty} (1 + it)^{-a} (1 - it)^{-b} \, dt = \pi \, 2^{2-a-b} \, \frac{\Gamma(a + b - 1)}{\Gamma(a) \, \Gamma(b)} , $$ {#eq:gmfn-cauchy-beta}
ve integral mutlak yakınsar. $a$ veya $b$, $\{0, -1, -2, \dots\}$ içindeyse sağ taraf 0'dır.
:::

::: proof
*Yakınsaklık.* $1 \pm it$'nin argümanları $(-\frac\pi2, \frac\pi2)$ içindedir. Demek ki $C = e^{\frac\pi2 (|\operatorname{Im} a| + |\operatorname{Im} b|)}$ ile integrand mutlak değerce en çok $C (1 + t^2)^{-\operatorname{Re}(a + b)/2}$'dir.

*Düşey bir doğru.* $\operatorname{Re} a > 1$ ve $s > 0$ olsun. Şunu gösteririz:
$$ \int_{-\infty}^{\infty} e^{s(1 + it)} (1 + it)^{-a} \, dt = \frac{2\pi \, s^{a-1}}{\Gamma(a)} . $$ {#eq:gmfn-vertical}
$\tau = s(1 + it)$ ile sol taraf, yukarı yönlü $\operatorname{Re} \tau = s$ doğrusu üzerinde $\frac{s^{a-1}}{i} \int e^\tau \tau^{-a} \, d\tau$'dur. Bu doğrunun $|\tau| \le R$ içindeki parçasını, $0 < \delta < \frac\pi2$ olmak üzere, $H_{s,\delta}$'nın $|\tau| \le R$ içindeki parçasıyla karşılaştırırız. İkisini $|\tau| = R$ çemberinin iki yayı birleştirir. Bu yaylar üzerinde $\operatorname{Re} \tau \le s$'dir, dolayısıyla @eq:gmfn-power-bound gereğince bir yay üzerindeki her integral mutlak değerce en çok $\pi R \cdot e^s R^{-\operatorname{Re} a} e^{\pi |\operatorname{Im} a|}$'dır. $\operatorname{Re} a > 1$ olduğundan bu, $R \to \infty$ iken 0'a yakınsar. Cauchy teoremi ve @thm:gmfn-hankel gereğince doğru üzerindeki integral $2\pi i / \Gamma(a)$'dır.

*$\operatorname{Re} a > 1$ ve $\operatorname{Re} b > 0$ durumu.* $\operatorname{Re} w > 0$ için $\int_0^\infty e^{-ws} s^{b-1} \, ds = \Gamma(b) \, w^{-b}$'dir. $w > 0$ için bu, Euler integralinde bir değişken değiştirmesidir. İki taraf da @lem:gmfn-parameter gereğince $w$'ye göre holomorftur, dolayısıyla eşitlik $\operatorname{Re} w > 0$ olan her $w$ için geçerlidir. Onu $w = 1 - it$ için kullanır ve @eq:gmfn-cauchy-beta eşitliğinin solundaki $J$ integralinin içine koyarız:
$$ \Gamma(b) \, J = \int_{-\infty}^{\infty} (1 + it)^{-a} \int_0^\infty e^{-s(1 - it)} s^{b-1} \, ds \, dt = \int_0^\infty s^{b-1} e^{-2s} \int_{-\infty}^{\infty} e^{s(1 + it)} (1 + it)^{-a} \, dt \, ds . $$
$\int |(1 + it)^{-a}| \, dt$ ve $\int e^{-s} s^{\operatorname{Re} b - 1} \, ds$ sonlu olduğundan Fubini teoremi (@thm:fub-fubini) sıranın değiştirilmesine izin verir. @eq:gmfn-vertical gereğince son ifade şudur:
$$ \frac{2\pi}{\Gamma(a)} \int_0^\infty s^{a + b - 2} e^{-2s} \, ds = \frac{2\pi}{\Gamma(a)} \, 2^{1-a-b} \, \Gamma(a + b - 1) . $$

*Genel durum.* Baştaki sınır ve @lem:gmfn-parameter gereğince @eq:gmfn-cauchy-beta eşitliğinin iki tarafı da $\operatorname{Re}(a + b) > 1$ yarı düzleminde, sabit $b$ için $a$'ya göre ve sabit $a$ için $b$'ye göre holomorftur. Önce $\operatorname{Re} b > 0$ olan bir $b$ sabitleyin. İki taraf $\operatorname{Re} a > 1$ için eşittir, dolayısıyla @thm:cif-identity gereğince $\operatorname{Re} a > 1 - \operatorname{Re} b$ için eşittir. Şimdi herhangi bir $a \in \mathbb{C}$ sabitleyin. İki taraf, $\operatorname{Re} b > \max(0, 1 - \operatorname{Re} a)$ olan her $b$ için eşittir, dolayısıyla $\operatorname{Re} b > 1 - \operatorname{Re} a$ için eşittir.
:::

::: example ex:gmfn-cauchy-numbers (İki test)
$a = b = 1$ için integral $\int \frac{dt}{1 + t^2} = \pi$, sağ taraf $\pi \cdot 1 \cdot \Gamma(1) = \pi$'dir. $a = 2.5$ ve $b = 1.2$ için 30 basamaklı bir hesap iki taraf için de $1.2237151692$ verir. İntegrand karmaşık olduğu hâlde integral gerçektir, çünkü $a$ ve $b$ gerçek olduğunda $t \mapsto -t$ integrandı eşleniğine çevirir.
:::

## Düşey doğrular üzerindeki büyüklük

Gerçek eksende $\Gamma(x)$ her üstel fonksiyondan daha hızlı büyür. Düşey doğrular üzerinde azalır. $\operatorname{Re} z = \frac12$ için $z$'nin eşleniği $1 - z$'dir ve @exr:gz-gamma-critical alıştırması şunu verir:
$$ \big| \Gamma(\tfrac12 + iy) \big|^2 = \frac{\pi}{\cosh \pi y} , \qquad y \in \mathbb{R} . $$ {#eq:gmfn-half-line}
$\operatorname{Re} z = 1$ için $\Gamma(1 + iy) \Gamma(1 - iy) = iy \, \Gamma(iy) \Gamma(1 - iy) = \frac{i \pi y}{\sin (i \pi y)}$'dir, dolayısıyla
$$ |\Gamma(1 + iy)|^2 = \frac{\pi y}{\sinh \pi y} , \qquad y \ne 0 . $$ {#eq:gmfn-one-line}
$|y| \to \infty$ iken iki modül de $|y|$'nin bir kuvveti çarpı $e^{-\pi |y|/2}$ büyüklüğündedir. @sec:eums-stirling kısmı bütün düşey doğrular üzerindeki büyüklüğü verir.

::: example ex:gmfn-size-by-cauchy (Aynı formül Cauchy integralinden)
Gerçek $y \ne 0$ ile $a = 1 + iy$ ve $b = 1 - iy$ olsun. $\operatorname{Log}(1 + it) - \operatorname{Log}(1 - it) = 2i \arctan t$ olduğundan @eq:gmfn-cauchy-beta eşitliğinin integrandı $\frac{1}{1 + t^2} e^{2y \arctan t}$'dir. $\theta = \arctan t$ ile integral $\int_{-\pi/2}^{\pi/2} e^{2y\theta} \, d\theta = \frac{\sinh \pi y}{y}$'dir. Sağ taraf $\pi / |\Gamma(1 + iy)|^2$'dir. Bu, yeniden @eq:gmfn-one-line eşitliğidir.
:::

::: check chk:gmfn-hankel
1. Kesimin üstünde sonsuza giden ve yine kesimin üstünde sonsuzdan gelen bir kontur için @eq:gmfn-hankel neden geçerli değildir?
2. $1/\Gamma(z + 1) = 1/(z \Gamma(z))$ eşitliğini ve bir kısmi integrasyonu kullanarak @eq:gmfn-hankel eşitliğinin doğru indirgeme bağıntısını sağladığını kontrol edin.
3. $\int_{-\infty}^{\infty} \frac{dt}{(1 + it)^2 (1 - it)}$ integralini hesaplayın.
:::
