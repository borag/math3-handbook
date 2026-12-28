---
title: Tahminden ispata
source: content/D11-olympiad-combinatorics/01-attack/03-atk-guess-to-proof.md
source_hash: "90feba6d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir tablodan çıkan tahmin neyin doğru olduğunu söyler; ispat ise nedenini söylemelidir. Kombinatorikte olağan köprü bir indirgeme bağıntısıdır: $n$ için cevap, daha küçük değerlerin cevaplarından gelir ve [[proof-by-induction|tümevarım]] tahmini ispatlar. İndirgeme bağıntısı tablodan değil, problemin yapısından gelir: büyük problemin içinde daha küçük bir kopya ararız.

## Josephus çemberi

Oyunu $2n$ kişiyle oynayın. Çemberdeki ilk turda $2, 4, \dots, 2n$ numaralı kişiler çıkar, sıra 1 numaralı kişiye geri gelir ve o atlanır. Ayakta kalanlar $1, 3, 5, \dots, 2n - 1$ olur. Oyun, bunların ilkinden yeniden başlayan tam olarak $n$ kişilik bir oyun gibi sürer. Yalnızca adlar farklıdır: küçük oyunda $k$ denen kişi, büyük oyunda $2k - 1$ numaralı kişidir.

$2n + 1$ kişiyle ilk tur $2, 4, \dots, 2n$ numaralı kişileri çıkarır, sonra $2n + 1$'den sonraki kişi olan 1 numaralı kişi çıkar. Ayakta kalanlar $3, 5, \dots, 2n + 1$ olur ve atlanacak bir sonraki kişi 3'tür. Bu yine $n$ kişilik bir oyundur ve bu oyunda $k$ denen kişi $2k + 1$ numaralı kişidir.

::: lemma lem:atk-josephus-rec (Yarılama indirgeme bağıntısı)
Her $n \ge 1$ için
$$ J(2n) = 2J(n) - 1 \qquad \text{ve} \qquad J(2n + 1) = 2J(n) + 1 , $$
ve $J(1) = 1$ olur.
:::

::: proof
Yukarıdaki iki paragrafa göre çemberin çevresinde bir tur, $2n$ kişilik oyunu $k \mapsto 2k - 1$ yeniden adlandırmasıyla $n$ kişilik oyuna çevirir. $2n + 1$ kişilik oyunu ise $k \mapsto 2k + 1$ yeniden adlandırmasıyla $n$ kişilik oyuna çevirir. Küçük oyunda hayatta kalan $J(n)$ olduğundan büyük oyunda hayatta kalan $2J(n) - 1$ ya da $2J(n) + 1$ olur. Bir kişi varsa o kişi hayatta kalır.
:::

::: lean lem:atk-josephus-rec
:::

::: proposition prop:atk-josephus (Hayatta kalan)
$m \ge 0$ ve $0 \le l < 2^m$ olmak üzere $n = 2^m + l$ ise $J(n) = 2l + 1$ olur.
:::

::: proof
$m$ üzerinden tümevarım kullanırız. $m = 0$ için $n = 1$, $l = 0$ ve $J(1) = 1$ olur. $m \ge 1$ olsun ve önermenin $m - 1$ için doğru olduğunu varsayalım. $l$ çiftse $n = 2k$ olur, burada $k = 2^{m-1} + l/2$ ve $0 \le l/2 < 2^{m-1}$. @lem:atk-josephus-rec ve tümevarım hipotezi ile
$$ J(n) = 2J(k) - 1 = 2\left(2 \cdot \tfrac{l}{2} + 1\right) - 1 = 2l + 1 . $$
$l$ tek sayıysa $n = 2k + 1$ olur, burada $k = 2^{m-1} + (l - 1)/2$ ve $0 \le (l - 1)/2 < 2^{m-1}$, ve
$$ J(n) = 2J(k) + 1 = 2\left(2 \cdot \tfrac{l - 1}{2} + 1\right) + 1 = 2l + 1 . $$
:::

::: lean prop:atk-josephus
:::

İspat, problemin biçimini izler: çemberin çevresinde bir tur onu yarıya indirir. Tümevarımımız, $n$'nin ikili basamak sayısından bir eksik olan $m$ üzerinden yürür, çünkü $n$'yi yarılamak bir ikili basamağı siler. Alıştırmalar, $J(n)$'nin 2 tabanında şık bir betimlemesi olduğunu gösterir.

## Terazi problemi

Sıradaki problem, 2011'de Amsterdam'da yapılan Uluslararası Matematik Olimpiyatı'nın 4. problemiydi [@imo2011].

::: example ex:atk-balance-problem (IMO 2011, Problem 4)
$n \ge 1$ olsun. Bir terazimiz ve $1, 2, 4, \dots, 2^{n-1}$ birimlik $n$ ağırlığımız var. Ağırlıkları teraziye birer birer yerleştiriyoruz: her adımda henüz yerleştirilmemiş ağırlıklardan birini seçip sol kefeye ya da sağ kefeye koyuyoruz. Sağ kefe hiçbir zaman sol kefeden ağır olmamalıdır. Bütün ağırlıkları kaç yolla yerleştirebiliriz?
:::

**Problemi okuyun.** Bir yerleştirme, $n$ ağırlığın bir sırası ile her ağırlık için bir kefedir. Sıra ya da bir kefe farklıysa iki yerleştirme farklıdır. Koşul yalnızca sonda değil, her adımdan sonra sağlanmalıdır. Cevap her $n$ için bir $f(n)$ sayısıdır, bu yüzden bir formül istiyoruz.

**Küçük durumlar.** $n = 1$ için tek ağırlık sola gitmelidir: $f(1) = 1$. $n = 2$ için bütün seçimleri @fig:atk-balance-tree içindeki gibi bir ağaç olarak çizin. 2 ağırlığı önce gelirse sola gitmelidir ve sonra 1 ağırlığı, $2 > 1$ olduğundan, iki kefeye de gidebilir. 1 ağırlığı önce gelirse sola gitmelidir ve sonra 2 ağırlığı da, $2 > 1$ olduğundan, sola gitmelidir. Yani $f(2) = 3$.

::: figure fig:atk-balance-tree {fig=d11-atk-balance-tree}
1 ve 2 ağırlıklarının bütün yerleştirmeleri. Ağacın her düzeyi bir adımdır. Sağ kefeyi sol kefeden ağır yapan bir adım, dalını bir çarpıyla bitirir. Üç dal sona ulaşır, yani $f(2) = 3$.
:::

$n = 3$ için ağaç rahatça çizilemeyecek kadar büyüktür ve burada bir program yardım eder. `examples/D11/smallcases` içindeki `Balance` programı her sırayı ve her kefeyi dener, sağ kefe sol kefeden ağır olur olmaz dalı keser.

```go file=examples/D11/smallcases/smallcases.go region=balance
used := make([]bool, n)
var count func(placed, left, right int) int
count = func(placed, left, right int) int {
    if placed == n {
        return 1 // every weight is on the balance: one more way
    }
    ways := 0
    for i := 0; i < n; i++ {
        if used[i] {
            continue
        }
        used[i] = true
        w := 1 << i
        ways += count(placed+1, left+w, right) // weight i on the left pan
        if right+w <= left {
            ways += count(placed+1, left, right+w) // weight i on the right pan, if it may go there
        }
        used[i] = false
    }
    return ways
}
return count(0, 0, 0)
```

Program, @fig:atk-table içindeki tabloyu verir.

::: figure fig:atk-table {fig=d11-atk-table}
$1, 2, \dots, 2^{n-1}$ ağırlıklarını yerleştirme yollarının sayısı $f(n)$, program tarafından $n \le 6$ için bulundu. Her değer, bir önceki değerin bir çarpanla çarpımıdır ve bu çarpanlar sırayla gelen tek sayılardır: 3, 5, 7, 9, 11.
:::

**Tahmin.** $1, 3, 15, 105, 945$ sayıları hızla büyür, bu yüzden oranlara bakın: $3, 5, 7, 9$. Tahmin şudur:
$$ f(n) = 1 \cdot 3 \cdot 5 \cdots (2n - 1) , $$
yani ilk $n$ tek sayının çarpımı. $f(n)/f(n-1) = 2n - 1$ oranı, bir ispatın nasıl gidebileceğini düşündürür: $n - 1$ ağırlığın bir yerleştirmesinden, $n$ ağırlığın tam olarak $2n - 1$ yerleştirmesini elde etmeliyiz. Yani eklenecek bir ağırlık ve onu eklemenin $2n - 1$ yolunu ararız.

**Yapı.** Bir ağırlık eklemeden önce koşulu daha iyi anlamalıyız. Ağırlıklar 2'nin kuvvetleridir ve 2'nin bir kuvveti, daha küçük bütün kuvvetlerin toplamından büyüktür: $2^k > 2^{k-1} + \dots + 2 + 1 = 2^k - 1$. Yani teraziye konan en ağır ağırlık, hangi kefenin ağır olduğunu belirler.

::: lemma lem:atk-heaviest (En ağır ağırlık belirler)
İlk adımdan sonraki herhangi bir anda, ancak ve ancak teraziye konan en ağır ağırlık sol kefedeyse sağ kefe sol kefeden ağır değildir.
:::

::: proof
$2^k$ teraziye konan en ağır ağırlık olsun. Teraziye konan diğer ağırlıklar $2^k$'den küçük, birbirinden farklı 2 kuvvetleridir, bu yüzden toplamları en çok $2^{k-1} + \dots + 1 = 2^k - 1 < 2^k$ eder. $2^k$ soldaysa sol kefe en az $2^k$, sağ kefe $2^k$'den az çeker, yani sağ kefe daha hafiftir. $2^k$ sağdaysa aynı argüman sol kefenin daha hafif olduğunu gösterir.
:::

Demek ki problemin kuralı şudur: her anda, şimdiye kadar yerleştirilen en ağır ağırlık soldadır.

**Hangi ağırlık eklenmeli?** En ağır ağırlık kötü bir seçimdir. Bir kez konunca sürecin geri kalanında teraziye konan en ağır ağırlık olur, bu yüzden ondan sonra gelen her ağırlık için kuralı değiştirir. En hafif ağırlık olan 1 ise tam tersidir. İlk yerleştirildiği durum dışında teraziye konan en ağır ağırlık olmaz, bu yüzden diğer ağırlıklar için hiçbir şeyi değiştirmez. Eklenecek ağırlık budur.

::: proposition prop:atk-balance (Terazi problemi)
$1, 2, 4, \dots, 2^{n-1}$ ağırlıklarını yerleştirme yollarının sayısı şudur:
$$ f(n) = 1 \cdot 3 \cdot 5 \cdots (2n - 1) . $$
:::

::: proof
Önce iki problemi karşılaştırırız. $2, 4, \dots, 2^{n-1}$ ağırlıklarını yerleştirmek, $1, 2, \dots, 2^{n-2}$ ağırlıklarını yerleştirmekle aynıdır: her ağırlığı yarıya indirin, karşılaştırmalar değişmez. Bu yüzden daha ağır olan $n - 1$ ağırlığı yerleştirmenin $f(n - 1)$ yolu vardır.

$n$ ağırlığın geçerli bir yerleştirmesini alın ve 1 ağırlığını yerleştiren adımı silin. Geriye $2, 4, \dots, 2^{n-1}$ ağırlıklarının bir yerleştirmesi kalır. Bu yerleştirme geçerlidir: her anda, 1 ağırlığı dışında teraziye konan en ağır ağırlık öncekiyle aynıdır ve @lem:atk-heaviest gereğince o sol kefedeydi. (1 ağırlığının teraziye konan tek ağırlık olduğu anda, kısalan yerleştirmede terazide hiçbir şey yoktur ve kontrol edilecek bir şey yoktur.)

Tersine, daha ağır olan $n - 1$ ağırlığın geçerli bir yerleştirmesini alın. Adımları $n - 1$ yerleştirmenin bir listesidir ve 1 ağırlığını $n$ konuma ekleyebiliriz: ilk adımdan önce, iki adımın arasına ya da son adımdan sonra. İlk sıraya eklersek teraziye konan en ağır ağırlık olur, bu yüzden @lem:atk-heaviest gereğince sola gitmelidir: 1 yol. Diğer $n - 1$ konumdan birine eklersek terazide zaten daha ağır bir ağırlık vardır. O zaman en ağır ağırlık, 1 ağırlığı olmadığındaki ile aynıdır ve 1 ağırlığı iki kefeden herhangi birine konabilir: 2 yol. Diğer adımlar geçerli kalır, çünkü daha ağır bir ağırlık konduktan sonra 1 ağırlığı hiçbir zaman en ağır ağırlık değildir.

Bu iki işlem birbirinin tersidir. Yani daha ağır ağırlıkların her geçerli yerleştirmesi, bütün ağırlıkların tam olarak $1 + 2(n - 1) = 2n - 1$ geçerli yerleştirmesini verir ve bütün ağırlıkların her geçerli yerleştirmesi bir kez ortaya çıkar. Dolayısıyla $n \ge 2$ için $f(n) = (2n - 1) f(n - 1)$ olur ve $f(1) = 1$ ile tümevarım formülü verir.
:::

İspat tabloyu açıklar: $2n - 1$ çarpanı, en hafif ağırlık için kefeleriyle birlikte sayılan yerlerin sayısıdır. Tablo oranı verdi, oran $2n - 1$ yolla eklenecek bir ağırlık istedi ve lemma hangi ağırlık olduğunu söyledi.

## Aynı örüntü başka yerde

D1 Bölüm 6, genel konumdaki $n$ doğrunun ayırdığı bölgeleri aynı biçimde saymıştı (@prop:lines-regions): bir tablo, bir tahmin ve son doğruyu ekleyen bir ispat. Kısım 5 aynısını çember için yapar; orada eklenecek nesne bir kiriştir.

::: pitfall pit:atk-induction-wrong-object
Bir tümevarım, doğru nesneyi ve doğru biçimde eklemelidir. $n - 1$ büyüklüğündeki bir konfigürasyondan başlayıp bir nesne ekleyen ve $n$ büyüklüğündeki “her” konfigürasyonu elde ettiğini söyleyen bir ispat, $n$ büyüklüğündeki her konfigürasyonun bu yolla ortaya çıktığını kontrol etmelidir. Terazi probleminde bu, “1 ağırlığını silin” adımıdır: $n$ ağırlığın her yerleştirmesinin $n - 1$ ağırlığın bir yerleştirmesinden geldiğini gösterir. Yalnızca eskilerden yeni yerleştirmeler kuran bir ispat bazılarını sayar ve diğerlerini kaçırabilir.
:::

::: check chk:atk-guess-to-proof
1. $J(10) = 5$ değerinden $J(20)$'yi ve $J(21)$'i hesaplamak için @lem:atk-josephus-rec kullanın.
2. 2 ve 4 ağırlıklarının “önce 4 sol, sonra 2 sağ” yerleştirmesi geçerlidir. 1, 2 ve 4 ağırlıklarının, @prop:atk-balance ispatının bu yerleştirmeden kurduğu 5 yerleştirmesini listeleyin ve her birinin geçerli olduğunu kontrol edin.
3. $1, 2, 4$ ağırlıklarının kaç geçerli yerleştirmesinde 1 ağırlığı ilk sırada yerleştirilir?
:::
