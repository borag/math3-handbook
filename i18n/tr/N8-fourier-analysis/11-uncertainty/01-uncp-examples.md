---
title: "Dar ve geniş"
source: content/N8-fourier-analysis/11-uncertainty/01-uncp-examples.md
source_hash: "3b21569e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Ölçekleme

$\delta > 0$ olmak üzere $g(x) = f(\delta x)$ ise $\hat g(\xi) = \delta^{-1} \hat f(\xi/\delta)$ olur (@prop:ftr-rules). Demek ki ölçekleme, bir tarafı, öbür tarafı genişlettiği çarpanla daraltır. Gauss fonksiyonu için bu, @fig:uncp-opening içindeki genişliklerin çarpımıdır. Ama başka bir fonksiyon iki tarafta da dar olabilirdi. Bunu dışlamak için bütün fonksiyonlar üzerinden bir sınıra ihtiyacımız vardır.

En sıkı anlamda genişlik, dışında fonksiyonun $0$ olduğu bir aralığın uzunluğudur. Bu ölçüyle hiçbir fonksiyon iki tarafta birden dar değildir ve bunun nedeni karmaşık analizden gelir.

::: proposition prop:uncp-compact-support (Kompakt destekli fonksiyonların dönüşümleri) {lean="none: Mathlib has no entire extension of the transform of a function with compact support"}
$f \in L^1(\mathbb{R})$, $[-R, R]$ dışında hemen her yerde $0$ olsun.

1. Aşağıdaki
$$ F(z) = \int_{-R}^{R} f(x) \, e^{-2\pi i x z} \, dx \qquad (z \in \mathbb{C}) $$ {#eq:uncp-extension}
fonksiyonu tamdır, $\mathbb{R}$ üzerinde $\hat f$'ye eşittir ve $|F(\xi + i\eta)| \le e^{2\pi R |\eta|} \lVert f \rVert_1$ eşitsizliğini sağlar.
2. $\hat f$, bir yığılma noktası olan bir gerçek sayı kümesi üzerinde $0$ ise hemen her yerde $f = 0$'dır. Demek ki $f \ne 0$ için $f$ ve $\hat f$ fonksiyonlarının ikisi birden kompakt destekli olamaz.
:::

::: proof
1\. madde için üstel fonksiyonu seriye açın. Sabit bir $z$ için $\sum_k \frac{(-2\pi i x z)^k}{k!} f(x)$'in kısmi toplamları, integrallenebilir olan $e^{2\pi R |z|} |f(x)|$ ile sınırlıdır. Baskın yakınsaklık (@thm:mct-dominated) gereğince şu geçerlidir:
$$ F(z) = \sum_{k=0}^{\infty} \frac{(-2\pi i)^k}{k!} \Big( \int_{-R}^R x^k f(x) \, dx \Big) z^k . $$
Bu kuvvet serisi her $z$ için yakınsar, dolayısıyla $F$ tamdır. Sınır $|e^{-2\pi i x (\xi + i\eta)}| = e^{2\pi x \eta}$ eşitliğinden çıkar.

2\. madde için: $F$, bir yığılma noktası olan bir küme üzerinde $0$'dır, dolayısıyla $F = 0$'dır (@thm:cif-identity). O zaman $\hat f = 0$'dır ve hemen her yerde $f = 0$'dır (@cor:ftr-injective).
:::

$L^2(\mathbb{R})$'de kompakt destekli bir fonksiyon, Cauchy-Schwarz eşitsizliği gereğince $L^1(\mathbb{R})$'dedir, dolayısıyla önerme ona uygulanır. Birinci madde daha genel olarak geçerlidir. $e^{c|x|} f$ her $c > 0$ için integrallenebilirse, $[-R, R]$ yerine $\mathbb{R}$ üzerinden alınan integral, $e^{2\pi |z| |x|} |f(x)|$ sınırıyla aynı ispat gereğince, bir tam fonksiyondur. Bunu Kısım 11.4'te kullanırız.

## Kısa bir ton

$T$ süresi boyunca süren $\nu$ frekanslı bir ton, $[-\frac T2, \frac T2]$ üzerinde $f(t) = e^{2\pi i \nu t}$, başka yerlerde $0$ olan fonksiyondur. Kutunun dönüşümü (@ex:ftr-four) ve modülasyon kuralı şunu verir:
$$ \hat f(\xi) = \frac{\sin \pi T (\xi - \nu)}{\pi (\xi - \nu)} . $$ {#eq:uncp-tone}
Bunun ana tepesi $\nu$'dedir ve $\nu - \frac1T$ ile $\nu + \frac1T$ sıfırlarının arasındadır. Saf bir tonun yalnızca bir frekansı vardır, ama sona eren bir tonun, genişliği yaklaşık $\frac2T$ olan bir frekans bandı vardır.

::: example ex:uncp-tone (440 hertzlik bir ton)
$\nu = 440$ Hz olsun. Ton bir saniye sürerse tepe $439$ Hz'den $441$ Hz'ye uzanır. Saniyenin yüzde biri kadar sürerse tepe $340$ Hz'den $540$ Hz'ye uzanır. Bu bant, her iki yanda bir piyanonun birkaç notasının frekanslarını içerir ve bir notadan çok bir tıkırtı duyarsınız.
:::

Kısım 11.2 ve 11.3 genişliği varyansla, Kısım 11.4 ise azalma hızıyla ölçer. Kısım 11.5 kompakt desteğe geri döner ve 1. maddenin bir karşıtını ispatlar. Kısım 11.6 sonlu devirli grupları, Kısım 11.7 ise zamanı ve frekansı birlikte ele alır.

::: check chk:uncp-examples
1. $f$, $[0, 1]$'in gösterge fonksiyonu olsun. $\hat f$'nin sınırlı bir aralıkta kaç sıfırı olabilir?
2. Bir radar darbesi $1$ mikrosaniye sürüyor. Dönüşümünün ana tepesi ne kadar geniştir?
3. $L^1(\mathbb{R})$'de, her $\xi > 100$ için $\hat f(\xi) = 0$ olan kompakt destekli bir $f \ne 0$ var mıdır?
:::
