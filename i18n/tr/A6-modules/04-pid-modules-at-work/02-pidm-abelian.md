---
title: Bağıntılardan değişmeli gruplar
source: content/A6-modules/04-pid-modules-at-work/02-pidm-abelian.md
source_hash: "818084cb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Bağıntılardan değişmez çarpanlara

Bir değişmeli grup çoğu zaman üreteçler ve bağıntılarla verilir. $e_1, e_2$ üreteçlerini ve şu bağıntıları alın:
$$ 2e_1 + 2e_2 = 0, \qquad -2e_1 + 4e_2 = 0 . $$
Her bağıntıyı bir katsayı sütunu olarak yazın. Grup $G = \mathbb{Z}^2 / A\mathbb{Z}^2$ olur; burada $A$ şu matristir:
$$ A = \begin{pmatrix} 2 & -2 \\ 2 & 4 \end{pmatrix} , $$
çünkü bağıntıların $0$ olmaya zorladığı $a_1e_1 + a_2e_2$ elemanları, sütunların tam sayı bileşimleridir. Burada $\Delta_1 = 2$ ve $\Delta_2 = \det A = 12$ olur. Bu yüzden Smith normal biçimi $\operatorname{diag}(2, 6)$ ve $G \cong \mathbb{Z}/2 \oplus \mathbb{Z}/6$ olur. @fig:pidm-relations içindeki resim, $\mathbb{Z}^2$ içindeki $A\mathbb{Z}^2$ kafesini çiziyor. Taban hücresinin alanı $|\det A| = 12$'dir ve hücre $\mathbb{Z}^2$'nin $12$ noktasını içerir. Bu noktalar $G$'nin her elemanına birer tane karşılık gelir.

::: figure fig:pidm-relations {fig=a6-pidm-relations width=0.9}
Solda: $\mathbb{Z}^2$ kafesi. $(2, 2)$ ve $(-2, 4)$ bağıntılarının gerdiği $A\mathbb{Z}^2$ noktaları işaretlenmiştir. İki bağıntının gerdiği hücre renklendirilmiştir ve bir köşesiyle sayılan $12$ noktası, $G = \mathbb{Z}^2 / A\mathbb{Z}^2$ grubunun elemanlarıdır. Sağda: aynı $12$ eleman, $2 \times 6$ hücrelik bir ızgara olarak. Bu, Smith normal biçiminin verdiği $\mathbb{Z}/2 \oplus \mathbb{Z}/6$ grubudur.
:::

Sonlu üreteçli herhangi bir değişmeli grup için adımlar şunlardır.

1. $e_1, \dots, e_n$ üreteçlerini seçin ve her $\sum_i a_i e_i = 0$ bağıntısını $(a_1, \dots, a_n)$ sütunu olarak yazın. $k$ sütunu $n \times k$ boyutlu bir $A$ matrisine koyun.
2. $A$'nın Smith normal biçimini $\operatorname{diag}(d_1, \dots, d_r, 0, \dots)$ bulun. Burada $d_i > 0$'dır.
3. @eq:pidm-presented ile $G \cong \mathbb{Z}/d_1 \oplus \dots \oplus \mathbb{Z}/d_r \oplus \mathbb{Z}^{n - r}$ sonucunu okuyun ve $d_i = 1$ olan toplam terimlerini atın.

Geriye kalan $d_i$ sayıları, @cor:snf-abelian-groups içindeki değişmez çarpanlardır. $n - r$ ise ranktır. @sec:pidm-by-hand içindeki üç matris için bu, sırasıyla $\mathbb{Z}/2 \oplus \mathbb{Z}/2 \oplus \mathbb{Z}/12$, sonra $\mathbb{Z}/3$, sonra $\mathbb{Z}/2 \oplus \mathbb{Z}/2 \oplus \mathbb{Z}/36$ verir. $A$ kare matris ve $\det A \neq 0$ ise grup sonludur ve @prop:fab-index-det içindeki gibi mertebesi $|\det A|$'dır.

## Mertebesi 360 olan değişmeli gruplar

@cor:snf-abelian-groups içindeki madde 3 gereğince, sonlu bir değişmeli grup, mertebeleri asal kuvvet olan devirli grupların direkt toplamıdır ve bu mertebeleri grup belirler. Bu yüzden mertebesi $p^e$ olan değişmeli gruplar, $e$'nin bölüntülerine karşılık gelir. $n = p_1^{e_1} \cdots p_s^{e_s}$ için her asala bir bölüntü seçeriz.

::: proposition prop:pidm-count-360 (Mertebesi 360 olan değişmeli gruplar)
Mertebesi $360 = 2^3 \cdot 3^2 \cdot 5$ olan değişmeli gruplar, izomorfizma farkıyla tam altı tanedir. Bunların değişmez çarpanları şu listelerdir:
$$ [360], \quad [3, 120], \quad [2, 180], \quad [6, 60], \quad [2, 2, 90], \quad [2, 6, 30] , $$
ve mertebesi $2$ ve mertebesi $3$ olan eleman sayıları bu sırayla $(1, 2)$, $(1, 8)$, $(3, 2)$, $(3, 8)$, $(7, 2)$ ve $(7, 8)$'dir. Bu iki sayı altı grubu birbirinden ayırır.
:::

::: proof
$2$'nin $3$ olan üssünün üç bölüntüsü vardır: $3$, $2 + 1$ ve $1 + 1 + 1$. $3$'ün $2$ olan üssünün iki bölüntüsü vardır: $2$ ve $1 + 1$. $5$'in $1$ olan üssünün tek bölüntüsü vardır. Bu, $3 \cdot 2 \cdot 1 = 6$ grup verir. Örneğin $2^2, 2, 3, 3, 5$ elemanter bölenleri için @thm:snf-elementary, her asalın en büyük kuvvetini son değişmez çarpana, sonrakileri ondan önceki çarpana koyar: $d_2 = 4 \cdot 3 \cdot 5 = 60$ ve $d_1 = 2 \cdot 3 = 6$. Öteki beş liste de aynı biçimde bulunur.

$\mathbb{Z}/d$ içinde, bir $p$ asalı için $px = 0$ denkleminin $\gcd(p, d)$ çözümü vardır: $x$, $d/\gcd(p, d)$ sayısının katı olmalıdır. $G = \mathbb{Z}/d_1 \oplus \dots \oplus \mathbb{Z}/d_t$ içinde çözümler, çözümlerin demetleridir. Bu yüzden $p^m$ çözüm vardır. Burada $m$, $p$ ile bölünen $d_i$ sayısıdır. Mertebesi $p$ olan elemanlar, $0$ dışındaki bu çözümlerdir. Bu yüzden $p^m - 1$ tanedir. $p = 2$ için altı listede $m = 1, 1, 2, 2, 3, 3$ olur. $p = 3$ için $m = 1, 2, 1, 2, 1, 2$ olur.
:::

@fig:pidm-groups-360 içindeki resim altı grubu gösteriyor. İspattaki $m$ sayısı, $p$ için bölüntünün parça sayısıdır. Bu yüzden asal mertebeli elemanların sayıları yalnızca parça sayılarını görür ve genelde grupları birbirinden ayırmaz: $\mathbb{Z}/4 \oplus \mathbb{Z}/4$ ile $\mathbb{Z}/2 \oplus \mathbb{Z}/8$ gruplarının ikisinde de mertebesi $2$ olan $3$ eleman vardır. $4x = 0$ denkleminin çözümleri bu ikisini ayırır: birinci grupta $16$, ikinci grupta $8$ çözüm vardır.

::: figure fig:pidm-groups-360 {fig=a6-pidm-groups-360 width=0.95}
Mertebesi $360$ olan altı değişmeli grup, @prop:pidm-count-360 içindeki sırayla. Her grup, $2$ asalı için $3$'ün bir bölüntüsünü ve $3$ asalı için $2$'nin bir bölüntüsünü seçer. Bunlar, en büyük parça önce gelecek biçimde kutu sütunları olarak çizilmiştir ve her asal için bir satır vardır. $5$ asalı birinci sütuna bir kutu ekler. Değişmez çarpanlar, sütunlar boyunca alınan çarpımlardır. Her grubun altındaki iki sayı, mertebesi $2$ ve mertebesi $3$ olan elemanlarını sayar.
:::

Devirli $\mathbb{Z}/360$ grubunun mertebesi $360$ olan $\varphi(360) = 360 \cdot \tfrac{1}{2} \cdot \tfrac{2}{3} \cdot \tfrac{4}{5} = 96$ elemanı vardır. Diğer beş grubun böyle elemanı yoktur, çünkü $\mathbb{Z}/d_1 \oplus \dots \oplus \mathbb{Z}/d_t$ içinde her $x$ elemanı $d_t x = 0$ sağlar ve $t \geq 2$ iken $d_t < 360$'tır. Bu, $\mathbb{Z}/360$'ın tek devirli grup olduğunun bir başka ispatını verir.

::: check chk:pidm-abelian
1. $e_1, e_2, e_3$ üreteçleri ve $2e_1 = 0$, $4e_2 = 0$, $6e_3 = 0$, $e_1 + e_2 + e_3 = 0$ bağıntılarıyla verilen grubu bulun.
2. Mertebesi $16$ olan değişmeli grupların değişmez çarpanlarını sıralayın.
3. $\mathbb{Z}/2 \oplus \mathbb{Z}/6 \oplus \mathbb{Z}/30$ grubunun mertebesi $2$ olan kaç elemanı, mertebesi $5$ olan kaç elemanı vardır?
:::
