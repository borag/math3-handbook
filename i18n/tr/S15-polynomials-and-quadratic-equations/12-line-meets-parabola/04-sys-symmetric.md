---
title: "x + y ve xy cinsinden sistemler"
source: content/S15-polynomials-and-quadratic-equations/12-line-meets-parabola/04-sys-symmetric.md
source_hash: "9a08d5f1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@ex:sys-two-unknowns içindeki $x + y = 3$, $xy = -10$ sisteminin çözümleri $(5, -2)$ ve $(-2, 5)$ idi. İkinci çözüm, birincide $x$ ile $y$'nin yer değiştirmesiyle elde edilir. Bu bir rastlantı değildir: $x$ ile $y$ yer değiştirdiğinde sistemin kendisi değişmez. Bu kısımda böyle sistemleri, Bölüm 11'deki gibi toplam ve çarpım yardımıyla çözeceğiz.

## Simetrik sistemler

::: definition def:sys-symmetric (Simetrik sistem)
$x$ ve $y$ bilinmeyenli bir denklem sisteminin her denklemi, $x$ ile $y$ yer değiştirdiğinde değişmiyorsa bu sisteme **simetrik sistem** denir.
:::

$x + y = 5$, $xy = 6$ sistemi simetriktir. $x^2 + y^2 = 13$, $x + y = 5$ sistemi de simetriktir. $x - y = 1$, $xy = 6$ sistemi simetrik değildir: yer değiştirme $x - y$ ifadesini $y - x$ ifadesine çevirir. Simetrik bir sistemin her denkleminin sol tarafında simetrik bir ifade vardır (@def:vieta-symmetric).

::: proposition prop:sys-symmetric-swap (Yer değiştirmiş çözümler)
$(u, v)$ simetrik bir sistemin çözümüyse $(v, u)$ da bir çözümdür.
:::

::: proof
$x$ ile $y$ yer değiştirdiğinde her denklem değişmez. Bu yüzden bir denklem, $x = v$, $y = u$ için ancak ve ancak $x = u$, $y = v$ için sağlanıyorsa sağlanır.
:::

## Yöntem

$S = x + y$ ve $P = xy$ olsun. @prop:vieta-symmetric uyarınca birçok simetrik ifade $S$ ve $P$ cinsinden bir ifadedir. Örneğin $x^2 + y^2 = S^2 - 2P$ ve $x^3 + y^3 = S^3 - 3PS$. Ayrıca $x^2 y + x y^2 = xy(x + y) = PS$.

1. Her denklemi $S$ ve $P$ ile yazın.
2. Yeni sistemden $S$ ve $P$ değerlerini bulun. Yeni sistem çoğu zaman eski sistemden daha basittir.
3. Her $(S, P)$ ikilisi için $x$ ve $y$ değerlerini $t^2 - St + P = 0$ denkleminin kökleri olarak bulun (@prop:vieta-converse). Gerçek kökler ancak ve ancak $S^2 \ge 4P$ olduğunda vardır.
4. $u$ ve $v$ kökleri farklıysa $(S, P)$ ikilisi $(u, v)$ ve $(v, u)$ olmak üzere iki çözüm verir. $u = v$ ise tek çözüm verir: $(u, u)$.

3\. adım iki yönde de doğrudur. $x$ ve $y$ sayılarının toplamı $S$, çarpımı $P$ ise @prop:vieta-converse uyarınca bunlar $t^2 - St + P = 0$ denkleminin kökleridir. Tersine, $u$ ve $v$ kökler ise Vieta formülleri uyarınca $u + v = S$ ve $uv = P$ olur.

::: example ex:sys-sp
$x + y = 5$, $xy = 6$ sistemini çözün.

Burada $S = 5$ ve $P = 6$ verilmiştir. $t^2 - 5t + 6 = 0$ denkleminin kökleri 2 ve 3'tür. Böylece çözümler $(2, 3)$ ve $(3, 2)$'dir.
:::

::: example ex:sys-squares
$x^2 + y^2 = 13$, $x + y = 5$ sistemini çözün.

$x^2 + y^2 = S^2 - 2P$ yazın. $S = 5$ ile birinci denklem $25 - 2P = 13$ olur, yani $P = 6$. @ex:sys-sp içindeki gibi çözümler $(2, 3)$ ve $(3, 2)$'dir.
:::

Bu sistemi yerine koyma yöntemi de çözer: $y = 5 - x$ ile $x^2 + (5 - x)^2 = 13$ elde edilir, yani $2x^2 - 10x + 12 = 0$. $S$ ve $P$ ile yapılan yöntem daha kısadır ve çözümlerin yer değiştirmiş ikililer hâlinde geldiğini hemen gösterir.

::: example ex:sys-rectangle
Bir dikdörtgenin köşegeni 13 cm, çevre uzunluğu 34 cm'dir. Kenarlarını bulun.

Kenarlar $x$ cm ve $y$ cm olsun. O zaman $x + y = 17$ olur ve Pisagor bağıntısı ile $x^2 + y^2 = 169$ olur (@fig:sys-rectangle). Böylece $S = 17$ ve $S^2 - 2P = 169$, yani $289 - 2P = 169$ ve $P = 60$. Kenarlar $t^2 - 17t + 60 = 0$ denkleminin kökleridir, yani 5 ve 12. Dikdörtgenin kenarları 5 cm ve 12 cm'dir.
:::

::: figure fig:sys-rectangle {fig=s15-sys-rectangle width=0.6}
Kenarları $x$ ve $y$, köşegeni 13 olan bir dikdörtgen. Çevre uzunluğu $x + y = 17$ verir, Pisagor bağıntısı $x^2 + y^2 = 169$ verir. Cevap $x = 12$, $y = 5$ ya da aynı dikdörtgenin döndürülmüş hâlidir.
:::

::: example ex:sys-two-values
$x^2 + y^2 + x + y = 18$, $xy = 6$ sistemini çözün.

$S$ ve $P$ ile sistem $S^2 - 2P + S = 18$, $P = 6$ olur. Buradan $S^2 + S - 30 = 0$, yani $(S - 5)(S + 6) = 0$ bulunur. İki durum vardır.

$S = 5$ ve $P = 6$ ise: burada $S^2 = 25 \ge 24 = 4P$ ve $t^2 - 5t + 6 = 0$ denklemi 2 ile 3'ü verir.

$S = -6$ ve $P = 6$ ise: burada $S^2 = 36 \ge 24$ ve $t^2 + 6t + 6 = 0$ denklemi $-3 + \sqrt3$ ile $-3 - \sqrt3$ değerlerini verir.

Sistemin dört çözümü vardır: $(2, 3)$, $(3, 2)$, $\left(-3 + \sqrt3, -3 - \sqrt3\right)$ ve $\left(-3 - \sqrt3, -3 + \sqrt3\right)$.
:::

## Bir doğru ve bir çember

Merkezi $(0, 0)$ ve yarıçapı $r$ olan $x^2 + y^2 = r^2$ çemberi, $x$ ile $y$ yer değiştirdiğinde değişmez. $x + y = S$ doğrusuyla birlikte simetrik bir sistem verir.

::: example ex:sys-circle-lines
$x^2 + y^2 = 25$ çemberinin $x + y = 7$, $x + y = 1$ ve $x + y = 8$ doğrularıyla ortak noktalarını bulun (@fig:sys-circle).

Her durumda $x^2 + y^2 = S^2 - 2P = 25$ olur, yani $P = \frac{S^2 - 25}{2}$.

$S = 7$ için: $P = 12$ ve $t^2 - 7t + 12 = 0$ denklemi 3 ile 4'ü verir. Ortak noktalar $(3, 4)$ ve $(4, 3)$'tür.

$S = 1$ için: $P = -12$ ve $t^2 - t - 12 = 0$ denklemi 4 ile $-3$'ü verir. Ortak noktalar $(4, -3)$ ve $(-3, 4)$'tür.

$S = 8$ için: $P = \frac{39}{2}$ ve $S^2 - 4P = 64 - 78 < 0$. Ortak nokta yoktur. Doğru çemberin dışından geçer.
:::

::: figure fig:sys-circle {fig=s15-sys-circle width=0.6}
$x^2 + y^2 = 25$ çemberi ve üç paralel doğru. $x + y = 7$ doğrusu çemberi $(3, 4)$ ve $(4, 3)$ noktalarında keser. $x + y = 1$ doğrusu çemberi $(4, -3)$ ve $(-3, 4)$ noktalarında keser. $x + y = 8$ doğrusu çembere değmez.
:::

Bir doğru ile bir çember de iki noktada ya da bir noktada kesişebilir ya da hiç kesişmeyebilir. Tek bir ortak noktası olan doğru çemberin teğetidir. S16 bu tür teğetleri geometriyle inceler. @exr:sys-circle-tangent ile $x + y = S$ doğrusunun çembere değdiği $S$ sayılarını bulabilirsiniz.

::: pitfall pit:sys-forgot-swap (Kaybolan çözüm ve olanaksız ikili)
Simetrik sistemlerde iki hata sık yapılır. Birincisi: öğrenci $t^2 - 5t + 6 = 0$ denklemini çözer ve tek çözüm olarak $x = 2$, $y = 3$ yazar. Oysa $(3, 2)$ de bir çözümdür. İkincisi: öğrenci $x + y = 2$, $xy = 5$ sistemini çözerken kontrol etmeden “$x$ ve $y$, $t^2 - 2t + 5 = 0$ denkleminin kökleridir” yazar. Burada $S^2 = 4 < 20 = 4P$ olduğu için gerçek kök yoktur ve sistemin çözümü yoktur.
:::

::: check chk:sys-symmetric
1. Hangi sistemler simetriktir? (a) $x + y = 4$, $x^2 + y^2 = 10$ (b) $x - y = 4$, $xy = 5$ (c) $x^2 y + x y^2 = 6$, $x + y = 3$
2. $x + y = 4$, $x^2 + y^2 = 10$ sistemini çözün.
3. $x + y = 3$, $x^2 y + x y^2 = 6$ sistemini çözün.
4. $x^2 + y^2 = 5$ çemberi ile $x + y = 3$ doğrusunun ortak noktalarını bulun.
:::
