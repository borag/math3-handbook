---
title: Alıştırmalar
source: content/A5-galois-theory/10-computing-galois-groups/exercises.md
source_hash: "83f439bb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:cgal-x3-9x-9 {level=1}
$x^3 - 9x + 9$ polinomunun $\mathbb{Q}$ üzerinde indirgenemez olduğunu gösterin, diskriminantını hesaplayın ve Galois grubunu bulun. Kaç gerçek kökü vardır?
:::

::: exercise exr:cgal-x3-3x-3 {level=1}
$x^3 - 3x + 3$ polinomunun diskriminantını hesaplayın. Galois grubunu $\mathbb{Q}$ üzerinde ve $\mathbb{Q}(\sqrt{-15})$ üzerinde bulun.
:::

::: exercise exr:cgal-x3-2-patterns {level=1}
$x^3 - 2$ polinomunu 17, 19 ve 43 modülünde çarpanlarına ayırın. Her durumda Frobenius permütasyonunun devir tipini söyleyin ve bu permütasyonun $S_3$ içinde olduğunu kontrol edin.
:::

::: exercise exr:cgal-x4-plus-3 {level=1}
$x^4 + 3$ polinomunun kübik rezolventini ve diskriminantını bulun. Galois grubunu bulmak için @alg:cgal-quartic algoritmasını kullanın.
:::

::: exercise exr:cgal-x4-5x-5 {level=2}
$x^4 + 5x + 5$ polinomunun $\mathbb{Q}$ üzerinde indirgenemez olduğunu ve Galois grubunun $C_4$ olduğunu gösterin. (Diskriminantı $5^3 \cdot 11^2$'dir.)
:::

::: exercise exr:cgal-cyclic-cubic-7 {level=2}
$c_k = 2\cos(2\pi k/7)$ olsun. $c_1, c_2, c_3$ sayılarının $x^3 + x^2 - 2x - 1$ polinomunun kökleri olduğunu ve $c_1^2 - 2 = c_2$ olduğunu gösterin. Bu kübik polinomun grubunun diskriminant kullanmadan $A_3$ olduğunu çıkarın ve @ex:cgal-cubic-discriminants örneğindeki $\Delta = 49$ ile karşılaştırın.
:::

::: exercise exr:cgal-c3-c3 {level=2}
$f_1 = x^3 + x^2 - 2x - 1$ ve $f_2 = x^3 - 3x + 1$, parçalanma cisimleri $L_1$ ve $L_2$ olan polinomlar olsun. Resültantları $-1$'dir. $L_1 \neq L_2$ olduğunu göstermek için 13 modülündeki çarpanlarına ayrılışları kullanın: $f_1 \equiv (x + 3)(x + 5)(x + 6)$ olur, $f_2$ ise indirgenemezdir. $f_1f_2$ polinomunun grubunun $C_3 \times C_3$ olduğunu çıkarın.
:::

::: exercise exr:cgal-a4-patterns {level=2}
$x^4 + 8x + 12$ polinomunun $p \geq 5$ olan her $p$ asalı için $p$ modülünde neden indirgenebilir olduğunu açıklayın. Hangi örüntüler ortaya çıkar ve hangi yoğunluklarla?
:::

::: exercise exr:cgal-guess-from-shares {level=2 compute=true}
@ex:cgal-quartic-groups içindeki beş dördüncü dereceden polinomun örüntülerini ilk 2000 asal üzerinde saymak için `examples/A5/galoisgroup` paketindeki `Shares` fonksiyonunu kullanın. Her biri için devir tiplerinin payları en yakın olan grubu tahmin edin ve tahmini `Group` fonksiyonunun sonucuyla karşılaştırın. `TestGuessFromShares` testi bunu yapar.
:::

::: exercise exr:cgal-lean-cubic-disc {level=2 lean=true}
Mathlib, $ax^3 + bx^2 + cx + d$ kübik polinomunu dört alanlı bir `Cubic` yapısı olarak, diskriminantını, yani `Cubic.discr` ifadesini ise @prop:cgal-cubic-formula önermesindeki formülle tanımlar. $x^3 - 3x + 1$ polinomunun diskriminantının 81 olduğunu ispatlayın.

```lean
example : (⟨1, 0, -3, 1⟩ : Cubic ℚ).discr = 81 := by
  sorry
```
:::

::: lean exr:cgal-lean-cubic-disc
:::

::: exercise exr:cgal-biquadratic {level=3}
$f = x^4 + bx^2 + d \in \mathbb{Q}[x]$ indirgenemez olsun. $R = (x - b)(x^2 - 4d)$ ve $\Delta(f) = 16d(b^2 - 4d)^2$ olduğunu gösterin. $f$ polinomunun grubunun, $d$ bir kare olduğunda $V_4$, $d(b^2 - 4d)$ bir kare olduğunda $C_4$, aksi hâlde $D_4$ olduğunu çıkarın.
:::

::: exercise exr:cgal-trinomial {level=3}
Şunu gösterin:
$$ \Delta(x^n + ax + b) = (-1)^{n(n-1)/2}\big(n^nb^{n-1} + (-1)^{n-1}(n - 1)^{n-1}a^n\big) . $$
(Bir $\alpha$ kökü için $\alpha f'(\alpha) = -(n - 1)a\alpha - nb$ olduğunu gösterin ve çarpımı kökler üzerinden alın.) $n = 2, 3$ durumlarını kontrol edin.
:::

::: exercise exr:cgal-sn-every-n {level=3}
$n \geq 4$ olsun. Derecesi $n$ ve grubu $S_n$ olan monik bir $f \in \mathbb{Z}[x]$ bulunduğunu aşağıdaki adımlarla gösterin. Derecesi $n$ olan ve şu biçimde çarpanlarına ayrılan monik $f_2, f_3, f_5$ polinomlarını seçin. 2 modülünde $f_2$ indirgenemezdir. 3 modülünde $f_3$, bir doğrusal çarpan ile derecesi $n - 1$ olan indirgenemez bir çarpanın çarpımıdır. 5 modülünde $f_5$, indirgenemez bir ikinci dereceden çarpan ile dereceleri tek sayı olan, birbirinden farklı indirgenemez çarpanların çarpımıdır. $f = -15f_2 + 10f_3 + 6f_5$ alın.

1. $f$ polinomunun monik olduğunu ve $p = 2, 3, 5$ için $f \equiv f_p \pmod p$ olduğunu gösterin.
2. $G$ grubunun geçişli olduğunu ve bir $(n - 1)$-devir ile bir transpozisyon içerdiğini gösterin.
3. Bu iki elemanı içeren, $S_n$ içindeki geçişli bir alt grubun $S_n$ olduğunu gösterin.
:::

::: exercise exr:cgal-q8 {level=3}
$u = (2 + \sqrt 2)(3 + \sqrt 3)$, $K = \mathbb{Q}(\sqrt 2, \sqrt 3)$ ve $a = \sqrt u$ olsun.

1. $u$ sayısının $K$ içinde bir kare olmadığını, dolayısıyla $L = K(a)$ cisminin derecesinin 8 olduğunu gösterin.
2. $u$ sayısının $\mathbb{Q}$ üzerindeki eşleniklerinin $L$ içinde kare olduğunu, dolayısıyla $L/\mathbb{Q}$ genişlemesinin bir Galois genişlemesi olduğunu gösterin. ($u\,s(u)$ çarpımını hesaplayın. Burada $s$, $\sqrt 2$'nin işaretini değiştirir.)
3. $\operatorname{Gal}(L/\mathbb{Q})$ içinde $\sqrt 2$ ya da $\sqrt 3$ sayısını yerinden oynatan her elemanın mertebesinin 4 olduğunu ve karesinin $a \mapsto -a$ olduğunu gösterin. Grubun $Q_8$ olduğunu çıkarın.
:::

::: exercise exr:cgal-stickelberger {level=3}
$f \in \mathbb{Z}[x]$ derecesi $n$ olan monik bir polinom, $p$ de $p \nmid \Delta(f)$ koşulunu sağlayan ve tek sayı olan bir asal olsun. $r$, $f$ polinomunun $p$ modülündeki indirgenemez çarpanlarının sayısı olsun. $\Delta(f)$ sayısının ancak ve ancak $n - r$ çift ise $p$ modülünde bir kare olduğunu gösterin. ($\bar f$ ayrılabilir olduğundan ve $\mathbb{F}_p$ içinde $2 \neq 0$ olduğundan @thm:cgal-discriminant-square ispatı $\mathbb{F}_p$ üzerinde de işler. Bunu $\bar f$ polinomuna uygulayın.) Bunu $x^3 - 2$ ve $p = 5, 7$ için kontrol edin.
:::

::: exercise exr:cgal-frobenius-divisions {level=4 source=frobenius1896}
Frobenius [@frobenius1896], $G$ grubunun elemanlarını eşlenik sınıflarına değil, bölüklere ayırdı. $\langle\sigma\rangle$ ve $\langle\tau\rangle$ eşlenik alt gruplar ise $\sigma, \tau$ elemanları aynı bölükte yer alır. Onun teoremi, Frobenius sınıfı verilen bir bölükte olan asalların yoğunluğunu verir.

1. Bir bölüğün eşlenik sınıflarının birleşimi olduğunu ve bir bölüğün elemanlarının aynı devir tipine sahip olduğunu gösterin.
2. $S_n$ içinde her bölüğün tek bir eşlenik sınıfından ibaret olduğunu gösterin.
3. @ex:cgal-sextic-four içindeki, grubu $C_5$ olan devirli beşinci dereceden polinom için bölükleri ve eşlenik sınıflarını bulun. Chebotarev teoremi, Frobenius teoreminin söylemediği hangi şeyi söyler?
:::

::: exercise exr:cgal-hilbert-x5-x-t {level=4 source=hilbert1892}
Hilbert [@hilbert1892], $x$ ve $t$ değişkenlerine bağlı indirgenemez bir polinomun, $t$'nin birçok rasyonel değeri için indirgenemez kaldığını ispatladı. $f_t = x^5 - x - t$ alın.

1. $f_1 = x^5 - x - 1$ polinomunun grubunun $S_5$ olduğunu, 2 ve 3 modülündeki çarpanlarına ayrılışlarından hareketle gösterin. Diskriminantı $2869 = 19 \cdot 151$'dir.
2. $f_0$ ve $f_{30}$ polinomlarının $\mathbb{Q}$ üzerinde indirgenebilir olduğunu gösterin. Yani bazı $t$ değerleri grubu kaybeder.
:::
