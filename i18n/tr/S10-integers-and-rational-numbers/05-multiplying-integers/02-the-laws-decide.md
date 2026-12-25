---
title: Kuralları özellikler belirler
source: content/S10-integers-and-rational-numbers/05-multiplying-integers/02-the-laws-decide.md
source_hash: "930abf39"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: ""
---

$(-4) \times 3$ kaçtır? Tekrarlı toplama olarak bu, “$3$'ün $-4$ kez toplanması” olurdu. Ama bir sayıyı $-4$ kez toplayamazsınız. Tekrarlı toplama, terim sayısının bir doğal sayı olmasını gerektirir. Bu yüzden ilk çarpan negatif olduğunda çarpımın ne olduğunu belirlemenin başka bir yoluna ihtiyacımız var. Bu yolu aritmetiğin özellikleri verir.

## Özellikleri koruyun

Önceki kitaplarda çarpmanın bütün doğal sayılar, kesirler ve ondalık gösterimle verilen sayılar için şu özellikleri vardı:

- değişme özelliği, $a \times b = b \times a$;
- birleşme özelliği, $(a \times b) \times c = a \times (b \times c)$;
- dağılma özelliği, $a \times (b + c) = a \times b + a \times c$;
- etkisiz eleman özelliği, $1 \times a = a$.

Bu özellikler, parantezli hesapların, alt alta çarpmanın ve zihinden hesap yöntemlerinin neden işe yaradığını açıklar. Bunların negatif sayılar için de geçerli olmasını istiyoruz. Bu yüzden bir anlaşma yapıyoruz.

::: remark rem:imu-keep-laws (Anlaşma)
Negatif sayıların çarpımları, değişme, birleşme ve dağılma özellikleri ile etkisiz eleman özelliği bütün sayılar için (pozitif, negatif ve 0) geçerli olacak biçimde seçilir.
:::

Bu bölümün geri kalanı, bu anlaşmanın başka seçenek bırakmadığını gösterir. Her çarpımın, özellikleri koruyan tek bir değeri vardır.

## Negatif bir sayı ile pozitif bir sayının çarpımı

Değişme özelliğine göre $(-4) \times 3 = 3 \times (-4)$. Sağ taraf bir tekrarlı toplamadır ve değeri $-12$'dir. Demek ki $(-4) \times 3 = -12$. Aynı şekilde $(-6) \times 7 = 7 \times (-6) = -42$.

## Sıfır ile herhangi bir sayının çarpımı

$0 \times a = 0$ kuralı doğal sayılar için doğrudur. $a$ negatif olduğunda da doğru mudur? Dağılma özelliği evet diyor.

::: proposition prop:imu-zero (Sıfır ile herhangi bir sayının çarpımı)
Her $a$ sayısı için
$$0 \times a = 0.$$
:::

::: proof
$0 + 0 = 0$ olduğundan dağılma özelliği $0 \times a = (0 + 0) \times a = 0 \times a + 0 \times a$ eşitliğini verir. $0 \times a$ sayısına $p$ deyin. O zaman $p = p + p$ olur. İki tarafa da $-p$ ekleyin. Solda $p + (-p) = 0$ elde edersiniz. Sağda $p + p + (-p) = p$ elde edersiniz. Böylece $0 = p$ olur, bu da $0 \times a = 0$ demektir.
:::

## Eksi bir ile bir sayının çarpımı

Bir sayıyı $-1$ ile çarpmak, o sayının [[opposite-number|ters işaretli sayısını]] verir. Sayı doğrusunda bu işlem, @fig:imu-mirror içindeki gibi, her sayıyı 0 noktasına göre simetriğine götürür.

::: figure fig:imu-mirror {fig=s10-imu-mirror width=1}
$-1$ ile çarpmak ters işaretli sayıyı verir. Doğrunun üstündeki ok, 3'ü $(-1) \times 3 = -3$'e götürür. Doğrunun altındaki ok, $-2$'yi $(-1) \times (-2) = 2$'ye götürür.
:::

::: proposition prop:imu-minus-one (Eksi bir ile bir sayının çarpımı)
Her $a$ sayısı için
$$(-1) \times a = -a.$$
:::

::: proof
$a + (-1) \times a$ toplamına bakın. Etkisiz eleman özelliğine göre $a = 1 \times a$. Dağılma özelliğine göre $1 \times a + (-1) \times a = (1 + (-1)) \times a$. Bu, $0 \times a$'dır ve @prop:imu-zero gereğince 0'dır. Demek ki $(-1) \times a$, $a$ ile toplandığında 0 veren bir sayıdır. Bölüm 3'e göre bunu yapan yalnızca bir sayı vardır ve o sayı $-a$'dır. Sonuç olarak $(-1) \times a = -a$.
:::

Pozitif bir $a$ sayısı için bu, bildiklerimizle uyuşur: $(-1) \times 5 = 5 \times (-1) = -5$. Negatif bir $a$ sayısı için ise yeni bir şey söyler. Örneğin $(-1) \times (-5) = -(-5) = 5$. Sonraki kısım bunu daha yakından inceler.

::: example ex:imu-laws (Kurallarla bulunan çarpımlar)
1. $(-4) \times 3 = 3 \times (-4) = -12$, değişme özelliği gereğince.
2. $(-9) \times 6 = 6 \times (-9) = -54$.
3. $0 \times (-8) = 0$, @prop:imu-zero gereğince.
4. $(-1) \times 7 = -7$ ve $(-1) \times 0.25 = -0.25$, @prop:imu-minus-one gereğince.
5. $(-2.5) \times 4 = 4 \times (-2.5) = -10$.
:::

::: example ex:imu-laws-non (Örnek olmayan bir durum)
Leo $0 \times (-8) = -8$ yazıyor. Negatif çarpanı olan bir çarpımın negatif olması gerektiğini düşünüyor. Ama herhangi bir şeyden sıfır grup alırsanız elinizde hiçbir şey olmaz ve @prop:imu-zero için verilen ispat her sayı için geçerlidir. Bu yüzden $0 \times (-8) = 0$. 0 sayısı ne pozitif ne de negatiftir ve 0 çarpanını içeren bir çarpım 0'dır.
:::

## İlk çarpan negatif olduğunda bir yöntem

::: example ex:imu-method (Negatif bir sayı ile pozitif bir sayının çarpımı)
$(-15) \times 6$ çarpımını bulun ve cevabı dağılma özelliğiyle kontrol edin.

Adım 1. Değişme özelliğini kullanın: $(-15) \times 6 = 6 \times (-15)$.

Adım 2. @prop:imu-whole-times-negative ile verilen kuralı kullanın: $6 \times (-15) = -(6 \times 15) = -90$.

Adım 3. Kontrol edin. Dağılma özelliğine göre $(-15) \times 6 + 15 \times 6 = ((-15) + 15) \times 6 = 0 \times 6 = 0$. Demek ki $(-15) \times 6$, $15 \times 6 = 90$ çarpımının ters işaretli sayısıdır. Bu da Adım 2'deki gibi $-90$'dır.
:::

::: pitfall pit:imu-repeated (Tekrarlı toplama bir doğal sayı gerektirir)
$(-4) \times 3$ ifadesini “$3$'ün $-4$ kez toplanması” diye okumayın. Tekrarlı toplama yalnızca terim sayısı bir doğal sayı olduğunda işe yarar. İlk çarpan negatifse değişme özelliğiyle sırayı değiştirin ya da sonraki kısmın kurallarını kullanın.
:::

::: check chk:imu-the-laws-decide
1. $(-7) \times 8$ ve $(-11) \times 3$ çarpımlarını bulun.
2. $0 \times (-15)$, $(-1) \times 13$ ve $(-1) \times (-13)$ çarpımlarını bulun.
3. @prop:imu-zero için verilen ispatta hangi özelliği, nerede kullandık?
4. $(-3) \times 4 + (-3) \times 6$ ifadesinin değerini dağılma özelliğini kullanarak iki yolla bulun.
:::
