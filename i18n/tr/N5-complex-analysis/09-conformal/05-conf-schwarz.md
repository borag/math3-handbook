---
title: Schwarz lemması
source: content/N5-complex-analysis/09-conformal/05-conf-schwarz.md
source_hash: "9bb693a0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Maksimum modül ilkesi, bir bölgenin içindeki bir fonksiyonu sınırdaki değerleriyle sınırlar. $0$'ı sabit tutan ve diski kendi içine götüren dönüşümlerde bu sınırın keskin bir biçimi vardır. İspatı kısadır ve çok kullanımı vardır.

::: theorem thm:conf-schwarz-lemma (Schwarz lemması)
$f \colon \mathbb{D} \to \mathbb{D}$ holomorf olsun ve $f(0) = 0$ olsun. O zaman şu eşitsizlikler sağlanır:
$$ |f(z)| \le |z| \quad \text{şu değerlerin her biri için: } z \in \mathbb{D} , \qquad |f'(0)| \le 1 . $$ {#eq:conf-schwarz}
Sıfırdan farklı bir $z_0$ için $|f(z_0)| = |z_0|$ ise ya da $|f'(0)| = 1$ ise, bir gerçek $\theta$ için $f(z) = e^{i\theta} z$ olur.
:::

::: proof
@thm:cif-analytic gereğince $\mathbb{D}$ üzerinde $f(z) = \sum_{n \ge 1} c_n z^n$ yazılır. $f(0) = 0$ olduğundan sabit terim yoktur. Bu yüzden $g(z) = \sum_{n \ge 1} c_n z^{n-1}$ fonksiyonu $\mathbb{D}$ üzerinde holomorftur. Burada $z \ne 0$ için $g(z) = \frac{f(z)}{z}$ ve $g(0) = c_1 = f'(0)$ olur. $0 < r < 1$ alın. $|f| < 1$ olduğundan $|z| = r$ çemberi üzerinde $|g(z)| < \frac{1}{r}$ olur. @cor:cif-maximum-boundary ile aynı sınır $|z| \le r$ kapalı diskinde de geçerlidir. $z$'yi sabitleyin ve $r \to 1$ yapın: o zaman $|g(z)| \le 1$ olur ve bu, @eq:conf-schwarz eşitsizliğidir.

Sıfırdan farklı bir $z_0$ için $|f(z_0)| = |z_0|$ ise ya da $|f'(0)| = 1$ ise, $|g|$ en büyük değeri olan $1$'i $\mathbb{D}$ içindeki bir noktada alır. Maksimum modül ilkesine (@thm:cif-maximum-modulus) göre $g$ modülü $1$ olan bir sabittir. Böylece $g = e^{i\theta}$ ve $f(z) = e^{i\theta} z$ olur.
:::

::: lean thm:conf-schwarz-lemma
:::

@thm:conf-schwarz-lemma ile verilen sonuca **Schwarz lemması** (Schwarz lemma) denir. @fig:conf-schwarz bunu diski kendi içine götüren bir dönüşüm için gösteriyor: her $|z| = r$ çemberi, aynı çemberin içinde kalan bir eğriye gider.

::: figure fig:conf-schwarz {fig=n5-conf-schwarz width=0.45}
$|z| = 0.3, 0.6, 0.9$ çemberleri (kesikli) ve bunların $f(z) = z \frac{z + 0.5}{1 + 0.5 z}$ altındaki görüntüleri. Bu $f$, $\mathbb{D}$'yi $\mathbb{D}$'nin içine götürür ve $f(0) = 0$'dır. Üç çember üzerinde $|f|$'nin en büyük değerleri $0.209$, $0.508$ ve $0.869$'dur ve $r > 0$ noktalarında alınır. Burada $f'(0) = 0.5$'tir.
:::

## Diskin otomorfizmaları

::: theorem thm:conf-disc-automorphisms (Diskin otomorfizmaları) {lean="none: needs the lemma of Schwarz for a map and for its inverse and the case of equality; the proof is long"}
$\mathbb{D}$'nin otomorfizmaları şu dönüşümlerdir:
$$ f(z) = e^{i\theta} \frac{z - a}{1 - \bar a z} , \qquad a \in \mathbb{D}, \quad \theta \in \mathbb{R} . $$ {#eq:conf-disc-automorphisms}
Özel olarak $\mathbb{D}$'nin her otomorfizması bir Möbius dönüşümüdür ve $0$'ı sabit tutan bir otomorfizma bir dönmedir.
:::

::: proof
Bu dönüşümler @prop:conf-phi gereğince otomorfizmadır. $f$, $\mathbb{D}$'nin bir otomorfizması olsun ve $a = f^{-1}(0)$ alın. O zaman $g = f \circ \varphi_{-a}$ bir otomorfizmadır ve $g(0) = f(a) = 0$ olur. $g$ ve $g^{-1}$ için Schwarz lemması $|g(z)| \le |z|$ ve $|z| = |g^{-1}(g(z))| \le |g(z)|$ verir. Böylece her $z$ için $|g(z)| = |z|$ olur ve eşitlik durumuna göre $g(z) = e^{i\theta} z$ bulunur. Sonra $f = g \circ \varphi_a = e^{i\theta} \varphi_a$ olur.
:::

İspat, lemmanın genelde nasıl kullanıldığını gösterir: önce bir $\varphi_a$ dönüşümüyle bir noktayı $0$'a taşıyın, sonra lemmayı uygulayın. Aynı adımlar, sabit nokta içermeyen bir lemma biçimi verir.

## Schwarz-Pick lemması

::: theorem thm:conf-schwarz-pick (Schwarz-Pick lemması)
$f \colon \mathbb{D} \to \mathbb{D}$ holomorf olsun. Her $z, w \in \mathbb{D}$ için şu eşitsizlikler sağlanır:
$$ \left| \frac{f(z) - f(w)}{1 - \overline{f(w)} f(z)} \right| \le \left| \frac{z - w}{1 - \bar w z} \right| , \qquad \frac{|f'(z)|}{1 - |f(z)|^2} \le \frac{1}{1 - |z|^2} . $$ {#eq:conf-schwarz-pick}
Birinci eşitsizlikte $z \ne w$ olan bir çift için ya da ikincisinde bir $z$ için eşitlik varsa, $f$ diskin bir otomorfizmasıdır ve eşitlik her yerde geçerlidir.
:::

::: proof
$w$'yi sabitleyin ve $g = \varphi_{f(w)} \circ f \circ \varphi_{-w}$ alın. Bu $g$, $\mathbb{D}$'yi $\mathbb{D}$'nin içine götürür ve $g(0) = \varphi_{f(w)}(f(w)) = 0$ olur. Schwarz lemmasına göre $|g(\zeta)| \le |\zeta|$ olur. $\zeta = \varphi_w(z)$ koyun. O zaman $g(\zeta) = \varphi_{f(w)}(f(z))$ olur ve eşitsizlik $|\varphi_{f(w)}(f(z))| \le |\varphi_w(z)|$ biçimini alır. Bu, @eq:conf-schwarz-pick içindeki birinci eşitsizliktir. İkinci eşitsizlik için $|g'(0)| \le 1$ eşitsizliğini ve @eq:conf-phi-derivative ile zincir kuralını kullanın:
$$ g'(0) = \varphi_{f(w)}'(f(w)) \, f'(w) \, \varphi_{-w}'(0) = \frac{f'(w) (1 - |w|^2)}{1 - |f(w)|^2} . $$
Eşitlik durumunda Schwarz lemmasına göre $g$ bir dönmedir, bu yüzden $f = \varphi_{-f(w)} \circ g \circ \varphi_w$ bir otomorfizmadır.
:::

::: lean thm:conf-schwarz-pick
:::

Yukarıdaki **Schwarz-Pick lemması** (Schwarz-Pick lemma), $\rho(z, w) = \big| \frac{z - w}{1 - \bar w z} \big|$ niceliğinin diski kendi içine götüren holomorf dönüşümler altında büyümediğini ve otomorfizmaların onu koruduğunu söyler. İkinci biçim uzunlukları ölçer: $z$ noktasında Öklid uzunluğu $\ell$ olan kısa bir eğrinin “büyüklüğü” $\frac{2 \ell}{1 - |z|^2}$'dir ve holomorf dönüşümler bunu artırmaz. $2$ çarpanı, geometrinin eğriliğini $-1$ yapan bir kabuldür.

## Hiperbolik uzaklık

::: definition def:conf-hyperbolic-distance (Hiperbolik uzaklık)
$\mathbb{D}$ üzerindeki **hiperbolik uzaklık** (hyperbolic distance) şudur:
$$ d(z, w) = \log \frac{1 + \rho(z, w)}{1 - \rho(z, w)} = 2 \operatorname{artanh} \rho(z, w) , \qquad \rho(z, w) = \left| \frac{z - w}{1 - \bar w z} \right| . $$ {#eq:conf-hyperbolic-distance}
:::

::: lean def:conf-hyperbolic-distance
:::

$0 \le r < 1$ için $d(0, r) = \log \frac{1 + r}{1 - r}$ bulunur ve bu, $r \to 1$ iken sonsuza ıraksar. Yani birim çember, diskin her noktasından sonsuz uzaktadır. Aynı sayı, $[0, r]$ doğru parçasının hiperbolik uzunluğu olan $\int_0^r \frac{2 \, dt}{1 - t^2}$ integralidir. $d(z, w)$'nin, $z$'den $w$'ye giden eğrilerin hiperbolik uzunluklarının en küçüğü, yani en küçük $\int_\gamma \frac{2 |dz|}{1 - |z|^2}$ olduğu ve $d$'nin $\mathbb{D}$ üzerinde bir [[metric]] olduğu gösterilebilir. Bu bilgileri ispatsız kullanırız.

::: corollary cor:conf-hyperbolic-contraction (Holomorf dönüşümler uzaklıkları artırmaz)
$f \colon \mathbb{D} \to \mathbb{D}$ holomorf olsun. O zaman her $z, w \in \mathbb{D}$ için $d(f(z), f(w)) \le d(z, w)$ olur. $\mathbb{D}$'nin otomorfizmaları $d$'yi korur, yani $(\mathbb{D}, d)$'nin izometrileridir.
:::

::: proof
$t \mapsto 2 \operatorname{artanh} t$ fonksiyonu $[0, 1)$ üzerinde artandır, bu yüzden birinci iddia @thm:conf-schwarz-pick teoreminden çıkar. Bir $f$ otomorfizması ve tersi $d$'yi artırmaz, bu yüzden $f$, $d$'yi korur.
:::

::: lean cor:conf-hyperbolic-contraction
:::

Bu uzaklıkla disk, Öklid dışı geometrinin hiperbolik düzleminin bir modeli olur. Jeodezikler, çaplar ve birim çemberi dik kesen çember yaylarıdır. @fig:conf-disc-automorphism içindeki yarıçapların görüntüleri bunlara örnektir. G2 bu geometriyi ele alır, burada yalnızca uzaklığı kullanırız.

::: check chk:conf-schwarz
1. $f \colon \mathbb{D} \to \mathbb{D}$ holomorf olsun, $f(0) = 0$ ve $f(\frac12) = \frac12$ olsun. $f$'yi bulun.
2. $f \colon \mathbb{D} \to \mathbb{D}$ holomorf olsun ve $f(0) = \frac12$ olsun. $|f'(0)|$ en çok ne kadar büyük olabilir?
3. $d(0, \frac12)$ ve $d(\frac12, -\frac12)$ değerlerini hesaplayın.
:::
