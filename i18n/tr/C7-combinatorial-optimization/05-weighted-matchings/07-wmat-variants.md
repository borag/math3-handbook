---
title: "En büyük ağırlıklar ve ayrıt örtüleri"
source: content/C7-combinatorial-optimization/05-weighted-matchings/07-wmat-variants.md
source_hash: "1690711b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir eşleme bütün köşeleri örtmek zorunda değildir. Her ayrıtın bir ağırlığının, örneğin bir çiftin kazancının olduğunu ve bazı köşelerin eşsiz kalabileceğini varsayın. Hangi eşlemenin ağırlığı en büyüktür? Yeni bir algoritmaya ihtiyacımız yok. Eskisini çalıştırır ve doğru anda durdururuz.

## En büyük ağırlık

Her ayrıtının ağırlığı 2 olan bir üçgen alın. Bir eşlemenin en çok bir ayrıtı vardır, bu yüzden en büyük ağırlık 2'dir. Köşelerdeki sayılarla bir üst sınır için her ayrıtta $Y_u + Y_v \ge 2$ gerekir. En iyi seçim, toplamı 3 olan $Y_v = 1$'dir. Bir eşlemenin üçgenin içinde en çok bir ayrıtı, köşe sayısı tek olan bir $S$ kümesinin içinde en çok $(\lvert S \rvert - 1)/2$ ayrıtı vardır. Bu yüzden $S$'ye, *içindeki* her ayrıta yardım eden ve $(\lvert S \rvert - 1)/2$ kez ödenen bir $z_S \ge 0$ sayısı veririz. Üçgende $z_S = 2$ ve $Y_v = 0$, 2 sınırını ispatlar.

::: corollary cor:wmat-max-weight (Ağırlığı en büyük olan eşlemeler) {lean="none: Mathlib has no matchings with weights"}
$G = (V, E)$, ilmeği olmayan ve $w$ ağırlıkları gerçek sayı olan bir çizge olsun; $\mathcal{O}$ da köşe sayısı tek olan kümelerin @def:wmat-dual içindeki ailesi olsun. O zaman
$$ \max \{ w(M) : M \text{ bir eşleme} \} = \min \Bigl\{ \sum_{v \in V} Y_v + \sum_{S \in \mathcal{O}} \frac{\lvert S \rvert - 1}{2}\, z_S \Bigr\} , $$ {#eq:wmat-max-weight}
burada en küçük değer, şu koşulu sağlayan bütün $Y \ge 0$ ve $z \ge 0$ üzerinden alınır:
$$ Y_u + Y_v + \sum_{S \in \mathcal{O} : u, v \in S} z_S \ge w_e \qquad \text{her ayrıt için: } e = uv . $$ {#eq:wmat-weight-dual}
Bütün ağırlıklar tam sayıysa her $Y_v$'nin $\frac12$'nin bir katı, her $z_S$'nin bir tam sayı olduğu bir optimal çözüm vardır. Edmonds algoritması $O(n^2(n+m))$ adımda bir eşleme ve böyle sayılar bulur.
:::

::: proof
*Kolay yarı.* $M$ bir eşleme olsun ve @eq:wmat-weight-dual koşulunu $M$'nin ayrıtları üzerinden toplayın. Her $Y_v \ge 0$ en çok bir kez, her $z_S \ge 0$ en çok $(\lvert S \rvert - 1)/2$ kez geçer. Demek ki $w(M)$ en çok sağ taraftaki sayı kadardır.

*Çalıştırma.* $w_e \le 0$ olan ayrıtlar her $Y, z \ge 0$ için @eq:wmat-weight-dual koşulunu sağlar ve bir eşlemenin onlara ihtiyacı yoktur. Onları sileriz. Hiç ayrıt kalmazsa $M = \emptyset$, $Y = 0$ ve $z = 0$ alın. Kalırsa $W > 0$ en büyük ağırlık olsun. @alg:wmat-weighted-blossom algoritmasını $c_e = -w_e$ maliyetleriyle çalıştırın. Bütün $y_v$'ler $-W/2$ ile başlar.

$q$, $-W/2$ artı şimdiye kadarki bütün $\varepsilon$ değişimlerinin toplamı olsun. @prop:wmat-half-integral ispatındaki gibi $p(v)$, $y_v$'nin ve $v \in S$ olan bütün $y_S$'lerin toplamı olsun. Her turda $p(v)$; $\varepsilon$, $-\varepsilon$ ya da 0 kadar değişir. Demek ki her $v$ için $p(v) \le q$'dur ve hep serbest olan köşeler için eşitlik vardır. Dördüncü bir sınır olarak $\varepsilon \le -q$ ekleriz ve $q = 0$ olunca dururuz. Yani $q = 0$ olduğunda ya da hiçbir düğüm serbest olmadığında dururuz. Hiçbir sınırın olmadığı durum artık ortaya çıkmaz. @thm:wmat-edmonds-weighted gereğince turların sayısı, aynı sınırla, sonludur.

*Cevap.* Bütün çiçekleri açarız. Serbest bir çiçekte @lem:wmat-open lemmasını hep serbest olan bir $v$ köşesiyle kullanırız, bu yüzden bu $v$ örtülmeden kalır. Bu bir $M$ eşlemesi verir. Şunları koyun:
$$ Y_v = -p(v), \qquad z_S = 2 y_S . $$
$p(v) \le q \le 0$ olduğundan hiçbir $Y_v$ negatif değildir. Dual programda bir $uv$ ayrıtının kısıtı şuydu:
$$ p(u) + p(v) - 2 \sum_{S : u, v \in S} y_S \le -w_{uv} , $$
çünkü $p(u) + p(v)$, iki ucu da içeren bir kümeyi iki kez sayar ve böyle bir küme ayrıt için sayılmaz. Bu, @eq:wmat-weight-dual koşuludur ve $M$'nin her ayrıtı için bir eşitliktir.

Şimdi bu eşitlikleri $M$ üzerinden toplayın. Örtülen bir köşe $Y_v$ verir. Örtülmeyen bir köşe hep serbesttir ve o zaman çalıştırma $q = 0$ ile durmuştur, bu yüzden $Y_v = -q = 0$'dır. $z_S > 0$ olsun. O zaman $S$ bir çiçeğin kümesidir ve @lem:wmat-open gereğince eşleme, $S$'nin biri dışında bütün köşelerini $S$'nin içindeki ayrıtlarla örter. Demek ki $S$'nin içinde $(\lvert S \rvert - 1)/2$ ayrıtı vardır. Hepsi birlikte, $w(M)$'nin @eq:wmat-max-weight eşitliğinin sağ tarafına eşit olduğunu verir.

Tam sayı olan ağırlıklar için bütün $y_v$, $y_S$ ve $q$, @prop:wmat-half-integral ispatı gereğince $\frac12$'nin katları olarak kalır. Demek ki $Y_v$, $\frac12$'nin bir katıdır ve $z_S$ bir tam sayıdır.
:::

Algoritmayı değiştirmeyen başka bir yol daha var. @prop:gopt-matching-transform, $G$'nin iki kopyasından $2n$ köşeli bir çizge yapar ve oradaki bir en ucuz mükemmel eşleme, $G$'de ağırlığı en büyük olan bir eşleme verir.

## Ayrıt örtüleri

Bir eşleme bir köşeyi hiçbir zaman iki kez örtmez. Bir [[edge-cover|ayrıt örtüsü]] (@def:gmat-edge-cover) her köşeyi en az bir kez örter. Haritadaki yolların yeniden kaplandığını ve her kasabanın en az bir yeni yolu olması gerektiğini varsayın. En ucuz seçim hangisidir?

F olmadan kasabalara bakın. İlk deneme şudur: her kasaba en ucuz yolunu alır. A ve C kasabalarına 5 km, B, D, E, G ve H kasabalarına 4 km gerekir. Her kasaba kendi yolunu öderse bu 30 km'dir. Ama bir yol iki kasabaya hizmet eder. A ile B, AB yolunu birlikte alırsa $5 + 4$ yerine 5 öderler ve 4 tasarruf ederler. Birkaç yolun tasarrufları, yollar bir eşleme oluşturuyorsa toplanır. Demek ki tasarrufu en büyük olan bir eşlemeye ihtiyacımız var.

::: proposition prop:wmat-edge-cover (En ucuz ayrıt örtüleri) {lean="none: Mathlib has no edge covers with costs"}
$G$, ilmeği ve yalıtılmış köşesi olmayan, maliyetleri $c \ge 0$ olan bir çizge olsun. $m_v$, $v$'deki bir ayrıtın en küçük maliyeti olsun ve $e = uv$ ayrıtına $w_e = m_u + m_v - c_e$ ağırlığını verin. O zaman
$$ \min \{ c(F) : F \text{ bir ayrıt örtüsü} \} = \sum_{v \in V} m_v - \max \{ w(M) : M \text{ bir eşleme} \} . $$ {#eq:wmat-cover}
$M$ ağırlığı en büyük olan bir eşlemeyse $M$, onun örtmediği her köşedeki en ucuz bir ayrıtla birlikte bir en ucuz ayrıt örtüsüdür.
:::

::: proof
$M$ bir eşleme ve $U$ onun örtmediği köşelerin kümesi olsun. $M$'nin ayrıtları ve $U$'nun her köşesindeki en ucuz bir ayrıt, şunu sağlayan bir $F$ ayrıt örtüsü oluşturur:
$$ c(F) \le c(M) + \sum_{v \in U} m_v = \sum_{e = uv \in M} (m_u + m_v - w_e) + \sum_{v \in U} m_v = \sum_{v \in V} m_v - w(M) . $$
Demek ki @eq:wmat-cover eşitliğinin sol tarafı en çok sağ tarafı kadardır.

Şimdi $F$ bir en ucuz ayrıt örtüsü olsun. $F$'nin içinde daha büyük bir eşlemenin parçası olmayan bir $M \subseteq F$ eşlemesi seçin ve $U$, $M$'nin örtmediği köşelerin kümesi olsun. Her $v \in U$ köşesinin bir $f_v \in F$ ayrıtı vardır. $f_v$'nin öbür ucu $U$'da değildir, çünkü öyle olsaydı $M$ ile $f_v$ daha büyük bir eşleme oluştururdu. Demek ki $f_v$ ayrıtları birbirinden ve $M$'nin ayrıtlarından farklıdır. Hiçbir maliyet negatif değildir, bu yüzden
$$ c(F) \ge c(M) + \sum_{v \in U} c(f_v) \ge c(M) + \sum_{v \in U} m_v = \sum_{v \in V} m_v - w(M) . $$
Bu, en az @eq:wmat-cover eşitliğinin sağ tarafı kadardır. Demek ki iki taraf eşittir ve en iyi bir eşlemeden kurulan örtü bir en ucuz örtüdür.
:::

::: example ex:wmat-cover (Yedi kasaba)
Bütün $m_v$'lerin toplamı 30'dur. Beş kısa yol için tasarruf $4 + 4 - 4 = 4$'tür. AB, AH, BC ve CD için $5 + 4 - 5 = 4$, AC için $5 + 5 - 6 = 4$'tür. Demek ki her yol 4 km tasarruf ettirir ve olabildiğince çok yola ihtiyacımız var. Yedi kasabadaki bir eşlemenin en çok üç yolu vardır. AB, CD ve EH'yi alın. Yalnızca G kalır ve o DG'yi alır. Dört yol $5 + 5 + 4 + 4 = 18$ km'dir ve bu $30 - 3 \cdot 4$'e eşittir. Hiçbir ayrıt örtüsü daha ucuz değildir.
:::

*Negatif maliyetler.* İspat, $F$'nin ayrıtlarını dışarıda bırakırken $c \ge 0$ koşulunu kullandı. Bazı maliyetler negatifse maliyeti negatif olan *bütün* ayrıtları alın. Bunun ancak yararı olabilir, çünkü daha çok ayrıt bir örtüye hiçbir zaman zarar vermez. Sonra her negatif maliyetin yerine 0 koyun ve problemi yeni $c^+$ maliyetleriyle çözün. $E^-$ negatif ayrıtların kümesiyse $c$ için en ucuz örtünün maliyeti, $c(E^-)$ artı $c^+$ için bir en ucuz örtünün maliyetidir. Bunu görmek için $F$ herhangi bir örtü olsun. O zaman $F \cup E^-$ daha pahalı olmayan bir örtüdür ve $c(F \cup E^-) = c(E^-) + c^+(F \cup E^-)$'dir.

::: pitfall pit:wmat-cover (Bir örtü, fazlalıkları olan bir eşleme değildir)
Bir ayrıt örtüsü her mükemmel eşlemeden daha ucuz olabilir. D'den A, B ve C'ye giden ayrıtların her birinin maliyeti 1, A, B ve C arasındaki ayrıtların her birinin maliyeti 10 olsun. D'deki üç ayrıt, maliyeti 3 olan bir örtüdür. Bir mükemmel eşlemeye A, B ve C arasında bir ayrıt gerekir, bu yüzden maliyeti 11'dir. Daha çok ayrıt daha az ayrıttan ucuz olabilir.
:::

::: check chk:wmat-variants
1. Ağırlıkları 2, 3, 2 olan bir yolda ağırlığı en büyük olan bir eşlemenin iki ayrıtı vardır. Bunu ispatlayan bir $Y$ bulun.
2. $m_u + m_v - c_e$ neden bazen negatiftir? Ağırlığı en büyük olan bir eşleme böyle bir ayrıt içerebilir mi?
3. Bütün ağırlıklar 1. @eq:wmat-max-weight bir eşlemenin en büyük büyüklüğü hakkında ne söyler?
4. Üçgenin maliyetleri 1, 1, 1. Bir en ucuz ayrıt örtüsü nedir ve @eq:wmat-cover eşitliğinin iki tarafı ne verir?
:::
