---
title: Bir yıldızın kenarı
source: content/N24-integral-equations/09-wiener-hopf/07-whop-milne.md
source_hash: "5fee3278"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir yıldızın dış katmanlarındaki ışık birçok kez soğurulur ve yeniden yayılır. Yıldızın kenarını düz kabul ederiz ve altındaki $x$ derinliğini ortalama serbest yol birimiyle ölçeriz. Bir ışık parçacığı rastgele bir yönde, yoğunluğu $e^{-t}$ olan bir $t$ uzaklığı kadar uçar ve sonra soğurulur. $\mu$, yön ile $x$ ekseni arasındaki açının kosinüsüyse $\mu$, $(-1, 1)$'de düzgün dağılımlıdır ve derinlik $\mu t$ kadar değişir. Bu değişimin yoğunluğu şudur:
$$ k(x) = \tfrac12 \int_0^1 e^{-|x|/\mu} \, \frac{d\mu}{\mu} = \tfrac12 E_1(|x|) , \qquad E_1(x) = \int_1^\infty e^{-xs} \, \frac{ds}{s} . $$ {#eq:whop-milne-kernel}
$J(x)$, $x$ derinliğindeki ince bir katmanın soğurduğu ışık olsun. Dengede katman, soğurduğu kadar yayar. $x < 0$'dan ışık gelmez. Demek ki
$$ J(x) = \tfrac12 \int_0^\infty E_1(|x - y|) \, J(y) \, dy , \qquad x > 0 . $$ {#eq:whop-milne}
Bu denklemin çözümlerini bulmaya **Milne problemi** (Milne problem) denir. Milne, bir yıldızın dış katmanlarındaki sıcaklık üzerine 1921'de yazdı [@milne1921].

Yıldızın içinde hiçbir şey kaybolmaz, çünkü $\int k \, dx = \int_1^\infty \frac{ds}{s^2} = 1$'dir. $k$'nin dönüşümü, @eq:whop-two-transforms dönüşümlerinin bir ortalamasıdır:
$$ \hat k(\omega) = \int_1^\infty \frac{ds}{s^2 + \omega^2} = \frac{\arctan \omega}{\omega} , \qquad \sigma(\omega) = 1 - \frac{\arctan \omega}{\omega} = \frac{\omega^2}{3} - \frac{\omega^4}{5} + \cdots $$ {#eq:whop-milne-symbol}
Demek ki $\sigma$'nın $\omega = 0$'da çift katlı bir sıfırı vardır ve @sec:whop-krein uygulanamaz. Bütün doğru üzerinde 1 sabiti ve $x$ fonksiyonu $u = k * u$'yu sağlar. Yarı doğru üzerinde, büyük $x$ için $x + q$ gibi görünen bir çözüm bekleriz. Kenar hangi $q$ sabitini seçer?

## Sıfır dışarı alınır

Fikir, sembolü, aynı çift katlı sıfırı ve $\infty$'da aynı limiti olan $\frac{\omega^2}{\omega^2 + 1}$'e bölmektir. Şöyle olsun:
$$ \sigma_1(\omega) = \frac{\omega^2 + 1}{\omega^2} \, \sigma(\omega) . $$ {#eq:whop-regular-symbol}

::: lemma lem:whop-milne-symbol (Sıfırı alınmış sembol) {lean="none: rests on thm:whop-factorization"}
1. $\sigma_1$ fonksiyonu $\mathcal{W}$'dedir ve limiti 1'dir. $\mathbb{R}$ üzerinde pozitiftir, $\sigma_1(0) = \frac13$'tür ve dolanım sayısı 0'dır. Demek ki $\tau_+, \frac{1}{\tau_+} \in \mathcal{W}_+$ ile $\sigma_1(\omega) = \tau_+(\omega) \, \tau_+(-\omega)$ ve $\tau_+(0) = \frac{1}{\sqrt3}$'tür.
2. Öyle $0 < \delta < 1$ ve $c_0 > 0$ sayıları vardır ki $\sigma_1$, $|\operatorname{Im} \omega| < \delta$ için holomorf ve sınırlıdır ve orada $|\sigma_1| \ge c_0$'dır.
3. $\gamma \in L^1(0, \infty)$ ile $\frac{1}{\tau_+} = 1 + \hat\gamma$ olsun. O zaman $\gamma$ gerçek değerlidir ve $\int_0^\infty (1 + x) |\gamma(x)| \, dx < \infty$'dur. $\int (1 + |x|) |\ell(x)| \, dx < \infty$ ve $\hat\ell = \log \sigma_1$ olan, gerçek değerli ve çift bir $\ell$ fonksiyonu vardır ve
$$ \int_0^\infty x \, \gamma(x) \, dx = -\sqrt3 \int_0^\infty x \, \ell(x) \, dx . $$ {#eq:whop-gamma-moment}
:::

::: proof
*Madde 1.* @eq:whop-milne-symbol ve $\int_1^\infty \frac{ds}{s^2} = 1$ eşitliklerinden şunu elde ederiz:
$$ \frac{\sigma(\omega)}{\omega^2} = \int_1^\infty \frac{1}{\omega^2} \Big( \frac{1}{s^2} - \frac{1}{s^2 + \omega^2} \Big) \, ds = \int_1^\infty \frac{ds}{s^2 (s^2 + \omega^2)} . $$
Bu, $\int K_2 \, dx = \int_1^\infty \frac{ds}{s^4} = \frac13$ olan pozitif $K_2(x) = \frac12 \int_1^\infty e^{-|x|s} \, \frac{ds}{s^3}$ fonksiyonunun dönüşümüdür. Demek ki $\sigma_1 = \sigma + \frac{\sigma}{\omega^2} = 1 - \hat k + \hat K_2$, $\mathcal{W}$'dedir. $\omega \ne 0$ için $\hat k(\omega) < \hat k(0) = 1$'dir, dolayısıyla $\sigma_1 > 0$'dır; ayrıca $\sigma_1(0) = \sigma(0) + \hat K_2(0) = \frac13$'tür. $\sigma_1(\mathbb{R})$ eğrisi pozitif gerçek eksen üzerindedir, dolayısıyla 0'ın çevresini dolanmaz. Gerisi @thm:whop-factorization ve @cor:whop-even gereğincedir.

*Madde 2.* $|\operatorname{Im} \omega| \le \frac12$ ve $s \ge 1$ için $|s^2 + \omega^2| = |s + i\omega| \, |s - i\omega| \ge (s - \frac12)^2 \ge \frac{s^2}{4}$'tür. Demek ki $\hat k$ ve $\hat K_2$ için integraller orada düzgün yakınsar. İki fonksiyon da $|\operatorname{Im} \omega| < \frac12$ için sınırlı ve holomorftur. Baskın yakınsaklık gereğince bu şeritte $|\omega| \to \infty$ iken 0'a yakınsarlar. Demek ki öyle bir $R$ vardır ki şeritte $|\operatorname{Re} \omega| \ge R$ için $|\sigma_1| \ge \frac12$'dir. $[-R, R]$ doğru parçası üzerinde sürekli $\sigma_1$ fonksiyonu pozitiftir. Demek ki $|\sigma_1|$, bu doğru parçasının bir komşuluğunda pozitif bir sabitten küçük değildir ve küçük bir $\delta$ yeter.

*Madde 3.* $L = \log \sigma_1$ olsun; bu, $\mathbb{R}$ üzerinde pürüzsüz, gerçek değerli ve çift bir fonksiyondur. Büyük $|\omega|$ için $\hat k = O(|\omega|^{-1})$'dir ve $\hat k(\omega) = \frac{\arctan \omega}{\omega}$'nın birinci ve ikinci türevleri $O(\omega^{-2})$'dir. $\hat K_2 = \frac{1 - \hat k}{\omega^2}$ fonksiyonu ve türevleri de $O(\omega^{-2})$'dir. Demek ki $L = O(|\omega|^{-1})$, $L'$ ve $L''$ ise $O(\omega^{-2})$'dir. Üçü de $L^2(\mathbb{R})$'dedir. $\ell \in L^2$, $\hat\ell = L$ olan fonksiyon olsun. @prop:tdis-sobolev-integer gereğince $(1 + x^2) \, \ell \in L^2$'dir. $\frac{1 + |x|}{1 + x^2} \in L^2$ olduğundan Cauchy-Schwarz eşitsizliği $(1 + |x|) \, \ell \in L^1$ verir. $L$ gerçek değerli ve çift olduğundan $\ell$ de gerçek değerli ve çifttir.

$\ell_+$, $\ell$'nin $(0, \infty)$ üzerindeki parçası, $\ell_-$ ise $(-\infty, 0)$ üzerindeki parçası olsun. @thm:whop-factorization teoreminin ispatındaki Adım 2'deki gibi $\sigma_1 = e^{\hat\ell_-} e^{\hat\ell_+}$ bir çarpanlara ayırmadır. @prop:whop-unique-factors gereğince $\tau_+ = e^{\hat\ell_+}$'dır. Demek ki
$$ 1 + \hat\gamma = e^{-\hat\ell_+} , \qquad \gamma = \sum_{n \ge 1} \frac{(-1)^n}{n!} \, \ell_+^{*n} , $$
burada $\ell_+^{*n}$, $n$ tane $\ell_+$ çarpanının evrişimidir. Özel olarak $\gamma$ gerçek değerlidir. $(0, \infty)$ üzerindeki fonksiyonlar için $\lVert f \rVert_* = \int_0^\infty (1 + x) |f| \, dx$ olsun. $1 + x + y \le (1 + x)(1 + y)$ olduğundan $\lVert f * g \rVert_* \le \lVert f \rVert_* \lVert g \rVert_*$'dır. Demek ki $\lVert \gamma \rVert_* \le e^{\lVert \ell_+ \rVert_*} - 1 < \infty$'dur. Buradan $\hat\gamma$ ve $\hat\ell_+$'nın 0'da türevleri vardır ve bunlar $i \int x \gamma \, dx$ ve $i \int x \ell_+ \, dx$'tir (@prop:ftr-derivative). $1 + \hat\gamma = e^{-\hat\ell_+}$'nın 0'da türevini alır ve $e^{-\hat\ell_+(0)} = \frac{1}{\tau_+(0)} = \sqrt3$'ü kullanırız. Bu, @eq:whop-gamma-moment eşitliğidir.
:::

## Milne denkleminin çözümü

Sıradaki teoremdeki fonksiyonlar büyür, dolayısıyla gerçek doğru üzerinde dönüşümleri yoktur. Ama $J(x) e^{-\eta x}$ her $\eta > 0$ için integrallenebilirdir. Demek ki $\hat J(\omega)$ üst yarı düzlemde vardır ve dar $0 < \operatorname{Im} \omega < \delta$ şeridinde çalışırız.

::: theorem thm:whop-milne (Milne denklemi) {lean="none: rests on lem:whop-milne-symbol"}
1. @lem:whop-milne-symbol içindeki $\gamma$ fonksiyonuyla,
$$ J(x) = \frac{1}{\sqrt3} \Big( 1 + x + \int_0^x \gamma(t) \, (1 + x - t) \, dt \Big) $$ {#eq:whop-milne-solution}
@eq:whop-milne denkleminin $J(0) = \frac{1}{\sqrt3}$ ve $|J(x)| \le c \, (1 + x)$ olan sürekli bir çözümüdür.
2. @eq:whop-milne denkleminin $|u(x)| \le c \, (1 + x)$ olan ölçülebilir her $u$ çözümü $J$'nin bir katıdır.
3. $x \to \infty$ iken, aşağıdaki $q$ ile, $J(x) = x + q + o(1)$'dir:
$$ q = \frac1\pi \int_0^{\pi/2} \Big( \frac{3}{\sin^2 x} - \frac{1}{1 - x \cot x} \Big) \, dx = \frac{6}{\pi^2} + \frac1\pi \int_0^{\pi/2} \Big( \frac{3}{x^2} - \frac{1}{1 - x \cot x} \Big) \, dx = 0.7104460\ldots $$ {#eq:whop-hopf-constant}
:::

$q$ sayısına **Hopf sabiti** (Hopf's constant) denir.

::: proof
Plan şudur: denklemi $x < 0$'a genişletiriz; orada hata, üstel olarak azalan bir fonksiyondur. Şeritte bu, üst yarı düzlemin bir fonksiyonu ile alt yarı düzlemin bir fonksiyonu arasında bir denklem verir. Teklik için Liouville teoremi bir serbest sabit bırakır. Varlık için denklemi öteki yönde okuruz. $q$ için önce bir limit, sonra bir integral hesaplarız.

*Adım 1: şeritteki denklem.* $u$, $(0, \infty)$ üzerinde $|u| \le c(1 + x)$ olan ölçülebilir bir fonksiyon olsun ve onu 0 ile genişletin. $h = k * u - u$ olsun. $x > 0$ için $|h(x)| \le C(1 + x)$'tir. $x < 0$ için $E_1(|x| + y) \le e^{-|x|} E_1(y)$'yi kullanırız; bu, $s \ge 1$ için $(|x| + y)s \ge |x| + ys$ olduğundan geçerlidir. Demek ki
$$ |h(x)| = \Big| \int_0^\infty k(x - y) \, u(y) \, dy \Big| \le \frac{e^{-|x|}}{2} \int_0^\infty E_1(y) \, c(1 + y) \, dy = C e^{-|x|} , \qquad x < 0 . $$ {#eq:whop-milne-tail}
$0 < \operatorname{Im} \omega < 1$ için $k$, $u$ ve $h$ fonksiyonları $e^{i\omega x}$ ile çarpılınca integrallenebilir olur. Demek ki evrişim teoremi $\hat h = \hat k \hat u - \hat u = -\sigma \hat u$ verir, yani
$$ \hat h(\omega) = -\frac{\omega^2}{\omega^2 + 1} \, \sigma_1(\omega) \, \hat u(\omega) , \qquad 0 < \operatorname{Im} \omega < \delta . $$ {#eq:whop-milne-strip}

*Adım 2: şeritteki çarpanlar.* $\operatorname{Im} \omega \le 0$ için $\tau_-(\omega) = \tau_+(-\omega)$ ve $0 \le \operatorname{Im} \omega < \delta$ için $\tau_-(\omega) = \frac{\sigma_1(\omega)}{\tau_+(\omega)}$ koyun. İki formül $\mathbb{R}$ üzerinde uyuşur. @prop:whop-unique-factors önermesinin ispatındaki gibi $\tau_-$, $\operatorname{Im} \omega < \delta$ için holomorftur. Lemmanın 2. maddesi gereğince $\tau_-$ ve $\frac{1}{\tau_-}$ orada sınırlıdır. $\sigma_1 = \tau_- \tau_+$ eşitliği bütün şeritte geçerlidir.

*Adım 3: teklik.* $u$, madde 2'deki gibi bir çözüm olsun. O zaman hemen hemen her $x > 0$ için $h = 0$'dır. @eq:whop-milne-tail gereğince $\hat h$, $\operatorname{Im} \omega < 1$ için holomorf ve $\operatorname{Im} \omega \le \delta$ için sınırlıdır. @eq:whop-milne-strip eşitliğini şöyle yazarız:
$$ \frac{\omega^2 \, \tau_+(\omega) \, \hat u(\omega)}{\omega + i} = -\frac{(\omega - i) \, \hat h(\omega)}{\tau_-(\omega)} . $$
Sol taraf $\operatorname{Im} \omega > 0$ için, sağ taraf $\operatorname{Im} \omega < \delta$ için holomorftur. Demek ki bir $E$ tam fonksiyonu tanımlarlar. Sağ taraf en çok $C(1 + |\omega|)$'dır. $\operatorname{Im} \omega = \eta \ge \frac\delta2$ için $|\hat u(\omega)| \le c \big( \frac1\eta + \frac{1}{\eta^2} \big) \le C$ ve $\big| \frac{\omega^2}{\omega + i} \big| \le |\omega|$'dır, dolayısıyla sol taraf da orada en çok $C(1 + |\omega|)$'dır. Buradan $E(\omega) = a_0 + a_1 \omega$'dır (@prop:cif-polynomial-growth). $\omega = i\eta$ ve $\eta \to \infty$ için $\hat u(i\eta) \to 0$'dır, dolayısıyla $\frac{E(i\eta)}{\eta} \to 0$ ve $a_1 = 0$'dır. Demek ki
$$ \hat u(\omega) = a_0 \, \frac{\omega + i}{\omega^2 \, \tau_+(\omega)} \qquad (\operatorname{Im} \omega > 0) . $$
Dönüşümün bir $\operatorname{Im} \omega = \eta$ doğrusu üzerindeki değerleri $u(x) e^{-\eta x}$'i belirler (@cor:ftr-injective). Demek ki çözümler, boyutu en çok 1 olan bir uzay oluşturur.

*Adım 4: varlık.* $(0, \infty)$ üzerindeki $1 + x$ fonksiyonunun dönüşümü $\operatorname{Im} \omega > 0$ için $\frac i\omega - \frac{1}{\omega^2} = \frac{i(\omega + i)}{\omega^2}$'dir. @eq:whop-milne-solution içindeki $J$ fonksiyonu, $1 + x$ ile onun $\gamma$'yla evrişiminin toplamının $\frac{1}{\sqrt3}$ katıdır. Demek ki
$$ \hat J(\omega) = \frac{i(\omega + i)}{\sqrt3 \, \omega^2 \, \tau_+(\omega)} , \qquad |J(x)| \le \frac{1 + \lVert \gamma \rVert_1}{\sqrt3} \, (1 + x) , \qquad J(0) = \frac{1}{\sqrt3} , $$
ve $J$ süreklidir. $h = k * J - J$ olsun. @eq:whop-milne-strip ve Adım 2 gereğince
$$ \hat h(\omega) = -\frac{i}{\sqrt3} \cdot \frac{\tau_-(\omega)}{\omega - i} =: G(\omega) , \qquad 0 < \operatorname{Im} \omega < \delta . $$
Gerçek doğru üzerinde $G$, $(0, \infty)$ üzerinde 0 olan bir $h_1$ fonksiyonunun dönüşümüdür, çünkü $\frac{-i}{\omega - i}$, $(-\infty, 0)$ üzerindeki $e^x$'in dönüşümüdür ve $\tau_- \in \mathcal{W}_-$'dir. $h_1$ fonksiyonu, $(-\infty, 0)$ üzerindeki $e^x$'in integrallenebilir bir fonksiyonla evrişimi artı $e^x$'in bir katıdır, dolayısıyla $L^2$'dedir. Adım 1 gereğince, $0 < \eta < \delta$ ile $h(x) e^{-\eta x}$ fonksiyonu $L^1 \cap L^2$'dedir. $\mathbb{R}$ üzerindeki dönüşümü $G(\omega + i\eta)$'dır. $|G(\omega + i\eta)| \le \frac{C}{1 + |\omega|}$'dır, dolayısıyla $\eta \to 0$ iken $L^2$'de $G(\omega + i\eta) \to G(\omega)$'dır. Plancherel teoremi gereğince $L^2$'de $h(x) e^{-\eta x} \to h_1(x)$'tir. Bu, her $x$ için $h(x)$'e de yakınsar. Demek ki hemen hemen her yerde $h = h_1$'dir ve $(0, \infty)$ üzerinde hemen hemen her yerde $h = 0$'dır. $h$ orada sürekli olduğundan $J$, her $x > 0$ için @eq:whop-milne denklemini sağlar.

*Adım 5: limit.* $1 + \int_0^\infty \gamma \, dt = \frac{1}{\tau_+(0)} = \sqrt3$'tür. Demek ki @eq:whop-milne-solution şunu söyler:
$$ J(x) = 1 + x - \frac{1 + x}{\sqrt3} \int_x^\infty \gamma(t) \, dt - \frac{1}{\sqrt3} \int_0^x t \, \gamma(t) \, dt . $$
Üçüncü terimin mutlak değeri en çok $\int_x^\infty (1 + t) |\gamma(t)| \, dt$'dir ve bu 0'a yakınsar. Demek ki $J(x) = x + q + o(1)$'dir ve @eq:whop-gamma-moment gereğince
$$ q = 1 - \frac{1}{\sqrt3} \int_0^\infty t \, \gamma(t) \, dt = 1 + \int_0^\infty x \, \ell(x) \, dx . $$

*Adım 6: integral.* $\int_{-\infty}^\infty \frac{1 - \cos \omega x}{\omega^2} \, d\omega = \pi |x|$'i kullanırız. $x \ell(x)$ integrallenebilir ve $\ell$ çift olduğundan Fubini teoremi, $L = \log \sigma_1$ ile, şunu verir:
$$ \int_0^\infty x \, \ell \, dx = \tfrac12 \int_{-\infty}^\infty |x| \, \ell \, dx = \frac{1}{2\pi} \int_{-\infty}^\infty \frac{\hat\ell(0) - \hat\ell(\omega)}{\omega^2} \, d\omega = \frac1\pi \int_0^\infty \frac{L(0) - L(\omega)}{\omega^2} \, d\omega $$
Kısmi integrasyon uygularız. $\frac{L(0) - L(\omega)}{\omega}$ fonksiyonu $\omega = 0$'da ve $\infty$'da 0'dır, dolayısıyla
$$ q = 1 - \frac1\pi \int_0^\infty \frac{L'(\omega)}{\omega} \, d\omega . $$
Şimdi $\omega = \tan x$ olsun. O zaman $\sigma_1 = \frac{1 - x \cot x}{\sin^2 x}$'tir ve $c = x \cot x$ ile
$$ \frac{L'(\omega)}{\omega} \, d\omega = \cot x \left( \frac{\frac{x}{\sin^2 x} - \cot x}{1 - c} - 2 \cot x \right) dx . $$
Burada $\cot x \big( \frac{x}{\sin^2 x} - \cot x \big) = \frac{c}{\sin^2 x} - \cot^2 x = 1 - \frac{1 - c}{\sin^2 x}$'tir. Demek ki sağ taraf $\big( \frac{1}{1 - c} - \frac{3}{\sin^2 x} + 2 \big) \, dx$'tir. 2'nin integrali $\pi$'dir ve $q$'nun formülündeki 1'i götürür. Bu, @eq:whop-hopf-constant içindeki birinci formüldür. İkincisi $\int_0^{\pi/2} \big( \frac{1}{\sin^2 x} - \frac{1}{x^2} \big) \, dx = \big[ \frac1x - \cot x \big]_0^{\pi/2} = \frac2\pi$ eşitliğinden çıkar. Değeri @alg:whop-hopf hesaplar.
:::

$q$'nun literatürdeki değeri 0.7104460896'dır [@deon2019].

## Sayılar

$q$'yu iki yolla hesaplıyoruz. Biri teoremin formülünü kullanır, öteki denklemi sayısal olarak çözer. İkinci yol için $J(x) = x + v(x)$ koyun. O zaman $v$ sınırlıdır ve
$$ v(x) = \tfrac12 E_3(x) + \tfrac12 \int_0^\infty E_1(|x - y|) \, v(y) \, dy , \qquad E_n(x) = \int_1^\infty e^{-xs} \, \frac{ds}{s^n} . $$ {#eq:whop-milne-bounded}

::: algorithm alg:whop-hopf (İki yolla Hopf sabiti)
*Birinci yol: integral.* Girdi: yok. Çıktı: $q$. @eq:whop-hopf-constant içindeki ikinci formülün integrandı $[0, \frac\pi2]$ üzerinde pürüzsüzdür ve 0'daki değeri $\frac15$'tir. Büyük sayıların farkı basamak kaybettirdiğinden, program 0'ın yakınında $1 - x \cot x = \frac{x^2}{3} + \frac{x^4}{45} + \frac{2x^6}{945} + \cdots$ kuvvet serisini kullanır. Sonra 4 parçanın her birinde 40 noktalı Gauss kuralı 0.710446089599 verir.

```go file=examples/N24/wienerhopf/milne.go region=hopf
f := func(x float64) float64 {
    if x < 0.05 { // 3/x^2 - 1/(1 - x cot x) by its power series
        q := x * x
        v := 1.0/15 + 2*q/315 + q*q/1575
        return 3 * v / (1 + q*v)
    }
    return 3/(x*x) - 1/(1-x/math.Tan(x))
}
return 6/(math.Pi*math.Pi) + integrate(f, 0, math.Pi/2, 4)/math.Pi
```

*İkinci yol: denklemin kendisi.* Program @eq:whop-milne-bounded denklemini $v$ için çözer. Girdi: $f = \frac12 E_3$ sağ tarafı, bir $L$ uzunluğu ve bir $n$ sayısı. Çıktı: $v$'nin $x_i = L (i/n)^2$ düğümlerindeki değerleri. $v$'yi düğümler arasında doğrusal, $x > x_n = L$ için sabit alın. $E_1$ ve $s E_1$'in bir aralık üzerindeki integralleri kesindir ve onları `moments` verir. Bu, $n + 1$ değer için bir doğrusal sistem oluşturur.

```go file=examples/N24/wienerhopf/milne.go region=bounded
x = make([]float64, n+1)
for i := range x {
    x[i] = L * float64(i*i) / float64(n*n)
}
a, b := make([][]float64, n+1), make([]float64, n+1)
for i := range a {
    a[i] = make([]float64, n+1)
    for j := 0; j < n; j++ {
        m0, m1 := moments(x[j]-x[i], x[j+1]-x[i])
        w := (m1 - (x[j]-x[i])*m0) / (x[j+1] - x[j])
        a[i][j] -= m0 - w
        a[i][j+1] -= w
    }
    a[i][n] -= E(2, L-x[i]) / 2
    a[i][i]++
    b[i] = f(x[i])
}
return x, layers.Solve(a, b)
```

$L = 20$ için son değer $v(L)$ ve ilk değer $v(0) = J(0)$ aşağıdadır. Kesin değerler 0.710446 ve $\frac{1}{\sqrt3} = 0.577350$'dir.

| $n$ | 50 | 100 | 200 | 400 |
| --- | --- | --- | --- | --- |
| $v(L)$ | 0.709030 | 0.710084 | 0.710355 | 0.710423 |
| $v(0)$ | 0.576667 | 0.577176 | 0.577306 | 0.577339 |
:::

@eq:whop-milne-bounded denklemi $\frac12 \int_0^\infty E_1(|x - y|) \, y \, dy = x + \frac12 E_3(x)$ eşitliğinden çıkar. Bunu görmek için bütün doğru üzerinde $k * x = x$ olduğuna dikkat edin. $y < 0$ üzerindeki integral $-\int_0^\infty k(x + t) \, t \, dt = -\frac12 E_3(x)$ ekler ve burada onu dışarıda bırakırız.

$J$ için her $x$'te bir formül de vardır. $H(\mu) = (1 + \mu) \big/ \tau_+(\frac i\mu)$ ile bu şunu söyler:
$$ J(x) = x + q - \frac{1}{2\sqrt3} \int_0^1 \frac{e^{-x/\mu}}{H(\mu)} \cdot \frac{d\mu}{\big( 1 - \frac\mu2 \log \frac{1 + \mu}{1 - \mu} \big)^2 + \big( \frac{\pi\mu}{2} \big)^2} . $$ {#eq:whop-hopf-formula}
Bunu ispatsız ifade ediyoruz; bkz. [@chevallier2007], denklem (113) ve (114). Formül, integral alma doğrusu $\sigma$'nın $\{-is : s \ge 1\}$ dal kesiminin çevresine kaydırılarak $\frac{1}{\tau_+}$'dan elde edilir. Paketin `J` fonksiyonu onu sıradaki tablo ve @fig:whop-milne için kullanır.

::: figure fig:whop-milne {fig=n24-whop-milne width=0.85}
Milne denkleminin $J(x)$ çözümü ve $x + q$ doğrusu. Daha $x = 1$ derinliğinde birbirlerine yakındırlar. Doğru, yıldızın 0.7104 ortalama serbest yol dışında, $x = -q$'da 0'dır. Kenarda $J(0) = \frac{1}{\sqrt3}$, $q$'dan biraz küçüktür.
:::

::: example ex:whop-atmosphere (Gri bir atmosferin sıcaklığı)
Soğurma dalga boyuna bağlı değilse bir atmosfere *gri* denir. Işınım dengesinde bir katmanın yaydığı ışık $J(x)$ ile orantılıdır. Her katman, kendi $T$ sıcaklığındaki bir kara cisim gibi yayıyorsa bu ışık $T^4$ ile orantılıdır. Hopf yasası şudur [@chevallier2007]:
$$ T(x)^4 = \tfrac34 \, T_{\mathrm{eff}}^4 \, J(x) = \tfrac34 \, T_{\mathrm{eff}}^4 \, \big( x + q(x) \big) , \qquad q(x) = J(x) - x . $$
Burada $T_{\mathrm{eff}}$, aynı toplam ışığı gönderen kara cismin sıcaklığıdır.

| $x$ | 0 | 0.1 | 0.5 | 1 | 2 | 3 | 5 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $J(x)$ | 0.5774 | 0.7279 | 1.1803 | 1.6985 | 2.7079 | 3.7098 | 5.7104 |
| $q(x)$ | 0.5774 | 0.6279 | 0.6803 | 0.6985 | 0.7079 | 0.7098 | 0.7104 |
| $T / T_{\mathrm{eff}}$ | 0.8112 | 0.8596 | 0.9700 | 1.0624 | 1.1938 | 1.2915 | 1.4386 |

Kenarda $T = \big( \frac{\sqrt3}{4} \big)^{1/4} T_{\mathrm{eff}} = 0.8112 \, T_{\mathrm{eff}}$'dir. Sıcaklık, $J(x) = \frac43$ olan yerde, $x = 0.6454$ derinliğinde $T_{\mathrm{eff}}$'dir. Eddington'ın yaptığı gibi $q(x)$ yerine $\frac23$ sabiti konursa bu derinlik $\frac23$'tür ve kenarın sıcaklığı $2^{-1/4} \, T_{\mathrm{eff}} = 0.8409 \, T_{\mathrm{eff}}$'dir. Gerçek yıldızlar gri değildir ve bu yasa yalnızca bir ilk yaklaşımdır [@rutten2003].
:::

::: check chk:whop-milne
1. $J = 1$ neden @eq:whop-milne denkleminin bir çözümü değildir? $J = 1$ için $x = 0$'da sağ taraf nedir?
2. $0 < \varepsilon < \delta$ ise @thm:whop-milne içindeki madde 2'nin $|u(x)| \le c \, e^{\varepsilon x}$ olan çözümler için de geçerli olduğunu gösterin. Adım 1 ve 3'te ne değişir?
3. Çekirdek yerine $\frac12 e^{-|x|}$ koyun. Bu durumda $\sigma_1$, $\tau_+$, $\gamma$, $J$ ve $q$'yu bulun.
:::
