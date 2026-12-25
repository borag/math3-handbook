---
title: Parçalanma cisimleri
source: content/A5-galois-theory/02-splitting-fields/03-splf-splitting.md
source_hash: "9038dc60"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@thm:splf-existence içindeki cisim, $f$'nin bütün köklerini içerir ve köklerin zorunlu kılmadığı hiçbir şeyi içermez. Bu tür cisimlere bir ad verilir.

::: definition def:splf-splitting-field (Parçalanma cismi)
$f \in K[x]$ polinomunun derecesi $n \geq 1$ olsun. $f$, $L$ üzerinde $c(x - \alpha_1) \cdots (x - \alpha_n)$ biçiminde parçalanıyorsa ve $L = K(\alpha_1, \dots, \alpha_n)$ ise $L/K$ genişlemesine $f$'nin $K$ üzerindeki **parçalanma cismi** (splitting field) denir.
:::

::: lean def:splf-splitting-field
:::

Demek ki @thm:splf-existence, her $f$ için bir parçalanma cismi olduğunu söyler. $f$ büyük bir $M \supseteq K$ cismi üzerinde zaten parçalanıyorsa, $\alpha_1, \dots, \alpha_n$ kökleri $M$ içindedir ve $K(\alpha_1, \dots, \alpha_n) \subseteq M$ bir parçalanma cismidir. $K = \mathbb{Q}$ için her zaman $M = \mathbb{C}$ alırız, çünkü cebirin temel teoremine göre her polinom $\mathbb{C}$ üzerinde parçalanır. Bir $L$ parçalanma cismi, aynı zamanda $f$'nin parçalandığı en küçük cisimdir: $f$, $K \subseteq E \subseteq L$ koşulunu sağlayan bir $E$ üzerinde parçalanıyorsa $E$ bütün kökleri içerir, dolayısıyla $E = L$ olur.

::: proposition prop:splf-degree-bound (Bir parçalanma cisminin derecesi)
$L$, $n$ dereceli $f \in K[x]$ polinomunun bir parçalanma cismi olsun. O zaman $L/K$ sonludur ve $[L : K] \le n!$ olur. $f$'nin $d$ dereceli bir indirgenemez çarpanı varsa $d$, $[L : K]$ sayısını böler.
:::

::: proof
Sınır, @thm:splf-existence içindeki ikinci iddiadır. $p$, $d$ dereceli bir indirgenemez çarpan ise @prop:splf-split-factors gereğince $p$, $L$ üzerinde parçalanır, bu yüzden $p$'nin $L$ içinde bir $\alpha$ kökü vardır. $\alpha$'nın minimal polinomu, $p$'nin baş katsayısına bölünmüş hâlidir, dolayısıyla $[K(\alpha) : K] = d$ olur ve @cor:fext-degree-divides gereğince $d$, $[L : K]$ sayısını böler.
:::

::: lean prop:splf-degree-bound
:::

$L$ içindeki her eleman $K$ üzerinde cebirselse $L/K$ genişlemesine **cebirsel genişleme** (algebraic extension) denir. Sonlu bir genişleme cebirseldir (@thm:fext-finite-algebraic). Yani bir parçalanma cismi, sonlu dereceli bir cebirsel genişlemedir. Cebirsel sayılar cismi $\overline{\mathbb{Q}}$, $\mathbb{Q}$ üzerinde cebirseldir ve sonlu değildir.

## Q üzerinde altı parçalanma cismi

Aşağıdaki örnekler bu cildin temel malzemesidir. Dereceleri, $n!$ sınırının yanında @fig:splf-degrees içinde çizilmiştir.

::: figure fig:splf-degrees {fig=a5-splf-degrees width=0.95}
Altı polinomun parçalanma cisimlerinin $\mathbb{Q}$ üzerindeki dereceleri, çubuklar olarak. @prop:splf-degree-bound içindeki $n!$ sınırı her çubukta bir çentikle işaretlenmiştir. Yalnızca $x^2 - 2$ ve $x^3 - 2$ sınıra ulaşır.
:::

::: example ex:splf-six (Altı parçalanma cismi)
1. $x^2 - 2$ polinomunun kökleri $\pm\sqrt 2$'dir ve parçalanma cismi 2. dereceden $\mathbb{Q}(\sqrt 2)$ cismidir.
2. $x^3 - 2$ polinomunun kökleri, $\theta = \sqrt[3]{2}$ olmak üzere $\theta, \omega\theta, \omega^2\theta$'dır. Parçalanma cismi $\mathbb{Q}(\theta, \omega\theta, \omega^2\theta) = \mathbb{Q}(\theta, \omega)$ olup derecesi 6'dır (@ex:fext-cbrt2-omega).
3. $x^4 - 2$ polinomunun kökleri, $\delta = \sqrt[4]{2}$ olmak üzere $\pm\delta$ ve $\pm i\delta$'dır. Parçalanma cismi $\delta$'yı ve $i = i\delta/\delta$ sayısını içerir, dolayısıyla $\mathbb{Q}(\delta, i)$ cismidir. Derecesinin 8 olduğunu @exr:splf-x4-minus-2 gösterir.
4. $p$ bir asal sayı ve $\zeta = e^{2\pi i/p}$ olsun. $x^p - 1$ polinomunun kökleri $1, \zeta, \dots, \zeta^{p-1}$ kuvvetleridir, bu yüzden parçalanma cismi $\mathbb{Q}(\zeta)$ cismidir. $x^p - 1 = (x - 1)\Phi_p$ ve $\Phi_p = x^{p-1} + \dots + x + 1$ indirgenemez olduğundan (A4, @prop:irrt-cyclotomic-prime) derecesi $p - 1$'dir.
5. $x^4 + 1$: @ex:splf-x4-plus-1 örneğine bakın. Parçalanma cismi $\mathbb{Q}(i, \sqrt 2)$ olup derecesi 4'tür.
6. $x^3 - 3x + 1$: @ex:splf-cubic-one-root örneğine bakın. Parçalanma cisminin derecesi 3'tür.
:::

$x^4 - 2$ polinomunun kökleri düzlemde bir kare oluşturur (@fig:splf-x4-minus-2-roots). Parçalanma cismi, gerçek bir $\delta$ köküyle ve bir köşeyi sonrakine taşıyan çeyrek dönüş $i$ ile üretilir.

::: figure fig:splf-x4-minus-2-roots {fig=a5-splf-x4-minus-2-roots width=0.55}
$x^4 - 2$ polinomunun $\delta = \sqrt[4]{2}$ olmak üzere dört kökü $\pm\delta$ ve $\pm i\delta$, yarıçapı $\delta$ olan çember üzerindeki bir karenin köşelerindedir. İki köşe $\mathbb{R}$ içinde yer alır. $i$ ile çarpma kareyi çeyrek tur döndürür ve her kökü sonrakine taşır.
:::

## 8. dereceden birim kökler

$\zeta = e^{2\pi i/8} = (1 + i)/\sqrt 2$ olsun. O zaman $\zeta^4 = e^{\pi i} = -1$ olur, yani $\zeta$, $x^4 + 1$ polinomunun bir köküdür. Dört kök, üssü tek sayı olan $\zeta, \zeta^3, \zeta^5, \zeta^7$ kuvvetleridir ve birim çember üzerindeki bir karenin köşeleridir (@fig:splf-x4-plus-1).

::: figure fig:splf-x4-plus-1 {fig=a5-splf-x4-plus-1 width=0.9}
Solda: $x^4 + 1$ polinomunun $\zeta, \zeta^3, \zeta^5, \zeta^7$ kökleri birim çember üzerinde, $\zeta = e^{2\pi i/8}$ ile; üssü çift sayı olan kuvvetler $\pm 1, \pm i$ ise içi boş noktalarla gösterilmiştir. Sağda: $\mathbb{Q}(\zeta) = \mathbb{Q}(i, \sqrt 2)$ cismi ve 2. dereceden üç alt cismi; her birinin $\zeta$'dan gelen elemanı yazılmıştır.
:::

::: example ex:splf-x4-plus-1 (x⁴ + 1 polinomunun parçalanma cismi)
Parçalanma cismi $\mathbb{Q}(\zeta)$ cismidir, çünkü diğer kökler $\zeta$'nın kuvvetleridir. $\mathbb{Q}(\zeta) = \mathbb{Q}(i, \sqrt 2)$ olduğunu gösterelim. Önce $\zeta^2 = i$ olur ve $\zeta^7 = \zeta^{-1} = \overline\zeta$ olduğundan $\zeta + \zeta^7 = \zeta + \overline{\zeta} = 2\cos(\pi/4) = \sqrt 2$ bulunur. Demek ki $i$ ve $\sqrt 2$, $\mathbb{Q}(\zeta)$ içindedir. Tersine, $\zeta = (1 + i)/\sqrt 2$ sayısı $\mathbb{Q}(i, \sqrt 2)$ içindedir. $\mathbb{Q}(\sqrt 2) \subset \mathbb{R}$ cismi $i$'yi içermediği için $\mathbb{Q}(i, \sqrt 2)$ cisminin derecesi 4'tür. Bu yüzden $x^4 + 1$, $\zeta$'nın minimal polinomudur ve $\mathbb{Q}$ üzerinde indirgenemezdir. 2. dereceden üç alt cisim $\mathbb{Q}(i)$, $\mathbb{Q}(\sqrt 2)$ ve $\mathbb{Q}(i\sqrt 2)$'dir; burada $i\sqrt 2 = \zeta + \zeta^3$ olur.
:::

## Üç gerçek köklü bir kübik

::: example ex:splf-cubic-one-root (Kökleri tek bir kökün polinomları olan bir kübik)
$f = x^3 - 3x + 1$ olsun. $f(1) = -1$ ve $f(-1) = 3$ olduğundan rasyonel kökü yoktur, bu yüzden $\mathbb{Q}$ üzerinde indirgenemezdir. $x = 2\cos\phi$ koyalım. $\cos 3\phi = 4\cos^3\phi - 3\cos\phi$ özdeşliği şunu verir:
$$ f(2\cos\phi) = 2\cos 3\phi + 1 , $$
ve bu ifade $\cos 3\phi = -1/2$ olduğunda sıfır olur. Böylece kökler şunlardır:
$$ r_1 = 2\cos\tfrac{2\pi}{9}, \qquad r_2 = 2\cos\tfrac{4\pi}{9}, \qquad r_4 = 2\cos\tfrac{8\pi}{9} , $$
yaklaşık değerleri $1.532$, $0.347$ ve $-1.879$ olur. Şimdi $(2\cos\phi)^2 - 2 = 2\cos 2\phi$ olur. Buradan $r_1^2 - 2 = r_2$, $r_2^2 - 2 = r_4$ ve $r_4^2 - 2 = 2\cos\frac{16\pi}{9} = r_1$ bulunur. Her kök, diğer her kökün bir polinomudur, bu yüzden parçalanma cismi $\mathbb{Q}(r_1)$ cismidir. Bu cismin derecesi 3'tür, yani $3! = 6$ sınırının yarısıdır.
:::

$x^3 - 2$ ile $x^3 - 3x + 1$ arasındaki fark gerçek kök sayısı değildir. Bölüm 10 bunun diskriminant olduğunu gösterir: $x^3 - 2$ için $-108$, $x^3 - 3x + 1$ için ise bir kare olan $81 = 9^2$.

::: check chk:splf-splitting
1. $x^4 - 5x^2 + 6$ polinomunun $\mathbb{Q}$ üzerindeki parçalanma cismini ve derecesini bulun.
2. $x^3 - 1$ polinomunun $\mathbb{Q}$ üzerindeki parçalanma cismi nedir? $x^4 - 1$ polinomununki nedir?
3. $\mathbb{R}$, $\mathbb{Q}$'nun bir cebirsel genişlemesi midir? $\mathbb{C}$, $\mathbb{R}$'nin bir cebirsel genişlemesi midir?
4. $1.532^2 - 2 \approx 0.347$ olduğunu sayısal olarak kontrol edin.
:::
