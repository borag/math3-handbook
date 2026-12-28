---
title: Çekirdek ve görüntü
source: content/A1-linear-algebra/06-linear-maps/02-kernel-and-image.md
source_hash: "dee3c338"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 4, her matrise iki alt uzay verdi: $A\mathbf{x} = \mathbf{0}$ denkleminin çözümlerinden oluşan sıfır uzayı $N(A)$ ve $A\mathbf{x}$ vektörlerinden oluşan sütun uzayı $C(A)$. Bu iki alt uzay her doğrusal dönüşüm için vardır. Dönüşümün hangi bilgiyi kaybettiğini ve hangi vektörlere ulaşabildiğini söylerler.

::: definition def:kernel (Çekirdek)
$T \colon V \to W$ bir doğrusal dönüşüm olsun. $T$'nin **çekirdek**i (kernel), $T$'nin sıfıra gönderdiği vektörlerin kümesidir:
$$ \ker T = \{\, \mathbf{v} \in V \mid T\mathbf{v} = \mathbf{0} \,\} . $$
:::

::: definition def:image (Görüntü)
$T \colon V \to W$ bir doğrusal dönüşüm olsun. $T$'nin **görüntü**sü (image), $T$'nin aldığı değerlerin kümesidir:
$$ \operatorname{im} T = \{\, T\mathbf{v} \mid \mathbf{v} \in V \,\} . $$
:::

::: lean def:image
:::

Çekirdek $V$ tanım kümesinin içindedir, görüntü ise $W$ değer kümesinin içindedir. Bir $A$ matrisinin dönüşümü için çekirdek sıfır uzayı, görüntü sütun uzayıdır: $\ker A = N(A)$ ve $\operatorname{im} A = C(A)$. Bazı kitaplar görüntüye $T$'nin erimi, bazıları çekirdeğe $T$'nin sıfır uzayı der.

::: proposition prop:kernel-image-subspaces (Çekirdek ve görüntü alt uzaydır)
$T \colon V \to W$ doğrusal olsun. O zaman $\ker T$, $V$'nin bir alt uzayıdır ve $\operatorname{im} T$, $W$'nin bir alt uzayıdır.
:::

::: proof
@thm:subspace-test teoremini kullanırız. @prop:linear-map-rules gereğince $T\mathbf{0} = \mathbf{0}$ olduğundan $\mathbf{0}$ iki kümenin de içindedir. $T\mathbf{u} = \mathbf{0}$ ve $T\mathbf{v} = \mathbf{0}$ ise $T(\mathbf{u} + \mathbf{v}) = \mathbf{0} + \mathbf{0} = \mathbf{0}$ ve $T(c\mathbf{u}) = c\mathbf{0} = \mathbf{0}$ olur. Yani çekirdek toplama ve skaler kat almaya göre kapalıdır. Görüntü için $T\mathbf{u}$ ile $T\mathbf{v}$'nin toplamı $T(\mathbf{u} + \mathbf{v})$'dir ve $c\,T\mathbf{u} = T(c\mathbf{u})$ olur. Yani değerlerin toplamları ve skaler katları da değerdir.
:::

::: lean prop:kernel-image-subspaces
:::

@fig:kernel-image, $\mathbb{R}^3$'ten kendisine giden bir dönüşüm için iki alt uzayı gösteriyor. Dönüşüm uzayı bir düzleme yassılaştırır ve bir doğru boyunca bütün vektörler orijine gider.

::: figure fig:kernel-image {fig=a1-kernel-image width=0.95}
$A = \begin{bmatrix} 1 & 0 & 1 \\ 0 & 1 & 1 \\ 1 & 1 & 2 \end{bmatrix}$ matrisinin dönüşümünün çekirdeği ve görüntüsü. (a) Tanım kümesinde çekirdek, $(1, 1, -1)$ noktasından geçen doğrudur; $A$ bu doğrunun her noktasını $\mathbf{0}$'a gönderir. (b) Değer kümesinde görüntü, $z = x + y$ düzlemidir. Bu düzlemi $A\mathbf{e}_1$, $A\mathbf{e}_2$, $A\mathbf{e}_3$ görüntüleri, yani $A$'nın sütunları gerer.
:::

::: example ex:kernel-image (Çekirdekler ve görüntüler)
1. $D \colon \mathcal{P}_n \to \mathcal{P}_n$ türev dönüşümü için çekirdek, sabit polinomların kümesidir, çünkü $p' = 0$ eşitliği ancak ve ancak $p$ sabit olduğunda sağlanır. Görüntü $\mathcal{P}_{n-1}$'dir: derecesi en çok $n - 1$ olan her polinom, derecesi en çok $n$ olan bir polinomun türevidir ve hiçbir türevin derecesi $n$ değildir.
2. $a$ noktasındaki değerlendirme için çekirdek, $p(a) = 0$ olan polinomların kümesidir. Bunlar $x - a$'nın $(x - a)q$ biçimindeki katlarıdır. Görüntü bütün $\mathbb{R}$'dir, çünkü $c$ sabit polinomunun değeri $c$'dir.
3. $\mathbb{R}^{2 \times 2}$ üzerindeki iz için çekirdek, $\begin{bmatrix} a & b \\ c & -a \end{bmatrix}$ matrislerinin kümesidir ve görüntü $\mathbb{R}$'dir.
4. $V \to W$ sıfır dönüşümü için çekirdek $V$, görüntü $\{\mathbf{0}\}$'dır. Birim dönüşüm için çekirdek $\{\mathbf{0}\}$, görüntü $V$'dir.
:::

## Birebir ve örten dönüşümler

Bir $T \colon V \to W$ dönüşümü farklı vektörleri farklı görüntülere gönderiyorsa [birebir]{.idx} (injective) olarak adlandırılır: $T\mathbf{u} = T\mathbf{v}$ yalnızca $\mathbf{u} = \mathbf{v}$ olduğunda olur. $W$'nin her vektörü bir görüntüyse, yani $\operatorname{im} T = W$ ise dönüşüm [örten]{.idx} (surjective) olarak adlandırılır. İkisi birden olan dönüşüme [birebir örten]{.idx} (bijective) denir. Bu sözcükler her [[function>|fonksiyon]] için anlamlıdır. Doğrusal dönüşümlerde ilkine çekirdek karar verir.

::: proposition prop:kernel-injective (Birebir dönüşümler)
Bir $T$ doğrusal dönüşümü ancak ve ancak $\ker T = \{\mathbf{0}\}$ ise birebirdir.
:::

::: proof
$T$ birebir olsun ve $T\mathbf{v} = \mathbf{0}$ olsun. Ayrıca $T\mathbf{0} = \mathbf{0}$ olduğundan birebirlik $\mathbf{v} = \mathbf{0}$ verir. Yani çekirdek $\{\mathbf{0}\}$'dır. Tersine, $\ker T = \{\mathbf{0}\}$ ve $T\mathbf{u} = T\mathbf{v}$ olsun. O zaman $T(\mathbf{u} - \mathbf{v}) = T\mathbf{u} - T\mathbf{v} = \mathbf{0}$ olur. Yani $\mathbf{u} - \mathbf{v}$ çekirdektedir ve $\mathbf{u} = \mathbf{v}$ olur.
:::

::: lean prop:kernel-injective
:::

Genel bir fonksiyonda birebirlik her nokta çiftini sorgular. Doğrusal bir dönüşümde yalnızca $\mathbf{0}$'a giden noktalara bakmak yeter. $\mathcal{P}_n$ üzerindeki türev birebir değildir, çünkü $D1 = D0 = 0$. $J \colon \mathcal{P}_n \to \mathcal{P}_{n+1}$ integrali birebirdir: $Jp = 0$ ise $p = DJp = 0$ olur. Örten değildir, çünkü her $Jp$ değeri için $(Jp)(0) = 0$ olur ve $1$ sabit polinomu bir değer değildir.

## $T\mathbf{v} = \mathbf{w}$ denkleminin çözümleri

Bölüm 2, $A\mathbf{x} = \mathbf{b}$ denkleminin çözümlerinin bir özel çözümle $A\mathbf{x} = \mathbf{0}$ denkleminin çözümlerinin toplamı olduğunu buldu (@thm:solution-structure). İspat yalnızca doğrusallığı kullandı, bu yüzden her doğrusal dönüşüm için geçerlidir.

::: proposition prop:fibers (Doğrusal bir denklemin çözümleri)
$T \colon V \to W$ doğrusal olsun ve $T\mathbf{v}_0 = \mathbf{w}$ olsun. O zaman $T\mathbf{v} = \mathbf{w}$ eşitliği ancak ve ancak $\mathbf{v} - \mathbf{v}_0$ vektörü $\ker T$ içinde olduğunda sağlanır. Yani $T\mathbf{v} = \mathbf{w}$ denkleminin çözümleri, $\mathbf{k}$ vektörü $\ker T$ içinde olmak üzere $\mathbf{v}_0 + \mathbf{k}$ vektörleridir.
:::

::: proof
Doğrusallıktan $T(\mathbf{v} - \mathbf{v}_0) = T\mathbf{v} - \mathbf{w}$ olur. Bu vektör ancak ve ancak $T\mathbf{v} = \mathbf{w}$ ise $\mathbf{0}$'dır.
:::

::: lean prop:fibers
:::

Demek ki $\mathbf{w}$ görüntüde değilse $T\mathbf{v} = \mathbf{w}$ denkleminin çözüm kümesi boştur. Görüntüdeyse çözüm kümesi, $\mathbf{v}_0$ kadar kaydırılmış bir çekirdek kopyasıdır. @fig:fibers, düzlemden doğruya giden bir dönüşüm için bu kopyaları gösteriyor. Her çözüm kümesi çekirdeğe paralel bir doğrudur ve doğrular birbirini kesmeden düzlemi doldurur.

::: figure fig:fibers {fig=a1-fibers width=0.6}
$w = -2, -1, \dots, 3$ için $T(x, y) = x + 2y = w$ denkleminin çözüm kümeleri. Çekirdek, yani $x + 2y = 0$ doğrusu kalın çizilmiştir. Diğer her çözüm kümesi, bir $\mathbf{v}_0$ çözümü kadar kaydırılmış çekirdektir; burada $\mathbf{v}_0 = (w, 0)$.
:::

::: example ex:differential-equation (Bir diferansiyel denklem)
$\mathcal{P}_3$ içinde $p' = 3x^2 + 1$ olan bütün $p$ polinomlarını bulun. Bir çözüm $p_0 = x^3 + x$ polinomudur. $D$'nin çekirdeği sabitlerin kümesidir, bu yüzden @prop:fibers gereğince çözümler, herhangi bir $c$ sayısı için $x^3 + x + c$ polinomlarıdır. Bu, analizdeki integral sabitidir. Burada türevin çekirdeği olarak karşımıza çıkar.
:::

Aynı resim, analizin ve fiziğin doğrusal diferansiyel denklemleri için de geçerlidir. Böyle bir denklemin bütün çözümleri, bir çözümle homojen denklemin çözümlerinin toplamıdır, çünkü sol taraf fonksiyonlar üzerinde bir doğrusal dönüşümdür.

::: pitfall pit:kernel-in-domain
Çekirdek ve görüntü farklı uzaylarda yaşar. $T \colon \mathbb{R}^3 \to \mathbb{R}^2$ için çekirdek $\mathbb{R}^3$'ün bir alt uzayıdır ve görüntü $\mathbb{R}^2$'nin bir alt uzayıdır. $V = W$ olmadıkça iki kümenin de içinde olan bir vektörden söz etmek anlamsızdır. Bir operatör için bile iki alt uzay kesişebilir: $T(x, y) = (y, 0)$ için ikisi de $x$ eksenidir.
:::

::: pitfall pit:kernel-zero
$\{\mathbf{0}\}$ çekirdeği boş değildir: sıfır vektörünü içerir. Her çekirdek ve her görüntü bir alt uzaydır ve bu yüzden $\mathbf{0}$'ı içerir. Bir çekirdek hiçbir zaman boş küme değildir.
:::

Bu kitabın Lean kütüphanesi çekirdeği ve görüntüyü küme olarak tanımlar, bunların Mathlib'in `LinearMap.ker` ve `LinearMap.range` kavramları olduğunu ispatlar ve @prop:kernel-image-subspaces ile @prop:kernel-injective önermelerini ispatlar.

::: lean def:kernel
:::

::: check chk:kernel-and-image
1. $\mathbb{R}^3$'ten $\mathbb{R}^2$'ye giden $(x, y, z) \mapsto (x - y, y - z)$ dönüşümünün çekirdeğini ve görüntüsünü bulun.
2. $\mathcal{P}_2$'den $\mathbb{R}^2$'ye giden $p \mapsto (p(0), p(1))$ dönüşümü birebir midir? Örten midir?
3. Bir çözümü ve $0$ noktasındaki değerlendirmenin çekirdeğini kullanarak $\mathcal{P}_2$ içinde $p(0) = 2$ olan bütün $p$ polinomlarını bulun.
:::
