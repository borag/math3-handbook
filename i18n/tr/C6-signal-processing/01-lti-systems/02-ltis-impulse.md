---
title: "Darbe yanıtı"
source: content/C6-signal-processing/01-lti-systems/02-ltis-impulse.md
source_hash: "2dfeb1b6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sonlu boyutlu bir uzay üzerindeki bir doğrusal dönüşümü, onu bir taban üzerinde bildiğimizde biliriz. Bir DZD sistemi için tek bir çıktı yeter.

## Tek bir vuruş

::: definition def:ltis-impulse-response (Birim darbe, darbe yanıtı)
$\delta[0] = 1$ ve $n \ne 0$ için $\delta[n] = 0$ olan $\delta$ sinyaline **birim darbe** (unit impulse) denir. $\delta$'yı içeren bir uzay üzerinde tanımlı bir $T$ DZD sisteminin **darbe yanıtı** (impulse response), $h = T\delta$ sinyalidir.
:::

::: lean def:ltis-impulse-response
:::

Üç komşunun ortalaması için $n = -1, 0, 1$ iken $h[n] = \frac13$, öteki $n$'ler için $h[n] = 0$'dır. Özyineleme durgun hâlden başlar, dolayısıyla $n < 0$ için $h[n] = 0$ ve $h[0] = 0.1$'dir. $0$ zamanından sonra girdi $0$'dır, dolayısıyla $n \ge 0$ için $h[n] = 0.1 \cdot 0.9^n$ olur. Bu örneklerin toplamı $1$'dir.

Kaydırılmış $S^k\delta$ darbesi $k$ zamanında $1$, başka her yerde $0$'dır. Demek ki sonlu bir sinyal $x = \sum_k x[k]\, S^k\delta$ sonlu toplamıdır. $TS = ST$'den $TS^{-1} = S^{-1}T$ çıktığı için, doğrusallık ve zamanla değişmezlik çıktıyı verir:
$$ Tx = \sum_k x[k]\, T S^k \delta = \sum_k x[k]\, S^k h , \qquad (Tx)[n] = \sum_k x[k]\, h[n-k] . $$ {#eq:ltis-sum-of-responses}
Her $x[k]$ girdi örneği, $k$ zamanında $h$'nin yüksekliği $x[k]$ olan bir kopyasını başlatır ve çıktı bu kopyaların toplamıdır. @fig:ltis-impulse içindeki resme bakın.

::: figure fig:ltis-impulse {fig=c6-ltis-impulse width=1}
Sol sütun: $0, 1, 2$ zamanlarındaki $x = (1, 2, -1)$ girdisi, kaydırılmış üç darbeye ayrılmış olarak. Sağ sütun: her darbe, $y[n] = 0.7\, y[n-1] + x[n]$ özyinelemesinin, aynı çarpanla çarpılmış kaydırılmış bir yanıtını verir; en üstteki, üç yanıtın toplamı ise $x$ için çıktıdır.
:::

## $\ell^p$ üzerindeki bütün sınırlı sistemler evrişimdir

Sonsuz bir sinyal için $k$ üzerinden toplam sonsuzdur. $T$'nin toplamla yerini yine de değiştirebilir miyiz? $p < \infty$ olan $\ell^p$'de, $T$ sınırlı olduğu anda, yani bir $C$ sabiti için $\lVert Tx \rVert_p \le C \lVert x \rVert_p$ olduğunda, bunu yapabiliriz. Böyle en küçük $C$, $\lVert T \rVert$ normudur.

::: theorem thm:ltis-convolution (Sınırlı DZD sistemleri evrişimdir) {lean="none: Mathlib has lp spaces, but not the duality of l^p and l^q with the norm of the impulse response, nor the convergence of the convolution sum for a bounded system on l^p"}
$1 \le p < \infty$ olsun ve $T \colon \ell^p \to \ell^p$, darbe yanıtı $h = T\delta$ olan, doğrusal, sınırlı ve zamanla değişmeyen bir dönüşüm olsun. $q$ eşlenik üs olsun, yani $\frac1p + \frac1q = 1$. O zaman $h \in \ell^p \cap \ell^q$ ve $\lVert h \rVert_q \le \lVert T \rVert$ olur. Her $x \in \ell^p$ ve her $n$ için
$$ (Tx)[n] = \sum_{k \in \mathbb{Z}} x[k]\, h[n-k] $$ {#eq:ltis-convolution-sum}
toplamı mutlak yakınsar ve değeri budur.
:::

::: proof
Sonlu bir $x$ için @eq:ltis-convolution-sum, @eq:ltis-sum-of-responses eşitliğidir. Ayrıca $h = T\delta \in \ell^p$'dir.

*$h$ için sınır.* $n$'yi sabitleyin ve $g[k] = h[n-k]$ koyun. Her sonlu $x$ için şu geçerlidir:
$$ \Big\lvert \sum_k x[k]\, g[k] \Big\rvert = \lvert (Tx)[n] \rvert \le \lVert Tx \rVert_p \le \lVert T \rVert\, \lVert x \rVert_p . $$ {#eq:ltis-functional-bound}
$p = 1$ ve $q = \infty$ için $x = S^k\delta$ alın; her $k$ için $\lvert g[k] \rvert \le \lVert T \rVert$ elde edersiniz. $p > 1$ için $N \ge 1$ olsun ve $\lvert k \rvert \le N$ ve $g[k] \ne 0$ olan $k$'ler için $x[k] = \overline{g[k]}\, \lvert g[k] \rvert^{q-2}$, ötekiler için $x[k] = 0$ seçin. $A = \sum_{\lvert k \rvert \le N} \lvert g[k] \rvert^q$ koyun. @eq:ltis-functional-bound içindeki toplam $A$'dır. $(q-1)p = q$ olduğundan $\lVert x \rVert_p = A^{1/p}$'dir. Demek ki $A \le \lVert T \rVert A^{1/p}$ olur ve bu $A^{1/q} \le \lVert T \rVert$ verir. $N \to \infty$ alarak $\lVert g \rVert_q \le \lVert T \rVert$ elde edin. $g$ sinyali, ters çevrilmiş ve kaydırılmış $h$'dir, dolayısıyla $\lVert h \rVert_q = \lVert g \rVert_q$ olur.

*Her $x \in \ell^p$.* Hölder eşitsizliği gereğince @eq:ltis-convolution-sum içindeki toplam mutlak yakınsar. $\lvert k \rvert \le N$ için $x_N[k] = x[k]$, öteki durumda $x_N[k] = 0$ olsun. $p < \infty$ olduğundan $\lVert x - x_N \rVert_p^p = \sum_{\lvert k \rvert > N} \lvert x[k] \rvert^p$ sayısı $0$'a yakınsar. Demek ki $\lvert (Tx)[n] - (Tx_N)[n] \rvert \le \lVert T \rVert\, \lVert x - x_N \rVert_p \to 0$ olur. Öte yandan $(Tx_N)[n] = \sum_{\lvert k \rvert \le N} x[k] h[n-k]$ toplamın tamamına yakınsar.
:::

İspatın son parçası, sonlu sinyallerin $\ell^p$'de [[dense-subset|yoğun]] olduğunu kullanır.

## Hiçbir evrişimin betimlemediği bir sistem

Sonlu sinyaller $\ell^\infty$'da yoğun değildir, çünkü sabit $1$ sinyalinin her birine uzaklığı en az $1$'dir. $p = \infty$'da ifade yanlıştır.

Bir $L$ [[banach-limit|Banach limiti]], sınırlı her gerçek diziye bir $L(u_1, u_2, \dots)$ sayısı verir. Doğrusaldır, negatif olmayan dizilerde negatif değildir, $1$ sabitinde $1$'dir ve birinci terim atıldığında değişmez (@def:hahn-banach-limit). Böyle bir $L$ vardır ve her yakınsak dizinin limitine eşittir (@thm:hahn-banach-limit-exists). Karmaşık diziler için $L$'yi iki parçaya da uygularız.

::: proposition prop:ltis-banach-limit (Darbe yanıtı 0 olan bir sistem) {lean="none: Mathlib has no Banach limits, which need the Hahn-Banach theorem with a shift-invariant functional on l^infinity"}
$L$ bir Banach limiti olsun. $x \in \ell^\infty$ için $Tx$, değeri $L(x[1], x[2], x[3], \dots)$ olan sabit sinyal olsun. O zaman $T \colon \ell^\infty \to \ell^\infty$ doğrusaldır, $1$ normuyla sınırlıdır ve zamanla değişmez. Darbe yanıtı $0$'dır, ama $T$ sabit $1$ sinyalini kendisine gönderir.
:::

Bir Banach limiti $x$'in yalnızca uzak geleceğine bakar. O zamana kadar bir vuruş bitmiştir ve bir kaydırma uzak geleceği değiştirmez. @exr:ltis-banach-limit ispatı ister. Demek ki $\ell^\infty$ üzerinde darbe yanıtı sistemi belirlemez. Bundan sonra $h$ yanıtından başlar ve onun tanımladığı sistemi inceleriz.

::: check chk:ltis-impulse
1. $y[n] = x[n] - x[n-1]$ sisteminin ve $y[n] = x[n-3]$ sisteminin darbe yanıtlarını bulun.
2. $\ell^2$ üzerindeki bir sistem sınırlı ve DZD'dir ve $\delta$'ya yanıtı, $0$ ve $1$ zamanlarında $h = (1, 1)$'dir. $0, 1, 2$ zamanlarındaki $(2, 0, 5)$ girdisine yanıtı nedir?
3. $T$, @prop:ltis-banach-limit önermesindeki sistem olsun. $x[n] = 3 + 2^{-\lvert n \rvert}$ için $Tx$ nedir ve $h = 0$ ile @eq:ltis-convolution-sum ne verir?
:::
