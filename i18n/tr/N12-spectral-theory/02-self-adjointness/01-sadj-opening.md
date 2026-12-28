---
title: "Bir aralık üzerinde momentum"
source: content/N12-spectral-theory/02-self-adjointness/01-sadj-opening.md
source_hash: "2c5f460b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathcal{H} = L^2(0, 1)$ olsun ve $A_c = -i \frac{d}{dx}$'in tanım kümesi, $\mathcal{H}$'de yoğun olan $C_c^\infty(0, 1)$ olsun. Bu, @eq:ubd-four-domains içindeki $A_c$ operatörünün $-i$ katıdır ve Bölüm 1'in adlarını aynı biçimde koruruz. $u, v \in C_c^\infty(0, 1)$ için bir kısmi integrasyonun sınır terimi yoktur, dolayısıyla şu geçerlidir:
$$ \langle v, A_c u \rangle = \int_0^1 \overline{v} \, (-i u') \, dx = \int_0^1 \overline{(-i v')} \, u \, dx = \langle A_c v, u \rangle . $$ {#eq:sadj-momentum-symmetric}
Bu özelliği taşıyan bir operatöre simetrik denir. $A_c$'nin, simetrik bir matris gibi, özvektörlerden oluşan ortonormal bir tabanı var mıdır?

Hiç özvektörü yoktur: $-i u' = z u$ ise $u = c e^{izx}$'tir ve bu fonksiyonun $(0, 1)$ içinde kompakt desteği yalnızca $c = 0$ iken vardır. Güçlük tanım kümesindedir. Onu, uçlarda sıfır olması gerekmeyen fonksiyonlara büyütelim. $\theta \in [0, 2\pi)$'yi sabit tutalım ve $A_\theta = -i \frac{d}{dx}$ şu küme üzerinde tanımlansın:
$$ D(A_\theta) = \{ u \in H^1(0, 1) : u(1) = e^{i\theta} u(0) \} . $$ {#eq:sadj-momentum-theta}
$u, v \in D(A_\theta)$ için bir kısmi integrasyon $\langle v, A_\theta u \rangle - \langle A_\theta v, u \rangle = -i \big( \overline{v(1)} u(1) - \overline{v(0)} u(0) \big) = -i \, \overline{v(0)} u(0) \big( |e^{i\theta}|^2 - 1 \big) = 0$ verir. Demek ki $A_\theta$ da simetriktir ve $A_c \subset A_\theta$'dır ($C_c^\infty(0, 1)$'deki fonksiyonlar iki uçta da sıfırdır). Şimdi, $u(1) = e^{i\theta} u(0)$ ile $-i u' = \lambda u$, $u = e^{i\lambda x}$ için ancak ve ancak $e^{i\lambda} = e^{i\theta}$ ise sağlanır. Özdeğerler $k \in \mathbb{Z}$ olmak üzere $\lambda_k = \theta + 2\pi k$, özfonksiyonlar $e^{i(\theta + 2\pi k)x} = e^{i\theta x} e^{2\pi i k x}$'tir. $e^{i\theta x}$ ile çarpma $L^2(0, 1)$ üzerinde üniterdir ve $e^{2\pi i k x}$ fonksiyonları N8 gereğince tam bir ortonormal sistem oluşturur. Demek ki $A_\theta$'nın özfonksiyonları bir [[complete-orthonormal-system|tam ortonormal sistem]] oluşturur ve $A_\theta$, gerçek $\theta + 2\pi k$ özdeğerleriyle köşegendir. @fig:sadj-opening içindeki resim $\theta$ hareket ederken bunları gösteriyor.

Tanım kümesini bir kez daha, $H^1(0, 1)$'in tamamına büyütün ve operatöre $A_{\max}$ deyin. O zaman her $z \in \mathbb{C}$, özfonksiyonu $e^{izx}$ olan bir özdeğerdir. $z = i$ için $e^{-x}$ özfonksiyonu $\langle e^{-x}, A_{\max} e^{-x} \rangle = i \lVert e^{-x} \rVert^2$ verir; bu gerçek değildir, dolayısıyla $A_{\max}$ simetrik değildir.

Demek ki formülü aynı olan üç operatörün bir $A_c \subset A_\theta \subset A_{\max}$ zinciri vardır. $\alpha = e^{-i\theta}$ ile @exr:ubd-boundary-spectrum gereğince $A_\theta$'nın spektrumu $\theta + 2\pi \mathbb{Z}$'dir ve @prop:ubd-spectrum-examples gereğince $\sigma(A_{\max}) = \mathbb{C}$'dir. $A_c$ operatörü kapalı değildir (@ex:ubd-cc-not-closed). $\bar A_c$ kapanışının tanım kümesi, $u(0) = u(1) = 0$ olan $u \in H^1(0, 1)$ fonksiyonlarının $H^1_0(0, 1)$ uzayıdır (@exr:ubd-closure-cc) ve $\bar A_c - z$'nin görüntüsü $e^{i \bar z x}$'e ortogonal olduğundan spektrumu $\mathbb{C}$'dir.

$[0, 1]$ üzerindeki bir parçacığın momentumu $A_\theta$ operatörlerinden hangisidir? Her biri öyledir: $A_\theta$, bir halka üzerindeki bir parçacığı betimler; halkadan geçen bir manyetik akı her turda $e^{i\theta}$ fazını ekler. Matematik bunlar arasında seçim yapamaz, ama seçeneklerin tam olarak bir çember oluşturduğunu söyleyebilir. Minimal $A_c$ operatörünün iki “eksiği” vardır; @ex:sadj-momentum-indices bunları $(1, 1)$ eksiklik indeksleriyle sayar, @sec:sadj-extensions ise onları koşulların çemberine dönüştürür.

::: check chk:sadj-opening
1. $A_\pi$'nin özdeğerleri nelerdir ve mutlak değerce en küçükleri hangileridir?
2. $\frac{1}{2}$, $\bar A_c$'nin bir özdeğeri midir? $\bar A_c$'nin spektrumunda mıdır?
:::
