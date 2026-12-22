---
title: "Çözümler"
source: content/D4-probabilistic-method/05-local-lemma/solutions.md
source_hash: "98d945e7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:lll-opening
1. Ayrıt olmadığında her $J_i$, $[n] \setminus \{i\}$'dir. Olaylar karşılıklı bağımsızsa @prop:cp-independent-complements gereğince $\mathbb{P}(A_i \cap \bigcap_{j \in K} C_j) = \mathbb{P}(A_i) \prod_{j \in K} \mathbb{P}(C_j) = \mathbb{P}(A_i) \, \mathbb{P}(\bigcap_{j \in K} C_j)$ olur. Tersine, her $A_i$ ötekilerden karşılıklı bağımsızsa, $T = \{i_1, \dots, i_r\}$ için $\mathbb{P}(\bigcap_{j \in T} A_j) = \mathbb{P}(A_{i_1}) \, \mathbb{P}(\bigcap_{j \in T \setminus \{i_1\}} A_j)$ elde ederiz ve $r$ üzerinden tümevarım çarpımı verir.
2. $A_1$ üst satırın olayıdır. Üst satırın iki sütunla ve köşegenle ortak noktası vardır, başka hiçbir satırla ortak noktası yoktur. Demek ki $A_1$, $\{A_2, A_6\}$'dan karşılıklı bağımsızdır.
3. Dört ayrıt sınırdaki 8 noktayı örter ve ardışık ayrıtların ortak bir köşe noktası vardır. Demek ki dördünün de tek renkli olması, ancak ve ancak 8 nokta aynı renkteyse olur; bunun olasılığı $2 \cdot 2^{-8} = 2^{-7}$'dir. Çarpım $(1/4)^4 = 2^{-8}$'dir, yani bunun yarısıdır. Olaylar karşılıklı bağımsız değildir.
:::

::: answer chk:lll-statement
1. Birleşim sınırı $100/40 < 1$ olmasını gerektirir, oysa $100/40 = 2.5$'tir, dolayısıyla bunu göstermez. @cor:lll-symmetric, $e \cdot (1/40) \cdot 9 \le 1$ olmasını gerektirir ve $9e/40 \approx 0.61$'dir, dolayısıyla uygulanır.
2. (b)'nin ispatında $1 - x_j$ çarpanlarına böler; bunların pozitif olması gerekir. Aynı çarpanlar (a)'da $\mathbb{P}(C_S) > 0$ verir ve böylece (b)'deki koşullu olasılıklar tanımlıdır. Son satır bunu, @eq:lll-product içindeki kesin eşitsizlik için kullanır.
3. O zaman $\mathbb{P}(A \cup B) = 0.6$, dolayısıyla $\mathbb{P}(A \cap B) = 0$ olur. Eşit olasılıklı 10 nokta, $A = \{1, 2, 3\}$ ve $B = \{4, 5, 6\}$ alın. Eşit $x$ ağırlıklarıyla koşul $0.3 \le x (1 - x)$'tir, ama $x (1 - x) \le 1/4$'tür. Demek ki $\mathbb{P}(A^c \cap B^c) = 0.4$ olduğu hâlde @thm:lll-general hiçbir şey vermez.
:::

::: answer chk:lll-property-b
1. $e(d + 1) \le 32$, $d + 1 \le 11.77$ demektir, dolayısıyla $d \le 10$ olur.
2. Tümce, $k$ literalinin her biri yanlış olduğunda ihlal edilir. Her literal $1/2$ olasılıkla yanlıştır ve $k$ değişken birbirinden farklıdır, bu yüzden bu olaylar bağımsızdır. $x_1$ ve $\neg x_1$'i içeren bir tümce her zaman doğrudur, bu yüzden silinebilir.
3. Birleşim sınırı $2^{4} = 16$'dan az ayrıt gerektirir, bu yüzden @thm:fmm-property-b-lower uygulanmaz. @thm:lll-property-b, $e \cdot 5 \approx 13.6 \le 16$ olmasını gerektirir, bu yüzden uygulanır.
:::

::: answer chk:lll-ramsey
1. $k = 4$ ve $n \ge 4$ için $\binom{n}{2} \ge 6$'dır, bu yüzden @eq:lll-ramsey eşitsizliğinin sol tarafı en az $e \cdot 37 \cdot 2^{-5} \approx 3.1 > 1$'dir.
2. $N = \binom{n}{k}$ tane $B_S$ olayı vardır ve her olayın komşuları bunların hemen hemen hepsidir. $(1 - z)^N$ çarpanı $e^{-zN}$'ye yakındır, bu yüzden ancak $z$, $1/N$ mertebesinde ya da daha küçük olduğunda 0'dan uzak kalır. $B_S$ olayları o kadar nadirdir ki bu küçük ağırlık yine de yeterlidir.
3. Farkı $r$ olan bir dizinin $n - (k - 1) r$ olası ilk terimi vardır. $R = \lfloor (n - 1)/(k - 1) \rfloor$ ile dizilerin sayısı $f(R) = R n - (k - 1) R (R + 1)/2$'dir. Gerçek bir $R$'nin fonksiyonu olarak $f$, en büyük değerini $R = n/(k - 1) - 1/2$'de alır ve bu en büyük değer $(n - (k - 1)/2)^2/(2(k - 1)) = n^2/(2(k - 1)) - n/2 + (k - 1)/8$'dir. $n > (k - 1)/4$ için bu $n^2/(2(k - 1))$'den küçüktür. Demek ki tek renkli dizilerin beklenen sayısı $n^2 2^{1 - k}/(2(k - 1)) = n^2/((k - 1) 2^k)$'den küçüktür. $n = \lfloor \sqrt{(k - 1) 2^k} \rfloor$ için 1'den küçüktür, bu yüzden $[n]$'nin tek renkli dizi içermeyen bir boyaması vardır ve $W(k) > n$ olur. $W(k)$ bir tam sayı olduğundan $W(k) > \sqrt{(k - 1) 2^k}$ olur.
:::

::: answer chk:lll-colorings
1. $|L(v)| \ge 6e \approx 16.3$ olmalıdır, bu yüzden 17 renkli listeler yeterlidir.
2. Yay silmek giriş derecelerini büyütmez ve her çıkış derecesini tam olarak $\delta$ yapabilir. Küçük çizgenin bir döngüsü $D$'nin de bir döngüsüdür.
3. İki olay da $u$'nun rengine bağlıdır. $\delta = 1$, $N^+(v) = \{u\}$ ve $N^+(u) = \{v\}$ ise $A_v$ ve $A_u$, olasılığı $1/2$ olan aynı “$u$ ve $v$ aynı renktedir” olayıdır ve $\mathbb{P}(A_v \cap A_u) = 1/2 \ne 1/4$ olur.
:::

::: answer chk:lll-moser-tardos
1. $x_i = 1/21$ ile @eq:lll-moser-tardos sınırı, yeniden örneklemelerin beklenen sayısı için $5000 \cdot (1/21)/(20/21) = 5000/20 = 250$'dir.
2. $A_4$, $A_3$ köküne yakındır, bu yüzden adım 7, kökün derinlik 1'deki bir çocuğu olur. Ağacın geri kalanı da değişir: adım 4 artık bu yeni köşenin altına, derinlik 2'ye gider.
3. $i \in \Gamma(i) \cup \{i\}$ olduğundan iki eşit etiket yakındır. 2. olgu gereğince aynı derinlikteki köşelerin etiketleri yakın değildir.
:::

::: answer chk:lll-beyond
1. İki hücre için olan bir olay, kendinden uzaktaki olaylardan karşılıklı bağımsız değildir, bu yüzden olayların bir bağımlılık çizgesi herhangi iki olayı birleştirmek zorundadır. Böyle bir çizgenin derecesi fazlasıyla büyüktür.
2. Evet: $(100 - 1)/(4e) \approx 9.1 \ge 9$.
3. Rastgele bir permütasyonun $\pi(1), \dots, \pi(n)$ değerleri bağımsız değişkenler değildir ve @def:lll-resampling bağımsız değişkenler gerektirir.
:::

## Çözümler ve ipuçları

::: solution exr:lll-symmetric-numbers
Burada $e \cdot 101/2^9 \approx 0.536 \le 1$'dir. Teorem $d + 1 \le 2^9/e \approx 188.4$ olmasına, yani $d \le 187$ olmasına izin verir. $k = 11$ için $d + 1 \le 2^{10}/e \approx 376.7$, yani $d \le 375$ olur.
:::

::: solution exr:lll-3sat-dependencies
@eq:lll-ksat, $e(d + 1) \le 8$ olmasını ister, dolayısıyla $d + 1 \le 2.94$ ve $d \le 1$ olur. Her tümcenin en çok bir başka tümceyle ortak değişkeni varsa, tümceler bir ya da iki tümcelik gruplara ayrılır ve farklı grupların ortak değişkeni yoktur. Bir tümce için literallerinden birini doğru yapın. İki tümce $C$ ve $C'$ için $C$'nin bir literalini doğru yapın. Bu, bir değişkeni sabitler; $C'$'nün ise üç farklı değişkeni vardır, bu yüzden literallerinden biri serbest bir değişken üzerindedir; onu doğru yapın. Farklı gruplar için yapılan seçimler birbirini etkilemez.
:::

::: solution exr:lll-union-fails
Birleşim sınırı $m \, 2^{1 - k} < 1$ olmasını gerektirir, ama $m \, 2^{1 - k} \ge 1$'dir. Yerel lemma için $e (2^{k - 3} + 1) \le 2^{k - 1}$ eşitsizliği $e (1/4 + 2^{1 - k}) \le 1$ demektir ve $k \ge 5$ için sol taraf en çok $e (1/4 + 1/16) \approx 0.85$'tir. $d = 2^{k - 2}$ için $e (2^{k - 2} + 1)/2^{k - 1} > e/2 > 1$ elde ederiz.
:::

::: solution exr:lll-ramsey-numbers
Doğrudan bir arama, $k = 10$ için $n = 96$ ve $k = 20$ için $n = 7739$ verir. @ex:lll-ramsey-twenty örneği 104 ve 7753 verir. $\binom{k}{2} \binom{n}{k - 2}$ sayımı, verilen kümeyle $i$ ortak köşesi olan bir kümeyi $\binom{i}{2}$ kez sayar. Demek ki kesin $d$'den büyüktür ve en büyük $n$ daha küçüktür.
:::

::: solution exr:lll-even-cycle-regular
Koşul $e (\delta^2 + 1) 2^{-\delta} \le 1$'dir. $\delta = 8$ için sol taraf $e \cdot 65/256 \approx 0.69$'dur. $\delta = 7$ için $e \cdot 50/128 \approx 1.06$'dır ve $\delta = 1, \dots, 6$ için değerler $2.72$, $3.40$, $3.40$, $2.89$, $2.21$ ve $1.57$'dir. Demek ki en küçük $\delta$ 8'dir.
:::

::: solution exr:lll-erdos-lovasz-condition
$d \ge 1$ olduğundan $p \le 1/4$ ve $x = 2p \le 1/2 < 1$ olur. Her $\Gamma(i)$'nin en çok $d$ elemanı vardır, bu yüzden Bernoulli eşitsizliği gereğince
$$ x \prod_{j \in \Gamma(i)} (1 - x) \ge 2p (1 - 2p)^d \ge 2p (1 - 2pd) \ge 2p \cdot \frac{1}{2} = p \ge \mathbb{P}(A_i) . $$
Demek ki @eq:lll-general sağlanır ve @thm:lll-general iddiayı verir.
:::

::: solution exr:lll-property-b-degree
Bir ayrıtın $k$ köşesinin her biri en çok $\Delta - 1$ başka ayrıttadır, bu yüzden her ayrıt en çok $k(\Delta - 1)$ başka ayrıtla kesişir. @thm:lll-property-b teoremini $d = k (\Delta - 1)$ ile uygulayın. $k = 10$ için koşul $10 \Delta - 9 \le 512/e \approx 188.4$'tür, dolayısıyla $\Delta \le 19$ olur.
:::

::: solution exr:lll-ksat-variable-degree
Her değişken en çok $\ell \le 2^k/(ek)$ tümcede geçsin. Bir tümcenin $k$ değişkeninin her biri en çok $\ell - 1$ başka tümcededir, bu yüzden $d \le k (\ell - 1)$ olur. O zaman $e (d + 1) \le e \, k \ell \le 2^k$ olur ve @thm:lll-ksat uygulanır. $k = 2$ ve $k = 3$ için $2^k/(ek)$ sınırı 1'den küçüktür, bu yüzden hiçbir değişken geçmez ve formülün hiç tümcesi yoktur; formül sağlanabilirdir.
:::

::: solution exr:lll-vdw-colors
$n$, sağ taraftaki tam sayı olsun; $[n]$'yi $r$ renge, bağımsız olarak ve düzgün dağılımla boyayın. Bir dizi $r \cdot r^{-k} = r^{1 - k}$ olasılıkla tek renklidir. @prop:lll-van-der-waerden önermesinin ispatındaki sayım renklere bağlı değildir, bu yüzden $d + 1 < k^2 n/(k - 1)$ olur ve
$$ e \, r^{1 - k} (d + 1) < \frac{e k^2 n}{r^{k - 1} (k - 1)} \le 1 . $$
@cor:lll-symmetric, $[n]$'nin tek renkli $k$ terimli dizi içermeyen bir boyamasını verir.
:::

::: solution exr:lll-sharpness
$[d + 1]$ üzerinde düzgün dağılımı ve $A_i = \{i\}$ olaylarını alın. $[d + 1]$ üzerindeki tam çizge, olayların, en büyük derecesi $d$ olan bir bağımlılık çizgesidir ve $\mathbb{P}(A_i) = 1/(d + 1)$'dir. Olaylardan biri her zaman gerçekleşir, ama $p (d + 1) = 1$'dir. Demek ki $p (d + 1) \le 1$ koşulu yeterli değildir.
:::

::: solution exr:lll-resample-compute
`examples/D4/locallemma/locallemma_test.go` içindeki `TestResampleScan` testi bu hesabı yapar. Her $m$ için `RandomHypergraph(2m, m, 8, 6, rng)` ve `rand.NewPCG(m, 0)` üreteciyle bir hiperçizge kurar. `ColorHypergraph` fonksiyonunu 1-100 tohumları için `rand.NewPCG(seed, 0)` üreteçleriyle çalıştırır. $d \le 40$ olduğunu, dolayısıyla $e \cdot 2^{-7} (d + 1) \le e \cdot 41/128 \approx 0.87 \le 1$ olduğunu, her boyamanın uygun olduğunu ve ortalamanın $m/d$'nin altında kaldığını kontrol eder. Çıktı şöyledir.

| $m$ | $d$ | ortalama | $m/128$ | $m/d$ |
| --- | --- | --- | --- | --- |
| 100 | 34 | 0.90 | 0.78 | 2.94 |
| 200 | 35 | 1.77 | 1.56 | 5.71 |
| 400 | 37 | 3.08 | 3.13 | 10.81 |
| 800 | 38 | 6.34 | 6.25 | 21.05 |
| 1600 | 40 | 13.71 | 12.50 | 40.00 |

Ortalama, başlangıçtaki tek renkli ayrıtların beklenen sayısı olan $m/128$'e yakındır ve sınırın yaklaşık üçte biridir. @fig:lll-resample-count Python'un rastgele sayılarını kullanır, bu yüzden hiperçizgeleri ve ortalamaları biraz farklıdır.
:::

::: solution exr:lll-lean-exp
Mathlib'de `Real.one_sub_le_exp_neg` vardır. $x = -1/d$ ile $1 + 1/d \le e^{1/d}$ verir. İki taraf da pozitiftir, bu yüzden $d$'inci kuvvetler sırayı korur ve $(e^{1/d})^d = e$ olur.

```lean
import Mathlib.Analysis.Complex.Exponential

open Real

example (x : ℝ) : 1 - x ≤ exp (-x) :=
  one_sub_le_exp_neg x

example (d : ℕ) (hd : 0 < d) : (1 + 1 / (d : ℝ)) ^ d ≤ exp 1 := by
  have h : 1 + 1 / (d : ℝ) ≤ exp (1 / d) := by
    simpa using one_sub_le_exp_neg (-(1 / (d : ℝ)))
  calc (1 + 1 / (d : ℝ)) ^ d ≤ exp (1 / d) ^ d := by gcongr
    _ = exp 1 := by
      rw [← exp_nat_mul]
      congr 1
      field_simp
```

Kod, Lean 4.36.0 ve Mathlib ile kontrol edildi.
:::

::: hint exr:lll-conditional
$R = [n] \setminus T$ olsun ve @thm:lll-general teoreminin ispatındaki gibi $C_S$ yazın. O zaman $\mathbb{P}(B \mid C_{[n]}) \le \mathbb{P}(B \cap C_R)/\mathbb{P}(C_{[n]}) = \mathbb{P}(B) \, \mathbb{P}(C_R)/\mathbb{P}(C_{[n]})$ olur. $\mathbb{P}(C_{[n]} \mid C_R)$'yi çarpma kuralıyla ve ispatın (b) önermesiyle alttan sınırlayın.
:::

::: hint exr:lll-list-coloring-resampling
@thm:lll-list-coloring teoreminin ispatındaki olayları, $\ell = \lceil 2ed \rceil$ renge kısaltılmış listelerle kullanın. En çok $n \ell d/2$ olay vardır ve her birinin en çok $D = 2\ell d - 2$ komşusu vardır. $x_i = 1/(D + 1)$ ile @eq:lll-moser-tardos, yeniden örneklemelerin beklenen sayısı için en çok $(n \ell d/2)/D$ verir ve $\ell d \ge 2$ olması $D \ge \ell d$ verir.
:::

::: hint exr:lll-even-cycle-mod-k
Köşeleri $\mathbb{Z}_k$ ile boyayın ve $A_v$, $v$'nin hiçbir çıkış komşusunun $c(v) + 1$ renginde olmaması olayı olsun. Bunun olasılığı $(1 - 1/k)^\delta$'dır ve @prop:lll-even-cycle önermesinin ispatındaki bağımlılık çizgesi hâlâ işe yarar. Hiçbir $A_v$ gerçekleşmezse, rengin 1 arttığı yaylar boyunca yürüyün. Bu yürüyüşün bir döngüsünün uzunluğu $k$ ile bölünür.
:::

::: hint exr:lll-witness-path
Başka olay yoktur, bu yüzden $\tau(t)$, $A$ etiketli $t$ köşeden oluşan bir yoldur. Her yeniden örnekleme yeni değerler çeker, bu yüzden yeniden örneklemelerin $N$ sayısı için $\mathbb{P}(N \ge r) = p^r$ ve $\mathbb{E} N = p/(1 - p)$ olur. $x = p$ ile @eq:lll-general koşulu sağlanır ve $x/(1 - x)$ sınırı aynıdır. Ayrık değişkenler üzerindeki iki olay için birinin yeniden örneklemeleri ötekini değiştirmez ve sınır yine kesindir.
:::

::: hint exr:lll-erdos-lovasz-paper
@exr:lll-erdos-lovasz-condition alıştırmasındaki $4 p d \le 1$ biçimi, $p = 2^{1 - k}$ ile $d \le 2^{k - 3}$ verir. @thm:lll-property-b, $d \le 2^{k - 1}/e - 1$ değerlerine izin verir; bu, ötekinin yaklaşık $4/e$ katıdır.
:::

::: hint exr:lll-moser-tardos-paper
@lem:lll-witness-tree ve @thm:lll-moser-tardos ispatları kuralı kullanmaz, yalnızca kuralın gelecekteki çekilişlere bakmadığını kullanır. Paralel biçimde her tur, gerçekleşen olaylardan oluşan ve hiçbir ikisi yakın olmayan maksimal bir kümeyi yeniden örnekler. $t$ turunda yeniden örneklenen bir olayın, derinliği en az $t - 1$ olan bir tanık ağacı olduğunu gösterin. O zaman biraz pay bırakan bir koşul, derinliği büyük olan ağaçları olasılıksız kılar.
:::
