---
title: Aralık ne kadar büyüktür?
source: content/C7-combinatorial-optimization/12-travelling-salesman/07-trsp-gap.md
source_hash: "07a9123b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Birbirine yakın iki sayımız, $\operatorname{sub} \le \operatorname{opt}$, ve en çok $\frac32 \operatorname{sub}$'a mal olan bir turumuz var. Önümüzde iki soru duruyor. $\operatorname{opt}$, $\operatorname{sub}$'dan ne kadar uzak olabilir? Algoritmanın turu ne kadar kötü olabilir? Her soru için bir örnek ailesi çizeriz.

## Üç uzun yol

@ex:trsp-prism içindeki prizmayı alın ve uzatın. İki üçgen, her birinin $k$ ayrıtı olan üç yolla birleştirilir. Bütün ayrıtların uzunluğu 1'dir. $k = 1$ için bu, 6 köşeli prizmadır; $k = 3$ için @fig:trsp-gap içindeki gibi 12 köşe vardır. İkincisinin bütün köşelerinden geçip geri dönmeyi deneyin. 12'den çok adıma ihtiyacınız olacak.

::: proposition prop:trsp-gap-example (Aralık neredeyse 4/3'tür) {lean="none: Mathlib has no linear programs over graphs; checked by the Go tests for k = 1, 2, 3"}
$k \ge 1$ olsun. $G_k$, $a_1 a_2 a_3$ ve $b_1 b_2 b_3$ üçgenlerinden ve $a_i$'den $b_i$'ye giden, her birinin $k$ ayrıtı olan ve başka ortak köşesi bulunmayan üç $P_i$ yolundan oluşan çizge olsun. $c(uv)$, $G_k$'de $u$'dan $v$'ye bir yolun en küçük ayrıt sayısı olsun. O zaman $n = 3k + 3$ köşe için şunlar geçerlidir:
$$ \operatorname{sub} = 3k + 3 \qquad \text{ve} \qquad \operatorname{opt} = 4k + 2 . $$
Demek ki $\operatorname{opt} / \operatorname{sub}$ oranları $k \to \infty$ için $\frac43$'e yaklaşır.
:::

::: proof
İki değerin her biri için iki sınır gösteririz. *Gevşetme en az $3k + 3$'tür.* Her çift en az 1'e mal olur ve her çözüm için $x(E) = n$'dir. Demek ki $cx \ge n = 3k + 3$'tür.

*Gevşetme en çok $3k + 3$'tür.* Yolların $3k$ ayrıtında $x_e = 1$, üçgenlerin altı ayrıtında $x_e = \frac12$, başka yerlerde 0 olsun. Maliyet $3k + 3$'tür. Dereceler 2'dir: bir yolun içindeki bir köşede $1 + 1$, bir yolun ucunda $1 + \frac12 + \frac12$ vardır. $\emptyset \neq U \subsetneq V$ olsun. $\delta(U)$, yolların iki ayrıtını içeriyorsa $x(\delta(U)) \ge 2$'dir.

$\delta(U)$'nun yolların tam olarak bir ayrıtını, diyelim $P_1$'in bir ayrıtını, içerdiğini varsayın. O zaman $a_1$ ile $b_1$ farklı taraflardadır, oysa $a_2, b_2$ aynı taraftadır ve $a_3, b_3$ de aynı taraftadır. Demek ki ya üç $a_i$ ya da üç $b_i$ hep birlikte aynı tarafta değildir. Bu üçgenin kesimde, toplamı 1 olan iki ayrıtı vardır. Yolun ayrıtıyla birlikte bu en az 2 verir.

$\delta(U)$'nun yolların hiçbir ayrıtını içermediğini varsayın. O zaman her yol bir taraftadır. İki taraf da boş değildir, dolayısıyla her üçgende iki ayrıt kesimdedir. Toplam $1 + 1 = 2$'dir. Demek ki $x$, @eq:trsp-subtour programının bir çözümüdür.

*$4k + 2$'lik bir tur.* $P_3$'ün bir $f$ ayrıtını çıkarın; öyle ki yol, $a_3$'teki ve $b_3$'teki birer parçaya ayrılsın. $a_1$'den $P_1$ boyunca $b_1$'e ve $b_3$'e yürüyün. $b_3$'teki parça boyunca gidip dönün, $b_2$'ye geçin ve $P_2$ boyunca $a_2$'ye ve $a_3$'e gidin. $a_3$'teki parça boyunca gidip dönün ve sonra $a_1$'e gidin. Bu $2k + 2(k - 1) + 4 = 4k + 2$ adım kullanır ve bütün köşeleri ziyaret eder. @prop:gopt-metric-closure gereğince maliyeti en çok bu kadar olan bir tur vardır.

*Hiçbir tur daha kısa değildir.* Aynı önerme gereğince bir en iyi tur, $G_k$'de bütün köşelerden geçen ve $\operatorname{opt}$ adımı olan bir $W$ kapalı yürüyüşü verir. $m_e$, $W$'nin $e$ ayrıtını kullanma sayısı olsun ve her ayrıtın $m_e$ kopyasını alın. Bu $H$ çoklu çizgesi bağlantılıdır, bütün köşeleri içerir ve dereceleri çift sayıdır. Bir $m_e \ge 3$ ise iki kopyayı çıkarın. O zaman $H$ hâlâ bağlantılıdır, dereceleri hâlâ çift sayıdır ve $H$ küçülmüştür. Demek ki bütün $m_e$'lerin 0, 1 ya da 2 olduğunu varsayabiliriz. $H$'nin en az $4k + 2$ ayrıtı olduğunu gösteriyoruz.

Bir yolun bir iç köşesinin yalnızca iki komşusu vardır, dolayısıyla iki ayrıtının $m_e$ sayılarının toplamı çift sayıdır. Demek ki bir yol üzerindeki $m_e$'lerin ya hepsi tek sayı ya da hepsi çift sayıdır. Yola buna göre *tek yol* ya da *çift yol* deyin. Her yoldan birer ayrıt birlikte $G_k$'nin bir kesimini verir ve $H$'nin her kesimde çift sayıda ayrıtı vardır. Demek ki tek yolların sayısı 0 ya da 2'dir. Bir tek yol $k$'ye mal olur. Bir çift yolda $m_e \in \{0, 2\}$'dir. Ayrıtlarının en çok birinde $m_e = 0$'dır, çünkü aksi hâlde böyle iki ayrıtın arasındaki köşelerin bağlantısı kesilir. Demek ki bir çift yol en az $2k - 2$'ye, $m_e = 0$ olan ayrıtı yoksa $2k$'ye mal olur.

*Durum 1: iki tek yol,* diyelim $P_1$ ve $P_2$. $a_i$'lerin üçgeninde $a_1$ köşesi kendi yolundan 1 ayrıt alır, dolayısıyla $H$'de tek sayıda, en az bir, üçgen ayrıtı vardır. Aynısı $a_2$, $b_1$ ve $b_2$ için de doğrudur. $P_3$'ün $m_e = 0$ olan ayrıtı yoksa $H$'nin en az $2k + 2k + 1 + 1 = 4k + 2$ ayrıtı vardır. $P_3$'ün böyle bir ayrıtı varsa $a_3$ ve $P_3$'ün ondaki parçası, kalanına yalnızca üçgen yoluyla bağlıdır. Demek ki $a_3$'ün en az bir üçgen ayrıtı ve çift sayıda üçgen ayrıtı, dolayısıyla en az iki üçgen ayrıtı vardır. Üçgen derecelerinin toplamı en az $1 + 1 + 2 = 4$'tür, dolayısıyla $a_i$'lerde en az iki üçgen ayrıtı vardır; $b_i$'lerde de öyledir. Toplam en az $2k + (2k - 2) + 4 = 4k + 2$'dir.

*Durum 2: bütün yollar çift yoldur.* $z$, $m_e = 0$ olan bir ayrıtı bulunan yolların sayısı olsun. $z = 3$ için bu ayrıtlar $H$'nin hiçbir ayrıtını içermeyen bir kesim oluşturur ve bu olanaksızdır. $z = 0$ için toplam en az $6k \ge 4k + 2$'dir. $z = 1$ ya da $z = 2$ için, böyle bir ayrıtı olan bir yol iki ucunda da üçgen ayrıtlarına ihtiyaç duyar. Burada bütün üçgen dereceleri çift sayıdır, dolayısıyla her üçgenin $H$'de en az iki ayrıtı vardır. Toplam en az $6k - 2z + 4 \ge 6k \ge 4k + 2$'dir.
:::

::: figure fig:trsp-gap {fig=c7-trsp-gap width=0.95}
12 köşeli $G_3$ çizgesi. (a) Gevşetmenin çözümü: yolların kalın ayrıtlarında 1, üçgenlerin kesikli ayrıtlarında $\frac12$. Değer 12'dir. (b) Bütün köşelerden geçen, 14 adımlık bir en kısa kapalı yürüyüş. Paralel çizgi çiftleri, iki kez kullandığı ayrıtlardır. Ortadaki yolun bir ayrıtı kullanılmaz.
:::

$k = 1$ için iki değer de 6'dır: prizmanın çizgesinde bir tur vardır. $k = 2$ için 9 ve 10, $k = 3$ için 12 ve 14'tür; son oran $\frac76$'dır. Testlerin programları aynı değerleri bulur. Kısım 12.3'ün algoritması bu üç çizge için 7, 11 ve 15 uzunluklarını döndürür.

## Sanı

Demek ki alt tur eleme gevşetmesinin tam sayılılık aralığı en az $\frac43$'tür ve @thm:trsp-milestone gereğince en çok $\frac32$'dir. Nerededir? *4/3 sanısı* onun $\frac43$ olduğunu söyler. 27 Aralık 2026'da hakemli literatürde bu soru açıktı. En iyi üst sınır $\frac32$'nin yalnızca çok küçük bir sayı kadar altındadır (Kısım 12.9).

Bazı durumlar bilinmektedir. Her köşesinde üç ayrıt olan ve hiçbir ayrıtı köprü olmayan birim uzunluklu çizgeler için en çok $\frac43 n$ adımlık bir tur vardır [@boydsitters2014; @momkesvensson2016]. Bunu @exr:trsp-cubic alıştırmasında ispatlarsınız. Sanı, gevşetmenin bir en iyi çözümünün 0 olmayan en çok $n + 6$ elemanı varsa da doğrudur [@villa2026]. $G_k$ çizgesi için $x$ çözümünün böyle $3k + 6 = n + 3$ elemanı vardır, dolayısıyla bu durum örneğimizi içerir.

## En kötü hâliyle algoritma

Yukarıdaki üç çizgede algoritmanın cevabı en iyi turdan yalnızca bir adım uzundur. $\frac32$ kadar kötü olabilir mi? Bunun için ağaç neredeyse bir tur kadar pahalı olmalı ve eşleme neredeyse yarım tura mal olmalıdır. Sonraki örnek ikisini de yapar. İki yanında ağaçlar olan bir yoldur ve $v_0, v_1, v_2, \dots$ dönüşümlü olarak solda ve sağda duran ağaçlardır.

::: proposition prop:trsp-tight (3/2 oranına limitte ulaşılır) {lean="none: the statement is about an algorithm; checked by the Go tests for k from 2 to 12"}
$k \ge 2$ olsun, $V = \{v_0, v_1, \dots, v_{2k}\}$ olsun ve $c(v_i v_j) = \lceil \lvert i - j \rvert / 2 \rceil$ olsun.

1. Bu maliyetler üçgen eşitsizliğini sağlar ve $\operatorname{opt} = 2k + 1$'dir. @alg:trsp-christofides, 1 numaralı adımda bir beraberliği kötü biçimde bozarsa $3k$ maliyetli bir tur döndürebilir.
2. $0 < \varepsilon \le 1$ olsun ve $\lvert i - j \rvert \ge 2$ olan her çiftin maliyetine $\varepsilon$ ekleyin. Üçgen eşitsizliği hâlâ geçerlidir, algoritma her çalıştırmada $3k + \varepsilon$ maliyetli bir tur döndürür ve $\operatorname{opt} \le 2k + 1 + (2k - 1) \varepsilon$'dur.
:::

::: proof
*Üçgen eşitsizliği.* $a, b \ge 0$ tam sayıları için $\lceil \frac{a + b}{2} \rceil \le \lceil \frac a2 \rceil + \lceil \frac b2 \rceil$'dir. Üç köşe verilmiş olsun. Numaralarının en büyük farkı öbür iki farkın toplamıdır. Demek ki üç maliyetin en büyüğü en çok öbür ikisinin toplamıdır ve kontrol edilecek yalnızca bu eşitsizlik vardır. $\varepsilon$ ile sol yan, $a + b \ge 2$ ise $\varepsilon$ kadar büyür. $a \ge 2$ ya da $b \ge 2$ ise sağ yan da en az $\varepsilon$ kadar büyür. $a = b = 1$ ise eşitsizlik $1 + \varepsilon \le 2$'dir.

*Optimum.* $v_0, v_2, v_4, \dots, v_{2k}, v_{2k-1}, v_{2k-3}, \dots, v_1$ turu çift numaralardan gider ve tek numaralardan döner. Adımlarının farkları 2 ve 1'dir, dolayısıyla $2k + 1$ adımın her biri 1'e mal olur. Bir turun hiçbir adımı daha azına mal olmaz. $\varepsilon$ ile bu turun farkı 1 olan iki adımı vardır: $v_{2k}$'den $v_{2k-1}$'e ve $v_1$'den $v_0$'a. Öbür $2k - 1$ adım $1 + \varepsilon$'a mal olur.

*Algoritma.* Bir kapsayan ağacın $2k$ ayrıtı vardır ve en az $2k$'ye mal olur. $v_0, v_1, \dots, v_{2k}$ zikzak yolunun maliyeti budur. $\varepsilon$ ile bu yol tek en ucuz ağaçtır, çünkü öbür bütün çiftler en az $1 + \varepsilon$'a mal olur. Derecesi tek sayı olan köşeleri $v_0$ ve $v_{2k}$'dir. Eşlemenin bir ayrıtı vardır: maliyeti $k$ ya da $k + \varepsilon$ olan $v_0 v_{2k}$. Yol ve bu ayrıt, bütün köşelerden geçen bir döngü oluşturur. Demek ki Euler devresi zaten bir turdur ve kestirmeler hiçbir şeyi değiştirmez. Tur $3k$'ye ya da $3k + \varepsilon$'a mal olur.
:::

$k = 4$ için optimum 9, cevap 12'dir. $3k / (2k + 1)$ oranı $\frac32$'ye yaklaşır. Bunu @thm:trsp-christofides teoreminin $n = 2k + 1$ için sınırıyla karşılaştırın:
$$ \Bigl( \frac32 - \frac{1}{2k + 1} \Bigr)(2k + 1) = 3k + \frac12 . $$
Demek ki vaat bu $n$'ler için yalnızca yarım birim fazladır. Daha iyi hiçbir çözümleme bu algoritmaya $\frac32$'nin altında bir oran veremez. Daha iyi bir oran başka bir algoritma gerektirir.

Bu ailede $\operatorname{sub} = \operatorname{opt}$'tur, çünkü gevşetmenin her çözümü en az $n$'ye mal olur. Demek ki burada sınır kusursuzdur, algoritma ise kötüdür. $G_k$ ailesinde durum tersinedir: turlar iyidir, sınır ise zayıftır.

::: pitfall pit:trsp-worst-case (En kötü durum olağan durum değildir)
Şerit, algoritmaya karşı kurulmuştur. Kısım 12.9'un 40 rastgele noktası için tur $\operatorname{sub}$'dan $\%8$ uzundur ve Kısım 12.3'teki gibi küçük değişiklikler onu iyileştirir. Bir oran, en kötü girdi için bir vaattir. Pazartesi sabahı ne göreceğinizi söylemez.
:::

::: check chk:trsp-gap
1. $G_2$'nin 9 köşesinden geçen 10 adımlık bir kapalı yürüyüş çizin.
2. Bütün dereceleri çift sayı olan bağlantılı bir çizgenin neden her kesimde çift sayıda ayrıtı vardır?
3. $k = 2$ için, zikzak yolun eşleme ayrıtıyla birlikte beş maliyetini ve en iyi turun beş maliyetini yazın.
4. $G_k$ ailesinde hangi $k$'ler için $\operatorname{opt}/\operatorname{sub} \ge 1.3$'tür?
:::
