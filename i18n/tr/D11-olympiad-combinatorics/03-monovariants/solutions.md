---
title: Çözümler
source: content/D11-olympiad-combinatorics/03-monovariants/solutions.md
source_hash: "1cefac05"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:mono-one-way
1. 2\. satırın toplamı $-2$'dir; işaretini değiştirince satırlar $-1, 2$ ve $-3, 5$ olur, toplam 3 eder. Şimdi 1. sütunun toplamı $-4$'tür; işaretini değiştirince satırlar $1, 2$ ve $3, 5$ olur, toplam 11 eder. Toplamlar $-1$, $3$ ve $11$'dir ve süreç durur.
2. Sayıların toplamı bir değişmezdir, çünkü $a + b$ çıkar ve $a + b$ gelir. Tahtadaki sayıların adedi her hamlede 1 azalır, bu yüzden kesin bir monovaryanttır.
3. Kesin bir monovaryant için $s$'den $t$'ye giden her hamlede $f(t) \ne f(s)$ olur, bir değişmez için ise $f(t) = f(s)$ olur. İkisi aynı hamle için birlikte doğru olamaz.
:::

::: answer chk:mono-must-stop
1. Durumlar $1, 1, 1, 1, -3$, sonra $-2, 1, 1, -2, 3$, sonra $2, -1, 1, -2, 1$, sonra $1, 1, 0, -2, 1$, sonra $1, 1, -2, 2, -1$, sonra $1, -1, 2, 0, -1$, sonra $0, 1, 1, 0, -1$, sonra $-1, 1, 1, -1, 1$, sonra $1, 0, 1, -1, 0$, sonra $1, 0, 0, 1, -1$, sonra $0, 0, 0, 0, 1$ olur. Bu 10 adımdır. Toplam $S = 1$'dir ve $f$ değeri 32'den 2'ye düşer.
2. Durumlar pozitif gerçek sayılardır ve bir hamle $x$'i $x/2$'ye götürür. $f(x) = x$ fonksiyonu her hamlede kesin olarak azalır ve süreç hiç durmaz.
3. Yığın sayısı her hamlede 1 artar ve en çok $n$'dir. Bu yüzden süreç, $n$ eksi yığın sayısına uygulanan @thm:mono-stops ile durur. Yalnızca her yığında bir taş olduğunda, yani $n$ yığın olduğunda durur, bu yüzden her zaman tam olarak $n - 1$ hamle sürer.
:::

::: answer chk:mono-weights
1. 1\. satır için bir askeri ötekinin altına koyun ve alttaki yukarı atlasın. 2. satır için çizginin altındaki üst satırın $-1$, $0$, $1$ sütunlarındaki kareleri ve $-1$ sütununun altındaki kareyi kullanın. Alttaki asker komşusunun üzerinden atlayarak 1. satıra çıkar. 1. sütundaki asker 0. sütunun üzerinden sola atlayarak üst satırın $-1$ sütununa gelir. Bu asker 1. satırdaki askerin üzerinden yukarı atlar ve 2. satıra iner.
2. Çizginin altındaki üst satır artık 1 uzaklıktan başlar, bu yüzden yarı düzlemin ağırlığı $x \cdot \frac{1 + x}{(1 - x)^2} = x \cdot x^{-1} \cdot x^{-4} = x^{-4} \approx 6.85$ olur. Bu 1'den büyüktür, yani sonlu bir ordu 1'den çok ağırlıkta olabilir ve ispat bir çelişki vermez.
3. $x^2 + x^1$ ağırlığı çıkar ve $x^0 = 1$ gelir, ayrıca $x^2 + x = 1$'dir. Yani $W$ değişmez.
:::

::: answer chk:mono-lex
1. $(0, 9, 9) < (1, 4, 9) < (1, 5, 0) < (1, 5, 2)$.
2. 5 hamle için etiketi 3 olan topu etiketi 1 olan dört topla değiştirin ve onları teker teker çıkarın. 101 hamle için bunun yerine etiketi 1 olan 100 top koyun.
3. Her hamle ikiliyi sözlük sırasında düşürür, bu yüzden her koşu @thm:mono-lex-wellfounded ile durur. Bir sınır yoktur: $(1, 0)$'dan $(0, N)$'ye gidin, sonra herhangi bir $N$ için $N$ hamle daha mümkündür.
:::

::: answer chk:mono-how-long
1. THH'den: THH, TTH, HTH, HHH, HHT, HTT, TTT; bu 6 adımdır. $C' = \mathrm{TH}$ için $\overline{C'}$ satırı yine TH'dir ve TH, HH, HT, TT koşusuyla $L(\mathrm{TH}) = 3$'tür, bu yüzden formül $3 + 3 = 6$ verir. HTHT'den: HTHT, HHHT, HHTT, HTTT, TTTT; bu 4 adımdır.
2. $\operatorname{inv}(p) = 6 = \binom42$ olması, her yer çiftinin bir inversiyon olduğu anlamına gelir. Yani sayılar soldan sağa azalır ve satır $4, 3, 2, 1$'dir.
3. $E_1 = \frac12$ ve $E_2 = E_1 + 1 = \frac32$'dir. TT, TH, HT, HH başlangıçları sırasıyla 0, 3, 1 ve 2 adım sürer; ortalama $\frac64 = \frac32$'dir.
:::

::: answer chk:mono-where-it-ends
1. ABABBABA, BBABAABA, AABBABBA, AAABBBBA, BBBBAAAA; blok sayıları sırasıyla 7, 6, 5, 3 ve 2'dir.
2. AABBAABB, BBAABBAA olur ve sonra yine AABBAABB'ye döner. $n = 5$ ve $k = 9$ ile: AAABBBAABB, BBAAABBBAA, AABBAAABBB, BBBAABBAAA ve sonra yine AAABBBAABB.
3. $X$ bloğu ayrılır ve iki komşusu birleşir, bu yüzden $c$ 2 azalır. Önde $X$ ya ilk bloğa katılır ya da yeni bir blok olarak kalır, bu yüzden $c$ bu kez 0 daha azalır ya da 1 artar. Toplamda $c$ 2 ya da 1 azalır. Bir blok önde yalnızca bir başka bloğa katılabilir, bu yüzden $c$ hiçbir zaman 3 azalmaz.
:::

## Alıştırmalar

::: solution exr:mono-ht
$i < j$ olacak şekilde, $i$ yerinde H ve $j$ yerinde T bulunan yer çiftlerini sayın. $i$ ve $i + 1$ yerlerindeki bir hamle $(i, i + 1)$ çiftini ortadan kaldırır. Başka herhangi bir $k$ yeri için, $k$'yi $i$'ye ve $i + 1$'e bağlayan çiftler paralarını birbiriyle değiş tokuş eder, bu yüzden sayıları değişmez. Yani her hamle sayıyı tam olarak 1 düşürür. Süreç, hiçbir H'nin doğrudan bir T'nin önünde durmadığında, yani satır önce bütün T'ler sonra bütün H'ler olduğunda durur ve o zaman sayı 0'dır. Bu yüzden her koşu tam olarak başlangıçtaki sayı kadar hamle sürer.
:::

::: solution exr:mono-signs-run
2\. satırın toplamı $-1$'dir; işaretini değiştirince toplam 1 olur. Sonra 2. sütunun toplamı $-2$'dir; işaretini değiştirince satırlar $2, 3, 1$ ve $1, -1, -1$ olur, toplam 5 eder. Sonra 2. satırın toplamı $-1$'dir; işaretini değiştirince satırlar $2, 3, 1$ ve $-1, 1, 1$ olur, toplam 7 eder, satır toplamları 6 ve 1, sütun toplamları 1, 4 ve 2 olur. Toplamlar $-1, 1, 5, 7$'dir. Burada $A = 9$ ve $T_0 = -1$'dir, yani sınır 5 hamledir ve süreç 3 hamle sürer.
:::

::: solution exr:mono-pentagon-run
Durumlar $-1, 0, 0, 2, 0$, sonra $1, -1, 0, 2, -1$, sonra $0, 1, -1, 2, -1$, sonra $0, 0, 1, 1, -1$, sonra $-1, 0, 1, 0, 1$, sonra $1, -1, 1, 0, 0$, sonra $0, 1, 0, 0, 0$ olur. $f$ değerleri 14, 12, 10, 8, 6, 4 ve 2'dir. Burada $S = 1$'dir ve her adım $y = -1$ sayısında işler, bu yüzden her adım $f$'yi $2 \cdot 1 \cdot 1 = 2$ düşürür; değerler de bunu gösterir.
:::

::: solution exr:mono-bag-which
Top sayısı artabilir: etiketi 3 olan bir top etiketi 2 olan on topa dönüşebilir. Etiketlerin toplamı da artabilir. $c_3$ sayısı hiçbir zaman artmaz ama etiketi 2 ya da 1 olan bir top çıktığında aynı kalır, bu yüzden her hamlede azalmaz. $(c_3, c_2, c_1)$ listesi, Kısım 4'ün gösterdiği gibi, sözlük sırasında her hamlede azalır.
:::

::: solution exr:mono-conway-rows
$r$. satırdaki bir hedef için, $T$'nin sütunundaki çizginin altındaki üst satırın karesinin uzaklığı $r$'dir ve Kısım 3'teki hesap $x^r (1 + x)/(1 - x)^2 = x^r \cdot x^{-1} \cdot x^{-4} = x^{r - 5}$ ağırlığını verir. 4, 3, 2 ve 1. satırlar için bu değerler $x^{-1} \approx 1.618$, $x^{-2} \approx 2.618$, $x^{-3} \approx 4.236$ ve $x^{-4} \approx 6.854$'tür. Her biri 1'den büyüktür, bu yüzden büyük sonlu bir ordunun ağırlığı en az 1 olabilir ve monovaryant bir çelişki vermez. Gerçekten de 20, 8, 4 ve 2 askerlik ordular bu satırlara ulaşır.
:::

::: solution exr:mono-parliament
Üyeleri herhangi bir biçimde iki kamaraya ayırın ve $E$, aynı kamarada bulunan düşman çiftlerinin sayısı olsun. Bir üyenin aynı kamarada en az iki düşmanı varsa, o üyenin öbür kamarada en çok bir düşmanı vardır. Üyeyi öbür kamaraya taşıyın. Bu üyeyi içeren düşman çiftlerinin aynı kamarada olanları en az 2'den en çok 1'e iner ve başka hiçbir çift değişmez. Yani $E$ en az 1 azalır. $E$ bir doğal sayı olduğu için bu, @thm:mono-stops ile yalnızca sonlu kez olabilir. Süreç durduğunda her üyenin aynı kamarada en çok bir düşmanı vardır.
:::

::: solution exr:mono-sort-any
$a$ $i$ yerinde, $b$ $j$ yerinde olsun; $i < j$ ve $a > b$ olsun. $(i, j)$ çifti, takastan önce bir inversiyondur, sonra değildir. $i$ ile $j$ arasındaki aralığın dışındaki bir $k$ yeri için, $k$'yi $i$'ye ve $j$'ye bağlayan çiftler değerlerini birbiriyle değiş tokuş eder, bu yüzden aynı sayıyı verir. $i$ ile $j$ arasındaki, değeri $v$ olan bir $k$ yeri için: $v > a$ ya da $v < b$ ise $(i, k)$ ve $(k, j)$ çiftleri önce bir, sonra bir inversiyon verir. $b < v < a$ ise önce iki, sonra hiç inversiyon vermez. Yani inversiyon sayısı, 1 artı arada kalan $b$ ile $a$ arasındaki değerlerin sayısının iki katı kadar, yani en az 1 azalır. @thm:mono-stops ile süreç durur.
:::

::: solution exr:mono-gcd-lcm
$g = \gcd(a, b)$ ve $l = \operatorname{lcm}(a, b)$ olsun, böylece $gl = ab$ olur. Hiçbir sayı ötekini bölmez, bu yüzden $g < a$ ve $g < b$'dir. O zaman
$$ (a - g)(b - g) = ab - g(a + b) + g^2 = g(l + g - a - b) > 0 , $$
yani $g + l > a + b$'dir ve tahtadaki sayıların toplamı her hamlede en az 1 artar. $M$, başlangıçtaki sayıların en küçük ortak katı olsun. Başlangıçtaki her sayı $M$'yi böler ve $a$ ile $b$ $M$'yi bölüyorsa, onların en büyük ortak böleni ve en küçük ortak katı da $M$'yi böler. Yani tahtadaki her sayı her zaman $M$'yi böler. Tahtadaki sayıların adedi $N$ değişmez, bu yüzden toplam en çok $NM$'dir. Her adımda artan ve en çok $NM$ olan bir tam sayı yalnızca sonlu kez artabilir, bu yüzden süreç durur.
:::

::: solution exr:mono-lex-words
Azalan bir zincirde uzunluklar hiç artmaz, bu yüzden zincirin bütün kelimeleri ilk kelimenin $\ell$ uzunluğundan büyük olamaz. Uzunluğu 1'den $\ell$'ye kadar olan yalnızca $2 + 4 + \dots + 2^\ell$ kelime vardır ve azalan bir zincirin kelimeleri hep farklıdır, bu yüzden zincir sonludur. “Bir ba'yı ab ile değiştirin” hamlesi uzunluğu korur ve iki kelimenin ilk farklı olduğu yer eski b'nin yeridir, orası a olur. Yani kelime sırada düşer ve süreç durur.
:::

::: solution exr:mono-oslo-small
Satırlar AABB, ABAB, ABBA, BAAB, BABA ve BBAA'dır ve hedef AABB ya da BBAA'dır. $k = 1$ için ABAB satırı hiç değişmez, çünkü ilk parası tek başına bir bloktur; yani $k = 1$ olmaz. $k = 2$ için her satır işe yarar: ABAB, BAAB'ye ve sonra AABB'ye gider; ABBA, BBAA'ya gider; BAAB, AABB'ye gider; BABA, ABBA'ya ve sonra BBAA'ya gider. $k = 3$ için her satır bir hamlede işe yarar. $k = 4$ için ABAB, BABA'ya gider, sonra yine ABAB'ye döner ve bu sonsuza kadar sürer, yani $k = 4$ olmaz. Dolayısıyla iyi değerler $k = 2$ ve $k = 3$'tür; bunlar @prop:mono-oslo içindeki $n \le k \le \lceil 3n/2 \rceil = 3$ değerleridir.
:::

::: solution exr:mono-process-code
Her $n$ için, `Total`'ın yaptığı gibi $2^n$ başlangıcın üzerinde döngü kurun ve `Steps` değerinin en büyüğünü ve ona ulaşan başlangıçları saklayın. Program en büyük değeri $n(n + 1)/2$ olarak bulur ve ona tek bir başlangıç ulaşır: H, TH, THH, TTHH, TTHHH, TTTHHH ve böyle devam eder; $\lfloor n/2 \rfloor$ tane T'nin ardından $\lceil n/2 \rceil$ tane H gelir. Beşgen için, bileşenleri $-4$'ten $4$'e kadar olan en uzun koşu, hep ilk negatif sayıda, 36 adım sürer. Yirmi başlangıç bunu verir; bunlar arasında $S = 1$ ve $f = 226$ olan $4, 4, 1, -4, -4$ vardır, bu yüzden @prop:mono-pentagon sınırı 113 adımdır.
:::

::: solution exr:mono-lean
`fun t s => step s t` bağıntısını alın; bu, $t$'nin $s$'den sonra geldiğini söyler. Bu bağıntı, ℕ sıralamasının `f` altındaki ters görüntüsü olarak iyi temelli olan `fun t s => f t < f s` bağıntısının içinde yer alır; Mathlib bunu `InvImage.wf f wellFounded_lt` olarak verir ve `Subrelation.wf` onu daha küçük bağıntıya geçirir. Sonsuz bir `s` koşusu, her terimi öncekiyle ilişkili bir dizi verir ve `WellFounded.not_rel_apply_succ`, iyi temelli bir bağıntının böyle bir diziye sahip olmadığını söyler. İkililer için `Mathlib/Order/RelClasses.lean` içindeki `Prod.Lex.instWellFounded` örneği, iki iyi temelli bağıntının sözlük sırasının iyi temelli olduğunu söyler.
:::

::: solution exr:mono-ngon
Köşeleri $m$ modülünde numaralayın ve adım 0 köşesinde işlesin; $x_0 = y$ olsun. Adım $-1$ ve $1$ köşelerine $y$ ekler ve $y$'yi $-y$ ile değiştirir. Yayları sınıflayın.

- $-1$, $0$, $1$ köşelerinin hiçbirini ya da üçünü birden içeren bir yay toplamını korur, çünkü $y - 2y + y = 0$.
- $\{0\}$ yayının toplamı önce $y$, sonra $-y$'dir; mutlak değerleri aynıdır.
- $1 \le j \le m - 2$ için, 0'dan $j$'ye giden yay ile 1'den $j$'ye giden yay toplamlarını birbiriyle değiş tokuş eder. 1'den $j$'ye köşelerin toplamı $R$ ise, önce bunlar $y + R$ ve $R$'dir; sonra $-y + (R + y) = R$ ve $R + y$ olur.
- Aynı biçimde, 0'da biten ve $-1$'i içeren yaylar, 0 köşesi olmayan aynı yaylarla toplamlarını değiş tokuş eder.
- 0 dışındaki bütün köşelerin yayı hem $-1$'i hem $1$'i içerir, 0'ı içermez; toplamı $S - y$'den $S - y + 2y = S + y$'ye gider.

Her yay bu gruplardan tam olarak birindedir, bu yüzden mutlak değerler önce ve sonra aynıdır; yalnızca $\lvert S - y \rvert = S - y$ değeri $\lvert S + y \rvert$ olur. Yani $g$, $(S - y) - \lvert S + y \rvert$ kadar azalır. $S + y \ge 0$ ise bu $-2y \ge 2$'dir, $S + y < 0$ ise $2S \ge 2$'dir. $g$ bir doğal sayı olduğu için süreç @thm:mono-stops ile durur.
:::

::: solution exr:mono-ducci
İlk adımdan sonra dört sayı da en az 0'dır. $a, b \ge 0$ için $\lvert a - b \rvert \le \max(a, b)$ olur, bu yüzden o andan sonra en büyük sayı $M$ hiç artmaz.

2 modülünde $\lvert a - b \rvert \equiv a + b$'dir. Yani 2 modülünde bir adım $(a, b, c, d)$'yi $(a + b, b + c, c + d, d + a)$'ya götürür. İki adım $(a + c, b + d, a + c, b + d)$ verir, üç adım $a + b + c + d$'nin dört kopyasını verir ve dört adım $2(a + b + c + d) \equiv 0$'ın dört kopyasını verir. Yani dört adımdan sonra bütün sayılar çifttir.

Dört sayı da çiftse, diyelim $2a', 2b', 2c', 2d'$, bunlardan atılan adımlar $a', b', c', d'$'den atılan adımların iki katıdır. Son paragrafı yarılara uygularsak, dört adım daha sonra bütün sayılar 4'e bölünür ve $4j$ adımdan sonra hepsi $2^j$'ye bölünür. $2^j > M$ olduğunda, 0 ile $M$ arasında olan ve $2^j$'ye bölünen sayıların hepsi 0'dır.
:::

::: solution exr:mono-bath-max
$M_n$, $n$ para için $L$'nin en büyük değeri olsun. @prop:mono-bath ile, T ile biten bir başlangıç için $L(C'\mathrm{T}) = L(C') \le M_{n-1}$'dir ve H ile biten bir başlangıç için $L(C'\mathrm{H}) = L(\overline{C'}) + n \le M_{n-1} + n$'dir. $C'$ bütün satırlar üzerinde dolaşırken $\overline{C'}$ de dolaşır, bu yüzden bazı $C'$ için eşitlik sağlanır. Dolayısıyla $M_n = M_{n-1} + n$ olur ve $M_1 = 1$ ile $M_n = n(n + 1)/2$ bulunur.

Tek bir $U_{n-1}$ başlangıcının $M_{n-1}$'e ulaştığını varsayın. T ile biten bir başlangıç en çok $M_{n-1} < M_n$ verir. $C'\mathrm{H}$ başlangıcı $M_n$'ye tam olarak $\overline{C'} = U_{n-1}$ olduğunda, yani $C' = \overline{U_{n-1}}$ olduğunda ulaşır. Yani $M_n$'ye ulaşan tek başlangıç $U_n = \overline{U_{n-1}}\,\mathrm{H}$'dir. $U_1 = \mathrm{H}$'den TH, THH, TTHH, sonra $U_5 = \mathrm{TTHHH}$ ve $U_6 = \mathrm{TTTHHH}$ elde edilir.
:::

::: solution exr:mono-signs-real
Toplam yine her hamlede artar ama artış çok küçük olabilir, bu yüzden başka bir yoldan düşünürüz. Bir hamle yalnızca işaretleri değiştirir, bu yüzden her eleman her zaman başlangıçtaki değerinin $\pm$ halidir. Bu yüzden $mn$ elemanlı bir tablonun en çok $2^{mn}$ durumu vardır. $T$ toplamı her hamlede kesin olarak artar, bu yüzden hiçbir durum iki kez gelmez ve süreç $2^{mn}$'den az hamle sonra durur. Durduğunda hiçbir satırın ve hiçbir sütunun toplamı negatif değildir. Son tablo, bazı satır ve sütunların işaretleri değiştirilmiş başlangıç tablosudur ve bu ikinci iddiayı ispatlar.
:::

::: hint exr:mono-bulgarian
Yığınları en büyükten başlayarak sıralayın ve $i$. yığını $1, 2, \dots$ yüksekliklerinde bir kart sütunu olarak çizin. $i$. yığındaki ve $j$ yüksekliğindeki karta $i + j$ enerjisini verin. Sıralamadan önce bir hamle yeni yığını başa koyar ve öbür yığınları bir yer sağa kaydırır; her kartın enerjisini koruduğunu gösterin. Sıralama toplam enerjiyi yalnızca düşürebilir, bu yüzden enerji, sabitlenen bir monovaryanttır. Enerji artık değişmediğinde hiçbir sıralama kart taşımaz ve $i + j$ değeri aynı olan kartlar köşegenleri etrafında bir çark gibi döner. $n = 1 + 2 + \dots + k$ iken tam köşegenlerin dolu olması gerektiğini gösterin; bu, $k, k - 1, \dots, 1$ bölüntüsüdür.
:::
