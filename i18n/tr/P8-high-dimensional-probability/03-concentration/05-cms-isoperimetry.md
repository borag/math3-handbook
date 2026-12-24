---
title: İzoperimetri
source: content/P8-high-dimensional-probability/03-concentration/05-cms-isoperimetry.md
source_hash: "ad71cb9b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Ölçüsü $\frac12$ olan hangi kümenin komşulukları en küçüktür? Cevap, yoğunlaşma fonksiyonunu verir. Küre için ve Gauss uzayı için bu cevap bilinmektedir. İki teoremi ispatsız ifade ediyoruz; @exr:cms-two-point birincisini ispatlar.

::: theorem thm:cms-sphere-isoperimetry (Kürede izoperimetri) {lean="none: not in Mathlib"}
$n \ge 2$ olsun, $u \in \mathbb{R}^n$ bir birim vektör olsun, $A \subseteq S^{n-1}$ kümesi $0 < \sigma_{n-1}(A) < 1$ koşulunu sağlayan bir Borel kümesi olsun ve $B = \{ \xi : \langle \xi, u \rangle \ge s \}$ kümesinin ölçüsü $A$'nın ölçüsüyle aynı olsun. O hâlde $\sigma_{n-1}(A_t) \ge \sigma_{n-1}(B_t)$ eşitsizliği her $t > 0$ için geçerlidir.
:::

Burada $s \in (-1, 1)$'dir ve $B$, $s \ge 0$ için bir takke, $s < 0$ için ise açık bir takkenin tümleyenidir. Teoremi Paul Lévy buldu, Erhard Schmidt ise tam olarak ispatladı [@schmidt1948; @levy1951]. Gauss uzayı için en iyi kümeler yarı uzaylardır.

::: theorem thm:cms-gauss-isoperimetry (Gauss izoperimetrik eşitsizliği) {lean="none: not in Mathlib"}
$A \subseteq \mathbb{R}^n$ bir Borel kümesi olsun ve bir $a \in \mathbb{R}$ için $\gamma^n(A) = \Phi(a)$ olsun. O hâlde $\gamma^n(A_t) \ge \Phi(a + t)$ eşitsizliği her $t > 0$ için geçerlidir.
:::

Bu, Borell'in ve Sudakov ile Tsirelson'un **Gauss izoperimetrik eşitsizliği**dir (Gaussian isoperimetric inequality) [@borell1975; @sudakovtsirelson1974]. $\{ x_1 \le a \}$ yarı uzayı için bu bir eşitliktir, çünkü komşuluk $\{ x_1 < a + t \}$ kümesidir. Özgün ispatlar yüksek bir boyutta @thm:cms-sphere-isoperimetry ile başlar ve küreyi @thm:rvd-maxwell içindeki gibi $\mathbb{R}^n$'ye izdüşürür. @fig:cms-isoperimetry, ölçüsü $\frac12$ olan üç kümeyi karşılaştırır.

::: figure fig:cms-isoperimetry {fig=p8-cms-isoperimetry width=1.0 panels=3}
Düzlemde $\gamma^2(A) = \frac12$ olan üç küme (koyu) ve bunların $A_{1/2}$ komşulukları (açık renk). (a) $x_1 \le 0$ yarı düzlemi: $\gamma^2(A_{1/2}) = \Phi(\frac12) = 0.691$. (b) $\lvert x_1 \rvert \le 0.674$ şeridi: $0.760$. (c) $\lvert x_1 \rvert \ge 0.674$ ile verilen iki yarı düzlem: $0.861$. Gri doğrular eksenlerdir ve kesikli çemberlerin yarıçapları $1$ ve $2$'dir.
:::

Ad, sınırdan gelir. Sınırı pürüzsüz olan bir küme ve küçük bir $t$ için $A_t \setminus A$ kümesinin ölçüsü, yaklaşık olarak $t$ çarpı sınırın ağırlıklı bir büyüklüğüdür. Demek ki aynı ölçüye sahip böyle kümeler arasında sınırı en küçük olanlar yarı uzaylardır; düzlemde verilen bir alan için disklerin sınırının en küçük olması gibi.

## Ölçünün yarısına sahip kümeler

::: proposition prop:cms-half-measure (Büyük kümelerin komşulukları) {lean="none: it needs the isoperimetric theorems"}
$t > 0$ olsun.

1. $A \subseteq \mathbb{R}^n$, $\gamma^n(A) \ge \frac12$ koşulunu sağlayan bir Borel kümesiyse $\gamma^n(A_t) \ge \Phi(t) \ge 1 - \frac12 e^{-t^2/2}$ olur.
2. $n \ge 2$ ise ve $A \subseteq S^{n-1}$, $\sigma_{n-1}(A) \ge \frac12$ koşulunu sağlayan bir Borel kümesiyse $\sigma_{n-1}(A_t) \ge 1 - e^{-nt^2/4}$ olur.
:::

::: proof
1. $\gamma^n(A) = 1$ ise $A$ yoğundur ve $A_t = \mathbb{R}^n$ olur. Değilse bir $a \ge 0$ için $\gamma^n(A) = \Phi(a)$ olur, dolayısıyla $\gamma^n(A_t) \ge \Phi(a + t) \ge \Phi(t)$ elde ederiz. İkinci eşitsizlik için $x = t + y$ koyalım:
$$ 1 - \Phi(t) = \frac1{\sqrt{2\pi}} \int_0^\infty e^{-(t + y)^2/2} \, dy \le e^{-t^2/2} \, \frac1{\sqrt{2\pi}} \int_0^\infty e^{-y^2/2} \, dy = \frac12 e^{-t^2/2} . $$

2. $n \ge 2$ için $r \mapsto \sigma_{n-1}(A \cap \{ \xi_1 \le r \})$ fonksiyonu süreklidir, çünkü $\{ \xi_1 = r \}$ kümelerinin ölçüsü $0$'dır. Demek ki $A$, ölçüsü kesin olarak $\frac12$ olan bir küme içerir ve $\sigma_{n-1}(A) = \frac12$ olduğunu varsayabiliriz. @thm:cms-sphere-isoperimetry gereğince $B = \{ \xi_1 \le 0 \}$ yarısını ele almak yeterlidir.

$\xi_1 = \sin\varphi$ ve $0 \le \varphi \le \frac\pi2$ olan bir noktanın, $B$'nin kendisine en yakın noktasıyla yaptığı açı $\varphi$'dir, dolayısıyla $B$'ye uzaklığı $2 \sin\frac\varphi2$'dir. Bu uzaklık en az $t$ ise $t \le \sqrt2$ ve $\xi_1 = 2 \sin\frac\varphi2 \cos\frac\varphi2 \ge t \sqrt{1 - t^2/4}$ olur, çünkü $\sin\varphi$, $[0, \frac\pi2]$ üzerinde artar. Demek ki $t \le \sqrt2$ için $B_t$'nin tümleyeni, $\varepsilon = t\sqrt{1 - t^2/4}$ olan takkenin içindedir ve @prop:cms-cap şunu verir:
$$ 1 - \sigma_{n-1}(B_t) \le \exp\Big( -\frac{nt^2}2 \Big( 1 - \frac{t^2}4 \Big) \Big) \le e^{-nt^2/4} . $$
$t > \sqrt2$ için tümleyen boştur.
:::

Demek ki Gauss uzayının yoğunlaşma fonksiyonu bilinmektedir: her boyutta $\alpha(t) = 1 - \Phi(t)$'dir ve yarı uzaylar için eşitlik vardır. @prop:cms-equivalence gereğince $\mathbb{R}^n$ üzerindeki her $1$-Lipschitz $f$ fonksiyonu için $\mathbb{P}(f(g) \ge Mf + t) \le 1 - \Phi(t)$ sağlanır. $f(x) = x_1$ fonksiyonu eşitliği verir.

## Döndürme ile karşılaştırma

@thm:cms-gauss kümeler hakkında da bir şey söyler. $\gamma^n(A) \ge \frac12$ olsun, $f(x) = d(x, A)$ olsun ve $\kappa = \mathbb{E} f(g)$ olsun. $A$ üzerinde $f$ fonksiyonu $0$'dır, dolayısıyla alt kuyruk $\frac12 \le \mathbb{P}(f(g) - \kappa \le -\kappa) \le e^{-2\kappa^2/\pi^2}$ verir. Bu nedenle $\kappa \le \pi \sqrt{\frac12 \log 2} < 1.85$ olur ve üst kuyruk şunu verir:
$$ 1 - \gamma^n(A_t) = \mathbb{P}(f(g) \ge t) \le \exp\Big( -\frac{2(t - 1.85)^2}{\pi^2} \Big) \qquad (t \ge 1.85) . $$ {#eq:cms-sets-from-rotation}
$t = 4$ için bu $0.39$'dur, olanaklı en iyi değer olan $1 - \Phi(4)$ ise $3.2 \cdot 10^{-5}$'tir. Döndürme doğru biçimi, yani boyutu içermeyen bir Gauss kuyruğunu verir ve bu ciltteki uygulamaların büyük bölümü yalnızca bu biçime ihtiyaç duyar.

::: check chk:cms-isoperimetry
1. $\gamma^1(A_t)$ değerini, $\gamma^1(A) = \frac12$ olan $A = \{ \lvert x \rvert \ge a \}$ kümesi ve $t = a$ için hesaplayın.
2. $\sigma_{n-1}(A_t)$ değeri $t = \sqrt2$, bir $A = \{ \xi_1 \le 0 \}$ yarısı ve $n \ge 2$ için nedir?
3. Önermenin 2. maddesindeki sınırda neden $\frac12$ değil de $\frac14$ çarpanı vardır?
:::
