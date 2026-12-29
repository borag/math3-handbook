---
title: Çarpanlara ayırma
source: content/N24-integral-equations/09-wiener-hopf/03-whop-factorization.md
source_hash: "e5c1990b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bütün doğru üzerinde $\sigma$'ya böleriz. Bu, yarı doğru üzerinde ne verir? $u \in L^1(0, \infty)$, $W_\sigma u = g$'yi çözsün ve $u$ ile $g$'yi 0 ile genişletin. O zaman $u - k * u = g$ yalnızca $x > 0$ için geçerlidir. $x < 0$ için sol taraf, bilmediğimiz bir $f_-$ fonksiyonudur. Dönüşümler şunu sağlar:
$$ \sigma(\omega) \, \hat u(\omega) = \hat g(\omega) + \hat f_-(\omega) . $$ {#eq:whop-half-line-transform}
Bu, bilinmeyen iki fonksiyon için bir denklemdir. Ama $\hat u$ üst yarı düzlemde, $\hat f_-$ alt yarı düzlemde holomorftur. $\sigma = \sigma_- \sigma_+$ olduğunu, $\sigma_+$ ile $\frac{1}{\sigma_+}$'nın üst yarı düzleme, $\sigma_-$ ile $\frac{1}{\sigma_-}$'nin alt yarı düzleme ait olduğunu varsayın. O zaman
$$ \sigma_+ \hat u = \frac{\hat g}{\sigma_-} + \frac{\hat f_-}{\sigma_-} . $$
Sol taraf $(0, \infty)$ üzerindeki bir fonksiyonun, son terim ise $(-\infty, 0)$ üzerindeki bir fonksiyonun dönüşümüdür. Demek ki dönüşümü $\frac{\hat g}{\sigma_-}$ olan fonksiyonu $x = 0$'da ikiye ayırırız. $(0, \infty)$ üzerindeki parçanın dönüşümü $\sigma_+ \hat u$'dur ve bilinmeyen $f_-$ fonksiyonu ortadan kalkmıştır. Bu kısım çarpanları bulur.

## İki yarı düzlemin fonksiyonları

$\mathcal{W}_+$, $(-\infty, 0)$ üzerinde $f = 0$ olan bütün $\alpha + \hat f \in \mathcal{W}$'lerin kümesi, $\mathcal{W}_-$ ise $(0, \infty)$ üzerinde $f = 0$ olanların kümesi olsun. İkisi de $\mathcal{W}$'nin, birimi 1 olan kapalı alt cebirleridir, çünkü $(0, \infty)$ üzerindeki iki fonksiyonun evrişimi $(0, \infty)$ üzerinde bir fonksiyondur. İkisinde birden yalnızca sabitler vardır.

$\tau = \alpha + \hat f \in \mathcal{W}_+$ için $\int_0^\infty f(x) e^{i\omega x} \, dx$ integrali $\operatorname{Im} \omega \ge 0$ iken vardır. Bu, $f$'nin $z = -i\omega$'daki Laplace dönüşümüdür. @lem:volt-half-plane gereğince $\tau$ fonksiyonu $\operatorname{Im} \omega \ge 0$ için sürekli ve $\operatorname{Im} \omega > 0$ için holomorftur. $|\tau| \le \lVert \tau \rVert$'yu sağlar ve bu yarı düzlemde $|\omega| \to \infty$ iken $\tau(\omega) \to \alpha$'dır. Bir $\tau \in \mathcal{W}_-$ fonksiyonu $\operatorname{Im} \omega \le 0$ için aynı özellikleri taşır. Yarı düzlemdeki fonksiyon için aynı harfi kullanırız.

::: definition def:whop-factorization (Wiener-Hopf çarpanlara ayırması) {lean="none: rests on def:whop-operator"}
$k \in L^1(\mathbb{R})$ ile $\sigma = 1 - \hat k$ olsun. $\sigma$'nın bir **Wiener-Hopf çarpanlara ayırması** (Wiener-Hopf factorization) şöyle bir eşitliktir:
$$ \sigma(\omega) = \sigma_-(\omega) \, \sigma_+(\omega) \qquad (\omega \in \mathbb{R}) $$ {#eq:whop-factorization}
burada $\sigma_+, \frac{1}{\sigma_+} \in \mathcal{W}_+$ ve $\sigma_-, \frac{1}{\sigma_-} \in \mathcal{W}_-$'dir ve $\sigma_+$ ile $\sigma_-$'nin $\infty$'daki limiti 1'dir.
:::

Demek ki $\sigma_+$'nın $\operatorname{Im} \omega \ge 0$ olan, $\sigma_-$'nin ise $\operatorname{Im} \omega \le 0$ olan hiçbir sıfırı yoktur. İki çarpan rasyonelse $\sigma_+$'nın sıfırları ve kutupları *alt* yarı düzlemde, $\sigma_-$'ninkiler *üst* yarı düzlemdedir (@fig:whop-planes).

$\lambda = \frac38$ için çarpanları sembolden okuruz:
$$ \sigma(\omega) = \frac{\omega^2 + \frac14}{\omega^2 + 1} = \frac{\omega - \frac i2}{\omega - i} \cdot \frac{\omega + \frac i2}{\omega + i} = \sigma_-(\omega) \, \sigma_+(\omega) . $$ {#eq:whop-opening-factors}
@eq:whop-two-transforms gereğince $\sigma_+ = 1 - \frac{i/2}{\omega + i}$, 1 eksi $(0, \infty)$ üzerindeki $\frac12 e^{-x}$'in dönüşümüdür. Ayrıca $\frac{1}{\sigma_+} = 1 + \frac{i/2}{\omega + i/2}$, 1 artı $\frac12 e^{-x/2}$'nin dönüşümüdür.

::: figure fig:whop-planes {fig=n24-whop-planes width=0.95}
İki sembolün sıfırları (yuvarlaklar) ve kutupları (çarpılar). $\sigma_+$ çarpanı alt yarı düzlemdekileri, $\sigma_-$ üst yarı düzlemdekileri alır. Solda: $k(x) = \frac38 e^{-|x|}$ için @eq:whop-opening-factors sembolü. Sağda: @ex:whop-cosine içindeki $k(x) = \frac34 e^{-|x|} \cos x$ için sembol.
:::

::: proposition prop:whop-unique-factors (Çarpanların tekliği) {lean="none: rests on def:whop-factorization"}
$\sigma = \sigma_- \sigma_+$ bir Wiener-Hopf çarpanlara ayırması olsun. $\tau_+$, $\operatorname{Im} \omega \ge 0$ için sürekli ve sıfırsız, $\operatorname{Im} \omega > 0$ için holomorf ve $|\omega| \to \infty$ iken limiti 1 olan bir fonksiyon olsun. $\tau_-$, $\operatorname{Im} \omega \le 0$ ve $\operatorname{Im} \omega < 0$ için aynı özellikleri taşısın. $\mathbb{R}$ üzerinde $\sigma = \tau_- \tau_+$ ise $\tau_+ = \sigma_+$ ve $\tau_- = \sigma_-$'dir. Özel olarak $\sigma$'nın en çok bir Wiener-Hopf çarpanlara ayırması vardır.
:::

::: proof
Gerçek $\omega$ için $\frac{\tau_+}{\sigma_+} = \frac{\sigma_-}{\tau_-}$'dir. $F$, $\operatorname{Im} \omega \ge 0$ için sol taraf, $\operatorname{Im} \omega \le 0$ için sağ taraf olsun. O zaman $F$, $\mathbb{C}$ üzerinde sürekli, gerçek doğrunun dışında holomorftur ve $|\omega| \to \infty$ iken $F(\omega) \to 1$'dir.

$F$'nin tam fonksiyon olduğunu gösteriyoruz. Morera teoremi (@thm:cif-morera) gereğince her $T$ üçgeninin sınırı üzerindeki integralin 0 olması yeter. Gerçek doğru $T$'yi en çok iki dışbükey çokgene böler. $Q$ üstteki olsun. $\varepsilon > 0$ için $F$'nin $Q + i\varepsilon$'un sınırı üzerindeki integrali Cauchy teoremi gereğince 0'dır. $\varepsilon \to 0$ iken bu, $Q$'nun sınırı üzerindeki integrale yakınsar, çünkü $F$ kompakt kümeler üzerinde düzgün süreklidir. Alttaki çokgen için de durum benzerdir.

Demek ki $F$ sınırlı bir tam fonksiyondur ve Liouville teoremi (@thm:cif-liouville) gereğince sabittir. Bu sabit, 1 limitidir.
:::

Önerme $\tau_+$ ve $\tau_-$'den, tanımın istediğinden daha azını ister. Demek ki çarpanları herhangi bir yöntemle bulabiliriz. Bu özellikleri taşıyorlarsa doğru çarpanlardır.

::: corollary cor:whop-even (Çift çekirdekler) {lean="none: rests on prop:whop-unique-factors"}
$k$ çift bir fonksiyon olsun ve $\sigma$'nın bir Wiener-Hopf çarpanlara ayırması olsun. O zaman $\sigma_-(\omega) = \sigma_+(-\omega)$ ve $\sigma_+(0)^2 = \sigma(0)$'dır. $k$ ayrıca gerçek değerliyse $\sigma_+(0) = \sqrt{\sigma(0)} > 0$'dır.
:::

::: proof
$\sigma(-\omega) = \sigma(\omega)$ olduğundan $\tau_+(\omega) = \sigma_-(-\omega)$ ve $\tau_-(\omega) = \sigma_+(-\omega)$ fonksiyonları başka bir çarpanlara ayırma verir. Teklik gereğince bunlar $\sigma_+$ ve $\sigma_-$'dir. $k$ gerçek değerliyse gerçek $\omega$ için $\sigma(\omega)$ gerçektir. $\sigma_-(\bar\omega)$ ve $\sigma_+(\bar\omega)$'nın karmaşık eşlenikleri yine çarpandır. Demek ki $\sigma_-(\omega) = \overline{\sigma_+(\bar\omega)}$'dır ve birinci sonuçla birlikte $\sigma_+(-\omega) = \overline{\sigma_+(\bar\omega)}$'dır. $\eta \ge 0$ ile $\omega = -i\eta$ için bu, $\sigma_+(i\eta)$'nın gerçek olduğunu söyler. Hiçbir zaman 0 değildir ve $\eta \to \infty$ iken 1'e yakınsar, dolayısıyla pozitiftir.
:::

## Dolanım sayısı

Çarpanlara ayırma her zaman var değildir. $k$ çekirdeğinin sembolü, üst yarı düzlemde bir sıfırı ve alt yarı düzlemde bir kutbu olan $\frac{\omega - i}{\omega + i}$ olabilir. Ne bir $\sigma_+$ çarpanı ne de bir $\sigma_-$ çarpanı sıfırı alıp kutbu bırakabilir. Bu fonksiyona sık sık ihtiyacımız olduğundan ona bir harf veririz:
$$ t(\omega) = \frac{\omega - i}{\omega + i} , \qquad \omega = i \, \frac{1 + t}{1 - t} . $$ {#eq:whop-cayley}
Bu dönüşüm üst yarı düzlemi $|t| < 1$ diskinin üzerine, alt yarı düzlemi çemberin, $\infty$ noktasını da içeren dışının üzerine, gerçek doğruyu ise 1 noktası çıkarılmış birim çemberin üzerine gönderir. $t = e^{i\theta}$ için $\omega = -\cot \frac\theta2$'dir. Demek ki $\omega$, $-\infty$'dan $\infty$'a giderken $t$ noktası çemberi pozitif yönde bir kez, 1'den 1'e dolanır.

$\sigma = 1 - \hat k$'nin $\mathbb{R}$ üzerinde sıfırı olmasın. $G(1) = 1$ ile $G(t) = \sigma(\omega)$ fonksiyonu birim çember üzerinde sürekli ve sıfırsızdır. @def:rhpr-index anlamındaki indeksi bir tam sayıdır.

::: definition def:whop-index (Sembolün dolanım sayısı) {lean="none: rests on def:rhpr-index"}
$\kappa = \operatorname{wind} G$ tam sayısına $\sigma$ sembolünün *dolanım sayısı* denir. Bu sayı, $\omega$, $-\infty$'dan $\infty$'a giderken, kapalı $\sigma(\omega)$ eğrisinin 1 noktasından 1 noktasına dönerken 0'ın çevresini kaç kez dolandığını söyler.
:::

@prop:rhpr-index önermesinden üç olgu gerekir. Bir çarpımın dolanım sayısı, dolanım sayılarının toplamıdır. Her $\omega$ için ve ayrıca $\infty$'da $|\tau(\omega) - \sigma(\omega)| < |\sigma(\omega)|$ ise $\tau$ ile $\sigma$'nın dolanım sayıları aynıdır. Rasyonel bir $\sigma$ için $\kappa$, üst yarı düzlemdeki sıfırların sayısı eksi oradaki kutupların sayısıdır. Demek ki $t(\omega)$ fonksiyonunun dolanım sayısı 1, $t^n$'ninki $n$'dir. @fig:whop-symbols dört sembol gösterir.

::: figure fig:whop-symbols {fig=n24-whop-symbols width=0.95}
Dört kapalı $\sigma(\mathbb{R})$ eğrisi. Her biri 1 noktasında başlar ve biter. Oklar artan $\omega$ için yönü gösterir, küçük çarpı 0 noktasıdır. Soldan sağa: $\kappa = 0$ ile $\frac{\omega + i/2}{\omega + i}$, $\kappa = 1$ ile $\frac{\omega - i}{\omega + i}$, $\kappa = -1$ ile $\frac{\omega + 2i}{\omega - i}$ ve $\kappa = 2$ ile $\frac17 (5t^2 + 2t)$.
:::

## Çarpanlara ayırma teoremi

$\kappa = 0$ olan rasyonel bir sembol, sıfırları ve kutupları gruplanarak çarpanlara ayrılır. Genel sembol için rasyonel olanlarla bir yaklaşım gerekir.

::: lemma lem:whop-approximation (Rasyonel dönüşümler) {lean="none: rests on eq:whop-transform"}
$f \in L^1(\mathbb{R})$ ve $\varepsilon > 0$ için, $\hat f_1$ rasyonel bir fonksiyon olacak biçimde, $\lVert f - f_1 \rVert_1 < \varepsilon$ olan bir $f_1 \in L^1(\mathbb{R})$ fonksiyonu vardır. Bu fonksiyon, $n = 1, 2, \dots$ ile, $(0, \infty)$ üzerindeki $c \, e^{-nx}$ ve $(-\infty, 0)$ üzerindeki $c \, e^{nx}$ fonksiyonlarının sonlu bir toplamı olarak seçilebilir.
:::

::: proof
Bunu $(0, \infty)$ üzerinde yapmak yeter. Kompakt destekli sürekli fonksiyonlar yoğundur (@thm:lsp-dense), dolayısıyla $f$'nin $[0, \infty)$ üzerinde sürekli ve büyük $x$ için 0 olduğunu varsayabiliriz. $0 < s \le 1$ için $F(s) = \frac1s f(-\log s)$ ve $F(0) = 0$ koyun. O zaman $F$, $[0, 1]$ üzerinde süreklidir ve $f(x) = e^{-x} F(e^{-x})$'tir. @thm:sw-weierstrass gereğince $[0, 1]$ üzerinde $|F - P| < \varepsilon$ olan bir $P$ polinomu vardır. $f_1(x) = e^{-x} P(e^{-x})$ fonksiyonu $|f(x) - f_1(x)| < \varepsilon e^{-x}$'i sağlar, dolayısıyla $\lVert f - f_1 \rVert_1 < \varepsilon$'dur. Bu fonksiyon, $n \ge 1$ ile $c \, e^{-nx}$ terimlerinin bir toplamıdır ve @eq:whop-two-transforms gereğince dönüşümü rasyoneldir.
:::

::: theorem thm:whop-factorization (Wiener-Hopf çarpanlara ayırması) {lean="none: rests on def:whop-factorization"}
$k \in L^1(\mathbb{R})$ ile $\sigma = 1 - \hat k$'nin $\mathbb{R}$ üzerinde sıfırı olmasın ve $\kappa$ onun dolanım sayısı olsun.

1. $\sigma$'nın ancak ve ancak $\kappa = 0$ ise bir Wiener-Hopf çarpanlara ayırması vardır.
2. Her $\kappa$ için, @def:whop-factorization içindeki gibi olan ve aşağıdaki eşitliği sağlayan $\sigma_-$ ve $\sigma_+$ fonksiyonları vardır ve bunlar tek türlü belirlidir:
$$ \sigma(\omega) = \sigma_-(\omega) \left( \frac{\omega - i}{\omega + i} \right)^{\!\kappa} \sigma_+(\omega) . $$ {#eq:whop-general-factorization}
:::

::: proof
$\kappa = 0$ için plan şudur: rasyonel bir $r$ fonksiyonu ve küçük bir $s$ ile $\sigma = r(1 + s)$ yazarız. $1 + s$'nin logaritması bir seridir ve $x = 0$'da ikiye ayrılır. $r$'nin çarpanları sıfırlarından ve kutuplarından okunur ve $\kappa = 0$ sayıların uymasını sağlar.

*Adım 1: rasyonel fonksiyon.* @thm:whop-wiener gereğince $\frac1\sigma \in \mathcal{W}$'dir. $M = \big\lVert \frac1\sigma \big\rVert$ olsun. @lem:whop-approximation gereğince, dönüşümü rasyonel olan ve $\lVert k - k_1 \rVert_1 \le \frac{1}{3M}$ olan bir $k_1$ vardır. $r = 1 - \hat k_1$ ve $q = \frac{\sigma - r}{\sigma}$ olsun. O zaman $q \in \mathcal{W}$ ve $\lVert q \rVert \le M \cdot \frac{1}{3M} = \frac13$'tür. $r = \sigma(1 - q)$ ve $|q(\omega)| \le \frac13$ olduğundan $r$ fonksiyonunun $\mathbb{R}$ üzerinde sıfırı yoktur. $\frac{1}{1 - q} = 1 + q + q^2 + \cdots$ serisi $\mathcal{W}$'de yakınsar. Demek ki
$$ \sigma = r (1 + s) , \qquad s = q + q^2 + \cdots , \qquad \lVert s \rVert \le \tfrac13 + \tfrac19 + \cdots = \tfrac12 . $$
$1 + s$'nin değerleri, merkezi 1 ve yarıçapı $\frac12$ olan disktedir, dolayısıyla $1 + s$'nin dolanım sayısı 0'dır. Buradan $r$'nin dolanım sayısı $\kappa$'dır. $\sigma$, $r$ ve $1 + s$'nin hepsinin $\infty$'daki limiti 1'dir.

*Adım 2: $1 + s$'nin çarpanları.* Şu seri
$$ \ell = s - \tfrac12 s^2 + \tfrac13 s^3 - \cdots $$
$\mathcal{W}$'de yakınsar ve her $\omega$ için $e^{\ell(\omega)} = 1 + s(\omega)$'dır. $\infty$'daki limiti 0'dır. Demek ki $f \in L^1(\mathbb{R})$ ile $\ell = \hat f$'dir. $f_+$, $(0, \infty)$ üzerinde $f$, başka yerlerde 0 olsun ve $f_- = f - f_+$ olsun. $\hat f_+$'nın üstel serisi kapalı $\mathcal{W}_+$ cebirinde yakınsar, dolayısıyla $e^{\hat f_+}$ ve tersi $e^{-\hat f_+}$, $\mathcal{W}_+$'dadır. Limitleri 1'dir. Aynı biçimde $e^{\hat f_-}$ ve tersi $\mathcal{W}_-$'dedir. Demek ki $1 + s = e^{\hat f_-} e^{\hat f_+}$ bir çarpanlara ayırmadır.

*Adım 3: $\kappa = 0$ için $r$'nin çarpanları.* $r$ rasyonel fonksiyonunun limiti 1'dir, dolayısıyla, katları sayılarak, kutupları kadar sıfırı vardır. Bunların hiçbiri gerçek değildir. Üst yarı düzlemde sıfırların sayısı eksi kutupların sayısı $\kappa = 0$'dır. Demek ki sayılar üst yarı düzlemde, o zaman alt yarı düzlemde de eşittir. Alt yarı düzlemdeki her $a$ sıfırını alt yarı düzlemdeki bir $b$ kutbuyla eşleyin ve $r_+$ şu kesirlerin çarpımı olsun:
$$ \frac{\omega - a}{\omega - b} = 1 + \frac{b - a}{\omega - b} . $$
@eq:whop-two-transforms gereğince her kesir $\mathcal{W}_+$'dadır, tersi de öyledir, çünkü $a$ ile $b$'nin rolleri aynıdır. Üst yarı düzlemdeki çiftler, $r_-, \frac{1}{r_-} \in \mathcal{W}_-$ olan $r_-$'yi verir. O zaman $r = r_- r_+$'dır ve
$$ \sigma_- = r_- \, e^{\hat f_-} , \qquad \sigma_+ = r_+ \, e^{\hat f_+} $$
$\sigma$'nın bir Wiener-Hopf çarpanlara ayırmasını verir.

*Adım 4: başka $\kappa$ değerleri.* $t^{-\kappa} \sigma$ fonksiyonu $\mathcal{W}$'dedir, limiti 1'dir, sıfırı yoktur ve dolanım sayısı 0'dır. Onun çarpanlara ayrılması @eq:whop-general-factorization eşitliğidir. Çarpanlar @prop:whop-unique-factors gereğince tek türlü belirlidir.

*Adım 5: madde 1'deki karşıt.* $\sigma = \sigma_- \sigma_+$ bir çarpanlara ayırma olsun. $\sigma_+$, $t$'nin bir fonksiyonu olarak, kapalı $|t| \le 1$ diskinde sürekli ve sıfırsızdır. Ona $G_+(t)$ deyin. $0 \le \varrho \le 1$ ile $G_+(\varrho t)$ fonksiyonları $G_+$'yı bir sabite bağlar, dolayısıyla @prop:rhpr-index içindeki madde 3 gereğince $\operatorname{wind} G_+ = 0$'dır. $\sigma_-$ için aynısını $G_-(t/\varrho)$ fonksiyonları yapar. Demek ki $\kappa = 0$'dır.
:::

## Logaritma ve ayrışım

İspat, logaritmayı yalnızca küçük $1 + s$ parçası için kullanır. Bir hesap için bütün sembolün logaritmasını alırız.

::: example ex:whop-split (λ = 3/8 için ayrışım)
$\log \frac{\omega^2 + 1/4}{\omega^2 + 1} = -\int_{1/2}^1 \frac{2a}{\omega^2 + a^2} \, da$ olduğundan $\log \sigma$ fonksiyonu şunun dönüşümüdür:
$$ \ell(x) = -\int_{1/2}^1 e^{-a|x|} \, da = \frac{e^{-|x|} - e^{-|x|/2}}{|x|} , \qquad \ell(0) = -\tfrac12 . $$
$\ell$'nin $(0, \infty)$ üzerindeki parçasının dönüşümü $-\int_{1/2}^1 \frac{i}{\omega + ia} \, da = \log \frac{\omega + i/2}{\omega + i}$'dir. Bu $\log \sigma_+$'dır (@fig:whop-split).
:::

::: figure fig:whop-split {fig=n24-whop-split width=0.95}
@ex:whop-split içindeki, $\hat\ell = \log \sigma$ olan $\ell$ fonksiyonu, $x = 0$'da kesilmiş olarak. Sağdaki parçanın dönüşümü $\log \sigma_+$, soldakinin dönüşümü $\log \sigma_-$'dir.
:::

Birim çember üzerinde bu ayrışım bir Fourier serisinin ayrışımıdır ve onu hızlı Fourier dönüşümü yapar. $\kappa$, $\sigma$'nın dolanım sayısı ve $G(t) = \sigma(\omega)$ olsun. @prop:rhpr-index içindeki madde 5 gereğince çember üzerinde sürekli bir $h$ fonksiyonuyla $t^{-\kappa} G(t) = e^{h(t)}$'dir ve $h(1) = 0$ seçeriz. $c_n$, $h$'nin Fourier katsayıları olsun ve $\sum |c_n| < \infty$ olduğunu varsayın. Bu, örneğin $G$ sürekli türevlenebilirse geçerlidir. O zaman
$$ \sigma_+ = \exp \Big( \sum_{n \ge 1} c_n (t^n - 1) \Big) , \qquad \sigma_- = \exp \Big( \sum_{n \le -1} c_n (t^n - 1) \Big) . $$ {#eq:whop-fourier-factors}
Gerçekten, iki üssün toplamı $h(t) - h(1) = h(t)$'dir. Birinci seri $|t| \le 1$ için düzgün yakınsar ve içeride holomorftur, ikincisi ise aynısını $|t| \ge 1$ için yapar. İkisi de $t = 1$'de, yani $\omega = \infty$'da 0'dır. Demek ki @prop:whop-unique-factors uygulanabilir.

::: algorithm alg:whop-factors (Hızlı Fourier dönüşümüyle çarpanlar)
Girdi: bir fonksiyon olarak $\sigma$ sembolü, çember üzerindeki noktaların 2'nin bir kuvveti olan $n$ sayısı ve $\operatorname{Im} \omega \ge 0$ olan bir $\omega$ noktası. Çıktı: $\kappa$ ve $\sigma_+(\omega)$. `examples/N24/wienerhopf` paketinin `Factor` fonksiyonu $G$'yi $n$ noktada alır. @alg:rhpr-canonical içindeki program $\kappa$'yı ve $h$'nin `f.x.C` katsayılarını bulur. Sonra `Plus` metodu @eq:whop-fourier-factors içindeki birinci seriyi toplar.

```go file=examples/N24/wienerhopf/wienerhopf.go region=plus
t := (w - 1i) / (w + 1i)
return cmplx.Exp(rhp.Plus(f.x.C, t) - rhp.Plus(f.x.C, 1))
```
:::

$\lambda = \frac38$ için programı elle kontrol edebiliriz. @eq:whop-cayley eşitliğinden
$$ G(t) = \frac{(3 + t)(3t + 1)}{16 \, t} = \tfrac{9}{16} \big( 1 + \tfrac t3 \big) \big( 1 + \tfrac{1}{3t} \big) , \qquad c_n = c_{-n} = \frac{(-1)^{n+1}}{n \, 3^n} \quad (n \ge 1) . $$
Demek ki $\sigma_+ = \frac{1 + t/3}{1 + 1/3} = \frac{3 + t}{4}$'tür ve bu $\frac{\omega + i/2}{\omega + i}$'dir. Katsayılar hızla azalır, dolayısıyla az sayıda nokta yeter. $t$'nin bir fonksiyonu olarak $\omega = \infty$'da pürüzsüz olmayan bir sembol için daha çok nokta gerekir.

::: check chk:whop-factorization
1. $\sigma(\omega) = \frac{(\omega - 3i)(\omega + 2i)}{\omega^2 + 1}$'in $\kappa$'sını ve çarpanlarını bulun.
2. $\sigma(\omega) = \frac{\omega + 2i}{\omega - i}$ için $\kappa$'yı ve @eq:whop-general-factorization içindeki $\sigma_-$ ve $\sigma_+$ fonksiyonlarını bulun.
3. $(-\infty, 0)$ üzerinde $k = 0$ olsun, $\sigma$'nın $\mathbb{R}$ üzerinde sıfırı olmasın ve $\kappa = 0$ olsun. $\sigma_- = 1$ olduğunu gösterin.
:::
