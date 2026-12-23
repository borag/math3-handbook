---
title: "Tekillikleri verilen diferansiyeller"
source: content/G6-riemann-surfaces/04-hodge-decomposition/06-hodg-singularities.md
source_hash: "90037765"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir tümsek formunun izdüşümü harmonik diferansiyellerden fazlasını verir. Bir noktada istenen kutbu olan ve oradan uzakta kesilen bir formla başlayın. Bu form, kesildiği yerde harmonik değildir. Bir izdüşüm düzeltmeyi bulur (@fig:hodg-bump).

::: figure fig:hodg-bump {fig=g6-hodg-bump width=0.95}
Kare simit üzerinde $n = 1$ için, $p$'nin $0.12$ üstündeki yatay bir doğru boyunca inşa. (a) $p$ yakınında $\operatorname{Re}(1/z)$ ve $p$'den uzakta $0$ olan $\operatorname{Re}(\chi / z)$ fonksiyonu. (b) Pürüzsüz bir fonksiyon olan $\operatorname{Re} u$ düzeltmesi. (c) Fark, simitten $p$ çıkarılınca kalan yüzey üzerinde harmoniktir.
:::

## Rezidüsü olmayan kutuplar

::: theorem thm:hodg-singularities (Tekillikleri verilen diferansiyeller) {lean="none: the proof needs the Hodge decomposition on a surface and the lemma on the logarithmic potential, which Mathlib does not have"}
$X$, kompakt olan ya da olmayan bir Riemann yüzeyi olsun.

1. $p \in X$ olsun, $z$, $p$'de $z(p) = 0$ olan bir harita olsun ve $n \ge 1$ olsun. $X \setminus \{ p \}$ üzerinde öyle bir pürüzsüz $v$ fonksiyonu vardır ki $\tau = dv$ harmonik bir diferansiyeldir, $\tau - d(z^{-n})$, $p$ yakınında harmonik bir diferansiyele genişler ve $\tau$'nun $p$'nin her komşuluğunun dışındaki normu sonludur.
2. Madde 1'deki gibi bir $\tau$ için $\sigma = \frac{1}{2}(\tau + i \star \tau)$, $X$ üzerinde meromorf bir diferansiyeldir. Biricik kutbu $p$'dir ve $p$ yakınında $d(z^{-n}) = - n \, dz / z^{n + 1}$ artı holomorf bir diferansiyeldir.
3. $X$'in $p \ne q$ noktaları için $X$ üzerinde, $p$ ve $q$'da rezidüleri $1$ ve $-1$ olan basit kutupları bulunan ve başka kutbu olmayan meromorf bir diferansiyel vardır.
:::

::: proof
1. $r > 0$, kapalı $|z| \le r$ diski haritada kalacak kadar küçük olsun. Desteği $|z| < r$ içinde olan ve $|z| \le r/2$ için $\chi = 1$ olan bir $\chi \in C^\infty_c(X)$ alın. $X \setminus \{ p \}$ üzerinde, diskin dışında $\chi z^{-n} = 0$ olmak üzere, şunları koyun:
$$ \theta = d(\chi z^{-n}) , \qquad \eta = \theta - i \star \theta , $$ {#eq:hodg-bump-form}
$0 < |z| < r/2$ için $\theta = - n z^{-n-1} \, dz$ formunun tipi $(1, 0)$'dır, dolayısıyla $\star \theta = - i \theta$ ve $\eta = 0$'dır. Demek ki $\eta$, $p$'de $0$ değeriyle, $A^1_c(X)$ içindedir. @thm:hodg-decomposition gereğince, $u$, $X$ üzerinde pürüzsüz bir fonksiyon olmak üzere, şu yazılabilir:
$$ \eta = h + du + e^\star , \qquad u \text{ pürüzsüz, yüzey } X, \quad e^\star \in E^\star \text{ pürüzsüz} . $$
$v = \chi z^{-n} - u$ ve $\tau = dv = \theta - du$ koyun. O zaman $d\tau = 0$'dır. $\theta = i \star \theta + h + du + e^\star$ olduğundan $\tau = i \star \theta + h + e^\star$ da geçerlidir ve buradan şu çıkar:
$$ d \star \tau = - i \, d\theta + d \star h + d \star e^\star = 0 $$
Bu, @prop:hodg-smooth-parts gereğince geçerlidir. Demek ki $\tau$ harmoniktir. $p$ yakınında $\tau - d(z^{-n}) = - du$'dur ve orada aynı önerme gereğince $d \star du = d \star \eta = 0$'dır, çünkü $\eta = 0$'dır. Demek ki $-du$, $p$ yakınında harmoniktir. Son olarak $\tau$, normu sonlu bir form olan $-du$'dan yalnızca $|z| < r$ diski üzerinde farklıdır. $\varepsilon \le |z| \le r$ kompakt kümesi üzerinde pürüzsüzdür, dolayısıyla $|z| < \varepsilon$'un dışındaki normu sonludur.
2. @prop:hodg-harmonic-split gereğince $\sigma = \tau^{1, 0}$, $X \setminus \{ p \}$ üzerinde holomorf bir diferansiyeldir. $p$ yakınında bu, $d(z^{-n}) - du$'nun $(1, 0)$ tipindeki parçasıdır, yani $d(z^{-n})$ eksi holomorf $(du)^{1, 0}$ diferansiyelidir.
3. Önce $p$ ve $q$ ortak bir haritada, $r' < r$ olmak ve $|z| \le r$ haritada kalmak üzere bir $|z| < r'$ diskinde olsun ve değerleri $z(p) = a$ ve $z(q) = b$ olsun. $r' < |z| \le r$ için
$$ \ell(z) = \operatorname{Log} \Big( 1 - \frac{a}{z} \Big) - \operatorname{Log} \Big( 1 - \frac{b}{z} \Big) $$
fonksiyonu holomorftur, çünkü $|a/z| < 1$ ve $|b/z| < 1$'dir; ayrıca $d\ell = \frac{dz}{z - a} - \frac{dz}{z - b}$'dir. $\chi$, $r' < r'' < r$ olmak üzere, $|z| < r$'nin dışında $0$ ve $|z| \le r''$ için $1$ olan, $X$ üzerinde pürüzsüz bir fonksiyon olsun. $|z| \le r''$ için $\theta = \frac{dz}{z - a} - \frac{dz}{z - b}$, $r' < |z| \le r$ için $\theta = d(\chi \ell)$ ve başka yerlerde $\theta = 0$ olsun. Bu, $p$ ve $q$ dışında pürüzsüz kapalı bir formdur ve $\eta = \theta - i \star \theta$, $|z| \le r''$ için $0$'dır. Madde 1'deki gibi $\tau = \theta - du$, $X \setminus \{ p, q \}$ üzerinde harmonik bir diferansiyeldir ve $p$ ve $q$ yakınında $\theta$ artı harmonik bir diferansiyeldir. Demek ki $\tau^{1, 0}$ iddia edildiği gibidir.

Genel $p$ ve $q$ için, $p_{i-1}$ ile $p_i$ ortak bir harita diskinde olacak biçimde, hepsi birbirinden farklı $p = p_0, p_1, \dots, p_k = q$ noktaları seçin. $X$ bağlantılı olduğundan bunlar vardır. $\sigma_i$, $p_{i-1}$ ve $p_i$ için yukarıdaki gibi bir diferansiyel olsun. $0 < i < k$ olan $p_i$'de $\sigma_i$ ve $\sigma_{i+1}$'in basit kutuplarının rezidüleri $-1$ ve $1$'dir, dolayısıyla $\sigma_1 + \dots + \sigma_k$ toplamında birbirini götürürler.
:::

Madde 1'de $n = 1$ için $\operatorname{Re} v$ gerçek kısmı, $X \setminus \{ p \}$ üzerinde harmonik olan ve $p$'de $\operatorname{Re}(1/z)$ gibi davranan bir fonksiyondur. Ona, birbirine yakın iki zıt yükün potansiyelinden dolayı, *dipol* denir. Fonksiyon her Riemann yüzeyi üzerinde vardır. Bölüm 9 onu basit bağlantılı yüzeyler üzerinde kullanır; orada $\operatorname{Re} v$, $p$ dışında holomorf bir fonksiyonun gerçek kısmıdır. @fig:hodg-opening onu cinsi $2$ olan bir yüzey üzerinde gösterir.

::: definition def:hodg-second-kind (İkinci tür diferansiyel)
Bir Riemann yüzeyi üzerinde, en az bir kutbu olan ve rezidülerinin hepsi $0$ olan meromorf bir diferansiyele **ikinci tür diferansiyel** (differential of the second kind) denir.
:::

::: lean def:hodg-second-kind
:::

::: definition def:hodg-third-kind (Üçüncü tür diferansiyel)
Bir Riemann yüzeyi üzerinde, $0$ olmayan en az bir rezidüsü bulunan meromorf bir diferansiyele **üçüncü tür diferansiyel** (differential of the third kind) denir.
:::

::: lean def:hodg-third-kind
:::

Holomorf diferansiyeller birinci türdür (@exr:sdf-three-kinds). Teorem her $p$ ve $n \ge 1$ için, $p$'deki esas kısmı $dz/z^{n+1}$ olan ikinci tür bir diferansiyel verir: $- \sigma / n$. Kompakt bir yüzey üzerinde kutupları ve esas kısımları aynı olan iki diferansiyelin farkı $\Omega(X)$'in bir elemanıdır. Demek ki bu diferansiyellerin her biri $g$ parametre farkıyla biriciktir.

@thm:sdf-residue-theorem gereğince kompakt bir yüzey üzerindeki meromorf bir diferansiyelin rezidülerinin toplamı $0$'dır. Tek koşul budur: birbirinden farklı $p_1, \dots, p_k$ noktaları ve $c_1 + \dots + c_k = 0$ olan $c_1, \dots, c_k$ sayıları verildiğinde, bunların arasında olmayan bir $q$ noktası alın. $c_i$ çarpı, $p_i$'deki rezidüsü $1$ ve $q$'daki rezidüsü $-1$ olan diferansiyelin toplamının rezidüleri $c_i$'dir ve $q$'daki rezidüsü $0$'dır.

## İki örnek

::: example ex:hodg-second-kind-torus (Kare simit üzerindeki dipol)
$\Lambda = \mathbb{Z} + i \mathbb{Z}$, $n = 1$ ve $p = 0$ olsun.

$$ \zeta(z) = \frac{1}{z} + \sum_{\lambda \in \Lambda, \; \lambda \ne 0} \Big( \frac{1}{z - \lambda} + \frac{1}{\lambda} + \frac{z}{\lambda^2} \Big) $$

serisi $\Lambda$ dışındaki kompakt kümeler üzerinde düzgün yakınsar ve $\zeta' = - \wp$'yi sağlar. $\wp$ periyodik olduğundan $\zeta(z + 1) - \zeta(z) = c_1$ ve $\zeta(z + i) - \zeta(z) = c_2$ sabittir. $0$ merkezli birim karenin çevresinde $\zeta$'nın integralini alın. İçerideki biricik kutup, rezidüsü $1$ olan $0$'dır ve karşılıklı kenarlar $c_1 i - c_2 = 2 \pi i$ verir. Kafes $i$ ile çarpma altında simetriktir ve $\zeta(iz) = - i \zeta(z)$ eşitliği $c_2 = - i c_1$ verir. Demek ki $c_1 = \pi$ ve $c_2 = - i \pi$'dir. Bu yüzden

$$ v(z) = \zeta(z) - \pi \bar z $$

$z \mapsto z + 1$ ve $z \mapsto z + i$ altında değişmezdir. Bu, simitten $0$ çıkarılınca kalan yüzey üzerinde bir fonksiyondur ve $\tau = dv = - \wp(z) \, dz - \pi \, d\bar z$ harmoniktir. $0$ yakınında $\tau - d(1/z)$ harmoniktir. Holomorf parça, ikinci tür bir diferansiyel olan $\sigma = - \wp \, dz$'dir. Periyotları $c_1$ ve $c_2$'dir ve simit üzerindeki bir $f$ fonksiyonu için $df$ değildir. @fig:hodg-second-kind, $\operatorname{Re} v$'nin seviye eğrilerini gösterir.
:::

::: figure fig:hodg-second-kind {fig=g6-hodg-second-kind width=0.55}
Kare simit üzerinde $\operatorname{Re} v = \operatorname{Re} \zeta(z) - \pi x$ dipol fonksiyonunun, $p$ merkezli birim kare üzerindeki seviye eğrileri. $p$ yakınında bunlar, $p$'den geçen ve üzerlerinde $\operatorname{Re}(1/z)$'nin sabit olduğu çemberlere yakındır. Kesikli doğrular üzerinde fonksiyon $0$'dır.
:::

::: example ex:hodg-third-kind-sphere (Küre üzerinde üçüncü tür)
$\mathbb{P}^1$ üzerinde $p, q \in \mathbb{C}$ olmak üzere $\sigma = \frac{dz}{z - p} - \frac{dz}{z - q}$ olsun. $\infty$'daki $w = 1/z$ haritasında $dz = - dw/w^2$ eşitliği $\sigma = - \frac{(p - q) \, dw}{(1 - pw)(1 - qw)}$ verir, dolayısıyla $\infty$ bir kutup değildir. Yerel olarak $\sigma = d \log \frac{z - p}{z - q}$'dur. Üzerlerinde $\operatorname{Im} \log \frac{z-p}{z-q}$'nun sabit olduğu eğriler, @fig:hodg-third-kind içindeki, $q$'dan $p$'ye giden çember yaylarıdır. Bunlar boyunca $\log |\frac{z-p}{z-q}|$ gerçek kısmı, $q$'daki $\infty$'dan $p$'deki $- \infty$'a iner. Bu, hızı gerçek kısmın gradyanının eksilisi olan, $q$'daki bir kaynaktan $p$'deki bir kuyuya durağan bir akışkan akışının resmidir.
:::

::: figure fig:hodg-third-kind {fig=g6-hodg-third-kind width=0.72}
Üçüncü tür $\frac{dz}{z - p} - \frac{dz}{z - q}$ diferansiyelinin $q$'dan $p$'ye giden akış çizgileri. Bunlar $p$ ve $q$'dan geçen çemberlerin yaylarıdır. Kesikli eğriler, üzerlerinde $|z - p| / |z - q|$'nun sabit olduğu çemberlerdir. Akış çizgilerini dik açıyla keserler.
:::

::: check chk:hodg-singularities
1. İspatın 1. maddesinde, $\theta$ pürüzsüz olmadığı hâlde $\eta$, $p$'de neden pürüzsüzdür?
2. $n = 2$ için @thm:hodg-singularities teoreminin diferansiyelinin $0$'daki esas kısmını ve esas kısmı $dz/z^3$ olan sabit bir katını bulun.
3. $\mathbb{P}^1$ üzerinde $0$, $1$ ve $\infty$'daki rezidüleri $1$, $1$ ve $-2$ olan üçüncü tür bir diferansiyel bulun.
:::
