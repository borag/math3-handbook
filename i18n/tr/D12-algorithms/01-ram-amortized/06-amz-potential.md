---
title: Potansiyel yöntemi
source: content/D12-algorithms/01-ram-amortized/06-amz-potential.md
source_hash: "a8a0a073"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Boş bir dinamik diziye 9 öğe ekleyin, sonra tekrar tekrar bir öğe silin ve bir öğe ekleyin. Dizi, bloğu yarı dolar dolmaz yarıya indirseydi, dokuzuncu eklemeden sonraki silme işlemi bloğu 16'dan 8'e indirir ve 8 öğe kopyalardı. Sonraki ekleme bloğu yeniden iki katına çıkarır ve 8 öğe kopyalardı, bu böyle sonsuza dek sürerdi. Her işlem çifti 16 öğe kopyalardı. @alg:amz-dynamic-array ile verilen dizi, blok dörtte bir dolana kadar bekler ve bu kısım bunun yeterli olduğunu ispatlar. Araç, @sec:amz-accounting içindeki kredileri öğelere değil, bütün yapı için tek bir sayıya yazar.

## Potansiyel

::: definition def:amz-potential (Potansiyel ve potansiyel yöntemi)
Bir veri yapısının durumlarından gerçek sayılara giden ve $\Phi(D_0) = 0$ ile, işlemlerle $D_0$'dan ulaşılabilen her $D$ durumu için $\Phi(D) \geq 0$ koşullarını sağlayan bir $\Phi$ fonksiyonuna potansiyel denir. $D_{i-1}$'den $D_i$'ye giden ve gerçek maliyeti $c_i$ olan $i$. işleme şu amortize maliyeti veren yönteme **potansiyel yöntemi** (potential method) denir:
$$ \hat{c}_i = c_i + \Phi(D_i) - \Phi(D_{i-1}) . $$
:::

::: lean def:amz-potential
:::

Potansiyeli artıran bir işlem maliyetinden fazlasını öder ve artış bir birikimdir. Potansiyeli azaltan bir işlemin maliyetinin bir kısmı bu düşüşle ödenir. Aşağıdaki teorem, bu amortize maliyetlerin @def:amz-amortized-cost anlamında amortize maliyet olduğunu söyler.

::: theorem thm:amz-potential-method (Potansiyel yöntemi)
$\Phi$ bir potansiyel olsun. $D_0$'dan başlayan her $m$ işlemlik dizi için
$$ \sum_{i=1}^{m} c_i = \sum_{i=1}^{m} \hat{c}_i - \Phi(D_m) \le \sum_{i=1}^{m} \hat{c}_i . $$
:::

::: proof
$i = 1, \dots, m$ için $c_i = \hat{c}_i - \Phi(D_i) + \Phi(D_{i-1})$ eşitliklerini toplayın. Potansiyeller birbirini götürür ve $c_i$'lerin toplamı $\sum \hat{c}_i - \Phi(D_m) + \Phi(D_0)$ olur. Şimdi $\Phi(D_0) = 0$ ve $\Phi(D_m) \geq 0$ koşullarını kullanın.
:::

::: lean thm:amz-potential-method
:::

Dolayısıyla yöntemin işi $\Phi$'yi seçmektir. İyi bir potansiyel, yapı pahalı bir işleme yakınken büyüktür ve pahalı işlem onu azaltır.

::: example ex:amz-counter-potential (Yine sayaç)
İkili sayaç için $\Phi$, birlerin sayısı olsun. Sondaki $t$ biri sıfıra ve bir sıfırı bire çeviren bir artırmanın maliyeti $c_i = t + 1$'dir ve $\Phi$'yi $1 - t$ kadar değiştirir. Böylece her artırma için $\hat{c}_i = 2$ olur. @thm:amz-potential-method kesin sayıyı verir: $n$ artırma, @thm:amz-counter içindeki gibi $2n - \Phi(D_n) = 2n - s(n)$ bit çevirir.
:::

Yalnızca ekleme yapılan dinamik dizi için $\Phi = 2n - c$, @sec:amz-accounting içindeki kredilerin değişmezidir. Başlangıçta 0'dır ve sonra en az 0'dır, çünkü ilk eklemeden sonra blok en az yarı doludur. Her eklemenin amortize maliyeti en çok 3'tür.

## Büyüyen ve küçülen dizi

::: pitfall pit:amz-thrashing (Yarı dolulukta yarıya indirmek)
Blok yarı dolduğunda onu yarıya indirmek doğal görünür ama işe yaramaz. $n = c = 2^k$ iken bir ekleme bloğu iki katına çıkarır ve ardından gelen silme onu yarı dolu yapıp yarıya indirir. İki işlemin her biri yaklaşık $2^k$ öğe kopyalar, bu yüzden böyle $m$ çiftten oluşan bir dizi yaklaşık $m 2^k$ adıma mal olur. Sınırı kurtaran şey, bloğun büyüdüğü doluluk ile küçüldüğü doluluk arasındaki aralıktır.
:::

@alg:amz-dynamic-array kuralıyla, dizi boş olmadığı sürece $n/c$ doluluğu en az $1/4$ kalır. Yararlı bir potansiyel, blok hem neredeyse doluyken hem de neredeyse dörtte bir doluyken büyük olmalıdır. Şunu alın:
$$ \Phi(n, c) = \max\Bigl(2n - c, \; \frac{c}{2} - n\Bigr) . $$
Birinci terim $n \geq c/2$ iken, ikinci terim $n < c/2$ iken belirleyicidir. İki terim aynı anda negatif olamaz, çünkü bunun için $n > c/2$ ve $n < c/2$ gerekir. Dolayısıyla $\Phi \geq 0$ ve $\Phi(0, 0) = 0$ olur.

::: proposition prop:amz-shrinking-array (Büyüyen ve küçülen dizi)
Yukarıdaki $\Phi$ potansiyeliyle, @alg:amz-dynamic-array içindeki her ekleme ve her silmenin amortize maliyeti en çok 3'tür. Dolayısıyla boş bir diziden başlayan herhangi $m$ ekleme ve silme en çok $3m$ adıma mal olur.
:::

::: proof
$n$ ve $c$, işlemden önceki değerler olsun. Tek bir olgu kullanırız: $f$ en çok $\delta$, $g$ en çok $\varepsilon$ kadar değişirse $\max(f, g)$ en çok $\max(\delta, \varepsilon)$ kadar değişir.

1. $n < c$ iken ekleme. Maliyet 1'dir. $2n - c$ terimi 2 artar ve $c/2 - n$ 1 azalır, bu yüzden $\Phi$ en çok 2 artar ve $\hat{c} \le 3$.
2. $n = c \geq 1$ iken ekleme. Maliyet $1 + c$'dir. Önce $\Phi = c$'dir. Sonra $n = c + 1$ ve kapasite $2c$ olur, bu yüzden $\Phi = \max(2, -1) = 2$. O zaman $\hat{c} = 1 + c + 2 - c = 3$. $n = c = 0$ için $\hat{c} = 1 + 1 - 0 = 2$.
3. Yarıya indirmeyen silme. Maliyet 1'dir. $2n - c$ terimi 2 azalır ve $c/2 - n$ 1 artar, bu yüzden $\hat{c} \le 2$.
4. Yarıya indiren silme. Silmeden sonraki öğe sayısına $n' = n - 1$ deyin. O zaman $4n' < c$ ve maliyet $1 + n'$ olur. $c = 1$ ise $n' = 0$ olur, $\Phi$ 1'den 0'a düşer ve $\hat{c} = 0$. Aksi hâlde $c$, 2'nin $c \geq 2$ olan bir kuvvetidir ve $c \geq 2n' + 2$. Önce $\Phi = c/2 - n' - 1$'dir. Sonra kapasite $c/2 > 4n'/2$ olur, bu yüzden $\Phi = c/4 - n'$. O zaman $\hat{c} = 1 + n' + c/4 - n' - c/2 + n' + 1 = 2 + n' - c/4 < 2$, çünkü $4n' < c$.

$3m$ sınırı @thm:amz-potential-method ile çıkar.
:::

::: lean prop:amz-shrinking-array
:::

@fig:amz-potential, 9 ekleme, 7 silme ve 7 eklemeden oluşan bir çalıştırmayı gösteriyor. Potansiyel her kopyalamadan önce yükselir, kopyalamada düşer ve amortize maliyetler hiçbir zaman 3'ü aşmaz. Silme işlemi Go'da şöyledir:

```go file=examples/D12/amortized/array.go region=delete
d.n--
x := d.block[d.n]
d.Steps++
if 4*d.n < len(d.block) { // less than a quarter in use: halve the block
    d.move(len(d.block) / 2)
}
```

::: figure fig:amz-potential {fig=d12-amz-potential width=0.95}
@alg:amz-dynamic-array ile verilen dinamik dizi, 9 ekleme, 7 silme (gri bant) ve 7 ekleme altında. Çubuklar gerçek maliyetleri, noktalar amortize maliyetleri, kesikli çizgi her işlemden sonraki $\Phi$ değerini gösterir. 2, 3, 5, 9 ve 23. eklemelerdeki ve 15. silmedeki kopyalamalar $\Phi$ düşüşleriyle ödenir. 23 işlem 49 adıma mal olur.
:::

Go testi, ispatı $10^5$ rastgele ekleme ve silmenin her adımında kontrol eder. Bir tam sayı olan $2\Phi$'yi hesaplar ve gerçek maliyet ile $\Phi$'deki değişimin toplamının en çok 3 olduğunu kontrol eder.

::: check chk:amz-potential
1. @ex:amz-counter-potential içinde $\Phi(D_0) = 0$ neden gereklidir ve $2^k - 1$'den başlayan bir sayaç için ne ters gider?
2. $(n, c) = (5, 8)$, $(4, 8)$, $(3, 8)$ ve $(2, 8)$ için $\Phi$'yi hesaplayın.
3. $\Phi = c - n$, @alg:amz-dynamic-array için iyi bir potansiyel midir? Bloğu yarıya indiren bir silmeye bakın.
:::
