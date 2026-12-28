---
title: "Toplamlar için kurallar"
source: content/S20-sequences-and-series/06-sigma-notation/03-sig-rules.md
source_hash: "32abade8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Uzun bir toplam çoğu zaman bildiğimiz daha basit toplamlardan oluşur. Bu kısmın kuralları bir toplamı parçalara ayırır. Her kural, S1 ile S10 arasındaki toplama ya da çarpma özelliklerinden biridir ve aynı anda birçok kez kullanılır.

## Sabitler ve çarpanlar

::: proposition prop:sig-constant (Sabit terim)
Her $c$ sayısı ve her $n \ge 1$ doğal sayısı için şu eşitlik geçerlidir:
$$ \sum_{k=1}^{n} c = nc. $$
:::

::: proof
@prop:sig-count gereğince toplamda $n$ terim vardır ve her terim $c$'dir. Hepsi $c$'ye eşit olan $n$ terimin toplamı $n \cdot c$'dir.
:::

::: proposition prop:sig-factor (Ortak çarpan)
Her $c$ sayısı için şu eşitlik geçerlidir:
$$ \sum_{k=m}^{n} c\,a_k = c \sum_{k=m}^{n} a_k. $$
:::

::: proof
Sol taraf $c a_m + c a_{m+1} + \dots + c a_n$'dir. Dağılma özelliğiyle bu, sağ taraf olan $c(a_m + a_{m+1} + \dots + a_n)$ olur.
:::

Demek ki indise bağlı olmayan bir çarpan toplamın dışına çıkabilir. Örneğin $\sum_{k=1}^{10} 5k = 5 \sum_{k=1}^{10} k = 5 \cdot 55 = 275$. İndisi içeren bir çarpan dışarı çıkamaz: $\sum_{k=1}^{3} k \cdot k$, $1 + 4 + 9 = 14$ eder ama $3 \sum_{k=1}^{3} k = 18$'dir.

## İki toplamın toplamı

::: proposition prop:sig-add (İki toplamın toplamı)
$$ \sum_{k=m}^{n} \left(a_k + b_k\right) = \sum_{k=m}^{n} a_k + \sum_{k=m}^{n} b_k. $$
İki tarafta da $+$ yerine $-$ konduğunda aynı eşitlik geçerlidir.
:::

::: proof
Sol taraf $(a_m + b_m) + (a_{m+1} + b_{m+1}) + \dots + (a_n + b_n)$'dir. Toplama, sıraya ve parantezlere bağlı değildir. Bu yüzden önce bütün $a_k$'leri, sonra bütün $b_k$'leri toplayıp iki sonucu toplayabiliriz. $-$ için $a_k - b_k = a_k + (-1)b_k$ eşitliğini ve @prop:sig-factor önermesini kullanın.
:::

@fig:sig-add kuralı çubuklarla gösteriyor. Her sütunda koyu bir $a_k$ parçası ve onun üstünde açık renkli bir $b_k$ parçası var. Bütün alanı sütun sütun sayabiliriz ya da önce bütün koyu parçaları, sonra bütün açık parçaları sayabiliriz.

::: figure fig:sig-add {fig=s20-sig-add width=0.65}
Beş sütun. $k$. sütunda koyu bir $a_k = k$ parçası ve üstünde açık renkli bir $b_k = 2$ parçası var. Toplam alan $\sum_{k=1}^{5} (k + 2) = 25$'tir. Koyu parçalar $\sum_{k=1}^{5} k = 15$, açık parçalar $\sum_{k=1}^{5} 2 = 10$ verir.
:::

Bu üç kural birlikte toplamın doğrusal olduğunu söyler: $c$ ve $d$ sayıları için şu eşitlik geçerlidir:
$$ \sum_{k=m}^{n} \left(c\,a_k + d\,b_k\right) = c\sum_{k=m}^{n} a_k + d\sum_{k=m}^{n} b_k. $$

::: example ex:sig-linear (Kuralları kullanın)
$\sum_{k=1}^{20} (3k + 2)$ toplamını hesaplayın. Kurallara göre şu eşitlik geçerlidir:
$$ \sum_{k=1}^{20} (3k + 2) = 3 \sum_{k=1}^{20} k + \sum_{k=1}^{20} 2 = 3 \cdot \frac{20 \cdot 21}{2} + 20 \cdot 2 = 630 + 40 = 670. $$
@thm:gau-sum ile kontrol edin: terimler 5'ten 62'ye gider, bu yüzden toplam $\frac{20(5 + 62)}{2} = 670$'tir.
:::

## Aralığı bölün

::: proposition prop:sig-split (Aralığı bölün)
$m \le p < n$ olan doğal sayılar için şu eşitlik geçerlidir:
$$ \sum_{k=m}^{n} a_k = \sum_{k=m}^{p} a_k + \sum_{k=p+1}^{n} a_k. $$
:::

::: proof
Sol taraf $a_m + \dots + a_p + a_{p+1} + \dots + a_n$'dir. $a_p$'ye kadar olan terimleri bir parantez içine, $a_{p+1}$'den başlayan terimleri başka bir parantez içine alın. İlk parantez sağdaki ilk toplam, ikinci parantez sağdaki ikinci toplamdır.
:::

Kural en çok tersine kullanıldığında işe yarar. 1'den başlamayan bir toplam, 1'den başlayan iki toplamın farkıdır:
$$ \sum_{k=p+1}^{n} a_k = \sum_{k=1}^{n} a_k - \sum_{k=1}^{p} a_k. $$
İkinci toplamın, başlangıçtaki $p + 1$'den bir önce, yani $p$'de bittiğine dikkat edin. @fig:sig-split bunu $\sum_{k=5}^{12} k$ için gösteriyor.

::: figure fig:sig-split {fig=s20-sig-split width=0.65}
Basamakları $1, 2, \dots, 12$ olan bir merdiven. Açık renkli 1'den 4'e kadar olan basamaklar $\sum_{k=1}^{4} k = 10$ eder, koyu renkli 5'ten 12'ye kadar olan basamaklar $\sum_{k=5}^{12} k$ eder. Bütün merdiven $\sum_{k=1}^{12} k = 78$'dir, bu yüzden koyu kısım $78 - 10 = 68$'dir.
:::

::: example ex:sig-middle-range (10'dan 50'ye)
$$ \sum_{k=10}^{50} k = \sum_{k=1}^{50} k - \sum_{k=1}^{9} k = \frac{50 \cdot 51}{2} - \frac{9 \cdot 10}{2} = 1275 - 45 = 1230. $$
Yanlış bir cevap $1275 - 55 = 1220$'dir, çünkü bu 10 terimini de çıkarır. $50 - 10 + 1 = 41$ terim vardır ve bunların aritmetik ortalaması $\frac{10 + 50}{2} = 30$'dur, bu yüzden toplam $41 \cdot 30 = 1230$'dur.
:::

## Kuralların söylemedikleri

Kurallar toplamlar ve sabit çarpanlar hakkındadır. Terimlerin çarpımı, bir toplamın karesi ya da bir bölüm için kural yoktur.

::: pitfall pit:sig-product (Çarpımların toplamı toplamların çarpımı değildir)
Sara $\sum_{k=1}^{3} k^2 = \left(\sum_{k=1}^{3} k\right)^2$ yazıyor. Sol taraf $1 + 4 + 9 = 14$'tür ama sağ taraf $6^2 = 36$'dır. Aynı şekilde $\sum a_k b_k$, $\left(\sum a_k\right)\left(\sum b_k\right)$ değildir ve $\sum \frac{1}{a_k}$, $\frac{1}{\sum a_k}$ değildir. Bir kuralın yanlış olduğunu göstermek için bir [[counterexample|karşı örnek]] yeter.
:::

@fig:sig-product nedenini gösteriyor. $(a_1 + a_2 + a_3)(b_1 + b_2 + b_3)$ çarpımını açın. Her $a_i$ her $b_j$ ile buluşur, bu yüzden çarpımda $3 \times 3$'lük bir tablonun her hücresi için bir tane olmak üzere 9 terim vardır. $a_1 b_1 + a_2 b_2 + a_3 b_3$ toplamında ise köşegendeki yalnızca 3 hücre vardır. Diğer 6 hücre eksiktir.

::: figure fig:sig-product {fig=s20-sig-product width=0.6}
$(a_1 + a_2 + a_3)(b_1 + b_2 + b_3)$ çarpımı, 9 hücreli bir tablo olarak. $i$. satır ve $j$. sütundaki hücre $a_i b_j$'dir. Köşegendeki koyu hücreler $\sum_{k=1}^{3} a_k b_k$ toplamını oluşturur ve 9 hücrenin yalnızca 3'üdür.
:::

::: check chk:sig-rules
1. Kuralları kullanarak $\sum_{k=1}^{30} (2k - 1)$ toplamını hesaplayın.
2. $\sum_{k=21}^{40} k$ toplamını hesaplayın.
3. $\sum_{k=1}^{10} a_k = 12$ ve $\sum_{k=1}^{10} b_k = 5$ olduğunu biliyorsunuz. $\sum_{k=1}^{10} (4a_k - b_k + 1)$ toplamını bulun.
4. $\sum_{k=1}^{4} (k + 1)^2$ toplamı, $\sum_{k=1}^{4} k^2 + \sum_{k=1}^{4} 1$ toplamına eşit midir? İki tarafı da hesaplayın.
:::
