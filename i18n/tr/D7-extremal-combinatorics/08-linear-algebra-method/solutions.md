---
title: Çözümler
source: content/D7-extremal-combinatorics/08-linear-algebra-method/solutions.md
source_hash: "97cb0987"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ldim-opening
1. Hayır. 5 büyüklüğündeki kulübün üyeleri bütün kişilerdir, bu yüzden 1 büyüklüğündeki her kulüple tek bir ortak üyesi vardır.
2. Üç çiftin birleşimleri 8 kulüptür. Yalnız olan kişi bunların hiçbirinde değildir.
3. Bunlar kulüplerin büyüklükleridir.
:::

::: answer chk:ldim-oddtown
1. Son adımda: $v_j$ ile çarpım $c_j (v_j \cdot v_j)$ verir ve bunun $c_j$ olmasının tek nedeni $\lvert S_j \rvert$ sayısının tek olmasıdır.
2. En çok $2^{\lfloor 9/2 \rfloor} = 16$ ve 16 mümkündür.
3. Burada 7 satırla $A A^{\mathsf T} = 2J + 2I$ olur. Determinant $2^7 (1 + 2 \cdot \frac72) = 2^{10} = 1024$ sayısıdır. Böyle kümeler vardır: bir Fano düzleminin doğrularının tümleyenlerini alın.
:::

::: answer chk:ldim-graham-pollak
1. $\bigl( \sum_i x_i \bigr)^2 = 0$ olmasına ihtiyacımız var. O zaman $i < j$ ikilileri üzerinden toplam ile karelerin toplamı birbirine bağlanır.
2. En az 9. İlk parçanın büyüklüğü önemli değildir.
3. $(1, 1, 0)$ vektörü.
:::

::: answer chk:ldim-two-distance
1. Sınır $\binom52 = 10$ sayısıdır ve örnekte 6 nokta vardır.
2. $a$ ve $b$ uzaklıkları pozitif sayılardır.
3. Evet. Uzaklıklar kenar ve köşegendir.
:::

::: answer chk:ldim-intersections
1. Her ikisi de en çok $n$ küme verir. @thm:ldim-ray-chaudhuri-wilson içinde $s = 1$ olur.
2. İki üyenin kesişimi çift olmalıdır ve sınır $\binom n1 = n$ sayısıdır. Bu, eşit büyüklükteki kümeler için @thm:ldim-oddtown ifadesidir.
3. $x(x - 2) = 2 \binom x2 - \binom x1$.
:::

::: answer chk:ldim-ramsey
1. 4, 9, 14, 19 büyüklükleri bir ayrıt oluşturur. Bir kliğin en çok $\binom{125}{4} = 9\,691\,375$ köşesi vardır.
2. Ortaya çıkan büyüklüklerin sayısı $p^2 - p$ olur. $p = 3$ için bu 6'dır ve $\binom{27}{6} = 296\,010$ sayısı 351'den çok daha büyüktür.
3. Hayır. Böyle bir üçlünün $[7]$ içinde iki noktası $x, y$ vardır. Üçlü bir doğru değilse, $x$ ve $y$ noktalarından geçen doğrunun onunla bir değil, iki ortak elemanı vardır.
:::

::: answer chk:ldim-borsuk
1. $\binom73 = 35$ yarım küme vardır. $\lvert A \cap B \rvert = 2$ olan bir ikili içermeyen bir ailenin en çok $\binom71 = 7$ üyesi vardır.
2. En büyük uzaklıktaki $x$ vektörlerinin çarpımı en küçüktür ve bu çarpım negatiftir. @lem:ldim-half-sets ise 0 çarpımından söz eder. Kare alma, 0'ı en küçük değer yapar.
3. $\binom53 / \binom51 = 2$, yani en az iki renk.
:::

::: answer chk:ldim-skew-pairs
1. $a = 2$, $b = 3$ ve en çok $\binom52 = 10$ ayrıt eksiktir. Bu yüzden 28 ayrıtın en az 18'i gerekir.
2. $D_{ii} \ne 0$ sonucunu verir, çünkü $a + b$ satır farklı elemanlara aittir.
3. Öyledir, çünkü bağlantılıdır. En küçük değildir: 5 köşeli bir yolun yalnızca 4 ayrıtı vardır.
:::

::: answer chk:ldim-computing
1. Burada $n - 1 = 6$ olur. Rank $\mathbb{F}_2$ ve $\mathbb{F}_3$ üzerinde 6, $\mathbb{F}_5$ üzerinde 7'dir.
2. $p$ modülüne göre bağımsız satırların, determinantı $p$ modülüne göre 0 olmayan bir kare parçası vardır, bu yüzden bu determinant 0 değildir. $p$ modülüne göre 0 olan bir determinant, $p$'nin sıfırdan farklı bir katı olabilir.
3. Yeni $uv$ ayrıtı ile böyle $r - 2$ köşe birlikte $K_r$ çizgesinin bir kopyasıdır ve $uv$ ayrıtını içeren her kopya bu biçimdedir.
:::

## Alıştırmalar

::: solution exr:ldim-four-clubs
$[4]$ içindeki tek büyüklükteki kümeler, 4 tane tek elemanlı küme ve 4 tane üçlüdür. Tek elemanlı iki küme ayrıktır ve farklı iki üçlünün 2 ortak elemanı vardır. Tek elemanlı bir $\{i\}$ kümesi ile bir üçlünün kesişimi yalnızca $i$ üçlüde değilse çifttir, yani üçlü $[4] \setminus \{i\}$ olur. Bir liste her iki türü de içeriyorsa, içindeki tek elemanlı her küme içindeki her üçlüye bu biçimde karşılık gelir. Demek ki her türden tek bir küme vardır ve listede 2 kulüp bulunur. Bu yüzden dört kulüplü bir liste ya tek elemanlı kümelerin hepsinden ya da üçlülerin hepsinden oluşur. 2 liste vardır.
:::

::: solution exr:ldim-size-one
1. Bütün büyüklükler 1'dir, bütün kesişimler boştur ve $n$ küme vardır. @thm:ldim-oddtown gereğince hiçbir aile daha büyük değildir.
2. $n = 1$ ve $n = 2$ için tek büyüklükte başka küme yoktur. $n = 3$ için tek büyüklükteki biricik başka küme $[3]$ kümesidir. Bu kümenin her $\{i\}$ ile bir ortak elemanı vardır, bu yüzden başka hiçbir kümeyle birlikte bulunamaz. Demek ki $n \le 3$ için bu aile, en büyük olan biricik ailedir. $n \ge 4$ için $[4]$ içindeki dört üçlü, $\{5\}, \dots, \{n\}$ kümeleriyle birlikte $n$ üyeli başka bir ailedir.
:::

::: solution exr:ldim-k5-bicliques
1. 5'ten $\{1, 2, 3, 4\}$ kümesine giden yıldızı, sonra $\{1, 2\}$ ile $\{3, 4\}$ arasındaki $K_{2,2}$ çizgesini ve iki tekil ayrıtı, $12$ ile $34$ ayrıtlarını alın.
2. Yıldız olmayan bir biklik $K_{2,2}$ ya da $K_{2,3}$ olur, çünkü yalnızca 5 köşe vardır; her ikisi de 4 köşeli bir döngü içerir. Bunlardan ikisinin ayrık olamayacağını gösterelim. $K_{2,3}$ dışındaki ayrıtlar bir ayrıt ve bir üçgendir, böyle bir döngü içermezler. $\{1, 2\}$ ile $\{3, 4\}$ arasındaki bir $K_{2,2}$ dışındaki ayrıtlar $12$, $34$ ve 5'teki dört ayrıttır. 4 köşeli bir döngü bir köşeyi dışarıda bırakır. 5'i dışarıda bırakırsa yalnızca iki ayrıt vardır. 1'i dışarıda bırakırsa 2'nin 5 köşesinden başka komşusu yoktur. Öbür köşeler 1 gibidir. Demek ki en çok bir üye yıldız değildir.
:::

::: solution exr:ldim-pair-points
1. $\{i, j\}$ ikilisi $2 \cdot 3 = 6$ başka ikiliyle bir eleman paylaşır ve $\binom32 = 3$ ikiliden ayrıktır. Demek ki $\sqrt 2$ uzaklığında 6 nokta, 2 uzaklığında 3 nokta vardır.
2. Köşeler, 5 elemanlı bir kümedeki ikililerdir ve ayrık iseler birleştirilirler. Bu, Petersen çizgesidir.
3. İki doğrunun tek bir ortak noktası vardır, bu yüzden noktalardan herhangi ikisi 4 koordinatta farklıdır. Tek uzaklık 2'dir. 7 nokta, boyutu 6 olan $\sum_i x_i = 3$ hiperdüzleminde düzgün bir simpleksin köşeleridir.
:::

::: solution exr:ldim-odd-odd
Üye sayısı $m \ge 1$ olsun ve $\mathbb{F}_2$ üzerinde $u_i = v_i + v_1$ olsun. Bütün $v_i \cdot v_j$ çarpımları 1'dir, $i = j$ için de. Bu yüzden $u_i \cdot u_j = 1 + 1 + 1 + 1 = 0$ ve $u_i \cdot v_1 = 1 + 1 = 0$ olur. $U$, $u_i$ vektörlerinin germesi ve boyutu $d$ olsun; $W$ de $U$ ile $v_1$'in germesi olsun. $v_1$ vektörü $U$ içinde değildir, çünkü $v_1 \cdot v_1 = 1$ iken bütün $u \in U$ için $u \cdot v_1 = 0$ olur. Demek ki $\dim W = d + 1$. $W$'nin her vektörünün $U$'nun her vektörüyle çarpımı 0'dır, bu yüzden $W \subseteq U^{\perp}$ ve $d + 1 \le n - d$ olur. Demek ki $d \le \lfloor (n-1)/2 \rfloor$. $m$ tane $u_i$ vektörü $U$'nun farklı elemanlarıdır, bu yüzden $m \le 2^d$ olur.

Eşitlik için $[n - 1]$ içindeki $\{1, 2\}, \{3, 4\}, \dots$ çiftlerinin birleşimlerini alın ve her birine $n$ elemanını ekleyin. Böyle $2^{\lfloor (n-1)/2 \rfloor}$ küme vardır.
:::

::: solution exr:ldim-fano
1. $\{0, 1, 3\}$ kümesinin iki elemanının 7 modülüne göre farkları $\pm 1, \pm 2, \pm 3$ olur ve sıfırdan farklı her sınıf yalnız bir kez ortaya çıkar. Bu yüzden kaydırılmış iki kümenin tek bir ortak elemanı vardır. $n = m = 7$ ve $\lambda = 1$ olur, bütün büyüklükler de 3'tür. O zaman $A A^{\mathsf T} = 2I + J$ olur ve determinantı $2^7 (1 + \frac72) = 576$ sayısıdır. Demek ki $\lvert \det A \rvert = 24$.
2. $A$, her küme için bir satırı olan $n \times n$ tablo olsun. O zaman $A A^{\mathsf T} = (k - \lambda) I + \lambda J$ ve $A J = k J$ olur. @thm:ldim-fisher ispatı gereğince $A$'nın satırları bağımsızdır, bu yüzden $A$ tersinirdir ve $A^{-1} J = \frac1k J$ olur. Demek ki

$$ A^{\mathsf T} A = A^{-1} (A A^{\mathsf T}) A = (k - \lambda) I + \lambda A^{-1} J A = (k - \lambda) I + \tfrac{\lambda}{k} J A . $$

$r_j$, $j$'yi içeren kümelerin sayısı olsun. $A^{\mathsf T} A$ matrisinin $(j, j)$ yerindeki elemanı $r_j$ olur ve $J A$ matrisinin $j$ sütunundaki her eleman $r_j$ olur. Bu yüzden $r_j = (k - \lambda) + \frac{\lambda}{k} r_j$. Bu, $r_j \frac{k - \lambda}{k} = k - \lambda$ ve $r_j = k$ verir.
:::

::: solution exr:ldim-one-distance
Noktalar $x_0 = 0, x_1, \dots, x_m$ olsun ve uzaklık $d > 0$ olsun. $i, j \ge 1$ için $x_i \cdot x_i = d^2$ olur ve $d^2 = \lvert x_i - x_j \rvert^2 = 2 d^2 - 2 x_i \cdot x_j$ eşitliği $i \ne j$ için geçerlidir, bu yüzden $x_i \cdot x_j = \frac12 d^2$ olur. $\sum_i c_i x_i = 0$ ise, @eq:ldim-fisher eşitliğindeki gibi

$$ 0 = \Bigl\lvert \sum_i c_i x_i \Bigr\rvert^2 = \tfrac12 d^2 \Bigl( \sum_i c_i \Bigr)^2 + \tfrac12 d^2 \sum_i c_i^2 , $$

elde edilir, bu yüzden bütün $c_i$ sayıları 0'dır. $m$ vektör $\mathbb{R}^n$ içinde bağımsızdır, bu yüzden $m \le n$ olur ve en çok $n + 1$ nokta vardır.

$\mathbb{R}^{n+1}$ uzayının $e_1, \dots, e_{n+1}$ noktaları arasındaki uzaklıklar $\sqrt 2$ olur ve bu noktalar $\sum_i x_i = 1$ hiperdüzleminde, yani $\mathbb{R}^n$ uzayının bir kopyasında bulunur.
:::

::: solution exr:ldim-lines
1. $\Lambda$ bütün bu doğruların kümesi olsun ve her $x$ noktası için $S_x \subseteq \Lambda$, $x$'ten geçen doğruların kümesi olsun. Farklı iki $x, y$ noktası tek bir ortak doğru üzerindedir, bu yüzden $\lvert S_x \cap S_y \rvert = 1$ olur. $S_x = S_y$ ise $S_x$ kümesinin tek bir doğrusu vardır ve bu doğru $x$'i ve öbür noktaların her birini içerir. Durum böyle değildir. Demek ki $\Lambda$'nın, $\lambda = 1$ olan $n$ farklı alt kümesi vardır ve @thm:ldim-fisher $n \le \lvert \Lambda \rvert$ verir.
2. Bir doğru üzerinde $n - 1$ nokta ve dışarıda bir nokta alın. Doğrular, bu doğru ile dışarıdaki noktadan geçen $n - 1$ doğrudur.
3. Yalnızca iki noktanın tek bir ortak doğru üzerinde olduğunu ve hiçbir doğrunun bütün noktaları içermediğini kullandık. Demek ki şu teoremi elde ederiz. $P$, $n \ge 2$ elemanlı bir küme olsun ve $\Lambda$, $P$'nin hiçbiri $P$'ye eşit olmayan alt kümelerinin bir ailesi olsun. $P$'nin herhangi iki elemanının tek bir üyede birlikte bulunduğunu varsayalım. O zaman $\Lambda$'nın en az $n$ üyesi vardır.
:::

::: solution exr:ldim-two-sizes
1. Farklı iki ikilinin 0 ya da 1 ortak elemanı vardır, bu yüzden $\binom n2$ ikilinin hepsine izin vardır. $s = 2$ için sınır aynı sayıdır.
2. $k - 2$ elemanlı bir $C$ kümesini sabit tutalım ve farklı iki $x, y \notin C$ ile bütün $C \cup \{x, y\}$ kümelerini alalım. Bunlardan $\binom{n-k+2}{2}$ tane vardır ve herhangi ikisinin $k - 2$ ya da $k - 1$ ortak elemanı vardır.
3. Koşul, üçlüler ailesinin kesişen olduğunu söyler. $n \ge 6$ için @thm:sset-ekr en çok $\binom{n-1}{2}$ üçlü verir. $k = 3$ ile Madde 2 bu sayıyı verir. Demek ki $f(n, 3, \{1, 2\}) = \binom{n-1}{2}$.
4. Her üçlü 3 ikili içerir ve hiçbir ikili iki üçlüde bulunmaz. Bu yüzden en çok $\binom72 / 3 = 7$ üçlü vardır ve bir Fano düzleminin doğruları böyle 7 üçlüdür. Teorem yalnızca $\binom72 = 21$ verir.
:::

::: solution exr:ldim-sphere
1. Merkezi 0'a taşıyın ve yarıçap $R$ olsun. $x, y \in X$ için $\lvert y - x \rvert^2 = 2R^2 - 2 x \cdot y$ olur. Bu yüzden küre üzerinde bir fonksiyon olarak $f_x(y) = (2R^2 - a^2 - 2 x \cdot y)(2R^2 - b^2 - 2 x \cdot y)$ tanımlayın. Yine $f_x(x) = a^2 b^2 \ne 0$ ve öbür noktalar için $f_x(x') = 0$ olur, bu yüzden bu fonksiyonlar bağımsızdır. Bunlar, $i \le j$ olan $y_i y_j$ fonksiyonlarının, $y_i$ fonksiyonlarının ve 1'in germesinde bulunur. Bunlar $\binom{n+1}{2} + n + 1$ fonksiyondur. Küre üzerinde $y_1^2 + \dots + y_n^2 = R^2$ olur, bu yüzden bunlardan biri öbürlerinin bir bileşimidir. Boyut en çok $\binom{n+1}{2} + n = \frac12 n (n + 3)$ olur.
2. Düzgün beşgenin bir çember üzerinde 5 noktası vardır ve $\frac12 \cdot 2 \cdot 5 = 5$ olur.
3. Her $e_i + e_j$ noktası, hiperdüzlemin $\frac{2}{n+1} (1, \dots, 1)$ noktasına aynı uzaklıktadır. Sınır $\frac12 n(n+3)$ sayısıdır ve kümenin $\frac12 n (n + 1)$ noktası vardır, bu yüzden fark $n$ olur.
:::

::: solution exr:ldim-weak-triangles
1. Bir adım, ortak komşusu olan iki köşeyi birleştirir, yani bu köşeler zaten aynı bileşendedir. Bu yüzden adımlar bileşenleri değiştirmez ve $K_n$ çizgesine götüren bir çizge bağlantılıdır. Tersine, $G$ bağlantılı olsun ve tam olmasın. Komşu olmayan iki köşe ve aralarındaki bir en kısa yolu alın. Bu yolun birinci ve üçüncü köşeleri komşu değildir ve ortak bir komşuları vardır. Demek ki bir adım mümkündür ve çizge bağlantılı kalır. Sonlu sayıda adımdan sonra çizge $K_n$ olur.
2. Bir ağacın $n - 1$ ayrıtı vardır, bu yüzden $\binom n2 - (n - 1) = \binom{n-1}{2}$ adım vardır.
3. Bir tur, 2 uzaklığındaki bütün ikilileri birleştirir. $k$ uzaklığındaki iki köşenin uzaklığı bundan sonra $\lceil k/2 \rceil$ olur. Başlangıçta en büyük uzaklık $n - 1$ sayısıdır ve sonunda 1 olmalıdır. Bu yüzden tur sayısı, $t$ sayılarından $2^t \ge n - 1$ koşulunu sağlayan en küçüğüdür, bu da $\lceil \log_2 (n-1) \rceil$ olur.
:::

::: solution exr:ldim-plane
1. İki üçgenin ortak kenarı $QR$ olur, bu yüzden $PS$ bir üçgenin yüksekliğinin iki katıdır ve $PS = \sqrt 3$ olur. 3 renkle $P, Q, R$ noktalarının üç farklı rengi vardır, $Q, R, S$ noktalarının da. Demek ki $S$, $P$'nin rengindedir.
2. $S$ noktası, $P$'nin çevresinde $\sqrt 3$ yarıçaplı bir çember üzerinde hareket eder. $1 < 2 \sqrt 3$ olduğu için bir dönme $\lvert S S' \rvert = 1$ verir. 3 renkli bir boyamada $S$ ve $S'$ noktalarının her ikisi de $P$'nin rengindedir. Ama aralarındaki uzaklık 1'dir, bu bir çelişkidir. Demek ki bu 7 nokta için 3 renk yetmez.
3. Sınır $\binom n3 / \binom n1 = \frac16 (n-1)(n-2)$ sayısıdır. Bu, $\frac{20}{6}$ değerini $n = 6$ için, 5 değerini $n = 7$ için alır. Demek ki en küçük $n$ 7'dir.
:::

::: solution exr:ldim-cube
1. Program, $\sqrt 2$ ve 2 uzaklıklarıyla 16 bulur. `linalg` paketinin `CubeTwoDistance` fonksiyonu her uzaklık ikilisi için bir çizge kurar ve en büyük bir klik arar.
2. Birlerinin sayısı çift olan bütün kelimeleri alın. Bunlardan herhangi ikisi 2 ya da 4 yerde farklıdır. Karşıtı için, bütün uzaklıklar $\sqrt 2$ ya da 2 olsun. O zaman herhangi iki kelime çift sayıda yerde farklıdır, bu yüzden birlerin sayıları aynı paritededir. Her pariteden 16 kelime vardır.
3. Teoremin sınırı $\binom72 = 21$ sayısıdır ($n = 5$ için). $\{0, 1\}^4$ için program 8 nokta bulur ve sınır 15'tir. $\{0, 1\}^6$ için 16 nokta bulur ve sınır 28'dir.
:::

::: solution exr:ldim-lean
$\mathbb{F}_2^n$ uzayının boyutu $n$ olur, bu yüzden $n + 1$ vektör bağımlıdır. $\mathbb{F}_2$ içindeki bir katsayı 0 ya da 1'dir. Demek ki sıfırdan farklı bir katsayısı olan bir bağıntı, boş olmayan bir $S$ kümesi üzerinden bir toplamdır. Madde 2 için kulüplerin geliş vektörlerini kullanın. Toplamın $x$ koordinatı, $S$ içindeki kulüplerden $x$'i içerenlerin sayısının 2 modülüne göre değeridir.

```lean
import Mathlib.Data.ZMod.Basic
import Mathlib.LinearAlgebra.Dimension.Constructions
import Mathlib.Tactic

open Finset

theorem sum_zero {n : ℕ} (v : Fin (n + 1) → (Fin n → ZMod 2)) :
    ∃ S : Finset (Fin (n + 1)), S.Nonempty ∧ ∑ i ∈ S, v i = 0 := by
  have h : ¬ LinearIndependent (ZMod 2) v := by
    intro h
    have := h.fintype_card_le_finrank
    simp at this
  obtain ⟨g, hg, i, hi⟩ := Fintype.not_linearIndependent_iff.mp h
  refine ⟨univ.filter (fun j => g j ≠ 0), ⟨i, by simp [hi]⟩, ?_⟩
  rw [sum_filter]
  refine Eq.trans (sum_congr rfl fun j _ => ?_) hg
  have two : ∀ x : ZMod 2, x = 0 ∨ x = 1 := by decide
  rcases two (g j) with hj | hj <;> simp [hj]

theorem clubs {n : ℕ} (C : Fin (n + 1) → Finset (Fin n)) :
    ∃ S : Finset (Fin (n + 1)), S.Nonempty ∧
      ∀ x, Even (S.filter (fun i => x ∈ C i)).card := by
  obtain ⟨S, hS, h⟩ := sum_zero (fun i x => if x ∈ C i then (1 : ZMod 2) else 0)
  refine ⟨S, hS, fun x => ?_⟩
  have := congrFun h x
  rw [Finset.sum_apply, sum_boole] at this
  exact ZMod.natCast_eq_zero_iff_even.mp this
```

Kod, Lean 4.36.0 ve Mathlib ile kontrol edildi.
:::

::: solution exr:ldim-nonuniform
1. $f_i(v_i) = \prod_l (\lvert A_i \rvert - l)$ olur ve bütün çarpanlar için $l < \lvert A_i \rvert$ geçerlidir, bu yüzden bu değer 0 değildir. $j < i$ ve $l = \lvert A_i \cap A_j \rvert \in L$ olsun. $l = \lvert A_i \rvert$ ise $A_i \subseteq A_j$ olur ve $\lvert A_j \rvert \le \lvert A_i \rvert$ eşitsizliği $A_i = A_j$ verir, bu da yanlıştır. Demek ki $l < \lvert A_i \rvert$ olur ve $f_i(v_j)$ değerinin $l - l = 0$ çarpanı vardır.
2. $\sum_i c_i f_i = 0$ olduğunu ve $c_i$ sayılarının hepsinin birden 0 olmadığını varsayalım. $j$, $c_j \ne 0$ olan en küçük indis olsun. $v_j$ noktasında, $i > j$ olan bütün $f_i$ fonksiyonları 0'dır. Demek ki $c_j f_j(v_j) = 0$ olur, bu bir çelişkidir.
3. Her $f_i$, derecesi en çok $s$ olan bir polinomdur. $\{0, 1\}^n$ üzerinde, $e \ge 1$ olan her $x_i^e$ kuvvetinin yerine $x_i$ koyabiliriz. O zaman $f_i$, en çok $s$ farklı değişkenin çarpımlarının bir bileşimidir. Böyle $\sum_{i=0}^{s} \binom ni$ çarpım vardır.
4. $[n]$ kümesinin en çok $s$ elemanlı bütün alt kümelerini ve $L = \{0, \dots, s - 1\}$ kümesini alın. En çok $s$ elemanlı farklı iki kümenin en çok $s - 1$ ortak elemanı vardır.
:::

::: solution exr:ldim-raigorodskii
1. $x \ne y$ için $x \cdot y \le a + b - 1$ olur, çünkü $\lvert x - y \rvert^2 = 2(a + b) - 2 x \cdot y$ pozitiftir. Bir $x_i y_i = -1$ terimi, $x$'in ya da $y$'nin bir $-1$ elemanını kullanır, bu yüzden $x \cdot y \ge -2b$ olur. $a + b$'nin sınıfında $a + b - p$ sayısından sonra gelen bir küçük sayı $a + b - 2p$ olur. $p$ üzerindeki koşul gereğince bu sayı $a + b - (a + 3b) = -2b$ sayısından küçüktür. Demek ki yalnızca $a + b - p$ kalır. O zaman uzaklık $\sqrt{2p}$ olur.
2. $x \in X$ için $\mathbb{F}_p$ üzerinde $f_x(y) = \prod_l (x \cdot y - l)$ olsun; burada $l$, $a + b$'nin sınıfından farklı $p - 1$ sınıfı dolaşır. O zaman $f_x(x) \ne 0$ olur ve Madde 1 gereğince öbür her $y \in X$ için $f_x(y) = 0$ olur. Demek ki $X$ üzerindeki bu fonksiyonlar bağımsızdır. $f_x$ polinomunun derecesi en çok $p - 1$ olur. Vektörlerin elemanları $-1, 0, 1$ sayılarıdır, bu yüzden $y_i^3 = y_i$ olur ve her üs, derece büyümeden en çok 2 yapılabilir. Demek ki $D$ tane tek terimli, bütün $f_x$ fonksiyonlarını içeren bir uzayı gerer.
3. Saydığımız her tek terimli için $q^{\sum c_i - (p - 1)} \ge 1$ olur. Demek ki $D \le q^{-(p-1)} \sum q^{\sum c_i}$ olur ve toplamı bütün $c \in \{0, 1, 2\}^n$ üzerinden alabiliriz. Bu toplam $(1 + q + q^2)^n$ olur.
4. $a = \lfloor 0.3 n \rfloor$ ve $b = \lfloor 0.06 n \rfloor$ olsun ve $p$, $\frac12 (a + 3b)$ sayısından büyük en küçük asal olsun. @thm:ldim-chromatic-space ispatındaki, asallarla ilgili bilgi gereğince $p / n \to 0.24$ olur, bu yüzden büyük $n$ için $p \le a + b$ olur. Ölçeklemeden sonra, $V$'nin aynı renkteki iki vektörü $\sqrt{2p}$ uzaklığında değildir. Demek ki $\chi(\mathbb{R}^n) \ge \lvert V \rvert / D$. Burada $\lvert V \rvert = \binom na \binom{n-a}{b}$ olur. Aynı ispattaki binom katsayıları kestirimiyle $\frac1n \log \lvert V \rvert$ ifadesi $-0.3 \log 0.3 - 0.06 \log 0.06 - 0.64 \log 0.64$ sayısına yakınsar, bu yüzden $\lvert V \rvert = (2.2605\dots + o(1))^n$ olur. Madde 3 gereğince $D \le (0.23^{-0.24} \cdot 1.2829 + o(1))^n = (1.8254\dots + o(1))^n$ olur. İki tabanın oranı $1.2383\dots$ sayısıdır ve bu, 1.238'den büyüktür.
:::

::: solution exr:ldim-parts
1. $r_k = a_k + b_k$ olsun. Her $k$ için $X_k$ kümesinin elemanlarına, @thm:ldim-skew-bollobas ispatındaki gibi $\mathbb{R}^{r_k}$ içinde vektörler verin ve $D^{(k)}_{ij}$, $A_i \cap X_k$ ile $B_j \cap X_k$ için olan satırların determinantı olsun. ($r_k = 0$ ise bu 1 olsun.) Bu determinant ancak ve ancak $A_i \cap B_j$ kesişiminin $X_k$ içinde bir elemanı varsa 0'dır. $D_{ij} = \prod_k D^{(k)}_{ij}$ olsun. O zaman $D_{ii} \ne 0$ olur ve $D_{ij} = 0$ eşitliği $i < j$ için geçerlidir, bu yüzden $D$ matrisinin rankı $m$ olur. @eq:ldim-laplace gereğince, $\binom{r_k}{a_k}$ koordinatlı vektörlerle $D^{(k)}_{ij} = u^{(k)}_i \cdot z^{(k)}_j$ olur. $k$ üzerinden çarpımı açın: $D_{ij}$, her çarpandan bir koordinatın her seçimi için bir koordinatı olan iki vektörün skaler çarpımıdır. Demek ki rank en çok $\prod_k \binom{r_k}{a_k}$ olur.
2. $e_1, \dots, e_m$ adımların sırasıyla eksik ayrıtlar olsun ve $K^i$, $e_i$ ayrıtının tamamladığı $K_{s,t}$ kopyasının köşe kümesi olsun. @cor:ldim-weak-saturation içindeki gibi $A_i = e_i$ koyun ve $B_i$, $K^i$ dışındaki bütün köşelerin kümesi olsun. Parçalar, $a_1 = 1$, $b_1 = \mu - s$ olan $X_1 = M$ ile $a_2 = 1$, $b_2 = \nu - t$ olan $X_2 = N$ kümeleridir. $j > i$ için $e_j$ ayrıtı $K^i$ üzerindeki kopyada değildir. Bu ayrıt $M$ ile $N$'yi birleştirir, bu yüzden $e_j \not\subseteq K^i$ olur. Ters sırayla Madde 1, $m \le (\mu - s + 1)(\nu - t + 1)$ verir. Eşitlik için $M$ içinde $s - 1$ köşe ve $N$ içinde $t - 1$ köşe seçin ve en az bir ucu bunların arasında olan bütün ayrıtları alın. Her eksik ayrıt, bu köşelerle birlikte hemen bir kopya tamamlar.
:::

::: solution exr:ldim-odd-cover
1. @ex:ldim-rank-j gereğince rank, çift $n$ için $n$, tek $n$ için $n - 1$ olur, yani $2 \lfloor n/2 \rfloor$ olur. $B_k$, $(i, j)$ yerinde $i \in X_k$, $j \in Y_k$ için 1 olan matris olsun. Koşul, $\mathbb{F}_2$ üzerinde $J - I = \sum_k (B_k + B_k^{\mathsf T})$ olduğunu söyler. Her $B_k$ matrisinin rankı 1'dir, bu yüzden toplamın rankı en çok $2m$ olur. Bu, $m \ge \lfloor n/2 \rfloor$ verir.
2. Her köşeye dört işaretli bir kelime verin: $k$ numaralı işaret, köşe $X_k$ içindeyse 1, $Y_k$ içindeyse 0, diğer durumlarda $*$ olur. $1, \dots, 8$ köşelerinin kelimeleri şunlardır:

$$ {*}111, \quad {*}000, \quad 1{*}10, \quad 110{*}, \quad 10{*}1, \quad 0{*}01, \quad 01{*}0, \quad 001{*} . $$

Bir ayrıt, bir kelimede 1, öbüründe 0 olan her yer için bir kez örtülür. 28 ikilinin kontrolü, böyle 1 ya da 3 yer verir. $12$, $36$, $48$ ve $57$ ayrıtları üç kez, öbürleri bir kez örtülür. Bir kontrol olarak, $4 \cdot 9 = 36 = 24 + 3 \cdot 4$.

3. $n = 3$ için sınır 1'dir. Ama bir biklikte üçgen yoktur, bu yüzden tek bir biklik $K_3$ çizgesinin üç ayrıtını örtemez. @thm:ldim-graham-pollak gereğince iki tanesi yeter.
:::

::: solution exr:ldim-mod-six
1. $k \equiv 0$ için köşegendeki eleman $f(k) \equiv (-1)(-2)(-3)(-4)(-5) = -120 \equiv 0 \pmod 6$ olur. Hiçbir çarpan 6'ya bölünmez ama çarpım bölünür. Bu yüzden determinantın 0 olmadığını söyleyemeyiz.
2. $j$'yi 2 tabanında $j_0, j_1, \dots$ basamaklarıyla yazın. 2 modülüne göre $(1 + x)^{2^i} \equiv 1 + x^{2^i}$ olur, bu yüzden $(1 + x)^j \equiv \prod_i (1 + x^{2^i})^{j_i}$ olur. $x^{2^i}$ teriminin katsayısı $j_i$ olur. Demek ki $\binom{j}{2^i} \equiv j_i \pmod 2$ olur ve $8 \mid j$, $j_0 = j_1 = j_2 = 0$ demektir. 3 tabanında aynı argüman $\binom{j}{3^i} \equiv j_i \pmod 3$ verir ve $9 \mid j$, $j_0 = j_1 = 0$ demektir.
3. $E_r(x)$, $x_1, \dots, x_{71}$ arasından $r$ farklı değişkenin bütün çarpımlarının toplamı olsun. $x \in \{0, 1\}^{71}$ kelimesinde $j$ tane bir varsa $E_r(x) = \binom jr$ olur. Şöyle tanımlayalım:

$$ Q_2 = 1 - (1 - E_1)(1 - E_2)(1 - E_4), \qquad Q_3 = 1 - (1 - E_1^2)(1 - E_3^2) . $$

O zaman $Q_2$ ancak ve ancak $8 \mid j$ ise çifttir. 3 modülüne göre her $1 - E_r^2$ çarpanı 0 ya da 1'dir, bu yüzden $Q_3$ ancak ve ancak $9 \mid j$ ise 3'e bölünür. Dereceler 7 ve 8'dir. $Q = 3 Q_2 + 4 Q_3$ koyun. Bu polinom 2 modülüne göre $Q_2$ ile, 3 modülüne göre $Q_3$ ile denktir. Demek ki $6 \mid Q(x)$ ancak ve ancak $72 \mid j$ ise geçerlidir. $0 \le j \le 71$ olduğu için bu, $j = 0$ demektir.

4. 0 ve 1 değerleri için $z_i^e$ yerine $z_i$ koyabiliriz. Demek ki 6 modülüne göre polinom $\sum_I c_I \prod_{i \in I} z_i$ olur; burada $I$, $[71]$ kümesinin en çok 8 elemanlı alt kümelerini dolaşır ve $c_I \in \{0, \dots, 5\}$ olur. $S_w$, $1 \le c \le c_I$ olan bütün $(I, u, c)$ üçlülerinin kümesi olsun; burada $u$, $w$ kelimesinin $I$ içindeki yerlerde bulunan parçasıdır. $w$ ve $w'$ kelimelerinin ortak bir $(I, u, c)$ üçlüsü ancak ve ancak $I$ içindeki bütün yerlerde aynı iseler vardır. Demek ki $\lvert S_w \cap S_{w'} \rvert = \sum_I c_I \prod_{i \in I} z_i$.
5. $w = w'$ için bütün $z_i$ değerleri 1'dir, bu yüzden $\lvert S_w \rvert = \sum_I c_I = k$ bütün kelimeler için aynıdır ve $k \equiv Q(0) \equiv 0 \pmod 6$ olur. $w \ne w'$ için en az bir $1 - z_i$ 1'dir, bu yüzden kesişimin büyüklüğü 6'ya bölünmez. Özellikle kümeler farklıdır, bu yüzden $k > 0$ olur. $q^{71}$ küme vardır. Bütün üçlülerin sayısı $h$ en çok $5 \sum_{i \le 8} \binom{71}{i} q^i \le C q^8$ olur, burada $C = 5 \cdot 2^{71}$. Demek ki $\binom h5 \le h^5 \le C^5 q^{40}$ olur ve bu, büyük $q$ için $q^{71}$ sayısından küçüktür. Kaynak, 2'nin ve 3'ün daha yüksek kuvvetlerini kullanır. O zaman değişkenlerin sayısı dereceden daha hızlı büyür ve kümelerin sayısı $h$'nin her sabit kuvvetinden büyük olur.
:::
