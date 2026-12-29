---
title: Birim matrise yakın sıçramalar
source: content/N24-integral-equations/08-riemann-hilbert/09-rhpr-small-norm.md
source_hash: "605c1930"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Çoğu $G$ matrisi için çarpanları kapalı biçimde hesaplayamayız. Ama $G$ birim matrise yakınsa çözümü bir seri verir ve $\Phi$ de birim matrise yakındır. Bu, sürekli olmayan bir $G$ için de işler. Bu kısımda $\Gamma$ birim çember ve $G = I + \Delta$'dır; burada $\Delta$, değerleri $N \times N$ matrisler olan, sınırlı ve ölçülebilir bir fonksiyondur.

## $L^2$'deki çerçeve

Bir $A$ matrisi için $|A|$, onun Öklid normlu $\mathbb{C}^N$ üzerinde bir operatör olarak normu olsun. $|A|_F = \big( \sum_{i,j} |A_{ij}|^2 \big)^{1/2}$ Frobenius normu olsun. $B$'nin her sütununu $A$ ile çarparsak $|AB|_F \le |A| \, |B|_F$ olduğunu görürüz. Şunu koyarız:
$$ \delta = \operatorname{ess\,sup}_{|t| = 1} |\Delta(t)| . $$ {#eq:rhpr-delta}

$\mathcal{H}$, çember üzerinde, aşağıdaki koşulu sağlayan $F$ matris fonksiyonlarının Hilbert uzayı olsun:
$$ \|F\|^2 = \frac{1}{2\pi} \int_0^{2\pi} |F(e^{i\theta})|_F^2 \, d\theta < \infty , \qquad F = \sum_{n \in \mathbb{Z}} F_n t^n , \qquad \|F\|^2 = \sum_{n \in \mathbb{Z}} |F_n|_F^2 . $$ {#eq:rhpr-l2}
Burada $F_n$, elemanların Fourier katsayılarının matrisidir ve son eşitlik, elemanlar için Parseval özdeşliğidir (@thm:ltwo-riesz-fischer). $\mathcal{H}_+$, $n < 0$ için $F_n = 0$ olan kapalı alt uzay, $\mathcal{H}_-$ ise $n \ge 0$ için $F_n = 0$ olan kapalı alt uzay olsun. Bunlar birbirine ortogonaldir ve her $F \in \mathcal{H}$ şu parçalarının toplamıdır:
$$ P_+ F = \sum_{n \ge 0} F_n t^n \in \mathcal{H}_+ , \qquad P_- F = \sum_{n < 0} F_n t^n \in \mathcal{H}_- . $$
Hölder sürekli fonksiyonlar için bunlar, @eq:plem-circle gereğince, Bölüm 6'nın $P_\pm = \frac12 (I \pm S)$ operatörleridir. Ortogonal izdüşümler olarak normları 1'dir.

$\mathcal{H}_+$'daki bir fonksiyon, $|z| < 1$ için yakınsayan $\sum_{n \ge 0} F_n z^n$ kuvvet serisinin, $\mathcal{H}_-$'deki bir fonksiyon $|z| > 1$ için $\sum_{n < 0} F_n z^n$ serisinin sınır değeridir. Yarıçapı $r$ olan çemberler üzerindeki fonksiyonlar, Parseval özdeşliği gereğince, $r \to 1$ için $\mathcal{H}$'de $F$'ye yakınsar.

::: definition def:rhpr-l2-solution (L² anlamında çözüm) {lean="none: Mathlib has no Hardy spaces of matrix functions"}
$\Phi(\infty) = I$ ile $\Phi^+ = G\Phi^-$ probleminin *$L^2$ anlamında bir çözümü*, aşağıdaki koşulları sağlayan bir matris fonksiyonu çiftidir:
$$ \Phi^+ \in \mathcal{H}_+ , \qquad \Phi^- - I \in \mathcal{H}_- , \qquad \Phi^+(t) = G(t) \, \Phi^-(t) \quad \text{hemen hemen her noktada: } t . $$ {#eq:rhpr-l2-problem}
Çember üzerinde olmayan noktalarda, iki seriye ait olan fonksiyonlar için de $\Phi$ yazarız.
:::

$\Phi$, çember üzerinde olmayan noktalarda holomorfsa, iki taraftan çembere kadar sürekliyse, $\infty$'da limiti $I$ ise ve sıçrama koşulunu sağlıyorsa böyle bir çözümdür. Demek ki aşağıda teklik üzerine söylenen her şey bu fonksiyonlar için de geçerlidir.

## Neumann serisi

::: theorem thm:rhpr-small-norm (Birim matrise yakın sıçramalar) {lean="none: Mathlib has the Neumann series but no Hardy projections of matrix functions"}
$\Delta$ ölçülebilir, @eq:rhpr-delta içindeki $\delta$ için $\delta < 1$ ve $G = I + \Delta$ olsun.

1. @eq:rhpr-l2-problem probleminin tam olarak bir çözümü vardır. Bu çözüm şunları sağlar:
$$ \Phi^- = I - P_-(\Delta \Phi^-) , \qquad \Phi^+ = I + P_+(\Delta \Phi^-) . $$ {#eq:rhpr-small-equation}
2. $\Phi$, $I$'ya yakındır:
$$ \|\Phi^+ - I\|^2 + \|\Phi^- - I\|^2 \le \frac{N \delta^2}{1 - \delta^2} . $$ {#eq:rhpr-small-bound}
3. $T F = -P_-(\Delta F)$ olsun. O zaman $\Phi^- = \sum_{k=0}^\infty T^k I$'dır ve
$$ \Big\| \Phi^- - \sum_{k=0}^n T^k I \Big\| \le \frac{\sqrt N \, \delta^{n+1}}{\sqrt{1 - \delta^2}} \qquad (n \ge 0) . $$ {#eq:rhpr-small-error}
4. Çember üzerinde olmayan noktalarda $|\Phi(z) - I|_F \le \frac{\sqrt N \, \delta}{\sqrt{1 - \delta^2}} \cdot \frac{1}{\sqrt{|1 - |z|^2|}}$'dir.
:::

::: proof
*Madde 1.* $\Phi$ bir çözüm olsun. O zaman $\Phi^+ - \Phi^- = \Delta\Phi^-$'dir, yani
$$ (\Phi^+ - I) - (\Phi^- - I) = \Delta \Phi^- . $$ {#eq:rhpr-small-split}
Birinci parantez $\mathcal{H}_+$'da, ikincisi $\mathcal{H}_-$'dedir. $P_-$ ve $P_+$'yı uygular ve @eq:rhpr-small-equation eşitliklerini elde ederiz. Tersine, $\Phi^- \in \mathcal{H}$, @eq:rhpr-small-equation içindeki birinci denklemi sağlıyorsa ve $\Phi^+$ ikincisiyle tanımlanırsa $\Phi^- - I \in \mathcal{H}_-$ ve $\Phi^+ \in \mathcal{H}_+$'dır ve fark $\Phi^+ - \Phi^- = \Delta\Phi^-$'dir. Demek ki $\mathcal{H}$'de $(I - T)\Phi^- = I$'yı çözmeliyiz; burada sağdaki $I$ sabit matris fonksiyonudur. Şimdi
$$ \|TF\| \le \|\Delta F\| \le \delta \|F\| , $$
çünkü $P_-$'nin normu 1'dir. $\delta < 1$ olduğundan Neumann serisi (@prop:cmap-neumann) tam olarak bir çözüm olduğunu gösterir: $\Phi^- = \sum_k T^k I$.

*Madde 2.* $x = \|\Phi^- - I\|^2$ ve $y = \|\Phi^+ - I\|^2$ olsun. @eq:rhpr-small-split içindeki iki parantez ortogonaldir, dolayısıyla $x + y = \|\Delta\Phi^-\|^2 \le \delta^2 \|\Phi^-\|^2$'dir. $I$ sabitinin normu $\sqrt N$'dir ve $\mathcal{H}_-$'ye ortogonaldir, dolayısıyla
$$ \|\Phi^-\|^2 = N + x . $$ {#eq:rhpr-small-pythagoras}
Buradan $(1 - \delta^2) x + y \le N\delta^2$'dir. $1 - \delta^2 \le 1$'e böler ve $x + y \le \frac{N\delta^2}{1 - \delta^2}$ elde ederiz.

*Madde 3.* $n + 1$ terimden sonra serinin kalanı $\sum_{k > n} T^k I = T^{n+1} \Phi^-$'dir. Normu en çok $\delta^{n+1} \|\Phi^-\|$'dir ve $\|\Phi^-\|^2 \le N + \frac{N\delta^2}{1 - \delta^2} = \frac{N}{1 - \delta^2}$'dir.

*Madde 4.* $|z| < 1$ için Cauchy-Schwarz eşitsizliği $|\sum_{n \ge 0} F_n z^n|_F \le \|F\| \big( \sum_{n \ge 0} |z|^{2n} \big)^{1/2} = \|F\| \, (1 - |z|^2)^{-1/2}$ verir. $|z| > 1$ ve $F \in \mathcal{H}_-$ için toplam $\sum_{n \ge 1} |z|^{-2n} = \frac{1}{|z|^2 - 1}$'dir. Şimdi madde 2'yi kullanın.
:::

Çarpanların sırası önemlidir: $T$'de $\Delta$, $\Phi^+ = G\Phi^-$ içindeki gibi, $\Phi^-$'nin solunda durur. $\delta$ için 1 sınırı mümkün olanların en iyisidir. $N = 1$ ve $\Delta = \delta t$ için, $\delta < 1$ ise çözüm içeride $\Phi = 1 + \delta z$, dışarıda 1'dir. $\delta > 1$ için $1 + \delta t$'nin indeksi 1'dir ve $\Phi(\infty) = 1$ olan birden çok çözüm vardır. $\delta = 1$ için katsayının bir sıfırı vardır.

::: example ex:rhpr-small-matrix (Sona eren bir seri)
$N = 2$ ve $0 \le \delta < 1$ ile $\Delta(t) = \begin{pmatrix} 0 & \delta t \\ \frac\delta t & 0 \end{pmatrix}$ olsun. Matrisin normu $\delta$'dır. İlk adım $TI = -P_- \Delta = \begin{pmatrix} 0 & 0 \\ -\frac\delta t & 0 \end{pmatrix}$'dır. $\Delta \cdot TI$ çarpımının 0'dan farklı olabilecek yalnızca bir elemanı vardır, $\delta t \cdot \big( {-\frac\delta t} \big) = -\delta^2$, ve bu bir sabittir; dolayısıyla $T^2 I = 0$'dır. Seri sona erer ve
$$ \Phi^- = \begin{pmatrix} 1 & 0 \\ -\frac\delta t & 1 \end{pmatrix} , \qquad \Phi^+ = (I + \Delta)\Phi^- = \begin{pmatrix} 1 - \delta^2 & \delta t \\ 0 & 1 \end{pmatrix} . $$ {#eq:rhpr-small-matrix}
@eq:rhpr-small-bound içindeki karelerin toplamı $\delta^2 + (\delta^4 + \delta^2)$, sınır ise $\frac{2\delta^2}{1 - \delta^2}$'dir. $\delta \to 1$ için $\Phi^+$'nın $1 - \delta^2$ determinantı 0'a yakınsar.
:::

::: algorithm alg:rhpr-neumann (Çember üzerinde Neumann serisi)
Girdi: değerleri kare matrisler olan `delta` fonksiyonu, terimlerin sayısı ve noktaların $n$ sayısı. Çıktı: $\Phi^-$ serisinin kısmi toplamlarının Fourier katsayıları. Her terim, her noktada bir çarpım ve her eleman için bir hızlı Fourier dönüşümü gerektirir.

```go file=examples/N24/rhp/rhp.go region=neumann
size := len(delta(1))
term, sum := constant(size, n), constant(size, n)
var out [][][][]complex128
for m := 0; ; m++ {
    out = append(out, coefficients(sum))
    if m == terms-1 {
        return out
    }
    next := zero(size, n)
    for j := 0; j < n; j++ {
        d := delta(Point(j, n))
        for i := range d {
            for k := range d {
                for l := range d {
                    next[i][k][j] += d[i][l] * term[l][k][j]
                }
            }
        }
    }
    for i := range next {
        for k := range next[i] {
            c := Fourier(next[i][k])
            for j := range c { // the term is -P_-(delta * the last term)
                next[i][k][j] = Minus(c, Point(j, n))
                sum[i][k][j] += next[i][k][j]
            }
        }
    }
    term = next
}
```
:::

Programı bir fonksiyonla, $t = e^{i\theta}$ için $G(t) = 1 + \delta \cos\theta$ ile test ediyoruz. Burada çözüm bilinir. $r = \frac{1 - \sqrt{1 - \delta^2}}{\delta}$ ile $G(t) = \frac{\delta}{2r} (1 + rt)\big(1 + \frac rt\big)$'dir. Demek ki içeride $\Phi = \frac{\delta}{2r}(1 + rz)$ ve dışarıda $\Phi = \frac{1}{1 + r/z}$'dir. Tablo, programın 256 noktayla verdiği $\|\Phi^- - \sum_{k \le n} T^k 1\|$ hatalarını ve $n = 0$ için @eq:rhpr-small-error sınırını içerir.

| $\delta$ | 1 terim | 2 terim | 3 terim | 4 terim | 1 terim için sınır |
| --- | --- | --- | --- | --- | --- |
| 0.1 | 0.05019 | 0.00252 | 0.00018 | 0.00001 | 0.10050 |
| 0.3 | 0.15538 | 0.02412 | 0.00520 | 0.00125 | 0.31449 |
| 0.6 | 0.35355 | 0.12247 | 0.05568 | 0.02753 | 0.75000 |

Hatalar sınırlardan küçüktür, çünkü sınırlar yalnızca $|\Delta|$'nın en büyük değerini kullanır. Küçük $\delta$ için birinci hata yaklaşık $\frac\delta2$'dir (@fig:rhpr-small-norm).

::: figure fig:rhpr-small-norm {fig=n24-rhpr-small-norm width=0.72}
$G(t) = 1 + \delta \cos\theta$ için Neumann serisinin 1, 2 ve 3 terimli toplamlarının hatası, $\delta$'nın fonksiyonu olarak. İki ölçek de logaritmiktir. Küçük $\delta$ için üç eğri, eğimleri 1, 2 ve 3 olan neredeyse düz doğrulardır.
:::

$G$ Hölder sürekliyse ve $I$'ya yakınsa $G$'nin kısmi indeksleri 0'dır (@exr:rhpr-near-identity). Demek ki kısmi indekslerin @ex:rhpr-partial-indices içindeki sıçramaları $I$'nın yakınında olmaz.

Teorem, büyük bir $n$ parametresi olan problemler için bir yöntemin son adımıdır. Bütün sıçramalar $I + O(\frac1n)$ biçiminde olana kadar bilinmeyen değiştirilir ve eğriler kaydırılır. O zaman teorem, çözümün $I + O(\frac1n)$ olduğunu söyler ve geri dönülür. Percy Deift ve Xin Zhou bu yöntemi 1993'te buldu [@deiftzhou1993]. Yöntem, teoremi çemberden başka eğriler üzerinde de gerektirir. Orada $P_-$ yine sınırlıdır, ama normu 1'den büyük olabilir. Bu yüzden daha küçük bir $\delta$ istenir.

::: check chk:rhpr-small-norm
1. $\Delta$ için neden Frobenius normunu değil de $|A|$ normunu kullanıyoruz?
2. $|\delta| < 1$ için, $\Phi(\infty) = 1$ ile $\Phi^+ = (1 + \frac\delta t) \Phi^-$'yi çözün ve Neumann serisinin ilk iki terimini hesaplayın.
3. $\Delta(t)$, uzunluğu $\eta$ olan bir yayın dışında 0 olsun ve yay üzerinde $|\Delta| \le \delta < 1$ olsun. Küçük $\eta$ için $\|\Phi^+ - I\|$'nın küçük olduğunu gösterin.
:::
