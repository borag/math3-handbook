---
title: "İki malzemeden bir duvar"
source: content/N11-elliptic-equations/03-weak-solutions/01-ewk-opening.md
source_hash: "aaffdd8a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Isı akısı daha iyi bir bilinmeyendir

$u(x)$, dengedeki bir duvarda $x \in (0, 1)$ derinliğindeki sıcaklık olsun. Fourier yasası, ısı akısının $q = -A u'$ olduğunu söyler; burada $A(x) > 0$, malzemenin iletkenliğidir. Dengede her dilime, ondan çıkan kadar ısı girer. Demek ki $q$'nun değeri her yerde aynıdır. $A$ ve $u'$, $C^1$ sınıfındansa bu, $-(A u')' = 0$ denklemidir.

::: example ex:ewk-wall (İki katman)
$(0, \frac12)$ üzerinde $A = 1$ ve $(\frac12, 1)$ üzerinde $A = 4$ olsun; $u(0) = 1$ ve $u(1) = 0$ olsun. Kalınlığı $w$ olan bir katmanda sıcaklık $\frac{qw}{A}$ kadar düşer. Toplam olarak
$$ 1 = q \Big( \frac{1/2}{1} + \frac{1/2}{4} \Big) = \frac58 \, q , \qquad q = 1.6 . $$
Ek yerinde sıcaklık $1 - 0.8 = 0.2$'dir. Eğim solda $-1.6$, sağda $-0.4$'tür (@fig:ewk-opening).
:::

$\frac wA$ sayıları, seri bağlı elektrik dirençleri gibi toplanır. Katman sayısı ne olursa olsun, bir duvar için bütün hesap budur.

::: algorithm alg:ewk-layers (Katmanlı bir duvar)
Girdi: katmanların $w_i$ kalınlıkları ve $A_i$ iletkenlikleri ile iki uçtaki sıcaklıklar. Çıktı: $q$ akısı ve ek yerlerindeki sıcaklıklar. $\frac{w_i}{A_i}$ dirençlerini toplayın. Akı, sıcaklıklar farkının bu toplama bölümüdür. Her katmanda sıcaklık $q \, \frac{w_i}{A_i}$ kadar düşer.
:::

```go file=examples/N11/fem/fem.go region=layers
// Layers returns the flux through a wall of layers with the given widths and
// conductivities, and the temperatures at the ends of the layers.
func Layers(width, cond []float64, left, right float64) (float64, []float64) {
    resistance := 0.0
    for i := range width {
        resistance += width[i] / cond[i]
    }
    flux := (left - right) / resistance
    temp := []float64{left}
    for i := range width {
        temp = append(temp, temp[i]-flux*width[i]/cond[i])
    }
    return flux, temp
}
```

$u$, $-(A u')' = 0$ denklemini hangi anlamda çözer? $x = \frac12$'de ne $A$'nın ne de $u'$'nün bir değeri vardır, dolayısıyla klasik anlam yitirilmiştir. İki fikir yardımcı olur.

1. *Denklemi her katmanda isteyin ve ek yerinde bir koşul ekleyin.* Koşul, $u$ ve $A u'$'nün sürekli olmasıdır. Bu, iki katman için işler. $A$ yalnızca ölçülebilirse işlemez, çünkü o zaman ek yeri yoktur.
2. *Denklemi test edin.* Bir $\varphi$ test fonksiyonuyla çarpın ve kısmi integrasyon yapın:
$$ \int_0^1 A u' \varphi' \, dx = 0 \qquad \text{şu fonksiyonların her biri için: } \varphi \in C_c^\infty(0, 1) . $$ {#eq:ewk-wall}
Bu, $u$'nun tek bir türevini gerektirir, $A$'nın hiçbir türevini gerektirmez ve ek yerlerinden hiç söz etmez.

@ex:ewk-wall örneğindeki $u$ fonksiyonu @eq:ewk-wall denklemini sağlar, çünkü $A u' = -1.6$ sabittir ve $\int_0^1 \varphi' \, dx = 0$'dır. Tersine, @eq:ewk-wall, $A u'$'nün zayıf türevinin $0$ olduğunu söyler, dolayısıyla akı @prop:esb-constant gereğince sabittir. Ek yerindeki koşul ikinci fikrin içindedir. Onu bizim koymamız gerekmedi.

::: check chk:ewk-opening
1. @ex:ewk-wall örneğindeki duvarın arkasına, kalınlığı $1$ ve iletkenliği $2$ olan üçüncü bir katman konuyor ve dıştaki sıcaklıklar aynı kalıyor. Yeni akıyı bulun.
2. Denklemi iki katmanda da $-A u'' = 0$ olarak yazar ve $u$'nun $C^1$ sınıfından olmasını istersek problemi hangi $u$ fonksiyonu çözer? Bunda yanlış olan nedir?
3. $A$, $(0, 1)$ üzerinde ölçülebilir ve $1 \le A \le 4$ olsun. @eq:ewk-wall denkleminin, $u(0) = 1$ ve $u(1) = 0$ olan, $H^1(0, 1)$'deki çözümünü bir formülle bulun.
:::
