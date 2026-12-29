---
title: "Yarımlar"
source: content/C7-combinatorial-optimization/10-lp-rounding/02-lpro-half-integral.md
source_hash: "224b3864"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir çizgenin köşe örtüsü, her ayrıtın bir ucunu içeren bir köşe kümesidir. Şimdi her $v$ köşesinin bir $w_v \ge 0$ ağırlığı, yani $v$'deki bir nöbetçinin ücreti var ve toplam ağırlığı en küçük olan bir [[vertex-cover|köşe örtüsü]] arıyoruz. Doğrusal program şudur:
$$ \min \sum_{v \in V} w_v x_v \quad \text{kısıtlar:} \quad x_u + x_v \ge 1 \ \text{ her ayrıt için: } uv, \qquad x \ge 0 . $$ {#eq:lpro-cover-program}
Bu kısımda çizgelerin ilmeği yoktur. Bu bir kayıp değildir: ilmeği olan bir köşe her örtüdedir, dolayısıyla önce onu alır ve sileriz. Paralel ayrıtlar aynı eşitsizliği iki kez verir, ayrıtı olmayan bir köşe ise 0 değerini alır ya da hiçbir maliyeti yoktur.

## Beş köşeli bir döngü

Beş köşeli döngüyü 1 ağırlıklarıyla alın. Her köşeye $\frac12$ koyun. Her ayrıtın toplamı 1'dir ve değer $\frac52$'dir. Hiçbir çözüm daha ucuz değildir: beş ayrıtın eşitsizliklerini toplayın; her köşe iki kez sayılır, dolayısıyla $2 \sum x_v \ge 5$'tir. Gerçek bir örtü üç köşe gerektirir, çünkü iki köşe en çok dört ayrıta değer.

$\frac12$ bu döngünün özel bir niteliği midir? Programın bir köşesinin $\frac13$ olan bir elemanının bulunduğu bir çizge bulmaya çalışın.

## Çokyüzlünün her köşesi yarım tam sayılıdır

::: theorem thm:lpro-half-integral (Yarımlar) {lean="none: Mathlib has no corners of linear programs over graphs; checked by the Go tests"}
$G = (V, E)$ ilmeksiz sonlu bir çizge ve $P$, @eq:lpro-cover-program programının çözümlerinin kümesi olsun.

1. $P$'nin her köşesinin bütün elemanları $\{0, \frac12, 1\}$ kümesindendir. Bu özelliğe **yarım tam sayılılık** (half-integrality) denir.
2. $w \ge 0$ olsun. Programın, elemanları $\{0, \frac12, 1\}$'den olan bir optimal çözümü vardır. Böyle her $x$ çözümü için $S = \{v : x_v \ge \frac12\}$ kümesi, $L$ programın değeri olmak üzere, $w(S) \le 2L$ olan bir köşe örtüsüdür.
:::

::: proof
*Büyük elemanlar.* $x \in P$'nin bir $x_v > 1$ elemanı olsun. $v$'deki her ayrıtın toplamı 1'in üzerindedir, çünkü öbür eleman en az 0'dır. Demek ki $x_v$'ye küçük bir $\varepsilon > 0$ ekleyebilir ya da ondan çıkarabiliriz ve $P$'de kalırız. O zaman $x$, $P$'nin başka iki noktasının ortasıdır ve köşe değildir.

*Yarımların arasındaki elemanlar.* Bütün elemanlar en çok 1 olsun ve bir eleman $\{0, \frac12, 1\}$'de olmasın. Elemanları, hepsini aynı anda, $\frac12$'den uzağa ya da ona doğru iteriz. $\frac12 < x_v < 1$ ise $z_v = 1$, $0 < x_v < \frac12$ ise $z_v = -1$, aksi hâlde $z_v = 0$ olsun. Küçük bir $\varepsilon > 0$ için $x + \varepsilon z$ ve $x - \varepsilon z$'nin $P$'de olduğunu iddia ediyoruz.

$z_v \ne 0$ olan bir eleman pozitiftir, dolayısıyla $\varepsilon$ küçükse pozitif kalır. $x_u + x_v > 1$ olan bir ayrıt, $\varepsilon$ küçükse sağlanmış kalır. Şimdi $x_u + x_v = 1$ olsun. İki elemandan biri $\{0, \frac12, 1\}$'deyse öbürü de oradadır ve hiçbir şey değişmez. Değilse bir eleman $\frac12$'nin üstünde, öbürü altındadır. O zaman $z_u + z_v = 0$'dır ve toplam 1 kalır. Sonlu sayıda koşul vardır, dolayısıyla bir $\varepsilon$ hepsi için işe yarar. $z \ne 0$ olduğundan $x$ noktası $P$'nin başka iki noktasının ortasıdır ve köşe değildir.

*Madde 2.* $P$ kümesi boş değildir, çünkü bütün elemanları 1 olan vektörü içerir. $x \ge 0$ yüzünden hiçbir doğru içermez, dolayısıyla bir köşesi vardır (@prop:cvxs-pointed). Değer en az 0'dır, dolayısıyla programın sonlu bir minimumu vardır. Optimal noktalar, hiçbir doğru içermeyen, boş olmayan bir çokyüzlü oluşturur ve onun bir $x$ köşesi vardır. $x$, $P$'nin iki noktasının ortasıysa ikisi de optimaldir, çünkü $P$'nin hiçbir noktası $x$'ten daha ucuz değildir. Demek ki $x$, $P$'nin de bir köşesidir. $x_u + x_v \ge 1$ ise iki elemandan biri en az $\frac12$'dir. Demek ki $S$ bir örtüdür. $v \in S$ için $1 \le 2 x_v$'dir, dolayısıyla $w(S) \le \sum_{v \in S} 2 w_v x_v \le 2 L$'dir.
:::

$S$ kümesi yalnızca bir optimal çözüm gerektirir, bir köşe gerektirmez. Son iki cümle her optimal $x$ için doğrudur. Bu büyüklükte bir doğrusal program elipsoit yöntemiyle polinom zamanda (Kısım 2.8), uygulamada ise simpleks yöntemiyle çözülür. Demek ki bütün ağırlıklar için oranı 2 olan bir algoritmamız vardır (@def:gopt-ratio). Kısım 1.6'da nöbetçi çiftleri bu orana yalnızca eşit ağırlıklarda sahipti.

Beş köşeli döngüde $S$ beş köşenin hepsinden oluşur ve $5 = 2L$'dir. $K_n$ tam çizgesi için programın değeri $\frac n2$'dir ve her örtü $n - 1$ köşe gerektirir (@exr:lpro-complete). Demek ki $\operatorname{opt} / L$ 2'ye yaklaşır ve $L$ ile karşılaştıran hiçbir ispat daha küçük bir oran vermez.

## Birler ve sıfırlar kalır

Yarımlı bir çözümün 1 ve 0 elemanları bir ipucundan fazlasıdır. @fig:lpro-halves içinde s köşesinin değeri 1, komşuları p ve q'nun değeri 0'dır ve a, b, c, d, e döngüsünün her yerinde değer $\frac12$'dir. Programın değeri $\frac72$'dir. Bir en küçük örtü, s ile döngünün üç köşesinden oluşur. Değeri 1 olan köşeyi içerir ve değeri 0 olan köşeleri içermez. Bu her zaman mümkündür.

::: figure fig:lpro-halves {fig=c7-lpro-halves width=0.95}
(a) 1 ağırlıklarıyla köşe örtüsü programının bir optimal çözümü. Dolu s köşesinin değeri 1, yarı dolu köşelerin değeri $\frac12$, boş p ve q köşelerinin değeri 0'dır. (b) s, p ve q çıkarıldığında kalan parça, bir en küçük örtüyle birlikte.
:::

::: theorem thm:lpro-nemhauser-trotter (Nemhauser ve Trotter) {lean="none: Mathlib has no linear programs over graphs; checked by the Go tests"}
$w \ge 0$ olsun ve $x$, @eq:lpro-cover-program programının elemanları $\{0, \frac12, 1\}$'den olan bir optimal çözümü olsun. $V_0$, $V_{1/2}$, $V_1$, elemanı bu değerler olan köşelerin kümeleri olsun.

1. $V_1$'in tamamını içeren, $V_0$'dan hiçbir köşe içermeyen ve ağırlığı en küçük olan bir köşe örtüsü vardır.
2. $H$, $V_{1/2}$ üzerinde, $G$'nin bu kümenin içindeki bütün ayrıtlarıyla oluşan çizge olsun. $D$, $H$'nin bir en ucuz köşe örtüsüyse $V_1 \cup D$, $G$'nin bir en ucuz köşe örtüsüdür. Bütün ağırlıklar 1 ise, $\operatorname{opt}(H)$ $D$'nin köşe sayısı olmak üzere, $H$'nin en çok $2 \operatorname{opt}(H)$ köşesi vardır.
:::

::: proof
*Madde 1.* $C$, $G$'nin bir en ucuz köşe örtüsü ve $C' = (C \setminus V_0) \cup V_1$ olsun. Önce $C'$'nün bir örtü olduğunu gösteriyoruz. Bir ayrıtın $V_0$'da bir ucu varsa öbür ucunun değeri 1'dir, dolayısıyla o uç $V_1 \subseteq C'$'dedir. Bir ayrıtın $V_0$'da ucu yoksa $C$'de bulunan ucu hâlâ $C'$'dedir.

Şimdi ağırlıkları karşılaştırıyoruz. $A = C \cap V_0$ çıkan köşeler, $B = V_1 \setminus C$ de giren köşeler olsun. $w(B) \le w(A)$ olduğunu göstermeliyiz. Programın çözümünü değiştirin: $x'$, $x$'te $A$ üzerinde $\frac12$ eklenerek ve $B$ üzerinde $\frac12$ çıkarılarak elde edilsin. O zaman $A$ ve $B$ üzerinde $x'$'nün değeri $\frac12$'dir. $x'$ olurlu mudur? Yalnızca $u \in B$ olan bir $uv$ ayrıtı tehlikede olabilir. $u \notin C$ olduğundan öbür uç $v$, $C$'dedir. $v \in V_0$ ise $v \in A$ ve $x'_v = \frac12$'dir. $v \in V_{1/2}$ ise yine $x'_v = \frac12$'dir. $v \in V_1$ ise $v \notin B$ ve $x'_v = 1$'dir. Demek ki $x'_u + x'_v \ge 1$'dir. $x$ optimal olduğundan $0 \le wx' - wx = \frac12 w(A) - \frac12 w(B)$'dir. Demek ki $w(C') = w(C) - w(A) + w(B) \le w(C)$'dir ve $C'$ bir en ucuz örtüdür.

*Madde 2.* $V_{1/2}$'nin bir köşesinin $V_0$'da komşusu yoktur, çünkü $\frac12 + 0 < 1$'dir. Demek ki $G$'nin her ayrıtının ya $V_1$'de bir ucu vardır ya da o, $H$'nin bir ayrıtıdır ve $V_1 \cup D$ bir örtüdür. Madde 1'in $C'$ örtüsü $V_1$ ile $H$'nin bir örtüsünden oluşur. O hâlde $w(V_1 \cup D) \le w(C')$'dür.

Şimdi ağırlıklar 1 olsun. $H$ için programın, değeri $\frac12 \lvert V_{1/2} \rvert$'nin altında olan bir $z$ çözümü olsaydı, $x$'te $V_{1/2}$ üzerine $z$'yi koyabilirdik. $V_{1/2}$ ile $V_1$ arasındaki ayrıtlar sağlanmış kalır ve yeni çözüm $x$'ten daha ucuzdur. Bu olanaksızdır. Demek ki $H$ için programın değeri $\frac12 \lvert V_{1/2} \rvert$'dir ve bu en çok $\operatorname{opt}(H)$'dir.
:::

Demek ki $V_1$'i alabilir, $V_0$'ı atabilir ve $H$ üzerinde çalışabiliriz. Yarımların bulunduğu parça problemin zor çekirdeğidir. İkinci maddede, ağırlıklar 1 iken, büyük bir çekirdek bize her örtünün büyük olduğunu söyler. En çok $k$ köşeli bir örtü sorarsak ya $H$'nin en çok $2(k - \lvert V_1 \rvert)$ köşesi vardır ya da cevap hayırdır. Bu adımdan sonra $G$'nin büyüklüğünün önemi yoktur. Genel ağırlıklarla köşe sayısı için olan sınır geçersizdir, çünkü $H$'de ağırlığı 0 olan birçok köşe bulunabilir.

::: pitfall pit:lpro-three (Yarımlar özeldir)
Teorem, üç bilinmeyenli eşitsizlikler için yanlıştır. Bir satır $x_u + x_v + x_w \ge 1$ biçimindeyse Kısım 10.1'deki gibi üçte birler ortaya çıkabilir. Yarımlar, bir ayrıtın iki ucundan gelir.
:::

::: check chk:lpro-half-integral
1. Üç köşeli bir yol ve 1 ağırlıkları için yarımlı bir optimal çözüm ve $S$ kümesini verin.
2. Bir yıldızın ağırlığı 5 olan bir merkezi ve ağırlıkları 1, 1, 2 olan üç yaprağı vardır. $L$ değerini ve bir en ucuz örtüyü bulun.
3. Üçgenin ağırlıkları 1, 1, 5'tir. $L$ ve $S$'yi bulun. $S$ en iyi örtüden ne kadar uzaktır?
:::
