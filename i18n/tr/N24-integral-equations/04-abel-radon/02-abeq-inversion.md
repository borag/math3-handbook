---
title: "Ters çevirme"
source: content/N24-integral-equations/04-abel-radon/02-abeq-inversion.md
source_hash: "ff4e21fe"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$0 < \alpha < 1$ ve $T > 0$ olsun. *Abel denklemi* şudur:
$$ \int_0^t \frac{u(s)}{(t - s)^\alpha} \, ds = f(t) , \qquad 0 < t < T . $$ {#eq:abeq-abel}
Boncukta $\alpha = \frac12$, bilinmeyen fonksiyon $S'$ ve sağ yan $\sqrt{2g} \, T(h)$'dir. Çekirdeğin zayıf bir tekilliği vardır (@def:volt-weak) ve @sec:volt-weak kısmı böyle çekirdekleri ikinci tür denklemlerde ele aldı. Birinci tür için rezolvent serisi işe yaramaz. Çekirdeğin köşegende bir değeri de yoktur, dolayısıyla @thm:volt-first-kind uygulanamaz.

## Her mertebeden integraller

$\beta > 0$ için şöyle olsun:
$$ (J^\beta u)(t) = \frac{1}{\Gamma(\beta)} \int_0^t (t - s)^{\beta - 1} u(s) \, ds . $$ {#eq:abeq-order}
$J^\beta u$'ya $u$'nun $\beta$ mertebeli integrali deriz. Ad tam sayılardan gelir: $J^1 u$, $u$'nun 0'dan $t$'ye integralidir ve $J^n u$, böyle $n$ integral almanın sonucudur (@prop:bop-volterra-powers). @lem:volt-weak-composition gereğince $J^\beta$, $L^1(0, T)$ üzerinde sınırlı bir operatördür ve $C[0, T]$'yi kendi içine gönderir. Aynı lemma ve @eq:volt-beta-integral, bunlardan ikisinin çarpımının çekirdeğini verir ve şu geçerlidir:
$$ J^\beta J^\gamma = J^{\beta + \gamma} , \qquad \beta, \gamma > 0 . $$ {#eq:abeq-semigroup}

@fig:abeq-orders 1 sabitinin $J^\beta$'sını gösterir. Aynı integral formülü gereğince her $\gamma > -1$ için şu geçerlidir:
$$ J^\beta t^\gamma = \frac{\Gamma(\gamma + 1)}{\Gamma(\gamma + \beta + 1)} \, t^{\gamma + \beta} . $$ {#eq:abeq-power}

::: figure fig:abeq-orders {fig=n24-abeq-orders width=0.72}
$\beta = \frac14, \frac12, \frac34, 1$ için $J^\beta 1 = \frac{t^\beta}{\Gamma(\beta + 1)}$ integralleri. $\beta < 1$ için grafiğin 0'da düşey bir teğeti vardır.
:::

Abel denklemi $\Gamma(1 - \alpha) \, J^{1 - \alpha} u = f$'dir. Demek ki $1 - \alpha$ mertebeli bir integral verilmiştir. Bir kez daha, bu kez $\alpha$ mertebesiyle, integral alırız. O zaman iki mertebenin toplamı 1 olur ve sıradan bir türev $u$'yu verir.

::: theorem thm:abeq-inversion (Abel ters çevirmesi) {lean="none: Mathlib has no Abel equation"}
$0 < \alpha < 1$, $f \in L^1(0, T)$ ve $g(x) = \int_0^x f(t) \, (x - t)^{\alpha - 1} \, dt$ olsun.

1. $u \in L^1(0, T)$, hemen her $t$ için @eq:abeq-abel denklemini sağlıyorsa hemen her $x$ için $g(x) = \frac{\pi}{\sin \pi\alpha} \int_0^x u(s) \, ds$'dir. Demek ki @eq:abeq-abel denkleminin $L^1(0, T)$ içinde en çok bir çözümü vardır ve bu çözüm şudur:
$$ u(x) = \frac{\sin \pi\alpha}{\pi} \, \frac{d}{dx} \int_0^x \frac{f(t)}{(x - t)^{1 - \alpha}} \, dt . $$ {#eq:abeq-inversion}
2. Bir $u \in L^1(0, T)$ çözümü ancak ve ancak $g$, $[0, T]$ üzerinde mutlak sürekli ve $G(0) = 0$ olan bir $G$ fonksiyonuna hemen her yerde eşitse vardır. O zaman $u = \frac{\sin \pi\alpha}{\pi} \, G'$'dür.
:::

@eq:abeq-inversion ifadesinde integral, 2. maddedeki $G$ fonksiyonunun yerine durur ve türev hemen her yerde vardır.

::: proof
*Madde 1.* @eq:volt-beta-integral içinde $\beta = 1 - \alpha$ alın. $s < x$ için bu, Euler'in yansıma formülüyle (@thm:gz-reflection), şunu verir:
$$ \int_s^x \frac{dt}{(x - t)^{1 - \alpha} (t - s)^\alpha} = B(\alpha, 1 - \alpha) = \Gamma(\alpha) \Gamma(1 - \alpha) = \frac{\pi}{\sin \pi\alpha} . $$ {#eq:abeq-reflection}
Sağdaki sayı ne $s$'ye ne de $x$'e bağlıdır. $f = \Gamma(1 - \alpha) \, J^{1 - \alpha} u$'yu $g = \Gamma(\alpha) \, J^\alpha f$'de yerine koyun. @eq:abeq-semigroup gereğince hemen her yerde
$$ g = \Gamma(\alpha) \Gamma(1 - \alpha) \, J^\alpha J^{1 - \alpha} u = \frac{\pi}{\sin \pi\alpha} \, J^1 u $$
olur. İntegrallerin sırasının değiştirilmesi, mutlak değerlerle, @lem:volt-weak-composition lemmasının bir parçasıdır. $J^1 u$ fonksiyonu mutlak süreklidir, 0'da 0'dır ve türevi hemen her yerde $u$'dur (gerçek ve sanal kısım için @thm:ldiff-ftc). Bu, @eq:abeq-inversion formülüdür ve $u$'yu belirler.

*Madde 2.* Bir çözüm varsa madde 1, $G = \frac{\pi}{\sin \pi\alpha} J^1 u$ verir. Tersine, $G$, $G(0) = 0$ ile mutlak sürekli ve hemen her yerde $G = g$ olsun. O zaman $u = \frac{\sin \pi\alpha}{\pi} G'$, $L^1(0, T)$'dedir. Bu $u$'nun bir çözüm olduğunu göstermeliyiz. $f_1 = \Gamma(1 - \alpha) \, J^{1 - \alpha} u$, bu $u$ için @eq:abeq-abel denkleminin sol yanı olsun. $f$'nin yerinde $f_1$ ile madde 1, hemen her yerde şunu verir:
$$ \Gamma(\alpha) \, J^\alpha f_1 = \frac{\pi}{\sin \pi\alpha} \, J^1 u = J^1 G' = G = \Gamma(\alpha) \, J^\alpha f $$
Demek ki $J^\alpha (f_1 - f) = 0$'dır. $J^{1 - \alpha}$'yı uygulayarak $J^1 (f_1 - f) = 0$ elde edin. Sıfır fonksiyonunun türevi 0'dır, dolayısıyla hemen her yerde $f_1 = f$'dir.
:::

Formülde türev integralin dışındadır. Pürüzsüz veri için onu içeri alabiliriz. O zaman bir $f(0) \ne 0$ değeri kendine ait bir terim bırakır.

::: corollary cor:abeq-smooth-data (Pürüzsüz veri) {lean="none: Mathlib has no Abel equation"}
$f$, $[0, T]$ üzerinde mutlak sürekli olsun. O zaman @eq:abeq-abel denkleminin $L^1(0, T)$ içinde tam olarak bir çözümü vardır ve hemen her $t$ için bu çözüm şudur:
$$ u(t) = \frac{\sin \pi\alpha}{\pi} \bigg( \frac{f(0)}{t^{1 - \alpha}} + \int_0^t \frac{f'(s)}{(t - s)^{1 - \alpha}} \, ds \bigg) . $$ {#eq:abeq-smooth-data}
$f \in C^1[0, T]$ ve $f(0) = 0$ ise çözüm $[0, T]$ üzerinde süreklidir ve $u(0) = 0$'dır.
:::

::: proof
$f = f(0) + J^1 f'$'dür. @eq:abeq-power gereğince $J^\alpha 1 = \frac{t^\alpha}{\Gamma(\alpha + 1)}$'dir ve bu, $J^1 \frac{t^{\alpha - 1}}{\Gamma(\alpha)}$'dır. Demek ki şu geçerlidir:
$$ g = \Gamma(\alpha) \, J^\alpha f = J^1 \big( f(0) \, t^{\alpha - 1} + \Gamma(\alpha) \, J^\alpha f' \big) . $$
Parantezin içindeki fonksiyon $L^1(0, T)$'dedir. Demek ki $g$, $g(0) = 0$ ile mutlak süreklidir ve @thm:abeq-inversion teoreminin 2. maddesi @eq:abeq-smooth-data formülünü verir. $f'$ sürekli ve $f(0) = 0$ ise $u$, sürekli olan ve en çok $\frac{t^\alpha}{\Gamma(\alpha + 1)} \max |f'|$ olan $J^\alpha f'$'nün bir katıdır.
:::

::: example ex:abeq-powers ($t$'nin kuvvetleri)
$\gamma > -1$ ile $f(t) = t^\gamma$ olsun. $u = c \, t^{\gamma + \alpha - 1}$'i ararız. $\gamma + \alpha > 0$ ise bu, $L^1$'dedir ve o zaman @eq:abeq-power şunu verir:
$$ u(t) = \frac{\Gamma(\gamma + 1)}{\Gamma(1 - \alpha) \, \Gamma(\gamma + \alpha)} \, t^{\gamma + \alpha - 1} . $$ {#eq:abeq-power-solution}
$\alpha = \frac12$ ve $\gamma = \frac12$ için bu, $\frac{\Gamma(3/2)}{\Gamma(1/2) \Gamma(1)} = \frac12$ sabitidir. Kontrol: $\int_0^t \frac{ds}{2\sqrt{t - s}} = \sqrt t$. $\gamma = \frac32$ için $\frac34 t$'dir.

$-1 < \gamma \le -\alpha$ için $L^1$'de çözüm yoktur. Burada $g$, $x^{\gamma + \alpha}$'nın bir katıdır. Bu, $\gamma = -\alpha$ için 0'dan farklı bir sabittir ve $\gamma < -\alpha$ için 0'ın yakınında sınırlı değildir. Demek ki $g$, 0'da 0 değerini alan mutlak sürekli bir fonksiyona eşit değildir. $\gamma = -\alpha$ durumunda sağ yan $t^{-\alpha}$ çekirdeğinin kendisidir. “Çözüm”, 0 noktasındaki 1 kütlesi olurdu; bu ise bir fonksiyon değildir.
:::

$L^1$'deki bir çözüm sınırlı olmak zorunda değildir. $|u| \le M$ ise $|f(t)| \le \frac{M}{1 - \alpha} \, t^{1 - \alpha}$'dır, dolayısıyla $f$ 0'da 0'a gider. Bu yüzden $f(0) \ne 0$ olan sürekli bir $f$ için çözüm hiçbir zaman sınırlı değildir. Boncuk bunun neden doğru olduğunu gösterir: kısa bir yolun uzun sürdüğü bir tel, yerin yakınında neredeyse yatay olmalıdır, dolayısıyla $y \to 0$ iken $S'(y)$ sınırlı kalamaz.

## Program

$g$'yi hesaplayıp sonra türevini alan bir program iş görürdü. $u$'nun yerine bir basamak fonksiyonu koymak ve denklemi adımların uçlarında kullanmak daha basittir.

::: algorithm alg:abeq-invert (Basamak fonksiyonlarıyla Abel denklemi)
Girdi: $i = 1, \dots, n$ için $f(ih)$'ye eşit olan `f[i-1]` sayıları, $\alpha$'ya eşit olan `a` üssü, $h$ adımı ve bir `k` fonksiyonu. @eq:abeq-abel için $k = 1$ alın. Başka bir $k$ fonksiyonu @sec:abeq-general kısmının denklemini verir. Çıktı: $u$'nun, $jh$'den $(j + 1)h$'ye giden adımın ortasındaki yaklaşık değerleri olan `u[j]` sayıları. `weight` fonksiyonu, bir adım üzerinden $\int (t - s)^{-\alpha} \, ds$ integralini kesin olarak döndürür. Her denklemde bir tane yeni bilinmeyen vardır, dolayısıyla program değerleri soldan sağa doğru bulur. Bu, `examples/N24/abel` paketinin `Invert` fonksiyonudur.

```go file=examples/N24/abel/abel.go region=invert
u := make([]float64, len(f))
for i := range u {
    t := float64(i+1) * h
    rest := f[i]
    for j := 0; j <= i; j++ {
        lo, hi := float64(j)*h, float64(j+1)*h
        w := k(t, (lo+hi)/2) * weight(t, lo, hi, a)
        if j < i {
            rest -= w * u[j]
        } else {
            u[i] = rest / w
        }
    }
}
return u
```
:::

$f(t) = \sqrt t$ ve $\alpha = \frac12$ için çözüm $\frac12$ sabitidir. Bir basamak fonksiyonu ona eşit olabilir ve program yuvarlama dışında kesindir. $f(t) = t$ için çözüm $\frac2\pi \sqrt t$'dir. $\frac12$ ile 1 arasındaki adımların orta noktalarında en büyük hata şudur:

| $n$ | 50 | 100 | 200 | 400 |
| --- | --- | --- | --- | --- |
| en büyük hata | $2.24 \cdot 10^{-5}$ | $5.62 \cdot 10^{-6}$ | $1.41 \cdot 10^{-6}$ | $3.52 \cdot 10^{-7}$ |

Adımın yarısı hatanın dörtte birini verir. $\frac2\pi \sqrt t$ çözümünün 0'da düşey bir teğeti olduğundan 0'ın yakınında hata daha büyüktür. $h$ uzunluğundaki ilk adımda yaklaşık $0.05 \sqrt h$'dir. Bu, 50 adım için $0.0070$, 400 adım için $0.0025$'tir.

::: check chk:abeq-inversion
1. $\int_0^t \frac{u(s)}{\sqrt[3]{t - s}} \, ds = t$ denklemini çözün.
2. $t < \frac12$ için $f(t) = 0$ ve $t \ge \frac12$ için $f(t) = 1$ olsun. $f$'nin bir sıçraması olduğu hâlde @eq:abeq-abel denkleminin $L^1(0, 1)$ içinde bir çözümü var mıdır? Bulun.
3. @thm:abeq-inversion teoreminin 2. maddesinin ispatı, $w \in L^1(0, T)$ için $J^\alpha w = 0$'ın $w = 0$ verdiğini kullanır. Aynısını her $\beta > 0$ ile $J^\beta$ için gösterin.
:::
