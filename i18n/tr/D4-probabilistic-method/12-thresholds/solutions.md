---
title: "Çözümler"
source: content/D4-probabilistic-method/12-thresholds/solutions.md
source_hash: "739eee71"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:kkc-opening
1. Minimal elemanlar, büyüklüğü $3$ olan $4$ kümedir, dolayısıyla $\ell(\mathcal{F}) = 3$'tür. Rastgele bir küme, $3$ ya da $4$ noktası olduğunda $\mathcal{F}$ içindedir, dolayısıyla $\mu_p(\mathcal{F}) = 4 p^3 (1 - p) + p^4 = 4 p^3 - 3 p^4$'tür.
2. $\mathcal{F} = \emptyset$ için her $p$'de $\mu_p(\mathcal{F}) = 0$, $\mathcal{F} = \mathcal{P}(X)$ için $\mu_p(\mathcal{F}) = 1$'dir. Her iki durumda da hiçbir $p$, $1/2$ değerini vermez.
3. Burada $N = |X|$ olmak üzere $\mu_p(\mathcal{F}) = p^N$'dir, dolayısıyla $p_c(\mathcal{F}) = 2^{-1/N}$'dir. Tek minimal eleman $X$'tir, dolayısıyla $\ell(\mathcal{F}) = N$'dir.
:::

::: answer chk:kkc-expectation
1. Minimal elemanlar $3$ ikilidir. Bir örtünün her ikilinin içinde bir üyesi olmalıdır. $3$ ikiliden oluşan örtünün bedeli $3 p^2$, $\{\{1\}, \{2\}\}$ örtüsününki $2p$, $\{\{1\}, \{2, 3\}\}$ karma örtüsününki $p + p^2$'dir. $0.4$ yakınındaki $p$ için en ucuzu $3 p^2$'dir ve $3 p^2 = 1/2$, $q(\mathcal{F}) = 1/\sqrt{6} \approx 0.4082$ verir. Ayrıca $\mu_p(\mathcal{F}) = 3 p^2 - 2 p^3$ ve $p_c(\mathcal{F}) = 1/2$'dir.
2. Boş kümenin bedeli her $p$'de $p^0 = 1 > 1/2$'dir. Demek ki $\emptyset$'yi üye olarak içeren bir örtünün bedeli $1/2$'den büyüktür.
3. Hiçbir minimal eleman boş değildir, dolayısıyla her biri bir nokta içerir. $N$ tek elemanlı küme, bedeli $N p$ olan bir örtü oluşturur; bu bedel $p = 1/(2N)$ için en çok $1/2$'dir.
:::

::: answer chk:kkc-conjecture
1. Bir nokta $6$ ikilinin $3$'ünün içindedir, dolayısıyla büyüklüğü $1$ olan bir $T$ kümesinin ölçüsü $1/2$'dir ve $\tau \ge 1/2$ olur. Bir ikilinin ölçüsü $1/6$'dır; bu, $\tau \ge 6^{-1/2} \approx 0.408$ için en çok $\tau^2$'dir. Daha büyük kümelerin ölçüsü $0$'dır. Demek ki en küçük $\tau$ değeri $1/2$'dir.
2. $g$, $K_4$'ün $6$ ayrıtının her birinde $1/2$, öteki yerlerde $0$ olsun. Her mükemmel eşlemenin $2$ ayrıtı vardır, dolayısıyla toplamı $1$'dir. $p$'deki bedel $3 p$'dir. Fonksiyon $1/2$ değerini alır, dolayısıyla bir örtünün göstergesi değildir.
3. $T \subseteq S$ için $\{ S' \in \mathcal{H} : T \subseteq S' \}$'nün ölçüsü $1$'dir, dolayısıyla $|T| = 1, \dots, s$ için $\tau^{|T|} \ge 1$ olur ve en küçük $\tau$ değeri $1$'dir. Önerme $q < 1$ ve $q_f \le 1$ verir; bu yeni bir şey söylemez. Gerçekte $q = 2^{-1/s}$'dir.
:::

::: answer chk:kkc-park-pham
1. $\ell = 1$ için $\ell_0 = 1$ ve $\ell_1 = 0$ olmak üzere $r = \lfloor \log_2 1 \rfloor + 1 = 1$'dir. Bu bir tek turda, büyüklüğü $1$ olan bir parça $\mathcal{G}_1$'e gider. Büyüklüğü $0$ olan bir parça, $W_1$'in $\mathcal{H}$'nin bir üyesini içerdiği anlamına gelir.
2. $T \cap W = \emptyset$ olduğundan $W = Z \setminus T$ elde ederiz. Demek ki $(Z, T)$ ikilisi $W$'yi geri verir.
3. Teoremin ispatında, ayrı satırda yazılmış ilk formülde kullanır. $W \notin \mathcal{F}$ ise $\mathcal{G}$ bir örtüdür ve $\mathcal{F}$, $p$-küçük olmadığından $C$ bedeli $1/2$'den büyüktür. Bu, $\mathbb{P}(W \notin \mathcal{F}) \le \mathbb{P}(C > 1/2)$ verir.
:::

::: answer chk:kkc-consequences
1. $K_4$'ün $3$ Hamilton döngüsü vardır ve her ayrıt bunların $2$'sinin içindedir. $s = 1$ ve $c = 1$ ile formül $2^0 \cdot (4 - 1 - 1)! = 2$ verir.
2. $16 (2e/4)(\lfloor \log_2 2 \rfloor + 1) = 16 e \approx 43.5$ verir. Bu $1$'den büyüktür, dolayısıyla işe yaramaz. Gerçek değer, @ex:kkc-three-families örneğinden, $p_c = \sqrt{1 - 2^{-1/3}} \approx 0.4542$'dir.
3. Son adım $e^{s + c} \le e^{2s}$ eşitsizliğini kullanır; bu da $c \le s$ olmasını gerektirir. $c$ bileşenin her birinin bir ayrıtı olduğundan bu geçerlidir.
:::

::: answer chk:kkc-sunflowers
1. Evet. İlk üç kümenin hepsi $1$'i içerir ve ikili kesişimleri $\{1\}$'dir. Çekirdek $\{1\}$, taç yapraklar $\{2, 3\}$, $\{4, 5\}$ ve $\{6, 7\}$'dir.
2. Birbirlerinden farklıdırlar ve hepsi $x$'i içerir. $S \setminus \{x\} = S' \setminus \{x\}$ ise, ikisi de $x$'i içerdiğinden $S = S'$ olur.
3. Birbirinden farklı, sayıları $r - 1$'den çok tek elemanlı kümelerden oluşan bir aile, ayrık $r$ küme, yani çekirdeği boş olan bir ayçiçeği içerir. $r - 1$ noktalı bir kümenin $r - 1$ tek elemanlı alt kümesi böyle bir ayçiçeği içermez. Demek ki $r - 1$ sınırı olabilecek en iyi sınırdır.
:::

## Çözümler ve ipuçları

::: solution exr:kkc-two-or-one
Rastgele bir küme, $3$'ü içeriyorsa ya da $3$'ü içermeyip $1$ ve $2$'yi içeriyorsa $\mathcal{F}$ içindedir. Demek ki $\mu_p(\mathcal{F}) = p + (1 - p) p^2 = p + p^2 - p^3$ ve $p_c(\mathcal{F}) \approx 0.4030$'dur. Bir örtünün $\{3\}$'ün içinde bir üyesi ve $\{1, 2\}$'nin içinde bir üyesi olmalıdır. Boş kümenin bedeli $1$'dir, dolayısıyla ucuz örtüler, bedeli $2p$ olan $\{\{3\}, \{1\}\}$ ve bedeli $p + p^2$ olan $\{\{3\}, \{1, 2\}\}$'dir. $0 < p < 1$ için ikincisi daha ucuzdur. $p + p^2 > 1$ olduğunda, yani $p > (\sqrt{5} - 1)/2$ için, bedeli $1$ olan $\{\emptyset\}$ örtüsü ikisinden de ucuzdur. $1/2$ bedeli bu aralığın altındadır, dolayısıyla $p + p^2 = 1/2$, $q(\mathcal{F}) = (\sqrt{3} - 1)/2 \approx 0.3660$ verir.
:::

::: solution exr:kkc-triangles
Minimal elemanlar $4$ üçgendir. $4$ üçgenden oluşan örtünün bedeli $p = 1/2$'de $4 p^3 = 1/2$'dir, dolayısıyla $q(\mathcal{F}) \ge 1/2$'dir. $\{1, 2\}$ ve $\{3, 4\}$ iki ayrıtı bir örtü oluşturur, çünkü her üçgen dört köşeden birini dışarıda bırakır, dolayısıyla $\{1, 2\}$'yi ya da $\{3, 4\}$'ü içerir. Bedeli $p = 1/4$'te $2p = 1/2$'dir. @alg:kkc-expectation-threshold programı kesin olarak $q(\mathcal{F}) = 1/2$ verir. Her büyüklükteki kümeler $\mu_p(\mathcal{F}) = 4 p^3 (1 - p)^3 + 12 p^4 (1 - p)^2 + 6 p^5 (1 - p) + p^6$ ve $p_c(\mathcal{F}) \approx 0.5795$ verir.
:::

::: solution exr:kkc-find-sunflower
$\{1, 3, 6\}$, $\{2, 5, 7\}$ ve $\{4, 8, 9\}$ kümeleri ikişer ikişer ayrıktır, dolayısıyla çekirdeği boş olan bir ayçiçeği oluştururlar. $35$ üçlü üzerinde, @alg:kkc-sunflower algoritmasındaki gibi bir arama, başka bir tane bulmaz. Teorem $3! \cdot 2^3 = 48$'den çok küme gerektirir, dolayısıyla $7$ küme için hiçbir şey söylemez.
:::

::: solution exr:kkc-pm-four
Bunlar @ex:kkc-three-families örneğindeki $\mathcal{F}_3$'ün minimal elemanlarıdır. Bir ayrıt $3$ eşlemenin $1$'inin içindedir, dolayısıyla bir ayrıttan oluşan bir $T$ kümesinin ölçüsü $1/3$'tür. İki ayrıttan oluşan bir kümenin ölçüsü, küme bir eşlemeyse $1/3$, değilse $0$'dır. Daha büyük kümelerin ölçüsü $0$'dır. Koşullar $1/3 \le \tau$ ve $1/3 \le \tau^2$'dir, dolayısıyla en küçük $\tau$ değeri $1/\sqrt{3} \approx 0.5774$'tür. Önerme $q < 0.5774$ ve $q_f \le 0.5774$ verir. Gerçek değer $q = 1/\sqrt{6} \approx 0.4082$ daha küçüktür: bu sınırın $\sqrt{2}$'ye bölümüdür.
:::

::: solution exr:kkc-rounds-ten
Sınırlar $10, 5, 2, 1, 0$'dır, dolayısıyla $r = 4$'tür ve gerçekten $2^3 \le 10 < 2^4$'tür. Sınır $(2^{-10} + 2^{-5} + 2^{-2} + 2^{-1})/4 \approx 0.1956$'dır. $\rho = 0.1$ için $p' = 1 - 0.9^4 = 0.3439$ ve $r \rho = 0.4$'tür.
:::

::: solution exr:kkc-cover-cost
$\mathcal{G}$ bir örtü olsun. @thm:kkc-q-le-pc teoreminin ispatındaki gibi birleşim sınırı $\mu_p(\mathcal{F}) \le \sum_{T \in \mathcal{G}} p^{|T|}$ verir. Örtüler üzerinden en küçük bedeli alın. $\mathcal{F}$, $p$-küçükse $c(p) \le 1/2$, dolayısıyla $\mu_p(\mathcal{F}) \le 1/2$'dir; teorem budur. $A$'yı içeren kümeler için, $\mathcal{F}$ aşikâr olmadığından $A$ boş değildir ve $\mu_p(\mathcal{F}) = p^{|A|}$'dır. Bir örtünün, bedeli $p^{|T|} \ge p^{|A|}$ olan bir $T \subseteq A$ üyesi vardır ve $\{A\}$ örtüsünün bedeli $p^{|A|}$'dır. Demek ki $c(p) = p^{|A|} = \mu_p(\mathcal{F})$'dir.
:::

::: solution exr:kkc-rows-m
Minimal elemanlar, her birinde $m$ nokta olan $n^m$ transversaldir, dolayısıyla $\ell(\mathcal{F}) = m$'dir. Birinci satır, bedeli $n p$ olan bir örtüdür, dolayısıyla $q \ge 1/(2n)$'dir. Düzgün dağılımlı rastgele transversal, @prop:kkc-log-gap önermesinin ispatındaki gibi, $p = 1/n$'de her örtü için en az $1$ bedel verir, dolayısıyla $q < 1/n$'dir.

Satırlar ayrıktır, dolayısıyla $\mu_p(\mathcal{F}) = \big( 1 - (1 - p)^n \big)^m$'dir ve $p = p_c$, $a = 1 - 2^{-1/m} \le (\ln 2)/m$ olmak üzere $(1 - p)^n = a$ denklemini çözer. $\ln(1 - p) \ge -p/(1 - p)$'den $a \ge e^{-n p_c/(1 - p_c)}$ elde ederiz. Dolayısıyla $n p_c / (1 - p_c) \ge \ln(1/a) \ge L$ ve $p_c \ge L/(n + L)$ olur.

$m = n^3$ için $\ell = n^3$ ve $L = 3 \ln n - \ln \ln 2$'dir. O zaman $p_c / q > n L/(n + L)$'dir; bu, büyük $n$ için yaklaşık $3 \ln n = \ln \ell$'dir. Demek ki oran, Park-Pham teoreminin izin verdiği gibi, $\ln \ell$ gibi büyür.
:::

::: solution exr:kkc-erdos-rado-most
$\mathcal{A}$ ailesinin her $S$ kümesine, farklı kümelere farklı yeni noktalar olmak üzere, $w - |S|$ yeni nokta ekleyin. Yeni $S^+$ kümeleri birbirinden farklıdır ve büyüklükleri $w$'dir, dolayısıyla @thm:kkc-erdos-rado gereğince bunlardan bazı $S_1^+, \dots, S_r^+$ kümeleri, bir $K$ çekirdeği olan bir ayçiçeği oluşturur. $S_i^+$'nın yeni noktaları başka hiçbir kümede değildir, dolayısıyla $S_i^+ \cap S_j^+ = S_i \cap S_j$'dir. Demek ki $S_1, \dots, S_r$, bütün ikili kesişimleri $K$'ye eşit olan farklı kümelerdir.
:::

::: solution exr:kkc-sunflower-graph
En büyük bir $M$ eşlemesi alın. $r$ ayrıtı varsa iş biter. Öteki durumda en çok $r - 1$ ayrıtı, dolayısıyla en çok $2(r - 1)$ köşesi vardır ve çizgenin her ayrıtı bu köşelerden en az birini içerir, çünkü öteki durumda $M$ en büyük olmazdı. Demek ki bir köşe $2(r - 1)^2 / (2(r - 1)) = r - 1$'den çok, yani en az $r$ ayrıtın ucudur. $K_{r-1, r-1}$'de her köşenin derecesi $r - 1$'dir ve her eşlemenin, bir parçanın her köşesinde bir tane olmak üzere, en çok $r - 1$ ayrıtı vardır.
:::

::: solution exr:kkc-fixed-set
$Y = \sum_{T \subseteq X_p} g(T)$ olsun. $X_p \in \mathcal{F}$ ise $Y \ge 1$'dir. Markov eşitsizliği, @prop:kkc-fractional önermesinin ispatındaki gibi, $\mu_p(\mathcal{F}) \le \mathbb{E}[Y] = c$ verir. $\mathcal{F}$ zayıf $p$-küçükse $\mu_p(\mathcal{F}) \le 1/2$'dir, dolayısıyla $p \le p_c$ ve $q_f \le p_c$ olur. Bir örtü, bedeli aynı olan bir zayıf örtü verir, dolayısıyla $q \le q_f$'dir.

$A$'yı içeren kümeler için bir zayıf örtüde $\sum_{T \subseteq A} g(T) \ge 1$'dir. Bedeli en az $\sum_{T \subseteq A} g(T) \, p^{|T|} \ge p^a$'dır ve $A$'da $1$, öteki yerlerde $0$ olan $g$'nin bedeli $p^a$'dır. Demek ki bir örtünün ve bir zayıf örtünün en küçük bedellerinin ikisi de $p^a$'dır ve $\mu_p = p^a$'dır. Dolayısıyla $q = q_f = p_c = 2^{-1/a}$ olur.
:::

::: solution exr:kkc-lean-upset
```lean
import Mathlib.Order.UpperLower.Basic
import Mathlib.Data.Fintype.Basic

/-- The family of the subsets of `Fin 3` that contain `{0, 1}` or `2`. -/
def kkcFamily : Set (Finset (Fin 3)) := {S | ({0, 1} : Finset (Fin 3)) ⊆ S ∨ (2 : Fin 3) ∈ S}

theorem kkcFamily_upper : IsUpperSet kkcFamily := by
  intro S T hST hS
  have h : S ⊆ T := hST
  rcases hS with h1 | h2
  · exact Or.inl (h1.trans h)
  · exact Or.inr (h h2)

theorem kkcFamily_compl_lower : IsLowerSet kkcFamilyᶜ := kkcFamily_upper.compl

/-- The same for the family generated by any finite family `G` of finite sets. -/
theorem upperClosure_isUpper {α : Type*} (G : Finset (Finset α)) :
    IsUpperSet {S : Finset α | ∃ A ∈ G, A ⊆ S} := by
  rintro S T hST ⟨A, hA, hAS⟩
  exact ⟨A, hA, hAS.trans (hST)⟩

example {α : Type*} (G : Finset (Finset α)) :
    IsLowerSet {S : Finset α | ∃ A ∈ G, A ⊆ S}ᶜ := (upperClosure_isUpper G).compl
```

Kod, Lean 4.36.0 ve Mathlib ile kontrol edildi. `Finset` üzerinde `S ≤ T` sıralaması `S ⊆ T` bağıntısıdır, dolayısıyla `IsUpperSet`'in `hST` varsayımı bir kapsamadır.
:::

::: solution exr:kkc-compute-ratio
`examples/D4/thresholds/` içindeki `TestQBelowPc` testi bunu, $(5, 6)$ tohumlu PCG üreteciyle ve en az $4$, en çok $8$ noktayla yapar. Testin $50$ ailesi üzerinde en büyük $p_c / (q \ln \ell)$ oranı $1.72$'dir; bu, $46.2$'nin $26$'da birinden küçüktür. Başka tohumlar başka sayılar verir. $\{1, 2\}$'yi içeren kümelerin ailesi, @sec:kkc-expectation kısmındaki tabloya göre $1/\ln 2 \approx 1.44$ verir.
:::

::: hint exr:kkc-fragment-uniform
@lem:kkc-fragment lemmasının ispatını izleyin. Şimdi, $A$, $|W| = w$ olan $(W, T)$ ikililerinin kümesi olmak üzere, $\mathbb{E}[M_t] = |A| / \binom{N}{w}$'dir. $(W, T) \mapsto (W \cup T, T)$ dönüşümü hâlâ birebirdir ve görüntüsü, $|Z| = w + t$ ve $T \subseteq S^*(Z)$ olan $(Z, T)$ ikililerinin arasındadır. Böyle en çok $\binom{N}{w + t} \binom{m}{t}$ ikili vardır.
:::

::: hint exr:kkc-thirds
$r = \lfloor \log_3 \ell \rfloor + 1$ olsun; böylece $3^{r-1} \le \ell < 3^r$, $\ell_{r-1} \ge 1$ ve $\ell_r = 0$ olur. $i$ turundaki büyük bir parçanın büyüklüğü, $m = \ell_{i-1}$ ile, $t > \lfloor m/3 \rfloor$'tür, dolayısıyla $t \ge (m + 1)/3$'tür. $(1 - \rho) p/\rho \le 1/64$ olduğundan
$$ \sum_{t \ge (m + 1)/3} \binom{m}{t} 64^{-t} \le 64^{-(m + 1)/3} \, 2^m = \frac{2^{-m}}{4} . $$
İspatın geri kalanı, $p' \le r \rho = 64 r p$ ile değişmez. Büyük $\ell$ için ilk sınır $q$'nun yaklaşık $16 \log_2 \ell \approx 23.1 \ln \ell$ katı, yenisi yaklaşık $64 \log_3 \ell \approx 58.3 \ln \ell$ katıdır, dolayısıyla yarıya bölme daha iyidir.
:::

::: hint exr:kkc-hamilton-path
Her birinde $\ell = n - 1$ ayrıt olan $n!/2$ Hamilton yolu vardır. $T$, $s \ge 1$ ayrıtlı ve $c$ yollu bir doğrusal orman olsun. Her yolu bir birime büzün; geriye $n - s$ birim kalır. Birimleri sıralayın ve her yol için bir yön seçin. Bu, köşelerin $2^c (n - s)!$ sırasını verir ve her Hamilton yolu bunların $2$'sinden gelir. Demek ki
$$ \mathbb{P}(T \subseteq P) = \frac{2^{c-1} (n - s)!}{n!/2} = \frac{2^c}{n^{\underline{s}}} \le \Big( \frac{2e}{n} \Big)^s , $$
olur; burada $c \le s$ ve $m = n$ ile @lem:kkc-falling kullanılır. Sonra @cor:kkc-fknp sonucunu kullanın.
:::

::: hint exr:kkc-partite-matching
Bir mükemmel eşlemenin $\ell = n$ ayrıtı vardır. Eşleme, $V_1$'den $V_2, \dots, V_k$'ye giden $k - 1$ birebir örten fonksiyonla verilir, dolayısıyla $(n!)^{k-1}$ tane vardır. $T$, $s$ ayrıtlı bir eşlemeyse onu içeren mükemmel eşlemelerin sayısı $((n - s)!)^{k-1}$'dir. Demek ki düzgün dağılımlı rastgele $M$ mükemmel eşlemesi için, @lem:kkc-falling gereğince $\mathbb{P}(T \subseteq M) = (n^{\underline{s}})^{-(k-1)} \le (e/n)^{(k-1)s}$ olur. Sonra $\tau = (e/n)^{k-1}$ ile @cor:kkc-fknp sonucunu kullanın.
:::

::: hint exr:kkc-epsilon
$p_0 > q(\mathcal{F})$ sabitleyin ve $16 r p_0 < \varepsilon^2$ olmak üzere $\rho = 16 p_0 / \varepsilon^2$ olsun. O zaman $(1 - \rho) p_0/\rho \le \varepsilon^2/16$ olur ve $i$ turunun bedelinin beklenen değeri en çok şudur:
$$ \Big( \frac{\varepsilon^2}{16} \Big)^{(m + 1)/2} 2^m = \frac{\varepsilon}{4} \Big( \frac{\varepsilon}{2} \Big)^m , \qquad m = \ell_{i-1} . $$
Birbirinden farklı $m \ge 1$'ler üzerinden toplam, $(\varepsilon/4)(\varepsilon/2)/(1 - \varepsilon/2) \le \varepsilon/4$'ten küçüktür. Demek ki $\mathbb{P}(W \notin \mathcal{F}) < \varepsilon/2$ ve $p' \le 16 r p_0/\varepsilon^2$ ile $\mu_{p'}(\mathcal{F}) > 1 - \varepsilon/2$ olur. $p_0$'ı azaltarak $q(\mathcal{F})$'ye götürün ve $\mu_p(\mathcal{F})$'nin $p$'ye göre sürekli ve artan olduğunu kullanın. $p = 1$ ise $\mu_1(\mathcal{F}) = 1$'dir.
:::

::: hint exr:kkc-duality
Bir zayıf örtünün $p$'deki en küçük bedeli şu doğrusal programın değeridir: $S \in \mathcal{H}$ için $\sum_{T \subseteq S} g(T) \ge 1$ ve $g \ge 0$ kısıtları altında $\sum_T g(T) \, p^{|T|}$'yi minimize edin. Duali şudur: her $T$ için $\sum_{S \supseteq T} \lambda_S \le p^{|T|}$ ve $\lambda \ge 0$ kısıtları altında $\sum_{S \in \mathcal{H}} \lambda_S$'yi maksimize edin. İkisi de uygulanabilirdir, dolayısıyla değerleri aynıdır ve bu değer $1/2$'den büyüktür. $\nu = \lambda / \sum_S \lambda_S$ olsun. O zaman $|T| \ge 1$ için $\nu(\{ S : T \subseteq S \}) < 2 p^{|T|} \le (2p)^{|T|}$ olur; $T = \emptyset$ durumu açıktır. Demek ki $\nu$, $(2p)$-yayılmıştır.

Yukarı küme hiçbir $p > q_f(\mathcal{F})$ için zayıf $p$-küçük değildir, dolayısıyla böyle her $p$ için $\tau^* \le 2p$'dir ve $\tau^* \le 2 q_f(\mathcal{F})$ olur. @prop:kkc-spread-bound, ortaya çıkan her $\tau$ için $q_f(\mathcal{F}) \le \tau$ verir, dolayısıyla $q_f(\mathcal{F}) \le \tau^*$'dır [@frankston2021].
:::
