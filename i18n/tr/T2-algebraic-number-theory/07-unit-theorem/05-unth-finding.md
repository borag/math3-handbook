---
title: "Birimleri bulmak"
source: content/T2-algebraic-number-theory/07-unit-theorem/05-unth-finding.md
source_hash: "27c7bdcf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Birimleri nasıl buluruz ve temel birim olduklarını nereden biliriz? Bunlar iki farklı problemdir. Birincisini bir arama, ikincisini birimler için bir alt sınır çözer.

## Eşit iki idealden birimler

@lem:unth-one-large lemmasının ispatı elle işleyen bir yöntem içerir. Normu küçük elemanlar toplayın, ürettikleri idealleri çarpanlarına ayırın ve bu elemanların aynı ideali üreten iki çarpımını arayın. Bunların oranı bir birimdir.

::: example ex:unth-cube-root-5 ($\mathbb{Q}(\sqrt[3]5)$'in bir birimi)
$\theta = \sqrt[3]5 = 1.709\ldots$ olsun. Rasyonel $x, y, z$ için $\mathbb{Q}(\sqrt[3]m)$'deki norm şudur:
$$ \operatorname{N}(x + y\theta + z\theta^2) = x^3 + my^3 + m^2z^3 - 3mxyz . $$ {#eq:unth-pure-norm}
Demek ki $\operatorname{N}(\theta - 1) = 4$ ve $\operatorname{N}(3 - \theta^2) = 27 - 25 = 2$'dir. Bölüm 2 gereğince $\mathcal{O}_K$ halkası $\mathbb{Z}[\theta]$'dır (@prop:nrmd-pure-cubic). $2$ modülünde $x^3 - 5 = (x - 1)(x^2 + x + 1)$'dir, dolayısıyla $2$'nin üstünde iki asal vardır: $\theta \equiv 1$ olan, normu $2$ olan $\mathfrak{p}$ ve normu $4$ olan $\mathfrak{q}$ (@thm:ramk-kummer-dedekind). Normu $2$ olan $(3 - \theta^2)$ ideali $\mathfrak{p}$'dir. Normu $4$ olan $(\theta - 1)$ ideali $\mathfrak{p}^2$ ya da $\mathfrak{q}$'dur ve $\theta - 1 \in \mathfrak{p}$ olduğundan $\mathfrak{p}^2$'dir. Buradan
$$ \varepsilon = \frac{\theta - 1}{(3 - \theta^2)^2} = 41 + 24\theta + 14\theta^2 = 122.975\ldots $$
bir birimdir.
:::

Normları $4$ ve $2$ olan iki eleman, katsayıları çok daha büyük olan bir birim verdi. Bu tipiktir: normu küçük olan elemanlar küçükken birimler büyük olabilir.

$\varepsilon$ temel birim midir? $\varepsilon_1 > 1$ temel birim olsun. O zaman $k \geq 1$ ile $\varepsilon = \varepsilon_1^k$ olur. $\varepsilon_1 > A$ olan bir $A$ sayısı biliyorsak $A^k < \varepsilon$'dur ve test edilecek yalnızca sonlu sayıda $k$ kalır.

## Kübik bir birim için bir alt sınır

$K$, tek bir gerçek gömmesi olan bir kübik cisim olsun. $K$'ye $\mathbb{R}$'nin bir alt cismi olarak bakarız. İmza $(1, 1)$'dir, dolayısıyla $r = 1$ ve $d_K < 0$'dır. Bir $u > 1$ birimi küçükse eşlenikleri de küçüktür ve $\mathbb{Z}[u]$'nun diskriminantı küçüktür. Ama bu diskriminant $d_K$'nin bir katıdır.

::: lemma lem:unth-artin (Artin sınırı) {lean="none: the bound of Artin on the discriminant through a unit is a long real estimate that Mathlib does not have"}
$K \subset \mathbb{R}$, $d_K < 0$ olan bir kübik cisim ve $u > 1$, $K$'nin bir birimi olsun. O zaman şu geçerlidir:
$$ \lvert d_K\rvert < 4u^3 + 24 . $$
:::

İspat için $u$'nun öteki iki eşleniğini $x = \sqrt u$ ile $x^{-1}e^{\pm i\varphi}$ olarak yazın. O zaman $\mathbb{Z}[u]$'nun diskriminantı $x$ ve $\varphi$'nin bir fonksiyonudur ve $\varphi$ üzerinden bir en büyük değer sınırı verir. @exr:unth-artin alıştırması adımları ister. $\lvert d_K\rvert > 24$ için
$$ A_K = \Bigl( \frac{\lvert d_K\rvert - 24}4 \Bigr)^{1/3} $$ {#eq:unth-artin-bound}
koyarız. Lemma, her $u > 1$ biriminin $A_K$'den büyük olduğunu söyler. $u$, $k \geq 2$ ile temel birimin bir $\varepsilon_1^k$ kuvveti ise şunlar geçerlidir:
$$ u > A_K^k \geq A_K^2, \qquad \varepsilon_1 = u^{1/k} \leq \sqrt u . $$ {#eq:unth-artin-power}
$A_K^2$'ye geçiş $A_K \geq 1$'i, yani $\lvert d_K\rvert \geq 28$'i gerektirir. Demek ki $1 < u \leq A_K^2$ olan bir $u$ birimi temel birimdir.

::: example ex:unth-pure-cubics (Üç saf kübik cisim)
1. $K = \mathbb{Q}(\sqrt[3]2)$ olsun. Burada $d_K = -108$'dir (@ex:nrmd-cube-root-10), dolayısıyla $A_K = 21^{1/3} = 2.758\ldots$ ve $A_K^2 = 7.61\ldots$ olur. $1 + \sqrt[3]2 + \sqrt[3]4 = 3.847\ldots$ birimi $A_K^2$'den küçüktür. Demek ki temel birimdir ve $R_K = \log 3.847\ldots = 1.347\ldots$'dir.
2. $K = \mathbb{Q}(\sqrt[3]7)$ olsun. $7 \not\equiv \pm1 \pmod 9$ olduğundan @prop:nrmd-pure-cubic gereğince $d_K = -27 \cdot 49 = -1323$'tür. Demek ki $A_K = (1299/4)^{1/3} = 6.87\ldots$ ve $A_K^2 = 47.24\ldots$ olur. $4 + 2\sqrt[3]7 + \sqrt[3]{49} = 11.485\ldots$ birimi $2 - \sqrt[3]7$'nin tersidir ve $A_K^2$'den küçüktür. Demek ki temel birimdir ve $R_K = 2.441\ldots$'dir.
3. $d_K = -675$ ve $A_K = 5.45\ldots$ ile $K = \mathbb{Q}(\sqrt[3]5)$ olsun. @ex:unth-cube-root-5 örneğinin $\varepsilon = 122.97\ldots$ birimi için sınır iş bırakır: $A_K^2 < \varepsilon < A_K^3 = 162.75$. Demek ki $\varepsilon$, $\varepsilon_1$ temel birimi için $\varepsilon_1$ ya da $\varepsilon_1^2$'dir. $11$ modülünde $\theta$ sayısı $3$ olabilir, çünkü $3^3 = 27 \equiv 5$'tir. Demek ki $\theta \mapsto 3$ olan bir $\mathbb{Z}[\theta] \to \mathbb{Z}/11\mathbb{Z}$ halka homomorfizması vardır. Bu, $\varepsilon$'u $41 + 72 + 126 \equiv 8$'e gönderir. $11$ modülündeki kareler $0, 1, 3, 4, 5, 9$'dur, dolayısıyla $\varepsilon$ bir kare değildir. Buradan $\varepsilon$ temel birimdir ve $R_K = 4.811\ldots$'dir.
:::

@fig:unth-cubic, birinci cismin birimlerini her iki gömmede gösterir.

::: figure fig:unth-cubic {fig=t2-unth-cubic width=0.85}
$\mathbb{Q}(\sqrt[3]2)$'nin temel biriminin $\varepsilon^k$ kuvvetleri. Solda, gerçek gömmede $\log\varepsilon^k$. Sağda, $k = -2, \dots, 2$ için karmaşık düzlemdeki $\sigma_2(\varepsilon^k)$ noktaları. $0$'a en yakın nokta $k = 2$'ye aittir. $\lvert\sigma_2(\varepsilon^k)\rvert^2 = \varepsilon^{-k}$ olduğundan noktalar $0$'ın çevresinde döner ve $\varepsilon^k$ küçüldükçe ondan uzaklaşır.
:::

Sınır $\lvert d_K\rvert \leq 24$ için hiçbir şey söylemez. Kullandığımız böyle bir durum vardır: $x^3 - x - 1$'in $a = 1.324\ldots$ kökü, $d_K = -23$ olan cisimde bir birimdir. @exr:unth-minus-23 alıştırması $a$'nın temel birim olduğunu gösterir. Demek ki orada $R_K = \log a = 0.281\ldots$'dir.

## Bir arama

$\mathbb{Q}(\sqrt[3]m)$ cisimleri için artık eksiksiz bir yöntemimiz vardır. $\theta = \sqrt[3]m$ olsun ve $\mathcal{O}_K$'nin bir elemanını @prop:nrmd-pure-cubic önermesinin $1, \theta, \omega$ tam tabanında $\alpha = x + y\theta + c\omega$ olarak yazın. Bir $u > 1$ birimi için karmaşık eşleniklerin mutlak değeri $u^{-1/2} < 1$'dir. Bu, her $c$ için yalnızca birkaç $(x, y)$ çifti bırakır. $\alpha\theta$'nın izi, pozitif bir $T$ tam sayısı ile $Tc$'dir, çünkü $1 \cdot \theta$ ve $\theta \cdot \theta$'nın izi $0$'dır. Bir $u > 1$ birimi için bu iz, $u\theta$ gerçek sayısından $2\theta$'dan az farklıdır. Demek ki şu geçerlidir:
$$ \frac{\theta(u - 2)}T < c < \frac{\theta(u + 2)}T . $$ {#eq:unth-column}
Arama $c = 1, 2, 3, \dots$ değerlerini dolaşır ve bulduğu ilk $u > 1$ biriminde durur. Artin sınırı bu birimin temel birim olduğunu ispatlar. İlk olarak, bu cisimlerin hepsi için $\lvert d_K\rvert \geq 108$'dir. Gerçekten, $m = hk^2$ ile $\lvert d_K\rvert$, $27h^2k^2$ ya da $3h^2k^2$'dir. $hk \leq 5$ için $m$ sayısı $2, 3, 4, 5, 9$ ya da $25$'tir ve bunların hiçbiri $9$ modülünde $\pm1$ değildir. Demek ki temel birim $\varepsilon_1 > 21^{1/3} > 2.7$'dir ve onun $c$ katsayısı pozitiftir. $k \geq 2$ ile $u = \varepsilon_1^k$ ise $u > 7$ ve $\varepsilon_1 \leq \sqrt u$ olur. $u > 7$ için $\sqrt u + 2 < u - 2$'dir. O zaman @eq:unth-column gereğince $\varepsilon_1$'in katsayısı $u$'nunkinden küçüktür, dolayısıyla arama $\varepsilon_1$'de durmuş olurdu.

::: algorithm alg:unth-cubic (Bir saf kübik cismin temel birimi) {lean="none: the algorithm certifies the unit by the bound of Artin, which Mathlib does not have"}
Girdi: küpsüz bir $m \geq 2$ tam sayısı. Çıktı: $\mathbb{Q}(\sqrt[3]m)$'nin $\varepsilon_1 > 1$ temel birimi. Program, adayları seçmek için kayan noktalı sayılar kullanır ve her normu tam sayılarla kontrol eder.

```go file=examples/T2/units/units.go region=cubic
// Fundamental returns the fundamental unit of the field of t, the cube root
// of the cube-free number m > 1. The third basis element is
// (p + q*t + t^2/k)/s.
func Fundamental(m int64) Elem {
    _, k := split(m)
    p, q, s := int64(0), int64(0), int64(1)
    if m%9 == 1 {
        p, q, s = k, k, 3
    } else if m%9 == 8 {
        p, q, s = k, -k, 3
    }
    t, d := math.Cbrt(float64(m)), k*s
    for c := int64(1); ; c++ {
        // The conjugate is X + Y*t*w + Z*t^2*w^2 with a cube root of unity w.
        z := float64(c) / float64(d)
        y0 := z*t - float64(c*q)/float64(s) // near this y the imaginary part is 0
        for y := math.Ceil(y0 - 1.2/t); y <= y0+1.2/t; y++ {
            Y := y + float64(c*q)/float64(s)
            x0 := (Y*t+z*t*t)/2 - float64(c*p)/float64(s)
            for x := math.Ceil(x0 - 1); x <= x0+1; x++ {
                X := x + float64(c*p)/float64(s)
                re, im := X-(Y*t+z*t*t)/2, (Y-z*t)*t*math.Sqrt(3)/2
                u := X + Y*t + z*t*t
                if u <= 1 || (re*re+im*im)*u > 4 { // the exact value is 1
                    continue
                }
                e := Elem{int64(x)*d + c*k*p, int64(y)*d + c*k*q, c, d}
                if e.IsUnit(m) {
                    return e
                }
            }
        }
    }
}
```
:::

Arama biter, çünkü @thm:unth-dirichlet gereğince birimler vardır. Yavaş olabilir, çünkü adım sayısı $\varepsilon_1$'in basamak sayısıyla değil, $\varepsilon_1$ ile büyür. $m = 23$ için $267\,901\,370$ adım, $m = 29$ için ise yaklaşık $10^{16}$ adım sürerdi (@exr:unth-pure-table). Büyük cisimler için yöntemler, $\sqrt[3]5$'li örneğimizdeki gibi, idealler arasındaki birçok bağıntıyı birleştirir. Sınıf grubunu ve birimleri birlikte bulurlar [@cohen1993].

::: check chk:unth-finding
1. $\mathbb{Z}[\sqrt{10}]$'da $4 + \sqrt{10}$ ve $2 + \sqrt{10}$'un normlarını hesaplayın. Bunlardan bir birim yapabilir misiniz?
2. $\sqrt[3]9 - 2$'nin $\mathbb{Q}(\sqrt[3]3)$'ün temel birimini verdiğini gösterin. Burada $d_K = -243$'tür.
3. $K$, $d_K = -200$ olan bir kübik cisim ve yuvarlanmış olarak $u = 13.5$ bir birim olsun. @lem:unth-artin lemmasından sonra hangi $u = \varepsilon_1^k$ kuvvetleri olasıdır?
:::
