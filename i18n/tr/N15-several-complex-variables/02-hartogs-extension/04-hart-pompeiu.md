---
title: "Düzlemde $\\bar\\partial$-denklemi"
source: content/N15-several-complex-variables/02-hartogs-extension/04-hart-pompeiu.md
source_hash: "d64e3bfc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi aracı değiştiriyoruz. $f$ verilmiş ve 0 olmayan bir fonksiyon olmak üzere, $\frac{\partial u}{\partial \bar z} = f$ düzlemde $\bar\partial$-denklemi olsun. $n = 1$ için $f$ üzerinde koşul yoktur. Çözüm, Cauchy formülünün, holomorf olmak zorunda olmayan fonksiyonlar için bir biçiminden gelir.

## Cauchy ve Pompeiu formülü

::: theorem thm:hart-pompeiu (Cauchy-Pompeiu formülü) {lean="none: Mathlib has only versions for rectangles and discs, such as Complex.integral_boundary_rect_of_hasFDerivAt_real_off_countable"}
$D \subset \mathbb{C}$, sınırı birbirleriyle karşılaşmayan sonlu sayıda parçalı $C^1$ basit kapalı eğriden oluşan ve bu eğrileri @thm:green-general içindeki gibi yönlendirilen sınırlı bir bölge olsun. $f$, $\overline D$'yi içeren bir açık küme üzerinde $C^1$ sınıfından olsun. O zaman **Cauchy-Pompeiu formülü** (Cauchy-Pompeiu formula) geçerlidir: her $z \in D$ için
$$ f(z) = \frac{1}{2\pi i} \int_{\partial D} \frac{f(\zeta)}{\zeta - z} \, d\zeta - \frac1\pi \int_D \frac{\partial f}{\partial \bar\zeta}(\zeta) \, \frac{1}{\zeta - z} \, d\lambda(\zeta) . $$ {#eq:hart-pompeiu}
:::

::: proof
Düzlemin boyutu $2 > 1$ olduğundan, $\frac{1}{\lvert \zeta - z \rvert}$ fonksiyonu @prop:cvar-power-integrable gereğince sınırlı kümeler üzerinde integrallenebilirdir. $\partial f / \partial \bar\zeta$ fonksiyonu $\overline D$ üzerinde sınırlıdır, dolayısıyla $D$ üzerindeki integral vardır.

$\varepsilon > 0$, $\overline D(z, \varepsilon) \subset D$ olacak kadar küçük olsun ve $D_\varepsilon = D \setminus \overline D(z, \varepsilon)$ olsun. $\overline{D_\varepsilon}$'u içeren bir açık küme üzerinde $\zeta \mapsto f(\zeta) / (\zeta - z)$ fonksiyonu $C^1$ sınıfındandır. $\frac{1}{\zeta - z}$ orada holomorf olduğundan, bu fonksiyonun $\bar\partial$-türevi $\frac{\partial f}{\partial \bar\zeta} \frac{1}{\zeta - z}$'dir. Yeni sınır eğrisi saat yönünde ilerler, dolayısıyla @prop:cint-green şunu verir:
$$ \int_{\partial D} \frac{f(\zeta)}{\zeta - z} \, d\zeta - \int_{\lvert \zeta - z \rvert = \varepsilon} \frac{f(\zeta)}{\zeta - z} \, d\zeta = 2i \int_{D_\varepsilon} \frac{\partial f}{\partial \bar\zeta}(\zeta) \, \frac{1}{\zeta - z} \, d\lambda(\zeta) . $$
$\varepsilon \to 0$ alın. Küçük çember üzerindeki integral $i \int_0^{2\pi} f(z + \varepsilon e^{i\theta}) \, d\theta$'dır. $f$, $z$'de sürekli olduğundan bu, $2\pi i f(z)$'ye gider. Sağ yan @thm:mct-dominated gereğince $D$ üzerindeki integrale gider. $2\pi i$'ye bölün ve $f(z)$'yi çekin.
:::

Formülü yalnızca diskler için kullanırız. O zaman ispatta Green teoremi yalnızca, daha küçük bir diski çıkarılmış bir disk için gerekir.

$f$ holomorf ise ikinci integral 0'dır ve Cauchy formülü kalır. $f$ kompakt destekli ise desteği ve $z$ noktasını içeren bir $D$ diski alın. O zaman birinci integral 0'dır ve
$$ f(z) = \frac1\pi \int_{\mathbb{C}} \frac{\partial f}{\partial \bar\zeta}(\zeta) \, \frac{1}{z - \zeta} \, d\lambda(\zeta) \qquad \text{şunlar için: } z \in \mathbb{C} , \ f \in C^1_c(\mathbb{C}) . $$ {#eq:hart-pompeiu-compact}
Demek ki $f$, $\bar\partial$-türevinden geri elde edilebilir. Aynı integral, $\partial f / \partial \bar\zeta$ yerine verilmiş bir fonksiyonla, denklemi çözer.

## Cauchy dönüşümü

$f$, $\mathbb{C}$ üzerinde kompakt destekli, sınırlı ve ölçülebilir bir fonksiyon olsun. $f$'nin Cauchy dönüşümü, yani **düzlemdeki fonksiyonun Cauchy dönüşümü** (Cauchy transform), şu fonksiyondur:
$$ u(z) = \frac1\pi \int_{\mathbb{C}} \frac{f(\zeta)}{z - \zeta} \, d\lambda(\zeta) , \qquad z \in \mathbb{C} . $$ {#eq:hart-transform}

::: example ex:hart-disc (Bir diskin Cauchy dönüşümü)
Birim disk üzerinde $f = 1$, dışında $f = 0$ olsun. @eq:hart-pompeiu formülünü $\bar\zeta$ fonksiyonu ve $D = \Delta$ için alın. Birim çember üzerinde $\bar\zeta = \frac1\zeta$'dır, dolayısıyla $z \in \Delta$ için
$$ \bar z = \frac{1}{2\pi i} \int_{\lvert \zeta \rvert = 1} \frac{d\zeta}{\zeta (\zeta - z)} + u(z) . $$
İntegral, $\lvert \zeta \rvert = \rho \ge 1$ çemberleri üzerinde değişmez ve $\rho \to \infty$ için 0'a gider. Demek ki 0'dır ve $\Delta$ üzerinde $u(z) = \bar z$'dir.

$\lvert z \rvert > 1$ için $\zeta \mapsto \frac{1}{z - \zeta}$ fonksiyonu kapalı diskin yakınında holomorftur. 0 merkezli her çember üzerindeki ortalaması, @prop:cif-mean-value gereğince, 0'daki $\frac1z$ değeridir. Demek ki $u(z) = \frac1\pi \cdot \pi \cdot \frac1z = \frac1z$'dir.

Birim çember üzerinde, $u$'nun $\mathbb{C}$ üzerinde sürekli olduğunu kullanırız. $z_k \to z$ ve bütün $k$'ler için $\lvert z_k \rvert \le S$ olsun. @eq:hart-transform içindeki $\zeta \to z_k - \zeta$ değişken değiştirmesi şunu verir:
$$ u(z_k) = \frac1\pi \int_{\mathbb{C}} \frac{f(z_k - \zeta)}{\zeta} \, d\lambda(\zeta) . $$
İntegrandın büyüklüğü en çok $\frac{1}{\lvert \zeta \rvert}$'dır ve $\lvert \zeta \rvert > S + 1$ için 0'dır. $k \to \infty$ için $f(z_k - \zeta)$ değerleri, belki ölçüsü 0 olan $\lvert z - \zeta \rvert = 1$ çemberi dışında, $f(z - \zeta)$'ya gider. Demek ki @thm:mct-dominated gereğince $u(z_k) \to u(z)$'dir. İki formül birim çember üzerinde uyuşur ve orada $u$'yu verir. @fig:hart-transform $\lvert u \rvert$'yu gösterir.
:::

::: figure fig:hart-transform {fig=n15-hart-transform width=0.65}
Birim diskin Cauchy dönüşümünün mutlak değeri, $\lvert z \rvert$'nin bir fonksiyonu olarak. Diskin kenarına kadar $\lvert z \rvert$ gibi büyür, ondan sonra $\frac{1}{\lvert z \rvert}$ gibi azalır. $f$ fonksiyonu $\lvert z \rvert > 1$ için 0'dır, ama $u$ değildir.
:::

Bu dönüşüm, parametrelere bağlı fonksiyonlar için de gerekir. Burada $t$ parametreleri gerçek sayılardır. Karmaşık bir parametre iki parametre sayılır.

::: proposition prop:hart-transform (Cauchy dönüşümünün özellikleri) {lean="none: not in Mathlib"}
$1 \le k \le \infty$ olsun, $T \subseteq \mathbb{R}^m$ açık olsun ve $f(\zeta, t)$, $\mathbb{C} \times T$ üzerinde $C^k$ sınıfından olsun. $\lvert \zeta \rvert > R$ ve bütün $t \in T$ için $f(\zeta, t) = 0$ olan bir $R$ sayısı bulunduğunu varsayın. Şunu koyun:
$$ u(z, t) = \frac1\pi \int_{\mathbb{C}} \frac{f(\zeta, t)}{z - \zeta} \, d\lambda(\zeta) . $$

1. $u$, $\mathbb{C} \times T$ üzerinde $C^k$ sınıfındandır ve $\frac{\partial u}{\partial \bar z} = f$'dir.
2. Her $t_j$ koordinatı için $\frac{\partial u}{\partial t_j}$ fonksiyonu $\frac{\partial f}{\partial t_j}$'nin Cauchy dönüşümüdür. $s = t_i + i t_j$ karmaşık bir parametreyse ve $\frac{\partial f}{\partial \bar s} = 0$ ise $\frac{\partial u}{\partial \bar s} = 0$'dır.
3. $\lvert z \rvert > R$ için
$$ u(z, t) = \frac1\pi \sum_{j=0}^\infty \frac{m_j(t)}{z^{j+1}} , \qquad m_j(t) = \int_{\mathbb{C}} \zeta^j f(\zeta, t) \, d\lambda(\zeta) . $$ {#eq:hart-moments}

$m = 0$ için parametre yoktur ve bu, @eq:hart-transform dönüşümüdür.
:::

::: proof
*Madde 1 ve madde 2.* $\zeta \to z - \zeta$ değişken değiştirmesi şunu verir:
$$ u(z, t) = \frac1\pi \int_{\mathbb{C}} \frac{f(z - \zeta, t)}{\zeta} \, d\lambda(\zeta) . $$ {#eq:hart-shifted}
$\lvert z \rvert < S$ olsun ve $t$, kompakt bir $Q \subset T$ kutusunda kalsın. İntegrand $\lvert \zeta \rvert > R + S$ için 0'dır. $\lvert \zeta \rvert \le R + S$ için integrand ve $z$ ile $t$'nin gerçek koordinatlarına göre birinci türevleri, ortak bir $C$ sabitiyle, $\frac{C}{\lvert \zeta \rvert}$ ile sınırlıdır. Bu sınır integrallenebilirdir. Gerçek koordinatlara art arda uygulanan @thm:mct-parameter-derivative gereğince $u$'nun bu kısmi türevleri vardır ve integralin içinde türev alabiliriz. Bunlar @thm:mct-parameter-continuity gereğince süreklidir. Demek ki $u$, $C^1$ sınıfındandır. Türevler, $f$ yerine $f$'nin bir birinci türevi konmuş @eq:hart-shifted integralleridir. $k > 1$ ise akıl yürütmeyi onlarla yineleyin. Bu, $C^k$ sınıfını ve 2 numaralı maddenin birinci iddiasını verir. İkinci iddia toplayarak çıkar.

Denklem için eski değişkene dönün:
$$ \frac{\partial u}{\partial \bar z}(z, t) = \frac1\pi \int_{\mathbb{C}} \frac{\partial f}{\partial \bar\zeta}(\zeta, t) \, \frac{1}{z - \zeta} \, d\lambda(\zeta) = f(z, t) $$
Son eşitlik @eq:hart-pompeiu-compact gereğincedir.

*Madde 3.* $\lvert \zeta \rvert \le R < \lvert z \rvert$ için, $\zeta$'ya göre düzgün olarak, $\frac{1}{z - \zeta} = \sum_{j \ge 0} \zeta^j z^{-j-1}$'dir. Terim terim integral alın.
:::

Türev çekirdeğe değil, $f$'ye gitmelidir: $\frac{1}{z - \zeta}$'nın türevinin büyüklüğü $\lvert z - \zeta \rvert^{-2}$'dir ve bu, düzlemde integrallenebilir değildir.

$m_j$ sayıları $f$'nin *momentleridir*. @eq:hart-moments serisinin ilk terimi, büyük $\lvert z \rvert$ için $u(z)$'nin $\frac{1}{\pi z} \int f \, d\lambda$'ya yakın olduğunu söyler. @ex:hart-disc içinde $\lvert z \rvert > 1$ için $u$'nun tamamı bu terimdir.

::: corollary cor:hart-moments (Kompakt destekli çözümler) {lean="none: not in Mathlib"}
$f \in C^1_c(\mathbb{C})$ olsun. $\frac{\partial v}{\partial \bar z} = f$ denkleminin ancak ve ancak $j \ge 0$ olan bütün $\int \zeta^j f \, d\lambda$ momentleri 0 ise bir $v \in C^1_c(\mathbb{C})$ çözümü vardır. O zaman $v$, $f$'nin $u$ Cauchy dönüşümüdür ve $\mathbb{C} \setminus \operatorname{supp} f$'nin sınırsız bileşeni üzerinde $v = 0$'dır.
:::

::: proof
$v$ kompakt destekli bir çözüm olsun. @eq:hart-pompeiu-compact gereğince $v$, $f$'nin Cauchy dönüşümüdür. @eq:hart-moments gereğince büyük $\lvert z \rvert$ için $\sum_j m_j z^{-j-1} = 0$'dır. Bir Laurent serisi tek türlü belirlidir (@prop:laur-uniqueness), dolayısıyla bütün $m_j$'ler 0'dır.

Tersine, bütün $m_j$'ler 0 olsun. O zaman büyük $\lvert z \rvert$ için $u(z) = 0$'dır, dolayısıyla $u$ kompakt destekli bir çözümdür. $u$ fonksiyonu $\operatorname{supp} f$ dışında holomorftur. @thm:cif-identity gereğince tümleyenin sınırsız bileşeni üzerinde 0'dır.
:::

Demek ki kompakt destekli, özdeş olarak 0 olmayan pürüzsüz bir $f \ge 0$ fonksiyonunun kompakt destekli çözümü yoktur: $m_0$ momenti pozitiftir. Her $j$ için bir tane olmak üzere, sonsuz çoklukta koşul vardır.

::: check chk:hart-pompeiu
1. @eq:hart-pompeiu formülünü $f(\zeta) = \lvert \zeta \rvert^2$, $D = \Delta$ ve $z = 0$ için yazın ve kontrol edin.
2. $u$, $f \in C^1_c(\mathbb{C})$'nin Cauchy dönüşümü olsun. Hangi $v \in C^1(\mathbb{C})$ fonksiyonları $\frac{\partial v}{\partial \bar z} = f$'yi çözer?
3. $\varphi \in C^\infty_c(\mathbb{C})$ ve $f = \frac{\partial \varphi}{\partial \bar\zeta}$ olsun. $f$'nin bütün momentleri neden 0'a eşittir?
:::
