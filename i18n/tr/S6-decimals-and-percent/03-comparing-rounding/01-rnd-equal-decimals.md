---
title: Sondaki sıfırlar
source: content/S6-decimals-and-percent/03-comparing-rounding/01-rnd-equal-decimals.md
source_hash: "56d23fd0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 2'de bir ondalık gösterimin sonundaki sıfırın sayıyı değiştirmediğini gördünüz. Bu kısımda nedenine bakıyoruz, çünkü bu, ondalık gösterimleri karşılaştırmak için ilk araçtır.

## Aynı parça, iki ad

@fig:rnd-same-squares içindeki resimlere bakın. Her kare bir bütündür. (a) karesi 10 sütuna bölünmüştür ve 3 sütun boyanmıştır. Boyalı parça 3 tane onda birdir, yani 0.3'tür. (b) karesi 100 hücreye bölünmüştür ve 30 hücre boyanmıştır. Boyalı parça 30 tane yüzde birdir, yani 0.30'dur.

::: figure fig:rnd-same-squares {fig=s6-rnd-same-squares width=0.75}
Aynı büyüklükte iki kare. (a) 10 sütun, 3 sütun boyalı: 0.3. (b) 100 hücre, 30 hücre boyalı: 0.30. Boyalı parçalar aynıdır.
:::

Boyalı parçalar aynıdır, bu yüzden $0.3 = 0.30$ olur. (a) karesinin her sütunu (b) karesinin 10 hücresidir, bu yüzden 3 sütun 30 hücre eder.

@fig:rnd-same-line içindeki sayı doğruları da aynı şeyi gösterir. Üstteki doğru onda birlere, alttaki doğru yüzde birlere bölünmüştür. İki doğrunun uzunluğu aynıdır. Üstteki doğrudaki 0.3 noktası, alttaki doğrudaki 0.30 noktasının tam üstündedir.

::: figure fig:rnd-same-line {fig=s6-rnd-same-line width=1}
0'dan 1'e giden, aynı uzunlukta iki sayı doğrusu. Üstteki doğru onda birlere bölünmüştür ve 0.3'te bir nokta vardır. Alttaki doğru yüzde birlere bölünmüştür ve 0.30'da bir nokta vardır. Kesikli çizgi iki noktanın aynı yerde olduğunu gösterir.
:::

Aynı sayıyı adlandıran iki ondalık gösterim **denk ondalık gösterim**lerdir. Yani 0.3 ve 0.30 denk ondalık gösterimlerdir. 0.30 ve 0.300 de öyledir, 2.5 ve 2.50 de öyledir.

::: proposition prop:rnd-end-zeros (Sondaki sıfırlar)
Bir ondalık gösterimin sonuna, ondalık noktadan sonra bir sıfır yazarsanız denk bir ondalık gösterim elde edersiniz. Bir ondalık gösterimin sonundan, ondalık noktadan sonra bir sıfırı silerseniz de denk bir ondalık gösterim elde edersiniz.
:::

::: proof (Neden işe yarar)
Ondalık gösterimi kesir olarak yazın. Örneğin $0.3 = \frac{3}{10}$ ve $0.30 = \frac{30}{100}$ olur. $\frac{3}{10}$ kesrinin payını ve paydasını 10 ile çarpın. $\frac{30}{100}$ elde edersiniz, bu da denk bir kesirdir (S5, Bölüm 3). Aynı biçimde $0.30 = \frac{30}{100} = \frac{300}{1000} = 0.300$ olur. Her yeni sıfır payı ve paydayı 10 ile çarpar, bu yüzden kesir aynı kalır. Basamak tablosunda yeni sıfır, sağdaki boş bir basamağa girer. Öbür rakamların her biri yerinde kalır, bu yüzden değeri öncekiyle aynıdır.
:::

::: example ex:rnd-write-same (Daha fazla basamakla yazın)
0.7, 4.2 ve 6 sayılarını iki ondalık basamakla yazın. Her ondalık gösterimin sonuna bir sıfır yazın: $0.7 = 0.70$ ve $4.2 = 4.20$. 6 sayısında nokta yoktur. Bir doğal sayının birler basamağından sonra bir noktası vardır ama onu yazmayız. Noktayı ve iki sıfırı yazın: $6 = 6.00$.
:::

::: example ex:rnd-same-mass (Bir kütle için iki etiket)
Bir un paketinin etiketinde 1.5 kg yazıyor. Kim paketi bir teraziye koyuyor ve terazi 1.50 kg gösteriyor. Etiket yanlış mı? Hayır. 1.50, 150 tane yüzde birdir. 1.5 ise 15 tane onda birdir ve bu da 150 tane yüzde bire eşittir. Birçok terazi iki ondalık basamak gösterir, bu yüzden sona bir 0 yazar.
:::

::: pitfall pit:rnd-middle-zero (Yalnızca sondaki sıfır)
Eren, “sıfır sayıyı değiştirmez” diyerek 0.35 ve 0.305 sayılarının denk ondalık gösterimler olduğunu söylüyor. Ama 0.305 içindeki sıfır sonda değildir. Yüzde birler basamağındadır ve 5'i binde birler basamağına iter. $0.35 = 0.350$, 350 tane binde birdir. 0.305 ise 305 tane binde birdir. Ayrıca bir doğal sayının sonundaki sıfır sayıyı değiştirir: 3 ve 30 eşit değildir. Sayıyı aynı tutan yalnızca noktadan sonra, sondaki sıfırdır.
:::

::: check chk:rnd-equal
1. Bunlardan hangileri 0.6'ya denktir: 0.60, 0.06, 0.600, 6.0?
2. 2.4, 0.08 ve 15 sayılarını üç ondalık basamakla yazın.
3. Bir yüzlük karede 0.7 için kaç hücreyi boyarsınız? Cevabınızı kullanarak $0.7 = 0.70$ olduğunu açıklayın.
:::
