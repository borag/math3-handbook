---
title: Dış açı
source: content/S12-geometry-and-transformations/02-triangle-angle-sum/03-asum-exterior.md
source_hash: "288f39ce"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$ABC$ üçgenini çizin ve $BC$ kenarını $C$'nin ötesine uzatın. $C$ noktasında, üçgenin dışında yeni bir açı oluşur. Bu kısımda bu açının ölçüsünü $A$ ve $B$ köşelerindeki açılardan buluruz, sonra yıldız bulmacasını çözeriz.

## Bir üçgenin dış açısı

::: definition def:asum-exterior (Dış açı)
$ABC$ bir üçgen olsun ve $D$, $BC$ doğrusu üzerinde $C$'nin ötesinde bir nokta olsun. $CA$ kenarı ile $CD$ uzantısı arasındaki $\angle ACD$ açısı, üçgenin $C$ köşesindeki bir **dış açı**sıdır. $A$ ve $B$ köşelerindeki açılar, ona komşu olmayan iki iç açıdır.
:::

$C$ köşesindeki dış açı ile üçgenin $C$ köşesindeki açısı $BD$ doğrusu üzerinde yan yana durur. Bu yüzden bütünler açılardır. Her köşede, her iki kenar da uzatılabildiği için, biri bir yanda, biri öbür yanda olmak üzere iki dış açı vardır. Bu iki açı ters açılardır, bu yüzden @thm:apl-vertically-opposite gereği eşittirler.

::: theorem thm:asum-exterior (Dış açı teoremi)
Bir üçgenin bir dış açısı, ona komşu olmayan iki iç açının toplamına eşittir.
:::

::: proof
Üçgenin açıları $a$, $b$ ve $c$ olsun, $d$ de @fig:asum-exterior (a)'daki gibi $C$ köşesindeki dış açı olsun. $c$ ve $d$ açıları bir doğru açıyı doldurur, bu yüzden $c + d = 180^\circ$. @thm:asum-triangle-sum gereği $a + b + c = 180^\circ$. Böylece $c + d = a + b + c$ olur ve $d = a + b$ bulunur.
:::

::: figure fig:asum-exterior {fig=s12-asum-exterior width=0.9}
(a) $C$ köşesindeki $d$ dış açısı $a + b$'ye eşittir. (b) Öklid'in ispatı: $CE$ doğrusu $BA$'ya paraleldir. $a$ açısı $C$'de iç ters açı olarak, $b$ açısı yöndeş açı olarak yeniden görünür.
:::

Öklid bu teoremi ve iç açılar toplamını birlikte, I. Kitabın 32. önermesinde ispatlar [@joyce1996c]. @fig:asum-exterior (b)'deki gibi, dış açının içine $BA$'ya paralel $CE$ doğrusunu çizer. $AC$ kesen olarak $\angle ACE = a$ verir, çünkü bunlar iç ters açılardır. $BD$ kesen olarak $\angle ECD = b$ verir, çünkü bunlar yöndeş açılardır. Böylece hemen $d = a + b$ olur, sonra $a + b + c = d + c = 180^\circ$ bulunur.

::: corollary cor:asum-exterior-larger (Dış açı daha büyüktür)
Bir üçgenin bir dış açısı, ona komşu olmayan iki iç açının her birinden büyüktür.
:::

::: proof
Dış açı $a + b$'dir. $a$ ve $b$ açılarının ikisi de $0^\circ$'den büyüktür, bu yüzden $a + b$, hem $a$'dan hem $b$'den büyüktür.
:::

::: example ex:asum-exterior-eq (Dış açılı denklemler)
(a) $C$ köşesindeki dış açı $130^\circ$'dir ve komşu olmayan iki iç açı $x$ ve $x + 20^\circ$'dir. @thm:asum-exterior gereği $x + (x + 20) = 130$. Böylece $2x = 110$ ve $x = 55$ olur. Açılar $55^\circ$ ve $75^\circ$'dir. Üçgenin $C$ köşesindeki açısı $180^\circ - 130^\circ = 50^\circ$'dir. Kontrol: $55 + 75 + 50 = 180$.

(b) Bir ikizkenar üçgenin eşit kenarlar arasındaki köşesindeki dış açı $110^\circ$'dir. İki taban açısı eşittir ve toplamları $110^\circ$'dir, bu yüzden her biri $55^\circ$'dir.
:::

::: pitfall pit:asum-wrong-pair (Yanlış iç açı)
$C$ köşesindeki dış açı, $A$ ve $B$ köşelerindeki açıların toplamıdır. $C$ köşesindeki açı ile başka bir açının toplamı değildir. $C$ köşesindeki açı dış açının yanındadır ve onun bütünleridir. Toplamadan önce parmağınızı dış açının üzerine koyun ve ondan uzak olan iki açıyı toplayın.
:::

## Yıldız bulmacası

Şimdi @fig:asum-opening içindeki yıldıza dönelim.

::: proposition prop:asum-star (Bir yıldızın uçları)
Beş köşeli bir yıldızı, beş çizgisinin her biri diğer dört çizgiden ikisini kesecek biçimde, kalemi kaldırmadan çizin. O zaman beş ucundaki açıların toplamı $180^\circ$'dir.
:::

::: proof
Uçlara, @fig:asum-star içindeki gibi yıldızın çevresinde $A$, $B$, $C$, $D$ ve $E$ adını verin. Kalem $A$'dan $C$'ye, $E$'ye, $B$'ye, $D$'ye gider ve $A$'ya döner. Uçlardaki açılar $a$, $b$, $c$, $d$ ve $e$ olsun. $EB$ doğrusu, $AD$ doğrusunu $X$'te, $AC$ doğrusunu $Y$'de keser.

$DXB$ üçgenine bakın. Onun $D$ ve $B$ köşelerindeki açılar, yıldızın $d$ ve $b$ açılarıdır. $\angle AXY$ açısı, $DX$ kenarının $XA$ uzantısı ile $XB$ kenarı arasındadır. Yani bu üçgenin bir dış açısıdır ve @thm:asum-exterior gereği $\angle AXY = b + d$ olur.

Aynı biçimde $\angle AYX$, $CYE$ üçgeninin bir dış açısıdır ve komşu olmayan iç açılar, yıldızın $c$ ve $e$ açılarıdır. Yani $\angle AYX = c + e$.

Şimdi $AXY$ üçgeninin açıları $a$, $b + d$ ve $c + e$'dir. @thm:asum-triangle-sum gereği $a + b + c + d + e = 180^\circ$ bulunur.
:::

::: figure fig:asum-star {fig=s12-asum-star width=0.55}
Boyalı $AXY$ üçgeninde $x$ açısı, $DXB$ üçgeninin bir dış açısıdır, bu yüzden $x = b + d$. $y$ açısı, $CYE$ üçgeninin bir dış açısıdır, bu yüzden $y = c + e$.
:::

Demek ki Eren, uçlarındaki açıların toplamı $200^\circ$ olan bir yıldız çizemez. Mai'nin ölçümleri $180^\circ$ verdi ve şimdi nedenini biliyoruz. $181^\circ$ veren bir ölçümde bir derecelik hata vardır.

::: check chk:asum-exterior
1. Bir dış açıya komşu olmayan iki iç açı $48^\circ$ ve $67^\circ$'dir. Dış açıyı ve üçgenin üçüncü açısını bulun.
2. Bir üçgenin bir dış açısı $90^\circ$'dir. Bu nasıl bir üçgendir?
3. Bir üçgenin bir dış açısına komşu olmayan iç açılardan biri $35^\circ$ ise bu dış açı $20^\circ$ olabilir mi? Hangi sonuç size bunu söyler?
4. Beş köşeli bir yıldızın dört ucundaki açılar $40^\circ$, $32^\circ$, $28^\circ$ ve $45^\circ$'dir. Beşinci uçtaki açıyı bulun.
:::
