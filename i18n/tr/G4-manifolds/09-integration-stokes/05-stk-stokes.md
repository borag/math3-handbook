---
title: Stokes teoremi
source: content/G4-manifolds/09-integration-stokes/05-stk-stokes.md
source_hash: "01cf15f9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Analizin temel teoremi $\int_a^b f'(t) \, dt = f(b) - f(a)$ eşitliğini söyler. Bunu formlarla okuyun: $f' \, dt = df$, yönlendirilmiş $M = [a, b]$ aralığı üzerinde bir $1$-formdur ve sınırı, $+1$ işaretli $b$ noktası ile $-1$ işaretli $a$ noktasıdır (@sec:stk-volume-forms). Böylece sağ taraf, $0$-form $f$'nin $\partial M$ üzerindeki integralidir ve
$$ \int_M df = \int_{\partial M} f . $$
Stokes teoremi aynı şeyi her boyut için söyler.

::: theorem thm:stk-stokes (Stokes teoremi) {lean="none: Mathlib has no Stokes theorem on manifolds"}
$M$, boyutu $n \ge 1$ olan, sınırı olan, yönlendirilmiş bir manifold olsun ve $\partial M$'ye sınır yönlendirmesini verin. $M$ üzerindeki kompakt destekli her $(n - 1)$-form $\omega$ için
$$ \int_M d\omega = \int_{\partial M} \omega . $$ {#eq:stk-stokes}
$\partial M$ boşsa sağ taraf $0$'dır.
:::

Sağ taraf, $\iota \colon \partial M \to M$ içerme dönüşümü için $\iota^*\omega$ formunun integralidir. Buna **manifoldlar için Stokes teoremi** (Stokes's theorem for manifolds) denir. İspat önce yarı uzayı ele alır. Orada teorem, her değişkende analizin temel teoremidir (@fig:stk-half-space). Sonra haritalar ve birimin ayrışımı ile $M$'ye geçilir.

::: figure fig:stk-half-space {fig=g4-stk-half-space width=1.0}
$\mathbb{H}^2 = \{y \ge 0\}$ yarı uzayında ispat. (a) $[-R, R] \times [0, R]$ kutusunun $\mathbb{H}^2$'ye göre iç kısmı olan $(-R, R) \times [0, R)$ kümesinde kompakt destekli bir form. $\partial_x \omega_1$'in yatay doğrular boyunca integralleri $0$'dır, çünkü katsayı iki uçta da sıfırdır. (b) Her düşey doğru boyunca $\partial_y \omega_2$'nin integrali $-\omega_2(x, 0)$'dır, yani alttaki değerdir. (c) Geriye kalan, $\omega$'nın sınır doğrusu boyunca soldan sağa integralidir. Bu, $n = 2$ için @eq:stk-half-space-boundary ile verilen sınır yönlendirmesidir.
:::

::: proof
1. $M = \mathbb{H}^n$ olsun ve $\omega = \sum_{i=1}^n \omega_i \, dx^1 \wedge \dots \wedge \widehat{dx^i} \wedge \dots \wedge dx^n$ yazın. Burada şapka, $dx^i$'nin atlandığı anlamına gelir. O zaman
$$ d\omega = \sum_{i=1}^n (-1)^{i-1} \frac{\partial \omega_i}{\partial x^i} \, dx^1 \wedge \dots \wedge dx^n . $$
$\omega$'nın desteği, $Q = [-R, R]^{n-1} \times [0, R]$ kutusunun $\mathbb{H}^n$'ye göre iç kısmı olan $(-R, R)^{n-1} \times [0, R)$ kümesinde olsun. $i$ teriminin $Q$ üzerinde Fubini teoremiyle, önce $x^i$'ye göre integralini alın. $i < n$ için iç integral $\omega_i(\dots, R, \dots) - \omega_i(\dots, -R, \dots) = 0$'dır. $i = n$ için $x' = (x^1, \dots, x^{n-1})$ olmak üzere $\omega_n(x', R) - \omega_n(x', 0) = -\omega_n(x', 0)$ olur. Böylece
$$ \int_{\mathbb{H}^n} d\omega = (-1)^{n-1} \cdot \Big( -\int_{\mathbb{R}^{n-1}} \omega_n(x', 0) \, dx' \Big) = (-1)^n \int_{\mathbb{R}^{n-1}} \omega_n(x', 0) \, dx' . $$
$\partial \mathbb{H}^n$ üzerinde $x^n = 0$ olduğundan $\iota^* dx^n = 0$ ve $\iota^*\omega = \omega_n(x', 0) \, dx^1 \wedge \dots \wedge dx^{n-1}$ olur. @eq:stk-half-space-boundary gereğince sınır yönlendirmesi standart yönlendirmenin $(-1)^n$ katıdır, dolayısıyla $\int_{\partial \mathbb{H}^n} \omega$ aynı sayıdır. $\mathbb{R}^n$ üzerinde aynı hesapta sınır terimi yoktur ve $\int_{\mathbb{R}^n} d\omega = 0$ olur.
2. $\omega$'nın desteği, değerleri $\mathbb{R}^n$ ya da $\mathbb{H}^n$ içinde olan ve işareti $\epsilon$ olan tek bir $x$ haritasının $U$ tanım kümesinde olsun. $(x^{-1})^*\omega$'yı $0$ ile genişletin. Geri çekme $d$ ile değişmeli olduğundan (@thm:dfm-pullback-d) $\int_M d\omega = \epsilon \int d\big((x^{-1})^*\omega\big)$ olur. Harita dışa doğru vektörleri dışa doğru vektörlere götürür. $\epsilon = 1$ ise yönlendirmeyi korur, dolayısıyla $U \cap \partial M$ üzerindeki kısıtlaması sınır yönlendirmelerini korur. $\epsilon = -1$ ise iki yönlendirmeyi de tersine çevirir. 1. madde $\epsilon \int d\big((x^{-1})^*\omega\big) = \epsilon \int_{\partial \mathbb{H}^n} (x^{-1})^*\omega = \int_{\partial M} \omega$ verir. Tanım kümesi $\partial M$'ye değmeyen bir iç harita için sonuç $0$'dır.
3. Genel durumda, pozitif ya da negatif haritalardan oluşan bir atlas için bir $\{\rho_\alpha\}$ birimin ayrışımı alın. $\rho_\alpha \omega$ formlarından yalnızca sonlu sayıda tanesi $0$ değildir ve her birinin desteği tek bir haritadadır. $\omega = \sum_\alpha \rho_\alpha \omega$ olduğundan ve $d$ doğrusal olduğundan, 2. madde $\int_M d\omega = \sum_\alpha \int_M d(\rho_\alpha \omega) = \sum_\alpha \int_{\partial M} \rho_\alpha \omega = \int_{\partial M} \omega$ verir.
:::

İspat yalnızca analizin temel teoremine ve yönlendirmelerin dikkatli takibine ihtiyaç duyar. Asıl emek, $d$'nin, sınır yönlendirmesinin ve integralin tanımlarına gitti.

## Köşeler

$[0, 1]^3$ küpü ve dolu silindir, $\mathbb{R}^3$'ün sınırı olan pürüzsüz altmanifoldları değildir: bir ayrıt yakınında, $\mathbb{H}^3$'ün bir açık kümesinin $\mathbb{R}^3$'ün bir difeomorfizması altındaki görüntüsü değildirler. Onlar köşeli manifoldlardır. Haritaları, $\{x^{n-1} \ge 0, \ x^n \ge 0\}$ çeyrek uzayının ve benzerlerinin açık kümeleri üzerinedir. Stokes teoremi bunlar için de geçerlidir. Burada $\partial M$, her biri sınır yönlendirmesi taşıyan pürüzsüz yüzlerin birleşimidir. Ayrıtlar, $\partial M$ içinde ölçüsü sıfır olan bir küme oluşturur ve hiçbir katkı vermez. İspatı vermiyoruz. O, yukarıdaki ispatın 1. maddesinde çeyrek uzay kullanılmış hâlidir [@lee2013, Teorem 16.25]. @exr:stk-square-corners kare durumunu yapar. N2'deki küpler için teorem, @thm:stokes-cube, bir özel durumdur.

## İlk sonuçlar

::: proposition prop:stk-exact-zero (Tam formların integrali sıfırdır) {lean="none: the statement uses the integral of a form over a manifold, which this library has not defined yet"}
$M$, sınırı olmayan, kompakt, yönlendirilmiş ve $n$ boyutlu bir manifold olsun. $\omega = d\eta$ tam bir $n$-form ise $\int_M \omega = 0$ olur. $M$'nin sınırı varsa ve $\eta$, $M$ üzerinde kapalı bir $(n - 1)$-form ise $\int_{\partial M} \eta = 0$ olur.
:::

::: proof
İkisi de @eq:stk-stokes eşitliğidir: birinci durumda $\partial M$ boştur, ikinci durumda $d\eta = 0$'dır.
:::

$S^2$'nin alan formu $\omega$ kapalıdır (@prop:dfm-area-form-closed) ve $\int_{S^2} \omega = 4\pi$'dir (@prop:stk-sphere-area). Dolayısıyla $\omega$ tam değildir. Bölüm 8 bunu vaat etmişti. Aynı biçimde @eq:stk-angle-integral, $S^1$ üzerindeki $d\theta$'nın tam olmadığının ikinci bir ispatını verir. $T^2$ üzerindeki $d\theta \wedge d\varphi$ de tam değildir, çünkü integrali $4\pi^2$'dir. Sınırı olmayan, kompakt ve yönlendirilmiş bir manifold üzerinde bir $n$-formun integrali, yalnızca formun tam form farkıyla belirlenen sınıfına bağlıdır. Bölüm 10 bunu de Rham kohomolojisi hakkında bir ifadeye dönüştürür.

::: proposition prop:stk-no-retraction (Sınıra retraksiyon yoktur) {lean="none: the proof needs the Stokes theorem on manifolds, which Mathlib does not have"}
$M$, sınırı boş olmayan, kompakt ve yönlendirilebilir bir manifold olsun. Her $p \in \partial M$ için $r(p) = p$ olan hiçbir $r \colon M \to \partial M$ pürüzsüz dönüşümü yoktur.
:::

::: proof
$M$'yi yönlendirin ve $\partial M$'ye sınır yönlendirmesini verin. $\partial M$ üzerinde pozitif bir $\mu$ hacim formu alın (@thm:stk-volume-form-orientable). $\partial M$ boş olmadığından @thm:stk-integral-well-defined gereğince $\int_{\partial M} \mu > 0$ olur. $n = 1$ için $\partial M$, işaretli noktalardan oluşan sonlu bir kümedir. Orada $\mu$ olarak her noktada işarete eşit olan fonksiyonu alırız ve $\int_{\partial M} \mu$, noktaların sayısıdır. $r$'nin var olduğunu varsayın. $M$ üzerindeki $r^*\mu$ formu için $d(r^*\mu) = r^* d\mu = 0$ olur, çünkü $d\mu$, $(n - 1)$ boyutlu $\partial M$ manifoldu üzerinde bir $n$-formdur. Stokes teoremi ve $r \circ \iota = \mathrm{id}$ ile şunu buluruz:
$$ 0 = \int_M d(r^*\mu) = \int_{\partial M} \iota^* r^*\mu = \int_{\partial M} \mu > 0 , $$
bu bir çelişkidir.
:::

Bölüm 4, bunu kapalı yuvar için mod $2$ dereceyle ispatladı (@prop:pou-no-retraction) ve ondan Brouwer sabit nokta teoremini çıkardı. Burada sayımın yerini bir integral alır.

::: check chk:stk-stokes
1. $M = [0, 2\pi]$ ve $\omega = \sin t$ için @eq:stk-stokes eşitliğini kontrol edin.
2. Kapalı birim disk üzerinde $\omega = -y \, dx$ olsun. @eq:stk-stokes eşitliğinin iki tarafını da hesaplayın.
3. @prop:stk-exact-zero, $S^1$'e kısıtlanmış $x \, dy - y \, dx$ formunun tam olmadığını gösterir mi?
:::
