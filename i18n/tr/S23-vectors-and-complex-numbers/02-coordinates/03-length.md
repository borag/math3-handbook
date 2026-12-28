---
title: Uzunluk ve uzaklık
source: content/S23-vectors-and-complex-numbers/02-coordinates/03-length.md
source_hash: "f77016a4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir vektörün [[length>|uzunluğu]] $\lVert \mathbf{v} \rVert$, oklarının her birinin uzunluğudur (Bölüm 1). Bileşenlerle çalışırken bu uzunluğu Pisagor bağıntısı hesaplar.

::: proposition prop:coord-length (Bileşenlerle uzunluk)
$\mathbf{v} = (a, b)$ olsun. O zaman
$$ \lVert \mathbf{v} \rVert = \sqrt{a^2 + b^2}. $$ {#eq:coord-length}
:::

::: proof
$\mathbf{v}$ vektörünün okunu $O$ noktasından $V = (a, b)$ noktasına çizin ve $V_1 = (a, 0)$ deyin. $a$ ve $b$ sıfır değilse $O V_1 V$, $V_1$ köşesinde dik açısı olan bir üçgendir (@fig:coord-length). Dik kenarlarının uzunlukları $|a|$ ve $|b|$'dir, hipotenüsü ise oktur. Pisagor bağıntısına göre $\lVert \mathbf{v} \rVert^2 = |a|^2 + |b|^2 = a^2 + b^2$. $a = 0$ ya da $b = 0$ ise ok bir eksenin üzerindedir ve uzunluğu $|b|$ ya da $|a|$ olur. Bu da yine $\sqrt{a^2 + b^2}$'dir.
:::

::: lean prop:coord-length
:::

::: figure fig:coord-length {fig=s23-coord-length width=0.55}
$(4, 3)$ vektörü, dik kenarları 4 ve 3 olan bir dik üçgenin hipotenüsüdür. Uzunluğu $\sqrt{4^2 + 3^2} = 5$'tir.
:::

Kareler, bileşenlerin işaretlerini ortadan kaldırır: $\lVert (-4, 3) \rVert = \sqrt{16 + 9} = 5$ olur. Sola doğru bir hareket, aynı hareketin sağa doğru olanı kadar uzundur.

::: corollary cor:coord-distance (İki nokta arasındaki uzaklık)
$A = (a_1, a_2)$ ile $B = (b_1, b_2)$ arasındaki uzaklık şudur:
$$ AB = \lVert \overrightarrow{AB} \rVert = \sqrt{(b_1 - a_1)^2 + (b_2 - a_2)^2}. $$ {#eq:coord-distance}
:::

::: proof
$AB$ uzaklığı, $A$'dan $B$'ye giden okun uzunluğudur ve @thm:coord-arrow gereğince $\overrightarrow{AB} = (b_1 - a_1, b_2 - a_2)$ olur. @prop:coord-length önermesini uygulayın.
:::

::: lean cor:coord-distance
:::

::: example ex:coord-triangle-sides
$A = (1, 1)$, $B = (5, 3)$ ve $C = (0, 3)$ olsun. O zaman $\overrightarrow{AB} = (4, 2)$, $\overrightarrow{AC} = (-1, 2)$ ve $\overrightarrow{BC} = (-5, 0)$ olur. Böylece
$$ AB = \sqrt{20}, \qquad AC = \sqrt{5}, \qquad BC = 5. $$
$AB^2 + AC^2 = 20 + 5 = 25 = BC^2$ olduğundan, Pisagor bağıntısının karşıtı $A$ köşesindeki açının dik açı olduğunu söyler. Dik açılar için daha kısa bir test Bölüm 3'te verilir.
:::

## Birim vektörler

Uzunluğu 1 olan bir vektöre [[unit-vector>]] denir. $\mathbf{e}_1$ ve $\mathbf{e}_2$ vektörleri birim vektördür ve daha pek çoğu vardır. $\mathbf{v} \ne \mathbf{0}$ vektörüyle aynı yönü gösteren bir birim vektör elde etmek için $\mathbf{v}$'yi uzunluğuna bölün:
$$ \frac{1}{\lVert \mathbf{v} \rVert}\,\mathbf{v}. $$ {#eq:coord-unit}
Bölüm 1'deki @eq:length-of-multiple gereğince bu vektörün uzunluğu $\frac{1}{\lVert \mathbf{v} \rVert}\lVert \mathbf{v} \rVert = 1$ olur. $1/\lVert \mathbf{v} \rVert$ sayısı pozitif olduğu için de $\mathbf{v}$ ile aynı yönü gösterir. Bu adıma çoğu zaman vektörü [normalleştirmek]{.idx} denir.

::: example ex:coord-unit
$\mathbf{v} = (3, 4)$ olsun. O zaman $\lVert \mathbf{v} \rVert = 5$ olur ve $\mathbf{v}$ yönündeki birim vektör $\left(\tfrac{3}{5}, \tfrac{4}{5}\right)$'tir. Kontrol edin: $\tfrac{9}{25} + \tfrac{16}{25} = 1$. Aynı yönde uzunluğu 10 olan bir vektör $10\left(\tfrac{3}{5}, \tfrac{4}{5}\right) = (6, 8)$'dir.
:::

Bütün birim vektörlerin $O$'dan çıkan okları, $O$ merkezli 1 yarıçaplı çemberin üzerinde, yani [birim çember]{.idx} üzerinde biter (@fig:coord-unit).

::: figure fig:coord-unit {fig=s23-coord-unit width=0.55}
Birim vektörler birim çemberin üzerinde biter. $(4, 3)$ ve $(-1, 2)$ vektörleri, kendi yönlerindeki $(0.8, 0.6)$ ve $(-1/\sqrt{5}, 2/\sqrt{5})$ birim vektörlerine küçülür.
:::

## Uzunluk ve yön

$x$ ekseniyle saat yönünün tersine ölçülen $\theta$ açısını yapan bir birim vektör, birim çemberin $(\cos\theta, \sin\theta)$ noktasında biter. O yönde uzunluğu $r$ olan bir vektör şudur:
$$ \mathbf{v} = r \begin{bmatrix} \cos\theta \\ \sin\theta \end{bmatrix} = \begin{bmatrix} r\cos\theta \\ r\sin\theta \end{bmatrix}. $$ {#eq:coord-polar}
Fizikte ve denizcilikte bir vektör çoğu zaman uzunluğu ve yönüyle verilir. @eq:coord-polar bunu bileşenlere çevirir.

::: example ex:coord-two-forces
İki ip bir direği çekiyor. Birincisi $x$ ekseniyle $30^\circ$'lik açı yapan yönde 10 N'luk, ikincisi $120^\circ$ yönünde 8 N'luk kuvvetle çekiyor. Toplam kuvveti bulun.

@eq:coord-polar gereğince kuvvetler şunlardır:
$$ \mathbf{F}_1 = 10\begin{bmatrix} \cos 30^\circ \\ \sin 30^\circ \end{bmatrix} \approx \begin{bmatrix} 8.66 \\ 5 \end{bmatrix}, \qquad \mathbf{F}_2 = 8\begin{bmatrix} \cos 120^\circ \\ \sin 120^\circ \end{bmatrix} \approx \begin{bmatrix} -4 \\ 6.93 \end{bmatrix}. $$
Toplam kuvvet $\mathbf{F}_1 + \mathbf{F}_2 \approx (4.66, 11.93)$ olur ve uzunluğu $\sqrt{4.66^2 + 11.93^2} \approx 12.8$ N'dir. İki yön arasında $90^\circ$ vardır, bu yüzden Pisagor bağıntısı aynı uzunluğu verir: $\sqrt{10^2 + 8^2} = \sqrt{164} \approx 12.8$. @fig:coord-angle içindeki resim kuvvetleri gösteriyor.
:::

::: figure fig:coord-angle {fig=s23-coord-angle width=0.55}
@ex:coord-two-forces örneğindeki kuvvetler. Her kuvvetin bileşenleri $r\cos\theta$ ve $r\sin\theta$'dır. Toplam kuvvet, iki kuvvetin oluşturduğu dikdörtgenin köşegenidir.
:::

Bileşenlerden uzunluğa ve yöne geri dönerken $r$'yi bulmak için @eq:coord-length eşitliğini kullanın, $\theta$'yı ise $\cos\theta = a/r$ ve $\sin\theta = b/r$ eşitliklerinden bulun. Bu açıyı Bölüm 8 özenle inceler, çünkü karmaşık sayılarda önemli bir rol oynar.

::: pitfall pit:coord-length-sum (Uzunluk, bileşenlerin toplamı değildir)
$\lVert (3, 4) \rVert$ değeri 5'tir, $3 + 4 = 7$ değil. Ayrıca $\sqrt{a^2 + b^2}$ ifadesi $a + b$ değildir: $a = 3$ ve $b = 4$ ile deneyin. Negatif bir bileşen de karesiyle hesaba girer: $\lVert (-6, 8) \rVert = \sqrt{36 + 64} = 10$ olur, $\sqrt{-36 + 64}$ değil.
:::

::: check chk:coord-length
1. $\lVert (-5, 12) \rVert$ değerini ve $(2, 7)$ ile $(-1, 3)$ noktaları arasındaki uzaklığı bulun.
2. $(1, -1)$ yönündeki birim vektörü bulun.
3. $60^\circ$ yönünde uzunluğu 6 olan vektörü bileşenleriyle yazın.
:::
