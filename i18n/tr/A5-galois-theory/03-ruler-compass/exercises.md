---
title: Alıştırmalar
source: content/A5-galois-theory/03-ruler-compass/exercises.md
source_hash: "465e4a34"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:rcc-sqrt-2-sqrt-3 {level=1}
$\sqrt{2 + \sqrt 3} = \frac{\sqrt 6 + \sqrt 2}{2}$ eşitliğini gösterin. Birim bir doğru parçasından $\sqrt{2 + \sqrt 3}$ uzunluğunda bir doğru parçasının nasıl çizileceğini anlatın ve bu uzunluğu içeren bir ikinci dereceden genişlemeler kulesi verin.
:::

::: exercise exr:rcc-which-polygons {level=1}
$n = 6, 9, 10, 15$ ve $18$ için düzgün $n$-genlerden hangileri çizilebilirdir? Çizilebilir olan her biri için onun üçgenden ve beşgenden nasıl elde edileceğini söyleyin.
:::

::: exercise exr:rcc-cos-22 {level=1}
$\cos 22.5^\circ = \frac12\sqrt{2 + \sqrt 2}$ olduğunu ve $22.5^\circ$'lik açının çizilebilir olduğunu gösterin. $\cos 22.5^\circ$ sayısının $\mathbb{Q}$ üzerindeki derecesi kaçtır?
:::

::: exercise exr:rcc-golden {level=1}
Kenarı 1 olan düzgün bir beşgenin köşegeni, altın oran olan $\phi = \frac{1 + \sqrt 5}{2}$ sayısıdır. $\phi = 1 + 2\cos 72^\circ$ ve $\phi^2 = \phi + 1$ olduğunu gösterin. $\phi$ sayısını içeren, uzunluğu 1 olan ikinci dereceden genişlemeler kulesini verin.
:::

::: exercise exr:rcc-first-step {level=1}
0 ve 1 noktalarından başlayın. Bu noktalardan geçen doğruyu, merkezi 0 olup 1'den geçen çemberi ve merkezi 1 olup 0'dan geçen çemberi çizin. Bu üç çizgiden ikisinin kesiştiği bütün noktaları bulun ve bu noktaların $\mathbb{Q}(\sqrt 3)$ üzerinde olduğunu gösterin. @prop:rcc-new-point-degree hangi cismi öngörür?
:::

::: exercise exr:rcc-trisect-some {level=2}
$90^\circ$, $45^\circ$ açılarının ve her çizilebilir $\theta$ için $3\theta$ açısının üçe bölünebildiğini gösterin. Sonra $\cos\varphi = \frac{11}{16}$ olan $\varphi$ açısının üçe bölünebildiğini göstermek için @eq:rcc-triple eşitliğini kullanın. (İpucu: $4c^3 - 3c = \frac{11}{16}$ denkleminin, bir $a$ tam sayısıyla $c = \frac{a}{4}$ biçiminde bir kökünü arayın.)
:::

::: exercise exr:rcc-nine-gon {level=2}
$2\cos 40^\circ$ sayısının $x^3 - 3x + 1$ polinomunun bir kökü olduğunu, bu kübik polinomun $\mathbb{Q}$ üzerinde indirgenemez olduğunu gösterin ve düzgün 9-genin çizilebilir olmadığı sonucuna varın. Cevabınızı @lem:rcc-prime-power ile karşılaştırarak kontrol edin.
:::

::: exercise exr:rcc-fourth-root {level=2}
$\sqrt[4]{2}$ sayısının çizilebilir, $\sqrt[3]{2}$ sayısının çizilebilir olmadığını gösterin. $\sqrt[4]{2} + \sqrt[3]{2}$ çizilebilir mi? $\sqrt[3]{2}\cdot\sqrt[3]{4}$ çizilebilir mi?
:::

::: exercise exr:rcc-cos-2pi-9 {level=2}
$\cos(2\pi/9)$ sayısının ve $e^{2\pi i/9}$ sayısının $\mathbb{Q}$ üzerindeki derecesini bulun. İkincinin neden birincinin iki katı olduğunu açıklayın.
:::

::: exercise exr:rcc-quartic-tower {level=2}
$\beta$, $x^4 - 10x^2 + 1$ polinomunun bir kökü olsun. $\beta^2$ için çözerek $\beta$ sayısının çizilebilir olduğunu gösterin ve tepesinde $\beta$ bulunan bir ikinci dereceden genişlemeler kulesi verin. Sonucu $\sqrt 2 + \sqrt 3$ ile karşılaştırın.
:::

::: exercise exr:rcc-polygon-list {level=2 compute=true}
`examples/A5/construct` paketindeki `Phi` ve `Constructible` fonksiyonlarını kullanarak $n \leq 300$ için $\varphi(n)$ sayısının 2'nin bir kuvveti olduğu $n$ değerlerini listeleyin. Bunun, @alg:rcc-polygon-test testini geçen $n$ değerlerinin listesi olduğunu kontrol edin ve bu değerleri sayın. Listede $100$'den büyük ve tek sayı olan en küçük $n$ hangisidir?
:::

::: exercise exr:rcc-lean-power-of-two {level=2 lean=true}
@thm:rcc-cube, 3'ün 2'nin hiçbir kuvvetini bölmediği gerçeğine dayanır. Bunu Lean'de ispatlayın. `Nat.Prime.dvd_of_dvd_pow` lemması, $m^n$ sayısını bölen bir asal sayının $m$ sayısını da böldüğünü söyler. `omega` taktiği ise sayılarla bölünebilirlik hakkındaki bir hedefi bitirir.

```lean
example (n : ℕ) : ¬ (3 ∣ 2 ^ n) := by
  sorry
```
:::

::: lean exr:rcc-lean-power-of-two
:::

::: exercise exr:rcc-phi-power-two {level=3}
$n \geq 3$ olsun. $\varphi(n)$ sayısının, ancak ve ancak $p_1, \dots, p_r$ birbirinden farklı Fermat asalları olmak üzere $n = 2^k p_1 \cdots p_r$ ise 2'nin bir kuvveti olduğunu gösterin. ($n$ sayısını tam olarak bölen $p^a$ asal kuvvetleri üzerinden $\varphi(n) = \prod p^{a-1}(p - 1)$ eşitliğini kullanın.)
:::

::: exercise exr:rcc-trisect-criterion {level=3}
Bir $\varphi$ açısı 0, 1 ve $e^{i\varphi}$ noktalarıyla verilsin ve $F = \mathbb{Q}(\cos\varphi, \sin\varphi)$, verilen noktaların koordinatlarını içeren cisim olsun.

1. @thm:rcc-tower ifadesinin $\mathbb{Q}$ yerine $F$ konduğunda da geçerli olduğunu gösterin: bir nokta, ancak ve ancak $F(i)$ üzerindeki bir ikinci dereceden genişlemeler kulesinin tepesinde yer alıyorsa 0, 1 ve $e^{i\varphi}$ noktalarından çizilebilirdir.
2. $\varphi$ açısının, ancak ve ancak $4x^3 - 3x - \cos\varphi$ polinomunun $F$ içinde bir kökü varsa üçe bölünebildiğini gösterin. (İpucu: bir cisim üzerinde orada kökü olmayan bir kübik polinom indirgenemezdir ve derecesi 3 olan bir kök, derecesi $2^n$ olan bir kulenin içinde yer alamaz.)
:::

::: exercise exr:rcc-fermat-form {level=3}
1. $2^m + 1$ asal ise $m$ sayısının 2'nin bir kuvveti olduğunu gösterin.
2. $641 = 5 \cdot 2^7 + 1 = 5^4 + 2^4$ olduğunu gösterin ve $641$ sayısının $2^{32} + 1$ sayısını böldüğü sonucuna varın. (İpucu: 641 modülünde $5 \cdot 2^7 \equiv -1$ olur, dolayısıyla $5^4 \cdot 2^{28} \equiv 1$ olur. Sonra $5^4 \equiv -2^4$ denkliğini kullanın.)
3. Birbirinden farklı $2^{2^j} + 1$ ve $2^{2^k} + 1$ sayılarının aralarında asal olduğunu gösterin.
:::

::: exercise exr:rcc-countable {level=3}
Çizimleri listeleyerek çizilebilir sayılar kümesinin sayılabilir olduğunu ispatlayın. Bundan, bazı gerçek sayıların çizilebilir olmadığı sonucuna varın. Sonra çizilebilir sayılar cisminin $\mathbb{Q}$ üzerinde sonlu bir genişleme olmadığını, ama her elemanının cebirsel olduğunu gösterin.
:::

::: exercise exr:rcc-wantzel {level=4 source=wantzel1837}
Wantzel'in 1837 tarihli makalesinde cisimler ve genişleme dereceleri yoktur. Makale denklemlerle ve karekök zincirleriyle çalışır.

1. Rasyonel katsayılı bir denklemin bir kökünün, her biri öncekilerden kurulan bir sayının karekökü olan, uzunluğu $n$ olan bir karekök zinciriyle verildiğini varsayın. Zincirin bir ikinci dereceden genişlemeler kulesi verdiğini ve kökün indirgenemez denkleminin derecesinin $2^n$ sayısını böldüğünü gösterin. Bu, onun dilinde @thm:rcc-wantzel ifadesidir.
2. Bunu $x^3 - 2 = 0$ denklemine ve $a = \cos 3\theta$ olmak üzere $4x^3 - 3x - a = 0$ denklemine uygulayın. Bu kübik denklemin $a = \pm\frac12, \pm\frac14, \pm\frac34$ için rasyonel kökü olmadığını, $a = \pm\frac{11}{16}$ için ise olduğunu gösterin. @exr:rcc-trisect-some ile karşılaştırın.
3. @lem:rcc-prime-power yardımıyla, $p$ asal olmak üzere düzgün $p$-genin çizilebilir olması için $p - 1$ sayısının 2'nin bir kuvveti olması gerektiğini ve $p$ tek sayı olan bir asal iken düzgün $p^2$-genin hiçbir zaman çizilebilir olmadığını gösterin.
:::

::: exercise exr:rcc-gauss {level=4 source=gauss1801}
Gauss, Disquisitiones Arithmeticae kitabının son kısmında, $n$ sayısı 2'nin bir kuvveti ile $2^m + 1$ biçimindeki birbirinden farklı asalların çarpımı olduğunda düzgün $n$-genin çizilebileceğini belirtir. Ayrıca başka hiçbir $n$ için çizilemeyeceğini de ileri sürer, ama bunun ispatını yayımlamaz.

1. $n \leq 300$ için onun listesini @exr:rcc-polygon-list alıştırmasındaki programla kontrol edin.
2. Gauss'un ispatlamadığı iddianın @thm:rcc-polygon-necessary olduğunu gösterin.
3. $\zeta = e^{2\pi i/17}$ olsun ve $S = \{1, 2, 4, 8, 9, 13, 15, 16\}$, 17 modülünde sıfırdan farklı kareler kümesi olsun. $\sum_{k \in S}\zeta^k$ toplamının ve öbür sekiz sıfırdan farklı kalan sınıfı üzerinden alınan $\zeta^k$ toplamının $x^2 + x - 4$ polinomunun kökleri olduğunu gösterin. Bu, Gauss'un 17-gen çizimindeki ilk adımdır.
:::
