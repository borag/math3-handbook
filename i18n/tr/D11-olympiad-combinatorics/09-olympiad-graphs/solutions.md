---
title: Çözümler
source: content/D11-olympiad-combinatorics/09-olympiad-graphs/solutions.md
source_hash: "4bd42c3e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ogr-models
1. Yedi kişi: hayır, çünkü $7 \cdot 3 = 21$ tek sayıdır ve @eq:ogr-handshake çift bir toplam ister. Sekiz kişi: evet. Onları yuvarlak bir masaya oturtun ve her kişi iki yanındaki komşuyu ve tam karşısındaki kişiyi tanısın.
2. Çizge $K_6$'dır, bu yüzden kulübün $\binom{6}{2} = 15$ üyesi vardır ve her komitede $5$ üye bulunur.
3. $(1, 2)$ ve $(2, 1)$ hücreleri. Merkezden yapılan her at hamlesi tahtanın dışına çıkar, bu yüzden merkezin hiç ayrıtı yoktur ve hiçbir at oraya giremez.
4. Köşeleri sırayla $1, \dots, 6$ olan $C_6$ içinde 1 ve 4 köşeleri arasındaki uzaklık 3'tür. En küçük derece 2'dir ve bu, $(6 - 1)/2 = 2.5$'ten küçüktür, bu yüzden @prop:ogr-close uygulanmaz.
:::

::: answer chk:ogr-tournaments
1. Puanı 4 olan oyuncu diğer dört oyuncunun hepsini yener. Puanı 3 olan oyuncu birinci oyuncuya yenilir, bu yüzden diğer üçünü yener. Aynı biçimde her oyuncu tam olarak daha küçük puanlı oyuncuları yener. O zaman her oyuncu listedeki sonraki her oyuncuyu yener ve döngü yoktur, çünkü bir döngü için bir oyuncunun kendinden önceki birini yenmesi gerekirdi.
2. $v$, $a$'yı yenmez ve $c$, $v$'yi yenmez, bu yüzden 4. adım $lo$ değerini $a$'da ve $hi$ değerini $c$'de başlatır. Ortadaki oyuncu $b$, $v$'yi yener, bu yüzden $lo$ değeri $b$'ye geçer. Artık $hi - lo = 1$ olur ve $v$, $c$'nin önüne girer: yol $a \to b \to v \to c$'dir.
3. Üçü de. $u$ oyuncusu $v$'yi yener ve $w$'ye $u \to v \to w$ ile ulaşır. Diğer ikisi, adlar döndürülerek aynıdır.
4. Böyle bir oyuncudan çıkan hiçbir ok yoktur, bu yüzden hiç kimseye ulaşamaz, iki adımda bile.
:::

::: answer chk:ogr-many-edges
1. $K_{2,3}$ tam iki parçalı çizgesinin 6 ayrıtı vardır ve üçgeni yoktur. @prop:ogr-triangle gereğince 5 köşeli ve üçgensiz bir çizgenin en çok $25/4 = 6.25$ ayrıtı olur, yani 7 olamaz.
2. En çok $n - 1 = 5$ ayrıt.
3. $n = 4$ ve $m = 6$ için sınır $6 \cdot (24 - 16)/12 = 4$'tür ve $K_4$'ün $\binom{4}{3} = 4$ üçgeni vardır. Sınıra ulaşılır.
4. $20 \cdot (80 - 64)/24 = 40/3$, yani en az 14 üçgen.
:::

::: answer chk:ogr-parity
1. Yola $a - b - c - d$ deyin. $a$'dan yürüyüş $ab = 1$, $bc = 2$, $cd = 3$ verir. $b$ köşesinde $1, 2$ etiketleri, $c$ köşesinde $2, 3$ etiketleri olur. $b$'den, örneğin $c$'ye doğru, ilk yürüyüş $bc = 1$ ve $cd = 2$ verir ve $d$'de durur. İkinci yürüyüş $b$'den başlar ve $ba = 3$ verir. O zaman $b$ köşesinde $1, 3$ etiketleri, $c$ köşesinde $1, 2$ etiketleri olur. İki etiketleme de koşulu sağlar.
2. $K_3$'te her derece 2'dir, bu yüzden $A = \{1, 2, 3\}$ ve $B = \varnothing$ olur. $a - b - c$ yolu için $A = \{a, c\}$ ve $B = \{b\}$ alın. İki kümenin de içinde ayrıt yoktur, bu yüzden içerideki bütün dereceler 0'dır.
3. $a = 1$ tek ve $b = 2$ çifttir, bu yüzden $v$, $B$'ye girer.
4. $\deg(v)$ çiftse $a$ ile $b$'nin paritesi aynıdır ve ikisi de tek sayı olabilir. O zaman $v$'nin her kümede tek sayıda komşusu olur.
:::

::: answer chk:ogr-matchings
1. Evet: $d = 2$ ile $X$'in her köşesinin derecesi en az 2, $Y$'nin her köşesinin derecesi en çok 2'dir, bu yüzden bir eşleme $X$'i kapsar. Hiçbir eşleme $Y$'yi kapsamaz, çünkü $Y$'nin 6 köşesi, $X$'in yalnızca 3 köşesi vardır.
2. Bir elin derecesi $4! = 24$, üç kartlık bir listenin derecesi $N - 3$'tür. En büyük deste $24 + 3 = 27$ kartlıktır.
3. 3'ten saat yönünde ilerlenince 9 değeri 6 adım ileridedir, bu yüzden yardımcı 9♥'yı saklar ve önce 3♥'yı gösterir. Diğer üç kart 6 sayısını göstermelidir, yani büyük-orta-küçük sırası.
4. Dört ders saati: $t_1$ için dört gerekir ve @prop:ogr-timetable, $\Delta(G) = 4$ ders saatli bir program verir.
:::

::: answer chk:ogr-ramsey
1. Greenwood ve Gleason'ın $K_{16}$ boyaması üç renk kullanır ve tek renkli üçgeni yoktur. Yani 16 kişi üç konuda yazabilir ve aynı konuda üç kişi bulunmaz.
2. $35 - \frac{7}{2} \cdot 9 = 3.5$, yani en az 4.
3. O zaman en çok 2 doğru parçası boyanmamıştır. Her birinin bir ucunu çıkarmak, hepsi boyalı doğru parçalarıyla birleşen en az 7 nokta bırakır ve @thm:r33 uygulanır.
4. 1, 3 ve 5 sayılı gruplar üç ardışık köşede durur. 1, 3 ve 3, 5 doğru parçaları beşgenin iki kenarının rengindedir, 1, 5 doğru parçası bir köşegenin rengindedir. Yani üçgenin iki kenarı bir renkte, biri öbür renktedir.
:::

## Alıştırmalar

::: solution exr:ogr-regular-count
(a) Derecelerin toplamı $3n$'dir ve çift olmalıdır, bu yüzden $n$ çifttir. Ayrıca $n \ge 4$'tür, çünkü bir köşenin üç komşusu olmalıdır. Her çift $n \ge 4$ için $C_n$ döngüsünü alın ve her köşeyi döngü üzerinde tam karşısındaki köşeyle birleştirin. O zaman her köşenin derecesi 3 olur. (b) Beşer kişi: hayır, çünkü $7 \cdot 5 = 35$ tek sayıdır. Dörder kişi: evet. Yedi kişiyi yuvarlak bir masaya oturtun ve herkes iki yanındaki komşu dışında herkesle el sıkışsın.
:::

::: solution exr:ogr-insert-run
0 oyuncusu yolu başlatır. 1 oyuncusu 0'a yenilir, bu yüzden sona gider: $0, 1$. 4 oyuncusu 0'ı yener, bu yüzden öne gider: $4, 0, 1$. 2 oyuncusu 4'ü yener, bu yüzden $2, 4, 0, 1$. 5 oyuncusu ilk oyuncu 2'ye yenilir ve son oyuncu 1'i yener. Bu yüzden arama $lo = 0$ ve $hi = 3$ ile başlar. 4 ile 5'in oyununa bakar: 4 kazanır, bu yüzden $lo = 1$ olur. Sonra 0 ile 5'in oyununa bakar: 5 kazanır, bu yüzden $hi = 2$ olur. 5 oyuncusu 0'ın önüne girer: $2, 4, 5, 0, 1$. 3 oyuncusu son oyuncu 1'e yenilir, bu yüzden yol $2 \to 4 \to 5 \to 0 \to 1 \to 3$ olur.
:::

::: solution exr:ogr-transitive
(a) Bütün oyunculardan geçen bir yol alın (@thm:ogr-redei), $v_1 \to v_2 \to \dots \to v_n$. $j \ge 2$ üzerinden tümevarımla $v_1 \to v_j$ olduğunu gösteririz. Bu $j = 2$ için doğrudur. $v_1 \to v_j$ ve $v_j \to v_{j+1}$ ise $v_{j+1} \to v_1$ olması $v_1 \to v_j \to v_{j+1} \to v_1$ döngüsünü verirdi, bu yüzden $v_1 \to v_{j+1}$ olur. (b) Aynı argüman $v_i$'den başlayarak $v_i$'nin sonraki her oyuncuyu yendiğini gösterir. O zaman $v_i$'nin puanı $n - i$'dir ve puanlar $0, 1, \dots, n - 1$'dir. (c) Bu, @chk:ogr-tournaments içindeki argümandır: puanı $n - 1$ olan oyuncu herkesi yener, puanı $n - 2$ olan oyuncu ilki dışında herkesi yener ve böyle sürer. Her oyuncu tam olarak sonraki oyuncuları yener ve üç oyunculu bir döngü yoktur.
:::

::: solution exr:ogr-label-small
1, 2, 3, 4 köşeli $K_4$ için 1'den bir yürüyüş, 1'den 5'e kadar olan etiketlerle $1 \to 2 \to 3 \to 1 \to 4 \to 2$'dir. Yürüyüş 2'de durur. Son ayrıt $3 4$, 3'ten yapılan bir yürüyüşle 6 etiketini alır. 1 köşesinde $1, 3, 4$ etiketleri, 2 köşesinde $1, 2, 5$, 3 köşesinde $2, 3, 6$, 4 köşesinde $4, 5, 6$ etiketleri vardır. Her küme iki ardışık sayı içerir. $C_5$ için bir yürüyüş, 1'den 5'e kadar olan etiketlerle bütün döngüyü dolaşır. Her köşenin iki ardışık etiketi vardır, başlangıç köşesinde ise $1$ ve $5$ vardır.
:::

::: solution exr:ogr-goodman-values
$n = 10$ için: $120 - 5 \cdot 20 = 20$. $n = 11$ için: $165 - \frac{11}{2} \cdot 25 = 27.5$, yani 28. $n = 12$ için: $220 - 6 \cdot 30 = 40$. Bu, bütün üçgenlerin $40/220 = 2/11$'idir, dörtte birinden biraz azdır.
:::

::: solution exr:ogr-cards-three
(a) Bir elde saklanan kart için 3 seçenek ve diğer iki kart için 2 sıra vardır, bu yüzden derece $3! = 6$'dır. İki kartlık bir liste, diğer $N - 2$ karttan birini ekleyen her elin içindedir, bu yüzden derece $N - 2$'dir. (b) $N = 8$ için her derece 6'dır ve @lem:ogr-degree-hall elleri kapsayan bir eşleme verir. $\binom{8}{3} = 56$ el ve $8 \cdot 7 = 56$ liste vardır, bu yüzden eşleme mükemmeldir ve her liste bir kez kullanılır. (c) $N = 9$ için $\binom{9}{3} = 84$ el ve yalnızca $9 \cdot 8 = 72$ liste vardır.
:::

::: solution exr:ogr-complement-connected
$G$'nin bağlantılı olmadığını varsayın ve $u$ ile $v$ iki köşe olsun. $G$'nin farklı bileşenlerindeyseler $G$'de birleşik değildirler, bu yüzden tümleyende birleşiktirler. Aynı bileşendeyseler, başka bir bileşenden bir $w$ köşesi alın. O zaman $u$ ve $v$ köşelerinin ikisi de $G$'de $w$'ye birleşik değildir, bu yüzden $u - w - v$ tümleyende bir yoldur. Yani tümleyen bağlantılıdır.
:::

::: solution exr:ogr-three-cycle
Oyuncu sayısı $k$ en az olan bir döngü alın, $v_1 \to v_2 \to \dots \to v_k \to v_1$. $k \ge 4$ olsun. $v_3 \to v_1$ ise $v_1 \to v_2 \to v_3 \to v_1$ üç oyunculu bir döngüdür. Değilse $v_1 \to v_3$ olur ve $v_1 \to v_3 \to \dots \to v_k \to v_1$, $k - 1$ oyunculu bir döngüdür. İkisi de $k$ seçimiyle çelişir, bu yüzden $k = 3$'tür. Üç oyunculu döngüsü olmayan bir turnuvanın hiç döngüsü yoktur ve geçişli olmanın tanımı sağlanır.
:::

::: solution exr:ogr-king-source
(a) $W$ boş değildir, çünkü $x$ her oyuncuyu yenmez. $y$, $W$ üzerindeki turnuvanın bir kralı olsun; @prop:ogr-king gereğince böyle bir kral vardır. O zaman $y$, $W$'nin her oyuncusuna en çok iki adımda ulaşır. $y$, $x$'i yener. $x$'in yendiği her $z$ oyuncusu için $y \to x \to z$ olur. Yani $y$ bütün turnuvanın bir kralıdır ve $y \ne x$'tir. (b) En büyük puanlı $x$ kralından başlayın ve $y$, (a) maddesindeki kral olsun. (a) maddesini $y$'ye uygulayın: $y$'yi yenen oyuncular, bütün turnuvanın bir kralı olan $z$'yi içerir. O zaman $z$, $y$'yi yener, bu yüzden $z \ne y$'dir. Ayrıca $y$, $x$'i yener, bu yüzden $x$, $y$'yi yenmez ve $z \ne x$'tir. Yani $x$, $y$ ve $z$ üç farklı kraldır.
:::

::: solution exr:ogr-rademacher
(a) $m = n^2/4 + 1$ ile $4m - n^2 = 4$ olur ve sınır $t \ge 4m/(3n) = (n^2 + 4)/(3n) > n/3$'tür. (b) $n = 4$ için sınır $20/12 = 5/3$'tür, yani en az 2 üçgen. $K_4$'ten bir ayrıt çıkarılmış çizgenin 5 ayrıtı ve tam olarak 2 üçgeni vardır.
:::

::: solution exr:ogr-landau-necessary
En küçük puanlı $k$ oyuncu kendi aralarında $\binom{k}{2}$ oyun oynar ve her oyun onlardan birine bir galibiyet verir. Bu yüzden puanlarının toplamı en az $\binom{k}{2}$'dir. $k = n$ için toplam her oyunu bir kez sayar, bu yüzden $\binom{n}{2}$'ye eşittir.
:::

::: solution exr:ogr-gallai-odd
$G^+$, yeni $w$ köşesiyle birlikte $G$ olsun. @thm:ogr-gallai-even gereğince köşeleri $A^+$ ve $B$ olarak bölünür ve her kümenin içindeki bütün dereceler çifttir. Kümelere $w \in A^+$ olacak biçimde ad verin ve $A = A^+ \setminus \{w\}$ alın. $B$ kümesi $w$'yi içermez, bu yüzden $B$'nin içindeki dereceler $G$'de ve $G^+$'da aynıdır ve çifttir. $u \in A$ köşesi $w$'ye birleşiktir, bu yüzden $G$'de $A$ içindeki derecesi, $G^+$'da $A^+$ içindeki derecesinden 1 eksiktir, yani tek sayıdır.
:::

::: solution exr:ogr-even-half
(a) @thm:ogr-gallai-even gereğince köşeler $A$ ve $B$ olarak bölünür ve her ikisinin içindeki bütün dereceler çifttir. İki kümeden birinin en az $n/2$ köşesi vardır. (b) $1 - 2 - 3 - 4 - 5$ yolunda $\{1, 3, 5\}$ kümesinin içinde ayrıt yoktur, bu yüzden bütün dereceleri 0'dır. Üçgende iki köşe, dereceleri 1 olan bir ayrıt üretir. Yani bütün dereceleri çift olan üretilmiş alt çizgeler boş alt çizge, tek bir köşeden oluşan üç alt çizge ve üçgenin tamamıdır.
:::

::: solution exr:ogr-timetable-run
Öğretmenlerin dereceleri 3, 3, 3, sınıfların dereceleri 2, 2, 2, 3'tür, bu yüzden en büyük derece 3'tür. Üç ders saatli bir program şudur. 1. saat: $t_1$ ile $c_1$, $t_2$ ile $c_2$, $t_3$ ile $c_4$. 2. saat: $t_1$ ile $c_2$, $t_2$ ile $c_4$, $t_3$ ile $c_3$. 3. saat: $t_1$ ile $c_3$, $t_2$ ile $c_1$, $t_3$ ile $c_4$. Her saatte üç sınıf farklıdır.
:::

::: solution exr:ogr-cheney-run
(a) Maçalar 2 ve K'dır. K'dan saat yönünde ilerlenince 2 değeri 2 adım ileridedir (A, 2). Bu yüzden yardımcı 2♠'yı saklar ve önce K♠'yı gösterir. Diğer kartlar 5♥ (küçük), 9♦ (orta) ve 10♣'dir (büyük) ve 2 sayısı küçük-büyük-orta sırasıdır. Yardımcı K♠, 5♥, 10♣, 9♦ gösterir. (b) İlk kart 6♦'dır. Diğer kartlar 3♥ (küçük), 8♣ (orta) ve Q♠'dir (büyük) ve orta-küçük-büyük sırasıyla gösterilir, bu 3'tür. Saklanan kart karolarda 6'dan 3 adım sonradır, yani karo dokuzludur.
:::

::: solution exr:ogr-piles
(a) 13 yığını bir taraf, 13 değeri öbür taraf olarak alın ve her kart için yığını ile değeri arasında bir ayrıt çizin. Her yığında 4 kart, her değerde 4 kart vardır, bu yüzden çoklu çizge 4-düzenlidir. @lem:ogr-degree-hall bir mükemmel eşleme verir; bu eşleme her yığından bir kart seçer ve bütün değerler farklı olur. (b) @prop:ogr-timetable gereğince ayrıtlar 4 eşlemeye bölünür. Çoklu çizgenin 52 ayrıtı ve bir eşlemenin en çok 13 ayrıtı olduğundan her birinin 13 ayrıtı vardır. Yani her eşleme mükemmeldir ve her biri (a) maddesindeki gibi bir seçimdir.
:::

::: solution exr:ogr-random
Kaba kuvvetle bir sayım, her turnuva için oyuncuların $5! = 120$ sırasını dener. Ortaya çıkan sayılar $1, 3, 5, 9, 11, 13$ ve $15$'tir, hepsi tek sayıdır ve en büyüğü 15'tir. Tam olarak 120 turnuvanın tek bir yolu vardır: bunlar geçişli turnuvalardır, beş oyuncunun her sıralaması için bir tane.
:::

::: hint exr:ogr-camion
Önce bir döngü bulun. $u \to v$ ise $v$, $u$'ya bir yolla ulaşır ve bu yol $u \to v$ oyunuyla birlikte bir döngü kapatır. En uzun bir $C$ döngüsü alın ve bir oyuncunun döngüde olmadığını varsayın. $C$ dışındaki bir $v$ oyuncusu $C$'nin bir oyuncusunu yenip bir başkasına yeniliyorsa, $C$ üzerinde dolaşırken $c_i \to v \to c_{i+1}$ olacak biçimde ardışık $c_i \to c_{i+1}$ oyuncuları vardır ve $v$ araya girer. Aksi hâlde $C$ dışındaki her oyuncu ya $C$'nin hepsini yener ya da hepsine yenilir. İki tür de vardır, çünkü $C$'nin oyuncuları $C$ dışındaki oyunculara ulaşır ve $C$ dışındaki oyuncular $C$'ye ulaşır. $C$'nin hepsine yenilen bir oyuncudan $C$'ye geri giden bir yol, $\ell \to b$ oyununu verir; burada $\ell$, $C$'nin hepsine yenilir ve $b$, $C$'nin hepsini yener. O zaman $c_1 \to \ell \to b \to c_3 \to \dots$ yolu $c_2$'yi iki oyuncuyla değiştirir, daha uzun bir döngü olur.
:::

::: solution exr:ogr-k4-free
$n$ üzerinden üçer üçer tümevarım kullanın. $n \le 3$ için bir çizgenin en çok $\binom{n}{2} \le n^2/3$ ayrıtı vardır. $n \ge 4$ olsun. Çizgenin üçgeni yoksa @prop:ogr-triangle en çok $n^2/4$ ayrıt verir. Aksi hâlde bir $T$ üçgeni alın. Başka hiçbir köşe $T$'nin üç köşesine birden birleşik değildir, çünkü bu bir $K_4$ yapardı. Bu yüzden $T$'yi geri kalanla en çok $2(n - 3)$ ayrıt birleştirir ve $T$'nin içinde 3 ayrıt vardır. Geri kalanda $K_4$ yoktur ve en çok $(n - 3)^2/3$ ayrıt vardır. Toplamda
$$ e \le \frac{(n - 3)^2}{3} + 2(n - 3) + 3 = \frac{n^2 - 6n + 9 + 6n - 18 + 9}{3} = \frac{n^2}{3} . $$
$n = 3k$ için köşeleri $k$'şer köşeli üç kümeye bölün ve farklı kümelerdeki herhangi iki köşeyi birleştirin. Bir $K_4$ için aynı kümede iki köşe gerekirdi. Çizgenin $3k^2 = n^2/3$ ayrıtı vardır.
:::

::: solution exr:ogr-cards-general
$X$, $k$ kartlık eller ve $Y$, sıralı $k - 1$ farklı kartlık listeler olsun ve @prop:ogr-card-trick içindeki gibi birleştirilsin. Bir elde saklanan kart için $k$ seçenek ve $(k - 1)!$ sıra vardır, bu yüzden derece $k!$'dir. Bir listenin derecesi $N - k + 1$'dir. $N \le k! + k - 1$ ise $N - k + 1 \le k!$ olur ve @lem:ogr-degree-hall stratejiyi verir. $N > k! + k - 1$ ise
$$ \frac{\lvert X \rvert}{\lvert Y \rvert} = \binom{N}{k} \frac{(N - k + 1)!}{N!} = \frac{N - k + 1}{k!} > 1 , $$
bu yüzden hiçbir eşleme $X$'i kapsamaz.
:::

::: solution exr:ogr-goodman-sharp
Mavi bir üçgen, herhangi ikisi farklı kümelerde olan üç köşe isterdi. İki kümeyle bu olanaksızdır. Kırmızı bir üçgen tek bir kümenin içindedir, bu yüzden $2 \binom{k}{3}$ tek renkli üçgen vardır. Öte yandan $(2k - 1)^2/4 = k^2 - k + 1/4$'tür, bu yüzden taban değeri $k^2 - k$'dir ve
$$ \binom{2k}{3} - k (k^2 - k) = \frac{2k (2k - 1)(k - 1)}{3} - k^2 (k - 1) = \frac{k (k - 1)(k - 2)}{3} = 2 \binom{k}{3} . $$
Yani boyama sınıra ulaşır.
:::
