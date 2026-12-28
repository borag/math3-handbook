---
title: Çözümler
source: content/P5-information-theory/05-source-coding/solutions.md
source_hash: "4e48e751"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:srcd-opening
1. A kodu 00 01 00 10 00 110 verir, bu 13 bittir. B kodu 0 10 0 110 0 1110 verir, bu 12 bittir.
2. Kelimeler 1110, 10, 0, 1111'dir, bu yüzden metin $dbae$'dir.
3. Üç işaret kullanıyor: 0, 1 ve virgül. Bir harf ortalama $1.4 + 1 = 2.4$ işaret gerektirir. Bu, A ve B kodlarının 2.2'sinden fazladır ve artık her işaret üç işaretten biridir.
:::

::: answer chk:srcd-codes
1. Bir $r$ ilk kalanı boş değildir ve $c \, r = c'$'dir. O zaman $c$, başka bir kod kelimesi olan $c'$'nin önekidir ve bir önek kodunda bu olmaz. İlk kalanlar olmayınca başka kalanlar da yoktur.
2. İlk kalan, $011 \cdot 10 = 01110$'dan gelen 10'dur. Sonra $1 \cdot 0 = 10$ bize 0'ı, $0 \cdot 11 = 011$ bize 11'i verir. $1 \cdot 1 = 11$'den 1 kalanını elde ederiz ve bu bir kod kelimesidir. 0111011 metninin okunuşları $011 \cdot 1 \cdot 011$ ve $01110 \cdot 1 \cdot 1$'dir.
3. Hayır. $w$'nin bir basamağı varsa üç kelimeden birine eşittir. Daha uzunsa basamaklarının tek tek okunması ikinci bir okunuştur.
:::

::: answer chk:srcd-kraft
1. Beş kelimenin toplamı $2 \cdot \frac14 + 3 \cdot \frac18 = \frac78$'dir. Geriye kalan $\frac18$, $2 \cdot \frac1{16}$'dır, bu yüzden uzunluğu 4 olan iki kelime vardır.
2. Uzunluklar 1, 1, 2, 2, 2'dir. $n_1$ kelimenin uzunluğu 1 olsun. Bunlardan üçünün toplamı 1'dir ve yer bırakmaz, bu yüzden $n_1 \le 2$'dir. Öteki $5 - n_1$ kelime en çok $\frac{5 - n_1}9$ verir. Toplam yalnızca $n_1 = 2$ için 1'e ulaşabilir ve o zaman öteki üç kelimenin hepsinin uzunluğu 2'dir.
3. $x + 2x^2$'nin karesi $x^2 + 4x^3 + 4x^4$'tür. Demek ki $N_2 = 1$, $N_3 = 4$ ve $N_4 = 4$'tür.
:::

::: answer chk:srcd-bounds
1. $\lceil 0.1 \rceil = 1$ bit alır. Kayıptaki payı $2^{-0.1} \cdot (1 - 0.1) = 0.840$'tır. Olası bir harf, bir bitlik kaybın neredeyse tamamına yol açabilir.
2. Yalnızca düzgün dağılım için, çünkü eşitlik her harf için $p(x) = 2^{-2}$ gerektirir.
3. $2^{1000}$ dosyanın en çok 999 bitlik farklı kod kelimeleri olurdu. Kod tek türlü çözülebiliyorsa Kraft toplamı en az $2^{1000} \cdot 2^{-999} = 2$'dir ve bu McMillan eşitsizliğiyle çelişir. Bu koşul olmadan bile olanaksızdır, çünkü en çok 999 bitlik, boş olmayan yalnızca $2^{1000} - 2$ kelime vardır.
:::

::: answer chk:srcd-huffman
1. Birleştirmeler 0.3, 0.5 ve 1 verir. Uzunluklar 1, 2, 3, 3'tür, bu yüzden $L = 0.5 + 0.4 + 0.6 + 0.3 = 1.8$'dir. Yeni harflerin olasılıklarının toplamı da $0.3 + 0.5 + 1 = 1.8$'dir.
2. 3 modülüne göre $m \equiv 1$ olması gerekir ve $10 \equiv 1$'dir. Demek ki hiçbir harf eklenmez. Her birleştirme düğümlerin sayısını üç azaltır, bu yüzden 3 birleştirme vardır.
3. İki ya da daha çok harfle olamaz. Her iç düğümün tam olarak iki çocuğu vardır, bu yüzden ağacın hiçbir yeri boş değildir ve toplam 1'dir. Yalnızca tek harfli, kelimesi 0 olan kodun toplamı $\frac12$'dir.
:::

::: answer chk:srcd-elias
1. Orta noktalar $\frac14$, $\frac58$ ve $\frac78$, uzunluklar 2, 3, 3'tür. Kelimeler 01, 101 ve 111'dir. Üçü de son basamağını kaybedebilir: 0, 10, 11 hâlâ bir önek kodudur.
2. Basamakları kesip atmak bir sayıyı küçültür. Kesilmiş sol uç parçanın solunda kalabilir ve o zaman kelimenin aralığı parçanın içinde olmaz. Orta noktadan iki uca da $\frac12 p(x)$ kadar yol vardır.
:::

::: answer chk:srcd-arithmetic
1. $c$ harfinin parçası $[0.9, 1)$, $ca$'nınki $[0.9, 0.96)$'dır. Genişlik 0.06 ve $\log(1/0.06) = 4.06$'dır, bu yüzden $\ell = 6$ olur. Şimdi $64 \cdot 0.9 = 57.6$'dır ve 58'in bitleri 111010'dır.
2. Metnin aralığı boştur. Genişliği 0'dır ve $\log \frac10$ sonsuzdur. Ona hiçbir kod kelimesi ait değildir, bu yüzden bir model mümkün olan her harfe pozitif bir olasılık vermelidir.
3. $x^n$'nin aralığı, genişliği $2^{-n}$ olan $J(x^n)$'dir. Demek ki $\ell = n + 1$'dir ve sol uç zaten $2^{-n-1}$'in bir katıdır. Kod kelimesi $x^n$ ve ardından 0'dır.
:::

::: answer chk:srcd-precision
1. Genişlik 3 olur. Üç kez iki katına çıkarma 6, 12 ve 24 verir, bu yüzden $A = 24$'tür.
2. $c_a = 0$ için $A_a = 0$ elde ederiz ve iki katına çıkarmalar hiçbir zaman sona ermez. $T \le 2^{w-2}$ koşulu $\frac{A c_a}T \ge 2$ verir. Demek ki $A_a > 1$'dir ve her harf bir parça tutar.
3. Sondaki dört bir 0, onlardan önceki 0 ise 1 olur. Yeni çıktı 0110000'dır.
:::

## Alıştırmalar

::: solution exr:srcd-read
A kodu 00 110 01 111 110 verir, bu yüzden metin $adbed$'dir. B kodu 0 110 1110 0 10 verir, bu yüzden metin $acdab$'dir. İlk bit değişince 1110 1110 0 10 okuruz ve bu $ddab$'dir. Baştaki $a$ ve $c$ harfleri tek bir $d$ harfi olmuştur ve onlardan sonra metin yine doğrudur. Ama bir harf eksiktir, bu yüzden sonraki bütün harfler yanlış yerdedir.
:::

::: solution exr:srcd-lists
@thm:srcd-mcmillan ve @thm:srcd-kraft gereğince bir liste, ancak ve ancak Kraft toplamı en çok 1 ise tek türlü çözülebilen bir koda aittir.

1. $\frac12 + \frac48 = 1$. Kelimeler 0, 100, 101, 110, 111'dir.
2. $\frac34 + \frac38 = \frac98 > 1$. Böyle bir kod yoktur.
3. $\frac12 + \frac28 + \frac4{16} = 1$. Kelimeler 0, 100, 101, 1100, 1101, 1110, 1111'dir.
:::

::: solution exr:srcd-horses
$\frac1{64}$ olasılıklı dört harf, $\frac1{32}$ olasılıklı iki düğümde, bunlar da $\frac1{16}$ olasılıklı bir düğümde birleşir. Sonra birleştirmeler $\frac18$, $\frac14$, $\frac12$ ve 1 verir. Demek ki uzunluklar 1, 2, 3, 4, 6, 6, 6, 6'dır. Ortalama şudur:
$$ L = \tfrac12 + \tfrac24 + \tfrac38 + \tfrac4{16} + 4 \cdot \tfrac6{64} = 2 . $$
Entropi de 2'dir, çünkü her olasılık $2^{-\ell_x}$'tir. Shannon kodunun uzunlukları aynıdır, çünkü hiçbir logaritmanın yuvarlanması gerekmez.
:::

::: solution exr:srcd-equality
1. 1, 1, 2, 2, 2 uzunluklarını ve $3^{-\ell_x}$, yani $\frac13, \frac13, \frac19, \frac19, \frac19$ olasılıklarını alın. Kod 0, 1, 20, 21, 22'dir. O zaman $L = \frac23 + \frac69 = \frac43 = H_3(X)$ ve $H(X) = \frac43 \log 3 = 2.113$ bittir.
2. Eşitlik $\frac1m = 2^{-\ell_x}$ gerektirir, bu yüzden $m$, $m \ge 2$ olmak üzere 2'nin bir kuvvetidir. O zaman $\log m$ uzunluğundaki bütün kelimeler böyle bir koddur. $m = 1$ için $L \ge 1 > 0 = H(X)$'tir.
:::

::: solution exr:srcd-uniform
1. $y$, Huffman kodunda uzunluğu en büyük olan bir harf, $z$ de onun yine bir yaprak olan kardeşi olsun. Bir $x$ harfi için $\ell_x \le \ell_y - 2$ olduğunu varsayalım. $x$ ile $y$'yi $x$'in eski yerinin altına, $z$'yi de yukarıya, ebeveyninin yerine taşıyın. Uzunluklar $x$ için $+1$, $y$ için en çok $-1$ ve $z$ için $-1$ kadar değişir. Bütün olasılıklar eşittir, bu yüzden $L$ küçülür. Ama kod bir en iyi koddur. Demek ki bütün uzunluklar bir $j$ için $j$ ya da $j + 1$'dir ve $j$ en küçük uzunluk olsun. $u \ge 1$ kelimenin uzunluğu $j$, $v$ kelimenin uzunluğu $j + 1$ olsun. O zaman $u + v = m$'dir. Her iç düğümün iki çocuğu vardır, bu yüzden Kraft toplamı 1'dir ve $2u + v = 2^{j+1}$ olur. Bu, $u = 2^{j+1} - m$ ve $v = 2(m - 2^j)$ verir. $u \ge 1$ ve $v \ge 0$'dan $2^j \le m < 2^{j+1}$ elde ederiz, bu yüzden $j = k$'dir.
2. Ortalama $L = k + \frac vm = k + \frac{2m - 2^{k+1}}m = k + 2 - \frac{2^{k+1}}m$'dir. Ortalamalar $\frac53$, $\frac{12}5$ ve $\frac83$'tür. $L - \log m$ farkları $m = 3$ için 0.082, $m = 5$ için 0.078 ve $m = 6$ için 0.082'dir.
:::

::: solution exr:srcd-delay
1. Metin 1 ile başlıyorsa ilk harf $c$'dir. 0 ile başlıyorsa ondan sonra, sonraki 0'a ya da metnin sonuna kadar gelen birleri sayın. Bunlardan $r$ tane olsun. $r$ çift sayıysa ilk harf $a$'dır ve sonra $\frac r2$ tane $c$ harfi gelir. $r$ tek sayıysa ilk harf $b$'dir ve sonra $\frac{r-1}2$ tane $c$ harfi gelir. Onlardan sonra devam edin. Verilen bir $k$ için $01^{2k}$ ve $01^{2k+1}$ kelimeleri ilk $k$ bitte aynıdır. Bunlar, ilk harfleri farklı olan $a c^k$ ve $b c^k$'ye aittir. Demek ki hiçbir $k$ için $k$ bit yetmez.
2. İlk kalan, $0 \cdot 01 = 001$'den gelen 01'dir. Hiçbir kod kelimesi 01 ile başlamaz ve $0 \cdot 1 = 01$ bize 1 kalanını verir. $1 \cdot 1 = 11$'den yine 1 elde ederiz. 01 ve 1 kalanları kod kelimesi değildir, bu yüzden kod tek türlü çözülebilir. Bekleme süresinin sınırı yoktur: $001^{2k}$, $0 \cdot 0 \cdot 11 \cdots 11$'dir ve $001^{2k+1}$, $001 \cdot 11 \cdots 11$'dir.
:::

::: solution exr:srcd-places
1. $x^n \ne y^n$ olsun ve $i$, farklı oldukları ilk yer olsun. $i$'den önceki yerlerin kelimeleri aynıdır. Geçmiş aynı olduğundan $i$ yerinde ikisi de aynı önek kodunu kullanır. Demek ki $x_i$ ile $y_i$'nin kelimeleri, ikisinde de bulunan bir basamakta farklıdır. O zaman iki uzun kelime de orada farklıdır ve hiçbiri ötekinin öneki değildir.
2. Bir kod kelimesinin en az bir basamağı vardır, bu yüzden ortalama uzunluk en az $n$'dir. Madde 1 ve @thm:srcd-entropy-bound gereğince ortalama uzunluk en az $H(X^n)$'dir. Eşitlik, ancak ve ancak olasılığı pozitif olan her $x^n$'nin kelimesinin uzunluğu $\log(1/p(x^n))$ ise geçerlidir. Bütün $p(x_i \mid x^{i-1})$ olasılıkları, $\ell$, $x_i$'nin bu geçmişten sonraki kelimesinin uzunluğu olmak üzere $2^{-\ell}$ ise durum böyledir. Başka hiçbir durum eşitlik vermez. Entropi sınırı her geçmiş için geçerlidir, zincir kuralı $H(X^n)$'yi bu sınırların ortalamalarının toplamı yapar ve sınırlardan biri kesin eşitsizlikse toplam da kesin eşitsizlik olur.
:::

::: solution exr:srcd-near-one
1. İki harfin olasılıkları $1 - \delta$ ve $\delta$ olsun. En iyi kod için $L = 1$'dir ve $\delta \to 0$ için $H = h(\delta)$, 0'a yakınsar. $h(\delta) < \varepsilon$ olan bir $\delta$ seçin.
2. $0.9 \le L - H \le p_1 + 0.0861$'den $p_1 \ge 0.8139$ elde ederiz. Demek ki büyük bir kayıp, ötekilerin hepsinin toplamından çok daha olası olan bir harf gerektirir.
:::

::: solution exr:srcd-fibonacci
1. Bir birleştirme, sayımları $u \le v$ olan düğümleri alsın. Öteki bütün düğümlerin sayımları en az $v$'dir; $u + v \ge v$ olduğundan yeni düğümünki de öyledir. Sonraki birleştirme bu düğümlerden ikisini alır, bu yüzden sayımı en az $2v \ge u + v$'dir.
2. $i \ge 1$ için sayımı $w_i$ olan düğüm, sayımı $w_{i-1}$ olan düğümün bir birleştirmesinden gelmiştir. O anda öteki düğümlerin her birinin sayımı en az $w_{i-1}$ idi. $s$, sayımı $w_i$ olan düğümün kardeşinin sayımı olsun. Bu kardeş ya o anda vardı ya da sonra, o anda var olan düğümlerden yapıldı. Demek ki $s \ge w_{i-1}$ ve $w_{i+1} = w_i + s \ge w_i + w_{i-1}$ olur. $w_0 \ge 1 = F_2$ ve $w_1 \ge 2 = F_3$'tür. Tümevarımla $w_i \ge F_{i+2}$ ve $N = w_k \ge F_{k+2}$ olur.
3. $1, F_1, F_2, \ldots, F_k$ sayımlarını alın. $k$ üzerinde tümevarımla toplamları $F_{k+2}$'dir. İlk birleştirme $1 + F_1 = F_3$ verir. Yolun $i$ adımındaki sayımı $F_{i+1}$ ise öteki en küçük sayımlar $F_i, F_{i+1}, \ldots$'dir. Demek ki yol, sayımı $F_i$ olan harfi birleştirebilir ve $F_{i+2}$ elde eder. $k$ birleştirmeden sonra yolun derinliği $k$'dir. 32 bitten uzun bir kelime $k \ge 33$ gerektirir, bu yüzden $N \ge F_{35}$'tir ve bu sayı 9 227 465'tir. Daha az harfi olan bir dosyanın böyle bir kelimesi yoktur.
:::

::: solution exr:srcd-order
$c(b)$'nin bir basamağı olduğunu varsayalım. $c(b) = 0$ ise $c(a)$ sözlükte 0'dan önce gelmelidir, ama boş olmayan hiçbir kelime 0'dan önce gelmez. $c(b) = 1$ ise $c(c)$, 1'den sonra gelir, bu yüzden 1 ile başlar. O zaman $c(b)$, $c(c)$'nin önekidir ve kod bir önek kodu değildir. Demek ki $\ell_b \ge 2$ ve
$$ L \ge 2 (1 - 2 \varepsilon) + \varepsilon + \varepsilon = 2 - 2 \varepsilon . $$
olur. $\varepsilon \to 0$ için entropi 0'a yakınsar. Demek ki her $C < 2$ için $H + C < 2 - 2 \varepsilon \le L$ olan bir $\varepsilon$ vardır ve $C$ yetmez. @thm:srcd-elias gereğince 2 sabiti yeter.
:::

::: solution exr:srcd-inner
$\ell_x$ derinliğindeki bir $x$ yaprağı $\ell_x$ iç düğümün altındadır: bunlar, kökten $x$'e giden yol üzerindeki, kök dahil ve $x$ hariç düğümlerdir. Bütün iç düğümlerin olasılıklarının toplamında $p(x)$ bunların her biri için bir kez bulunur. Demek ki toplam $\sum_x p(x) \, \ell_x = L$'dir.

B kodunun iç düğümlerinin olasılıkları aşağıdan yukarıya 0.2, 0.4, 0.6 ve 1'dir. Toplam 2.2'dir.
:::

::: solution exr:srcd-markov
1. $a$ harfinin aralığı $[0, 0.8)$'dir. $a$'dan sonra $b$ harfi son onda biri, $[0.72, 0.8)$'i alır. $b$'den sonra $b$ harfi bunun son 0.6'sını, $[0.752, 0.8)$'i alır. Genişlik $0.8 \cdot 0.1 \cdot 0.6 = 0.048$ ve $\log(1/0.048) = 4.38$'dir, bu yüzden $\ell = 6$ olur. Şimdi $64 \cdot 0.752 = 48.1$'dir ve 49'un bitleri 110001'dir. Aralığı, $[0.752, 0.8)$ içindeki $[0.7656, 0.78125)$'tir.
2. $(0.8, 0.2)$ dağılımı durağandır, çünkü $0.8 \cdot 0.9 + 0.2 \cdot 0.4 = 0.8$'dir. Demek ki her adımın entropisi $0.8 \, h(0.1) + 0.2 \, h(0.4) = 0.5694$'tür. $h(0.2) = 0.7219$ ile $H(X^{1000}) = 0.7219 + 999 \cdot 0.5694 = 569.5$ elde ederiz. @thm:srcd-arithmetic gereğince ortalama uzunluk 569.5 ile 571.6 bit arasındadır. Her harf için en az bir bit kullanan bir kod 1000 bit gerektirir.
:::

::: solution exr:srcd-two-fifths
1. İki harf için, bir harf için de, bütün kelimelerin uzunluğu 1'dir. En az üç harf olsun ve olasılığı $p_1$ olan hiçbir harfin uzunluğu 1 olan bir kelimesi olmadığını varsayalım. $x$ böyle bir harf olsun. Algoritma, $x$'i başka düğümler varken bir $y$ düğümüyle birleştirir. Bu başka düğümlerin her birinin olasılığı en az $p_1 > \frac25$'tir, çünkü seçilmemiştir. Bunlardan ikisinin ve $x$'in olasılıklarının toplamı 1'i aşardı. Demek ki yalnızca bir başka $z$ düğümü vardır ve $y$'nin olasılığı $1 - \frac45 = \frac15$'ten küçüktür. $z$ bir yapraksa olasılığı $p_1$'dir. Sonraki birleştirme sonuncudur, bu yüzden $z$'nin uzunluğu 1 olan bir kelimesi vardır ve bu varsayımımıza aykırıdır. $z$ bir iç düğümse iki düğümden gelmiştir ve bunların büyüğünün olasılığı $\frac15$'ten büyüktür. Bu birleştirme anında, $y$ olan ya da $y$'nin bir parçası olan bir düğüm vardı. Onun olasılığı $\frac15$'ten küçüktür ve seçilen bir düğümden küçük olduğu hâlde seçilmemiştir. Bu bir çelişkidir.
2. Açılıştaki harfler için $p_1 = \frac25$'tir. A kodu Huffman algoritmasından gelir ve bütün kelimelerinin en az iki basamağı vardır. Demek ki her $c < \frac25$ sayısı için $p_1 > c$ koşulu yetmez.
3. $x$'in uzunluğu 1 olan bir kelimesi olduğunu varsayalım. O zaman son birleştirme $x$'i ve olasılığı $\frac23$'ten büyük olan bir $z$ düğümünü alır. $p_1 < \frac13$ olduğundan bu $z$ bir yaprak değildir. İki $u$ ve $v$ düğümünden gelmiştir ve bunların büyüğünün olasılığı $\frac13$'ten büyüktür. O anda $x$, $\frac13$'ten küçük bir olasılıkla oradaydı. Demek ki en küçük iki düğüm $u$ ve $v$ değildi; bu bir çelişkidir.
:::

::: solution exr:srcd-rare
$H_n = n h(p)$, yani bloğun entropisi olsun. $0 < p < 1$ için sınırlar $\max(1, H_n) \le L_n(p) < H_n + 1$'dir.

1. Sabit $n$ için $H_n \to 0$'dır, bu yüzden $L_n(p) \to 1$ olur. Bölüm en az $\frac1{H_n}$'dir ve bu sonsuza gider.
2. $H_n \to \infty$ ise $1 \le \frac{L_n}{H_n} < 1 + \frac1{H_n} \to 1$ olur. Şimdi $H_n$'nin sonsuza gitmediğini varsayalım. O zaman bir $C$ sayısı için $H_n \le C$ olan bir $p \to 0$ dizisi vardır. $n p \log \frac1p \le H_n \le C$'den $np \to 0$ elde ederiz. Demek ki $n$ sıfırdan oluşan bloğun, 1'e yakınsayan bir $q \ge 1 - np$ olasılığı vardır. Kelimesinin uzunluğu $\ell \ge 1$ olsun. Öteki kelimelerin Kraft toplamı en çok 1'dir. @lem:mutu-log-sum ile öteki kelimeler üzerinden toplarız:
$$ L_n - H_n = \sum_x p(x) \log \frac{p(x)}{2^{-\ell_x}} \ge q \log \frac q{2^{-\ell}} + (1 - q) \log (1 - q) \ge q - h(q) . $$
Sağ taraf 1'e yakınsar. Demek ki $\frac{L_n}{H_n} \ge 1 + \frac{q - h(q)}C$ bu dizi boyunca 1'e yakınsamaz.
3. Fazladan maliyet en çok $\frac1{H_n}$'dir, bu yüzden $H_n \ge 100$ yeter. $h(0.001) = 0.011408$ ile bu $n \ge 8766$ demektir. $2^{8766}$ blokluk bir liste yapılamaz, ama bir aritmetik kodlayıcı böyle bloklarda hiç zorlanmaz.
:::

::: solution exr:srcd-carry
1. Bir $m$ tam sayısı ve $0 \le U < 1$ ile $S = (m + U) 2^{-s}$ yazın. $m$'nin basamakları ve $U$ sayısı bağımsızdır, basamaklar hilesiz bitlerdir ve $U$ düzgün dağılır. $s$ yerine ancak ve ancak $U + \theta \ge 1$ ise bir elde gider ve bunun olasılığı $\theta$'dır. $m$'nin son $k$ basamağının hepsi $2^{-k}$ olasılıkla 1'dir. Çarpım $\theta \, 2^{-k}$'dir.
2. Bir elde verildiğinde $K$, eldenin bulduğu birlerin sayısı olsun. Elde bu $K$ basamağı ve onlardan önceki 0'ı değiştirir. Madde 1 gereğince $K \ge k$ olasılığı $2^{-k}$'dir, bu yüzden büyük $s$ için $K$'nin beklenen değeri yaklaşık $\sum_{k \ge 1} 2^{-k} = 1$'dir. Elde ortalama iki basamak değiştirir.
3. $b$ harfinin parçası ortadaki $[\frac13, \frac23)$'tür. Demek ki $b^k$'nin aralığının genişliği $3^{-k}$, orta noktası $\frac12$'dir. Sol ucu $\frac12 - \frac12 3^{-k}$'dir. $c$ harfi $\frac23 \cdot 3^{-k}$ ekler ve yeni sol uç $\frac12 + \frac16 3^{-k}$'dir. Eski sayı $0.011 \ldots 1$ ile başlar; burada birler, $2^{-j} \ge \frac12 3^{-k}$ olan son $j$ yerine kadar gider. Demek ki $j = 1 + \lfloor k \log 3 \rfloor$'dür ve $\lfloor k \log 3 \rfloor$ tane bir vardır. Yeni sayı $0.10$ ile başlar. Elde bütün bu birleri 0'a çevirmiştir.
:::

::: solution exr:srcd-morse
1. Boş kelimeye $[0, 1)$ aralığını verin. $u$'nun aralığı $[z, z + \delta)$ ise $u$ ve ardından bir noktaya $[z, z + r \delta)$ aralığını, $u$ ve ardından bir çizgiye $[z + r \delta, z + \delta)$ aralığını verin. İkincinin uzunluğu $(1 - r) \delta = r^2 \delta$'dır. Demek ki $u$'nun aralığının uzunluğu $r^{t(u)}$'dur. @lem:srcd-intervals içindeki gibi, iki aralığın yalnızca bir kelime ötekinin önekiyse ortak bir noktası vardır. Bir önek kodunun aralıkları $[0, 1)$ içinde yan yana durur ve uzunluklarının toplamı en çok 1'dir.
2. $q(x) = r^{t(c(x))}$ olsun. Bu sayıların toplamı en çok 1'dir, bu yüzden Gibbs eşitsizliği şunu verir:
$$ H(X) \le \sum_x p(x) \log \frac1{q(x)} = \mathbb{E}[t(c(X))] \, \log \frac1r . $$
Burada $\log \frac1r = 0.6942$ ve $1/0.6942 = 1.440$'tır.
3. Birim aralığın $I(x)$ parçalarını @sec:srcd-elias kısmındaki gibi alın ve $m_x$, $I(x)$'in orta noktası olsun. Boş kelimeyle başlayın. Aralığın uzunluğu en çok $\frac12 p(x)$ olana kadar, $m_x$ aralıkta kalacak biçimde bir nokta ya da bir çizgi ekleyin. Bu aralık $m_x$'i içerir, bu yüzden $I(x)$'in içindedir. Parçaların ortak noktası yoktur, bu yüzden kod bir önek kodudur. Son işaretten önce uzunluk $\frac12 p(x)$'ten büyüktü ve son işaret onu $r$ ya da $r^2$ ile çarpar. Demek ki $r^{t(c(x))} > \frac12 r^2 p(x)$'tir. Logaritma alın ve $\log \frac1r$'ye bölün:
$$ t(c(x)) < 2 + \frac{\log \frac1{p(x)} + 1}{\log \frac1r} . $$
$p$ üzerinden ortalama, iddiadır. Shannon, süreleri farklı böyle işaretleri makalesinin ilk bölümünde inceledi. $\log \frac1r$ sayısı, noktaların ve çizgilerin bir saniyede taşıyabileceği en büyük bit sayısıdır.
:::

::: solution exr:srcd-file
Lewis Carroll'ın “Alice's Adventures in Wonderland” kitabını, Project Gutenberg'in 11 numaralı dosyasını, yayımcının satırları olmadan alıyoruz. 154 483 baytı vardır. `examples/P5/coding/` içindeki `ContextEntropy` fonksiyonu entropileri hesaplar, `Compress` ise kodlayıcıdır. Kodlayıcı her harften sonra o harfin sayımını sabit bir adım kadar artırır. Bloğun sayımlarının toplamı o zaman $2^{16}$'dan büyükse her birini yarıya indirir ve yukarı yuvarlar. Demek ki her harften önce her sayım en az 1 ve toplam en çok $2^{16}$'dır; bu, @thm:srcd-finite-precision teoreminin $w = 32$ için verdiği $2^{30}$ sınırının çok altındadır. Tablo bayt başına biti verir.

| $k$ | Gelen bloklar | Entropi | Kodlayıcı, adım 1 | Kodlayıcı, adım 32 |
| --- | --- | --- | --- | --- |
| 0 | 1 | 4.717 | 4.731 | 4.719 |
| 1 | 79 | 3.288 | 3.624 | 3.350 |
| 2 | 1197 | 2.471 | 3.875 | 2.853 |
| 3 | 6249 | 1.772 | 4.691 | 2.911 |

1. Entropiler $k$ ile düşer, çünkü daha uzun bir geçmiş sonraki harfin belirsizliğini azaltır.
2. Entropi yalnızca son sıklıklarla olan maliyeti sayar, ama okuyucu bunları bilmez. Kodlayıcı onları öğrenmenin bedelini öder. Her $k$ baytlık bloğun kendi 256 sayımı vardır ve bunlar başta gerçek değerlerden uzaktır. $k = 0$ için maliyet küçüktür: bayt başına 0.014 bit. $k = 2$ için 1197 sayım listesi vardır ve 1 adımıyla, 1 olan başlangıç değerleri fazla ağır basar. 32'lik bir adım başlangıç değerlerinin önemini azaltır. En iyi sonuç, $k = 2$ için 55 098 bayttır.
3. $k = 3$ için entropi yine düşer, ama kodlayıcı kötüleşir. Birçok blok yalnızca birkaç kez gelir, bu yüzden sayımları hiçbir zaman iyi olmaz. Yeterince büyük bir $k$ için her blok bir kez gelir ve metin hâlâ bilgi taşıdığı hâlde entropi 0'dır. Bölüm 6 bu öğrenme maliyetini ölçer.
:::

::: solution exr:srcd-lean-kraft
Mathlib'deki teorem `InformationTheory.IsPrefixFree.finsetSum_one_div_card_pow_length_le_one`'dır. Sonlu bir kelimeler kümesinden söz eder. `hc` koşulu, hiçbir kelimenin başka bir harfin kelimesinin öneki olmadığını söyler. Demek ki $c$ fonksiyonu birebirdir ve harfler üzerinden toplam, kelimelerin kümesi üzerinden toplamdır.

```lean
import Mathlib.InformationTheory.Coding.Kraft
import Mathlib.Tactic

theorem kraft_lengths {ι : Type*} [Fintype ι] {D : ℕ} (hD : 0 < D)
    (c : ι → List (Fin D)) (hc : ∀ i j, c i <+: c j → i = j) :
    ∑ i, (1 / (D : ℝ)) ^ (c i).length ≤ 1 := by
  classical
  have : Nonempty (Fin D) := ⟨⟨0, hD⟩⟩
  have hinj : Function.Injective c := fun i j h => hc i j (h ▸ List.prefix_rfl)
  let S : Finset (List (Fin D)) := Finset.univ.image c
  have hS : InformationTheory.IsPrefixFree (S : Set (List (Fin D))) := by
    intro x hx y hy hxy
    obtain ⟨i, -, rfl⟩ := Finset.mem_image.mp (Finset.mem_coe.mp hx)
    obtain ⟨j, -, rfl⟩ := Finset.mem_image.mp (Finset.mem_coe.mp hy)
    rw [hc i j hxy]
  have h := hS.finsetSum_one_div_card_pow_length_le_one
  rw [Fintype.card_fin] at h
  calc ∑ i, (1 / (D : ℝ)) ^ (c i).length
      = ∑ w ∈ S, (1 / (D : ℝ)) ^ w.length :=
        (Finset.sum_image (f := fun w : List (Fin D) => (1 / (D : ℝ)) ^ w.length)
          fun _ _ _ _ hij => hinj hij).symm
    _ ≤ 1 := h
```
:::
