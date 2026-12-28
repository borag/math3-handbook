---
title: Çözümler
source: content/N3-real-analysis/09-baire/solutions.md
source_hash: "52d6ca82"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:baire-meagre
1. Evet. $m + 1/n$ sayıları yalnızca tam sayılarda birikir ve $m + 1 = m + 1/1$ olduğundan tam sayılar kümenin içindedir. Yani küme kapalıdır. Küme sayılabilirdir, bu yüzden hiçbir aralık içermez ve içi boştur.
2. $x$ ekseni kapalıdır ve hiçbir disk içermez, bu yüzden $\mathbb{R}^2$ içinde hiçbir yerde yoğun olmayan bir kümedir. Hiçbir yerde yoğun olmayan bir küme birinci kategoridendir, dolayısıyla $x$ ekseni birinci kategoridendir de.
3. $(0, 1)$ aralığı, $n \ge 3$ için $[\tfrac1n, 1 - \tfrac1n]$ kapalı aralıklarının birleşimidir. $[0, 1]$ ise $n \ge 1$ için $(-\tfrac1n, 1 + \tfrac1n)$ açık aralıklarının kesişimidir.
:::

::: answer chk:baire-theorem
1. İspat Cantor kesişim teoremini kullanır ve bu teorem kapalı kümeler gerektirir. Yarıçapları $0$'a yakınsayan iç içe açık yuvarların kesişimi boş olabilir; $(0, \tfrac1n)$ aralıkları bunu gösterir. $U_n$ içindeki $B(c_n, 2r_n)$ açık yuvarı, $B_n$ kapalı yuvarının da $U_n$ içinde kalmasını sağlar.
2. $[0, 1]$ uzayında, $n \ge 2$ için $[\tfrac1n, 1]$ kümesinin içi $(\tfrac1n, 1]$'dir. $F_0 = \{0\}$ ve $F_1 = \{1\}$ kümelerinin içi boştur. Yani $F_n$'nin içi ancak ve ancak $n \ge 2$ ise boş değildir.
3. Evet. Tam sayılardan oluşan bir Cauchy dizisi bir terimden itibaren sabittir, bu yüzden uzay tamdır. Ayrıca her nokta yalıtılmıştır, bu yüzden tek yoğun küme $\mathbb{N}$'nin kendisidir ve yoğun kümelerin her kesişimi $\mathbb{N}$'dir.
:::

::: answer chk:baire-first-uses
1. Küme, $\mathbb{R}$'nin kapalı bir alt kümesi olarak tamdır. Ama her $1/n$ noktası yalıtılmıştır, çünkü bu noktanın çevresindeki $\tfrac{1}{n(n+1)}$ yarıçaplı yuvar kümenin başka hiçbir noktasını içermez. Yalnızca $0$ yalıtılmış değildir. Küme sayılabilir olduğundan bu, @prop:baire-perfect-uncountable ile uyumludur.
2. $0$ çevresindeki her yuvar, fonksiyonun $0$ ve $1$ değerlerini aldığı noktalar içerir ve bu değerlerin farkı $1$'dir. $x \ne 0$ noktasında fonksiyon $|x|$ yarıçaplı yuvar üzerinde sabittir. Yani $G_1 = G_2 = \mathbb{R} \setminus \{0\}$ olur ve fonksiyon her $x \ne 0$ noktasında sürekli, $0$ noktasında süreksizdir.
3. Evet. $\mathbb{Z}$ kümesi kapalıdır, bu yüzden @ex:baire-g-delta örneğinin 2. maddesi gereğince bir $G_\delta$ kümesidir: $\mathbb{Z} = \bigcap_n \{ x : d(x, \mathbb{Z}) < \tfrac1n \}$.
:::

::: answer chk:baire-nowhere
1. Açılım $\tfrac58 = 0.1010000\ldots_2$'dir ve ilk dört basamak $1, 0, 1, 0$'dır. Eğimler $0$ basamaklarının sayısı eksi $1$ basamaklarının sayısıdır, yani $D_1 = -1$, $D_2 = 0$, $D_3 = -1$ ve $D_4 = 0$ olur.
2. Koşul $\tfrac{b}{4} > 1 + \tfrac{3\pi}{2} \approx 5.712$, yani $b > 22.85$ koşuludur. Böylece $b \ge 23$ olan tek tam sayılar bu koşulu sağlar.
3. Evet. Ters üçgen eşitsizliği her $x$ için $\big| |t - \tfrac12| - |x - \tfrac12| \big| \le |t - x|$ verir. $\sqrt{x}$ için $1$ noktasını alın: $|\sqrt{t} - 1| = |t - 1|/(\sqrt{t} + 1) \le |t - 1|$. Böylece $\sqrt{x}$, $E_1$ içindedir ve $E_1 \subseteq E_n$ olduğundan her $E_n$ içindedir. $E_n$ içindeki bir fonksiyonun bir noktada yine de sonsuz eğimi olabilir; burada bu nokta $0$'dır.
:::

::: answer chk:baire-class-one
1. $f_n(x) = \max(0, 1 - n|x|)$ olsun. Her $n$ için $f_n(0) = 1$'dir ve $x \ne 0$ için $n > 1/|x|$ olduğu andan itibaren $f_n(x) = 0$ olur.
2. $\{ x : |f_m(x) - f_k(x)| \le \delta \}$ kümesi, sürekli $f_m - f_k$ fonksiyonu altında $[-\delta, \delta]$ kapalı kümesinin ters görüntüsüdür, bu yüzden kapalıdır. $F_N$ kümesi, bütün $m, k \ge N$ için bu kümelerin kesişimidir ve kapalı kümelerin kesişimi kapalıdır.
3. Hayır. Fonksiyon $[0, 1]$ üzerinde $0$ ve $1$ değerlerini alır ama $\tfrac12$ değerini almaz. @prop:darboux gereğince bir aralık üzerindeki bir türev, aldığı iki değer arasındaki bütün değerleri alır. $\mathbb{Z}$ kapalı olduğundan $\mathbf{1}_{\mathbb{Z}}$ fonksiyonunun birinci Baire sınıfından olduğuna dikkat edin (@ex:baire-class-one). Bu yüzden @cor:baire-derivative bu soruyu yanıtlamaz.
:::

::: answer chk:baire-uniform-boundedness
1. Hayır. $x = 0$ noktasında bütün değerler $0$'dır ama $x \ne 0$ noktasında $n x$ değerleri sınırsızdır. $\lVert T_n \rVert = n$ normları sınırsızdır ve @thm:baire-uniform-boundedness teoreminin 2. maddesi gereğince kötü noktalar rezidüel bir küme oluşturur. Burada bu küme $\mathbb{R} \setminus \{0\}$ kümesidir.
2. Bu noktanın $x_0$'a uzaklığı $\lVert s u \rVert = s \lVert u \rVert \le s < r$'dir.
3. Burada $D_1(t) = 1 + 2 \cos t$ olur ve bu ifade ancak ve ancak $|t| \le \tfrac{2\pi}{3}$ ise en az $0$'dır. Çift olduğundan şu geçerlidir:
$$ \int_{-\pi}^{\pi} |D_1| = 2 \Big( \int_0^{2\pi/3} (1 + 2 \cos t) \, dt - \int_{2\pi/3}^{\pi} (1 + 2 \cos t) \, dt \Big) = 2 \Big( \tfrac{2\pi}{3} + \sqrt3 - \tfrac{\pi}{3} + \sqrt3 \Big) = \tfrac{2\pi}{3} + 4\sqrt3 . $$
Yani $L_1 = \tfrac13 + \tfrac{2\sqrt3}{\pi} \approx 1.436$ olur. Bu değer, @eq:baire-lebesgue-constants içindeki $\tfrac{4}{\pi^2} \log 2 \approx 0.281$ sınırının üzerindedir.
:::

## Alıştırmalar

::: solution exr:baire-nowhere-dense-sets
1. Hiçbir yerde yoğun olmayan bir kümedir. Tek yığılma noktası olan $0$ kümenin içinde olduğundan küme kapalıdır; küme sayılabilir olduğundan da hiçbir aralık içermez.
2. Hiçbir yerde yoğun olmayan bir küme değildir. Kapanışı $[0, 1]$'dir ve bunun içi olan $(0, 1)$ boş değildir.
3. Hiçbir yerde yoğun olmayan bir kümedir. @prop:baire-nowhere-dense-balls önermesinin 1. maddesini kullanırız. $U$ boş olmayan bir açık küme olsun ve $U$ içinde bir $[k/10^n, (k + 1)/10^n]$ aralığı seçin. $k/10^n + 5/10^{n+1}$ ile $k/10^n + 6/10^{n+1}$ arasındaki açık $V$ aralığının her sayısının bütün ondalık açılımlarında $n + 1$'inci basamak $5$'tir. Böylece $V \subseteq U$ kümeyle kesişmez.
4. Hiçbir yerde yoğun olmayan bir kümedir. Grafik, $(x, y) \mapsto y - f(x)$ sürekli fonksiyonunun sıfır kümesi olarak kapalıdır. Grafiğin bir $(x, f(x))$ noktası çevresindeki her disk, $y \ne f(x)$ olan ve dolayısıyla grafik üzerinde olmayan $(x, y)$ noktaları içerir. Yani grafik hiçbir disk içermez.
5. $\mathbb{R}^2$ içinde çember kapalıdır ve hiçbir disk içermez, bu yüzden hiçbir yerde yoğun olmayan bir kümedir. Kendi içinde ise çember bütün uzaydır ve içi bütün çemberdir, bu yüzden hiçbir yerde yoğun olmayan bir küme değildir.
:::

::: solution exr:baire-meagre-sets
1. $\mathbb{Q}$ kümesi, hiçbir yerde yoğun olmayan $\{q\}$ kümelerinin sayılabilir birleşimidir ve Cantor kümesi $C$ hiçbir yerde yoğun olmayan bir kümedir (@ex:baire-nowhere-dense). Yani $\mathbb{Q} \cup C$, hiçbir yerde yoğun olmayan kümelerin sayılabilir bir birleşimidir ve birinci kategoridendir. $\mathbb{Q}$'yu içerdiği için yoğundur, $C$'yi içerdiği için sayılamazdır.
2. $[0, 1]$ kümesi $\mathbb{R}$ içinde birinci kategoriden olsaydı, $(0, 1)$ alt kümesi de birinci kategoriden olurdu. Oysa bu küme $\mathbb{R}$ tam uzayının boş olmayan bir açık kümesidir; bu, @cor:baire-category sonucunun 2. maddesiyle çelişir.
3. $\mathbb{R} \times \{0\}$ kümesi bir doğrudur, bu yüzden $\mathbb{R}^2$ içinde hiçbir yerde yoğun olmayan bir kümedir (@ex:baire-nowhere-dense) ve birinci kategoridendir. $\mathbb{Q} \times \mathbb{R}$ kümesi, sayılabilir çoklukta $\{q\} \times \mathbb{R}$ düşey doğrusunun birleşimidir, bu yüzden yoğun olduğu hâlde $\mathbb{R}^2$ içinde birinci kategoridendir.
:::

::: solution exr:baire-g-delta-forms
1. Aralık kapalıdır, bu yüzden kendisi kapalı kümelerin bir birleşimidir ve $[0, 1] = \bigcap_n (-\tfrac1n, 1 + \tfrac1n)$ olur.
2. Aralık açıktır, bu yüzden kendisi açık kümelerin bir kesişimidir ve $(0, 1) = \bigcup_{n \ge 3} [\tfrac1n, 1 - \tfrac1n]$ olur.
3. $A = \{ 1/n : n \ge 1 \}$ olsun. $A$, $\{1/n\}$ kapalı kümelerinin birleşimidir. $A$ kapalı değildir ama $A \cup \{0\}$ kapalıdır. Bu yüzden $U_k = \{ x : d(x, A \cup \{0\}) < \tfrac1k \} \setminus \{0\}$ açık kümelerinin kesişimi $(A \cup \{0\}) \setminus \{0\} = A$ olur.
4. De Morgan kuralları gereğince $\mathbb{R} \setminus A = \bigcap_n (\mathbb{R} \setminus \{1/n\})$ açık kümelerin bir kesişimidir ve $\mathbb{R} \setminus A = \bigcup_k (\mathbb{R} \setminus U_k)$ kapalı kümelerin bir birleşimidir. Yani dört kümenin hepsi hem $G_\delta$ hem de $F_\sigma$ kümesidir.
:::

::: solution exr:baire-continuity-points-examples
1. $0$ noktasında $|f(x)| \le |x|$ olur, bu yüzden $f$ orada süreklidir. $a \ne 0$ ise $a$ çevresindeki her yuvar, $f$'nin $a$'ya yakın olduğu rasyonel sayılar ve $f$'nin $0$ olduğu irrasyonel sayılar içerir. Yani $f$, $a$ noktasında sürekli değildir. Küme $\{0\} = \bigcap_n (-\tfrac1n, \tfrac1n)$ kümesidir.
2. $x \ne 0$ noktasında fonksiyon, $x$ yakınında sürekli fonksiyonların bileşkesidir, bu yüzden süreklidir. $0$ çevresindeki her yuvar, $\sin(1/x)$'in $1$ ve $-1$ olduğu noktalar içerir, bu yüzden fonksiyon $0$'da sürekli değildir. Küme, $\mathbb{R} \setminus \{0\}$ açık kümesidir; bu, tek bir açık kümeyle yazılmış bir $G_\delta$ kümesidir.
3. Fonksiyon, $0$ ve $1$ dışındaki her noktada yerel olarak sabittir ve bu iki noktada sıçrar. Küme, $\mathbb{R} \setminus \{0, 1\}$ açık kümesidir.
:::

::: solution exr:baire-closed-sets
1. Kapalı bir $A$ kümesi için $\overline{A} = A$ olur, bu yüzden $\operatorname{int} \overline{A} = \operatorname{int} A$ olur.
2. $A = \overline{U} \setminus U$ kümesi, $\overline{U}$ ile kapalı $X \setminus U$ kümesinin kesişimi olarak kapalıdır. $V$, $A$ içinde bir açık küme olsun. $V$'nin bir $x$ noktası olsaydı, $x \in \overline{U}$ olurdu ve $x$'i içeren açık $V$ kümesi $U$ ile kesişirdi. Ama $V \subseteq A$ kümesi $U$ ile kesişmez. Yani $V = \varnothing$ olur ve 1. madde gereğince $A$ hiçbir yerde yoğun olmayan bir kümedir.
3. $\overline{A}$'nın kapanışı $\overline{A}$'dır, bu yüzden iki koşul da $\operatorname{int} \overline{A} = \varnothing$ demektir. $\mathbb{Q}$ kümesinin $\mathbb{R}$ içinde içi boştur, ama $\mathbb{Q}$ hiçbir yerde yoğun olmayan bir küme değildir (@ex:baire-nowhere-dense).
:::

::: solution exr:baire-real-line
$A_1, A_2, \dots$, $\mathbb{R}$'nin hiçbir yerde yoğun olmayan kümeleri olsun ve $I_0 = [0, 1]$ alalım. Uzunluğu pozitif olan $I_{n-1}$ kapalı aralığının seçildiğini varsayalım. Bu aralığın içi boş olmayan bir açık kümedir, bu yüzden @prop:baire-nowhere-dense-balls önermesinin 1. maddesi gereğince $A_n$ ile kesişmeyen boş olmayan bir açık küme içerir ve bu açık küme $c < d$ olan bir $(c, d)$ açık aralığı içerir. $I_n = [c + \tfrac{d - c}{3}, d - \tfrac{d - c}{3}]$ olsun. O zaman $I_n \subseteq I_{n-1}$, $I_n \cap A_n = \varnothing$ olur ve $I_n$'nin uzunluğu pozitiftir.

@prop:reals-nested-intervals gereğince $I_n$ aralıklarının ortak bir $x$ noktası vardır. Her $n$ için $x \in I_n$ olduğundan $x \notin A_n$ olur. Yani $x$ hiçbir $A_n$ içinde değildir ve $A_n$ kümeleri $\mathbb{R}$'yi örtmez.
:::

::: solution exr:baire-irrationals
1. İrrasyonel sayılar kümesi, sayılabilir çoklukta $q \in \mathbb{Q}$ üzerinden alınan $\mathbb{R} \setminus \{q\}$ açık kümelerinin kesişimidir, bu yüzden bir $G_\delta$ kümesidir. Bu kümenin $F_1, F_2, \dots$ kapalı kümelerinin birleşimi olduğunu varsayalım. Her $F_n$ hiçbir rasyonel sayı içermez, bu yüzden hiçbir aralık içermez ve @exr:baire-closed-sets alıştırmasının 1. maddesi gereğince hiçbir yerde yoğun olmayan bir kümedir. O zaman $\mathbb{R} = \bigcup_{q \in \mathbb{Q}} \{q\} \cup \bigcup_n F_n$ kendi içinde birinci kategoriden olur; bu, @cor:baire-category sonucunun 2. maddesiyle çelişir.
2. $x \sqrt2$ sayısı ancak ve ancak bir $q \in \mathbb{Q}$ için $x = q/\sqrt2$ ise rasyoneldir. Yani küme, $q \in \mathbb{Q}$ üzerinden alınan $\mathbb{R} \setminus \{ q/\sqrt2 \}$ açık kümelerinin kesişimidir. Bunların her biri yoğundur, bu yüzden @thm:baire-category gereğince kesişim yoğun bir $G_\delta$ kümesidir.
3. $D = \{ d_1, d_2, \dots \}$, $X$'in sayılabilir yoğun bir kümesi olsun ve her $U_n$ açık olmak üzere $D = \bigcap_n U_n$ olduğunu varsayalım. Her $U_n$ yoğun $D$ kümesini içerir, bu yüzden yoğundur. $V_k = X \setminus \{d_k\}$ kümeleri açıktır ve $X$'in hiçbir noktası yalıtılmış olmadığı için yoğundur. Bütün $U_n$ ve bütün $V_k$ kümelerinden oluşan sayılabilir ailenin kesişimi $D \setminus D = \varnothing$ olur. $X$ boş olmayan ve tam olduğundan bu, @thm:baire-category ile çelişir.
:::

::: solution exr:baire-dense-g-delta
1. Her $U_n$ açık olmak üzere $G = \bigcap_n U_n$ olsun. Her $U_n$, $G$'yi içerir, bu yüzden yoğundur. $G = \{ g_1, g_2, \dots \}$ sayılabilir olsun ($G$ sonluysa liste sonludur). $X \setminus \{g_k\}$ kümeleri açıktır ve hiçbir nokta yalıtılmış olmadığı için yoğundur. Bütün $U_n$ ve bütün $X \setminus \{g_k\}$ kümelerinin kesişimi $G \setminus G = \varnothing$ olur. Bu, @thm:baire-category ile çelişir. Yani $G$ sayılamazdır.
2. Bütün $U_n$ ve $V_n$ kümeleri açık olmak üzere $G = \bigcap_n U_n$ ve $H = \bigcap_n V_n$ olsun. 1. maddedeki gibi bu kümeler yoğundur. $G \cap H$ kümesi, bütün $U_n$ ve $V_n$ kümelerinden oluşan sayılabilir ailenin kesişimidir. Yani bir $G_\delta$ kümesidir ve @thm:baire-category gereğince yoğundur.
3. $\mathbb{R}$ tamdır ve yalıtılmış noktası yoktur, bu yüzden 1. madde gereğince $\mathbb{R}$'nin yoğun bir $G_\delta$ kümesi sayılamazdır. $J$ açık bir aralık ve $G = \bigcap_n U_n$, $\mathbb{R}$'nin yoğun bir $G_\delta$ kümesi olsun. $[c, d] \subseteq J$ olacak biçimde $c < d$ seçin. $[c, d]$ uzayı tamdır ve yalıtılmış noktası yoktur. $G \cap (c, d)$ kümesi, $[c, d]$ içinde açık olan $U_n \cap (c, d)$ kümelerinin kesişimidir. Bu küme $[c, d]$ içinde yoğundur: $[c, d]$'nin boş olmayan bir açık kümesi, $(c, d)$ içinde bir açık aralık içerir ve bu aralık $G$ ile kesişir. 1. madde gereğince $G \cap (c, d)$ kümesi sayılamazdır, $G \cap J$ de öyledir.
:::

::: solution exr:baire-quotients-compute
1. $b = 3$ için program $Q_4 \approx 18.95$ ve $Q_{40} \approx 141\,631$ verir ve $k = 4, \dots, 40$ üzerinden $\log_2 Q_k$ değerlerinin eğimi yaklaşık $0.364$'tür; bu, $1 - \log 2/\log 3 \approx 0.369$ değerine yakındır. $b = 13$ için program $Q_4 \approx 33$ ve $Q_{40} \approx 2.78 \cdot 10^9$ verir ve eğim yaklaşık $0.726$'dır; bu, $1 - \log 2/\log 13 \approx 0.730$ değerine yakındır. $b$ ne kadar büyükse fark bölümleri o kadar hızlı büyür. Burada $ab = 6.5$ olduğundan @prop:baire-weierstrass-function önermesi $b = 13$ için geçerlidir.
2. $0$ noktasında program her $k$ için, $h = 9/2^{k+4}$ adımından gelen $Q_k = k + \tfrac{10}{9}$ değerini verir. $0$'ın bütün ikili basamakları $0$'dır, bu yüzden $D_n = n$ olur. Gerçekten de $h = 2^{-n}$ ve $j < n$ için $s(2^j h) = 2^{j-n}$, $j \ge n$ için $s(2^j h) = 0$ olur, bu yüzden $T(h)/h = n$ olur. Fark bölümleri $k$ gibi büyür ve limitleri yoktur. $\tfrac{3}{10}$'a yakın ikili noktada değerler, basamakların $4$ periyoduyla $1.6, 1.6, 2.52, 1.92$ diye tekrarlanır. $D_n$ eğimleri gibi sınırlı kalırlar ve yakınsamazlar, bu yüzden $T$'nin orada türevi yoktur.
3. Kesin fark bölümleri $|(\tfrac12 + h)^2 - \tfrac14|/|h| = |1 + h|$ olur ve en büyük değer $h = 2^{-k}$ için $1 + 2^{-k}$'dir. Program bununla $k \le 25$ için uyuşur, $k = 26$ ve $k = 27$ için ondan ayrılır ve $k \ge 28$ için tam $1$ verir. Bir kayan noktalı sayının $53$ ikili basamağı vardır, bu yüzden $\tfrac14$ yakınındaki $f(x + h)$ değeri $2^{-55}$'e kadar bir yuvarlama hatası taşır. $|h| \ge 2^{-k-1}$ ile bölmek bu hatayı $2^{k-54}$'e kadar çıkarır ve bu değer $k = 27$ civarında $2^{-k}$'yi geçer. @alg:baire-difference-quotients algoritmasındaki $E_k$ hata sınırları bunu gösterir.
:::

::: solution exr:baire-lean
İlk ifade `dense_iInter_of_isOpen_nat` teoremidir. Tam bir metrik uzay, Mathlib'deki bir örnek sayesinde bir Baire uzayıdır, bu yüzden ifade yalnızca `CompleteSpace X` gerektirir. İkinci ve üçüncü ifadeler `IsGδ.setOfPred_irrational` ve `IsGδ.setOfPred_continuousAt` teoremleridir. Dördüncüsü, `E →L[ℝ] F` sürekli doğrusal dönüşümleri için `banach_steinhaus` teoremidir.

```lean
example {X : Type*} [MetricSpace X] [CompleteSpace X] {U : ℕ → Set X}
    (ho : ∀ n, IsOpen (U n)) (hd : ∀ n, Dense (U n)) : Dense (⋂ n, U n) :=
  dense_iInter_of_isOpen_nat ho hd

example : IsGδ {x : ℝ | Irrational x} :=
  IsGδ.setOfPred_irrational

example (f : ℝ → ℝ) : IsGδ {x | ContinuousAt f x} :=
  IsGδ.setOfPred_continuousAt f

example {E F ι : Type*} [NormedAddCommGroup E] [NormedSpace ℝ E] [CompleteSpace E]
    [NormedAddCommGroup F] [NormedSpace ℝ F] (T : ι → E →L[ℝ] F)
    (h : ∀ x, ∃ C, ∀ i, ‖T i x‖ ≤ C) : ∃ C', ∀ i, ‖T i‖ ≤ C' :=
  banach_steinhaus h
```
:::

::: solution exr:baire-hamel
1. $V_n$ uzayı sonlu boyutludur, bu yüzden @cor:nsp-finite-dim gereğince kapalıdır. Bir $Y$ alt uzayı bir $B(x, r)$ yuvarını içersin. $v \ne 0$ için $x + \tfrac{r}{2} v/\lVert v \rVert$ noktası yuvarın içindedir, bu yüzden $Y$ içindedir. $x \in Y$ vektörünü çıkarın ve $2\lVert v \rVert/r$ ile çarpın: o zaman $v \in Y$ olur. Yani $Y = V$ olur. Tabandaki açılım tek olduğundan $e_{n+1}$ vektörü $V_n$ içinde değildir. Yani $V_n \ne V$ olur ve $V_n$'nin içi boştur.
2. Tabanın sonsuz olduğunu varsayalım. Her vektör $e_k$ vektörlerinin sonlu bir bileşimidir, bu yüzden $V = \bigcup_n V_n$ olur. 1. madde gereğince her $V_n$ kapalıdır ve içi boştur, bu yüzden hiçbir yerde yoğun olmayan bir kümedir (@exr:baire-closed-sets) ve $V$ kendi içinde birinci kategoridendir. Bu, @cor:baire-category sonucunun 2. maddesiyle çelişir. Yani taban sonludur ve $V$ sonlu boyutludur.
3. $1, x, x^2, \dots$ polinomları, polinomlar uzayının sayılabilir bir Hamel tabanını oluşturur ve bu uzay sonsuz boyutludur. 2. madde gereğince hiçbir norm onu bir Banach uzayı yapmaz.
:::

::: solution exr:baire-monotone
1. $[c, d]$ içindeki $s < t$ için $C[0, 1]$ üzerinde $f \mapsto f(t) - f(s)$ dönüşümü süreklidir, çünkü $|f(t) - g(t)| \le \lVert f - g \rVert_\infty$ olur. Yani $\{ f : f(s) \le f(t) \}$ kapalıdır ve $M_{c,d}$ kümesi, $[c, d]$ içindeki bütün $s < t$ için bu kümelerin kesişimidir.
2. $f \in M_{c,d}$ ve $\varepsilon > 0$ olsun. Düzgün süreklilik gereğince $[c, d]$ içinde $f(t_1) - f(t_0) < \tfrac{\varepsilon}{4}$ olacak biçimde $t_0 < t_1$ vardır. $\psi$ tek bir diş olsun: $0 < \eta < t_1 - t_0$ olmak üzere $t_0$ noktasında $\tfrac{\varepsilon}{2}$ olan, $[t_0 - \eta, t_0]$ ve $[t_0, t_0 + \eta]$ üzerinde doğrusal olan ve $(t_0 - \eta, t_0 + \eta)$ dışında $0$ olan sürekli fonksiyon. $g = f + \psi$ olsun. O zaman $\lVert g - f \rVert_\infty = \tfrac{\varepsilon}{2}$ ve $g(t_1) - g(t_0) < \tfrac{\varepsilon}{4} - \tfrac{\varepsilon}{2} < 0$ olur. Yani $g \notin M_{c,d}$ olur ve $f$ çevresindeki hiçbir yuvar $M_{c,d}$ içinde kalmaz.
3. $f$, uzunluğu pozitif bir aralık üzerinde monoton olsun. Bu aralık, rasyonel $c < d$ ile bir $[c, d]$ aralığı içerir. O zaman $f \in M_{c,d}$ ya da $-f \in M_{c,d}$ olur. $f \mapsto -f$ dönüşümü $C[0, 1]$'in bir izometrisidir, bu yüzden $-M_{c,d}$ kümeleri de kapalıdır ve içleri boştur. Böylece bu fonksiyonlar, sayılabilir çoklukta hiçbir yerde yoğun olmayan $M_{c,d}$ ve $-M_{c,d}$ kümelerinin birleşiminde yer alır ve bu birleşim birinci kategoridendir.
:::

::: solution exr:baire-c-one-meagre
1. $L_n$ kümesi, @exr:baire-monotone alıştırmasındaki gibi kapalı olan $\{ f : |f(t) - f(s)| \le n |t - s| \}$ kümelerinin kesişimidir. $f \in C[0, 1]$ ve $\varepsilon > 0$ olsun. $\lVert f - p \rVert_\infty < \tfrac{\varepsilon}{2}$ olacak biçimde bir $p$ polinomu seçin, $M = \max |p'|$ olsun ve $\varepsilon m > n + M$ olacak biçimde bir $m$ seçin. $g = p + \varepsilon s(mt)$ olsun. O zaman $\lVert g - f \rVert_\infty < \varepsilon$ olur. Testere dişinin eğiminin $\varepsilon m$ olduğu $[0, \tfrac{1}{2m}]$ aralığındaki $s < t$ için $|g(t) - g(s)| \ge (\varepsilon m - M)(t - s) > n (t - s)$ elde ederiz. Yani $g \notin L_n$ olur ve $L_n$'nin içi boştur.
2. $f \in C^1[0, 1]$ olsun. $f'$ fonksiyonu kompakt $[0, 1]$ aralığında süreklidir, bu yüzden bir $M$ için $|f'| \le M$ olur. Ortalama değer teoremi gereğince $|f(t) - f(s)| \le M |t - s|$ olur, bu yüzden her $n \ge M$ için $f \in L_n$ olur. Yani $C^1[0, 1] \subseteq \bigcup_n L_n$ olur ve bu birleşim birinci kategoridendir.
3. Evet. Polinomlar $C^1[0, 1]$ içindedir ve @thm:weierstrass-approximation gereğince yoğundur. Yani $C^1[0, 1]$, yoğun ve birinci kategoriden bir kümedir.
:::

::: solution exr:baire-smooth
1. $f^{(n)}$ fonksiyonu türevlenebilirdir, bu yüzden süreklidir ve $A_n$, $\{0\}$ kapalı kümesinin ters görüntüsüdür. Yani $A_n$ kapalıdır. Varsayım gereğince her $x$ bir $A_n$ içindedir.
2. $\mathbb{R}$ tamdır, bu yüzden @cor:baire-category sonucunun 3. maddesi gereğince bir $A_n$ kümesinin içi boş değildir ve bu iç, $c < d$ olan bir $(c, d)$ aralığı içerir. $(c, d)$ üzerinde $f^{(n)}$ fonksiyonu $0$'dır. Bir aralık üzerinde türevi $0$ olan bir fonksiyon orada sabittir. Yani $f^{(n-1)}$, $(c, d)$ üzerinde sabittir ve tümevarımla $f$, $(c, d)$ üzerinde derecesi $n$'den küçük bir polinomdur.
3. @cor:baire-category sonucunun 3. maddesi gereğince $\bigcup_n \operatorname{int} A_n$ açık kümesi $\mathbb{R}$ içinde yoğundur. Yani her açık $J$ aralığı bir $\operatorname{int} A_n$ ile kesişir ve $J \cap \operatorname{int} A_n$ açık kümesi uzunluğu pozitif bir aralık içerir. 2. madde gereğince bu aralık üzerinde $f$ bir polinomdur.
:::

::: solution exr:baire-one-sided
1. $R_n$ kümesi kapalıdır. $f_k \in R_n$ ve $f_k \to f$ düzgün yakınsasın, $x_k \in [0, 1 - \tfrac1n]$ de $f_k$ için bir nokta olsun. $(x_k)$ dizisinin bir alt dizisi bir $x \in [0, 1 - \tfrac1n]$ noktasına yakınsar. $h \in (0, \tfrac1n]$ için şu geçerlidir:
$$ |f(x + h) - f(x)| \le |f(x + h) - f(x_k + h)| + 2 \lVert f - f_k \rVert_\infty + n h + |f(x_k) - f(x)| . $$
Alt dizi boyunca birinci, ikinci ve dördüncü terimler, $f$'nin sürekliliği sayesinde $0$'a yakınsar. Yani $x$ noktasıyla birlikte $f \in R_n$ olur.

$R_n$ kümesinin içi boştur. $f \in C[0, 1]$ ve $\varepsilon > 0$ olsun. @thm:baire-nowhere-differentiable ispatındaki gibi $p$, $M$ ve $g = p + \varepsilon s(mt)$ seçin; bu kez $\varepsilon m > n + M$ ve $m \ge n$ olsun. $x \in [0, 1 - \tfrac1n]$ olsun ve $\tfrac{i+1}{2m}$, $\tfrac{1}{2m}$'nin $x$'ten büyük en küçük katı olsun. $h = \tfrac{i+1}{2m} - x$ olsun. O zaman $0 < h \le \tfrac{1}{2m} \le \tfrac1n$ olur ve $g$, $[x, x + h]$ üzerinde testere dişinin $\pm \varepsilon m$ eğimiyle doğrusaldır. Yani $|g(x + h) - g(x)| \ge (\varepsilon m - M) h > n h$ olur ve $g \notin R_n$ olur.

2. $f$'nin $x \in [0, 1)$ noktasında sonlu bir $L$ sağ türevi olsun. $0 < h < \delta$ için $|f(x + h) - f(x)| \le (|L| + 1) h$ olacak biçimde bir $\delta > 0$ vardır. $h \ge \delta$ için $|f(x + h) - f(x)| \le 2 \lVert f \rVert_\infty \le (2 \lVert f \rVert_\infty/\delta) h$ olur. $n \ge |L| + 1$, $n \ge 2 \lVert f \rVert_\infty / \delta$ ve $n \ge 1/(1 - x)$ olacak biçimde bir $n$ tam sayısı seçin. O zaman $x \le 1 - \tfrac1n$ olur ve $f \in R_n$ olur.
3. 1\. madde gereğince her $R_n$ hiçbir yerde yoğun olmayan bir kümedir, bu yüzden $\bigcup_n R_n$ birinci kategoridendir ve tümleyeni rezidüeldir. 2. madde gereğince $\bigcup_n R_n$ dışındaki her fonksiyonun $[0, 1)$'in hiçbir noktasında sonlu sağ türevi yoktur. Rezidüel bir küme içeren her küme rezidüeldir.
:::

::: solution exr:baire-holder
1. $0 < |h| \le 1$ olduğundan $b^{-m} \le |h| < b^{1-m}$ olacak biçimde bir $m \ge 0$ tam sayısı vardır. $a = b^{-\alpha}$ olduğuna dikkat edin; bu yüzden $a^m = (b^{-m})^\alpha \le |h|^\alpha$ olur. $k < m$ için ortalama değer teoremi $|\cos(b^k \pi (x + h)) - \cos(b^k \pi x)| \le b^k \pi |h|$ verir. $k \ge m$ için fark en çok $2$'dir. Böylece şu geçerlidir:
$$ |W(x + h) - W(x)| \le \pi |h| \sum_{k < m} (ab)^k + 2 \sum_{k \ge m} a^k \le \frac{\pi (ab)^m |h|}{ab - 1} + \frac{2 a^m}{1 - a} . $$
Burada $b^m |h| < b$ olduğundan $(ab)^m |h| < b a^m$ olur. İki terim de en çok bir sabit çarpı $a^m$'dir ve $a^m \le |h|^\alpha$ olur. Yani sınır $C = \pi b/(ab - 1) + 2/(1 - a)$ ile geçerlidir.
2. @eq:baire-weierstrass-quotients gereğince $c > 0$ olmak üzere $|W(y_m) - W(x)| > c (ab)^m |y_m - x|$ olur ve $|y_m - x| \ge 1/(2b^m)$ olur. Yani $|W(y_m) - W(x)| > \tfrac{c}{2} a^m = \tfrac{c}{2} b^{-m\alpha}$ olur. $\beta > \alpha$ olmak üzere $x$'e yakın $t$ için $|W(t) - W(x)| \le C |t - x|^\beta$ olduğunu varsayalım. $|y_m - x| \le 3/(2b^m)$ olduğundan, yeterince büyük her $m$ için şu geçerlidir:
$$ \tfrac{c}{2} b^{-m\alpha} < C \big( \tfrac32 \big)^\beta b^{-m\beta} , \qquad \text{yani} \qquad b^{m(\beta - \alpha)} < \tfrac{2C}{c} \big( \tfrac32 \big)^\beta . $$
Sol taraf sonsuza ıraksar; bu bir çelişkidir. Yani 1. maddedeki $\alpha$ üssü hiçbir noktada büyütülemez.
:::

::: solution exr:baire-class-one-closed
1. Her $f_n$ sürekli olmak üzere her noktada $f_n \to f$ olsun. $f_n$ fonksiyonlarının $F$ üzerindeki kısıtlamaları süreklidir ve $f$'nin kısıtlamasına yakınsar, bu yüzden bu kısıtlama $F$ üzerinde birinci Baire sınıfındandır. $F$ kümesi tam bir uzayda kapalıdır, bu yüzden tamdır (@thm:cmpl-closed-subspace). @thm:baire-class-one gereğince kısıtlama, $F$'nin yoğun bir kümesinin noktalarında süreklidir ve $F$ boş olmadığından bu küme boş değildir.
2. $C$ Cantor kümesi olsun; bu, $E \subseteq C$ olan, boş olmayan kapalı bir kümedir. $x \in C$ ve $r > 0$ olsun ve $3^{-n} < r$ olacak biçimde bir $n$ seçin. $x$ noktası, $C_n$'nin $3^{-n}$ uzunluğundaki bir $I$ aralığındadır, bu yüzden $I \subseteq B(x, r)$ olur. $I$'nın uçları $E$ içindedir. $C \cap I$ kümesi, $C$'nin $3^{-n}$ ile ölçeklenmiş bir kopyasıdır, bu yüzden sayılamazdır ve sayılabilir $E$ kümesinin dışında noktalar içerir. Yani $C$'nin bir noktası çevresindeki her yuvar, $C$'nin hem $\mathbf{1}_E$'nin $1$ olduğu hem de $0$ olduğu noktalarından bazılarını içerir. $\mathbf{1}_E$'nin $C$ üzerindeki kısıtlaması hiçbir noktada sürekli değildir ve 1. madde gereğince $\mathbf{1}_E$ birinci Baire sınıfından değildir.
3. $F$, $\mathbb{R}$'nin boş olmayan kapalı bir kümesi olsun. $F$ bir $x$ irrasyonel noktası içeriyorsa Thomae fonksiyonu $x$ noktasında süreklidir (@ex:baire-continuity-sets), $F$ üzerindeki kısıtlaması da öyledir. Aksi hâlde $F$ sayılabilir tam bir uzaydır ve @prop:baire-perfect-uncountable gereğince bir yalıtılmış noktası vardır. $F$ üzerindeki her fonksiyon bir yalıtılmış noktada süreklidir. Yani Thomae fonksiyonunun boş olmayan her kapalı kümeye kısıtlamasının bir süreklilik noktası vardır ve 1. maddenin karşıtı gereğince Thomae fonksiyonu birinci Baire sınıfındandır.
:::
