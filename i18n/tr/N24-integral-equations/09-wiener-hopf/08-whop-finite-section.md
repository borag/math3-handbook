---
title: Yarı doğruyu kesmek
source: content/N24-integral-equations/09-wiener-hopf/08-whop-finite-section.md
source_hash: "6632a90f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir bilgisayar sonsuz bir aralıkla çalışamaz. Doğal fikir, yarı doğruyu büyük bir $T$ sayısında kesmek ve şu denklemi çözmektir:
$$ u(x) - \int_0^T k(x - y) \, u(y) \, dy = g(x) , \qquad 0 < x < T . $$ {#eq:whop-cut}
Bu denklemin bir $u_T$ çözümü var mıdır ve $T \to \infty$ iken $u_T$ yarı doğru üzerindeki çözüme yakınsar mı? Bir denklemi çözmenin bu yolu **sonlu kesit yöntemi**dir (finite section method). Wiener-Hopf denklemleri için cevap dolanım sayısına bağlıdır.

::: example ex:whop-cut (λ = 3/8 için kesilmiş denklemler)
$k(x) = \frac38 e^{-|x|}$ ve $g = 1$ olsun. @sec:whop-opening kısmındaki gibi @eq:whop-cut denklemi, $u'(0) = u(0) - 1$ ile $u'' = \frac14 u - 1$ diferansiyel denklemidir, ama şimdi ikinci bir koşul vardır: $u'(T) = 1 - u(T)$. Çözüm şudur:
$$ u_T(x) = 4 - \frac{6}{3 + e^{-T/2}} \big( e^{-x/2} + e^{-(T - x)/2} \big) . $$
Yarı doğru üzerindeki çözüm $u(x) = 4 - 2e^{-x/2}$'dir. İkisini kenarda ve ortada karşılaştırıyoruz.

| $T$ | $u_T(0)$ | $u(0)$ | $u_T(\frac T2)$ | $u(\frac T2)$ |
| --- | --- | --- | --- | --- |
| 2 | 1.5631 | 2 | 1.8389 | 2.7869 |
| 4 | 1.8273 | 2 | 2.5920 | 3.2642 |
| 8 | 1.9757 | 2 | 3.4619 | 3.7293 |

Her sabit $[0, a]$ aralığı üzerinde $u_T \to u$'dur. Ama uzak uçta $u_T(T) = u_T(0) \to 2$ iken $u(T) \to 4$'tür. Kesme ikinci bir kenar oluşturur ve $u_T$ onu yaklaşık 2'lik bir uzunluk boyunca hisseder. @sec:whop-opening kısmının parçacığı için artık, kaybolabileceği iki kenar vardır.
:::

::: algorithm alg:whop-cut (Orta nokta kuralıyla kesilmiş denklem)
Girdi: $k$ çekirdeği, $g$ sağ tarafı, $T$ uzunluğu ve bir $n$ sayısı. Çıktı: $h = \frac Tn$ ile $(i + \frac12) h$ orta noktalarında $u_T$'nin $u_i$ yaklaşık değerleri. İntegral yerine orta nokta kuralını koyun ve doğrusal sistemi çözün.

```go file=examples/N24/wienerhopf/wienerhopf.go region=cut
h := T / float64(n)
a, b := make([][]float64, n), make([]float64, n)
for i := range a {
    a[i] = make([]float64, n)
    for j := range a[i] {
        a[i][j] = -h * k(float64(i-j)*h)
    }
    a[i][i]++
    b[i] = g((float64(i) + 0.5) * h)
}
return Solution{k, g, h, layers.Solve(a, b)}
```

Matrisin her köşegeni üzerinde aynı sayı vardır, dolayısıyla Bölüm 10'daki gibi bir Toeplitz matrisidir. Başka noktalarda denklemin kendisi $u_T(x) \approx g(x) + h \sum_j k(x - x_j) u_j$ verir. $T = 4$ ile @ex:whop-cut için program $u_T(0)$'ın şu değerlerini bulur; kesin değer 1.827342'dir.

| $n$ | 50 | 100 | 200 | 400 |
| --- | --- | --- | --- | --- |
| $u_T(0)$ | 1.828128 | 1.827538 | 1.827391 | 1.827354 |
:::

## Üçgensel iki çarpan

$T > 0$ için $P_T$, $(0, \infty)$ üzerindeki bir fonksiyonu $(0, T)$'nin gösterge fonksiyonuyla çarpan operatör olsun. $L^p(0, \infty)$'un, $(T, \infty)$ üzerinde 0 olan fonksiyonlarından oluşan alt uzayı için $L^p(0, T)$ yazarız. @eq:whop-cut denkleminin operatörü şudur:
$$ A_T = P_T W_\sigma P_T \quad \text{şu uzayda: } L^p(0, T) . $$ {#eq:whop-section}

$p < \infty$ için, $T \to \infty$ iken $L^p(0, \infty)$'da $P_T g \to g$'dir. $p = \infty$ için bu yanlıştır, örneğin $g = 1$ için. Bu yüzden $p < \infty$ için $X_p = L^p(0, \infty)$ olsun, $X_\infty$ ise $\lVert g - P_T g \rVert_\infty \to 0$ olan bütün $g \in L^\infty(0, \infty)$'ların uzayı olsun. Bu, $L^\infty(0, \infty)$'un kapalı bir alt uzayıdır. $\tau \in \mathcal{W}$ için $W_\tau$ operatörü $X_\infty$'u kendi içine gönderir. Bunu görmek için, bir $S$ ile $g = P_S g$ olan $g$'leri almak yeter. O zaman $\int_0^S f(x - y) g(y) \, dy$ en çok $\lVert g \rVert_\infty \int_{x - S}^\infty |f| \, dt$'dir ve bu 0'a yakınsar.

$\kappa = 0$ ve $\sigma = \sigma_- \sigma_+$ olsun. İki çarpanın operatörleri üçgenseldir. $W_{\sigma_+} u(x)$ değeri yalnızca $u$'nun $(0, x)$'teki değerlerine, $W_{\sigma_-} u(x)$ ise yalnızca $u$'nun $(x, \infty)$'daki değerlerine bağlıdır. Demek ki
$$ P_T W_{\sigma_+} = P_T W_{\sigma_+} P_T , \qquad W_{\sigma_-} P_T = P_T W_{\sigma_-} P_T , $$ {#eq:whop-triangular}
ve aynısı $\frac{1}{\sigma_+}$ ve $\frac{1}{\sigma_-}$ için geçerlidir. $W_\sigma = W_{\sigma_-} W_{\sigma_+}$'daki sıra kesme için yanlış sıradır: $P_T W_{\sigma_-} W_{\sigma_+} P_T$, kesilmiş iki operatörün çarpımı değildir. Öteki sırada öyledir. Bu yüzden $W_\sigma$'yı $W_{\sigma_+} W_{\sigma_-}$ ile karşılaştırırız.

::: lemma lem:whop-hankel (Yanlış sıranın bedeli kompakt bir operatördür) {lean="none: rests on eq:whop-general-operator"}
$1 \le p \le \infty$ olsun. $K = W_\sigma - W_{\sigma_+} W_{\sigma_-}$ operatörü $L^p(0, \infty)$ üzerinde kompakttır ve $L^p(0, \infty)$'u $X_p$'nin içine gönderir.
:::

::: proof
$\sigma_+ = 1 + \hat f_+$ ve $\sigma_- = 1 + \hat f_-$ olsun. @eq:whop-defect gereğince, $\sigma_+$ ve $\sigma_-$ bu sırada olmak üzere, $K = R C_{\sigma_+} Q C_{\sigma_-} E$'dir. $u \in L^p(0, \infty)$ ve $s > 0$ için $w(s)$, $C_{\sigma_-} E u$'nun $-s$'deki değeri olsun. O zaman
$$ w(s) = \int_0^\infty f_-(-s - y) \, u(y) \, dy , \qquad K u(x) = \int_0^\infty f_+(x + s) \, w(s) \, ds . $$ {#eq:whop-hankel}
Demek ki $K$, $f \in L^1(0, \infty)$ ile $H_f w(x) = \int_0^\infty f(x + s) w(s) \, ds$ biçiminde iki operatörün çarpımıdır. Young eşitsizliği gereğince $\lVert H_f w \rVert_p \le \lVert f \rVert_1 \lVert w \rVert_p$'dir. $f(x) = e^{-nx}$ için $H_f w(x) = e^{-nx} \int_0^\infty e^{-ns} w(s) \, ds$'dir. Bu operatörün rankı 1'dir ve görüntüsü $X_p$'dedir. @lem:whop-approximation gereğince her $f$, böyle fonksiyonların sonlu toplamlarının $L^1$'de bir limitidir. Demek ki $H_f$, sonlu ranklı operatörlerin bir limitidir ve kompakttır (@prop:fred-ideal). $X_p$ kapalı olduğundan görüntüsü $X_p$'dedir.
:::

## Yakınsaklık

::: theorem thm:whop-finite-section (Sonlu kesit yöntemi) {lean="none: rests on thm:whop-krein"}
$k \in L^1(\mathbb{R})$ ile $\sigma = 1 - \hat k$'nin $\mathbb{R}$ üzerinde sıfırı olmasın ve dolanım sayısı 0 olsun, $1 \le p \le \infty$ olsun.

1. Öyle $T_0$ ve $M$ vardır ki bütün $T \ge T_0$ ve her $g \in L^p(0, T)$ için @eq:whop-cut denkleminin tam olarak bir $u_T \in L^p(0, T)$ çözümü vardır ve $\lVert u_T \rVert_p \le M \lVert g \rVert_p$'dir.
2. $p < \infty$ ve $g \in L^p(0, \infty)$ olsun, $u \in L^p(0, \infty)$ ise $W_\sigma u = g$'nin çözümü olsun. $u_T$, @eq:whop-cut denkleminin, $(T, \infty)$ üzerinde $u_T = 0$ ile, çözümü olsun. O zaman $T \to \infty$ iken $\lVert u_T - u \rVert_p \to 0$'dır. Aynısı $p = \infty$ ve $g \in X_\infty$ için doğrudur.
3. $p = \infty$ ve $g \in L^\infty(0, \infty)$ olsun. O zaman her $a$ için $(0, a)$ üzerinde düzgün olarak $u_T \to u$'dur.
:::

::: proof
Plan şudur: $B = W_{\sigma_+} W_{\sigma_-}$'nin kesilmiş operatörü, üçgensel iki operatörün çarpımıdır ve tersini yazabiliriz. Geriye, $K$'si kompakt olan $P_T K P_T$ kalır. Kompakt bir operatör, operatörlerin noktasal yakınsamasını normda yakınsamaya dönüştürür, dolayısıyla $A_T$'nin tersi $W_\sigma$'nın tersinin yakınında vardır.

*Adım 1: $B$'nin kesilmiş operatörü.* $L^p(0, T)$ üzerinde $B_T = P_T B P_T$ olsun. @eq:whop-triangular gereğince $B_T$, $P_T W_{\sigma_+} P_T$ ile $P_T W_{\sigma_-} P_T$'nin çarpımıdır. Yine @eq:whop-triangular gereğince
$$ (P_T W_{\sigma_+} P_T)(P_T W_{1/\sigma_+} P_T) = P_T W_{\sigma_+} W_{1/\sigma_+} P_T = P_T , $$
ve öteki sıra ile $\sigma_-$ için de aynısı geçerlidir. Demek ki $B_T$ tersinirdir. $L^p(0, \infty)$ üzerindeki $D_T = B_T^{-1} P_T$ operatörü şudur:
$$ D_T = P_T W_{1/\sigma_-} P_T W_{1/\sigma_+} P_T , \qquad \lVert D_T \rVert \le N = \Big\lVert \frac{1}{\sigma_-} \Big\rVert \, \Big\lVert \frac{1}{\sigma_+} \Big\rVert . $$

*Adım 2: güçlü yakınsama.* $D = W_{1/\sigma_-} W_{1/\sigma_+}$, $B$'nin tersi olsun. Her $g \in X_p$ için $L^p$'de $D_T g \to D g$ olduğunu iddia ediyoruz. $v = W_{1/\sigma_+} g$ koyun. @eq:whop-triangular gereğince $P_T W_{1/\sigma_+} P_T g = P_T v$'dir. Demek ki
$$ D_T g - D g = P_T W_{1/\sigma_-} (P_T v - v) + (P_T - I) D g . $$
İki terim de 0'a yakınsar, çünkü $v$ ve $Dg$, $X_p$'dedir.

*Adım 3: normda yakınsama.* $L^p(0, \infty)$ üzerinde $C_T = I + D_T K$ ve $C = I + DK$ olsun. @lem:whop-hankel gereğince $\{K w : \lVert w \rVert_p \le 1\}$ kümesinin $X_p$'de kompakt bir kapanışı vardır. $D_T$ operatörleri $N$ ile sınırlıdır ve $X_p$'nin her noktasında yakınsar, dolayısıyla bu kompakt küme üzerinde düzgün yakınsar. Buradan $\lVert C_T - C \rVert = \lVert (D_T - D) K \rVert \to 0$'dır. $C = D(B + K) = D W_\sigma$'dır. $\kappa = 0$ olduğundan bu operatör @thm:whop-krein gereğince tersinirdir. Demek ki öyle bir $T_0$ vardır ki $T \ge T_0$ için $C_T$, $\lVert C_T^{-1} \rVert \le 2 \lVert C^{-1} \rVert$ ile tersinirdir ve normda $C_T^{-1} \to C^{-1}$'dir.

*Adım 4: kesilmiş denklem.* $T \ge T_0$ ve $g \in L^p(0, \infty)$ olsun. $A_T = B_T + P_T K P_T$'dir. $u \in L^p(0, T)$ olsun. $A_T u = P_T g$'yi $B_T^{-1}$ ile çarpar ve denk $u + D_T K u = D_T g$ denklemini, yani $C_T u = D_T g$'yi elde ederiz. Demek ki
$$ u_T = C_T^{-1} D_T g $$ {#eq:whop-section-solution}
olabilecek tek çözümdür. Bir çözümdür, çünkü $u_T = D_T g - D_T K u_T$, $L^p(0, T)$'dedir. Madde 1'deki sınır $M = 2N \lVert C^{-1} \rVert$ ile geçerlidir. $g \in X_p$ ise Adım 2 ve 3 gereğince $u_T \to C^{-1} D g$'dir. $C = D W_\sigma$'dan $C^{-1} D g = W_\sigma^{-1} g = u$ elde ederiz. Bu, madde 2'dir.

*Adım 5: sınırlı $g$.* $p = \infty$ ve $g \in L^\infty(0, \infty)$ olsun. $\lVert w_T \rVert_\infty$ normları sınırlıysa ve her $(0, a)$ üzerinde düzgün olarak $w_T \to w$ ise *yerel olarak* $w_T \to w$ deriz. Yerel olarak $w_T \to w$ olsun. O zaman iki olgu geçerlidir.

- $\tau \in \mathcal{W}$ için $W_\tau w_T \to W_\tau w$ de yerel olarak geçerlidir. $x < a$ ve $b > a$ için integralin $y < b$ olan parçası $x$'e göre düzgün olarak 0'a yakınsar, $y > b$ olan parçası ise en çok $C \int_{-\infty}^{a - b} |f| \, dt$'dir. Bu, büyük $b$ için küçüktür.
- $\lVert K(w_T - w) \rVert_\infty \to 0$'dır. $K$ operatörü, $H_f$ biçiminde iki operatörün çarpımıdır ve ikisi de $L^\infty$ üzerinde sınırlıdır. Demek ki bunu, ilk etki eden operatör için göstermek yeter. $H_f$ için $\int_0^\infty |f(x + s)| \, |w_T(s) - w(s)| \, ds$ integrali her $x$ için en çok $\lVert f \rVert_1 \sup_{s < b} |w_T(s) - w(s)|$ artı $C \int_b^\infty |f| \, dt$'dir.

Yerel olarak $P_T w_T \to w$ de geçerli olduğundan birinci olgu, yerel olarak $D_T g \to D g$ verir. $b_T = D_T g$ ve $b_\infty = D g$ olsun. O zaman $u = C^{-1} b_\infty$'dur ve
$$ u_T - u = (C_T^{-1} - C^{-1}) b_\infty + C_T^{-1} (b_T - b_\infty) , \qquad C_T^{-1} (b_T - b_\infty) = (b_T - b_\infty) - C_T^{-1} D_T K (b_T - b_\infty) . $$
Birinci terim Adım 3 gereğince $L^\infty$'da 0'a yakınsar. Son terim de ikinci olgu gereğince 0'a yakınsar. $b_T - b_\infty$ fonksiyonu yerel olarak 0'a yakınsar. Demek ki yerel olarak $u_T \to u$'dur.
:::

@fig:whop-cut içindeki resmin sol yanı ilk çekirdeğimiz için yakınsamayı gösterir. Sağ yanı, teoremin izin vermediği, $\kappa = -1$ olan bir sembolü gösterir.

::: figure fig:whop-cut {fig=n24-whop-cut width=0.95}
$T = 2, 4, 8$ için kesilmiş denklemlerin çözümleri (ince eğriler). Solda: $g = 1$ ve $\kappa = 0$ ile $\frac38 e^{-|x|}$ çekirdeği. Çözümler her sabit aralık üzerinde $4 - 2e^{-x/2}$'ye (kalın eğri) yakınsar. Sağda: $g = e^{-x}$ ve $\kappa = -1$ ile $\frac{\omega + i}{\omega - i}$ sembolü. Çözümler $T$ ile büyür ve limitleri yoktur.
:::

## Başka dolanım sayıları

$\kappa \ne 0$ için kesilmiş denklemin her $T$ için tek türlü bir çözümü olabilir ve sayısal çalışmada hiçbir şey uyarı vermez. Ama çözümler yakınsamaz.

::: example ex:whop-cut-wrong (κ = 1 ve κ = -1 ile kesilmiş denklemler)
@ex:whop-mobius içindeki iki sembolü ve $g = e^{-x}$'i alın. Kesilmiş iki denklem de Volterra denklemidir, dolayısıyla her $T$ için tam olarak bir çözümleri vardır.

$\sigma = \frac{\omega - i}{\omega + i}$ için çözüm $u_T(x) = e^x$'tir. Yarı doğru üzerindeki denklemin hiçbir $L^p(0, \infty)$'da çözümü yoktur. $\sigma = \frac{\omega + i}{\omega - i}$ için kesilmiş denklem şudur:
$$ u(x) - 2 \int_x^T e^{x - y} \, u(y) \, dy = e^{-x} , $$
ve çözümü $u_T(x) = \big( 1 + 2(T - x) \big) e^{-x}$'tir. Yarı doğru üzerindeki denklemin çözümleri $(1 - 2x)e^{-x} + c \, e^{-x}$'tir. Kesilmiş denklem $c = 2T$ olanı alır.

| $T$ | $\kappa = 1$: $u_T(T)$ | $\kappa = -1$: $u_T(0)$ |
| --- | --- | --- |
| 2 | 7.3891 | 5 |
| 4 | 54.598 | 9 |
| 8 | 2980.96 | 17 |
:::

::: proposition prop:whop-cut-converse (Yalnızca 0 dolanım sayısı) {lean="none: rests on thm:whop-krein"}
$\sigma = 1 - \hat k$'nin $\mathbb{R}$ üzerinde sıfırı olmasın ve $1 \le p \le \infty$ olsun. @thm:whop-finite-section içindeki madde 1'in bir $T_0$ ve bir $M$ için geçerli olduğunu varsayın. O zaman $\kappa = 0$'dır.
:::

::: proof
$\kappa < 0$ olduğunu varsayın. @thm:whop-krein gereğince $W_\sigma v = 0$ olan bir $v \ne 0$ fonksiyonu vardır ve $v = W_{1/\sigma_+} e^{-x}$, $X_p$'dedir. Demek ki $P_T v \to v$ ve $A_T P_T v = P_T W_\sigma P_T v \to W_\sigma v = 0$'dır. Ama $T \ge T_0$ için $\lVert P_T v \rVert_p \le M \lVert A_T P_T v \rVert_p$'dir. Limitte $\lVert v \rVert_p \le 0$ olur, bu bir çelişkidir.

$\kappa > 0$ olduğunu varsayın. $\tilde\sigma(\omega) = \sigma(-\omega)$ ve $\tilde A_T = P_T W_{\tilde\sigma} P_T$ olsun ve $q$ eşlenik üs olsun. $w \in L^q(0, T)$ için $\lVert w \rVert_q$ normu, $\lVert h \rVert_p \le 1$ olan bütün $h \in L^p(0, T)$'ler üzerinden $\big| \int w h \, dx \big|$'in supremumudur. $\lVert u \rVert_p \le M$ ile $h = A_T u$ yazarız. @eq:whop-transpose gereğince $\int w \, (A_T u) \, dx = \int (\tilde A_T w) \, u \, dx$'tir, dolayısıyla $\lVert w \rVert_q \le M \lVert \tilde A_T w \rVert_q$'dur. $\tilde\sigma$'nın dolanım sayısı $-\kappa < 0$'dır ve birinci durum, $\tilde\sigma$ ve $q$ ile, bir çelişki verir.
:::

Demek ki kesilmiş bir denkleme güvenmeden önce $\kappa$ bilinmelidir. $\kappa \ne 0$ ise sembol $t^\kappa$'ya bölünebilir ve @eq:whop-three-factors içindeki tersinir çarpanlarla çalışılabilir. Teorem öteki yönde de okunabilir. Bir problemin uzun bir $(0, T)$ aralığı varsa ve $\kappa = 0$ ise çözümü 0 kenarının yakınında yarı doğru üzerindeki çözüme yakındır ve onu çarpanlar verir. Gohberg ve Feldman evrişim denklemleri için bu yöntem üzerine bir kitap yazdı [@gohbergfeldman1974].

::: check chk:whop-finite-section
1. @ex:whop-cut içinde, büyük $T$ için $u(x) - u_T(x)$'in $x = 0$'daki büyüklüğü nedir? Azalma hızını $\sigma$'nın sıfırlarıyla karşılaştırın.
2. $(-\infty, 0)$ üzerinde $k = 0$ olsun. $u_T$ ile yarı doğru üzerindeki $u$ çözümü arasındaki ilişki nedir? Bu, her $\kappa \ge 0$ için doğru mudur?
3. $P_T W_{\sigma_+} W_{\sigma_-} P_T$'nin $(P_T W_{\sigma_+} P_T)(P_T W_{\sigma_-} P_T)$ olduğunu gösterin ve $P_T W_{\sigma_-} W_{\sigma_+} P_T$'nin, kesilmiş operatörlerin çarpımı olmadığı bir $\sigma$ bulun.
:::
