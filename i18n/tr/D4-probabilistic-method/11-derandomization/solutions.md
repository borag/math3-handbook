---
title: "Çözümler"
source: content/D4-probabilistic-method/11-derandomization/solutions.md
source_hash: "cfb7bc98"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:drnd-opening
1. Burada $m = 3$'tür ve iki adımdan sonra $c_2 = 0$ ve $e_2 = 1$'dir. Dolayısıyla koşullu beklenen değer $0 + (3 - 1)/2 = 1$'dir.
2. $v_1$, 0 tarafına, $v_2$, 1 tarafına gider. $v_3$ her iki tarafta birer yerleştirilmiş komşu görür; bu bir eşitliktir, bu yüzden 0 tarafına gider. Kesimin 2 ayrıtı vardır: $v_1 v_2$ ve $v_2 v_3$. Bir üçgenin hiçbir kesiminin 3 ayrıtı yoktur, çünkü o zaman üç köşenin üç farklı tarafı olması gerekirdi; dolayısıyla en iyisi 2'dir.
3. Son adımdan sonra bütün taraflar sabittir, dolayısıyla koşul tek bir sonuçta sağlanır ve $X$ onun üzerinde bir tek değer alır. @eq:drnd-cut-mean eşitliğinde $e_n = m$'dir, dolayısıyla beklenen değer $c_n$, yani kesimin büyüklüğüdür.
:::

::: answer chk:drnd-conditional
1. $(11/4 + 7/2)/2 = (11/4 + 14/4)/2 = 25/8$.
2. En az $(1 - 1/4) \cdot 3 = 9/4$, dolayısıyla sayım bir tam sayı olduğundan en az 3 tümce. Demek ki 3 tümcenin hepsini sağlar.
3. Sınır $\binom{4}{3} 2^{1 - 3} = 1$'dir. Algoritma en çok 1 tek renkli üçgen olmasını güvence altına alır.
:::

::: answer chk:drnd-games
1. Her birinde 6 ayrıt olan $\binom{5}{4} = 5$ kazanma kümesi vardır, dolayısıyla $\Phi_0 = 5/64 < 1/2$'dir. Teorem uygulanır ve Bozan kazanır.
2. İki kümenin her birinin 2 serbest noktası vardır: $y$ ve bir başkası. Dolayısıyla $w(y) = 1/4 + 1/4 = 1/2$'dir.
3. Bir tur, Bozan'ın bir hamlesini Yapan'ın bir sonraki hamlesiyle eşler. Yapan'ın ilk hamlesinden önce Bozan'ın bir hamlesi yoktur, dolayısıyla bu hamle, bedelini karşılayan bir şey olmadan $\Phi$'yi artırabilir. $\Phi_0$'ı en çok iki katına çıkarır ve koşulun $\Phi_0 < 1/2$ olmasının nedeni budur.
:::

::: answer chk:drnd-pessimistic
1. Kendisi için bir üst sınırdır ve bir sonraki değerlerinin ağırlıklı ortalamasıdır, dolayısıyla en az bir seçim için artmaz. Ama $B$, birbirine bağımlı $m$ olayın birleşimidir ve koşullu olasılığının kısa bir formülü yoktur. @eq:drnd-balance-estimator kestiricisinin vardır.
2. Toplam $(\cosh \lambda)^2 \sinh(2 \lambda) + \sinh(-\lambda)$'dır. $\sinh(2 \lambda) > \sinh \lambda > 0$ ve $\cosh \lambda \ge 1$ olduğundan pozitiftir. Dolayısıyla nokta $-1$ işaretini alır.
3. $t = \sqrt{2 \cdot 16 \ln 16} = \sqrt{32 \ln 16} \approx 9.419$ ve $\lambda = t/16 \approx 0.589$'dur.
:::

::: answer chk:drnd-kwise
1. $(B_1, B_2)$ satırları $(Y_{\{1\}}, Y_{\{2\}}, Y_{\{1, 2\}})$'yi şöyle verir: $(0, 0)$, $(0, 0, 0)$ verir; $(0, 1)$, $(0, 1, 1)$ verir; $(1, 0)$, $(1, 0, 1)$ verir; $(1, 1)$ de $(1, 1, 0)$ verir.
2. $3^2 = 9$ nokta vardır. $X_0 = a_0$ ve $X_2 = a_0 + 2 a_1$'dir, dolayısıyla $a_0 = 1$ ve $2 a_1 = -1 = 2$, yani $a_1 = 1$'dir. Tek bir nokta: $9 \cdot (1/3)^2 = 1$.
3. $k$'den az noktası olan bir $I$ kümesi için ispat, $\mathbb{F}_p$'nin birbirinden farklı $k$ elemanını elde etmek üzere nokta ekler. Bu, $p \ge k$ olmasını gerektirir.
:::

::: answer chk:drnd-lower
1. Sınır $\binom{7}{0} + \binom{7}{1} = 8$'dir. $b = 3$ için uzayın 8 noktası vardır; 7 biti ikişerli bağımsızdır ve $k = 2$ için sınır da 8'dir.
2. Her $X_j$'nin $\sigma_j^2$ varyansı pozitif olmalıdır, çünkü ispat $\sigma_j$'ye böler.
3. $W_S W_T$'nin beklenen değeri $S \cup T$'nin değişkenlerini içerir ve bunlar en çok $2 \lfloor k/2 \rfloor \le k$ tanedir. Daha büyük kümelerle $k$'den çok değişken ortaya çıkardı ve $k$'li bağımsızlık uygulanmazdı.
:::

::: answer chk:drnd-limits
1. Yerel lemma gerektiğinde kötü olayların beklenen sayısı çoğu zaman 1 ya da daha büyüktür ve iyi olayın olasılığı üstel olarak küçük olabilir. O zaman yöntemin $X \le \mathbb{E} X$ güvencesi hiçbir şey vermez.
2. Spencer teoremi (@thm:dsc-spencer) ya da Lovett ve Meka'nın kısmi boyamaları (@prop:dsc-lovett-meka).
3. Bir kötümser kestirici gibi davranan ağırlıkları.
:::

## Çözümler ve ipuçları

::: solution exr:drnd-cycle-hand
Döngü $v_1 v_2 v_3 v_4 v_5$ olsun; $m = 5$'tir. $v_1$, 0 tarafına gider ve beklenen değer $5/2$'de kalır. $v_2$, $v_1$'i 0 tarafında görür ve 1 tarafına gider; beklenen değer 3 olur. $v_3$, 0 tarafına gider ve beklenen değer $7/2$ olur; $v_4$, 1 tarafına gider ve beklenen değer 4 olur. $v_5$, $v_4$'ü 1 tarafında, $v_1$'i 0 tarafında görür; bu bir eşitliktir, bu yüzden 0 tarafına gider ve beklenen değer 4'te kalır. Taraflar $0, 1, 0, 1, 0$'dır ve kesimde $v_5 v_1$ dışındaki 4 ayrıt vardır. 5 ayrıtın hepsini içeren bir kesim, uzunluğu tek sayı olan bu döngünün iki renkle uygun bir boyamasını verirdi; böyle bir boyama yoktur. Demek ki en büyüğü 4'tür.
:::

::: solution exr:drnd-sat-hand
$x_1$ için $x_1 \lor x_2$ ve $x_1 \lor \neg x_2$ tümceleri $w_+ = 1/2 + 1/2 = 1$, öteki ikisi $w_- = 1$ verir. Eşitlik $x_1$'i doğru yapar. O zaman birinci ve üçüncü tümceler sağlanır. $x_2$ için $\neg x_1 \lor x_2$ tümcesinde $u = 0$'dır ve bu tümce $w_+ = 1$ verir; $\neg x_1 \lor \neg x_2$ de $w_- = 1$ verir. Demek ki $x_2$ doğrudur ve 3 tümce sağlanır. Bir $(a, b)$ ataması dört tümceden tam olarak birini yanlış yapar: iki literali de $(a, b)$'de yanlış olan tümceyi. Demek ki her atama tam olarak 3 tümce sağlar; bu da $(1 - 2^{-2}) \cdot 4$'tür.
:::

::: solution exr:drnd-tic-tac-toe
$\Phi_0 = 8 \cdot 2^{-3} = 1$'dir. Yapan ortadaki hücreyi aldıktan sonra ondan geçen 4 doğrunun 2, öteki 4 doğrunun 3 serbest noktası vardır. Dolayısıyla $\Phi = 4/4 + 4/8 = 3/2$'dir. Teorem $\Phi_0 < 1/2$ olmasını gerektirir.

Hücreleri üst satırda $1, 2, 3$, orta satırda $4, 5, 6$ ve alt satırda $7, 8, 9$ diye numaralayın. Yapan 5'i alır. Bozan bir kenar hücresini, simetri gereğince 2'yi alırsa Yapan 1'i alır. Bozan 9'u almak zorundadır. Sonra Yapan 7'yi alır ve hem 3'ü hem 4'ü tehdit eder; Bozan ikisini birden engelleyemez. Bozan bir köşe hücresini, simetri gereğince 1'i alırsa Yapan 6'yı alır. Bozan 4'ü almak zorundadır. Sonra Yapan 3'ü alır ve hem 7'yi hem 9'u tehdit eder. Her iki durumda da Yapan kazanır.
:::

::: solution exr:drnd-ramsey-small
Sınır $\binom{5}{3} 2^{-2} = 10/4 = 5/2$'dir, dolayısıyla yöntem en çok 2 tek renkli üçgen verir. $0, 1, 2, 3, 4$ döngüsünü kırmızıya, öteki beş ayrıtı maviye boyayın. Mavi ayrıtlar $0, 2, 4, 1, 3$ döngüsünü oluşturur. Uzunluğu 5 olan bir döngüde üçgen yoktur, dolayısıyla iki rengin hiçbirinde üçgen yoktur. $n = 6$ için sınır $\binom{6}{3}/4 = 5$'tir.
:::

::: solution exr:drnd-poly-size
Uzayın $7^3 = 343$ noktası vardır. $n = 7$ ve $k = 3$ için sınır $\binom{7}{0} + \binom{7}{1} = 8$'dir.
:::

::: solution exr:drnd-greedy-bad
$x_i$ ve $y_i$'nin, tek sayı olan $i$ için 0 tarafına, çift sayı olan $i$ için 1 tarafına gittiğini gösteririz. Bunu $i$'den küçük indisler için varsayın. $x_i$'nin yerleştirilmiş komşuları $y_1, \dots, y_{i-1}$, $y_i$'ninkiler $x_1, \dots, x_{i-1}$'dir. $1, \dots, i - 1$ arasında $\lceil (i-1)/2 \rceil$ tek sayı, $\lfloor (i-1)/2 \rfloor$ çift sayı olan indis vardır. Tek sayı olan $i$ için bu iki sayım eşittir, dolayısıyla eşitlik iki köşeyi de 0 tarafına gönderir. Çift sayı olan $i$ için 0 tarafında bir fazla vardır, dolayısıyla ikisi de 1 tarafına gider.

$i \ne j$ olmak üzere bir $x_i y_j$ ayrıtı, ancak ve ancak $i$ ve $j$'nin pariteleri farklıysa kesilir. $t/2$ tek sayı, $t/2$ çift sayı olan indis vardır, dolayısıyla $2 (t/2)^2 = t^2/2$ ayrıt kesilir. Çizge iki parçalıdır, dolayısıyla $\{x_i\}$ ile $\{y_i\}$ arasındaki kesim $t(t - 1)$ ayrıtın hepsini içerir. $t/(2(t-1))$ oranı $1/2$'ye yakınsar.
:::

::: solution exr:drnd-weighted-cut
$a$ ve $b$, $v_j$'den 0 tarafındaki ve 1 tarafındaki yerleştirilmiş komşulara giden ayrıtların toplam ağırlıkları olsun ve $a > b$ ise $v_j$'yi 1 tarafına koyun. $X$, rastgele bir kesimin ağırlığı olsun. O zaman $\mathbb{E} X = C/2$ olur ve @eq:drnd-cut-mean eşitliğindeki gibi $\mathbb{E}[X \mid s(v_1), \dots, s(v_j)] = c_j + (C - e_j)/2$'dir; burada $c_j$ ve $e_j$ artık toplam ağırlıklardır. 1 tarafının verdiği beklenen değer 0 tarafınınkinden $a - b$ fazladır; dolayısıyla kural yöntemin kendisidir ve @eq:drnd-end, ağırlığı en az $C/2$ olan bir kesim verir.
:::

::: solution exr:drnd-breaker-first
Bozan'ın her hamlesini Yapan'ın bir sonraki hamlesiyle eşleyin. @thm:drnd-erdos-selfridge teoreminin ispatındaki gibi hiçbir tur $\Phi$'yi artırmaz ve Bozan'ın son bir hamlesi onu yalnızca azaltır. Yapan'ın, bir turun dışında kalan bir ilk hamlesi yoktur. Dolayısıyla her hamleden sonra $\Phi \le \Phi_0 < 1$'dir ve Yapan hiçbir zaman bir kazanma kümesine sahip olmaz. Toplamın 1 olduğu durum için iki $u, v$ noktasını ve $\{u\}$ ile $\{v\}$ kazanma kümelerini alın. Bozan birini alır, Yapan da ötekini alıp kazanır.
:::

::: solution exr:drnd-property-b
Her köşeyi hilesiz bir parayla kırmızıya ya da maviye boyayın ve $X$, tek renkli ayrıtların sayısı olsun. O zaman $\mathbb{E} X = m 2^{1-k} < 1$ olur. Bazı köşelerin renklerini sabitleyin. $f$ serbest köşesi olan bir ayrıtın tek renkli olmasının koşullu olasılığı, @eq:drnd-clique-mean eşitliğindeki gibi, ayrıtta iki renk de varsa 0, bir renk varsa $2^{-f}$, hiç renk yoksa $2^{1-f}$'dir. Köşeleri sırayla, her birini, ayrıtları üzerinden daha küçük toplamı veren renge boyayın. Yöntem gereğince boyamada $X \le \mathbb{E} X < 1$'dir, dolayısıyla $X = 0$'dır. Her ayrıtın sayımları tutulursa derecesi $d$ olan bir köşe $O(d)$ işlem gerektirir; dolayısıyla $n$ köşe ve $m$ ayrıt için süre $O(n + km)$'dir.
:::

::: solution exr:drnd-small-sets
$t = \sqrt{2 s \ln(2m)}$ ve $\lambda = t/s$ olsun ve aynı $Z$ ile $U_j$'yi kullanın. Başlangıçta $r_i = \lvert S_i \rvert \le s$'dir, dolayısıyla
$$ U_0 \le 2m \, e^{-\lambda t} (\cosh \lambda)^s < 2m \, e^{-\lambda t + \lambda^2 s/2} = 2m \, e^{-t^2/(2s)} = 1 . $$
İspatın geri kalanı değişmez.
:::

::: solution exr:drnd-lean-step
```lean
import Mathlib

open Finset
open scoped BigOperators

/-- One step of the method of conditional expectations: a weighted average
of two values with equal weights is at most one of them. -/
theorem drnd_step_two (a x y : ℝ) (h : a ≤ (x + y) / 2) : a ≤ x ∨ a ≤ y := by
  by_contra hc
  push Not at hc
  linarith [hc.1, hc.2]

/-- The step for a finite set of equally likely choices. -/
theorem drnd_step {ι : Type*} (s : Finset ι) (hs : s.Nonempty) (f : ι → ℝ) (a : ℝ)
    (h : a ≤ 𝔼 i ∈ s, f i) : ∃ i ∈ s, a ≤ f i :=
  Finset.exists_le_of_le_expect hs h

/-- The root of the tree in the figure is the average of its children. -/
example : (25 : ℚ) / 8 = (11 / 4 + 7 / 2) / 2 := by norm_num
```
Kod, Lean 4.36.0 ve Mathlib ile kontrol edildi.
:::

::: solution exr:drnd-compute-cut
Go'nun $(2026, 1)$ tohumlu PCG üreteciyle yapılan bir çalıştırma, ortalama 94.0 ayrıtı olan çizgeler ve ortalama 63.8 ayrıtlı en büyük kesimler verdi. En büyük kesim $2^{19}$ kesimlik bir arama gerektirir, çünkü bir köşenin tarafı sabitlenebilir. En büyük kesimin kesirleri olarak `MaxCut` ortalamada 0.944'e, en düşükte 0.844'e ulaştı. `EnumerationCut` 0.886 ve 0.828'e, 20 rastgele kesimin en iyisi 0.857 ve 0.793'e ulaştı. Bütün yöntemler $m/2$ güvencesinin çok üstündedir; bu güvence burada en büyük kesimin yaklaşık $0.74$'üdür. En iyisi koşullu beklenen değerler yöntemidir ve ikişerli bağımsız uzaydaki arama 20 rastgele kesimden daha iyidir.
:::

::: solution exr:drnd-three-wise
$S, T, U$, 1'i içeren birbirinden farklı kümeler olsun. $\{S, T, U\}$'nun boş olmayan bir alt ailesi için, bitlerinin 2 modülündeki toplamı $Y_R$'dir; burada $R$, bu alt ailenin tek sayıda üyesinde bulunan indislerin kümesidir. Bir küme $R = S$ verir. Farklı iki küme boş olmayan bir $R$ verir. Üçü birden $R \ni 1$ verir. Demek ki $R$ hiçbir zaman boş değildir ve $Y_R$, @prop:drnd-pairwise-bits önermesinin ispatı gereğince düzgün dağılımlıdır.

$(B_1, \dots, B_{b+1})$'i $(Y_S, Y_T, Y_U)$'ya götüren dönüşüm $\mathbb{F}_2$ üzerinde doğrusaldır. Görüntüsü $\mathbb{F}_2^3$'ün tamamı olmasaydı 2 boyutlu bir alt uzayın içinde kalırdı ve sıfırdan farklı bir $c \in \mathbb{F}_2^3$ için her zaman $c_1 Y_S + c_2 Y_T + c_3 Y_U = 0$ olurdu. Bu toplam yukarıdaki gibi bir $Y_R$'dir ve bazı noktalarda 0'dan farklıdır. Demek ki dönüşüm örtendir ve her değerin $2^{b+1-3}$ ters görüntüsü vardır. Dolayısıyla $(Y_S, Y_T, Y_U)$, $\{0, 1\}^3$ üzerinde düzgün dağılımlıdır ve üç bit bağımsızdır.

$2^{b+1} = 2n$ nokta üzerinde $n = 2^b$ bit vardır ve $k = 3$ için sınır $1 + n$'dir.
:::

::: solution exr:drnd-biased
$\Phi = \sum_{A \text{ canlı}} (1 + q)^{-f(A)}$ olsun ve serbest bir noktanın ağırlığı, onu içeren canlı kümelerin terimlerinin toplamı olsun. Yapan'ın $x$'teki bir hamlesi $x$'i içeren terimleri $1 + q$ ile çarpar, dolayısıyla $\Phi$'yi $x$'in ağırlığının $q$ katı artırır. Bozan'ın $y$'deki bir hamlesi $\Phi$'yi $y$'nin ağırlığı kadar azaltır.

Yapan'ın ilk hamlesi $\Phi$'yi en çok $q \Phi_0$ artırır, dolayısıyla o zaman $\Phi \le (1 + q) \Phi_0 < 1$'dir. Daha sonraki bir turda Bozan $y_1, \dots, y_q$'yu alır; bunların her biri, alındığı anda ağırlığı en büyük olan bir noktadır. Sonra Yapan $x$'i alır. Bozan'ın hamleleri sırasında ağırlıklar yalnızca azalabilir. Dolayısıyla $x$'in Yapan'ın hamlesinden önceki ağırlığı en çok $y_i$ hamlesinden önceki ağırlığıdır; bu da en çok $y_i$'nin o andaki ağırlığıdır. $i$ üzerinden toplanınca, Yapan'ın yaptığı artış en çok Bozan'ın yaptığı azalış kadardır. Demek ki her hamleden sonra $\Phi < 1$'dir. Yapan'ın bir kazanma kümesi $\Phi$'ye 1 eklerdi, dolayısıyla Bozan kazanır.
:::

::: solution exr:drnd-kwise-sat
Bir tümcede 3 farklı değişken vardır. Değerleri bağımsız ve düzgün dağılımlıdır, dolayısıyla tümce $1/8$ olasılıkla yanlıştır. Doğrusallık gereğince sağlanan tümcelerin beklenen sayısı $7m/8$'dir ve uzayın bir noktası bu sayıya ulaşır. $b \ge 2$, $2^b \ge n$ olan en küçük sayı olsun ve değişkenlere @exr:drnd-three-wise alıştırmasındaki birbirinden farklı $Y_S$ bitlerini verin. Uzayın $2^{b+1}$ noktası vardır; bu, $n \ge 3$ için $4n$'den azdır, öteki durumlarda 8'dir. Bütün noktaların testi $O(n (n \log n + m))$ süre alır.
:::

::: solution exr:drnd-full-independence
Her $j$ için olasılığı pozitif olan bir $v_j$ değeri seçin. Bağımsızlık gereğince $\mathbb{P}(X_1 = v_1, \dots, X_n = v_n) = \prod_j \mathbb{P}(X_j = v_j) > 0$'dır, dolayısıyla olay, olasılığı pozitif olan bir noktada gerçekleşir. Farklı seçimler ayrık olaylar verir. Dolayısıyla en az $s_1 \cdots s_n \ge 2^n$ nokta vardır. $k = n$ ile @thm:drnd-sample-lower, $2^{n-1}$ ile $2^n$ arasında olan $\sum_{i \le n/2} \binom{n}{i}$'yi verir. Demek ki tam bağımsızlık için doğrudan sayma daha iyidir.
:::

::: hint exr:drnd-lattice
Birbirinden bağımsız olarak $p_j$ olasılıkla $q_j = 1$ ve $D_i = \sum_j a_{ij} (q_j - p_j)$ olsun. Her terimin beklenen değeri 0'dır ve değerleri uzunluğu $a_{ij} \le 1$ olan bir aralıktadır, dolayısıyla $\mathbb{E} e^{\pm \lambda a_{ij} (q_j - p_j)} \le e^{\lambda^2/8}$ olur. $Z = \sum_i e^{-\lambda t} (e^{\lambda D_i} + e^{-\lambda D_i})$ kullanın. Koşullu beklenen değeri, $p e^{\lambda a (1-p)} + (1-p) e^{-\lambda a p}$ biçimindeki kesin çarpanların çarpımlarının bir toplamıdır, dolayısıyla hesaplanabilir. $t = \sqrt{n \ln(4m)/2}$ ve $\lambda = 4t/n$ ile $U_0 \le 2m \, e^{-\lambda t + \lambda^2 n/8} = 2m \, e^{-2t^2/n} = 1/2$ olur. O zaman @prop:drnd-estimator $q$'yu verir.
:::

::: hint exr:drnd-cube-lines
Bir doğruyu $k$ noktalı bir dizi olarak yazın. Her koordinat ya $k$ seçenekle sabittir ya 1'den $k$'ye artar ya da $k$'den 1'e azalır ve koordinatlardan en az biri sabit değildir. Bu, $(k+2)^d - k^d$ dizi verir ve her doğru, biri ötekinin tersi olan iki diziden gelir. Doğruların sayısının $2^{-k}$ ile çarpımı $1/2$'den küçükse Bozan kazanır. $d = 2$ için koşul $4k + 4 < 2^k$'dir ve ilk kez $k = 5$'te sağlanır. $d = 3$ için $6k^2 + 12k + 8 < 2^k$'dir ve ilk kez $k = 10$'da sağlanır.
:::
