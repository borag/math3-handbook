---
title: Noktalar ve yer vektörleri
source: content/S23-vectors-and-complex-numbers/02-coordinates/02-position-vectors.md
source_hash: "d407ba0f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir noktanın yeri vardır, bir vektörün yoktur (@pit:vector-has-no-place). Yine de $O$ orijini bunları eşleştirmenin bir yolunu verir. Her $A$ noktası için $O$'yu $A$'ya götüren tek bir vektör vardır: $\overrightarrow{OA}$ vektörü. Her vektör de $O$'yu tek bir noktaya götürür.

::: definition def:coord-position-vector (Yer vektörü)
$O$ orijin olsun. Bir $A$ noktasının **yer vektörü**, $\overrightarrow{OA}$ vektörüdür. Onu noktanın küçük kalın harfiyle adlandırırız: $\mathbf{a} = \overrightarrow{OA}$, $\mathbf{b} = \overrightarrow{OB}$ ve böyle devam eder.
:::

::: lean def:coord-position-vector
:::

Sıradaki önerme, noktaların ve vektörlerin aynı sayı çiftlerini paylaşmasının nedenini gösterir.

::: proposition prop:coord-position (Bir yer vektörünün bileşenleri)
$A$ noktasının koordinatları $(a_1, a_2)$ ise yer vektörü $\mathbf{a} = (a_1, a_2)$ olur.
:::

::: proof
$A_1$, $x$ ekseni üzerindeki $(a_1, 0)$ noktası olsun. $O$'dan $A_1$'e gidiş, $x$ ekseni boyunca $a_1$ birimdir, yani $\overrightarrow{OA_1} = a_1\mathbf{e}_1$. $A_1$'den $A$'ya gidiş, $y$ ekseni yönünde $a_2$ birimdir, yani $\overrightarrow{A_1A} = a_2\mathbf{e}_2$. Üçgen kuralına göre $\mathbf{a} = \overrightarrow{OA_1} + \overrightarrow{A_1A} = a_1\mathbf{e}_1 + a_2\mathbf{e}_2$.
:::

::: lean prop:coord-position
:::

Şimdi herhangi iki nokta arasındaki vektörü bulabiliriz.

::: theorem thm:coord-arrow (Uç eksi başlangıç)
$A$ ve $B$ noktalarının yer vektörleri $\mathbf{a}$ ve $\mathbf{b}$ olsun. O zaman
$$ \overrightarrow{AB} = \mathbf{b} - \mathbf{a}. $$ {#eq:coord-arrow}
Koordinatlarla: $A = (a_1, a_2)$ ve $B = (b_1, b_2)$ ise $\overrightarrow{AB} = (b_1 - a_1, b_2 - a_2)$ olur.
:::

::: proof
Üçgen kuralına göre $\overrightarrow{OA} + \overrightarrow{AB} = \overrightarrow{OB}$, yani $\mathbf{a} + \overrightarrow{AB} = \mathbf{b}$. İki tarafa $-\mathbf{a}$ ekleyin. Koordinat biçimi @prop:coord-position ve @prop:coord-rules önermelerinden çıkar.
:::

::: lean thm:coord-arrow
:::

Bu kural “bitiş noktası eksi başlangıç noktası”dır, yani [uç eksi başlangıç]{.idx}. Bölüm 1'deki @eq:difference eşitliğiyle aynıdır; ortak nokta olarak $O$ alınır. @fig:coord-position içindeki resim bunu gösteriyor.

::: figure fig:coord-position {fig=s23-coord-position width=0.6}
$A = (1, 3)$ ve $B = (5, 4)$ noktaları ile yer vektörleri $\mathbf{a}$ ve $\mathbf{b}$. $A$'dan $B$'ye giden ok $\mathbf{b} - \mathbf{a} = (4, 1)$'dir, çünkü $\mathbf{a} + (\mathbf{b} - \mathbf{a}) = \mathbf{b}$.
:::

::: example ex:coord-fourth-vertex
$A = (1, 1)$, $B = (5, 2)$ ve $C = (6, 5)$ noktaları, $ABCD$ paralelkenarının üç köşesidir. $D$'yi bulun.

$ABCD$ paralelkenarında $AB$ ve $DC$ kenarları eşittir ve aynı yöne bakar, yani $\overrightarrow{DC} = \overrightarrow{AB}$. @eq:coord-arrow eşitliğinden $\mathbf{c} - \mathbf{d} = \mathbf{b} - \mathbf{a}$ olur, buradan
$$ \mathbf{d} = \mathbf{a} + \mathbf{c} - \mathbf{b} = (1 + 6 - 5, \ 1 + 5 - 2) = (2, 4). $$
Kontrol edin: $\overrightarrow{AD} = (1, 3)$ ve $\overrightarrow{BC} = (1, 3)$, bir paralelkenarın gerektirdiği gibi.
:::

## Sayıları aynı olan bir nokta ve bir vektör

$(3, 1)$ çifti, koordinatları 3 ve 1 olan noktayı adlandırabilir. Aynı çift $3\mathbf{e}_1 + \mathbf{e}_2$ vektörünü de adlandırabilir. Bunlar farklı nesnelerdir. $(3, 1)$ vektörünün düzlemin her noktasından başlayan bir oku vardır ve bu oklardan yalnızca biri $O$'dan başlar ve $(3, 1)$ noktasında biter (@fig:coord-same-vector).

::: figure fig:coord-same-vector {fig=s23-coord-same-vector width=0.65}
$(3, 1)$ vektörünün dört oku. Yalnızca $O$'dan çıkan ok $(3, 1)$ noktasında biter; bu ok o noktanın yer vektörüdür. $(1, 2)$ noktasından çıkan ok $(4, 3)$ noktasında biter.
:::

::: pitfall pit:coord-point-or-vector (Bir nokta ile bir vektörün sayıları aynı olabilir)
$(3, 1)$ vektörü, $(3, 1)$ noktasında “durmaz”. $A = (1, 2)$ ve $\overrightarrow{AB} = (3, 1)$ ise $B$ noktası $(4, 3)$'tür, $(3, 1)$ değil. Bir noktadan bir vektöre geçmek için yer vektörünü kullanın. Bir okun bittiği yeri bulmak için, vektörünü başlangıç noktasının yer vektörüne ekleyin: $\mathbf{b} = \mathbf{a} + \overrightarrow{AB}$.
:::

Demek ki bir noktaya bir vektör ekleyebiliriz: vektörü yer vektörüne ekleriz. İki noktayı da @eq:coord-arrow ile çıkarabiliriz. İki noktayı toplamanın anlamı yoktur: sonuç $O$'yu nereye koyduğumuza bağlıdır. İki yer vektörünün $\mathbf{a} + \mathbf{b}$ toplamı bir vektördür, ama onun verdiği nokta orijini kaydırdığımızda yer değiştirir.

::: pitfall pit:coord-head-tail (Uç eksi başlangıçta sıra)
$\overrightarrow{AB} = \mathbf{b} - \mathbf{a}$, yani bitiş noktası eksi başlangıç noktası. $\mathbf{a} - \mathbf{b}$ sırası $\overrightarrow{BA}$'yı, yani ters vektörü verir. Küçük bir resimle deneyin: $A = (0, 0)$'dan $B = (2, 0)$'a giden vektör sağa bakmalıdır ve $(2, 0) - (0, 0) = (2, 0)$ öyledir.
:::

## Bileşenlerle paralel vektörler

Bölüm 1'de, bir vektör ötekinin katı olduğunda iki vektör paraleldir (@def:parallel-vectors). Bileşenlerle, katı tahmin etmeyi gerektirmeyen bir test vardır.

::: proposition prop:coord-parallel (Paralel vektörler için bir test)
$\mathbf{u} = (u_1, u_2)$ ve $\mathbf{v} = (v_1, v_2)$, $\mathbf{0}$ olmayan vektörler olsun. O zaman ancak ve ancak şu eşitlik varsa $\mathbf{u}$ ve $\mathbf{v}$ paraleldir:
$$ u_1 v_2 - u_2 v_1 = 0. $$ {#eq:coord-parallel}
:::

::: proof
$\mathbf{v} = t\mathbf{u}$ ise $v_1 = t u_1$ ve $v_2 = t u_2$ olur, yani $u_1 v_2 - u_2 v_1 = t u_1 u_2 - t u_2 u_1 = 0$.

Şimdi $u_1 v_2 = u_2 v_1$ olsun. $\mathbf{u} \ne \mathbf{0}$ olduğundan $u_1$ ve $u_2$'den biri 0 değildir. $u_1 \ne 0$ olsun ve $t = v_1 / u_1$ alalım. O zaman $v_1 = t u_1$ ve $v_2 = u_2 v_1 / u_1 = t u_2$ olur. Yani $\mathbf{v} = t\mathbf{u}$. $u_2 \ne 0$ durumu, bileşenlerin rolleri değiştirilerek aynı biçimde gösterilir.
:::

::: lean prop:coord-parallel
:::

$u_1 v_2 - u_2 v_1$ sayısı, A1 Doğrusal Cebir'de iki vektörün determinantı olarak yeniden karşınıza çıkar. @exr:coord-area alıştırması bunun bir alanı ölçtüğünü gösterir.

::: example ex:coord-collinear
$A = (-1, 2)$, $B = (2, 3)$ ve $C = (8, 5)$ noktaları bir doğru üzerinde midir?

Bölüm 1'deki @prop:collinear-points gereğince $\overrightarrow{AB}$ ve $\overrightarrow{AC}$ vektörlerinin paralel olup olmadığını test ederiz. $\overrightarrow{AB} = (3, 1)$ ve $\overrightarrow{AC} = (9, 3)$ olur ve $3 \cdot 3 - 1 \cdot 9 = 0$'dır. Demek ki noktalar bir doğru üzerindedir. Gerçekten de $\overrightarrow{AC} = 3\overrightarrow{AB}$ olur.
:::

::: check chk:coord-position
1. $P = (2, -1)$ ve $Q = (-3, 4)$ için $\overrightarrow{PQ}$'yu bulun.
2. $(2, 5)$ vektörünün oku $(1, -1)$ noktasından başlıyor. Nerede biter?
3. $(4, -6)$ ve $(-6, 9)$ paralel midir?
:::
