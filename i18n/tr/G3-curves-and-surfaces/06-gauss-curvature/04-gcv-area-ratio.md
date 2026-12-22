---
title: Gauss'un tanımı
source: content/G3-curves-and-surfaces/06-gauss-curvature/04-gcv-area-ratio.md
source_hash: "12e36e32"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Gauss işe şekil operatöründen başlamadı. Bir yüzeyin $R$ bölgesinin normallerini birim kürenin merkezine taşıdı. Böylece normallerin uçları kürenin bir $\mathbf{N}(R)$ bölgesini doldurdu. Bu bölgenin alanına $R$'nin toplam eğriliği, bir noktadaki iki alanın oranına da eğrilik ölçüsü dedi. Bu kısımda onun ölçüsünün $\lvert K \rvert$ olduğunu ve işaretinin yönlendirmeden geldiğini ispatlıyoruz.

## Gauss görüntüsünün alanı

::: lemma lem:gcv-normal-cross (Normalin türevlerinin vektörel çarpımı)
Harita normaliyle alınan bir haritada $\mathbf{N}_u \times \mathbf{N}_v = K\,\mathbf{x}_u \times \mathbf{x}_v$ olur.
:::

::: proof
$L$, $T_{\mathbf{p}}S$ düzleminin doğrusal bir dönüşümü olsun ve $\mathbf{e}_1$, $\mathbf{e}_2$ ortonormal tabanında matrisi $(l_{ij})$ olsun. O zaman $L\mathbf{e}_1 \times L\mathbf{e}_2 = (l_{11}l_{22} - l_{21}l_{12})\,\mathbf{e}_1 \times \mathbf{e}_2 = \det L\;\mathbf{e}_1 \times \mathbf{e}_2$. $L\mathbf{a} \times L\mathbf{b} = \det L\;\mathbf{a} \times \mathbf{b}$ eşitliğinin iki tarafı da $\mathbf{a}$, $\mathbf{b}$ bakımından çift doğrusal ve alternedir, bu yüzden bütün $\mathbf{a}, \mathbf{b} \in T_{\mathbf{p}}S$ için geçerlidir. Bunu $L = -W$, $\mathbf{a} = \mathbf{x}_u$ ve $\mathbf{b} = \mathbf{x}_v$ ile uygulayın. O zaman $L\mathbf{x}_u = \mathbf{N}_u$, $L\mathbf{x}_v = \mathbf{N}_v$ olur ve $2 \times 2$ bir matris için $\det(-W) = \det W = K$ olur.
:::

::: lean lem:gcv-normal-cross
:::

$S^2$ birim küresinin $\mathbf{y}$ noktasındaki dış normali $\mathbf{y}$'dir, dolayısıyla $\mathbf{N}(\mathbf{p})$ noktasındaki normali $\mathbf{N}(\mathbf{p})$'dir. Lemma gereğince $\langle \mathbf{N}_u \times \mathbf{N}_v, \mathbf{N} \rangle = K\,\lVert \mathbf{x}_u \times \mathbf{x}_v \rVert$. Yani $K > 0$ olan yerde Gauss dönüşümü yönlendirmeyi korur, $K < 0$ olan yerde ise tersine çevirir.

::: theorem thm:gcv-area-ratio (Alanların oranı olarak Gauss eğriliği)
$\mathbf{x} \colon U \to S$ bir harita olsun, $\mathbf{p} = \mathbf{x}(u_0, v_0)$ ve $K(\mathbf{p}) \ne 0$ olsun. $Q_1, Q_2, \ldots$, $U$ içinde $(u_0, v_0)$ noktasını içeren ve çapları $0$'a yakınsayan bölgeler olsun. $R_n = \mathbf{x}(Q_n)$ olsun. O zaman büyük $n$ için Gauss dönüşümü $R_n$ üzerinde birebirdir ve
$$ \lim_{n \to \infty} \frac{A(\mathbf{N}(R_n))}{A(R_n)} = \lvert K(\mathbf{p}) \rvert . $$
:::

::: proof
$d\mathbf{N}_{\mathbf{p}} = -W_{\mathbf{p}}$ diferansiyelinin determinantı $K(\mathbf{p}) \ne 0$ olduğundan bu bir izomorfizmadır. @thm:rsf-inverse-function gereğince $\mathbf{N}$, $\mathbf{p}$'nin bir $V$ komşuluğundan $S^2$'nin bir açık kümesi üzerine bir difeomorfizmadır. $(u_0, v_0)$ etrafında, $\mathbf{x}(D) \subseteq V$ olacak şekilde bir $D$ açık diski seçin. $D$ üzerinde $\mathbf{y} = \mathbf{N} \circ \mathbf{x}$ dönüşümü birebirdir ve lemma gereğince $\mathbf{y}_u \times \mathbf{y}_v = \mathbf{N}_u \times \mathbf{N}_v \ne \mathbf{0}$'dır. @prop:rsf-injective-regular gereğince bu, $S^2$'nin bir haritasıdır.

Büyük $n$ için $Q_n \subseteq D$ olur. $\mathbf{y}$ haritası için @eq:ffm-area ve lemma ile
$$ A(\mathbf{N}(R_n)) = \iint_{Q_n} \lVert \mathbf{N}_u \times \mathbf{N}_v \rVert \, du\,dv = \iint_{Q_n} \lvert K \rvert \, \lVert \mathbf{x}_u \times \mathbf{x}_v \rVert \, du\,dv . $$
$m_n$ ve $M_n$, $\lvert K \circ \mathbf{x} \rvert$ fonksiyonunun $Q_n$ üzerindeki en küçük ve en büyük değeri olsun. O zaman $m_n A(R_n) \le A(\mathbf{N}(R_n)) \le M_n A(R_n)$. $\lvert K \circ \mathbf{x} \rvert$ sürekli olduğundan ve $Q_n$'lerin çapları $0$'a yakınsadığından $m_n$ ve $M_n$, $\lvert K(\mathbf{p}) \rvert$'ye yakınsar.
:::

Aynı hesap, $\mathbf{N}$'nin birebir olduğu bir bölgede toplam eğrilik $\iint_R K\,dA$'nın, $\mathbf{N}(R)$'nin işaretli alanı olduğunu gösterir: $K > 0$ olan yerde artı, $K < 0$ olan yerde eksi. Gauss'un tanımı budur [@gauss1827, Madde 6]. @fig:gcv-area-ratio içindeki resim simidin iki küçük bölgesini ve görüntülerini gösterir.

::: figure fig:gcv-area-ratio {fig=g3-gcv-area-ratio width=1.0}
Solda: $A = 2$ ve $R = 0.8$ olan simidin iki küçük bölgesi, biri dış yarıda, biri iç yarıda. Sağda: bunların Gauss dönüşümü altında birim küre üzerindeki görüntüleri. Her alan oranı, bölgenin merkezindeki $\lvert K \rvert$ değerinden en çok $\%3$ farklıdır. Dış bölgenin görüntüsü yönlendirmeyi korur, iç bölgenin görüntüsü ise tersine çevirir.
:::

## Alan olarak toplam eğrilik

Dış normalli $r$ yarıçaplı kürenin Gauss dönüşümü $\mathbf{p} \mapsto \mathbf{p}/r$ dönüşümüdür ve $S^2$ üzerine birebirdir. Yani her kürenin toplam eğriliği $S^2$'nin alanıdır, yani $4\pi$. Bu, $K = 1/r^2$ ile $4\pi r^2$ alanının çarpımıyla uyumludur.

Simitte $\mathbf{N}(u, v) = (\cos v\cos u, \cos v\sin u, \sin v)$ Gauss dönüşümü, dış yarıyı iki kutbu çıkarılmış $S^2$ üzerine birebir olarak gönderir. Görüntünün alanı $4\pi$'dir ve yönlendirme korunur. İç yarı aynı küme üzerine gönderilir ve yönlendirme tersine çevrilir. Bu, @prop:gcv-torus-total sonucunu açıklar: simit küreyi zıt işaretlerle iki kez örter.

Bir silindir ya da koni, $S^2$'nin alanı $0$ olan bir eğrisi üzerine gönderilir ve bütün noktalarında $K = 0$'dır. Genel olarak, $K = 0$ olan yerde lemma $\mathbf{N}_u \times \mathbf{N}_v = \mathbf{0}$ verir. Orada Gauss dönüşümü yerel bir difeomorfizma değildir ve @fig:gmap-opening içindeki gibi bir parabolik çemberin yakınında yüzeyi katlar.

::: check chk:gcv-area-ratio
1. Yarıçapı $2$ olan kürenin bir bölgesinin alanı $0.1$'dir. Gauss görüntüsünün alanını bulun.
2. Simidin dış yarısı $0 \le v \le \pi/2$ bölgesini içerir. Bu bölgenin toplam eğriliğini bulun ve Gauss görüntüsünü betimleyin.
:::
