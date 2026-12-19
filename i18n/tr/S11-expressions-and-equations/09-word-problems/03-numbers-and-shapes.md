---
title: Sayılar ve şekiller
source: content/S11-expressions-and-equations/09-word-problems/03-numbers-and-shapes.md
source_hash: "8ee9a5fa"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: "Bora Gonul"
---

Bazı problemler bir örüntü izleyen sayılarla ya da bir şeklin kenarları ve açılarıyla ilgilidir. Sayılar ya da şekil hakkında bildiğiniz bilgiler denklemi verir.

## Ardışık sayılar

Üç [[consecutive-integers|ardışık]] doğal sayının toplamı 72'dir. Bu sayılar hangileridir? @fig:wor-consecutive bunları sayı doğrusunda gösteriyor.

::: figure fig:wor-consecutive {fig=s11-wor-consecutive width=0.75}
Ardışık üç sayı, sayı doğrusunda birbirine komşu üç sayıdır: $n$, $n + 1$ ve $n + 2$. Toplam 72 için bu sayılar 23, 24 ve 25'tir.
:::

::: example ex:wor-consecutive (Üç ardışık sayı)
Adım 1. Üç sayının en küçüğüne $n$ deyin. O zaman diğer ikisi $n + 1$ ve $n + 2$ olur.

Adım 2. Toplamları 72 olduğundan $n + (n + 1) + (n + 2) = 72$, yani $3n + 3 = 72$ olur.

Adım 3. 3 çıkarın: $3n = 69$. 3'e bölün: $n = 23$.

Adım 4. Sayılar 23, 24 ve 25'tir. Kontrol: $23 + 24 + 25 = 72$.
:::

Hangi sayıya ad vereceğinizi siz seçersiniz. Orta sayı $m$ ise üç sayı $m - 1$, $m$ ve $m + 1$ olur. Toplamları $3m = 72$ olduğundan $m = 24$ bulunur. Bu model daha kısadır ve aynı üç sayıyı verir.

$n + n + n = 72$ denklemi bu hikâyenin modeli değildir. Bu denklem üç sayının da aynı olduğunu söyler. $n = 24$ çözümü $24 + 24 + 24$ toplamını verir ve bu sayılar ardışık değildir.

## Çevreler

Bir dikdörtgenin uzunluğu genişliğinden 4 cm fazladır ve çevresi 40 cm'dir. Genişliği ve uzunluğu kaç santimetredir? @fig:wor-rectangle dikdörtgeni ölçekli olarak gösteriyor.

::: figure fig:wor-rectangle {fig=s11-wor-rectangle width=0.5}
Genişliği $w = 8$ cm ve uzunluğu $w + 4 = 12$ cm olan dikdörtgen. Dört kenarının toplamı çevreyi, yani 40 cm'yi verir.
:::

::: example ex:wor-rectangle (Çevresi verilen bir dikdörtgen)
Adım 1. Santimetre cinsinden genişliğe $w$ deyin. O zaman uzunluk $w + 4$ santimetredir.

Adım 2. Çevre iki genişlik ve iki uzunluğun toplamıdır, bu yüzden $2w + 2(w + 4) = 40$ olur.

Adım 3. Açın ve benzer terimleri toplayın: $4w + 8 = 40$. 8 çıkarın: $4w = 32$. 4'e bölün: $w = 8$.

Adım 4. Dikdörtgenin genişliği 8 cm, uzunluğu 12 cm'dir. Kontrol: $8 + 12 + 8 + 12 = 40$.
:::

## Açılar

Bir üçgenin iç açılarının toplamı 180 derecedir. Bir üçgende ikinci açı birincinin iki katı, üçüncü açı ise birinciden 20 derece fazladır. @fig:wor-triangle, bulduğumuz açılarla üçgeni gösteriyor.

::: figure fig:wor-triangle {fig=s11-wor-triangle width=0.6}
Açıları $x$, $2x$ ve $x + 20$ derece olan, $x = 40$ alınarak çizilmiş bir üçgen. Üç açı 40, 80 ve 60 derecedir.
:::

::: example ex:wor-triangle (Üç açı)
Adım 1. Derece cinsinden birinci açıya $x$ deyin. Diğer iki açı $2x$ ve $x + 20$ derecedir.

Adım 2. Açıların toplamı 180 derece olduğundan $x + 2x + (x + 20) = 180$, yani $4x + 20 = 180$ olur.

Adım 3. 20 çıkarın: $4x = 160$. 4'e bölün: $x = 40$.

Adım 4. Açılar 40, 80 ve 60 derecedir. Kontrol: $40 + 80 + 60 = 180$.
:::

::: pitfall pit:wor-impossible (Bir model, hikâyenin olanaksız olduğunu gösterebilir)
Bir dikdörtgenin uzunluğu genişliğinden 12 cm fazladır ve çevresi 20 cm'dir. $2w + 2(w + 12) = 20$ modeli $4w + 24 = 20$ ve $w = -1$ verir. Genişlik $-1$ cm olamaz, bu yüzden bu hikâyeye uyan bir dikdörtgen yoktur. Aynı şekilde, ardışık üç doğal sayının toplamı 70 olamaz: $3n + 3 = 70$ modeli $n = \frac{67}{3}$ verir ve bu bir doğal sayı değildir. “Hikâyenin cevabı yoktur” deyin ve nedenini açıklayın.
:::

::: check chk:wor-shapes
1. Ardışık iki sayının toplamı 91'dir. Bu sayıları bulun.
2. Bir karenin çevresi 52 cm'dir. Her kenarı kaç santimetredir?
3. Bir üçgenin iki açısı eşit, üçüncü açısı 30 derecedir. Eşit olan iki açıyı bulun.
4. Ardışık üç doğal sayının toplamı 100 olabilir mi? Nedenini açıklayın.
:::
