---
title: Çözümler
source: content/D11-olympiad-combinatorics/10-combinatorial-geometry/solutions.md
source_hash: "9d1ba80d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cgeo-hull
1. Köşeler $(0, 0)$, $(4, 0)$, $(4, 4)$ ve $(0, 4)$'tür. $(1, 2)$ noktası köşeleri $(0, 0)$, $(0, 4)$, $(4, 4)$ olan üçgenin içinde, $(3, 2)$ noktası ise köşeleri $(0, 0)$, $(4, 0)$, $(4, 4)$ olan üçgenin içinde yer alır.
2. $(2, 1)$ noktası $(1, 2)$ noktasını çıkarır, çünkü $\operatorname{cross}((0, 0), (1, 2), (2, 1)) = -3$. $(3, 3)$ noktası sola dönüşten sonra eklenir. Sonra $(4, 0)$ noktası $(3, 3)$ noktasını ve ardından $(2, 1)$ noktasını çıkarır. Alt zincir $(0, 0)$, $(4, 0)$ olur.
3. Üç köşe: evet, içinde iki nokta bulunan bir üçgen için. İki köşe: hayır. Aynı doğru üzerinde olmayan noktaların dışbükey örtüsü bir çokgendir ve en az üç köşesi vardır.
:::

::: answer chk:cgeo-lines
1. $1 + \frac{5 \cdot 6}{2} = 16$ bölge, bunların $\binom{4}{2} = 6$ tanesi sınırlıdır.
2. Pasta dilimleri gibi altı bölge, hiçbiri sınırlı değildir.
3. İki doğru. Renk çemberin çevresinde dört kez değişir ve bir doğru dört yaydan en çok ikisiyle kesişir, bu yüzden bir doğru yetmez. $n = 2$ için @prop:cgeo-colombian içindeki yapı iki doğru kullanır.
4. O zaman öteki renkten bir nokta, iki doğrunun arasındaki şeridin içinde olabilir. Böyle bir nokta $A$ ve $B$ noktalarından iki doğrudan hiçbiriyle ayrılmaz.
:::

::: answer chk:cgeo-rotating
1. $k = \lfloor 5/2 \rfloor = 2$. Doğru yalnız bir noktadan geçer, bu yüzden sağında $6 - 1 - 2 = 3$ nokta kalır.
2. Değişimden hemen önce $P$ üzerinden geçen doğrunun $x = t$ noktasındaki yüksekliği $\varepsilon t < 0$'dır, bu yüzden $Q = (t, 0)$ doğrunun üstünde, yani solundadır. Değişimden hemen sonra $Q$ üzerinden geçen ve yönü $(1, -\varepsilon)$ olan doğrunun $x = 0$ noktasındaki yüksekliği $-\varepsilon (0 - t) = \varepsilon t < 0$'dır, bu yüzden $P$ de doğrunun üstünde, yani solundadır.
3. Yürüyüş 0'da başlar, $-1$'de biter ve her adımda bir birim hareket eder. Bu yüzden bir adımda $-1$ değerini alır ve böyle bir ilk adım vardır.
4. Özel bir yönde doğru, pivotun değiştiği anda iki noktadan geçebilir. O zaman solundaki sayı $k$ olmak zorunda değildir ve @lem:cgeo-parallel uygulanmaz, çünkü o lemma özel olmayan yönlerden söz eder.
:::

::: answer chk:cgeo-triangulations
1. $10 - 3 = 7$ köşegen ve $10 - 2 = 8$ üçgen.
2. Beş: her köşe için bir tane, iki köşegen o köşeden başlar.
3. $v_1$ köşesini birinci renkle, sonra $v_2, v_3, v_4, v_5, v_6$ köşelerini sırayla ikinci, üçüncü, ikinci, üçüncü ve ikinci renkle boyayın. Sınıflarda 1, 3 ve 2 köşe vardır. $v_1$ köşesindeki bir nöbetçi altıgenin tamamını görür.
4. Yaylar $3, 3, 6$: evet, iki yay eşittir ve tek sayıdır. Yaylar $2, 2, 8$: hayır, tek sayı olan yay yoktur, bu yüzden hiçbir kenar iyi değildir. Yaylar $1, 5, 6$: hayır, iki iyi kenarın uzunlukları farklıdır.
:::

::: answer chk:cgeo-lattice
1. Dik kenarlarda 5 ve 7 kafes noktası vardır, $(4, 0)$ noktasından $(0, 6)$ noktasına uzanan uzun kenarda ise $\gcd(4, 6) + 1 = 3$ nokta vardır. Köşeler iki kez sayılır, bu yüzden $B = 5 + 7 + 3 - 3 = 12$. Alan 12'dir, dolayısıyla $I = 12 - 6 + 1 = 7$.
2. Hayır, çünkü $\gcd(12, 18) = 6$. Doğru parçası $6 + 1 = 7$ kafes noktası içerir: $k = 0, \dots, 6$ için $(2k, 3k)$.
3. Kenarların vektörleri $(1, 2)$, $(-2, 1)$, $(-1, -2)$ ve $(2, -1)$'dir. Her birinin uzunluğu $\sqrt{5}$'tir, bu yüzden alan 5'tir. Her vektörün koordinatları aralarında asaldır, bu yüzden $B = 4$ ve $I = 5 - 2 + 1 = 4$.
4. Doğru parçasının iki ucu $P$'nin sınırında yer alır, bu yüzden $B$'ye sayılır, $I$'ya sayılmaz. Doğru parçasının yalnızca öteki $k - 2$ noktası $P$'nin içindedir.
:::

## Alıştırmalar

::: solution exr:cgeo-corners-count
(a) Noktaların hepsi aynı doğru üzerinde değildir. En çok iki köşesi olan bir örtü bir nokta ya da bir doğru parçası olurdu ve bütün noktalar onun üzerinde bulunurdu. Bu yüzden örtünün en az üç köşesi vardır.

(b) Düzgün bir $m$-genin $m$ köşesini alın ve öteki $8 - m$ noktayı genel konumda, merkeze yakın yerleştirin. $m = 8$ için sekiz noktanın hepsi düzgün bir sekizgenin köşesidir. $m < 8$ için merkez yakınındaki noktalar üç köşeden oluşan bir üçgenin içinde yer alır, bu yüzden @prop:cgeo-corner gereğince köşe değildirler.
:::

::: solution exr:cgeo-chain-run
Sıralanmış liste $(0, 0)$, $(1, 6)$, $(2, 3)$, $(3, 1)$, $(5, 4)$, $(6, 0)$'dır. Alt zincirde $(2, 3)$ noktası $(1, 6)$ noktasını, sonra $(3, 1)$ noktası $(2, 3)$ noktasını çıkarır, $(6, 0)$ noktası da $(5, 4)$ noktasını ve ardından $(3, 1)$ noktasını çıkarır. Alt zincir $(0, 0)$, $(6, 0)$ olur. Sağdan sola okunan üst zincirde önce $(5, 4)$, sonra $(3, 1)$ eklenir. $(2, 3)$ noktası $(3, 1)$ noktasını, $(1, 6)$ noktası da $(2, 3)$ noktasını çıkarır. En sonda $(0, 0)$ eklenir ve yeniden bırakılır. Örtü $(0, 0)$, $(6, 0)$, $(5, 4)$, $(1, 6)$ noktalarından oluşur.
:::

::: solution exr:cgeo-regions-six
@prop:lines-regions gereğince $1 + \frac{6 \cdot 7}{2} = 22$ bölge vardır. @prop:cgeo-bounded gereğince bunların $\binom{5}{2} = 10$ tanesi sınırlı, $2 \cdot 6 = 12$ tanesi sınırsızdır. Yedi doğru $1 + 28 = 29$ bölge yapar, yani 7 bölge fazla. Bu 29 bölgenin $\binom{6}{2} = 15$ tanesi sınırlı, 14 tanesi sınırsızdır, bu yüzden 7 yeni bölgenin 5 tanesi sınırlıdır.
:::

::: solution exr:cgeo-pick-check
Bütün kenarlar kafes doğruları üzerindedir, bu yüzden uzunluğu $\ell$ olan her kenar $\ell$ sınır noktası ekler. Kenar uzunlukları 5, 2, 3, 3, 2, 5'tir, bu yüzden $B = 20$. İçerideki noktalar $(1, 1)$, $(2, 1)$, $(3, 1)$, $(4, 1)$, $(1, 2)$, $(1, 3)$, $(1, 4)$'tür, bu yüzden $I = 7$. O zaman $I + B/2 - 1 = 7 + 10 - 1 = 16$. Çokgen, üzerine $2 \times 3$ boyutunda bir dikdörtgen konmuş $5 \times 2$ boyutunda bir dikdörtgendir ve alanı $10 + 6 = 16$'dır.
:::

::: solution exr:cgeo-visible-count
@prop:cgeo-visible gereğince $\gcd(a, b) = 1$ olan ikilileri sayarız. $a = 1, \dots, 6$ için bu koşulu sağlayan $b$ sayıları $6, 3, 4, 3, 5, 2$'dir, bu yüzden 23 nokta görünürdür. $a = 6$ için gizli noktalar şunlardır: $(3, 1)$ tarafından gizlenen $(6, 2)$, $(2, 1)$ tarafından gizlenen $(6, 3)$, $(3, 2)$ tarafından gizlenen $(6, 4)$ ve $(1, 1)$ tarafından gizlenen $(6, 6)$.
:::

::: solution exr:cgeo-comb-small
(a) @thm:cgeo-art-gallery gereğince $\lfloor 4/3 \rfloor = \lfloor 5/3 \rfloor = 1$ nöbetçi yeter. İspatta nöbetçi, en küçük renk sınıfının bir köşesinde durur ve bu köşe her üçgenin içindedir.

(b) @fig:cgeo-gallery içindeki tarağı iki dişle alın: köşeler $(0, 0)$, $(4, 0)$, $(4, 3)$, $(3, 0.2)$, $(1, 0.2)$, $(0, 3)$. $(0, 3)$ ucunu gören bir nokta sol dişin içinde ya da hemen altında yer alır. $(4, 3)$ ucunu gören bir nokta da sağ dişin içinde ya da hemen altında yer alır. Taban o kadar incedir ki bu iki kısım kesişmez, bu yüzden tek bir nöbetçi iki ucu birden göremez.
:::

::: solution exr:cgeo-convex-count
@prop:php-klein gereğince $\binom{n}{5}$ tane beşli kümenin her biri dışbükey konumda en az bir dörtlü içerir. Sabit bir dörtlü tam olarak $n - 4$ tane beşli kümede yer alır, her beşinci nokta için bir tane. Bu yüzden her beşli küme için dışbükey bir dörtlü listelediğimizde, her dışbükey dörtlü en çok $n - 4$ kez görünür. Dolayısıyla bunlardan en az $\binom{n}{5}/(n - 4)$ tane vardır.
:::

::: solution exr:cgeo-two-colour-regions
Her doğruya bir yön verin. Bir $R$ bölgesi için $c(R)$, $R$'yi solunda bulunduran doğruların sayısı olsun. Bir bölge her doğrunun bir tarafında yer aldığı için bu iyi tanımlıdır. $c(R)$ çiftse $R$'yi birinci renge, tek sayıysa ikinci renge boyayın. Ortak kenarı pozitif uzunlukta olan iki bölge, bu kenarı taşıyan doğrunun farklı taraflarında yer alır. Ortak kenarın içinden başka hiçbir doğru geçmediği için öteki her doğrunun aynı tarafında yer alırlar. Bu yüzden $c$ değerleri bir farklıdır ve renkleri farklıdır.
:::

::: solution exr:cgeo-halving-count
Bir $q$ noktası ve özel olmayan bir yön alın. $q$ üzerinden geçen doğrunun solunda $j$ nokta olsun. @lem:cgeo-turn ispatındaki gibi yönü $180°$ döndürün. Soldaki sayı $j$'den $n - 1 - j$'ye birer birimlik adımlarla gider. $\frac{n-2}{2}$ ve $\frac{n}{2}$ sayıları $j$ ile $n - 1 - j$ arasında yer alır, bu yüzden bir anda sayı bu ikisinin birinden öbürüne geçer. O anda doğru $q$ ve ikinci bir $r$ noktasından geçer, öteki $n - 2$ nokta da $\frac{n-2}{2}$ ve $\frac{n-2}{2}$ olarak ayrılır. Yani $qr$ doğrusu $q$ üzerinden geçen bir yarılayan doğrudur.

$n$ noktanın her biri bir yarılayan doğru üzerindedir ve her yarılayan doğru tam olarak iki noktadan geçer. Bu yüzden en az $n/2$ yarılayan doğru vardır.
:::

::: solution exr:cgeo-windmill-hull
(a) Başlangıçta soldaki sayı 0'dır ve @lem:cgeo-swap gereğince doğru yalnızca bir noktadan geçtiğinde sayı 0 kalır.

(b) Doğru yalnızca pivotundan geçtiği her an, öteki bütün noktalar kesin olarak sağında yer alır, bu yüzden pivot bir köşedir. Tersine, $q$ bir köşe olsun. $q$ üzerinden geçen ve öteki bütün noktaları kesin olarak bir tarafında bırakan bir doğru vardır. Ona, bu noktaları sağında bırakan yönü verin ve yönü özel olmayacak biçimde biraz döndürün. @prop:cgeo-windmill ispatındaki gibi yel değirmeni her tam dönüşte bu yöne bir kez ulaşır. O anda doğrunun sayısı 0'dır ve bu yöndedir, bu yüzden @lem:cgeo-parallel içindeki teklik gereğince doğru $q$ üzerinden geçen doğrudur ve $q$ pivottur.

(c) Örtünün içindeki bir nokta köşe değildir, bu yüzden (b) maddesi gereğince hiçbir zaman pivot olmaz.
:::

::: solution exr:cgeo-angles
Birinci ispat. En çok iki köşenin açısının $180°$'den küçük olduğunu varsayın. Öteki $n - 2$ ya da daha fazla köşenin açısı en az $180°$'dir ve iki köşedeki açılar pozitiftir. Bu yüzden toplam $(n - 2) \cdot 180°$'den büyüktür. Bu, @thm:cgeo-triangulation teoreminden çıkan $(n - 2) \cdot 180°$ açı toplamıyla çelişir.

İkinci ispat. Köşelerin dışbükey örtüsünün en az üç köşesi vardır (@exr:cgeo-corners-count). $c$ bunlardan biri olsun ve $\ell$, $c$ üzerinden geçen ve öteki bütün köşeleri kesin olarak bir tarafında bırakan bir doğru olsun. O zaman bütün çokgen $\ell$'nin o tarafında yer alır ve $c$ yakınında $c$'deki iki kenarının arasında kalır. Bu yüzden $c$'deki açısı $180°$'den küçüktür.
:::

::: solution exr:cgeo-two-ears
Bir üçgenlemede $n - 2$ üçgen vardır ve çokgenin $n$ kenarının her biri tam olarak bir üçgenin kenarıdır. Üç kenarı da sınırda olan bir üçgen bütün çokgen olurdu, bu yüzden $n \ge 4$ için her üçgen çokgenin en çok iki kenarını taşır. En çok bir üçgen iki kenar taşısaydı, üçgenler çokgenin en çok $2 + (n - 3) = n - 1$ kenarını taşırdı ve bu $n$'den azdır. Bu yüzden en az iki üçgen iki kenar taşır ve bunlar kulaktır.
:::

::: solution exr:cgeo-pick-equilateral
Bir kafes üçgeninin eşkenar olduğunu ve kenarının $s$ olduğunu varsayın. Kenar iki kafes noktasını birleştirir, bu yüzden $s^2 = a^2 + b^2$ olur, burada $a$, $b$ tam sayıdır ve $s^2$ pozitif bir tam sayıdır. @eq:cgeo-pick gereğince $I + B/2 - 1$ alanı rasyoneldir. Ama eşkenar üçgenin alanı $\frac{\sqrt{3}}{4} s^2$'dir ve $\sqrt{3}$ irrasyoneldir. Bu bir çelişkidir.
:::

::: solution exr:cgeo-isosceles-small
Köşeleri $0, \dots, 7$ diye numaralandırın.

(a) Yayların toplamı 8'dir ve iyi-ikiz bir üçgenin eşit ve tek sayı olan iki yayı vardır. Bu yüzden yaylar $1, 1, 6$ ya da $3, 3, 2$ olur.

(b) Yayları $3, 3, 2$ olan $0, 3, 6$ üçgenini alın. $0 2$ ve $3 5$ köşegenlerini ekleyin. $0 1 2$, $3 4 5$ ve $6 7 0$ üçgenlerinin yayları $1, 1, 6$'dır. $0 3 6$ ile birlikte bu 4 iyi-ikiz üçgen verir ve ayrışım $0 3$, $3 6$, $6 0$, $0 2$, $3 5$ olmak üzere 5 köşegen kullanır.

(c) $0 1 2$, $2 3 4$, $4 5 6$, $6 7 0$ üçgenlerini $0 2$, $2 4$, $4 6$, $6 0$ köşegenleriyle ayırın ve $0 2 4 6$ karesini $0 4$ köşegeniyle kesin. Sınırdaki dört üçgen iyi-ikizdir ve karedeki ikisinin yayları $2, 2, 4$'tür. Sekizgenin 132 ayrışımının tümü üzerinde yapılan bir bilgisayar taraması, dört iyi-ikiz üçgeni olan 36 ayrışım bulur; daha fazlasını içeren ayrışım yoktur.
:::

::: solution exr:cgeo-pick-cases
(a) Dikdörtgenin dört kenarının her biri $T$'nin bir köşesini içerir, çünkü dikdörtgen en küçüğüdür. Dört kenarda yalnızca üç köşe vardır, bu yüzden $T$'nin bir köşesi iki kenar üzerindedir. $T$'nin genişliği ve yüksekliği pozitif olduğu için bu iki kenar karşılıklı değildir, bu yüzden bu köşe dikdörtgenin köşesidir.

(b) $A$, $T$'nin dikdörtgenin bir köşesindeki köşesi olsun. Üç durum vardır.

- Öteki iki köşe $B$, $C$, dikdörtgenin $A$'yı içermeyen iki kenarı üzerindedir ve hiçbiri dikdörtgenin köşesi değildir. O zaman dikdörtgen, @fig:cgeo-pick içindeki gibi $T$ ve üç dik üçgenden oluşur.
- $T$'nin ikinci bir $B$ köşesi dikdörtgenin komşu bir köşesidir, yani $AB$ dikdörtgenin bir kenarıdır. O zaman $C$ karşı kenar üzerindedir ve dikdörtgen, $T$ ve en çok iki dik üçgenden oluşur.
- İkinci bir $B$ köşesi dikdörtgenin karşı köşesidir, yani $AB$ bir köşegendir. O zaman $C$, $AB$'nin bir tarafında dikdörtgenin içinde ya da sınırındadır. Dikdörtgenin $AB$'nin öbür tarafındaki yarısı bir dik üçgendir. $C$ tarafındaki yarısı ise $T$, iki dik üçgen ve karşılıklı köşeleri $C$ ile büyük dikdörtgenin bir köşesi olan küçük dikdörtgenden oluşur.

(c) Dikdörtgenler ve dik üçgenler, Adım 2 ve 3 gereğince Pick formülünü sağlar. Her durumda parçaları $T$'ye, kafes noktaları arasındaki doğru parçaları boyunca birer birer yapıştırırız. Adım 1 gereğince üç çokgenden ikisi formülü sağladığında üçüncüsü de sağlar, bu yüzden her adımda formül daha büyük çokgenden, $T$ ile daha az parçanın birleşimine geçer. Sonunda $T$ için geçerli olur.
:::

::: solution exr:cgeo-windmill-code
3 ve 4 sayıları her küme için işe yarar. 100 kümelik bir çalıştırmada 2 ve 5 sayıları bir küme için başarısız oldu. 1 ve 6 sayıları kümelerin yaklaşık üçte birinde, 0 ve 7 sayıları ise hiçbirinde işe yaradı. 8 nokta ile $k = 3$, @prop:cgeo-windmill içindeki sayıdır. $k = 4$ için aynı ispat çalışır: @lem:cgeo-turn ispatında sayı $j$ ile $7 - j$ arasındaki her değeri alır ve hem 3 hem 4 bu iki sayının arasındadır. Bu yüzden her $q$ noktasının, $q$ üzerinden geçen doğrunun solunda 4 nokta bırakan bir yönü vardır ve ispatın geri kalanı değişmez. Aynı argüman, bir $k$ sayısının bir küme için ancak ve ancak her noktadan, solunda $k$ nokta bırakan bir doğru geçiyorsa işe yaradığını gösterir. $k \le 2$ ya da $k \ge 5$ için kümenin ortasına yakın bir noktanın böyle bir doğrusu olmayabilir ve o zaman bu nokta hiçbir zaman pivot olmaz. $k = 0$ ve $k = 7$ için @exr:cgeo-windmill-hull yalnızca örtünün köşelerinin pivot olduğunu gösterir, bu yüzden bu sayılar yalnızca 8 noktanın hepsi köşe olduğunda işe yarar.
:::

::: solution exr:cgeo-hull-code
Rastgele tohum 1 ile yapılan bir çalıştırma 6.0, 12.3, 18.7, 23.7 ve 30.9 köşe ortalamalarını verdi. $n$'nin her on katına çıkışı yaklaşık 6 köşe ekler, bu yüzden ortalama $\ln n$'nin bir katı gibi büyür. Bu kat $8/3$'e yakındır, çünkü $\frac{8}{3} \ln 10 \approx 6.1$. Noktaların çoğu örtünün içindedir ve köşeler onların küçük bir kısmıdır.
:::

::: hint exr:cgeo-chain-proof
Alt zincir için $j$ üzerinde tümevarım kullanın. En son okunan noktanın $x$ değeri en büyüktür, bu yüzden alt kısmın bir köşesidir. Eski zincirin bir $q$ noktası, ancak ve ancak yeni $r$ noktası $q$ ile zincirdeki sonraki noktasından geçen doğrunun üstündeyse alt kısmın köşesi olarak kalır. Kuralla çıkarılan noktaların tam olarak köşe olmaktan çıkanlar olduğunu ve zincirin bir uç parçasını oluşturduklarını gösterin. Üst zincir için resmi $180°$ çevirerek aynı argümanı kullanın.
:::

::: hint exr:cgeo-lattice-pentagon
İçinde kafes noktası olmayan dışbükey bir kafes beşgeni olduğunu varsayın ve alanı en küçük olanı alın. @eq:cgeo-pick gereğince alanlar $\frac{1}{2}$'nin katlarıdır, bu yüzden en küçüğü vardır. Güvercin yuvası ilkesi gereğince iki köşenin koordinatlarının pariteleri aynıdır, bu yüzden orta noktaları $M$ bir kafes noktasıdır. İki köşe komşu değilse $M$ beşgenin içindedir. Komşu $A$ ve $B$ iseler $A$'yı $M$ ile değiştirin ve yeni beşgenin dışbükey olduğunu, alanının daha küçük olduğunu ve içinde kafes noktası bulunmadığını gösterin.
:::

::: hint exr:cgeo-circle-three
Örtünün komşu iki köşesi $A$ ve $B$'yi alın, böylece öteki bütün noktalar $AB$ doğrusunun bir tarafında yer alır. Öteki her $C$ noktası için $ACB$ açısına bakın. Bu $2n + 1$ açının birbirinden farklı olduğunu ve $D$'nin, ancak ve ancak $ADB$ açısı $ACB$ açısından büyükse $A$, $B$, $C$ üzerinden geçen çemberin içinde olduğunu gösterin. Ortadaki açıya sahip $C$ noktasını alın.
:::

::: hint exr:cgeo-lines-triangles
Bir $\ell$ doğrusu sabitleyin. Öteki doğrulardan herhangi ikisinin kesişim noktaları arasından $\ell$'ye en yakın olan bir $P$ noktası alın. $P$ üzerinden geçen iki doğru, $\ell$ ile birlikte bir üçgen ayırır. Bu üçgenin içine giren bir doğrunun daha yakın bir kesişim noktası yaratacağını gösterin. Sayım için her üçgenin üç kenarı olduğunu not edin.
:::
