---
title: "Weyl teoremi"
source: content/N12-spectral-theory/08-essential-spectrum/04-essp-weyl.md
source_hash: "355c70dd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kompakt bir operatör, $0$'a zayıf yakınsayan bir diziyi $0$'a yakınsayan bir diziye götürür (@prop:fred-weak-to-norm). Demek ki kompakt bir pertürbasyon, bir tekil Weyl dizisi boyunca $(A - \lambda) x_n$'yi $0$'a yakınsayan terimler kadar değiştirir ve esas spektrumu korur. Sınırsız $A$ için pertürbasyonun yalnızca $A$'ya göre kompakt olması gerekir.

::: definition def:essp-relatively-compact (Göreli kompakt pertürbasyon)
$A$ öz-eşlenik olsun ve $B$, $D(A) \subset D(B)$ olan bir operatör olsun. $B (A - i)^{-1}$ kompaktsa $B$'ye $A$'nın bir **göreli kompakt pertürbasyon**u (relatively compact perturbation) ya da $A$'ya göre göreli kompakt denir.
:::

O zaman @prop:fred-ideal önermesinin 2. maddesi gereğince her $z \in \rho(A)$ için $B (A - z)^{-1}$ kompakttır; bunu aşağıda ayrıca belirtmeden kullanıyoruz. Çünkü $B (A - z)^{-1} = B (A - i)^{-1} \cdot (A - i)(A - z)^{-1}$'dir ve $(A - i)(A - z)^{-1} = I + (z - i)(A - z)^{-1}$ sınırlıdır. Demek ki kompakt bir $B$ operatörü göreli kompakttır.

::: theorem thm:essp-weyl (Esas spektrum üzerine Weyl teoremi)
1. $A$ ve $C$ öz-eşlenik olsun ve $(A - i)^{-1} - (C - i)^{-1}$ kompakt olsun. O zaman $\sigma_{ess}(C) = \sigma_{ess}(A)$'dır.
2. $A$ öz-eşlenik olsun, $B$, $A$'ya göre göreli kompakt olsun ve $C = A + B$, $D(A)$ üzerinde öz-eşlenik olsun. O zaman $\sigma_{ess}(C) = \sigma_{ess}(A)$'dır.
:::

Bu teoreme **esas spektrum üzerine Weyl teoremi** (Weyl's theorem on the essential spectrum) denir [@weyl1909].

::: proof
*Madde 1.* Varsayım $A$ ve $C$'ye göre simetriktir, dolayısıyla $\sigma_{ess}(A) \subset \sigma_{ess}(C)$ olduğunu göstermek yeter. $\lambda \in \sigma_{ess}(A)$ olsun, $(x_n)$, $\lambda$ için bir Weyl dizisi olsun (@thm:essp-weyl-criterion) ve $K = (A - i)^{-1} - (C - i)^{-1}$ olsun. $x \in D(A)$ için
$$ (A - i)^{-1} x - \frac{x}{\lambda - i} = \frac{1}{\lambda - i} (A - i)^{-1} (\lambda - A) x , $$
ve $\lVert (A - i)^{-1} \rVert \le 1$'dir, dolayısıyla $\lVert (A - i)^{-1} x_n - (\lambda - i)^{-1} x_n \rVert \le \lVert (A - \lambda) x_n \rVert \to 0$'dır. Ayrıca @prop:fred-weak-to-norm gereğince $K x_n \to 0$'dır. $y_n = (C - i)^{-1} x_n \in D(C)$ olsun. O zaman
$$ y_n - \frac{x_n}{\lambda - i} = \Big( (A - i)^{-1} x_n - \frac{x_n}{\lambda - i} \Big) - K x_n \to 0 , \qquad (C - \lambda) y_n = x_n - (\lambda - i) y_n \to 0 . $$
Demek ki $\lVert y_n \rVert \to |\lambda - i|^{-1} > 0$'dır. Ayrıca her $w$ için $\langle w, y_n \rangle = \langle ((C - i)^{-1})^* w, x_n \rangle \to 0$ olduğundan $y_n \rightharpoonup 0$'dır. Büyük $n$ için $z_n = y_n / \lVert y_n \rVert$ vektörleri $C$ ve $\lambda$ için bir tekil Weyl dizisi oluşturur ve @thm:essp-weyl-criterion gereğince $\lambda \in \sigma_{ess}(C)$'dir.

*Madde 2.* $y \in \mathcal{H}$ için $x = (A - i)^{-1} y \in D(A) = D(C)$ alın. O zaman $(C - i) x - (A - i) x = B x$'tir ve $(C - i)^{-1}$'i uygulamak şunu verir:
$$ (A - i)^{-1} y - (C - i)^{-1} y = (C - i)^{-1} B (A - i)^{-1} y . $$ {#eq:essp-resolvent-difference}
Sağ taraf sınırlı bir operatör ile kompakt bir operatörün çarpımıdır, dolayısıyla 1. madde uygulanır.
:::

Ayrık spektrum tümüyle değişebilir: kompakt bir $B$, $\sigma_{ess}$'in dışında özdeğerler ekleyebilir, çıkarabilir ve onları hareket ettirebilir (@fig:essp-weyl).

::: figure fig:essp-weyl {fig=n12-essp-weyl width=0.95}
$\ell^2(\mathbb{Z})$ üzerindeki $(A u)(n) = u(n + 1) + u(n - 1)$ serbest Jacobi operatörünün ve sonlu ranklı üç $B$ operatörü için $A + B$'nin spektrumları: $B = -2 \delta_0$, $B = 3 \delta_0 - 3 \delta_{10}$ ve $B = -\delta_0 - \delta_1$; burada $\delta_m$, $\{m\}$'nin gösterge fonksiyonuyla çarpmadır. Her satırın esas spektrumu $[-2, 2]$'dir (kalın). Onun dışındaki özdeğerler farklıdır: önce $-2\sqrt2$, sonra $\pm \sqrt{13}$ yakınında iki özdeğer, sonra bir özdeğer, $-\frac52$.
:::

::: corollary cor:essp-compact-resolvent (Kompakt rezolvent)
$A$ sonsuz boyutlu bir uzayda öz-eşlenik olsun. O zaman $A$'nın rezolventi ancak ve ancak $\sigma_{ess}(A) = \emptyset$ ise kompakttır. Özel olarak, $A$'nın rezolventi kompaktsa ve $B$, @thm:essp-weyl teoreminin 2. maddesindeki gibiyse $A + B$'nin rezolventi kompakttır.
:::

İspat @exr:essp-compact-resolvent alıştırmasıdır. Karşıtı için: bir $[-N, N]$ aralığı $\sigma(A)$ ile sonlu sayıda noktada kesişir, dolayısıyla $(A - i)^{-1} E([-N, N])$ sonlu ranklıdır. Geri kalanın normu $\lVert (A - i)^{-1} E(\mathbb{R} \setminus [-N, N]) \rVert \le \sup_{|t| > N} |t - i|^{-1} = (1 + N^2)^{-1/2}$'yi sağlar, dolayısıyla $(A - i)^{-1}$ sonlu ranklı operatörlerin bir norm limitidir ve @prop:fred-ideal önermesinin 1. maddesi gereğince kompakttır.

::: example ex:essp-diagonal-weyl (Kompakt bir köşegen operatör)
@ex:essp-parts örneğindeki gibi $A e_n = \frac1n e_n$ olsun. O zaman $A$ kompakttır: birim yuvarın görüntüsü, $e_1, \ldots, e_N$'ye kesme altındaki görüntüsüne en çok $\frac{1}{N + 1}$ uzaklıkta yatar; bu ikincisi boyutu $N$ olan bir uzayda sınırlı bir kümedir, dolayısıyla tümüyle sınırlıdır. Demek ki $A = 0 + A$, sıfır operatörünün kompakt bir pertürbasyonudur. Sonsuz boyutlu bir uzayda sıfır operatörünün sonsuz katlı $0$ özdeğeri vardır, dolayısıyla $\sigma_{ess}(0) = \{0\}$'dır ve @thm:essp-weyl yeniden $\sigma_{ess}(A) = \{0\}$ verir. Aynı argüman her kompakt öz-eşlenik $T$ için $\sigma_{ess}(T) = \{0\}$ olduğunu gösterir (@exr:essp-compact).
:::

::: check chk:essp-weyl
1. $A$ öz-eşlenik, $B$ sınırlı ve öz-eşlenik olsun. $A + B$ neden $D(A)$ üzerinde öz-eşleniktir? $B$ sonlu ranklıysa @thm:essp-weyl teoreminin 2. maddesi neden uygulanır?
2. @fig:essp-weyl içinde $-2\delta_0$ potansiyeli, $u(n) = r^{|n|}$ özvektörüyle $-2\sqrt2$ özdeğerini verir. $r$'yi bulun.
:::
