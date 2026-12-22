---
title: Bir doğrusal denklem sisteminin geri hataları
source: content/C3-numerical-linear-algebra/02-backward-stability/05-bks-backward-error.md
source_hash: "864a2ba9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir program, $Ax = b$ sisteminin çözümü olarak $y$ döndürüyor. Bu çözüm ne kadar iyi? $x - y$ hatası bilinmez, çünkü $x$ bilinmez. Ama $r = b - Ay$ artığı hesaplanabilir ve başka bir soruyu yanıtlar: $y$, hangi yakın veri için kesin çözümdür? Bu kısım, değişiklikleri ölçmenin iki yolunda bu tür en küçük değişikliği bulur. İki cevap da $r$ cinsinden açık formüllerdir.

## Norm bazında geri hata

::: definition def:bks-normwise-backward-error (Norm bazında geri hata) {lean="none: a definition for the analysis of rounding errors, as in A2"}
$A$, $n \times n$ bir matris olsun, $b \in \mathbb{R}^n$ ve $y \in \mathbb{R}^n$ olsun. $E$ ve $f$ de tolerans olarak verilen bir matris ve bir vektör olsun. $y$'nin **norm bazında geri hata**sı (normwise backward error) şudur:
$$ \eta_{E, f}(y) = \min \{ \varepsilon : (A + \Delta A) y = b + \Delta b , \ \lVert \Delta A \rVert \le \varepsilon \lVert E \rVert , \ \lVert \Delta b \rVert \le \varepsilon \lVert f \rVert \} . $$ {#eq:bks-eta-def}
Olağan seçim olan $E = A$ ve $f = b$ için $\eta(y)$ yazarız.
:::

[[normwise-backward-error|Norm bazında geri hata]], $A$'daki değişiklikleri $\lVert A \rVert$'ye göre, $b$'deki değişiklikleri $\lVert b \rVert$'ye göre ölçer. $f = 0$ seçimi $b$'de hiçbir değişikliğe izin vermez, $E = I$ seçimi ise $A$'daki mutlak değişiklikleri ölçer. Formülü J. Rigal ve J. Gaches buldu [@rigal1967].

::: theorem thm:bks-rigal-gaches (Rigal ve Gaches) {lean="none: the theorem is proved over the reals in the text; the book ties no Lean proof to it"}
Matris normu bir vektör normunun operatör normu olsun, $\lVert E \rVert \, \lVert y \rVert + \lVert f \rVert > 0$ olsun ve $r = b - Ay$ olsun. O zaman şu eşitlik geçerlidir:
$$ \eta_{E, f}(y) = \frac{\lVert r \rVert}{\lVert E \rVert \, \lVert y \rVert + \lVert f \rVert} . $$ {#eq:bks-rigal-gaches}
:::

::: proof
$(A + \Delta A) y = b + \Delta b$ denklemi, $r = \Delta A \, y - \Delta b$ ile aynıdır. $\Delta A$ ve $\Delta b$, @eq:bks-eta-def içindeki sınırlarla bu denklemi sağlasın. O zaman $\lVert r \rVert \le \lVert \Delta A \rVert \, \lVert y \rVert + \lVert \Delta b \rVert \le \varepsilon (\lVert E \rVert \, \lVert y \rVert + \lVert f \rVert)$. Yani $\varepsilon$, en az @eq:bks-rigal-gaches içindeki sağ taraf $\eta$ kadardır.

Şimdi $\eta$ değerine ulaşıldığını gösterelim. $y = 0$ ise $\Delta A = 0$ ve $\Delta b = -r$ alın. Aksi durumda $z$, $y$'nin bir dual vektörü olsun (@def:cond-dual-norm); yani $z^{\mathsf T} y = \lVert y \rVert$ ve $\lVert z \rVert_D = 1$ olsun. Ayrıca $\sigma = \lVert E \rVert \, \lVert y \rVert + \lVert f \rVert$ olsun. Şunları alın:
$$ \Delta A = \frac{\lVert E \rVert}{\sigma} \, r z^{\mathsf T} , \qquad \Delta b = -\frac{\lVert f \rVert}{\sigma} \, r . $$
O zaman $\Delta A \, y - \Delta b = (\lVert E \rVert \, \lVert y \rVert + \lVert f \rVert) r / \sigma = r$ olur. @lem:cond-rank-one gereğince $\lVert \Delta A \rVert = \lVert E \rVert \, \lVert r \rVert \, \lVert z \rVert_D / \sigma = \eta \lVert E \rVert$ ve $\lVert \Delta b \rVert = \eta \lVert f \rVert$ bulunur.
:::

İspat, en yakın veriyi açıkça verir: $A$'da rankı bir olan bir değişiklik ve $b$'de $r$'nin bir katı. Norm bazında geriye doğru kararlı bir çözücü, her zaman $\eta(y) \le c u$ olan bir $y$ döndüren çözücüdür. O zaman Bölüm 1'deki @eq:cond-perturbation ileri hatayı sınırlar:
$$ \frac{\lVert x - y \rVert}{\lVert x \rVert} \le \frac{2 \eta(y) \kappa(A)}{1 - \eta(y) \kappa(A)} \qquad (\eta(y) \kappa(A) < 1) . $$ {#eq:bks-eta-forward}

## Bileşen bazında geri hata

Norm bazındaki ölçü, bir değişikliğin $A$'nın herhangi bir elemanına, hatta sıfır ya da çok küçük bir elemanına dokunmasına izin verir. Yuvarlama hataları böyle davranmaz: her elemanı küçük bir bağıl miktarda değiştirirler. Bileşen bazındaki ölçü bunu gözetir.

::: definition def:bks-componentwise-backward-error (Bileşen bazında geri hata) {lean="none: a definition for the analysis of rounding errors, as in A2"}
$E \ge 0$ bir $n \times n$ matris ve $f \ge 0$ bir vektör olsun. $y$'nin **bileşen bazında geri hata**sı (componentwise backward error) şudur:
$$ \omega_{E, f}(y) = \min \{ \varepsilon : (A + \Delta A) y = b + \Delta b , \ \lvert \Delta A \rvert \le \varepsilon E , \ \lvert \Delta b \rvert \le \varepsilon f \} , $$ {#eq:bks-omega-def}
Böyle bir $\varepsilon$ yoksa değeri $\infty$ alınır. Olağan seçim olan $E = \lvert A \rvert$ ve $f = \lvert b \rvert$ için $\omega(y)$ yazarız.
:::

$E = \lvert A \rvert$ ile $A$'nın sıfır elemanı sıfır kalır, dolayısıyla seyrek ya da yapılı bir $A$ desenini korur. [[componentwise-backward-error|Bileşen bazında geri hata]]nın da bir formülü vardır; bu formül W. Oettli ve W. Prager'e aittir [@oettli1964].

::: theorem thm:bks-oettli-prager (Oettli ve Prager) {lean="none: the theorem is proved over the reals in the text; the book ties no Lean proof to it"}
$r = b - Ay$ olsun. O zaman şu eşitlik geçerlidir:
$$ \omega_{E, f}(y) = \max_{i} \frac{\lvert r_i \rvert}{(E \lvert y \rvert + f)_i} , $$ {#eq:bks-oettli-prager}
Burada $0/0$, 0 sayılır ve $\xi \ne 0$ için $\xi/0$ oranı $\infty$ sayılır.
:::

::: proof
Daha önceki gibi koşul $r = \Delta A \, y - \Delta b$ denklemidir. $\lvert \Delta A \rvert \le \varepsilon E$ ve $\lvert \Delta b \rvert \le \varepsilon f$ ise eleman eleman şu eşitsizlik geçerlidir:
$$ \lvert r \rvert \le \lvert \Delta A \rvert \, \lvert y \rvert + \lvert \Delta b \rvert \le \varepsilon (E \lvert y \rvert + f) . $$
Yani $\varepsilon$, @eq:bks-oettli-prager içindeki oranların hiçbirinden küçük olamaz. Oranlardan biri $\xi \ne 0$ için $\xi/0$ ise hiçbir $\varepsilon$ yoktur. Aksi durumda $\omega$ maksimum olsun. $D_1$, köşegen elemanları $d_i = r_i/(E \lvert y \rvert + f)_i$ olan köşegen matris olsun ($r_i = 0$ iken $d_i = 0$). $D_2 = \operatorname{diag}(\operatorname{sign} y_j)$ olsun; böylece $D_2 y = \lvert y \rvert$ olur. Şunları alın:
$$ \Delta A = D_1 E D_2 , \qquad \Delta b = -D_1 f . $$
O zaman her satırda $d_i (E \lvert y \rvert + f)_i = r_i$ olduğundan $\Delta A \, y - \Delta b = D_1 (E \lvert y \rvert + f) = r$ olur. Ayrıca $\lvert \Delta A \rvert \le \lvert D_1 \rvert E \le \omega E$ ve $\lvert \Delta b \rvert \le \omega f$ bulunur.
:::

$\omega(y)$'nin eşi, Bölüm 1'deki bileşen bazında koşul sayısıdır. @eq:cond-componentwise-bound ifadesinde $\varepsilon = \omega(y)$ alınırsa şu eşitsizlik elde edilir:
$$ \frac{\lVert x - y \rVert_\infty}{\lVert x \rVert_\infty} \le \frac{2 \omega(y) \operatorname{cond}(A, x)}{1 - \omega(y) \operatorname{cond}(A)} \qquad (\omega(y) \operatorname{cond}(A) < 1) . $$ {#eq:bks-omega-forward}
@eq:cond-order gereğince $\operatorname{cond}(A, x) \le \kappa_\infty(A)$ olduğundan, küçük bir $\omega(y)$ küçük bir $\eta(y)$'den daha iyi bir güvence verir.

## İki sayının hesaplanması

::: algorithm alg:bks-backward-error (Yaklaşık bir çözümün geri hataları)
1. $r \leftarrow b - Ay$
2. $\eta \leftarrow \lVert r \rVert_\infty / (\lVert A \rVert_\infty \lVert y \rVert_\infty + \lVert b \rVert_\infty)$
3. $w \leftarrow \lvert A \rvert \, \lvert y \rvert + \lvert b \rvert$
4. $\omega \leftarrow \max_i \lvert r_i \rvert / w_i$, burada $0/0 = 0$ ve $\xi/0 = \infty$
5. $\eta$ ve $\omega$ değerlerini döndürün
:::

`fpa` paketinin `NormwiseBackwardError` ve `ComponentwiseBackwardError` fonksiyonları sırasıyla 1. ve 2. satırları ile 1., 3. ve 4. satırları yapar.

```go file=examples/C3/fpa/fpa.go region=eta
r := Residual(A, y, b)
return mat.NormInfVec(r) / (A.NormInf()*mat.NormInfVec(y) + mat.NormInfVec(b))
```

```go file=examples/C3/fpa/fpa.go region=omega
r := Residual(A, y, b)
ay := make([]float64, len(y))
for j, v := range y {
    ay[j] = math.Abs(v)
}
den := A.Abs().MulVec(ay)
w := 0.0
for i := range r {
    d := den[i] + math.Abs(b[i])
    switch {
    case r[i] == 0:
    case d == 0:
        return math.Inf(1)
    default:
        w = math.Max(w, math.Abs(r[i])/d)
    }
}
return w
```

Artık kayan noktalı aritmetikle hesaplanır, bu yüzden @prop:bks-dot-order gereğince yaklaşık $\gamma_{n + 1} (\lvert A \rvert \, \lvert y \rvert + \lvert b \rvert)$ kadar bir hata taşır; çünkü her $r_i$, uzunluğu $n + 1$ olan bir iç çarpımdır. Dolayısıyla makul $n$ değerleri için $u$'ya yakın $\omega$ değerleri yalnızca büyüklük mertebesi kadar doğrudur. Bir test için bu yeterlidir.

Örnek: $A$'nın satırları $(1, 2)$ ve $(3, 4)$ olsun, $b = (3, 7)$ olsun; böylece $x = (1, 1)$ olur. $y = (1.01, 0.99)$ alalım. O zaman $Ay = (2.99, 6.99)$ ve $r = (0.01, 0.01)$ bulunur. $\infty$-normunda $\lVert A \rVert_\infty = 7$ olduğundan $\eta(y) = 0.01/(7 \cdot 1.01 + 7) = 0.01/14.07 \approx 7.11 \cdot 10^{-4}$ olur. $\lvert A \rvert \, \lvert y \rvert + \lvert b \rvert$ vektörü $(5.99, 13.99)$ olduğundan $\omega(y) = 0.01/5.99 \approx 1.67 \cdot 10^{-3}$ bulunur. `TestBackwardErrors` testi iki değeri de hesaplar. $\lVert x - y \rVert_\infty / \lVert x \rVert_\infty = 0.01$ ileri hatası, $\kappa_\infty(A) = 21$ ile @eq:bks-eta-forward sınırının içindedir.

## Kötü ölçeklenmiş bir sistem

Kısmi pivotlamalı Gauss yok etmesinin pratikte norm bazında geri hatası küçüktür, ama bileşen bazında geri hatası büyük olabilir. Şu sistemi alın:
$$ A = \begin{bmatrix} 1 & 1 & \frac12 \\ 1 & e & e \\ \frac12 & e & 2e \end{bmatrix} , \qquad x = (e, 1, 1) , \qquad b = Ax , $$ {#eq:bks-eps-family}
burada $e = 10^{-k}$. Son iki satır, ilk sütun dışında çok küçüktür ve yok etme onları bu sütunla karıştırır. @fig:bks-oettli-prager sonucu gösterir: tüm $k$ için $\eta(y) \le 0.4 u$ iken $\omega(y)$, $u/e$ gibi büyür. Aynı duyarlıkta bir yinelemeli iyileştirme (@def:dls-refinement) adımı, $k \le 8$ için $\omega$'yı yaklaşık $u$'ya geri getirir.

::: figure fig:bks-oettli-prager {fig=c3-bks-oettli-prager width=0.95}
@eq:bks-eps-family sisteminin, çift duyarlıkta kısmi pivotlamalı yok etmeyle hesaplanan çözümünün geri hataları, $e = 10^{-k}$'ya karşı. Norm bazındaki $\eta$, $u$'nun altında kalır. Bileşen bazındaki $\omega$ kabaca $u/e$ doğrusu boyunca yükselir ve $e = 10^{-14}$'te $3.8 \cdot 10^{12} u$'ya ulaşır. Bir iyileştirme adımından sonra $\omega$, $e \ge 10^{-8}$ için yaklaşık $u$'dur ve daha küçük $e$ için büyür.
:::

`TestBackwardErrors` testi değerleri kaydeder: $e = 10^{-3}$ için $\omega = 149u$, $e = 10^{-8}$ için $7.54 \cdot 10^6 u$ ve $e = 10^{-14}$ için $3.76 \cdot 10^{12} u$; bu sırada $\eta \le 0.394 u$. Bir iyileştirmeden sonra $e \ge 10^{-8}$ için $\omega \le 0.993 u$ olur. Daha küçük $e$ için bir adım artık yetmez ve Bölüm 3 iyileştirmenin ne zaman yakınsadığını inceler. Demek ki normca küçük bir artık, küçük bir bileşen bazında geri hatayı ispatlamaz. Hesaplanmış bir cevap için yapılan test, verideki hatalara uymalıdır: veri yalnızca norm bazında biliniyorsa $\eta$, her eleman bir bağıl doğrulukla biliniyorsa $\omega$.

::: check chk:bks-backward-error
1. $2 \times 2$ örnek için @thm:bks-oettli-prager ispatındaki $\Delta A$ ve $\Delta b$'yi bulun ve $(A + \Delta A) y = b + \Delta b$ olduğunu kontrol edin.
2. $\infty$-normunda $\eta_{A, 0}(y) \ge \eta_{A, b}(y)$ ve $\omega(y) \ge \eta(y)$ olduğunu gösterin. $\omega(y) = \infty$ ne zaman olur?
3. Bir çözücü, $\operatorname{cond}(A, x) = 100$ ve $\kappa_\infty(A) = 10^{12}$ olan bir matris için $\omega(y) = 2u$ olan bir $y$ döndürüyor. Çift duyarlıkta $y$'nin hatası hakkında ne söyleyebilirsiniz?
:::
