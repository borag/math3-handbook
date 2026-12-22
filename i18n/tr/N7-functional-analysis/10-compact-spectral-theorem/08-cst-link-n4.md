---
title: "Bağlantı: Sturm-Liouville problemleri"
source: content/N7-functional-analysis/10-compact-spectral-theorem/08-cst-link-n4.md
source_hash: "e6ff7b81"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

N4, Bölüm 8, düzgün Sturm-Liouville problemlerini (@def:strm-regular)
$$ L y = -(p y')' + q y = \lambda w y \quad \text{şu aralıkta: } [a, b] , $$
@eq:strm-conditions ayrık koşullarıyla inceledi ve özfonksiyonların tam olduğunu ispatladı (@thm:strm-expansion). N4, spektral teorem yoluyla bir ispat için söz verdi. Bu kısım bu ispatı verir ve @eq:strm-minmax min-max formülünü ispatlar. Bu kısımda bütün fonksiyonlar gerçektir. Sonraki bölümler bu kısma bağlı değildir.

## Green operatörü {#sec:cst-green-operator link=N4}

N4'teki gibi $\lambda_1 > 0$ olduğunu varsayın; $q$'yu $c w$ kadar kaydırmak bunu sağlar. O zaman $0$ bir özdeğer değildir ve koşullarla birlikte $L y = w f$ probleminin, $[a, b]^2$ üzerinde sürekli bir $G(t, s) = G(s, t)$ Green fonksiyonu vardır. N4, @eq:strm-green-operator Green operatörü için $K$ yazdı. $K$ telin operatörü olduğundan burada $T_G f(t) = \int_a^b G(t, s) f(s) w(s) \, ds$ yazıyoruz.

$L^2_w$, $\langle f, g \rangle_w = \int_a^b f g w$ iç çarpımıyla $L^2[a, b]$ olsun. $w > 0$ sürekli olduğundan $L^2_w$ bir Hilbert uzayıdır. $f \mapsto \sqrt{w} f$ dönüşümü $L^2_w$'den $L^2[a, b]$ üzerine üniterdir ve $T_G$'yi, sürekli $\sqrt{w(t)} G(t, s) \sqrt{w(s)}$ çekirdekli integral operatörüne taşır. Demek ki $T_G$, $L^2_w$ üzerinde kompakttır (@prop:cst-hs-compact) ve $G$ simetrik olduğundan öz-eşleniktir (@prop:strm-green-compact). Aynı önerme gereğince $\mu \ne 0$ ile $T_G \varphi = \mu \varphi$, ancak ve ancak $\varphi$, $\lambda = 1/\mu$ için bir özfonksiyon ise geçerlidir. Her $f$ için $T_G f$ sürekli olduğundan $L^2_w$ içindeki özfonksiyonlar süreklidir.

$T_G$'nin çekirdeği $\{0\}$'dır. $T_G f = 0$ olsun ve $y$, @eq:strm-conditions koşullarıyla $C^2$ sınıfından olsun. O zaman $g = L y / w$ sürekli ve $y = T_G g$'dir, dolayısıyla $\langle y, f \rangle_w = \langle g, T_G f \rangle_w = 0$ olur. Bu $y$'ler, $a$ ve $b$ yakınında sıfır olan $C^2$ sınıfından fonksiyonları içerir ve bunlar $L^2_w$ içinde yoğundur. Demek ki $f = 0$'dır.

::: proposition prop:cst-sturm-liouville (Sturm-Liouville problemleri ve spektral teorem) {lean="none: Mathlib has no regular Sturm-Liouville problems and no Green function for them"}
Düzgün Sturm-Liouville problemi için $\lambda_1 > 0$ olsun; özdeğerleri $\lambda_1 < \lambda_2 < \cdots$ ve $\lVert \varphi_k \rVert_w = 1$ olan özfonksiyonları $\varphi_k$ olsun. O zaman:

1. $\varphi_k$'ler $L^2_w$'nin bir tam ortonormal sistemini oluşturur ve $\lambda_k \to \infty$ olur;
2. $y$, $C^2$ sınıfından ise ve @eq:strm-conditions koşullarını sağlıyorsa $\sum_k \langle \varphi_k, y \rangle_w \varphi_k$, $[a, b]$ üzerinde $y$'ye mutlak ve düzgün yakınsar.
:::

::: proof
Madde 1 için @cor:cst-eigenbasis sonucunu, $\ker T_G = \{0\}$ ile, $L^2_w$ üzerindeki $T_G$'ye uygulayın. Özdeğerleri, N4 gereğince her biri basit olan $\mu_k = 1/\lambda_k$'lerdir ve $\mu_k \to 0$ olur. Madde 2 için $g = L y / w$ olsun; o zaman $y = T_G g$ ve $\langle \varphi_k, y \rangle_w = \mu_k \langle \varphi_k, g \rangle_w$ olur. $g_t = G(t, \cdot)$ ile $\langle \varphi_k, g_t \rangle_w = (T_G \varphi_k)(t) = \mu_k \varphi_k(t)$'dir. Demek ki @thm:cst-hilbert-schmidt-solution teoreminin 1. maddesinin ispatı $L^2_w$ içinde kelimesi kelimesine uygulanır ve $\sum_k \mu_k \langle \varphi_k, g \rangle_w \varphi_k$ serisinin $T_G g = y$'ye mutlak ve düzgün yakınsaklığını verir.
:::

Bu @thm:strm-expansion teoremidir; 1. maddede artık her $f \in L^2_w$ içindir. $L y - \lambda w y = w f$ problemi $y - \lambda T_G y = T_G f$'dir ve $L^2_w$ içinde @thm:cst-spectral gereğince, $\lambda$ bir özdeğer değilse tek bir çözümü vardır. $\lambda = \lambda_k$ ise, ancak ve ancak $\langle \varphi_k, T_G f \rangle_w = \mu_k \langle \varphi_k, f \rangle_w$, $0$ ise, yani $f$, $L^2_w$ içinde $\varphi_k$'ye ortogonal ise bir çözümü vardır. Bu, @thm:bvp-alternative teoreminin @prop:bvp-solvability ile verilen durumudur ve @prop:fred-solvability olarak okunur.

## Bir örnek

$y(0) = y(1) = 0$ ile $[0, 1]$ üzerinde $-y'' + y = \lambda y$ için Green fonksiyonu şudur:
$$ G(t, s) = \frac{\sinh(\min(t, s)) \, \sinh(1 - \max(t, s))}{\sinh 1} $$
Bu, @exr:bvp-green-helmholtz gereğince geçerlidir. Özfonksiyonlar, $\lambda_n = 1 + n^2 \pi^2$ ile, yine $\sqrt2 \sin(n \pi t)$'dir, dolayısıyla $T_G$'nin özdeğerleri $1/(1 + n^2 \pi^2)$'dir. @fig:cst-green içindeki resim $G(\cdot, s)$'yi $s$'nin üç değeri için gösteriyor.

::: figure fig:cst-green {fig=n7-cst-green width=0.6}
$y(0) = y(1) = 0$ ile $[0, 1]$ üzerinde $-y'' + y$'nin $G(t, s)$ Green fonksiyonu, $s = 0.25, 0.5, 0.75$ için $t$'nin bir fonksiyonu olarak (sürekli çizgi) ve $s = 0.5$ için $K$'nin $\min(t, s) - t s$ çekirdeği (kesikli çizgi). Her eğrinin $t = s$'de bir köşesi vardır.
:::

## Min-max formülü

Şimdi koşullar $y(a) = y(b) = 0$ ve $\mathcal{D}$, $[a, b]$ üzerinde sürekli, parçalı olarak $C^1$ sınıfından ve $a$ ile $b$'de sıfır olan fonksiyonların uzayı olsun. N4'ün Rayleigh bölümü (@thm:strm-rayleigh) $R[y] = D(y, y) / \langle y, y \rangle_w$'dir; burada $D$ şudur:
$$ D(y, z) = \int_a^b (p y' z' + q y z) . $$
$y \in \mathcal{D}$ için kısmi integrasyon $D(\varphi_k, y) = \lambda_k \langle \varphi_k, y \rangle_w$ verir. Demek ki $\varphi_k / \sqrt{\lambda_k}$ fonksiyonları $D$ için ortonormaldir ve $D$ için Bessel eşitsizliği şunu verir:
$$ \sum_k \lambda_k \, \langle \varphi_k, y \rangle_w^2 \le D(y, y) , \qquad y \in \mathcal{D} . $$ {#eq:cst-energy-bessel}
Burada $D$, $\mathcal{D}$ üzerinde bir iç çarpımdır, çünkü @thm:strm-rayleigh gereğince $y \ne 0$ için $D(y, y) \ge \lambda_1 \lVert y \rVert_w^2 > 0$ olur. $q \to q + c w$ kaydırması $R$'yi ve her $\lambda_k$'yi $c$ kadar kaydırır, dolayısıyla @eq:strm-minmax buna bağlı değildir.

::: proposition prop:cst-strm-minmax (N4'ün min-max formülü) {lean="none: Mathlib has no regular Sturm-Liouville problems, so their eigenvalues are not in Lean"}
Problemin koşulları $y(a) = y(b) = 0$ olsun. O zaman @eq:strm-minmax geçerlidir: $\lambda_k$, $R[y]$'nin $E \setminus \{0\}$ üzerindeki maksimumunun, $k$ boyutlu $E \subseteq \mathcal{D}$ alt uzayları üzerinden minimumudur.
:::

::: proof
$E \subseteq \mathcal{D}$'nin boyutu $k$ olsun. $j < k$ için $\langle \varphi_j, y \rangle_w = 0$ olan $k - 1$ doğrusal koşul, $y \ne 0$ olan bir $y \in E$ bırakır. Bu $y$ için @eq:cst-energy-bessel ve $L^2_w$ içindeki Parseval özdeşliği $D(y, y) \ge \lambda_k \sum_{j \ge k} \langle \varphi_j, y \rangle_w^2 = \lambda_k \lVert y \rVert_w^2$ verir. Demek ki $E$ üzerindeki maksimum en az $\lambda_k$'dir. $\varphi_1, \dots, \varphi_k$'nin germesi üzerinde $c_j = \langle \varphi_j, y \rangle_w$ ile $R[y] = \sum_{j \le k} \lambda_j c_j^2 / \sum_{j \le k} c_j^2 \le \lambda_k$ olur ve $\varphi_k$'de eşitlik geçerlidir.
:::

N4'ün Bölüm 7 ve 8'de verdiği sözler böylece yerine gelir.

::: check chk:cst-link-n4
1. $y(0) = y(2) = 0$ ile $[0, 2]$ üzerinde $-y'' = \lambda y$ için $T_G$'nin özdeğerlerini bulun.
2. $[0, 1]$ üzerinde $-y'' + y = \lambda y$ için @prop:cst-strm-minmax önermesinde $E$'yi $y = t (1 - t)$ ile gerilen uzay olarak alın. $\lambda_1$ için hangi sınır çıkar? Bu sınırı $1 + \pi^2$ ile karşılaştırın.
:::
