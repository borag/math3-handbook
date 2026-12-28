---
title: Çözümler
source: content/S23-vectors-and-complex-numbers/02-coordinates/solutions.md
source_hash: "c072bbc1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:coord-components
1. $(4 - 1, 2 - 5) = (3, -3)$: 3 adım sağa ve 3 adım aşağı.
2. $\mathbf{u} + 2\mathbf{v} = (3 - 2, -2 + 10) = (1, 8)$ ve $3\mathbf{u} - \mathbf{v} = (9 + 1, -6 - 5) = (10, -11)$.
3. $x + 1 = 3$ ve $4 = 2y$, bu yüzden $x = 2$ ve $y = 2$.
:::

::: answer chk:coord-position
1. $\overrightarrow{PQ} = (-3 - 2, 4 - (-1)) = (-5, 5)$.
2. $(1 + 2, -1 + 5) = (3, 4)$ noktasında.
3. Evet: $4 \cdot 9 - (-6)(-6) = 36 - 36 = 0$. Aslında $(-6, 9) = -\tfrac{3}{2}(4, -6)$.
:::

::: answer chk:coord-length
1. $\sqrt{25 + 144} = 13$ ve $\sqrt{3^2 + 4^2} = 5$.
2. $\left(\tfrac{1}{\sqrt{2}}, -\tfrac{1}{\sqrt{2}}\right)$.
3. $6(\cos 60^\circ, \sin 60^\circ) = (3, 3\sqrt{3})$.
:::

::: answer chk:coord-dividing
1. $(1, 2)$.
2. $\mathbf{p} = \tfrac{1}{4}\mathbf{a} + \tfrac{3}{4}\mathbf{b} = (6, 0)$.
3. $\left(1, 3\right)$, çünkü $\tfrac{1 + 5 - 3}{3} = 1$ ve $\tfrac{2 - 1 + 8}{3} = 3$.
4. $t = \tfrac{1}{2}$.
:::

## Alıştırmalar

::: solution exr:coord-triangle-arrows
(a) $\overrightarrow{AB} = (3, 4)$, $\overrightarrow{BC} = (-6, -2)$ ve $\overrightarrow{CA} = (3, -2)$.

(b) Toplam $(3 - 6 + 3, 4 - 2 - 2) = (0, 0)$ olur. Üçgen kuralı bunu önceden söyler: $\overrightarrow{AB} + \overrightarrow{BC} = \overrightarrow{AC}$ ve $\overrightarrow{AC} + \overrightarrow{CA} = \overrightarrow{AA} = \mathbf{0}$.
:::

::: solution exr:coord-compute
(a) $(1 + 3 + 2, -2 + 0 - 5) = (6, -7)$.

(b) $(3 - 6, -6 - 0) = (-3, -6)$.

(c) $\tfrac{1}{2}(1, 5) = (0.5, 2.5)$.

(d) $2\mathbf{u} - 2\mathbf{w} + 2\mathbf{w} = 2\mathbf{u} = (2, -4)$. Bölüm 1'in kuralları işten tasarruf sağlar.
:::

::: solution exr:coord-point-or-vector
(a) Bitiş noktasının yer vektörü $(4, 1) + (2, -3) = (6, -2)$ olur.

(b) Sam, $\mathbf{v}$'nin $O$'dan başlayan okunu kullandı, oysa sorudaki ok $P$'den başlıyor.

(c) $(2, -3)$ noktası. $O$'dan çıkan oku ile $P$'den $(6, -2)$ noktasına giden ok paraleldir, aynı uzunluktadır ve aynı yöne bakar.
:::

::: solution exr:coord-lengths
(a) $\sqrt{36 + 64} = 10$, $\sqrt{4 + 4} = 2\sqrt{2}$, $\sqrt{25 + 144} = 13$ ve $7$.

(b) Noktalar arasındaki vektör $(4, -3)$ olduğu için uzaklık 5'tir. İkinci vektör $(0, 8)$ olduğu için uzaklık 8'dir.
:::

::: solution exr:coord-unit-vectors
(a) $\lVert (-8, 6) \rVert = 10$ olduğu için birim vektör $(-0.8, 0.6)$ olur. $\lVert (2, 2) \rVert = 2\sqrt{2}$ olduğu için birim vektör $\left(\tfrac{1}{\sqrt{2}}, \tfrac{1}{\sqrt{2}}\right)$ olur.

(b) $\lVert (3, -4) \rVert = 5$ olduğu için vektör $\tfrac{15}{5}(3, -4) = (9, -12)$ olur.
:::

::: solution exr:coord-solve-combination
$2a - b = 4$ ve $a + 3b = 9$ olmalıdır. İlk denklem $b = 2a - 4$ verir. O zaman $a + 6a - 12 = 9$ olur, yani $a = 3$ ve $b = 2$. Kontrol edin: $3(2, 1) + 2(-1, 3) = (6 - 2, 3 + 6) = (4, 9)$.
:::

::: solution exr:coord-no-combination
(a) $\mathbf{v} = -2\mathbf{u}$.

(b) Denklemler $a - 2b = 1$ ve $2a - 4b = 0$'dır. İkinci denklemin sol tarafı ilkinin sol tarafının iki katıdır, bu yüzden 0 değil 2 olması gerekirdi. İkisini birden sağlayan sayılar yoktur.

(c) Her bileşim $a\mathbf{u} + b\mathbf{v} = (a - 2b)\mathbf{u}$ olur, yani $\mathbf{u}$'nun bir katıdır. Bunlar, $O$'dan çıkan okları $O$ ile $(1, 2)$ noktasından geçen doğru üzerinde biten vektörlerdir.
:::

::: solution exr:coord-three-parallelograms
Dördüncü köşe $D$, verilen üç noktadan birinin karşısındadır. $B$'nin karşısında: $\mathbf{d} = \mathbf{a} + \mathbf{c} - \mathbf{b} = (-1, 2)$. $C$'nin karşısında: $\mathbf{d} = \mathbf{a} + \mathbf{b} - \mathbf{c} = (3, -2)$. $A$'nın karşısında: $\mathbf{d} = \mathbf{b} + \mathbf{c} - \mathbf{a} = (5, 4)$. Üç nokta bir üçgen oluşturur ve bu üçgenin kenarları, üç cevabın oluşturduğu üçgenin orta tabanlarıdır.
:::

::: solution exr:coord-collinear-k
$A = (1, 2)$ ile $\overrightarrow{AB} = (2, k - 2)$ ve $\overrightarrow{AC} = (6, 9)$ olur. @eq:coord-parallel gereğince $2 \cdot 9 - (k - 2) \cdot 6 = 0$, yani $k - 2 = 3$ ve $k = 5$.
:::

::: solution exr:coord-ratio
(a) $\mathbf{p} = \tfrac{3\mathbf{a} + 2\mathbf{b}}{5} = \left(\tfrac{-3 + 18}{5}, \tfrac{12 - 2}{5}\right) = (3, 2)$.

(b) $\mathbf{q} = \tfrac{2\mathbf{a} + 3\mathbf{b}}{5} = \left(\tfrac{-2 + 27}{5}, \tfrac{8 - 3}{5}\right) = (5, 1)$.

(c) İki orta nokta da $(4, 1.5)$ olur. Genel olarak $\mathbf{p} + \mathbf{q} = \tfrac{5\mathbf{a} + 5\mathbf{b}}{5} = \mathbf{a} + \mathbf{b}$ olduğu için $\tfrac{1}{2}(\mathbf{p} + \mathbf{q})$ ve $\tfrac{1}{2}(\mathbf{a} + \mathbf{b})$ orta noktaları eşittir.
:::

::: solution exr:coord-isosceles
$\overrightarrow{AB} = (4, 2)$, $\overrightarrow{AC} = (1, 3)$ ve $\overrightarrow{CB} = (3, -1)$. Buradan $AB = \sqrt{20}$, $AC = \sqrt{10}$ ve $CB = \sqrt{10}$ olur. Üçgen, $AC = CB$ olan bir ikizkenar üçgendir. Ayrıca $AC^2 + CB^2 = 20 = AB^2$ olduğundan, Pisagor bağıntısının karşıtına göre dik açı $C$'dedir.
:::

::: solution exr:coord-balance
$\mathbf{F}_3 = -(\mathbf{F}_1 + \mathbf{F}_2) = -(-2, 6) = (2, -6)$. Büyüklüğü $\sqrt{4 + 36} = 2\sqrt{10} \approx 6.3$ N'dur.
:::

::: hint exr:coord-midpoint-triangle
$\mathbf{d}$, $\mathbf{e}$ ve $\mathbf{f}$'yi orta nokta formülüyle yazın ve toplayın.
:::

::: solution exr:coord-midpoint-triangle
$\mathbf{d} = \tfrac{1}{2}(\mathbf{b} + \mathbf{c})$, $\mathbf{e} = \tfrac{1}{2}(\mathbf{c} + \mathbf{a})$ ve $\mathbf{f} = \tfrac{1}{2}(\mathbf{a} + \mathbf{b})$ olur. Buradan $\mathbf{d} + \mathbf{e} + \mathbf{f} = \mathbf{a} + \mathbf{b} + \mathbf{c}$ çıkar. 3'e bölün: $\tfrac{1}{3}(\mathbf{d} + \mathbf{e} + \mathbf{f})$ ve $\tfrac{1}{3}(\mathbf{a} + \mathbf{b} + \mathbf{c})$ ağırlık merkezleri eşittir.
:::

::: hint exr:coord-equidistant
@eq:coord-distance ile $PA^2 = PB^2$ yazın. $x^2$ ve $y^2$ kareleri sadeleşir.
:::

::: solution exr:coord-equidistant
(a) $P = (0, y)$ için: $4 + (y - 1)^2 = 36 + (y - 5)^2$. Açın: $y^2 - 2y + 5 = y^2 - 10y + 61$, yani $8y = 56$ ve $y = 7$. Nokta $(0, 7)$'dir.

(b) $PA = PB$ ile $PA^2 = PB^2$ aynı şeydir, yani $(x - 2)^2 + (y - 1)^2 = (x - 6)^2 + (y - 5)^2$. Açın ve $x^2$ ile $y^2$'yi sadeleştirin: $-4x + 4 - 2y + 1 = -12x + 36 - 10y + 25$. Buradan $8x + 8y = 56$, yani $x + y = 7$ olur. Her adım tersinden de okunabilir, bu yüzden iki koşul denktir.

(c) Orta nokta $(4, 3)$'tür ve $4 + 3 = 7$. $A$'ya ve $B$'ye eşit uzaklıkta olduğu için denklemi sağlamak zorundadır.
:::

::: hint exr:coord-area
Dikdörtgenin alanı $a_1 b_2$'dir. @fig:coord-area içindeki üç dik üçgeni çıkarın.
:::

::: solution exr:coord-area
Üç dik üçgenin dik kenarları $a_1$ ve $a_2$, $b_1$ ve $b_2$, ayrıca $a_1 - b_1$ ve $b_2 - a_2$'dir. Bu yüzden $OAB$ üçgeninin alanı şudur:
$$ a_1 b_2 - \tfrac{1}{2}a_1 a_2 - \tfrac{1}{2}b_1 b_2 - \tfrac{1}{2}(a_1 - b_1)(b_2 - a_2). $$
Son çarpım $a_1 b_2 - a_1 a_2 - b_1 b_2 + a_2 b_1$'dir. Bu yerine konunca $a_1 a_2$ ve $b_1 b_2$ terimleri sadeleşir ve alan $\tfrac{1}{2}a_1 b_2 - \tfrac{1}{2}a_2 b_1$ olur.
:::

::: hint exr:coord-parallelogram-cut
$A$'yı orijine koyun ve $B$ ile $D$'nin yer vektörlerine $\mathbf{b}$ ve $\mathbf{d}$ deyin. O zaman $\mathbf{c} = \mathbf{b} + \mathbf{d}$ olur. $AM$'nin noktalarını $s\mathbf{m}$, $BD$'nin noktalarını $(1 - u)\mathbf{b} + u\mathbf{d}$ olarak yazın ve @thm:two-directions teoremini kullanın.
:::

::: solution exr:coord-parallelogram-cut
$A$ orijinde iken $\mathbf{m} = \tfrac{1}{2}(\mathbf{c} + \mathbf{d}) = \tfrac{1}{2}\mathbf{b} + \mathbf{d}$ olur. $P$ noktası iki doğru parçası üzerinde de olduğu için bazı $s$ ve $u$ sayıları için $s(\tfrac{1}{2}\mathbf{b} + \mathbf{d}) = (1 - u)\mathbf{b} + u\mathbf{d}$ olur. $\mathbf{b}$ ve $\mathbf{d}$ vektörleri paralel olmadığı için @thm:two-directions gereğince sayıları karşılaştırabiliriz: $\tfrac{s}{2} = 1 - u$ ve $s = u$. Buradan $\tfrac{u}{2} = 1 - u$ ve $u = \tfrac{2}{3}$ bulunur. @prop:coord-segment gereğince $BP = \tfrac{2}{3} BD$ olur, yani $BP : PD = 2 : 1$.
:::

::: hint exr:coord-plane-wind
$060^\circ$ yön açısı doğu yönünün $30^\circ$ üstüdür, bu yüzden $\theta = 30^\circ$ ile @eq:coord-polar eşitliğini kullanın. Sonunda doğunun üstündeki açıyı yön açısına çevirin.
:::

::: solution exr:coord-plane-wind
(a) Havada: $500(\cos 30^\circ, \sin 30^\circ) \approx (433.0, 250)$. Rüzgâr: $(80, 0)$.

(b) Yere göre hız yaklaşık $(513.0, 250)$ olur. Sürat $\sqrt{513.0^2 + 250^2} \approx 571$ km/sa olur. Doğunun üstündeki açı için $\tan\theta = 250 / 513.0$ olduğundan $\theta \approx 26^\circ$ olur ve yön açısı $90^\circ - 26^\circ = 064^\circ$'dir.
:::

::: hint exr:coord-stewart
$A$'yı orijin alın ve $B$ ile $C$'nin yer vektörleri $\mathbf{p} = (p_1, p_2)$ ve $\mathbf{q} = (q_1, q_2)$ olsun, yani $\lVert \mathbf{p} \rVert = c$ ve $\lVert \mathbf{q} \rVert = b$. @eq:coord-section gereğince $D$'nin yer vektörü $\frac{n\mathbf{p} + m\mathbf{q}}{a}$'dır. $d^2$'yi koordinatlarla hesaplayın. $p_1 q_1 + p_2 q_2$ karışık terimi $a^2 = (q_1 - p_1)^2 + (q_2 - p_2)^2$ ifadesinde de bulunur, bu yüzden onu yerine koyabilirsiniz. Kenarortay için $m = n = 3$ olur ve cevap $2\sqrt{7}$'dir.
:::
