---
title: Çözümler
source: content/S19-trigonometry/04-sine-cosine-laws/solutions.md
source_hash: "996d36a7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:law-obtuse
1. $\sin 135^\circ = \sin 45^\circ = \frac{\sqrt2}{2}$ ve $\cos 150^\circ = -\cos 30^\circ = -\frac{\sqrt3}{2}$.
2. $\sin 155^\circ = \sin 25^\circ \approx 0.4226$ ve $\cos 155^\circ = -\cos 25^\circ \approx -0.9063$.
3. $\sin \theta = \frac{\sqrt2}{2}$ eşitliği $\theta = 45^\circ$ ve $\theta = 135^\circ$ için sağlanır. $\cos \theta = -\frac12$ eşitliği yalnızca $\theta = 120^\circ$ için sağlanır.
:::

::: answer chk:law-sines
1. Alan $\frac12 \cdot 6 \cdot 9 \sin 150^\circ = 27 \cdot \frac12 = 13.5$ olur.
2. $B = 180^\circ - 35^\circ - 100^\circ = 45^\circ$ olur, bu yüzden $b = \frac{10 \sin 45^\circ}{\sin 35^\circ} \approx 12.33$.
3. @thm:law-sines-circle gereğince kenarlar $2R \sin 30^\circ = 5$, $2R \sin 60^\circ = 5\sqrt3$ ve $2R \sin 90^\circ = 10$ olur.
:::

::: answer chk:law-cosines
1. $a^2 = 25 + 64 - 80 \cos 60^\circ = 49$ olur, bu yüzden $a = 7$.
2. En büyük açı 13 uzunluğundaki kenarın karşısındadır: $\cos C = \frac{49 + 64 - 169}{112} = -\frac12$, bu yüzden $C = 120^\circ$.
3. $11^2 = 121 > 6^2 + 9^2 = 117$ olduğundan 11 uzunluğundaki kenarın karşısındaki açının kosinüsü negatiftir ve üçgen geniş açılı üçgendir.
:::

::: answer chk:law-solving
1. $h = 10 \sin 50^\circ \approx 7.66$. $a = 8$ için $h < a < b$ olduğundan iki üçgen vardır. $a = 7$ için $a < h$ olduğundan hiç üçgen yoktur.
2. $\cos A = \frac{64 + 81 - 49}{144} = \frac23$ olur, bu yüzden $A \approx 48.19^\circ$. $\cos B = \frac{81 + 49 - 64}{126} = \frac{11}{21}$ olur, bu yüzden $B \approx 58.41^\circ$. O zaman $C \approx 73.40^\circ$.
3. Burada $A$ geniş açıdır ve $a > b$ olduğundan bir üçgen vardır. $\sin B = \frac{10 \sin 120^\circ}{14} \approx 0.6186$ ve $B$ dar açı olduğundan $B \approx 38.21^\circ$. O zaman $C \approx 21.79^\circ$ ve $c = \frac{14 \sin C}{\sin 120^\circ} \approx 6.00$. Kosinüs teoremi $c = 6$ sonucunu doğrular: $196 = 100 + 36 + 60$.
:::

## Alıştırmalar

::: solution exr:law-supplement
(a) $\sin 160^\circ = \sin 20^\circ \approx 0.3420$, $\cos 160^\circ = -\cos 20^\circ \approx -0.9397$ ve $\tan 160^\circ \approx \frac{0.3420}{-0.9397} \approx -0.3640$.

(b) Sinüs, $60^\circ$ ve $120^\circ$ için $\frac{\sqrt3}{2}$'tür. Kosinüs yalnızca $135^\circ$ için $-\frac{\sqrt2}{2}$'dir.
:::

::: solution exr:law-area-one
Alan $\frac12 \cdot 8 \cdot 11 \sin 140^\circ = 44 \sin 40^\circ \approx 28.28$ olur.
:::

::: solution exr:law-aas
$C = 180^\circ - 48^\circ - 75^\circ = 57^\circ$. O zaman $b = \frac{9 \sin 75^\circ}{\sin 48^\circ} \approx 11.70$ ve $c = \frac{9 \sin 57^\circ}{\sin 48^\circ} \approx 10.16$.
:::

::: solution exr:law-sas-exact
$a^2 = 9 + 64 - 48 \cos 60^\circ = 73 - 24 = 49$ olur, bu yüzden $a = 7$. @chk:law-cosines içindeki 5, 7 ve 8 kenarlı üçgende de 7 uzunluğundaki kenarın karşısındaki açı $60^\circ$'dir.
:::

::: solution exr:law-sss-exact
En büyük açı 7 uzunluğundaki kenarın karşısındadır: $\cos C = \frac{9 + 25 - 49}{30} = -\frac12$, bu yüzden $C = 120^\circ$.
:::

::: solution exr:law-type
En uzun kenarın karesini diğer iki karenin toplamıyla karşılaştırın. (a) $81 < 36 + 49 = 85$: dar açılı üçgen. (b) $169 = 25 + 144$: dik üçgen. (c) $64 > 16 + 36 = 52$: geniş açılı üçgen.
:::

::: solution exr:law-tree
$T$ köşesindeki açı $180^\circ - 62^\circ - 48^\circ = 70^\circ$ olur. $AT$ kenarı $B$ açısının karşısındadır, bu yüzden $AT = \frac{150 \sin 48^\circ}{\sin 70^\circ} \approx 118.63$ m. Genişlik $AT \sin 62^\circ \approx 104.74$ m olur.
:::

::: solution exr:law-across
$AB^2 = 420^2 + 380^2 - 2 \cdot 420 \cdot 380 \cos 65^\circ \approx 185900$ olur, bu yüzden $AB \approx 431.2$ m.
:::

::: solution exr:law-circumradius
$c = 9$ olsun. O zaman $\cos C = \frac{49 + 64 - 81}{112} = \frac27$ ve $\sin C = \sqrt{1 - \frac{4}{49}} = \frac{3\sqrt5}{7}$. @thm:law-sines-circle gereğince şu eşitlik geçerlidir:
$$ R = \frac{c}{2 \sin C} = \frac{9 \cdot 7}{6\sqrt5} = \frac{21}{2\sqrt5} = \frac{21\sqrt5}{10} \approx 4.70 . $$
:::

::: solution exr:law-count
Burada $h = 12 \sin 40^\circ \approx 7.71$. (a) $a = 7 < h$: hiç yok. (b) $h < 9 < 12$: iki tane. (c) $15 \ge 12$: bir tane. (d) $A$ geniş açıdır ve $a = 4 \le 5 = b$: hiç yok.
:::

::: solution exr:law-parallelogram
Paralelkenarın iki açısı $60^\circ$ ve $120^\circ$'dir. Her köşegen, kenarları 6 ve 10 olan bir üçgenin üçüncü kenarıdır. Bu yüzden köşegenler $\sqrt{36 + 100 - 120 \cos 60^\circ} = \sqrt{76} \approx 8.72$ ve $\sqrt{36 + 100 - 120 \cos 120^\circ} = \sqrt{196} = 14$ olur.
:::

::: solution exr:law-ships
2 saat sonra gemiler limandan 36 km ve 48 km uzaktadır. Rotaları arasındaki açı $155^\circ - 40^\circ = 115^\circ$'dir. Bu yüzden aralarındaki uzaklık $\sqrt{36^2 + 48^2 - 2 \cdot 36 \cdot 48 \cos 115^\circ} \approx 71.14$ km olur.
:::

::: solution exr:law-area-angles
Sinüs teoremi gereğince $b = \frac{a \sin B}{\sin A}$ olur. Bunu @prop:law-area içindeki $\frac12 ab \sin C$ alanında yerine koyun:
$$ \frac12 a \cdot \frac{a \sin B}{\sin A} \cdot \sin C = \frac{a^2 \sin B \sin C}{2 \sin A} . $$
:::

::: solution exr:law-projection
@cor:law-cos-angle gereğince şu eşitlik geçerlidir:
$$ b \cos C + c \cos B = \frac{a^2 + b^2 - c^2}{2a} + \frac{c^2 + a^2 - b^2}{2a} = \frac{2a^2}{2a} = a . $$
$B$ ve $C$ dar açı olduğunda, $A$'dan inen yüksekliğin ayağı $H$ noktası $B$ ile $C$ arasında kalır. O zaman $CH = b \cos C$ ve $HB = c \cos B$ olur ve toplamları $a$'dır.
:::

::: hint exr:law-heron
$1 - \cos C = \frac{2ab - a^2 - b^2 + c^2}{2ab} = \frac{c^2 - (a - b)^2}{2ab}$ yazın ve $1 + \cos C$ ifadesini de aynı biçimde bulun. Sonra her iki kare farkını çarpanlarına ayırın.
:::

::: solution exr:law-heron
(a) @cor:law-cos-angle gereğince şu eşitlikler geçerlidir:
$$ \begin{gathered} 1 - \cos C = \frac{c^2 - (a - b)^2}{2ab} = \frac{(c - a + b)(c + a - b)}{2ab}, \\ 1 + \cos C = \frac{(a + b)^2 - c^2}{2ab} = \frac{(a + b - c)(a + b + c)}{2ab} . \end{gathered} $$
Alan $\frac12 ab \sin C$ olduğundan $16 \cdot (\text{alan})^2 = 4a^2b^2 \sin^2 C = 4a^2b^2 (1 - \cos C)(1 + \cos C)$. $2ab$ çarpanları sadeleşir ve dört parantezin çarpımı kalır.

(b) Dört parantezin her birini 2'ye bölün: bunlar $s$, $s - a$, $s - b$ ve $s - c$ olur ve $16 \cdot (\text{alan})^2 = 16 s(s - a)(s - b)(s - c)$ bulunur. 13, 14 ve 15 için $s = 21$ ve alan $\sqrt{21 \cdot 8 \cdot 7 \cdot 6} = \sqrt{7056} = 84$ olur.
:::

::: hint exr:law-median
$AMB$ ve $AMC$ açıları bütünler açılardır, bu yüzden kosinüsleri ters işaretli sayılardır (@prop:law-supplement). Kosinüs teoreminin iki denklemini toplayın.
:::

::: solution exr:law-median
$\theta = \angle AMB$ olsun. O zaman $\angle AMC = 180^\circ - \theta$ ve $BM = MC = \frac{a}{2}$. Kosinüs teoremi gereğince şu eşitlikler geçerlidir:
$$ c^2 = m^2 + \frac{a^2}{4} - am \cos \theta, \qquad b^2 = m^2 + \frac{a^2}{4} + am \cos \theta . $$
Toplayın: $b^2 + c^2 = 2m^2 + \frac{a^2}{2}$. Bu yüzden $m^2 = \frac{2b^2 + 2c^2 - a^2}{4}$.
:::

::: hint exr:law-ssa-solve
Önce @prop:law-ssa içindeki gibi $a$'yı $h = b \sin A$ ile ve $b$ ile karşılaştırın.
:::

::: solution exr:law-ssa-solve
$h = 12 \sin 35^\circ \approx 6.88$ ve $h < 8 < 12$ olduğundan iki üçgen vardır. Sinüs teoremi $\sin B = \frac{12 \sin 35^\circ}{8} \approx 0.8604$ verir, bu yüzden $B \approx 59.36^\circ$ ya da $B \approx 120.64^\circ$. Birinci üçgende $C \approx 85.64^\circ$ ve $c = \frac{8 \sin C}{\sin 35^\circ} \approx 13.91$. İkincisinde $C \approx 24.36^\circ$ ve $c \approx 5.75$.
:::

::: hint exr:law-two-points
$AP$'yi $ABP$ üçgeninde, $AQ$'yu $ABQ$ üçgeninde sinüs teoremi ile bulun. Sonra $APQ$ üçgeninde kosinüs teoremini kullanın.
:::

::: solution exr:law-two-points
$ABP$ üçgeninde $P$ köşesindeki açı $180^\circ - 100^\circ - 45^\circ = 35^\circ$ olur, bu yüzden $AP = \frac{\sin 45^\circ}{\sin 35^\circ} \approx 1.2328$ km. $ABQ$ üçgeninde $Q$ köşesindeki açı $30^\circ$ olur, bu yüzden $AQ = \frac{\sin 110^\circ}{\sin 30^\circ} \approx 1.8794$ km. $PAQ$ açısı $100^\circ - 40^\circ = 60^\circ$'dir. Bu yüzden şunu buluruz:
$$ PQ^2 = AP^2 + AQ^2 - 2 \cdot AP \cdot AQ \cos 60^\circ \approx 1.5198 + 3.5321 - 2.3169 = 2.7350 , $$
ve $PQ \approx 1.654$ km.
:::

::: hint exr:law-isosceles-right
$\cos A$ ve $\cos B$ yerine @cor:law-cos-angle ifadelerini yazın, $2abc$ ile çarpın ve $a^2 - b^2$'yi çarpanlarına ayırın.
:::

::: solution exr:law-isosceles-right
@cor:law-cos-angle gereğince denklem $a \cdot \frac{b^2 + c^2 - a^2}{2bc} = b \cdot \frac{c^2 + a^2 - b^2}{2ca}$ olur. $2abc$ ile çarpın:
$$ a^2(b^2 + c^2 - a^2) = b^2(c^2 + a^2 - b^2) . $$
$a^2b^2$ terimleri sadeleşir ve $a^2c^2 - a^4 = b^2c^2 - b^4$ kalır. Bu yüzden $c^2(a^2 - b^2) = a^4 - b^4 = (a^2 - b^2)(a^2 + b^2)$ ve $(a^2 - b^2)(c^2 - a^2 - b^2) = 0$. Ya $a = b$ olur ve üçgen ikizkenardır, ya da $c^2 = a^2 + b^2$ olur ve @thm:pyt-converse gereğince $C = 90^\circ$'dir.
:::

::: hint exr:law-double
(a) $BCD$ açısı $A$'ya eşittir. Ayrıca $ADC$ üçgeninin $A$'ya eşit iki açısı vardır. (b) $ACE$ üçgeni ikizkenardır. $\frac{BA}{BC} = \frac{BE}{BA}$ olduğunu gösterin.
:::

::: solution exr:law-double
(a) Açıortay, $\angle BCD = \angle DCA = \frac{C}{2} = A$ eşitliğini verir. $CBD$ ve $ABC$ üçgenlerinin ortak açısı $B$'dir ve $\angle BCD = \angle BAC$ eşittir. Bu yüzden $C \to A$, $B \to B$, $D \to C$ eşlemesiyle benzerdirler. Böylece $\frac{BD}{BC} = \frac{BC}{BA}$ ve $\frac{CD}{AC} = \frac{BC}{BA}$, yani $BD = \frac{a^2}{c}$ ve $CD = \frac{ab}{c}$. $ADC$ üçgeninin $A$ ve $C$ köşelerindeki açıları eşittir, bu yüzden $AD = CD = \frac{ab}{c}$ (@thm:iso-converse). $AD + DB = c$ olduğundan $\frac{ab + a^2}{c} = c$ elde ederiz, yani $c^2 = a(a + b)$.

(b) $6^2 = 36 = 4 \cdot 9$. Şimdi $c^2 = a(a + b)$ olsun ve $E$, $BC$'nin $C$'den sonraki uzantısı üzerinde $CE = b$ olacak biçimde bir nokta olsun. O zaman $BE = a + b$ ve $\frac{BA}{BC} = \frac{c}{a} = \frac{a + b}{c} = \frac{BE}{BA}$. $ABC$ ve $EBA$ üçgenlerinin ortak açısı $B$'dir, bu yüzden $A \to E$, $B \to B$, $C \to A$ eşlemesiyle KAK benzerlik kuralına göre (@thm:smr-sas) benzerdirler. Böylece $\angle BEA = \angle BAC = A$. $ACE$ üçgeni $CA = CE$ ile ikizkenardır, bu yüzden $\angle CAE = \angle CEA = A$. $ACB$ açısı $ACE$ üçgeninin bir dış açısıdır, bu yüzden $C = \angle CAE + \angle CEA = 2A$ (@cor:pll-exterior-angle).
:::
