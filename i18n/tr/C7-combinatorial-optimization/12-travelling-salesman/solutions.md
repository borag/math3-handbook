---
title: Çözümler
source: content/C7-combinatorial-optimization/12-travelling-salesman/solutions.md
source_hash: "623db4be"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:trsp-opening
1. Adımlar $5 + 4 + 4 + 8 + 4 + 6 + 5 + 6 = 42$ km'dir.
2. 2'lik sekiz yarıçap $2 \cdot 16 = 32$ km verir.
3. AB uzaklığı 5'tir, A ve B'nin diskleri ise $4 + 2 = 6$ gerektirirdi. Aynısı AH için de doğrudur.
4. Uzunluğu 41, 42 ya da 43 km'dir.
:::

::: answer chk:trsp-first
1. ABCD'nin maliyeti $3 + 3 = 6$, ACBD'nin maliyeti $5 + 3 = 8$, ABDC'nin maliyeti 6'dır. Demek ki en iyileri ABCD ve ABDC'dir.
2. Maliyetler örneğin içine yazılır. Sayıları fazla uzun olsaydı onları yazmak polinom zamandan uzun sürerdi ve Hamilton döngüleri için test polinom zamanlı olmazdı.
3. Tur A, B, C, D, E'dir. C'den D'ye adım C, B, D'nin, D'den E'ye adım D, A, E'nin yerine geçer.
4. En pahalı ayrıtı çıkarılmış en iyi tur bir kapsayan ağaçtır, dolayısıyla $90 \le \frac{9}{10} \operatorname{opt}$ ve $\operatorname{opt} \ge 100$'dür. İki kat alınmış ağaç $\operatorname{opt} \le 180$ verir.
:::

::: answer chk:trsp-christofides
1. Yalnızca yolun iki ucunun derecesi tek sayıdır. Eşleme bunların arasındaki ayrıttır ve algoritma, bu ayrıtla kapatılmış yolu döndürür.
2. Bütün yaprakların derecesi 1'dir ve merkezin derecesi $n - 1$ tek sayısıdır. Demek ki $n$ köşenin hepsi $S$'dedir ve $M$'nin $n/2$ ayrıtı vardır.
3. @lem:trsp-shortcut lemmasının iki kullanımında da: Euler devresinden tura bir kestirme daha pahalı olabilir ve $S$ üzerindeki kapalı yürüyüş en iyi turdan pahalı olabilir.
4. $150 \le (\frac32 - \frac{1}{100}) \operatorname{opt}$'tur, dolayısıyla $\operatorname{opt} \ge 150 / 1.49 > 100.6$ km'dir.
:::

::: answer chk:trsp-subtour
1. Evet. Her derece $3 \cdot \frac23 = 2$'dir. Bir tarafında bir köşe olan bir kesimin değeri 2'dir; her tarafında iki köşe olan bir kesimin dört ayrıtı vardır ve değeri $\frac83$'tür.
2. Dört köşe üzerinde üç tur vardır ve her çift bunların ikisindedir. Her tura $\frac13$ ağırlığını veren karışım her çifte $\frac23$ verir.
3. Hayır. Maliyeti $18 + 20 = 38$'dir ve yalnızca derece denklemleriyle en küçük maliyet 36'dır.
4. AC için toplam $3 + 3 = 6$'dır. DE için $1 + 2 + 1 = 4$, CD için $3 + 1 + 1 = 5$ ve FG için $2 + 3 + 1 = 6$'dır. Dördü de uzaklıklara eşittir.
:::

::: answer chk:trsp-milestone
1. Bir ayrıtı çıkarılmış bir tur bir yoldur ve bu bir kapsayan ağaçtır. Böyle beş yol vardır. Her birine $\frac15$ ağırlığını verin. Turun her ayrıtı bunların dördündedir, dolayısıyla $\frac45$ alır.
2. $U = V$ için kesim boştur ve $\frac12 x$'in oradaki değeri 0'dır. Bu bir bozulma değildir, çünkü $\lvert V \cap S \rvert = \lvert S \rvert$ çift sayıdır ve sistemde $V$ için bir eşitsizlik yoktur.
3. $z_e = \frac34 \cdot \frac23 = \frac12$'dir. Üç köşeli bir kümenin içinde üç ayrıt vardır, dolayısıyla $z(E[U]) = \frac32 \le 2$'dir.
4. $1250 \le \operatorname{opt} \le 1300$ olduğunu biliriz. Teorem, turun en çok $1.49 \cdot 1250 = 1862.5$ km'ye mal olduğunu söyler. Bu, burada hiçbir şey eklemez.
:::

::: answer chk:trsp-held-karp
1. Öbür yedi kasaba üzerindeki en ucuz ağacın ayrıtları BE, BH, DE, AB, BC, CF'dir, toplam 27 km. G'deki en ucuz iki ayrıt GD ve GF'dir. Toplam $27 + 4 + 6 = 37$'dir.
2. Hiç değişmez. Her 1-ağacın $n$ ayrıtı vardır, dolayısıyla yeni maliyeti $20 n$ büyür ve $20 n$'yi yeniden çıkarırız.
3. D'de 3 ve H'de $-3$ fiyatıyla CD ve CH ayrıtlarının maliyetleri 8 ve 6'dır. En ucuz 1-ağaç, $1 + 5 + 6 + 7 + 6 + 7 = 32$ ile EH, CF, CH, DE, GF, GD'dir. Fiyatların toplamı 0'dır, dolayısıyla sınır 32'dir. 28'den iyidir ve iki yinelemeden sonra bir en iyi turumuz vardır.
4. Evet. $n \ge 4$ olsun; bir $v \neq s$ kasabasına yüksek bir $P$ fiyatı, öbürlerinin hepsine 0 fiyatı verin. O zaman her en ucuz 1-ağaçta $v$'nin derecesi 1'dir. Demek ki bu $B$ 1-ağacı için $L(p) = c(B) - P$'dir ve bu, istediğimiz kadar negatiftir.
:::

::: answer chk:trsp-gap
1. $m_i$, $P_i$'nin ortadaki köşesi olsun. $a_1, m_1, b_1, b_3, m_3, b_3, b_2, m_2, a_2, a_3, a_1$ yürüyüşünün 10 adımı vardır.
2. $U$ bir köşe kümesi olsun. $U$'daki derecelerin toplamı çift sayıdır. Bu toplam $U$ içindeki her ayrıtı iki kez, $\delta(U)$'nun her ayrıtını bir kez sayar. Demek ki $\lvert \delta(U) \rvert$ çift sayıdır. Çizgenin bağlantılı olması bile gerekmez.
3. Yolun maliyetleri 1, 1, 1, 1'dir ve $v_0 v_4$ eşleme ayrıtı 2'ye mal olur. Toplam $6 = 3k$'dir. En iyi tur $v_0, v_2, v_4, v_3, v_1$'in 1'e mal olan beş adımı vardır.
4. $4k + 2 \ge 1.3 (3k + 3)$ koşulu $0.1 k \ge 1.9$ demektir, dolayısıyla $k \ge 19$'dur.
:::

::: answer chk:trsp-variants
1. Ağacın derecesi tek sayı olan kasabaları A, F, G, H'dir. A ve F için bu doğrudur. Yanlış olanlar G ve H'dir.
2. $s$ ve $t$ uçlarının derecesi 1, öbürlerinin hepsinin derecesi 2'dir. Demek ki $W$ boştur ve algoritma $T$ yolunu döndürür. Bu bir en iyi yoldur, çünkü bir yol bir kapsayan ağaçtır.
3. $2^6 = 64 \le 100 < 128 = 2^7$'dir, dolayısıyla en çok 6 yineleme vardır.
4. 5'ten 4'e, 4'ten 3'e, 3'ten 2'ye, 2'den 1'e ve 1'den 5'e adımlar $4 + 4 + 8 + 2 + 7 = 25$'e mal olur.
:::

::: answer chk:trsp-computing
1. $10^{16} \cdot 10^{-36} = 10^{-20}$ m'dir. Bu, bir atomdan çok daha küçüktür.
2. Bütün maliyetler tam sayıdır. Düğümün bir turu en az 5126.5'e mal olur, dolayısıyla en az 5127'ye mal olur ve elimizdeki turdan kısa değildir.
3. Bütün maliyetler negatif değildir, dolayısıyla $r = c \ge 0$ ve sınır 0'dır.
4. Evet. İspat, hiçbir turun 5127'den azına mal olmadığını söyler. Turun nasıl bulunduğu önemli değildir.
:::

## Alıştırmalar

::: solution exr:trsp-neighbor
1. F'den en yakın kasaba 5 km ile C'dir. C'den B ve D kasabaları eşit yakınlıktadır ve B önce gelir. Sonra E ve H, B'ye eşit yakınlıktadır ve E önce gelir. E'den D'ye, D'den G'ye, G'den H'ye (A'ya 15 km'ye karşı 12 km) ve H'den A'ya gideriz. F, C, B, E, D, G, H, A turu $5 + 5 + 4 + 4 + 4 + 12 + 5 + 11 = 50$ km'dir.
2. H'den sıra, $4 + 4 + 4 + 4 + 6 + 5 + 6 + 5 = 38$ km ile H, B, E, D, G, F, C, A'dır. Onu A'dan başlayarak tersten okursak en iyi üç turdan biri olan ACFGDEBH turudur.
:::

::: solution exr:trsp-walk
1. Adımlar $6 + 5 + 6 + 4 + 4 + 4 + 4 + 4 + 5 = 42$ km'dir.
2. İlk ziyaretlerin sırası A, C, F, G, D, E, B, H'dir. H'den A'ya adım H, B, A'nın yerine geçer ve 9 değil 5 km'ye mal olur. Tur 38 km'dir.
3. Kapalı yürüyüş şimdi B, A, C, F, G, D, E, B, H, B'dir. İlk ziyaretler B, A, C, F, G, D, E, H verir. Şimdi E, H, E, B, H'nin yerine geçer ve 8 değil 4 km'ye mal olur. Tur $5 + 6 + 5 + 6 + 4 + 4 + 4 + 4 = 38$ km'dir. Demek ki hangi turu elde ettiğimizi başlangıç belirler.
:::

::: solution exr:trsp-one-tree-bound
Öbür yedi kasabanın en ucuz ağacı, $4 + 4 + 5 + 5 + 5 + 6 = 29$ km ile BE, BH, AB, BC, CF, FG'dir. D'deki en ucuz iki ayrıt, 8 km ile DE ve DG'dir. Demek ki sınır 37'dir.

A'dan H'ye dereceler 1, 4, 2, 2, 2, 2, 2, 1'dir. B kasabasının iki fazla ayrıtı vardır, dolayısıyla fiyatı yükselir. A ve H kasabalarının bir ayrıtı eksiktir, dolayısıyla fiyatları düşer. (Başka en ucuz 1-ağaçlar da vardır, örneğin BE'nin yerinde EH olan.)
:::

::: solution exr:trsp-two-triangles
Grupların içindeki altı ayrıtta $x_e = 1$, öbürlerinin hepsinde 0 olsun. Her köşenin iki ayrıtı vardır ve maliyet 6'dır. Derece denklemlerinin her çözümü için bütün elemanların toplamı 6'dır ve her çift en az 1'e mal olur. Demek ki hiçbir çözüm daha ucuz değildir.

Bir tur iki grubu da ziyaret eder, dolayısıyla aralarında en az iki ayrıt kullanır. En az $4 \cdot 1 + 2 \cdot 10 = 24$'e mal olur. Bir gruptan, sonra öbüründen geçip eve dönersek maliyet tam olarak budur.

$U$ gruplardan biri olsun. O zaman $x(\delta(U)) = 0$'dır ve $x(\delta(U)) \ge 2$ eşitsizliği sağlanmaz.
:::

::: solution exr:trsp-crossing
*Madde 1.* Adları, tur $a, b, \dots, c, d, \dots, a$ biçiminde ilerleyecek gibi seçin. $ab$ ve $cd$'yi çıkarın. $b$'den $c$'ye ve $d$'den $a$'ya iki yol kalır. $ac$ ve $bd$'yi ekleyin. Bu, yeni bir tur verir: $a$'dan $c$'ye, geriye doğru $b$'ye, sonra $d$'ye ve oradan $a$'ya.

$q$, $ab$ ve $cd$ doğru parçalarının ortak bir noktası olsun. O zaman
$$ \lvert ac \rvert + \lvert bd \rvert \le \lvert aq \rvert + \lvert qc \rvert + \lvert bq \rvert + \lvert qd \rvert = \lvert ab \rvert + \lvert cd \rvert . $$
İki yanın eşit olduğunu varsayın. O zaman $q$, $ac$ ve $bd$ doğru parçaları üzerindedir de, dolayısıyla $ab$, $bd$, $dc$, $ca$ doğru parçalarının dördünün de üzerindedir.

- $q$ dört noktadan hiçbiri değilse $q$ ve $a$'dan geçen doğru $b$ ve $c$'yi içerir. $q$ ve $b$'den geçen doğru $d$'yi içerir ve bu aynı doğrudur.
- $q$ noktalardan biriyse bu nokta $a$ olsun. Dört doğru parçası bir $a, b, d, c, a$ çevrimi oluşturur, dolayısıyla öbür durumlar aynıdır. O zaman $a$, $bd$ ve $dc$ doğru parçalarının üzerindedir. Demek ki $a$ ve $d$'den geçen doğru $b$ ve $c$'yi içerir.

İki durumda da dört nokta bir doğru üzerindedir; bu, varsayıma aykırıdır. Demek ki yeni tur kesin olarak daha kısadır.

*Madde 2.* Bir en kısa turun böyle iki ayrıtı olduğunu ve bunların dört ucunun bir $L$ doğrusu üzerinde bulunduğunu varsayın. Bir doğru üzerinde buluşan iki doğru parçasından birinin bir ucu öbürünün üzerindedir. Demek ki bir $w$ kasabası bir $ab$ ayrıtının içindedir ve $a$ ya da $b$ değildir.

*Bir ayrıtın içindeki bir kasabanın iki komşusu $L$ üzerinde, farklı taraflardadır.* $y$ ve $z$, $w$'nin turdaki komşuları olsun. $w$'yi çıkarın; bu $\lvert yw \rvert + \lvert wz \rvert - \lvert yz \rvert$ tasarruf ettirir. Onu $a$ ile $b$ arasına koyun; bu hiçbir şeye mal olmaz. Tur bir en kısa turdur, dolayısıyla tasarruf 0'dır ve $w$, $yz$ doğru parçası üzerindedir. $y$, $a$, $b$ kasabalarından biriyse $L$ üzerindedir ve o zaman $z$ de $L$ üzerindedir. Hiçbiri $a$ ya da $b$ değilse ve $yz$ doğrusu $L$ değilse $yw$ ve $ab$ ayrıtları $w$'de buluşur ve ortak uçları yoktur. Dört uçlarının hepsi birden bir doğru üzerinde değildir; bu, birinci maddeye aykırıdır. Demek ki $y$ ve $z$, $L$ üzerindedir.

*Bütün kasabalar $L$ üzerindedir.* $L$ üzerindeki kasabalar onu parçalara böler. Turun en az iki ayrıtı bir parçayı örtüyorsa o parçaya *çift katlı* deriz. $w$'nin iki yanındaki parçalar çift katlıdır, çünkü $ab$ ayrıtı ikisini de örter, $yw$ ve $wz$ ayrıtları ise birer tanesini örter. Parçalar çift katlı olduğu sürece $w$'den sağa gidin. Çift katlı bir parçanın sağ ucundaki bir $u$ kasabasına bakın.

- $u$ bir ayrıtın içindeyse kendi ayrıtlarından biri $L$ üzerinde sağa gider ve onu içine alan ayrıt sonraki parçayı da örter. Demek ki sonraki parça çift katlıdır.
- $u$ hiçbir ayrıtın içinde değilse soldaki parçayı örten iki ayrıt $u$'da biter. Demek ki bunlar $u$'nun iki ayrıtıdır ve sonraki parçayı hiçbir ayrıt örtmez.

Doğru üzerinde sonlu sayıda kasaba vardır, dolayısıyla ikinci türden bir $u$ kasabasına varırız. Aynı biçimde solda ikinci türden bir $u'$ kasabası buluruz. $L$'nin kesin olarak $u'$ ile $u$ arasındaki bütün kasabaları bir ayrıtın içindedir. $u$'dan başlayın ve turu onun iki ayrıtının her biri boyunca izleyin. İkisi de sola gider. $u'$ ile $u$ arasındaki her kasabada tur sola doğru sürer, çünkü iki komşu farklı taraflardadır. Hiçbir ayrıt $u'$'nün üzerinden atlamaz. Demek ki iki gidiş de $u'$'de biter ve tur kapanır. Yalnızca $L$'nin kasabalarını içerir, ama bütün kasabalar bir doğru üzerinde değildir. Bu bir çelişkidir.

*Madde 3.* Kasabalar bir doğru üzerinde 0, 1, 2, 3 olsun. 0, 1, 3, 2 turunun uzunluğu $1 + 2 + 1 + 2 = 6$'dır. Bir en kısa turdur, çünkü her tur 0'dan 3'e gider ve döner. 1'den 3'e ve 0'dan 2'ye doğru parçaları örtüşür.
:::

::: solution exr:trsp-double-tight
Bütün maliyetler 1 ya da 2'dir, dolayısıyla üçgen eşitsizliği geçerlidir. Her kapsayan ağacın $n - 1$ ayrıtı vardır ve en az $n - 1$'e mal olur. Merkezin yıldızının maliyeti budur, dolayısıyla o bir en ucuz kapsayan ağaçtır.

İki kat alınmış yıldızın çevresindeki yürüyüş, $m = n - 1$ dış kasabayı istediğimiz bir sırayla, her birinden önce merkeze uğrayarak ziyaret eder. İki dış kasaba arasındaki bütün adımlar kestirme olur. Birbirini izleyen iki kasabanın çember üzerinde hiçbir zaman komşu olmadığı bir sıra seçeriz: önce $1, 3, 5, \dots$ tek sayıları, sonra $2, 4, \dots$ çift sayıları. Her parçanın içinde sayılar 2 fark eder ve $m \ge 5$'tir, dolayısıyla bunlar komşu değildir. Son tek sayı $m$ ya da $m - 1$'dir ve en az 5'tir. Onu 2 izler ve 2'nin komşuları 1 ve 3'tür. Demek ki $m - 1$ kestirmenin hepsi 2'ye mal olur. İlk ve son adımla birlikte tur $2(m - 1) + 2 = 2n - 2$'ye mal olur.

$0, 1, 2, \dots, n - 1$ turunun 1'e mal olan $n$ adımı vardır ve hiçbir tur daha ucuz değildir. Demek ki $\operatorname{opt} = n$'dir. Oran $2 - \frac2n$'dir, tam olarak @thm:trsp-double-tree teoreminin sınırı.
:::

::: solution exr:trsp-upper-bound
$e = uv$ ve $U = \{u, v\}$ olsun. $n \ge 3$ olduğundan $U \neq V$'dir. $u$ ve $v$'nin derece denklemlerini toplayın. $e$ ayrıtı iki kez, $\delta(U)$'nun her ayrıtı bir kez sayılır:
$$ 4 = 2 x_e + x(\delta(U)) \ge 2 x_e + 2 . $$
Demek ki $x_e \le 1$'dir.

Şimdi $n = 5$ olsun. $\lvert U \rvert = 1$ ve $\lvert U \rvert = 4$ için eşitsizlik bir köşenin derece denklemidir. $\lvert U \rvert = 2$ için aynı satır, $x_e \le 1$'in $x(\delta(U)) = 4 - 2 x_e \ge 2$ verdiğini gösterir. $\lvert U \rvert = 3$ için tümleyenin iki köşesi vardır ve kesimi aynıdır. Demek ki bütün kesim eşitsizlikleri çıkar.
:::

::: solution exr:trsp-half-matching
*Madde 1.* Bu, $S$'nin nereden geldiğini hiç kullanmayan, @thm:trsp-milestone teoreminin ispatındaki 2 numaralı adımdır. $S = \emptyset$ için gösterilecek bir şey yoktur. $x$, gevşetmenin bir en iyi çözümü olsun. $\lvert U \cap S \rvert$ tek sayıysa, $\lvert S \rvert$ çift sayı olduğundan $\emptyset \neq U \subsetneq V$'dir. Demek ki $\frac12 x(\delta(U)) \ge 1$'dir. @thm:mpol-t-join gereğince $c(J) \le \frac12 cx$ olan bir $J$ $S$-bağı vardır. $J$, $S$'nin köşelerini çiftler hâlinde birleştiren, ortak ayrıtı olmayan $\lvert S \rvert / 2$ yol içerir (@lem:wmat-join-paths). Üçgen eşitsizliği gereğince uç çiftleri, $S$ üzerinde maliyeti en çok $c(J)$ olan bir mükemmel eşleme oluşturur.

*Madde 2.* Bütün maliyetler 1 ve $S = V$ olsun. O zaman $c(M) = \frac n2$ ve $\operatorname{opt} = n$'dir.

*Madde 3.* Köşeler 1, 2, 3, 4 ve $S = \{1, 2\}$ olsun. 12 çifti 100'e, öbür beş çift 1'e mal olur. 1, 3, 2, 4 turu 4'e mal olur, dolayısıyla $\operatorname{sub} \le 4$'tür. Ama $c(M) = 100$'dür.
:::

::: solution exr:trsp-prices
*Madde 1.* Bir $C$ turunun her köşede iki ayrıtı vardır, dolayısıyla $c^p(C) = c(C) + 2 \sum_v p_v$'dir. Bütün turlar aynı sayı kadar büyür ve en iyileri aynı kalır.

*Madde 2.* $K$, en büyük $\lvert c(uv) \rvert$ olsun ve bütün $v$'ler için $p_v = \frac32 K$ olsun. O zaman $c^p(uv) = c(uv) + 3K \ge 0$'dır. $c^p$ için üçgen eşitsizliği $c(uw) + 3K \le c(uv) + c(vw) + 6K$ der. Bu doğrudur, çünkü $c(uw) - c(uv) - c(vw) \le 3K$'dir.

*Madde 3.* Yeni optimum $\operatorname{opt} + 3Kn$'dir. $c^p$ için oranı $\frac32$ olan bir algoritma şunu sağlayan bir tur verir:
$$ c(C) \le \tfrac32 (\operatorname{opt} + 3Kn) - 3Kn = \tfrac32 \operatorname{opt} + \tfrac32 Kn . $$
Son terim $\operatorname{opt}$'tan çok daha büyük olabilir. Demek ki yeni maliyetler için bir oran, eskileri için bir oran değildir. En iyi turlar aynıdır, ama oranlar aynı değildir.
:::

::: solution exr:trsp-five
@exr:trsp-upper-bound gereğince $n = 5$ için alt tur politopunu derece denklemleri ve $0 \le x_e \le 1$ verir. $x$ bir köşe olsun ve $F$, $0 < x_e < 1$ olan ayrıtların çizgesi olsun.

*F'nin döngülerinin hepsinin köşe sayısı tek sayıdır.* Bir köşedeki toplam 2'dir, dolayısıyla hiçbir köşenin $F$'de tam olarak bir ayrıtı yoktur. $K$, $F$'nin en az bir ayrıtı olan bir bağlantılı bileşeni olsun. Bütün dereceleri en az 2'dir, dolayısıyla ayrıtları en az köşeleri kadardır. Ayrıtlarının köşelerinden çok olduğunu varsayın. O zaman $K$'nin $v$ köşeleri için $z(\delta(v)) = 0$ doğrusal denklemlerinin, $K$'nin ayrıtları üzerinde bir $z \neq 0$ çözümü vardır. Küçük bir $t > 0$ için hem $x + tz$ hem $x - tz$ politoptadır ve $x$ köşe değildir. Demek ki sayılar eşittir, bütün dereceler 2'dir ve $K$ bir döngüdür. Döngünün köşe sayısı çift sayıysa onun boyunca $z = 1, -1, 1, -1, \dots$ alın; aynı çelişki çıkar. Demek ki her bileşen, köşe sayısı tek olan bir döngüdür.

*Böyle bir döngü yoktur.* Ayrık iki döngü en az altı köşe gerektirir. Bu yüzden $F$'nin $q = 3$ ya da $q = 5$ köşeli tam olarak bir döngüsü olduğunu varsayın. Döngünün bir köşesinde iki kesrin toplamı, kesin olarak 0 ile 2 arasında bir tam sayıdır, dolayısıyla toplam 1'dir. Bu köşede $x_e = 1$ olan tam olarak bir ayrıt daha vardır. Öbür $5 - q$ köşenin her birinde tam olarak iki ayrıt için $x_e = 1$'dir. Demek ki $x_e = 1$ olan ayrıtların çizgesinde derecelerin toplamı $q + 2 (5 - q) = 10 - q$'dur. Bu tek sayıdır ve bu olanaksızdır.

Demek ki $x$ tam sayılıdır ve Kısım 12.4 gereğince bir turdur. Politop sınırlıdır ve boş değildir, dolayısıyla en küçük değer $\operatorname{sub}$'a bir köşede ulaşılır. Bu köşe bir turdur ve $\operatorname{sub} = \operatorname{opt}$'tur.
:::

::: solution exr:trsp-bottleneck
*Madde 1.* ABCFGDEH turunun adımları 5, 5, 5, 6, 4, 4, 4, 5'tir ve en uzunu 6'dır. Bütün adımları 6'nın altında olan bir tur olanaksızdır, çünkü F'nin 6'dan az uzaklıkta yalnızca bir kasabası, C, vardır.

*Madde 2.* $G$, $n \ge 3$ köşeli bir çizge olsun. Bir çifte, $G$'nin bir ayrıtıysa 1, değilse 2 maliyetini verin. Bu metriktir. $G$'nin bir Hamilton döngüsü varsa en iyi değer 1'dir ve oranı 2'nin altında olan bir algoritma, en pahalı ayrıtı 2'den azına mal olan bir tur döndürür. Demek ki bütün ayrıtları $G$'dedir. $G$'nin hiçbir Hamilton döngüsü yoksa böyle bir tur yoktur. Demek ki algoritma NP-tam bir probleme karar verirdi.

*Madde 3.* $T$'nin köşe sayısı üzerinde tümevarım kullanırız. $uv$ ayrıtını çıkarın. Ağaç, $u$'yu içeren $T_u$'ya ve $v$'yi içeren $T_v$'ye ayrılır. $T_u$'nun yalnızca $u$ köşesi varsa $u' = u$ olsun. Aksi hâlde $u'$, $T_u$'da $u$'nun bir komşusu olsun. Tümevarım varsayımı gereğince, $u$'dan $u'$'ye $T_u$'nun bütün köşelerinden geçen ve adımları en çok üç ayrıttan geçen bir yol vardır. Aynı biçimde $T_v$'de bir $v'$ ve $v'$'den $v$'ye bir yol elde ederiz. $u'$'den $v'$'ye adım en çok $u'u$, $uv$, $vv'$ üç ayrıtından geçer. Bunlar birlikte, istediğimiz yoldur.

Algoritma için $b$ en iyi değer olsun. Maliyeti en çok $b$ olan çiftler bir tur içerir, dolayısıyla bağlantılı bir çizge oluştururlar. Kruskal algoritması onlara öbürlerinin hepsinden önce bakar ve dolayısıyla bulduğu en ucuz kapsayan ağaç $T$'nin yalnızca maliyeti en çok $b$ olan ayrıtları vardır (@thm:kruskal-correct). $T$'nin herhangi bir $uv$ ayrıtı için bu maddenin yolunu alın ve onu $uv$ ile kapatın. $n \ge 3$ için bu bir turdur. Her adım $T$'nin en çok üç ayrıtından geçer, dolayısıyla üçgen eşitsizliği gereğince en çok $3b$'ye mal olur. Kuruluş polinom zaman gerektirir.
:::

::: solution exr:trsp-insertion
$V_k$, kuralın aldığı ilk $k$ kasabanın kümesi olsun. Sonraki $w$ kasabası, $V_k$'ye uzaklığı en küçük olan bir kasabadır. $s \in V_k$, uzaklığı bu $c(sw)$ olan bir kasaba olsun. O zaman $sw$, $V_k$'nin kesiminin bir en ucuz ayrıtıdır. Bu, tam olarak Prim algoritmasının (@alg:prim) bir adımıdır. Demek ki $n - 1$ tane $sw$ ayrıtı bir en ucuz kapsayan ağaç oluşturur ve toplamları $c(T)$'dir.

Şimdi turun bu adımda en çok $2 c(sw)$ kadar büyüdüğünü gösteriyoruz. $k = 1$ için yeni tur $s$'den $w$'ye gider ve döner ve $2 c(sw)$'ye mal olur. $k \ge 2$ için $t$, turda $s$'den sonraki kasaba olsun. $w$, $s$ ile $t$ arasına konursa büyüme şudur:
$$ c(sw) + c(wt) - c(st) \ \le \ c(sw) + c(ws) + c(st) - c(st) = 2 c(sw) . $$
Kural en iyi yeri alır, dolayısıyla daha kötü değildir. Bütün adımlar üzerinden toplam en çok $2 c(T) \le 2 \operatorname{opt}$'tur.
:::

::: solution exr:trsp-comb
*Madde 1.* $C$ bir tur olsun. $H$ ve $T_i$ kümeleri boş değildir ve $V$'ye eşit değildir, dolayısıyla $C$ kesimlerin her birini çift sayıda ve en az iki kez geçer. $a$, kesimi tam olarak iki kez geçilen dişlerin sayısı olsun. Dişlerin öbür $s - a$ kesimi en az dört kez geçilir.

$T_i$ birinci türden bir diş olsun. O zaman $C$'nin $T_i$ içindeki ayrıtları, $T_i$'nin bütün köşelerinden geçen bir yol oluşturur. Bu köşelerin bazıları $H$'dedir, bazıları değildir. Demek ki yolun, $T_i$ içinde $\delta(H)$'yi geçen bir ayrıtı vardır. Dişler ayrıktır, dolayısıyla bu ayrıtlar farklıdır ve $C$, $\delta(H)$'yi en az $a$ kez geçer. Sol yan en az şudur:
$$ a + 2a + 4 (s - a) = 4s - a \ge 3s . $$
Sol yan çift sayıların bir toplamıdır, dolayısıyla çift sayıdır. Ama $3s$ tek sayıdır. Demek ki sol yan en az $3s + 1$'dir.

*Madde 2.* $H = \{a_1, a_2, a_3\}$ bir üçgen olsun. $i = 1, 2, 3$ için $T_i$, $a_i$'yi ve $P_i$ yolundaki sonraki köşeyi içersin. $k = 1$ için bu sonraki köşe $b_i$'dir. Dişler ayrıktır ve her birinin $H$ içinde bir, dışında bir köşesi vardır. $x(\delta(H)) = 3$'tür, çünkü üç yolun ilk ayrıtlarının değeri 1'dir. Her dişin içinde değeri 1 olan bir ayrıt vardır, dolayısıyla $x(\delta(T_i)) = 2 + 2 - 2 = 2$'dir. Toplam $3 + 6 = 9$'dur, eşitsizlik ise $3 \cdot 3 + 1 = 10$ ister. Demek ki eşitsizlik $x$'i kesip atar. Bütün tarak eşitsizlikleriyle birlikte gevşetme, alt tur eleme gevşetmesinden güçlüdür.
:::

::: solution exr:trsp-one-end
*Madde 1.* Bir en ucuz $T$ kapsayan ağacı bulun. $S$, derecesi tek sayı olan köşelerinin kümesi ve $S'$, $S$ ile $\{s\}$'nin simetrik farkı olsun. O zaman $\lvert S' \rvert$ tek sayıdır. $S'$'nün tam olarak bir $t$ köşesini dışarıda bırakan ve öbürlerinin hepsini çiftler hâlinde birleştiren bir en ucuz $M$ eşlemesi bulun. Bunun için her $t \in S'$'yü deneyin ve en iyi sonucu alın.

$T$ ile $M$ birlikte alındığında derecesi tek sayı olan köşeler, $S$ ile $S' \setminus \{t\}$'nin simetrik farkıdır. $t \neq s$ ise bunlar $s$ ve $t$'dir ve @thm:euler-trail gereğince $s$'den $t$'ye bir Euler patikası vardır. $t = s$ ise bütün dereceler çift sayıdır ve $s$'den bir Euler devresi vardır. İki durumda da ilk ziyaretler, $s$'den bütün köşelerden geçen bir yol oluşturur. Kestirmeler gereğince bu yol en çok $c(T) + c(M)$'ye mal olur.

$P$, $s$'den bütün köşelerden geçen, maliyeti $\operatorname{opt}$ olan bir en iyi yol olsun. Bir kapsayan ağaçtır, dolayısıyla $c(T) \le \operatorname{opt}$'tur. $w_1, w_2, \dots, w_{2q+1}$, $S'$'nün köşelerinin $P$ üzerindeki sırasıyla listesi olsun. Bu liste boyunca yürüyüş, kestirmeler gereğince en çok $c(P)$'ye mal olur. $w_1 w_2, w_3 w_4, \dots, w_{2q-1} w_{2q}$ ayrıtları $w_{2q+1}$'i, öbür $w_2 w_3, \dots, w_{2q} w_{2q+1}$ ayrıtları $w_1$'i dışarıda bırakır. Bu iki eşlemeden biri en çok $\frac12 \operatorname{opt}$'a mal olur. Demek ki $c(M) \le \frac12 \operatorname{opt}$'tur ve yol en çok $\frac32 \operatorname{opt}$'a mal olur.

*Madde 2.* Birinci maddeyi her $s$ köşesi için kullanın ve en iyi yolu saklayın. Uçları verilmemiş bir en iyi yol bir $s$ köşesinde başlar. Bu $s$ için maliyeti birinci maddenin de optimumudur.
:::

::: solution exr:trsp-assignment
*Madde 1.* Bir en ucuz örtü alın. $2q \ge 4$ köşeli bir döngüsü olduğunu varsayın. $2q$ adımı, dönüşümlü olarak bu köşelerin iki mükemmel eşlemesine ayrılır. Ucuz olanını alın ve $q$ çiftinin her birinde gidip dönün. İki köşeli bu $q$ döngü en çok eski döngü kadara mal olur. Bunu, köşe sayısı çift ve en az dört olan bütün döngüler için yapın.

*Madde 2.* $m$, $cx$'in minimumu olsun. Bir örtü için $x_{uv}$, $u$ ile $v$ arasındaki, iki yöndeki adımlarının sayısının yarısı olsun. Her köşeye giren bir adım ve ondan çıkan bir adım vardır, dolayısıyla $x(\delta(v)) = 1$'dir ve örtü $2 cx \ge 2m$'ye mal olur.

Öbür yön için $x$ bir en iyi çözüm olsun. Elemanları $a_{uv} = a_{vu} = x_{uv}$ ve $a_{vv} = 0$ olan matrisin her satırdaki ve her sütundaki toplamı 1'dir. @thm:mpol-birkhoff gereğince bu matris permütasyon matrislerinin bir karışımıdır. Hepsinin köşegeninde sıfırlar vardır, dolayısıyla her biri bir döngü örtüsüdür. Bu örtülerin ortalama maliyeti $\sum_{u, v} c(uv) a_{uv} = 2 cx = 2m$'dir. Demek ki en az bir örtü en çok $2m$'ye mal olur.

*Madde 3.* Kısım 12.1'deki disklerin yarıçaplarını alın: A ve F için $r = 3$, öbür kasabalar için $r = 2$. Her çift için $r_u + r_v \le c(uv)$'dir. Demek ki ikinci maddedeki her $x$ için
$$ cx \ge \sum_{uv} (r_u + r_v) x_{uv} = \sum_v r_v \, x(\delta(v)) = \sum_v r_v = 18 . $$
Demek ki her örtü en az 36'ya mal olur. AH, BE, CF, DG dört çiftinin, gidiş ve dönüş olarak, maliyeti budur.

*Madde 4.* Her grupta maliyeti 1, gruplar arasında maliyeti 10 olan @exr:trsp-two-triangles alıştırmasının altı köşesini alın. Üç köşeli iki yönlü döngü 6'ya mal olur. Maliyeti 6 olan bir örtü yalnızca grupların içindeki adımları kullanır. Üç köşenin, içinde iki köşeli bir döngü olan bir örtüsü yoktur, çünkü üçüncü köşe açıkta kalırdı. Demek ki her en ucuz örtünün üç köşeli iki döngüsü vardır.
:::

::: solution exr:trsp-cubic
*Madde 1.* Her köşenin toplamı $3 \cdot \frac13 = 1$'dir. $n$ çift sayıdır, çünkü $3n$ ayrıt sayısının iki katıdır. $U$, köşe sayısı tek olan bir küme olsun. O zaman $U \neq V$ ve $U \ne \emptyset$'dir. $U$'daki derecelerin toplamı $3 \lvert U \rvert$ tek sayısıdır ve $\lvert \delta(U) \rvert$ artı bir çift sayıdır. Demek ki $\lvert \delta(U) \rvert$ tek sayıdır. Hiç köprü olmadığından 1 değildir, dolayısıyla en az 3'tür ve $x(\delta(U)) \ge 1$'dir. @thm:mpol-edmonds gereğince $x$ vektörü mükemmel eşlemelerin geliş vektörlerinin bir karışımıdır. Her eşlemeyi, ağırlığına eşit olasılıkla alın. O zaman her $e$ ayrıtı $x_e = \frac13$ olasılıkla $M$'dedir.

*Madde 2.* Bir çizgenin derinlik öncelikli aramasında, ağacın dışındaki her ayrıt bir köşeyi bir atasıyla birleştirir (@prop:conn-dfs-ancestor). $w$, $r$ kökünün bir çocuğu olsun. $w$'nin alt ağacından çıkan bütün ayrıtlar $w$'nin atalarına, dolayısıyla $r$'ye gider. Hiç köprü olmadığından bunlar en az iki tanedir. Kökün yalnızca üç ayrıtı vardır, dolayısıyla yalnızca bir çocuğu vardır. Öbür iki ayrıtı geri ayrıttır.

$u \neq r$ bir geri ayrıtın üst ucu olsun. Alt uç $u$'nun altındadır, dolayısıyla $u$'nun bir çocuğu vardır. $u$'nun bir ayrıtı ebeveynine gider. Demek ki öbür ikisi, bir çocuğa giden bir ayrıt ve bir geri ayrıttır. Bu, iki iddiayı da ispatlar.

*Madde 3.* Çizgenin $\frac32 n$, ağacın $n - 1$ ayrıtı vardır. Demek ki $\frac n2 + 1$ geri ayrıt vardır. Kök bunların ikisinin, öbür her köşe ise en çok birinin üst ucudur. Demek ki $\frac n2$ farklı $u$ üst ucu vardır. $e_u$ ayrıtları farklı ağaç ayrıtlarıdır. Toplam $\lvert R \rvert = \frac n2 + 1 + \frac n2 = n + 1$'dir.

*Madde 4.* Her köşenin $M$'den tam olarak bir ayrıtı vardır. Bu ayrıt ya çıkarılır ya da iki kat alınır. Demek ki derece 2 ya da 4 olur.

Bir $v$ köşesi için $T_v$, $v$'nin ve altındaki bütün köşelerin kümesi olsun. $T_v$ içinde kalan ayrıtların $T_v$'yi bağladığını, yapraklardan yukarı doğru tümevarımla gösteriyoruz. Bir yaprak için bu açıktır. $w$, $v$'nin bir çocuğu olsun. Tümevarım varsayımı gereğince $T_w$ bağlantılıdır. $vw$ ayrıtı hâlâ oradaysa $v$'yi $T_w$ ile bağlar. $vw$ çıkarıldıysa $M \cap R$'dedir, dolayısıyla $e_v$ ayrıtıdır ve $v$, bir $f$ geri ayrıtının üst ucudur. $v$ köşesinin $M$'den yalnızca bu bir ayrıtı vardır, dolayısıyla $f$, $M$'de değildir ve hâlâ oradadır. $f$'nin alt ucu $v$'nin altındadır ve $w$, $v$'nin tek çocuğudur. Demek ki $f$, $v$'yi $T_w$ ile bağlar. $v = r$ için sonuç, bütün köşeler için iddiadır.

*Madde 5.* Değişikliklerden sonra ayrıtların sayısı $\frac32 n - \lvert M \cap R \rvert + \lvert M \setminus R \rvert$'dir. Her ayrıt $\frac13$ olasılıkla $M$'dedir. Demek ki beklenen sayı şudur:
$$ \frac32 n - \frac13 (n + 1) + \frac13 \Bigl( \frac32 n - n - 1 \Bigr) = \frac43 n - \frac23 . $$
En az bir $M$ eşlemesi için sayı en çok budur. Dördüncü madde gereğince çoklu çizgenin bir Euler devresi vardır ve bu, bütün köşelerden geçen bir kapalı yürüyüştür. Her adım 1'e mal olur. Kestirmelerle (@lem:trsp-shortcut) maliyeti en çok $\frac43 n - \frac23$ olan bir tur elde ederiz. $M$'yi bulmak için $R$'deki ayrıtlara $-1$, öbürlerine 1 maliyetini verin. Bu maliyetler için bir en ucuz mükemmel eşleme en az ortalama kadar iyidir.
:::

::: solution exr:trsp-random
`examples/C7/tour` paketini 1 tohumuyla kullanın. Sayılar paketin testindedir.

| Sayı | Değer |
| --- | --- |
| en ucuz kapsayan ağaç | 5315 |
| 1-ağaçlarla tırmanış, 150 yineleme | 6167.92 |
| alt tur eleme gevşetmesi | 6168.5 |
| ikişer çift değiştirildikten sonraki tur | 6317 |
| @alg:trsp-christofides turu | 6683 |

Üç sınır, teorinin istediği sırayla gelir: bir ayrıtı eksik bir tur bir kapsayan ağaçtır ve tırmanış hiçbir zaman gevşetmenin üstünde değildir. Tırmanış gevşetmenin 1'den az altında kalır.

Maliyetler tam sayıdır. Demek ki her tur en az 6169'a mal olur ve en iyisi 6169 ile 6317 arasında bir maliyete sahiptir. İyi olan tur en çok $6317 / 6169 - 1 < \%2.5$ fazla uzundur. İlki en çok $\%8.4$ fazla uzundur ve bu, $\%50$'den uzaktır. Bunu en iyi tur olmadan biliyoruz.
:::

::: solution exr:trsp-lean-shortcut
Tümevarım alt listenin kuralını izler: bir öğe ya dışarıda bırakılır ya da tutulur. $a$'nın ardındaki $b$ öğesini dışarıda bırakmak için $b$'de üçgen eşitsizliğine ihtiyacımız vardır. Bu yüzden iki iddiayı birlikte ispatlarız; biri listeler için, biri önünde bir $a$ noktası olan listeler için.

```lean
import Mathlib

variable {X : Type*} [PseudoMetricSpace X]

/-- The length of the walk along a list of points. -/
def walkLength : List X → ℝ
  | a :: b :: l => dist a b + walkLength (b :: l)
  | _ => 0

theorem walkLength_le_cons (a : X) (l : List X) :
    walkLength l ≤ walkLength (a :: l) := by
  cases l with
  | nil => simp [walkLength]
  | cons b l => simp [walkLength]

theorem walkLength_detour (a b : X) (l : List X) :
    walkLength (a :: l) ≤ dist a b + walkLength (b :: l) := by
  cases l with
  | nil => simp [walkLength]
  | cons c l =>
    have h := dist_triangle a b c
    simp only [walkLength]
    linarith

theorem walkLength_sublist {k l : List X} (h : k.Sublist l) :
    walkLength k ≤ walkLength l ∧
      ∀ a, walkLength (a :: k) ≤ walkLength (a :: l) := by
  induction h with
  | slnil => simp
  | @cons k l b _ ih =>
    refine ⟨ih.1.trans (walkLength_le_cons b l), fun a => ?_⟩
    calc walkLength (a :: k)
        ≤ dist a b + walkLength (b :: k) := walkLength_detour a b k
      _ ≤ dist a b + walkLength (b :: l) := by gcongr; exact ih.2 b
      _ = walkLength (a :: b :: l) := rfl
  | @cons_cons k l b _ ih =>
    refine ⟨ih.2 b, fun a => ?_⟩
    simpa [walkLength] using ih.2 b

theorem closedWalk_shortcut (a : X) {k l : List X} (h : k.Sublist l) :
    walkLength (a :: (k ++ [a])) ≤ walkLength (a :: (l ++ [a])) :=
  (walkLength_sublist (h.append (List.Sublist.refl [a]))).2 a
```

Son ifade için kapalı yürüyüş $a$'da başlar, listenin noktalarını ziyaret eder ve $a$'da biter. Orta parçanın bir alt listesi, bütün yürüyüşün bir alt listesini verir.
:::
