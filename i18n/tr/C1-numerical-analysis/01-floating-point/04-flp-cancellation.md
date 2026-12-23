---
title: Sadeleşme
source: content/C1-numerical-analysis/01-floating-point/04-flp-cancellation.md
source_hash: "a1616cb7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$0 < x < 1$ için $f(x) = (1 - \cos x)/x^2$ fonksiyonu $1/2 - x^2/24$ ile $1/2$ arasında kalır. Çift duyarlıkta $x = 1.2 \cdot 10^{-8}$ noktasında gerçek $\cos x = 1 - 7.2 \cdot 10^{-17}$ değeri $1 - 2^{-53}$'e yuvarlanır ve $2^{-53}/x^2$ işlemi $0.77098821\ldots$ verir. Sonucun hiçbir basamağı doğru değildir. $x = 10^{-8}$ noktasında cevap $0$'dır. Her işlemin bağıl hatası en çok $u$ idi. Zarar tek bir çıkarmadan geldi.

## Hata taşıyan sayıları çıkarmak

$x \ne y$ gerçek sayılarının yaklaşık değerleri $\hat{x} = x(1 + \delta_1)$ ve $\hat{y} = y(1 + \delta_2)$ olsun. Burada $\lvert \delta_1 \rvert, \lvert \delta_2 \rvert \le \varepsilon$ olsun. Bu değerler yuvarlamadan ya da önceki hesaplardan gelebilir. $\hat{x} - \hat{y}$ farkı, $\hat{x}$ ve $\hat{y}$ birbirine yakın olduğunda @lem:flp-sterbenz ile vaat edildiği gibi kesin olarak hesaplansa bile, bağıl hatası şudur:
$$ \frac{\lvert (\hat{x} - \hat{y}) - (x - y) \rvert}{\lvert x - y \rvert} = \frac{\lvert x \delta_1 - y \delta_2 \rvert}{\lvert x - y \rvert} \le \varepsilon \, \frac{\lvert x \rvert + \lvert y \rvert}{\lvert x - y \rvert} . $$ {#eq:flp-cancel}
$(\lvert x \rvert + \lvert y \rvert)/\lvert x - y \rvert$ çarpanı, $x$ ve $y$ birbirine yakın olduğunda büyüktür. Çıkarma hiçbir hata yaratmaz ama $\hat{x}$ ve $\hat{y}$'nin mutlak hatalarını korurken sonuç küçülür.

::: definition def:flp-cancellation (Yıkıcı sadeleşme)
Aynı işaretli iki yaklaşık sayının, yani $\hat{x}$ ve $\hat{y}$'nin, $\lvert x - y \rvert \ll \lvert x \rvert + \lvert y \rvert$ olacak biçimde çıkarılması, $\hat{x}$ ve $\hat{y}$'nin hataları $x - y$ ile karşılaştırıldığında büyükse **yıkıcı sadeleşme** (catastrophic cancellation) olur. O zaman $\hat{x}$ ve $\hat{y}$'nin baştaki basamakları aynıdır ve birbirini götürür. Geriye kalan basamaklar çoğunlukla eski hatalardır.
:::

::: lean def:flp-cancellation
:::

Örnekte $\operatorname{fl}(\cos x)$ değerinin hatası $3.9 \cdot 10^{-17}$ ve $1 - \cos x \approx 7.2 \cdot 10^{-17}$ olduğundan @eq:flp-cancel, 1'e yakın bir bağıl hataya izin verir.

Bir karşı örnek: $x$ ve $y$ hatasız olarak $F$'nin sayılarıysa $\varepsilon = 0$ olur ve @lem:flp-sterbenz gereğince, biri diğerinin en çok iki katıysa farkları kesindir. Bu zararsız sadeleşme hiçbir şey kaybettirmez. Ama $1.000001 - 1$ işlemi yaklaşık onuncu basamakta yanlıştır, çünkü $1.000001$ girdisi okunurken yuvarlanmıştı.

## Formülü yeniden yazmak

Sadeleşme fonksiyonun değil, formülün bir özelliğidir. $1 - \cos x = 2 \sin^2(x/2)$ özdeşliği şunu verir:
$$ \frac{1 - \cos x}{x^2} = \frac{2 \sin^2 (x/2)}{x^2} , $$ {#eq:flp-cos-stable}
Sağ tarafta yalnızca çarpma ve bölme vardır. @fig:flp-cancellation içindeki resim iki formülü karşılaştırır.

::: figure fig:flp-cancellation {fig=c1-flp-cancellation width=0.9}
Çift duyarlıkta $(1 - \cos x)/x^2$ (noktalar) ve $2 \sin^2(x/2)/x^2$ (vurgulu) için hesaplanan değer. $x$ değerleri $10^{-8.3}$ ile $10^{-0.5}$ arasından alınmış 400 değerdir ve 10'un kuvvetleri ölçeği kullanılmıştır. İkinci formülün bağıl hatası her yerde $8u$'nun altındadır. Birinci formül $x = 10^{-4}$ noktasında basamaklarının yaklaşık yarısını kaybeder, $x = 1.2 \cdot 10^{-8}$ noktasında $0.77$ verir ve $\cos x$'in $1$'e yuvarlandığı yaklaşık $10^{-8}$'in altında $0$ verir.
:::

Standart üç yeniden yazım daha vardır. Büyük $x$ için $\sqrt{x + 1} - \sqrt{x} = 1/(\sqrt{x + 1} + \sqrt{x})$ eşitliği geçerlidir. Küçük $x$ için Go, $e^{x} - 1$ değerini `math.Expm1(x)` ile, $\log(1 + x)$ değerini `math.Log1p(x)` ile tam bağıl doğrulukta hesaplar. $1 + x$ cinsinden hiçbir formül bunu yapamaz, çünkü $x$'in $1 + x$ içinde dışarıda kalan basamakları $\log$ çağrılmadan önce kaybolur.

## Kök formülü

$b^2 > 4ac$ olduğunda $ax^2 + bx + c$ polinomunun kökleri $(-b \pm \sqrt{b^2 - 4ac})/(2a)$'dır. $b^2 \gg 4\lvert ac \rvert$ olduğunda işaretlerden biri birbirine çok yakın iki sayıyı çıkarır: karekökün hatası $u \lvert b \rvert$'ye yakındır ve küçük kök yaklaşık $\lvert c/b \rvert$ olduğundan bağıl hatası yaklaşık $u b^2 / \lvert ac \rvert$ olabilir.

$x^2 + 10^{8} x + 1$ için küçük kök 17 basamakla $-1.0000000000000001 \cdot 10^{-8}$'dir. Okul formülü $-7.450580596923828 \cdot 10^{-9}$ verir ve $\%25$ yanlıştır. Çare $b$'nin işaretini kullanır:
$$ q = -\frac{b + \operatorname{sign}(b) \sqrt{b^2 - 4ac}}{2} $$ {#eq:flp-q}
Bu formül aynı işaretli iki sayıyı toplar. Kökler $x_1 = q/a$ ve $x_2 = c/q$'dur, çünkü $x_1 x_2 = c/a$.

```go file=examples/C1/floating/cancel.go region=quadratic
d := math.Sqrt(b*b - 4*a*c)
q := -(b + math.Copysign(d, b)) / 2 // b and sign(b) d have one sign
if q == 0 {                         // b = 0 and c = 0: a double root 0
    return 0, 0
}
return q / a, c / q // x1 x2 = c/a gives the second root
```

::: proposition prop:flp-quadratic-stable (Kararlı kök formülü)
$a$, $b \ne 0$ ve $c$, $b^2 > 4ac$ koşulunu sağlayan, $F$'nin sayıları olsun. Hesaplanan diskriminant $d(1 + \epsilon)$ olsun. Burada $d = b^2 - 4ac$ ve $\lvert \epsilon \rvert \le \epsilon_d < 1$'dir. Standart model altında @eq:flp-q ile hesaplanan kökler şunu sağlar:
$$ \hat{x}_i = x_i (1 + \rho_i) , \qquad \lvert \rho_i \rvert \le \frac{\epsilon_d}{2} + 3u + O(u^2 + \epsilon_d^2) , \quad i = 1, 2 . $$
:::

::: proof
Hesaplanan karekök $\sqrt{d (1 + \epsilon)} \, (1 + \delta_1) = \sqrt{d} \, (1 + \eta)$ biçimindedir. Burada $\sqrt{1 + \epsilon} = 1 + \epsilon/2 + O(\epsilon^2)$ olduğundan $\lvert \eta \rvert \le \epsilon_d/2 + u + O(u^2 + \epsilon_d^2)$'dir. $b$ ve $\operatorname{sign}(b) \sqrt{d}$ sayıları aynı işaretlidir, bu yüzden @eq:flp-q içindeki toplamın büyüklüğü $\lvert b \rvert + \sqrt{d}$'dir ve hesaplanan toplam, işareti farkıyla, şudur:
$$ \bigl( \lvert b \rvert + \sqrt{d} (1 + \eta) \bigr)(1 + \delta_2) = \bigl( \lvert b \rvert + \sqrt{d} \bigr) \Bigl( 1 + \frac{\sqrt{d}}{\lvert b \rvert + \sqrt{d}} \, \eta \Bigr) (1 + \delta_2) $$
Kesir en çok 1'dir. 2'ye bölme kesindir, bu yüzden $\hat{q} = q(1 + \rho)$ olur ve $\lvert \rho \rvert \le \epsilon_d/2 + 2u + O(u^2 + \epsilon_d^2)$'dir. Sonra $\hat{x}_1 = (q/a)(1 + \rho)(1 + \delta_3)$ ve $\hat{x}_2 = (c/q)(1 + \delta_4)/(1 + \rho)$ olur. İki bağıl hata da birinci mertebeye kadar en çok $\epsilon_d/2 + 3u$'dur.
:::

::: lean prop:flp-quadratic-stable
:::

$ac \le 0$ olduğunda diskriminant iki negatif olmayan terimi toplar ve $\epsilon_d \le 2u + u^2$ olur. $0 < 4ac \le b^2/2$ olduğunda @eq:flp-cancel birinci mertebeye kadar $\epsilon_d \le 4u$ verir. Böylece köklerin bağıl hataları en çok yaklaşık $5u$'dur. Diskriminant yalnızca $b^2 \approx 4ac$ olduğunda sadeleşir. Bu durumda kökler çift katlı bir köke yakındır ve her yöntem basamak kaybeder (@sec:flp-conditioning). @fig:flp-quadratic içindeki resim, $x^2 + bx + 1$ için iki formülü gösterir.

::: figure fig:flp-quadratic {fig=c1-flp-quadratic width=0.9}
Çift duyarlıkta $x^2 + bx + 1$ polinomunun küçük kökünün bağıl hatası. $b$, $10$ ile $10^{9}$ arasındadır ve iki eksen de 10'un kuvvetleriyle çizilmiştir. Okul formülünün (noktalar) hatası $b^2 u$ gibi büyür (kesikli doğru) ve $b = 10^{8}$ civarında 1'e ulaşır. Kararlı formül @eq:flp-q (vurgulu) $2u$'nun altında kalır. $10^{-17}$'nin altındaki hatalar $10^{-17}$ düzeyinde çizilmiştir.
:::

Go örneği, $b = 10^{8}$ için okul formülünün ve kararlı formülün küçük kökünü yazdırır:

```text
-7.450580596923828e-09 -1e-08
```

## Varyans

Sadeleşme zararsız görünen formüllerde de saklanır. Ortalaması $m$ olan $x_1, \dots, x_n$ verisinin örneklem varyansı şudur:
$$ s^2 = \frac{1}{n - 1} \sum_{i = 1}^{n} (x_i - m)^2 = \frac{1}{n - 1} \Bigl( \sum_{i = 1}^{n} x_i^2 - n m^2 \Bigr) . $$ {#eq:flp-variance}
İkinci biçim veriden tek geçiş ister ama iki büyük sayıyı çıkarır:

```go file=examples/C1/floating/cancel.go region=variance-one-pass
s, q := 0.0, 0.0 // the sums of x_i and of x_i^2
for _, xi := range x {
    s += xi
    q += float64(xi * xi)
}
n := float64(len(x))
m := s / n
return (q - float64(n*m*m)) / (n - 1) // two large numbers, nearly equal
```

İki geçişli biçim önce ortalamayı çıkarır ve küçük farkların karelerini küçük hatalarla toplar.

```go file=examples/C1/floating/cancel.go region=variance-two-pass
n := float64(len(x))
m := SumRecursive(x) / n
q := 0.0
for _, xi := range x {
    d := xi - m // small numbers, computed with a small error
    q += float64(d * d)
}
return q / (n - 1)
```

$c + 4$, $c + 7$, $c + 13$, $c + 16$ verisi için varyans $30$'dur. Go programı $c = 10^{8}$ ve $c = 10^{9}$ için tek geçişli ve iki geçişli değerleri yazdırır:

```text
29.333333333333332 30
-170.66666666666666 30
```

$c = 10^{9}$ için kareler toplamı $4 \cdot 10^{18}$'e yakındır. Orada boşluk $512$'dir ve geriye kalması gereken $90$ farkından büyüktür. Tek geçişli formül, iyi bir problem için kötü bir algoritmadır.

::: pitfall pit:flp-hidden-cancel
Yalnızca eksi işaretine bakmayın. Farklı işaretli terimlerin toplamı da sadeleşir; $x = 20$ için $e^{-x} = \sum_k (-x)^k / k!$ serisi buna örnektir. Terimleri $4.3 \cdot 10^{7}$'ye ulaşır, bu yüzden toplam $10^{-8}$'e yakın hatalar taşır, oysa $e^{-20} \approx 2.1 \cdot 10^{-9}$'dur. Bunun yerine $1/e^{20}$ değerini hesaplayın.
:::

::: check chk:flp-cancellation
1. Büyük $x > 0$ için $\sqrt{x^2 + 1} - x$ ifadesini sadeleşme olmayacak biçimde yeniden yazın.
2. $x = 1$ ve $y = \cos 10^{-4}$ için @eq:flp-cancel içindeki $(\lvert x \rvert + \lvert y \rvert)/\lvert x - y \rvert$ çarpanını bulun.
3. $b$'nin hangi işareti için okul formülü $(-b + \sqrt{b^2 - 4ac})/(2a)$ kökünü kaybeder?
:::
