---
title: "Harmonik osilatör"
source: content/N8-fourier-analysis/11-uncertainty/03-uncp-oscillator.md
source_hash: "f12dac45"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Heisenberg eşitsizliği bir çarpımı sınırlar. $\lVert xf \rVert^2 + \lVert \xi \hat f \rVert^2$ toplamının da bir sınırı vardır ve bu, bir özdeğer problemidir. $f \in \mathcal{S}(\mathbb{R})$ için şöyle olsun:
$$ A f = -f'' + 4\pi^2 x^2 f . $$ {#eq:uncp-oscillator}
Kuantum mekaniğinde bu operatör, birimler farkıyla, bir yaya bağlı bir parçacığın enerjisidir ve ona *harmonik osilatör* denir. Özdeğerlerini birinci mertebeden iki operatörle buluruz:
$$ C f = xf - \frac{1}{2\pi} f' , \qquad D f = xf + \frac{1}{2\pi} f' . $$ {#eq:uncp-ladder}
Bunlara *yaratma* ve *yok etme* operatörü denir. Kısım 6.4, $C$'yi Hermite fonksiyonları üzerinde $C h_n = \frac{1}{\sqrt{2\pi}} h_{n+1}$ ile kullandı; @exr:plch-oscillator ise $D h_n = \frac{2n}{\sqrt{2\pi}} h_{n-1}$ verir.

$(xf)' = f + x f'$ olduğundan şu geçerlidir:
$$ C D f = x^2 f - \frac{1}{4\pi^2} f'' - \frac{1}{2\pi} f , \qquad D C f = x^2 f - \frac{1}{4\pi^2} f'' + \frac{1}{2\pi} f . $$ {#eq:uncp-commutator}
Demek ki $DC - CD = \frac1\pi I$ ve $A = 4\pi^2 CD + 2\pi I = 4\pi^2 DC - 2\pi I$'dır.

::: proposition prop:uncp-oscillator (Osilatör) {lean="none: Mathlib has no harmonic oscillator and no Hermite functions"}
$A$, $\mathcal{S}(\mathbb{R})$ üzerindeki @eq:uncp-oscillator operatörü olsun.

1. $n \ge 0$ için $A h_n = 2\pi (2n + 1) h_n$'dir. $f \in \mathcal{S}(\mathbb{R})$ ve $f \ne 0$ olmak üzere $A f = \lambda f$ ise bir $n$ için $\lambda = 2\pi(2n + 1)$'dir ve $f$, $h_n$'nin bir katıdır.
2. $f \in \mathcal{S}(\mathbb{R})$ için $\widehat{A f} = A \hat f$'dir.
3. $f \in \mathcal{S}(\mathbb{R})$ için şu geçerlidir:
$$ \langle f, A f \rangle = 4\pi^2 \big( \lVert xf \rVert^2 + \lVert \xi \hat f \rVert^2 \big) \ge 2\pi \lVert f \rVert^2 , $$ {#eq:uncp-energy}
ve eşitlik ancak ve ancak $f$, $h_0 = e^{-\pi x^2}$'nin bir katı ise sağlanır.
:::

::: proof
Madde 1. $h_0' = -2\pi x h_0$ olduğundan $D h_0 = 0$ ve $A h_0 = 2\pi h_0$'dır. Ayrıca $A C = 4\pi^2 C D C + 2\pi C = C (4\pi^2 D C + 2\pi I) = C (A + 4\pi I)$'dır. Demek ki $A h_n = \lambda_n h_n$ ise $A C h_n = (\lambda_n + 4\pi) C h_n$ olur. $C h_n$, $h_{n+1}$'in bir katı olduğundan tümevarım $\lambda_n = 2\pi(2n + 1)$ verir.

Kısmi integrasyon $\mathcal{S}(\mathbb{R})$ üzerinde $\langle f, A g \rangle = \langle A f, g \rangle$ verir. $\langle f, Af \rangle \ge 0$ olduğundan bir $\lambda$ özdeğeri gerçektir. $A f = \lambda f$ ise $\lambda \langle h_n, f \rangle = \langle h_n, A f \rangle = \langle A h_n, f \rangle = \lambda_n \langle h_n, f \rangle$ olur. Demek ki $\lambda_n \ne \lambda$ olan her $n$ için $f \perp h_n$'dir. Hermite fonksiyonları tamdır (@thm:plch-hermite-basis), dolayısıyla $f \ne 0$ olması bir $n$ için $\lambda = \lambda_n$ olmasını gerektirir ve o zaman $f$, $h_n$'nin bir katıdır.

Madde 2. @prop:ftr-derivative gereğince $-f''$'nün dönüşümü $4\pi^2 \xi^2 \hat f$, $4\pi^2 x^2 f$'ninki ise $-\hat f''$'dür. İki terim yer değiştirir.

Madde 3. Kısmi integrasyon $\langle f, -f'' \rangle = \lVert f' \rVert^2 = 4\pi^2 \lVert \xi \hat f \rVert^2$ verir. Aynı biçimde $\langle f, C g \rangle = \langle D f, g \rangle$'dir, dolayısıyla şu geçerlidir:
$$ \langle f, A f \rangle = 4\pi^2 \langle f, C D f \rangle + 2\pi \lVert f \rVert^2 = 4\pi^2 \lVert D f \rVert^2 + 2\pi \lVert f \rVert^2 . $$
Bu, eşitsizliği verir. Eşitlik $D f = 0$, yani $f' = -2\pi x f$ demektir, dolayısıyla $f = c \, e^{-\pi x^2}$'dir.
:::

$C$'nin her uygulanışı özdeğeri $4\pi$ artırır, $D$'nin her uygulanışı ise, $D h_0 = 0$ inişi durdurana kadar, $4\pi$ azaltır. @fig:uncp-oscillator içindeki resim ilk dört düzeyi gösteriyor. Madde 2, $h_n$'nin neden Fourier dönüşümünün de bir özfonksiyonu olduğunu açıklar. Dönüşüm $A$ ile değişmelidir, dolayısıyla $\lambda_n$'nin bir doğru olan özuzayını kendi içine gönderir.

::: figure fig:uncp-oscillator {fig=n8-uncp-oscillator width=0.75}
$4\pi^2 x^2$ parabolü ve osilatörün $2\pi, 6\pi, 10\pi, 14\pi$ düzeyleri. $n$'nin düzeyi üzerinde, bu düzey sıfır çizgisi alınarak çizilen normalleştirilmiş $e_n$ Hermite fonksiyonu durur.
:::

## En alt düzey Heisenberg'in sınırıdır

İki eşitsizlik aynı şeyi söyler. $2st \le s^2 + t^2$ gereğince @eq:uncp-heisenberg, $\lVert xf \rVert^2 + \lVert \xi \hat f \rVert^2 \ge \frac{1}{2\pi} \lVert f \rVert^2$ verir; bu, @eq:uncp-energy eşitsizliğidir.

Tersine, $f \in \mathcal{S}(\mathbb{R})$, $f \ne 0$ ve $t > 0$ için $f_t(x) = f(tx)$ olsun. Değişken değişikliği $\lVert f_t \rVert^2 = t^{-1} \lVert f \rVert^2$, $\lVert x f_t \rVert^2 = t^{-3} \lVert xf \rVert^2$ ve $\lVert \xi \hat f_t \rVert^2 = t \, \lVert \xi \hat f \rVert^2$ verir. @eq:uncp-energy eşitsizliğini $f_t$'ye uygular ve $t$ ile çarparız:
$$ \frac{\lVert xf \rVert^2}{t^2} + t^2 \, \lVert \xi \hat f \rVert^2 \ge \frac{1}{2\pi} \lVert f \rVert^2 . $$ {#eq:uncp-dilated}
$t^2 = \lVert xf \rVert / \lVert \xi \hat f \rVert$ için soldaki iki terim eşittir ve toplamları $2 \lVert xf \rVert \lVert \xi \hat f \rVert$'dir. Bu, Heisenberg eşitsizliğidir. Demek ki içindeki $4\pi$ sabiti, osilatörün en küçük özdeğeri olan $2\pi$'den gelir.

::: check chk:uncp-oscillator
1. Normalleştirilmiş Hermite fonksiyonu $f = e_3$ için $\langle f, A f \rangle$ nedir?
2. $D C h_0$'ı @eq:uncp-commutator eşitliklerinden, türev almadan hesaplayın.
3. Hangi $f \in \mathcal{S}(\mathbb{R})$ için $\lVert xf \rVert^2 + \lVert \xi \hat f \rVert^2 = \frac{1}{2\pi} \lVert f \rVert^2$ olur?
:::
