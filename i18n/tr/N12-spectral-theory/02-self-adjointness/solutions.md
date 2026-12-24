---
title: "Çözümler"
source: content/N12-spectral-theory/02-self-adjointness/solutions.md
source_hash: "78cc2416"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:sadj-opening
1. Özdeğerler $k \in \mathbb{Z}$ olmak üzere $\pi + 2\pi k = (2k + 1)\pi$'dir. Mutlak değerce en küçük ikisi $\pi$ ve $-\pi$'dir.
2. $-i u' = \frac{1}{2} u$'nun çözümleri $c \, e^{ix/2}$'dir ve $u(0) = 0$, $c = 0$'ı zorunlu kılar, dolayısıyla $\frac{1}{2}$ bir özdeğer değildir. $\bar A_c - \frac{1}{2}$'nin görüntüsü $e^{ix/2}$'ye ortogonal olduğundan spektrumdadır.
:::

::: answer chk:sadj-adjoint
1. $A$, süreklilikle $\mathcal{H}$ üzerinde sınırlı bir $\bar A$ operatörüne genişler ve bunun grafiği $A$'nın grafiğinin kapanışıdır. $x \in D$ için $\langle y, A x \rangle = \langle \bar A^* y, x \rangle$ ve $D$ yoğun olduğundan $A^*$, $\mathcal{H}$'nin tamamında tanımlı, sınırlı $\bar A^*$ eşleniğidir.
2. @prop:sadj-sum-product önermesinin 3. maddesi gereğince $(\bar A_c - z)^* = \bar A_c^* - \bar z$'dir ve @ex:sadj-momentum-adjoint gereğince $\bar A_c^* = A_c^* = A_{\max}$'tır. Demek ki $\ker(\bar A_c - z)^* = \mathbb{C} e^{i \bar z x}$'tir ve @prop:sadj-kernel-range, $\bar A_c - z$'nin görüntüsünün $e^{i \bar z x}$'e ortogonal olduğunu söyler. Görüntü yoğun değildir, dolayısıyla her $z$ için $z \in \sigma(\bar A_c)$'dir.
:::

::: answer chk:sadj-symmetric
1. $\lVert (A \pm i) x \rVert^2 = \lVert A x \rVert^2 + \lVert x \rVert^2 \pm 2 \operatorname{Re}\big( i \langle A x, x \rangle \big)$'dir ve $\langle A x, x \rangle = \langle x, A x \rangle$ gerçektir, dolayısıyla son terim $0$'dır. İki norm da $\big( \lVert A x \rVert^2 + \lVert x \rVert^2 \big)^{1/2}$'ye eşittir.
2. $\theta = 0$ için $A_\theta$'nın özdeğerleri $2\pi k$'dir, dolayısıyla $\lVert R(z) \rVert = \sup_k \frac{1}{|\pi + i - 2\pi k|}$'dir. En yakın özdeğerler, $\sqrt{\pi^2 + 1}$ uzaklığındaki $0$ ve $2\pi$'dir, dolayısıyla $\lVert R(z) \rVert = \frac{1}{\sqrt{\pi^2 + 1}} \approx 0.303$'tür. @prop:sadj-resolvent-bound önermesindeki sınır $1$'dir.
:::

::: answer chk:sadj-examples
1. $(\frac{1}{n + 1}, \frac{1}{n}]$ üzerinde $g = n$'dir. Her $n \ge 1$, özuzayı, desteği bu aralıkta olan fonksiyonların sonsuz boyutlu uzayı olan bir özdeğerdir. Spektrum, esas görüntünün kapanışı olan $\{ 1, 2, 3, \dots \}$'tür; bu küme zaten kapalıdır.
2. $P = \mathcal{F}^{-1} M_{2\pi\xi} \mathcal{F}$'dir ve @ex:sadj-multiplication-adjoint gereğince $M_{2\pi\xi}$ öz-eşleniktir, dolayısıyla $P^* = \mathcal{F}^{-1} M_{2\pi\xi}^* \mathcal{F} = P$'dir. Spektrumu $2\pi\xi$'nin $\mathbb{R}$ esas görüntüsüdür ve her $\{ 2\pi\xi = \lambda \}$ kümesinin ölçüsü $0$ olduğundan özdeğeri yoktur.
:::

::: answer chk:sadj-deficiency
1. Öz-eşlenik bir operatörün indeksleri @thm:sadj-basic-criterion gereğince $(0, 0)$'dır. $C_c^\infty(\mathbb{R}^n)$ üzerindeki $-\Delta$ operatörü esasen öz-eşleniktir (@prop:sadj-laplacian), dolayısıyla kapanışınınkilerle aynı olan indeksleri de $(0, 0)$'dır.
2. $u_+ = \frac{e}{e + 1} e^{-x} \in K_+$, $u_- = \frac{1}{e + 1} e^{x} \in K_-$ ve $x = 1 - u_+ - u_-$ alın. O zaman $x(0) = 1 - \frac{e}{e + 1} - \frac{1}{e + 1} = 0$ ve $x(1) = 1 - \frac{1}{e + 1} - \frac{e}{e + 1} = 0$'dır, dolayısıyla $x \in H^1_0(0, 1)$'dir.
:::

::: answer chk:sadj-extensions
1. $\beta = 1$, $\alpha + e^{-1} = 1 + e^{-1} \alpha$, yani $\alpha = 1$ demektir.
2. $u(0) = v(0) = 0$ ve $u'(1) = v'(1) = 0$ olan $u$ ve $v$ için @eq:sadj-boundary-form-interval sınır formunun her terimi sıfırdır, dolayısıyla $A^*$'ın $B$ kısıtlaması simetriktir. İki koşul bağımsızdır, dolayısıyla $\dim D(B) / D(\bar A) = 4 - 2 = 2$'dir ve @thm:sadj-extensions teoreminin 3. maddesi gereğince $B$ öz-eşleniktir. Özfonksiyonlar $k \cos k = 0$ olmak üzere $\sin k x$'tir, dolayısıyla özdeğerler $n = 0, 1, 2, \dots$ için $\big( (n + \frac{1}{2}) \pi \big)^2$'dir; $\lambda \le 0$ için çözüm yoktur.
:::

::: answer chk:sadj-conjugation
1. $C$ eşlenik doğrusaldır, $C^2 u(x) = \overline{\overline{u(1 - (1 - x))}} = u(x)$ ve $\langle C u, C v \rangle = \int_0^1 u(1 - x) \overline{v(1 - x)} \, dx = \int_0^1 \overline{v} u \, dx = \langle v, u \rangle$'dur.
2. Hayır: $C(i u) = -i \, C u$'dur. Bir eşlenik alma dönüşümü $i$ ile çarpmayla ters değişmelidir.
:::

::: answer chk:sadj-weyl
1. Burada $\psi_m = \cosh \omega x - \omega \frac{\sinh \omega x}{\omega} = e^{-\omega x}$'tir ve $\psi_m(b)$ ile $\psi_m'(b)$, $0$'a yakınsar. Sol yan $\int_0^\infty e^{-\sqrt 2 x} \, dx = \frac{1}{\sqrt 2}$'ye, sağ yan $\operatorname{Im} m = \frac{1}{\sqrt 2}$'ye yakınsar.
2. $\frac{1}{4} - \frac{3}{16} = \frac{1}{16}$'dır, dolayısıyla $a_\pm = \frac{1}{2} \pm \frac{1}{4}$, yani $\frac{3}{4}$ ve $\frac{1}{4}$'tür. $x^{3/4}$ de $x^{1/4}$ de $0$ yakınında karesi integrallenebilirdir, dolayısıyla, $c < \frac{3}{4}$ için @prop:sadj-inverse-square önermesinin söylediği gibi, $0$ limit çember durumundadır.
:::

::: answer chk:sadj-link-n4
1. $\alpha = 0$, çünkü o zaman $0$'daki koşul $u(0) = 0$'dır; ve $\beta = \frac{\pi}{2}$, çünkü o zaman $1$'deki koşul $-u'(1) = 0$'dır.
2. Düzgün bir uçta $\tau u = z u$'nun her çözümü kapalı aralıkta süreklidir, dolayısıyla $b$ yakınında sınırlı ve karesi integrallenebilirdir. Demek ki bütün çözümler $b$ yakınında karesi integrallenebilirdir; bu, limit çember durumudur.
:::

## Çözümler

::: solution exr:sadj-multiplication-adjoint
$D(M_g) = \{ f : g f \in L^2 \}$ tanım kümesi her $f \in L^2$ için $\chi_{X_n} f$'yi içerir ve $\bigcup_n X_n$'nin tümleyeni sıfır ölçülü olduğundan $\chi_{X_n} f \to f$ olur. Demek ki $D(M_g)$ yoğundur. $y \in D(M_{\bar g})$ ise $x \in D(M_g)$ için $\langle y, g x \rangle = \int \bar y g x = \langle \bar g y, x \rangle$'tir, dolayısıyla $M_{\bar g} \subset M_g^*$'dır.

Tersine $y \in D(M_g^*)$ ve $w = M_g^* y$ olsun. $h \in L^2$ için $\chi_{X_n} h$ fonksiyonu $D(M_g)$'dedir ve $X_n$ üzerinde $|g| \le n$ olduğundan $\chi_{X_n} \bar g y \in L^2$'dir. Demek ki
$$ \langle w, \chi_{X_n} h \rangle = \langle y, g \chi_{X_n} h \rangle = \langle \chi_{X_n} \bar g y, h \rangle \quad \text{şu fonksiyonların her biri için: } h , $$
ve hemen her yerde $\chi_{X_n} w = \chi_{X_n} \bar g y$ olur. $n \to \infty$ alınca hemen her yerde $w = \bar g y$ elde edilir. Buradan $\bar g y = w \in L^2$, dolayısıyla $y \in D(M_{\bar g})$ ve $M_g^* y = M_{\bar g} y$ çıkar.
:::

::: solution exr:sadj-derivative-adjoint
$v \in D(D^*)$ ve $w = D^* v$ olsun, dolayısıyla bütün $u \in H^1(0, 1)$ için $\int_0^1 \bar v u' = \int_0^1 \bar w u$'dur. $u \in C_c^\infty(0, 1)$ alınınca @lem:sadj-weak-derivative, $v \in H^1(0, 1)$ ve $v' = -w$ verir. Genel $u \in H^1(0, 1)$ için kısmi integrasyon şunu verir:
$$ \int_0^1 \bar v u' = \overline{v(1)} u(1) - \overline{v(0)} u(0) - \int_0^1 \bar v' u = \overline{v(1)} u(1) - \overline{v(0)} u(0) + \int_0^1 \bar w u , $$
dolayısıyla bütün $u \in H^1$ için $\overline{v(1)} u(1) = \overline{v(0)} u(0)$'dır. $u = x$ ve $u = 1 - x$ almak $v(1) = v(0) = 0$ verir. Tersine her $v \in H^1_0$ özdeşliği $w = -v'$ ile sağlar. Demek ki $D^*$, $H^1_0(0, 1)$ üzerindeki $-\frac{d}{dx}$'tir.

$C_c^\infty(0, 1)$ üzerindeki $A_c = -i \frac{d}{dx}$ için $A_c^* = A_{\max} = -i D$'dir (@ex:sadj-momentum-adjoint) ve @thm:sadj-closable gereğince $\bar A_c = A_c^{**} = (-i D)^*$'dır. @prop:sadj-sum-product önermesinin 3. maddesi gereğince $(-i D)^* = i D^*$'dır ve bu, $H^1_0(0, 1)$ üzerindeki $-i \frac{d}{dx}$'tir.
:::

::: solution exr:sadj-real-spectrum
$\lVert x f \rVert \le \lVert f \rVert$'dir, dolayısıyla $A$ sınırlıdır ve $x$ gerçek olduğundan @ex:sadj-multiplication-adjoint gereğince öz-eşleniktir. $\lambda \notin [0, 1]$ için $\frac{1}{x - \lambda}$ fonksiyonu $(0, 1)$ üzerinde sınırlıdır ve onunla çarpma $A - \lambda$'nın tersidir. $\lambda \in [0, 1]$ için $f_n$, $(0, 1) \cap (\lambda - \frac{1}{n}, \lambda + \frac{1}{n})$'nin gösterge fonksiyonu olsun. O zaman $\lVert (A - \lambda) f_n \rVert \le \frac{1}{n} \lVert f_n \rVert$'dir, dolayısıyla $A - \lambda$'nın sınırlı bir tersi yoktur ve $\lambda \in \sigma(A)$'dır. Buradan $\sigma(A) = [0, 1]$ çıkar. Hemen her yerde $(x - \lambda) f = 0$ ise sıfır ölçülü $\{ \lambda \}$ kümesinin dışında $f = 0$'dır, dolayısıyla özdeğer yoktur. $f = 1$ fonksiyonu $A - \frac{1}{2}$'nin görüntüsünde değildir, çünkü $(x - \frac{1}{2}) g = 1$, $\frac{1}{2}$ yakınında karesi integrallenebilir olmayan $g = \frac{1}{x - 1/2}$'yi zorunlu kılar.
:::

::: solution exr:sadj-half-line-indices
1. $(0, \infty)$ üzerinde indeksler @ex:sadj-momentum-indices gereğince $(1, 0)$'dır. $(-\infty, 0)$ üzerinde $-i u' = -i u$'nun $e^{x}$ çözümü karesi integrallenebilirdir, $e^{-x}$ ise değildir, dolayısıyla indeksler $(0, 1)$'dir. İki durumda da $n_+ \ne n_-$'dir, dolayısıyla @thm:sadj-extensions teoreminin 3. maddesi gereğince öz-eşlenik genişleme yoktur.
2. Eşlenik, $H^2(0, \infty)$ üzerindeki $-\frac{d^2}{dx^2}$'dir. $-u'' = i u$ denklemi, $\omega = \frac{1 - i}{\sqrt 2}$ ile $u'' = \omega^2 u$'dur ve çözümleri $e^{\pm \omega x}$'tir. $\operatorname{Re} \omega = \frac{1}{\sqrt 2} > 0$ olduğundan yalnızca $e^{-\omega x}$ karesi integrallenebilirdir ve $H^2(0, \infty)$'dadır. Demek ki $n_+ = 1$'dir. Aynı biçimde $-u'' = -i u$, $u'' = \bar\omega^2 u$'dur ve yalnızca $e^{-\bar\omega x}$ karesi integrallenebilirdir, dolayısıyla $n_- = 1$'dir.
:::

::: solution exr:sadj-adjoint-graph
$\lVert J(x, y) \rVert^2 = \lVert y \rVert^2 + \lVert x \rVert^2$'dir ve $J$ örtendir, dolayısıyla $J$ üniterdir ve $J^2 (x, y) = J(-y, x) = (-x, -y)$'dir. $J$ iç çarpımları koruduğundan $n \perp M$ olması, ancak ve ancak $J n \perp J M$ ise geçerlidir, dolayısıyla $(J M)^\perp = J (M^\perp)$'dir.

Şimdi, $(y, w) \perp J \Gamma(A)$, $\langle (y, w), (-A x, x) \rangle = 0$, yani bütün $x \in D(A)$ için $\langle w, x \rangle = \langle y, A x \rangle$ demektir. Bu tam olarak $y \in D(A^*)$ ve $A^* y = w$ olduğunu söyler; $D(A)$ yoğun olduğundan $w$ biriciktir. Buradan $\Gamma(A^*) = (J \Gamma(A))^\perp$ çıkar. Ortogonal bir tümleyen kapalıdır, dolayısıyla $A^*$ kapalıdır.
:::

::: solution exr:sadj-maximal
$B$ simetriktir, dolayısıyla $B \subset B^*$'dır. @sec:sadj-adjoint kısmının birinci kuralı gereğince $B^* \subset A^* = A$'dır. Demek ki $B \subset B^* \subset A \subset B$'dir ve hepsi eşittir.

$A \subset B$ öz-eşlenikse $B$ simetriktir ve $A = B$'dir. $H^1_0(0, 1)$ üzerindeki simetrik $\bar A_c$ operatörü (@exr:sadj-derivative-adjoint) $A_\theta$'nın içindedir ve $e^{i\theta x} \in D(A_\theta) \setminus H^1_0$ olduğundan ondan farklıdır, dolayısıyla öz-eşlenik değildir.
:::

::: solution exr:sadj-neumann-domain
Burada $A^*$, $H^2(0, 1)$ üzerindeki $-\frac{d^2}{dx^2}$'dir; $-u'' = i u$, $u'' = \omega^2 u$'dur; $-u'' = -i u$ ise $u'' = \bar\omega^2 u$'dur.

1. Demek ki $K_\pm$'yi $c_\pm$ ve $s_\pm$ gerer. $x = \frac{1}{2}$ etrafında $c_\pm$ çift, $s_\pm$ tek fonksiyonlardır, dolayısıyla $\langle c_\pm, s_\pm \rangle = 0$'dır. $c_- = \overline{c_+}$ ve $s_- = \overline{s_+}$ olduğundan normlar aynıdır.
2. $\kappa_1 = \frac{\omega \sinh(\omega / 2)}{\bar\omega \sinh(\bar\omega / 2)}$ ve $\kappa_2 = \frac{\omega \cosh(\omega / 2)}{\bar\omega \cosh(\bar\omega / 2)}$ olsun; bunlar eşlenik sayıların oranlarıdır, dolayısıyla $|\kappa_1| = |\kappa_2| = 1$'dir. $c_+'(1) = \omega \sinh \frac{\omega}{2}$ ve $s_+'(1) = \omega \cosh \frac{\omega}{2}$ olduğundan $c_+ - \kappa_1 c_-$ ve $s_+ - \kappa_2 s_-$ fonksiyonlarının türevi $1$'de, simetri gereğince $0$'da da, $0$'dır. $U c_+ = -\kappa_1 c_-$ ve $U s_+ = -\kappa_2 s_-$ olsun; bu, üniter bir dönüşümdür. O zaman $A_U$ Neumann genişlemesinin içindedir ve ikisi de öz-eşleniktir, dolayısıyla @prop:sadj-maximal gereğince eşittirler.
:::

::: solution exr:sadj-bounded-perturbation
$A + B$, $D(A)$ üzerinde simetriktir. @prop:sadj-sum-product önermesinin 3. maddesi gereğince $(A + B)^* = A^* + B^* = A + B$'dir, dolayısıyla $A + B$ öz-eşleniktir ve @prop:sadj-resolvent-bound gereğince $\sigma(A + B) \subset \mathbb{R}$'dir. İkinci soru için: $H^2(\mathbb{R})$ üzerindeki $-\frac{d^2}{dx^2}$ öz-eşleniktir (@prop:sadj-laplacian) ve sınırlı, gerçek ve sürekli bir $q$ ile çarpma sınırlı ve öz-eşleniktir (@ex:sadj-multiplication-adjoint). Demek ki yanıt evettir.
:::

::: solution exr:sadj-bounded-below
Denklem, $q - \lambda \ge -C - \lambda > 0$ ile $u'' = (q - \lambda) u$'dur. $t^* = \sup \{ t : [0, t] \text{ üzerinde } u > 0 \} > 0$ olsun. $[0, t^*)$ üzerinde $u'' > 0$'dır, dolayısıyla $u'$ artar ve $u' \ge u'(0) = 1$'dir, o zaman da $u \ge u(0) = 1$'dir. Demek ki $u$, $0$'a ulaşamaz, $t^* = \infty$'dur ve $[0, \infty)$ üzerinde $u \ge 1$'dir. Buradan $u \notin L^2(0, \infty)$ çıkar ve $\tau u = \lambda u$'nun, karesi integrallenebilir olmayan bir çözümü vardır. O zaman @thm:sadj-weyl-alternative teoreminin 1. maddesi gereğince, bütün çözümlerin karesi integrallenebilir olduğu hiçbir $z \in \mathbb{C}$ yoktur; bu, limit nokta durumudur.
:::

::: solution exr:sadj-inverse-square
$0$ ucunda uygulanan @thm:sadj-weyl-alternative teoreminin 1. maddesi gereğince $z = 0$'ı, yani $(0, 1)$ üzerinde $-u'' + \frac{c}{x^2} u = 0$'ı incelemek yeter. $x^a$ fonksiyonu bunu $a (a - 1) = c$ olduğunda çözer; bu, @eq:sadj-inverse-square-exponents formülünü verir. Gerçek $a$'lı bir $x^a$ kuvveti, ancak ve ancak $2a > -1$ ise $L^2(0, 1)$'dedir.

1. $c > -\frac{1}{4}$: üsler gerçek ve farklıdır, çözümleri $x^{a_+}$ ve $x^{a_-}$ gerer ve @prop:sadj-inverse-square önermesinden sonraki metin, ikisinin birden $L^2(0, 1)$'de olmasının ancak ve ancak $c < \frac{3}{4}$ ise geçerli olduğunu gösterir.
2. $c = -\frac{1}{4}$: çözümler $x^{1/2}$ ve $x^{1/2} \log x$'tir ve $\int_0^1 x \log^2 x \, dx = \frac{1}{4}$ sonludur. Limit çember.
3. $c < -\frac{1}{4}$: $\gamma = \sqrt{-\frac{1}{4} - c}$ ile $a_\pm = \frac{1}{2} \pm i \gamma$'dır ve $|x^{a_\pm}| = x^{1/2}$'dir. $x^{1/2} \cos(\gamma \log x)$ ve $x^{1/2} \sin(\gamma \log x)$ gerçek çözümleri karesi integrallenebilirdir. Limit çember.

Demek ki $0$ ucu, ancak ve ancak $c \ge \frac{3}{4}$ ise limit noktadır.
:::

::: solution exr:sadj-point-interaction
1. $A$, $C_c^\infty(-\infty, 0)$ ve $C_c^\infty(0, \infty)$ üzerindeki operatörlerin doğrudan toplamıdır ve bir doğrudan toplamın eşleniği ve eksiklik alt uzayları doğrudan toplamlardır. @exr:sadj-half-line-indices gereğince indeksler $(1, 1) + (1, 1) = (2, 2)$'dir.
2. $u, v \in D(A^*)$ için her yarı doğru üzerinde iki kısmi integrasyon şunu verir:
$$ \langle v, A^* u \rangle - \langle A^* v, u \rangle = \overline{v(0+)} u'(0+) - \overline{v'(0+)} u(0+) - \overline{v(0-)} u'(0-) + \overline{v'(0-)} u(0-) . $$
$u$ ve $v$, $D(B_\alpha)$'daysa, $\alpha$ gerçek olduğundan bu, $\overline{v(0)} \alpha u(0) - \alpha \overline{v(0)} u(0) = 0$'dır. Demek ki $B_\alpha$ simetriktir. @eq:sadj-boundary-form-interval için olduğu gibi, $u \mapsto (u(0-), u'(0-), u(0+), u'(0+))$ dönüşümü $D(A^*) / D(\bar A)$'yı $\mathbb{C}^4$ ile özdeşleştirir. $B_\alpha$'nın iki koşulu bağımsızdır, dolayısıyla $\dim D(B_\alpha) / D(\bar A) = 2$'dir ve @thm:sadj-extensions teoreminin 3. maddesi gereğince $B_\alpha$ öz-eşleniktir.
3. Özdeğerler gerçektir. $\lambda \ge 0$ için bir yarı doğru üzerinde sıfırdan farklı hiçbir çözüm karesi integrallenebilir değildir. $\lambda = -\kappa^2 < 0$ için karesi integrallenebilir çözümler solda $a e^{\kappa x}$, sağda $b e^{-\kappa x}$'tir. Süreklilik $a = b$ verir, sıçrama koşulu ise $-2\kappa a = \alpha a$ verir. Demek ki $\kappa = -\frac{\alpha}{2} > 0$'dır, biricik özdeğer $-\frac{\alpha^2}{4}$'tür ve özfonksiyon $e^{-\kappa |x|} = e^{\alpha |x| / 2}$'dir.
:::

::: solution exr:sadj-two-intervals
1. @ex:sadj-momentum-adjoint örneğindeki gibi $A^*$, her aralığın $H^1$'indeki $u$'lar üzerindeki $-i \frac{d}{dx}$'tir. $K_+$'yı $(0, 1)$ üzerindeki $e^{-x}$ ve $(2, 3)$ üzerindeki $e^{-x}$, her biri $0$ ile genişletilmiş olarak, gerer; $K_-$'yi aynı biçimde $e^{x}$ gerer. Demek ki indeksler $(2, 2)$'dir.
2. $u, v \in D(A^*)$ için kısmi integrasyon şunu verir:
$$ \langle v, A^* u \rangle - \langle A^* v, u \rangle = -i \big( \langle b_{\mathrm{out}}(v), b_{\mathrm{out}}(u) \rangle - \langle b_{\mathrm{in}}(v), b_{\mathrm{in}}(u) \rangle \big) , $$
burada iç çarpım $\mathbb{C}^2$'ninkidir ve $u \mapsto (b_{\mathrm{in}}(u), b_{\mathrm{out}}(u))$, $D(A^*) / D(\bar A)$'yı $\mathbb{C}^4$ ile özdeşleştirir. Üniter bir $U$ için form, $2$ boyutlu $b_{\mathrm{out}} = U b_{\mathrm{in}}$ alt uzayında sıfırdır, dolayısıyla @thm:sadj-extensions teoreminin 3. maddesi gereğince kısıtlama öz-eşleniktir. Tersine öz-eşlenik bir genişleme, üzerinde $|b_{\mathrm{out}}| = |b_{\mathrm{in}}|$ olan $2$ boyutlu bir $L \subset \mathbb{C}^4$ alt uzayı verir. Demek ki $b_{\mathrm{in}}$, $L$ üzerinde birebirdir, dolayısıyla $\mathbb{C}^2$ üzerine örtendir ve $U = b_{\mathrm{out}} \circ b_{\mathrm{in}}^{-1}$ üniterdir.
3. Köşegen $U = \operatorname{diag}(e^{i\theta_1}, e^{i\theta_2})$'ler $A_{\theta_1} \oplus A_{\theta_2}$ toplamlarını verir. Modülü $1$ olan $a$, $b$ elemanlarıyla, köşegen dışı $U$'lar $u(1) = a u(2)$ ve $u(3) = b u(0)$ verir; bunlar iki aralığı uzunluğu $2$ olan bir halka olacak biçimde yapıştırır.
:::

::: solution exr:sadj-astara
1. @prop:sadj-adjoint-graph ve $(J M)^\perp = J (M^\perp)$ (@exr:sadj-adjoint-graph) gereğince $\Gamma(A)^\perp = J^{-1} \Gamma(A^*) = \{ (-A^* y, y) : y \in D(A^*) \}$'dır. $A$ kapalı olduğundan $\mathcal{H} \oplus \mathcal{H} = \Gamma(A) \oplus \Gamma(A)^\perp$'dir, dolayısıyla bir $x \in D(A)$ ve bir $y \in D(A^*)$ için $(h, 0) = (x, A x) + (-A^* y, y)$ olur. İkinci koordinatlar $y = -A x$ verir, dolayısıyla $A x \in D(A^*)$, yani $x \in D(A^* A)$'dır; birinciler ise $h = x + A^* A x$ verir.
2. $h \perp D(A^* A)$ ise 1. maddedeki gibi $h = x + A^* A x$ yazın. O zaman $0 = \langle h, x \rangle = \lVert x \rVert^2 + \langle A x, A x \rangle$'tir, dolayısıyla $x = 0$ ve $h = 0$'dır. $x, x' \in D(A^* A)$ için $\langle x', A^* A x \rangle = \langle A x', A x \rangle = \langle A^* A x', x \rangle$ ve $\langle x, A^* A x \rangle = \lVert A x \rVert^2 \ge 0$'dır.
3. Madde 1, $\operatorname{ran}(A^* A + 1) = \mathcal{H}$ olduğunu söyler. $\lambda = -1$ ile @prop:sadj-real-point gereğince simetrik $A^* A$ operatörü öz-eşleniktir.
:::

::: solution exr:sadj-punctured-laplacian
$|u|^2 = \frac{e^{-\sqrt 2 r}}{r^2}$'dir, dolayısıyla $\int_{\mathbb{R}^3} |u|^2 = 4\pi \int_0^\infty e^{-\sqrt 2 r} \, dr = 2\sqrt 2 \, \pi < \infty$'dur. $r > 0$ için $u$ pürüzsüzdür ve $f = e^{-\omega r}$, $f'' = \omega^2 f = -i f$ ile $\Delta u = \frac{f''(r)}{r}$'dir, dolayısıyla $0$'dan uzakta $-\Delta u = i u$'dur. $\phi \in C_c^\infty(\mathbb{R}^3 \setminus \{0\})$ için $\phi$'nin desteği $0$ etrafındaki bir yuvarla kesişmez ve oradaki Green formülü $\langle u, -\Delta \phi \rangle = \langle -\Delta u, \phi \rangle = \langle i u, \phi \rangle$ verir. Demek ki $u \in D(A^*)$ ve $A^* u = i u$, $u \ne 0$'dır. @cor:sadj-essential-criterion gereğince $A$ esasen öz-eşlenik değildir. $C_c^\infty(\mathbb{R}^3)$'ün test fonksiyonları, $\Delta \frac{1}{r} = -4\pi \delta$ olan $0$'da sıfırdan farklı olabilir ve $u$'yu eşleniğin dışında bırakırlar.
:::

::: solution exr:sadj-weyl-1910
1. @lem:sadj-weyl-circles lemmasının ispatı gereğince $Q_b(m) = -y P_b |m|^2 + 2 \operatorname{Re}(e m) + d$ ve $c_b = \frac{\bar e}{y P_b}$'dir. Tam kareye tamamlayınca $-y P_b |m - c_b|^2 = -y P_b |m|^2 + 2 \operatorname{Re}(e m) - \frac{|e|^2}{y P_b}$, dolayısıyla $Q_b(m) = -y P_b |m - c_b|^2 + \frac{|e|^2 + y P_b d}{y P_b}$ olur. $|e|^2 - a d = |e|^2 + y P_b d = \frac{1}{4}$ ve $r_b = \frac{1}{2 y P_b}$ olduğundan son terim $\frac{1}{4 y P_b} = y P_b r_b^2$'dir.
2. Her $b$ için $m_\infty \in D_b$'dir, dolayısıyla $|m_\infty - c_b| \le r_b$'dir ve 1. madde $0 \le Q_b(m_\infty) \le y P_b r_b^2 = \frac{1}{4 y P_b}$ verir.
3. Limit nokta durumunda $r_b = \frac{1}{2 y P_b} \to 0$'dır, dolayısıyla $P_b \to \infty$ ve 2. madde gereğince $Q_b(m_\infty) \to 0$ olur. O zaman @eq:sadj-weyl-identity, $y \int_0^b |\psi_{m_\infty}|^2 = \operatorname{Im} m_\infty - Q_b(m_\infty) \to \operatorname{Im} m_\infty$ verir. Üstelik $P_b \to \infty$ olduğundan $\varphi \notin L^2(0, \infty)$'dur. Karesi integrallenebilir çözümler, $\psi_{m_\infty} \ne 0$'ı içeren ama $\varphi$'yi içermeyen bir alt uzay oluşturur, dolayısıyla bunun boyutu $1$'dir.
4. Burada $m_\infty = -\omega$ ve $\psi = e^{-\omega x}$'tir ve $\operatorname{Im} m_\infty = \frac{1}{\sqrt 2} = \int_0^\infty e^{-\sqrt 2 x} \, dx$'tir (@chk:sadj-weyl).
:::

::: solution exr:sadj-von-neumann-1930
1. $B$ kapalı simetrik bir genişleme olsun, dolayısıyla $A \subset B \subset A^*$'dır. @thm:sadj-extensions teoreminin ispatının 2. maddesindeki gibi $D(B) = D(A) \oplus M$'dir ve @eq:sadj-boundary-form-deficiency, $M$'nin bir $D_W \subset K_+$ alt uzayından $K_-$'nin içine bir $W$ izometrisinin grafiği olduğunu gösterir. Grafik normu, $K_+$ üzerinde ve $K_-$ üzerinde ayrı ayrı, $\mathcal{H}$ normunun $\sqrt 2$ katıdır, dolayısıyla $D(B)$ kapalı olduğundan $D_W$ kapalıdır. Tersine, böyle bir $W$ için form, kutuplama gereğince $\{ x + u + W u \}$ üzerinde sıfırdır ve bu tanım kümesi kapalıdır.
2. Öz simetrik bir genişlemenin kapalı, simetrik, öz bir genişlemesi vardır, bu kapanışıdır; 1. madde gereğince bu, bir $D_W \ne 0$'dan $K_-$'nin içine bir izometri gerektirir. Böyle bir izometri, ancak ve ancak $K_+ \ne 0$ ve $K_- \ne 0$ ise vardır.
3. @exr:sadj-half-line-indices gereğince indeksler $(1, 0)$'dır. Demek ki $n_- = 0$'dır ve öz simetrik genişleme yoktur; $n_+ \ne 0$'dır, dolayısıyla @thm:sadj-basic-criterion gereğince operatör öz-eşlenik değildir.
:::

::: solution exr:sadj-robin-compute
$h$ üzerinde `RobinEigenvalues(h, 3, 0.01)` çağıran bir döngü aşağıdaki değerleri verir.

1. Her $\lambda_k$, $h$ ile artar. $h = -2.5$, $-2$ ve $-1.5$'te ikinci özdeğer $-3.1543$, $0$ ve $2.8543$'tür, dolayısıyla $0$'ı, $F_o(0) = 1 + \frac{h}{2} = 0$ olan $h = -2$'de geçer.
2. $k = 1, 2, 3$ için $h \big( 1 - \lambda_k(h) / (k\pi)^2 \big)$ değerleri $h = 100$'de $3.882$, $3.878$, $3.872$, $h = 1000$'de $3.988$ ve $h = 10000$'de $3.999$'dur, dolayısıyla $4$'e yakınsarlar. Robin koşulu, her ucun $\frac{1}{h}$ uzaklığı kadar dışındaki bir Dirichlet koşulu gibi davranır, dolayısıyla $\lambda_k \approx \frac{(k\pi)^2}{(1 + 2/h)^2} \approx (k\pi)^2 (1 - \frac{4}{h})$'dir.
3. $h = -10$ için ilk iki özdeğer $-100.0181$ ve $-99.9818$'dir; $h = -20, -40$ için ikisi de dört ondalık basamağa kadar $-h^2$'dir: özfonksiyonlar $e^{h x}$ ve $e^{h(1 - x)}$'e yakındır. Üçüncüsü $15.0716$, $12.1578$ ve $10.9332$'dir ve $\pi^2 = 9.8696$'ya doğru azalır.
:::

::: solution exr:sadj-lean
Bu, @def:sadj-self-adjoint tanımından sonraki açıklamadır: öz-eşlenik bir operatör kapalıdır, çünkü @prop:sadj-adjoint-graph gereğince kapalı olan eşleniğine eşittir. Mathlib'de `A.IsClosed`, `A`'nın grafiğinin kapalı olduğunu söyler.

```lean
import Mathlib

example {E : Type*} [NormedAddCommGroup E] [InnerProductSpace ℂ E] [CompleteSpace E]
    (A : E →ₗ.[ℂ] E) (hA : IsSelfAdjoint A) : A.IsClosed :=
  hA.isClosed
```

Kod, Lean 4.36.0 ve Mathlib ile kontrol edildi.
:::
