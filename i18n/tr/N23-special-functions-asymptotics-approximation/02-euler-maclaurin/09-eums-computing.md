---
title: Formülle hesap
source: content/N23-special-functions-asymptotics-approximation/02-euler-maclaurin/09-eums-computing.md
source_hash: "a89c3c69"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Karmaşık argümanlar için bir sınır

@thm:eums-zeta içinde serbestçe seçilen iki sayı vardır: $N$ ve $m$. Gerçek $s > 0$ için hata 0 ile sonraki terim arasındadır. Karmaşık $s$ için $x^{-s}$ fonksiyonu gerçek değildir ve başka türden bir sınır gerekir. Şu olsun:
$$ T_j(s) = \frac{B_{2j}}{(2j)!} (s)_{2j-1} N^{-s-2j+1} , \qquad Z_m(s) = \sum_{n=1}^{N-1} \frac{1}{n^s} + \frac{N^{-s}}{2} + \frac{N^{1-s}}{s - 1} + \sum_{j=1}^{m} T_j(s) . $$ {#eq:eums-zeta-approximation}

::: proposition prop:eums-zeta-error (Zeta fonksiyonu için bir hata sınırı) {lean="none: Mathlib has no Euler-Maclaurin formula with a remainder of order m"}
$N \ge 1$ ve $m \ge 0$ tam sayılar, $\sigma > -2m - 1$ ve $s \ne 1$ ile $s = \sigma + it$ olsun. O zaman
$$ |\zeta(s) - Z_m(s)| \le \frac{|s + 2m + 1|}{\sigma + 2m + 1} \, |T_{m+1}(s)| . $$ {#eq:eums-zeta-error}
:::

::: proof
$M = m + 1$ ve $p = s + 2M$ olsun, dolayısıyla $\operatorname{Re} p = \sigma + 2M > 1$'dir. @thm:eums-zeta teoremini $m$ yerine $M$ ile kullanır ve son düzeltmesini bir integral olarak yazarız. $\int_N^\infty x^{-p} \, dx = \frac{N^{1-p}}{p - 1}$ ve $(s)_{2M} = (s)_{2M-1} (p - 1)$ olduğundan
$$ \zeta(s) - Z_m(s) = \frac{(s)_{2M}}{(2M)!} \int_N^\infty \big( B_{2M} - \tilde B_{2M}(x) \big) x^{-p} \, dx . $$
Parantez işaret değiştirmez (@lem:eums-sign), dolayısıyla integralin mutlak değeri en çok şudur:
$$ \Big| \int_N^\infty \big( B_{2M} - \tilde B_{2M}(x) \big) x^{-\operatorname{Re} p} \, dx \Big| = \Big| \frac{B_{2M} N^{1 - \operatorname{Re} p}}{\operatorname{Re} p - 1} - \int_N^\infty \tilde B_{2M}(x) \, x^{-\operatorname{Re} p} \, dx \Big| . $$
$\tilde B_{2M+1}(N) = 0$ ile iki kısmi integrasyon, son integrali $\int_N^\infty (B_{2M+2} - \tilde B_{2M+2}(x)) x^{-\operatorname{Re} p - 2} \, dx$'in negatif bir katına çevirir. O zaman @lem:eums-sign gereğince son integralin işareti $B_{2M+2}$'nin işaretinin tersidir ve bu, $B_{2M}$'nin işaretidir. Parantezin işareti de $B_{2M}$'nin işaretidir. Demek ki integral, birinci kesri işaretini değiştirmeden küçültür ve fark mutlak değerce en çok $\frac{|B_{2M}| N^{1 - \operatorname{Re} p}}{\operatorname{Re} p - 1}$'dir. $\frac{|(s)_{2M}|}{(2M)!}$ ile çarpar ve $(s)_{2M} = (s)_{2M-1} (s + 2m + 1)$ eşitliğini kullanırız.
:::

Gerçek $s$ için çarpan 1'dir. Kritik doğru üzerinde ve en az yaklaşık $|t|$ olan $m$ için 1'den çok daha büyük değildir. Küçük $m$ için büyük olabilir, yaklaşık $|t|/(\sigma + 1)$'e kadar çıkar.

Hangi $N$ ve $m$ iyidir? Ardışık iki terimin oranı şunu sağlar:
$$ \Big| \frac{T_{j+1}(s)}{T_j(s)} \Big| = \frac{\zeta(2j + 2)}{\zeta(2j)} \cdot \frac{|s + 2j - 1| \, |s + 2j|}{(2\pi N)^2} \le \Big( \frac{|s| + 2j}{2\pi N} \Big)^2 , $$ {#eq:eums-zeta-quotient}
Eşitlik @eq:eums-bernoulli-size bağıntısından, eşitsizlik ise $\zeta(x)$'in $x > 1$ için azalmasından çıkar. Demek ki terimlerin mutlak değerleri $|s| + 2j \le 2\pi N$ olduğu sürece azalır. $|s| + 2j \le \pi N$ ise her terim mutlak değerce kendinden öncekinin en çok dörtte biridir.

::: algorithm alg:eums-zeta (Durma kurallı zeta)
Girdi: $\sigma > 0$ ve $s \ne 1$ olan bir $s = \sigma + it$ sayısı, bir $\varepsilon > 0$ toleransı ve düzeltme sayısı için bir $J$ üst sınırı. Çıktı: $\zeta(s)$'nin bir yaklaşık değeri ve yuvarlama dışındaki hatası için bir sınır.

1. $N$, $\pi N \ge |s| + 2J$ olan en küçük tam sayı olsun.
2. $Z_0(s)$'yi hesaplayın; $m = 0$ ve $T = T_1(s) = \frac{s}{12} N^{-s-1}$ olsun.
3. $E = \frac{|s + 2m + 1|}{\sigma + 2m + 1} |T|$ olsun. $E \le \varepsilon$ ise durun. Sonuç, $E$ sınırıyla $Z_m(s)$'dir.
4. $m = J$ ise $N$ yerine $2N$ koyun ve adım 2'ye gidin.
5. Toplama $T$ ekleyin, $m$'yi 1 artırın, $T_{m+1}(s)$'yi $T_m(s)$'den oranla bulun ve adım 3'e gidin.
:::

Algoritma durur, çünkü sabit $J$ için $m = J$'deki sınır $N \to \infty$ iken 0'a yakınsar. Büyük $|t|$ için toplama işlemlerinin sayısı yaklaşık $|t|/\pi$'dir. `examples/N23/eulermac` Go paketinde ana döngü şu biçimdedir.

```go file=examples/N23/eulermac/zeta.go region=loop
for m := 0; m <= J; m++ {
    k := float64(2*m + 1)
    bound := cmplx.Abs(s+complex(k, 0)) / (real(s) + k) * cmplx.Abs(t)
    if bound <= eps {
        return z, bound
    }
    z += t
    t *= ratio(s, N, m) // from T_{m+1} to T_{m+2}
}
```

::: example ex:eums-zeta-half (Yarımda zeta)
$s = \frac12$ ve $N = 10$ alın. $\sum n^{-1/2}$ serisi ıraksar, ama formül onun yalnızca dokuz terimini gerektirir.

| $m$ | $Z_m(\frac12)$ | Hata | Sınır |
| --- | --- | --- | --- |
| 0 | $-1.461671304053$ | $1.3 \cdot 10^{-3}$ | $1.3 \cdot 10^{-3}$ |
| 1 | $-1.460353688361$ | $-8.2 \cdot 10^{-7}$ | $8.2 \cdot 10^{-7}$ |
| 2 | $-1.460354511871$ | $3.1 \cdot 10^{-9}$ | $3.1 \cdot 10^{-9}$ |
| 3 | $-1.460354508782$ | $-2.7 \cdot 10^{-11}$ | $2.8 \cdot 10^{-11}$ |
| 4 | $-1.460354508810$ | $4.3 \cdot 10^{-13}$ | $4.4 \cdot 10^{-13}$ |
| 5 | $-1.460354508810$ | $-1.1 \cdot 10^{-14}$ | $1.1 \cdot 10^{-14}$ |

Demek ki on ondalık basamağa kadar $\zeta(\frac12) = -1.4603545088$'dir.
:::

::: example ex:eums-square-roots (Yüz karekökün toplamı)
$s = -\frac12$ olsun. @eq:eums-zeta, $N = 100$ ve $m = 1$ ile şunu verir:
$$ \sum_{k=1}^{100} \sqrt k = \frac23 \cdot 100^{3/2} + \frac12 \cdot 100^{1/2} + \zeta \Big( -\frac12 \Big) + \frac{1}{24} \cdot 100^{-1/2} + E , \qquad |E| \le \frac{1}{1920} \cdot 100^{-5/2} . $$
Sınır, @prop:eums-zeta-error önermesinden $|T_2(-\frac12)|$'dir. $\zeta(-\frac12) = -0.207886224977$ ile dört parçanın toplamı $671.4629471084$'tür ve $|E| \le 5.3 \cdot 10^{-9}$'dur. Gerçek değer $671.4629471031$'dir. Dört işlem yüz karekökün yerini alır ve bir milyon karekök için de, daha küçük bir hatayla, yine dört işlem yeter.
:::

::: pitfall pit:eums-more-terms (Aynı ilk parçayla daha çok düzeltme)
Sabit bir $N$ için daha çok düzeltme sonucu her zaman iyileştirmez. $N = 2$ ile $\zeta(\frac12)$ için altı düzeltmeden sonra hata $5.4 \cdot 10^{-7}$'dir. 15 düzeltmeden sonra $2.3 \cdot 10^{-3}$, 20 düzeltmeden sonra 50'dir. $N = 4$ ile $\zeta(\frac12 + 30 i)$ için terimler başta neredeyse hiç azalmaz, sonra büyür, çünkü $|s| > 2\pi N = 25.1$'dir ve hiçbir $m$ bir tek doğru basamak bile vermez. Daha çok basamak elde etmek için $N$'yi $m$ ile birlikte büyütün. Bir program terimlerin büyüklüğüne bakmalıdır, sabit sayıda terim eklememelidir.
:::

@fig:eums-zeta aynı etkiyi kritik doğru üzerinde gösterir. Dört düzeltmeyle üç yaklaşımın her biri $|\zeta(\frac12 + it)|$'yi $5N$'den biraz büyük bir yüksekliğe kadar izler, sonra eğriden ayrılır.

::: figure fig:eums-zeta {fig=n23-eums-zeta width=1}
$0 \le t \le 30$ için $|\zeta(\frac12 + it)|$ fonksiyonu (düz çizgi) ve $N = 2$, $N = 4$ ve $N = 6$ ile $|Z_4(\frac12 + it)|$ yaklaşımları. İlk ikisinin eğriden farkı $t = 11.1$'den ve $t = 23.7$'den sonra $0.1$'i aşar. Üçüncüsünün eğriden farkı $t = 30$'a kadar $0.03$'ten küçüktür. Resimdeki sıfırlar $t = 14.13$, $21.02$ ve $25.01$'dedir.
:::

::: check chk:eums-computing
1. $s = \frac12 + 100i$ ve $J = 10$ için @alg:eums-zeta önce hangi $N$'yi seçer?
2. Algoritmada neden $\sigma > 0$'dır ve $\sigma = -3.5$ için ne değişmelidir?
3. 12 ondalık basamağa kadar $\zeta(20)$ için hangi yöntemi kullanırdınız?
:::
