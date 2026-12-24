---
title: Çözümler
source: content/D7-extremal-combinatorics/05-counting-removal/solutions.md
source_hash: "3604c342"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:rmvl-opening
1. Her birinde iki üçlü bulunan 4 noktalı iki küme alın, örneğin $123$, $124$, $567$, $568$. Üçlülerin herhangi üçü, 4 noktalı kümelerin her ikisinden de gelir. Bunlar, bir kümenin 4 noktalı iki üçlüsünü ve başka 3 noktası olan bir üçlüyü daha içerir. Dolayısıyla 7 nokta örterler.
2. Aritmetik dizi $1 + 3 \equiv 2 \cdot 2$ ile verilir. @prop:rmvl-construction ispatında $a = 1$, $b = 3$ ve $c = 2$ gerekir. $X$ içinde $x = 0$ alınırsa üçgenin noktaları $Y$ içinde $y = 1$ ve $Z$ içinde $z = 4$ olur. Üç üçlü, her biri $X, Y, Z$ sırasıyla yazılmış olarak, $\{0, 1, 2\}$, $\{7, 1, 4\}$ ve $\{0, 2, 4\}$ üçlüleridir. Bunlar $X$ içinde 0 ve 7'yi, $Y$ içinde 1 ve 2'yi, $Z$ içinde 2 ve 4'ü örter; bunlar 6 noktadır.
3. Her üçlü 3 nokta ikilisi içerir ve hiçbir ikili iki üçlüde birden bulunmaz. $\binom{n}{2}$ ikili vardır, dolayısıyla en çok $\frac{1}{3} \binom{n}{2}$ üçlü vardır.
:::

::: answer chk:rmvl-triangle-removal
1. $(Y, Z)$ ikilisinin düzenliliği, $x$'in komşularından oluşan iki küme arasındaki yoğunluğu verir. Yoğunluklar en az $2\varepsilon$'dur, dolayısıyla bu kümelerin en az $\varepsilon \lvert Y \rvert$ ve $\varepsilon \lvert Z \rvert$ köşesi vardır. Daha küçük kümeler için düzenlilik hiçbir şey söylemez.
2. Üçü de oluşturabilir. Bir parçanın içindeki ayrıtlar bir üçgen oluşturabilir. $(V_1, V_2)$, $(V_1, V_3)$, $(V_2, V_3)$ ikililerinin hepsinin yoğunluğu küçükse ya da hiçbiri düzenli değilse, bunlar da üçgen içerebilir. Dolayısıyla üç türün de silinmesi gerekir.
3. Her üçgenden bir ayrıt silin. Bunlar en çok $5n$ silmedir ve bu sayı $n > \frac{5}{\varepsilon}$ için $\varepsilon n^2$'den küçüktür.
:::

::: answer chk:rmvl-ruzsa-szemeredi
1. $t$ üçgenin ortak ayrıtı yoktur. Dolayısıyla bir silme bunların en çok birini yok eder.
2. $\frac{9 \cdot 5}{64} \approx 0.7$ verir, yani en az bir üçlü. Gerçek değer 6'dır. $\frac{1}{64}$ sabiti kısa bir ispat için seçilmiştir.
3. $r_3(3k) \le k \, r_3(3) = 2k$ olur. Dolayısıyla $r_3(3k + 1) \le 2k + 1$ ve $r_3(3k + 2) \le 2k + 2$ olur. $n = 3k$, $3k + 1$, $3k + 2$ için $\frac{2n + 2}{3}$ sayısı sırasıyla $2k + \frac{2}{3}$, $2k + \frac{4}{3}$ ve $2k + 2$'dir.
:::

::: answer chk:rmvl-corners
1. $x = 2$, $y = 3$ ve $x + y = 5$ doğruları. Bunların herhangi ikisi komşudur, dolayısıyla üç ayrıt verirler.
2. $s \in S$ için $[8]^2$ içinde $8 - s$ tane $(s + y, y)$ noktası vardır. Dolayısıyla $\lvert A \rvert = 7 + 6 + 4 = 17$ olur. İspat bunların yalnızca $n \lvert S \rvert = 12$ tanesini kullanır.
3. $d = 0$ ise $s = a + b$ olur ve üç doğrunun hepsi $(a, b)$ noktasından geçer.
:::

::: answer chk:rmvl-graph-removal
1. Burada $\Delta = 2$'dir ve koşul $(\frac{1}{2} - \varepsilon)^2 \ge 4 \varepsilon$ olur. $\varepsilon = \frac{1}{20}$ için koşul $0.2025 \ge 0.2$ der ve bu doğrudur. $\varepsilon = \frac{1}{10}$ için $0.16 \ge 0.4$ der ve bu yanlıştır.
2. $e(V_1, V_2)$ sayısının $d \lvert V_1 \rvert \lvert V_2 \rvert$'den farkının en çok $\varepsilon \lvert V_1 \rvert \lvert V_2 \rvert$ olduğunu söyler. Gerçekte bu iki sayı, yoğunluğun tanımı gereği eşittir.
3. 8 tane vardır: 4 köşenin her birinden başlayabilir ve 2 yönde gidebiliriz.
:::

::: answer chk:rmvl-erdos-stone
1. Turán teoreminin kullanıldığı adımda. $\frac{n^2}{4}$'ten fazla ayrıt yalnızca bir üçgen verir, oysa $r > 2$ için bir $K_{r+1}$ gerekir.
2. O zaman $r = 1$ olur ve $T_1(n)$'nin hiç ayrıtı yoktur. Teorem, $n \ge n_0$ köşeli ve $H$ içermeyen her çizgenin en çok $\varepsilon n^2$ ayrıtı olduğunu söyler.
3. Bir döngü çizgenin tek bir bloğunda yer alır. Buradaki bloklar, yalnızca 3 köşesi olan üçgen ile tek döngüsü olmayan iki parçalı bir çizgedir.
:::

::: answer chk:rmvl-critical
1. 10 ayrıtın hepsi. Çemberin bir ayrıtı için bkz. @ex:rmvl-critical-list. Göbek ile çemberin bir $v$ köşesi arasındaki ayrıt için, çemberi 3 renge, yalnızca $v$ 3 rengini alacak şekilde boyayın. Bu ayrıt olmadan göbek de 3 rengini alabilir.
2. Hayır. Bu çizge 3 renkle boyanabilir ve ayrık iki 5-döngüsü vardır, dolayısıyla her silmeden sonra bir tek döngü kalır. Dolayısıyla bütün $n > 2$ için $\operatorname{ex}(n, H) \ge \lfloor \frac{n^2}{4} \rfloor + 1$ olur.
3. $V_1$'in dışında olup $u$'ya ya da $v$'ye komşu olmayan köşeler için verilen sınırda. Bu olmadan $N_j$ ortak komşulukları küçük olabilirdi.
:::

::: answer chk:rmvl-testing
1. Tam $n$ silme gerektirir, dolayısıyla ancak ve ancak $n > \varepsilon n^2$, yani $\varepsilon < \frac{1}{n}$ ise $\varepsilon$-uzaktır. Büyük $n$ ve sabit tutulan $q$ için test hemen hemen her zaman kabul eder, çünkü bir örneklem üçgenlerden birini en çok $\binom{q}{3} \cdot \frac{6n}{n^3}$ olasılıkla içerir.
2. Birincisi kalıtsal değildir: ayrıtı olan bir çizgenin, bir köşeli ve ayrıtsız bir üretilmiş alt çizgesi vardır. İkincisi kalıtsaldır.
3. $2 e^{-q/20000} \le \frac{1}{3}$, dolayısıyla $q \ge 20000 \ln 6$ gerekir. Bu $q = 35\,836$ verir.
:::

::: answer chk:rmvl-computing
1. Burada $w = r_3(4) + 1 = 4$'tür. Arama $\{5\}$ ve $\{4, 5\}$ kümelerine bakar. $3, 4, 5$ yüzünden 3'ü ekleyemez. $\{2, 4, 5\}$ ve 4 elemanı olan $\{1, 2, 4, 5\}$ ile devam eder. Hiç geri dönmesi gerekmez.
2. Aksi hâlde bu, $\{1, \dots, m - 1\}$ içinde $r_3(m - 1)$'den fazla elemanı olan bir küme olurdu.
3. Sistemin 51 nokta üzerinde $17 \cdot 5 = 85$ üçlüsü vardır, dolayısıyla $f(51; 6, 3) \ge 85$ olur.
:::

## Alıştırmalar

::: solution exr:rmvl-half
1. Lemma $0.8 \cdot 0.4^3 = 0.0512$ payını verir. Rastgele bir çizgede bu pay yaklaşık $\frac{1}{8} = 0.125$'tir.
2. Teorem, payın en az $\frac{1}{8} - 3 \cdot \frac{1}{10} < 0$ olduğunu söyler ve bu hiçbir bilgi vermez. $\frac{1}{8} - 3 \varepsilon$ sınırı $\varepsilon < \frac{1}{24}$ için pozitiftir.
:::

::: solution exr:rmvl-five-nine
$\{1, 2, 4, 8, 9\}$ kümesi bir örnektir. Farklı iki elemanın toplamları $3, 5, 6, 9, 10, 10, 11, 12, 13, 17$'dir ve bunların hiçbiri bir elemanın iki katı değildir.

Bir $S \subseteq \{1, \dots, 8\}$ kümesinin 5 elemanı olduğunu ve aritmetik dizi içermediğini varsayalım. Ardışık dört sayı en çok $r_3(4) = 3$ eleman içerir. Dolayısıyla yarılardan biri 3, öbürü 2 eleman içerir. $x \mapsto 9 - x$ dönüşümü yarıların yerlerini değiştirir, bu yüzden 3 elemanı $\{1, 2, 3, 4\}$ içersin. Bunlar $\{1, 2, 4\}$ ya da $\{1, 3, 4\}$'tür, çünkü öbür seçimler aritmetik dizidir.

- $1, 2, 4$ ile, $2, 4, 6$ ve $1, 4, 7$ yüzünden 6 ve 7 sayıları olanaksızdır. Dolayısıyla $5, 8 \in S$ olur, ama $2, 5, 8$ bir aritmetik dizidir.
- $1, 3, 4$ ile, $3, 4, 5$ ve $1, 4, 7$ yüzünden 5 ve 7 sayıları olanaksızdır. Dolayısıyla $6, 8 \in S$ olur, ama $4, 6, 8$ bir aritmetik dizidir.
:::

::: solution exr:rmvl-small-corners
$[2]^2$ içinde yalnız bir köşe vardır: $(1,1), (2,1), (1,2)$. Dolayısıyla cevap 3'tür. $[3]^2$ içinde $(1,1), (2,1), (1,2)$ ve $(2,2), (3,2), (2,3)$ köşeleri ayrıktır, dolayısıyla en çok $9 - 2 = 7$ nokta olanaklıdır. @pit:rmvl-corner-sign içindeki 7 noktalı kümenin köşesi yoktur. Dolayısıyla cevap 7'dir.
:::

::: solution exr:rmvl-which-critical
- $K_4$: her ayrıt kritiktir ve bütün $n$ için $\operatorname{ex}(n, K_4) = t_3(n)$ olur.
- $C_6$: kromatik sayı 2'dir ve bir ayrıt çıkarılınca 2 kalır. Kritik ayrıt yoktur.
- $C_7$: her ayrıt kritiktir ve büyük $n$ için $\operatorname{ex}(n, C_7) = t_2(n) = \lfloor \frac{n^2}{4} \rfloor$ olur.
- Çemberi 4 ya da 6 köşeli olan tekerleklerin @ex:rmvl-critical-list gereğince kritik ayrıtı yoktur.
- Çemberi 5 köşeli olan tekerleğin kromatik sayısı 4'tür ve kritik ayrıtları vardır, dolayısıyla ekstremal sayısı büyük $n$ için $t_3(n)$'dir.

Çemberi tek sayıda köşeli olan bir tekerlekte göbekteki ayrıtlar da kritiktir. Çemberi 3 renge, 3 rengini alan yalnız bir $v$ köşesi olacak şekilde boyayın. Göbek ile $v$ arasındaki ayrıt olmadan göbek 3 rengini alabilir.
:::

::: solution exr:rmvl-fano
1. Üç doğrunun herhangi ikisinin bir ortak noktası vardır ve bu üç nokta birbirinden farklıdır. Dolayısıyla doğrular $9 - 3 = 6$ nokta örter.
2. Madde 1 gereğince, seçilen doğruların herhangi üçünün bir ortak noktası olmalıdır. Doğrulardan ikisinin tek bir ortak noktası $p$ vardır. Dolayısıyla öbürlerinin hepsi $p$'den geçer ve en çok 3 doğru vardır. $p$'den geçen üç doğru 7 nokta örter, dolayısıyla koşulu sağlar. Cevap 3'tür.
3. $f(7; 6, 3) = 3$'tür, dolayısıyla bir noktadan geçen üç doğru, doğrusal olmayan sistemler arasında da, 7 nokta üzerindeki en iyi sistemdir. Düzlemin yedi doğrusu en büyük doğrusal sistemdir, çünkü $\frac{1}{3} \binom{7}{2} = 7$'dir. Altı nokta koşulu bunların yarısından fazlasına mal olur.
:::

::: solution exr:rmvl-one-triangle
Madde 1, madde 2 ile @thm:rmvl-ruzsa-szemeredi teoreminden çıkar. Madde 2 için $G$, $g(n)$ ayrıtlı ve her ayrıtı tek bir üçgende bulunan bir çizge olsun. $S$, üçgenlerinin kümesi olsun. O zaman $S$ doğrusaldır, $\lvert S \rvert = \frac{g(n)}{3}$'tür ve $G$, $S$'nin üçlülerinin çizgesidir. $G$'nin her üçgeni $S$'dedir. Dolayısıyla $S$, @prop:rmvl-triangles gereğince altı nokta koşulunu sağlar ve $\frac{g(n)}{3} \le f(n; 6, 3)$ olur.

Şimdi $S$, $f(n; 6, 3)$ üçlüsü olan bir sistem olsun. @lem:rmvl-linear gereğince en az $f(n; 6, 3) - \frac{n}{4}$ üçlüsü olan doğrusal bir $S'$ alt kümesi vardır. $S'$'nin çizgesinde her ayrıt tek bir üçgendedir ve çizgenin $3 \lvert S' \rvert$ ayrıtı vardır. Dolayısıyla $3 \lvert S' \rvert \le g(n)$ ve $f(n; 6, 3) \le \frac{g(n)}{3} + \frac{n}{4}$ olur.
:::

::: solution exr:rmvl-easy-few
1. Her üçgenden bir ayrıt silin. $n \ge \frac{C}{\varepsilon}$ ise bunlar en çok $Cn \le \varepsilon n^2$ silmedir. Argüman, çizgenin en çok $\varepsilon n^2$ üçgeni olduğu sürece işler.
2. $G$'nin $\binom{k}{3}$ üçgeni vardır ve bu yaklaşık $\frac{1}{6} n^{2.7}$'dir. $K_k$'nin üçgen içermeyen bir alt çizgesinin en çok $\frac{k^2}{4}$ ayrıtı vardır. Dolayısıyla $\binom{k}{2} - \lfloor \frac{k^2}{4} \rfloor$ silme gerekli ve yeterlidir; bu yaklaşık $\frac{1}{4} n^{1.8}$'dir. Madde 1'deki argüman yalnızca $\frac{1}{6} n^{2.7}$ sınırını verir ve bu, bütün ayrıtların sayısından fazladır. $K_k$ içinde bir ayrıt $k - 2$ üçgendedir, dolayısıyla bir silme bunların birçoğunu yok eder.
:::

::: solution exr:rmvl-both-signs
1. Bütün $d \ne 0$ için üç noktayı içermeyen bir kümenin köşesi yoktur, dolayısıyla $c^*(n) \le c(n)$ olur. Şimdi $A \subseteq [n]^2$ kümesinin $c(n)$ noktası olsun ve köşesi olmasın. Doğal sayılardan oluşan bir $z$ ikilisi için $A_z = A \cap (z - A)$ olsun. Bütün $\lvert A_z \rvert$ sayılarının toplamı $\lvert A \rvert^2$'dir ve bu kümelerin en çok $(2n - 1)^2$ tanesi boş değildir. Dolayısıyla bir $A_z$'nin en az $\frac{c(n)^2}{(2n - 1)^2}$ noktası vardır. $A_z$ üç noktayı bir $d < 0$ ile içerseydi, $p \mapsto z - p$ dönüşümü $A_z \subseteq A$ içinde $-d > 0$ ile bir köşe verirdi. Dolayısıyla $A_z$ hiçbir $d \ne 0$ için böyle noktalar içermez ve $\lvert A_z \rvert \le c^*(n)$ olur. Bu, $c(n)^2 \le (2n - 1)^2 c^*(n)$ verir.
2. Büyük $n$ için $c^*(n) \le \varepsilon^2 n^2$ ise $c(n) \le 2n \cdot \varepsilon n = 2 \varepsilon n^2$ olur.
3. $[2]^2$ içinde kaçınılacak iki nokta üçlüsü vardır: $(1,1), (2,1), (1,2)$ köşesi ve $d = -1$ ile $(2,2), (1,2), (2,1)$ üçlüsü. $\{(1,1), (1,2), (2,2)\}$ kümesi her ikisinden de kaçınır, dolayısıyla $c^*(2) = 3$ olur. $[3]^2$ içinde $(1,1), (3,1), (1,3)$ köşesi ile $d = -1$ olan $(2,2), (1,2), (2,1)$ ve $(3,3), (2,3), (3,2)$ üçlüleri ayrıktır. Dolayısıyla $c^*(3) \le 6$ olur ve $x \ne y$ olan 6 nokta, 6'nın olanaklı olduğunu gösterir. Negatif $d$ bir noktaya mal olur.
:::

::: solution exr:rmvl-roth-modulo
1. $A$, $m$ modülüne göre aritmetik dizi içermeyen bir kalan kümesi olsun ve elemanlarını $\{1, \dots, m\}$ içindeki sayılar olarak yazalım. Bir $x + y = 2z$ denklemi aynı zamanda bir denkliktir. Dolayısıyla sayılar aritmetik dizi içermez ve $\varrho(m) \le r_3(m)$ olur. Öbür sınır için $q = \frac{m+1}{2}$ olsun ve $\{1, \dots, q\}$ içinde $r_3(q)$ elemanı olan, aritmetik dizi içermeyen bir küme alalım. @prop:rmvl-lower ispatındaki gibi, bu küme $m$ modülüne göre aritmetik dizi içermez. @cor:rmvl-roth gereğince $\varrho(m) \le r_3(m) = o(m)$ elde ederiz.
2. $\{0, 1, 3\}$ kümesi işe yarar: toplamlar $1, 3, 4$, iki katlar $0, 2, 6$'dır. Dolayısıyla $\varrho(7) \ge 3$ olur. $A$'nın 4 kalanı olduğunu varsayalım. $A$ içindeki 6 $x, y$ ikilisinin her birinin $x + y \equiv 2z$ olan bir $z$ ortası vardır ve $z$, $A$'da olmayan 3 kalandan biridir. $z \notin A$ için öbür iki $u, v \notin A$ kalanı, üç $\{z - d, z + d\}$ ikilisinin birinde ya da ikisinde yer alır. Dolayısıyla bu ikililerin en çok ikisi $A$'dadır; tam ikisinin $A$'da olması ise yalnızca $\{u, v\}$ üçüncü ikiliyse olur. $6 = 3 \cdot 2$ olduğundan, $z$'nin her seçimi için $u + v \equiv 2z$ olur. O zaman $z + v \equiv 2u$ da olur. Fark $u - z \equiv 2z - 2u$'dur, dolayısıyla $3(u - z) \equiv 0$ ve $u = z$ olur; bu bir çelişkidir.
:::

::: solution exr:rmvl-pentagon-five
1. Bir köşe ve bir ayrıt daha eklenmiş $K_4$ çizgesinin 7 ayrıtı vardır. $C_5$ içermez, çünkü beşinci köşenin derecesi 1'dir. Üst sınır için $G$, iki $e$ ve $f$ ayrıtı çıkarılmış $K_5$ olsun. $K_5$ çizgesinin uzunluğu 5 olan $\frac{4!}{2} = 12$ döngüsü vardır ve her ayrıt bunların $\frac{12 \cdot 5}{10} = 6$ tanesindedir. $e$ ve $f$'nin ortak bir köşesi varsa, döngülerin ikisi her ikisini de içerir: $e, f$ yolu, öbür iki köşeden iki sırayla geçilerek kapatılabilir. Dolayısıyla en az $12 - 6 - 6 + 2 = 2$ döngü $e$ ve $f$'den kaçınır. $e$ ve $f$ ayrıksa, her ikisini de içeren döngüler daha da fazladır: 4 tane. Dolayısıyla $G$, $C_5$ içerir. 8 ya da daha fazla ayrıtlı bir çizge böyle bir $G$ içerir.
2. Bir döngü tek bir blokta yer alır ve her bloğun yalnızca 4 köşesi vardır. $G$'nin $6b$ ayrıtı vardır. Turán çizgesinin $\lfloor \frac{(3b+1)^2}{4} \rfloor$ ayrıtı vardır. $b = 1$ için bu $4 < 6$, $b = 2$ için $12 = 12$'dir. $b \ge 3$ için $\frac{(3b+1)^2}{4} \ge 6b + 1$ olur, çünkü $9b^2 - 18b - 3 \ge 24$'tür. Dolayısıyla $T_2(n)$'nin bütün $b \ge 3$ için daha fazla ayrıtı vardır.
:::

::: solution exr:rmvl-edge-test
1. Test, $X \ge \frac{1}{4} - \frac{7}{8} \varepsilon$ ise kabul eder. $\eta = \frac{7}{8} \varepsilon$ ile @prop:rmvl-sample gereğince, $X$ sayısının $\mu = \frac{2m}{n^2}$'den farkının $\eta$ ya da daha fazla olma olasılığı için üst sınır şudur:
$$ 2 e^{-q \eta^2 / 2} \le 2 e^{-245/128} < 0.3 . $$
$G \in \mathcal{P}$ ise $\mu \ge \frac{1}{4}$ olur. Test yalnızca $X < \mu - \eta$ ise reddeder. Şimdi $G$, $\mathcal{P}$'den $\varepsilon$-uzak olsun. Ayrıt ekleyerek $\mathcal{P}$ içinde $\lceil \frac{n^2}{8} \rceil$ ayrıtlı bir çizgeye ulaşabiliriz, dolayısıyla $\lceil \frac{n^2}{8} \rceil - m > \varepsilon n^2$ olur. Dolayısıyla $m < \frac{n^2}{8} - \varepsilon n^2 + 1$ olur. $n \ge \frac{1}{\varepsilon}$ ve $\varepsilon < \frac{1}{8}$ için bu şunu verir:
$$ \mu < \frac{1}{4} - 2 \varepsilon + \frac{2}{n^2} \le \frac{1}{4} - 2 \varepsilon + 2 \varepsilon^2 \le \frac{1}{4} - \frac{7}{4} \varepsilon . $$
Test yalnızca $X \ge \mu + \eta$ ise kabul eder. Her iki durumda da hatanın olasılığı $\frac{1}{3}$'ten küçüktür.
2. Testin hatası tek yanlı olsun ve test $q$ köşeye baksın. $n \ge 2q + 2$ ve $k = \lceil \frac{n}{2} \rceil + 1$ alalım. En çok $q$ köşeli bir $Q$ kümesi için $G$, $Q$'nun dışındaki $k$ köşe üzerinde bir tam çizge olsun ve öbür bütün köşeler yalıtılmış olsun. Bu olanaklıdır, çünkü $n - k \ge q$'dur. Çizgenin $\frac{k(k-1)}{2} \ge \frac{1}{2} \left( \frac{n}{2} + 1 \right) \frac{n}{2} > \frac{n^2}{8}$ ayrıtı vardır, dolayısıyla $\mathcal{P}$'dedir. Örneklem $Q$ kümesi olabilir; o zaman test hiçbir ayrıt görmez ve kabul etmek zorundadır. Bu, her $Q$ için geçerlidir. Dolayısıyla test, hiç ayrıtı olmayan çizgeyi her zaman kabul eder. Ama bu çizge $\mathcal{P}$'den $\varepsilon$-uzaktır, çünkü $\frac{n^2}{8} > \varepsilon n^2$'dir.
:::

::: solution exr:rmvl-corner-search
`examples/D7/removal` içindeki `CornerFree` fonksiyonu, her köşeyle kesişen en küçük nokta kümesini arar. Çıkarılmış noktası olmayan bir köşe alır ve onun noktalarının her birini dener. Kalan ayrık köşeler çok fazla ek nokta gerektirdiğinde durur. Bütün alt kümeler üzerinden yapılan arama $n \le 4$ için aynı değerleri verir.

| $n$ | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| $c(n)$ | 1 | 3 | 7 | 11 | 17 | 22 |
| $c^*(n)$ | 1 | 3 | 6 | 10 | 14 | 20 |

$c(n)/n^2$ oranları 1, 0.75, 0.778, 0.688, 0.68 ve 0.611'dir. Bunlar her adımda azalmaz: değer $n = 2$'den $n = 3$'e geçerken artar. $n = 4$ için en iyi bir küme şekildeki küme olmak zorunda değildir, ama 11 noktası vardır ve @ex:rmvl-grid-four içindeki beş köşenin her birinde tek bir noktayı dışarıda bırakır. Bu köşelerin dışındaki tek nokta olan $(4, 4)$, her en iyi kümededir.
:::

::: solution exr:rmvl-lean-five
Birinci önerme, 5 elemanlı 56 alt küme üzerinde sonlu bir kontroldür. $d$ farkı en çok 3'tür, çünkü $a + 2d \le 8$'dir. Bunu Lean'in çekirdeği hesaplar. İkinci önerme iddianın kendisidir.

```lean
import Mathlib.Data.Finset.Powerset
import Mathlib.Order.Interval.Finset.Nat
import Mathlib.Tactic

open Finset

/-- The finite check. -/
theorem fiveOfEight : ∀ S ∈ (Icc 1 8).powersetCard 5,
    ∃ a ∈ S, ∃ d ∈ Icc 1 3, a + d ∈ S ∧ a + 2 * d ∈ S := by
  decide +kernel

/-- A subset of {1, ..., 8} with 5 members has three terms in progression. -/
example (S : Finset ℕ) (hS : S ⊆ Icc 1 8) (h : #S = 5) :
    ∃ a d, 0 < d ∧ a ∈ S ∧ a + d ∈ S ∧ a + 2 * d ∈ S := by
  obtain ⟨a, ha, d, hd, h₁, h₂⟩ := fiveOfEight S (mem_powersetCard.mpr ⟨hS, h⟩)
  exact ⟨a, d, (mem_Icc.mp hd).1, ha, h₁, h₂⟩
```
:::

::: solution exr:rmvl-diameter-two
$x$ ile $v$ komşuysa ya da ortak bir komşuları varsa $\{x, v\}$ ikilisine *örtülü* diyelim.

1. $e$, bir üçgendeki bir ayrıt olsun. $e$ silindikten sonra bir $\{x, v\}$ ikilisi örtülü değildir. Bu ikili $e$'nin uçlarının ikilisi değildir, çünkü uçların ortak bir komşusu vardır. Dolayısıyla $x$ ile $v$, $G$ içinde komşu değildir ve aralarındaki iki ayrıtlı her yol $e$'yi kullanır. Böyle iki yolun ortak ayrıtı yoktur, dolayısıyla yalnız bir yol vardır. Bunun orta köşesi $y$'dir ve $e$, iki ayrıtından biridir.
2. $Q$ içindeki bir ikili kendi $x, y, v$ yolunu belirler. Dolayısıyla bir ya da iki $e$ ayrıtı için $\varphi(e)$'dir. $E_1$'in dışındaki ayrıtların sayısı $\lvert Q \rvert + D$'dir.
3. $T$, $\varphi(xy) = \varphi(yv) = \{x, v\}$ olan $D$ tane $\{x, y, v\}$ üçlüsünün kümesi olsun. Bu küme doğrusaldır. İki üçlünün iki ortak noktası olduğunu varsayalım. Bu noktalar $G$ içinde komşuysa, her iki üçlüde de bulunan bir $e$ ayrıtı oluştururlar ve $\varphi(e)$ üçlüyü belirler. Komşu değillerse, her iki üçlünün $\{x, v\}$ ikilisidirler ve bu ikili $y$'yi belirler.

   Her köşeyi rastgele olarak üç sınıftan birine koyalım. Bir üçlü, $y$ ikinci sınıftaysa ve $x$, $v$ bir sırayla birinci ve üçüncü sınıftaysa tutulur. Bunun olasılığı $\frac{2}{27}$'dir. Dolayısıyla bir seçim için en az $\frac{2}{27} D$ üçlü tutulur. $x, y, v$, tutulan üçlülerin çizgesinin, köşeleri sırasıyla birinci, ikinci ve üçüncü sınıfta olan bir üçgeni olsun. O zaman $xy$ ve $yv$, $G$'nin ayrıtlarıdır ve $\{x, v\}$, $Q$ içinde tek bir ortak komşusu olan bir ikilidir. Bu komşu $y$'dir, dolayısıyla üçgen tutulmuş bir üçlüdür. @prop:rmvl-triangles gereğince tutulan üçlüler altı nokta koşulunu sağlar. Dolayısıyla @thm:rmvl-ruzsa-szemeredi gereğince $\frac{2}{27} D \le f(n; 6, 3) = o(n^2)$ olur.
4. $c$, $a$'nın $F$ içindeki ve $c \in N(b)$ olan bir komşusu olsun. $ac \in E_1$ olsaydı $a, b, c$, $E_1$'den bir ayrıtı olan bir üçgen olurdu ve bu olanaksızdır. Dolayısıyla $\{a, c\} \in Q$ olur ve $b$ onun ortak komşusudur. Böyle $q_b(a)$ tane $c$ vardır. $a$'nın $F$ içindeki öbür bütün komşuları, $N(b)$'nin dışındaki $n - d(b)$ köşe arasındadır.
5. $q_b(a)$'nın bütün $b$ üzerinden toplamı en çok $n$'dir, çünkü her ikilinin bir ortak komşusu vardır. Dolayısıyla $b \in N(a)$ üzerinden ortalama şunu verir:
$$ d_F(a) \le n - \frac{1}{d(a)} \sum_{b \in N(a)} d(b) + \frac{n}{d(a)} . $$
$W$, $d(a) \ge \sqrt{n}$ olan bütün $a$'ların kümesi olsun. $a \in W$ için son terim en çok $\sqrt{n}$'dir. $a \notin W$ için $d_F(a) \le n$ kullanırız. Her iki ucu da $W$'de olan ayrıtlar çift toplamda iki kez, $\frac{d(b)}{d(a)} + \frac{d(a)}{d(b)} \ge 2$ ile geçer. En çok $n \sqrt{n}$ ayrıtın $W$'nin dışında bir ucu vardır. Dolayısıyla şu elde edilir:
$$ 2 \lvert F \rvert = \sum_a d_F(a) \le n^2 - 2 \bigl( e(G) - n^{3/2} \bigr) + n^{3/2} = n^2 - 2 e(G) + 3 n^{3/2} . $$
$Q$ içindeki ikililer $G$ içinde komşu değildir, dolayısıyla $\lvert F \rvert = \lvert E_1 \rvert + \lvert Q \rvert = e(G) - D$ olur. Dolayısıyla $4 e(G) \le n^2 + 2D + 3 n^{3/2}$ olur ve bu, madde 3 gereğince $(1 + o(1)) n^2$'dir.

Z. Füredi, büyük $n$ için maksimumun tam olarak $\lfloor \frac{n^2}{4} \rfloor$ olduğunu ispatladı [@furedi1992]. Onun ispatı da Ruzsa ve Szemerédi'nin teoremini kullanır.
:::

::: solution exr:rmvl-two-graphs
1. $\delta_i$, @thm:rmvl-graph-removal teoreminin $H_i$ ve $\frac{\varepsilon}{2}$ için verdiği sayı olsun ve $\delta = \min(\delta_1, \delta_2)$ olsun. $G$'nin en çok $\frac{\varepsilon}{2} n^2$ ayrıtından oluşan ve silinmesi $H_i$'nin bütün kopyalarını yok eden bir $D_i$ kümesi vardır. $D_1 \cup D_2$'yi silin. Bir silme kopya oluşturmaz, dolayısıyla sonuç ne $H_1$ ne de $H_2$ içerir.
2. $\varepsilon \le 1$ olduğunu varsayabiliriz. $k = \lceil \frac{2}{\varepsilon} \rceil$ olsun. $\delta$, @thm:rmvl-graph-removal teoreminin $C_3, C_5, \dots, C_{2k+1}$ ve $\frac{\varepsilon}{2k}$ için verdiği sayıların en küçüğü olsun. Madde 1'deki gibi bütün bu döngüleri en çok $\frac{\varepsilon}{2} n^2$ silmeyle yok ederiz. Sonra, derecesi pozitif ve $\frac{\varepsilon n}{2}$'den küçük olan bir köşe bulunduğu sürece, bu köşedeki bütün ayrıtları silin. Her köşe en çok bir kez kullanılır, dolayısıyla bunlar en çok $\frac{\varepsilon}{2} n^2$ silme daha eder. Yeni $G'$ çizgesinde her derece 0 ya da en az $\frac{\varepsilon n}{2}$'dir.

   $G'$'nin bir tek döngüsü olduğunu varsayalım ve $C$, uzunluğu $\ell \ge 2k + 3 \ge 5$ olan en kısa bir tek döngü olsun. Hiçbir köşenin $C$ üzerinde ikiden fazla komşusu yoktur. $C$'nin bir köşesi için üçüncü bir komşu bir kiriş verir. Kiriş, $C$'yi uzunlukları toplamı $\ell + 2$ olan iki döngüye böler ve bunlardan biri tektir ve $\ell$'den kısadır. Şimdi $v$, $C$'nin dışında olsun ve $C$ üzerinde en az üç komşusu bulunsun. Bunlar $C$'yi uzunlukları toplamı $\ell$ olan en az üç yaya böler, dolayısıyla bir yayın uzunluğu $a$ tektir. Bu yay $v$ ile birlikte uzunluğu $a + 2$ olan bir tek döngü oluşturur. Dolayısıyla $a \ge \ell - 2$ olur ve öbür iki ya da daha fazla yayın toplam uzunluğu en çok 2'dir. Dolayısıyla bunların uzunluğu 1'dir ve bunlardan biri $v$ ile bir üçgen oluşturur; bu bir çelişkidir.

   Dolayısıyla $C$ üzerindeki derecelerin toplamı en çok $2n$'dir. Bu toplam aynı zamanda en az $\ell \cdot \frac{\varepsilon n}{2}$'dir. Dolayısıyla $\ell \le \frac{4}{\varepsilon} \le 2k$ olur; bu bir çelişkidir. Dolayısıyla $G'$'nin tek döngüsü yoktur ve $G'$ iki parçalıdır.
:::

::: solution exr:rmvl-seven-four
1. $S$'nin dört üçlüsü 7 nokta üzerinde yer alsın ve $d_p$, bu üçlülerden $p$ noktasını içerenlerin sayısı olsun. $d_p$ sayılarının toplamı 12'dir. Herhangi iki üçlünün en çok bir ortak noktası vardır, dolayısıyla üçlülerin $\sum_p \binom{d_p}{2}$ ikilisi kesişir. 7 nokta ve 12 toplamı ile bu, beş $d_p$ 2 ve ikisi 1 ise en küçüktür. Dolayısıyla 6 ikilinin en az 5'i kesişir. $T_1, T_2$, kesişmeyebilecek ikili olsun. O zaman $T_1, T_3, T_4$ üçlülerinin herhangi ikisi kesişir. Ortak noktaları farklı olsaydı, üç üçlü $9 - 3 = 6$ nokta örterdi. Dolayısıyla ortak bir noktaları vardır ve bu, $T_3$ ile $T_4$'ün ortak noktası $p$'dir. Aynısı $T_2, T_3, T_4$ için de geçerlidir. Dolayısıyla dört üçlünün hepsi $p$'yi içerir ve $1 + 4 \cdot 2 = 9$ nokta örterler; bu bir çelişkidir.
2. @prop:rmvl-lower ispatındaki sistemler doğrusaldır ve altı nokta koşulunu sağlar. Madde 1 gereğince hiçbir 7 nokta bunların üçlülerinden 4'ünü içermez. Büyüklükleri en az $\frac{n \, r_3(n)}{64}$'tür ve @eq:rmvl-behrend ifadesi $n^{2 - \gamma}$ verir.
3. Bir nokta ikilisi, sistemin en çok 3 üçlüsündedir, çünkü ortak bir ikilisi olan 4 üçlü 6 nokta üzerinde yer alır. Bir üçlü ile onun içindeki bir nokta ikilisinden oluşan ikilileri sayın: $3 \lvert S \rvert \le 3 \binom{n}{2}$.
:::

::: solution exr:rmvl-pentagon-stability
1. $abc$ bir üçgen olsun. Başka hiçbir köşe $a, b, c$'nin ikisine komşu değilse, $a$, $b$, $c$'nin üçgen dışındaki komşulukları ayrıktır. Dolayısıyla $3(\delta(G) - 2) \le n - 3$ olur ve bu yanlıştır. Dolayısıyla bir $v$ bunların ikisine, diyelim $a$ ve $b$'ye komşudur. Şimdi $\{a, b, c, v\}$'nin dışındaki bir $w$ köşesinin $a$, $c$, $v$'nin ikisine komşu olduğunu varsayalım. O zaman bir $C_5$ vardır:
   - $a$ ve $c$ için $w, a, v, b, c$ döngüsü;
   - $a$ ve $v$ için $w, a, c, b, v$ döngüsü;
   - $c$ ve $v$ için $w, c, a, b, v$ döngüsü.

   Böyle bir $w$ yoksa $a$, $c$, $v$'nin dört köşe dışındaki komşulukları ayrıktır. Her birinin en az $\delta(G) - 3$ köşesi vardır. Dolayısıyla $3 (\delta(G) - 3) \le n - 4$ ve $\delta(G) \le \frac{n + 5}{3}$ olur; bu bir çelişkidir.
2. $n \ge 15$ için $\frac{9n}{20} \ge \frac{n+5}{3}$ olur, çünkü bu $7n \ge 100$ demektir. Dolayısıyla $G$'nin madde 1 gereğince üçgeni yoktur. $\frac{9n}{20} > \frac{2n}{5}$ olduğundan, $r = 2$ ile @thm:tstb-aes, $G$'nin iki parçalı olduğunu söyler.
3. $s = \lceil \gamma n \rceil$ köşenin silindiğini varsayalım ve $G_m$, kalan $m = n - s$ köşeli çizge olsun. $\frac{m^2}{4}$ ile karşılaştırırız. $\frac{n^2}{4} - \frac{m^2}{4} = \sum_{j=m+1}^{n} \left( \frac{j}{2} - \frac{1}{4} \right)$ olduğundan şunu elde ederiz:
$$ e(G_m) - \frac{m^2}{4} \ge \sum_{j=m+1}^{n} \left( \frac{j}{2} - \frac{1}{4} - \frac{9j}{20} \right) - \frac{\gamma}{160} n^2 \ge \frac{sm}{20} - \frac{s}{4} - \frac{\gamma}{160} n^2 . $$
Burada $m \ge \frac{n}{2} - 1$ ve $\gamma n \le s \le \gamma n + 1$'dir. Dolayısıyla sağ taraf en az $\left( \frac{\gamma}{40} - \frac{\gamma}{160} \right) n^2$ eksi bir sabit çarpı $n$'dir. Büyük $n$ için bu en az $\frac{\gamma}{80} m^2$'dir. Dolayısıyla $G_m$'nin en az $\left( \frac{1}{2} + \frac{\gamma}{40} \right) \frac{m^2}{2}$ ayrıtı vardır. $r = 2$ ve $t = 2$ ile @thm:esst-erdos-stone gereğince, büyük $m$ için $K_{2,2,2}$ içerir. Bu çizge $C_5$ içerir, çünkü $C_5$'in 3 renkli ve her renkten en çok 2 köşeli bir boyaması vardır. Bu bir çelişkidir.
4. $\delta_1$, @thm:tstb-stability teoreminin $r = 2$ ve $\frac{\varepsilon}{2}$ için verdiği sayı olsun. $\gamma = \min\left( \frac{\delta_1}{2}, \frac{\varepsilon}{2}, \frac{1}{2} \right)$ ve $\delta = \frac{\gamma}{320}$ olsun. $G$, $C_5$ içermeyen ve en az $t_2(n) - \delta n^2$ ayrıtı olan bir çizge olsun. Büyük $n$ için bu en az $\frac{n^2}{4} - \frac{\gamma}{160} n^2$'dir. Madde 3'teki silmeler $\gamma n$'den az adımdan sonra, $m > \frac{n}{2} - 1$ köşeli ve her derecesi $\frac{9m}{20}$'den büyük olan bir çizgede durur. Madde 2 gereğince bu çizge iki parçalıdır. $G'$, silinen köşelerdeki bütün ayrıtları çıkarılmış $G$ olsun. O zaman $G'$ iki parçalıdır ve en çok $\gamma n^2$ ayrıt eksiktir. Dolayısıyla $G'$'nin en az $t_2(n) - (\delta + \gamma) n^2 \ge t_2(n) - \delta_1 n^2$ ayrıtı vardır ve $T_2(n)$'ye uzaklığı en çok $\frac{\varepsilon}{2} n^2$'dir. Dolayısıyla $G$'nin uzaklığı en çok $\left( \gamma + \frac{\varepsilon}{2} \right) n^2 \le \varepsilon n^2$'dir.
:::

::: solution exr:rmvl-group-corners
1. $M = \lvert \Gamma \rvert$ olsun. $\Gamma$'nın kopyaları olan üç sınıflı bir çizge alalım. Bunun $3M$ köşesi, $a, b, s \in \Gamma$ olmak üzere $x = a$, $y = b$ ve $x + y = s$ doğrularıdır. Farklı türden iki doğrunun $\Gamma \times \Gamma$ içinde tek bir ortak noktası vardır ve bu nokta $A$'daysa doğrular komşudur. $A$'nın noktalarının verdiği $\lvert A \rvert$ üçgenin ortak ayrıtı yoktur. Dolayısıyla en az $\varepsilon M^2 > \frac{\varepsilon}{18} (3M)^2$ silme gerekir. @thm:rmvl-triangle-removal teoreminin $\frac{\varepsilon}{18}$ için verdiği $\delta$ sayısıyla, $27 \delta M^3$'ten fazla üçgen vardır. $M \ge N_0 = \lceil \frac{1}{27 \delta} \rceil$ için bu en az $M^2 \ge \lvert A \rvert$'dır. Dolayısıyla $x = a$, $y = b$, $x + y = s$ doğrularından oluşan ve $d = s - a - b \ne 0$ olan bir üçgen vardır. Bunun $(a, b)$, $(a + d, b)$, $(a, b + d)$ noktaları $A$'dadır.
2. $m = 2n - 1$ olsun ve $A \subseteq [n]^2$ kümesinin en az $\varepsilon n^2 \ge \frac{\varepsilon}{4} m^2$ noktası olsun. $[n]^2$'nin farklı noktaları $m$ modülüne göre farklı kalır. Büyük $n$ için madde 1, $A$ içinde $x' - x \equiv y' - y \not\equiv 0 \pmod m$ olan $(x, y)$, $(x', y)$, $(x, y')$ noktalarını verir. Her iki fark da $-(n-1)$ ile $n - 1$ arasındadır. Dolayısıyla aralarındaki fark en çok $2n - 2 < m$'dir ve bunlar eşittir. $n$ modülüne göre bu adım işlemez: farklar $d$ ve $d - n$ olabilirdi.
3. Madde 2 gereğince $c^*(n) = o(n^2)$ ve @exr:rmvl-both-signs gereğince $c(n) = o(n^2)$ olur. Bu, @thm:rmvl-corners teoremidir.
:::

::: solution exr:rmvl-fox
Fox'un makalesini [@fox2011] üçgenler için olan biçimiyle izliyoruz. $L = \frac{32}{\alpha^2}$ yazalım ve $e(B', C')$, $B' \times C'$ içindeki ikililerden ayrıt olanların sayısı olsun.

*Madde 1, ince köşeler.* Üçlülerin sayısı $\sum_{a \in A} e(B_a, C_a)$'dır. İnce olmayan her köşe bunların $\frac{\alpha^3}{256} \lvert B \rvert \lvert C \rvert$'den fazlasını verir, dolayısıyla böyle köşelerin sayısı $\frac{1}{8} \lvert A \rvert$'dan azdır.

*$U$ kümesi.* Süreç $s \le L$ köşe seçer, çünkü her biri bütün ikililerin en az $\frac{1}{L}$ kadarını ekler. Köşeler incedir, dolayısıyla $U$ içindeki ikililerden ayrıt olanların sayısı en çok şudur:
$$ L \cdot \frac{\alpha^3}{256} \lvert B \rvert \lvert C \rvert = \frac{\alpha}{8} \lvert B \rvert \lvert C \rvert $$
$B_{a_i}$ kümeleri $B$'yi en çok $2^s$ parçaya böler; burada iki köşe, aynı $B_{a_i}$ kümelerinde yer alıyorsa aynı parçadadır. $C$'yi de aynı biçimde $C_{a_i}$ kümeleriyle bölün. O zaman $U$, parçaların çarpımlarının bir birleşimidir. $U$ içindeki, yoğunluğu en az $\alpha$ olan çarpımlar en çok $\frac{1}{8} \lvert B \rvert \lvert C \rvert$ ikili örter. $\lvert U \rvert \ge \frac{1}{4} \lvert B \rvert \lvert C \rvert$ ise, yoğunluğu $\alpha$'dan küçük olan çarpımlar en az $\frac{1}{8} \lvert B \rvert \lvert C \rvert$ ikili örter. Dolayısıyla $(B, C)$ $\alpha$-parçalanmıştır.

*$C'$ kümesi.* $\lvert U \rvert < \frac{1}{4} \lvert B \rvert \lvert C \rvert$ olsun. Her $c \in C \setminus C'$ için $\lvert U(c) \rvert > \frac{1}{2} \lvert B \rvert$ olur. Dolayısıyla $\lvert C \setminus C' \rvert < \frac{1}{2} \lvert C \rvert$ olur. $C'$ içinde $\alpha \lvert C' \rvert$'den az komşusu olan bütün $a$'ların $A_0$ kümesinin en az $\frac{1}{4} \lvert A \rvert$ elemanı varsa, $A_0$, $A \setminus A_0$ bölüntüsünü ve $C'$, $C \setminus C'$ bölüntüsünü kullanın. $(A_0, C')$ ikilisinin yoğunluğu $\alpha$'dan küçüktür ve bu ikili $A \times C$'nin en az $\frac{1}{8}$ kadarını örter.

*Rastgele köşeler.* Öbür durumda $\left( \frac{3}{4} - \frac{1}{8} \right) \lvert A \rvert = \frac{5}{8} \lvert A \rvert$'dan fazla $a$ köşesi incedir ve $C'$ içinde en az $\alpha \lvert C' \rvert$ komşusu vardır. $a$ bunlardan biri olsun. Süreç durmuştur, dolayısıyla $B_a \times C_a$'nın $U$ dışında $\frac{\alpha^2}{32} \lvert B \rvert \lvert C \rvert$'den az ikilisi vardır. Bu ikililerin sayısı $\sum_{c \in C_a} \lvert B_a \setminus U(c) \rvert$'dir. Dolayısıyla sayısı
$$ \frac{\alpha^2}{32} \cdot \frac{8}{\alpha} \lvert C \rvert = \frac{\alpha}{4} \lvert C \rvert \le \frac{\alpha}{2} \lvert C' \rvert $$
değerinden az olan $c \in C_a$ köşeleri için $\lvert B_a \setminus U(c) \rvert > \frac{\alpha}{8} \lvert B \rvert$ olur. Geriye en az $\frac{\alpha}{2} \lvert C' \rvert$ tane $c \in C'$ köşesi kalır ve bunlara $a$ için iyi deriz. $r = \lceil \frac{8}{\alpha} \rceil$ tane bağımsız rastgele $c_1, \dots, c_r \in C'$ köşesi seçin. Hiçbirinin $a$ için iyi olmama olasılığı en çok $\left( 1 - \frac{\alpha}{2} \right)^r \le e^{-4} < \frac{1}{5}$'tir. Dolayısıyla iyi bir $c_j$'si olan $a$'ların sayısının beklenen değeri en az $\frac{4}{5} \cdot \frac{5}{8} \lvert A \rvert = \frac{1}{2} \lvert A \rvert$'dır. Bu sayıya ulaşan bir seçim alın.

$A_j$, bu $a$'lardan ilk iyi köşesi $c_j$ olanların kümesi olsun. $A_1, \dots, A_r$ kümeleri ve geri kalanlar, $A$'nın en çok $r + 1$ parçalı bir bölüntüsünü oluşturur. $U(c_1), \dots, U(c_r)$ kümeleri $B$'yi en çok $2^r$ parçaya böler. Her iki sayı da en çok $2^r \le 2^L$'dir, çünkü $r \le \frac{9}{\alpha} \le L$'dir. $W = \bigcup_j A_j \times (B \setminus U(c_j))$ olsun. Bu, parçaların çarpımlarının bir birleşimidir. En az $\frac{1}{2} \lvert A \rvert \cdot \frac{1}{2} \lvert B \rvert$ ikilisi vardır ve bunların en çok $\frac{\alpha}{8} \lvert A \rvert \lvert B \rvert$ tanesi ayrıttır. $U$ için olduğu gibi, $W$ içindeki yoğunluğu $\alpha$'dan küçük olan çarpımlar bütün ikililerin en az $\frac{1}{4} - \frac{1}{8} = \frac{1}{8}$ kadarını örter. Dolayısıyla $(A, B)$ $\alpha$-parçalanmıştır.

*Madde 2.* $V_i$ ve $V_j$ bölünürse, $d = d(V_i, V_j)$, çarpımların $x_c$ yoğunluklarının $w_c \ge 0$ ve $\sum w_c = 1$ olan ağırlıklarla bir $\sum_c w_c x_c$ ortalamasıdır. $f$ fonksiyonu dışbükeydir, dolayısıyla $\sum_c w_c f(x_c) \ge f(d)$ olur ve $\Phi$ küçülmez. $d > 0$ için fark şudur:
$$ \sum_c w_c f(x_c) - f(d) = \sum_c w_c \, g(x_c) , \qquad g(x) = x \log \frac{x}{d} - x + d . $$
$g \ge 0$'dır ve $g$, $[0, d]$ üzerinde azalır. $x_c < \alpha \le \frac{d}{2}$ olan çarpımların toplam ağırlığı en az $\frac{1}{8}$'dir. Dolayısıyla fark en az şu kadardır:
$$ \frac{1}{8} \, g\left( \frac{d}{2} \right) = \frac{d (1 - \log 2)}{16} > \frac{d}{60} . $$

*Madde 3, iyi üçgenler.* Olabildiğince çok sayıda, ayrıtları ayrık üçgen alın. Bunların bütün ayrıtlarının silinmesi bütün üçgenleri yok eder, dolayısıyla $3t > \varepsilon n^2$ olur. $G_0$ çizgesinin $3t$ ayrıtı vardır. Dolayısıyla $2 \varepsilon \le p \le 1$ olur ve $G_0$'ın yoğunluklarıyla her bölüntü için şu geçerlidir:
$$ \sum_{i,j} \frac{\lvert V_i \rvert \lvert V_j \rvert}{n^2} \, d(V_i, V_j) = \frac{6t}{n^2} = p $$
$2 \alpha = \frac{p}{12}$'dir. $G_0$'ın en çok $\frac{1}{2} \cdot \frac{p}{12} n^2 = \frac{t}{4}$ ayrıtı, yoğunluğu $2 \alpha$'nın altında olan ikililerde yer alır. $\frac{pn}{24k}$'den az köşesi olan parçaların hepsinin birlikte $\frac{pn}{24}$'ten az köşesi vardır, dolayısıyla en çok $\frac{pn^2}{24} = \frac{t}{4}$ ayrıtın orada bir ucu vardır. Üçgenlerin ortak ayrıtı yoktur. Dolayısıyla bunların en az $\frac{t}{2}$ tanesi, yani iyi olanlar, her iki tür ayrıttan da kaçınır.

*Adım.* $G_0$'ın en çok $\delta n^3$ üçgeni olduğunu ve şunun geçerli olduğunu varsayalım:
$$ 6 \delta n^3 \le \frac{\alpha^3}{2048} \left( \frac{pn}{24k} \right)^3 . $$
İyi bir üçgenin köşeleri $V_i, V_j, V_l$ içinde olsun; burada eşit indislere izin verilir. Madde 1 gereğince bu parçaların üç ikilisinden biri $\alpha$-parçalanmıştır ve yoğunluğu en az $2 \alpha$'dır. Dolayısıyla $G_0$'ın en az $\frac{t}{2}$ ayrıtı böyle ikililerde yer alır. Sıralı ikililer üzerinden toplamda bu ikililer ortalama yoğunluğa en az $\frac{2}{n^2} \cdot \frac{t}{2} = \frac{p}{6}$ verir. Her $V_i$'yi, bu ikilileri parçalayan bütün bölüntülerle inceltin. Madde 2 gereğince $\Phi$ sayısı en az $\frac{1}{60} \cdot \frac{p}{6} = \frac{p}{360}$ artar. Her parça en çok $k + 1$ bölüntüyle bölünür, çünkü $(V_i, V_i)$ ikilisi iki bölüntü verebilir. Dolayısıyla yeni parça sayısı en çok $k \cdot 2^{(k+1)L}$'dir.

*Adımların sayısı.* Dışbükeylik gereğince $f(p) \le \Phi \le 0$ ve $f(p) = -p \log \frac{1}{p}$ olur. Dolayısıyla en çok $360 \log \frac{1}{p} \le 360 \log \frac{1}{2\varepsilon}$ adım vardır. Bir parçayla başlayın. $y = 3Lk$ olsun. Bir adımdan sonra yeni sayı $y' \le 3Lk \cdot 2^{(k+1)L} \le 2^{4Lk + L} \le 2^{2^y}$ olur. Dolayısıyla bir adım, $y$'nin üzerindeki ikilerden oluşan bir kulenin yüksekliğine en çok 2 ekler. İlk $y$, $3L \le 13\,824 \, \varepsilon^{-2}$'dir, çünkü $\alpha = \frac{p}{24} \ge \frac{\varepsilon}{12}$'dir. Dolayısıyla parça sayısı her zaman en çok, yüksekliği $O(\log \frac{1}{\varepsilon})$ olan bir kule olan bir $K$ sayısı kadardır. Şimdi şöyle olsun:
$$ \delta = \frac{1}{6 \cdot 2048} \left( \frac{\varepsilon}{12} \right)^3 \left( \frac{\varepsilon}{12 K} \right)^3 . $$
En çok $\delta n^3$ üçgeni olan ve $\varepsilon n^2$'den fazla silme gerektiren bir çizge, $k \le K$ olan her bölüntü için bir adıma izin verirdi ve bu olanaksızdır. $\frac{1}{\delta}$ sayısı $K$ ve $\frac{1}{\varepsilon}$ cinsinden bir polinomdur, dolayısıyla o da en çok, yüksekliği $O(\log \frac{1}{\varepsilon})$ olan bir kule kadardır.
:::
