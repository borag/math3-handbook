---
title: "Periyodik operatörler"
source: content/N12-spectral-theory/08-essential-spectrum/08-essp-periodic.md
source_hash: "ea6a0e94"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Periyodik bir potansiyel azalmaz ve spektrumu $[0, \infty)$ değildir. $v$, periyodu $p \ge 1$ olan gerçek bir dizi olsun ve şunu alın:
$$ (H u)(n) = u(n + 1) + u(n - 1) + v(n) u(n) \qquad (u \in \ell^2(\mathbb{Z})) . $$ {#eq:essp-jacobi}
$H$ sınırlı ve öz-eşleniktir. $L^2_p = L^2([0, 2\pi], \frac{d\theta}{2\pi}; \mathbb{C}^p)$ üzerinde
$$ (U u)(\theta)_j = \sum_{m \in \mathbb{Z}} u(j + mp) e^{-im\theta} \qquad (j = 0, \ldots, p - 1) , $$
olsun ve $H(\theta)$, köşegeninde $v(0), \ldots, v(p - 1)$, köşegenin yanında $1$ elemanları olan, $(0, p - 1)$ köşesine $e^{-i\theta}$ ve $(p - 1, 0)$ köşesine $e^{i\theta}$ eklenmiş $p \times p$ Hermitesel matris olsun. $p = 2$ için köşegen dışı elemanlar $1 + e^{-i\theta}$ ve $1 + e^{i\theta}$'dır; $p = 1$ için $H(\theta) = v(0) + 2 \cos \theta$'dır. $E_1(\theta) \le \cdots \le E_p(\theta)$, $H(\theta)$'nın özdeğerleri olsun.

::: theorem thm:essp-floquet-bloch (Floquet-Bloch ayrışımı)
1. $U$, $\ell^2(\mathbb{Z})$'den $L^2_p$ üzerine üniterdir ve $U H U^{-1}$, $H(\theta)$ ile çarpmadır.
2. Her $E_k$ süreklidir ve $B_k = E_k([0, 2\pi])$ kapalı aralıklarıyla $\sigma(H) = \sigma_{ess}(H) = \bigcup_{k=1}^p B_k$'dir.
:::

$U$ dönüşümüne **Floquet-Bloch ayrışımı** (Floquet-Bloch decomposition), $B_k$ aralıklarının her birine de $H$'nin bir **spektral bant**ı (spectral band) denir. İki bant birbirine değebilir ama örtüşemez, dolayısıyla spektrum en çok $p$ aralığın birleşimidir; aralarındaki açık aralıklar spektral aralıklardır.

::: proof
*Madde 1.* $\ell^2(\mathbb{Z})$, $j + p\mathbb{Z}$ sınıfları üzerinde desteklenen dizilerin uzaylarının ortogonal toplamıdır. Her sınıf üzerinde $m \mapsto u(j + mp)$, $\sum_m u(j + mp) e^{-im\theta}$ Fourier serisine gider; bu, @thm:ltwo-riesz-fischer gereğince $\ell^2(\mathbb{Z})$'den $L^2([0, 2\pi], \frac{d\theta}{2\pi})$ üzerine üniterdir. Demek ki $U$ üniterdir. Sonlu destekli $u$ ve $0 \le j < p - 1$ için $(Hu)(j + mp)$'nin $u(j + 1 + mp)$ terimi $(U u)_{j+1}$'i verir. $j = p - 1$ için bu terim $u(0 + (m + 1)p)$'dir ve $\sum_m u((m + 1)p) e^{-im\theta} = e^{i\theta} (U u)_0$'dır. Aynı biçimde $u(j - 1 + mp)$, $j > 0$ için $(U u)_{j-1}$'i, $j = 0$ için $e^{-i\theta} (U u)_{p-1}$'i verir. Demek ki yoğun bir küme üzerinde $U H u = H(\theta) U u$'dur; iki taraf da sınırlı olduğundan her yerde öyledir.

*Madde 2.* @cor:man-weyl gereğince $|E_k(\theta) - E_k(\theta')| \le \lVert H(\theta) - H(\theta') \rVert \le 2 |e^{i\theta} - e^{i\theta'}|$'dür, dolayısıyla $E_k$ süreklidir ve $B_k$ kapalı bir aralıktır. $\lambda \notin \bigcup_k B_k$ olsun. $\lambda$'nın $H(\theta)$'nın özdeğerlerine $d(\theta)$ uzaklığı $[0, 2\pi]$ üzerinde sürekli ve pozitiftir, dolayısıyla bir $\delta > 0$ minimumu vardır. O zaman $\lVert (H(\theta) - \lambda)^{-1} \rVert = 1/d(\theta) \le 1/\delta$'dır ve $(H(\theta) - \lambda)^{-1}$ ile çarpma, $U (H - \lambda) U^{-1}$'in sınırlı bir tersidir. Demek ki $\lambda \in \rho(H)$'dir.

Şimdi $w$, $H(\theta_0)$'ın birim özvektörü olmak üzere $\lambda = E_k(\theta_0)$ olsun. $I_n$, bir $m$ tam sayısı için $|\theta - \theta_0 - 2\pi m| < \frac1n$ olan $\theta \in [0, 2\pi]$'lerin kümesi, yani çemberin $\frac2n$ uzunluğunda bir yayı olsun ve $f_n = \sqrt{\pi n} \, \chi_{I_n} w$ olsun; dolayısıyla $\lVert f_n \rVert = 1$'dir. $H(\theta)$ sürekli ve $2\pi$ periyotlu olduğundan aşağıdaki supremum $0$'a yakınsar. $g \in L^2_p$ için $|\langle g, f_n \rangle| \le \lVert \chi_{I_n} g \rVert \to 0$'dır, dolayısıyla $f_n \rightharpoonup 0$'dır ve
$$ \lVert (H(\theta) - \lambda) f_n \rVert = \lVert \chi_{I_n} \sqrt{\pi n} \, (H(\theta) - H(\theta_0)) w \rVert \le \sup_{\theta \in I_n} \lVert H(\theta) - H(\theta_0) \rVert \to 0 . $$
Demek ki $U^{-1} f_n$, $H$ ve $\lambda$ için bir tekil Weyl dizisidir ve @thm:essp-weyl-criterion gereğince $\lambda \in \sigma_{ess}(H)$'dir.
:::

Bantlar, sonsuzda hiçbir koşul koymadan, $H u = E u$'nun $\mathbb{Z}$ üzerindeki çözümlerinden de bulunabilir. Böyle bir $u$, determinantı $1$ olan $M_n = \begin{pmatrix} E - v(n) & -1 \\ 1 & 0 \end{pmatrix}$ transfer matrisiyle $(u(n + 1), u(n)) = M_n (u(n), u(n - 1))$'i sağlar. Diskriminant, $p$. dereceden gerçek bir polinom olan $\Delta(E) = \operatorname{tr} (M_{p-1} \cdots M_0)$'dır. Bu kısımda $\Delta(E)$ hep diskriminanttır, Laplasyen değildir. $M_{p-1} \cdots M_0$ monodromisinin determinantı $1$'dir, dolayısıyla özdeğerleri, $\rho + 1/\rho = \Delta(E)$ olmak üzere, $\rho$ ve $1/\rho$'dur. $H(\theta)$'nın bir $w$ özvektörü, 1. maddenin hesabı gereğince, $u(n + p) = e^{i\theta} u(n)$ olan $u(j + mp) = e^{im\theta} w_j$ çözümünü verir; karşıtı da doğrudur. Demek ki $E \in \sigma(H(\theta))$, ancak ve ancak $e^{i\theta}$ monodrominin bir özdeğeriyse, yani $\Delta(E) = 2 \cos \theta$ ise geçerlidir ve
$$ \sigma(H) = \{ E \in \mathbb{R} : |\Delta(E)| \le 2 \} . $$ {#eq:essp-discriminant}

::: example ex:essp-period-two (Periyot iki)
$p = 2$ ve $a \in \mathbb{R}$ ile $v = (a, -a)$ olsun. $H(\theta)$'nın özdeğerleri $\pm (a^2 + |1 + e^{i\theta}|^2)^{1/2} = \pm (a^2 + 2 + 2\cos\theta)^{1/2}$'dir. $\theta$, $[0, 2\pi]$'yi dolaşırken $2 + 2\cos\theta$, $[0, 4]$'teki bütün değerleri alır, dolayısıyla
$$ \sigma(H) = \big[ -\sqrt{a^2 + 4}, -|a| \big] \cup \big[ |a|, \sqrt{a^2 + 4} \big] , $$
ve spektral aralık $(-|a|, |a|)$'dır (@fig:essp-bands). Diskriminant bununla uyuşur: $M_1 M_0$'ın izi $\Delta(E) = (E + a)(E - a) - 2 = E^2 - a^2 - 2$'dir ve $|\Delta(E)| \le 2$, $a^2 \le E^2 \le a^2 + 4$ demektir. $a = 0$ için iki bant $0$'da buluşur ve serbest $[-2, 2]$ bandını verir (@exr:essp-free-band).
:::

::: figure fig:essp-bands {fig=n12-essp-bands width=0.95}
(a) $a = 1$ için $H(\theta)$'nın $\pm (a^2 + 2 + 2\cos\theta)^{1/2}$ özdeğerleri, $\theta \in [0, 2\pi]$'ye göre, ve düşey eksen üzerinde taradıkları iki bant. (b) $a \in [0, 3]$'e göre @ex:essp-period-two örneğindeki bantlar, boyalı. $(-|a|, |a|)$ spektral aralığı $a$ ile doğrusal olarak açılır.
:::

$V$'nin $1$ periyotlu ve $[0, 1]$ üzerinde integrallenebilir olduğu, $L^2(\mathbb{R})$ üzerindeki $-\frac{d^2}{dx^2} + V$ için de aynısı, Floquet'nin teorisindeki gibi, diferansiyel denklemin bir periyot üzerindeki monodromisiyle geçerlidir [@floquet1883]. $u_1$ ve $u_2$, $u_1(0) = u_2'(0) = 1$ ve $u_1'(0) = u_2(0) = 0$ ile $-u'' + V u = E u$'nun çözümleri olsun ve $\Delta(E) = u_1(1) + u_2'(1)$ olsun. O zaman $\sigma = \{ E : |\Delta(E)| \le 2 \}$'dir; bu, aralarında spektral aralıklar bulunabilen sonsuz sayıda bandın birleşimidir ve spektrum yalnızca mutlak süreklidir [@reedsimon1978, Kısım XIII.16]. Bunu ispatsız veriyoruz.

$\alpha \sum_{n \in \mathbb{Z}} \delta(x - n)$ nokta etkileşimlerinin durumuna **Kronig-Penney modeli** (Kronig-Penney model) denir. Operatörü $H_\alpha$, $H^1(\mathbb{R})$ üzerindeki $\lVert u' \rVert^2 + \alpha \sum_{n \in \mathbb{Z}} |u(n)|^2$ formuna aittir. Her $\varepsilon > 0$ için $|u(n)|^2 \le \varepsilon \int_n^{n+1} |u'|^2 + (1 + \frac1\varepsilon) \int_n^{n+1} |u|^2$ olduğundan bu form her gerçek $\alpha$ için kapalı ve alttan sınırlıdır ve @thm:qfrm-representation uygulanır. @prop:krel-delta önermesindeki gibi, $u$ süreklidir ve her $n$ tam sayısında $u'(n+) - u'(n-) = \alpha u(n)$'dir. $E = k^2 > 0$ için $(0, 1)$ üzerinde $u_1 = \cos kx$ ve $u_2 = \frac{\sin kx}{k}$'dir ve $1$'deki sıçrama $u_2'(1)$'e $\alpha u_2(1)$ ekler. Demek ki $\Delta(E) = 2 \cos k + \frac{\alpha}{k} \sin k$'dir ve $\Delta(E) = 2 \cos\theta$ bant koşulu şöyle olur:
$$ \cos\theta = \cos k + \frac{\alpha}{2k} \sin k . $$ {#eq:essp-kronig-penney}
Bantlar, sağ tarafın $[-1, 1]$'de yattığı $k$'lerin kümeleridir (@fig:essp-kronig-penney). $k = m\pi$ yakınında sağ taraf $\pm 1$'e yakındır, dolayısıyla $\alpha > 0$ için her $k = m\pi$'nin yukarısında bir spektral aralık vardır ve $\frac{\alpha}{2k} \to 0$ olduğundan bu aralık $k$ büyürken küçülür.

::: figure fig:essp-kronig-penney {fig=n12-essp-kronig-penney width=0.95}
$\alpha = 5$ ve $0 < k \le 4\pi$ için $\cos k + \frac{\alpha}{2k} \sin k$ fonksiyonu; $[-1, 1]$ şeridi boyalıdır. Bantlar, eksen üzerinde, grafiğin şeritte yattığı $k$ aralıklarıdır; her biri sağda $k = m\pi$'de biter. $\pi$, $2\pi$ ve $3\pi$'nin yukarısındaki spektral aralıklar $k$ büyürken daralır.
:::

$v(n) = 2\lambda \cos(2\pi \omega n + \phi)$ ve irrasyonel $\omega$ ile hemen hemen Mathieu operatörü periyodik değildir ve spektrumu bir Cantor kümesi olabilir. N47 cildi bunu ele alır.

::: check chk:essp-periodic
1. $p = 1$ ve $v(0) = c$ için $\sigma(H)$'yi $H(\theta)$'dan ve $\Delta$'dan bulun.
2. @ex:essp-period-two örneğinde $\pm |a|$ ve $\pm \sqrt{a^2 + 4}$ bant uçlarına ulaşılan $\theta$'ları bulun.
:::
