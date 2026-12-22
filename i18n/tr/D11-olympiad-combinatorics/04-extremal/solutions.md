---
title: Çözümler
source: content/D11-olympiad-combinatorics/04-extremal/solutions.md
source_hash: "5869cfe4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:xtr-largest
1. İspat, en büyük sayının iki komşusu olduğunu ve onların ortalaması olduğunu söylerken çemberi kullanır. Bir sırada bu, iki uçtaki sayılar için başarısız olur ve sayıların eşit olması gerekmez: $1, 2, 3$ sırasında $2 = (1 + 3)/2$ olur. En büyük sayı olan 3 bir uçta durur ve ispat orada hiçbir şey söylemez.
2. Köşe sayısı sonludur, bu yüzden bir $v$ köşesi en büyük $M$ sayısını taşır. Komşuları en çok $M$ olan sayılar taşır ve ortalamaları $M$'dir, bu yüzden hepsi $M$ taşır. Çizge bağlantılıdır, bu yüzden bir yol $v$'yi herhangi bir köşeye bağlar ve $M$ yol boyunca ilerler.
3. Pozitif rasyonel sayılar kümesi: her $q$ için $q = \frac q3 + \frac{2q}3$ olur ve $q$, $\frac q3$, $\frac{2q}3$ üç farklı sayıdır.
:::

::: answer chk:xtr-graphs
1. $v_2$ komşusu, uzunluğu 3 olan $v_0 v_1 v_2$ döngüsünü kapatır. Çizgenin yedi köşenin hepsinden geçen daha uzun bir döngüsü vardır: $v_0 v_1 v_2 v_3 v_5 v_6 v_4 v_0$. @prop:xtr-long-cycle yalnızca bir alt sınır verir.
2. Her köşenin bir komşusu vardır, bu yüzden çizgenin bir ayrıtı vardır ve bir ayrıt, tek ayrıtlı bir yoldur. Tek bir ayrıt ya da herhangi bir ağaç için $\delta = 1$ olur ve döngü yoktur.
3. Tek bir ayrıt: iki ucunun derecesi 1'dir ve her birinin tek komşusu diğeridir, bu yüzden ortak komşuları yoktur.
:::

::: answer chk:xtr-geometry
1. $A$ ve $B$'yi kısa bir kenarın iki ucuna, $C$ ve $D$'yi diğer kısa kenarın iki ucuna koyun. Dört kişiyi, altı uzaklığın hepsi farklı olacak şekilde biraz kaydırın. O zaman $A$ ve $B$ birbirine atar, $C$ ve $D$ de öyle. Herkes vurulur.
2. İki köşegenin her biri üç nokta taşır: iki köşe ve merkez. Dört kenarın her biri iki nokta taşır ve bunlar sıradan doğrulardır. Toplam altı doğru vardır.
3. $m$ doğrusu $S$'nin iki noktası olan $P$ ve $A$'dan geçer, bu yüzden $S$'nin bir doğrusudur. $B$ noktası $S$ içindedir ve $m$ üzerinde değildir. Demek ki $(B, m)$, bir nokta ile o noktayı içermeyen bir doğrudan oluşan bir ikilidir.
:::

::: answer chk:xtr-descent
1. $3^2 + 27^2 = 738 = 9 \cdot 82$ ve $3 \cdot 27 + 1 = 82$. Ayrıca $27^2 + 240^2 = 58329 = 9 \cdot 6481$ ve $27 \cdot 240 + 1 = 6481$. $(27, 240)$ çiftinden atlama, 240'ı $9 \cdot 27 - 240 = 3$ ile değiştirir ve $(27, 3)$ verir. Sonraki atlama 27'yi $9 \cdot 3 - 27 = 0$ ile değiştirir ve $(0, 3)$ verir, ayrıca $9 = 3^2$.
2. Denklem $a^2 - ab + b^2 = 1$, yani $(a - b)^2 + ab = 1$ olur. $a$ ve $b$ ikisi de pozitifse $ab \ge 1$ olur, bu yüzden $ab = 1$ ve $a = b = 1$ çıkar. Biri 0 ise diğeri 1'dir. Çiftler $(1, 1)$, $(1, 0)$ ve $(0, 1)$'dir.
3. Üçüncü durumda, $b^2/a \le a$ elde etmek için. Bunun için $b \le a$ gerekir.
:::

::: answer chk:xtr-arrangements
1. En küçük toplam, $c$'nin azalan olduğu sıradır: $1 \cdot 7 + 2 \cdot 5 + 3 \cdot 3 + 4 \cdot 2 = 34$. En büyük toplam, $c$'nin artan olduğu sıradır: $1 \cdot 2 + 2 \cdot 3 + 3 \cdot 5 + 4 \cdot 7 = 51$.
2. $R_1 = (0, 0)$, $B_1 = (1, -0.1)$, $R_2 = (2, 0)$, $B_2 = (3, 0.1)$ alın. $R_1 B_2$, $R_2 B_1$ eşlemesinde kesişme yoktur, çünkü $R_2$ ve $B_1$ ikisi de $R_1 B_2$ doğrusunun altındadır ve uzunluğu yaklaşık $4.01$'dir. $R_1 B_1$, $R_2 B_2$ eşlemesinin uzunluğu yaklaşık $2.01$'dir.
3. Monovaryant, kesişme sayısı değil toplam uzunluktur. Toplam uzunluk her takasta azalır, bu yüzden hiçbir eşleme geri dönemez ve eşlemelerin sayısı sonludur.
:::

## Alıştırmalar

::: solution exr:xtr-choose
(a) En uzun bir $v_0 \dots v_m$ yolunu alın. Ağaç bağlantılıdır ve en az iki köşesi vardır, bu yüzden $m \ge 1$ olur. @lem:xtr-end gereğince $v_0$'ın her komşusu yolun üzerindedir. $j \ge 2$ olan bir $v_j$ komşusu $v_0 v_1 \dots v_j$ döngüsünü kapatırdı, oysa bir ağacın döngüsü yoktur. Demek ki tek komşu $v_1$'dir ve $v_0$'ın derecesi 1'dir.

(b) Noktaların hepsi aynı doğru üzerinde değildir, yani aynı doğru üzerinde olmayan üç nokta vardır. Bu yüzden alanı pozitif üçgenler vardır. Bunlardan alanı en küçük olan $ABC$'yi alın. Kümeden bir $D$ noktası bu üçgenin içindeyse, daha küçük pozitif alanlı $DAB$ üçgenini verir. Bir kenar üzerinde, diyelim $A$ ile $B$ arasında kesin olarak bir $D$ noktası varsa, alanı $ABC$ alanının $\frac{|DB|}{|AB|}$ katı olan $DBC$ üçgenini verir. İkisi de seçimle çelişir.

(c) En küçük elemanı alın. Daha küçük eleman olmadığı için, daha küçük iki elemanın toplamı değildir.
:::

::: solution exr:xtr-integer-board
(a) Her sayıya 10 ekleyin. Yeni sayılar doğal sayılardır ve her biri hâlâ dört komşusunun ortalamasıdır, çünkü dört sayıya 10 eklemek ortalamalarına 10 ekler. @ex:xtr-board gereğince yeni sayıların hepsi eşittir, bu yüzden eski sayılar da eşittir.

(b) $c$ sütunu ile $r$ satırının karesine $c + r$ yazın. Dört komşu $c + r \pm 1$ sayılarını ikişer kez taşır ve ortalamaları $c + r$'dir. Hiçbir satır ve hiçbir sütun sabit değildir. 2. adım başarısız olur: en küçük sayı yoktur.
:::

::: solution exr:xtr-path-length
En uzun bir $v_0 v_1 \dots v_m$ yolunu alın. @lem:xtr-end gereğince $v_0$'ın en az $d$ komşusu $v_1, \dots, v_m$ arasındadır, bu yüzden $m \ge d$ olur. $K_{d+1}$ tam çizgesinde her köşenin derecesi $d$'dir ve bir yolun en çok $d + 1$ köşesi, yani en çok $d$ ayrıtı vardır.
:::

::: solution exr:xtr-imo1988-chain
$240^2 + 27^2 = 58329$ ve $240 \cdot 27 + 1 = 6481$, ayrıca $58329 = 9 \cdot 6481$, bu yüzden $k = 9$ olur. Atlama 240'ı $9 \cdot 27 - 240 = 3$ ile değiştirir ve $(3, 27)$ verir. Sonraki atlama 27'yi $9 \cdot 3 - 27 = 0$ ile değiştirir ve $(3, 0)$ verir. Demek ki iniş $(\sqrt 9, 0)$ çiftinde biter.
:::

::: solution exr:xtr-rearrange-small
En küçük toplam, $c$'nin azalan olduğu sıradır: $1 \cdot 4 + 2 \cdot 3 + 3 \cdot 2 + 4 \cdot 1 = 20$. En büyük toplam, $c$'nin artan olduğu sıradır: $1 + 4 + 9 + 16 = 30$. $1, 2, 3, 4$ sayıları farklıdır ve @ex:xtr-rearrange gereğince en küçük toplamı veren her sıra azalandır. $1, 2, 3, 4$ sayılarının yalnızca bir sırası azalandır, bu yüzden 20'yi yalnızca bir sıra verir.
:::

::: solution exr:xtr-pie-even
İnsanları çiftlere ayırın. Her çiftte iki kişi birbirinden 1 metre uzakta durur, farklı çiftlerde uzaklıklar biraz farklıdır ve çiftler birbirinden 100 metre uzakta, bütün uzaklıklar farklı olacak şekilde seçilmiş yerlerde durur. O zaman her kişiye en yakın kişi eşidir ve eşler birbirine atar. Herkes vurulur.
:::

::: solution exr:xtr-descent-three
Bir kare 3 modülünde $0$ ya da $1$'dir. Bu yüzden 3 modülünde $x^2 + y^2 \equiv 0$ olması $x \equiv y \equiv 0$ demektir. $z = 0$ ise $x^2 + y^2 = 0$ ve $x = y = 0$ olur. Aksi hâlde $\lvert z \rvert$ pozitif ve en küçük olan bir çözüm alın. $3z^2 = x^2 + y^2$ sayısı 3'e bölündüğü için $x$ ve $y$ ikisi de 3'ün katıdır. O zaman $x^2 + y^2$ sayısı 9'a bölünür, bu yüzden 3, $z^2$'yi böler ve 3, $z$'yi böler. Şimdi $(x/3, y/3, z/3)$, $0 < \lvert z/3 \rvert < \lvert z \rvert$ olan bir çözümdür ve bu bir çelişkidir.
:::

::: solution exr:xtr-sqrt-three
$\sqrt3 = a/b$ olsun, burada $a$ ve $b$ pozitif tam sayılardır ve $b$ en küçük olsun. $1 < \sqrt3 < 2$ olduğu için $b < a < 2b$ olur, bu yüzden $0 < a - b < b$ ve ayrıca $3b - a > 0$ olur. $a^2 = 3b^2$ eşitliğinden şu çıkar:
$$ (3b - a)^2 - 3(a - b)^2 = 6b^2 - 2a^2 = 0 . $$
Demek ki $\sqrt3 = (3b - a)/(a - b)$ olur ve paydası daha küçük pozitif sayı olan $a - b$'dir. Bu, $b$'nin seçimiyle çelişir.
:::

::: solution exr:xtr-pie-five
$A$ ve $B$, $P$'ye atan iki kişi olsun. $P$, $A$'ya en yakın nokta olduğu için $\lvert AP \rvert < \lvert AB \rvert$ olur ve aynı şekilde $\lvert BP \rvert < \lvert AB \rvert$ olur. Demek ki $AB$, $APB$ üçgeninin en uzun kenarıdır ve $P$'deki açı en büyük açıdır. Üç açının toplamı $180°$'dir ve hepsi eşit değildir, bu yüzden en büyüğü $60°$'den büyüktür. Özellikle $A$ ve $B$, $P$'den aynı yönde değildir. Şimdi $P$'ye atan kişileri $P$'den görünen yönlerine göre sıralayın. Komşu yönler $60°$'den büyük açılar yapar ve bu açıların toplamı $360°$'dir. Demek ki en çok beş kişi vardır.
:::

::: solution exr:xtr-polygon
$O$ en alçak nokta olsun, en alçak noktalar arasında da en soldaki olsun. Diğer her nokta, $O$'dan geçen yatay doğrunun üstündedir ya da bu doğru üzerinde $O$'nun sağındadır. Bu yüzden $O$'dan diğer noktalara giden yönlerin açıları $[0°, 180°)$ aralığındadır. Hiçbir üç nokta aynı doğru üzerinde olmadığı için bunlardan hiçbir ikisi eşit değildir. Diğer noktaları artan açıya göre $P_1, \dots, P_k$ diye sıralayın ve $O P_1 P_2 \dots P_k O$ çokgenini alın. $P_i P_{i+1}$ kenarı, $O P_i$ ve $O P_{i+1}$ ışınları arasındaki dilimde yer alır ve farklı dilimler yalnızca bu ışınlar boyunca buluşur. Demek ki komşu olmayan iki kenar buluşmaz ve komşu kenarlar yalnızca ortak köşelerinde buluşur.
:::

::: solution exr:xtr-max-principle
Karelerin sayısı sonludur, bu yüzden bir kare en büyük $M$ sayısını taşır. Kare kenardaysa işimiz biter. Değilse dört komşusu, en çok $M$ olan ve ortalaması $M$ olan sayılar taşır, bu yüzden hepsi $M$ taşır; özellikle solundaki kare $M$ taşır. Aynı işi o kareyle tekrarlayın. Sonlu sayıda adım sola gidince kenarda olan ilk sütuna ulaşırız ve oradaki kare $M$ taşır.
:::

::: solution exr:xtr-rearrange-max
En büyük toplamı veren bir sıra alın ve bir $i < j$ için $c_i > c_j$ olduğunu varsayın. Bunları takas etmek toplamı $(a_i - a_j)(c_j - c_i)$ kadar değiştirir. Bu iki negatif sayının çarpımıdır, bu yüzden toplam artar. Bu mümkün değildir, bu yüzden sıra artandır. İki liste de artan olduğunda $b_1, \dots, b_n$ sırası artandır ve en büyük toplamı verir, $b_n, \dots, b_1$ sırası azalandır ve @ex:xtr-rearrange gereğince en küçük toplamı verir. Bu, eşitsizliği ispatlar.
:::

::: solution exr:xtr-matching-code
Noktaları testlerdeki `randomPoints` gibi üretin ve `Uncross` işlevini `rand.Perm(n)` ile çalıştırın. Sonra son eşlemenin uzunluğunu `Least` uzunluğuyla karşılaştırın. Her $n$ için 300 küme çalıştırdık. En küçük eşlemede duran koşuların payı $n = 3$ için yaklaşık 0.44, $n = 4$ için 0.36, $n = 5$ için 0.22, $n = 6$ için 0.13 ve $n = 7$ için 0.04 oldu. En büyük takas sayıları 3, 6, 7, 9 ve 9 oldu. Sizin sayılarınız biraz farklı olacaktır ama $n$ büyüdükçe pay hızla düşer.
:::

::: solution exr:xtr-lean
Boş olmayan bir `s : Finset ℝ` için `Finset.exists_max_image s id h` lemması, her `y ∈ s` için `y ≤ x` olan bir `x ∈ s` verir; burada `h : s.Nonempty` olur. Boş olmayan bir `s : Set ℕ` için `wellFounded_lt.min s h` terimi, `WellFounded.min_mem` gereğince `s`'nin bir elemanıdır ve `WellFounded.not_lt_min`, `s`'nin hiçbir elemanının ondan küçük olmadığını söyler. Birinci önerme sonluluğu ister ve herhangi bir doğrusal sıraya izin verir. İkincisi sonluluğu istemez ama ℕ'nin sıralaması gibi iyi temelli bir sıralama ister. Bunlar 2. adımın iki durumudur.
:::

::: solution exr:xtr-area-four
Köşeleri noktalar arasında olan üçgenler arasından alanı en büyük olan $ABC$ üçgenini alın; alanı en çok 1'dir. Her köşeden karşı kenara paralel doğruyu çizin. Üç doğru, kenarlarının orta noktaları $A$, $B$, $C$ olan bir $A'B'C'$ üçgeni oluşturur, bu yüzden alanı $ABC$ alanının 4 katıdır, yani en çok 4'tür. $X$ noktalardan biri olsun. $X$'in, $A$'dan geçip $BC$'ye paralel olan doğrunun ötesinde, $BC$'den uzak tarafta olduğunu varsayın. O zaman $X$, $BC$'den $A$'dan daha uzaktır ve $XBC$ üçgeninin alanı $ABC$'nin alanından büyüktür, bu imkânsızdır. Diğer iki doğru için de aynısı geçerlidir. Demek ki $X$, $A'B'C'$ içindedir.
:::

::: solution exr:xtr-de-bruijn-erdos
$n$ üzerinden tümevarım uygulayın. $n = 3$ için üç nokta bir üçgen ve üç doğru oluşturur. $n \ge 4$ olsun. @thm:xtr-sylvester-gallai gereğince $S$'nin iki noktası $P$ ve $Q$'dan geçen sıradan bir doğru vardır. $P$'yi çıkarın ve $n - 1 \ge 3$ noktalı $S' = S \setminus \{P\}$ kümesini alın.

$S'$ noktaları bir $m$ doğrusu üzerindeyse $P$, $m$ üzerinde değildir. $S$'nin doğruları $m$ ve $P$'den $S'$ noktalarına giden $n - 1$ doğrudur ve bunların hepsi farklıdır. Bu $n$ doğru eder.

Değilse tümevarımla $S'$'nin en az $n - 1$ doğrusu vardır ve her biri $S$'nin bir doğrusudur. $PQ$ doğrusu $S$'nin bir doğrusudur ama $S'$'nin bir doğrusu değildir, çünkü $S'$'den yalnızca $Q$'yu taşır. Demek ki $S$'nin en az $n$ doğrusu vardır.
:::

::: solution exr:xtr-empty-circle
$A$ ve $B$ en yakın nokta çifti olsun. Diğer her $X$ noktası için $AB$ kenarı $AXB$ üçgeninin en kısa kenarlarından biridir, bu yüzden $AXB$ açısı en çok $60°$'dir. $AB$ doğrusu üzerindeki bir nokta 0 açısını verir ve bir nokta bu doğrunun dışındadır. $ACB$ açısını en büyük yapan bir $C$ noktası alın; o zaman $0 < \angle ACB \le 60°$ olur. $\Gamma$, $A$, $B$, $C$'den geçen çember olsun. $AB$'nin $C$ ile aynı tarafında, $\Gamma$ içinde bir $D$ noktası, çevre açı teoremi gereğince $AB$'yi $\angle ACB$'den büyük bir açıyla görürdü ve bu $C$'nin seçimiyle çelişir. $\angle ACB < 90°$ olduğu için $\Gamma$'nın $AB$'nin öbür tarafındaki yayı küçük yaydır. Bu tarafta $\Gamma$ içinde bir $D$ noktası $AB$'yi $180° - \angle ACB > 90°$'den büyük bir açıyla görür ve bu $\angle ADB \le 60°$ ile çelişir. $AB$ doğrusu üzerinde $\Gamma$ içinde olan bir nokta $A$ ile $B$ arasındadır ve $A$'ya, $B$'nin olduğundan daha yakındır; bu, $A$ ve $B$'nin seçimiyle çelişir. Demek ki hiçbir nokta $\Gamma$ içinde değildir.
:::

::: hint exr:xtr-even-cycle
$v_0 v_1 \dots v_m$ en uzun bir yol olsun. @lem:xtr-end gereğince $v_0$'ın yol üzerinde üç komşusu vardır: $v_1$, $v_i$ ve $v_j$, burada $1 < i < j$. $v_0 v_1 \dots v_i$, $v_0 v_1 \dots v_j$ ve $v_0 v_i v_{i+1} \dots v_j$ döngülerine bakın. Uzunlukları $i + 1$, $j + 1$ ve $j - i + 2$'dir. İlk ikisi tek sayıysa $i$ ve $j$ çifttir ve üçüncüsü çifttir.
:::

::: hint exr:xtr-imo2007
$4ab - 1$ modülünde $4ab \equiv 1$ olur, bu yüzden $b(4a^2 - 1) = a \cdot 4ab - b \equiv a - b$ olur. Buradan $4ab - 1$ sayısının $(a - b)^2$'yi böldüğünü çıkarın. $a \ne b$ olan bir çiftin $k \ge 1$ için $(a - b)^2 = k(4ab - 1)$ sağladığını varsayın ve böyle çiftler arasından $a + b$ en küçük ve $a > b$ olanı alın. $a$ cinsinden ikinci dereceden bir denklem olarak $a^2 - (2b + 4kb)a + b^2 + k = 0$ olur ve diğer kök $a' = (2 + 4k)b - a = (b^2 + k)/a$ pozitif bir tam sayıdır. $a' = b$ olsaydı $k = 0$ olurdu, bu yüzden $a' \ne b$ olur. $(a', b)$ çifti aileye aittir, bu yüzden seçimle $a' + b \ge a + b$ olur. O zaman $a' \ge a$ olur, bu yüzden $b^2 + k = a a' \ge a^2$ olur. Ama $k = (a - b)^2/(4ab - 1) < (a - b)^2 < (a - b)(a + b) = a^2 - b^2$ olur. Bu bir çelişkidir.
:::

::: hint exr:xtr-hesse
Dokuz noktanın hepsi $x^3 + y^3 + z^3 = 0$ eğrisi üzerindedir. $z = 0$ olan üç nokta $z = 0$ doğrusu üzerindedir ve $x = 0$ ile $y = 0$ için de aynısı geçerlidir. Noktalardan ikisinden geçen diğer her doğru, üç gruptan her birinden bir nokta taşır. Bir koordinatı $\omega$ ile çarpmak ve koordinatları devirli olarak kaydırmak kümeyi kendi üzerine götürür ve doğruları korur, bu yüzden yalnızca birkaç determinantı hesaplamak yeterlidir. 12 doğru vardır, her nokta bunların 4'ü üzerindedir ve 36 nokta çifti, her biri 3 çift içeren 12 doğruya ayrılır.
:::
