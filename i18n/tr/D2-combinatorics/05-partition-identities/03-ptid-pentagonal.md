---
title: Beşgen sayı teoremi
source: content/D2-combinatorics/05-partition-identities/03-ptid-pentagonal.md
source_hash: "c060e340"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$(q; q)_\infty = (1 - q)(1 - q^2)(1 - q^3) \cdots$ çarpımı, $p(n)$ sayısının üreteç fonksiyonunun tersidir. Euler ilk çarpanları açtı ve şunu buldu:
$$ (q; q)_\infty = 1 - q - q^2 + q^5 + q^7 - q^{12} - q^{15} + q^{22} + q^{26} - \dots . $$
Katsayıların çoğu 0'dır, geri kalanları $\pm 1$'dir ve işaretler çiftler hâlinde gelir. Bu kısım üslere ad verir, örüntüyü F. Franklin'in bir involüsyonuyla ispatlar ve böylece @exr:gf-pentagonal alıştırmasını tamamlar.

## Beşgen sayılar

::: definition def:ptid-pentagonal-number (Beşgen sayı)
$k \ge 1$ bir tam sayı olmak üzere, $k$ indisli **beşgen sayı** (pentagonal number) $k(3k - 1)/2$ sayısıdır. Her $k$ tam sayısı için $k(3k - 1)/2$ sayıları genelleştirilmiş beşgen sayılardır.
:::

::: lean def:ptid-pentagonal-number
:::

Beşgen sayılar $1, 5, 12, 22, 35, \dots$ sayılarıdır. @fig:ptid-pentagonal-numbers içindeki iç içe beşgenlerdeki noktaları sayarlar. $k$ indisli beşgenin her kenarında $k$ nokta vardır ve kendinden önceki beşgene $3k - 2$ yeni nokta ekler, bu yüzden toplam $1 + 4 + 7 + \dots + (3k - 2) = k(3k - 1)/2$ olur. $j \ge 1$ için $k = -j$ alındığında formül $j(3j + 1)/2$ verir, bu yüzden genelleştirilmiş beşgen sayılar
$$ 0, 1, 2, 5, 7, 12, 15, 22, 26, 35, 40, \dots , $$
sayılarıdır; bunlar $k = 0, 1, -1, 2, -2, 3, -3, \dots$ için alınan değerlerdir. Birbirinden farklı iki $k$ ve $j$ tam sayısı hiçbir zaman aynı değeri vermez: $k(3k - 1) = j(3j - 1)$ eşitliği $(k - j)(3k + 3j - 1) = 0$ demektir ve $3k + 3j - 1 \ne 0$'dır.

::: figure fig:ptid-pentagonal-numbers {fig=d2-ptid-pentagonal-numbers width=0.7}
$1, 5, 12, 22$ beşgen sayıları, iç içe nokta beşgenleri olarak. Bütün beşgenler bir köşeyi ve bu köşedeki iki kenarı paylaşır. $k$ indisli beşgenin her kenarında $k$ nokta vardır ve yeni noktaları renklidir. Katmanlar $1, 4, 7$ ve $10$ nokta ekler.
:::

::: theorem thm:ptid-pentagonal (Euler'in beşgen sayı teoremi)
$q$ değişkenli formal kuvvet serileri olarak,
$$ \prod_{j \ge 1} (1 - q^j) = \sum_{k = -\infty}^{\infty} (-1)^k q^{k(3k-1)/2} = 1 + \sum_{k \ge 1} (-1)^k \bigl( q^{k(3k-1)/2} + q^{k(3k+1)/2} \bigr) . $$ {#eq:ptid-pentagonal}
:::

::: lean thm:ptid-pentagonal
:::

Bu, **beşgen sayı teoremi**dir (pentagonal number theorem). $(q; q)_\infty$ içinde $q^n$'nin katsayısı, bir $k$ tam sayısı için $n = k(3k - 1)/2$ ise $(-1)^k$, diğer $n$ değerleri için 0'dır. Genelleştirilmiş beşgen sayılar birbirinden farklı olduğundan yalnızca tek bir $k$ ortaya çıkabilir. @eq:ptid-pentagonal eşitliğinin sağ tarafında, $q^n$'nin katsayısını yalnızca $|k| \le n$ olan terimler etkiler, bu yüzden toplam bir formal kuvvet serisidir.

## Çarpımın işaretli bir toplam olarak yazılması

Çarpımı açın. $(1 - q)(1 - q^2) \cdots$ çarpımının bir terimi, sonlu sayıda çarpandan $-q^j$ alır, diğerlerinden 1 alır. Seçilen üsler, parçaları birbirinden farklı olan bir $\lambda$ bölüntüsü oluşturur ve terim $(-1)^{\ell(\lambda)} q^{|\lambda|}$ olur; burada $\ell(\lambda)$ parça sayısıdır. Böylece
$$ (q; q)_\infty = \sum_{\lambda \text{ parçaları farklı}} (-1)^{\ell(\lambda)} q^{|\lambda|} . $$ {#eq:ptid-signed-distinct}
$q^n$'nin katsayısı, $n$'nin parçaları birbirinden farklı olan bölüntülerinden oluşan $D_n$ kümesi üzerinde, $(-1)^{\ell(\lambda)}$ işaretiyle alınan işaretli bir toplamdır. Bu katsayı, $n$'nin parçaları birbirinden farklı ve parça sayısı çift olan bölüntülerinin sayısından, parçaları birbirinden farklı ve parça sayısı tek olan bölüntülerinin sayısının çıkarılmasıyla elde edilir. @thm:invol-signed-sum gereğince böyle bir toplamı bir işaret değiştiren involüsyonla (@def:invol-sign-reversing) hesaplayabiliriz: toplam, sabit noktaların işaretli sayısına eşittir.

$n = 7$ için $D_7$ kümesinin beş elemanı vardır: $7$, $6 + 1$, $5 + 2$, $4 + 2 + 1$ ve $4 + 3$. İlk dördü, parça sayıları birbirinden bir farklı olan çiftler oluşturur. Sonuncusu $+1$ işaretiyle geride kalır ve gerçekten de $7$, $k = -2$ için genelleştirilmiş bir beşgen sayıdır. Franklin'in dönüşümü bu çiftleri her $n$ için oluşturur.

## Franklin involüsyonu

$\lambda = (\lambda_1 > \lambda_2 > \dots > \lambda_r)$ parçaları birbirinden farklı olan bir bölüntü ve $r \ge 1$ olsun. Tabanı, en küçük parça olan $s = \lambda_r$ sayısıdır; bu, Ferrers diyagramının en alt satırıdır. Eğimi ise üstten başlayan ardışık parçaların en uzun öbeğidir: $t$, $i \le t$ için $\lambda_i = \lambda_1 - i + 1$ olan en büyük sayıdır. Eğim, @fig:ptid-franklin içindeki gibi, ilk $t$ satırın son hücrelerinden geçen köşegen çizgidir. Bunlardan birini ötekinin yerine taşıyan $\varphi$ dönüşümüne **Franklin involüsyonu** (Franklin's involution) denir.

- A hamlesi, $s \le t$ olduğunda: tabanı çıkarın ve en büyük $s$ parçanın her birine bir hücre ekleyin.
- B hamlesi, $s > t$ olduğunda: en büyük $t$ parçanın her birinin son hücresini çıkarın ve yeni bir en küçük parça olarak $t$ ekleyin.

Hamleler iki durumda başarısız olur. $t = r$ ve $s = r$ ise A hamlesi tabandan başka $s$ satır gerektirirdi, oysa yalnızca $r - 1$ satır vardır. $t = r$ ve $s = r + 1$ ise B hamlesi, eski tabanın bir eksiğine, yani yine $r$'ye eşit olan yeni bir en küçük $t$ parçası oluştururdu ve iki parça eşit olurdu. Her iki durumda da $\varphi(\lambda) = \lambda$ alırız ve $\varphi(\varnothing) = \varnothing$ alırız.

::: figure fig:ptid-franklin {fig=d2-ptid-franklin width=0.9}
21'in iki bölüntüsünde Franklin involüsyonu. Solda, $7 + 6 + 5 + 3$ bölüntüsünün tabanı $s = 3$ (dolu) ve eğimi $t = 3$'tür (bir çizgiyle işaretli). $s \le t$ olduğundan A hamlesi tabanı eğimin üzerine koyar ve $8 + 7 + 6$ verir. Sağda, $8 + 7 + 6$ bölüntüsünde $s = 6 > t = 3$ olur ve B hamlesi eğimi yeni bir taban olarak ayırır. Taşınan hücreler renklidir.
:::

İki istisna @fig:ptid-franklin-exceptions içinde çizilmiştir. Birincisinde $r$ parça ardışıktır ve en küçüğü $r$'dir, yani $\lambda = (2r - 1) + (2r - 2) + \dots + r$, $r(3r - 1)/2$'nin bir bölüntüsüdür. İkincisinde $\lambda = 2r + (2r - 1) + \dots + (r + 1)$, $r(3r + 1)/2$'nin bir bölüntüsüdür. İkisinin de işareti $(-1)^r$'dir.

::: figure fig:ptid-franklin-exceptions {fig=d2-ptid-franklin-exceptions width=0.7}
İki hamlenin de başarısız olduğu üç parçalı iki bölüntü: 12'nin $5 + 4 + 3$ bölüntüsü ve 15'in $6 + 5 + 4$ bölüntüsü. Eğim bütün satırlardan geçer ve renkli tabanla son hücresinde buluşur. Birincisinde $s = t = r$, ikincisinde $s = t + 1$ ve $t = r$'dir.
:::

::: proposition prop:ptid-franklin-involution (Franklin involüsyonu) {lean="none: a long case analysis on `Nat.Partition`"}
Her $n \ge 0$ için $\varphi$ dönüşümü, $D_n$ üzerinde işaret değiştiren bir involüsyondur. Tek sabit noktası, $n = k(3k - 1)/2$ ve $k \ge 1$ ise $(2k - 1) + \dots + k$ bölüntüsü, $n = k(3k + 1)/2$ ve $k \ge 1$ ise $2k + \dots + (k + 1)$ bölüntüsü, $n = 0$ ise $\varnothing$'dir. Diğer $n$ değerleri için sabit noktası yoktur.
:::

::: proof
$\lambda \in D_n$ için $s \le t$ olsun ve $s = t = r$ olmasın, $\mu$ da A hamlesinin sonucu olsun. O zaman $s \le r - 1$'dir: $t < r$ ise bu doğrudur, $t = r$ ise $s \ne r$ olduğu için doğrudur. Yani hücre alan $s$ satır taban değildir. $\mu$'nün parçaları $\lambda_1 + 1, \dots, \lambda_s + 1, \lambda_{s+1}, \dots, \lambda_{r-1}$'dir. Bunlar birbirinden farklıdır, toplamları $n$'dir ve $\mu$, $\lambda$'dan bir parça eksiktir.

$\mu$'nün eğimi $s$'dir. $s \le t$ olduğu için ilk $s$ parçası ardışıktır. $s < r - 1$ ise sonraki parça $\lambda_{s+1} \le \lambda_s - 1 = \mu_s - 2$'dir ve bu, öbeği bitirir. $\mu$'nün tabanı en az $\lambda_{r-1} > \lambda_r = s$'dir, bu yüzden $\mu$ ikinci istisna olmadıkça $\mu$'ye B hamlesi uygulanır. İkinci istisna $s = r - 1$ ve $r$ tabanı gerektirirdi, ama o zaman taban $\lambda_{r-1} + 1 \ge s + 2 = r + 1$ olur. $\mu$'ye uygulanan B hamlesi en büyük $s$ parçanın her birinden bir hücre alır ve $s$ parçasını ekler, bu da $\lambda$'yı geri verir. Yani bu durumda $\varphi(\varphi(\lambda)) = \lambda$ olur. B hamlesi durumunu @exr:ptid-franklin-full aynı biçimde kontrol eder.

Her hamle parça sayısını bir değiştirir, bu yüzden $\varphi$ sabit noktaları dışında işareti tersine çevirir. Sabit noktalar $\varnothing$ ve yukarıdaki iki istisnadır. Verilen bir $n$ için bunlardan en çok biri vardır, çünkü genelleştirilmiş beşgen sayılar birbirinden farklıdır.
:::

::: proof (Beşgen sayı teoreminin ispatı)
@eq:ptid-signed-distinct gereğince $(q; q)_\infty$ içinde $q^n$'nin katsayısı, $D_n$ üzerindeki işaretli toplamdır. @prop:ptid-franklin-involution ve @thm:invol-signed-sum gereğince bu, $\varphi$'nin sabit noktalarının işaretli sayısıdır. Bu sayı, $k \ge 1$ için $n = k(3k - 1)/2$ ya da $n = k(3k + 1)/2$ ise $(-1)^k$, $n = 0$ ise 1'dir. Her durumda bu, @eq:ptid-pentagonal eşitliğinin sağ tarafında $q^n$'nin katsayısıdır.
:::

`examples/D2/partitions` içindeki `Franklin` fonksiyonu tabanı ve eğimi hesaplar ve iki hamleden birini yapar. Bir sabit noktayı, ikinci sonuç olan `false` ile bildirir.

```go file=examples/D2/partitions/partitions.go region=franklin
r := len(lam)
if r == 0 {
    return lam, false
}
s := lam[r-1] // the smallest part
t := 1        // the slope: lam[0], ..., lam[t-1] are consecutive
for t < r && lam[t] == lam[t-1]-1 {
    t++
}
mu := slices.Clone(lam)
switch {
case s <= t && !(t == r && s == r):
    mu = mu[:r-1] // remove the smallest part
    for i := 0; i < s; i++ {
        mu[i]++ // and put one cell on each of the s largest parts
    }
case s > t && !(t == r && s == r+1):
    for i := 0; i < t; i++ {
        mu[i]-- // remove the slope
    }
    mu = append(mu, t) // and make it a new smallest part
default:
    return lam, false
}
```

Testler `Franklin` fonksiyonunu, her $n \le 40$ için $n$'nin parçaları birbirinden farklı olan her bölüntüsüne uygular. $\varphi(\varphi(\lambda)) = \lambda$ olduğunu, sabit noktalar dışında parça sayısının bir değiştiğini ve sabit noktaların önermedeki bölüntüler olduğunu kontrol ederler. Ayrıca işaretli toplamları çarpımın katsayılarıyla karşılaştırırlar.

Franklin involüsyonu, @thm:invol-signed-sum için bir modeldir. İşaretli çarpanlardan oluşan bir çarpım, bir küme üzerinde işaretli bir toplama dönüşür, bir involüsyon terimlerin çoğunu götürür ve az sayıdaki sabit nokta seyrek bir formül verir. Sonraki kısım bu formülü $p(n)$'yi hızlı hesaplamanın bir yoluna dönüştürür.

::: check chk:ptid-pentagonal
1. 40'a kadar genelleştirilmiş beşgen sayıları, her birinin @eq:ptid-pentagonal içindeki işaretiyle birlikte listeleyin.
2. $9 + 8 + 7 + 2$ bölüntüsüne $\varphi$ uygulayın, sonra sonuca yine $\varphi$ uygulayın.
3. 22'nin hangi bölüntüsü $\varphi$ ile sabit kalır ve işareti nedir?
:::
