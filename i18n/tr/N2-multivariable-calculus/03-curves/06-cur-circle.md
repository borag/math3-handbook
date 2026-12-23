---
title: Çemberin uzunluğu
source: content/N2-multivariable-calculus/03-curves/06-cur-circle.md
source_hash: "78f9f3c8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N1, sinüsü ve kosinüsü kuvvet serileriyle tanımladı (@def:sin, @def:cos), $\pi$ sayısını da kosinüsün ilk pozitif sıfırının iki katı olarak tanımladı (@def:pi). Okulda $\pi$, bir çemberin çevresinin çapına oranıdır ve radyan cinsinden bir açı, bir yayın uzunluğudur. N1 bu iki bakış açısının uyuştuğunu göstereceğine söz verdi. Yay uzunluğuyla bunu artık ispatlayabiliriz.

::: proposition prop:circle-arc-length (Birim çemberde yay uzunluğu)
$0 \le \theta \le 2\pi$ için, $(1, 0)$ noktasından $(\cos\theta, \sin\theta)$ noktasına kadar uzanan, $0 \le t \le \theta$ için $\mathbf{c}(t) = (\cos t, \sin t)$ birim çember yayının uzunluğu $\theta$'dır. Özellikle birim çemberin çevresi $2\pi$'dir.
:::

::: proof
@thm:sin-cos-derivatives gereğince hız vektörü $\mathbf{c}'(t) = (-\sin t, \cos t)$'dir ve @prop:sin-sq-add-cos-sq gereğince normu $\sqrt{\sin^2 t + \cos^2 t} = 1$'dir. Eğri $C^1$ sınıfındadır, bu yüzden @thm:arc-length-integral uzunluğu $\int_0^\theta 1 \, dt = \theta$ olarak verir. @prop:elem-circle gereğince $[0, 2\pi)$ üzerindeki $t \mapsto \mathbf{c}(t)$ dönüşümü birim çemberin her noktasından tek bir kez geçer. Bu yüzden $\theta = 2\pi$ için eğri çemberi bir kez dolaşır ve uzunluğu olan $2\pi$, çemberin çevresidir.
:::

::: lean prop:circle-arc-length
:::

Demek ki $(\cos t, \sin t)$ eğrisi zaten birim hızlıdır: $t$ parametresi, $(1, 0)$ noktasından itibaren yay uzunluğudur. @prop:elem-circle içindeki $t$ sayısı, okuldaki anlamıyla radyan cinsinden açıdır. Bu sayı, @fig:cur-circle-arc içindeki (a) resminde görüldüğü gibi, açının birim çemberden kestiği yayın uzunluğudur. Yarıçapı $r$ olan $(r\cos t, r\sin t)$ çemberinin hızı $r$'dir. Bu yüzden $\theta$ açısına karşılık gelen yayının uzunluğu $r\theta$'dır ve çevresi $2\pi r$'dir. Çevrenin çapa oranı her çember için $\pi$'dir.

A1'deki iki vektör arasındaki açı (@def:angle) de bir uzunluktur. $\mathbf{u}$ ve $\mathbf{v}$ düzlemde $\theta \in [0, \pi]$ açısı yapan birim vektörlerse, bir dönme $\mathbf{u}$'yu $(1, 0)$'a ve $\mathbf{v}$'yi $(\cos\theta, \pm\sin\theta)$'ya götürür. Bu yüzden birim çemberin $\mathbf{u}$'dan $\mathbf{v}$'ye giden daha kısa yayının uzunluğu $\theta$'dır.

::: figure fig:cur-circle-arc {fig=n2-circle-arc width=0.9}
(a) Birim çemberin $(1, 0)$ noktasından $(\cos 2, \sin 2)$ noktasına kadar olan yayının uzunluğu, uç noktasının parametresi olan 2'dir. Yaya içten 4 kenarlı bir çokgen çizilmiştir. (b) Birim çembere içten çizilen düzgün altıgen ve düzgün 12-gen; çevre uzunlukları 6 ve yaklaşık 6.21'dir. İçten çizilen düzgün $n$-genlerin çevre uzunlukları artarak $2\pi \approx 6.28$ değerine yakınsar.
:::

## Çemberin içindeki çokgenler

Yay uzunluğunun çokgenlerle tanımı artık Arşimet'in yöntemini verir. Birim çembere içten çizilen düzgün $n$-genin köşeleri $k = 0, \dots, n$ için $\mathbf{c}(2\pi k/n)$ noktalarıdır. Her kenarı gören merkez açı $2\pi/n$'dir, bu yüzden uzunluğu şudur:
$$ \lVert \mathbf{c}(2\pi/n) - \mathbf{c}(0) \rVert = \sqrt{(1 - \cos(2\pi/n))^2 + \sin^2(2\pi/n)} = \sqrt{2 - 2\cos(2\pi/n)} = 2\sin(\pi/n) . $$
Demek ki çevre uzunluğu $p_n = 2n\sin(\pi/n)$'dir. Yay uzunluğunun tanımı gereğince $p_n \le 2\pi$'dir ve @thm:arc-length-integral ispatı gereğince, $2\pi/n$ inceliği 0'a yakınsarken $p_n$ sayısı $2\pi$'ye yakınsar. N1 aynı iki olguyu $\sin x < x$ ve $\sin x / x \to 1$ ile vermişti.

Arşimet çembere dıştan çizilen çokgenleri de kullandı. Bunların çevre uzunlukları $2n\tan(\pi/n)$'dir ve N1, $n\sin(\pi/n) < \pi < n\tan(\pi/n)$ eşitsizliğini ispatladı (@prop:elem-sin-x-tan). Tablo, Arşimet'in kullandığı altıgenden 96-gene kadar $n$-genlerden elde edilen, $\pi$ için iki sınırı veriyor.

| $n$ | $n\sin(\pi/n)$ | $n\tan(\pi/n)$ |
| --- | --- | --- |
| 6 | 3.0000 | 3.4641 |
| 12 | 3.1058 | 3.2154 |
| 24 | 3.1326 | 3.1597 |
| 48 | 3.1394 | 3.1461 |
| 96 | 3.1410 | 3.1427 |

Arşimet 96-genlerden $3\tfrac{10}{71} < \pi < 3\tfrac{1}{7}$ buldu, yani $3.1408 < \pi < 3.1429$. @alg:arc-length algoritmasındaki çokgen hatası gibi, $n$ her ikiye katlandığında aradaki fark yaklaşık 4 kat küçülür.

::: check chk:cur-circle
1. Yarıçapı 3 olan çemberin $(3, 0)$ noktasından $(0, 3)$ noktasına kadar, saat yönünün tersine olan yayının uzunluğu nedir?
2. Birim çembere içten çizilen karenin çevre uzunluğu $p_4$'tür. $p_4$'ü hesaplayın ve $2\pi$ ile karşılaştırın.
:::
