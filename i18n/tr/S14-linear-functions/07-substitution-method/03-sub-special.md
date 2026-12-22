---
title: Çözümsüz ya da sonsuz çoklukta çözüm
source: content/S14-linear-functions/07-substitution-method/03-sub-special.md
source_hash: "4885f4f5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bao, $y = 2x + 3$, $4x - 2y = 1$ denklem sistemini yerine koyma yöntemiyle çözüyor. $4x - 2(2x + 3) = 1$ elde ediyor, sonra $4x - 4x - 6 = 1$, yani $-6 = 1$ buluyor. $x$ harfi kayboldu ve denklem yanlış. Bao bir hata mı yaptı? Hayır. Bölüm 6'da bazı sistemlerin çözümü olmadığını, bazılarının ise sonsuz çoklukta çözümü olduğunu görmüştük. Bu kısımda yerine koymanın bu durumları nasıl gösterdiğini göreceğiz.

## Yerine koymadan sonraki denklem

Yerine koyma her zaman aynı biçimde bir denklemle biter. $y = mx + b$, $px + qy = r$ sisteminde 2. adım $px + q(mx + b) = r$ verir. Açın ve $x$ içeren terimleri toplayın:
$$(p + qm)x = r - qb.$$
Bu, S11, Bölüm 12'deki gibi $ax = b$ biçiminde bir denklemdir ve burada $a = p + qm$ olur. Orada böyle bir denklemin, $a \neq 0$ olduğunda tam olarak bir çözümü vardır. $a = 0$ olduğunda, sağ taraf 0 değilse çözümü yoktur, sağ taraf 0 ise her sayı bir çözümdür. O zaman $0 = 0$ denklemi bir [[identity|özdeşlik]] olur.

::: theorem thm:sub-cases (Yerine koyma neyi gösterir)
$y = mx + b$, $px + qy = r$ sistemini düşünelim.

1. $p + qm \neq 0$ ise sistemin tam olarak bir çözümü vardır. Birinci koordinatı $x = \frac{r - qb}{p + qm}$ olur.
2. $p + qm = 0$ ve $r - qb \neq 0$ ise sistemin çözümü yoktur.
3. $p + qm = 0$ ve $r - qb = 0$ ise her $x$ sayısı için $(x, mx + b)$ ikilileri çözümdür, yani sistemin sonsuz çoklukta çözümü vardır.
:::

::: proof
@thm:sub-works gereği, sistemin çözümleri, $x$'in $px + q(mx + b) = r$ denklemini sağladığı $(x, mx + b)$ ikilileridir. Bu denklem $(p + qm)x = r - qb$ denklemine denktir.

Durum 1. $p + qm \neq 0$ ise $p + qm$'ye bölün. Tam olarak bir $x$ işe yarar, $x = \frac{r - qb}{p + qm}$, ve bu tam olarak bir ikili verir.

Durum 2. $p + qm = 0$ ise sol taraf her $x$ için $0 \times x = 0$ olur. Ayrıca $r - qb \neq 0$ ise denklem $0 = r - qb$ biçimine gelir ve bu yanlıştır. Hiçbir $x$ işe yaramaz, yani çözüm yoktur.

Durum 3. $p + qm = 0$ ve $r - qb = 0$ ise denklem $0 = 0$ biçimine gelir ve bu her $x$ için doğrudur. Böylece her $(x, mx + b)$ ikilisi bir çözümdür ve sonsuz çoklukta çözüm vardır.
:::

Üç durum, Bölüm 6'daki üç durumla örtüşür. $q \neq 0$ ise ikinci doğrunun eğimi $-\frac{p}{q}$'dir ve $p + qm = 0$ bu eğimin $m$'ye eşit olduğunu söyler. Yani doğrular Durum 2'de paraleldir, Durum 3'te aynı doğrudur.

## İki örnek

@fig:sub-cases sonraki örneklerdeki iki sistemi gösteriyor. İkisinde de birinci denklem $y = 2x + 3$'tür.

::: figure fig:sub-cases {fig=s14-sub-cases width=0.85}
Solda: $y = 2x + 3$ ve $4x - 2y = 1$ paralel doğrular verir ve yerine koyma yanlış olan $-6 = 1$ denklemini verir. Sağda: $y = 2x + 3$ ve $4x - 2y = -6$ aynı doğruyu verir ve yerine koyma doğru olan $-6 = -6$ denklemini verir.
:::

::: example ex:sub-none (Çözüm yok)
$y = 2x + 3$, $4x - 2y = 1$ sistemini çözün.

Adım 1. Birinci denklem $y = 2x + 3$ verir.

Adım 2. Yerine koyun: $4x - 2(2x + 3) = 1$.

Adım 3. Açın: $4x - 4x - 6 = 1$, yani $-6 = 1$. Bu her $x$ için yanlıştır.

Demek ki sistemin çözümü yoktur. Burada $p + qm = 4 + (-2) \times 2 = 0$ ve $r - qb = 1 - (-2) \times 3 = 7$ olur, bu da Durum 2'dir. İkinci denklem $y = 2x - \frac{1}{2}$ verir, bu da birincisine paralel bir doğrudur.
:::

::: example ex:sub-many (Sonsuz çoklukta çözüm)
$y = 2x + 3$, $4x - 2y = -6$ sistemini çözün.

Adım 2. Yerine koyun: $4x - 2(2x + 3) = -6$.

Adım 3. Açın: $4x - 4x - 6 = -6$, yani $-6 = -6$. Bu her $x$ için doğrudur.

Demek ki her $(x, 2x + 3)$ ikilisi bir çözümdür: örneğin $(0, 3)$, $(1, 5)$ ve $(-2, -1)$. $(1, 5)$'i kontrol edin: $4 - 10 = -6$. İkinci denklem, birinci denklemin $-2$ ile çarpılıp düzenlenmiş hâlidir, bu yüzden iki denklem aynı doğruyu verir.
:::

Durum 3'te cevabı yazmak için ikilileri bir harfle verin: “bütün $(x, 2x + 3)$ ikilileri”. “Sonsuz çoklukta” sözcükleri hangi ikililer olduğunu söylemez.

::: example ex:sub-zero-answer (Örnek olmayan bir durum: x = 0)
$y = x + 2$, $3x + y = 2$ sistemini çözün. Yerine koyma $3x + (x + 2) = 2$ verir, yani $4x = 0$ ve $x = 0$ olur. Sonra $y = 2$ çıkar. Bu sistemin tek bir çözümü vardır: $(0, 2)$. $4x = 0$ denklemi özel bir durum değildir: $x$'in katsayısı 4'tür, 0 değil. 0 sayısı burada başka herhangi bir sayı gibi bir çözümdür.
:::

::: pitfall pit:sub-zero (0 = 0 eşitliğini x = 0 diye okumak)
Mai, $y = x - 1$, $2x - 2y = 2$ sistemini çözüyor. $2x - 2x + 2 = 2$, yani $2 = 2$, sonra $0 = 0$ buluyor. “$x = 0$, o hâlde çözüm $(0, -1)$” yazıyor. Ama $0 = 0$ denklemi $x$'in 0 olduğunu söylemez. Her $x$'in işe yaradığını söyler. Sistemin sonsuz çoklukta çözümü vardır: bütün $(x, x - 1)$ ikilileri. $(0, -1)$ bunlardan yalnızca biridir. $x = 0$ diyen $4x = 0$ denklemini, $x$ hakkında hiçbir şey söylemeyen $0 \times x = 0$ denklemiyle karşılaştırın.
:::

::: check chk:sub-special
1. $y = 3x - 1$, $6x - 2y = 2$ sistemini çözün.
2. $y = -x + 4$, $2x + 2y = 5$ sistemini çözün.
3. $y = 5x$, $2x + y = 0$ sistemini çözün.
4. $y = x + 3$, $x - y = r$ sisteminin sonsuz çoklukta çözümü olması için $r$ hangi sayı olmalıdır? $r$'nin diğer değerleri için ne olur?
:::
