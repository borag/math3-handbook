---
title: Yenilmesi zor bir koni
source: content/N20-geometric-measure-theory/12-simons-cone-bernstein/01-scon-opening.md
source_hash: "e35128a3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$k \ge 1$ bir tam sayı olsun. $\mathbb{R}^{2k+2} = \mathbb{R}^{k+1} \times \mathbb{R}^{k+1}$ uzayının noktalarını $z = (x, y)$ ikilileri olarak yazarız. $\{ \lvert x \rvert = \lvert y \rvert \}$ kümesi bir konidir. Birim küreyi, boyutu $k$ ve yarıçapı $1/\sqrt2$ olan iki kürenin çarpımı boyunca keser. @fig:scon-cone bu koninin profilini gösterir.

::: figure fig:scon-cone {fig=n20-scon-cone width=0.9}
$\lvert x \rvert = \lvert y \rvert$ konisinin profili. Çeyrek düzlemin her $(u, v)$ noktası iki kürenin çarpımını temsil eder: $\lvert x \rvert = u$ ve $\lvert y \rvert = v$. (a) Koni köşegendir. (b) $k = 1$ için $(1/\sqrt2, 1/\sqrt2)$ noktasının üzerindeki iki küre.
:::

Bu koni, bir yuvarın dışında kendisiyle çakışan bütün yüzeyler arasında en küçük alana mı sahiptir? Koninin simetrisi, ilk testi düzlemdeki eğrilere indirger. $u = \lvert x \rvert$ ve $v = \lvert y \rvert$ olsun. $\{ u > 0, v > 0 \}$ açık çeyrek düzlemindeki bir $\gamma$ eğrisine şu hiperyüzey karşılık gelir:

$$ M_\gamma = \{ (x, y) \in \mathbb{R}^{k+1} \times \mathbb{R}^{k+1} : (\lvert x \rvert, \lvert y \rvert) \in \gamma \}. $$ {#eq:scon-rotation}

::: proposition prop:scon-weight (Ağırlıklı uzunluk olarak alan) {lean="none: Mathlib has no area of a submanifold"}
$\gamma$, bir $I$ açık aralığı üzerinde $C^1$ sınıfından, değerleri açık çeyrek düzlemde olan birebir bir $t \mapsto (u(t), v(t))$ eğrisi olsun. O zaman

$$ \mathcal{H}^{2k+1}(M_\gamma) = \bigl( (k+1) \, \omega_{k+1} \bigr)^2 \int_I (uv)^k \sqrt{u'^2 + v'^2} \, dt . $$ {#eq:scon-weighted-length}
:::

::: proof
$(k+1) \omega_{k+1}$ sayısı $S^k$ birim küresinin alanıdır. $I \times S^k \times S^k$ kümesinden $M_\gamma$ üzerine giden $\Phi(t, \alpha, \beta) = (u(t) \alpha, v(t) \beta)$ dönüşümü birebirdir. Kürelerin yerel haritalarında alan formülünü (@thm:arco-area) kullanırız. $\Phi$'nin türevi, $t$ yönünü $(u' \alpha, v' \beta)$ vektörüne gönderir; bu vektörün uzunluğu $\sqrt{u'^2 + v'^2}$'dir. Türev, birinci küreye teğet olan vektörleri $u$ ile, ikinci küreye teğet olanları $v$ ile çarpar. Üç görüntü birbirine ortogonaldir, çünkü $\alpha$, $S^k$'nin $\alpha$ noktasındaki teğet vektörlerine ortogonaldir. Dolayısıyla Jacobi determinantı $u^k v^k \sqrt{u'^2 + v'^2}$'dir. İki küre üzerindeki integral sabiti verir.
:::

$\int_\gamma (uv)^k \, ds$ integraline eğrinin *maliyeti* deriz. $\lvert x \rvert \ge 1$, $\lvert y \rvert \ge 1$ için koniyle çakışan bir yüzey, $(1, 1)$ noktasından tepe noktasına ya da eksenlerden birine giden bir eğriyle verilir. Bir eksenin $(a, 0)$ noktasında ikinci küre bir noktaya büzülür, bu yüzden yüzey orada kapanır.

::: example ex:scon-diagonal (Köşegenin maliyeti ve koninin yoğunluğu)
$(1, 1)$ noktasından $0$'a giden köşegen, $0 < t < 1$ olmak üzere $t \mapsto (t, t)$ eğrisidir. Maliyeti şudur:

$$ \int_0^1 t^{2k} \sqrt2 \, dt = \frac{\sqrt2}{2k + 1} . $$ {#eq:scon-diagonal}

Bu değer $k = 1$ için $0.4714$, $k = 2$ için $0.2828$ ve $k = 3$ için $0.2020$'dir. Koninin birim yuvar içindeki parçası $0 < t < 1/\sqrt2$ aralığına karşılık gelir ve maliyeti $\frac{2^{-k}}{2k+1}$'dir. Dolayısıyla alanı $\bigl( (k+1) \omega_{k+1} \bigr)^2 \frac{2^{-k}}{2k+1}$'dir. Bunu aynı boyutlu düz diskin $\omega_{2k+1}$ alanına böleriz ve koninin tepe noktasındaki yoğunluğunu elde ederiz:

$$ \frac{\bigl( (k+1) \, \omega_{k+1} \bigr)^2}{2^k \, (2k+1) \, \omega_{2k+1}} = \frac{\pi}{2}, \quad \frac32, \quad \frac{15\pi}{32} \qquad \text{şu değerler için: } k = 1, 2, 3 . $$ {#eq:scon-density}

Ondalık olarak bunlar $1.571$, $1.500$ ve $1.473$'tür. Bir yüzeyin pürüzsüz bir noktasında yoğunluk $1$'dir, dolayısıyla tepe noktası pürüzsüz bir nokta değildir.
:::

Şimdi daha ucuz eğriler arayalım. $(1, 1)$ noktasından $(a, 0)$ noktasına giden doğru parçası, $0 < t < 1$ olmak üzere $t \mapsto (1 - (1-a) t, 1 - t)$ eğrisidir ve maliyeti $\sqrt{1 + (1-a)^2} \int_0^1 (1 - (1-a)t)^k (1-t)^k \, dt$'dir. $k = 1$ için integral $\frac12 - \frac{1-a}{6} = \frac{2+a}{6}$'dır. $a = \frac12$ alınırsa maliyet şudur:

$$ \frac{5}{12} \cdot \frac{\sqrt5}{2} = 0.4658 , $$

ve bu, $0.4714$'ten küçüktür. Demek ki $k = 1$ için $\mathbb{R}^4$ içindeki koni en küçük alana sahip değildir. Tablo, bir bilgisayarın bulduğu en ucuz eğrileri gösterir. Yöntemi Kısım 12.9 anlatır.

| $k$ | $n = 2k+2$ | köşegen | $(\frac12, 0)$ noktasına doğru parçası | bulunan en ucuz eğri | eğrinin ucu |
|---|---|---|---|---|---|
| $1$ | $4$ | $0.47140$ | $0.46585$ | $0.46268$ | $(0.636, 0)$ |
| $2$ | $6$ | $0.28284$ | $0.28883$ | $0.28281$ | $(0.314, 0)$ |
| $3$ | $8$ | $0.20203$ | $0.20863$ | $0.20203$ | $(0, 0)$ |

$k = 2$ için program, bir eksene giden ve köşegenden daha ucuz olan hiçbir doğru parçası bulmaz, ama bir eğri $0.00003$ farkla kazanır. $k = 3$ için daha ucuz bir eğri bulmaz. Bir sayı tablosu ispat değildir, çünkü $k = 2$ için fark, kaba bir hesabın hatası kadar küçüktür. Bu bizi üç soruya götürür.

- Koni hangi boyutlarda küçük bir değişiklikle yenilebilir? Bunu alanın ikinci varyasyonu yanıtlar (Kısım 12.2).
- Yalıtılmış bir tekil noktası olan *herhangi* bir koni, küçük $n$ için $\mathbb{R}^n$ içinde en küçük alana sahip olabilir mi? $n \le 7$ için yanıt hayırdır (Kısım 12.3-12.5).
- Koni $k = 3$ için yalnızca eğrilere karşı değil, bütün yüzeylere karşı da kazanır mı? Yanıt evettir (Kısım 12.6).

$8$ sayısı daha sonra farklı görünen bir soruyu da karara bağlar: $\mathbb{R}^m$ uzayının tamamında tanımlı hangi fonksiyonların grafiği en küçük alanlıdır (Kısım 12.7)?

::: check chk:scon-opening
1. Çeyrek düzlemdeki $\{ 1 \} \times (0, 1)$ doğru parçasına $\mathbb{R}^4$ uzayının hangi hiperyüzeyi karşılık gelir ve bu hiperyüzeyin alanı nedir?
2. Bir eğrinin maliyeti, eğriyi $\lambda$ ile ölçeklersek neden $\lambda^{2k+1}$ ile çarpılır?
3. $(1,1)$ noktasından $(1, 0)$ noktasına giden doğru parçasının $k = 1$ için maliyeti nedir? Bunu köşegenle karşılaştırın.
:::
