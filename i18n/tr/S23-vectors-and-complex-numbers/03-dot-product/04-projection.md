---
title: İzdüşüm
source: content/S23-vectors-and-complex-numbers/03-dot-product/04-projection.md
source_hash: "0d49c636"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Öğle vakti güneş yüksektedir ve düz zemin üzerine eğilmiş bir değnek, tam altına doğru bir gölge düşürür. Gölge, değneğin zemin boyunca uzanan parçasıdır. Aynı biçimde her $\mathbf{u}$ vektörünün, verilen bir $\mathbf{v}$ vektörü boyunca uzanan bir parçası vardır: $\mathbf{u}$'nun ucundan $\mathbf{v}$'nin doğrusuna bir dikme indirin (@fig:dot-projection).

::: figure fig:dot-projection {fig=s23-dot-projection width=0.95}
İzdüşüm üç adımda. (a) $O$ noktasından çıkan $\mathbf{u} = (2, 4)$ ve $\mathbf{v} = (3, 1)$ vektörleri. (b) $\mathbf{u}$'nun ucundan $\mathbf{v}$'nin doğrusuna dikme indirin. (c) $\mathbf{p} = (3, 1)$ izdüşümü $\mathbf{v}$ boyunca uzanır ve $\mathbf{u} - \mathbf{p} = (-1, 3)$ vektörü $\mathbf{v}$'ye diktir.
:::

$\mathbf{u}$'nun $\mathbf{v}$ boyunca uzanan $\mathbf{p}$ parçasını arıyoruz. Bu parça $\mathbf{p} = t\mathbf{v}$ biçiminde bir kat olmalıdır ve geri kalan $\mathbf{u} - \mathbf{p}$ vektörü $\mathbf{v}$'ye dik olmalıdır. Yani $(\mathbf{u} - t\mathbf{v}) \cdot \mathbf{v} = 0$, yani $\mathbf{u} \cdot \mathbf{v} - t\,\mathbf{v} \cdot \mathbf{v} = 0$. Bu, $t$'yi verir.

::: definition def:dot-projection (İzdüşüm)
$\mathbf{v} \ne \mathbf{0}$ olsun. $\mathbf{u}$'nun $\mathbf{v}$ üzerindeki **izdüşüm**ü şu vektördür:
$$ \operatorname{proj}_{\mathbf{v}} \mathbf{u} = \frac{\mathbf{u} \cdot \mathbf{v}}{\mathbf{v} \cdot \mathbf{v}}\,\mathbf{v}. $$ {#eq:dot-projection}
:::

::: lean def:dot-projection
:::

Kesir bir sayıdır: bir iç çarpımın bir iç çarpıma bölümüdür ve $\mathbf{v}$ vektörünü çarpar. Yani izdüşüm, $\mathbf{v}$ boyunca uzanan bir vektördür.

::: theorem thm:dot-projection (Bir vektörü bir yön boyunca ayırmak)
$\mathbf{v} \ne \mathbf{0}$ olsun ve $\mathbf{u}$ bir vektör olsun. O zaman $\mathbf{p} = \operatorname{proj}_{\mathbf{v}} \mathbf{u}$ vektörü $\mathbf{v}$'nin bir katıdır ve $\mathbf{u} - \mathbf{p}$ vektörü $\mathbf{v}$'ye diktir. Bu özellikleri taşıyan tek vektör budur: $\mathbf{q} \cdot \mathbf{v} = 0$ olmak üzere $\mathbf{u} = t\mathbf{v} + \mathbf{q}$ ise $t\mathbf{v} = \mathbf{p}$ olur.
:::

::: proof
@eq:dot-projection gereğince $\mathbf{p}$ vektörü $\mathbf{v}$'nin bir katıdır. @prop:dot-rules önermesindeki kurallara göre şunu buluruz:
$$ (\mathbf{u} - \mathbf{p}) \cdot \mathbf{v} = \mathbf{u} \cdot \mathbf{v} - \frac{\mathbf{u} \cdot \mathbf{v}}{\mathbf{v} \cdot \mathbf{v}}\,(\mathbf{v} \cdot \mathbf{v}) = 0. $$
İkinci iddia için $\mathbf{u} = t\mathbf{v} + \mathbf{q}$ eşitliğinin $\mathbf{v}$ ile iç çarpımını alın: $\mathbf{u} \cdot \mathbf{v} = t\,\mathbf{v} \cdot \mathbf{v} + 0$. Böylece $t = \frac{\mathbf{u} \cdot \mathbf{v}}{\mathbf{v} \cdot \mathbf{v}}$ olur ve $t\mathbf{v} = \mathbf{p}$ bulunur.
:::

::: lean thm:dot-projection
:::

::: example ex:dot-projection
@fig:dot-projection içindeki resimde olduğu gibi $\mathbf{u} = (2, 4)$ ve $\mathbf{v} = (3, 1)$ olsun. O zaman $\mathbf{u} \cdot \mathbf{v} = 10$ ve $\mathbf{v} \cdot \mathbf{v} = 10$ olur, dolayısıyla $\operatorname{proj}_{\mathbf{v}} \mathbf{u} = \mathbf{v} = (3, 1)$ bulunur. Geri kalan $\mathbf{u} - \mathbf{p} = (-1, 3)$ vektörüdür ve gerçekten $(-1, 3) \cdot (3, 1) = 0$ olur.
:::

## İzdüşüm olarak iç çarpım

$\mathbf{v}$ bir [[unit-vector>|birim vektör]] olduğunda $\mathbf{v} \cdot \mathbf{v} = 1$ olur ve formül kısalır: $\operatorname{proj}_{\mathbf{v}} \mathbf{u} = (\mathbf{u} \cdot \mathbf{v})\,\mathbf{v}$. O zaman $\mathbf{u} \cdot \mathbf{v}$ sayısı, $\mathbf{u}$'nun $\mathbf{v}$'nin doğrusu üzerindeki gölgesinin işaretli uzunluğudur. Gölge $\mathbf{v}$ ile aynı yönü gösterirse pozitif, ters yönü gösterirse negatiftir (@fig:dot-projection-obtuse).

Herhangi bir uzunluktaki $\mathbf{v}$ vektörü için aynı okuma şunu verir:
$$ \mathbf{u} \cdot \mathbf{v} = \left(\lVert \mathbf{u} \rVert \cos\theta\right) \lVert \mathbf{v} \rVert. $$
Parantez, $\mathbf{u}$'nun $\mathbf{v}$ üzerindeki izdüşümünün işaretli uzunluğudur. Yani iç çarpım, bu işaretli uzunluğun $\mathbf{v}$'nin uzunluğuyla çarpımıdır. Aklınızda tutacağınız resim budur: iç çarpım, bir vektörün diğeri boyunca ne kadar ilerlediğini ölçer.

::: figure fig:dot-projection-obtuse {fig=s23-dot-projection-obtuse width=0.6}
Açı geniş olduğunda izdüşüm $\mathbf{v}$'nin tersini gösterir. Burada $\mathbf{u} = (-3, 2)$, $\mathbf{v} = (3, 1)$, $\mathbf{u} \cdot \mathbf{v} = -7$ ve $\operatorname{proj}_{\mathbf{v}} \mathbf{u} = -0.7\,\mathbf{v} = (-2.1, -0.7)$ olur.
:::

Bu, @fig:dot-no-cancel içindeki durumu da açıklar. $\mathbf{u}$ üzerindeki izdüşümü aynı olan bütün vektörlerin $\mathbf{u}$ ile iç çarpımı aynıdır. $O$ noktasından çıkan okları, $\mathbf{u}$'ya dik olan tek bir doğru üzerinde biter.

::: example ex:dot-ramp
Ağırlığı 50 N olan bir kutu, $30^\circ$ eğimle yükselen bir rampanın üzerinde duruyor. Yer çekimi kutuyu rampa boyunca aşağı hangi kuvvetle çeker ve kutu rampaya hangi kuvvetle bastırır?

$\mathbf{e}_1$ zemin boyunca, $\mathbf{e}_2$ yukarı doğru olsun. Yer çekimi $\mathbf{g} = (0, -50)$ vektörüdür ve rampa boyunca yukarıyı gösteren birim vektör $\mathbf{s} = (\cos 30^\circ, \sin 30^\circ)$ vektörüdür. O zaman $\mathbf{g} \cdot \mathbf{s} = -50 \sin 30^\circ = -25$ olur, dolayısıyla izdüşüm şudur:
$$ \operatorname{proj}_{\mathbf{s}} \mathbf{g} = -25\,\mathbf{s}. $$
Yer çekimi kutuyu rampa boyunca aşağı doğru 25 N'luk kuvvetle çeker. Geri kalan $\mathbf{g} + 25\,\mathbf{s}$ vektörü rampaya diktir. Pisagor bağıntısına göre büyüklüğü $\sqrt{50^2 - 25^2} \approx 43.3$ N olur ve kutu rampaya bu kuvvetle bastırır (@fig:dot-ramp).
:::

::: figure fig:dot-ramp {fig=s23-dot-ramp width=0.6}
$30^\circ$ eğimli bir rampadaki kutuya etki eden $\mathbf{g}$ yer çekimi; rampa boyunca $-25\,\mathbf{s}$ izdüşümüne ve rampaya dik bir parçaya ayrılmıştır.
:::

## Bir doğrunun en yakın noktası

Geri kalan $\mathbf{u} - \operatorname{proj}_{\mathbf{v}} \mathbf{u}$ vektörü, bir noktanın orijinden geçen bir doğruya uzaklığını verir. Bölüm 4 bunu bütün doğrulara genişletir.

::: example ex:dot-closest
Orijinden geçen ve doğrultusu $\mathbf{v} = (2, 1)$ olan doğrunun $P = (1, 5)$ noktasına en yakın noktasını ve $P$'nin doğruya uzaklığını bulun.

$\mathbf{u} = \overrightarrow{OP} = (1, 5)$ olsun. O zaman $\mathbf{u} \cdot \mathbf{v} = 7$ ve $\mathbf{v} \cdot \mathbf{v} = 5$ olur, dolayısıyla izdüşüm $\tfrac{7}{5}(2, 1) = (2.8, 1.4)$ olur. Bu, $P$'den inen dikmenin ayağı $F$'dir (@fig:dot-closest). Geri kalan $\overrightarrow{FP} = (1, 5) - (2.8, 1.4) = (-1.8, 3.6)$ vektörüdür ve uzaklık $\sqrt{1.8^2 + 3.6^2} = \sqrt{16.2} \approx 4.02$ olur.

Doğrunun diğer her $X$ noktası için $\overrightarrow{XP} = \overrightarrow{XF} + \overrightarrow{FP}$ olur ve bu iki parça diktir. @eq:dot-square-sum gereğince $XP^2 = XF^2 + FP^2 > FP^2$ olur. Yani $F$ en yakın noktadır.
:::

::: figure fig:dot-closest {fig=s23-dot-closest width=0.55}
$P = (1, 5)$ noktasından, orijinden geçen ve doğrultusu $(2, 1)$ olan doğruya inen dikmenin ayağı $F$. $\overrightarrow{OF}$ vektörü $\overrightarrow{OP}$'nin izdüşümüdür ve $F$, doğrunun $P$'ye en yakın noktasıdır.
:::

::: pitfall pit:dot-projection-divide (Uzunluğun karesine bölün)
İzdüşüm, $\lVert \mathbf{v} \rVert$'ye değil, $\mathbf{v} \cdot \mathbf{v} = \lVert \mathbf{v} \rVert^2$'ye böler. $(\mathbf{u} \cdot \mathbf{v})\,\mathbf{v}$ kısa biçimi yalnızca $\mathbf{v}$ bir birim vektör olduğunda doğrudur. Formülünüzü $\mathbf{u} = \mathbf{v}$ ile deneyin: $\mathbf{v}$'nin kendi üzerindeki izdüşümü $\mathbf{v}$ olmalıdır ve $\frac{\mathbf{v} \cdot \mathbf{v}}{\mathbf{v} \cdot \mathbf{v}}\mathbf{v} = \mathbf{v}$ bu denemeyi geçer.
:::

::: check chk:dot-projection
1. $\mathbf{u} = (4, 2)$ ve $\mathbf{v} = (1, 1)$ için $\operatorname{proj}_{\mathbf{v}} \mathbf{u}$ vektörünü bulun.
2. $\operatorname{proj}_{\mathbf{e}_1} (5, -3)$ ve $\operatorname{proj}_{\mathbf{e}_2} (5, -3)$ vektörlerini bulun.
3. $\mathbf{u} \cdot \mathbf{v} < 0$ ise $\operatorname{proj}_{\mathbf{v}} \mathbf{u}$ hangi yönü gösterir?
:::
