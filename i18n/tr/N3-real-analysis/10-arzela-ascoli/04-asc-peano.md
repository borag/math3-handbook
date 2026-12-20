---
title: Peano varlık teoremi
source: content/N3-real-analysis/10-arzela-ascoli/04-asc-peano.md
source_hash: "690f194a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Picard ve Lindelöf teoremi (@thm:cmap-picard-local), $f$ fonksiyonu $y$ değişkeninde bir Lipschitz koşulunu sağladığında $y' = f(t, y)$ denklemini çözer. Bu koşul olmasa da $f$ sürekli olduğunda bir çözüm vardır. Teklik bozulabilir, bu yüzden hiçbir büzülme dönüşümü çözümü bulamaz. İspat bunun yerine adımları gittikçe küçülen Euler çokgenlerini alır ve yakınsak bir alt dizi çıkarmak için Arzelà ve Ascoli teoremini kullanır.

Tek bir gerçek denklemle çalışırız. $\alpha, r > 0$ olsun ve $f$ fonksiyonu şu dikdörtgen üzerinde sürekli olsun:
$$ R = [a, a + \alpha] \times [y_0 - r, y_0 + r] . $$ {#eq:asc-rectangle}
$M > 0$, $R$ üzerinde $|f| \le M$ olacak şekilde bir sayı olsun. @thm:cmap-picard-local içindeki gibi $h = \min(\alpha, r/M)$ ve $J = [a, a + h]$ olsun.

## Euler çokgenleri

$m \ge 1$ için $\tau = h/m$ ve $i = 0, \dots, m$ için $t_i = a + i\tau$ olsun. @def:euler-method tanımındaki $\varphi_m$ Euler çokgeninin $t_i$ düğümlerindeki değerleri şunlardır:
$$ y_{i+1} = y_i + \tau f(t_i, y_i) \qquad (i = 0, \dots, m - 1) $$ {#eq:asc-euler-step}
Çokgen düğümler arasında doğrusaldır.

::: lemma lem:asc-euler-polygons (Euler çokgenleri dikdörtgenin içinde kalır)
Her $\varphi_m$ çokgeni $J$ üzerinde tanımlıdır, $|\varphi_m(t) - y_0| \le M(t - a) \le r$ koşulunu sağlar ve eğimleri en çok $M$'dir:
$$ |\varphi_m(t) - \varphi_m(t')| \le M |t - t'| \qquad (t, t' \in J) . $$ {#eq:asc-euler-lipschitz}
$t_i \le s < t_{i+1}$ için $g_m(s) = f(t_i, y_i)$ ve $g_m(t_m) = f(t_{m-1}, y_{m-1})$ olsun. O zaman
$$ \varphi_m(t) = y_0 + \int_a^t g_m(s) \, ds \qquad (t \in J) . $$ {#eq:asc-euler-integral}
:::

::: proof
$i$ üzerinden tümevarımla $|y_i - y_0| \le M(t_i - a)$ olduğunu gösteririz. Bu $i = 0$ için doğrudur. $i < m$ için doğruysa $|y_i - y_0| \le Mh \le r$ olur, yani $(t_i, y_i) \in R$ ve $|f(t_i, y_i)| \le M$ olur. O zaman @eq:asc-euler-step, $|y_{i+1} - y_0| \le M(t_i - a) + M\tau = M(t_{i+1} - a)$ verir. Böylece her doğru parçasının eğimi $f(t_i, y_i)$ olur ve mutlak değeri en çok $M$'dir. Bu, @eq:asc-euler-lipschitz eşitsizliğini ve $|\varphi_m(t) - y_0| \le M(t - a)$ sınırını verir. $g_m$ fonksiyonu, her doğru parçası üzerinde $\varphi_m$'nin eğimidir. Bu da @eq:asc-euler-integral eşitliğini verir.
:::

@fig:asc-euler-polygons, bir denklem için dört Euler çokgenini gösteriyor. Adım küçüldükçe çokgenler çözüme yaklaşır ve hepsinin eğimleri en çok $\tfrac54$'tür.

::: figure fig:asc-euler-polygons {fig=n3-asc-euler-polygons width=0.62}
$[0, 3]$ üzerinde $y' = t - y^2$, $y(0) = 1$ denkleminin $m = 2, 4, 8$ ve $16$ adımlı Euler çokgenleri ve siyah çizilmiş çözüm. Çokgenler $1.375$, $1.559$, $1.639$ ve $1.636$ değerlerinde biter, çözüm $1.633$ değerinde biter. Hepsinin eğimleri en çok $\tfrac54$'tür, bu yüzden eş sürekli bir aile oluştururlar.
:::

## Teorem

::: theorem thm:asc-peano (Peano varlık teoremi)
$f$ fonksiyonu @eq:asc-rectangle içindeki $R$ dikdörtgeni üzerinde sürekli olsun ve $R$ üzerinde $|f| \le M$ olsun. O zaman $y' = f(t, y)$, $y(a) = y_0$ problemi, $h = \min(\alpha, r/M)$ olmak üzere $J = [a, a + h]$ üzerinde $y \colon J \to [y_0 - r, y_0 + r]$ biçiminde bir çözümü vardır. $\varphi_m$ Euler çokgenlerinin bir alt dizisi, $J$ üzerinde böyle bir çözüme düzgün yakınsar.
:::

::: proof
@lem:asc-euler-polygons gereğince çokgenler $|\varphi_m| \le |y_0| + r$ koşulunu sağlar ve eğimleri en çok $M$'dir. Yani $C(J)$ içinde sınırlı ve eş sürekli bir küme oluştururlar (@prop:asc-lipschitz-family). @thm:asc-arzela-ascoli gereğince bir $\varphi_{m_k}$ alt dizisi, $J$ üzerinde bir $\varphi \in C(J)$ fonksiyonuna düzgün yakınsar. Her $\varphi_m$'nin değerleri $[y_0 - r, y_0 + r]$ içinde olduğundan $\varphi$'nin değerleri de bu aralıktadır.

$J$ üzerinde $g_{m_k}(s) \to f(s, \varphi(s))$ yakınsamasının düzgün olduğunu gösteririz. $f$ fonksiyonu kompakt $R$ kümesi üzerinde düzgün süreklidir (@thm:mcont-heine-cantor). $\varepsilon > 0$ olsun ve $|s - s'| < \eta$ ile $|y - y'| < \eta$ olduğunda $|f(s, y) - f(s', y')| < \varepsilon$ olacak şekilde bir $\eta > 0$ alın. $s \in J$ olsun ve $t_i$, $g_m(s) = f(t_i, y_i)$ olacak şekilde $\varphi_m$'nin düğümü olsun. O zaman $|s - t_i| \le h/m$ olur ve @eq:asc-euler-lipschitz gereğince
$$ |y_i - \varphi(s)| \le |\varphi_m(t_i) - \varphi_m(s)| + |\varphi_m(s) - \varphi(s)| \le \frac{Mh}{m} + \lVert \varphi_m - \varphi \rVert_\infty . $$
$m = m_k$ için ve $k$ yeterince büyükken iki sınır da tüm $s$ değerleri için aynı anda $\eta$'dan küçüktür. O zaman tüm $s \in J$ için $|g_{m_k}(s) - f(s, \varphi(s))| < \varepsilon$ olur.

$t \in J$ sabit olsun ve @eq:asc-euler-integral içinde $m = m_k$ alıp $k \to \infty$ yapın. Sol taraf $\varphi(t)$'ye yakınsar. Sağ tarafta integraller $\int_a^t f(s, \varphi(s)) \, ds$ değerinden en çok $h \sup_{s \in J} |g_{m_k}(s) - f(s, \varphi(s))|$ kadar farklıdır ve bu sayı $0$'a yakınsar. Yani
$$ \varphi(t) = y_0 + \int_a^t f(s, \varphi(s)) \, ds \qquad (t \in J) . $$
İntegrand süreklidir, dolayısıyla @lem:ode-integral-equation gereğince $\varphi$ problemi çözer.
:::

İspat, alt dizi için ne bir formül ne de bir hız verir. Çözüm tek olduğunda alt diziye gerek yoktur.

::: corollary cor:asc-euler-convergence (Euler yöntemi yakınsar)
@thm:asc-peano içindeki problemin $J$ üzerinde, değerleri $[y_0 - r, y_0 + r]$ içinde olan tek bir $y$ çözümü varsa, $\varphi_m$ dizisinin tamamı $J$ üzerinde $y$'ye düzgün yakınsar.
:::

::: proof
Öyle olmadığını varsayalım. O zaman bir $\varepsilon > 0$ ve tüm $k$ için $\lVert \varphi_{m_k} - y \rVert_\infty \ge \varepsilon$ olacak şekilde $m_1 < m_2 < \cdots$ indisleri vardır. @thm:asc-peano ispatı, $\varphi_{m_k}$ çokgenlerine uygulandığında, değerleri $[y_0 - r, y_0 + r]$ içinde olan bir çözüme düzgün yakınsayan bir alt dizi daha verir. Bu çözüm $y$'dir ve bu, $m_k$ seçimiyle çelişir.
:::

@prop:euler-method-error önermesinden farklı olarak, bu sonuç bir Lipschitz koşulu gerektirmez. Bir hız da vermez.

## Birçok çözüm

::: example ex:asc-sqrt-solutions (y' = sqrt |y| denklemi)
$f(t, y) = \sqrt{|y|}$ fonksiyonu $\mathbb{R}^2$ üzerinde süreklidir, bu yüzden @thm:asc-peano her başlangıç değerine uygulanır. $y = 0$ yakınında Lipschitz koşulu yoktur, çünkü $\sqrt{y}/y = 1/\sqrt{y}$ sınırsızdır. $c_1 \le 0 \le c_2$ için
$$ y(t) = \begin{cases} -\tfrac14 (t - c_1)^2 , & t \le c_1 , \\ 0 , & c_1 \le t \le c_2 , \\ \tfrac14 (t - c_2)^2 , & t \ge c_2 \end{cases} $$ {#eq:asc-sqrt-solutions}
fonksiyonu $y(0) = 0$ ile $y' = \sqrt{|y|}$ denklemini çözer. $t \ge c_2$ için $y' = \tfrac12 (t - c_2) = \sqrt{y}$ olur. $t \le c_1$ için $y' = -\tfrac12 (t - c_1) = \sqrt{-y}$ olur. Birleşim noktalarında iki parçanın da değeri $0$ ve türevi $0$'dır. Yani problemin, @ex:ode-non-unique örneğinde olduğu gibi sonsuz sayıda çözümü vardır. @exr:asc-sqrt-solutions alıştırması başka çözüm olmadığını gösterir.
:::

@fig:asc-peano-solutions bu çözümleri ve $0$ yakınındaki başlangıç değerlerinden çıkan Euler çokgenlerini gösteriyor. $y(0) = 0$ başlangıcından her Euler çokgeni $0$'dır, bu yüzden çokgenler $y = 0$ çözümüne yakınsar. $y(0) = 10^{-k}$ başlangıcından çözüm tektir ve çokgenler bir gecikmeden sonra yükselir.

::: figure fig:asc-peano-solutions {fig=n3-asc-peano-solutions width=1}
$y' = \sqrt{|y|}$, $y(0) = 0$ problemi. (a) $c_1 \in \{ 0, -1, -2 \}$ ve $c_2 \in \{ 0, 1, 2 \}$ için @eq:asc-sqrt-solutions ile verilen çözümler. $c_1 = -1$ ve $c_2 = 2$ olan çözüm renkli çizilmiştir. (b) $k = 2, 4, 8, 16$ için $y(0) = 10^{-k}$ başlangıcından ve $y(0) = 0$ başlangıcından, $\tfrac1{16}$ adımıyla çizilen Euler çokgenleri. $t^2/4$ kesikli çizgiyle gösterilmiştir. $0$ başlangıcından çokgen eksen üzerinde kalır. $10^{-k}$ başlangıcından birkaç adımdan sonra yükselir.
:::

## Bir program

İspat bir program önerir. Program adımı tekrar tekrar yarıya böler, @lem:asc-euler-polygons içindeki sınırları kontrol eder ve ardışık çokgenler arasındaki uzaklığı bildirir.

::: algorithm alg:asc-euler-polygon (Adımı yarıya bölünen Euler çokgenleri)
1. girdi: $f$, $b - a \le r/M$ olan $[a, b]$ aralığı, $y_0$ değeri, $r$ ve $M$ sınırları, ilk adım sayısı $m_0$ ve düzey sayısı
2. düzey sayısına kadar $l = 0, 1, 2, \dots$ için:
3. | $m = 2^l m_0$ olsun ve $\tau = (b - a)/m$ ile @eq:asc-euler-step kullanarak $\varphi_m$ Euler çokgenini hesaplayın
4. | bir $y_i$ değeri için $|y_i - y_0| > r$ ise ya da bir eğim $M$'yi aşıyorsa bir hatayla durun
5. | $l > 0$ ise iki çokgenin düğümlerindeki en büyük fark olarak $\lVert \varphi_m - \varphi_{m/2} \rVert_\infty$ değerini hesaplayın
6. uç değerleri, en büyük eğimleri ve uzaklıkları döndürün
:::

İki çokgenin farkı, ikisinin de düğümleri arasında doğrusaldır, bu yüzden 5. adım yalnızca düğümlere ihtiyaç duyar. Euler adımı, @eq:asc-euler-step eşitliğinin döngüsüdür; program $\tau$ adımına `h` adını verir.

```go file=examples/N3/peano/peano.go region=step
for i := 0; i < m; i++ {
    p.T[i+1] = a + float64(i+1)*h
    p.Y[i+1] = p.Y[i] + h*f(p.T[i], p.Y[i])
}
```

Her düzey kutuyu ve eğimleri kontrol eder, bir önceki düzeyin çokgenine olan farkı ölçer.

```go file=examples/N3/peano/peano.go region=refine
p := Euler(f, a, b, y0, m)
for _, y := range p.Y {
    if math.Abs(y-y0) > r {
        return rep, ErrBox
    }
}
slope := p.MaxSlope()
if slope > bound {
    return rep, ErrSlope
}
gap := 0.0
if l > 0 {
    gap = Dist(p, prev)
}
```

$[0, 2]$ üzerinde $y(0) = 10^{-4}$ ile $y' = \sqrt{|y|}$ için $10$ adımlı çokgen $0.649$ değerinde, $160$ adımlı çokgen $0.991$ değerinde ve $20\,480$ adımlı çokgen $1.0199$ değerinde biter. $(\tfrac{t}{2} + 10^{-2})^2$ çözümü $1.0201$ değerinde biter. $\sqrt{|y|}$ eğimi $y = 0$ yakınında hızlı değiştiği için yakınsama yavaştır. @exr:asc-euler-compute bu türden daha fazla çalıştırma ister.

::: pitfall
@thm:asc-peano, bazı sonsuz boyutlu Banach uzaylarındaki denklemler için geçersizdir. $c_0$ içinde $f(x)_n = \sqrt{|x_n|} + \frac{1}{n + 1}$ olsun. $|\sqrt{|u|} - \sqrt{|v|}| \le \sqrt{|u - v|}$ olduğundan bu $c_0 \to c_0$ dönüşümü süreklidir. $x \colon [0, h] \to c_0$ fonksiyonunun $x' = f(x)$, $x(0) = 0$ problemini çözdüğünü varsayın. Her koordinat $x_n' = \sqrt{|x_n|} + \frac{1}{n + 1} > 0$ koşulunu sağlar, yani $t > 0$ için $x_n(t) > 0$ olur. Orada $(2\sqrt{x_n})' = x_n'/\sqrt{x_n} \ge 1$ olur ve bu her $n$ için $x_n(t) \ge t^2/4$ verir. Bu, $x(t) \in c_0$ olmasıyla çelişir. @thm:asc-peano ispatı bozulur, çünkü $c_0$ içindeki sınırlı bir küme göreli kompakt olmak zorunda değildir.
:::

::: check chk:asc-peano
1. $\alpha = r = 1$ olan dikdörtgen üzerinde $y' = 1 + y^2$, $y(0) = 0$ için $M$ ve $h$ değerlerini bulun.
2. $[0, 2]$ üzerinde $y' = \sqrt{|y|}$, $y(0) = 1$ için $m = 2$ adımlı Euler çokgenini hesaplayın.
3. $y(0) = 0$ başlangıcından çıkan Euler çokgenleri, $y' = \sqrt{|y|}$ denkleminin $t^2/4$ çözümünü neden bulamaz?
:::
