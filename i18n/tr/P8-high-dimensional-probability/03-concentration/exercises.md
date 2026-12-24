---
title: Alıştırmalar
source: content/P8-high-dimensional-probability/03-concentration/exercises.md
source_hash: "284909b3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:cms-cap-bound {level=1}
$n = 10\,000$ ve $\varepsilon = \frac1{20}$ olsun.

1. $\langle \xi, u \rangle \ge \varepsilon$ takkesi için @prop:cms-cap ile verilen sınırı hesaplayın. `Cap` fonksiyonu $2.83 \cdot 10^{-7}$ ölçüsünü veriyor. Sınır kaç kat fazla büyüktür?
2. İki takke $\lvert \langle \xi, u \rangle \rvert \ge \varepsilon$ için bulunan sınırı @eq:rvd-sphere-tail ile verilen sınırla karşılaştırın.
3. Bir takke için sınır hangi $\varepsilon$ değerinde $10^{-6}$'ya eşittir?
:::

::: exercise exr:cms-which-lipschitz {level=1}
$\lvert x \rvert$, $\lvert x \rvert^2$, $\max_i x_i$ ve $\lVert x \rVert_1 = \sum_i \lvert x_i \rvert$ fonksiyonlarından hangileri $\mathbb{R}^n$ üzerinde $1$-Lipschitz'dir? Lipschitz olan her fonksiyonun en küçük Lipschitz sabitini bulun.
:::

::: exercise exr:cms-archimedes {level=1}
$n = 3$ olsun.

1. @prop:rvd-coordinates yardımıyla $S^2$'nin $a \le \xi_1 \le b$ kuşağının ölçüsünün $\frac{b-a}2$ olduğunu $-1 \le a \le b \le 1$ için gösterin. Demek ki $\lvert \xi_1 \rvert \le \varepsilon$ kuşağının ölçüsü $\varepsilon$'dur.
2. Dünya'nın yüzeyinin ne kadarı $30^\circ$ enleminin kuzeyindedir? Dünya'yı bir yuvar olarak alın.
3. $n \ge 5$ bir tek sayı ve $0 < \varepsilon < 1$ olsun. $S^{n-1}$'in $\lvert \xi_1 \rvert \le \varepsilon$ kuşağının ölçüsünün $\varepsilon$'dan büyük olduğunu @alg:cms-cap ile gösterin.
:::

::: exercise exr:cms-uniform-map {level=1}
1. $\Phi : \mathbb{R} \to [0, 1]$ fonksiyonunun $\gamma^1$'i düzgün dağılıma taşıdığını ve en küçük Lipschitz sabitinin $\frac1{\sqrt{2\pi}}$ olduğunu gösterin.
2. $F : \mathbb{R} \to [0, 1]$, $\gamma^1$'i düzgün dağılıma taşıyan herhangi bir $L$-Lipschitz dönüşümü olsun. $L \ge \frac1{\sqrt{2\pi}}$ olduğunu gösterin. İpucu: @prop:cms-lipschitz-image içindeki madde 1 ile, küçük bir $t$ için yoğunlaşma fonksiyonlarını karşılaştırın.
:::

::: exercise exr:cms-median-mean {level=2}
@lem:cms-median-mean ifadesini ispatlayın.

1. Madde 1 için, $\lvert \mathbb{E}Y - m \rvert$'yi sınırlamak üzere kuyruğun integralini alın. Sonra $Y - m$'nin normu için @thm:sgv-equivalence sonucunu, merkezin değişmesi için @prop:sgv-norm sonucunu kullanın.
2. Madde 2 için, önce bir ortanca en az $\mathbb{E}Y + s$ ise $\mathbb{P}(Y - \mathbb{E}Y \ge s) \ge \frac12$ olduğunu gösterin.
:::

::: exercise exr:cms-sets-functions {level=2}
1. @eq:cms-median-tail içindeki ikinci ve üçüncü sınırın ispatını ayrıntılı olarak yazın.
2. $f$, $L > 0$ olmak üzere $L$-Lipschitz olsun. $\mu(\lvert f - Mf \rvert \ge t)$'yi yoğunlaşma fonksiyonuyla sınırlayın.
3. $\alpha(t) < \frac12$ olsun. Bir $L$-Lipschitz fonksiyonun iki ortancası arasındaki farkın $Lt$'den küçük olduğunu gösterin.
:::

::: exercise exr:cms-great-subspheres {level=2}
$1 \le k < n$ olsun ve $V$, $\mathbb{R}^n$'nin boyutu $n - k$ olan bir alt uzayı olsun. $S_V = V \cap S^{n-1}$ kümesi, koboyutu $k$ olan bir büyük alt küredir.

1. Bütün $\xi \in S^{n-1}$ için $d(\xi, S_V) \le \sqrt2 \, d(\xi, V)$ olduğunu gösterin.
2. Bütün $t \ge 0$ için $\sigma_{n-1}\big( d(\xi, S_V) \ge \sqrt2 (\sqrt{k/n} + t) \big) \le e^{-nt^2/(9\pi^2)}$ olduğunu ispatlayın.
3. $n = 10^6$ ve $k = 1000$ olsun. Öyle bir $\delta < 0.08$ uzaklığı bulun ki kürenin en az $\%98$'i $S_V$'ye $\delta$ uzaklığı içinde olsun.
:::

::: exercise exr:cms-psi2-lipschitz {level=2}
1. $f : \mathbb{R}^n \to \mathbb{R}$ fonksiyonu $L$-Lipschitz olsun. @eq:cms-gauss-mgf eşitsizliğinden, $\lVert f(g) - \mathbb{E} f(g) \rVert_{\psi_2} \le CL$ olduğunu $C = \pi \sqrt{2/3}$ ile çıkarın.
2. Madde 1'de hiçbir $C < \sqrt{8/3}$ sabitinin mümkün olmadığını gösterin.
3. $f$, $S^{n-1}$ üzerinde $1$-Lipschitz olsun. $\lVert f(\theta) - \mathbb{E} f(\theta) \rVert_{\psi_2} \le \frac{3\sqrt3 \, \pi}{\sqrt n}$ olduğunu gösterin.
:::

::: exercise exr:cms-l1-norm {level=2}
$Y = \lVert g \rVert_1 = \sum_{i=1}^n \lvert g_i \rvert$ olsun.

1. $\mathbb{E}Y$ ve $\operatorname{Var}Y$'yi hesaplayın. Standart sapmanın ortalamaya oranı nedir?
2. $\lVert \cdot \rVert_1$'in en küçük Lipschitz sabitini bulun ve @eq:cms-lp eşitsizliğini $p = 1$ için ispatlayın.
3. $\lvert g_i \rvert$ değişkenleri bağımsızdır. @thm:sgv-hoeffding, @eq:cms-lp içindeki olay için hangi sınırı verir? Üsleri karşılaştırın.
:::

::: exercise exr:cms-signs {level=3}
$R$, bağımsız rastgele işaretlerden oluşan bir $m \times n$ matris ve $A = \frac1{\sqrt m} R$ olsun.

1. $x$ bir birim vektör olsun ve $r_1, \ldots, r_m$, $R$'nin satırları olsun. $\langle r_i, x \rangle^2$ değişkenlerinin bağımsız olduğunu, ortalamalarının $1$ olduğunu ve $\lVert \langle r_i, x \rangle^2 - 1 \rVert_{\psi_1} \le \frac{16}3$ olduğunu gösterin.
2. $\mathbb{P}\big( \big\lvert \lvert Ax \rvert^2 - 1 \big\rvert \ge \varepsilon \big) \le 2 \exp(-\frac{9 \varepsilon^2 m}{1024})$ olduğunu $0 < \varepsilon < 1$ için gösterin.
3. Buradan, $m \ge C \varepsilon^{-2} \log N$ ise @eq:cms-distances eşitsizliğinin $A$ için en az $1 - \frac1N$ olasılıkla sağlandığı sonucunu çıkarın. $C$ için bir değer bulun. Burada $m \le n$ koşulu gerekli midir?
:::

::: exercise exr:cms-exponent {level=3}
$a > 0$ sayısının, sabit tutulan bir $n$ için şu özelliği taşıdığını varsayalım: $S^{n-1}$ üzerindeki her $1$-Lipschitz $f$ fonksiyonu ve bütün $t \ge 0$ için $\mathbb{P}(\lvert f(\theta) - \mathbb{E} f(\theta) \rvert \ge t) \le 2e^{-at^2}$.

1. $f(\xi) = \xi_1$ kullanarak $a \le 2n$ olduğunu gösterin. Demek ki @thm:cms-sphere içindeki $n$ üssünün mertebesi doğrudur.
2. Her $n$ için $a_n$ bu özelliği taşıyan bir sayı olsun. @thm:rvd-maxwell yardımıyla $\limsup_{n \to \infty} \frac{a_n}n \le \frac12$ olduğunu ispatlayın.
:::

::: exercise exr:cms-two-sets {level=3}
$c$, @thm:cms-sphere içindeki sabit olsun, $\delta > 0$ olsun ve $A, B \subseteq S^{n-1}$ Borel kümeleri olsun.

1. $\sigma_{n-1}(A) > 2e^{-cn\delta^2}$ ve $\sigma_{n-1}(B) > 2e^{-cn\delta^2}$ olsun. Öyle $a \in A$ ve $b \in B$ noktaları olduğunu ispatlayın ki $\lvert a - b \rvert < 2\delta$ olsun.
2. $\sigma_{n-1}(A) > 2e^{-cn\delta^2}$ olsun. $\sigma_{n-1}(A_{2\delta}) \ge 1 - 2e^{-cn\delta^2}$ olduğunu ispatlayın.
:::

::: exercise exr:cms-average-lipschitz {level=3}
$p \ge 1$ olsun ve $f : \mathbb{R}^n \to \mathbb{R}$ fonksiyonunun $\mathbb{E} \lvert \nabla f(g) \rvert^p < \infty$ koşulunu sağlayan sürekli kısmi türevleri olsun. Gradyan sınırsız olabilir. $Z$'nin dağılımı $N(0, 1)$ olsun.

1. $g$'nin bağımsız bir kopyası $h$ için $\mathbb{E} \lvert f(g) - f(h) \rvert^p \le \big( \frac\pi2 \big)^p \, \mathbb{E} \lvert Z \rvert^p \, \mathbb{E} \lvert \nabla f(g) \rvert^p$ olduğunu ispatlayın.
2. $f(g)$'nin integrallenebilir olduğunu ve bütün $t > 0$ için şunun sağlandığını gösterin:
$$ \mathbb{P}\big( \lvert f(g) - \mathbb{E} f(g) \rvert \ge t \big) \le \Big( \frac\pi2 \Big)^p \, \mathbb{E} \lvert Z \rvert^p \; \frac{\mathbb{E} \lvert \nabla f(g) \rvert^p}{t^p} . $$
3. Bunu $f(x) = \lvert x \rvert^2$ fonksiyonuna $p = 4$ ve $t = \delta n$ ile uygulayın. Sınır $n$'ye nasıl bağlıdır?
:::

::: exercise exr:cms-second-moment {level=3}
1. $f : \mathbb{R}^n \to \mathbb{R}$ fonksiyonunun $\mathbb{E} \lvert \nabla f(g) \rvert^2 < \infty$ koşulunu sağlayan sürekli kısmi türevleri olsun. $\operatorname{Var} f(g) \le \frac{\pi^2}8 \, \mathbb{E} \lvert \nabla f(g) \rvert^2$ olduğunu ispatlayın. İpucu: $\mathbb{E}(f(g) - f(h))^2 = 2 \operatorname{Var} f(g)$ eşitliği bağımsız bir $h$ kopyası için sağlanır.
2. $\operatorname{Var} f(g) \le \frac{\pi^2}8 L^2$ eşitsizliğinin her $L$-Lipschitz $f$ fonksiyonu için, türevler olmadan da sağlandığını gösterin.
3. Madde 1'in iki tarafını $f(x) = x_1$ için ve $f(x) = \lvert x \rvert^2$ için karşılaştırın. Hangi sabit mümkün olabilirdi?
:::

::: exercise exr:cms-extension-constant {level=3}
1. $\lvert x \rvert \ge \lvert y \rvert > 0$ olsun. $\lvert y \rvert \, \big\lvert \frac x{\lvert x \rvert} - \frac y{\lvert y \rvert} \big\rvert \le \lvert x - y \rvert$ olduğunu ispatlayın. Eşitlik ne zaman vardır?
2. $f$, $S^{n-1}$ üzerinde $\mathbb{E} f(\theta) = 0$ koşulunu sağlayan bir $1$-Lipschitz fonksiyon olsun. $\lvert f \rvert \le \sqrt2$ olduğunu ispatlayın. Buradan @eq:cms-extension ile verilen genişletmenin $(1 + \sqrt2)$-Lipschitz olduğu sonucunu çıkarın.
3. O zaman @thm:cms-sphere için verilen ispat hangi $c$ sabitini verir?
4. Şimdi de uzunlukları korumayan bir radyal dönüşüm. $F$, @prop:cms-lipschitz-image içindeki madde 3'te verilen dönüşüm olsun. $\omega_n$ birim yuvarın hacmi olmak üzere $a = \omega_n (2\pi)^{-n/2}$ olsun. $r > 0$ için $a r^n e^{-r^2/2} \le w(r)^n \le ar^n$ ve $w'(r) \le a^{1/n}$ olduğunu gösterin. Buradan $F$'nin $\sqrt{e/n}$-Lipschitz olduğu sonucunu çıkarın.
:::

::: exercise exr:cms-two-point {level=4 source=benyamini1984}
Bu alıştırma @thm:cms-sphere-isoperimetry sonucunu ispatlar. $\sigma_{n-1}$ yerine $\sigma$ yazarız ve $A_{\le t} = \{ \xi \in S^{n-1} : d(\xi, A) \le t \}$ yazarız. Bir $u$ birim vektörü için $\rho x = x - 2 \langle x, u \rangle u$, $u$'yu $-u$'ya gönderen yansıma olsun ve $S_+ = \{ \xi \in S^{n-1} : \langle \xi, u \rangle \ge 0 \}$ olsun. Kapalı bir $A \subseteq S^{n-1}$ kümesinin iki nokta simetrileştirmesi şudur:
$$ A^u = (A \cap \rho A) \cup \big( S_+ \cap (A \cup \rho A) \big) . $$

1. $A^u$'nun kapalı olduğunu ve $\sigma(A^u) = \sigma(A)$ olduğunu ispatlayın.
2. $\lvert x - y \rvert \le \lvert x - \rho y \rvert$ eşitsizliğini $x, y \in S_+$ için ispatlayın. Sonra $(A^u)_{\le t} \subseteq (A_{\le t})^u$ olduğunu, dolayısıyla $\sigma((A^u)_{\le t}) \le \sigma(A_{\le t})$ eşitsizliğinin bütün $t \ge 0$ için sağlandığını ispatlayın.
3. $A$ kapalı ve $0 < \sigma(A) < 1$ olsun; $e$ bir birim vektör olmak üzere $B = \{ \xi : \langle \xi, e \rangle \ge s \}$ aynı ölçüye sahip olsun. $\mathcal{C}$, $\sigma(C) = \sigma(A)$ koşulunu ve bütün $t \ge 0$ için $\sigma(C_{\le t}) \le \sigma(A_{\le t})$ koşulunu sağlayan boş olmayan kapalı $C$ kümelerinin sınıfı olsun. $\sigma(C \cap B)$'nin en büyük değerini alan bir $C \in \mathcal{C}$ olduğunu ispatlayın. İpucu: $d(\cdot, C)$ fonksiyonları için @thm:asc-arzela-ascoli sonucunu kullanın.
4. Bu $C$'nin $B$'yi içerdiğini ispatlayın. İpucu: içermiyorsa $C \setminus B$'nin bir $x$ yoğunluk noktasını ve $B \setminus C$'nin bir $y$ yoğunluk noktasını alın ve $u = (y - x)/\lvert y - x \rvert$ kullanın.
5. Buradan, $\sigma(A_t) \ge \sigma(B_t)$ eşitsizliğinin $0 < \sigma(A) < 1$ koşulunu sağlayan her $A$ Borel kümesi ve her $t > 0$ için geçerli olduğu sonucunu çıkarın.
:::

::: exercise exr:cms-least-dimension {level=2 compute=true}
$\mathbb{R}^{1000}$ içinde $N = 100$ bağımsız standart Gauss noktası ve $\varepsilon = \frac15$ alın. `Keeps` fonksiyonu noktaları rastgele alt uzaylara izdüşürür. Bir listedeki her $m$ boyutu için, izdüşümlerin @eq:cms-distances eşitsizliğini sağlayanlarının payını döndürür.

1. İzdüşümlerin en az yarısının bütün uzaklıkları koruduğu en küçük $m$'yi $20$'lik bir adım farkıyla bulun. İzdüşümlerin neredeyse hepsinin bunu yaptığı en küçük $m$'yi de bulun.
2. Sonucu @ex:cms-million içindeki $24 \varepsilon^{-2} \log N$ sınırıyla karşılaştırın.
3. Bir izdüşümün göreli hatasının standart sapması $\sqrt{(1 - m/n)/(2m)}$ yakınındadır. Bunu ve @prop:sgv-maximum sonucunu kullanarak madde 1'deki $m$'yi öngörün.
:::

::: exercise exr:cms-lean-direction {level=2 lean=true}
$x \mapsto x/\lvert x \rvert$ dönüşümünün açık birim yuvarın dışında $1$-Lipschitz olduğunu Lean'de ispatlayın. Yararlı adlar şunlardır: `norm_sub_sq_real`, `real_inner_smul_left`, `real_inner_smul_right`, `real_inner_le_norm` ve `norm_smul`.

```lean
open scoped RealInnerProductSpace

example {E : Type*} [NormedAddCommGroup E] [InnerProductSpace ℝ E] {x y : E}
    (hx : 1 ≤ ‖x‖) (hy : 1 ≤ ‖y‖) :
    ‖‖x‖⁻¹ • x - ‖y‖⁻¹ • y‖ ≤ ‖x - y‖ := by
  sorry
```
:::

## Konuşalım

- **Bir arkadaşınıza öğretin.** Her nokta için ona uzak olan bir ekvator bulunduğu hâlde, $1000$ boyuttaki bir kürenin noktalarının hemen hemen hepsinin neden ekvatora yakın olduğunu açıklayın.
- **Tartışın.** Bir arama motoru her resmi $1000$ sayıyla betimliyor. Bunlar Gauss vektörleri değildir. Bu bölümün hangi yöntemleri yine de uygulanabilir ve önce neyi kontrol ederdiniz?
- **Proje.** En az $500$ sütunu olan bir gerçek veri tablosu alın. Satırlarını $m = 20$, $50$ ve $200$ boyuta izdüşürün ve uzaklıkların oranlarını @fig:cms-projection ile karşılaştırın.
