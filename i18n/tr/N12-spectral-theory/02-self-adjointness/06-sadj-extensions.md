---
title: "Öz-eşlenik genişlemeler"
source: content/N12-spectral-theory/02-self-adjointness/06-sadj-extensions.md
source_hash: "da87b6f4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$A$ kapalı ve simetrik olsun. $A \subset B$ olan öz-eşlenik bir $B$ operatörü, $A$'nın bir **öz-eşlenik genişleme**sidir (self-adjoint extension). $A \subset B = B^*$'da eşlenik almak $B \subset A^*$ verir, dolayısıyla her öz-eşlenik genişleme $A$ ile $A^*$ arasındadır ve von Neumann formülü gereğince, $A^*$'ın, $D(A)$ artı $K_+ \oplus K_-$'nin bir alt uzayına kısıtlamasıdır. Bu kısım doğru alt uzayları bulur.

## Sınır formu

$y, z \in D(A^*)$ için şunu alalım:
$$ [y, z] = \langle A^* y, z \rangle - \langle y, A^* z \rangle . $$ {#eq:sadj-boundary-form}
Ad, bunun bir kısmi integrasyonun sınır terimi olduğu diferansiyel operatörlerden gelir. $A^*$'ın tanımı gereğince, $y$ ya da $z$, $D(A)$'da ise form sıfırdır. Demek ki @eq:sadj-von-neumann-formula formülündeki gibi $y = x + u_+ + u_-$ ve $z = x' + v_+ + v_-$ için yalnızca eksiklik parçaları önemlidir ve $A^* u_\pm = \pm i u_\pm$ ile açmak şunu verir:
$$ [y, z] = 2 i \big( \langle u_-, v_- \rangle - \langle u_+, v_+ \rangle \big) . $$ {#eq:sadj-boundary-form-deficiency}
$B$, $A \subset B \subset A^*$ olan bir operatör olsun. O zaman $B^* \subset A^*$'dır ve bir $y \in D(A^*)$, ancak ve ancak bütün $z \in D(B)$ için $\langle y, B z \rangle = \langle A^* y, z \rangle$ ise $D(B^*)$'dadır. $B z = A^* z$ olduğundan bu şunu verir:
$$ D(B^*) = \{ y \in D(A^*) : [y, z] = 0 \text{, şu elemanların her biri için: } z \in D(B) \} , \qquad B^* = A^* \text{, şu küme üzerinde: } D(B^*) . $$ {#eq:sadj-extension-adjoint}
Özel olarak $B$, ancak ve ancak bütün $y, z \in D(B)$ için $[y, z] = 0$ ise simetriktir.

::: theorem thm:sadj-extensions (Von Neumann genişleme teoremi)
$A$, eksiklik alt uzayları $K_\pm$ olan, kapalı ve simetrik bir operatör olsun.

1. $K_+$'dan $K_-$ üzerine her üniter $U$ dönüşümü için
$$ D(A_U) = \{ x + u + U u : x \in D(A), \ u \in K_+ \} , \qquad A_U(x + u + U u) = A x + i u - i U u , $$
ile verilen $A_U$ operatörü $A$'nın öz-eşlenik bir genişlemesidir.
2. $A$'nın her öz-eşlenik genişlemesi, yalnız bir $U$ için $A_U$'dur.
3. $A$'nın, ancak ve ancak $n_+ = n_-$ ise öz-eşlenik bir genişlemesi vardır. $n_+ = n_- = n < \infty$ ise $A$'nın öz-eşlenik genişlemeleri tam olarak, $A \subset B$ ve $\dim D(B) / D(A) = n$ olan simetrik $B$ operatörleridir.
:::

Bu, **von Neumann genişleme teoremi**dir (von Neumann's extension theorem). $K_\pm$'nin boyutu Hilbert boyutudur, yani ortonormal bir tabanın kardinalitesidir.

::: proof
Madde 1. $A_U$, $A^*$'ın $D(A_U)$'ya kısıtlamasıdır ve $u, v \in K_+$ için @eq:sadj-boundary-form-deficiency, $[u + U u, v + U v] = 2 i (\langle U u, U v \rangle - \langle u, v \rangle) = 0$ verir. Demek ki $A_U$ simetriktir. $y = x + u_+ + u_- \in D(A_U^*)$ olsun. $U^{-1} = U^*$ olduğundan @eq:sadj-extension-adjoint gereğince bütün $v \in K_+$ için $0 = [y, v + U v] = 2 i \big( \langle u_-, U v \rangle - \langle u_+, v \rangle \big) = 2 i \langle U^{-1} u_- - u_+, v \rangle$ olur. Demek ki $u_+ = U^{-1} u_-$, yani $u_- = U u_+$ ve $y \in D(A_U)$'dur. Buradan $A_U^* \subset A_U$ çıkar ve $A_U$ öz-eşleniktir.

Madde 2. $B$ öz-eşlenik bir genişleme olsun. O zaman $A \subset B \subset A^*$'dır ve $D(A) \subset D(B)$ olduğundan $D(B)$ uzayı, $M = D(B) \cap (K_+ \oplus K_-)$ olmak üzere $D(A) \oplus M$'dir. $u_+ + u_- \in M$ için $[y, y] = 0$ ve @eq:sadj-boundary-form-deficiency, $\lVert u_+ \rVert = \lVert u_- \rVert$ verir. Demek ki $u_+$, $u_-$'yi belirler ve $M$, bir $D_U \subset K_+$ alt uzayından $K_-$'nin içine bir $U$ izometrisinin $\{ u + U u : u \in D_U \}$ grafiğidir. $v \in K_+$, $D_U$'ya ortogonalse $D(B)$ üzerinde $[v, x + u + U u] = -2 i \langle v, u \rangle = 0$'dır, dolayısıyla $v \in D(B^*) = D(B)$, yani $U v = 0$ ile $v \in D_U$ olur ve $v = 0$'dır. Aynı biçimde $U$'nun görüntüsü $K_-$'de yoğundur. $M$, $D(A^*)$'da kapalı ve $U$ izometrik olduğundan $U$'nun tanım kümesi ve görüntüsü kapalıdır. Demek ki $U$, $K_+$'dan $K_-$ üzerine üniterdir ve $B = A_U$'dur. $U$ dönüşümünü $D(B)$ belirler.

Madde 3. $K_+$'dan $K_-$ üzerine üniter bir dönüşüm, ancak ve ancak iki uzayın boyutu aynıysa vardır, dolayısıyla birinci iddia 1. ve 2. maddelerden çıkar. $n_\pm = n < \infty$ olsun. Her $A_U$ için $\dim D(A_U) / D(A) = n$'dir. Tersine, $B \supset A$, $\dim D(B) / D(A) = n$ olan simetrik bir operatör olsun. O zaman $B \subset B^* \subset A^*$'dır ve 2. maddedeki gibi $M$ uzayı, $K_+$'nın $n$ boyutlu bir alt uzayından, yani $K_+$'dan, $K_-$'nin içine bir izometrinin grafiğidir. Aynı sonlu boyuttaki uzaylar arasındaki bir izometri üniterdir, dolayısıyla $B = A_U$'dur.
:::

$n_+ = n_- = 0$ ise yalnız bir genişleme vardır, $A$'nın kendisi; o zaman $A$ öz-eşleniktir. $n_+ \ne n_-$ ise hiç yoktur. $n_+ = n_- = n \ge 1$ ise öz-eşlenik genişlemeler, gerçek boyutu $n^2$ olan bir manifold olan $U(n)$ üniter grubunun bir kopyasını oluşturur.

::: example ex:sadj-momentum-extensions (Momentumların çemberi)
$(0, 1)$ üzerindeki $\bar A_c$ için @ex:sadj-momentum-indices gereğince $K_+ = \mathbb{C} e^{-x}$ ve $K_- = \mathbb{C} e^{x}$'tir ve $e^{x - 1} = e^{-(1 - x)}$ olduğundan $\lVert e^{x - 1} \rVert = \lVert e^{-x} \rVert$'dir. Demek ki üniter dönüşümler, $|\alpha| = 1$ olmak üzere $U e^{-x} = \alpha e^{x - 1}$'dir ve $f(x) = e^{-x} + \alpha e^{x - 1}$ olmak üzere $D(A_U) = H^1_0(0, 1) \oplus \mathbb{C} f$'dir. Şimdi, $f(0) = 1 + \alpha e^{-1}$ ve $f(1) = e^{-1} + \alpha$'dır, dolayısıyla her $u \in D(A_U)$, $\beta = \frac{\alpha + e^{-1}}{1 + e^{-1} \alpha}$ olmak üzere $u(1) = \beta u(0)$ koşulunu sağlar. $|\alpha| = 1$ için $|\alpha + e^{-1}| = |\bar\alpha(\alpha + e^{-1})| = |1 + e^{-1} \bar \alpha| = |1 + e^{-1} \alpha|$'dır, dolayısıyla $|\beta| = 1$'dir ve $\alpha \mapsto \beta$ birim çemberin birebir örten bir dönüşümüdür (çemberi kendi üzerine götüren bir Möbius dönüşümü). $D(A_U)$ da, $e^{i\theta} = \beta$ olan $D(A_\theta)$ da $H^1_0(0, 1)$'i $1$ koboyutuyla içerir ve $D(A_U) \subset D(A_\theta)$'dır, dolayısıyla eşittirler. Buradan, $A_c$'nin öz-eşlenik genişlemelerinin tam olarak, @sec:sadj-opening kısmındaki, $\theta \in [0, 2\pi)$ olan $A_\theta$ operatörleri olduğu çıkar.

$(0, \infty)$ üzerinde indeksler $(1, 0)$'dır ve $C_c^\infty(0, \infty)$ üzerindeki $-i \frac{d}{dx}$'in hiç öz-eşlenik genişlemesi yoktur. $0$'da bir duvarı olan bir yarı doğru üzerindeki bir parçacığın momentum gözlenebiliri yoktur, ama $-\frac{d^2}{dx^2}$ enerjisinde bir sorun yoktur (@exr:sadj-half-line-indices ve @sec:sadj-weyl).
:::

## Bir aralık üzerinde ikinci türev

$C_c^\infty(0, 1)$ üzerinde $A = -\frac{d^2}{dx^2}$ olsun. $m = 2$ ile @lem:sadj-weak-derivative ve @ex:sadj-momentum-adjoint örneğindeki akıl yürütme gereğince $A^*$, $H^2(0, 1)$ üzerindeki $-\frac{d^2}{dx^2}$'dir. $-u'' = \pm i u$ denklemlerinin her birinin, hepsi $L^2(0, 1)$'de olan iki bağımsız pürüzsüz çözümü vardır, dolayısıyla indeksler $(2, 2)$'dir ve öz-eşlenik genişlemeler, gerçek boyutu $4$ olan $U(2)$'nin bir kopyasını oluşturur. İki kısmi integrasyon $y, z \in H^2(0, 1)$ için sınır formunu verir:
$$ [y, z] = \overline{y(1)} z'(1) - \overline{y'(1)} z(1) - \overline{y(0)} z'(0) + \overline{y'(0)} z(0) . $$ {#eq:sadj-boundary-form-interval}

$\beta(u) = (u(0), u'(0), u(1), u'(1)) \in \mathbb{C}^4$ olsun. Derecesi en çok $3$ olan polinomlar $\beta$'nın bütün değerlerini alır, dolayısıyla $\beta$ örtendir. $x \in D(\bar A)$ ise, $\bar A = A^{**}$ olduğundan, bütün $z \in H^2(0, 1)$ için $[z, x] = 0$'dır; $z$ polinomlarıyla bu $\beta(x) = 0$ verir. $\dim H^2(0, 1) / D(\bar A) = n_+ + n_- = 4 = \dim H^2(0, 1) / \ker \beta$ olduğundan $D(\bar A) = \ker \beta$ elde ederiz. @thm:sadj-extensions teoreminin 3. maddesi gereğince öz-eşlenik genişlemeler, $A^*$'ın $\{ u \in H^2(0, 1) : \beta(u) \in L \}$ kümesine kısıtlamalarıdır; burada $L \subset \mathbb{C}^4$, üzerinde @eq:sadj-boundary-form-interval formunun sıfır olduğu $2$ boyutlu bir alt uzaydır. Dört örnek ailesi şunlardır:

1. Dirichlet: $u(0) = u(1) = 0$; bu, @ex:sadj-dirichlet örneğindeki, özdeğerleri $k \ge 1$ için $(k\pi)^2$ olan $A_D$ operatörüdür.
2. Neumann: $u'(0) = u'(1) = 0$; özdeğerleri $k \ge 0$ için $(k\pi)^2$, özfonksiyonları $\cos k\pi x$'tir.
3. Periyodik: $u(0) = u(1)$ ve $u'(0) = u'(1)$; özdeğerleri $(2\pi k)^2$'dir ve her birinin katlılığı $k \ge 1$ için $2$'dir.
4. Robin: gerçek bir $h$ için $u'(0) = h u(0)$ ve $u'(1) = -h u(1)$. @eq:sadj-boundary-form-interval formu $-h \overline{y(1)} z(1) + h \overline{y(1)} z(1) - h \overline{y(0)} z(0) + h \overline{y(0)} z(0) = 0$'dır.

Özdeğerleri bulmak için, Robin koşulunun $x \mapsto 1 - x$ altında simetrik olduğuna, dolayısıyla özfonksiyonların $\frac{1}{2}$ etrafında çift ya da tek alınabileceğine dikkat edin. $\lambda = k^2 > 0$ için $\cos k(x - \frac{1}{2})$ çift fonksiyonu ve $\sin k(x - \frac{1}{2})$ tek fonksiyonu koşulu, ancak ve ancak sırasıyla şu eşitlikler geçerliyse sağlar:
$$ F_e(\lambda) = k \sin \tfrac{k}{2} - h \cos \tfrac{k}{2} = 0 , \qquad F_o(\lambda) = \cos \tfrac{k}{2} + \frac{h}{k} \sin \tfrac{k}{2} = 0 . $$ {#eq:sadj-robin-equations}
$\lambda = -\kappa^2 < 0$ için $\cosh$ ve $\sinh$ fonksiyonları $F_e = -\kappa \sinh \frac{\kappa}{2} - h \cosh \frac{\kappa}{2}$ ve $F_o = \cosh \frac{\kappa}{2} + \frac{h}{\kappa} \sinh \frac{\kappa}{2}$ verir ve $\lambda = 0$'da $F_e = -h$ ve $F_o = 1 + \frac{h}{2}$'dir. İki fonksiyon da $\lambda$'ya göre süreklidir.

Özdeğerler nerededir? Tanım kümesindeki $u$ için bir kısmi integrasyon $\langle u, -u'' \rangle = \int_0^1 |u'|^2 \, dx + h \big( |u(0)|^2 + |u(1)|^2 \big)$ verir, dolayısıyla $h \ge 0$ için bütün özdeğerler $\ge 0$'dır. $h < 0$ için negatif bir $\lambda = -\kappa^2$ kökünde $\kappa = |h| \tanh \frac{\kappa}{2}$ ya da $\kappa \tanh \frac{\kappa}{2} = |h|$'dir ve ikisi de $\kappa < 2 |h| + 2$'yi zorunlu kılar. Demek ki $-(2|h| + 2)^2$'den başlayan bir tarama bütün özdeğerleri bulur.

::: algorithm alg:sadj-robin-eigenvalues (İkiye bölme ile Robin özdeğerleri)
1. girdi: $h$ parametresi, özdeğerlerin $n$ sayısı, bir $\delta$ adımı ($\delta = 0.01$ kullanıyoruz)
2. $h \ge 0$ ise $L = -1$, $h < 0$ ise $L = -(2|h| + 2)^2 - 1$ olsun
3. @eq:sadj-robin-equations ile verilen $F_e$ ve $F_o$'nun her biri için $\lambda = L, L + \delta, L + 2\delta, \dots$ boyunca ilerleyin; $F$, $[\lambda, \lambda + \delta]$ üzerinde işaret değiştirdiğinde $10^{-12}$ genişliğine kadar ikiye bölün ve kökü saklayın
4. her fonksiyonun $n$ kökü olduğunda durun ve en küçük $n$ kökü artan sırayla döndürün
:::

`examples/N12/extensions/extensions.go` içindeki `RobinEigenvalues` fonksiyonu @alg:sadj-robin-eigenvalues algoritmasını uygular.

Çift ve tek kökler ayrı ayrı bulunur, dolayısıyla, $h = -10$ için olduğu gibi, neredeyse çakışan iki özdeğer kaybolmaz. Tablo ilk üç özdeğeri veriyor; @fig:sadj-robin, $h$ doğruyu dolaşırken bunları gösteriyor.

| $h$ | $\lambda_1$ | $\lambda_2$ | $\lambda_3$ |
| --- | --- | --- | --- |
| $-10$ | $-100.0181$ | $-99.9818$ | $15.0716$ |
| $0$ | $0$ | $9.8696$ | $39.4784$ |
| $10$ | $6.9047$ | $28.1677$ | $65.0787$ |
| $100$ | $9.4865$ | $37.9473$ | $85.3867$ |

$h \to \infty$ iken özdeğerler $\pi^2$, $4\pi^2$ ve $9\pi^2$ Dirichlet değerlerine yükselir; $h \to -\infty$ iken ilk ikisi $-h^2$ gibi düşer (@exr:sadj-robin-compute).

::: figure fig:sadj-robin {fig=n12-sadj-robin width=0.9}
$u'(0) = h u(0)$, $u'(1) = -h u(1)$ Robin koşuluyla $(0, 1)$ üzerindeki $-\frac{d^2}{dx^2}$'nin ilk üç özdeğeri; parametrelerin bütün doğrusu sığsın diye $\arctan h$'ye karşı çizilmiştir. $h = 0$'da bunlar $0$, $\pi^2$, $4\pi^2$ Neumann değerleridir; $h \to \infty$ iken $\pi^2$, $4\pi^2$, $9\pi^2$ Dirichlet değerlerine (kesikli) yakınsarlar; $h \to -\infty$ iken ikisi $-\infty$'a düşer.
:::

## Sık yapılan hatalar

1. Bir operatöre, tanım kümesi üzerinde $\langle y, A x \rangle = \langle A y, x \rangle$ olduğu için öz-eşlenik demek. Bu, simetridir; öz-eşleniklik ayrıca $D(A^*) = D(A)$ olmasını ister ve $(0, 1)$ üzerindeki $A_c$ aradaki farkı gösterir.
2. $n_+ = n_-$'den öz-eşlenik genişlemenin biricik olduğu sonucunu çıkarmak. Eşit indeksler varlığı verir; biriciklik $n_+ = n_- = 0$ gerektirir.

::: check chk:sadj-extensions
1. @ex:sadj-momentum-extensions örneğinde hangi $\alpha$ periyodik $u(1) = u(0)$ koşulunu verir?
2. $u(0) = 0$, $u'(1) = 0$ koşulunun, $C_c^\infty(0, 1)$ üzerindeki $-\frac{d^2}{dx^2}$'nin öz-eşlenik bir genişlemesini verdiğini gösterin ve özdeğerlerini bulun.
:::
