---
title: Ekstremal düzenler
source: content/D11-olympiad-combinatorics/04-extremal/05-xtr-arrangements.md
source_hash: "e989c7b9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Birçok problem kusursuz bir düzen ister: kavgasız bir oturma düzeni, kesişmeyen bir eşleştirme, kötü çifti olmayan bir sıra. Düzenlerin sayısı sonludur, bu yüzden bunlardan biri seçilen bir niceliği en küçük yapar. Bir kusur, niceliği azaltan yerel bir değişiklikle hep onarılabiliyorsa, en küçük düzende kusur yoktur. Sanat, niceliği öyle seçmektir ki her onarım onu azaltsın.

## Çarpımların en küçük toplamı

::: example ex:xtr-rearrange (Çarpımların en küçük toplamı)
$a_1 < a_2 < \dots < a_n$ ve $b_1, \dots, b_n$ gerçek sayılar olsun. $b_1, \dots, b_n$ sayılarının bütün $c_1, \dots, c_n$ sıralamaları arasında, hangi sıralama $a_1 c_1 + a_2 c_2 + \dots + a_n c_n$ toplamını en küçük yapar?
:::

$n!$ sıralama vardır, bu yüzden en küçük olan bir sıralama bulunur. Birini alın ve bir $i < j$ için $c_i < c_j$ olduğunu varsayın. $c_i$ ile $c_j$'yi takas edin. Toplamın yalnızca iki terimi değişir ve fark şudur:
$$ (a_i c_j + a_j c_i) - (a_i c_i + a_j c_j) = (a_i - a_j)(c_j - c_i) < 0 , $$
Bunun nedeni $a_i < a_j$ ve $c_i < c_j$ olmasıdır. Takas toplamı azaltır, bu da imkânsızdır. Demek ki en küçük bir sıralamada $i < j$ için $c_i \ge c_j$ olur. $c$ sayıları azalan sıradadır: en büyük $b$, en küçük $a$ ile eşlenir ve böyle sürer. $a = (1, 2, 3)$ ve $b = (1, 2, 3)$ için en küçük toplam $1 \cdot 3 + 2 \cdot 2 + 3 \cdot 1 = 10$'dur. Aynı sıralamayla en büyük toplam $14$'tür.

İspat yerel bir onarım kullandı: iki sayının takası. Ayrıca her onarımın azalttığı bir nicelik kullandı: toplam. Bu kısmın örüntüsü budur. İspat, her en küçük sıralamanın azalan olduğunu da gösterir, çünkü en küçük bir sıralamada kötü çift olamaz. $b$ sayılarından bazıları eşitse birkaç sıralama azalandır ve hepsi aynı toplamı verir.

## Kırmızı ve mavi noktalar

::: example ex:xtr-putnam (Putnam 1979, Problem A4)
Düzlemde, hiçbir üçü bir doğru üzerinde olmayan $2n$ nokta veriliyor. Bunların $n$ tanesi kırmızı, $n$ tanesi mavidir. Her biri bir kırmızı noktayı bir mavi noktaya bağlayan ve ortak noktası olmayan $n$ doğru parçası bulunmak zorunda mı?
:::

Problem 1979 Putnam yarışmasındandır [@alexanderson1985]. Her kırmızı noktayı bir mavi noktaya bağlayın ve her mavi noktayı bir kez kullanın. Böyle bir eşleştirmeye kırmızı noktaların mavi noktalarla bir [[matching|eşlemesi]] denir. $n!$ eşleme vardır ve biz hiçbir iki doğru parçasının kesişmediği bir tanesini istiyoruz. Hiçbir üç nokta bir doğru üzerinde olmadığından, bir eşlemenin iki doğru parçası yalnızca ikisinin de içinde kalan bir noktada buluşabilir. Bu yüzden “ortak nokta yok” demek “kesişme yok” demektir.

Doğal nicelik doğru parçalarının toplam uzunluğudur ve onarım @fig:xtr-uncross içindeki takastır.

::: figure fig:xtr-uncross {fig=d11-xtr-uncross}
Solda: $R_1$, $R_2$ kırmızı noktaları (dolu) $B_1$, $B_2$ mavi noktalarıyla (boş) eşlenmiştir ve doğru parçaları $O$'da kesişir. Sağda: takas $R_1$'i $B_2$ ile, $R_2$'yi $B_1$ ile eşler. Yeni doğru parçaları kesişmez ve toplam uzunlukları eskilerin $5.19$ değerine karşılık $4.31$'dir.
:::

::: proposition prop:xtr-noncrossing (En kısa toplam uzunluklu eşlemede kesişme yoktur)
Düzlemde hiçbir üçü bir doğru üzerinde olmayan $n$ kırmızı ve $n$ mavi nokta bulunsun. Toplam uzunluğu en küçük olan bir eşlemede kesişen iki doğru parçası yoktur. Özel olarak @ex:xtr-putnam sorusunun cevabı evettir.
:::

::: proof
$n!$ eşleme olduğundan toplam uzunluğu en küçük olan bir eşleme vardır. Birini alın ve $R_1 B_1$ ile $R_2 B_2$ doğru parçalarının bir $O$ noktasında kesiştiğini varsayın. Bunları $R_1 B_2$ ve $R_2 B_1$ ile değiştirin, diğer doğru parçalarını koruyun. Üçgen eşitsizliği gereğince şunlar geçerlidir:
$$ |R_1 B_2| \le |R_1 O| + |O B_2| , \qquad |R_2 B_1| \le |R_2 O| + |O B_1| . $$
İkisi de eşitlik değildir. Birincisi eşitlik olsaydı $O$, $R_1 B_2$ doğru parçası üzerinde olurdu, yani $R_1$, $O$, $B_2$ bir doğru üzerinde olurdu. O zaman $O$'dan geçen $R_1 B_1$ doğrusu $B_2$'yi de içerirdi ve bu, varsayıma aykırıdır. İkincisi de aynı biçimde eşitlik olamaz. İkisini toplayınca şunu buluruz:
$$ |R_1 B_2| + |R_2 B_1| < |R_1 O| + |O B_1| + |R_2 O| + |O B_2| = |R_1 B_1| + |R_2 B_2| , $$
Buradaki eşitlik, $O$'nun eski doğru parçalarının ikisinin de üzerinde olmasından gelir. Yeni eşleme daha kısadır, bu da imkânsızdır. Demek ki hiçbir iki doğru parçası kesişmez.
:::

Onarım, değiştirdiği iki doğru parçasında durmaz. Yeni doğru parçaları, eşlemenin daha önce kesişmeyen başka doğru parçalarıyla kesişebilir. Kesişmeleri tek tek onaran ve sayan bir ispat bu yüzden başarısız olur. Toplam uzunluk ise bununla ilgilenmez: kesişme sayısına ne olursa olsun her onarımda azalır. Kesişme sayısı yerine toplam uzunluğu seçmek yöntemin 1. adımıydı ve bütün fikir buydu.

## Aynı ispat bir süreç olarak

İspat bir süreç olarak çalıştırılabilir. Herhangi bir eşlemeyle başlayın. İki doğru parçası kesiştiği sürece onların mavi uçlarını takas edin. İspattaki eşitsizlik gereğince her takas toplam uzunluğu azaltır, yani toplam uzunluk kesin bir [[monovariant|monovaryanttır]]. Eşleme sayısı sonludur, bu yüzden hiçbir eşleme geri gelemez ve süreç durur. Yalnızca kesişmesi olmayan bir eşlemede durur. Bu yine Bölüm 3'tür ve examples/D11/uncross programı onu çalıştırır.

```go file=examples/D11/uncross/uncross.go region=uncross
steps := [][]int{append([]int(nil), m...)}
for {
    swapped := false
    for i := 0; i < len(m) && !swapped; i++ {
        for j := i + 1; j < len(m) && !swapped; j++ {
            if Cross(red[i], blue[m[i]], red[j], blue[m[j]]) {
                m[i], m[j] = m[j], m[i] // the total length falls
                swapped = true
            }
        }
    }
    if !swapped {
        return steps // no two segments cross
    }
    steps = append(steps, append([]int(nil), m...))
}
```

Burada $i$ numaralı kırmızı nokta, $m_i$ numaralı mavi noktayla eşlenmiştir. Cross testi bir üçgenin alanının işaretini kullanır: iki doğru parçasının her birinin uçları, ötekinin doğrusunun karşı taraflarında kalıyorsa doğru parçaları kesişir. Programın testleri süreci 10'a kadar kırmızı ve 10'a kadar mavi noktanın rastgele eşlemelerinden başlatır. Her takasın uzunluğu azalttığını ve son eşlemede kesişme olmadığını kontrol eder.

İki ispat farklı şeyler verir. Ekstremal ispat iyi bir eşlemeyi, en küçüğünü, adlandırır ama onu bulmak için $n!$ eşlemenin hepsini denemekten kısa bir yol vermez. Süreç pratikte iyi bir eşlemeyi çabuk bulur ama bu eşleme en küçük olmak zorunda değildir. @fig:xtr-matching, kesişmesi olmayan ve toplam uzunluğu $8.03$ olan bir eşlemede duran bir koşuyu gösterir. En küçük eşlemenin uzunluğu ise $6.51$'dir.

::: figure fig:xtr-matching {fig=d11-xtr-matching}
Beş kırmızı nokta (dolu) ve beş mavi nokta (boş). Solda: sürecin durduğu eşleme. Başlangıç eşlemesi kırmızı noktaları soldan sağa, mavi noktaları sağdan sola eşler ve 5 takasta toplam uzunluk 16.98'den 8.03'e düşer. Sağda: toplam uzunluğu en küçük olan eşleme, 6.51. İkisinde de kesişme yoktur.
:::

::: check chk:xtr-arrangements
1. $a = (1, 2, 3, 4)$ ve $b = (2, 3, 5, 7)$ için, $b$'nin bütün $c$ sıralamaları üzerinden $a_1 c_1 + \dots + a_4 c_4$ toplamının en küçük ve en büyük değerini bulun.
2. Hiçbir üçü bir doğru üzerinde olmayan, ikisi kırmızı ikisi mavi dört nokta bulun. Bu noktaların kesişmesiz ama en küçük olmayan bir eşlemesi olsun.
3. Bir takasta kesişme sayısı artabildiği hâlde, kesişme giderme süreci neden durur?
:::
