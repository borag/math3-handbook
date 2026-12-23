---
title: "Bir sözlük"
source: content/N16-ergodic-theory/07-spectral-theory/05-kpm-dictionary.md
source_hash: "260611be"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir nokta kütlesinin katsayıları büyüklüklerini korur, Lebesgue ölçüsününkiler ise $n = 1$'den itibaren $0$'dır. Wiener'in bir teoremine göre $\lvert \hat\sigma(n) \rvert^2$'lerin ortalamaları nokta kütlelerini görür, başka hiçbir şeyi görmez. $\sigma(\{x\}) > 0$ olan bir $x$ noktası $\sigma$'nın bir *atom*udur. Sonlu bir ölçünün en çok sayılabilir sayıda atomu vardır.

::: theorem thm:kpm-wiener (Wiener)
$\sigma$, $\mathbb{T}$ üzerinde sonlu bir Borel ölçüsü olsun.

1. Her $a \in \mathbb{T}$ için $\frac1N \sum_{n=0}^{N-1} e^{-2\pi i n a} \, \hat\sigma(n) \to \sigma(\{a\})$ olur.
2. $\frac1N \sum_{n=0}^{N-1} \lvert \hat\sigma(n) \rvert^2 \to \sum_x \sigma(\{x\})^2$ olur; toplam $\sigma$'nın atomları üzerindendir.
:::

::: proof
$D_N(t) = \frac1N \sum_{n<N} e^{2\pi i n t}$ olsun. O zaman $\lvert D_N \rvert \le 1$ ve $D_N(0) = 1$'dir. $\mathbb{T}$ içinde $t \ne 0$ için geometrik toplam $\lvert D_N(t) \rvert \le \frac{2}{N \lvert 1 - e^{2\pi i t} \rvert} \to 0$ verir. Demek ki $D_N$ her noktada $1_{\{0\}}$'a yakınsar.

1. Madde 1'deki ortalama $\int D_N(x - a) \, d\sigma(x)$'tir. Baskın yakınsaklık gereğince $\sigma(\{a\})$'ya yakınsar.
2. @thm:fub-fubini gereğince $\lvert \hat\sigma(n) \rvert^2 = \int \int e^{2\pi i n(x - y)} \, d\sigma(x) \, d\sigma(y)$'dir. Demek ki ortalama, $D_N(x - y)$'nin $\sigma \times \sigma$ için integralidir. Baskın yakınsaklık gereğince köşegenin ölçüsüne yakınsar; bu da $\int \sigma(\{y\}) \, d\sigma(y) = \sum_y \sigma(\{y\})^2$'dir.
:::

Demek ki ancak ve ancak $\lvert \hat\sigma(n) \rvert^2$'lerin ortalamaları $0$'a yakınsıyorsa $\sigma$'nın atomu yoktur. @lem:wmx-density-one gereğince bu, yoğunlukta $\hat\sigma(n) \to 0$ olduğunu söyler.

::: example ex:kpm-wiener (İki atom ve bir yoğunluk)
$\rho$'nun katsayıları $0.9^{\lvert n \rvert}$ olmak üzere $\sigma = 0.3 \, \delta_{0.2} + 0.2 \, \delta_{\sqrt2 - 1} + 0.5 \, \rho$ olsun. O zaman $\hat\sigma(n) = 0.3 e^{0.4 \pi i n} + 0.2 e^{2\pi i n(\sqrt2 - 1)} + 0.5 \cdot 0.9^{\lvert n \rvert}$'dir. $\lvert \hat\sigma(n) \rvert^2$'lerin ortalamaları $0.3^2 + 0.2^2 = 0.13$'e yakınsar (@fig:kpm-atoms).
:::

::: figure fig:kpm-atoms {fig=n16-kpm-atoms width=0.9}
@ex:kpm-wiener örneğindeki $\lvert \hat\sigma(n) \rvert^2$ sayıları (gri noktalar) ve $0 \le n < N$ üzerinden ortalamaları (çizgi). Kesikli çizginin yüksekliği $0.13$'tür.
:::

## Sistemin özellikleri

::: proposition prop:kpm-dictionary (Sözlük)
Tersinir olsun ya da olmasın, standart olsun ya da olmasın, bir sistem verilsin. $a \in \mathbb{T}$ için $P_a$, $L^2(\mu)$'nün kapalı $\{ h : Uh = e^{2\pi i a} h \}$ alt uzayı üzerine izdüşümü olsun.

1. Bütün $f \in L^2(\mu)$ için $\sigma_f(\{a\}) = \lVert P_a f \rVert^2$'dir. Demek ki $e^{2\pi i a}$, ancak ve ancak bir $\sigma_f$'nin $a$'da bir atomu varsa özdeğerdir.
2. $T$, ancak ve ancak bütün $f \in L^2(\mu)$ için $\sigma_f(\{0\}) = \big\lvert \int f \, d\mu \big\rvert^2$ ise ergodiktir.
3. $T$, ancak ve ancak $\int f \, d\mu = 0$ olan her $f \in L^2(\mu)$ için $\sigma_f$'nin atomu yoksa zayıf karıştırıcıdır.
4. $T$, ancak ve ancak $\int f \, d\mu = 0$ olan her $f \in L^2(\mu)$ için $n \to \infty$ iken $\hat\sigma_f(n) \to 0$ ise karıştırıcıdır.
:::

::: proof
1. $V = e^{-2\pi i a} U$ operatörü bir büzülmedir ve sabit kalan vektörleri $Uh = e^{2\pi i a}h$ olan $h$'lerdir. @thm:bkh-von-neumann gereğince $\frac1N \sum_{n<N} V^n f \to P_a f$ olur. $f$ ile iç çarpım $\frac1N \sum_{n<N} e^{-2\pi i n a} \, \hat\sigma_f(n) \to \langle P_a f, f \rangle = \lVert P_a f \rVert^2$ verir. @thm:kpm-wiener gereğince limit $\sigma_f(\{a\})$'dır.
2. $T$ ergodikse $P_0 f$, $\int f \, d\mu$ sabitidir. Tersine, $f \in L^2(\mu)$ değişmez olsun ve $\int f \, d\mu = 0$ olacak biçimde bir sabit çıkarın. O zaman $\lVert f \rVert^2 = \lVert P_0 f \rVert^2 = \sigma_f(\{0\}) = 0$'dır. Demek ki $L^2$ içindeki her değişmez fonksiyon sabittir ve @thm:mps-ergodic-forms gereğince $T$ ergodiktir.
3. $T$ zayıf karıştırıcı ve $\int f \, d\mu = 0$ olsun. @thm:wmx-eigenfunctions gereğince her $P_a f$ bir $c$ sabitidir. $U1 = 1$ olduğundan bu, $c \ne 0$ ile yalnızca $a = 0$ için olabilir. Ama $\langle P_0 f, 1 \rangle = \langle f, 1 \rangle = 0$'dır, dolayısıyla orada da $c = 0$'dır ve $\sigma_f$'nin atomu yoktur. Şimdi $T$ zayıf karıştırıcı olmasın ve $h$, sabit olmayan bir özfonksiyon olsun. Özdeğeri $1$ değilse $h$ sabitlere ortogonaldir ve $\sigma_h$ bir nokta kütlesidir. Özdeğeri $1$ ise $h - \int h \, d\mu$'yü alın.
4. $T$ karıştırıcıysa @prop:wmx-dense-family gereğince $\langle U^n f, f \rangle \to 0$ olur. Tersine, $A \in \mathcal{B}$ ve $f = 1_A - \mu(A)$ olsun. O zaman her $A$ için $\hat\sigma_f(n) = \mu(A \cap T^{-n}A) - \mu(A)^2 \to 0$ olur ve @prop:wmx-renyi gereğince $T$ karıştırıcıdır.
:::

Madde 1 ve @thm:kpm-wiener, her özfonksiyon sabitse ve $\int f \, d\mu = 0$ ise, @eq:wmx-weak-functions içindeki gibi, yoğunlukta $\langle U^n f, f \rangle \to 0$ olduğunun ikinci bir ispatını verir. @thm:wmx-eigenfunctions teoreminin ispatı kompakt bir operatör kullanmıştı. Burada işi ortalama ergodik teorem yapar.

::: example ex:kpm-dictionary (Altı sistem)
- *İrrasyonel dönme.* $f = e_1$ için ölçü $\delta_\alpha$'dır. $0$'da atomu yoktur. $\alpha$'daki atom, dönmenin zayıf karıştırıcı olmadığını gösterir.
- *İkiye katlama dönüşümü, iki yönlü Bernoulli kaydırmaları ve kedi dönüşümü.* @ex:kpm-first-measures gereğince bazı $f$ fonksiyonları için $\sigma_f = m$'dir. @sec:kpm-lebesgue kısmı, $\int f \, d\mu = 0$ olan her $f$ için bir yoğunluk bulur.
- *Markov kaydırması.* @ex:kpm-markov örneğindeki ölçünün yoğunluğu vardır ve kaydırma karıştırıcıdır.
- *Chacon dönüşümü.* Zayıf karıştırıcıdır, karıştırıcı değildir (@thm:wmx-chacon). $1$ numaralı kulenin bir $A$ katı ve $f = 1_A - m(A)$ için $\sigma_f$ ölçüsünün atomu yoktur. Ama o teoremin ispatı, $n \ge 1$ olan bütün $h_n$ yüksekliklerinde $\hat\sigma_f(h_n) \ge \frac{2}{27} - \frac{4}{81} = \frac{2}{81}$ verir, dolayısıyla katsayıları $0$'a yakınsamaz.
:::

$\sigma_f$'nin yoğunluğu varsa $\hat\sigma_f(n) \to 0$ olur (@exr:kpm-riemann-lebesgue). Demek ki integrali $0$ olan her $f$ için $\sigma_f$'nin yoğunluğu varsa sistem karıştırıcıdır. Genel olarak üniter operatörler için karşıtı yanlıştır (@exr:kpm-wiener-wintner).

::: check chk:kpm-dictionary
1. $\mathbb{T}$ üzerindeki bir ölçü için bütün $n$'lerde $\lvert \hat\sigma(n) \rvert = 1$'dir. Bu ölçü hakkında ne söyleyebilirsiniz?
2. $T$, $\frac14$ kadar dönme ve $f = 1_{[0, 1/4)}$ olsun. $\sigma_f(\{0\})$'ı bulun. Bu, $\big( \int f \, dm \big)^2$ midir?
3. @prop:kpm-dictionary önermesinin 2. maddesi neden tek bir $f$'yi değil de bütün $f$'leri gerektirir?
:::
