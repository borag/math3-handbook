---
title: "Alıştırmalar"
source: content/G8-riemannian-geometry/07-second-variation/exercises.md
source_hash: "9c41cb61"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:svar-length-four {level=1}
$S^2$ üzerinde uzunluğu $4$ olan bir yay $0.1 \sin\frac{\pi t}{4}$ kadar itiliyor. Uzunluğundaki değişimi $O(\varepsilon^4)$ farkıyla hesaplayın ve kesin uzunluk olan $3.996175$ ile karşılaştırın.
:::

::: exercise exr:svar-sphere-radius {level=1}
$\mathbb{R}^{n+1}$'deki $r$ yarıçaplı küre için @thm:svar-bonnet-myers teoreminin sınırını çapla karşılaştırın.
:::

::: exercise exr:svar-index-seven {level=1}
$S^4$ üzerinde uzunluğu $7$ olan bir jeodeziğin indeksi nedir? Hangi uzunluktan itibaren indeks en az $10$'dur?
:::

::: exercise exr:svar-which {level=1}
$S^1 \times S^3$, $S^2 \times S^2$ ve $T^3$'ten hangilerinin $\operatorname{Ric} > 0$ olan bir metriği vardır?
:::

::: exercise exr:svar-surface {level=2}
$\gamma$, bir yüzey üzerinde uzunluğu $L$ olan birim hızlı bir jeodezik, $E$ onun boyunca $E \perp \gamma'$ olan bir paralel birim alan ve $f(0) = f(L) = 0$ ile $V = fE$ olsun.

1. Uzunluğun ikinci varyasyonunun $\int_0^L (f'^2 - Kf^2) \, dt$ olduğunu gösterin.
2. Yarı eksenleri $1, 1, c$ olan sferoidin ekvatoru üzerinde $K = \frac{1}{c^2}$'dir. Ekvatorun bir yayı hangi uzunluğa kadar yakındaki eğriler arasında en kısadır? Hangi $c$'ler için yarım ekvator en kısa değildir?
:::

::: exercise exr:svar-cut-examples {level=2}
$S^1 \times \mathbb{R}$ silindiri ve $\mathbb{R}P^2$ için $\operatorname{Cut}(p)$'yi bulun. Her iki durumda $M \setminus \operatorname{Cut}(p)$ nedir?
:::

::: exercise exr:svar-cut-symmetric {level=2}
$M$ tam ve bağlantılı olsun ve $q$, $p$'nin $\gamma$ boyunca kesim noktası olsun. $p$'nin, ters çevrilmiş jeodezik boyunca $q$'nun kesim noktası olduğunu gösterin.
:::

::: exercise exr:svar-quotients {level=2}
$\Gamma \ne \{1\}$, $S^n$'nin, $n \ge 2$, içinde yalnızca $1$'in sabit noktaları olan sonlu bir izometri grubu olsun. $\operatorname{diam}(S^n/\Gamma) < \pi$ olduğunu gösterin. Demek ki $S^n/\Gamma$, @thm:svar-bonnet-myers teoreminin sınırına ulaşmaz.
:::

::: exercise exr:svar-two-closed {level=2}
$K > 0$ olan kompakt ve bağlantılı bir yüzey üzerindeki iki kapalı jeodeziğin ortak bir noktası olduğunu gösterin. Kendileriyle kesişebilirler, dolayısıyla @thm:svar-frankel doğrudan uygulanmaz.
:::

::: exercise exr:svar-ricci-decay {level=3}
$M$ tam ve bağlantılı, $n \ge 2$, $p \in M$, $c > \frac14$ ve $r_0 > 0$ olsun. $p$'ye uzaklığı $r \ge r_0$ olan her noktada $\operatorname{Ric}(v, v) \ge (n - 1) \frac{c}{r^2} |v|^2$ olduğunu varsayın. $M$'nin kompakt olduğunu gösterin. Bir ışın üzerinde $f(t) = \sqrt{t} \sin(\alpha \log\frac{t}{a})$ fonksiyonunu kullanın. @ex:svar-paraboloid ile $c = \frac14$'ün yetmediğini gösterin.
:::

::: exercise exr:svar-weinstein {level=3}
$M$, boyutu çift sayı olan, kesit eğriliği pozitif, kompakt, bağlantılı ve yönlendirilmiş bir manifold olsun. $\varphi$, $M$'nin yönü koruyan bir izometrisi olsun. $\varphi$'nin bir sabit noktası olduğunu gösterin (Weinstein). Bundan @thm:svar-synge teoreminin 1\. maddesini türetin.
:::

::: exercise exr:svar-minimal {level=3}
Ortalama eğrilik vektörü $0$ olan bir hiperyüzeye *minimal* denir. $M$, $v \ne 0$ için $\operatorname{Ric}(v, v) > 0$ olan kompakt ve bağlantılı bir manifold olsun. $M$'nin boş olmayan iki kompakt minimal hiperyüzeyinin ortak bir noktası olduğunu gösterin.
:::

::: exercise exr:svar-cpn-index {level=3}
$\mathbb{C}P^2$'nin bir jeodeziği boyunca bütün eşlenik noktaları katlılıklarıyla bulmak için @ex:jac-cpn örneğini kullanın. $2$ ve $4$ uzunluklarında indeksini ve her uzunluk için bir formül bulun.
:::

::: exercise exr:svar-cut-topology {level=3}
$M$ kompakt ve bağlantılı, $n \ge 2$ ve $p \in M$ olsun.

1. $\operatorname{Cut}(p)$'nin bağlantılı olduğunu gösterin.
2. $\operatorname{Cut}(p)$'nin $M \setminus \{p\}$'nin bir deformasyon retraktı olduğunu gösterin. Demek ki ikisinin homotopi tipi aynıdır.
3. $\operatorname{Cut}(p)$'nin tek bir nokta olduğunu varsayın. $M$'nin $S^n$'ye homeomorf olduğunu gösterin.
:::

::: exercise exr:svar-myers-ricci {level=4 source=myers1941}
Myers, $K$ için bir sınırın yerine $\operatorname{Ric}$ için bir sınır koydu. $M$ tam ve bağlantılı, $n \ge 2$, $k > 0$ olsun.

1. $K \ge k$'nin @eq:svar-ric-bound koşulunu gerektirdiğini ve karşıtının yanlış olduğunu gösterin.
2. $\operatorname{Ric}(\gamma', \gamma') \ge (n - 1)k$ koşulunun yalnızca tek bir $p$ noktasından çıkan birim hızlı $\gamma$ jeodezikleri boyunca sağlandığını varsayın. $M$'nin kompakt ve $\operatorname{diam} M \le 2\pi/\sqrt{k}$ olduğunu gösterin.
3. Tek bir $p$ noktasından çıkan birim hızlı her $\gamma$ jeodeziği için $\int_0^\infty \operatorname{Ric}(\gamma', \gamma') \, dt = \infty$ olduğunu varsayın. $M$'nin kompakt olduğunu gösterin. @eq:jac-radial eşitliğinin izini kullanın.
:::

::: exercise exr:svar-negative-closed {level=4 source=synge1936}
Periyodu $L$ olan bir kapalı jeodezik için $I$'yı $V(L) = V(0)$ olan normal $V$ alanları üzerinde kullanın ve indeksi bunlarla tanımlayın. $M$ kompakt ve bağlantılı bir yüzey olsun.

1. $K < 0$ olsun. Aşikâr olmayan her serbest ilmek homotopi sınıfının, parametrenin kaydırılması farkıyla, tam olarak bir kapalı jeodezik içerdiğini gösterin. Aynı sınıftaki iki kapalı jeodezik için, onları evrensel örtüye yükseltin, $\tilde\gamma_0(u)$ ile $\tilde\gamma_1(u)$'yu bir jeodezikle birleştirin ve onun enerjisini $u$'nun fonksiyonu olarak inceleyin.
2. $K < 0$ olsun. Her kapalı jeodeziğin indeksinin $0$ olduğunu gösterin.
3. $K > 0$ olsun ve $M$ yönlendirilmiş olsun. Hiçbir kapalı jeodeziğin indeksinin $0$ olmadığını gösterin.
:::

::: exercise exr:svar-ellipsoid-index {level=2 compute=true}
@sec:svar-computing kısmındaki elipsoidi ve noktayı ve $\frac{2\pi i}{10}$ ile verilen on yönü alın. Her biri için, $I$'nın $200$ parçalı matrisinin ilk negatif özdeğerini aldığı uzunluğu ikiye bölmeyle bulun. Onu ilk eşlenik noktaya uzaklıkla karşılaştırın.
:::

::: exercise exr:svar-lean {level=2 lean=true}
@eq:svar-myers-sum içindeki son ifadenin $L > \pi/\sqrt{k}$ için negatif olduğunu Lean'de ispatlayın. $n - 1$ çarpanını dışarıda bırakın.

```lean
example (L k : ℝ) (hk : 0 < k) (hL : Real.pi / Real.sqrt k < L) :
    L * (Real.pi ^ 2 / L ^ 2 - k) / 2 < 0 := by
  sorry
```
:::
