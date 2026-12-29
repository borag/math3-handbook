---
title: "Green fonksiyonu ve teoremin ifadesi"
source: content/N15-several-complex-variables/12-ohsawa-takegoshi/02-otex-statement.md
source_hash: "d6d8db82"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Teoremin sabiti, son koordinatın değer aldığı $D$ bölgesinden gelir. Bu, $D$ üzerinde negatif bir alt harmonik fonksiyonun bir noktada $-\infty$'a ne kadar hızlı gidebileceğini ölçen bir sayıdır.

## Bir düzlem bölgesinin Green fonksiyonu

$D \subset \mathbb{C}$ sınırlı bir bölge ve $a \in D$ olsun. $\mathcal{G}_a$, $D$ üzerinde, $a$ yakınındaki $z \ne a$ için $v(z) - \log \lvert z - a \rvert$'si üstten sınırlı olan bütün $v \le 0$ alt harmonik fonksiyonlarının kümesi olsun. Şunu alıyoruz:
$$ G_D(z, a) = \sup \{ v(z) : v \in \mathcal{G}_a \} , \qquad z \in D . $$ {#eq:otex-green}
Bu, $D$'nin, kutbu $a$ olan *Green fonksiyonudur* (Green's function); işareti, onu negatif yapan işarettir.

::: proposition prop:otex-green (Green fonksiyonu) {lean="none: not in Mathlib"}
$R = \sup_{z \in D} \lvert z - a \rvert$ olsun, $r > 0$ için $D(a, r) \subseteq D$ olsun ve $G = G_D(\cdot, a)$ yazalım.

1. $D$ üzerinde $\log \frac{\lvert z - a \rvert}{R} \le G(z)$ ve $D(a, r)$ üzerinde $G(z) \le \log \frac{\lvert z - a \rvert}{r}$'dir.
2. $G \in \mathcal{G}_a$'dır. Ayrıca $G$, $D \setminus \{a\}$ üzerinde harmoniktir ve $D$ üzerinde $G < 0$'dır.
3. $D \setminus \{a\}$ üzerindeki $H(z) = G(z) - \log \lvert z - a \rvert$ fonksiyonu $D$ üzerinde harmonik bir fonksiyona genişler ve $\frac1R \le e^{H(a)} \le \frac1r$'dir.
:::

::: proof
$a = 0$ alabiliriz.

*Madde 1.* $\log(\lvert z \rvert / R)$ fonksiyonu $\mathcal{G}_0$'dadır, dolayısıyla en çok $G$'dir. $v \in \mathcal{G}_0$, $0 < s < r$ ve $0 < \varepsilon < 1$ olsun. $0 < \lvert z \rvert < s$ kümesi üzerinde şu alt harmonik fonksiyona bakıyoruz:
$$ v(z) - (1 - \varepsilon) \log \frac{\lvert z \rvert}{s} . $$
Üst limiti $\lvert z \rvert = s$ çemberinin her noktasında en çok 0'dır ve 0'da $-\infty$'a gider. @prop:plsh-subharmonic önermesinin 1. maddesi gereğince en çok 0'dır. $\varepsilon \to 0$ ve $s \to r$ alın. Demek ki $0 < \lvert z \rvert < r$ için $v(z) \le \log(\lvert z \rvert / r)$'dir. O zaman $v$'nin 0 çevresindeki küçük çemberler üzerindeki ortalamaları $-\infty$'a gider, dolayısıyla aynı zamanda $v(0) = -\infty$'dur.

*Madde 2, bir değiştirme.* $\overline{D}(b, \rho) \subset D \setminus \{0\}$ olsun ve $-M$, $\log(\lvert z \rvert / R)$'nin bu disk üzerindeki minimumu olsun. $v \ge \log(\lvert z \rvert / R)$ olan bir $v \in \mathcal{G}_0$ alın. @eq:plsh-regular gereğince $\lvert z - b \rvert = \rho$ çemberi üzerinde $v$'ye azalan sürekli $g_k$ fonksiyonları vardır. Formülleri gereğince $-M \le g_k \le 0$'dır. @thm:harm-dirichlet-disc gereğince $\overline{D}(b, \rho)$ üzerinde sürekli, içeride harmonik ve çember üzerinde $g_k$'ye eşit $h_k$ fonksiyonları vardır. Maksimum ilkesi gereğince bunlar azalır ve $-M$ ile 0 arasındadır. $-h_k$ için Harnack ilkesi, @thm:harm-harnack-principle, $h = \lim h_k$'nin $D(b, \rho)$ üzerinde harmonik olduğunu söyler. $D(b, \rho)$ üzerinde $v^* = h$ ve $D$'nin geri kalanında $v^* = v$ olsun.

@prop:plsh-subharmonic önermesinin 2. maddesi gereğince $v \le h_k$'dir, dolayısıyla $v \le v^* \le 0$'dır. Çemberin bir $p$ noktasında $h$'nin üst limiti her $k$ için en çok $g_k(p)$'dir, dolayısıyla $v^*$ üstten yarı süreklidir. $p$ çevresindeki küçük çemberler için $v^*(p) = v(p) \le M_v(p, \cdot) \le M_{v^*}(p, \cdot)$'dir. Demek ki $v^* \in \mathcal{G}_0$'dır.

*Madde 2, sonuç.* Yalnızca $v^*$ fonksiyonlarını alırsak @eq:otex-green içindeki supremum değişmez, çünkü $v \in \mathcal{G}_0$ için $\max(v, \log(\lvert z \rvert/R)) \in \mathcal{G}_0$'dır. $D(b, \rho)$ üzerinde $-v^*$ fonksiyonları harmoniktir ve değerleri $[0, M]$'dedir. Harnack eşitsizliği, @thm:harm-harnack, gereğince şu geçerlidir:
$$ \lvert v^*(z) - v^*(b) \rvert \le \frac{2s}{\rho - s} \, M \qquad \text{şunun için: } \lvert z - b \rvert \le s < \rho . $$
$G$ supremumu aynı eşitsizliği sağlar, dolayısıyla $G$, $b$'de süreklidir. $b$ keyfî olduğundan $G$, $D \setminus \{0\}$ üzerinde süreklidir ve @prop:plsh-calculus önermesinin 2. maddesi gereğince orada alt harmoniktir. 1. madde gereğince $G(0) = -\infty$'dur ve $z \to 0$ için $G(z) \to -\infty$'dur. Demek ki $G$, $D$ üzerinde alt harmoniktir ve $G \in \mathcal{G}_0$'dır. Şimdi $G^* \in \mathcal{G}_0$ olması $G^* \le G \le G^*$ verir. O hâlde $G$, $D(b, \rho)$ üzerinde harmoniktir. $G$, 0 değerini alsaydı maksimum ilkesi gereğince $D$ üzerinde sabit olurdu ve bu, $G(0) = -\infty$ ile çelişir.

*Madde 3.* 1. madde gereğince $r$ yarıçaplı, merkezi çıkarılmış disk üzerinde $-\log R \le H \le - \log r$'dir. $0 < s < r$ olsun ve $w$, $\overline{D}(0, s)$ üzerinde sürekli, içeride harmonik ve çember üzerinde $H$'ye eşit olan fonksiyon olsun. $\varepsilon > 0$ için $0 < \lvert z \rvert < s$ üzerindeki $\pm (H - w) + \varepsilon \log(\lvert z \rvert / s)$ harmonik fonksiyonlarının üst limitleri bütün sınır noktalarında en çok 0'dır. Demek ki bunlar en çok 0'dır ve $\varepsilon \to 0$, $H = w$ verir. Bu alt ve üst sınırlar 0'da da süreklilik gereğince geçerlidir.
:::

::: definition def:otex-capacity (Bir noktaya göre kapasite) {lean="none: not in Mathlib"}
Sınırlı bir $D \subset \mathbb{C}$ bölgesinin $a$'daki **noktaya göre logaritmik kapasite**si (capacity with respect to a point) şu sayıdır:
$$ c_D(a) = \exp \lim_{z \to a} \bigl( G_D(z, a) - \log \lvert z - a \rvert \bigr) > 0 . $$ {#eq:otex-capacity}
:::

Küçük bir $D$'nin $c_D$'si büyüktür: $D_1 \subseteq D$ ise $D_1$ üzerinde $G_D \le G_{D_1}$'dir, dolayısıyla $c_D(a) \le c_{D_1}(a)$'dır. Bu sayı ötelemeler altında değişmez.

::: example ex:otex-disc (Diskler)
$D = D(a, R)$ için 1. maddede $r = R$ alabiliriz. Demek ki $G_D(z, a) = \log(\lvert z - a \rvert / R)$ ve $c_D(a) = 1/R$'dir.

$D = \Delta$ ve $a \in \Delta$ olsun. $T(z) = (z - a)/(1 - \bar a z)$ alın; bu, $\Delta$'nın $T(a) = 0$ olan, kendi üzerine biholomorf bir dönüşümüdür. $v \mapsto v \circ T$ dönüşümü $\mathcal{G}_0$'ı $\mathcal{G}_a$ üzerine götürür, çünkü $\lvert T(z) \rvert / \lvert z - a \rvert$, $a$ yakınında hem üstten hem alttan sınırlıdır. Demek ki şu geçerlidir:
$$ G_\Delta(z, a) = \log \Bigl\lvert \frac{z - a}{1 - \bar a z} \Bigr\rvert , \qquad c_\Delta(a) = \frac{1}{1 - \lvert a \rvert^2} . $$ {#eq:otex-disc-capacity}
:::

@fig:otex-green içinde $G$'nin bir dairesel halka üzerindeki seviye eğrilerini görüyoruz. Kutbun yakınında bunlar neredeyse çemberdir, uzakta ise sınırı izlerler.

::: figure fig:otex-green {fig=n15-otex-green width=0.6}
Yarıçapları 0.1 ve 1 olan dairesel halka üzerinde Green fonksiyonunun seviye eğrileri. Kutup, pozitif gerçek eksen üzerinde, merkeze 0.316 uzaklıktadır. Değerler $-2, -1, -0.5, -0.2, -0.1$ (düz) ve $-0.03$'tür (kesikli).
:::

$G$'nin değerleri her sınır noktasında 0'a yaklaşmak zorunda değildir. $\Delta$'dan $\frac12$ noktasını çıkarırsak, aşağıdaki kontrol sorusunda istendiği gibi, $G_D(z, 0)$ yine $\log \lvert z \rvert$'dir. Sınır değerlerini kullanmayacağız.

## Teorem

$z' \in \mathbb{C}^{n-1}$ olmak üzere $z = (z', z_n)$ yazıyoruz. $\{ z_n = 0 \}$ hiperdüzlemi üzerinde $\mathbb{C}^{n-1}$'in Lebesgue ölçüsünü kullanıyoruz. $n = 1$ için bu uzay, ölçüsü 1 olan bir noktadır.

::: theorem thm:otex-extension (Ohsawa-Takegoshi teoremi) {lean="none: not in Mathlib"}
$n \ge 1$ olsun, $D \subset \mathbb{C}$, $0 \in D$ olan sınırlı bir bölge olsun ve $\Omega \subseteq \mathbb{C}^{n-1} \times D$ sözde dışbükey olsun. $\varphi \in \operatorname{PSH}(\Omega)$ olsun ve $f$, $\Omega' = \{ z' \in \mathbb{C}^{n-1} : (z', 0) \in \Omega \}$ üzerinde holomorf olup şunu sağlasın:
$$ I = \int_{\Omega'} \lvert f(z') \rvert^2 e^{-\varphi(z', 0)} \, d\lambda(z') < \infty . $$
O zaman bütün $z' \in \Omega'$ için $F(z', 0) = f(z')$ olan ve şunu sağlayan bir $F \in \mathcal{O}(\Omega)$ vardır:
$$ \int_\Omega \lvert F \rvert^2 e^{-\varphi} \, d\lambda \le \frac{\pi}{c_D(0)^2} \int_{\Omega'} \lvert f(z') \rvert^2 e^{-\varphi(z', 0)} \, d\lambda(z') . $$ {#eq:otex-extension}
:::

Bu, Błocki'nin sabitiyle [@blocki2013], **Ohsawa-Takegoshi teoremi**dir (Ohsawa-Takegoshi theorem) [@ohsawatakegoshi1987]. İlk sabit daha büyüktü. Dört açıklama teoremin ifadesini anlatır.

1. Sabit yalnızca $D$'ye bağlıdır. $n$'ye, $\varphi$'ye ya da $\Omega$'nın biçimine bağlı değildir. $D = D(0, R)$ diski için $\pi R^2$'dir ve Kısım 12.1'deki örnek gereğince bu en iyi sayıdır.
2. $\Omega$ kümesi $z'$ yönlerinde sınırsız olabilir; $\Omega$ ve $\Omega'$ bağlantılı olmak zorunda değildir. $\Omega'$ boşsa $F = 0$ bir genişlemedir.
3. $\varphi = -\infty$ olan yerde $e^{-\varphi} = \infty$ ve $0 \cdot \infty = 0$ alıyoruz. $\Omega'$'nün bir bileşeni üzerinde $\varphi = -\infty$ ise $I < \infty$ olması orada $f = 0$ olmasını zorunlu kılar. $\Omega$'nın bir bileşeni üzerinde $\varphi = -\infty$ ise @eq:otex-extension onun üzerinde $F = 0$ olmasını zorunlu kılar.
4. $I = \infty$ durumu dışarıda bırakılmıştır, çünkü her genişleme eşitsizliği sağlardı. $n \ge 2$ için @thm:lvpb-hyperplane gereğince bir genişleme vardır.

::: example ex:otex-ball (Bir diskten bir yuvara)
$\Omega = B_2$, $\mathbb{C}^2$'de koordinatları $(z, w)$ olan birim yuvar olsun; $\varphi = 0$ ve $\Delta$ diski olan $w = 0$ dilimi üzerinde $f = 1$ olsun. Burada $D = \Delta$'dır ve teorem, normunun karesi en çok $\pi \cdot \pi = \pi^2$ olan bir genişleme vaat eder.

En iyi genişlemeyi bulabiliriz. $F$, $A^2(B_2)$'de herhangi bir genişleme olsun. $w \mapsto e^{i\theta} w$ dönmeleri üzerinden ortalaması yine bir genişlemedir ve Cauchy-Schwarz eşitsizliği gereğince normu daha büyük değildir. $w$'yi döndürürsek bu ortalama değişmez, dolayısıyla kuvvet serisinde $w$'nin hiçbir kuvveti yoktur. O hâlde ortalama $F(z, 0) = 1$'dir. En iyi genişleme, normunun karesi $\lambda(B_2) = \frac{\pi^2}{2}$ olan 1 sabitidir. Yuvar, dilimden uzakta $\Delta \times \Delta$'dan daha incedir ve $\frac12$ çarpanı budur.
:::

::: check chk:otex-statement
1. @thm:otex-extension $n = 1$, $\varphi = 0$ ve $f = 1$ için ne der?
2. $D = \Delta \setminus \{ \frac12 \}$ ve $D$ üzerinde $v \in \mathcal{G}_0$ olsun. $v(z) + \varepsilon \log \frac{\lvert z - 1/2 \rvert}{2} - (1 - \varepsilon) \log \lvert z \rvert$ fonksiyonuyla $v(z) \le \log \lvert z \rvert$ olduğunu gösterin.
3. $\Omega \subseteq \mathbb{C}^{n-1} \times D(0, R)$ olsun ve bir $F$'nin @eq:otex-extension eşitsizliğini sağladığını varsayalım. Bu özelliği taşıyan yalnızca $F$ midir?
:::
