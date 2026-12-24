---
title: "Üniter gruplar"
source: content/N12-spectral-theory/05-stone-theorem/03-ston-groups.md
source_hash: "84ef7ca8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu bölümün ispatları sürekli $g : [a, b] \to \mathcal{H}$ fonksiyonlarının integralini, Riemann toplamlarının norm limiti olarak alır. O zaman $\langle y, \int_a^b g \, dt \rangle = \int_a^b \langle y, g \rangle \, dt$, $\lVert \int_a^b g \, dt \rVert \le \int_a^b \lVert g \rVert \, dt$, $\frac1h \int_t^{t + h} g \, ds \to g(t)$ olur ve sınırlı operatörler integralin içine geçer. $[0, \infty)$ üzerinde integral, $\int_0^T$'nin limitidir; bu limit $\int_0^\infty \lVert g \rVert \, dt < \infty$ olduğunda vardır.

::: definition def:ston-unitary-group (Güçlü sürekli üniter grup)
$U(0) = I$, bütün gerçek $s$ ve $t$ için $U(s + t) = U(s) U(t)$ ve her $x \in \mathcal{H}$ için $t \mapsto U(t) x$ sürekli olmak üzere, $\mathbb{R}$'den $\mathcal{H}$ üzerindeki üniter operatörlere giden bir $t \mapsto U(t)$ dönüşümüne $\mathcal{H}$ üzerinde bir **güçlü sürekli üniter grup** (strongly continuous unitary group) ya da **tek parametreli üniter grup** (one-parameter unitary group) denir.
:::

O zaman $U(-t) = U(t)^{-1} = U(t)^*$'dır ve $t = 0$'da süreklilik yeter, çünkü $\lVert U(t + h) x - U(t) x \rVert = \lVert U(t) (U(h) x - x) \rVert = \lVert U(h) x - x \rVert$'dir. @eq:ston-free-groups içindeki $e^{-itH}$ grupları bu türdendir. Bunlar normda sürekli değildir: her $t \ne 0$ için $\lVert e^{-itH} - I \rVert = 2$'dir.

::: definition def:ston-generator (Üreteç)
Bir $U$ üniter grubu için, aşağıdaki $A$ operatörüne **üniter grubun üreteci** (generator of a unitary group) denir:
$$ D(A) = \{ x \in \mathcal{H} : \lim_{t \to 0} \frac{U(t) x - x}{t} \text{ vardır} \} , \qquad i A x = \lim_{t \to 0} \frac{U(t) x - x}{t} . $$ {#eq:ston-generator}
:::

$i$ çarpanı, sonraki sonucun gösterdiği gibi, öz-eşlenik $A$ ile $U(t) = e^{itA}$ olacak biçimde seçilmiştir. @ex:ston-free-gaussian ve onu izleyen hesap gereğince $t \mapsto e^{-itH}$'nin üreteci $-H$'yi genişletir.

::: proposition prop:ston-exp (Öz-eşlenik bir operatörün üstel fonksiyonu)
$A$ öz-eşlenik ve $U(t) = e^{itA}$, yani $A$'nın $e^{it\lambda}$ fonksiyonu olsun.

1. $U$ güçlü sürekli bir üniter gruptur.
2. $x \in D(A)$, ancak ve ancak $(U(t) x - x)/t$'nin $t \to 0$ iken bir limiti varsa geçerlidir ve bu limit $i A x$'tir. Demek ki $U$'nun üreteci $A$'dır.
3. $U(t) D(A) = D(A)$'dır ve $x \in D(A)$ için $A U(t) x = U(t) A x$'tir. Böyle bir $x$ için $t \mapsto U(t) x$ türevlenebilirdir ve türevi $i A U(t) x$'tir.
:::

::: proof
$f_t(\lambda) = e^{it\lambda}$ olsun. *Madde 1.* $|f_t| = 1$ olduğundan $U(t)$, @prop:ston-calculus-rules önermesinin 1. maddesi gereğince sınırlıdır ve normu $1$'dir. @prop:spub-integral gereğince $U(t)^* = \overline{f_t}(A) = f_{-t}(A) = U(-t)$ ve $U(s) U(t) = (f_s f_t)(A) = U(s + t)$'dir; $f_t$ sınırlı olduğundan burada eşitlik vardır. Demek ki $U(t)^* U(t) = U(t) U(t)^* = U(0) = I$'dır ve $U(t)$ üniterdir. $t \to 0$ iken $|f_t| \le 1$ ile noktasal olarak $f_t \to 1$'dir, dolayısıyla @prop:ston-calculus-rules önermesinin 3. maddesi gereğince $U(t) x \to x$ olur.

*Madde 2.* $B$ üreteç olsun. $x \in D(A)$ ve $t \ne 0$ için $g_t(\lambda) = (e^{it\lambda} - 1)/t$ olsun. O zaman @prop:spub-integral önermesinin $f(A) + c = (f + c)(A)$ kuralı gereğince $g_t(A) = (U(t) - I)/t$'dir. $|e^{i\theta} - 1| \le |\theta|$ olduğundan $|g_t(\lambda)| \le |\lambda|$'dır ve $g_t(\lambda) \to i\lambda$ olur. $F(\lambda) = |\lambda|$ fonksiyonu için $D(F(A)) = D(A)$'dır, çünkü ikisi de $\int \lambda^2 \, d\mu_x < \infty$ olan $x$'lerden oluşur. Demek ki @prop:ston-calculus-rules önermesinin 3. maddesi $g_t(A) x \to i A x$ verir. Buradan $x \in D(B)$ ve $B x = A x$, yani $A \subset B$ çıkar.

Şimdi $B$ simetriktir: $x, z \in D(B)$ için $\langle (U(t) x - x)/t, z \rangle = \langle x, (U(-t) z - z)/t \rangle$'dir ve bu, $t \to 0$ iken $\langle i B x, z \rangle = \langle x, -i B z \rangle$ verir. Simetrik bir operatör eşleniğinin içindedir ve eşlenik almak kapsamaları ters çevirir, dolayısıyla $A \subset B \subset B^* \subset A^* = A$'dır. Buradan $B = A$ çıkar.

*Madde 3.* @prop:spub-integral önermesinin 3. maddesi gereğince, $f_t$ sınırlı fonksiyonuyla, $A U(t) = (\lambda f_t)(A)$'dır ve $|\lambda f_t(\lambda)| = |\lambda|$ olduğundan $D((\lambda f_t)(A)) = D(A)$'dır. Demek ki $U(t) x \in D(A)$, ancak ve ancak $x \in D(A)$ ise geçerlidir ve $U(t) A \subset (f_t \lambda)(A)$ kapsaması gereğince $x \in D(A)$ için $A U(t) x = (\lambda f_t)(A) x = U(t) A x$'tir. Son olarak $(U(t + h) x - U(t) x)/h = U(t) (U(h) x - x)/h \to U(t) i A x = i A U(t) x$'tir.
:::

Demek ki $x \in D(A)$ için $u(t) = e^{itA} x$ yörüngesi, $u(0) = x$ ile $u' = i A u$ denklemini çözer. $A = -H$ ile bu, $u' = -iHu = i \Delta u$, yani @thm:fpde-schrodinger teoreminin serbest Schrödinger denklemidir. @exr:ston-exp-multiplication, çarpma biçimi yoluyla önermenin ikinci bir ispatını verir.

::: example ex:ston-translations (Doğru üzerinde ötelemeler)
$L^2(\mathbb{R})$ üzerinde $(T(s) u)(x) = u(x + s)$ olsun; dönüşümü $e^{2\pi i s \xi} \hat u(\xi)$'dir. $H^1(\mathbb{R})$ üzerinde $P = -i \, d/dx$ olsun. @ex:spub-momentum gereğince $P$ öz-eşleniktir ve $f(P) = \mathcal{F}^{-1} M_{f(2\pi\xi)} \mathcal{F}$'dir, dolayısıyla $e^{isP}$, $e^{2\pi i s \xi}$ çarpanıdır; bu da $T(s)$'dir. @prop:ston-exp gereğince ötelemeler, üreteci $P$ olan güçlü sürekli bir üniter grup oluşturur: $(T(t) u - u)/t$ oranları $L^2$'de ancak ve ancak $u \in H^1(\mathbb{R})$ ise yakınsar ve limit $i P u = u'$'dür.

$u = \chi_{[0, 1]}$ ve $0 < |t| \le 1$ için $T(t) u - u$, ölçüsü $2|t|$ olan bir küme üzerinde $\pm 1$'dir, dolayısıyla oranın normu $(2/|t|)^{1/2} \to \infty$'dur. @fig:ston-generator bunu $e^{-\pi x^2}$ Gauss fonksiyonuyla karşılaştırır; onda normlar $\lVert u' \rVert = (\pi / \sqrt 2)^{1/2}$ değerine yakınsar.
:::

::: figure fig:ston-generator {fig=n12-ston-generator width=0.95}
(a) $u = e^{-\pi x^2}$ için $t = 0.5$, $0.2$ ve $0.05$'te $(T(t) u - u)/t$ oranları ve $u'$ (kesikli). (b) Bunların normları $t$'ye karşı ve $\chi_{[0, 1]}$ için olanlar; bu sonuncular $(2/t)^{1/2}$ gibi büyür.
:::

::: example ex:ston-rotations (Çemberin dönmeleri)
$\mathbb{T} = \mathbb{R} / 2\pi\mathbb{Z}$ olsun, $L^2(\mathbb{T})$ uzayı $d\theta / 2\pi$ ölçüsüyle alınsın ve $(R(s) f)(\theta) = f(\theta + s)$ olsun. @ex:spub-periodic örneği $\theta = 2\pi x$ ile $\mathbb{T}$'ye taşındığında, $H^1$'deki periyodik fonksiyonlar üzerindeki $A = -i \, d/d\theta$ operatörü öz-eşleniktir ve $A e_k = k e_k$ olan $e_k = e^{ik\theta}$ ortonormal tabanı vardır. Demek ki $E(\Omega) = \sum_{k \in \Omega} \langle e_k, \cdot \rangle e_k$ ve $e^{isA} e_k = e^{iks} e_k = R(s) e_k$'dir; buradan $R(s) = e^{isA}$ ve, $e^{2\pi i k} = 1$ olduğundan, $R(2\pi) = I$ çıkar; @fig:ston-group içindeki resim bir yörünge çizer.
:::

::: figure fig:ston-group {fig=n12-ston-group width=0.95}
(a) $f = e_1 + \frac i2 e_2$'nin yörüngesi, iki katsayısının gerçek kısımlarıyla, yani $0 \le s \le 2\pi$ için $(\cos s, -\frac12 \sin 2s)$ ile çizilmiştir. (b) $s = 0$, $\frac\pi3$ ve $\frac{2\pi}3$ için $\operatorname{Re} R(s) f$.
:::

Aynı argüman, bir $e^{itA}$ grubunun ancak ve ancak $\sigma(A) \subset \mathbb{Z}$ ise $2\pi$ periyotlu olduğunu gösterir; @exr:ston-oscillator-period bunu salınıcıya uygular.

::: check chk:ston-groups
1. $A$ öz-eşlenik ve $A x = \lambda x$ olsun. $e^{itA} x = e^{it\lambda} x$ olduğunu gösterin.
2. Bir $a$ gerçek sayısı için $U(t) = e^{iat} I$'nın üretecini ve bu üretecin tanım kümesini bulun.
:::
