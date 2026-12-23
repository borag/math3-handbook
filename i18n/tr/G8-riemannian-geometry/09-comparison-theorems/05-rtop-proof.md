---
title: "İspat"
source: content/G8-riemannian-geometry/09-comparison-theorems/05-rtop-proof.md
source_hash: "f5140cd4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

*Plan.* $\ell(t) = d(p, c(t))$ ve $y = \mathrm{md}_k \circ \ell$ olsun. $\ell$'nin pürüzsüz olduğu yerde @eq:rtop-md-hessian, $y'' + ky \le 1$ verir. Modelde eşitlik vardır (@eq:rtop-model-ode). Demek ki iki fonksiyonun $w$ farkı, $w(0) = 0$ ve $w'(0) \le 0$ ile, $w'' + kw \le 0$'ı sağlar ve Sturm'un fikri $w \le 0$ verir. Sorun, $c$'nin $p$'nin kesim noktaları kümesini kesebilmesidir. Orada $y$ pürüzsüz değildir. Ama pürüzsüz bir fonksiyon ona yukarıdan değer ve bu yeterlidir.

## Pürüzsüz olmayan fonksiyonlar için bir eşitsizlik

$y$, açık bir aralık üzerinde sürekli bir fonksiyon ve $k, m \in \mathbb{R}$ olsun. Her $t_0$ ve her $\varepsilon > 0$ için aşağıdaki geçerliyse *destek fonksiyonları anlamında* $y'' + ky \le m$ olduğunu söyleriz. $t_0$'ın yakınında, $C^2$ sınıfından, şunu sağlayan bir $z$ fonksiyonu vardır:
$$ z \ge y , \qquad z(t_0) = y(t_0) , \qquad z''(t_0) + kz(t_0) \le m + \varepsilon . $$ {#eq:rtop-support}
$C^2$ sınıfından bir $y$ fonksiyonu için bu, bilinen eşitsizliktir: o zaman $z - y$'nin $t_0$'da bir minimumu vardır, dolayısıyla $y''(t_0) \le z''(t_0)$'dır. $h$, $h'' + kh = m_1$ ile $C^2$ sınıfından ise $y - h$ eşitsizliği $m$ yerine $m - m_1$ ile sağlar.

::: lemma lem:rtop-minimum (Minimum ilkesi)
$0 < t_1 < D_k$ olsun ve $u$, $[0, t_1]$ üzerinde sürekli, $u(0) \ge 0$, $u(t_1) \ge 0$ ve $(0, t_1)$ üzerinde destek fonksiyonları anlamında $u'' + ku \le 0$ olsun. O zaman $u \ge 0$'dır.
:::

::: proof
$k$'nin yakınında bir $k_1 > k$ ve $t_1 + \tau < D_{k_1}$ olan küçük bir $\tau > 0$ seçin. O zaman $s(t) = \mathrm{sn}_{k_1}(t + \tau)$, $[0, t_1]$ üzerinde pozitiftir ve $s'' = -k_1 s$'dir. $u$'nun bir yerde negatif olduğunu varsayalım. O zaman $\frac{u}{s}$'nin bir $t_0 \in (0, t_1)$ noktasında bir $-\mu < 0$ minimumu vardır. $z$, $u$, $t_0$ ve $\varepsilon$ için @eq:rtop-support içindeki gibi olsun. $t_0$'ın yakınında $z + \mu s \ge u + \mu s \ge 0$'dır ve $t_0$'da eşitlik vardır. Dolayısıyla
$$ 0 \le (z + \mu s)''(t_0) \le \varepsilon - kz(t_0) - \mu k_1 s(t_0) = \varepsilon - \mu (k_1 - k) s(t_0) . $$
Küçük $\varepsilon$ için sağ taraf negatiftir. Bu bir çelişkidir.
:::

## Bir jeodezik boyunca uzaklık

::: proposition prop:rtop-support (Bir jeodezik boyunca uzaklık fonksiyonu)
$M$ tam ve bağlantılı, $n \ge 2$, $K \ge k$ ve $p \in M$ olsun. $c \colon [0, b] \to M$ birim hızlı bir jeodezik ve $\ell(t) = d(p, c(t))$ olsun ve $\ell < D_k$ olduğunu varsayalım. O zaman $y = \mathrm{md}_k \circ \ell$, $(0, b)$ üzerinde destek fonksiyonları anlamında $y'' + ky \le 1$'i sağlar.
:::

::: proof
$0 < t_0 < b$ ve $\ell_0 = \ell(t_0)$ olsun.

*$\ell_0 = 0$ durumu.* O zaman $c(t_0) = p$'dir ve $t_0$'ın yakınında $\ell(t) = |t - t_0|$'dır. Dolayısıyla $y(t) = \mathrm{md}_k(t - t_0)$'dır; bu pürüzsüzdür ve $y'' + ky = 1$'dir.

*Daha yakın bir nokta.* $\ell_0 > 0$ olsun. $\sigma \colon [0, \ell_0] \to M$, $p$'den $x_0 = c(t_0)$'a birim hızlı bir en kısa jeodezik olsun. $0 < \delta < \ell_0$, $p_1 = \sigma(\delta)$ ve $r_1 = d(p_1, \cdot)$ olsun (@fig:rtop-support). $\sigma$ jeodeziği $p_1$'den $x_0$'a en kısadır. $x_0$, $\sigma$ boyunca $p_1$'in kesim noktası olsaydı, $p_1$ ters yönde dolaşılan $\sigma$ boyunca $x_0$'ın kesim noktası olurdu (@exr:svar-cut-symmetric). Ama ters yönde dolaşılan $\sigma$, $p_1$'in ötesinde olan $p$'ye kadar en kısadır. Demek ki $x_0$, $\sigma$ boyunca $p_1$'in kesim noktasından önce gelir. @thm:svar-cut-domain gereğince $x_0 \notin \operatorname{Cut}(p_1)$'dir ve $r_1$, $x_0$'ın yakınında pürüzsüzdür.

*Destek fonksiyonu.* Üçgen eşitsizliği gereğince $t_0$'ın yakınında $\ell(t) \le \delta + r_1(c(t))$'dir ve $t_0$'da eşitlik vardır. Demek ki $z(t) = \mathrm{md}_k(\delta + r_1(c(t)))$, $t_0$'ın yakınında pürüzsüzdür, $z \ge y$ ve $z(t_0) = y(t_0)$'dır.

*İkinci türevi.* $\rho = \ell_0 - \delta = r_1(x_0)$ ve $\lambda = (r_1 \circ c)'(t_0) = \langle \operatorname{grad} r_1, c'(t_0) \rangle$ olsun. @thm:rtop-hessian gereğince $(r_1 \circ c)''(t_0) \le \frac{\mathrm{cs}_k(\rho)}{\mathrm{sn}_k(\rho)} (1 - \lambda^2)$'dir. Dolayısıyla
$$ z''(t_0) \le \mathrm{cs}_k(\ell_0) \lambda^2 + \mathrm{sn}_k(\ell_0) \frac{\mathrm{cs}_k(\rho)}{\mathrm{sn}_k(\rho)} (1 - \lambda^2) , $$
ve toplam formülü gereğince $\mathrm{sn}_k(\ell_0) \, \mathrm{cs}_k(\rho) = \mathrm{cs}_k(\ell_0) \, \mathrm{sn}_k(\rho) + \mathrm{sn}_k(\ell_0 - \rho)$'dur. @eq:rtop-cs ile şunu elde ederiz:
$$ z''(t_0) + kz(t_0) \le \mathrm{cs}_k(\ell_0) + k \, \mathrm{md}_k(\ell_0) + \frac{\mathrm{sn}_k(\delta)}{\mathrm{sn}_k(\ell_0 - \delta)} = 1 + \frac{\mathrm{sn}_k(\delta)}{\mathrm{sn}_k(\ell_0 - \delta)} . $$ {#eq:rtop-error}
Son terim, daha yakın noktanın bedelidir. $\delta$ ile birlikte $0$'a gider.
:::

::: figure fig:rtop-support {fig=g8-rtop-support width=1.0}
(a) $p = (0, 0)$ ve $c(t) = (t, 0.3)$ jeodeziği ile $\mathbb{R}^2/(\mathbb{Z} \times \{0\})$ düz silindiri. $t_0 = \frac12$'de $c$, $p$'nin kesim noktaları kümesiyle (kesikli) karşılaşır ve $c(t_0)$'a iki en kısa jeodezik götürür. $p_1$ noktası bunlardan birinin üzerindedir. (b) $y = \frac12 d(p, c(t))^2$ fonksiyonunun (kalın) $t_0$'da bir köşesi vardır. $t_0$'ın yakınında, $\delta = 0.1$ ve $\delta = 0.2$ için $z$ fonksiyonları pürüzsüzdür, $t_0$'da $y$'ye değer ve hiçbir zaman ondan küçük değildir.
:::

Bir kesim noktasında $y$'nin köşesi, resimdeki gibi, yukarıyı gösterir. Yukarıdan bir desteğin var olmasının nedeni budur. $K \le k$ için aşağıdan bir destek gerekirdi ve bir kesim noktasında böyle bir destek yoktur.

## İspatın sonu

::: proof (@thm:rtop-toponogov teoreminin ispatı)
@sec:rtop-statement kısmında gösterildiği gibi 1\. madde yeter. $p$, $q$, $\gamma$, $c$, $a$, $b$, $\alpha$ oradaki gibi ve $\ell(t) = d(p, c(t))$ olsun. $a = 0$ ise $p = q$'dur ve $\ell(b) \le b = \operatorname{side}_k(0, b, \alpha)$'dır. Öyleyse $a > 0$ olsun.

*Adım 1. Önce $a$, $b$ ve $\ell$, $D_k$'den küçük olsun.* $y = \mathrm{md}_k \circ \ell$, $\hat{y}(t) = \mathrm{md}_k(\operatorname{side}_k(a, t, \alpha))$ ve $w = y - \hat{y}$ olsun. @prop:rtop-support ve @eq:rtop-model-ode gereğince $(0, b)$ üzerinde destek fonksiyonları anlamında $w'' + kw \le 0$'dır ve $w(0) = 0$'dır. $w \le 0$ olduğunu iddia ediyoruz.

*Başlangıçtaki eğim.* $0 < s < \min(a, \operatorname{inj}(q))$ olsun. O zaman $q \notin \operatorname{Cut}(\gamma(s))$'dir (@exr:svar-cut-symmetric). Dolayısıyla küçük $t$ için $\eta(t) = d(\gamma(s), c(t))$ fonksiyonu pürüzsüzdür ve $\eta'(0) = -\cos\alpha$'dır, çünkü $d(\gamma(s), \cdot)$'nin $q$'daki gradyanı $-\gamma'(0)$'dır. $\gamma$'nın $\gamma(s)$'den $p$'ye kalan parçasının uzunluğu $a - s$'dir. Dolayısıyla
$$ \ell(t) \le (a - s) + \eta(t) = a - t \cos\alpha + O(t^2) . $$ {#eq:rtop-initial}
Buradan $y(t) \le \mathrm{md}_k(a) - t \, \mathrm{sn}_k(a) \cos\alpha + O(t^2)$ çıkar. @eq:rtop-model-ode gereğince öyle bir $C$ sabiti vardır ki küçük $t$ için $w(t) \le Ct^2$'dir.

*Karşılaştırma.* Bir $t_1 \in (0, b]$ için $w(t_1) > 0$ olduğunu varsayalım. $\mu = w(t_1)/\mathrm{sn}_k(t_1) > 0$ ve $[0, t_1]$ üzerinde $u = w - \mu \, \mathrm{sn}_k$ olsun. O zaman $u(0) = u(t_1) = 0$'dır ve destek fonksiyonları anlamında $u'' + ku \le 0$'dır. @lem:rtop-minimum gereğince $u \ge 0$'dır. Dolayısıyla küçük $t$ için $\mu \, \mathrm{sn}_k(t) \le w(t) \le Ct^2$'dir. Bu yanlıştır, çünkü $\mathrm{sn}_k(t) = t + O(t^3)$'tür.

Demek ki $\mathrm{md}_k(\ell(b)) \le \mathrm{md}_k(\operatorname{side}_k(a, b, \alpha))$'dır. $\mathrm{md}_k$, $[0, D_k]$ üzerinde arttığından bu, iddiadır.

*Adım 2. Genel durum.* $k \le 0$ için adım 1 yeterlidir. $k > 0$ olsun. @thm:svar-bonnet-myers gereğince $a \le D_k$ ve $\ell \le D_k$'dir; $b \le D_k$ ise bir varsayımdır. $0 < k_1 < k$ olsun. O zaman $K \ge k_1$'dir ve $a$, $b$ ve $\ell$, $D_{k_1}$'den küçüktür. Adım 1 ve @eq:rtop-cosines gereğince
$$ \mathrm{md}_{k_1}(\ell(b)) \le \mathrm{md}_{k_1}(a - b) + \mathrm{sn}_{k_1}(a) \, \mathrm{sn}_{k_1}(b) \, (1 - \cos\alpha) . $$
İki taraf da $k_1$'e göre süreklidir. $k_1 \to k$ için $\mathrm{md}_k(\ell(b)) \le \mathrm{md}_k(\operatorname{side}_k(a, b, \alpha))$ elde ederiz ve iddia önceki gibi çıkar.
:::

İspat, $\gamma$'nın en kısa olmasını yalnızca @eq:rtop-initial içindeki $\ell(0) = a$ için ve $k > 0$ ise $a \le D_k$ için kullanır.

::: check chk:rtop-proof
1. İspat $n \ge 2$ olmasını nerede kullanır?
2. $u$, $\mathbb{R}$ üzerinde sürekli ve destek fonksiyonları anlamında $u'' \le 0$ olsun. @lem:rtop-minimum ile $u$'nun içbükey olduğunu gösterin.
3. @prop:rtop-support içinde neden her $t_0$'da $z = \mathrm{md}_k(d(p, c(t)))$'nin kendisini almıyoruz?
:::
