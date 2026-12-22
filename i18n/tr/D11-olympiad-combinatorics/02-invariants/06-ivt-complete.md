---
title: İnvaryant her şeyi söylediğinde
source: content/D11-olympiad-combinatorics/02-invariants/06-ivt-complete.md
source_hash: "b39c1e99"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir değişmez, bazı durumlara ulaşılamayacağını ispatlar. Öbür durumlara ulaşılabileceğini ispatlamaz. Değişmezin değeri aynı olan iki durum yine de durum çizgesinin farklı bileşenlerinde bulunabilir. O zaman bulunmayı bekleyen daha ince bir değişmez vardır. Bir değişmez her şeyi söylüyorsa ona tam diyoruz: değeri aynı olan iki durum her zaman aynı bileşendedir. Bir değişmezin tam olduğunu ispatlamak için hamleler vermemiz gerekir.

Bu kısımda hamleler her zaman geri alınabilir. O zaman durum çizgesi bileşenlere ayrılır ve “aynı bileşende bulunmak” bir [[equivalence-relation|denklik bağıntısıdır]]. Bir değişmez her bileşende sabittir, bu yüzden değişmezin her değeri, bazı bileşenlerin bütünlerinin birleşimine karşılık gelir. Her değer tek bir bileşene karşılık geliyorsa değişmez tamdır.

## Yine lambalar

Kısım 2'deki $n \ge 3$ lambalık sıraya dönün. Başlangıçta bütün lambalar sönüktür. @prop:ivt-lamps gereğince, $c_0 + c_1$ ya da $c_1 + c_2$ tek sayı olan bir duruma ulaşılamaz. Karşıtı da doğrudur.

::: proposition prop:ivt-lamps-complete (Lamba değişmezi tamdır)
$n \ge 3$ lambalık bir sırada, başlangıçta hepsi sönük olmak üzere ve @prop:ivt-lamps içindeki hamlelerle, bir duruma ancak ve ancak $c_0 + c_1$ ve $c_1 + c_2$ ikisi de çiftse ulaşılabilir. Böyle $2^{n-2}$ durum vardır.
:::

::: proof
Bir hamle iki kez yapılırsa hiçbir şey değişmez, bu yüzden her hamle geri alınabilir. İki toplamı da çift olan bir $s$ durumu almak ve $s$ durumundan bütün lambaların sönük olduğu duruma gitmek yeterlidir.

Soldan sağa tarayın. Sırayla $k = 1, 2, \dots, n - 2$ için, $k$ lambası yanıksa $k$, $k + 1$, $k + 2$ lambalarının durumunu değiştiren hamleyi yapın. Bu, $k$ lambasını söndürür ve solundaki lambalara bir daha dokunmaz. Taramadan sonra 1'den $n - 2$'ye kadar olan lambalar sönüktür ve yalnızca $n - 1$ ve $n$ lambaları yanık olabilir.

İki toplam hâlâ çifttir. $n - 1$ ve $n$ lambalarının numaraları ardışıktır, bu yüzden 3 modülünde farklı sınıflardadırlar. Biri yanıksa bir sayaç 1, diğer ikisi 0'dır. İkisi de yanıksa iki sayaç 1, üçüncüsü 0'dır. Her iki durumda da iki toplamdan biri tek sayıdır. Bu yüzden iki lamba da sönüktür ve tarama, bütün lambaların sönük olduğu duruma ulaşmıştır.

Sayım için tarama daha fazlasını gösterir. Hepsinin sönük olduğu durumdan ulaşılan durum, yalnızca $n - 2$ hamleden hangilerinin tek sayıda kez yapıldığına bağlıdır, çünkü hamlelerin sırası önemli değildir. Farklı seçimler farklı durumlar verir, çünkü bir durumdan başlayan tarama seçimi geri bulur: $k$ lambası $k$. adımda ancak ve ancak $k$. hamle seçilmişse yanıktır. Dolayısıyla ulaşılabilir $2^{n-2}$ durum vardır.
:::

Değişmez 4 değer alır, bu yüzden $2^n$ durumu her biri $2^{n-2}$ durumdan oluşan 4 sınıfa böler ve her sınıf tek bir bileşendir.

## 8 bulmacası

8 bulmacası, üçe üçlük bir tahtadaki on beş bulmacasıdır: 1'den 8'e kadar taşlar ve bir boşluk vardır. @thm:ivt-fifteen ispatı bu tahtada değişmeden çalışır. Tahtayı, boşluk 9 olmak üzere 9 bileşenli bir liste olarak okuyun ve $d$ boşluğun sağ alt köşeye uzaklığı olsun. O zaman $\operatorname{inv} + d$ sayısının paritesi bir değişmezdir. Bu değişmez $9! = 362880$ dizilişi her biri 181440 dizilişten oluşan iki yarıya böler.

Değişmez tam mıdır? Durum çizgesi bilgisayarla taranabilecek kadar küçüktür. Çözülmüş konumdan başlayan bir [[breadth-first-search|genişlik öncelikli arama]], ulaşabildiği her konumu ve her birine en az kaç hamlede gidildiğini bulur.

::: algorithm alg:ivt-bfs-states (Bir durum çizgesinde genişlik öncelikli arama)
1. başlangıç durumunu 0 uzaklıkla kaydedin ve bir kuyruğa koyun
2. kuyruk boş olmadığı sürece, kuyruğun başındaki $p$ durumunu alın
3. $p$'den bir hamleyle gidilen ve henüz kaydedilmemiş her $q$ durumu için, $q$'yu $p$'nin uzaklığının bir fazlasıyla kaydedin ve $q$'yu kuyruğun sonuna koyun
4. kaydedilen durumları uzaklıklarıyla birlikte döndürün
:::

examples/D11/puzzle programı bunu 8 bulmacası için yapar. Bir konum, boşluk için 0 olmak üzere 9 küçük tam sayıdan oluşan bir dizi olarak saklanır.

```go file=examples/D11/puzzle/puzzle.go region=bfs
dist := map[Position]int{start: 0}
queue := []Position{start}
for len(queue) > 0 {
    p := queue[0]
    queue = queue[1:]
    for _, q := range Moves(p) {
        if _, seen := dist[q]; !seen {
            dist[q] = dist[p] + 1 // q is new: one move further than p
            queue = append(queue, q)
        }
    }
}
return dist
```

Arama 181440 konum kaydeder ve testleri, parite testinin $9!$ dizilişin hepsinde arama ile uyuştuğunu kontrol eder. Demek ki çözülebilir konumlar tam olarak $\operatorname{inv} + d$ çift olan konumlardır ve değişmez tamdır. Öbür yarı da tek bir bileşendir: 1 ve 2 taşlarının adlarını değiştirmek, bir yarının hamlelerini öbür yarının hamlelerine eşler. @fig:ivt-eight-puzzle iki yarıyı ve çözülebilir yarının içindeki uzaklıkları gösteriyor.

::: figure fig:ivt-eight-puzzle {fig=d11-ivt-eight-puzzle}
8 bulmacası. Solda: $9!$ diziliş, her biri 181440 olan iki sınıfa ayrılır ve yalnızca bir sınıf çözülmüş tahtaya ulaşır. Sağda: çözülmüş tahtadan her uzaklıkta çözülebilir konumların sayısı. En büyük uzaklık 31 hamledir ve iki konum o kadar hamle ister.
:::

Bir bilgisayar araması tek bir tahta için tamlığı ispatlar. Dörde dört tahtada durum çizgesinin her sınıfında $16!/2$, yani yaklaşık $10^{13}$ konum vardır ve bir ispat genel olarak çalışan hamleler ister. Johnson ve Story 1879'da bu hamleleri verdi, @exr:ivt-fifteen-solvable ise onları istiyor.

## Izgarada taşlar

Son örnek, 2015 ABD Matematik Olimpiyatı'nın 4. problemiydi [@usamo2015]. Bir durum çizgesinin bileşen sayısını sorar, bu yüzden hem bir değişmez hem de değişmezin tam olduğunun ispatı gerekir.

::: example ex:ivt-stones (USAMO 2015, Problem 4)
Steve, birbirinin aynı olan $m \ge 1$ taşı $n \times n$ bir ızgaranın karelerine yığar ve bir karede istenilen sayıda taş bulunabilir. Bir taş hamlesi, bir dikdörtgenin köşelerindeki dört kareyi seçer: $i < j$ ve $k < l$ olmak üzere $(i, k)$, $(i, l)$, $(j, k)$, $(j, l)$ yerleri. Hamle, karşılıklı iki köşenin her birinden bir taş alır ve öbür iki köşenin her birine bir taş koyar. Bir taş hamleleri dizisi bir yığını ötekine götürüyorsa iki yığın denktir. Birbirine denk olmayan kaç yığın vardır?
:::

Bir taş hamlesi $i$ satırından bir taş alır ve $i$ satırına bir taş koyar. Aynısı $j$ satırı ile $k$ ve $l$ sütunları için de geçerlidir. Bu yüzden her satırdaki ve her sütundaki taş sayısı bir değişmezdir. Satır toplamlarına $r_1, \dots, r_n$, sütun toplamlarına $s_1, \dots, s_n$ deyin.

Satır toplamları, her biri en az 0 olan ve toplamı $m$ olan $n$ sayıdır. Yıldızlar ve çubuklar yöntemiyle, yani @thm:stars-and-bars gereğince, böyle $\binom{m + n - 1}{n - 1}$ liste vardır ve aynısı sütun toplamları için de geçerlidir. Her liste çifti ortaya çıkar. Her taşın satırını bir listeye yazın: 1. satır $r_1$ kez, sonra 2. satır $r_2$ kez ve böyle devam eder. Sütunları da aynı biçimde yazın. $t$. taşı, iki listenin $t$. bileşenlerinin verdiği kareye koyun. Böylece değişmez $\binom{m + n - 1}{n - 1}^2$ değer alır.

Değişmezin tam olduğunu göstermek kalıyor. $P$ ve $Q$, satır toplamları ve sütun toplamları aynı olan yığınlar olsun. $P(i, k)$, $(i, k)$ karesindeki taş sayısı olsun ve kare kare $D = P - Q$ olsun. $D$'nin her satırının ve her sütununun toplamı 0'dır.

$D$ özdeş olarak 0 değilse, bir $(i, k)$ karesi için $D(i, k) > 0$ olur. $D$'nin $i$ satırının toplamı 0'dır, bu yüzden bu satırda $D(i, l) < 0$ olan bir $(i, l)$ karesi vardır. $l$ sütununun toplamı 0'dır, bu yüzden bu sütunda $D(j, l) > 0$ olan bir $(j, l)$ karesi vardır. O zaman $j \ne i$ ve $l \ne k$ olur ve $(i, k)$, $(i, l)$, $(j, k)$, $(j, l)$ kareleri bir dikdörtgenin köşeleridir. Her karede $P \ge D$ olduğu için $P$'nin $(i, k)$ ve $(j, l)$ karelerinde birer taşı vardır. Bunların her birinden bir taşı $(i, l)$ ve $(j, k)$ karelerine taşıyın.

Bu hamle $D(i, k)$ ve $D(j, l)$ değerlerini 1 azaltır ve ikisi de pozitifti. $D(i, l)$ değerini 1 artırır ve o negatifti. Böylece bütün karelerdeki $\lvert D \rvert$ toplamı bu kareler üzerinde 3 azalır ve $(j, k)$ üzerinde en çok 1 artar: en az 2 azalır. Tekrarlayın. Toplam sonsuza kadar azalamaz, bu yüzden sonlu sayıda hamleden sonra $D$ her yerde 0 olur ve $P$, $Q$ olmuştur.

Cevap $\binom{m + n - 1}{n - 1}^2$'dir. Tamlık ispatı, her adımda azalan bir nicelik kullandı: $\lvert D \rvert$ toplamı. Böyle bir nicelik bir monovaryanttır ve Bölüm 3 onlarla ilgilidir.

::: check chk:ivt-complete
1. Başlangıçta hepsi sönük olan 6 lambalık bir sırada, 2 ve 3 numaralı lambaların yanık olduğu duruma ulaşabilir misiniz? 1, 2, 4 ve 5 numaralı lambaların yanık olduğu duruma? Ulaşabiliyorsanız hamleleri verin.
2. Taş probleminde $m = n = 2$ alın. 9 sınıfı satır toplamları ve sütun toplamlarıyla listeleyin.
3. Bir 8 bulmacasında çözülmüş tahta var, ama 7 ve 8 taşlarının yeri değişmiş. Çözülebilir mi?
:::
