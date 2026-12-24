---
title: "Alıştırmalar"
source: content/N12-spectral-theory/06-quadratic-forms/exercises.md
source_hash: "11bc5ebf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:qfrm-multiplication {level=1}
$\mu$, $X$ üzerinde σ-sonlu ve $g \ge 0$ ölçülebilir olsun. $Q(q) = \{ u \in L^2 : g^{1/2} u \in L^2 \}$ üzerinde $q(u) = \int g |u|^2 \, d\mu$ olsun. $q$'nun kapalı olduğunu ve operatörünün, maksimal tanım kümesi $\{ u : g u \in L^2 \}$ üzerindeki $M_g$ olduğunu gösterin. $C = \{ u \in L^2 : u = 0 \text{, şurada: } g > n, \text{ bir } n \text{ için} \}$ kümesinin formun bir öz tanım kümesi olduğunu gösterin.
:::

::: exercise exr:qfrm-c1-closure {level=1}
$C^1[0, 1] \subset L^2(0, 1)$ üzerinde $q(u) = \int_0^1 |u'|^2$ olsun. $q$'nun kapatılabilir olduğunu ve kapanışının @ex:qfrm-interval-forms örneğinin $q_N$ formu olduğunu, dolayısıyla operatörünün Neumann operatörü olduğunu gösterin. $q$'nun $\{ u \in C^1[0, 1] : u(0) = u(1) = 0 \}$ kümesine kısıtlamasının kapanışının $q_D$ olduğunu gösterin.
:::

::: exercise exr:qfrm-half-line-friedrichs {level=1}
$C_c^\infty(0, \infty) \subset L^2(0, \infty)$ üzerinde $S = -\frac{d^2}{dx^2}$ olsun. $S \ge 0$ olduğunu, $q_S$'nin kapanışının form tanım kümesinin $\{ u \in H^1(0, \infty) : u(0) = 0 \}$ olduğunu ve $S$'nin Friedrichs genişlemesinin Bölüm 4'ün $A_D^{+}$ operatörü olduğunu gösterin. Negatif olmayan hangi genişlemenin $u'(0) = 0$ Neumann koşulu vardır ve formu nedir?
:::

::: exercise exr:qfrm-robin-large {level=1}
$\lambda_1(h)$, @ex:qfrm-interval-forms örneğindeki Robin operatörünün birinci özdeğeri olsun. $\lambda_1(h)$'nin $h \ge 0$ ile arttığını ve en çok $\pi^2$ olduğunu formlardan gösterin. Çift olan $\cos k (x - \frac12)$ özfonksiyonu $k \tan \frac k2 = h$ denklemini verir. $k = \pi - \delta$ koyun ve şunu gösterin:
$$ \lambda_1(h) = \pi^2 - \frac{4\pi^2}{h} + O(h^{-2}) \qquad (h \to \infty) . $$
$h = 10$ için $6.9047$ ve $h = 100$ için $9.4865$ ile karşılaştırın.
:::

::: exercise exr:qfrm-lsc-weak {level=2}
@prop:qfrm-lower-semicontinuous önermesini, dışbükey bileşimler yerine zayıf kompaktlıkla yeniden ispatlayın. $q$ kapalı ve $m$ ile alttan sınırlı olsun ve $\liminf q(u_n) = c < \infty$ ile $\mathcal{H}$'de $u_n \to u$ olsun. $q(u_n) \to c$ olan, form normunda sınırlı bir alt diziye geçin ve bir $v$ zayıf limiti bulmak için $Q(q)$ Hilbert uzayında @thm:wtop-reflexive-ball teoreminin 2. maddesini kullanın. $v = u$ olduğunu gösterin ve $Q(q)$'nun normu için @cor:wtop-lower-semicontinuous sonucunu kullanın. Sonra karşıtı ispatlayın: alttan yarı sürekli bir form kapalıdır.
:::

::: exercise exr:qfrm-domain-inclusion {level=2}
@prop:qfrm-domain-inclusion önermesini ispatlayın. $0$ ile genişletmenin $C_c^\infty(U)$'yu, $H^1(\mathbb{R}^n)$'deki normlar aynı kalarak, $C_c^\infty(V)$ içine götürdüğünü gösterin ve kapanışlara geçin. Sonra @thm:qfrm-representation teoreminin 1. maddesini kullanın. Ayrıca, $U \subset V$ olmasının eşitsizliği vermesi anlamında $\inf \sigma(-\Delta_U)$'nun $U$'nun azalan bir fonksiyonu olduğunu ve $U \ne V$ için eşitliğin sağlanabileceğini gösterin.
:::

::: exercise exr:qfrm-neumann-box {level=2}
@prop:qfrm-neumann-box önermesini ispatlayın. 1. madde için bir aralığa indirgeyin ve periyodu $2a$ olan çift genişlemeyi kullanın. 2. madde için $k_j \ge 1$ olsun ve $s_{k,j}$, $\cos(k_j \pi x_j / a_j)$ çarpanının yerine $\sin(k_j \pi x_j / a_j)$ konmuş $c_k$ olsun. $u \in H^1(R)$ için $\langle s_{k,j}, \partial_j u \rangle = -(k_j \pi / a_j) \langle c_k, u \rangle$ olduğunu ve $k_j \ge 1$ olan $s_{k,j}$'lerin başka bir ortonormal taban oluşturduğunu gösterin. 3. madde için @exr:qfrm-multiplication ile karşılaştırın.
:::

::: exercise exr:qfrm-half-line-robin {level=2}
Gerçek $\alpha$ için, $H^1(0, \infty)$ üzerinde $q(u) = \int_0^\infty |u'|^2 + \alpha |u(0)|^2$ olsun. $\varepsilon > 0$ için $|u(0)|^2 \le \varepsilon \lVert u' \rVert^2 + \varepsilon^{-1} \lVert u \rVert^2$ olduğunu gösterin ve $q$'nun kapalı ve alttan sınırlı olduğu sonucunu çıkarın. Operatörünün, $u'(0) = \alpha u(0)$ koşuluyla $-u''$ olduğunu gösterin. $\alpha < 0$ için $e^{\alpha x}$'in, özdeğeri $-\alpha^2$ olan bir özfonksiyon olduğunu ve $q(u) \ge -\alpha^2 \lVert u \rVert^2$ olduğunu gösterin.
:::

::: exercise exr:qfrm-form-sum {level=2}
$q_1 \ge m_1$ ve $q_2 \ge m_2$, operatörleri $A_1$ ve $A_2$ olan kapalı formlar olsun. $Q(q_1) \cap Q(q_2)$ üzerindeki $q = q_1 + q_2$'nin kapalı ve $m_1 + m_2$ ile alttan sınırlı olduğunu gösterin. $Q(q_1) \cap Q(q_2)$ yoğunsa $q$'nun operatörü $A_1 \dotplus A_2$ *form toplamıdır*. $A_1 + A_2 \subset A_1 \dotplus A_2$ olduğunu gösterin. $V \ge 0$, $\mathbb{R}^n$ üzerinde, sınırlı kümelerde integrallenebilir olan ölçülebilir bir fonksiyon olsun. $D(-\Delta) \cap D(M_V)$, $\{0\}$ olabildiği hâlde $-\Delta \dotplus M_V$'nin tanımlı olduğunu gösterin.
:::

::: exercise exr:qfrm-ball {level=3}
$B$, $\mathbb{R}^n$'deki birim yuvar olsun. $B$'nin içine bir küp, çevresine de bir küp koyun ve @prop:qfrm-domain-inclusion ile @ex:qfrm-box kullanarak şunu gösterin:
$$ \frac{n \pi^2}{4} \le \lambda_1(B) \le \frac{n^2 \pi^2}{4} . $$
$n = 2$ için @ex:qfrm-disk örneğinin $j_{0,1}^2 \approx 5.7832$ gerçek değeriyle karşılaştırın. Hangi sınır daha yakındır ve neden?
:::

::: exercise exr:qfrm-punctured-disk {level=3}
$D$ birim disk, $k \ge 1$ için $p_k = (2^{-k}, 0)$ ve $U = D \setminus (\{0\} \cup \{ p_k : k \ge 1 \})$ olsun; bu, sınırı sonsuz olan açık bir kümedir. $Q_U = Q_D$ ve $-\Delta_U = -\Delta_D$ olduğunu gösterin. @ex:qfrm-punctured örneğinin kesme fonksiyonlarını kullanın: önce $0$'ın bir komşuluğunu, sonra da destekte kalan sonlu sayıda $p_k$ noktasını çıkarın.
:::

::: exercise exr:qfrm-krein-zero {level=3}
$A_K$, @ex:qfrm-krein-interval örneğinin operatörü olsun. $A_K$'nin simetrik ve $\ge 0$ olduğunu ve $\ker A_K$'nin $1$ ve $x$ tarafından gerildiğini, kısmi integrasyonla doğrudan gösterin. $z = -1$ için $A_K - z$'nin örten olduğunu, dolayısıyla $A_K$'nin öz-eşlenik olduğunu gösterin. Bütün özdeğerleri bulun: tek olan $\sin k (x - \frac12)$ özfonksiyonlarının $\tan \frac k2 = \frac k2$ koşulunu gerektirdiğini gösterin ve birinci $k \approx 8.9868$ kökünü ikiye bölme yöntemiyle bulun.
:::

::: exercise exr:qfrm-interval-positivity {level=3}
@thm:qfrm-beurling-deny teoreminin 2. maddesi ve $q_D$ formuyla, $e^{-tA_D}$'nin $L^2(0, 1)$ üzerinde pozitifliği koruduğunu gösterin. $e^{-tA_D}$'nin çekirdeğini $2 \sum_{k \ge 1} e^{-k^2 \pi^2 t} \sin k\pi x \sin k\pi y$ serisi olarak yazın. Küçük $t$ için pozitifliği seriden neden açıkça görülmez? Büyük $t$ için bunu birinci terimden gösterin.
:::

::: exercise exr:qfrm-half-square {level=3}
$T = \{ (x, y) : 0 < y < x < \pi \}$, $W = (0, \pi)^2$ karesinin köşegenin altındaki yarısı olsun. $u = \sin x \sin 2y - \sin 2x \sin y$'nin $\partial T$ üzerinde $0$ olduğunu, $-\Delta u = 5 u$ olduğunu ve $T$'de $u \ne 0$ olduğunu gösterin. $v$, $-\Delta_T$'nin bir özfonksiyonu olsun ve onu $v(y, x) = -v(x, y)$ ile $W$'ye genişletin. Genişlemenin $Q_W$'de olduğunu ve $-\Delta_W$'nin bir özfonksiyonu olduğunu gösterin ve $\lambda_1(T) = 5$ sonucunu çıkarın.
:::

::: exercise exr:qfrm-friedrichs1934 {level=4 source=friedrichs1934}
Friedrichs, kendi genişlemesini formların dili olmadan kurdu [@friedrichs1934]. $S$, $S \ge 1$ olan yoğun tanımlı ve simetrik bir operatör olsun.

1. $D(S)$ üzerinde $[u, v] = \langle u, S v \rangle$ olsun. Bunun, $[u, u] \ge \lVert u \rVert^2$ olan bir iç çarpım olduğunu gösterin ve $\mathcal{K}$ tamlama olsun.
2. $D(S)$'nin $\mathcal{H}$ içine kapsama dönüşümünün, birebir sınırlı bir $\mathcal{K} \to \mathcal{H}$ dönüşümüne genişlediğini gösterin. Birebirlik için, $u_n$, $\mathcal{H}$'de $u_n \to 0$ olmak üzere $[\cdot, \cdot]$ için Cauchy olsun ve $[u_n, u_n] = [u_n, u_n - u_m] + \langle S u_n, u_m \rangle$ eşitliğini kullanın.
3. $f \in \mathcal{H}$ için $Gf \in \mathcal{K}$, $w \in \mathcal{K}$ için $[w, Gf] = \langle w, f \rangle$ eşitliğini sağlasın. $G$'nin $\mathcal{H}$ üzerinde sınırlı, birebir ve öz-eşlenik olduğunu ve $A = G^{-1}$'in $S$'yi genişlettiğini gösterin.
4. $A$'nın @thm:qfrm-friedrichs teoreminin $A_F$ operatörü olduğunu gösterin.
:::

::: exercise exr:qfrm-beurlingdeny1958 {level=4 source=beurlingdeny1958}
Beurling ve Deny, değerlerin büzülmeleriyle çalıştı [@beurlingdeny1958]. $\mathcal{H} = L^2(X, \mu)$ olsun ve $q \ge 0$, operatörü $A$ olan, $u \in Q(q)$ için $\bar u \in Q(q)$ ve $q(\bar u) = q(u)$ eşitliğini sağlayan kapalı bir form olsun. Her gerçek $u \in Q(q)$ için $\min(u, 1)$ fonksiyonunun $Q(q)$'da olduğunu ve $q(\min(u, 1)) \le q(u)$ olduğunu varsayalım.

1. $\lambda > 0$ ve $f$, $f \le 1$ olan gerçek bir fonksiyon olsun ve $u = \lambda (\lambda + A)^{-1} f$ olsun. $u$'nun $Q(q)$ üzerinde $J(w) = q(w) + \lambda \lVert w - f \rVert^2$'yi minimum yaptığını gösterin.
2. $J(\min(u, 1)) \le J(u)$ olduğunu gösterin ve $u \le 1$ sonucunu çıkarın.
3. $L^2$'deki gerçek $f \le 1$ için $e^{-tA} f \le 1$ olduğunu @prop:ston-euler ile gösterin. $q$, @thm:qfrm-beurling-deny teoreminin 2. maddesindeki koşulu da sağlıyorsa $0 \le f \le 1$ olmasının $0 \le e^{-tA} f \le 1$ verdiği sonucunu çıkarın. İki varsayımı da bu bölümün $q_D$ ve $q_U$ formları için kontrol edin.
:::

::: exercise exr:qfrm-lshape-compute {level=2 compute=true}
`examples/N12/forms` paketinin `FirstEigenvalue` fonksiyonuyla, L biçimli bölgenin birinci $\lambda_\ell$ özdeğerini $\ell = \frac18, \frac1{16}, \frac1{32}, \frac1{64}$ ağ aralıkları için hesaplayın. $p$ hızını $2^p \approx (\lambda_{2\ell} - \lambda_\ell) / (\lambda_\ell - \lambda_{\ell/2})$'den tahmin edin ve $\frac43$ ile karşılaştırın. Sonra ekstrapolasyon yapın: $\lambda_\ell \approx \lambda + c \ell^p$ ise $\lambda \approx \lambda_\ell - (\lambda_{2\ell} - \lambda_\ell) / (2^p - 1)$ olduğunu gösterin ve sonucu $9.6397238440$ ile karşılaştırın. Aynısını, $p = 2$ olan birim kare için yapın.
:::

::: exercise exr:qfrm-lax-milgram {level=2 lean=true}
`V` gerçek bir Hilbert uzayı ve `B : V →L[ℝ] V →L[ℝ] ℝ`, `IsCoercive B` koşulunu sağlayan sınırlı bir çift doğrusal form olsun. Bu, @thm:qfrm-representation teoreminin sınırlı durumudur. Her `f : V` için, bütün `v`'ler için `B u v = ⟪f, v⟫` olan yalnız bir `u : V` bulunduğunu, `IsCoercive.continuousLinearEquivOfBilin` ve onun `continuousLinearEquivOfBilin_apply` lemmasını kullanarak, Mathlib ile Lean'de ispatlayın.
:::

## Konuşalım

- Bir sınıf arkadaşınıza, bir formun neden operatöründen daha az türev gerektirdiğini açıklayın.
- Hangi sınır koşulları bir form tanım kümesine konabilir ve hangilerinin doğal olması gerekir?
- L biçimli bölgenin köşesi, kesin değer olmadan, sonlu elemanlar yönteminin verdiği sayılardan nasıl görülebilir?
- Proje: merkezden bir kenarın ortasına giden bir yarığı olan $(-1, 1)^2$ karesi için bir `Grid` kurun ve `FirstEigenvalue`'nun hızını ölçün. $\frac23$'ün yerini hangi üs alır?
