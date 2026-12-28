---
title: Uzayda iç çarpım
source: content/S23-vectors-and-complex-numbers/05-space/02-dot-product-in-space.md
source_hash: "61c133fc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:space-opening içindeki tel, odayı geçerken 2 m yükseliyor. Tel dik mi, yoksa neredeyse yatay mı? Cevap için uzayda iki vektör arasındaki açıyı bulmamız gerekir. Düzlemde Bölüm 3 açıları iç çarpımla buldu. Uzayda aynı yöntem bir terim fazlasıyla işler.

## Üç bileşenli iç çarpım

$\mathbf{u} = (u_1, u_2, u_3)$ ve $\mathbf{v} = (v_1, v_2, v_3)$ için [[dot-product>]] şudur:
$$ \mathbf{u} \cdot \mathbf{v} = u_1 v_1 + u_2 v_2 + u_3 v_3. $$ {#eq:space-dot}
Örneğin $(1, 2, 3) \cdot (4, -5, 6) = 4 - 10 + 18 = 12$. Bölüm 3'teki kurallar aynı ispatlarla geçerlidir: $\mathbf{u} \cdot \mathbf{v} = \mathbf{v} \cdot \mathbf{u}$, $\mathbf{u} \cdot (\mathbf{v} + \mathbf{w}) = \mathbf{u} \cdot \mathbf{v} + \mathbf{u} \cdot \mathbf{w}$, $(t\mathbf{u}) \cdot \mathbf{v} = t(\mathbf{u} \cdot \mathbf{v})$. Ayrıca şu eşitlik geçerlidir:
$$ \mathbf{v} \cdot \mathbf{v} = v_1^2 + v_2^2 + v_3^2 = \lVert \mathbf{v} \rVert^2 $$
Son adım @thm:space-length teoreminden gelir.

## İki vektör arasındaki açı

Uzayda sıfırdan farklı iki vektör arasındaki [[angle>]], oklarının tek bir noktadan çizildiğinde aralarında kalan açıdır ve $0^\circ$ ile $180^\circ$ arasındadır. Tek bir noktadan çıkan iki ok aynı düzlemde bulunur, bu yüzden bu, düzlem geometrisindeki bir açıdır.

::: proposition prop:space-angle (Uzayda açı)
$\mathbf{u}$ ve $\mathbf{v}$ uzayda sıfırdan farklı vektörler olsun ve aralarındaki açıya $\theta$ deyin. O zaman şu eşitlik geçerlidir:
$$ \cos\theta = \frac{\mathbf{u} \cdot \mathbf{v}}{\lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert}. $$ {#eq:space-angle}
Özel olarak, $\mathbf{u}$ ve $\mathbf{v}$ ancak ve ancak $\mathbf{u} \cdot \mathbf{v} = 0$ ise diktir.
:::

::: proof
$\overrightarrow{OU} = \mathbf{u}$ ve $\overrightarrow{OV} = \mathbf{v}$ olsun. $O$, $U$ ve $V$ aynı doğru üzerinde değilse aynı düzlemde bulunurlar ve $O$ noktasındaki açısı $\theta$ olan bir üçgen oluştururlar. Geometriden kosinüs teoremi şunu verir:
$$ UV^2 = OU^2 + OV^2 - 2 \cdot OU \cdot OV \cos\theta. $$
İç çarpımın kurallarına göre $UV^2 = \lVert \mathbf{v} - \mathbf{u} \rVert^2 = (\mathbf{v} - \mathbf{u}) \cdot (\mathbf{v} - \mathbf{u}) = \lVert \mathbf{u} \rVert^2 + \lVert \mathbf{v} \rVert^2 - 2\,\mathbf{u} \cdot \mathbf{v}$. İki denklemi karşılaştırın: $\mathbf{u} \cdot \mathbf{v} = \lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert \cos\theta$. $O$, $U$ ve $V$ bir doğru üzerindeyse $k \ne 0$ için $\mathbf{v} = k\mathbf{u}$ olur ve $\theta$, $k > 0$ için $0^\circ$, $k < 0$ için $180^\circ$ olur. O zaman @eq:space-angle eşitliğinin iki tarafı da $k / |k| = \pm 1$ olur. Son olarak, $\theta = 90^\circ$ olur ancak ve ancak $\cos\theta = 0$ ise, yani $\mathbf{u} \cdot \mathbf{v} = 0$ ise.
:::

::: lean prop:space-angle
:::

Yani diklik testi düzlemdekiyle aynıdır. Örneğin $(1, 2, 2) \cdot (2, 1, -2) = 2 + 2 - 4 = 0$, bu yüzden bu iki vektör diktir, oysa hiçbir bileşeni $0$ değildir. İki okun çizimi bunu gizleyebilir, çünkü düz bir resim açıları değiştirir.

::: example ex:space-cube-diagonal
Bir küpün uzun köşegeni bir ayrıtla kaç derecelik açı yapar? Köşeleri $(0, 0, 0)$ ve $(1, 1, 1)$ olan birim küpü alın. $V = (1, 0, 0)$ köşesinde ayrıt $\mathbf{e}_2 = (0, 1, 0)$ boyunca gider, uzun köşegen ise $(0, 1, 1)$ noktasına, yani $\mathbf{w} = (-1, 1, 1)$ boyunca gider (@fig:space-cube-angle). @eq:space-angle eşitliğinden şunu buluruz:
$$ \cos\theta = \frac{(0, 1, 0) \cdot (-1, 1, 1)}{1 \cdot \sqrt{3}} = \frac{1}{\sqrt{3}}, $$
yani $\theta \approx 54.7^\circ$ olur. Her küp aynı açıyı verir, çünkü daha büyük bir küp bunun ölçeklenmiş bir kopyasıdır.
:::

::: figure fig:space-cube-angle {fig=s23-space-cube-angle width=0.5}
Bir küpün uzun köşegeni ve bir ayrıtı $V$ köşesinde yaklaşık $54.7^\circ$ açıyla kesişir ve $\cos\theta = 1 / \sqrt{3}$ olur.
:::

## Telin açısı

Bir doğru ile zemin arasındaki açı, doğru ile onun zemindeki gölgesi arasındaki açıdır. Burada ışık tam yukarıdan dik olarak düşer. $(x, y, z)$ vektörünün zemindeki gölgesi $(x, y, 0)$ vektörüdür.

::: example ex:space-string-angle
@ex:space-string örneğindeki tel, uzunluğu 7 olan $\mathbf{v} = (-3, 6, 2)$ boyunca gider. Gölgesi, uzunluğu $\sqrt{45}$ olan $\mathbf{s} = (-3, 6, 0)$ vektörüdür. @eq:space-angle eşitliğinden şunu buluruz:
$$ \cos\varphi = \frac{9 + 36 + 0}{7\sqrt{45}} = \frac{\sqrt{45}}{7} \approx 0.958, $$
yani tel zeminle $\varphi \approx 16.6^\circ$ açı yapar. Neredeyse yataydır. Düşey $\mathbf{e}_3$ ile yaptığı açının kosinüsü $2/7$ olur, bu da yaklaşık $73.4^\circ = 90^\circ - 16.6^\circ$ eder, olması gerektiği gibi.
:::

Bölüm 3'teki [[vector-projection]], uzayda aynı formülle çalışır: $\operatorname{proj}_{\mathbf{v}} \mathbf{u} = \frac{\mathbf{u} \cdot \mathbf{v}}{\mathbf{v} \cdot \mathbf{v}}\mathbf{v}$. Yukarıdaki $\mathbf{s}$ gölgesi, bir düzlem üzerine alınan farklı türden bir izdüşümdür ve @exr:space-shadow alıştırması ikisini birbirine bağlar.

::: pitfall pit:space-many-perpendicular (Uzayda bir vektöre dik pek çok doğrultu vardır)
Düzlemde, sıfırdan farklı bir $\mathbf{n}$ vektörüne dik bütün vektörler tek bir vektörün katlarıdır. Bölüm 4 bunu kullandı. Uzayda bu yanlıştır. $(1, 0, 0)$ ve $(0, 1, 0)$ vektörlerinin ikisi de $\mathbf{e}_3$'e diktir ve paralel değildirler. $\mathbf{e}_3$'e dik bütün vektörler zemin boyunca uzanır. Yani uzayda bir doğrunun tek bir normal doğrultusu yoktur. Normal vektör bir düzleme aittir, @sec:planes kısmında göreceğiniz gibi.
:::

::: check chk:dot-product-in-space
1. $(2, -1, 3) \cdot (1, 4, 1)$ değerini hesaplayın. İki vektör dik mi?
2. $(1, k, 2) \cdot (3, 1, -1) = 0$ olacak şekilde bir $k$ sayısı bulun.
3. $(1, 1, 0)$ ile $(1, 0, 1)$ vektörleri arasındaki açıyı bulun.
:::
