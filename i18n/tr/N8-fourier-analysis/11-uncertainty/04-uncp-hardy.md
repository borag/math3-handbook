---
title: "Hardy belirsizlik ilkesi"
source: content/N8-fourier-analysis/11-uncertainty/04-uncp-hardy.md
source_hash: "5bf1d66d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir $e^{-\pi a x^2}$ Gauss fonksiyonunun dönüşümü $e^{-\pi \xi^2 / a}$ gibi azalır. Bir fonksiyonun ve dönüşümünün ikisi birden bu çiftten daha hızlı azalamaz ve sınırda yalnızca Gauss fonksiyonları vardır.

::: theorem thm:uncp-hardy (Hardy teoremi) {lean="none: Mathlib has no Hardy uncertainty theorem"}
$a, b, K > 0$ ve $f : \mathbb{R} \to \mathbb{C}$, şunu sağlayan ölçülebilir bir fonksiyon olsun:
$$ |f(x)| \le K e^{-\pi a x^2} \ \text{ hemen her nokta için: } x , \qquad |\hat f(\xi)| \le K e^{-\pi b \xi^2} \ \text{ her frekans için: } \xi . $$ {#eq:uncp-hardy-bounds}

1. $ab = 1$ ise bir $c$ sabiti için hemen her yerde $f(x) = c \, e^{-\pi a x^2}$'dir.
2. $ab > 1$ ise hemen her yerde $f = 0$'dır.
3. $ab < 1$ ise, bir $K$ için @eq:uncp-hardy-bounds sınırlarını sağlayan fonksiyonlar sonsuz boyutlu bir vektör uzayı oluşturur.
:::

Buna **Hardy belirsizlik ilkesi** (Hardy's uncertainty principle) denir. Birinci sınır $f$'yi integrallenebilir yapar, dolayısıyla $\hat f$ her noktada tanımlıdır. @fig:uncp-hardy içindeki resim üç durumu $a = 1$ için gösteriyor.

::: figure fig:uncp-hardy {fig=n8-uncp-hardy width=1.0}
$b = \frac12, 1, 2$ için $f$'nin $e^{-\pi x^2}$ sınırı (düz çizgi) ve dönüşümü $\sqrt b \, e^{-\pi b \xi^2}$ olan $e^{-\pi x^2 / b}$ Gauss fonksiyonu (kesikli çizgi). Bir $e^{-\pi a' x^2}$ Gauss fonksiyonu iki sınırı da ancak ve ancak $1 \le a' \le \frac1b$ ise sağlar. $b = \frac12$ için bunlar iki eğrinin arasındaki Gauss fonksiyonlarıdır, $b = 1$ için yalnızca bir tane vardır, $b = 2$ için ise hiç yoktur.
:::

## Sektörler için bir maksimum ilkesi

İspat, $\hat f$'yi karmaşık düzleme genişletir ve eksenler üzerindeki sınırları kullanır. Maksimum modül ilkesi sınırlı bir bölge gerektirir. Sınırsız bir sektörde bozulabilir: $e^{-iz^2}$'nin modülü, birinci çeyrek düzlemin iki kenarında $1$, $z = r e^{i\pi/4}$'te ise $e^{r^2}$'dir. Sıradaki sonuç, ilkenin daha yavaş büyüyen fonksiyonlar için geçerli olduğunu söyler.

::: proposition prop:uncp-phragmen-lindelof (Bir sektör için Phragmén-Lindelöf ilkesi) {lean="none: Mathlib has the Phragmén-Lindelöf principle for strips and quadrants but not for a sector of any angle"}
$0 < \theta \le \pi$ ve $S = \{ r e^{i\varphi} : r > 0, \ 0 < \varphi < \theta \}$ olsun. $G$, $\overline S$ üzerinde sürekli ve $S$ üzerinde holomorf olsun ve iki sınır ışını üzerinde $|G| \le M$ olsun. $K, B \ge 0$ ve $0 \le \rho < \frac{\pi}{\theta}$ sabitleriyle
$$ |G(z)| \le K e^{B |z|^\rho} \qquad (z \in S) $$ {#eq:uncp-sector-growth}
olduğunu varsayalım. O zaman $\overline S$ üzerinde $|G| \le M$ olur.
:::

::: proof
$G$'yi, sektörde azalan ve $1$'e yakın olan bir fonksiyonla çarparız. $\rho < \sigma < \frac\pi\theta$ olan bir $\sigma$ alın ve $\varepsilon > 0$ için şöyle olsun:
$$ G_\varepsilon(z) = G(z) \exp\!\big( {-\varepsilon} \, (e^{-i\theta/2} z)^\sigma \big) , \qquad (r e^{i\psi})^\sigma = r^\sigma e^{i\sigma\psi} \ \text{ şu koşulla: } |\psi| \le \tfrac\theta2 . $$
Çarpanın modülü $\exp(-\varepsilon r^\sigma \cos \sigma\psi)$'dir ve $\cos \sigma\psi \ge \cos \frac{\sigma\theta}{2} > 0$'dır. Demek ki ışınlar üzerinde $|G_\varepsilon| \le M$'dir. $|z| = R$ yayı üzerinde şu geçerlidir:
$$ |G_\varepsilon(z)| \le K \exp\!\big( B R^\rho - \varepsilon R^\sigma \cos \tfrac{\sigma\theta}{2} \big) \to 0 \qquad (R \to \infty) . $$
Büyük $R$ için bu, en çok $M$'dir ($M = 0$ ise $M$ yerine herhangi bir pozitif sayı koyun). @cor:cif-maximum-boundary gereğince $\overline S$'nin $|z| \le R$ olan parçası üzerinde $|G_\varepsilon| \le M$'dir. Demek ki $\overline S$ üzerinde $|G_\varepsilon| \le M$'dir ve $\varepsilon \to 0$ almak $|G| \le M$ verir.
:::

Çeyrek düzlem için $\theta = \frac\pi2$'dir ve $\rho$ için sınır $2$'dir. $e^{-iz^2}$ örneğinde $\rho = 2$'dir, dolayısıyla koşul keskindir.

## Hardy teoreminin ispatı

::: proof
$\hat f$'yi bir $F$ tam fonksiyonuna genişletir ve $e^{\pi z^2} F(z)$'nin sınırlı olduğunu gösteririz.

Madde 1. $f(x)$ yerine, dönüşümü $\sqrt a \hat f(\sqrt a \xi)$ olan $f(x / \sqrt a)$'yı koyun. Bu, iddiayı, yeni bir $K$ sabitiyle, $a = b = 1$ durumuna indirger. $e^{c|x|} f$ her $c$ için integrallenebilir olduğundan $F(z) = \int f(x) e^{-2\pi i x z} \, dx$ tamdır (Kısım 11.1) ve şu geçerlidir:
$$ |F(\xi + i\eta)| \le K \int_{\mathbb{R}} e^{-\pi x^2 + 2\pi x \eta} \, dx = K e^{\pi \eta^2} . $$ {#eq:uncp-hardy-entire}
$G(z) = e^{\pi z^2} F(z)$ olsun. $|e^{\pi z^2}| = e^{\pi(\xi^2 - \eta^2)}$ olduğundan şunu elde ederiz:
$$ |G(\xi + i\eta)| \le K e^{\pi \xi^2} , \qquad |G(\xi)| \le K \quad (\xi, \eta \in \mathbb{R}) . $$ {#eq:uncp-hardy-quotient}
Demek ki iki eksen üzerinde de $|G| \le K$'dir. Bir çeyrek düzlemde $G$, $e^{\pi |z|^2}$ gibi büyüyebilir ve bu, @prop:uncp-phragmen-lindelof önermesinin dışarıda bıraktığı $\rho = 2$ üssüdür. Bir adıma daha ihtiyacımız vardır.

$\delta > 0$ ve birinci çeyrek düzlemde $G_\delta(z) = e^{i \delta z^2} G(z)$ olsun. $z = r e^{i\varphi}$'de yeni çarpanın modülü $e^{-\delta r^2 \sin 2\varphi} \le 1$'dir, dolayısıyla şu geçerlidir:
$$ |G_\delta(r e^{i\varphi})| \le K \exp\!\big( r^2 \cos\varphi \, ( \pi \cos\varphi - 2\delta \sin\varphi ) \big) . $$
$\tan \theta \ge \frac{\pi}{2\delta}$ olan bir $\theta \in (0, \frac\pi2)$ seçin. $\theta \le \varphi \le \frac\pi2$ için üs en çok $0$'dır, dolayısıyla orada $|G_\delta| \le K$'dir. $0 < \varphi < \theta$ sektöründe iki ışın üzerinde de $|G_\delta| \le K$'dir, sektörün tamamında ise $|G_\delta(z)| \le K e^{\pi |z|^2}$'dir. Şimdi $2 < \frac\pi\theta$'dır, dolayısıyla @prop:uncp-phragmen-lindelof uygulanır ve $|G_\delta| \le K$ verir. Demek ki bütün çeyrek düzlemde $|G_\delta| \le K$'dir ve $\delta \to 0$ almak $|G| \le K$ verir.

$G(-z)$, $\overline{G(\bar z)}$ ve $\overline{G(-\bar z)}$ fonksiyonları da tamdır ve @eq:uncp-hardy-quotient sınırlarını sağlar. Demek ki dört çeyrek düzlemin hepsinde $|G| \le K$'dir. Liouville teoremi (@thm:cif-liouville) gereğince $G$ bir $c$ sabitidir ve $\hat f(\xi) = c \, e^{-\pi \xi^2}$ olur. Bu, $c \, e^{-\pi x^2}$'nin dönüşümüdür, dolayısıyla hemen her yerde $f(x) = c \, e^{-\pi x^2}$'dir (@cor:ftr-injective). Ölçeklemeyi geri almak, başlangıçtaki fonksiyon için $c \, e^{-\pi a x^2}$ verir.

Madde 2. $a' = \frac1b < a$ olsun. O zaman $|f(x)| \le K e^{-\pi a' x^2}$ ve $a' b = 1$'dir, dolayısıyla 1. madde hemen her yerde $f(x) = c \, e^{-\pi a' x^2}$ verir. $a$'lı sınır gereğince hemen her $x$ için $|c| \le K e^{-\pi (a - a') x^2}$'dir, dolayısıyla $c = 0$ olur.

Madde 3. $a < a' < \frac1b$ olan bir $a'$ alın. Her $n$ için $x^n e^{-\pi a' x^2}$'nin dönüşümü, bir polinom ile $e^{-\pi \xi^2 / a'}$'nün çarpımıdır (@prop:ftr-derivative). Demek ki fonksiyon ve dönüşümü bir $K$ için @eq:uncp-hardy-bounds sınırlarını sağlar.
:::

@eq:uncp-hardy-entire gereğince $F$'nin mertebesi (@def:ent-order) en çok $2$'dir; bu, $e^{-\pi z^2}$'nin mertebesidir (@prop:ent-order-examples). Demek ki $ab = 1$ durumunu bu büyüme belirlemez. Onu iki eksen üzerindeki sınırlar belirler.

::: check chk:uncp-hardy
1. $|f(x)| \le e^{-4x^2}$ ve $|\hat f(\xi)| \le e^{-4\xi^2}$ olan bir $f \ne 0$ var mıdır?
2. @prop:uncp-phragmen-lindelof üst yarı düzlemde hangi $\rho$'lar için uygulanır?
3. $\hat f$ için sınırı yalnızca $\xi \ge 0$ için bilirsek 1. maddenin ispatının hangi adımı bozulur?
:::
