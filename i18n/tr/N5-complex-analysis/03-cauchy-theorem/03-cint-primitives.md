---
title: Ters türevler
source: content/N5-complex-analysis/03-cauchy-theorem/03-cint-primitives.md
source_hash: "5f8a5d57"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir aralıkta her sürekli fonksiyonun bir [[antiderivative|ters türevi]] vardır ve integrali, ters türevin iki değerinin farkıdır. Düzlemde sürekli bir karmaşık fonksiyonun ters türevi olmayabilir. Bu kısım, ancak ve ancak kapalı eğriler boyunca integraller sıfırsa bir ters türevin var olduğunu gösterir.

## Türevlerin integralleri

::: definition def:cint-primitive (İlkel)
$U \subseteq \mathbb{C}$ açık olsun ve $f \colon U \to \mathbb{C}$ sürekli olsun. $U$ üzerinde $F' = f$ olan holomorf bir $F \colon U \to \mathbb{C}$ fonksiyonuna $f$'nin $U$ üzerinde bir **ilkel**i (primitive) denir.
:::

::: lean def:cint-primitive
:::

Bir bölgede $f$'nin iki ilkeli bir sabit kadar farklıdır, çünkü farklarının türevi $0$'dır (@thm:hol-zero-derivative). Her polinomun $\mathbb{C}$ üzerinde bir ilkeli vardır. Her kuvvet serisinin de yakınsaklık diskinin içinde, terim terim integral alarak bulunan bir ilkeli vardır (@thm:cps-holomorphic). $n \ne -1$ tam sayısı için $z^{n+1}/(n+1)$ fonksiyonu $z^n$'nin bir ilkelidir: $n \ge 0$ için $\mathbb{C}$ üzerinde, $n \le -2$ için $\mathbb{C} \setminus \{0\}$ üzerinde. Bir bölgede logaritmanın bir dalı, orada $1/z$'nin bir ilkelidir (@def:cps-branch-log).

::: theorem thm:cint-primitive-integral (Türevlerin integralleri)
$f$'nin açık bir $U$ kümesinde bir $F$ ilkeli olsun ve $\gamma \colon [a, b] \to U$ parçalı pürüzsüz bir eğri olsun. O zaman
$$ \int_\gamma f(z) \, dz = F(\gamma(b)) - F(\gamma(a)) . $$ {#eq:cint-primitive-integral}
Özel olarak, $U$ içindeki her kapalı $\gamma$ eğrisi için $\oint_\gamma f(z) \, dz = 0$ olur.
:::

::: proof
$\gamma$'nın $C^1$ sınıfından olduğu bir $[t_{j-1}, t_j]$ parçasında zincir kuralı $\frac{d}{dt} F(\gamma(t)) = f(\gamma(t)) \gamma'(t)$ verir. Analizin temel teoremini gerçek ve sanal kısımlara uygularsak şunu buluruz:
$$ \int_{t_{j-1}}^{t_j} f(\gamma(t)) \, \gamma'(t) \, dt = F(\gamma(t_j)) - F(\gamma(t_{j-1})) . $$
$j$ üzerinden toplam teleskopik olarak sadeleşir ve $F(\gamma(b)) - F(\gamma(a))$ olur.
:::

::: lean thm:cint-primitive-integral
:::

Bu, N2'deki gradyan teoreminin (@thm:gradient-theorem) karmaşık biçimidir. Bu teoremle, $0$'dan $1 + i$'ye giden herhangi bir eğri boyunca $z^2$'nin integrali $\frac{(1 + i)^3}{3} = \frac{-2 + 2i}{3}$ olur.

::: example ex:cint-no-log ($1/z$ fonksiyonunun delinmiş düzlemde ilkeli yoktur)
@prop:cint-circle-powers gereğince $\oint_{C(0,1)} dz/z = 2\pi i \ne 0$ olur. Yani $1/z$'nin $\mathbb{C} \setminus \{0\}$ üzerinde ilkeli yoktur ve logaritmanın tüm $\mathbb{C} \setminus \{0\}$ üzerinde tanımlı bir dalı yoktur. Bu, @prop:cps-no-global-log önermesidir ve şimdi bir integralle ispatlanmıştır. Yarıklı düzlem $\mathbb{C} \setminus (-\infty, 0]$ üzerinde esas logaritma $1/z$'nin bir ilkelidir ve çember yarığı keser.
:::

## Karşıtı

Kapalı eğriler boyunca integralleri sıfır olan sürekli bir fonksiyonun bir ilkeli vardır: sabit bir noktadan $z$'ye alınan integral. Sonraki lemma onun türevini hesaplar.

::: lemma lem:cint-derivative-integral (Bir fark bölümü)
$f$ açık bir $U$ kümesinde sürekli olsun, $z \in U$ olsun ve $D(z, \delta) \subseteq U$ olsun. $F \colon U \to \mathbb{C}$ fonksiyonu şu eşitliği sağlasın:
$$ F(z + h) - F(z) = \int_{[z, z + h]} f(w) \, dw \qquad (|h| < \delta) . $$ {#eq:cint-increment}
O zaman $F'(z) = f(z)$ olur.
:::

::: proof
$\int_{[z, z+h]} dw = h$ olduğundan $f(z) h = \int_{[z, z + h]} f(z) \, dw$ yazılır. Böylece, uzunluğu $|h|$ olan doğru parçası üzerinde uzunluk kestirimiyle şunu buluruz:
$$ \Big| \frac{F(z + h) - F(z)}{h} - f(z) \Big| = \frac{1}{|h|} \Big| \int_{[z, z + h]} \big( f(w) - f(z) \big) \, dw \Big| \le \max_{w \in [z, z + h]} |f(w) - f(z)| , $$
$f$, $z$'de sürekli olduğundan sağ taraf $h \to 0$ iken $0$'a yakınsar.
:::

::: lean lem:cint-derivative-integral
:::

::: theorem thm:cint-primitive-exists (İlkellerin varlığı) {lean="none: needs a primitive defined by integrals along polygons in a region; Mathlib has primitives only on discs"}
$U$ bir bölge olsun ve $f \colon U \to \mathbb{C}$ sürekli olsun. Aşağıdakiler denktir.

1. $f$'nin $U$ üzerinde bir ilkeli vardır.
2. $f$'nin $U$ içindeki her kapalı parçalı pürüzsüz eğri boyunca integrali $0$'dır.
3. $f$'nin $U$ içindeki her kapalı çokgen boyunca integrali $0$'dır.
:::

::: proof
@thm:cint-primitive-integral gereğince madde 1, madde 2'yi gerektirir; madde 3 ise madde 2'nin özel bir hâlidir.

Madde 3'ü varsayalım ve $z_0 \in U$ seçelim. $U$ açık ve bağlantılı olduğundan her $z \in U$ için $U$ içinde $z_0$'dan $z$'ye giden bir $P_z$ çokgeni vardır (@thm:mcon-open-path-connected). $F(z) = \int_{P_z} f(w) \, dw$ olsun. $Q$, $U$ içinde $z_0$'dan $z$'ye giden başka bir çokgen ise $P_z$ ile $-Q$'nun birleşimi $U$ içinde kapalı bir çokgendir. Madde 3'e göre integrali $0$'dır, dolayısıyla $Q$ aynı değeri verir ve $F$ iyi tanımlıdır.

$z \in U$ ve $D(z, \delta) \subseteq U$ olsun. $|h| < \delta$ için $[z, z + h]$ doğru parçası diskin içindedir, bu yüzden $P_z$ ile $[z, z + h]$'nin birleşimi $z_0$'dan $z + h$'ye giden bir çokgendir. Böylece $F(z + h) = F(z) + \int_{[z, z + h]} f$ olur ve @lem:cint-derivative-integral, $F'(z) = f(z)$ verir.
:::

İspat daha fazlasını verir. $U$, bir $c$ noktasına göre yıldız biçimliyse (@def:star-shaped), $P_z$ olarak $[c, z]$ doğru parçasını alabiliriz. O zaman ispat yalnızca bir köşesi $c$'de olan üçgenlerin sınırları boyunca integralleri gerektirir. @sec:cint-disc içindeki Cauchy teoreminin ispatı bu biçimi kullanır.

::: corollary cor:cint-primitive-star (Yıldız biçimli kümelerde ilkeller)
$U$ açık ve $c$'ye göre yıldız biçimli olsun, $f$ de $U$ üzerinde sürekli olsun. $c$'yi bir köşe olarak içeren ve $U$ içinde kalan her $T$ üçgeni için $\oint_{\partial T} f(z) \, dz = 0$ olsun. O zaman $F(z) = \int_{[c, z]} f(w) \, dw$, $f$'nin $U$ üzerinde bir ilkelidir.
:::

::: proof
$z \in U$ ve $D(z, \delta) \subseteq U$ olsun, $|h| < \delta$ alalım. Köşeleri $c$, $z$ ve $z + h$ olan $T$ üçgeni $U$ içindedir. Üçgenin her noktası, $c$'den $[z, z + h]$'nin bir noktasına giden bir doğru parçası üzerindedir ve $U$ bu doğru parçalarını içerir. $[c, z, z + h, c]$ sınırının integrali $0$'dır, bu yüzden
$$ F(z + h) = \int_{[c, z + h]} f = \int_{[c, z]} f + \int_{[z, z + h]} f = F(z) + \int_{[z, z + h]} f . $$
@lem:cint-derivative-integral gereğince $F'(z) = f(z)$ olur.
:::

::: lean cor:cint-primitive-star
:::

::: check chk:cint-primitives
1. $1$'den $2i$'ye giden herhangi bir $\gamma$ eğrisi boyunca $\int_\gamma (3z^2 - 2z) \, dz$ integralini hesaplayın.
2. $1/z^2$'nin $\mathbb{C} \setminus \{0\}$ üzerinde ilkeli var mıdır? $1/z$'nin var mıdır?
3. @thm:cint-primitive-exists ispatında $U$'nun bağlantılı olması nerede kullanılır?
:::
