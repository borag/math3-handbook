---
title: Kutulara yeniden bakış
source: content/D11-olympiad-combinatorics/05-pigeonhole-arguments/01-php-boxes.md
source_hash: "278a67e6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

D1 Bölüm 4, ilkeyi fonksiyonlar hakkında bir olgu olarak vermişti. $f \colon A \to B$ sonlu kümeler arasında bir fonksiyon ve $\lvert A \rvert > \lvert B \rvert$ ise, $A$'nın iki farklı elemanının görüntüsü aynıdır (@thm:pigeonhole). Genel biçimde, $m$ nesne $n$ kutuya konunca bir kutuya en az $\lceil m/n \rceil$ nesne düşer (@thm:pigeonhole-general). Burada $A$'nın elemanları nesneler, $B$'nin elemanları kutulardır ve $f$ her nesnenin hangi kutuya gittiğini söyler.

İlkeyle yapılan bir ispat üç soruyu yanıtlar.

1. Nesneler nelerdir? Bunlar, iki tanesini istediğimiz şeylerdir: iki sayı, iki alt küme, iki nokta.
2. Kutular nelerdir? Aynı kutudaki iki nesne, problemin istediği sonucu vermelidir. Zor olan kısım budur.
3. Neden nesneler kutulardan çoktur? Bu bir sayımdır ve çoğu zaman iki tarafın da sayılması gerekir.

## İkili tutan kutular

Kutuların tek bir değer tutması gerekmez. Bir kutu, birlikte işe yarayan iki değer tutabilir. Sonraki örnek bunu gösteriyor.

::: example ex:php-sum-difference (Toplam ya da fark)
Herhangi yedi tam sayı arasında, toplamı ya da farkı 10'a bölünen iki sayı vardır. Nesneler yedi tam sayıdır. Bunları 10 ile bölümlerindeki kalanlara göre altı kutuya ayırın:
$$ \{0\}, \quad \{5\}, \quad \{1, 9\}, \quad \{2, 8\}, \quad \{3, 7\}, \quad \{4, 6\} . $$
Yedi tam sayı altı kutuya konunca aynı kutuya iki tam sayı, $a$ ve $b$ düşer. $a$ ve $b$ aynı kalana sahipse $10$, $a - b$'yi böler. Kalanları $r$ ve $10 - r$ ise $10$, $a + b$'yi böler. Altı tam sayı yetmez: $0, 1, 2, 3, 4, 5$ içinde iki sayının her toplamı 1 ile 9 arasındadır, her fark da öyle.
:::

Her kalan için bir tane olmak üzere on kutu kullanılsaydı, argüman on bir tam sayı isterdi. $\{r, 10 - r\}$ ikilileri her biri iki kutunun işini görür, çünkü toplam da fark kadar işe yarar. İyi bir kutu seçimi, problemin izin verdiği her şeyi kullanır.

## Toplamları eşit olan alt kümeler

Sonraki problem, 1972 olimpiyatının ilk problemiydi ve D1 Bölüm 4, onun 1'den 100'e kadar sayılarla bir sürümünü çözmüştü (@ex:pig-equal-sums).

::: proposition prop:php-equal-sums (IMO 1972, Problem 1)
Her biri iki basamaklı olan, birbirinden farklı on sayıdan oluşan herhangi bir kümeden, toplamları eşit olan iki ayrık ve boş olmayan alt küme seçilebilir [@imo1972].
:::

::: proof
Nesneler, on sayının boş olmayan $2^{10} - 1 = 1023$ alt kümesidir. Bir alt kümenin kutusu, onun toplamıdır. İki basamaklı bir sayı en az 10'dur ve on sayı en çok $90, 91, \dots, 99$ olabilir, bu yüzden her toplam 10 ile şu sayı arasındadır:
$$ 90 + 91 + \dots + 99 = 945 . $$
Bu, 1023 nesne için $945 - 10 + 1 = 936$ kutu verir. Demek ki iki farklı alt kümenin, $S$ ve $T$'nin, toplamı aynıdır. Ortak elemanları çıkarın: $S \setminus T$ ve $T \setminus S$ kümeleri ayrıktır ve toplamları eşittir, çünkü iki toplamdan da aynı sayıları çıkardık. $S \setminus T$ boş olsaydı $S$, $T$'nin bir parçası olurdu ve $S \ne T$ olduğundan $T \setminus S$, pozitif sayılardan oluşan, toplamı 0 olan boş olmayan bir küme olurdu. Bu imkânsızdır, dolayısıyla $S \setminus T$ boş değildir ve aynı biçimde $T \setminus S$ de boş değildir.
:::

::: lean prop:php-equal-sums
:::

Son adım önemlidir. Toplamları eşit olan iki alt küme kesişebilir, problem ise ayrık olanları ister. Ortak kısmı çıkarmak toplamları eşit tutar ve iki kümeyi de boş olmayan bırakır.

## Program olarak ispat

İspat bir aramadır. Boş olmayan alt kümeleri tek tek gezin ve şimdiye kadar görülen toplamların bir tablosunu tutun. En çok 936 toplam olduğundan, bir toplam en geç 937. alt kümede tekrar etmelidir. examples/D11/subsetsum programı her alt kümeyi bir maske olarak kodlar: $i$. sayı alt kümedeyse maskenin $i$. biti 1'dir.

```go file=examples/D11/subsetsum/subsetsum.go region=equalsums
seen := map[int]uint{} // a sum, and the first subset with that sum
for mask := uint(1); mask < 1<<len(nums); mask++ {
    looked++
    s := Sum(nums, mask)
    if old, found := seen[s]; found {
        common := old & mask
        return old &^ common, mask &^ common, looked, true
    }
    seen[s] = mask
}
return 0, 0, looked, false
```

`old & mask` işlemi ortak elemanları verir, `&^` ise onları çıkarır. @fig:php-opening içindeki sayılarda program 32. alt kümede durur; bu küme $\{57\}$'dir, çünkü 17. alt küme $\{12, 45\}$ aynı 57 toplamına sahipti. İspat, 937 alt küme içinde bir tekrar olacağını vaat eder. Testler programı iki basamaklı on sayıdan oluşan 5000 rastgele küme üzerinde çalıştırır ve gereken en büyük alt küme sayısı 144 olmuştur. İspattaki sayım sıkı olmaktan çok uzaktır ve @fig:php-opening içindeki çubuklar nedenini gösterir: çoğu toplam birkaç kez elde edilir.

## Sayım başarısız olduğunda

İki basamaklı dokuz sayıyla $2^9 - 1 = 511$ boş olmayan alt küme vardır. Toplamları $91 + 92 + \dots + 99 = 855$ değerine kadar çıkabilir, yani kutular nesnelerden çok olabilir ve ispat bir şey söylemez. Sayım gerçeğin kendisi değil, yalnızca bir araçtır. Sekiz sayıyla iddia bozulur. Şu sayıları ele alın:
$$ 55, \ 75, \ 86, \ 92, \ 95, \ 97, \ 98, \ 99 $$
Bu sayıların boş olmayan 255 alt kümesinin 255 farklı toplamı vardır ve program bunu doğrular: 255 alt kümenin hepsine bakar ve hiçbir ikili döndürmez. Bütün alt küme toplamları farklı olan kümeler nadirdir ve bulunmaları zordur. @exr:php-distinct-sums, böyle bir kümenin sayılarının neden çok küçük olamayacağını sorar.

Problemler için ders şudur: ispatlamadan önce sayın. Nesneler kutuları büyük bir farkla aşıyorsa daha kaba bir kutu seçimi de işe yarayabilir. Sayım sınırdaysa kutular, sonraki kısımlarda olduğu gibi, dikkatle seçilmelidir.

::: check chk:php-boxes
1. @ex:php-sum-difference içindeki özelliğe sahip tek ikilisi $\{5\}$ kutusundan gelen yedi tam sayı bulun.
2. @prop:php-equal-sums ispatında bir toplam neden en az 10'dur ve neden en çok 945'tir?
3. 17 ile 32'yi 2 tabanında yazın ve 17 ile 32 maskelerinin, @fig:php-opening içindeki sayıların $\{12, 45\}$ ve $\{57\}$ alt kümelerini temsil ettiğini kontrol edin.
:::
