---
title: "Isı"
source: content/N9-partial-differential-equations/11-fourier-fundamental/02-pfs-heat.md
source_hash: "2971c3cb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir ısı darbesi

$\mathbb{R}^n$ cismi, $0$ anında $0$ noktasında bir birim ısı ortaya çıkana kadar soğuk olsun. O zaman sıcaklık, @prop:pht-kernel önermesinin $K_t(x) = (4\pi t)^{-n/2} e^{-|x|^2/(4t)}$ [[heat-kernel|ısı çekirdeğidir]]. Uzayda ve zamanda bu bir tek fonksiyondur:
$$ E(x, t) = K_t(x) \ \text{ şunun için: } t > 0 , \qquad E(x, t) = 0 \ \text{ şunun için: } t \le 0 . $$ {#eq:pfs-heat}
Her $t > 0$ için $\int K_t \, dx = 1$ olduğundan, $E$'nin $\mathbb{R}^n \times (-T, T)$ üzerindeki integrali $T$'dir. Demek ki $E$ yerel integrallenebilirdir ve bir ılımlı distribüsyon tanımlar.

::: proposition prop:pfs-heat (Isı operatörünün temel çözümü) {lean="none: Mathlib has no fundamental solution of the heat operator as a distribution"}
1. @eq:pfs-heat içindeki $E$ fonksiyonu $\mathbb{R}^n \times \mathbb{R}$ üzerinde $(\partial_t - \Delta)E = \delta$'yı sağlar.
2. $f \in C_c^\infty(\mathbb{R}^n \times \mathbb{R})$ için
$$ (E * f)(x, t) = \int_{-\infty}^t \int_{\mathbb{R}^n} K_{t-s}(x - y) \, f(y, s) \, dy \, ds $$ {#eq:pfs-heat-source}
fonksiyonu pürüzsüzdür ve $u_t = \Delta u + f$'yi çözer.
:::

2\. madde, 1. maddeden ve @prop:lcvx-solve önermesinden çıkar. 1. madde, her $\varphi$ test fonksiyonu için $\langle E, -\varphi_t - \Delta\varphi \rangle = \varphi(0, 0)$ olduğunu söyler. $x$'e göre dönüşümden sonra bu, her $\xi$ için $t$'ye göre bir kısmi integrasyondur (@exr:pfs-heat-proof). $n = 1$ durumu N7'dedir (@exr:lcvx-heat).

$t < 0$ için $f = 0$ ise @eq:pfs-heat-source, @eq:pht-duhamel Duhamel formülüdür. $f$ kaynağı, $(y, s)$ noktalarındaki darbelerin bir toplamıdır ve her darbenin etkisi $E(x - y, t - s)$'dir. Bir $g$ başlangıç sıcaklığı da bir kaynaktır; yalnızca $0$ anında etki eden bir kaynak. Sürekli ve sınırlı $g$ için, $t > 0$ iken $u = K_t * g$ ve $t \le 0$ iken $u = 0$ olsun. O zaman $t > \varepsilon$ üzerinde kısmi integrasyon ve $\varepsilon \to 0$, $u_t - \Delta u$'nun $\varphi \mapsto \int g(x) \varphi(x, 0) \, dx$ distribüsyonu olduğunu gösterir.

::: example ex:pfs-heat-transform (Bütün değişkenlere göre bir dönüşümle ısı çekirdeği)
$E$'yi, $(x, t)$'nin $(\xi, \tau)$ dual değişkenleriyle, bölmeden buluruz. $\partial_t - \Delta$'nın sembolü $2\pi i \tau + 4\pi^2|\xi|^2$'dir ve $(0, 0)$'dan başka gerçek sıfırı yoktur. Çarpmaya göre ters bu noktanın yakınında integrallenebilirdir. $|\xi| \le 1$ ve $|\tau| \le 1$ için, sabit bir çarpan farkıyla, $|2\pi i\tau + 4\pi^2|\xi|^2| \ge |\tau| + |\xi|^2$'dir. Tersin $\tau$ üzerinden integrali en çok $1 + \log\frac{1}{|\xi|}$'nin bir sabit katıdır ve bu, $\xi$ üzerinden integrallenebilirdir. Başka yerlerde ters sınırlıdır. Demek ki ılımlı bir temel çözümün dönüşümüdür.

Hangisinin? $\xi \ne 0$ için ters $\int_0^\infty e^{-4\pi^2 t|\xi|^2} \, e^{-2\pi i t\tau} \, dt$'dir. Bu, $t > 0$ için $e^{-4\pi^2 t|\xi|^2}$, $t \le 0$ için $0$ olan fonksiyonun $t$'ye göre dönüşümüdür. $\delta$'sı yerine $\frac{1}{4\pi t}$ sayısı alınan @thm:ftr-gaussian gereğince $K_t$ fonksiyonunun $x$'e göre dönüşümü $e^{-4\pi^2 t|\xi|^2}$'dir. Bir Schwartz fonksiyonuyla test edin ve Fubini teoremini, önce $0 < t < T$ için, sonra $T \to \infty$ iken kullanın. Demek ki iki değişkene göre ters dönüşüm $E$'dir.
:::

## Yalnızca bir tane mi vardır?

::: definition def:pfs-forward (İleri temel çözüm) {lean="none: Mathlib has distributions but no differential operator P(D) with constant coefficients from a polynomial acting on them"}
$L$, $\mathbb{R}^n \times \mathbb{R}$ üzerinde sabit katsayılı bir diferansiyel operatör olsun. $LE = \delta$ olan ve desteği $\{ (x, t) : t \ge 0 \}$ yarı uzayında olan bir $E$ distribüsyonuna $L$'nin bir **ileri temel çözüm**ü (forward fundamental solution) denir.
:::

Isı operatörü için bu, $E$'yi belirlemez. Tychonoff'un fonksiyonu (@thm:pht-tychonoff) $u_t = u_{xx}$'i çözer, $\mathbb{R}^2$ üzerinde pürüzsüzdür, $t \le 0$ için $0$'dır ve $t > 0$ için özdeş olarak $0$ değildir. Demek ki $n = 1$ için $E + u$, $n > 1$ için $E + u(x_1, t)$ başka bir ileri temel çözümdür. Bu, ılımlı değildir: $E$'den başka ılımlı ileri temel çözüm yoktur (@exr:pfs-difference). Dalga denkleminde durum daha iyidir.

::: check chk:pfs-heat
1. $\kappa > 0$ ile $\partial_t - \kappa\Delta$ operatörüne hangi $E$ aittir?
2. $-\partial_t - \Delta$'nın, desteği $t \le 0$ içinde olan temel çözümünü verin.
3. @eq:pfs-heat içindeki $E$ nerede sürekli değildir?
:::
