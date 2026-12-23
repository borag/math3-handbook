---
title: Yerel görünüm ve açık dönüşüm teoremi
source: content/N5-complex-analysis/07-argument-principle/04-argp-open-mapping.md
source_hash: "2e933fc6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$x^2$ gibi sabit olmayan bir gerçek fonksiyon, bir açık aralığı yarı kapalı bir aralığa dönüştürebilir: $(-1, 1)$ aralığı $[0, 1)$ aralığına gider. Bir bölge üzerinde sabit olmayan bir holomorf fonksiyon bunu yapamaz. Her noktanın yakınında, bir koordinat değişiminden sonra $z \mapsto z^m$ kuvvetine benzer ve $z^m$, $0$ çevresindeki bütün bir diski örter.

## Yerel biçim

::: theorem thm:argp-local-form (Holomorf bir fonksiyonun yerel biçimi)
$f$, $a$ yakınında holomorf olsun ve $f - f(a)$ fonksiyonunun $a$'da mertebesi $m \ge 1$ olan bir sıfırı olsun.

1. Bir $D(a, \rho)$ diski ve bu disk üzerinde, $\varphi(a) = 0$, $\varphi'(a) \ne 0$ ve $f(z) = f(a) + \varphi(z)^m$ koşullarını sağlayan holomorf bir $\varphi$ vardır.
2. Öyle $\varepsilon > 0$ ve $\delta > 0$ vardır ki $0 < |w - f(a)| < \delta$ koşulunu sağlayan her $w$'nin $D(a, \varepsilon)$ içinde tam olarak $m$ ters görüntüsü vardır ve bunların her birinde $f' \ne 0$ olur.
:::

::: proof
Madde 1. @prop:cif-factor gereğince $f(z) - f(a) = (z - a)^m g(z)$ olur; burada $g$ holomorftur ve $g(a) \ne 0$ olur. $\rho$'yu, $g$'nin $D(a, \rho)$ üzerinde sıfırı olmayacak ve $D(a, \rho)$ tanım kümesi içinde kalacak biçimde seçin. Disk basit bağlantılıdır, bu yüzden @cor:cint-log-simply-connected gereğince $D(a, \rho)$ üzerinde $h^m = g$ olan holomorf bir $h$ vardır ve $h(a) \ne 0$ olur. $\varphi(z) = (z - a) h(z)$ fonksiyonu için $\varphi^m = (z - a)^m g$, $\varphi(a) = 0$ ve $\varphi'(a) = h(a) \ne 0$ olur.

Madde 2. $f - f(a)$ fonksiyonunun ve $m \ge 2$ için $f'$ fonksiyonunun sıfırları yalıtılmıştır (@prop:cif-zeros-isolated). $m = 1$ için $f'(a) \ne 0$ olur. Bu yüzden öyle bir $\varepsilon > 0$ vardır ki $\bar D(a, \varepsilon)$ tanım kümesi içinde kalır, $0 < |z - a| \le \varepsilon$ için $f(z) \ne f(a)$ olur ve $0 < |z - a| \le \varepsilon$ için $f'(z) \ne 0$ olur. $\delta = \min_{|z - a| = \varepsilon} |f(z) - f(a)| > 0$ olsun. $|w - f(a)| < \delta$ için $F = f - f(a)$ ve $G = f - w$ fonksiyonlarını $C(a, \varepsilon)$ üzerinde karşılaştırın: $|F - G| = |w - f(a)| < \delta \le |F|$. @thm:argp-rouche gereğince $f - w$ fonksiyonunun $D(a, \varepsilon)$ içinde, mertebeleriyle sayılınca $m$ sıfırı vardır. $w \ne f(a)$ için bunların hiçbiri $a$ değildir, dolayısıyla her birinde $f' \ne 0$ olur ve her biri basit sıfırdır. Böylece $m$ farklı ters görüntü vardır.
:::

::: lean thm:argp-local-form
:::

Demek ki $\zeta = \varphi(z)$ koordinatında dönüşüm $\zeta \mapsto f(a) + \zeta^m$ olur. @fig:argp-local-form, $w = z^3$ fonksiyonunu gösteriyor: $0$'daki $2\pi/3$ açılı üç daire diliminin her biri, bir yarıçapı çıkarılmış diske dönüşür ve $0$'dan farklı her $w_0$'ın her dilimde bir ters görüntüsü vardır.

::: figure fig:argp-local-form {fig=n5-argp-local-form width=1}
(a) $2\pi/3$ açılı üç daire dilimine bölünmüş birim disk ve $w_0 = \frac12 e^{0.6 i}$ sayısının üç küpkökü $z_1$, $z_2$, $z_3$. (b) $w = z^3$ fonksiyonunun diski. Her dilim, kesikli yarıçap çıkarılmış diske dönüşür, bu yüzden $0$'dan farklı her $w_0$'ın üç ters görüntüsü vardır.
:::

## Açık dönüşüm teoremi

::: theorem thm:argp-open-mapping (Açık dönüşüm teoremi)
$U$ bir bölge, $f$ de $U$ üzerinde holomorf ve sabit olmayan bir fonksiyon olsun. O zaman $U$'nun her açık $V$ alt kümesi için $f(V)$ açıktır.
:::

::: proof
$a \in V$ olsun. $f - f(a)$, $a$ çevresindeki bir disk üzerinde $0$ olsaydı, @thm:cif-identity gereğince $f$, $U$ üzerinde sabit olurdu. Bu yüzden $f - f(a)$ fonksiyonunun $a$'da mertebesi sonlu bir $m \ge 1$ olan sıfırı vardır. @thm:argp-local-form teoreminden $\varepsilon$ ve $\delta$ değerlerini alın; $\varepsilon$ öyle küçük olsun ki $D(a, \varepsilon) \subseteq V$ olsun. $D(f(a), \delta)$ içindeki her $w$'nin $D(a, \varepsilon)$ içinde bir ters görüntüsü vardır, dolayısıyla $D(f(a), \delta) \subseteq f(V)$ olur.
:::

::: lean thm:argp-open-mapping
:::

@thm:argp-open-mapping teoremine **holomorf fonksiyonlar için açık dönüşüm teoremi** (open mapping theorem for holomorphic functions) deriz. @fig:argp-open, görüntünün içinde, ispatın verdiği diski gösteriyor.

::: figure fig:argp-open {fig=n5-argp-open width=1}
(a) Birim diskte $a = 0.3 + 0.3i$ noktası ve $D(a, 0.25)$ diski. (b) Birim çemberin $f(z) = z^2 + z$ altındaki görüntüsü, $C(a, 0.25)$ çemberinin görüntüsü ve $D(f(a), \delta)$ diski; $\delta \approx 0.36$, $f(a)$ noktasının bu görüntüye uzaklığıdır. Küçük diskin görüntüsü $D(f(a), \delta)$ diskini içerir.
:::

Teorem, maksimum modül ilkesini yeniden verir (@thm:cif-maximum-modulus). $|f|$ fonksiyonunun $a \in U$ noktasında bir maksimumu olsaydı, $f(U)$ açık kümesi, $f(a)$ çevresinde bir disk içerirdi ve bu diskte modülü daha büyük noktalar bulunurdu. Aynı biçimde, $f$ sabit değilse $\operatorname{Re} f$ ve $\operatorname{Im} f$ fonksiyonlarının $U$ üzerinde yerel maksimumu da yerel minimumu da yoktur.

## Yalınkat fonksiyonlar ve tersleri

::: definition def:argp-univalent (Yalınkat fonksiyon)
Bir $U$ açık kümesi üzerinde **yalınkat fonksiyon** (univalent function), birebir olan holomorf bir $f \colon U \to \mathbb{C}$ fonksiyonudur.
:::

::: lean def:argp-univalent
:::

::: proposition prop:argp-univalent-derivative (Yalınkat bir fonksiyonun türevi) {lean="none: needs the exact number of the preimages near a zero of the derivative; the proof is long"}
$f$, $U$ üzerinde yalınkat ise her $z \in U$ için $f'(z) \ne 0$ olur.
:::

::: proof
$a \in U$ olsun. $f$ birebir olduğu için $a$ yakınında sabit değildir. $f'(a) = 0$ olsaydı, $f - f(a)$ fonksiyonunun $a$'da mertebesi $m \ge 2$ olan bir sıfırı olurdu ve @thm:argp-local-form gereğince $f(a)$'ya yakın, $f(a)$'dan farklı her değer $a$ yakınında $m$ kez alınırdı. Bu, birebirlikle çelişir.
:::

$x^3$ gerçek fonksiyonu birebirdir ve $0$'da $(x^3)' = 0$ olur, bu yüzden önermenin gerçek sayılarda bir benzeri yoktur. Karşıtı geçerli değildir: $(e^z)' \ne 0$ olsa da $e^z$ yalnızca $|\operatorname{Im} z| < \pi$ şeridi gibi daha küçük kümelerde yalınkattır.

::: theorem thm:argp-inverse (Yalınkat bir fonksiyonun tersi) {lean="none: rests on prop:argp-univalent-derivative"}
$f$, bir $U$ açık kümesi üzerinde yalınkat olsun. O zaman $V = f(U)$ açıktır ve $f^{-1} \colon V \to U$ ters fonksiyonu holomorftur; ayrıca
$$ (f^{-1})'(w) = \frac{1}{f'(f^{-1}(w))} . $$ {#eq:argp-inverse-derivative}
:::

::: proof
$U$'nun her bileşeninde $f$ sabit değildir, bu yüzden açık dönüşüm teoremi orada uygulanır. Böylece $V$ açıktır ve $f$, $U$'nun her açık alt kümesini bir açık kümeye dönüştürür. Bu, $g = f^{-1}$ fonksiyonunun sürekli olduğunu söyler. $w_0 \in V$ ve $z_0 = g(w_0)$ olsun. $w \ne w_0$ olmak üzere $w \to w_0$ için $z = g(w) \to z_0$ olur ve $z \ne z_0$ kalır; ayrıca
$$ \frac{g(w) - g(w_0)}{w - w_0} = \frac{z - z_0}{f(z) - f(z_0)} \to \frac{1}{f'(z_0)} , $$
çünkü @prop:argp-univalent-derivative gereğince $f'(z_0) \ne 0$ olur.
:::

N3'teki ters fonksiyon teoremi (@thm:bder-inverse-function) tersinir bir türev ister ve yerel bir ters verir. Burada $U$ üzerinde birebirlik, $f(U)$'nun tamamı üzerinde bir ters verir ve türev koşulu kendiliğinden gelir.

::: check chk:argp-open-mapping
1. $f(z) = z^2$ fonksiyonunun $0$'ı içeren hiçbir disk üzerinde yalınkat olmadığını ve sağ yarı düzlemde yalınkat olduğunu gösterin.
2. $f$, $|f|$ sabit olacak biçimde bir $U$ bölgesi üzerinde holomorf olsun. @thm:argp-open-mapping teoremini kullanarak $f$'nin sabit olduğunu gösterin.
3. Birim diskin $z \mapsto z^2$ altındaki görüntüsünü bulun ve açık olduğunu kontrol edin.
:::
