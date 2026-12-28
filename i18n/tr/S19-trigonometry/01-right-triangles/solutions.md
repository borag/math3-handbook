---
title: Çözümler
source: content/S19-trigonometry/01-right-triangles/solutions.md
source_hash: "ee3f4bec"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:rtt-sides
1. Hipotenüs, dik açının karşısındaki $PR$'dir. $P$'nin karşısındaki kenar $QR$'dir. $R$'nin komşu kenarı $QR$ dik kenarıdır, çünkü $RP$ hipotenüstür.
2. Yüksekliğin gölgeye oranı ikisi için de $\frac{2}{3}$'dir, bu yüzden binanın yüksekliği $\frac23 \cdot 27 = 18$ m'dir.
3. @thm:rtt-ratios gereği karşı kenarın hipotenüse oranı iki üçgende de $\frac34$'tür. Bu yüzden kenar $\frac34 \cdot 10 = 7.5$'tir.
:::

::: answer chk:rtt-ratios
1. Hipotenüs $\sqrt{64 + 225} = 17$'dir. Böylece $\sin A = \frac{8}{17}$, $\cos A = \frac{15}{17}$ ve $\tan A = \frac{8}{15}$ olur.
2. $\sin^2 A = 1 - 0.36 = 0.64$ ve $\sin A > 0$ olduğundan $\sin A = 0.8$'dir. Sonra $\tan A = \frac{0.8}{0.6} = \frac43$ bulunur.
3. Evet: dik kenarları 3 ve 1 olan dik üçgende, 3 uzunluğundaki dik kenarın karşısındaki açı için $\tan A = 3$'tür. Hayır: @prop:rtt-basic gereği her dar açı için $\sin A < 1$ olur.
:::

::: answer chk:rtt-complement
1. $\cos 72^\circ = \sin 18^\circ$ ve $\tan 25^\circ = \frac{1}{\tan 65^\circ}$.
2. $\cos 20^\circ = \sin 70^\circ$ olduğundan @prop:rtt-increasing gereği sıralama $\sin 20^\circ < \sin 50^\circ < \cos 20^\circ$ olur.
3. @prop:rtt-complement gereği $\tan A \cdot \tan(90^\circ - A) = \tan A \cdot \frac{1}{\tan A} = 1$'dir.
:::

::: answer chk:rtt-solve
1. Dik kenarlar $20 \sin 35^\circ \approx 11.47$ ve $20 \cos 35^\circ \approx 16.38$'dir.
2. 7 uzunluğundaki dik kenarın karşısındaki açı için $\tan A = \frac79$ olduğundan $A \approx 37.87^\circ$'dir. Diğer açı $90^\circ - A \approx 52.13^\circ$'dir.
3. Uçurtma elin $60 \sin 50^\circ \approx 45.96$ m yukarısındadır, yani yerden yaklaşık 47.46 m yüksektedir.
:::

## Alıştırmalar

::: solution exr:rtt-name
Hipotenüs $XZ = y$'dir. $X$'in karşısındaki kenar $YZ = x$'tir. $Z$'deki dik kenar $ZY$'dir, diğer kenar hipotenüstür; bu yüzden $Z$'nin komşu kenarı $YZ = x$'tir. Böylece $\sin X = \frac{x}{y}$, $\cos X = \frac{z}{y}$, $\tan X = \frac{x}{z}$, $\sin Z = \frac{z}{y}$ ve $\tan Z = \frac{z}{x}$ olur.
:::

::: solution exr:rtt-compute
Hipotenüs $\sqrt{25 + 144} = 13$'tür. 5'in karşısındaki açı için: $\sin = \frac{5}{13}$, $\cos = \frac{12}{13}$, $\tan = \frac{5}{12}$. 12'nin karşısındaki açı için: $\sin = \frac{12}{13}$, $\cos = \frac{5}{13}$, $\tan = \frac{12}{5}$.
:::

::: solution exr:rtt-hyp-leg
Diğer dik kenar $\sqrt{625 - 49} = \sqrt{576} = 24$'tür. Böylece $\sin A = \frac{7}{25}$, $\cos A = \frac{24}{25}$ ve $\tan A = \frac{7}{24}$ olur.
:::

::: solution exr:rtt-calc
(a) $\sin 25^\circ \approx 0.4226$, $\cos 63^\circ \approx 0.4540$ ve $\tan 78^\circ \approx 4.7046$.

(b) $A \approx 23.58^\circ$, $B \approx 31.79^\circ$ ve $C \approx 63.43^\circ$.
:::

::: solution exr:rtt-sides-from
(a) Dik kenarlar $12 \sin 28^\circ \approx 5.63$ ve $12 \cos 28^\circ \approx 10.60$'tır.

(b) Karşı kenar $8 \tan 40^\circ \approx 6.71$'dir. $8 = c \cos 40^\circ$ eşitliğinden hipotenüs $c = \frac{8}{\cos 40^\circ} \approx 10.44$ bulunur.
:::

::: solution exr:rtt-one-ratio
Dik kenarları 7 ve 24 alın. Hipotenüs $\sqrt{49 + 576} = 25$'tir. Böylece $\sin A = \frac{7}{25}$ ve $\cos A = \frac{24}{25}$ olur.
:::

::: solution exr:rtt-shadow-angle
Güneşin $\alpha$ açısı için $\tan \alpha = \frac{1.8}{2.5} = 0.72$ olduğundan $\alpha \approx 35.75^\circ$'dir. Bayrak direğinin yükseklik ile gölge oranı aynıdır, bu yüzden yüksekliği $0.72 \cdot 15 = 10.8$ m'dir. İkinci soru için açı gerekmez, @ex:rtt-shadow örneğindeki gibi yalnızca oran gerekir.
:::

::: solution exr:rtt-ladder-rule
Merdivenin ayağı duvardan $6 \cos 75^\circ \approx 1.55$ m uzaktadır ve üst ucu $6 \sin 75^\circ \approx 5.80$ m yüksektedir.
:::

::: solution exr:rtt-rhombus
Köşegenler eşkenar dörtgeni, dik kenarları 5 ve 12 olan dört dik üçgene ayırır. Bu yüzden kenar $\sqrt{25 + 144} = 13$'tür. Bu üçgenlerden birinde, uzun köşegenin ucundaki açı için $\tan = \frac{5}{12}$ olduğundan bu açı yaklaşık $22.62^\circ$'dir ve eşkenar dörtgenin oradaki açısı yaklaşık $45.24^\circ$'dir. Eşkenar dörtgenin diğer açısı $180^\circ - 45.24^\circ \approx 134.76^\circ$'dir.
:::

::: solution exr:rtt-hill
(a) Yol hipotenüstür, bu yüzden yükseklik kazancı $2000 \sin 6^\circ \approx 209$ m'dir.

(b) $\tan A = \frac{10}{100} = 0.1$ olduğundan $A \approx 5.71^\circ$'dir. $\%10$'luk bir yokuş, $10^\circ$'lik bir açıdan daha az diktir.
:::

::: solution exr:rtt-order
(a) @prop:rtt-basic gereği $\tan A = \frac{\sin A}{\cos A}$'dır; burada $0 < \cos A < 1$ ve $\sin A > 0$ olur. Pozitif bir sayıyı 0 ile 1 arasındaki bir sayıya bölmek onu büyütür, bu yüzden $\tan A > \sin A$ olur.

(b) @prop:rtt-complement gereği $\cos 80^\circ = \sin 10^\circ$ ve $\cos 25^\circ = \sin 65^\circ$'dir. @prop:rtt-increasing gereği $\sin 10^\circ < \sin 25^\circ < \sin 65^\circ < \sin 70^\circ$ olur. Böylece $\cos 80^\circ < \sin 25^\circ < \cos 25^\circ < \sin 70^\circ$ olur.
:::

::: solution exr:rtt-iso-area
Tepe köşesinden inen yükseklik üçgeni, hipotenüsü 8 ve tepedeki açısı $20^\circ$ olan iki dik üçgene ayırır. Yarım taban $8 \sin 20^\circ \approx 2.74$'tür, bu yüzden taban yaklaşık 5.47'dir. Yükseklik $8 \cos 20^\circ \approx 7.52$'dir. Alan $\frac12 \cdot 5.47 \cdot 7.52 \approx 20.57$'dir.
:::

::: solution exr:rtt-pentagon
Merkezdeki beş üçgen ikizkenardır ve merkezdeki açıları $\frac{360^\circ}{5} = 72^\circ$'dir. Bunlardan birinin yüksekliği onu, merkezdeki açısı $36^\circ$ ve karşı kenarı 5 olan iki dik üçgene ayırır. Bu yüzden bir kenara uzaklık $\frac{5}{\tan 36^\circ} \approx 6.88$'dir. Alan $5 \cdot \frac12 \cdot 10 \cdot 6.88 \approx 172.0$'dır.
:::

::: solution exr:rtt-square-sum
@prop:rtt-basic gereği $(\sin A + \cos A)^2 = \sin^2 A + 2 \sin A \cos A + \cos^2 A = 1 + 2 \sin A \cos A$'dır. İkinci eşitlik eksi işaretiyle aynı biçimde elde edilir. $A = 30^\circ$ için: $(0.5 + 0.8660)^2 \approx 1.8660$ ve $1 + 2 \cdot 0.5 \cdot 0.8660 = 1.8660$; $(0.5 - 0.8660)^2 \approx 0.1340$ ve $1 - 0.8660 = 0.1340$.
:::

::: hint exr:rtt-altitude
$BCH$ üçgeninde iç açıların toplamını kullanın. Sonra hipotenüsleri $AC = \cos A$ ve $BC = \sin A$ olan $ACH$ ve $BCH$ dik üçgenlerine bakın.
:::

::: solution exr:rtt-altitude
(a) $BCH$ üçgeninin $H$'de dik açısı ve $B = 90^\circ - A$ açısı vardır. Üçüncü açısı $180^\circ - 90^\circ - (90^\circ - A) = A$'dır.

(b) $AC = 1 \cdot \cos A$ ve $BC = \sin A$'dır. $ACH$ üçgeni $H$'de diktir, $A$ açısına ve $AC$ hipotenüsüne sahiptir; bu yüzden $AH = AC \cos A = \cos^2 A$ ve $CH = AC \sin A = \sin A \cos A$'dır. $BCH$ üçgeni $H$'de diktir, $C$'deki açısı $A$'dır ve hipotenüsü $BC$'dir. $HB$ kenarı bu açının karşısındadır, bu yüzden $HB = BC \sin A = \sin^2 A$'dır.

(c) @lem:pyt-foot-between gereği $H$ ayağı $A$ ile $B$ arasındadır. Bu yüzden $AH + HB = AB$ olur, yani $\cos^2 A + \sin^2 A = 1$'dir. Bu, S16'daki Pisagor bağıntısının ilk ispatının fikridir.
:::

::: hint exr:rtt-perimeter
İki dik kenarı da $c$ ve $A$ ile yazın. (b) için, dik kenarları 5 ve 12 olan bir üçgenden $\sin A$ ve $\cos A$ değerlerini bulun.
:::

::: solution exr:rtt-perimeter
(a) Dik kenarlar $c \sin A$ ve $c \cos A$'dır, bu yüzden çevre uzunluğu $c + c \sin A + c \cos A$'dır.

(b) $\tan A = \frac{5}{12}$ olduğundan $\sin A = \frac{5}{13}$ ve $\cos A = \frac{12}{13}$ bulunur. Böylece $c \left(1 + \frac{17}{13}\right) = \frac{30c}{13} = 30$ olur ve $c = 13$'tür. Dik kenarlar $13 \cdot \frac{5}{13} = 5$ ve 12'dir.
:::

::: hint exr:rtt-bounds
Toplamın karesini alın. Üst sınır için $(\sin A - \cos A)^2 \ge 0$ eşitsizliğini kullanın.
:::

::: solution exr:rtt-bounds
$s = \sin A$ ve $c = \cos A$ alın; ikisi de pozitiftir. @exr:rtt-square-sum gereği $(s + c)^2 = 1 + 2sc > 1$ ve $s + c > 0$ olduğundan $s + c > 1$ olur.

Ayrıca $(s - c)^2 = 1 - 2sc \ge 0$ olduğundan $2sc \le 1$ ve $(s + c)^2 = 1 + 2sc \le 2$ olur. Böylece $s + c \le \sqrt2$ olur. Eşitlik için $s = c$ gerekir, yani $\sin A = \cos A = \sin(90^\circ - A)$. @cor:rtt-one-angle gereği $A = 90^\circ - A$ olur, yani $A = 45^\circ$'dir. O zaman @ex:rtt-forty-five gereği $s + c = 2 \cdot \frac{\sqrt2}{2} = \sqrt2$'dir.
:::

::: hint exr:rtt-chord
$OPQ$ üçgeni ikizkenardır. $O$'dan inen yükseklik kirişi ortalar ve $O$'daki açının açıortayıdır.
:::

::: solution exr:rtt-chord
$OPQ$ üçgeninde $OP = OQ = r$'dir. $M$, $PQ$'nun orta noktası olsun. İkizkenar bir üçgende kenarortay $OM$ aynı zamanda yüksekliktir ve $O$'daki açının açıortayıdır. Bu yüzden $OMP$ üçgeninin $M$'de dik açısı, $O$'da $A$ açısı ve $r$ hipotenüsü vardır. O zaman $PM = r \sin A$ ve $PQ = 2r \sin A$'dır.

$r = 1$ ve $2A = 60^\circ$ için kiriş $2 \sin 30^\circ = 1$'dir. Gerçekten de $OPQ$ üçgeni ikizkenardır ve $O$'daki açısı $60^\circ$'dir, bu yüzden diğer açıları da $60^\circ$'dir ve üçgen eşkenardır: $PQ = OP = 1$.
:::

::: hint exr:rtt-cube
Küpün cisim köşegeni, alt yüzün bir köşegeni ve bir düşey ayrıt bir dik üçgen oluşturur.
:::

::: solution exr:rtt-cube
Köşegen, alttaki bir $P$ köşesinden, alttaki karşı $Q$ köşesinin üstündeki $R$ üst köşesine gitsin. $PQR$ üçgeni $Q$'da diktir; $PQ = \sqrt2$ (alt yüzün bir köşegeni) ve $QR = 1$ (bir ayrıt) olur. $P$'deki açı için $\tan = \frac{1}{\sqrt2} \approx 0.7071$ olduğundan bu açı yaklaşık $35.26^\circ$'dir.
:::

::: hint exr:rtt-half-tangent
\(b) için (a)'dan $CD$'yi bulun ve $CD + DB = a$ eşitliğini kullanın. Sonra $A$'daki açısı $\frac{A}{2}$ olan $ACD$ dik üçgenini kullanın.
:::

::: solution exr:rtt-half-tangent
(a) Açıortay teoremi gereği $\frac{CD}{DB} = \frac{AC}{AB} = \frac{b}{c} = \cos A$'dır.

(b) $\frac{CD}{DB} = \frac{b}{c}$ ve $CD + DB = a$ eşitliklerinden $CD = \frac{ab}{b + c}$ bulunur. $ACD$ üçgeni $C$'de diktir ve $A$'daki açısı $\frac{A}{2}$'dir. Bu yüzden şunu buluruz:
$$ \tan \frac{A}{2} = \frac{CD}{AC} = \frac{a}{b + c} = \frac{a/c}{b/c + 1} = \frac{\sin A}{1 + \cos A} . $$

(c) $\tan 15^\circ = \dfrac{\frac12}{1 + \frac{\sqrt3}{2}} = \dfrac{1}{2 + \sqrt3} = \dfrac{2 - \sqrt3}{(2 + \sqrt3)(2 - \sqrt3)} = 2 - \sqrt3$. Hesap makinesi $\tan 15^\circ \approx 0.2679$ ve $2 - \sqrt 3 \approx 0.2679$ verir.
:::
