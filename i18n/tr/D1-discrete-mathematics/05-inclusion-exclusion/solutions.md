---
title: Çözümler
source: content/D1-discrete-mathematics/05-inclusion-exclusion/solutions.md
source_hash: "adbda2a5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ie-two-three
1. @prop:ie-two-sets gereğince çay ya da kahve seven $25 + 20 - 10 = 35$ kişidir, bu yüzden hiçbirini sevmeyen $40 - 35 = 5$ kişidir.
2. 4'ün 15 katı ve 6'nın 10 katı vardır. Ortak katlar 12'nin katlarıdır ve bunlardan 5 tane vardır. Böylece $15 + 10 - 5 = 20$.
3. @eq:ie-three gereğince $\lvert A \cup B \cup C \rvert = 30 - 12 + 2 = 20$.
:::

::: answer chk:ie-general
1. $n = 4$ için @eq:ie-general şöyle yazılır: $\lvert U \rvert - \sum_i \lvert A_i \rvert + \sum_{i < j} \lvert A_i \cap A_j \rvert - \sum_{i < j < k} \lvert A_i \cap A_j \cap A_k \rvert + \lvert A_1 \cap A_2 \cap A_3 \cap A_4 \rvert$. Bu formülde $1 + 4 + 6 + 4 + 1 = 16 = 2^4$ terim vardır.
2. $A_i$, $i$ harfini içermeyen kelimeler olsun. O zaman $\lvert A_J \rvert = (3 - \lvert J \rvert)^4$ olur ve @cor:ie-symmetric gereğince $3^4 - 3 \cdot 2^4 + 3 \cdot 1^4 - 0 = 81 - 48 + 3 = 36$ bulunur.
3. Eleman, 5 özelliğinin $2^5 = 32$ alt kümesinin her biri olan $J$ için $A_J$ içindedir. Katkılarının toplamı $(1 - 1)^5 = 0$ eder.
:::

::: answer chk:ie-derangements
1. 231 ve 312.
2. $D_7 = 7 \cdot D_6 - 1 = 7 \cdot 265 - 1 = 1854$, tablodaki gibi.
3. @ex:ie-fixed-points gereğince $\binom{5}{2} D_3 = 10 \cdot 2 = 20$.
:::

::: answer chk:ie-surjections
1. $\operatorname{Sur}(4, 2) = 2^4 - 2 \cdot 1^4 + 0 = 14$. Doğrudan: $[4]$'ten $[2]$'ye giden $2^4 = 16$ fonksiyondan yalnızca iki sabit fonksiyon örten değildir.
2. $\operatorname{Sur}(5, 3) = 3^5 - 3 \cdot 2^5 + 3 \cdot 1^5 - 0 = 243 - 96 + 3 = 150$ ve $S(5, 3) = 150 / 3! = 25$.
3. Adı olan takımlara bir ayırma, 5 kişiden 3 ada giden bir örten fonksiyondur, bu yüzden $\operatorname{Sur}(5, 3) = 150$ yol vardır.
:::

::: answer chk:ie-totient
1. $\varphi(36) = 36 \cdot \frac12 \cdot \frac23 = 12$, $\varphi(49) = 49 \cdot \frac67 = 42$ ve $\varphi(210) = 210 \cdot \frac12 \cdot \frac23 \cdot \frac45 \cdot \frac67 = 48$.
2. Böyle bir $n$'nin $1 < d < n$ olan bir $d$ böleni vardır. O zaman $d$ ve $n$, $[n]$ içinde $n$ ile aralarında asal olmayan iki sayıdır, bu yüzden $\varphi(n) \le n - 2$. $n = 4$ için eşitlik sağlanır.
3. $m/60$ kesri ancak ve ancak $\gcd(m, 60) = 1$ ise en sade biçimdedir, bu yüzden $\varphi(60) = 60 \cdot \frac12 \cdot \frac23 \cdot \frac45 = 16$ kesir vardır.
:::

::: answer chk:ie-bonferroni
1. @ex:ie-none-of-three örneğinde $S_0 = 100$, $S_1 = 103$, $S_2 = 32$ ve $S_3 = 3$ olur. $t = 1$ için sınır $100 - 103 = -3 \le 26$, $t = 2$ için $-3 + 32 = 29 \ge 26$ olur.
2. Düzensiz sıralamalarda $S_j = \binom{5}{j} (5 - j)! = 5!/j!$, bu yüzden kısmi toplamların $5!$'e bölümü $\sum_{j \le t} (-1)^j / j!$ olur. $t = 2$ için bu $1 - 1 + \frac12 = \frac12$, yani bir üst sınırdır. $t = 3$ için $\frac12 - \frac16 = \frac13$, yani bir alt sınırdır. Gerçekten de $\frac13 < \frac{44}{120} < \frac12$.
3. Her $t \ge 2$ için. @thm:bonferroni teoreminin ispatındaki hata, $1 \le m(x) \le 2$ olan $\binom{m(x) - 1}{t}$ sayılarının toplamıdır ve bunlar $t \ge 2$ için 0'dır.
:::

## Alıştırmalar

::: solution exr:ie-survey
1. @prop:ie-two-sets gereğince kahve ya da çay içen $28 + 20 - 12 = 36$ kişidir, bu yüzden hiçbirini içmeyen $50 - 36 = 14$ kişidir.
2. $28 - 12 = 16$.
3. Kahve içip çay içmeyen 16 kişi ile çay içip kahve içmeyen $20 - 12 = 8$ kişinin toplamı 24'tür.
:::

::: solution exr:ie-divisible-120
1. 2, 3 ve 5'in sırasıyla 60, 40 ve 24 katı; 6, 10 ve 15'in 20, 12 ve 8 katı; 30'un 4 katı vardır. @eq:ie-three gereğince $(60 + 40 + 24) - (20 + 12 + 8) + 4 = 88$.
2. 4'ün 30 katı ve 6'nın 20 katı vardır. Ortak katlar 12'nin katlarıdır ve bunlardan 10 tane vardır. Böylece $30 + 20 - 10 = 40$.
3. 6, 10 ve 15'in sırasıyla 20, 12 ve 8 katı vardır. 6, 10 ve 15'ten herhangi ikisinin en küçük ortak katı 30'dur, üçünün de öyle. Bu yüzden her kesişim, 30'un 4 katından oluşan kümedir ve sayı $(20 + 12 + 8) - (4 + 4 + 4) + 4 = 32$ olur.
:::

::: solution exr:ie-small-derangements
1. Sabit noktayı seçin, sonra diğer üçünü düzensiz sıralayın: 1342, 1423, 3241, 4213, 2431, 4132, 2314 ve 3124. @ex:ie-fixed-points örneğindeki gibi $8 = 4 \cdot D_3$ tane vardır.
2. Programın çıktısındaki gibi $D_9 = 9 \cdot 14\,833 - 1 = 133\,496$ ve $D_{10} = 10 \cdot 133\,496 + 1 = 1\,334\,961$ olur.
3. $D_5 = 120 - 120 + 60 - 20 + 5 - 1 = 44$.
:::

::: solution exr:ie-totient-values
- $45 = 3^2 \cdot 5$, bu yüzden $\varphi(45) = 45 \cdot \frac23 \cdot \frac45 = 24$.
- 97 bir asaldır, bu yüzden $\varphi(97) = 96$.
- $360 = 2^3 \cdot 3^2 \cdot 5$, bu yüzden $\varphi(360) = 360 \cdot \frac12 \cdot \frac23 \cdot \frac45 = 96$.
- $\varphi(1001) = 1001 \cdot \frac67 \cdot \frac{10}{11} \cdot \frac{12}{13} = 6 \cdot 10 \cdot 12 = 720$.
- $1024 = 2^{10}$, bu yüzden $\varphi(1024) = 512$.
:::

::: solution exr:ie-none-of-235
$A$, $B$, $C$, $[1000]$ içindeki 2, 3 ve 5'in katları olsun. O zaman $\lvert A \rvert = 500$, $\lvert B \rvert = 333$, $\lvert C \rvert = 200$, $\lvert A \cap B \rvert = 166$, $\lvert A \cap C \rvert = 100$, $\lvert B \cap C \rvert = 66$ ve $\lvert A \cap B \cap C \rvert = 33$.

1. $\lvert A \cup B \cup C \rvert = 1033 - 332 + 33 = 734$, bu yüzden $1000 - 734 = 266$. Bu, Kısım 2'deki programın saydığı sayıdır.
2. $\lvert A \cup B \rvert = 500 + 333 - 166 = 667$. $A \cup B$ içindeki 5'e bölünen sayılar $(A \cap C) \cup (B \cap C)$ kümesini oluşturur ve bu kümenin $100 + 66 - 33 = 133$ elemanı vardır. Cevap $667 - 133 = 534$ olur.
3. Yalnızca $A$ içinde olanların sayısı $500 - 166 - 100 + 33 = 267$'dir. Aynı biçimde yalnızca $B$ içinde olanlar $333 - 166 - 66 + 33 = 134$, yalnızca $C$ içinde olanlar $200 - 100 - 66 + 33 = 67$ tanedir. Toplam $267 + 134 + 67 = 468$ olur.
:::

::: solution exr:ie-derangement-recurrence
$\sigma$, $[n]$'nin bir düzensiz sıralaması ve $i = \sigma(n)$ olsun. O zaman $i \ne n$, yani $i$ için $n - 1$ seçenek vardır. $i$'yi sabitleyin.

$\sigma(i) = n$ ise $\sigma$, $i$ ile $n$'nin yerini değiştirir ve geri kalan $n - 2$ elemanın bir düzensiz sıralamasıdır. Bu elemanların her düzensiz sıralaması böyle bir $\sigma$ verir, bu yüzden bu durumda $D_{n-2}$ tane $\sigma$ vardır.

$\sigma(i) \ne n$ ise $k = \sigma^{-1}(n)$ olsun, yani $k \ne i$ ve $k \ne n$. $\tau$'yu $[n-1]$ üzerinde $\tau(k) = i$ ve $j \ne k$ için $\tau(j) = \sigma(j)$ olarak tanımlayın. O zaman $\tau$, $[n-1]$'den kendisine birebir örten bir fonksiyondur: $\sigma$'nın $[n-1]$ üzerindeki $n$ değeri, $\sigma$'nın yalnızca $n$'de aldığı $i$ değeriyle değiştirilmiştir. $\tau(k) = i \ne k$ olduğu için sabit noktası yoktur. Tersine, $[n-1]$'in bir $\tau$ düzensiz sıralamasından $\sigma$'yı geri elde ederiz: $k = \tau^{-1}(i)$ alın ve $\sigma(k) = n$, $\sigma(n) = i$, diğer yerlerde $\sigma(j) = \tau(j)$ koyun. O zaman $\sigma(i) = \tau(i) \ne n$ olur. Bu yüzden bu durumda $D_{n-1}$ tane $\sigma$ vardır.

$i$ için $n - 1$ seçenek üzerinden toplamak $D_n = (n - 1)(D_{n-1} + D_{n-2})$ verir. Örneğin $D_5 = 4 (9 + 2) = 44$.
:::

::: solution exr:ie-secret-santa
1. Çekilişler $6! = 720$ permütasyondur ve bir düzensiz sıralamada kimse kendi adını çekmez. Olasılık $D_6 / 6! = 265/720 \approx 0.368$.
2. @ex:ie-fixed-points gereğince $6 D_5 = 264$ permütasyonun tek bir sabit noktası vardır. Olasılık $264/720 \approx 0.367$.
3. Olasılıklar $D_n / n!$ ve $n D_{n-1} / n!$'tir. @prop:ie-derangement-step gereğince $D_n - n D_{n-1} = (-1)^n$ olur, bu yüzden olasılıklar $1/n!$ kadar farklıdır. $n$ çift olduğunda birincisi daha büyüktür.
:::

::: solution exr:ie-digit-strings
1. @ex:ie-digits örneğindeki gibi, $A_i$ $i$ basamağını içermeyen dizgiler olmak üzere: $10^6 - 3 \cdot 9^6 + 3 \cdot 8^6 - 7^6 = 1\,000\,000 - 1\,594\,323 + 786\,432 - 117\,649 = 74\,460$.
2. Üç basamağın hiçbirini içermeyen dizgiler diğer 7 basamağı kullanır, bu yüzden bunlardan en az birini içeren $10^6 - 7^6 = 882\,351$ dizgi vardır.
:::

::: solution exr:ie-surjection-small
1. $\operatorname{Sur}(7, 3) = 3^7 - 3 \cdot 2^7 + 3 \cdot 1^7 - 0 = 2187 - 384 + 3 = 1806$.
2. Büyüklükler 5, 1, 1: 5 elemanlı bloğu $\binom{7}{5} = 21$ yolla seçin. Büyüklükler 4, 2, 1: blokların büyüklükleri farklı olduğu için $\frac{7!}{4! \, 2! \, 1!} = 105$. Büyüklükler 3, 3, 1: $\frac{7!}{3! \, 3! \, 1!} = 140$ sıralı seçim vardır ve 3 elemanlı iki blok yer değiştirebilir, bu yüzden 70. Büyüklükler 3, 2, 2: $\frac{7!}{3! \, 2! \, 2!} / 2 = 105$. Toplam $21 + 105 + 70 + 105 = 301$ ve $1806 / 6 = 301$.
3. Bir atama, 7 işten 4 işçiye giden bir örten fonksiyondur, bu yüzden $\operatorname{Sur}(7, 4) = 4^7 - 4 \cdot 3^7 + 6 \cdot 2^7 - 4 = 16\,384 - 8748 + 768 - 4 = 8400$ yol vardır.
:::

::: solution exr:ie-derangements-compute
`examples/D1/sieve` içindeki testler madde 1'i Go ile yapar: $n \le 9$ için $[n]$'nin bütün permütasyonlarını listeler, sabit noktası olmayanları sayar ve `Derangements` ile karşılaştırır. Sabit noktaların $k$ sayısına göre saymak için $n + 1$ sayaçlık bir dizi tutun ve her permütasyon için $k$'nin sayacına 1 ekleyin. $n = 5$ için $k = 0, \dots, 5$ değerlerine karşılık gelen sayılar 44, 45, 20, 10, 0 ve 1'dir; bunlar @ex:ie-fixed-points örneğindeki $\binom{5}{k} D_{5-k}$ sayılarıdır.

Program her permütasyon için ortalama sabit miktarda iş yapar, bu yüzden süresi $n!$ gibi büyür. $n = 9$'dan $n = 11$'e geçmek süreyi $10 \cdot 11 = 110$ ile çarpar. Formül yalnızca $n$ adım ister.
:::

::: solution exr:ie-totient-lean
Bir ispat şudur.

```lean
import Mathlib

example : Nat.totient 8 = 4 := by
  simpa using Nat.totient_prime_pow Nat.prime_two (show 0 < 3 by norm_num)

example (p a : ℕ) (hp : p.Prime) (ha : 1 ≤ a) :
    Nat.totient (p ^ a) = p ^ a - p ^ (a - 1) := by
  rw [Nat.totient_prime_pow hp ha, Nat.mul_sub_one, pow_sub_one_mul (by omega : a ≠ 0)]
```

İlk ispatta lemma `φ (2 ^ 3) = 2 ^ (3 - 1) * (2 - 1)` verir ve `simpa` iki tarafı `φ 8 = 4` olarak hesaplar. İkincisinde yeniden yazmalar `p ^ (a - 1) * (p - 1)` ifadesini önce `p ^ (a - 1) * p - p ^ (a - 1)` ifadesine, sonra `p ^ a - p ^ (a - 1)` ifadesine çevirir.
:::

::: solution exr:ie-exactly-k
1. İpucu: $m$ özelliği olan bir eleman, $\lvert J \rvert = j$ olan $\binom{m}{j}$ tane $A_J$ kümesinde yer alır. Bu yüzden sağ tarafa $\sum_j (-1)^{j-k} \binom{j}{k} \binom{m}{j} = \binom{m}{k} \sum_{i} (-1)^i \binom{m-k}{i}$ katkısı yapar, burada $i = j - k$. Bu $\binom{m}{k} (1 - 1)^{m-k}$ eder; $m = k$ olduğunda 1, aksi hâlde 0'dır.
2. Burada $S_j = \binom{n}{j} (n - j)! = n!/j!$. O zaman $N_k = \sum_{j \ge k} (-1)^{j-k} \frac{j!}{k! \, (j-k)!} \cdot \frac{n!}{j!} = \frac{n!}{k!} \sum_{i=0}^{n-k} \frac{(-1)^i}{i!}$ olur ve @eq:ie-derangements gereğince bu $\frac{n!}{k! \, (n-k)!} D_{n-k} = \binom{n}{k} D_{n-k}$ eder.
:::

::: solution exr:ie-surjection-formula
1. İpucu: görüntüsü $j$ elemanlı olan bir fonksiyon, görüntünün $\binom{k}{j}$ yolla bir seçimi ve ona giden bir örten fonksiyondur.
2. $n \ge 1$ için $\operatorname{Sur}(n, 0) = 0$ ve $\operatorname{Sur}(n, 1) = 1$. O zaman $2^n = 2 + \operatorname{Sur}(n, 2)$ eşitliği $\operatorname{Sur}(n, 2) = 2^n - 2$ verir ve $3^n = 3 + 3 (2^n - 2) + \operatorname{Sur}(n, 3)$ eşitliği $\operatorname{Sur}(n, 3) = 3^n - 3 \cdot 2^n + 3$ verir.
3. İpucu: $n$ eleman $n - 1$ boş olmayan bloğa girerse iki elemanlı yalnızca bir blok için yer kalır ve bu ikili bölüntüyü belirler. $n = 4$ için $\operatorname{Sur}(4, 3) / 3! = 36/6 = 6 = \binom{4}{2}$.
:::

::: solution exr:ie-totient-product
1. İpucu: $\gcd(m, n) = 1$ olduğunda $mn$'nin asalları $m$'nin ve $n$'nin asallarıdır ve hiçbir asal iki listede birden yer almaz. Bu yüzden @eq:ie-totient içindeki çarpım, $m$ için bir çarpıma ve $n$ için bir çarpıma ayrılır. Bir $p$ asalı hem $m$'yi hem $n$'yi bölerse $1 - 1/p$ çarpanı $\varphi(mn)$ içinde bir kez, $\varphi(m) \varphi(n)$ içinde iki kez görünür.
2. İpucu: $\gcd(m, n) = d$ olan $m \in [n]$ sayıları, $m' \in [n/d]$ ve $\gcd(m', n/d) = 1$ olmak üzere $m = d m'$ sayılarıdır. Bu yüzden bunlardan $\varphi(n/d)$ tane vardır; $d$, $n$'nin bölenlerini dolaşırken $n/d$ de onları dolaşır.
3. 30'un bölenleri 1, 2, 3, 5, 6, 10, 15 ve 30'dur ve $1 + 1 + 2 + 4 + 2 + 4 + 8 + 8 = 30$.
:::

::: solution exr:ie-no-successions
1. İpucu: $A_J$ içindeki bir permütasyonda her $i \in J$, $i + 1$'e yapışıktır. Yapışık sayı dizileri $n - \lvert J \rvert$ blok oluşturur ve $A_J$ içindeki permütasyonlar bu blokların sıralamalarıdır.
2. @cor:ie-symmetric gereğince cevap $\sum_j (-1)^j \binom{n-1}{j} (n - j)!$ olur. $n = 4$ için: $24 - 3 \cdot 6 + 3 \cdot 2 - 1 = 11$. $n = 5$ için: $120 - 4 \cdot 24 + 6 \cdot 6 - 4 \cdot 2 + 1 = 53$.
:::

::: solution exr:ie-union-bounds
1. İpucu: $B = A_1 \cup \dots \cup A_n$ için $\lvert B \cup A_{n+1} \rvert \le \lvert B \rvert + \lvert A_{n+1} \rvert$.
2. İpucu: $\lvert B \cup A_{n+1} \rvert = \lvert B \rvert + \lvert A_{n+1} \rvert - \lvert B \cap A_{n+1} \rvert$ yazın. $\lvert B \rvert$ için tümevarım hipotezini, $B \cap A_{n+1} = \bigcup_{i \le n} (A_i \cap A_{n+1})$ için madde 1'i kullanın.
3. İpucu: kümelerin $m$ tanesinde bulunan bir eleman sınıra $m - \binom{m}{2}$ ekler ve bu $m = 1, 2$ için 1, $m = 3$ için 0'dır. $\{1\}$ kümesinin dört kopyası $4 - 6 = -2$ verir.
:::

::: solution exr:ie-menage
1. İpucu: kadınlar oturduktan sonra $n$ boş sandalye belirlenmiş olur. Kadınları masanın çevresinde $1, \dots, n$ diye numaralayın; öyle ki $i$ numaralı kadının iki yanındaki boş sandalyeler erkekler için $i$ ve $i + 1$ numaralı sandalyeler olsun. $i$ numaralı kadının kocası bu ikisinden hiçbirine oturamaz.
2. İpucu: $r$ noktalı bir doğru üzerinde $k$ ayrık komşu çift $\binom{r - k}{k}$ yolla seçilebilir: her çifti tek noktaya küçültün. Çember üzerinde, $\{2n, 1\}$ çiftinin kullanılıp kullanılmadığına göre ayırın ve $\binom{2n - k}{k} + \binom{2n - k - 1}{k - 1} = \frac{2n}{2n - k} \binom{2n - k}{k}$ toplamını alın.
3. İpucu: $\sigma(i) = i$ ve $\sigma(i) = i + 1$ biçiminde $2n$ yasak koşul vardır. Bunları bir çember üzerinde $\sigma(1) = 1$, $\sigma(1) = 2$, $\sigma(2) = 2$, $\sigma(2) = 3$ ve böyle devam eden sırayla yerleştirin. Bu çemberdeki iki komşu birlikte gerçekleşemez ve komşu olmayan $k$ koşuldan oluşan bir küme $(n - k)!$ permütasyon için geçerlidir. Seçilen her noktayı bir sonrakine bağlayarak bu kümeler, madde 2'deki $k$ ayrık komşu çiftten oluşan kümelere karşılık gelir. Sonra @thm:inclusion-exclusion kullanın. Değerler $U_3 = 1$, $U_4 = 2$, $U_5 = 13$ ve $M_4 = 2 \cdot 4! \cdot 2 = 96$ olur.
:::
