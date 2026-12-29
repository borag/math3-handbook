---
title: Bir doğru üzerinde ters çevirme
source: content/N23-special-functions-asymptotics-approximation/10-laplace-transform/04-lopc-inversion.md
source_hash: "863722ee"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Fourier integralinden düzlemdeki bir doğruya

Düşey bir $s = c + iy$ doğrusu üzerinde dönüşüm bir Fourier integralidir:
$$ F(c + iy) = \int_0^\infty \big( e^{-ct} f(t) \big) e^{-iyt} \, dt . $$ {#eq:lopc-on-a-line}
Demek ki Fourier dönüşümünün ters çevrilmesi $e^{-ct} f(t)$'yi, sonra da $f(t)$'yi geri verir. $s$ değişkeninde sonuç, $\operatorname{Re} s = c$ doğrusu üzerinde bir integraldir. $f$'yi $t < 0$ için $f(t) = 0$ ile genişletiriz.

::: theorem thm:lopc-bromwich (Ters çevirme integrali) {lean="none: Mathlib has the inversion of the Mellin transform for an integrable transform, and no form for functions of bounded variation"}
$f$, $[0, \infty)$ üzerinde yerel integrallenebilir olsun, $c \in \mathbb{R}$ için $\int_0^\infty |f(t)| \, e^{-ct} \, dt < \infty$ olsun ve $t < 0$ için $f(t) = 0$ koyalım. $t \in \mathbb{R}$ olsun ve $f$, bir $a > 0$ için $[t - a, t + a]$ aralığında [[bounded-variation|sınırlı değişimli]] olsun. O zaman
$$ \lim_{T \to \infty} \frac{1}{2\pi i} \int_{c - iT}^{c + iT} e^{st} F(s) \, ds = \frac{f(t+) + f(t-)}{2} . $$ {#eq:lopc-bromwich}
:::

Soldaki limit **Bromwich integrali** (Bromwich integral) adını taşır. $t < 0$ için 0'dır ve $f$, bir $[0, a]$ aralığında sınırlı değişimliyse $t = 0$ için $\frac12 f(0+)$'dır. Doğru mutlak yakınsaklık yarı düzleminde bulunmalıdır ve böyle bütün doğrular aynı limiti verir.

İspat, $[c - iT, c + iT]$ üzerindeki integrali $\frac{\sin Tv}{\pi v}$ çekirdeğiyle $f$'nin bir ortalaması olarak yazar. $v = 0$'dan uzaktaki kısım [[riemann-lebesgue-lemma]] gereğince 0'a yakınsar. $v = 0$'ın yakınında sınırlı değişim gerekir.

::: proof
*Çekirdek.* $g(u) = e^{-cu} f(u)$ olsun, dolayısıyla $g \in L^1(\mathbb{R})$ ve $(-\infty, 0)$ üzerinde $g = 0$'dır. $e^{(c + iy)(t - u)} f(u)$ fonksiyonu $|y| \le T$ ve $u \ge 0$ üzerinde integrallenebilirdir. Demek ki integrasyon sırasını değiştirebiliriz (@thm:fub-fubini). $I_T(t)$, @eq:lopc-bromwich içindeki limitin altındaki ifade olsun. O zaman
$$ I_T(t) = \frac{e^{ct}}{2\pi} \int_{\mathbb{R}} g(u) \int_{-T}^{T} e^{iy(t - u)} \, dy \, du = \frac{e^{ct}}{\pi} \int_{\mathbb{R}} g(t + v) \, \frac{\sin Tv}{v} \, dv . $$ {#eq:lopc-kernel}
$v = 0$ için oran $T$ demektir. Şunu öne sürüyoruz:
$$ \frac1\pi \int_0^\infty g(t + v) \, \frac{\sin Tv}{v} \, dv \to \frac12 g(t+) \qquad (T \to \infty) . $$ {#eq:lopc-half-line}
$g(t - v)$ fonksiyonu için aynı iddia integralin öteki yarısını verir. Birlikte $e^{ct} \cdot \frac12 (g(t+) + g(t-))$ verirler ve bu, @eq:lopc-bromwich eşitliğidir.

*0'dan uzakta.* Her $\eta > 0$ için $\frac{g(t + v)}{v}$ fonksiyonu $v \ge \eta$ üzerinde integrallenebilirdir. $\sin Tv$ ile çarpımının integrali, Fourier dönüşümünün $\pm \frac{T}{2\pi}$'deki iki değerinin doğrusal bir birleşimidir. @thm:ftr-riemann-lebesgue gereğince 0'a yakınsar. Demek ki her $\eta > 0$ için yalnızca $0 < v < \eta$ önemlidir.

*Monoton bir fonksiyona indirgeme.* $[t, t + a]$ üzerinde $g$ fonksiyonu sınırlı değişimlidir, çünkü $f$ öyledir ve $e^{-cu}$ pürüzsüzdür, sınırlı değişimli iki fonksiyonun çarpımı da sınırlı değişimlidir (@exr:bv-algebra). Jordan ayrışımı (@thm:bv-jordan) gereğince $g(t + v)$'nin $[0, a]$ üzerindeki gerçek kısmı ve sanal kısmı, artan iki fonksiyonun farklarıdır. Demek ki @eq:lopc-half-line iddiasını, $g(t + v)$ yerine $[0, a]$ üzerinde artan gerçek bir $h$ fonksiyonu için, integral $[0, a]$ üzerinde olmak üzere, ispatlamak yeter. $h$'yi 0 noktasında değiştirmek hiçbir integrali değiştirmez, dolayısıyla $h(0) = h(0+)$ varsayabiliriz.

*0'ın yakınında.* $B$, $x \ge 0$ üzerinden $\sup \big| \int_0^x \frac{\sin w}{w} \, dw \big|$ olsun. $x \to \infty$ iken integral yakınsadığından sonludur. $x = 0$ ile @prop:ftr-dirichlet-integral gereğince limit $\frac\pi2$'dir. $k$ artan, $k(0) = 0$ ve $v \to 0$ iken $k(v) \to 0$ olmak üzere $h = h(0) + k$ yazarız. Önce
$$ \frac{h(0)}{\pi} \int_0^a \frac{\sin Tv}{v} \, dv = \frac{h(0)}{\pi} \int_0^{Ta} \frac{\sin w}{w} \, dw \to \frac{h(0)}{2} . $$
$\varepsilon > 0$ olsun ve $k(\eta) \le \varepsilon$ olan bir $\eta \in (0, a]$ alalım. İkinci ortalama değer teoremi (@prop:bv-second-mean-value) gereğince şu eşitliği sağlayan bir $\xi \in [0, \eta]$ vardır:
$$ \int_0^\eta k(v) \, \frac{\sin Tv}{v} \, dv = k(\eta) \int_\xi^\eta \frac{\sin Tv}{v} \, dv = k(\eta) \int_{T\xi}^{T\eta} \frac{\sin w}{w} \, dw . $$
Modülü her $T$ için en çok $2B\varepsilon$'dur. $k(v) \frac{\sin Tv}{v}$'nin $[\eta, a]$ üzerindeki integrali, ikinci adım gereğince, $T \to \infty$ iken 0'a yakınsar. Demek ki $\big| \int_0^a k(v) \frac{\sin Tv}{v} \, dv \big|$'nin üst limiti her $\varepsilon > 0$ için en çok $2B\varepsilon$'dur. Bu, @eq:lopc-half-line iddiasını ispatlar.
:::

Sınırlı değişim varsayımı yereldir, $f$'nin büyüklüğü üzerine olan varsayım ise bütün yarı doğru içindir. $F$ doğru üzerinde mutlak integrallenebilirse hiçbir yerel varsayım gerekmez. Fourier ters çevirmesi ($y = 2\pi\xi$ ile @thm:ftr-inversion) gereğince
$$ f(t) = \frac{1}{2\pi i} \int_{c - i\infty}^{c + i\infty} e^{st} F(s) \, ds $$ {#eq:lopc-absolute-inversion}
eşitliği hemen hemen her $t$ için ve $f$'nin sürekli olduğu her $t$'de geçerlidir.

## Bir sıçramada

Teorem bir sıçramada ortalama değeri verir. Sonlu bir $T$ ile integraller bir sıçramanın yakınında nasıl davranır? $t \ge 0$ için $f(t) = e^{-t}$ ve $c = 0$ alalım. O zaman $F(s) = \frac{1}{s + 1}$ ve
$$ I_T(t) = \frac{1}{2\pi} \int_{-T}^T \frac{e^{iyt}}{1 + iy} \, dy = \frac1\pi \int_0^T \frac{\cos yt + y \sin yt}{1 + y^2} \, dy . $$ {#eq:lopc-gibbs-integral}
Sabit bir $x$ ile, sıçramadan $t = \frac xT$ uzaklığına bakarız. İntegralin birinci kısmında $\cos \frac{yx}{T} \to 1$'dir ve baskın yakınsaklık gereğince bu kısım $\frac1\pi \cdot \frac\pi2 = \frac12$'ye yakınsar. İkinci kısımda $y = Tw$ koyarız. $\frac1\pi \int_0^1 \frac{T^2 w}{1 + T^2 w^2} \sin xw \, dw$ olur. İntegrand mutlak değerce en çok $\frac{|\sin xw|}{w}$'dir, dolayısıyla yine limit alabiliriz:
$$ I_T\Big( \frac xT \Big) \to \frac12 + \frac1\pi \int_0^x \frac{\sin w}{w} \, dw \qquad (T \to \infty) . $$ {#eq:lopc-gibbs}
Sağ taraf en büyük değerini $x = \pi$'de alır ve orada yedi basamağa kadar $1.0894899$'dur. Sıçramanın yüksekliği 1'dir. Demek ki integral, $\frac\pi T$ uzaklığında, sıçramanın yaklaşık %9'u kadar fazla yükselir ve bu, $T$ ile iyileşmez. Bu, Fourier serilerinin Gibbs olayıdır (@thm:fejr-gibbs) ve sayı aynıdır. @fig:lopc-gibbs onu gösteriyor.

::: figure fig:lopc-gibbs {fig=n23-lopc-gibbs width=0.95}
$T = 10$, $20$ ve $80$ için @eq:lopc-gibbs-integral içindeki $I_T(t)$ integrali ve $t < 0$ için 0, $t \ge 0$ için $e^{-t}$ olan $f$ fonksiyonu (gri). Bütün eğrilerin $t = 0$'daki değeri $\frac12$'ye yakındır. $T$ büyüdükçe en yüksek noktalar sıçramaya yaklaşır. Yükseklikleri 1'e değil, kesikli doğru olan $1.0895$'e yakınsar.
:::

## Rezidüler

$F$'nin doğrunun soluna bir devamı varsa yolu orada kapatabiliriz. $t > 0$ için $e^{st}$ çarpanı sol yarı düzlemde küçüktür.

::: proposition prop:lopc-residues (Rezidülerle ters çevirme) {lean="none: Mathlib has no residue theorem for this contour"}
$f$, $c$ ve $t$, @thm:lopc-bromwich teoremindeki gibi olsun ve $t > 0$ olsun. $F$'nin, $\operatorname{Re} s \le c$ yarı düzlemini içeren açık bir kümeye, yine $F$ diyeceğimiz meromorf bir devamı olsun. Öyle $R_k \to \infty$ yarıçaplarının bulunduğunu varsayalım ki $F$'nin $C_k = \{ s : |s - c| = R_k , \ \operatorname{Re} s \le c \}$ yarım çemberi üzerinde kutbu yoktur ve
$$ \max_{s \in C_k} |F(s)| \to 0 \qquad (k \to \infty) . $$
O zaman
$$ \frac{f(t+) + f(t-)}{2} = \lim_{k \to \infty} \sum_{|a - c| < R_k} \operatorname{Res}\big( e^{st} F(s) , a \big) , $$ {#eq:lopc-residues}
burada $a$, $F$'nin $\operatorname{Re} a < c$ olan kutuplarını dolaşır.
:::

::: proof
Dönüşüm $\operatorname{Re} s = c$ doğrusu üzerinde mutlak yakınsar, dolayısıyla $F$ orada sonludur ve kutbu yoktur. $c - iR_k$'den $c + iR_k$'ye giden doğru parçası ve $C_k$ yayı, pozitif yönlendirilmiş kapalı bir eğri oluşturur. İçeride sonlu sayıda kutup vardır. Rezidü teoremi (@thm:res-residue-theorem) gereğince
$$ \frac{1}{2\pi i} \int_{c - iR_k}^{c + iR_k} e^{st} F(s) \, ds + \frac{1}{2\pi i} \int_{C_k} e^{st} F(s) \, ds = \sum_{|a - c| < R_k} \operatorname{Res}\big( e^{st} F(s) , a \big) . $$
$C_k$ üzerinde $s = c + iz$ koyarız. O zaman $z$, $|z| = R_k$, $\operatorname{Im} z \ge 0$ yarım çemberini dolaşır ve $e^{st} = e^{ct} e^{itz}$'dir. [[jordan-lemma]] (@thm:res-jordan-lemma) gereğince
$$ \Big| \int_{C_k} e^{st} F(s) \, ds \Big| \le e^{ct} \, \frac\pi t \, \max_{C_k} |F| \to 0 . $$
Birinci integral @thm:lopc-bromwich gereğince @eq:lopc-residues eşitliğinin sol tarafına yakınsar.
:::

$\deg P < \deg Q$ olan rasyonel bir $F = \frac PQ$ fonksiyonu için sonsuza giden her yarıçap dizisi işe yarar. @fig:lopc-bromwich solda bir örnek gösteriyor. Orada
$$ f(t) = \operatorname{Res}_{s = -1} + 2 \operatorname{Re} \operatorname{Res}_{s = 2i} = -\frac{e^{-t}}{5} + \operatorname{Re} \frac{e^{2it}}{1 + 2i} = \frac{-e^{-t} + \cos 2t + 2 \sin 2t}{5} . $$
$a = \alpha + i\beta$'daki basit bir kutup, büyüklüğü $e^{\alpha t}$ ve frekansı $\beta$ olan bir terim verir. $m$ mertebeli bir kutup ayrıca derecesi en çok $m - 1$ olan bir polinom çarpanı verir. Demek ki büyük $t$ için $f(t)$'yi gerçek kısmı en büyük olan kutuplar belirler.

::: figure fig:lopc-bromwich {fig=n23-lopc-bromwich width=0.9}
Solda: $F(s) = \frac{s}{(s + 1)(s^2 + 4)}$ için $\operatorname{Re} s = c$ doğrusu ve $C_1$ ile $C_2$ yayları. Kutupları $-1$ ve $\pm 2i$'dir (çarpı işaretleri). Sağda: $J_0$'ın $\frac{1}{\sqrt{s^2 + 1}}$ dönüşümünün kutbu yoktur, ama $-i$'den $i$'ye bir kesimi vardır. Doğru, kesimin çevresindeki $\gamma$ ilmeğine taşınabilir.
:::

## Kutuplar yerine bir kesim

::: example ex:lopc-bessel-loop (Dönüşümünden $J_0$)
@ex:lopc-bessel örneğindeki gibi, $\operatorname{Re} s > 0$ için $F(s) = \frac{1}{\sqrt{s^2 + 1}}$ olsun. Sola devamı nedir? Esas kök ile
$$ r(s) = s \sqrt{1 + s^{-2}} $$
fonksiyonu $[-i, i]$ doğru parçasının dışında holomorftur, çünkü $1 + s^{-2} \in (-\infty, 0]$ ancak ve ancak $-1 \le s^2 < 0$ ise olur. $r(s)^2 = s^2 + 1$'i sağlar, $s > 0$ için pozitiftir ve tek fonksiyondur. Demek ki $\operatorname{Re} s > 0$ için $r(s) = \sqrt{s^2 + 1}$'dir ve $F = \frac1r$, $\mathbb{C} \setminus [-i, i]$ üzerinde holomorftur, $|s| \to \infty$ iken $s F(s) \to 1$'dir.

$t > 0$, $c > 0$ olsun ve $\gamma$, kesimin çevresinden pozitif yönde bir kez dolanan ve doğrunun solunda kalan bir ilmek olsun. Büyük $R$ için $c - iR$'den $c + iR$'ye giden, solda $|s - c| = R$ yayıyla kapatılan doğru parçası, kesimin dışında $\gamma$'ya deforme edilebilir. Yay limitte, yukarıdaki ispattaki gibi Jordan lemması gereğince, 0 verir. $J_0$ fonksiyonu pürüzsüzdür, dolayısıyla @thm:lopc-bromwich gereğince
$$ J_0(t) = \frac{1}{2\pi i} \oint_\gamma \frac{e^{st}}{r(s)} \, ds . $$ {#eq:lopc-bessel-loop}
Şimdi $\gamma$'yı kesime büzelim. Kesimin sağ yanında $-1 < y < 1$ için $r(iy) = \sqrt{1 - y^2}$'dir. Sol yanında $-\sqrt{1 - y^2}$'dir, çünkü $r$ tek fonksiyondur. İlmek sağda yukarı, solda aşağı gider, dolayısıyla iki yan aynı miktarı verir. $\pm i$'nin çevresindeki $\varepsilon$ yarıçaplı iki küçük çemberin katkısı $O(\sqrt\varepsilon)$'dur, çünkü orada $\varepsilon \le 1$ için $|r(s)| \ge \sqrt{\varepsilon}$'dur. Limitte
$$ J_0(t) = \frac1\pi \int_{-1}^1 \frac{e^{iyt}}{\sqrt{1 - y^2}} \, dy = \frac1\pi \int_0^\pi \cos(t \cos\theta) \, d\theta . $$ {#eq:lopc-bessel-integral}
Bu, Bölüm 9'un 0'ın çevresindeki bir çemberden bulduğu Bessel integralidir. Burada, dönüşümün kesiminin iki yanı arasındaki sıçramasıdır.
:::

::: check chk:lopc-inversion
1. $0 \le t < 1$ için $f(t) = 1$, $t \ge 1$ için $f(t) = 0$ ve $c = 1$ olsun. $t = -1$, $0$, $\frac12$ ve $1$'de @eq:lopc-bromwich içindeki limit nedir?
2. Dönüşümü $\frac{1}{s^2 (s + 1)}$ olan fonksiyonu bulmak için rezidüleri kullanın.
3. $t < 0$ için yolu neden sola kapatamayız? Sağa kapatırsak ne elde ederiz?
:::
