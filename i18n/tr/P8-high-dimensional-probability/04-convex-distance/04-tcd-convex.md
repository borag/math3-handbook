---
title: Dışbükey fonksiyonlar
source: content/P8-high-dimensional-probability/04-convex-distance/04-tcd-convex.md
source_hash: "604d191d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$K$, $[0, 1]^n$ küpünde dışbükey bir küme ve $x$ küpün bir noktası olsun. $x$, Öklid uzaklığına göre $K$'den uzaksa dışbükey uzaklığa göre de uzaktır; dışbükey uzaklık çok daha büyük olabilir (@fig:tcd-convex).

::: lemma lem:tcd-convex-set (Dışbükey bir kümeye Öklid uzaklığı) {lean="none: it uses the convex distance"}
$K \subseteq [0, 1]^n$ boş olmayan dışbükey bir küme ve $x \in [0, 1]^n$ olsun. O zaman $d$ Öklid uzaklığı için $d(x, K) \le d_T(x, K)$ olur.
:::

::: proof
$v = \sum_j \lambda_j h(x, y_j)$, $V(x, K)$ kümesinin bir noktası olsun; burada $y_j \in K$'dir. $z = \sum_j \lambda_j y_j$ noktası $K$'dedir. Her koordinat için $\lvert x_i - y_{j,i} \rvert \le \mathbf{1}_{x_i \ne y_{j,i}}$ olur, çünkü her iki sayı da $[0, 1]$ aralığındadır. Buna göre
$$ \lvert x_i - z_i \rvert \le \sum_j \lambda_j \lvert x_i - y_{j,i} \rvert \le \sum_j \lambda_j \mathbf{1}_{x_i \ne y_{j,i}} = v_i , $$
ve $d(x, K) \le \lvert x - z \rvert \le \lvert v \rvert$ elde edilir. $v$ üzerinden minimumu alın (@prop:tcd-hull).
:::

::: figure fig:tcd-convex {fig=p8-tcd-convex width=0.98 panels=2}
Karede dışbükey bir $K$ kümesi ve $x = (1, 1)$ köşesi. Sol: $x$'ten $K$'ye Öklid uzaklığı (doğru parçası) $0.45$'tir. Sağ: $K$'nin hiçbir noktasının $1$'e eşit bir koordinatı yoktur, bu yüzden yalnızca $(1, 1)$ örüntüsü vardır ve dışbükey uzaklık (ok) $\sqrt2$'dir.
:::

::: theorem thm:tcd-convex (Dışbükey Lipschitz fonksiyonları) {lean="none: rests on thm:tcd-talagrand"}
$X_1, \ldots, X_n$, değerleri $[0, 1]$ aralığında olan bağımsız rastgele değişkenler olsun. $f : [0, 1]^n \to \mathbb{R}$ dışbükey ve Öklid uzaklığına göre $1$-Lipschitz olsun; $Mf$ de $f(X)$'in bir ortancası olsun. O zaman her $t \ge 0$ için
$$ \mathbb{P}\big( \lvert f(X) - Mf \rvert \ge t \big) \le 4e^{-t^2/4} . $$ {#eq:tcd-convex}
:::

$X_i$'lerin dağılımları hakkında hiçbir varsayım yoktur. Ayrık olabilirler ve birbirinden farklı olabilirler.

::: proof
$a \in \mathbb{R}$ ve $t > 0$ olsun. $A = \{ x : f(x) \le a \}$ ve $D = \{ x : f(x) \ge a + t \}$ diyelim. Şunu gösteriyoruz:
$$ \mathbb{P}\big( f(X) \le a \big) \, \mathbb{P}\big( f(X) \ge a + t \big) \le e^{-t^2/4} . $$ {#eq:tcd-two-levels}
Bu, $A = \emptyset$ için aşikârdır. $A \ne \emptyset$ olsun. $f$ dışbükey olduğu için $A$ kümesi dışbükeydir ve her iki küme de kapalıdır. $x \in D$ ve $y \in A$ için $t \le f(x) - f(y) \le \lvert x - y \rvert$ olur. Buna göre @lem:tcd-convex-set gereğince $d_T(x, A) \ge d(x, A) \ge t$ olur ve @cor:tcd-borel, @eq:tcd-two-levels eşitsizliğini verir.

$a = Mf$ alın. Birinci çarpan en az $\frac12$'dir, bu yüzden $\mathbb{P}(f(X) \ge Mf + t) \le 2e^{-t^2/4}$ olur. Şimdi $a = Mf - t$ alın. İkinci çarpan $\mathbb{P}(f(X) \ge Mf) \ge \frac12$'dir, bu yüzden $\mathbb{P}(f(X) \le Mf - t) \le 2e^{-t^2/4}$ olur. İki sınırın toplamı @eq:tcd-convex eşitsizliğidir. $t = 0$ için sınır $1$'den büyüktür.
:::

$X_i$'nin değerleri uzunluğu $\ell$ olan bir aralıktaysa ve $f$ dışbükey ve $L > 0$ olmak üzere $L$-Lipschitz ise her ikisini de yeniden ölçekleyin. Sınır $4 \exp\big( -\frac{t^2}{4\ell^2L^2} \big)$ olur. Rastgele işaretler için $\ell = 2$'dir. @exr:tcd-mean ortancanın yerine beklenen değeri koyar.

## Rastgele bir matrisin normu

::: corollary cor:tcd-matrix-norm (Elemanları sınırlı bir matrisin normu) {lean="none: rests on thm:tcd-convex"}
$R$, elemanları $[-1, 1]$ aralığında bağımsız ve rastgele olan bir $m \times n$ matrisi olsun; $M$ de onun [[operator-norm|operatör normu]] $\lVert R \rVert$'nin bir ortancası olsun. O zaman her $t \ge 0$ için
$$ \mathbb{P}\big( \big\lvert \lVert R \rVert - M \big\rvert \ge t \big) \le 4e^{-t^2/16} . $$ {#eq:tcd-matrix-norm}
:::

::: proof
Üçgen eşitsizliği gereğince norm, $mn$ elemanın dışbükey bir fonksiyonudur. İki $R$ ve $R'$ matrisi için $\big\lvert \lVert R \rVert - \lVert R' \rVert \big\rvert \le \lVert R - R' \rVert$ olur. Bu, en çok $R - R'$ matrisinin elemanlarının karelerinin toplamının karekökü kadardır (@thm:norm-sigma); bu karekök de Öklid uzaklığıdır. Demek ki norm $1$-Lipschitz'dir ve @thm:tcd-convex teoremini $\ell = 2$ ve $L = 1$ ile kullanırız.
:::

Sınır ne $m$'yi ne de $n$'yi içerir. Normun kendisi ise büyür: rastgele işaretler için $\lVert R \rVert \ge \sqrt n$ olur, çünkü her satırın uzunluğu $\sqrt n$'dir.

::: example ex:tcd-signs (Açılıştaki matrisler)
$m = n = 200$ ve rastgele işaretler için @eq:tcd-matrix-norm sınırı, $t = 8.4$ olduğunda $0.05$'in altındadır. @fig:tcd-norms içindeki standart sapma $0.31$'dir, yani sınır burada keskin olmaktan çok uzaktır.
:::

## Rastgele işaretli vektör toplamları

$v_1, \ldots, v_n$, normlu bir $E$ uzayının vektörleri olsun; $E^*$ da sınırlı doğrusal fonksiyonellerin uzayı olsun. $\sum \varepsilon_i v_i$ toplamının *zayıf varyansı* şudur:
$$ \sigma^2 = \sup \Big\{ \sum_{i=1}^n \varphi(v_i)^2 : \varphi \in E^*, \ \lVert \varphi \rVert \le 1 \Big\} . $$ {#eq:tcd-weak-variance}
Bu, $\varphi\big( \sum \varepsilon_i v_i \big)$ gerçek değişkenlerinin $\lVert \varphi \rVert \le 1$ koşulu altındaki varyanslarının supremumudur.

::: corollary cor:tcd-banach (Normlu bir uzayda rastgele bir toplam) {lean="none: rests on thm:tcd-convex"}
$\varepsilon_1, \ldots, \varepsilon_n$ bağımsız rastgele işaretler olsun, $\sigma > 0$ olsun ve $M$, $Z = \big\lVert \sum \varepsilon_i v_i \big\rVert$ değişkeninin bir ortancası olsun. O zaman $\mathbb{P}(\lvert Z - M \rvert \ge t) \le 4e^{-t^2/(16\sigma^2)}$ eşitsizliği her $t \ge 0$ için geçerlidir.
:::

$x \mapsto \lVert \sum x_i v_i \rVert$ fonksiyonu dışbükeydir ve @exr:tcd-banach, $\sigma$'nın bu fonksiyonun en küçük Lipschitz sabiti olduğunu gösterir. Rastgele işaretli matris için $v_i$'ler, tek bir elemanı $1$ olan $mn$ matristir. Orada $\sigma = 1$'dir, çünkü norm $1$-Lipschitz'dir ve daha küçük hiçbir sabit işe yaramaz: bir elemanı $1$, diğer elemanları sıfır olan bir matrisin normu $1$'dir. Ama $M \ge \sqrt n$ olur.

::: check chk:tcd-convex
1. $f$, $[0, 1]^n$ üzerinde içbükey ve $1$-Lipschitz olsun. @eq:tcd-convex eşitsizliği $f$ için geçerli midir?
2. @sec:tcd-opening kısmındaki $f(x) = d(x, A)$ fonksiyonu $1$-Lipschitz'dir. @thm:tcd-convex neden uygulanamaz ve $A$'nın yerine hangi küme konursa uygulanır?
:::
