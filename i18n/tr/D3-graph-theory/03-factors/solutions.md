---
title: Çözümler
source: content/D3-graph-theory/03-factors/solutions.md
source_hash: "0954ce0c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:fctr-factors
1. Tur 2: $5\,2$, $1\,3$ ve $0\,4$ ayrıtları.
2. Her ayrıtın bir ucu $X$'te, bir ucu $Y$'dedir. Bu yüzden $k \lvert X \rvert = m = k \lvert Y \rvert$ olur ve $k \ge 1$ olduğundan $\lvert X \rvert = \lvert Y \rvert$ bulunur.
3. Bir 1-faktör için $n$ çift olmalıdır. O zaman $1 \le r \le n - 1$ koşulunu sağlayan her $r$ işe yarar: $K_n$'nin bir 1-faktörizasyonundaki $r$ faktörün birleşimi $r$-düzenlidir ve bir 1-faktör içerir.
:::

::: answer chk:fctr-petersen
1. $\lvert F \rvert \le r - 1$ sınırı $rq - 2 \lvert F \rvert \ge rq - 2(r - 1)$ verir. Ayrıt bağlantılılığı tek sayıda köşesi olan her $K$ bileşeni için $\lvert [K, \overline{K}] \rvert \ge r - 1$ verir.
2. Yalnızca $z'$ köşesiyle. @prop:fctr-bridge-no-matching gereğince her mükemmel eşleme köprüyü içerir.
3. Örneğin $\{0\,1, 2\,3, 4\,9, 5\,7, 6\,8\}$.
:::

::: answer chk:fctr-two-factors
1. $0 \to 1 \to 2 \to 3 \to 4 \to 5 \to 0$ yayları, $H$'nin $\{0^+ 1^-, 1^+ 2^-, \dots, 5^+ 0^-\}$ mükemmel eşlemesini verir. Bunun 2-faktörü $0\,1\,2\,3\,4\,5$ altıgenidir.
2. Her döngünün Euler devresi döngüyü dolaşır. O zaman her $u^+$ ve her $u^-$ köşesinin $H$'de tek bir ayrıtı olur, yani $H$'nin kendisi bir mükemmel eşlemedir. İspat $G$'yi döndürür.
3. $C_1 = 6, 1, 2, 0, 3, 5, 4, 6$. Bu, @fig:fctr-walecki içindeki ortadaki döngüdür ve $1\,2$, $2\,0$, $0\,3$, $3\,5$ ve $5\,4$ kirişlerini içerir.
:::

::: answer chk:fctr-claw-free
1. $K_{2,3}$ pençesiz değildir: iki köşeli parçadaki bir köşenin üç komşusu vardır ve bunlar birbirine komşu değildir. Sekizyüzlü pençesizdir: bir köşenin dört komşusu bir 4-döngü oluşturur ve bir 4-döngünün herhangi üç köşesi arasında komşu iki köşe bulunur.
2. Yeni bileşende $s$'den gelen $1$ köşe, tek sayıda köşesi olan $a$ bileşenin her birinden tek sayıda köşe ve öbür bileşenlerden çift sayıda köşe vardır. Bu yüzden köşe sayısının paritesi $1 + a$'nın paritesiyle aynıdır.
3. Petersen çizgesinde üçgen yoktur, bu yüzden bir köşenin üç komşusu ikişer ikişer komşu değildir ve köşeyle birlikte bir pençe oluşturur. @fig:fctr-every-edge içindeki resim bir mükemmel eşleme gösteriyor.
:::

::: answer chk:fctr-f-factor
1. $4m - n = 60 - 10 = 50$: her köşe üç dış ve iki iç köşe verir.
2. İç köşe yoktur. $G_f$, $G$'nin her ayrıtı için bir tane olmak üzere $m$ ayrık ayrıttan oluşur ve kendi mükemmel eşlemesidir. $f$-faktör $G$'nin kendisidir.
3. Hayır. Toplam 14 çifttir ama $k = 2$ için koşul $8 \le 2 + 2 + 1 + 1 = 6$ olur.
:::

## Alıştırmalar

::: solution exr:fctr-small
1. $K_4$ için: $\{01, 23\}$, $\{02, 13\}$, $\{03, 12\}$. Parçaları $a_0, a_1, a_2$ ve $b_0, b_1, b_2$ olan $K_{3,3}$ için: indisler 3 modülünde alınarak $t = 0, 1, 2$ için $F_t = \{a_i b_{i+t}\}$ faktörleri.
2. Bir 2-faktör, 5 köşenin hepsinden geçen ve uzunlukları en az 3 olan döngülerin bir kümesidir ve $5$, böyle iki uzunluğun toplamı değildir. Demek ki 2-faktör tek bir 5-döngüdür. Walecki yapısı $k = 2$ ile $4\,0\,1\,3\,2$ ve $4\,1\,2\,0\,3$ döngülerini verir.
3. $K_4$'ün mükemmel eşlemeleri 1. maddedeki üç eşlemedir. $012$ üçgeni $01$, $02$ ve $12$ ayrıtlarını, yani her eşlemeden bir ayrıt içerir.
:::

::: solution exr:fctr-figures
1. `Walecki(3)`, resimdeki üç döngüyü döndürür: $6\,0\,1\,5\,2\,4\,3$, $\ 6\,1\,2\,0\,3\,5\,4$ ve $6\,2\,3\,1\,4\,0\,5$.
2. Sonuç, programların bulduğu Euler devresine ve eşlemeye bağlıdır, bu yüzden resimdekinden farklı olabilir. Her durumda program, 12 ayrıtı bölüntüleyen iki 2-düzenli faktör döndürür.
3. $f(v) = 1$ ile sonuç 5 ayrıtlı bir mükemmel eşlemedir. $f(v) = 2$ ile 10 ayrıtlı bir 2-faktördür. Petersen çizgesinin Hamilton döngüsü yoktur, bu yüzden 2-faktör iki 5-döngüdür.
:::

::: solution exr:fctr-claw-check
$C_n$ döngüsü, $K_n$ tam çizgesi ve $K_{2,2} = C_4$ pençesizdir: bir döngüde her köşenin yalnızca iki komşusu vardır ve $K_n$'de bütün komşular birbirine komşudur. $Q_3$ küpü pençesiz değildir: iki parçalıdır, bu yüzden bir köşenin üç komşusu ikişer ikişer komşu değildir. $K_4$'ün ayrıt çizgesi sekizyüzlüdür ve her ayrıt çizgesi gibi pençesizdir.
:::

::: solution exr:fctr-count-k6
Her 1-faktörizasyonda $01$'i içeren tek bir faktör vardır. Bu faktör, $01$ ile $K_4$'ün $\{2, 3, 4, 5\}$ üzerindeki bir mükemmel eşlemesinden oluşur, yani üç seçenek vardır. Simetriden dolayı $\{01, 23, 45\}$ faktörünü alın. Geri kalan, karşılıklı çiftleri $\{0, 1\}$, $\{2, 3\}$ ve $\{4, 5\}$ olan sekizyüzlüdür.

Sekizyüzlünün $02$'den geçen faktörü $\{02, 14, 35\}$ ya da $\{02, 15, 34\}$'tür. 4 ile 5'in yer değiştirmesi birini öbürüne götürür, bu yüzden birincisini alın. $03$'ten geçen faktör $14$'ten kaçınmalıdır, yani $\{03, 15, 24\}$'tür. $04$'ten geçen faktör $35$ ve $15$'ten kaçınmalıdır, yani $\{04, 13, 25\}$'tir. Son faktör $\{05, 12, 34\}$'tür. Demek ki sekizyüzlünün tam olarak iki 1-faktörizasyonu vardır ve $K_6$'nın $3 \cdot 2 = 6$ tane 1-faktörizasyonu vardır. Bilgisayarla yapılan bir arama bunu doğrular.
:::

::: solution exr:fctr-hamiltonian-cubic
Kübik bir çizgede $3n = 2m$ olduğundan $n$ çifttir. Bir $C$ Hamilton döngüsünün $n$ ayrıtı vardır ve $C$'nin tek ve çift sıralardaki ayrıtları $M_1$ ve $M_2$ mükemmel eşlemelerini oluşturur. Her köşenin $C$ dışında bir ayrıtı vardır, bu yüzden geri kalan $M_3 = E(G) \setminus E(C)$ da bir mükemmel eşlemedir. O zaman $\{M_1, M_2, M_3\}$ bir 1-faktörizasyondur.
:::

::: solution exr:fctr-gadget-count
$N$, $G_f$'nin $H$ $f$-faktörünü veren bir mükemmel eşlemesi olsun. $H$'nin bir ayrıtının iki dış köşesi birbiriyle eşlenir. $H$ dışındaki bir ayrıtın her dış köşesi bir iç köşeyle eşlenir. Bu yüzden $N$, her $v$ için $v$'nin $\deg_G(v) - f(v)$ serbest dış köşesiyle $v$'nin iç köşeleri arasındaki birebir örten fonksiyon dışında belirlidir. Bu fonksiyonların her biri işe yarar, dolayısıyla $\prod_v (\deg_G(v) - f(v))!$ tane böyle $N$ vardır. Kübik bir çizge ve $f(v) = 1$ için bu sayı $2^n$'dir.
:::

::: solution exr:fctr-claw-critical
$G$, 2-bağlantılı ve pençesiz bir çizge, $n$ tek sayı ve $v$ bir köşe olsun. O zaman $G - v$ bağlantılıdır, $G$'nin üretilmiş bir alt çizgesi olarak pençesizdir ve $n - 1$ köşesi, yani çift sayıda köşesi vardır. @thm:fctr-sumner gereğince bir mükemmel eşlemesi vardır. Demek ki $G$ faktör-kritiktir.
:::

::: solution exr:fctr-paths-two
$H$'nin bir ayrıtı olduğunu varsayabiliriz. $L$, $H$'nin ayrıt çizgesi olsun. $H$'nin bir yolla bağlanan iki ayrıtı $L$'de de bir yolla bağlanır, bu yüzden $L$ bağlantılıdır. @sec:fctr-claw-free kısmında gösterildiği gibi pençesizdir ve çift sayıda köşesi vardır. @thm:fctr-sumner gereğince bir mükemmel eşlemesi vardır. Eşlenen her çift, ortak bir ucu olan iki ayrıttır, $uv$ ve $vw$, ve basit bir çizgede $u \ne w$ olur. Yani her çift uzunluğu 2 olan bir yoldur ve bu yollar ayrıtları bölüntüler.
:::

::: solution exr:fctr-erdos-gallai-small
1. $3, 3, 2, 2, 2$: toplam 12'dir ve $k = 1, \dots, 5$ için koşullar $3 \le 4$, $6 \le 8$, $8 \le 10$, $10 \le 14$ ve $12 \le 20$ olur. $v_1 \dots v_5$ 5-döngüsüne $v_1 v_3$ kirişi eklenerek elde edilen çizgenin dereceleri bunlardır.
2. $5, 5, 4, 3, 2, 1$: $k = 2$ için koşul $10 \le 2 + 2 + 2 + 2 + 1 = 9$ olur ve bu yanlıştır. Doğrudan: derecesi 5 olan iki köşe öbür bütün köşelere komşudur, bu yüzden hiçbir köşenin derecesi 1 olamaz.
3. $3, 3, 3, 3, 3, 3$: toplam 18'dir ve bütün koşullar sağlanır. $K_{3,3}$ çizgesinin dereceleri bunlardır.

$K_5$ ve $K_6$ üzerinde $f(v_i) = d_i$ ile çalıştırılan `FFactor`, 1. ve 3. durumlarda bir faktör, 2. durumda `nil` döndürür.
:::

::: solution exr:fctr-plesnik-sharp
$S = \{s_1, \dots, s_{r-2}\}$ olsun. $r$ tane öbek alın. Her öbek, $K_{r+2}$'den bütün köşelerinden birlikte geçen iki ayrık yolun, yani bir $a_1 a_2 \dots a_r$ yolunun ve bir $b_1 b_2$ ayrıtının çıkarılmasıyla elde edilir. O zaman $a_2, \dots, a_{r-1}$ köşelerinin derecesi $r - 1$, öbürlerinin derecesi $r$ olur. Her öbekte $s_j$'yi $a_{j+1}$'e bağlayın. Artık her köşenin derecesi $r$'dir ve $r$ tek sayı olduğundan $n = (r - 2) + r(r + 2)$ çifttir. $G - S$ çizgesinin her biri $r + 2$ köşeli $r$ bileşeni vardır, hepsinin köşe sayısı tek sayıdır ve $r > \lvert S \rvert$ olur. Demek ki $G$'nin mükemmel eşlemesi yoktur. $r = 3$ için bu, @fig:tutte-odd içindeki çizgedir.

$F$, $r - 2$'den az ayrıttan oluşan bir küme olsun. Bir öbeğin $r + 2$ köşesinin öbek içindeki derecesi en az $r - 1$'dir. Bir öbeğin bir ayrıt kesiminin küçük tarafında $j$ köşe olsun. Bunların her birinin o tarafta en çok $j - 1$ komşusu vardır, bu yüzden kesimin en az $j(r - j)$ ayrıtı vardır. $1 \le j \le (r + 1)/2$ için bu sayı en az $r - 1$'dir. Demek ki her öbek $G - F$ içinde bağlantılı kalır. Her öbeği bir noktaya daraltın. Sonuç, ayrıt bağlantılılığı $r - 2$ olan $K_{r-2, r}$'dir. Dolayısıyla $G - F$ bağlantılıdır ve $G$, $(r - 2)$-ayrıt-bağlantılıdır.
:::

::: solution exr:fctr-bipartite-coloring
1. İki parçayı aynı büyüklüğe getirmek için yalıtılmış köşeler ekleyin. Her parçadaki derecelerin toplamı ayrıt sayısına eşittir. Bu yüzden derecesi $\Delta$'dan küçük bir $x$ köşesi olduğu sürece, öbür parçada da derecesi $\Delta$'dan küçük bir $y$ köşesi vardır. Eski bir ayrıta paralel olabilecek bir $xy$ ayrıtı ekleyin. Süreç, $G$'yi içeren $\Delta$-düzenli bir iki parçalı çoklu çizgeyle biter.
2. Çoklu çizgeler için de geçerli olan @thm:fctr-regular-bipartite gereğince daha büyük çizge $\Delta$ mükemmel eşlemeye ayrılır. Bunların $G$ üzerindeki izleri, $E(G)$'yi bölüntüleyen $\Delta$ eşlemedir, yani $\Delta$ renkli bir ayrıt boyamadır.
:::

::: solution exr:fctr-petersen-paper
Petersen, değişmezler teorisinden bir soruyu yanıtladı. $1, \dots, n$ köşeleri üzerindeki bir çizge, $ij$ ayrıtları üzerinden $x_i - x_j$ doğrusal formlarının çarpımını temsil eder. $r$ dereceli düzenli bir çizgede her değişken $r$ derecesiyle görünür. Soru, böyle bir çarpımın daha küçük dereceli aynı türden çarpımlara ayrılıp ayrılmadığıydı. Bu türden bir çarpım, düzenli bir kapsayan alt çizgenin ayrıtları üzerindeki çarpımdır. Yani polinomun bir çarpanı, çizgenin bir faktörüdür ve sözcüğün kökeni budur. Petersen, çift dereceli düzenli bir çizgenin 2-faktörlere ayrıldığını (@cor:fctr-two-factorable) ve kübik bir çizgenin bir 1-faktörünün olması için köprü olmaması gibi bir koşul gerektiğini gösterdi.
:::

::: solution exr:fctr-tutte-paper
$R = V(G) \setminus (S \cup T)$ olsun ve $C$, $G - S - T$ çizgesinin bir bileşeni olsun. $G$'nin $C$'den çıkan ayrıtları $S$'ye ya da $T$'ye gider. $H$'deki dereceler $f(C) = 2 e_H(C) + e_H(C, S) + e_H(C, T)$ verir. $e_G(C, T) + e_H(C, T) \equiv e_G(C, T) - e_H(C, T) \pmod 2$ olduğundan,
$$ f(C) + e_G(C, T) \equiv e_H(C, S) + e_{G - H}(C, T) \pmod 2 . $$
Demek ki her tek bileşenin $S$'ye giden bir $H$ ayrıtı veya $T$'ye giden bir $G - H$ ayrıtı vardır. Tek bileşenler üzerinden toplayın:
$$ q(S, T) \le e_H(S, R) + e_{G - H}(T, R) . $$
$S$'nin köşelerinin $f(S)$ tane $H$ ayrıtı vardır, bu yüzden $e_H(S, R) \le f(S) - e_H(S, T)$ olur. Bir $v \in T$ köşesinin $G - S$ içinde $\deg_{G - S}(v)$ ayrıtı vardır ve bunların $f(v) - e_H(v, S)$ tanesi $H$'dedir. Bu yüzden $e_{G - H}(T, R) \le \sum_{v \in T} \deg_{G - S}(v) - f(T) + e_H(S, T)$ olur. İki sınırın toplamı koşuldur. Tutte'nin makalesi karşıtını düzenekten ispatlar: Tutte teoremini $G_f$ çizgesine uygular ve $G_f$ içindeki kümenin dikkatli seçimi $S$ ve $T$ kümelerini verir.
:::

::: solution exr:fctr-sumner-square
1. $v\,a_1\,a_2$, $v\,b_1\,b_2$ ve $v\,c_1\,c_2$ olmak üzere üç kolu olan bir $v$ köşesi alın. Karede $v$, $a_2$, $b_2$ ve $c_2$ köşelerine komşudur ve bu köşelerin $G$'deki ikişer ikişer uzaklıkları 4'tür. Bu yüzden $v$ ile birlikte bir pençe oluştururlar.
2. Kapsayan bir $T$ ağacı için $T^2 \subseteq G^2$ olur, bu yüzden $T^2$ için bir mükemmel eşleme bulmak yeterlidir. Çift $n$ sayısı üzerinden tümevarım kullanın; $n = 2$ durumu tek bir ayrıttır. $T$'yi bir $r$ köşesinden köklendirin ve $u$, derinliği en büyük olan bir köşe, $p$ de onun ebeveyni olsun. $p$'nin bütün çocukları yapraktır. $p$'nin ikinci bir $u'$ çocuğu varsa $u$ ile $u'$ köşeleri arasındaki uzaklık 2'dir: bunları eşleyin ve ikisini de çıkarın. Aksi hâlde $u$, $p$'nin tek çocuğudur ve $n > 2$ olduğundan $p \ne r$ olur: $u$'yu $p$ ile eşleyin ve ikisini de çıkarın. İki durumda da geriye $n - 2$ köşeli bir ağaç kalır ve bir alt ağacın karesi $T^2$'nin bir alt çizgesidir. Tümevarım ispatı bitirir.
:::
