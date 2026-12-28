---
title: "Tümler açılar ve oranların büyümesi"
source: content/S19-trigonometry/01-right-triangles/03-rtt-complement.md
source_hash: "186d6826"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kısım 2'deki tabloya yeniden bakın. Kosinüs satırı, sinüs satırının sağdan sola okunmuş hâlidir: $\cos 20^\circ = \sin 70^\circ$ ve $\cos 40^\circ = \sin 50^\circ$. Ayrıca sinüs soldan sağa doğru artar, kosinüs ise azalır. Bu kısımda bu iki özelliği de ispatlıyoruz. İkincisi bize bir dar açının sinüsüyle belirlendiğini söyler. Kısım 4'te açıları bulmak için buna ihtiyacımız var.

## Tümler açılar

Bir dik üçgenin iki dar açısının toplamı $90^\circ$'dir, çünkü üç açının toplamı $180^\circ$'dir (@thm:pll-angle-sum). Yani bu iki açı [[complementary-angles|tümler açılardır]].

::: proposition prop:rtt-complement (Tümler açıların oranları)
Her dar $A$ açısı için şu eşitlikler geçerlidir:
$$ \sin(90^\circ - A) = \cos A, \qquad \cos(90^\circ - A) = \sin A, \qquad \tan(90^\circ - A) = \frac{1}{\tan A} . $$
:::

::: proof
Dik açısı $C$ köşesinde olan ve $A$ köşesindeki açısı $A$ olan bir $ABC$ üçgeni alın. Bu üçgenin $B$ köşesindeki açısı $90^\circ - A$'dır. @eq:rtt-abc bağıntısına göre şunlar bulunur:
$$ \sin B = \frac{b}{c} = \cos A, \qquad \cos B = \frac{a}{c} = \sin A, \qquad \tan B = \frac{b}{a} = \frac{1}{a/b} = \frac{1}{\tan A} . $$
$B$ açısının karşı kenarı, $A$ açısının komşu kenarıdır ve ispat bundan ibarettir.
:::

“Kosinüs” adı bu özellikten gelir: $A$ açısının kosinüsü, $A$'nın tümlerinin sinüsüdür. Bölümün sonundaki notlar tarihçeyi verir.

::: example ex:rtt-forty-five ($45^\circ$'nin sinüsü)
$45^\circ$'nin tümleri $45^\circ$'dir, bu yüzden @prop:rtt-complement bize $\sin 45^\circ = \cos 45^\circ$ verir. $s = \sin 45^\circ$ deyin. @prop:rtt-basic gereğince $s^2 + s^2 = 1$ olur, yani $s^2 = \frac12$. $s > 0$ olduğundan şunlar bulunur:
$$ \sin 45^\circ = \cos 45^\circ = \frac{1}{\sqrt 2} = \frac{\sqrt 2}{2} \approx 0.7071, \qquad \tan 45^\circ = 1 . $$
Hesap makinesi ve çizim olmadan bir tam değer bulduk. Bölüm 2 bu türden daha fazla değer bulur.
:::

## Oranlar açıyla birlikte artar ya da azalır

::: proposition prop:rtt-increasing (Büyük açı, büyük sinüs)
$A$ ve $B$, $A < B$ olan dar açılar olsun. O zaman şu eşitsizlikler geçerlidir:
$$ \tan A < \tan B, \qquad \sin A < \sin B, \qquad \cos A > \cos B . $$
:::

::: proof
Uzunluğu 1 olan bir $OX$ doğru parçası ve $X$ noktasından $OX$'e dik olan $\ell$ doğrusunu çizin. $OX$'in bir yanında, $O$ noktasından $OX$ ile $A$ ve $B$ açıları yapan ışınları çizin. Bu ışınlar @fig:rtt-growth (a) içindeki gibi $\ell$ doğrusunu $P$ ve $Q$ noktalarında keser. $OXP$ ve $OXQ$ üçgenlerinin dik açısı $X$ köşesindedir ve komşu kenarları 1'dir, bu yüzden $XP = \tan A$ ve $XQ = \tan B$ olur.

$XQ \le XP$ olduğunu varsayın. O zaman $Q$ noktası $XP$ doğru parçası üzerindedir, yani $OQ$ ışını $XOP$ açısının içinde ya da $OP$ kenarı üzerinde kalır. O zaman $\angle XOQ \le \angle XOP$ olur, yani $B \le A$. Bu yanlıştır, bu yüzden $XQ > XP$ ve $\tan A < \tan B$ olur.

Kosinüs için, @prop:rtt-basic içindeki $\sin^2 A + \cos^2 A = 1$ denklemini $\cos^2 A$'ya bölün. Aynı önermenin (b) maddesiyle şu eşitlik çıkar:
$$ \tan^2 A + 1 = \frac{1}{\cos^2 A} , $$
ve aynısı $B$ için de geçerlidir. Şimdi $0 < \tan A < \tan B$ olduğundan $\tan^2 A + 1 < \tan^2 B + 1$ olur, yani $\frac{1}{\cos^2 A} < \frac{1}{\cos^2 B}$ ve $\cos^2 A > \cos^2 B$ bulunur. İki kosinüs de pozitiftir, bu yüzden $\cos A > \cos B$ olur. Son olarak $\sin^2 A = 1 - \cos^2 A < 1 - \cos^2 B = \sin^2 B$ olur ve iki sinüs de pozitiftir, bu yüzden $\sin A < \sin B$ bulunur.
:::

::: figure fig:rtt-growth {fig=s19-rtt-growth width=1}
(a) $A < B$ açılarındaki ışınlar $\ell$ doğrusunu $P$ ve $Q$ noktalarında keser ve $XP = \tan A < XQ = \tan B$ olur. (b) Açı $0^\circ$'den $90^\circ$'ye giderken sinüs (düz çizgi) artar, kosinüs (kesikli çizgi) azalır. İki eğri $45^\circ$'de, $\frac{\sqrt2}{2} \approx 0.71$ yüksekliğinde kesişir.
:::

::: corollary cor:rtt-one-angle (Tek bir oran açıyı belirler)
Sinüsleri aynı olan iki dar açı eşittir. Kosinüsleri aynı ya da tanjantları aynı olan iki dar açı için de aynısı geçerlidir.
:::

::: proof
$\sin A = \sin B$ olsun. $A < B$ ise @prop:rtt-increasing gereğince $\sin A < \sin B$ olur, $B < A$ ise $\sin B < \sin A$ olur. İkisi de yanlıştır, bu yüzden $A = B$ olur. Kosinüs ve tanjant için ispat aynıdır.
:::

Yani $0 < s < 1$ olan bir $s$ sayısı için sinüsü $s$ olan en çok bir dar açı vardır. En az bir tane de vardır: hipotenüsü 1 ve bir dik kenarı $s$ olan bir dik üçgen çizin ve bu dik kenarın karşısındaki açıya bakın. Kısım 4'te gösterildiği gibi, bu açıyı bizim için hesap makinesi bulur.

::: pitfall pit:rtt-not-proportional (Sinüs açıyla orantılı değildir)
Sinüs açıyla birlikte artar ama sabit bir hızla artmaz. Açıyı iki katına çıkarmak sinüsü iki katına çıkarmaz: $\sin 30^\circ = 0.5$ ama $\sin 60^\circ \approx 0.866$, yani 1 değil. @fig:rtt-growth (b) içinde sinüs eğrisi bükülür ve orijinden geçen bir doğru değildir.
:::

::: example ex:rtt-compare (Hesap makinesi olmadan karşılaştırma)
$\sin 35^\circ$ ile $\cos 35^\circ$ değerlerinden hangisi daha büyüktür? @prop:rtt-complement gereğince $\cos 35^\circ = \sin 55^\circ$ olur. $35^\circ < 55^\circ$ olduğundan @prop:rtt-increasing bize $\sin 35^\circ < \sin 55^\circ = \cos 35^\circ$ verir. Aynı biçimde, $45^\circ$'den küçük her dar $A$ açısı için $\sin A < \cos A$, $45^\circ$'den büyük her dar $A$ açısı için $\sin A > \cos A$ olur.
:::

::: check chk:rtt-complement
1. $\cos 72^\circ$ değerini bir açının sinüsü olarak, $\tan 25^\circ$ değerini de başka bir açının tanjantıyla yazın.
2. Hesap makinesi kullanmadan sıralayın: $\sin 20^\circ$, $\cos 20^\circ$, $\sin 50^\circ$.
3. Her dar $A$ açısı için $\tan A \cdot \tan(90^\circ - A)$ değerini hesaplayın.
:::
