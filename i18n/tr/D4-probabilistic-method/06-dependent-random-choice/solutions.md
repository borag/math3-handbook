---
title: "Çözümler"
source: content/D4-probabilistic-method/06-dependent-random-choice/solutions.md
source_hash: "416760cb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:drch-opening
1. $A$'nın her köşesi $y_1$ ile komşudur ve $y_1$, $Y$'dedir. $G$ çizgesi iki parçalıdır, bu yüzden $Y$'nin hiçbir köşesi $y_1$ ile komşu değildir.
2. $t = 1$ için $A = N(y_1)$'dir ve $\mathbb{E} \lvert A \rvert$, $Y$'nin köşelerinin derecelerinin ortalamasıdır, yani $e/n$'dir. @eq:drch-mean-bound sınırı $n \cdot e/n^2 = e/n$'dir, dolayısıyla $t = 1$ için keskindir.
3. $\mathbb{P}(A \ne \emptyset) = 2 \cdot 2^{-3} = 1/4$ ve $\mathbb{E} \lvert A \rvert = 100 \cdot 2^{-3} = 12.5$'tir.
:::

::: answer chk:drch-lemma
1. $A$'nın içindeki her kötü küme köşelerinden birini kaybetti. Demek ki $U$'nun içinde hiçbir kötü küme yoktur ve $U$'nun herhangi $r$ köşesinin en az $m$ ortak komşusu vardır.
2. @eq:drch-condition koşulunun sol tarafı $27 - 499\,500 \cdot 0.02^3 = 27 - 3.996 = 23.004$'tür. Demek ki $a = 23$ ile @thm:drch-lemma, en az 23 köşeli bir küme verir. $\lvert A \rvert - Z$ sayısı en az $23.004$ olan bir tam sayıdır, bu yüzden ispat 24 verir.
3. $t$'den $t + 1$'e her adım birinci terimi $d/n < 1$ ile çarpar. İkinci terim zaten küçük olduğunda daha büyük bir $t$ farkı küçültür. @fig:drch-lemma içinde fark $t = 3$'ten sonra düşer.
:::

::: answer chk:drch-turan
1. Gömme, $A$'yı $U$'nun içine, sonra $B$'nin her köşesini kullanılmamış bir ortak komşuya gönderir. Son adımda $a + b - 1$ köşe kullanılmıştır. Yalnızca $a$ ortak komşu olsaydı hepsi kullanılmış olabilirdi.
2. $U$'nun $s$ köşesini alan adımda. $a = 1$ ile $U$ kümesinin $s$'den az köşesi olabilir ve o zaman $U$'nun özelliği boş yere sağlanır (@pit:drch-small-u).
3. Burada $a = 1$, $b = 2$ ve $r = 1$'dir, dolayısıyla $h = 3$ ve $\operatorname{ex}(n, P_3) < 3n$ olur. 3 köşeli yolu olmayan bir çizgenin en büyük derecesi en çok 1'dir, dolayısıyla çizge bir eşlemedir ve gerçek değer $\lfloor n/2 \rfloor$'dir.
:::

::: answer chk:drch-ramsey
1. $H$'nin $k$ köşesi olsun. O zaman $K_{k-1}$'in köşeleri $H$'nin bir kopyası için çok azdır, bu yüzden $K_{k-1}$'in hiçbir boyamasında tek renkli bir kopya yoktur. Demek ki $r(H) > k - 1$ olur.
2. $S_w$ kümesi, $w$'nin $w_1, \dots, w_{i-1}$ arasındaki komşularının görüntüsüdür. $w$ köşesinin en çok $d$ komşusu vardır ve $w_i$ bunlardan, bu listenin dışında kalan biridir.
3. $2^{3d} < d \, 2^{2d+3}$, ancak ve ancak $2^d < 8d$ ise, yani $d \le 5$ için geçerlidir. $Q_{10}$ için sonuç $10 \cdot 2^{23} = 83\,886\,080$ verir ve $2^{30} = 1\,073\,741\,824$'tür. Demek ki sonuç daha iyidir.
:::

::: answer chk:drch-embedding
1. $S$'yi, $U$'nun tam olarak $r$ köşeli bir $R$ alt kümesinin içine koyan adımda. Varsayım yalnızca $r$ köşeli kümelerden söz eder.
2. $b_j$'nin komşularının görüntülerinin kullanılmamış her ortak komşusu. Varsayım $U$'nun herhangi $r$ köşesi için geçerlidir, bu yüzden ispat, $A$ üzerindeki dönüşümün birebir olmasından başka bir özelliğini gerektirmez.
3. $b_3$'ün komşuları $a_3$ ve $a_1$, bunların görüntüleri de $u_3$ ve $u_1$'dir. $w_1$ köşesi $u_3$ ile komşu değildir. $w_2$ köşesi bir ortak komşudur, ama onu $b_2$ kullanır. Demek ki kullanılmamış ilk ortak komşu $w_3$'tür.
:::

::: answer chk:drch-subdivisions
1. 1-altbölüntünün her ayrıtı $F$'nin bir köşesini yeni bir köşeyle birleştirir. Demek ki $F$'nin köşeleri bir parçayı, yeni köşeler öteki parçayı oluşturur. Her yeni köşenin derecesi 2'dir.
2. $n$ köşeli bir çizgenin en çok $\binom{n}{2} < n^2/2$ ayrıtı vardır, dolayısıyla $\varepsilon n^2 < n^2/2$ olur. $0 < \varepsilon < 1$ olduğundan $\varepsilon^t$ kuvvetleri 0'a yakınsar ve $\varepsilon^t \le \sqrt{2/n}$ olan bir $t$ vardır.
3. $\varepsilon^{3/2} \sqrt{n} = \frac{1}{8} \cdot 1000 = 125$. Demek ki teorem, her $k \le 125$ için $K_k$'nin 1-altbölüntüsünü verir.
:::

::: answer chk:drch-limits
1. $C_6$'nın her alt çizgesinin en büyük derecesi en çok 2'dir, dolayısıyla derecesi en çok 2 olan bir köşesi vardır. 6-döngü iki parçalıdır ve bir parçasının her köşesinin derecesi 2'dir. Demek ki @thm:drch-turan-bipartite, $r = 2$ ile $\operatorname{ex}(n, C_6) < 6 n^{3/2}$ verir.
2. Bir alt çizgenin her köşesinin derecesi en çok çizgedeki derecesi kadardır, yani en çok $\Delta$'dır. Demek ki alt çizgenin en küçük derecesi en çok $\Delta$'dır.
3. $r(Q_6) \le 6 \cdot 2^{15} = 196\,608$. Lee'nin $c(r)$ sabiti $r$ dejenereliğine bağlıdır ve $Q_d$ $d$-dejeneredir. Demek ki sabit $d$ ile büyür.
:::

## Alıştırmalar

::: solution exr:drch-numbers
Birinci terim $1000 \cdot 0.3^t$, ikinci terim $499\,500 \cdot 0.01^t$'dir. Farklar $t = 1$ için $300 - 4995 = -4695$, sonra sırasıyla $90 - 49.95 = 40.05$, $27 - 0.4995 = 26.5005$, $8.1 - 0.005 = 8.095$ ve $2.43 - 0.00005 = 2.43$'tür. Demek ki en iyisi $t = 2$'dir. $a = 40$ ile @thm:drch-lemma, en az 40 köşeli ve herhangi 2 köşesinin en az 10 ortak komşusu olan bir küme verir. İspat 41 verir.
:::

::: solution exr:drch-cube-degrees
$Q_4$ küpünün, her birinin derecesi 4 olan $2^4 = 16$ köşesi ve $16 \cdot 4/2 = 32$ ayrıtı vardır. Her parçanın 8 köşesi vardır. @cor:drch-cube $r(Q_4) \le 4 \cdot 2^{11} = 8192$ verir ve $2^{3d} = 2^{12} = 4096$'dır. Demek ki $Q_4$ için $2^{3d}$ sınırı daha iyidir.
:::

::: solution exr:drch-subdivision-count
$K_k$'nin 1-altbölüntüsünün, $K_k$'nin $k$ köşesi ve $\binom{k}{2}$ ayrıtın her biri üzerinde bir yeni köşesi vardır. Demek ki $k + k(k-1)/2 = k(k+1)/2$ köşesi vardır. $K_k$'nin her ayrıtı 2 ayrıta dönüşür, dolayısıyla $k(k - 1)$ ayrıtı vardır. $k = 5$ için bu, @fig:drch-subdivision içindeki gibi 15 köşe ve 20 ayrıt verir. Son olarak $k(k+1)/2 \le k^2$, $k + 1 \le 2k$ ile aynıdır ve bu $k \ge 1$ için geçerlidir.
:::

::: solution exr:drch-common-q3
Uzaklığı 1 ya da 3 olan iki köşe tek sayıda yerde farklıdır, bu yüzden farklı parçalardadır. Bir ortak komşu, ikisinin de kendi parçasında olurdu, bu da imkânsızdır. Demek ki ortak komşuları yoktur. Uzaklığı 2 olan iki köşe iki yerde, diyelim $i$ ve $j$ yerlerinde farklıdır. Bir ortak komşu, ikisinin her birinden bir yerde farklıdır. Demek ki ortak komşu, birinci kelimeden yalnızca $i$ yerinde ya da yalnızca $j$ yerinde farklı olan iki kelimeden biridir ve bunlardan tam olarak 2 tane vardır. Ağırlığı çift sayı olan 4 kelimenin, $000, 011, 101, 110$'ın, her ikilisi tam olarak 2 yerde farklıdır, dolayısıyla her ikilinin tam olarak 2 ortak komşusu vardır.
:::

::: solution exr:drch-embedding-tight
$A$'yı birebir bir dönüşümle $U$'nun içine gönderin ve $b_1, \dots, b_b$'yi sırayla gönderin. $j$ adımında $S = f(N(b_j))$ olsun ve $R$, $U$'nun, $S$'yi içeren $r$ köşeli bir alt kümesi olsun. O zaman $\lvert N(S) \rvert \ge \lvert N(R) \rvert \ge a + b - 1$ olur. Şimdiye kadar $a + j - 1$ köşe kullanılmıştır.

$S$ boş değilse $S$'nin hiçbir köşesi $N(S)$'de değildir, çünkü hiçbir köşe kendisiyle komşu değildir. $S$'nin köşeleri kullanılmıştır, bu yüzden kullanılmış köşelerden en çok $a + j - 1 - \lvert S \rvert \le a + j - 2$ tanesi $N(S)$'dedir. $j \le b$ olduğundan bu, $a + b - 1$'den küçüktür ve $N(S)$'nin kullanılmamış bir köşesi vardır. $S$ boşsa $N(S) = V(G)$'dir. $R$ kümesi ve ortak komşuları ayrıktır, dolayısıyla $G$'nin en az $r + a + b - 1 \ge a + b > a + j - 1$ köşesi vardır. Yine kullanılmamış bir köşe vardır. İspatın geri kalanı değişmez.

Örnek için $a = b = r = 1$ ile $H = K_2$ olsun; o zaman $a + b - 2 = 0$ olur. $G$'nin tek bir köşesi olsun ve ayrıtı olmasın; $U = V(G)$ olsun. O zaman $\lvert U \rvert \ge \max(a, r)$ olur ve $U$'nun her köşesinin en az 0 ortak komşusu vardır. Ama $G$'nin ayrıtı yoktur, dolayısıyla $K_2$'yi içermez.
:::

::: solution exr:drch-kst-compare
$s = 2$ için @prop:drch-kst-again önermesinin sabiti $\frac{1}{2} (t^2/2 + 2)^{1/2}$'dir.

| $t$ | @prop:drch-kst-again | $h = 2 + t$ | @thm:tur-kst |
| --- | --- | --- | --- |
| 2 | 1 | 4 | 0.5 |
| 3 | 1.275 | 5 | 0.707 |
| 10 | 3.606 | 12 | 1.5 |

Her durumda en iyisi Kővári, Sós ve Turán'ın sınırıdır; önermenin sabiti onunkinin 1.8 ile 2.4 katı arasındadır. Genel teorem 3 ile 4 arasında bir çarpan daha kaybeder, çünkü $K_{2,t}$'nin yapısını kullanmaz.
:::

::: solution exr:drch-ramsey-families
$k \ge 2$ için $C_{2k}$ döngüsü, $n = 2k$ köşeli ve en büyük derecesi 2 olan iki parçalı bir çizgedir. Teorem $r(C_{2k}) \le 2 \cdot 2^5 \cdot 2k = 128 k$ verir. $K_{s,s}$ çizgesi, $n = 2s$ köşeli ve en büyük derecesi $s$ olan iki parçalı bir çizgedir. Demek ki $r(K_{s,s}) \le s \, 2^{s+3} \cdot 2s = s^2 \, 2^{s+4}$ olur. Bu üst sınır, $2s$ alt sınırının $s \, 2^{s+3}$ katıdır ve bu çarpan $s$'ye göre üsteldir.
:::

::: solution exr:drch-r-c4
*Üst sınır.* $K_6$'nın ayrıtlarını kırmızı ve maviyle boyayın ve tek renkli $C_4$ olmadığını varsayın. Bir $v$ köşesinin 5 ayrıtı vardır, bu yüzden bunlardan $a$, $b$ ve $c$'ye giden 3 tanesi aynı renkte, diyelim kırmızıdır. $abc$ üçgeninin iki ayrıtı, diyelim $ab$ ve $ac$, kırmızıysa $v b a c$ kırmızı bir $C_4$'tür. Demek ki üçgenin en az iki ayrıtı mavidir ve bunları $ab$ ve $ac$ olarak adlandırabiliriz.

$x$ ve $y$ öteki iki köşe olsun. $x$'in $a, b, c$'den ikisine, diyelim $p$ ve $q$'ya kırmızı ayrıtları varsa $v p x q$ kırmızı bir $C_4$'tür. Demek ki $x$'in $a, b, c$'den en az ikisine mavi ayrıtı vardır. Bunlar $b$ ve $c$'ye gidiyorsa $x b a c$ mavi bir $C_4$'tür. Demek ki $x$'in $a$'ya ve $b, c$'den tam olarak birine mavi ayrıtı, ötekine de kırmızı ayrıtı vardır. Aynısı $y$ için de geçerlidir. $x$ ve $y$'nin aynı $z \in \{b, c\}$ köşesine mavi ayrıtı varsa $x a y z$ mavi bir $C_4$'tür. Demek ki $xb$ ile $yc$'nin mavi, $xc$ ile $yb$'nin kırmızı olduğunu varsayabiliriz.

$xy$ maviyse $x y c a$ mavi bir $C_4$'tür. Demek ki $xy$ kırmızıdır. $vx$ kırmızıysa $v x y b$ kırmızı bir $C_4$'tür. $vy$ kırmızıysa $v y x c$ kırmızı bir $C_4$'tür. Demek ki $vx$ ve $vy$ mavidir ve $v x a y$ mavi bir $C_4$'tür. Her durumda bir çelişki elde ederiz, dolayısıyla $r(C_4) \le 6$ olur.

*Alt sınır.* 5-döngünün $K_5$ içindeki tümleyeni yine bir 5-döngüdür. Bir 5-döngüyü kırmızıya, ötekini maviye boyayın. Bir 5-döngünün dört köşesi 3 ayrıtlı bir yol oluşturur, dolayısıyla bir 5-döngüde $C_4$ yoktur. Demek ki $r(C_4) > 5$ ve $r(C_4) = 6$ olur.

Teorem, $n = 4$ ve $\Delta = 2$ ile $r(C_4) \le 2 \cdot 2^5 \cdot 4 = 256$ verir.
:::

::: solution exr:drch-subdivision-turan
$F'$ 1-altbölüntüsü iki parçalıdır. Bir parça, $a = f \ge 1$ köşeli $V(F)$'dir; öteki parça, her birinin 2 komşusu olan $q$ yeni köşeden oluşur. Demek ki @thm:drch-turan-bipartite, $r = 2$ ve $h = f + q$ ile uygulanır ve $\operatorname{ex}(n, F') < (f + q) \, n^{3/2}$ verir. Sabit bir $F$ için $f + q$ çarpanı bir sabittir, dolayısıyla $\operatorname{ex}(n, F') = O(n^{3/2})$ olur.
:::

::: solution exr:drch-subdivision-random
1. $K_{2t+2}$ çizgesinin $2t + 2$ köşesi ve $\binom{2t+2}{2} = (t + 1)(2t + 1)$ ayrıtı vardır. Demek ki 1-altbölüntünün $v = (2t + 2) + (t + 1)(2t + 1) = (t + 1)(2t + 3)$ köşesi ve $e = 2 (t + 1)(2t + 1) = (2t + 2)(2t + 1)$ ayrıtı vardır.
2. Her kopya, $v$ köşeden $G(n, p)$'nin $n$ köşesine giden ve ayrıtları ayrıtlara gönderen en az bir birebir dönüşümün görüntüsüdür. En çok $n^v$ birebir dönüşüm vardır ve her biri $e$ ayrıtı $e$ farklı ikiliye gönderir; bu ikililerin hepsi $p^e$ olasılıkla ayrıttır. Demek ki kopyaların beklenen sayısı en çok $n^v p^e$'dir. $n$'nin üssü şudur:
$$ v - e \, \frac{t + 1}{2t} = (t + 1) \left( 2t + 3 - \frac{(t + 1)(2t + 1)}{t} \right) = (t + 1) \cdot \frac{-1}{t} = -\frac{t + 1}{t} . $$
3. $X$ kopyaların sayısı olsun. Markov eşitsizliği gereğince $\mathbb{P}(X \ge 1) \le \mathbb{E}[X] \le n^{-(t+1)/t}$ olur. Demek ki $G(n, p)$'de en az $1 - n^{-(t+1)/t}$ olasılıkla hiç kopya yoktur.
:::

::: solution exr:drch-lean-degrees
Madde 1 için `cliqueFree_of_card_lt` birinci ifadeyi verir, ikincisi de çelişkiyle çıkar. $K_N$'de $H$'nin bir kopyası, bir klik gibi, birbirinden farklı $\lvert V(H) \rvert$ köşe gerektirir, dolayısıyla $r(H) \ge \lvert V(H) \rvert$ olur. Madde 2 için Mathlib'in `pow_sum_div_card_le_sum_pow` lemması, sonlu bir $s$ kümesi üzerinde $f \ge 0$ için $\bigl( \sum_{i \in s} f(i) \bigr)^{t+1} / \lvert s \rvert^t \le \sum_{i \in s} f(i)^{t+1}$ olduğunu söyler. Onu, bütün köşelerin kümesi üzerinde derecelere uyguluyoruz.

```lean
import Mathlib.Combinatorics.SimpleGraph.Clique
import Mathlib.Combinatorics.SimpleGraph.DegreeSum
import Mathlib.Algebra.Order.Chebyshev
import Mathlib.Basic.Real.Basic

open SimpleGraph Finset

/-- A graph on fewer than `n` vertices has no clique with `n` vertices. -/
example {V : Type*} [Fintype V] (G : SimpleGraph V) (n : ℕ) (h : Fintype.card V < n) :
    G.CliqueFree n :=
  cliqueFree_of_card_lt h

/-- So a graph with a clique of `n` vertices has at least `n` vertices. -/
example {V : Type*} [Fintype V] (G : SimpleGraph V) (n : ℕ) (h : ¬ G.CliqueFree n) :
    n ≤ Fintype.card V := by
  by_contra hn
  exact h (cliqueFree_of_card_lt (not_le.mp hn))

/-- The Jensen step of the lemma: the sum of the `(t+1)`-th powers of the degrees is at least
`(∑ d(v))^(t+1) / n^t`. -/
example {V : Type*} [Fintype V] (G : SimpleGraph V) [DecidableRel G.Adj] (t : ℕ) :
    (∑ v, (G.degree v : ℝ)) ^ (t + 1) / (Fintype.card V : ℝ) ^ t ≤
      ∑ v, (G.degree v : ℝ) ^ (t + 1) := by
  have h := pow_sum_div_card_le_sum_pow (s := (univ : Finset V))
    (f := fun v => (G.degree v : ℝ)) (fun v _ => by positivity) t
  simpa only [card_univ] using h

/-- With the degree sum: `(2 e)^(t+1) / n^t ≤ ∑ d(v)^(t+1)`. -/
example {V : Type*} [Fintype V] [DecidableEq V] (G : SimpleGraph V) [DecidableRel G.Adj]
    (t : ℕ) :
    (2 * (#G.edgeFinset : ℝ)) ^ (t + 1) / (Fintype.card V : ℝ) ^ t ≤
      ∑ v, (G.degree v : ℝ) ^ (t + 1) := by
  have h := pow_sum_div_card_le_sum_pow (s := (univ : Finset V))
    (f := fun v => (G.degree v : ℝ)) (fun v _ => by positivity) t
  have hs : (∑ v, (G.degree v : ℝ)) = 2 * (#G.edgeFinset : ℝ) := by
    exact_mod_cast G.sum_degrees_eq_twice_card_edges
  rw [card_univ, hs] at h
  exact h
```

Kod, Lean 4.36.0 ve Mathlib ile kontrol edildi. Son eşitsizliği $n^{t+1}$ ile bölün, $2e = nd$ koyun ve $t + 1$ yerine $t$ yazın; $\sum_v (d(v)/n)^t \ge d^t / n^{t-1}$ olur. Bu, $t \ge 1$ için @thm:drch-lemma teoreminin ispatındaki $\mathbb{E} \lvert A \rvert \ge d^t / n^{t-1}$ adımıdır.
:::

::: solution exr:drch-compute-t
Çizge `rand.NewPCG(2026, 2)` üreteciyle çekilir ve 4890 ayrıtı vardır. $s$ tohumu için $T$ kümesi, $s = 1, \dots, 40$ olmak üzere `rand.NewPCG(s, 2)` ile çekilir. Program aşağıdaki değerleri verir.

| $t$ | @eq:drch-bipartite sınırı | $\lvert A \rvert$ ortalaması | $\lvert U \rvert$ ortalaması |
| --- | --- | --- | --- |
| 1 | $-446.10$ | 48.67 | 48.58 |
| 2 | $-25.59$ | 23.50 | 23.50 |
| 3 | 6.74 | 11.97 | 11.97 |
| 4 | 5.22 | 5.45 | 5.45 |
| 5 | 2.75 | 2.62 | 2.62 |

En büyük kümeleri $t = 1$ değeri verir ve hemen hemen hiçbir köşe çıkarılmaz. Sınır $t = 1$ ve $t = 2$ için negatiftir ve en büyük değerini $t = 3$'te alır. Demek ki sınır, en iyi $t$ için kötü bir yol göstericidir. Her ikiliyi kötüymüş gibi sayar, oysa bu çizgede hemen hemen hiçbir ikilinin ortak komşularının sayısı 10'dan az değildir. $t = 5$ için 40 çalıştırmanın ortalaması sınırın biraz altındadır. Sınır beklenen değer üzerinedir ve 40 çalıştırmanın ortalaması ondan rastlantıyla farklıdır.
:::

::: solution exr:drch-no-repetition
1. $S$ kümesi, ancak ve ancak $T \subseteq N(S)$ ise $A$'nın içindedir. $\binom{n}{t}$ küme arasında böyle $\binom{\lvert N(S) \rvert}{t}$ tane $T$ kümesi vardır. $k = \lvert N(S) \rvert \le n$ yazın. O zaman
$$ \frac{\binom{k}{t}}{\binom{n}{t}} = \prod_{i=0}^{t-1} \frac{k - i}{n - i} \le \left( \frac{k}{n} \right)^t , $$
olur, çünkü $0 \le i < t$ için $(k - i)/(n - i) \le k/n$'dir. $k < t$ ise birinci eşitliğin iki tarafı da 0'dır.
2. Bir $v$ köşesi $T \subseteq N(v)$ olduğunda $A$'dadır; bunun olasılığı $\binom{d(v)}{t} / \binom{n}{t}$'dir. Doğrusallık gereğince $\mathbb{E} \lvert A \rvert = \sum_v \binom{d(v)}{t} / \binom{n}{t}$ olur. Kötü bir küme için $\lvert N(S) \rvert < m$'dir, bu yüzden madde 1 gereğince en çok $(m/n)^t$ olasılıkla $A$'nın içindedir. Demek ki $\mathbb{E}[Z] \le \binom{n}{r} (m/n)^t$ olur. $\lvert A \rvert - Z \ge \mathbb{E} [\lvert A \rvert - Z]$ olan bir $T$'yi sabitleyin ve @thm:drch-lemma teoreminin ispatındaki gibi $A$'daki her kötü kümeden bir köşe çıkarın.
3. $d$-düzenli bir çizge için madde 1, $k = d$ ile $\sum_v \binom{d}{t} / \binom{n}{t} \le n (d/n)^t = d^t / n^{t-1}$ verir. İkinci terimler aynıdır. Demek ki lemmanın tekrarlı sınırı en az bu kadar büyüktür.
:::

::: solution exr:drch-bipartite-host
@eq:drch-bipartite koşulunu $t = r$, $m = h$ ve $a = h$ ile uygulayın. $e \ge 2h \, n^{2 - 1/r}$ olduğundan birinci terim $n (e/n^2)^r \ge n (2h)^r n^{-1} = (2h)^r$'dir. İkinci terim en çok $h^r / r!$'dir. Demek ki sol taraf en az $h^r (2^r - 1/r!) \ge h^r \ge h$'dir. Demek ki $X$'in, en az $h$ köşeli ve herhangi $r$ köşesinin $Y$'de en az $h = a + b$ ortak komşusu olan bir $U$ kümesi vardır.

Şimdi @lem:drch-embedding lemmasının ispatını izleyin. $\lvert U \rvert \ge h \ge a \ge r$ olduğundan $A$'yı $U$'nun içine gönderin. Sırayla her $b_j$ için $S$, onun komşularının görüntülerinin kümesi olsun; $S$'yi $U$'nun $r$ köşeli bir $R$ alt kümesinin içine koyun. O zaman $R$'nin, dolayısıyla $S$'nin de, $Y$'de en az $a + b$ ortak komşusu vardır. $S$ boşsa, en az $a + b$ köşesi olan $Y$'nin tamamını alın. $Y$'nin yalnızca $j - 1 < b$ köşesi kullanılmıştır, bu yüzden $b_j$'yi kullanılmamış bir köşeye gönderebiliriz. Dönüşüm birebirdir, $A$, $X$'in içine ve $B$, $Y$'nin içine gider.
:::

::: solution exr:drch-cube-basic
$G$'nin ortalama derecesi için $D$ yazın. Ayrıtı daha çok olan rengin en az $\frac{1}{2} \binom{N}{2}$ ayrıtı vardır, dolayısıyla $D \ge (N - 1)/2$ olur. @eq:drch-condition koşulunun sol tarafı $D$ ile büyür. $t \le (3d + 1)/2$ olduğundan birinci terimi en az şu kadardır:
$$ \frac{1}{N^{t-1}} \left( \frac{N - 1}{2} \right)^t = N \, 2^{-t} \left( 1 - \frac{1}{N} \right)^t \ge 2^{(3d - 1)/2} \left( 1 - \frac{t}{N} \right) . $$
$d \ge 2$ için $t/N \le 3/64$ ve $2^{(3d - 1)/2} = 2^{d-1} \, 2^{(d+1)/2} \ge 2^{d-1} \, 2^{3/2}$ olur. Demek ki birinci terim en az $2^{d-1} \cdot 2^{3/2} \cdot 61/64 > 2.69 \cdot 2^{d-1}$'dir.

$t \ge 3d/2$ olduğundan ikinci terim en çok şu kadardır:
$$ \frac{N^d}{d!} \left( \frac{2^d}{2^{3d}} \right)^t = \frac{2^{3d^2 - 2dt}}{d!} \le \frac{1}{d!} \le \frac{1}{2} . $$
Demek ki sol taraf $2.69 \cdot 2^{d-1} - 1/2 \ge 2^{d-1}$'den büyüktür ve @eq:drch-condition, $r = d$, $m = 2^d$ ve $a = 2^{d-1}$ ile sağlanır.

@thm:drch-lemma gereğince $G$'nin, en az $2^{d-1}$ köşeli ve herhangi $d$ köşesinin en az $2^d$ ortak komşusu olan bir $U$ kümesi vardır. $A$, ağırlığı çift sayı olan kelimeler, $B$, ağırlığı tek sayı olan kelimeler olsun. O zaman $a = b = 2^{d-1}$'dir, $B$'nin her köşesinin $d$ komşusu vardır ve $a + b = 2^d$'dir. Ayrıca $2^{d-1} \ge d$'dir, dolayısıyla $\lvert U \rvert \ge \max(a, d)$ olur. @lem:drch-embedding gereğince $G$, $Q_d$'yi içerir. Demek ki $K_N$'nin her 2-boyamasında tek renkli bir $Q_d$ vardır ve $r(Q_d) \le 2^{3d}$ olur.
:::

::: solution exr:drch-subdivision-general
@thm:drch-subdivision teoreminin ispatını $r = 2$, $a = f$ ve $m = f + q \le \varepsilon^3 n$ ile izleyin. Oradaki gibi $\varepsilon < 1/2$'dir ve aynı $t$ ve $y = \varepsilon^t$ ile @eq:drch-condition koşulunun sol tarafı en az $n y$'dir. $t = 1$ ise $n y = \varepsilon n \ge \varepsilon \sqrt{n} \ge f$ olur. $t \ge 2$ ise $n y > \varepsilon \sqrt{2n} > \varepsilon \sqrt{n} \ge f$ olur. Demek ki @thm:drch-lemma, en az $f \ge 2$ köşeli ve herhangi 2 köşesinin en az $f + q$ ortak komşusu olan bir $U$ kümesi verir. $F$'nin 1-altbölüntüsü, parçaları $f$ ve $q$ köşeli olan iki parçalı bir çizgedir ve her yeni köşenin 2 komşusu vardır. @lem:drch-embedding gereğince $G$ onu içerir.
:::

::: solution exr:drch-degenerate-embed
$H$'nin parçaları $V_1$ ve $V_2$ olsun. $H$ $r$-dejenere olduğundan köşelerini, her köşenin listede kendinden önce gelen en çok $r$ komşusu olacak biçimde sıralayabiliriz. Bu listeyi bulmak için, derecesi en çok $r$ olan bir köşeyi tekrar tekrar çıkarın ve ters sırayı alın. Köşeleri bu sırayla, $V_1$'inkileri $U_1$'in ve $V_2$'ninkileri $U_2$'nin içine gönderin.

$v \in V_k$ sıradaki köşe olsun ve $S$, onun önceki komşularının görüntülerinin kümesi olsun. Bu komşular $V_{3-k}$'dedir, dolayısıyla $S \subseteq U_{3-k}$ ve $\lvert S \rvert \le r$ olur. $3 - k$ için varsayım gereğince $S$ kümesinin $U_k$'de en az $n$ ortak komşusu vardır. Bu, $S = \emptyset$ durumunu da kapsar, dolayısıyla $U_k$'nin en az $n$ köşesi vardır. $n$'den az köşe kullanılmıştır, bu yüzden $v$'yi $S$'nin kullanılmamış bir ortak komşusuna gönderebiliriz. O zaman $v$'den önceki bir köşeye giden her ayrıt $G$'nin bir ayrıtına gider ve $H$'nin her ayrıtı, sonraki ucu gönderildiğinde ele alınmış olur.
:::

::: hint exr:drch-tight-subdivision
Birinci iddia için $U$'nun ikililerini, $U$'nun dışındaki ortak komşularının sayısına göre, küçükten büyüğe, $p_1, p_2, \dots$ olarak sıralayın. $p_i$'nin böyle ortak komşularının sayısı $i$'den az olsaydı $p_1, \dots, p_i$, ortak komşu sayısı $i$'den az olan $i$ ikili olurdu; varsayım bunu dışlar. Demek ki $p_i$'nin $U$'nun dışında en az $i$ ortak komşusu vardır ve bunların en çok $i - 1$ tanesini $p_1, \dots, p_{i-1}$ kullanır. Kullanılmamış birini $p_i$'nin orta köşesi olarak seçin.

İkinci iddia için $T$'yi @thm:drch-lemma teoreminin ispatındaki gibi seçin. Her $i$ için, $A$'daki, $i$'den az ortak komşusu olan ikililerin beklenen sayısı en çok $\binom{n}{2} (i/n)^t$'dir. Fox ve Sudakov bu sayımları uygun ağırlıklarla toplar ve birkaç köşe siler [@foxsudakov2011, Teorem 8.1].
:::
