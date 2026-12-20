---
title: Sınır ve örnek buluştuğunda
source: content/D11-olympiad-combinatorics/11-construction-proofs/05-cons-sharp.md
source_hash: "af2d675b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

En büyük ya da en küçük değeri soran problemlerin çoğu @sec:cons-bound-and-example içindeki biçimdedir: hiçbir nesnenin belli bir değerden daha iyisini yapamayacağını söyleyen bir argüman ve bu değere ulaşan bir örnek. Bu kısımdaki problemlerde iki yarı da zordur ve örnek, hangi argümanı aramamız gerektiğini söyler. Yapı, boşluğun nerede sıfır olduğunu gösterir ve sınırın ispatı bu yerlerde kesin olmalıdır.

## Ninja yolları

::: proposition prop:cons-japanese (IMO 2023, Problem 5)
$n$ pozitif bir tam sayı olsun. Bir Japon üçgeni, eşkenar üçgen biçiminde dizilmiş $1 + 2 + \dots + n$ daireden oluşur. Her $i = 1, 2, \dots, n$ için $i$. satırda tam olarak $i$ daire vardır ve bunlardan tam olarak biri kırmızıya boyanmıştır. Bir Japon üçgenindeki ninja yolu, üst satırdan başlayıp bir daireden hemen altındaki iki daireden birine tekrar tekrar geçerek alt satırda biten $n$ daireden oluşan bir dizidir.

$n$ cinsinden, her Japon üçgeninde en az $k$ kırmızı daire içeren bir ninja yolunun bulunduğu en büyük $k$ değerini bulun.

Bu, Chiba'da yapılan olimpiyatın 5. problemidir [@imo2023]; resmî metin $n = 6$ için bir örnek de gösterir. Cevap $k = \lfloor \log_2 n \rfloor + 1$'dir.
:::

$i$. satırın dairelerini soldan başlayarak 1'den $i$'ye kadar numaralandırın. $i$. satırın $j$. dairesinden bir yol, $i + 1$. satırın $j$. ya da $j + 1$. dairesine gider. Yani bir yol boyunca dairenin yeri, bir satırdan sonrakine geçerken 0 ya da 1 artar.

*Örnek.* Her $i$ satır numarası, $0 \le s < 2^t$ olmak üzere tek bir $i = 2^t + s$ biçiminde yazılır. $2^t + s$ satırının kırmızı dairesini $2s + 1$ yerine koyun. Bu yer vardır, çünkü $2s + 1 \le s + 2^t$. $2^t$ ile $2^{t+1} - 1$ arasındaki satırlar bir grup oluşturur ve bir grubun kırmızı daireleri, @fig:cons-japanese içinde solda görüldüğü gibi, her satırda iki yer düşen bir doğru üzerinde durur.

::: figure fig:cons-japanese {fig=d11-cons-japanese}
Solda: $n = 7$ için örnek. $2^t + s$ satırının kırmızı dairesi (dolu nokta) $2s + 1$ yerindedir. Kesikli doğrular satırları 1, sonra 2 ile 3, sonra 4 ile 7 gruplarına böler. En iyi bir yol (kalın) her grupta bir kırmızı daireye rastlar, toplam 3. Sağda: aynı üçgen, her dairede $f$ sayısıyla: üstten o daireye giden bir yol üzerindeki en çok kırmızı daire sayısı.
:::

::: lemma lem:cons-japanese-group (Grup başına bir kırmızı daire)
Örnekte bir ninja yolu her gruptan en çok bir kırmızı daire içerir.
:::

::: proof
Bir yolun $2^t + s_1$ satırının, $2 s_1 + 1$ yerindeki kırmızı dairesini içerdiğini varsayın. $s_1 < s_2 < 2^t$ olsun. $2^t + s_1$ satırından $2^t + s_2$ satırına kadar yer en çok $s_2 - s_1$ artar. Yani $2^t + s_2$ satırında yol en çok $2 s_1 + 1 + s_2 - s_1 = s_1 + s_2 + 1$ yerindedir. Bu sayı, o satırdaki kırmızı dairenin yeri olan $2 s_2 + 1$'den küçüktür.
:::

1'den $n$'ye kadar olan satırlar grupları $t = 0, 1, \dots, \lfloor \log_2 n \rfloor$ için keser. Yani örnekte hiçbir yol $\lfloor \log_2 n \rfloor + 1$'den çok kırmızı daire içermez ve $k \le \lfloor \log_2 n \rfloor + 1$ olur.

*Sınır.* Şimdi herhangi bir Japon üçgeni alın. $i$. satırın $j$. dairesi için $f(i, j)$, üstten o daireye giden bir yol üzerindeki en çok kırmızı daire sayısı olsun. O zaman $f(1, 1) = 1$ olur ve şu bağıntı geçerlidir:

$$
f(i + 1, j) = \max\bigl(f(i, j - 1), f(i, j)\bigr) + \varepsilon(i + 1, j),
$$ {#eq:cons-ninja}

Burada satırın dışında kalan bir yere ait terim yazılmaz ve $\varepsilon(i + 1, j)$, daire kırmızıysa 1, değilse 0'dır. @fig:cons-japanese içindeki sağ resim bu sayıları gösteriyor. $f(i, 1), \dots, f(i, i)$ sayılarının toplamı $S_i$, en büyüğü $M_i$ olsun. $M_n \ge \lfloor \log_2 n \rfloor + 1$ olduğunu göstermek istiyoruz. Tek bir satır $M_i$ için iyi bir alt sınır vermez, bu yüzden toplamları izleriz. E. Chen'in notları bu ispatı H. Ng'ye atfeder [@chen2023].

::: lemma lem:cons-ninja-sum (Toplamlar büyür)
Her $i \ge 1$ için $S_{i+1} \ge S_i + M_i + 1$ ve $M_i \ge S_i / i$.
:::

::: proof
İkinci iddia doğrudur, çünkü $i$ sayının en büyüğü, aritmetik ortalamalarından küçük olamaz. Birincisi için $f(i, m) = M_i$ olsun. @eq:cons-ninja gereğince $j \le m$ için $f(i + 1, j) \ge f(i, j)$ ve $j \ge m + 1$ için $f(i + 1, j) \ge f(i, j - 1)$ olur. Bu $i + 1$ eşitsizliği toplayın. $f(i, 1), \dots, f(i, m)$ değerleri sağ tarafta bir kez, $f(i, m), \dots, f(i, i)$ değerleri de bir kez yer alır. Yani sağ taraf $S_i + f(i, m) = S_i + M_i$ olur. $i + 1$. satırın kırmızı dairesi 1 daha ekler.
:::

::: proof (@prop:cons-japanese ispatı)
Örnek $k \le \lfloor \log_2 n \rfloor + 1$ verir. Diğer yön için $0 \le r < 2^c$ olmak üzere $n = 2^c + r$ yazın; böylece $c = \lfloor \log_2 n \rfloor$ olur. $n$ üzerinden tümevarımla şunu ispatlarız:

$$
S_n \ge c n + 2 r + 1.
$$

$n = 1$ için $c = r = 0$ ve $S_1 = 1$'dir. İddianın $n$ için geçerli olduğunu varsayın. @lem:cons-ninja-sum gereğince $M_n \ge S_n / n \ge c + (2r + 1)/n$ olur. Burada $2r + 1 > 0$ ve $M_n$ bir tam sayıdır, bu yüzden $M_n \ge c + 1$. O zaman

$$
S_{n+1} \ge S_n + M_n + 1 \ge c n + 2r + 1 + c + 2 = c(n + 1) + 2(r + 1) + 1.
$$

$r + 1 < 2^c$ ise $n + 1 = 2^c + (r + 1)$ olur ve bu, $n + 1$ için iddiadır. $r + 1 = 2^c$ ise $n + 1 = 2^{c+1}$ olur ve $n + 1$ için iddia $S_{n+1} \ge (c + 1)(n + 1) + 1$ biçimini alır. Bu aynı sayıdır, çünkü $2(r + 1) = 2^{c+1} = n + 1$.

Yukarıdaki adım her $n$ için $M_n \ge c + 1$ olduğunu da gösterdi. Son satırdaki en büyük sayı, bir ninja yolundaki en çok kırmızı daire sayısıdır. Yani bir yolda en az $\lfloor \log_2 n \rfloor + 1$ kırmızı daire vardır.
:::

Örnek ve sınır hiç boşluk kalmadan birbirine oturur. Örnek için kısa bir hesap, 40'a kadar her $n$ için eşitlikle $S_n = c n + 2r + 1$ verir. Yani ispattaki her eşitsizlik, örnek için bir eşitliktir. @exr:cons-japanese-four içindeki $n = 4$ durumu, iki yarının da küçük bir testidir.

## $\sqrt{5}$ uzaklığındaki taşlar

::: proposition prop:cons-stones (IMO 2018, Problem 4)
Bir yer, $x$ ve $y$ değerlerinin ikisi de 20'ye eşit ya da 20'den küçük pozitif tam sayılar olduğu, düzlemdeki herhangi bir $(x, y)$ noktasıdır.

Başlangıçta 400 yerin hepsi boştur. Amy ve Ben sırayla taş yerleştirir ve ilk Amy başlar. Amy sırası geldiğinde, kırmızı taş bulunan herhangi iki yer arasındaki uzaklık $\sqrt{5}$'e eşit olmayacak biçimde boş bir yere yeni bir kırmızı taş koyar. Ben sırası geldiğinde boş herhangi bir yere yeni bir mavi taş koyar. (Mavi taş bulunan bir yerin, dolu herhangi bir başka yere uzaklığı serbesttir.) Bir oyuncu taş koyamadığı anda dururlar.

Ben mavi taşlarını nasıl koyarsa koysun, Amy'nin en az $K$ kırmızı taş koymayı garanti edebildiği en büyük $K$ değerini bulun.

Bu, Cluj-Napoca'da yapılan olimpiyatın 4. problemidir [@imo2018]. Cevap $K = 100$'dür.
:::

İki yer, ancak ve ancak bir koordinatta 1, ötekinde 2 farklıysa $\sqrt{5}$ uzaklığındadır; tıpkı satranç tahtasındaki at gibi. Burada her oyuncunun bir stratejisi vardır ve her strateji bir yapıdır: Amy'ninki $K \ge 100$ sınırını, Ben'inki $K \le 100$ sınırını verir. @fig:cons-stones iki stratejiyi gösteriyor.

::: figure fig:cons-stones {fig=d11-cons-stones}
Solda: 6'ya 6'lık bir köşenin yerleri; $x + y$ çift olan yerler dolu noktayla gösterilmiştir. Bir dolu noktadan $\sqrt{5}$ uzunluğundaki sekiz adımın hepsi boş noktalarda biter. Sağda: dört çeşit çizgiyle çizilmiş, her biri dört yerden oluşan dört döngüye bölünmüş 4'e 4'lük bir yer bloğu. Bir döngünün her adımının uzunluğu $\sqrt{5}$'tir.
:::

::: proof (@prop:cons-stones ispatı)
*Amy 100 taş koyabilir.* $\sqrt{5}$ uzunluğundaki bir adım, $x + y$ değerini 1 ya da 3, yani bir tek sayı kadar değiştirir. Dolayısıyla $x + y$ çift olan iki yer hiçbir zaman $\sqrt{5}$ uzaklığında değildir; @fig:cons-stones içindeki sol resimde olduğu gibi. Böyle 200 yer vardır. Amy her taşı $x + y$ çift olan boş bir yere koyar ve uzaklık kuralı her zaman sağlanır. Amy'nin $i$. sırasından önce oyuncular $2(i - 1)$ taş koymuştur. $i \le 100$ için bu en çok 198'dir, yani $x + y$ çift olan bir yer hâlâ boştur.

*Ben, Amy'yi 100'de durdurabilir.* Tahtayı 4'e 4'lük 25 bloğa bölün. Her bloğu, @fig:cons-stones içindeki sağ resimde olduğu gibi, dört döngüye bölün. Bir bloğun yerleri $(0, 0)$'dan $(3, 3)$'e kadar numaralandırılırsa döngüler şunlardır:

- $(0, 0), (1, 2), (3, 3), (2, 1)$;
- $(0, 1), (2, 0), (3, 2), (1, 3)$;
- $(0, 2), (1, 0), (3, 1), (2, 3)$;
- $(0, 3), (2, 2), (3, 0), (1, 1)$.

Her döngüde ardışık yerler, bir de sonuncu ile ilk yer $\sqrt{5}$ uzaklığındadır. Bu, tahtayı kaplayan 100 döngü verir. Amy bir taş koyduğunda Ben taşını aynı döngünün karşı yerine, yani iki adım ötesine koyar.

Bunun her zaman mümkün olduğunu ve her döngüde en çok bir kırmızı taş bulunduğunu gösterelim. Ben yalnızca önceki sıradaki kırmızı taşın döngüsüne taş koyar. Yani kırmızı taşı olmayan bir döngü boştur. Amy bir döngüde ilk kırmızı taşı koyduğunda karşı yer boştur ve Ben orayı alır. Ondan sonra döngüde kalan iki yer kırmızı taşa $\sqrt{5}$ uzaklıktadır, bu yüzden Amy onları hiçbir zaman kullanamaz. Yani Amy 100 döngünün her birine en çok bir taş koyar.
:::

İspatın iki yarısı aynı sayıya farklı yollardan ulaşır. Amy tahtanın yarısını kullanır, Ben ise her kırmızı taşın dört yere mal olmasını sağlar. @exr:cons-stones-small içinde aynı iki strateji daha küçük bir tahtada işler.

::: check chk:cons-sharp
1. $n = 12$ için @prop:cons-japanese örneğinde 12. satırın kırmızı dairesi nerededir?
2. Örnek neden diğer eşitsizliği değil de $k \le \lfloor \log_2 n \rfloor + 1$ eşitsizliğini gösterir?
3. @fig:cons-japanese içindeki sol resimdeki üçgen için $S_1, S_2, S_3$ değerlerini hesaplayın ve $c n + 2r + 1$ sınırıyla karşılaştırın.
4. Ben'in stratejisinde bir döngü neden iki kırmızı taş tutamaz?
:::
