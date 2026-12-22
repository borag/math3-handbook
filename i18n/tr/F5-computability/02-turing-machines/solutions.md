---
title: Çözümler
source: content/F5-computability/02-turing-machines/solutions.md
source_hash: "1394e756"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:turm-analysis
1. Kişi elde değerini, $0$ ya da $1$, ve yöntemin neresinde olduğunu hatırlamalıdır: bir sütunu topluyor ya da bitirmiş. Sayıların uzunluğu ne olursa olsun birkaç durum yeter. Basamakların kendisi ve toplamın basamakları yazılır: yirmi basamak, bir zihin durumunun taşıyabileceğinden çok fazladır ve daha uzun sayılar daha da fazlasını isterdi.
2. Bir kişinin kesin olarak ayırt edebildiği simgeler birbirinden en az belli bir uzaklıkta durur ve bir kare yalnızca sonlu sayıda böyle şekle yer verir. $20$ basamaklı bir sayı yazımı, $20$ simgeli bir kelimedir. Kişi onu basamak basamak okur ve iki böyle yazımı yalnızca farklı oldukları basamağı okuyarak ayırt eder.
3. Kişi ilk simgeyi okur, zihin durumunda hatırlar ve kare kare kelimenin sonuna gider. Orada son simgeyi okur ve karşılaştırır. Kâğıt üzerindeki bir işaret, hangi simgelerin karşılaştırıldığını kaydedebilir. Bu, @sec:turm-examples kısmındaki Pal makinesinin planıdır.
:::

::: answer chk:turm-machine
1. Konfigürasyonlar $q_0\,1$, $1\,q_0\,\sqcup$, $11\,q_1\,\sqcup$, $1\,q_2\,1$, $q_3\,1$, $q_3\,\sqcup 1$ ve $h\,1$'dir. Çalışma $6$ adım sürer ve $2 \cdot 1 + 2 \cdot 0 + 4 = 6$.
2. Boş kelimede kafa sonsuza dek $\sqcup$ okur ve sonsuza dek sağa gider, bu yüzden çalışma hiç durmaz. $1$ girdisinde makinenin $(q_0, 1)$ için satırı yoktur, bu yüzden hemen durur ve kafanın altında $1$ kalır. $x \ge 1$ için $1^x$ girdisinde hemen durur ve çıktı $1^x$ olur. Yani makine, $x \ge 1$ için $x$ olan ve $0$'da tanımsız olan kısmi fonksiyonu hesaplar.
3. Bu, $01\,q\,\sqcup$ olur. Boş olmayan ilk hücreden, yani $0$ numaralı hücreden, kafanın solundaki hücreye kadar olan içerik $01$'dir. Kafanın sağındaki hiçbir hücre simge tutmaz, bu yüzden $v$, kafanın altındaki boşluktur.
:::

::: answer chk:turm-examples
1. $0111$ girdisinde $w = 0\,1^3$ olur, çalışma $2 \cdot 4 + 2 = 10$ adım sürer ve $1000$ bırakır. $111 = 1^3$ girdisinde $2 \cdot 3 + 3 = 9$ adım sürer ve bir simge daha uzun olan $1000$ bırakır.
2. Satırlar $q_0\,0110$, $r_0\,110$, $1\,r_0\,10$, $11\,r_0\,0$, $110\,r_0\,\sqcup$ ve $11\,t_0\,0$'dır. İlk satırda kafa $0$ numaralı hücrededir. İkincisinde $0$ numaralı hücre boştur ve kafa $1$ numaralı hücrededir.
3. İlk ve son simgeleri farklı olan kelimelerde, örneğin $01000$: ilk tur uyumsuzluğu bulur ve bu $m = 5$ için $2m + 2 = 12$ adıma mal olur. Uzunluğu $5$ olan diğer her kelime önce $2 \cdot 5 + 1 = 11$ adımlık bir tur alır, sonra en az $2$ adım daha.
:::

::: answer chk:turm-variants
1. $-3 = -2 - 1$ hücresi, $M'$ makinesinin $2$ numaralı hücresinde, alt izde tutulur. $M$'nin sola bir hareketi onu $3$ numaralı hücrenin alt izindeki $-4 = -3 - 1$ hücresine götürür, yani $M'$'nin kafası sağa gider.
2. $2^2 = 4 < 5 \le 8 = 2^3$ olduğundan $\ell = 3$. $M$'nin bir adımı, $M_2$'nin en çok $3 \cdot 3 + 2 = 11$ adımına mal olur.
3. $(28 + 1)(2 \cdot 8 + 2 \cdot 28 + 2 \cdot 2 + 5) + 2 \cdot 8 + 3 = 29 \cdot 81 + 19 = 2368$. Paket $651$ sayar, bu sınırın üçte birinden azdır: Pal2'nin kafaları girdinin hücreleri içinde kalır, bu yüzden turların çoğu uç işaretlerini dışarı doğru kaydırmaz.
:::

::: answer chk:turm-equivalence
1. $R_0$ boş bir blok olduğundan şerit $\$\#11\#1\#$'dir. $\mathrm{dec}(1, k)$ işleminden sonra şerit $\$\#1\#1\#$ olur ve makine bir sonraki komutun durumuna girer.
2. Kafa $a = 19 \bmod 3 = 1$ okur ve $b = 0$ yazar. Sonra $L' = \lfloor 5 / 3 \rfloor = 1$ ve $R' = 3 (19 - 1 + 0) + (5 \bmod 3) = 54 + 2 = 56$ olur. Şeritte, kafanın solundaki hücreler $2, 1$ ve kafadan itibaren olanlar $1, 0, 2$ tutuyordu. Yazmadan sonra $0, 0, 2$ tutarlar. Kafa, $2$ tutan hücreye geçer, bu yüzden kafadan itibaren olan hücreler $2, 0, 0, 2$'dir ve bu $2 + 2 \cdot 27 = 56$ eder. Solundaki tek hücre $1 = L'$ tutar.
3. $N = 2^1 \cdot 3^0 \cdot 5^2 = 50$. $\mathrm{inc}(1)$ işleminden sonra $3 \cdot 50 = 150$ olur.
:::

::: answer chk:turm-busy-beaver
1. $\bigl(4 \cdot 3\bigr)^{4} = 20\,736$. Bir adım bir simge yazar, bu yüzden $t$ adımdan sonra en çok $t$ hücre $1$ tutar. $\Sigma(n)$ tane $1$ bırakan bir makine bu yüzden en az $\Sigma(n)$ adım atmıştır ve $S(n) \ge \Sigma(n)$.
2. Çalışma şöyledir: boşta $A$, sonra $B$, $A$, $B$, $A$, $B$ ve son adım $H$'ye girer: $6$ adım ve şeritte $1111$. Bu, iki durumlu şampiyondur: $\Sigma(2) = 4$ ve $S(2) = 6$.
3. $M$, $\Sigma(n)$ tane $1$ bıraksın ve durduğu satır $q, a \mapsto b, D, H$ olsun. Bu satırı $H$ yerine yeni bir $X$ durumuna yönlendirin ve $X$'e $X, 1 \mapsto 1, \mathrm{R}, X$ ve $X, \sqcup \mapsto 1, \mathrm{R}, H$ satırlarını verin. Böylece $X$, $1$'lerin üzerinden sağa yürür, ilk boşluğa $1$ yazar ve durur. $1$'ler sonlu sayıdadır, bu yüzden bir boşluk bulur ve yeni makine $\Sigma(n) + 1$ tane $1$ bırakır.
:::

## Alıştırmalar

::: solution exr:turm-succ-trace
$111$ girdisinde konfigürasyonlar $\mathit{right}\,111$, $1\,\mathit{right}\,11$, $11\,\mathit{right}\,1$, $111\,\mathit{right}\,\sqcup$, $11\,\mathit{carry}\,1$, $1\,\mathit{carry}\,10$, $\mathit{carry}\,100$, $\mathit{carry}\,\sqcup 000$, $\mathit{back}\,\sqcup 1000$ ve $h\,1000$'dir: $9 = 2 \cdot 3 + 3$ adım.

$1000$ girdisinde konfigürasyonlar $\mathit{right}\,1000$, $1\,\mathit{right}\,000$, $10\,\mathit{right}\,00$, $100\,\mathit{right}\,0$, $1000\,\mathit{right}\,\sqcup$, $100\,\mathit{carry}\,0$, $10\,\mathit{back}\,01$, $1\,\mathit{back}\,001$, $\mathit{back}\,1001$, $\mathit{back}\,\sqcup 1001$ ve $h\,1001$'dir: $10 = 2 \cdot 4 + 2$ adım ve @prop:turm-binary-successor ispatında $s = 0$.
:::

::: solution exr:turm-erase
$q_0$ durumunda her simge silinir ve kafa ilerler, simge başına bir adım. İlk boşlukta, yani $n$ numaralı hücrede, makine bir kez daha sağa gider ve $h$ durumunda durur. Yani her hücre boş olarak $n + 1$ adımdan sonra durur. Çıktı kafadan ilk boşluğa kadar okunur, bu yüzden boş kelimedir: Erase, $w \mapsto \varepsilon$ sabit fonksiyonunu hesaplar.
:::

::: solution exr:turm-add-proof
Girdi, $0, \dots, x + y$ hücrelerinde $1^x \sqcup 1^y$ olsun. $q_0$ durumunda makine $x$ tane $1$'in üzerinden $x$ adımda geçer. $x$ numaralı hücredeki boşlukta $1$ yazar ve $q_1$ durumuna girer, $1$ adım. Şimdi $0, \dots, x + y$ hücrelerinin hepsi $1$ tutar. $q_1$ durumunda $x + 1, \dots, x + y$ hücrelerindeki $y$ tane $1$'in üzerinden $y$ adımda geçer ve $x + y + 1$ numaralı hücredeki boşlukta döner, $1$ adım. $q_2$ durumunda $x + y$ numaralı hücredeki $1$'i siler, $1$ adım. $q_3$ durumunda $1$ tutan $x + y - 1, \dots, 0$ hücrelerinin üzerinden $x + y$ adımda sola yürür ve $-1$ numaralı hücredeki boşlukta döner, $1$ adım. Bu, onu $0$ numaralı hücrede $h$ durumuna getirir. Şerit, $0, \dots, x + y - 1$ hücrelerinde $1^{x + y}$ tutar, başka yerde boştur. Toplam $x + 1 + y + 1 + 1 + (x + y) + 1 = 2x + 2y + 4$ olur.

$x = y = 0$ olduğunda şerit boştur. Çalışma $q_0\,\sqcup$, $1\,q_1\,\sqcup$, $q_2\,1$, $q_3\,\sqcup$, $h\,\sqcup$ biçimindedir: $0$ numaralı hücreye yazılan $1$ yeniden silinir ve makine $4$ adım sonra $0$ numaralı hücrede, boş çıktıyla, yani $0$ sayısıyla durur. Yukarıdaki sayım, $x + y - 1 = -1$ ile, yani boş bir yürüyüşle geçerlidir.
:::

::: solution exr:turm-shift
Durumda okunan son simgeyi taşıyın. Satırlar $a \in \{ 0, 1 \}$ için $q_0, a \mapsto \sqcup, \mathrm{R}, c_a$, ayrıca $q_0, \sqcup \mapsto \sqcup, \mathrm{R}, h$; $a, e \in \{ 0, 1 \}$ için $c_a, e \mapsto a, \mathrm{R}, c_e$; $c_a, \sqcup \mapsto a, \mathrm{L}, b$; ve $b, e \mapsto e, \mathrm{L}, b$, $b, \sqcup \mapsto \sqcup, \mathrm{R}, h$ biçimindedir. $c_a$ durumunda makine taşıdığı simgeyi yazar ve okuduğunu alır. Uzunluğu $n \ge 1$ olan bir kelimede sağa $n + 1$ adım ve geri $n$ adım, toplam $2n + 1$ adım sürer. Boş kelimede $1$ adım sürer. Alfabeye $\$$ ve $\#$ eklenirse aynı satırlar @alg:turm-from-regm algoritmasındaki kaydırmadır.
:::

::: solution exr:turm-copy-count
$w = a_0 \cdots a_{n - 1}$ olsun. İddia: $0 \le j < n$ için $j$. turdan önce $0, \dots, n - 1$ hücreleri $w$ tutar ve $n$ numaralı hücre boştur. $n + 1, \dots, n + j$ hücreleri $a_0 \cdots a_{j - 1}$ kopyasını tutar ve makine $j$ numaralı hücrede $q_0$ durumundadır. $j$. tur $a_j$'yi $1$ adımda işaretler, $n - j - 1$ hücreyi geçerek $n$ numaralı hücreye varır, boşluğu $1$ adımda, ardından kopyanın $j$ hücresini geçer. $a_j$'yi $n + j + 1$ numaralı hücreye $1$ adımda yazar. Bu $n + 2$ adımdır. Geri dönüşte $b$, kopyanın $j$ eski hücresini geçer ve boşlukta $a$ olur, $j + 1$ adım. $a$, $w$'nin $n - j - 1$ hücresini geçer ve işareti $1$ adımda geri koyar. Bu $n + 1$ adımdır ve makine, iddianın $j + 1$ için istediği gibi, $j + 1$ numaralı hücrede $q_0$ durumundadır. Bir tur $2n + 3$ adıma mal olur.

$n - 1$. turdan sonra makine boşlukta $q_0$ durumundadır. $e$ olur, $1$ adım, $w$'nin $n$ hücresi üzerinden sola yürür ve $-1$ numaralı hücrede dönerek $0$ numaralı hücrede $h$ durumuna gelir, $n + 1$ adım. Toplam $n(2n + 3) + n + 2 = 2n^2 + 4n + 2 = 2(n + 1)^2$ olur.
:::

::: solution exr:turm-unary-binary
1. Girdinin soluna, arada bir boşlukla, sayaç olarak $0$ yazın. Sonra tekrarlayın: girdinin son $1$'ine kadar sağa yürüyüp onu silin, sayaca kadar sola yürüyüp ona Succ uygulayın ve onun ilk simgesinde bitirin. Sağa yürüyüş artık $1$ bulamadığında boşluğu silin ve sayaçta durun. $j$ turdan sonra sayaç $j$'nin yazılışını tutar, yani sonunda $x$'inkini tutar. Bir tur $O(x + \log x)$ adıma mal olur, bu yüzden makine $O(x^2)$ adım sürer.
2. Tekrarlayın: sayı $0$ ise onu silin ve sağındaki $1$ bloğunda durun. Değilse ondan $1$ çıkarın ve sağındaki birli bloğa bir $1$ ekleyin. Çıkarma, $0$ ile $1$'in rolleri birbiriyle değiştirilmiş Succ'tır. Baştaki sıfır ortaya çıkınca silinir. $x$ turdan sonra sayı $0$'dır ve blok $1^x$'tir.
3. $M$, $f$'yi birli gösterimde hesaplıyorsa, ikiliyi birliye çeviren, $M$'yi çalıştıran ve geri çeviren makine, üç makineyi art arda çalıştırarak $f$'yi ikili gösterimde hesaplar. @def:turm-computable tanımındaki çıktı koşulu, yani diğer her hücrenin boş olması, her makinenin öncekinin bıraktığı yerden başlamasını sağlar. Diğer yön, çevirilerin sırası değiştirilerek aynıdır.
:::

::: solution exr:turm-anbn
$q_0$ durumunda bir $a$ silinir ve makine $r$ durumunda sona kadar sağa yürür, $t$ durumuna geçer ve orada bir $b$ siler. Sonra $k$, silinmeden kalan ilk simgeye geri yürür ve $q_0$'a gider. $q_0$ durumunda bir boşluk, her simgenin eşleştiği anlamına gelir, bu yüzden makine $1$ yazar. $q_0$ durumunda bir $b$ ya da $t$ durumunda bir $a$ veya boşluk uyumsuzluk demektir: makine kalanı siler ve $0$ yazar. Bu, paketteki AnBn tablosudur. Her tur baştan $a$'yı ve sondan $b$'yi kaldırır ve ancak ve ancak $u$ kümedeyse $w = a\,u\,b$ kümededir. Bu, uzunluk üzerinden tümevarımla doğruluğu verir. $a^m b^m$ girdisinde bir tur $1 + (2m - 1) + 1 + 1 + (2m - 2) + 1 = 4m + 1$ adıma mal olur ve son $2$ adım sürer. Yani $a^n b^n$ üzerindeki çalışma $\sum_{m = 1}^{n} (4m + 1) + 2 = 2n^2 + 3n + 2$ adım sürer, yani $n^2$ mertebesindedir.
:::

::: solution exr:turm-bounded-space
1. $m = n + 2c + 1$ olsun. $-c, \dots, n + c$ dışındaki her hücre başlangıçta boştur ve hiç ziyaret edilmez, bu yüzden boş kalır. O hâlde çalışmanın bir konfigürasyonu durumla, kafanın $m$ hücre arasındaki konumuyla ve $m$ hücrenin içeriğiyle belirlenir: en çok $N = |Q| \cdot m \cdot |\Gamma|^m$ konfigürasyon. Çalışma $N$ adım sürerse ilk $N + 1$ konfigürasyonu arasında eşit iki konfigürasyon vardır ve bir konfigürasyona geri dönen çalışma hiç durmaz.
2. Makineyi $N$ adım çalıştırın. Durmuşsa cevap evettir. Hücrelerin dışına çıkmışsa hipotez geçersizdir. Aksi hâlde hiç durmaz. Sınır için $c$'nin önceden bilinmesi gerekir. Durmayan bir çalışma gitgide daha fazla hücre ziyaret edebilir ve onun için hiçbir $c$ bilinmez. Bölüm 6, genel olarak durmaya hiçbir algoritmanın karar veremediğini gösterir.
:::

::: solution exr:turm-regm-input
1. Şerit $0, \dots, 3$ hücrelerinde $1, 1, 0, 1$ tutar, bu yüzden $R = 1 + 2 + 0 + 8 = 11$ ve $L = 0$.
2. $q_0$ durumunda kafa $11 \bmod 2 = 1$ okur. Makine $1$ yazar ve sağa gider, bu yüzden $L = 2 \cdot 0 + 1 = 1$ ve $R = \lfloor (11 - 1 + 1)/2 \rfloor = 5$. Sonra $5 \bmod 2 = 1$ okur, $1$ yazar, sağa gider: $L = 3$, $R = \lfloor 5/2 \rfloor = 2$. Sonra $2 \bmod 2 = 0$, yani boşluğu okur, $1$ yazar ve sağa giderek $q_1$ durumuna girer: $L = 2 \cdot 3 + 1 = 7$ ve $R = \lfloor 3/2 \rfloor = 1$. Şeritte konfigürasyon $111\,q_1\,1$'dir: kafanın solunda üç $1$, yani $7$ sayısı, ve kafadan itibaren bir $1$, yani $1$ sayısı.
:::

::: solution exr:turm-two-tapes-copy
$c$ durumunda 1. şeridin her simgesini 2. şeride kopyalayın ve iki kafayı da sağa götürün. Boşlukta 1. kafayı boşluktan sonraki hücreye sağa, 2. kafayı sola götürün ve $d$ durumuna girin. $d$ durumunda 2. kafayı kelimesinden önceki boşluğa kadar sola ve ilk simgeye geri götürün. $e$ durumunda 2. şeridi 1. şeride kopyalayın ve iki kafayı da sağa götürün. Boşlukta 1. kafayı $0$ numaralı hücreye, kopyanın, boşluğun ve kelimenin üzerinden, $2n + 1$ hücre geri yürütün. Her evre kelimeyi bir ya da iki kez geçer ve makine en çok $5n + 5$ adım sonra durur. $k = 2$ ile simülasyon, @eq:turm-square-bound gereğince en çok $(5n + 6)(12n + 19) + 2n + 3$ adım sürer, yani yaklaşık $60 n^2$, çıktı için ayrıca $O(n)$. Copy $2(n + 1)^2$ sürer, yani yaklaşık $2 n^2$. İkisi de karedir. Doğrudan makinenin sabiti daha küçüktür, çünkü her adımda tüm sütunları taramak yerine her turda bir simge taşır.
:::

::: solution exr:turm-beaver-bounds
1. $A_1, \dots, A_n$ durumlarını alın. Satırlar $i < n$ için $A_i, \sqcup \mapsto 1, \mathrm{R}, A_{i + 1}$ ve $A_n, \sqcup \mapsto 1, \mathrm{R}, H$ olsun, $1$ üzerindeki satırlar keyfî seçilsin. Boş şeritte kafa yalnızca boşluklarla karşılaşır, bu yüzden çalışma $n$ adım sürer ve $n$ tane $1$ bırakır. Yani $\Sigma(n) \ge n$ ve $S(n) \ge n$.
2. $M$, $q, a \mapsto b, D, H$ satırıyla $S(n)$ adım sonra dursun. Bu satırı, $X, \sqcup \mapsto \sqcup, \mathrm{R}, H$ ve $X, 1 \mapsto 1, \mathrm{R}, H$ satırlarına sahip yeni bir $X$ durumuna yönlendirin. Yeni makinenin $n + 1$ durumu vardır ve bir adım sonra durur.
:::

::: solution exr:turm-two-symbols-proof
@thm:turm-equivalence gereğince $f$, $R_0, \dots, R_m$ yazmaçlarına sahip bir $P$ programıyla hesaplanır. Şerit $1^{r_0 + 1} \sqcup 1^{r_1 + 1} \sqcup \cdots \sqcup 1^{r_m + 1}$ tutar ve kafa ilk hücrede bekler.

1. Her blok en az bir $1$ tutar, bu yüzden tek bir boşluk iki bloğu ayırır ve art arda iki boşluk sonu işaretler. $\mathrm{inc}(r)$, $r$ boşluğu geçer ve bloğun ilk hücresine $1$ yazar. Şeridin geri kalanını sondaki iki boşluğa kadar bir hücre sağa kaydırır ve bunu yaparken durumda bir simge taşır. Sonra ilk bloğun solundaki iki boşluğa geri yürür. $\mathrm{dec}(r, k)$, $R_r$ bloğunu bulur. İlk $1$'inden sonraki hücre boşsa yazmaç $0$'dır ve makine $I_k$'ye gider. Değilse şeridi baştan bloğun ilk $1$'ine kadar bir hücre sağa kaydırır, bu o $1$'i siler, ve devam eder.
2. $k$ argüman sayısı sabittir, bu yüzden durum $k$'ye kadar sayabilir. Girdinin ayırıcıları, $0$ numaralı hücreden itibaren ilk $k - 1$ boşluktur ve girdi bunlardan sonraki ilk boşlukta biter. Sırayla $i = 1, \dots, k$ için makine $i$. bloğun başına bir $1$ ekler ve girdinin geri kalanını bir hücre sağa kaydırır. Kaydırma sırasında geçtiği ayırıcıları sayar, böylece son ayırıcıyı ne zaman geçtiğini bilir ve son bloğun sonunda durur. Sonra sonuna $R_{k + 1}, \dots, R_m$ bloklarının $1$'ini ekler ve $R_0$ bloğunun $1$'ini girdinin iki hücre soluna yazar, bu bloklar arasında bir boşluk bırakır. $P$ durduğunda makine $R_0$ dışındaki her bloğu siler, onun bir $1$'ini siler ve kalan ilk $1$'de, $r_0 = 0$ ise bir boşlukta durur.

Böylece makine yalnızca $\sqcup$ ve $1$ kullanır ve @eq:turm-registers yerine bu blokları koyarak @thm:turm-simulates-regm teoreminin ispatıyla $f$'yi hesaplar.
:::

::: solution exr:turm-simulates-regm-steps
Şerit $\$$'ı, yazmaçların $1$'lerini ve $m + 1$ ayırıcıyı tutar. Her yazmaç $x_i$ ya da $0$ ile başlar ve $P$'nin her adımı en çok bir $1$ ekler, bu yüzden $t$ adımdan sonra en çok $x_1 + \cdots + x_k + t + m + 2$ hücre boş değildir ve bunlar bitişiktir. Bu sayıya $s$ deyin. Hazırlık girdiyi iki kez dolaşır, $O(s)$ adım. Bir komut $\$$'tan kendi bloğuna yürür ve $\$$'a döner. Bloğun bir yanındaki şerit kısmını bir hücre kaydırabilir, bu bir geçişe ve bir geri yürüyüşe mal olur. Bu $O(s)$ adımdır. Temizlik şeridi bir ya da iki geçişte siler, $O(s)$. Yani $M_P$, $O(s) + t \cdot O(s) + O(s) = O((t + 1)\,s)$ adım sürer.
:::

::: solution exr:turm-minsky
1. Yazmaçlara $A$ ve $B$ deyin, makrolar arasında $B = 0$ olsun ve goto için $z$ kullanın. $A$'yı $p$ ile çarpmak için: $\mathrm{dec}(A, k')$ döngüsü kurun, sonra $p$ kez $\mathrm{inc}(B)$, sonra döngüye goto. $k'$ noktasında $B$'yi $\mathrm{dec}(B, \cdot)$ ve $\mathrm{inc}(A)$ ile $A$'ya geri taşıyın. $p$ testi için: $a_0, \dots, a_{p - 1}$ satırlarının her biri $\mathrm{dec}(A, r_j)$ çalıştırır, sonra $a_{j + 1}$'e gider. Yalnızca $a_{p - 1}$, $B$'ye $1$ ekler ve $a_0$'a gider. $A$, $a_j$'de tükendiğinde $B = \lfloor N/p \rfloor$ olur ve kalan $j$'dir, satır bunu tutar. $r_0$'da $B$'yi $A$'ya taşıyın ve devam edin: $A = N/p$. $j > 0$ için $r_j$'de $B$'yi $p$ ile çarparak $A$'ya taşıyın, $j$ tane $\mathrm{inc}(A)$ satırıyla $A$'ya $j$ ekleyin ve $k$'ye gidin: $A$ yine $N$ olur.
2. $\mathrm{inc}(i)$ yerine “$A$'yı $p_i$ ile çarp”, $\mathrm{dec}(i, k)$ yerine $k$ hedefli $p_i$ testini koyun. $\mathrm{halt}$'ı ve programın dışındaki hedefleri 3. maddedeki bitiş rutinine yönlendirin. $p_i$, $N$'yi ancak ve ancak $r_i > 0$ ise böldüğünden, $\mathrm{dec}$ devam ettiğinde test devam eder, $\mathrm{dec}$ atladığında test atlar. $p_i$'ye bölmek $r_i$'yi bir azaltır, çarpmak bir artırır. Yani $P$'nin adımları üzerinden tümevarımla, program $P$'nin bir satırının bloğuna her ulaştığında $A$, $P$'nin yazmaçlarının $N$ kodunu tutar.
3. $2^x$ girdisi $R_1$ içindedir. $A = R_1$ ve $B = R_0$ alın. Başlangıçta tekrarlayın: $2$ testi yapın. Bölüyorsa $3$ ile çarpın ve tekrarlayın, bölmüyorsa devam edin. Bu, $2^x$'i $3^x$'e çevirir, yani diğer yazmaçlar $0$ iken $r_1 = x$'in koduna. Sonda $i = 1, \dots, m$ için $p_i$ testini başarısız olana kadar tekrarlayın. Bu, $A$'da $2^{r_0}$ bırakır. Onu $R_0$'a taşıyın.
:::

::: solution exr:turm-turing1937
1. $b, c, e, f$ durumları ve $b$ başlangıcıyla satırlar $b, \sqcup \mapsto 0, \mathrm{R}, c$; $c, \sqcup \mapsto \sqcup, \mathrm{R}, e$; $e, \sqcup \mapsto 1, \mathrm{R}, f$; $f, \sqcup \mapsto \sqcup, \mathrm{R}, b$'dir. Turing'in tablosu hareketsiz ya da birden çok hareketli bir satıra izin verir. Burada her satır bir kez yazar ve bir kez hareket eder. Diyagram bir köşegendir: $t$. satırda kafa $t$ numaralı hücrededir ve onun solundaki $0, 2, 4, \dots$ hücreleri $0, 1, 0, \dots$ tutar.
2. F-kareleri sonucu tutar ve o hiç silinmez. E-kareleri, makinenin çalışırken sildiği ve yeniden yazdığı işaretleri tutar, tıpkı Copy'nin $X$ ve $Y$ ile yaptığı gibi. @alg:turm-multitape algoritmasındaki izler aynı fikri kullanır, yalnızca işaretler simgelerin arasında değil yanında durur.
3. $1^n$ girdisinden $n$. basamağı hesaplayan bir $M$ makinesi, dairesiz bir makine verir. Sırayla $n = 1, 2, 3, \dots$ için bir çalışma alanına $1^n$ yazar ve $M$'yi çalıştırır. Basamağı bir sonraki F-karesine kopyalar ve çalışma alanını siler. Her basamak sonlu sayıda adımdan sonra yazılır, bu yüzden sonsuz sayıda basamak yazılır. Tersine, dairesiz bir makineden ve $1^n$'den, makineyi $n$ basamak yazana kadar çalıştırın, ki dairesiz olduğu için bu gerçekleşir, ve $n$. basamağı çıktı olarak verin. Turing'in makineleri bir F-karesine yazılmış basamağı hiç silmediğinden, yazılan $n$. basamak sayının $n$. basamağıdır.
:::

::: solution exr:turm-minsky1961
1. Minsky, her Turing makinesinin iki sayaçlı bir makineyle simüle edildiğini ispatlar. İspatı önce şeridi, @thm:turm-regm-simulates teoremindeki gibi, sayılarla kodlar, sonra birkaç sayacı, @prop:turm-two-counters önermesindeki gibi, $2^a 3^b 5^c \cdots$ biçiminde asal kuvvetlerinin tek bir çarpımıyla kodlar.
2. Bir etiket sisteminin sonlu bir alfabesi, bir $v$ sayısı ve her harf için bir kelimesi vardır. Bir adım kelimenin ilk harfine bakar, ilk $v$ harfi siler ve o harfin kelimesini sona ekler. Etiket problemi, verilen bir kelimeden başlayan bir etiket sisteminin boş kelimeye ulaşıp ulaşmadığını sorar. Durma probleminden bir indirgeme, her makineyi ve girdiyi bir algoritmayla bir etiket sistemine ve bir kelimeye öyle çevirmelidir ki makine ancak ve ancak etiket sistemi duruyorsa dursun. Minsky etiket sistemini iki sayaçlı makineden kurar, iki sayacın önemi buradan gelir.
:::

::: solution exr:turm-compute
1. `TestStatedCounts` testi, Succ'ın $2n + 2$ ve $2n + 3$ sayılarını, Copy'nin $2(n + 1)^2$ sayısını ve Pal'in $\frac{(n + 1)(n + 2)}{2} + 1$ sınırını $\{ 0, 1 \}$ üzerindeki uzunluğu en çok $10$ olan tüm kelimelerde kontrol eder. Pal'in palindromlarda sınıra tam olarak ulaştığını ve $x, y \le 10$ için Add'in sayılarını kontrol eder.
2. `TestSearch3` testi, $n = 1, 2, 3$ için $\Sigma \ge 1, 4, 6$ ve $S \ge 1, 6, 21$ bulur. $64$, $20\,736$ ve $16\,777\,216$ makineden $50$ adımda duranlar sırasıyla $32$, $9784$ ve $7\,571\,840$'tır. $n = 3$ için birkaç saniye sürer.
3. `FromRegm(Mult, 2)` makinesinin $78$ durumu vardır. $2, 3$ girdisinde $1277$ adım sonra durur, Mult için bu $49$'dur. $3, 4$ girdisinde $3496$ adım sonra durur, Mult için $94$. Her komut, yazmaçlarla büyüyen şerit üzerinde bir yürüyüşe mal olur.
:::

::: solution exr:turm-lean
`Turing.Tape Γ`, kafanın altındaki `head` simgesine ve ondan dışarı doğru giden, `Turing.ListBlank Γ` türünde `left` ve `right` adlı iki listeye sahip bir yapıdır. Her biri bir liste ve ardından sonsuza dek boşluklardır. Boşluk, `Γ` içindeki varsayılan elemandır, `[Inhabited Γ]` hipotezinin nedeni budur. Yani bir Mathlib şeridi, $u\,q\,v$ kelimeleri gibi, bir kaydırma farkıyla bizim şeridimizdir: kafa her zaman orijindedir ve bir hareket listeleri kaydırır. `Turing.Tape.move_left_right`, sola ve sonra sağa bir hareketin şeridi geri verdiğini, simp lemması olan `Turing.Tape.move_right_left` ise sağa ve sonra sola bir hareket için aynısını söyler.

```lean
import Mathlib

example {Γ : Type} [Inhabited Γ] (T : Turing.Tape Γ) :
    (T.move Turing.Dir.left).move Turing.Dir.right = T :=
  Turing.Tape.move_left_right T

example {Γ : Type} [Inhabited Γ] (T : Turing.Tape Γ) :
    (T.move Turing.Dir.right).move Turing.Dir.left = T := by
  simp
```
:::
