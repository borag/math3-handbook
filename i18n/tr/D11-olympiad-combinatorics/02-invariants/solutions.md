---
title: Çözümler
source: content/D11-olympiad-combinatorics/02-invariants/solutions.md
source_hash: "2f718dd8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ivt-what-stays
1. Tahtadaki sayıların toplamı bir değişmezdir, çünkü hamle $a + b$ çıkarır ve $a + b$ ekler. Toplam 55 ile başlar, bu yüzden hamlelerin sırası ne olursa olsun son sayı 55'tir.
2. Her hamlede bir para çevrilirse TT, TY, YY, YT durumları dört ayrıtlı bir döngü oluşturur ve tek bir bileşen vardır. İki para birden çevrilirse TT, YY ile ve TY, YT ile birleşir, bu yüzden iki bileşen vardır.
3. $a, b \ge 0$ için $\lvert a - b \rvert \le \max(a, b)$ olduğundan yeni sayı, tahtadaki en büyük sayıdan büyük olmaz. Son sayı en çok 10'dur ve tek sayı olduğu için en çok 9'dur.
:::

::: answer chk:ivt-parity
1. Hayır. At hamlesi açık renkli bir kareden koyu renkli bir kareye ya da tersine gider, bu yüzden atın bulunduğu karenin rengi her hamlede değişir. 25 hamleden sonra at öbür renkte durur.
2. Üç bardağı çevirmek dik duran bardakların sayısını $-3$, $-1$, $1$ ya da $3$ kadar, yani tek sayı kadar değiştirir. Bu yüzden bu sayının paritesi her hamlede değişir. Sayı 0'dan 8'e gider, ikisi de çifttir, bu yüzden hamle sayısı çifttir. Bardaklar 1'den 8'e numaralanırsa işe yarayan dört hamle $\{1, 7, 8\}$, $\{2, 7, 8\}$, $\{3, 7, 8\}$ ve $\{4, 5, 6\}$'dır: 7 ve 8 numaralı bardaklar üç kez, öbürleri bir kez çevrilir.
3. Hayır. 1 numaralı lamba 1 sınıfında, 5 numaralı lamba 2 sınıfındadır; bu yüzden $c_0 = 0$, $c_1 = 1$ ve $c_2 = 1$ olur ve $c_0 + c_1$ tek sayıdır.
:::

::: answer chk:ivt-remainders
1. Kahverengi. Hepsinin kahverengi olabilmesi için $g \equiv c \pmod 3$ gerekir ve $14 \equiv 17$'dir. Gri için $15 \equiv 17$, koyu kırmızı için $14 \equiv 15$ gerekirdi ve ikisi de tutmaz. @exr:ivt-chameleons ile kahverengiye ulaşılabildiği görülür.
2. $W = 0 \cdot 1000 + 1 \cdot 1011 = 1011 \equiv 1 \pmod 5$, bu yüzden oyun ancak 1 numaralı köşede kazanılabilir.
3. MIIIIII 6 tane I harfi içerir, MUUU hiç içermez ve 3, hem 6'yı hem 0'ı böler; bu yüzden önerme ikisini de eler. MUII 2 tane I harfi içerir ve önerme onu elemez. (Şöyle elde edilebilir: MI, MII, MIIII, MIIIIIIII, MIIIIIIIIU, MUIIIIIU, MUIIUU, MUII.)
:::

::: answer chk:ivt-algebraic
1. $1 + x$ değerlerinin çarpımı $2 \cdot 3 \cdot 4 \cdot 5 = 120$'dir, bu yüzden son sayı $x$ için $1 + x = 120$ ve $x = 119$ olur.
2. Çarpmaya göre terslerin toplamı bir değişmezdir, $2 + 3 + 6 = 11$; bu yüzden son sayı $\frac{1}{11}$'dir.
3. Çarpımı 144 olan $3, 4, 12$ ile başlayın ve hamleyi $a = 3$, $b = 4$ için uygulayın. Yeni ikili $\frac{9 - 16}{5} = -\frac75$ ve $\frac{12 + 12}{5} = \frac{24}{5}$ olur ve çarpım $-\frac75 \cdot \frac{24}{5} \cdot 12 = -\frac{2016}{25}$ olur.
:::

::: answer chk:ivt-permutations
1. $2\,4\,1\,3$ içinde inversiyonlar $(2, 1)$, $(4, 1)$ ve $(4, 3)$'tür, yani 3 tanedir. $4\,3\,2\,1$ içinde her ikili bir inversiyondur, yani $\binom42 = 6$ tanedir.
2. Hayır. Liste $15, 14, \dots, 1, 16$ biçimindedir. İlk 15 bileşen ters sıradadır, bu $\binom{15}{2} = 105$ inversiyon verir ve sondaki 16 bileşeni hiç inversiyon eklemez. $d = 0$ ile toplam 105'tir ve bu tek sayıdır.
3. $1\,2\,3$ içinde ilk iki bileşeni takas ederek $2\,1\,3$ elde edin, sonra son ikisini takas ederek $2\,3\,1$ elde edin. İki takas gerekir: yalnızca bir takas tek permütasyon verirdi. İnversiyonlar $(2, 1)$ ve $(3, 1)$'dir, yani ikidir ve bu çifttir.
:::

::: answer chk:ivt-complete
1. 2 ve 3 numaralı lambalar 2 ve 0 sınıflarındadır, bu yüzden $c_0 = 1$, $c_1 = 0$, $c_2 = 1$ olur ve $c_0 + c_1$ tek sayıdır: duruma ulaşılamaz. 1, 2, 4, 5 numaralı lambalar $c_0 = 0$, $c_1 = 2$, $c_2 = 2$ verir, bu yüzden iki toplam da çifttir ve $\{1, 2, 3\}$ ile $\{3, 4, 5\}$ üzerindeki hamleler duruma ulaştırır.
2. Satır toplamları $(r_1, r_2)$, $(2, 0)$, $(1, 1)$ ya da $(0, 2)$'dir ve sütun toplamları da aynı üç seçenekten biridir. $3 \cdot 3 = 9$ ikilinin her biri tek bir sınıftır.
3. Hayır. Listede tek inversiyon $(8, 7)$ vardır ve boşluk köşesindedir, bu yüzden $\operatorname{inv} + d = 1$ tek sayıdır.
:::

## Alıştırmalar

::: solution exr:ivt-board-thirty
Tahtadaki toplam $\lvert a - b \rvert - (a + b) = -2\min(a, b)$ kadar değişir, bu çift bir sayıdır; bu yüzden toplamın paritesi bir değişmezdir. Toplam $1 + 2 + \dots + 30 = 465$ ile başlar ve bu tek sayıdır. Sonda toplam, son sayıdır, bu yüzden son sayı da tek sayıdır.
:::

::: solution exr:ivt-cups
Dört bardağı çevirmek dik duran bardakların sayısını $-4$, $-2$, $0$, $2$ ya da $4$ değiştirir, bu yüzden bu sayının paritesi bir değişmezdir. Sayı 0 ile başlar ve 7 ile bitmelidir, bu yüzden bu imkânsızdır. Hamle başına beş bardakla, bardaklara $A, B, C, D, 1, 2, 3$ deyin ve $\{A, B, C, D, 1\}$, $\{A, B, C, D, 2\}$ ve $\{A, B, C, D, 3\}$ bardaklarını çevirin. $A, B, C, D$ bardaklarının her biri üç kez, 1, 2, 3 bardaklarının her biri bir kez çevrilir; bu yüzden her bardak tek sayıda kez çevrilir ve dik biter.
:::

::: solution exr:ivt-inversions-count
$5\,1\,4\,2\,3$ içinde 5 bileşeni kendinden küçük dört bileşenin önündedir, 4 bileşeni iki bileşenin önündedir; bu yüzden 6 inversiyon vardır. $2\,3\,4\,5\,1$ içinde yalnızca 1 bileşeni yerinde değildir ve kendinden büyük dört bileşenin arkasındadır; bu yüzden 4 inversiyon vardır. İki permütasyon da çifttir.
:::

::: solution exr:ivt-sum-board
Bir hamle tahtadaki toplamı 1 azaltır ve tahtadaki sayıların adedini de 1 azaltır. Bu yüzden toplamdan adedi çıkarınca bir değişmez elde ederiz. Değişmez $210 - 20 = 190$ ile başlar. Sonda tek bir $x$ sayısı kalır ve $x - 1 = 190$ olur, yani $x = 191$.
:::

::: solution exr:ivt-difference-final
Toplam, tek sayı olan 55 ile başlar, bu yüzden son sayı da tek sayıdır. Kısım 1'deki kontrole göre en büyük sayı hiç büyümez, bu yüzden son sayı en çok 10'dur. Yani son sayı $1, 3, 5, 7, 9$ sayılarından biridir.

Bunların her biri son sayı olabilir. $(10, 9)$, $(8, 7)$, $(6, 5)$, $(4, 3)$, $(2, 1)$ hamleleri beş tane 1 bırakır ve bunların dördü ikişer ikişer sıfırlanır: son sayı 1'dir. $(10, 7)$, $(9, 8)$, $(6, 5)$, $(4, 3)$, $(2, 1)$ hamleleri $3, 1, 1, 1, 1$ bırakır; dört 1 sıfırlanır ve son sayı 3'tür. $(2, 3)$, $(4, 5)$, $(6, 7)$, $(8, 9)$ hamleleri $1, 1, 1, 1, 1, 10$ bırakır. 1'lerden $j$ tanesini 10'dan birer birer çıkarın, $10 - j$ elde edin ve öbür $5 - j$ tane 1'i ikişer ikişer sıfırlayın. $j = 5$, $j = 3$ ve $j = 1$ ile son sayı sırasıyla 5, 7 ve 9 olur.
:::

::: solution exr:ivt-chameleons
Durumu (gri, kahverengi, koyu kırmızı) olarak yazın; başlangıç $(14, 15, 17)$'dir. Bir gri ile bir koyu kırmızı bukalemunun on dört karşılaşması $(0, 43, 3)$ verir. Bir kahverengi ile bir koyu kırmızı bukalemunun bir karşılaşması $(2, 42, 2)$ verir. Bir gri ile bir koyu kırmızı bukalemunun iki karşılaşması daha $(0, 46, 0)$ verir ve 46 bukalemunun hepsi kahverengi olur.
:::

::: solution exr:ivt-product-board
@prop:ivt-product-board gereğince tahtadaki $1 + x$ değerlerinin çarpımı bir değişmezdir. Çarpım $2 \cdot 3 \cdots (n + 1) = (n + 1)!$ ile başlar, bu yüzden son sayı $(n + 1)! - 1$'dir.
:::

::: solution exr:ivt-harmonic
$\frac{a + b}{ab} = \frac1a + \frac1b$ olduğundan sayıların çarpmaya göre terslerinin toplamı bir değişmezdir. Toplam $1 + \frac12 + \dots + \frac16 = \frac{49}{20}$ ile başlar. Son sayı onun çarpmaya göre tersidir, yani $\frac{20}{49}$.
:::

::: solution exr:ivt-cycle-parity
Bir $(a_1\,a_2 \dots a_m)$ devri, sondan başa doğru yapılan $m - 1$ takasın çarpımıdır: $a_1$ ile $a_2$, sonra $a_1$ ile $a_3$ ve böylece $a_1$ ile $a_m$'ye kadar. Bir sabit nokta $m = 1$ olan bir devirdir ve hiç takas gerektirmez. $p$'nin devirlerinin uzunlukları $m_1, \dots, m_c$ ise $p$, $\sum (m_j - 1) = n - c$ takasın çarpımıdır ve @cor:ivt-swap-count gereğince $\operatorname{inv}(p) \equiv n - c \pmod 2$ olur. Uzunluğu çift bir $m$ sayısı olan bir devir ile $n - m$ sabit nokta $c = n - m + 1$ devir verir, bu yüzden $n - c = m - 1$ tek sayıdır.
:::

::: solution exr:ivt-shifted-fifteen
Hayır. Liste $16, 1, 2, \dots, 15$ biçimindedir. 16 bileşeni kendinden küçük 15 bileşenin önünde durur ve geri kalanlar sıradadır, bu yüzden 15 inversiyon vardır. Boşluk, sağ alt köşeden 3 satır ve 3 sütun uzaktadır, bu yüzden $d = 6$ olur. $15 + 6 = 21$ toplamı tek sayıdır ve @thm:ivt-fifteen gereğince konum çözülemez.
:::

::: solution exr:ivt-knights
Kareleri satıra (üst, orta, alt) ve sütuna (sol, orta, sağ) göre adlandırın. Merkezden hiçbir at hamlesi yapılamaz ve öbür sekiz kare arasındaki at hamleleri tek bir döngü oluşturur: sol üst, sağ orta, sol alt, orta üst, sağ alt, sol orta, sağ üst, orta alt ve yeniden sol üst. Bir at bu döngü üzerinde boş bir komşuya gider, bu yüzden hiçbir at bir başkasını geçemez ve dört atın döngü etrafındaki sırası bir değişmezdir.

Köşeler döngüde sol üst, sol alt, sağ alt, sağ üst sırasıyla gelir. Başlangıçta bu sıradaki renkler beyaz, siyah, siyah, beyazdır: iki beyaz at döngüsel sırada komşudur. Beyaz atlar iki karşıt köşedeyken bu sıradaki renkler dönüşümlüdür: beyaz, siyah, beyaz, siyah. Bu yüzden bu dizilişe ulaşılamaz. (Bir bilgisayar araması 280 ulaşılabilir diziliş bulur; bunların arasında renkleri değiş tokuş edilmiş olan da vardır ve o 16 hamle ister.)
:::

::: solution exr:ivt-bfs-code
`Moves` tahtasını 2 satırlı ve 3 sütunlu bir tahtaya, `Solved` konumunu da $1\,2\,3\,4\,5\,0$ konumuna çevirin. Arama 360 konum bulur. En uzak konum 21 hamle ister ve böyle tek bir konum vardır: üst satırda $4\,5$ ve boşluk, alt satırda $1\,2\,3$. Dikey bir hamle listenin üç yer arayla iki bileşenini takas eder, bu yüzden @thm:ivt-fifteen ispatı, $d$ boşluğun sağ alt köşeye uzaklığı olmak üzere aynen geçerlidir. $\operatorname{inv} + d$ değerinin paritesi $6! = 720$ dizilişi 360'lık iki yarıya ayırır ve arama yarılardan birinin hepsine ulaşır, bu yüzden test tamdır.
:::

::: solution exr:ivt-lean
Harfler için üç kurucusu olan bir tümevarımsal tip alın ve harf listeleri üzerinde, başlangıç MI için bir kurucusu ve her kural için bir kurucusu olan, tümevarımsal bir `Derivable` bağıntısı tanımlayın. I harflerinin sayısı `List.count` ile alınır. İspat, “sayı 3'e bölünmez” önermesiyle `Derivable` üzerinde bir tümevarımdır ve her durum, @prop:ivt-miu ispatındaki gibi `omega` ile 3 modülünde kısa bir hesaptır. Mathlib'in Archive bölümünde MIU dili dosyalarında bulmacanın tam bir işlenişi vardır. Takas için Mathlib'deki `Equiv.Perm.sign_swap`, $x \ne y$ iken `Equiv.swap x y` işaretinin $-1$ olduğunu söyler.
:::

::: solution exr:ivt-pentagon-win
$m = 1$ ile $i$ köşesindeki hamlenin yaptığı değişime $v_i$ deyin: $i$ köşesine 2 ekler, $i + 2$ ve $i + 3$ köşelerine $-1$ ekler. Herhangi bir $m$ ile yapılan hamle $m v_i$ ekler, bu yüzden $v_0, \dots, v_4$ vektörlerinin her tam sayı bileşimi bir hamle dizisinin yaptığı değişimdir. İki bileşim işi görür. Birincisi,
$$ v_0 - v_1 + v_2 = (1, -2, 1, 0, 0) , $$
ve beşgeni döndürerek her $u$ köşesi için, $u$'nun iki komşusuna 1, $u$'ya $-2$ ekleyen bir bileşim bulunur. İkincisi,
$$ -3v_0 + 3v_1 - v_2 + v_4 = (-5, 5, 0, 0, 0) , $$
bu yüzden bir bileşim herhangi bir köşeden bir sonrakine 5 taşır.

$k \equiv W \pmod 5$ olsun ve $y$, $k$ köşesinde 2011 olan son durum eksi başlangıç durumu olsun. O zaman $y$'nin bileşenlerinin toplamı 0'dır ve ağırlıklı toplamı $2011k - W \equiv k - W \equiv 0 \pmod 5$'tir. Köşeleri $k$'dan başlayarak numaralayın, böylece $k$ köşesi 0 numaralı köşe olsun. Birinci bileşimi 3 numaralı köşede kullanarak 4 numaralı köşedeki bileşeni sıfır yapın. Sonra onu 2 numaralı köşede kullanarak 3 numaralı köşedeki bileşeni, 1 numaralı köşede kullanarak 2 numaralı köşedeki bileşeni sıfır yapın. Her adım, önceden yapılmış sıfırları korur. Geriye $(a, b, 0, 0, 0)$ kalır ve kullanılan hamleler toplamı ve ağırlıklı toplamı 5 modülünde değiştirmez. Yani $a + b = 0$ ve $b \equiv 0 \pmod 5$: geri kalan, ikinci bileşimin bir katıdır. Bu adımları $y$'den geri alırsak $y$, $v_i$ vektörlerinin bir tam sayı bileşimi olarak yazılır ve bu bileşimin hamleleri oyunu $k$ köşesinde kazandırır.
:::

::: hint exr:ivt-miu-complete
İkiye katlama $\mathrm{M}\mathrm{I}^{2^j}$ verir ve 2'nin kuvvetleri 3 modülünde $1, 2, 1, 2, \dots$ gider. $2^j \ge k$ ve $2^j \equiv k \pmod 3$ olacak şekilde $j$ seçin ve $2^j - k = 3t$ yazın. Sondaki $t$ tane III bloğunu U ile değiştirin ve U harflerini ikişer ikişer silin. $t$ tek sayıysa önce 1. kuralla bir U ekleyin.
:::

::: solution exr:ivt-lamps-circle
Lambaları çemberin etrafında $0, 1, \dots, n - 1$ diye numaralayın ve sayıları $n$ modülünde okuyun. Lambaların bir sırada durduğu durumdaki gibi, hamlelerin yapılış sırası önemli değildir ve her hamle geri alınabilir.

$3 \nmid n$ olsun. $\{k, k + 1, k + 2\}$ ve $\{k + 1, k + 2, k + 3\}$ üzerindeki hamleler birlikte yalnızca $k$ ve $k + 3$ lambalarını çevirir. $3 \nmid n$ olduğundan çember etrafındaki 3'er 3'er adımlar her lambaya uğrar, bu yüzden bu tür ikililerin bir zinciri, başka hiçbir lambaya dokunmadan herhangi iki lambayı çevirir. Bir hamle $k$, $k + 1$, $k + 2$ lambalarını çevirir ve $\{k + 1, k + 2\}$ ikilisi bunların ikisini geri çevirir, bu yüzden $k$ lambası başka hiçbir lamba olmadan çevrilebilir. O zaman her duruma ulaşılabilir.

$3 \mid n$ olsun. O zaman bir lambanın 3 modülündeki sınıfı bütün çember boyunca tanımlıdır ve bir hamle her sınıftan bir lamba çevirir. @prop:ivt-lamps içindeki gibi, 2 modülünde $c_0 + c_1$ ve $c_1 + c_2$ değişmezdir; bu yüzden yalnızca $c_0$, $c_1$, $c_2$ değerlerinin üçünün de aynı pariteye sahip olduğu durumlara ulaşılabilir ve bunlar durumların dörtte biridir, yani $2^{n-2}$ tanedir. Hepsine ulaşılabilir. Aynı sınıftan iki lamba, 3'er 3'er adımlardan oluşan bir zincirle bağlanır. Bu yüzden yukarıdaki ikili hamleler bir sınıfın herhangi iki lambasını çevirir ve üç sayısı da çift sayı olan her duruma ulaşır. Bir hamle daha üç sayıyı da tek sayı yapar ve ikili hamleler üç sayısı da tek sayı olan her duruma ulaşır.
:::

::: solution exr:ivt-chameleon-rule
Tüm bukalemunlar koyu kırmızı bitiyorsa sonda $g = b = 0$ olur, bu yüzden sonda $g \equiv b \pmod 3$ olur ve Kısım 3 gereğince başlangıçta da öyledir. Tüm bukalemunlar griyse ve $3t \ge 3$ tane iseler hiçbir karşılaşma mümkün değildir ve gri kalırlar; aynısı kahverengi için de geçerlidir.

İstisnanın dışında $g \equiv b \pmod 3$ olsun ve $g \ge b$ diyelim. $g > b$ iken $g - b$ değerini şöyle 3 azaltın. $c \ge 1$ ise bir gri ile bir koyu kırmızı bukalemunun karşılaşması $(g - 1, b + 2, c - 1)$ verir. $c = 0$ ise $b \ge 1$ olur: $b = 0$ için istisnada olurduk. Bir gri ile bir kahverengi bukalemunun karşılaşması $(g - 1, b - 1, 2)$ verir, bu $g - b$ değerini korur ve sonra bir gri ile bir koyu kırmızı bukalemunun karşılaşması gelir. Her durumda adımdan önce $g > b$ olması $g \ge 1$ olmasını sağlar. $g = b$ olunca, bir gri ile bir kahverengi bukalemunun $g$ karşılaşması tüm bukalemunları koyu kırmızı yapar.
:::

::: hint exr:ivt-fifteen-solvable
Boşluğu sağ alt köşeye götürün; o zaman $d = 0$ olur ve taşların permütasyonu çifttir. Boşluğun bulunduğu ikiye ikilik bir bloktaki üç taşın devirli olarak döndürülebileceğini gösterin. Sonra herhangi üç taşı böyle bir bloğa getirin, döndürün ve ilk hamleleri geri alın: böylece herhangi üç taş devirli döndürülebilir. Sonra her çift permütasyonun 3-devirlerin çarpımı olduğunu gösterin.
:::
