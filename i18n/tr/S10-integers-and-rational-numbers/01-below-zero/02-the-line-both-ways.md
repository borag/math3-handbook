---
title: İki yönlü sayı doğrusu
source: content/S10-integers-and-rational-numbers/01-below-zero/02-the-line-both-ways.md
source_hash: "060b0ed8"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: ""
---

Bir termometre, dik duran bir sayı doğrusudur. Önceki kitaplardaki sayı doğruları yatay durur ve 0'dan başlar. Peki yatay bir sayı doğrusunda [[negative-number|negatif sayılar]] nereye yerleşir? 0'dan başlayıp iki yönde de 1'er adım ilerlersek hangi sayıları elde ederiz?

## Yarı doğrunun ayna görüntüsü

@fig:bz-line-build, sayı doğrusunun tamamının nasıl oluşturulduğunu gösterir. Bildiğiniz yarı doğruyla başlayın (a). Bu doğru 0'dan başlar ve 1, 2, 3, ... sayıları sağda, birer birim aralıkla yer alır. Şimdi 0'a bir ayna tutun (b). Sağdaki her işaretin solda, 0'dan aynı uzaklıkta bir görüntüsü oluşur. 1'in görüntüsü $-1$, 2'nin görüntüsü $-2$ olur ve böyle devam eder. Sonuç (c), iki yönde de sonu olmadan uzanan bir doğrudur.

::: figure fig:bz-line-build {fig=s10-bz-line-build width=1}
İki taraflı sayı doğrusu. (a) Önceki kitaplardaki, 0'dan sağa uzanan yarı doğru. (b) Her işaret, 0'ın soluna aynı uzaklıkta kopyalanır: 1, $-1$'e; 2, $-2$'ye ve 3, $-3$'e. (c) Doğrunun tamamı, burada $-6$'dan $6$'ya kadar. Renkli bölge negatif tarafı gösterir.
:::

Böylece doğrunun iki tarafı olur. Pozitif sayılar 0'ın sağında, negatif sayılar ise solundadır. 0 sayısı, aynanın durduğu orta noktadır. Bu resim, @fig:bz-opening içindeki termometrenin yan yatırılmış hâlidir; yukarı yön sağ olmuştur.

Doğrunun negatif tarafını dikkatle okuyun. 0'dan sola doğru işaretler $-1$, $-2$, $-3$ diye devam eder. Soldan sağa doğru ise işaretler $\dots, -3, -2, -1, 0, 1, 2, 3, \dots$ biçimindedir. Sağa doğru her adım, pozitif tarafa doğru bir birimlik ilerlemedir.

::: definition def:bz-integer (Tam sayılar) {lean="none: school language for the whole numbers and their negatives on the line; Lean's integers are the type Int"}
$0, 1, 2, 3, \dots$ doğal sayıları ile $-1, -2, -3, \dots$ negatif sayılarına birlikte **tam sayı**lar denir. Sayı doğrusunda bunlar, 0'dan başlayıp sağa ya da sola bir birimlik tam adımlarla ulaştığınız noktalardır.
:::

Pozitif tam sayılar $1, 2, 3, \dots$, negatif tam sayılar da $-1, -2, -3, \dots$ biçimindedir. 0 sayısı da bir tam sayıdır ve ne pozitif ne de negatiftir. @fig:bz-integers, $-8$ ile $8$ arasındaki tam sayıları noktalarla gösterir.

::: figure fig:bz-integers {fig=s10-bz-integers width=1}
$-8$ ile $8$ arasındaki tam sayılar, tam adımlardaki noktalardır. $-2.5$, $\tfrac{1}{2}$ ve $3.75$ üzerindeki halkalar, tam sayı olmayan sayıları gösterir: bu sayılar iki noktanın arasında yer alır.
:::

::: example ex:bz-integers (Tam sayılar ve tam sayı olmayanlar)
$-7$, $0$, $15$ ve $-100$ sayıları tam sayıdır. $-2.5$ sayısı tam sayı değildir: $-3$ ile $-2$'nin tam ortasında yer alır. $\tfrac{1}{2}$ sayısı da $3.75$ sayısı da tam sayı değildir. Negatif işareti bir sayıyı tam sayı yapmaz, tam sayı olmasını da engellemez.
:::

::: example ex:bz-not-integer (Örnek olmayan bir durum)
Leo şöyle diyor: “$-\tfrac{8}{4}$ bir kesir olduğu için tam sayı değildir.” Oysa $\tfrac{8}{4} = 2$ olduğundan $-\tfrac{8}{4} = -2$ olur ve bu bir tam sayıdır. Bir sayının tam sayı olması, doğru üzerinde bulunduğu yere bağlıdır, yazılış biçimine değil.
:::

## Sağa doğru sayma

Sağ tarafta, sağa doğru bir birimlik adım 3'ü 4'e götürür: sayı bir büyür. Sol tarafta ise sağa atılan bir adım $-4$'ü $-3$'e götürür. Sağa gittikçe negatif sayılar 0'a yaklaşır. Kuralı ayna verir.

::: proposition prop:bz-next (Bir adım sağdaki tam sayı)
$n$, 1'den büyük bir doğal sayı olsun. $-n$'nin bir adım sağındaki tam sayı $-(n - 1)$'dir; bu, 0'a uzaklığı bir birim daha az olan negatif sayıdır. $-1$'in bir adım sağındaki tam sayı $0$'dır.
:::

::: proof
$-n$ noktası, $n$'nin ayna görüntüsüdür ve 0'ın $n$ birim solundadır. Sağa atılan bir adım onu 0'a bir birim yaklaştırır, böylece artık 0'ın $n - 1$ birim solundadır. 0'ın $n - 1$ birim solundaki nokta, $n - 1$'in ayna görüntüsüdür, yani $-(n - 1)$'dir. $n = 1$ olduğunda $-1$ noktası 0'dan bir birim uzaktadır ve sağa atılan bir adım doğrudan 0'a ulaşır.
:::

Böylece $-5$'in sağındaki tam sayılar, her biri bir öncekinden bir adım sonra gelmek üzere $-4, -3, -2, -1, 0, 1, 2, \dots$ olur. Aynı resim yalnızca tam sayılar için değil, her sayı için işe yarar. $-2.5$ sayısı 0'ın 2.5 birim solundadır, bu yüzden $-3$ ile $-2$'nin tam ortasında yer alır.

::: example ex:bz-place (Bir sayıyı sayı doğrusuna yerleştirmek)
$-1.5$ ve $-\tfrac{1}{2}$ sayılarını sayı doğrusuna yerleştirin.

Adım 1. İşareti kullanarak tarafı seçin. İki sayı da negatif olduğu için 0'ın solunda yer alır.

Adım 2. 0'dan itibaren tam birimleri sayın. $-1.5$ sayısı 0'dan 1 tam birim ve yarım birim uzaktadır. Bu yüzden $-1$ ile $-2$ arasında yer alır.

Adım 3. Birimin parçasını yerleştirin. $-1$ ile $-2$'nin tam ortası $-1.5$'tir. $-\tfrac{1}{2}$ sayısı 0'dan yarım birim uzaktadır, bu yüzden 0 ile $-1$'in tam ortasındadır. Sonraki kısımdaki @fig:bz-halves iki noktayı da gösterir.
:::

::: pitfall pit:bz-wrong-half (0'dan sayın, soldan değil)
Leo, “2.5, 2'den sonra gelir” diyerek $-2.5$'i $-2$ ile $-1$ arasına koyar. Negatif tarafta, sola gittikçe 0'dan uzaklık artar. $-2.5$ sayısı 0'dan 2.5 birim uzaktadır, bu yüzden $-2$'ye göre 0'dan daha uzaktadır. $-3$ ile $-2$ arasında yer alır. Her zaman 0'dan sayın, sonra işaretin gösterdiği yönde ilerleyin.
:::

::: check chk:bz-the-line-both-ways
1. $-6$ ile $6$ arasında bir sayı doğrusu çizin ve üzerinde $-5$, $-1$, $0$ ve $4$ tam sayılarını işaretleyin.
2. Şu sayılardan hangileri tam sayıdır: $-9$, $4.5$, $-\tfrac{6}{3}$, $0$, $-0.1$?
3. $-10$'un bir adım sağındaki tam sayı hangisidir? Bir adım solundaki tam sayı hangisidir?
4. $-3.7$ hangi iki tam sayının arasındadır?
:::
