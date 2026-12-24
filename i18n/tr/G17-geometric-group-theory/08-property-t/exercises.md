---
title: Alıştırmalar
source: content/G17-geometric-group-theory/08-property-t/exercises.md
source_hash: "5daa0a60"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:kazh-integers {level=1}
$\theta \in \mathbb{R}$ için $k \in \mathbb{Z}$ elemanı $\mathbb{C}$ üzerinde $e^{ik\theta}$ ile çarpma olarak etki etsin. $S \subseteq \mathbb{Z}$ sonlu ve $\varepsilon > 0$ olsun. Öyle bir $\theta$ bulun ki $v = 1$ vektörü $(S, \varepsilon)$-değişmez olsun ve hiçbir $\neq 0$ vektörü sabit kalmasın.
:::

::: exercise exr:kazh-free {level=1}
$F_2$'nin (T) özelliğine sahip olmadığını önce bir bölümle, sonra bir ağaç üzerinde etkiyle gösterin.
:::

::: exercise exr:kazh-complete {level=1}
$n \geq 2$ köşeli tam çizgenin boşluğunu hesaplayın. Tam çizgeler neden bir genişletici ailesi oluşturmaz?
:::

::: exercise exr:kazh-constant-one {level=1}
@eq:kazh-zuk-constant ile verilen $\varepsilon$ sayısını $\lambda_1 = 1$ için hesaplayın. Her iki yanında $m \geq 2$ köşe olan tam iki parçalı çizge için $\lambda_1 = 1$ olduğunu gösterin.
:::

::: exercise exr:kazh-generators {level=2}
$(S, \varepsilon)$, $G$'nin bir Kazhdan çifti olsun ve $S'$, $G$'yi üreten sonlu bir küme olsun. Öyle bir $\varepsilon' > 0$ bulun ki $(S', \varepsilon')$ bir Kazhdan çifti olsun.
:::

::: exercise exr:kazh-plane {level=2}
Mertebesi $q \geq 2$ olan bir projektif düzlemin $q^2 + q + 1$ noktası ve bir o kadar doğrusu vardır. Her doğruda $q + 1$ nokta vardır, her nokta $q + 1$ doğru üzerindedir ve herhangi iki nokta tek bir doğru üzerindedir. Her noktayı, üzerinde bulunduğu doğrularla birleştirin. Bu çizge için $A$'nın özdeğerlerini bulun ve $\lambda_1 > \frac12$ olduğunu gösterin.
:::

::: exercise exr:kazh-index {level=2}
$H$, (T) özelliğine sahip bir $G$ grubunun sonlu indeksli bir alt grubu olsun. $H$'nin (T) özelliğine sahip olduğunu gösterin. İpucu: $H$, $\mathcal{H}$ üzerinde $\alpha$ ile etki etsin ve $h \in H$ için $f(gh) = \alpha(h)^{-1}f(g)$ koşulunu sağlayan $f \colon G \to \mathcal{H}$ dönüşümlerine bakın.
:::

::: exercise exr:kazh-one-end {level=2}
(T) özelliğine sahip sonsuz bir grubun tek bir ucu olduğunu gösterin.
:::

::: exercise exr:kazh-extension {level=3}
$N$, $G$'nin bir normal alt grubu olsun. $N$ ve $G/N$ (T) özelliğine sahipse $G$'nin de bu özelliğe sahip olduğunu gösterin.
:::

::: exercise exr:kazh-embedding {level=3}
$\Gamma$; $n$ köşesi, her köşesinde $d \geq 2$ ayrıtı ve $\lambda_1$ boşluğu olan sonlu bağlantılı bir çizge olsun. $\varphi$, bu çizgenin köşelerini bir Hilbert uzayına, bütün $x, y$ için $a\,d(x, y) \leq \|\varphi(x) - \varphi(y)\| \leq b\,d(x, y)$ olacak şekilde götürsün; burada $a > 0$. $d^{r+1} \leq \frac n2$ koşulunu sağlayan her $r \geq 1$ tam sayısı için $\frac ba \geq r\sqrt{\lambda_1/2}$ olduğunu gösterin. Bu, bir genişletici ailesi hakkında ne söyler?
:::

::: exercise exr:kazh-free-pair {level=3}
$F \subseteq SL(2, \mathbb{Z})$, $u^2$ ile $l^2$'nin ürettiği grup olsun. Bu grup @ex:hypg-sanov gereğince serbesttir. $(\{ e_1, e_2, u^2, l^2 \}, \frac15)$ ikilisinin $(\mathbb{Z}^2 \rtimes F, \mathbb{Z}^2)$ için bir Kazhdan çifti olduğunu gösterin.
:::

::: exercise exr:kazh-explicit {level=4 source=shalom1999}
@thm:kazh-relative içindeki $\frac15$ yerine $\sin 15^\circ = \frac{\sqrt6 - \sqrt2}{4} = 0.2588$ yazılabileceğini gösterin. İpucu: ölçülerin yerine kümelere karşılık gelen izdüşümleri koyun ve bir vektörün ayrık kümelerdeki parçalarının ortogonal olduğunu kullanın.
:::

::: exercise exr:kazh-frobenius {level=2 compute=true}
$G$, $a^7 = t^3 = 1$ ve $tat^{-1} = a^2$ olmak üzere $a$ ile $t$'nin ürettiği $21$ elemanlı grup olsun ve $S = \{ a, a^{-1}, t, t^{-1} \}$ olsun. $\Delta^2 - \varepsilon\Delta$ elemanının $\mathbb{R}[G]$ içinde bir kareler toplamı olduğu en büyük $\varepsilon$'u bulun. Sonra @alg:kazh-squares algoritmasını $\varepsilon = 1.835$ ve $10^2$, $10^3$ ve $10^6$ paydalarıyla kullanın. Hangi $\varepsilon'$ sayıları ispatlanmış olur?
:::

::: exercise exr:kazh-lean-gap {level=2 lean=true}
Yedi üreteçli grup için @cor:kazh-triangular sonucunun varsayımı $\frac12 < 1 - \frac{\sqrt2}{3}$ eşitsizliğidir. Bunu Lean'de ispatlayın.
:::

## Konuşalım

1. Bütün elemanları bir vektörü az hareket ettiren bir grubun neden bir vektörü sabit bırakması gerektiğini formül kullanmadan açıklayın.
2. Bir arkadaşınız $SL(3, \mathbb{Z}/p)$'nin boşluğunu on tane $p$ asalı için hesaplıyor ve bunun $SL(3, \mathbb{Z})$ için (T) özelliğini ispatladığını söylüyor. Ne cevap verirsiniz?
