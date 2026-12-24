---
title: Ondalık gösterimleri çıkarmak
source: content/S6-decimals-and-percent/04-adding-subtracting-decimals/04-dadd-subtracting.md
source_hash: "b785da76"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Ondalık gösterimleri çıkarmak için toplamadakiyle aynı planı kullanırız. Ondalık noktaları alt alta getirin, boş basamakları sıfırlarla doldurun ve her sütunu sağdan başlayarak çıkarın. Bir sütunda yeterli sayı yoksa, S2, Bölüm 5'te yaptığınız gibi bir sonraki basamaktan bir parçayı bozarız.

## Bir bütünden çıkarmak

Canan'ın 1 m kurdelesi var. Bir fiyonk için 0.37 m kesiyor. Geriye ne kadar kalır? @fig:dadd-one-minus içindeki resme bakın. Bütün kare 1 m'dir. İlk 37 hücre taralıdır: bu, Canan'ın kestiği parçadır.

::: figure fig:dadd-one-minus {fig=s6-dadd-one-minus width=0.4}
Bir yüzlük kare. İlk 37 hücre, yani 3 sütun ve 7 hücre taralıdır. Öbür 63 hücre boyalıdır.
:::

Boyalı hücreler geriye kalır. 6 tam sütun ve 3 hücre var, yani 63 hücre kalır: $1 - 0.37 = 0.63$ m.

Bunu 100'e tamamlayan çiftlerle de bulabilirsiniz. 37 ile 63'ün toplamı 100'dür, yani 37 tane yüzde bir ile 63 tane yüzde bir, 1 bütün eder. Bir ondalık gösterimi 1'den çıkarmak için, onunla birlikte 100 eden yüzde bir sayısını bulun.

## Bir birliği ya da bir onda biri bozmak

$5.2 - 1.75$ işlemini yapın. 5.2 sayısında yüzde bir yoktur, bu yüzden onu 5.20 diye yazın. O zaman noktalar @fig:dadd-sub-columns içindeki gibi alt alta gelir.

::: figure fig:dadd-sub-columns {fig=s6-dadd-sub-columns width=0.45}
Alt alta $5.20 - 1.75$. 5.20 içindeki 0 vurgu renginde gösterilmiştir. 2 tane onda bir üstü çizilir ve 11 olur, 0 tane yüzde bir 10 olur, 5 birlik de 4 olur. Fark 3.45'tir.
:::

- *Yüzde birler.* $0 - 5$ yapılamaz. 2 tane onda birden 1'ini 10 tane yüzde bire bozun. Şimdi 1 tane onda bir ve 10 tane yüzde bir var. $10 - 5 = 5$.
- *Onda birler.* $1 - 7$ yapılamaz. 5 birlikten 1'ini 10 tane onda bire bozun. Şimdi 4 birlik ve $1 + 10 = 11$ tane onda bir var. $11 - 7 = 4$.
- *Birler.* $4 - 1 = 3$.

Demek ki $5.2 - 1.75 = 3.45$. Bir toplamayla kontrol edin: $3.45 + 1.75 = 5.20$. Kontroldeki eldeler, çıkarmadaki bozmaların tersini yapar.

::: example ex:dadd-zeros-across (Üstteki sayıda sıfırlar)
$4 - 2.36$ işlemini yapın. 4'ü 4.00 diye yazın. Bozulacak onda bir ve yüzde bir yok, bu yüzden önce 4 birlikten 1'ini 10 tane onda bire bozun. Sonra bu 10 tane onda birden 1'ini 10 tane yüzde bire bozun. Şimdi 3 birlik, 9 tane onda bir ve 10 tane yüzde bir var. Yüzde birler: $10 - 6 = 4$. Onda birler: $9 - 3 = 6$. Birler: $3 - 2 = 1$. Demek ki $4 - 2.36 = 1.64$.
:::

::: pitfall pit:dadd-empty-place (Boş basamak yok sayılmaz)
$5.2 - 1.75$ işleminde bazı okurlar cevabın yüzde birler basamağına 5 yazar. 5'in üstünde boş bir basamak görürler ve sanki boş basamak yokmuş gibi 5'i aşağı indirirler. 3.55 bulurlar. Oysa boş basamak 0 tane yüzde bir demektir ve 0 tane yüzde birden bozmadan 5 tane yüzde bir çıkaramayız. Önce 0'ı yazın. O zaman bir onda biri bozmanız gerektiğini görürsünüz.
:::

## Sayı doğrusunda ileriye doğru saymak

Çıkarmanın ikinci bir yolu daha var ve bu yol zihinden çoğu zaman daha kolaydır. Fark, sayı doğrusunda iki sayı arasındaki uzaklıktır. Yani $5.2 - 1.75$, 1.75'ten 5.2'ye olan uzaklıktır. @fig:dadd-count-up içindeki gibi 1.75'ten kolay sıçramalarla ileriye doğru sayarız.

::: figure fig:dadd-count-up {fig=s6-dadd-count-up width=0.95}
1'den 6'ya bir sayı doğrusu. Sıçramalar 1.75'ten 2'ye, 2'den 5'e ve 5'ten 5.2'ye gider. Bunlar +0.25, +3 ve +0.2 ile gösterilmiştir.
:::

- 1.75'ten bir sonraki doğal sayıya, yani 2'ye sıçrama 0.25'tir.
- 2'den 5'e sıçrama 3'tür.
- 5'ten 5.2'ye sıçrama 0.2'dir.

Sıçramalar $0.25 + 3 + 0.2 = 3.45$ eder. Bu, alt alta çıkarmayla bulunan cevabın aynısıdır. Para üstü veren bir esnaf çoğu zaman bu yolla ileriye doğru sayar.

::: proposition prop:dadd-check-sub (Bir çıkarmayı toplamayla kontrol edin)
$a$, $b$ ve $d$ ondalık gösterimleri için $a - b = d$ ise $d + b = a$ olur.
:::

::: proof (Neden işe yarar)
Sayı doğrusunda $a - b = d$ ifadesi, $b$'den $a$'ya olan uzaklığın $d$ olduğunu söyler. Yani $b$'den $d$ kadar bir sıçrama, @fig:dadd-count-up içindeki gibi $a$'da biter. Bu da $b + d = a$ demektir ve $b + d$, $d + b$ ile aynıdır.
:::

::: example ex:dadd-heights (Ne kadar daha uzun?)
Kim 1.42 m boyunda. Erkek kardeşi 1.8 m boyunda. Kardeşi ne kadar daha uzun? 1.42'den ileriye doğru sayın. 0.08'lik sıçrama 1.5'e, 0.3'lük sıçrama 1.8'e götürür. Sıçramalar 0.38 eder, yani kardeşi 0.38 m daha uzundur. Kontrol: $1.42 + 0.38 = 1.80$.
:::

::: check chk:dadd-subtracting
1. $1 - 0.45$ ve $1 - 0.08$ işlemlerini yapın.
2. $6.3 - 2.58$ işlemini alt alta yapın. Cevabınızı bir toplamayla kontrol edin.
3. $3.1 - 2.85$ işlemini sayı doğrusunda ileriye doğru sayarak bulun.
:::
