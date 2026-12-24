---
title: Hesap makineleri ve işlem sırası
source: content/S4-big-numbers/07-which-comes-first/05-ord-calculators.md
source_hash: "e49919c6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Her hesap makinesi işlem önceliğine uymaz. Bu kısımda bir hesap makinesini sınamayı öğrenecek ve bir oyun oynayacaksınız.

## İki hesap makinesi

Canan ile Kim'in birer hesap makinesi var. İkisi de aynı tuşlara basıyor: 5, $+$, 3, $\times$, 4 ve $=$. Canan'ın hesap makinesi 32 gösteriyor. Kim'in hesap makinesi 17 gösteriyor.

Canan'ın hesap makinesi basit bir hesap makinesidir. Her işareti, bir sonraki işaretin tuşuna basınca hemen hesaplar. Canan $\times$ tuşuna bastığında $5 + 3 = 8$ bulur. $=$ tuşuna bastığında $8 \times 4 = 32$ bulur. Yani her zaman soldan sağa hesaplar, tıpkı Canan'ın bölümün başında yaptığı gibi.

Kim'in hesap makinesi bekler. $5 +$ kısmını belleğinde tutar, önce $3 \times 4 = 12$ işlemini yapar, sonra 5'i ekler. Yani işlem önceliğine uyar. Telefonlardaki ve bilgisayarlardaki birçok hesap makinesi işlem önceliğine uyar. Bazı küçük hesap makineleri uymaz.

::: example ex:ord-test (Hesap makinenizi sınayın)
Bir hesap makinesinin işlem önceliğine uyup uymadığını nasıl anlarsınız?

*Cevap.* 2, $+$, 3, $\times$, 4 ve $=$ tuşlarına basın. İşlem önceliği $2 + 12 = 14$ verir. Soldan sağa hesaplayan bir hesap makinesi $5 \times 4 = 20$ bulur. Yani 14 gösteriyorsa işlem önceliğine uyar. 20 gösteriyorsa soldan sağa hesaplar.
:::

## Basit bir hesap makinesini iyi kullanın

$5 + 3 \times 4$ için basit bir hesap makinesini yine de kullanabilirsiniz. Tuşlara ifadenin sırasına göre değil, adımların sırasına göre basın. Önce çarpımı yapın: 3, $\times$, 4, $+$, 5 ve $=$ tuşlarına basın. Hesap makinesi $12 + 5 = 17$ bulur. Bu işe yarar, çünkü 5'i çarpımdan önce de sonra da ekleyebilirsiniz. İki sıra da aynı toplamı verir.

$50 - 3 \times 8$ için önce $3 \times 8 = 24$ işlemini yapın ve sonucu not edin. Sonra 50, $-$, 24 ve $=$ tuşlarına basın.

::: pitfall pit:ord-trust (Ekranı kontrol edin)
Eren basit bir hesap makinesine $7 + 6 \times 5$ yazıyor ve 65 buluyor. Cevap olarak 65 yazıyor. Oysa değer $7 + 30 = 37$'dir. Hesap makinesi yalnızca sizin bastığınız tuşları yapar, fazlasını değil. Kullanmadan önce cevabı tahmin edin: $6 \times 5$, 30 eder ve 7 fazlası 40'tan azdır. O zaman 65 çok büyüktür ve bir şeylerin ters gittiğini anlarsınız.
:::

## Oyun: Üç zar

Oyuncular: 2. Üç zar, her oyuncu için bir kalem ve kâğıt, bir de oyun tahtası gerekir. Tahtada 1'den 30'a kadar sayılar 5 satır hâlinde yazılıdır, her satırda 6 sayı. Her oyuncunun tek renk pulları vardır. @fig:s4-ord-game tahtayı oyunun ortasında gösteriyor.

::: figure fig:s4-ord-game {fig=s4-ord-game width=1}
Üç zar oyunu. (a) Zarlar 2, 3 ve 5 gösteriyor. (b) Tahta. Boyalı daireler bir oyuncunun sayılarıdır, kalın halkalar öbür oyuncunun sayılarıdır. Boyalı kareler, 2, 3 ve 5 ile elde edilebilen sayılardır.
:::

1. Sıranız geldiğinde üç zarı atın.
2. Üç sayıyla bir ifade yazın. Her sayıyı bir kez kullanın. İki sayının arasına $+$, $-$ ya da $\times$ işareti koyun. Aynı işareti iki kez kullanabilirsiniz, parantez de kullanabilirsiniz.
3. İfadenin değerini bulun. Değer tahtada varsa ve boşsa pulunuzu üzerine koyun.
4. Arkadaşınız değerinizi işlem önceliğiyle kontrol eder. Yanlışsa pulunuzu geri alın.
5. 4 pulunu bir çizgi üzerinde, yatay, düşey ya da çapraz olarak ilk sıralayan oyuncu kazanır.

Örneğin @fig:s4-ord-game içindeki zarlar 2, 3 ve 5 gösteriyor. $(2 + 3) \times 5 = 25$, $2 + 3 \times 5 = 17$, $2 \times 3 + 5 = 11$, $2 \times (3 + 5) = 16$, $3 \times 5 - 2 = 13$ ya da $2 \times 5 - 3 = 7$ elde edebilirsiniz. Size en çok yardım eden sayıyı ya da arkadaşınızın çizgisini engelleyen sayıyı seçin.

::: check chk:ord-calculators
1. Basit bir hesap makinesinde 4, $+$, 6, $\times$, 2 ve $=$ tuşlarına basılıyor. Ekranda ne görünür? $4 + 6 \times 2$ ifadesinin değeri nedir?
2. $9 + 4 \times 7$ ifadesinin değerini bulmak için basit bir hesap makinesinin tuşlarına hangi sırayla basabilirsiniz?
3. Zarlar 1, 4 ve 6 gösteriyor. Değeri 25 olan bir ifade ve değeri 10 olan bir ifade yazın.
:::
