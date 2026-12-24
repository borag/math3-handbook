---
title: Derece ölçütü
source: content/A5-galois-theory/03-ruler-compass/03-rcc-degree.md
source_hash: "94e19e9c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@thm:rcc-tower çizilebilir sayıları betimler, ama bir sayının çizilebilir olmadığını göstermek için bütün kuleleri taramayan bir test gerekir. $\mathbb{Q}$ üzerindeki derece böyle bir testtir.

## Wantzel teoremi

::: theorem thm:rcc-wantzel (Wantzel teoremi) {lean="none: the proof rests on the link between the steps of ruler and compass and quadratic extensions, which is long and left to a later pass"}
Her çizilebilir $z$ sayısı $\mathbb{Q}$ üzerinde cebirseldir ve derecesi $[\mathbb{Q}(z) : \mathbb{Q}]$, 2'nin bir kuvvetidir.
:::

::: proof
@thm:rcc-tower gereğince, $z \in K_n$ olacak biçimde $\mathbb{Q} = K_0 \subset \dots \subset K_n$ ikinci dereceden genişlemeler kulesi vardır. Kule yasası gereğince $[K_n : \mathbb{Q}] = 2^n$ olur ve bu sayı sonludur. Demek ki $z$ cebirseldir ve $\mathbb{Q} \subset \mathbb{Q}(z) \subset K_n$ olur. @cor:fext-degree-divides gereğince $[\mathbb{Q}(z) : \mathbb{Q}]$, $2^n$'yi böler. $2^n$'nin bölenleri, $k \leq n$ olmak üzere $2^k$ kuvvetleridir.
:::

Teorem, yalnızca bir sayıya, dereceye ihtiyaç duyan bir test verir. $z$'nin çizilebilir olmadığını göstermek için $\mathbb{Q}$ üzerindeki minimal polinomunu bulun ve derecesinin 2'nin bir kuvveti olmadığını kontrol edin. Test indirgenemezlik ister ve A4 bunun için bize araçlar verdi: 2. ve 3. derece için rasyonel kökler (@thm:irrt-degree-three), Eisenstein ölçütü (@thm:irrt-eisenstein) ve bir asal modülünde indirgeme.

## Küpün hacminin iki katına çıkarılması

::: theorem thm:rcc-cube (Kübik polinomlar ve küp) {lean="none: the proof rests on the link between the steps of ruler and compass and quadratic extensions, which is long and left to a later pass"}
(a) $f \in \mathbb{Q}[x]$ polinomu 3. dereceden olsun ve $\mathbb{Q}$ içinde kökü bulunmasın. O zaman $f$'nin $\mathbb{C}$ içindeki hiçbir kökü çizilebilir değildir.

(b) $\sqrt[3]{2}$ sayısı çizilebilir değildir, bu yüzden küpün hacmi cetvel ve pergelle iki katına çıkarılamaz.
:::

::: proof
(a) Kendi cismi içinde kökü olmayan 3. dereceden bir polinom indirgenemezdir (@thm:irrt-degree-three). Bu yüzden $f$, baş katsayısına bölündüğünde her kökünün minimal polinomudur ve her kök 3. derecedendir. 3, 2'nin bir kuvveti olmadığından @thm:rcc-wantzel gereğince hiçbir kök çizilebilir değildir.

(b) $x^3 - 2$ polinomunun rasyonel kökü yoktur: rasyonel kök teoremine göre bir kök $\pm 1, \pm 2$ sayılarından biri olurdu ve bunların hiçbirinin küpü 2 değildir. (a) gereğince $\sqrt[3]{2}$ çizilebilir değildir. Hacmi 2 olan bir küpün ayrıtı, verilen küpün birimi cinsinden $\sqrt[3]{2}$'dir.
:::

@fig:rcc-cube içindeki resim iki küpü gösterir. Birim ayrıt verilmiştir ve problem ikinci küpün ayrıtını ister.

::: figure fig:rcc-cube {fig=a5-rcc-cube width=0.7}
Ayrıtı 1 olan bir küp ve hacmi onun iki katı olan, ayrıtı $\sqrt[3]{2} \approx 1.26$ olan bir küp. $\sqrt[3]{2}$ ayrıtı $\mathbb{Q}$ üzerinde 3. derecedendir, bu yüzden hiçbir ikinci dereceden genişlemeler kulesinin tepesinde yer almaz.
:::

Bu, S16'nın @thm:cns-impossible (a) için duyurduğu ispattır. @thm:rcc-cube içindeki (a) maddesi biraz daha güçlüdür, çünkü rasyonel katsayılara izin verir.

::: example ex:rcc-degree-examples (Derece ile test edilen dört sayı)
1. $\sqrt 2 + \sqrt 3$ sayısı 4. derecedendir (@ex:fext-minpoly-sqrt23), bu 2'nin bir kuvvetidir ve @prop:rcc-field gereğince çizilebilirdir.
2. $1 + \sqrt[3]{4}$ çizilebilir değildir. Çizilebilir olsaydı $\sqrt[3]{4}$ ve $\sqrt[3]{2} = \sqrt[3]{4}^2/2$ de çizilebilir olurdu.
3. $\sqrt[6]{2}$ sayısının minimal polinomu $x^6 - 2$'dir ve bu polinom 2 asalıyla Eisenstein ölçütü gereğince indirgenemezdir. Derecesi 6, 2'nin bir kuvveti değildir, bu yüzden çizilebilir değildir. 6'nın çift olduğuna dikkat edin: test çift bir sayı değil, 2'nin bir kuvvetini ister.
4. $x^3 + x + 1$ polinomunun gerçek kökü çizilebilir değildir, çünkü bu kübik polinomun rasyonel kökü yoktur ($\pm 1$ değerleri 3 ve $-1$ verir).
:::

::: pitfall pit:rcc-power-not-enough (2'nin bir kuvveti gereklidir, yeterli değildir)
@thm:rcc-wantzel, çizilebilir bir sayının derecesinin 2'nin bir kuvveti olduğunu söyler. Karşıtını söylemez. 4. dereceden olup çizilebilir olmayan sayılar vardır; @sec:rcc-converse bir örnek verir. Bir sayının çizilebilir olduğunu ispatlamak için @thm:rcc-tower içindeki gibi bir kule gösterin.
:::

::: check chk:rcc-degree
1. $\sqrt[4]{3}$ çizilebilir mi? $\sqrt[5]{3}$ çizilebilir mi?
2. $x^3 - 3x + 4$ polinomunun gerçek kökü çizilebilir mi?
3. Bir $z$ sayısı $\mathbb{Q}$ üzerinde 12. derecedendir. $z$ çizilebilir olabilir mi?
:::
