---
title: Küçük durumlar ve tablolar
source: content/D11-olympiad-combinatorics/01-attack/02-atk-small-cases.md
source_hash: "0ff1bf18"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir problemde $n$ parametresi varsa, yapılacak en ucuz şey problemi $n = 1, 2, 3, \dots$ için çözüp cevapları bir tabloya yazmaktır. Küçük durumlar size problemi öğretir: nesnelerin neye benzediğini, hangi adımların zorunlu olduğunu, güçlüğün nerede durduğunu. Tablo bir örüntü gösterebilir ve bir örüntü, genel cevap için bir tahmindir. Bu kısım yöntemi iki problemde gösterir. Birincisinde örüntü doğrudur. İkincisinde yanlıştır ve yanlış çıkış biçimi, başarıdan daha çok şey öğretir.

## Josephus çemberi

::: example ex:atk-josephus (Josephus çemberi)
$1, 2, \dots, n$ diye numaralanmış insanlar bu sırayla bir çember oluşturur. Çemberde dolaşırken 1. kişiyi atlarız, 2. kişiyi çıkarırız, 3. kişiyi atlarız, 4. kişiyi çıkarırız ve böyle sürer. Ayakta kalanlardan her ikinci kişi ayrılır ve sayış çemberde, geriye bir kişi kalana kadar devam eder. Kalan kişinin numarasına, yani hayatta kalana $J(n)$ deyin. $J(n)$'yi bulun.
:::

Problemin arkasındaki hikâye, birinci yüzyılda yaşamış tarihçi Flavius Josephus'a uzanır. Notlar bunu anlatır. Önce problemi okuyun. Verilen: $n$ kişi ve sabit bir kural. İstenen: her $n$ için bir sayı. Yani cevap, $J(n)$'yi $n$'den oyunu oynamaktan daha hızlı hesaplayan bir formül ya da kuraldır.

$n = 10$ için insanlar çemberde ilk turda $2, 4, 6, 8, 10$ sırasıyla ayrılır. 10'dan sonra ayakta duran sıradaki kişi 1'dir, atlanır ve 3 ayrılır. Sonra 5 atlanır ve 7 ayrılır, 9 atlanır ve 1 ayrılır, 5 atlanır ve 9 ayrılır. 5. kişi kalır, yani $J(10) = 5$. @fig:atk-josephus içindeki sol yarı sırayı gösteriyor.

::: figure fig:atk-josephus {fig=d11-atk-josephus}
Solda: on kişilik çember. Her kişinin kaçıncı sırada ayrıldığı çemberin içine yazılmıştır. Hayatta kalan 5'tir. Sağda: $n$ 1'den 40'a kadar giderken hayatta kalan $J(n)$. Değerler 2'şer artar ve $n = 1, 2, 4, 8, 16, 32$ için 1'e geri düşer.
:::

Oyunu 16'ya kadar her $n$ için oynamak şu tabloyu verir.

| $n$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $J(n)$ | 1 | 1 | 3 | 1 | 3 | 5 | 7 | 1 | 3 | 5 | 7 | 9 | 11 | 13 | 15 | 1 |

Şimdi tabloya bakın ve gördüğünüz her şeyi, küçük şeyleri bile yazın.

- Her değer tek sayıdır. Bunun bir nedeni var: çemberde ilk turda bütün çift numaralı kişiler, herhangi bir tek numaralı kişiden önce ayrılır.
- 1 değeri $n = 1, 2, 4, 8, 16$ için, yani 2'nin kuvvetlerinde geri gelir.
- İki 2 kuvveti arasında değerler her adımda 2 artar: $n = 4$'ten $n = 7$'ye $1, 3, 5, 7$ ve $n = 8$'den $n = 15$'e $1, 3, \dots, 15$.

Bu üç gözlem birlikte bir tahmin verir. $n = 2^m + l$ yazın. Burada $2^m$, $n$'yi aşmayan en büyük 2 kuvvetidir, yani $0 \le l < 2^m$. Değer $l = 0$ iken 1'den başlar ve $l$ her 1 arttığında 2 artar. Tahmin şudur:
$$ J(2^m + l) = 2l + 1 \qquad (m \ge 0, \ 0 \le l < 2^m). $$

Tahmini, onu yapmak için kullanmadığınız bir değerde deneyin. $n = 100 = 64 + 36$ için tahmin $J(100) = 73$ verir. Oyunu oynayan bir program bununla aynı fikirdedir ve 2000'e kadar her $n$ için aynı fikirdedir. Programın ana döngüsü `examples/D11/smallcases` içinden şöyledir.

```go file=examples/D11/smallcases/smallcases.go region=josephus
next := make([]int, n+1) // next[p] is the person to the left of p in the circle
for p := 1; p < n; p++ {
    next[p] = p + 1
}
next[n] = 1
p := 1 // the person who is safe this turn
for k := 1; k < n; k++ {
    gone := next[p]
    next[p] = next[gone] // the person after p leaves the circle
    p = next[p]          // the next safe person
}
return p
```

Program, her kişi için solunda ayakta duran sonraki kişiyi tutar ve bir kişiyi üzerinden atlayarak çıkarır. Süresi $n$ gibi büyür, bu yüzden tahmini tablonun çok ötesinde kontrol edebilir. Tahmini ispatlayamaz, çünkü sonsuz sayıda $n$ vardır. Kısım 3 tahmini ispatlar.

## Tablo nasıl yapılır

Bir tablo ancak elemanları kadar iyidir. Beş alışkanlık yardım eder.

1. **Her elemanı iki kez hesaplayın:** elle ve bir programla ya da iki elle sayımla. Yanlış bir eleman bile bir örüntüyü gizleyebilir ya da yanlış bir örüntü yaratabilir.
2. **Yeterince ileri gidin.** Dört eleman nadiren bir örüntü gösterir. Sekiz, dokuz ya da on eleman çoğu zaman gösterir.
3. **Tabloya birkaç biçimde bakın:** farklara, oranlara, değerlerin başa döndüğü yerlere, çarpanlara, 2 ya da 3 modülünde kalanlara.
4. **Gözlemleri yazın,** küçük olanları bile. Tahmin genellikle bunlardan ikisini ya da üçünü birleştirir.
5. **Tahmini, onu yapmak için kullanılmamış yeni bir elemanda deneyin.**

## Başarısız olan bir örüntü

Şimdi açılıştaki resmin çemberine dönün. Bir çember üzerine $n$ nokta koyun ve aralarındaki bütün kirişleri çizin. Diskin içinde hiçbir üç kirişin aynı noktadan geçmemesini isteriz; bu durumda noktaların genel konumda olduğu söylenir. $R(n)$, diskin bölge sayısı olsun.

Açılıştaki resim $R(1), \dots, R(5) = 1, 2, 4, 8, 16$ tablosunu verir. Her değer bir öncekinin iki katıdır ve bunun bir nedeni var gibi görünür: yeni her noktanın eski her bölgeyi ikiye böldüğü düşünülebilir. Tahmin $R(n) = 2^{n-1}$ olur. Bunu yeni bir elemanda, $n = 6$ için deneyin. @fig:atk-circle-six içindeki sol yarı genel konumda altı nokta gösteriyor ve dikkatli bir sayım 32 değil, 31 bölge verir.

::: figure fig:atk-circle-six {fig=d11-atk-circle-six}
Solda: genel konumda altı nokta. İki kirişin kesiştiği 15 nokta işaretlenmiştir. Kirişler diski 31 bölgeye ayırır. Sağda: düzgün bir altıgenin köşeleri. Üç uzun köşegen merkezden geçer, bu yüzden altıgen genel konumda değildir ve 30 bölgesi vardır.
:::

31 bölgeyi elle saymakta kolayca yanılınır, bu yüzden düzenli bir yolla sayın. Kısım 5 bunu yapan bir kuralı ispatlar: bölge sayısı, 1 ile kiriş sayısı ile kesişim noktası sayısının toplamıdır. Genel konumdaki altı nokta için bu $1 + 15 + 15 = 31$ verir. $2^{n-1}$ tahmini ölmüştür. Düşünüldüğünden de çabuk ölür: 10 nokta için $512$ verirdi ama Kısım 5'in kuralı $R(10) = 256$ verir.

::: example ex:atk-euler-primes (Bir polinomdan asallar)
$p(n) = n^2 + n + 41$ değerini $n = 0, 1, 2, \dots$ için hesaplayın: değerler $41, 43, 47, 53, 61, 71, 83, \dots$ ve her biri asaldır. Euler bu polinomu fark etti. Tablo, $p(39) = 1601$'e kadar kırk değer boyunca art arda asal kalır. Ama $p(40) = 40 \cdot 41 + 41 = 41^2$ ve bu asal değildir. Formüle bakınca bu başarısızlık şaşırtıcı değildir: $p(41) = 41 \cdot 43$ de öyledir. Sabit olmayan tam sayı katsayılı bir polinom yalnızca asallar veremez. Alıştırmalardan biri bunu gösterir.
:::

Bu tür başarısızlıklar o kadar yaygındır ki R. Guy bunların birçoğunu “The strong law of small numbers” başlıklı bir makalede topladı [@guy1988]. Söylemek istediği şudur: küçük sayılar azdır ve her biri birçok örüntüde yer alır, bu yüzden birçok örüntüyle rastlantı sonucu uyuşurlar. Listesinde doğru olan örüntüler de vardır ve okuyucudan bunları ayırt etmesi istenir. Çember onun örnekleri arasındadır.

::: pitfall pit:atk-trust-table
Bir tablo, bütün $n$ için hiçbir şeyi ispatlamaz. Beş değer birçok kurala uyar: $1, 2, 4, 8, 16$ değerleri $2^{n-1}$'e uyar ve çember için doğru cevap olan $1 + \binom{n}{2} + \binom{n}{4}$'e de uyar. Tahmin ancak bir ispatla kesinleşir. O zamana kadar ona tahmin deyin, kendi notlarınızda da.
:::

## Koşullar önemlidir

@fig:atk-circle-six içindeki sağ yarı başka bir ders gösteriyor. Düzgün bir altıgenin köşelerinde üç uzun köşegen merkezde buluşur ve kirişler diski 31 değil, 30 bölgeye ayırır. Yani bölge sayısı noktaların nerede olduğuna bağlıdır ve “içeride hiçbir üç kiriş aynı noktadan geçmez” koşulu, cevabı yalnızca $n$'nin bir fonksiyonu yapan şeydir. Bir problem bir koşul verdiğinde, bunun ne işe yaradığını sorun.

::: check chk:atk-small-cases
1. $J(16)$, $J(17)$, $J(31)$ ve $J(32)$ değerlerini tahminden hesaplayın ve ikisini oyunu oynayarak kontrol edin.
2. 3 noktalı çemberin 4 bölgesi vardır. 4 nokta çizin ve 8 bölge sayın. Genel konumda 5 nokta çizin ve 16 bölge sayın.
3. $n = 1, 2, 3, 4, 5$ için $n!$ sayısının bölenlerini sayın. Sonraki sayıyı tahmin edin, sonra $6! = 720$ sayısının bölenlerini hesaplayın.
:::
