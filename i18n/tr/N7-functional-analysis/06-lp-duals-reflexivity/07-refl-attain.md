---
title: "Normuna ulaşılan fonksiyoneller"
source: content/N7-functional-analysis/06-lp-duals-reflexivity/07-refl-attain.md
source_hash: "803b8810"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$1 < p < \infty$ iken $L^p$'nin birim yuvarı üzerinde her sınırlı fonksiyonelin, @prop:refl-holder-norm önermesinin normlayan fonksiyonunda bir maksimumu vardır. Bu kısım, aynısının her refleksif uzayda geçerli olduğunu gösterir. $c_0$, $\ell^1$ ve $C[0, 1]$ içinde bu bozulur, onunla birlikte en yakın noktaların varlığı da bozulur.

## Refleksif uzaylar

::: proposition prop:refl-attain (Normlara ulaşılır)
$X$ refleksif bir uzay ve $\varphi \in X^*$ olsun. O zaman $\lVert x \rVert \le 1$ ve $\varphi(x) = \lVert \varphi \rVert$ olan bir $x \in X$ vardır.
:::

::: proof
$\varphi = 0$ ise $x = 0$ alın. Değilse, @thm:hahn-norming teoreminin 2. maddesini $X^*$ normlu uzayında $\varphi$ vektörüne uygulayın. Bu, $\lVert \Phi \rVert = 1$ ve $\Phi(\varphi) = \lVert \varphi \rVert$ olan bir $\Phi \in X^{**}$ verir. $X$ refleksif olduğundan bir $x \in X$ için $\Phi = J x$ olur ve @prop:hahn-bidual-isometry gereğince $\lVert x \rVert = \lVert \Phi \rVert = 1$'dir. Demek ki $\varphi(x) = (J x)(\varphi) = \Phi(\varphi) = \lVert \varphi \rVert$ olur.
:::

::: lean prop:refl-attain
:::

James 1964'te Banach uzayları için karşıtını ispatladı [@james1964]. Bir Banach uzayı üzerindeki her sınırlı fonksiyonelin normuna birim yuvarda ulaşılıyorsa uzay refleksiftir. İspat uzundur ve bu kitap onu vermez. Yukarıda ispatlanan yön, bazı uzayların refleksif olmadığını göstermeye yeter.

$c_0$ içinde $a_k = 2^{-k}$ olsun. $\varphi_a(x) = \sum_k 2^{-k} x_k$ fonksiyonelinin normu $\lVert a \rVert_1 = 1$'dir. $x^{(n)}$'nin ilk $n$ terimi $1$, geri kalanı $0$ olsun. O zaman $\varphi_a(x^{(n)}) = 1 - 2^{-n}$ olur, dolayısıyla $1$ supremumuna yaklaşılır, ama $c_0$'ın birim yuvarındaki hiçbir $x$ için $\varphi_a(x) = 1$ değildir (@ex:bsp-no-nearest). $\ell^1$ içinde $b_k = 1 - 1/k$ olsun. $\varphi_b$ fonksiyonelinin normu $\lVert b \rVert_\infty = 1$'dir ve her $x \ne 0$ için $|\varphi_b(x)| < \lVert x \rVert_1$ olur. İki olgu da @exr:bop-dual-c0-attain alıştırmasından gelir. @prop:refl-attain gereğince bu, $c_0$ ve $\ell^1$'in refleksif olmadığını yeniden ispatlar.

$C[0, 1]$ için şunu tanımlayın:
$$ \varphi(f) = \int_0^{1/2} f(t) \, dt - \int_{1/2}^1 f(t) \, dt . $$
O zaman $|\varphi(f)| \le \int_0^1 |f| \le \lVert f \rVert_\infty$ olur. $n \ge 1$ için $h_n$, $[0, \frac12 - \frac1{2n}]$ üzerinde $1$, $[\frac12 + \frac1{2n}, 1]$ üzerinde $-1$ ve arada doğrusal olsun. O zaman $\lVert h_n \rVert_\infty = 1$ ve $\varphi(h_n) = 1 - \frac1{2n}$, dolayısıyla $\lVert \varphi \rVert = 1$ olur. $\lVert f \rVert_\infty \le 1$ ve $\varphi(f) = 1$ olduğunu varsayın. O zaman şu geçerlidir:
$$ \int_0^{1/2} (1 - f) + \int_{1/2}^1 (1 + f) = 1 - \varphi(f) = 0 , $$
ve iki integrand da süreklidir ve $\ge 0$'dır. Demek ki $[0, \frac12]$ üzerinde $f = 1$ ve $[\frac12, 1]$ üzerinde $f = -1$ olur; bu, $\frac12$'de bozulur. $\varphi$ fonksiyonelinin normuna ulaşılmaz. @fig:refl-not-attained içindeki resim iki durumu gösteriyor.

::: figure fig:refl-not-attained {fig=n7-refl-not-attained width=0.9}
Solda: $c_0$ içinde $n = 1, \dots, 8$ için, $1$ normunun altında kalan $\varphi_a(x^{(n)}) = 1 - 2^{-n}$ değerleri. Sağda: $C[0, 1]$ içinde $n = 1, 2, 4$ için $h_n$ fonksiyonları ve $[0, \frac12)$ üzerinde $1$, $[\frac12, 1]$ üzerinde $-1$ olan ve sürekli olmayan basamak fonksiyonu.
:::

## Bir çekirdekte en yakın noktalar

Normuna ulaşılmayan bir fonksiyonel, en yakın noktaları olmayan kapalı bir alt uzay verir.

::: proposition prop:refl-no-nearest (Bir çekirdeğe uzaklık)
$X$ bir normlu uzay, $\varphi \ne 0$ olmak üzere $\varphi \in X^*$ ve $\varphi(x_0) \ne 0$ olmak üzere $x_0 \in X$ olsun. O zaman şu geçerlidir:
$$ \operatorname{dist}(x_0, \ker \varphi) = \frac{|\varphi(x_0)|}{\lVert \varphi \rVert} , $$ {#eq:refl-kernel-distance}
ve ancak ve ancak $\varphi$'nin normuna birim yuvarda ulaşılıyorsa $\lVert x_0 - z \rVert = \operatorname{dist}(x_0, \ker \varphi)$ olan bir $z \in \ker \varphi$ vardır.
:::

::: proof
$z \in \ker \varphi$ için $|\varphi(x_0)| = |\varphi(x_0 - z)| \le \lVert \varphi \rVert \, \lVert x_0 - z \rVert$ olur. Demek ki uzaklık en az $|\varphi(x_0)| / \lVert \varphi \rVert$'dir. $\lVert u \rVert \le 1$ ve $\varphi(u) \ne 0$ olmak üzere $u \in X$ olsun ve $z = x_0 - \frac{\varphi(x_0)}{\varphi(u)} u$ olsun. O zaman $\varphi(z) = 0$ ve $\lVert x_0 - z \rVert \le |\varphi(x_0)| / |\varphi(u)|$ olur. $|\varphi(u)|$, $\lVert \varphi \rVert$'ye istediğimiz kadar yaklaştığından @eq:refl-kernel-distance sağlanır. $\varphi(u) = \lVert \varphi \rVert$ ise bu $z$ bir en yakın noktadır.

Tersine, $z \in \ker \varphi$ bir en yakın nokta ve $d = \lVert x_0 - z \rVert > 0$ olsun. O zaman $u = (x_0 - z)/d$ için $\lVert u \rVert = 1$ ve $|\varphi(u)| = |\varphi(x_0)| / d = \lVert \varphi \rVert$ olur. $u$ ve $-u$'nun birinde norma ulaşılır.
:::

::: lean prop:refl-no-nearest
:::

Refleksif bir uzayda her noktanın her çekirdekte bir en yakın noktası vardır. $C[0, 1]$ ve yukarıdaki $\varphi$ için $x_0(t) = 2 - 4t$ olsun. O zaman $\varphi(x_0) = 1$'dir, dolayısıyla $x_0$'ın $\ker \varphi$'ye uzaklığı $1$'dir ve $\ker \varphi$'nin hiçbir noktası $1$ uzaklığında değildir. İspat, $c_k = 1 / \varphi(h_k)$ ve $\lVert x_0 - n_k \rVert = c_k \to 1$ olmak üzere, $\ker \varphi$'nin $n_k = x_0 - c_k h_k$ noktalarını verir. @fig:refl-no-nearest içindeki resim onları gösteriyor.

::: figure fig:refl-no-nearest {fig=n7-refl-no-nearest width=0.8}
$x_0(t) = 2 - 4t$ fonksiyonu ve $k = 2, 4, 8$ için $C[0, 1]$ içinde $\ker \varphi$'nin $n_k = x_0 - c_k h_k$ noktaları. Bunların $x_0$'a uzaklıkları $\frac43$, $\frac87$ ve $\frac{16}{15}$'tir. Boyalı şerit, $x_0$'a uzaklığı en çok $1$ olan fonksiyonları içerir ve hiçbir $n_k$ bütünüyle onun içinde değildir.
:::

## $C[0, 1]$ üzerinde norma yaklaşan fonksiyonlar

$w$, $[0, 1]$ üzerinde bir basamak fonksiyonu ve $C[0, 1]$ üzerinde $\varphi_w(f) = \int_0^1 f w$ olsun. O zaman $\lVert \varphi_w \rVert \le \int_0^1 |w|$ olur. $\operatorname{sgn} w$ basamak fonksiyonu bu sınıra ulaşırdı, ama sürekli değildir. $\operatorname{sgn} w$'nin kısa aralıklar üzerindeki bir ortalaması süreklidir ve $w$'nin sıçramalarının yakını dışında $\operatorname{sgn} w$'ye yakındır.

::: algorithm alg:refl-attain ($C[0, 1]$ üzerindeki bir fonksiyonelin normuna yaklaşan fonksiyonlar)
1. girdi: $[0, 1]$ üzerinde bir $w$ basamak fonksiyonu, bir $n \ge 1$ tam sayısı ve noktaların $m$ sayısı
2. $w$'yi $[0, 1]$ dışına, uçlardaki değerleriyle genişletin
3. her $t$ için $f_n(t)$, $\operatorname{sgn} w$'nin $[t - \frac1{2n}, t + \frac1{2n}]$ üzerindeki ortalaması olsun
4. $\int_0^1 |w|$ ve $\varphi_w(f_n)$ değerlerini, ikisini de $m$ noktalı orta nokta kuralıyla hesaplayarak döndürün
:::

```go file=examples/N7/lpdual/lpdual.go region=attain
h := 1 / (2 * float64(n))
total, value := 0.0, 0.0
for j := 0; j < m; j++ {
    t := (float64(j) + 0.5) / float64(m)
    w := step(cuts, vals, t)
    total += math.Abs(w) / float64(m)
    value += sgnMean(cuts, vals, t-h, t+h) * w / float64(m)
}
return total, value
```

Her $f_n$ süreklidir, $\lVert f_n \rVert_\infty \le 1$'dir ve sıçrama olmayan her noktada $f_n \to \operatorname{sgn} w$ olur. Baskın yakınsaklık gereğince $\varphi_w(f_n) \to \int_0^1 |w|$, dolayısıyla $\lVert \varphi_w \rVert = \int_0^1 |w|$ olur. $[0, \frac12)$ üzerinde $w = 1$ ve $[\frac12, 1]$ üzerinde $w = -1$ için $f_n$ fonksiyonu yukarıdaki $h_n$'dir ve program $\int_0^1 |w| - \varphi_w(f_n) = \frac1{2n}$ farkını döndürür.

::: check chk:refl-attain
1. $\ell^2$ içinde $b = e_1 + e_2$ ve $x_0 = e_1$ olsun. $\ker \varphi_b$ içinde $x_0$'a en yakın noktayı bulun.
2. $f \mapsto \int_0^1 t f(t) \, dt$ fonksiyonelinin normuna $C[0, 1]$'in birim yuvarında ulaşılır mı?
3. Bu kısmın $\varphi$'si için, $C[0, 1]$ içinde $x_0(t) = t$'nin $\ker \varphi$'ye uzaklığını bulun. Bu uzaklığa ulaşılır mı?
:::
