---
title: Çözümler
source: content/D11-olympiad-combinatorics/07-bijections/solutions.md
source_hash: "107c33c7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:bij-same-size
1. Bunların sayısı $\binom{4}{2} = 6$'dır. $3 + 1 + 1$, $1 + 3 + 1$, $1 + 1 + 3$, $2 + 2 + 1$, $2 + 1 + 2$ ve $1 + 2 + 2$ bileşimleri sırasıyla $\{3, 4\}$, $\{1, 4\}$, $\{1, 2\}$, $\{2, 4\}$, $\{2, 3\}$ ve $\{1, 3\}$ boşluk kümelerini verir.
2. 1 ve 2 numaralı lambalar için, $N$'nin saydığı dizilerde 1 numaralı lambanın durumu tek sayıda kez, 2 numaralı lambanın durumu çift sayıda kez değiştirilir: $1, 1, 1$ ve $1, 2, 2$ ve $2, 1, 2$ ve $2, 2, 1$. $M$'nin saydığı tek dizi $1, 1, 1$'dir. Yani $N = 4 = 2^{3-1} M$.
3. $1, 1, 1, 2$ dizisinde 2 numaralı lambanın durumu yalnızca bir kez, 4. adımda değiştirilir. Bir ters görüntü, $\{4\}$'ün eleman sayısı çift olan bir alt kümesinin adımlarında onun yerine 4 numaralı lambanın durumunu değiştirir. Eleman sayısı çift olan yalnızca bir alt küme vardır, o da boş kümedir; bu yüzden 4. adım 2 numaralı lambanın durumunu değiştirir.
:::

::: answer chk:bij-catalan
1. $UUDDUD$ yolu $U \, UD \, D$ ve $UD$ olarak kesilir, bu yüzden ağacının kökünün sol alt ağacı bir yaprak düğümdür, sağ alt ağacı da bir yaprak düğümdür. Tabandaki üçgen $0, 2, 4$'tür ve yanlarında $0, 1, 2$ ve $2, 3, 4$ üçgenleri vardır. 0'dan 2'ye giden köşegen $a$ ve $b$ kenarlarını ayırır, bu yüzden $(ab)$ ifadesini taşır ve taban $((ab)(cd))$ ifadesini taşır.
2. Toplam 2'dir. 0 başlangıcından kısmi toplamlar $1, 2, 1, 2, 1, 2$'dir, 5 başlangıcından $1, 2, 3, 2, 3, 2$'dir. Diğer her başlangıç 0'a ya da daha aşağıya iner: 2 ve 4 başlangıçları $-1$ ile başlar, 1 başlangıcı $1, 0$ verir, 3 başlangıcı da $1, 0$ verir. Yani tam 2 başlangıç iyidir.
3. @prop:bij-good-words gereğince $\frac{2}{6} \binom{6}{4} = 5$ tane vardır. Bunlar $1, 1, -1, 1, -1, 1$ ve $1, 1, -1, 1, 1, -1$ ve $1, 1, 1, -1, -1, 1$ ve $1, 1, 1, -1, 1, -1$ ve $1, 1, 1, 1, -1, -1$'dir.
:::

::: answer chk:bij-involutions
1. Sol taraf $1 - 5 + 10 = 6$, sağ taraf $\binom{4}{2} = 6$'dır. Eşi olmayan kümeler, $\{2, 3, 4, 5\}$'in altı tane 2 elemanlı alt kümesidir.
2. Özdeşlik permütasyonunun en küçük sabit noktası 1'dir, bu yüzden eşi (özdeşlik, $\{1, 2, 3\}$) olur. Sabit ikililer (bir düzensiz sıralama, $\varnothing$) biçimindedir ve iki tanedir: uzunluğu 3 olan iki devir.
3. $n = 4$'ün uzunluğu 2 olan bir devirde olduğu birinci tür: $(1 \, 4)(2 \, 3)$, $(2 \, 4)(1 \, 3)$ ve $(3 \, 4)(1 \, 2)$. 4'ün daha uzun bir devirde olduğu ikinci tür: uzunluğu 4 olan altı devir. Yani $9 = 3 \cdot (2 + 1)$; her $\sigma(4)$ değeri için ikinci türden $D_3 = 2$, birinci türden $D_2 = 1$ düzensiz sıralama vardır.
:::

::: answer chk:bij-partitions
1. 4 parçası $4 = 1 + 1 \cdot 3$ kez geçer, bu yüzden bir 4 parçası ve bir 12 parçası olur. 1 parçası iki kez geçer, bu yüzden aynen kalır. Görüntü toplamı 18 olan $12 + 4 + 1 + 1$'dir ve hiçbir parça üç kez geçmez.
2. Taban $b = 3$'tür. İkinci parça $4 \ne 5$'tir, bu yüzden eğim $s = 1$'dir. $b > s$ olduğundan hamle üst satırdan bir hücre alır ve bir hücrelik yeni bir satır ekler: $5 + 4 + 3 + 1$.
3. $j = 3$ ile $j (3j - 1)/2 = 12$'dir ve istisnai bölüntü $5 + 4 + 3$'tür; burada $b = s = r = 3$'tür. Üç parçası olduğundan işareti $-1$'dir ve $e(12) - o(12) = -1$ olur.
:::

::: answer chk:bij-many-to-one
1. $x_1 = 1$'in eşi $3 = x_3$'tür, bu yüzden $f(x) = (2, 1, 3, 4)$ olur. Komşuları $2, 1$ ve $1, 3$ ve $3, 4$'tür ve yalnızca $1, 3$ eştir.
2. Burada $B = \{1, 2\}$ ve $t = 2$'dir. Yörünge $\{1, 2\}$, $\{2, 3\}$, $\{3, 4\}$, $\{4, 5\}$, $\{5, 1\}$'dir ve her biri $\{6, 7, 8\}$ ile birleşir. Toplamlar $24, 26, 28, 30, 27$'dir ve 5 modülündeki kalanlar $4, 1, 3, 0, 2$'dir. Yalnızca $\{4, 5, 6, 7, 8\}$ iyidir.
3. $\frac15 \bigl( \binom{10}{5} - 2 \bigr) + 2 = \frac{250}{5} + 2 = 52$.
:::

## Alıştırmalar

::: solution exr:bij-compositions-k
(a) $\binom{6}{2} = 15$. İkinci ve altıncı noktadan sonraki çubuklar 7 noktalık sırayı 2, 4 ve 1'lik bloklara keser, bu yüzden bileşim $2 + 4 + 1$'dir. (b) $k$ parçanın her birinden 1 almak, parçaları en az 2 olan bir $n$ bileşimini $k$ pozitif parçalı bir $n - k$ bileşimine çevirir. Her parçaya 1 eklemek bunu geri alır. Yani sayı, $k$ parçalı $n - k$ bileşimlerinin sayısıdır: $\binom{n - k - 1}{k - 1}$.
:::

::: solution exr:bij-ones-twos
(a) $2j + 1$ parçası ile $j$ tane 2 parçalı $1, 2, \dots, 2$ bloğunun toplamı aynıdır, bu yüzden görüntü, 1 ile başlayan, 1'lerden ve 2'lerden oluşan bir $n$ bileşimidir. Geri dönmek için, 1'lerden ve 2'lerden oluşan ve 1 ile başlayan bir bileşimi her 1 parçasının hemen önünden kesin. Her blok, ardından bazı 2'ler gelen bir 1'dir ve tek sayı olan bir parça verir. Yani eşleme bir birebir eşlemedir. İlk 1 parçasını çıkarmak, 1'lerden ve 2'lerden oluşan $n - 1$ bileşimlerine bir birebir eşlemedir, bu yüzden $f_n = g_{n-1}$. (b) 1'lerden ve 2'lerden oluşan $n$ bileşimlerini son parçalarına göre ayırın. 1 ile bitenler $n - 1$ bileşimlerini, 2 ile bitenler $n - 2$ bileşimlerini verir. Yani $g_n = g_{n-1} + g_{n-2}$ ve $g_0, g_1, \dots, g_4 = 1, 1, 2, 3, 5$. 5'in bileşimlerinden bütün parçaları tek sayı olanlar $5$, $3 + 1 + 1$, $1 + 3 + 1$, $1 + 1 + 3$ ve $1 + 1 + 1 + 1 + 1$'dir, bu yüzden $f_5 = 5 = g_4$.
:::

::: solution exr:bij-catalan-read
Kelime $U \, D$ ve ardından $UUDD$ olarak kesilir, bu yüzden kökün sol alt ağacı boştur. Sağ alt ağacı $UUDD = U \, UD \, D$'den gelir: sol alt ağacı tek bir düğüm olan bir düğüm. Parantezleme $(a((bc)d))$'dir. Sol alt ağacın düğümü yoktur, bu yüzden tabandaki üçgenin üçüncü köşesi 1'dir: $0, 1, 4$. Sağdaki $1, 2, 3, 4$ çokgeninin 1'den 4'e giden kenarında $1, 3, 4$ üçgeni ve bir de $1, 2, 3$ üçgeni vardır. Yani köşegenler $1, 4$ ve $1, 3$'tür. Bu, @fig:bij-catalan-family içindeki ikinci sütundur.
:::

::: solution exr:bij-cycle-small
Toplam 2'dir. 0 başlangıcından kısmi toplamlar $1, 2, 1, 1, 2, 1, 2$'dir, 6 başlangıcından $1, 2, 3, 2, 2, 3, 2$'dir. Yani 0 ve 6 iyidir. Diğer başlangıçlar iyi değildir: 2 ve 5 başlangıçları $-1$ ile başlar, 3 başlangıcı 0 ile başlar, 1 ve 4 başlangıçları $1, 0$ verir. Böylece @thm:bij-cycle-lemma lemmasının dediği gibi tam 2 iyi başlangıç vardır. $0, 1, 2, 1, 1, 2, 1, 2$ yürüyüşünün ilk turunda 6 başlangıcı 1 düzeyinde bulunulan son andır, 0 başlangıcı ise 0 düzeyinde bulunulan son andır.
:::

::: solution exr:bij-glaisher-small
(a) 7 parçası bir kez geçer ve kalır. 3 parçası iki kez geçer, $2 = 0 + 1 \cdot 2$, bu yüzden bir 6 parçası olur. 1 parçası dört kez geçer, $4 = 1 \cdot 2^2$, bu yüzden bir 4 parçası olur. Görüntü $7 + 6 + 4$'tür. (b) Her parçayı, tek sayı olan bir çarpan ile 2'nin bir kuvvetinin çarpımı olarak yazın: $8 = 1 \cdot 8$, $4 = 1 \cdot 4$, $3 = 3 \cdot 1$ ve $2 = 1 \cdot 2$. Tek sayı olan çarpanı 1 olan parçalar $8 + 4 + 2 = 14$ tane 1 parçası verir, 3 parçası da bir 3 parçası verir. Yani $\lambda = 3 + 1 + 1 + \dots + 1$'dir, on dört tane 1 vardır ve toplam iki tarafta da 17'dir.
:::

::: solution exr:bij-franklin-eight
8'in bölüntülerinden parçaları birbirinden farklı olanlar $8$, $7 + 1$, $6 + 2$, $5 + 3$, $5 + 2 + 1$ ve $4 + 3 + 1$'dir. Franklin hamlesi $8$ ile $7 + 1$'i, $6 + 2$ ile $5 + 2 + 1$'i, $5 + 3$ ile $4 + 3 + 1$'i eşler. Örneğin $6 + 2$ için $b = 2$ ve $s = 1$'dir, bu yüzden üst hücre yeni bir satıra iner ve $5 + 2 + 1$ elde edilir. Her ikilide parça sayısı çift olan bir, tek olan bir bölüntü vardır, bu yüzden $e(8) = o(8) = 3$ olur. 8, $j (3j \mp 1)/2$ biçiminde olmadığından istisnai bölüntü yoktur.
:::

::: solution exr:bij-rotation-three
(a) $\{1, 2, 5\}$'in yörüngesi $\{1, 2, 5\}$, $\{2, 3, 5\}$, $\{1, 3, 5\}$'tir; toplamlar $8, 10, 9$, kalanlar $2, 1, 0$'dır. $\{3, 4, 6\}$'nın yörüngesi $\{3, 4, 6\}$, $\{1, 4, 6\}$, $\{2, 4, 6\}$'dır; toplamlar $13, 11, 12$, kalanlar $1, 2, 0$'dır. (b) İyi kümeler $\{1, 2, 3\}$, $\{1, 2, 6\}$, $\{1, 3, 5\}$, $\{1, 5, 6\}$, $\{2, 3, 4\}$, $\{2, 4, 6\}$, $\{3, 4, 5\}$ ve $\{4, 5, 6\}$'dır.
:::

::: solution exr:bij-imo1989-small
P özelliği olmayan 8 permütasyon ve görüntüleri şunlardır: $(1, 2, 3, 4) \mapsto (2, 1, 3, 4)$, $(1, 4, 3, 2) \mapsto (4, 1, 3, 2)$, $(2, 1, 4, 3) \mapsto (1, 2, 4, 3)$, $(2, 3, 4, 1) \mapsto (3, 2, 4, 1)$, $(3, 2, 1, 4) \mapsto (2, 3, 1, 4)$, $(3, 4, 1, 2) \mapsto (4, 3, 1, 2)$, $(4, 1, 2, 3) \mapsto (1, 4, 2, 3)$ ve $(4, 3, 2, 1) \mapsto (3, 4, 2, 1)$. Görüntüler birbirinden farklıdır. Her birinde 2. ve 3. yerdeki sayılar eştir, 1. ve 2. yerdekiler ile 3. ve 4. yerdekiler eş değildir.
:::

::: solution exr:bij-ballot
(a) A oyu için $+1$, B oyu için $-1$ yazın. $a$ tane $+1$ ve $b$ tane $-1$ harfi olan her kelime, oyların aynı sayıdaki $a! \, b!$ sıralamasından gelir, bu yüzden $\binom{a+b}{a}$ kelimenin hepsi eşit olasılıklıdır. A ancak ve ancak kelimenin bütün kısmi toplamları pozitifse sayım boyunca kesin olarak öndedir. @prop:bij-good-words gereğince olasılık $\frac{a - b}{a + b} \binom{a+b}{a} / \binom{a+b}{a} = \frac{a - b}{a + b}$'dir. (b) $AAABB$'nin 10 sıralamasından yalnızca $AAABB$ ve $AABAB$ A'yı önde tutar ve $2/10 = 1/5$'tir. (c) Yansımayla ispat kötü kelimeleri sayar ve bunları bütün kelimelerden çıkarır. Devir lemmasıyla ispat iyi kelimeleri doğrudan sayar: bir kelimenin döndürmelerinden oluşan her sınıf, iyi kelimelerden aynı oranı barındırır.
:::

::: solution exr:bij-ternary
(a) Kök dışındaki her düğüm, bir iç düğümün üç çocuğundan biridir, bu yüzden ağacın $3n + 1$ düğümü vardır ve bunların $3n + 1 - n = 2n + 1$ tanesi yapraktır. (b) $x(T)$, $T$'nin önsıra kelimesi olsun. Toplamı $(2n + 1) - 2n = 1$'dir. Tümevarımla, $x(T)$'nin boş olmayan her öz başlangıç parçasının toplamının en çok 0 olduğunu gösteririz. Bir yaprak için böyle bir başlangıç yoktur. Bir iç düğüm için $x(T) = -2 \, x(L) \, x(M) \, x(R)$'dir ve bir öz başlangıç parçası, $-2$ ve ardından her birinin toplamı 1 olan $i \le 2$ tam alt ağaç kelimesidir. Sonra bir sonraki alt ağaç kelimesinin toplamı en çok 0 olan bir öz başlangıç parçası gelir. Toplamı en çok $-2 + 2 = 0$'dır. Ters çevrilmiş kelimenin kısmi toplamları $x(T)$'nin son parçalarının toplamlarıdır, yani 1 eksi öz başlangıç parçalarının toplamlarıdır, bu yüzden hepsi en az 1'dir. Tersine, $x$ toplamı 1 olan ve öz başlangıç parçalarının toplamları en çok 0 olan bir kelime olsun. $x$ 1 ile başlıyorsa $x = 1$ bir yapraktır. $-2$ ile başlıyorsa, kalanı toplamı 1 olan ilk başlangıç parçasından sonra, sonra bir sonraki böyle parçadan sonra kesin; geri kalan üçüncü parçadır. Her parça aynı özelliğe sahiptir, bu yüzden tümevarımla tek bir ağacın kelimesidir ve $x$ de tek bir ağacın kelimesidir. (c) $2n + 1$ tane 1 harfi ve $n$ tane $-2$ harfi olan bir kelimenin toplamı 1'dir ve her harf en çok 1'dir, bu yüzden @thm:bij-cycle-lemma gereğince tek bir iyi başlangıcı vardır. (kelime, iyi başlangıç) ikililerinin sayısı $\binom{3n+1}{n}$'dir. Bir ikiliyi, kelimenin iyi başlangıçtan başlayan döndürmesine göndermek, @prop:bij-good-words ispatındaki gibi iyi kelimelerin üzerine $(3n + 1)$'e 1 bir fonksiyondur. Yani ağaçların sayısı şudur:
$$ \frac{1}{3n + 1} \binom{3n + 1}{n} = \frac{(3n)!}{n! \, (2n + 1)!} = \frac{1}{2n + 1} \binom{3n}{n} $$
$n = 1$ için bu sayı 1'dir: üç yaprağı olan kök. $n = 2$ için $\frac15 \binom{6}{2} = 3$'tür: ikinci iç düğüm kökün sol, orta ya da sağ çocuğudur.
:::

::: solution exr:bij-handshakes
Her ikili, önce gelen kişiye bir $U$, öbürüne bir $D$ verir, bu yüzden kelimede her türden $n$ harf vardır. Her $D$, eşinin $U$'sundan sonra gelir, bu yüzden kelimenin hiçbir başlangıç parçasında $D$ harfleri $U$ harflerinden fazla değildir ve kelime bir Dyck kelimesidir. Şimdi $i < j$ kişileri eş olsun. $i$'den $j$'ye kollar masayı iki parçaya böler ve $i$ ile $j$ arasındaki kişiler kolun üzerinden el sıkışamaz, bu yüzden kendi aralarında eşleşirler. Yani $i$ ile $j$ arasındaki harfler bir Dyck kelimesi oluşturur ve $j$, $i$'de açılan parantezi kapatan $D$ harfidir. Böylece ikililer kelimeden eşleşen parantezler olarak okunabilir ve eşleme birebirdir. Tersine, bir Dyck kelimesinin eşleşen parantezleri iç içe ya da ayrık ikililer verir ve bunlar hiç kesişmez. Yani eşleme bir birebir eşlemedir ve $C_n$ yol vardır. $n = 3$ için beş Dyck kelimesi $\{12, 34, 56\}$, $\{12, 36, 45\}$, $\{14, 23, 56\}$, $\{16, 23, 45\}$ ve $\{16, 25, 34\}$ eşleşmelerini verir.
:::

::: solution exr:bij-staircase
(a) $\lambda_1 > \lambda_2 > \dots > \lambda_k \ge 1$ olsun ve $\mu_i = \lambda_i - (k - i)$ alalım. O zaman $\mu_i - \mu_{i+1} = \lambda_i - \lambda_{i+1} - 1 \ge 0$ ve $\mu_k = \lambda_k \ge 1$'dir, bu yüzden $\mu$ tam $k$ parçalı bir bölüntüdür. Toplamı $n - (0 + 1 + \dots + (k - 1)) = n - \binom{k}{2}$'dir. $\mu_i$ parçasına $k - i$ eklemek yine birbirinden farklı parçalar verir, bu yüzden eşleme bir birebir eşlemedir. (b) 10'un bölüntülerinden birbirinden farklı 3 parçası olanlar $7 + 2 + 1$, $6 + 3 + 1$, $5 + 4 + 1$ ve $5 + 3 + 2$'dir. Bunlar, 7'nin 3 parçalı dört bölüntüsü olan $5 + 1 + 1$, $4 + 2 + 1$, $3 + 3 + 1$ ve $3 + 2 + 2$'ye gider.
:::

::: solution exr:bij-surjection-zero
(a) $k$ elemanlı sabit bir $S$ için $(n - k)^m$ tane $h$ dönüşümü vardır ve böyle $\binom{n}{k}$ tane $S$ kümesi vardır. (b) $\varphi$, $h$'yi değiştirmez, bu yüzden $h$'nin değeri olmayan en küçük $x$ elemanı aynı kalır ve $\varphi$'yi iki kez uygulamak ikiliyi geri verir. Yeni ikili $X$'tedir: $x$, $S$'ye girerse $h$ hâlâ $S \cup \{x\}$'ten kaçınır, çünkü $x$, $h$'nin bir değeri değildir. $S$'nin büyüklüğü bir değişir, bu yüzden işaret değişir. $[n]$'nin her elemanı $h$'nin bir değeriyse dönüşüm tanımsızdır ve ikiliyi sabit bırakırız. O zaman $S = \varnothing$'dir ve $h$, $[m]$'yi $[n]$ üzerine örten biçimde gönderir. Yani sabit noktalar, $h$'nin $[n]$ üzerine örten olduğu $(\varnothing, h)$ ikilileridir ve hepsinin işareti $+1$'dir. (c) @lem:bij-involution gereğince toplam, $[m]$'den $[n]$ üzerine örten dönüşümlerin sayısıdır. $m < n$ için hiç yoktur. $m = n$ için bunlar $n!$ tane birebir eşlemedir.
:::

::: solution exr:bij-subset-sums-p
$g$, $\{1, \dots, p\}$'nin bir $A$ alt kümesinin her elemanına 1 eklesin; burada $p + 1$ sayısı 1 diye okunur. @prop:bij-imo1995 ispatındaki gibi, $g$ toplamı $p$ modülünde $\lvert A \rvert$ kadar değiştirir. Boş küme ve bütün küme sabittir. Toplamları $0$ ve $p (p + 1)/2$'dir ve $p$ tek sayı olduğundan ikisi de $p$'ye bölünür. Diğer her kümenin $0 < t < p$ elemanı vardır, bu yüzden yörüngesinde $p$ küme vardır; toplamları $\sigma, \sigma + t, \dots, \sigma + (p - 1) t$'dir, $p$ modülünde hepsi farklıdır ve bunlardan tek biri iyidir. Yani iyi kümelerin sayısı $(2^p - 2)/p + 2$'dir. $p = 3$ için bunlar $\varnothing$, $\{3\}$, $\{1, 2\}$ ve $\{1, 2, 3\}$'tür. $p = 5$ için bunlar $\varnothing$, $\{5\}$, $\{1, 4\}$, $\{2, 3\}$, $\{1, 4, 5\}$, $\{2, 3, 5\}$, $\{1, 2, 3, 4\}$ ve $\{1, 2, 3, 4, 5\}$'tir.
:::

::: solution exr:bij-binary-partitions
(a) Tek olan (çift olmayan) bir sayının 2'nin kuvvetlerinden oluşan bir bölüntüsünde bir 1 parçası vardır, çünkü diğer parçalar çifttir. Bir 1 parçasını çıkarmak $2m$'nin bir bölüntüsünü verir ve bir 1 parçası eklemek bunu geri alır. (b) 1 parçası olan $2m$ bölüntüleri, bir 1 parçasını çıkararak $2m - 1$ bölüntüleriyle eşlenir. 1 parçası olmayan bir $2m$ bölüntüsünde bütün parçalar çifttir ve onları yarıya bölmek 2'nin kuvvetlerinden oluşan bir $m$ bölüntüsü verir. İkiyle çarpmak bunu geri alır. (c) $n = 0, 1, \dots, 10$ için değerler $1, 1, 2, 2, 4, 4, 6, 6, 10, 10, 14$'tür. 6'nın bölüntüleri $4 + 2$, $4 + 1 + 1$, $2 + 2 + 2$, $2 + 2 + 1 + 1$, $2 + 1 + 1 + 1 + 1$ ve $1 + 1 + 1 + 1 + 1 + 1$'dir.
:::

::: solution exr:bij-compute
(a) $n = 2$ için program $k = 2, 4, 6$ değerlerinde $(N, M) = (2, 2)$, $(32, 8)$ ve $(512, 32)$ bulur. $n = 3$ için $k = 3, 5, 7$ değerlerinde $(6, 6)$, $(240, 60)$ ve $(8736, 546)$ bulur. Her oran $2^{k-n}$'dir. (b) Sayılar 8, 52 ve 492'dir; bunlar @prop:bij-imo1995 formülünün değerleridir. (c) Sayılar $n = 1, \dots, 10$ için $1, 2, 5, 14, 42, 132, 429, 1430, 4862, 16\,796$'dır; yani Catalan sayılarıdır.
:::

::: hint exr:bij-chung-feller
Kelimenin sonuna bir $U$ harfi ekleyin ve sonucu bir çember üzerinde okuyun. Toplamı 1 olduğundan çemberin $2n + 1$ döndürmesinin hepsi farklıdır ve bunlardan $n + 1$ tanesi $U$ ile biter. Bu $U$'yu çıkarmak, her türden $n$ harfi olan $n + 1$ kelime verir ve bunlardan biri başladığımız kelimedir. Bu $n + 1$ kelimenin eksenin altında $0, 2, 4, \dots, 2n$ adımı olduğunu, her sayı için bir kelime bulunduğunu gösterin. O zaman döndürmelerden oluşan her sınıf, eksenin altında $2j$ adımı olan tek bir kelime barındırır ve $\binom{2n+1}{n}/(2n + 1) = C_n$ sınıf vardır. İddiayı ispatlamadan önce, $UDDU$ ve ardından $U$ çemberinde kontrol edin.
:::

::: solution exr:bij-imo2002
$h, k = 0, \dots, n - 1$ için $c_h$, birinci bileşeni $h$ olan mavi noktaların sayısı, $r_k$ de ikinci bileşeni $k$ olan mavi noktaların sayısı olsun. 1. tip bir kümede $n$ tane farklı birinci bileşen vardır ve bunlar olası $n$ değerin hepsidir, bu yüzden her sütundan tek bir mavi nokta alır ve $c_0 c_1 \cdots c_{n-1}$ tane 1. tip küme vardır. Aynı biçimde $r_0 r_1 \cdots r_{n-1}$ tane 2. tip küme vardır. Kırmızı nokta sayısı üzerinden tümevarımla, $c_0, \dots, c_{n-1}$ ve $r_0, \dots, r_{n-1}$ listelerinin sıra farkıyla aynı olduğunu gösteririz.

Kırmızı nokta yoksa $c_h = n - h$ ve $r_k = n - k$'dir ve iki liste de $n, n - 1, \dots, 1$'dir. Aksi hâlde $h + k$ olabildiğince büyük olan bir $(h, k)$ kırmızı noktası seçin. Kendi satırında sağında ya da kendi sütununda üstünde hiçbir kırmızı nokta yoktur, çünkü o noktanın toplamı daha büyük olurdu. Bu yüzden onu mavi yapmak aynı özelliğe sahip ve bir kırmızı noktası eksik bir boyama verir. Bu boyamada $h$ sütununun kırmızı noktaları $(h, 0), \dots, (h, k - 1)$'dir ve $k$ satırının kırmızı noktaları $(0, k), \dots, (h - 1, k)$'dir. $h$ sütununda $n - h$ nokta vardır, bu yüzden $c_h = n - h - k$'dır. $k$ satırında $n - k$ nokta vardır, bu yüzden $r_k = n - k - h$'dır. Tümevarımla iki liste sıra farkıyla aynıdır. $(h, k)$'yi yeniden kırmızı yapmak, aynı $n - h - k$ değerinden $c_h$ ve $r_k$'yi birer birer azaltır, bu yüzden listeler hâlâ aynıdır. Dolayısıyla iki çarpım eşittir [@imo2002].
:::

::: solution exr:bij-even-derangements
(a) Birinci türde $\sigma$, diğer $n - 2$ elemanın bir düzensiz sıralaması olan $\tau$ ile $(j \, n)$ devrinin birleşimidir. 2 uzunluklu bir devir tek permütasyondur, bu yüzden $\sigma$ ile $\tau$'nun işaretleri zıttır. İkinci türde $\sigma$, $\tau$'dan $n$'yi bir devre koyarak, onu bir uzatarak elde edilir. $\ell$ uzunluklu bir devrin işareti $(-1)^{\ell - 1}$'dir, bu yüzden yine $\sigma$ ile $\tau$'nun işaretleri zıttır. $\sigma(n)$'nin her $j$ değeri iki eşleme verir, bu yüzden $d_n = -(n - 1)(d_{n-1} + d_{n-2})$. (b) $d_1 = 0$'dır ve $d_2 = -(0 + 1) = -1$'dir, çünkü $[2]$'nin yalnızca bir düzensiz sıralaması vardır ve o da tek permütasyondur. $n \ge 3$ için $d_{n-1} = (-1)^{n-2}(n - 2)$ ve $d_{n-2} = (-1)^{n-3}(n - 3)$ ise şu bulunur:
$$ d_n = -(n - 1)(-1)^n \bigl( (n - 2) - (n - 3) \bigr) = (-1)^{n-1} (n - 1) . $$
(c) 2 uzunluklu iki devrin üç çarpımı çift permütasyondur ve 4 uzunluklu altı devir tek permütasyondur, bu yüzden $d_4 = 3 - 6 = -3 = (-1)^3 \cdot 3$.
:::

::: solution exr:bij-imo1989-bonferroni
(a) Kümelerin tam $t$ tanesinde bulunan bir permütasyon sağ tarafta $t - \binom{t}{2}$ kez sayılır. $t = 0$ için bu 0'dır. $t \ge 1$ için en çok 1'dir, çünkü $1 - t + \binom{t}{2} = (t - 1)(t - 2)/2 \ge 0$. Birleşimdeki bir permütasyon solda bir kez sayılır, bu yüzden sağ taraf sol taraftan büyük olamaz. (b) $i$ ile $i + n$'yi 2 sıradan biriyle tek bir blokta birleştirin ve bloğu diğer $2n - 2$ sayıyla dizin: $\lvert A_i \rvert = 2 (2n - 1)!$. Aynı biçimde $\lvert A_i \cap A_j \rvert = 4 (2n - 2)!$. Yani P özelliği olan permütasyonların sayısı en az şu sayıdır:
$$ 2n (2n - 1)! - \binom{n}{2} 4 (2n - 2)! = (2n - 2)! \bigl( 2n (2n - 1) - 2n (n - 1) \bigr) = 2n^2 (2n - 2)! . $$
Bütün permütasyonların yarısı $(2n)!/2 = n (2n - 1) (2n - 2)! = (2n^2 - n)(2n - 2)!$'dir ve bu daha küçüktür.
:::

::: solution exr:bij-k-subsets-shift
(a) $g$, $k$ elemanlı bir kümenin her elemanına $n$ modülünde 1 eklesin. O zaman $g$ bu kümeler üzerinde bir birebir eşlemedir ve toplamı $n$ modülünde $k$ kadar değiştirir. $m \ge 1$ için $g^m(A) = A$ ise $n$ modülünde $mk \equiv 0$ olur ve $\gcd(k, n) = 1$ olduğundan $n$, $m$'yi böler. Yani her yörüngede tam $n$ küme vardır ve toplamları $\sigma, \sigma + k, \dots, \sigma + (n - 1) k$'dir. $k$'nin $n$ modülünde tersi olduğundan bunların hepsi $n$ modülünde farklıdır, bu yüzden her kalanı bir kez alırlar. $\binom{n}{k}/n$ yörünge vardır ve her yörünge her kalan için bir küme verir. (b) $\{0, 1, 2, 3\}$'ün altı tane 2 elemanlı alt kümesinin toplamları $1, 2, 3, 3, 4, 5$'tir ve 4 modülündeki kalanları $1, 2, 3, 3, 0, 1$'dir. 0 ve 2 kalanları bir kez, 1 ve 3 kalanları iki kez görülür. Burada $\gcd(2, 4) = 2$'dir ve $\{0, 2\}$'nin yörüngesinde yalnızca 2 küme vardır.
:::

::: solution exr:bij-lamps-count
$[n]$ içindeki lambaların bir $s = (s_1, \dots, s_k)$ dizisi için $c_i$, $i$ numaralı lambanın durumunun kaç kez değiştirildiği olsun. $\prod_{i=1}^{n} \bigl( 1 - (-1)^{c_i} \bigr)$ çarpımı her $c_i$ tek sayı olduğunda $2^n$, aksi hâlde 0'dır. Yani $2^n M$, bu çarpımın bütün $n^k$ dizi üzerindeki toplamıdır. Çarpımı açın: $\sum_{J \subseteq [n]} (-1)^{\lvert J \rvert} \prod_{i \in J} (-1)^{c_i}$. Sabit bir $J$ için $i \in J$ iken $\varepsilon(i) = -1$, aksi hâlde $\varepsilon(i) = 1$ olsun. O zaman $\prod_{i \in J} (-1)^{c_i} = \varepsilon(s_1) \cdots \varepsilon(s_k)$'dır ve bunun bütün diziler üzerindeki toplamı $\bigl( \sum_{i=1}^{n} \varepsilon(i) \bigr)^k = (n - 2 \lvert J \rvert)^k$'dır. Formülü elde etmek için $J$ kümelerini $j$ büyüklüğüne göre gruplayın. $n = 2$, $k = 4$ için $\frac14 (16 - 0 + 16) = 8$, $n = 3$, $k = 5$ için $\frac18 (243 - 3 - 3 + 243) = 60$ bulunur.
:::
