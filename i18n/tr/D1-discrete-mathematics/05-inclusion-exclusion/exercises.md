---
title: Alıştırmalar
source: content/D1-discrete-mathematics/05-inclusion-exclusion/exercises.md
source_hash: "cde5a8eb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:ie-survey {level=1}
50 kişilik bir ankette 28 kişi kahve, 20 kişi çay içiyor ve 12 kişi ikisini de içiyor.

1. Kaç kişi hiçbirini içmiyor?
2. Kaç kişi kahve içiyor ama çay içmiyor?
3. Kaç kişi ikisinden yalnızca birini içiyor?
:::

::: exercise exr:ie-divisible-120 {level=1}
$1, \dots, 120$ sayıları arasında:

1. Kaçı 2'ye, 3'e ya da 5'e bölünür?
2. Kaçı 4'e ya da 6'ya bölünür?
3. Kaçı 6'ya, 10'a ya da 15'e bölünür? (@pit:ie-intersections içindeki gibi önce her kesişimi bulun.)
:::

::: exercise exr:ie-small-derangements {level=1}
1. $[4]$'ün tek bir sabit noktası olan permütasyonlarını listeleyin ve bunların $4 D_3$ tane olduğunu kontrol edin.
2. $D_8 = 14\,833$ değerinden başlayarak @prop:ie-derangement-step ile $D_9$ ve $D_{10}$ değerlerini hesaplayın.
3. $D_5$ değerini @eq:ie-derangements ile kontrol edin.
:::

::: exercise exr:ie-totient-values {level=1}
$\varphi(45)$, $\varphi(97)$, $\varphi(360)$, $\varphi(1001)$ ve $\varphi(1024)$ değerlerini @thm:totient-formula ile hesaplayın. ($1001 = 7 \cdot 11 \cdot 13$ olduğuna dikkat edin.)
:::

::: exercise exr:ie-none-of-235 {level=2}
$1, \dots, 1000$ sayıları arasında:

1. Kaçı 2, 3 ve 5'in hiçbirine bölünmez?
2. Kaçı 2'ye ya da 3'e bölünür ama 5'e bölünmez?
3. Kaçı 2, 3 ve 5'ten yalnızca birine bölünür?
:::

::: exercise exr:ie-derangement-recurrence {level=2}
$n \ge 2$ için $D_n = (n - 1)(D_{n-1} + D_{n-2})$ olduğunu @eq:ie-derangements eşitliğini kullanmadan, sayarak ispatlayın. (İpucu: $\sigma$, $[n]$'nin bir düzensiz sıralaması ve $i = \sigma(n)$ olsun. $\sigma(i) = n$ durumunu ve $\sigma(i) \ne n$ durumunu ayrı ayrı inceleyin.)
:::

::: exercise exr:ie-secret-santa {level=2}
Altı arkadaşın her biri adını bir karta yazıyor, sonra her biri rastgele bir kart çekiyor; bütün sıralamalar eşit olasılıklı.

1. Hiç kimsenin kendi adını çekmeme olasılığı nedir?
2. Kendi adını çeken tek bir kişi olması olasılığı nedir?
3. $n \ge 1$ arkadaş için bu iki olasılığın $1/n!$ kadar farklı olduğunu gösterin.
:::

::: exercise exr:ie-digit-strings {level=2}
1. 6 ondalık basamaktan oluşan kaç dizgi 1, 2 ve 3 basamaklarının her birini en az bir kez içerir?
2. Kaç dizgi 1, 2 ve 3 basamaklarından en az birini içerir?
:::

::: exercise exr:ie-surjection-small {level=2}
1. $\operatorname{Sur}(7, 3)$ değerini @eq:ie-surjections ile hesaplayın.
2. $[7]$'nin boş olmayan üç bloğa bir bölüntüsünde blokların eleman sayıları 5, 1, 1 ya da 4, 2, 1 ya da 3, 3, 1 ya da 3, 2, 2 olur. Her türden bölüntüleri sayın ve toplamın $S(7, 3) = \operatorname{Sur}(7, 3) / 3!$ verdiğini kontrol edin.
3. 7 farklı iş, her işçiye en az bir iş düşecek biçimde 4 işçiye kaç yolla verilebilir?
:::

::: exercise exr:ie-derangements-compute {level=2 compute=true}
$n \le 9$ için $[n]$'nin düzensiz sıralamalarını, bütün permütasyonları listeleyerek (örneğin Bölüm 2'deki sonraki permütasyon kuralıyla) sayan bir program yazın.

1. Sayıları @eq:ie-derangements ve @prop:ie-derangement-step ile karşılaştırın.
2. $[n]$'nin tam $k$ sabit noktası olan permütasyonlarını da sayın ve @ex:ie-fixed-points örneğiyle karşılaştırın.
3. Programınız $n = 9$, $10$ ve $11$ için ne kadar sürüyor? Büyümeyi açıklayın.
:::

::: exercise exr:ie-totient-lean {level=2 lean=true}
Lean'de Mathlib ile `Nat.totient n`, $\varphi(n)$'dir; `Nat.totient_prime_pow` da `p` asal ve `0 < n` için `φ (p ^ n) = p ^ (n - 1) * (p - 1)` olduğunu söyler.

1. `Nat.totient 8 = 4` eşitliğini `Nat.totient_prime_pow` ve `Nat.prime_two` ile ispatlayın.
2. @ex:ie-totient-values örneğindeki $\varphi(p^a) = p^a - p^{a-1}$ formülünü bir $p$ asalı ve $a \ge 1$ için Lean'de ifade edin ve `Nat.totient_prime_pow` ile ispatlayın.
:::

::: lean exr:ie-totient-lean
:::

::: exercise exr:ie-exactly-k {level=3}
Kısım 6'daki gösterimi koruyun ve $N_k$, $U$'nun özelliklerden tam $k$ tanesine sahip elemanlarının sayısı olsun.

1. $N_k = \sum_{j=k}^{n} (-1)^{j-k} \binom{j}{k} S_j$ olduğunu ispatlayın. (İpucu: $m$ özelliğe sahip bir eleman $\sum_j (-1)^{j-k} \binom{j}{k} \binom{m}{j}$ kez sayılır; $\binom{m}{j} \binom{j}{k} = \binom{m}{k} \binom{m-k}{j-k}$ eşitliğini kullanın.)
2. Bunu, $A_i$ $i$'yi sabit bırakan permütasyonlar olmak üzere $[n]$'nin permütasyonlarına uygulayın ve @ex:ie-fixed-points örneğindeki $\binom{n}{k} D_{n-k}$ sayısını yeniden bulun.
:::

::: exercise exr:ie-surjection-formula {level=3}
1. $[n]$ kümesinden $[k]$ kümesine giden $k^n$ fonksiyonu görüntülerine göre ayırın ve $k^n = \sum_{j=0}^{k} \binom{k}{j} \operatorname{Sur}(n, j)$ olduğunu ispatlayın.
2. Madde 1'i kullanarak $\operatorname{Sur}(n, 1)$, $\operatorname{Sur}(n, 2)$ ve $\operatorname{Sur}(n, 3)$ değerlerini art arda hesaplayın ve @eq:ie-surjections ile karşılaştırın.
3. $n \ge 2$ için $S(n, n - 1) = \binom{n}{2}$ olduğunu sayarak ispatlayın ve $n = 4$ için bunu @prop:ie-stirling-formula ile kontrol edin.
:::

::: exercise exr:ie-totient-product {level=3}
1. @prop:pc-phi-multiplicative önermesini @thm:totient-formula kullanarak yeniden ispatlayın. İspat $\gcd(m, n) = 1$ koşulunu nerede kullanıyor?
2. Toplam $n$'nin pozitif $d$ bölenleri üzerinden alınmak üzere $\sum_{d \mid n} \varphi(d) = n$ olduğunu ispatlayın. (İpucu: $m \in [n]$ sayılarını $d = \gcd(m, n)$ değerine göre ayırın ve her $d$ için bunlardan $\varphi(n/d)$ tane olduğunu gösterin.)
3. Madde 2'yi $n = 30$ için kontrol edin.
:::

::: exercise exr:ie-no-successions {level=3}
$[n]$'nin kelime olarak yazılan kaç permütasyonunda $i$'nin hemen ardından $i + 1$'in geldiği hiçbir yer yoktur? Örneğin 2143'te böyle bir yer yoktur, 3124'te ise bir tane vardır: 1'in ardından gelen 2.

1. $1 \le i \le n - 1$ için $A_i$, $i + 1$'in hemen $i$'nin ardından geldiği permütasyonların kümesi olsun. $\lvert A_J \rvert = (n - \lvert J \rvert)!$ olduğunu gösterin.
2. Cevabın $\sum_{j=0}^{n-1} (-1)^j \binom{n-1}{j} (n-j)!$ olduğunu çıkarın ve $n = 4$ ile $n = 5$ için hesaplayın.
:::

::: exercise exr:ie-union-bounds {level=3}
1. $\lvert A_1 \cup \dots \cup A_n \rvert \le \sum_i \lvert A_i \rvert$ birleşim sınırını $n$ üzerinden tümevarımla, @prop:ie-two-sets kullanarak ispatlayın.
2. $\lvert A_1 \cup \dots \cup A_n \rvert \ge \sum_i \lvert A_i \rvert - \sum_{i < j} \lvert A_i \cap A_j \rvert$ eşitsizliğini de tümevarımla ispatlayın ve $t = 2$ için @thm:bonferroni ile karşılaştırın.
3. Üç küme için, hiçbir eleman üçünde birden bulunmuyorsa madde 2'deki sınırın kesin olduğunu gösterin. Sınırın negatif olduğu dört küme bulun.
:::

::: exercise exr:ie-menage {level=4 source=touchard1934}
E. Lucas'nın ménage problemi [@lucas1891]: $n$ evli çift ($n \ge 2$), $2n$ numaralı sandalyesi olan yuvarlak bir masaya erkekler ve kadınlar sırayla gelecek ve hiç kimse kendi eşinin yanında olmayacak biçimde oturuyor. $M_n$ oturma düzenlerinin sayısı olsun.

1. Önce kadınları $2 \cdot n!$ yolla oturtun. Erkeklerin bundan sonra $U_n$ yolla oturtulabileceğini gösterin; burada $U_n$, $n + 1$ yerine 1 okunmak üzere her $i$ için $\sigma(i) \ne i$ ve $\sigma(i) \ne i + 1$ olan $[n]$ permütasyonlarının ($\sigma$) sayısıdır.
2. Bir çember üzerindeki $2n$ nokta arasından, her biri iki komşu noktadan oluşan ve ikişer ikişer ayrık $k$ çiftin $\frac{2n}{2n - k} \binom{2n - k}{k}$ yolla seçilebileceğini gösterin.
3. Touchard formülünü çıkarın:
$$ U_n = \sum_{k=0}^{n} (-1)^k \frac{2n}{2n - k} \binom{2n - k}{k} (n - k)! , $$
ve $U_3$, $U_4$, $U_5$ ile $M_4$ değerlerini hesaplayın.
:::

## Konuşalım

- @eq:ie-general içindeki işaretlerin neden sırayla değiştiğini bir arkadaşınıza, formülü göstermeden önce, @fig:ie-count içindeki gibi tek bir eleman ve onun kümeleriyle açıklayın.
- $D_n$ formülünde işaretler var ama $D_n$ bir şeyi sayıyor. Bu bölümde işaretli bir toplamın pozitif bir tam sayı verdiği başka sayımları tartışın ve bunu formül olmadan nasıl görebileceğinizi konuşun.
- @thm:totient-formula teoreminde evren $[n]$, özellikler de “$p_i$'ye bölünür” özellikleridir. Bu bölümün başka bir problemini seçin, evrenini ve özelliklerini bir arkadaşınıza söyleyin; o da $\lvert A_J \rvert$ değerini yazsın.
- Toplamı Kısım 6'daki gibi erken kesmek ne zaman $2^n$ terimin hepsini hesaplamaktan daha iyidir? Kümelerin büyük olduğu bir örnekle tartışın.
- Hiçbir konuğun kendi şapkasını almama olasılığı konuk sayısıyla pek değişmez. Bunun ilk bakışta göründüğünden neden daha az şaşırtıcı olduğunu tartışın.
