---
title: "Çözümler"
source: content/D5-coding-theory/02-linear-codes/solutions.md
source_hash: "133b284d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:lcod-opening
1. Evet. Kelimelerinden herhangi ikisinin toplamı kümededir. Bu bir $[4, 2, 2]$ kodudur.
2. $3^4 = 81$ kod kelimesi vardır ve oranı $4/10 = 0.4$'tür.
3. $d$, sıfırdan farklı en küçük ağırlıktır, dolayısıyla $d \ge 4$ ve $d \le 5$'tir. Demek ki $d$, 4 ya da 5'tir.
:::

::: answer chk:lcod-generator
1. $1001$, $0101$ ve $0011$ satırları.
2. $\{1, 3\}$, $\{1, 4\}$, $\{2, 3\}$ ve $\{2, 4\}$. $\{1, 2\}$ üzerinde $0011$ kod kelimesi, $\{3, 4\}$ üzerinde $1100$ kod kelimesi sıfırdır.
3. İlk ikisi denktir: 1. ve 3. konumların yerlerini değiştirin. Son ikisi denk değildir, çünkü sıfırdan farklı kelimelerinin ağırlıkları 2 ve 3'tür.
:::

::: answer chk:lcod-parity
1. Örneğin $1100$, $1010$ ve $1001$ satırları. Bunlar bağımsızdır ve $x_1 = x_2 = x_3 = x_4$ olduğunu söyler.
2. $n = 5$ ve $k = 5 - 3 = 2$'dir. Sütunlar sıfırdan ve birbirinden farklıdır ve $100 + 010 = 110$'dur, dolayısıyla $d = 3$.
3. $C$'nin konumlarının bir permütasyonu $H$'nin sütunlarına bir permütasyon uygular. Parite denetimlerinin yeni bir seçimi $H$'nin yerine, $B$ tersinir olmak üzere $BH$'yi koyar, yani satır işlemleri yapar.
:::

::: answer chk:lcod-dual
1. Bir $x$ kelimesi, $x_1 = x_2$ ve $x_3 = x_4$ olduğunda dualdedir. Demek ki kod kendisinin dualidir.
2. İkisinin de cevabı hayırdır. Öz-ortogonal bir kod için $k \le n/2 = 4.5$'tir; öz-dual bir kod için $k = n/2$'dir, dolayısıyla uzunluğu çift sayıdır.
3. Satırların ağırlığı 4'tür ve iki ortak konumları vardır, dolayısıyla bütün çarpımlar 0'dır ve kod öz-ortogonaldir. Kelimeler $000000$, $111100$, $001111$ ve $110011$'dir; ağırlıkları 0, 4, 4 ve 4'tür.
:::

::: answer chk:lcod-syndrome
1. $H$'nin sütunları $110$, $011$, $100$, $010$, $001$'dir. $11110$'ın sendromu $110 + 011 + 100 + 010 = 011$, lideri $01000$'dır, dolayısıyla sonuç $10110$'dır. $00111$'in sendromu $100 + 010 + 001 = 111$, lideri $01100$'dır, dolayısıyla sonuç $01011$'dir. Burada $10110$ da o kadar yakındır.
2. $2^{11} = 2048$ yan kümesi vardır. $7 \ge 2 \cdot 3 + 1$ olduğu için ağırlığı en çok 3 olan $V_2(23, 3) = 2048$ kelime, farklı yan kümelerin tek liderleridir. Demek ki bütün yan kümelerin liderleri bunlardır.
3. $s$ sendromu $Bs$ olur. Yan kümeler aynı kalır, dolayısıyla aynı liderlerle çözücü değişmez.
:::

::: answer chk:lcod-counting
1. $(27 - 1)/(3 - 1) = 13$. Her ikili $[3, 2]$ kodunun tek bir denetimi, sıfırdan farklı bir satırı vardır: $100$, $010$, $001$, $110$, $101$, $011$ ya da $111$. Demek ki 7 tane vardır.
2. $(2^5 - 1)/(2^{10} - 1) = 31/1023 = 1/33$.
3. Yalnızca $k = n$ için.
:::

::: answer chk:lcod-hard
1. Sınır $\binom{6}{4}/\binom{7}{4} = 15/35 = 3/7$'dir. Bilgi kümesi olmayan yedi kümenin her biri, ağırlığı 3 olan bir kod kelimesinin sıfırlarının kümesidir. 1. konum bu kelimelerden üçünün desteğindedir, dolayısıyla yedi kümeden üçü onu içermez. Demek ki $P = (15 - 3)/35 = 12/35$.
2. Kod kelimelerini $k$ harften kurar ve bir kod kelimesini $y$'ye uzaklığıyla test eder. Hiçbir yan kümenin adlandırılması gerekmez.
3. Önerme, her matris için işleyen bir algoritma hakkındadır. Bir ailenin çözücüsü o ailenin yapısını kullanır.
:::

## Alıştırmalar

::: solution exr:lcod-min-distance
Sıfırdan farklı kelimeler $1110100$, $0111010$, $0011101$, $1001110$, $0100111$, $1101001$ ve $1010011$'dir. Hepsinin ağırlığı 4'tür ve üç üreteç bağımsızdır, çünkü 7 toplamın hepsi sıfırdan farklıdır. Demek ki kod bir $[7, 3, 4]$ kodudur. 3 hatayı saptar ve 1 hatayı düzeltir. Üç konumlu bir küme, ancak ve ancak sıfırdan farklı bir kelime onun üzerinde sıfırsa bilgi kümesi değildir. Her kelimenin üç sıfırı vardır, dolayısıyla yedi küme, yukarıdaki kelimelerin sırasıyla, $\{4, 6, 7\}$, $\{1, 5, 7\}$, $\{1, 2, 6\}$, $\{2, 3, 7\}$, $\{1, 3, 4\}$, $\{3, 5, 6\}$ ve $\{2, 4, 5\}$'tir.
:::

::: solution exr:lcod-repetition-dual
$C$ tekrar kodunu $11 \dots 1$ üretir ve $x \cdot 11 \dots 1 = x_1 + \dots + x_n$'dir. Demek ki ancak ve ancak $x$ çift sayıda 1 içeriyorsa $x \in C^{\perp}$ olur. $[\, 1 \cdots 1 \,]$ satırı $C$'yi üretir ve $C^{\perp}$'i denetler. $i < n$ için $i$ ve $n$ konumlarında 1 içeren $n - 1$ kelime $C^{\perp}$'i üretir ve $C$'yi denetler. $\mathbb{F}_q$ üzerinde aynı argüman, $\mathbb{F}_q$'da $x_1 + \dots + x_n = 0$ olan bütün kelimeleri verir.
:::

::: solution exr:lcod-count-four-two
Sayı $(15 \cdot 14)/(3 \cdot 2) = 35$'tir. @prop:lcod-random-contains gereğince sıfırdan farklı her kelime kodların $35 \cdot 3/15 = 7$ tanesindedir, dolayısıyla $1111$ de 7 tanesindedir. Ağırlığı 1 olan dört kelime, bir kelime ile bir koddan oluşan $4 \cdot 7 = 28$ ikili verir. Ağırlığı 1 olan iki kelime birlikte tek bir kodda, ürettikleri kodda bulunur ve hiçbir $[4, 2]$ kodu böyle üç kelime içermez. Böyle 6 kelime ikilisi vardır, dolayısıyla $28 - 6 = 22$ kod ağırlığı 1 olan bir kelime içerir. Öteki $35 - 22 = 13$ kod için $d \ge 2$'dir. $d \ge 3$ olsaydı, sıfırdan farklı iki farklı kelimenin her birinde en çok bir tane 0 bulunur ve toplamlarının ağırlığı en çok 2 olurdu. Demek ki $d = 2$.
:::

::: solution exr:lcod-tetracode-syndrome
$H$'nin sütunları $(2, 2)$, $(2, 1)$, $(1, 0)$ ve $(0, 1)$'dir ve hiçbiri bir başkasının katı değildir. Demek ki $a \in \{1, 2\}$ olan $a e_j$ kelimelerinin sıfırdan farklı 8 farklı sendromu vardır. Bunlar 8 farklı yan kümededir ve $0 \in C$ olduğu için ağırlığı 1 olan bir kelimenin ağırlığı orada en küçüktür. $3^2 = 9$ yan küme vardır, dolayısıyla hepsi bunlardır.

$(2, 0, 1, 2)$ kelimesinin sendromu $(4 + 1, 4 + 2) = (2, 0)$'dır; bu, üçüncü sütunun 2 katıdır. Demek ki $e = (0, 0, 2, 0)$'dır ve sonuç $(2, 0, 2, 2)$'dir. $(1, 2, 1, 0)$ kelimesinin sendromu $(2 + 4 + 1, 2 + 2) = (1, 1)$'dir; bu, birinci sütunun 2 katıdır. Demek ki $e = (2, 0, 0, 0)$'dır ve sonuç $(2, 2, 1, 0)$'dır.
:::

::: solution exr:lcod-min-weight
$c' \mapsto c' - c$ dönüşümü $C$'den $C$'ye birebir örtendir ve tersi $c'' \mapsto c'' + c$'dir. $d(c, c') = \operatorname{wt}(c' - c)$ olduğu için, $c$'ye uzaklığı $w$ olan kod kelimelerini ağırlığı $w$ olan kod kelimelerinin üzerine gönderir. Demek ki her $c$ için, $c$'nin öteki kod kelimelerine uzaklıkları, sıfırdan farklı kod kelimelerinin ağırlıklarıdır ve iki en küçük değer aynıdır. $\{000, 110, 111\}$ kodu $0$'ı içerir ve doğrusal değildir. Sıfırdan farklı en küçük ağırlığı 2'dir, ama $d(110, 111) = 1$'dir.
:::

::: solution exr:lcod-columns
Teoreme göre ancak ve ancak ne tek başına bir sütun ne de herhangi iki sütun bağımlıysa $d \ge 3$ olur. Bir sütun ancak ve ancak sıfırsa bağımlıdır. Sıfırdan farklı iki sütun ancak ve ancak biri ötekinin katıysa bağımlıdır. Şimdi $d \ge 3$ olsun. $\mathbb{F}_q^r$'nin sıfırdan farklı $q^r - 1$ vektörü, her biri $q - 1$ vektörlü sınıflara ayrılır; bir sınıf, bir vektörün sıfırdan farklı katlarıdır. Sütunlar farklı sınıflardadır ve $(q^r - 1)/(q - 1)$ sınıf vardır.
:::

::: solution exr:lcod-double-dual
Bir kelime, ancak ve ancak $C$'nin tamamına ve $D$'nin tamamına ortogonalse, $c \in C$ ve $d \in D$ olan bütün $c + d$ toplamlarına ortogonaldir. Bir yön için $d = 0$ ya da $c = 0$ alın; öteki yön için toplayın. Bu, birinci formüldür. Onu $C^{\perp}$ ve $D^{\perp}$'e uygulayın. @prop:lcod-double-dual gereğince $(C^{\perp} + D^{\perp})^{\perp} = C \cap D$ olur. İki yanın dualini alın ve önermeyi yeniden kullanın: $C^{\perp} + D^{\perp} = (C \cap D)^{\perp}$.
:::

::: solution exr:lcod-even-weights
$\mathbb{F}_3$'te $1^2 = 2^2 = 1$'dir. Demek ki $c \cdot c$, $c$'nin sıfırdan farklı harflerinin sayısının 3 modülündeki değeri, yani 3 modülünde $\operatorname{wt}(c)$'dir. Öz-ortogonal bir kod için $c \cdot c = 0$'dır, dolayısıyla 3 ağırlığı böler. Tetrakodun ağırlıkları 0 ve 3'tür. $\mathbb{F}_5$ üzerinde ispat geçersizdir, çünkü $2^2 = 4 \ne 1$'dir. $(1, 2)$ kelimesi için $1 + 4 = 0$'dır, dolayısıyla bu kelime, ağırlığı 2 olan bir kelimesi bulunan öz-ortogonal bir kod üretir.
:::

::: solution exr:lcod-half-weights
2 modülünde $c \mapsto \operatorname{wt}(c)$ dönüşümü, $C$'den $\mathbb{F}_2$'ye $c \mapsto c_1 + \dots + c_n$ doğrusal dönüşümüdür. Görüntüsü ya $\{0\}$'dır ya da $\mathbb{F}_2$'dir ve bu durumda çekirdeğin $2^{k-1}$ elemanı vardır. $c \mapsto c_i$ doğrusal dönüşümü için aynı argüman ikinci iddiayı verir. Demek ki her konum, bütün kod kelimeleri üzerinden en çok $2^{k-1}$ tane 1 harfi verir ve bütün ağırlıkların toplamı en çok $n 2^{k-1}$'dir. Sıfırdan farklı $2^k - 1$ kelimenin her birinin ağırlığı en az $d$'dir, dolayısıyla $(2^k - 1) d \le n 2^{k-1}$. @exr:lcod-min-distance alıştırmasındaki $[7, 3, 4]$ kodu için $7 \cdot 4 = 28 = 7 \cdot 2^2$'dir.
:::

::: solution exr:lcod-information-sets
$S$'nin $n - d + 1$ konumu olsun. $S$ üzerinde sıfır olan bir kod kelimesinin ağırlığı en çok $d - 1$'dir, dolayısıyla o kelime sıfırdır. Demek ki $m \mapsto m G_S$ birebirdir ve $G_S$'nin rankı $k$'dir. O zaman sütunlarından $k$ tanesi bağımsızdır ve onların konumları bir bilgi kümesidir. İkinci iddia için ağırlığı $d$ olan bir $c$ kod kelimesi alın ve $S$, onun $n - d$ sıfırının kümesi olsun. $S$'nin içindeki bir bilgi kümesi $c$'yi sıfırlardan belirlerdi, dolayısıyla $c$ sıfır olurdu.
:::

::: solution exr:lcod-standard-array
Satırları $011100$, $101010$ ve $110001$ olan denetim matrisi şu tabloyu verir.

| sendrom | 000 | 011 | 101 | 110 | 100 | 010 | 001 | 111 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| lider | 000000 | 100000 | 010000 | 001000 | 000100 | 000010 | 000001 | 100100 |

Tablo, 64 kelimenin hepsi için en küçük uzaklıkta bir kod kelimesi döndürür. Kod için $d = 3$'tür, dolayısıyla ilk yedi yan kümenin her birinde tek bir lider vardır ve bu $7 \cdot 8 = 56$ kelimenin yalnızca bir en yakın kod kelimesi vardır. Son yan kümede ağırlığı 2 olan üç kelime vardır: $100100$, $010010$ ve $001001$. Demek ki onun 8 kelimesinin her birinin üç en yakın kod kelimesi vardır ve tablo bunlardan birini seçer. Arama başka birini seçebilir, ama uzaklık aynıdır.
:::

::: solution exr:lcod-lean-difference
```lean
import Mathlib.InformationTheory.Hamming
import Mathlib.FieldTheory.Finiteness

variable {F : Type*} [Field F] [DecidableEq F] {n : ℕ}

/-- The distance of two words is the weight of their difference. -/
theorem dist_eq_weight (x y : Fin n → F) : hammingDist x y = hammingNorm (x - y) := by
  rw [hammingDist_comm, hammingDist_eq_hammingNorm, neg_add_eq_sub]

/-- The distance of two codewords is the weight of a nonzero codeword. -/
example (C : Submodule F (Fin n → F)) {x y : Fin n → F} (hx : x ∈ C) (hy : y ∈ C)
    (h : x ≠ y) : ∃ c ∈ C, c ≠ 0 ∧ hammingDist x y = hammingNorm c :=
  ⟨x - y, C.sub_mem hx hy, sub_ne_zero.mpr h, dist_eq_weight x y⟩

/-- Conversely, each weight is a distance from zero. -/
example (c : Fin n → F) : hammingNorm c = hammingDist c 0 :=
  (hammingDist_zero_right c).symm

/-- A linear code of dimension k has q ^ k words. -/
example [Fintype F] (C : Submodule F (Fin n → F)) [Fintype C] :
    Fintype.card C = Fintype.card F ^ Module.finrank F C :=
  Module.card_eq_pow_finrank
```
Mathlib farkı $-x + y$ olarak yazar, bu yüzden birinci ispat iki kelimenin yerlerini değiştirir. İkinci ve üçüncü ifadeler birlikte @thm:lcod-min-weight teoremini verir.
:::

::: solution exr:lcod-syndrome-decoding
@thm:lcod-syndrome-decoding gereğince, ancak ve ancak $e$ seçilmiş bir liderse $D(c + e) = c$ olur. Kanal, her $c$ için, $e$ hatasını $p^{\operatorname{wt}(e)} (1 - p)^{n - \operatorname{wt}(e)}$ olasılıkla yapar. Liderler üzerinden toplam birinci iddiadır.

$D'$ herhangi bir çözücü olsun. Başarı olasılığının $2^k$ kod kelimesi üzerinden ortalaması
$$ 2^{-k} \sum_{c \in C} \ \sum_{y : D'(y) = c} \mathbb{P}(y \mid c) = 2^{-k} \sum_y \mathbb{P}(y \mid D'(y)) \le 2^{-k} \sum_y \max_{c \in C} \mathbb{P}(y \mid c) , $$
burada $D'(y) \notin C$ olan $y$ kelimeleri hiçbir katkı vermez. $0 < p < 1/2$ için en büyük değere, $y$'ye en yakın bir kod kelimesinde ulaşılır (@prop:chan-ml-nearest) ve teoremin 1. maddesi gereğince $D(y)$ böyle bir kod kelimesidir. Demek ki $D$ için eşitlik sağlanır.
:::

::: solution exr:lcod-random-contains
$\pi : \mathbb{F}_q^n \to V = \mathbb{F}_q^n / \langle v \rangle$ bölüm dönüşümü olsun. $C \mapsto \pi(C)$ dönüşümü, $v$'yi içeren $k$ boyutlu bir alt uzayı $k - 1$ boyutlu bir alt uzaya gönderir ve tersi $U \mapsto \pi^{-1}(U)$'dur. $\dim V = n - 1$ olduğu için böyle $\binom{n-1}{k-1}_q$ kod vardır. İki Gauss binom katsayısının oranında ortak çarpanları sadeleştirmek şunu verir:
$$ \binom{n-1}{k-1}_q \Big/ \binom{n}{k}_q = \frac{q^k - 1}{q^n - 1} . $$

Bir kod, ancak ve ancak $u$ ile $v$'nin gerdiği düzlemi içeriyorsa $u$ ve $v$'yi içerir. Aynı biçimde böyle $\binom{n-2}{k-2}_q$ kod vardır ve
$$ \mathbb{P}(u, v \in C) = \frac{q^k - 1}{q^n - 1} \cdot \frac{q^{k-1} - 1}{q^{n-1} - 1} . $$
İkinci çarpan birinciden küçüktür: $(q^{k-1} - 1)(q^n - 1) < (q^k - 1)(q^{n-1} - 1)$ eşitsizliği, $k < n$ olduğu için geçerli olan $q^k - q^{k-1} < q^n - q^{n-1}$ eşitsizliğiyle aynıdır.
:::

::: solution exr:lcod-self-dual-ones
@thm:lcod-dual-dimension gereğince öz-dual bir kod için $k = n/2$'dir, dolayısıyla $n$ çift sayıdır. $u = 11 \dots 1$ olsun. $c \in C$ için $u \cdot c$, 2 modülünde $\operatorname{wt}(c)$'dir ve bu @prop:lcod-even-weights gereğince 0'dır. Demek ki $u \in C^{\perp} = C$. 4 bütün ağırlıkları bölüyorsa $\operatorname{wt}(u) = n$'yi de böler.
:::

::: hint exr:lcod-hardness
$H$'nin, $3m$ elemanın her biri için bir satırı ve her üçlü için bir sütunu olsun; sütunda, üçlünün elemanlarında üç tane 1 bulunsun. $s$ için $3m$ tane 1'den oluşan sütunu ve $w = m$ alın. Bir eşleme, $H e^{\mathsf T} = s$ olan ve ağırlığı $m$ olan bir $e$ kelimesi verir. Tersine, $\operatorname{wt}(e) \le m$ ve $H e^{\mathsf T} = s$ olsun. Seçilen sütunlarda toplam en çok $3m$ tane 1 vardır ve $3m$ satırın her biri bunlardan tek sayıda tanesine ihtiyaç duyar. Demek ki her satırda tam olarak bir tane 1 vardır, $\operatorname{wt}(e) = m$'dir ve üçlüler bir eşleme oluşturur. Matris polinom zamanda hesaplanır, dolayısıyla @prop:lcod-hard önermesindeki problem için hızlı bir algoritma eşleme için de, böylece NP'deki her problem için de hızlı bir algoritma verirdi.
:::
