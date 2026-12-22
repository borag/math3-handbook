---
title: Çözümler
source: content/D1-discrete-mathematics/14-ramsey/solutions.md
source_hash: "27e3f408"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ram-party
1. $\{i, j\}$ ayrıtı, $i$ ve $j$ aynı paritedeyse kırmızıdır. Bu yüzden $\{1, 3, 5\}$ kırmızı bir üçgendir, $\{2, 4, 6\}$ da öyle.
2. Yedi kişiden herhangi altısını alın. @thm:r33 gereğince bu altı kişi arasında karşılıklı tanışan üç kişi ya da karşılıklı tanışmayan üç kişi vardır.
3. İki kırmızı ve iki mavi ayrıt.
:::

::: answer chk:ram-numbers
1. $R(3, 5) \le R(2, 5) + R(3, 4) \le 5 + 10 = 15$ ve $R(4, 5) \le R(3, 5) + R(4, 4) \le 15 + 20 = 35$.
2. $\binom{8}{4} = 70$. Tablo $43 \le R(5, 5) \le 46$ verir.
3. Bir $G$ çizgesinde ancak ve ancak tümleyeninde büyüklüğü $s$ olan bir bağımsız küme ya da büyüklüğü $t$ olan bir klik varsa büyüklüğü $s$ olan bir klik ya da büyüklüğü $t$ olan bir bağımsız küme vardır. Tümleyen alma, $n$ köşeli çizgeler üzerinde birebir örten bir fonksiyondur.
:::

::: answer chk:ram-colors
1. $R(3, 3, 2) = 6$. Bir ayrıt 3. renkteyse, bu 3. renkte bir $K_2$'dir. Aksi hâlde boyama yalnızca 1 ve 2 renklerini kullanır ve $R(3, 3) = 6$ köşe bir üçgeni zorunlu kılar. $K_5$ üzerinde @ex:ram-k5 içindeki boyamada bunların hiçbiri yoktur.
2. $R(3, 3, 3) \le R(3, R(3, 3)) = R(3, 6) = 18$, bu da @prop:ram-r333 ile verilen sınırdan bir fazladır.
3. $K_{16}$'nın bir köşesinin 15 ayrıtı vardır ve güvercin yuvası ilkesi aynı renkten yalnızca $\lceil 15/3 \rceil = 5$ ayrıt verir. Beş köşe, $R(3, 3) = 6$'dan azdır.
:::

::: answer chk:ram-erdos
1. $k = 4, 10, 20$ için blok sınırı $9, 81, 361$, sayma sınırı $4, 32, 1024$'tür. Sayma sınırı $k = 16$'dan itibaren daha büyüktür; orada $2^8 = 256 > 225 = 15^2$.
2. $K_4$'ün 6 ayrıtı ve $2^6 = 64$ boyaması vardır. Bunlardan ikisi dört köşeyi de tek renkli yapar: hepsi kırmızı ve hepsi mavi.
3. $n^k$ çarpanı $2^{-k^2/2}$'yi götürmelidir. $n \le 2^{k/2}$ ile $n^k \le 2^{k^2/2}$ olur. $n = 2^k$ ile $n^k = 2^{k^2}$ çok büyüktür.
:::

::: answer chk:ram-schur
1. 1, $A$ sınıfında olsun. $1 + 1 = 2$ olduğu için 2 öbür $B$ sınıfındadır ve $2 + 2 = 4$ olduğu için 4 $A$'dadır. 3 $A$'da olsaydı $1 + 3 = 4$ de $A$'da olurdu, yani 3 $B$'dedir. Şimdi $1 + 4 = 5$ yüzünden $5 \in A$ olamaz, $2 + 3 = 5$ yüzünden de $5 \in B$ olamaz.
2. @ex:ram-schur-check örneğine bakın. `SumFree` fonksiyonu aynı cevabı verir.
3. $x \equiv y \equiv 1 \pmod 3$ ise $x + y \equiv 2 \pmod 3$ olur.
:::

::: answer chk:ram-infinite
1. İspat sonsuz sayıda adım atar. Her adımda yeni bir köşeye ve sonsuz bir parçaya ihtiyaç vardır ve sonsuz güvercin yuvası ilkesi yalnızca sonsuz bir kümeye uygulanır. Sonlu ve boş olmayan bir $X_{i-1}$, birkaç adım sonra yalnızca boş parçalar verebilirdi.
2. Çift sayılar sonsuz bir kırmızı küme oluşturur. Sonsuz bir mavi küme yoktur: herhangi üç sayıdan ikisi aynı paritedendir, bu yüzden bir mavi kümenin en çok 2 elemanı vardır.
3. Mavi sayılar $3, 4, 7, 8$'dir. Bunların ikilileri $5, 11, 13, 10, 12, 9$ üçüncü terimlerini zorunlu kılar ve bunların hiçbiri mavi değildir.
:::

## Alıştırmalar

::: solution exr:ram-small-values
1. $n = R(s', t')$ olsun. $K_n$'nin her boyamasında kırmızı bir $K_{s'}$ ya da mavi bir $K_{t'}$ vardır ve bunlar kırmızı bir $K_s$ ya da mavi bir $K_t$ içerir. Yani $R(s, t) \le n$.
2. Bir blok içindeki ayrıtları kırmızıya, bloklar arasındaki ayrıtları maviye boyayın. Kırmızı bir klik tek bir bloğun içindedir, bu yüzden en çok $s - 1$ köşesi vardır. Mavi bir kliğin köşeleri farklı bloklardadır, bu yüzden en çok $t - 1$ köşesi vardır. Yani $K_{(s-1)(t-1)}$'nin iyi bir boyaması vardır.
3. $R(3, 5) \le R(2, 5) + R(3, 4) = 5 + 9 = 14$ ve madde 2, $R(3, 5) > 8$ verir. Tablo $R(3, 5) = 14$ verir, yani burada indirgeme bağıntısı kesindir.
:::

::: solution exr:ram-petersen
1. Dış ve iç ayrıtlar, üçgeni olmayan, uzunluğu 5 olan iki döngü oluşturur. Her iç köşenin dışarıda bir komşusu vardır, bu yüzden bir üçgen iki dış köşe ve bir iç köşe içeremez. Aynısı bir dış ve iki iç köşe için de geçerlidir.
2. $\{0, 2, 8, 9\}$.
3. Dış köşeler bir $C_5$ döngüsü oluşturur ve $C_5$'te bir bağımsız kümenin en çok 2 köşesi vardır. Aynısı iç köşeler için de geçerlidir.
4. Boyamada kırmızı üçgen de mavi $K_5$ de yoktur, yani $R(3, 5) > 10$.
:::

::: solution exr:ram-schur-small
1. $\{1, 4\}$, $\{2, 3\}$ ve $\{5, 6, 7, 8\}$.
2. 2'nin kuvvetleri toplamsız değildir, çünkü $1 + 1 = 2$. 3'ün kuvvetleri toplamsızdır: $3^a + 3^a = 2 \cdot 3^a$ sayısı 3'ün kuvveti değildir ve $a < b$ için $3^a + 3^b = 3^a (1 + 3^{b-a})$ olup $1 + 3^{b-a} > 1$ sayısı 3'e bölünmez.
3. İki elemanının toplamı en az $2n + 2$'dir.
:::

::: solution exr:ram-infinite-examples
1. 3'ün katları sonsuz bir kırmızı küme oluşturur. Bir mavi kümenin elemanları 3 modülünde farklı sınıflardadır, bu yüzden en çok 3 elemanı vardır.
2. Çift sayılar sonsuz bir mavi küme oluşturur, çünkü iki farklı çift sayının toplamı çifttir ve en az 6'dır. Kırmızı bir kümenin en çok 2 elemanı vardır, çünkü herhangi üç sayıdan ikisinin toplamı çifttir ve en az 4'tür.
3. $1, 10, 100, \dots$ sayıları sonsuz bir mavi küme oluşturur. Kırmızı bir küme, basamak sayısı sabit olan sayılar arasında kalır, bu yüzden sonludur.
:::

::: solution exr:ram-binomial-bound
1. $R(3, t) \le \binom{t + 1}{2} = t(t + 1)/2$.
2. Sınırlar $10$, $15$ ve $21$'dir; gerçek değerler ise $9$, $14$ ve $18$'dir.
3. Pascal üçgeninin $2m$. satırında toplamı $4^m$ olan $2m + 1$ eleman vardır ve $\binom{2m}{m}$ bunların en büyüğüdür. Yani $\binom{2m}{m} \ge 4^m / (2m + 1)$. $m = k - 1$ ile @eq:ram-binomial sınırı en az $4^{k-1} / (2k - 1)$ olur. $c < 4$ için $4^{k-1} / ((2k - 1) c^k)$ bölümü sınırsız büyür, bu yüzden binom sınırı $c^k$'nin hiçbir sabit katından küçük ya da ona eşit değildir.
:::

::: solution exr:ram-multicolor-bound
1. $r = 1$ için $R_1(3) = 3 = 3 \cdot 1!$. $r \ge 2$ için tümevarım hipotezi $R_r(3) \le r (3 (r - 1)! - 1) + 2 = 3 \cdot r! - r + 2 \le 3 \cdot r!$ verir.
2. $R_4(3) \le 4 \cdot 16 + 2 = 66 < 72 = 3 \cdot 4!$ ve $R_5(3) \le 5 \cdot 65 + 2 = 327 < 360 = 3 \cdot 5!$.
3. Madde 1 gereğince $N = R_r(3) - 1 \le 3 \cdot r! - 1$. $\{1, \dots, 3 \cdot r! - 1\}$ kümesinin bir boyaması $\{1, \dots, N\}$ kümesini de boyar ve orada @thm:schur uygulanır.
:::

::: solution exr:ram-erdos-small
1. $\binom{6}{4} = 15 < 32$ ve $\binom{7}{4} = 35 > 32$. Yani $n = 6$ ve ispat $R(4, 4) > 6$ verir. Bu $2^2 = 4$'ten iyidir ama 18'den çok uzaktır.
2. Çarpan $\binom{n}{5} / 512$'dir. $\binom{11}{5} = 462$ ve $\binom{12}{5} = 792$ olduğundan en büyük $n$ 11'dir ve $R(5, 5) > 11$ olur; $2^{2.5} \approx 5.7$ ile karşılaştırın.
3. Çarpan en çok $\frac{n^k}{k!} 2^{1 - k(k-1)/2} \le 2 \bigl(n e \, 2^{-(k-1)/2} / k\bigr)^k$ kadardır. $n \le k \, 2^{k/2} / (2e)$ için taban en çok $\sqrt{2} / 2$'dir, bu yüzden $k \ge 3$ için çarpan en çok $2 \cdot 2^{-k/2} < 1$ olur. Yani $R(k, k) > \lfloor k \, 2^{k/2} / (2e) \rfloor$ ve ispattaki gibi $R(k, k) > k \, 2^{k/2} / (2e)$. Bu, @thm:erdos-lower-bound sınırını $k$ ile büyüyen $k / (2e)$ çarpanı kadar iyileştirir ama $\sqrt{2}$ tabanını değiştirmez.
:::

::: solution exr:ram-sum-free-size
1. $m - a \in A$ ise $a + (m - a) = m$ olur ve üç sayı da $A$'dadır.
2. $A$ kümesi ile $a < m$ için $m - a$ sayılarının kümesi, $\{1, \dots, m\}$ kümesinin ayrık alt kümeleridir ve sırasıyla $|A|$ ve $|A| - 1$ elemanı vardır. Yani $2|A| - 1 \le m \le N$.
3. $\{1, 3, 5\}$ ve $\{3, 4, 5\}$.
:::

::: solution exr:ram-search
1. `Search(8, 3, 4)` bir boyama bulur, `Search(9, 3, 4)` hiç bulamaz, yani $R(3, 4) = 9$; iki çağrı en çok birkaç saniye sürer. `Search(13, 3, 5)` sunucumuzda bir dakikadan kısa sürede bir boyama bulur, yani $R(3, 5) > 13$. @exr:ram-small-values sınırıyla $R(3, 5) = 14$.
2. Kural, $d$ ve $-d$ sayılarının birlikte kare olmasını ister. $-1 \equiv 16 = 4^2 \pmod{17}$ olduğundan, $d$ kare ise $-d = (-1) \cdot d$ sayısı da karedir.
3. `IsGood(Paley(17), 4, 4)` `true` döndürür, yani $R(4, 4) > 17$. $R(4, 4) \le R(3, 4) + R(4, 3) = 18$ ile bu $R(4, 4) = 18$ verir.
:::

::: solution exr:ram-lean
1. $\{i, j\}$ ayrıtı, $j - i \equiv \pm 1 \pmod 5$ ise kırmızıdır. Tek renkli bir üçgenin üç ayrıtı aynı değerdedir ve `decide` bütün $125$ üçlüyü kontrol eder:

```lean
def pent (i j : Fin 5) : Bool :=
  (j.val + 5 - i.val) % 5 == 1 || (i.val + 5 - j.val) % 5 == 1

theorem pent_no_mono : ∀ a b c : Fin 5, a ≠ b → b ≠ c → a ≠ c →
    ¬ (pent a b = pent b c ∧ pent b c = pent a c) := by
  decide
```

2. @fig:schur-coloring içindeki üç sınıfa 0, 1 ve 2 renkleri verilir ve `decide` $x, y \le 13$ ikililerini kontrol eder:

```lean
def schurColor (n : Nat) : Nat :=
  if n = 1 ∨ n = 4 ∨ n = 10 ∨ n = 13 then 0
  else if n = 2 ∨ n = 3 ∨ n = 11 ∨ n = 12 then 1
  else 2

theorem schur_13 : ∀ x y : Fin 14, 1 ≤ x.val → 1 ≤ y.val → x.val + y.val ≤ 13 →
    ¬ (schurColor x.val = schurColor y.val ∧ schurColor y.val = schurColor (x.val + y.val)) := by
  decide
```

3. `decide` ile $R(4, 5) \le 25$ ispatı, $K_{25}$'in bütün boyamalarını kontrol ederdi. Bunlardan $2^{300}$ tane vardır, yani çok fazla. $R(4, 5) = 25$'in bilgisayarlı ispatı, işi azaltmak için simetriyi ve akıllı aramayı kullandı.
:::

::: solution exr:ram-infinite-monotone
1. $i < j$ olan $\{i, j\}$ ikilisini, $a_i < a_j$ ise kırmızıya, $a_i \ge a_j$ ise maviye boyayın. @prop:ramsey-infinite-pairs gereğince sonsuz tek renkli bir $H$ kümesi vardır. $H$'yi artan sırayla sıralayın. $H$ kırmızıysa, indisleri $H$'de olan terimler kesin artar. $H$ maviyse artmazlar.
2. Üç renk kullanın: $a_i < a_j$, $a_i > a_j$ ve $a_i = a_j$. Tek renkteki sonsuz bir küme, kesin artan, kesin azalan ya da sabit bir alt dizi verir.
3. $a_n = -n$.
:::

::: hint exr:ram-r34
1. $v$'nin 4 kırmızı ayrıtı varsa, dört uç köşe arasında kırmızı ayrıt yoktur, yoksa $v$ ile kırmızı bir üçgen oluşur; yani bunlar mavi bir $K_4$'tür. $v$'nin 6 mavi ayrıtı varsa, @thm:r33 gereğince altı uç köşe kırmızı bir üçgen ya da mavi bir üçgen içerir ve $v$ ile mavi bir üçgen, mavi bir $K_4$ olur.
2. Her köşenin $8 = 3 + 5$ ayrıtı vardır, bu yüzden tam 3 kırmızı ayrıtı vardır. Kırmızı çizgenin derecesi 3 olan 9 köşesi olurdu ve derecelerin toplamı olan $27$ tek sayıdır.
3. Kırmızı ayrıtların farkları $1$, $4$ ve $7$'dir. Bir üçgen, 8 modülünde toplamı $0$ olan üç fark ister ve $1, 4, 7$'den hiçbir üçü bunu sağlamaz. Mavi ayrıtların farkları $2, 3, 5, 6$'dır. Mavi bir $K_4$ için ikili farkları $\{2, 3, 5, 6\}$ içinde olan dört köşe gerektiğini kontrol edin ya da `IsGood(Circulant(8, []int{1, 4, 7}), 3, 4)` çalıştırın.
4. $a = R(s - 1, t)$ ve $b = R(s, t - 1)$ olsun ve $K_{a+b-1}$'in iyi bir boyamasını alın. Madde 1'deki gibi her köşenin tam $a - 1$ kırmızı ayrıtı vardır. $a - 1$ sayısı ve köşe sayısı $a + b - 1$ ikisi de tek sayıdır, bu yüzden kırmızı derecelerin toplamı da tek sayıdır.
:::

::: hint exr:ram-goodman
$r(5 - r)$ çarpımı en çok $2 \cdot 3 = 6$'dır. En çok $6 \cdot 6 = 36$ karma açı vardır ve tek renkli olmayan her üçgenin bunlardan ikisi vardır, bu yüzden böyle üçgenler en çok 18 tanedir. Madde 4 için $K_{3,3}$'ün ayrıtlarını kırmızıya, öbür ayrıtları maviye boyayın. Kırmızı çizge iki parçalıdır ve üçgeni yoktur, mavi ayrıtlar ise iki ayrık üçgen oluşturur.
:::

::: hint exr:ram-vdw-9
Bir boyamada tek renkli bir dizi olmadığını varsayın ve 4 ile 6'ya bakın. Aynı renktelerse $2, 4, 6$, $4, 5, 6$ ve $4, 6, 8$ yüzünden $2$, $5$ ve $8$ öbür renktedir; ama $2, 5, 8$ bir aritmetik dizidir. Yani 4 ve 6 farklı renktedir. $x \mapsto 10 - x$ dönüşümü 4 ile 6'nın yerini değiştirir ve 5'i korur, bu yüzden 4 ve 5'in kırmızı, 6'nın mavi olduğunu varsayabilirsiniz. Sonra zorunlu renkleri izleyin: 3 mavi, 9 kırmızı, 1 mavi, 2 kırmızı, 8 mavi, 7 kırmızıdır ve $5, 7, 9$ kırmızı bir dizidir.
:::

::: hint exr:ram-r333
1. $\mathbb{F}_{16}$ içinde $1 + 1 = 0$, yani $x - y = y - x$.
2. $g^i C$ renginde bir $x, y, z$ üçgeni, $C$ içinde $a + b = (x - z)/g^i \in C$ olan $a = (x - y)/g^i$ ve $b = (y - z)/g^i$ verir. Tersine, $a, b, a + b \in C$ ise $C$ renginde $0, b, a + b$ üçgeni oluşur.
3. $\mathbb{F}_{16}$'yı, $\alpha^4 = \alpha + 1$ modülünde $\mathbb{F}_2$ üzerinde derecesi en çok 3 olan polinomlar olarak yazın. Küpler $1$, $\alpha^3$, $\alpha^3 + \alpha^2$, $\alpha^3 + \alpha$ ve $\alpha^3 + \alpha^2 + \alpha + 1$'dir. Bunları ikişer ikişer toplayın ve hiçbir toplamın bu listede olmadığını kontrol edin.
:::
