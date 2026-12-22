---
title: Çözümler
source: content/N3-real-analysis/01-metric-spaces/solutions.md
source_hash: "3ee14c75"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ms-distances
1. Fark $(3, -4)$'tür, bu yüzden $d_1 = 7$, $d_2 = 5$ ve $d_\infty = 4$.
2. $|x_1| + |x_2| = \max(|x_1|, |x_2|)$ denklemi ancak ve ancak $|x_1|$ ile $|x_2|$ değerlerinden küçüğü 0 ise sağlanır. Yani noktalar iki eksenin noktalarıdır.
3. $(0, 0)$ ve $(1, 1)$ için: $d_\infty = 1$, $d_2 = \sqrt 2$, $d_1 = 2$ ve $2 d_\infty = 2$, ayrıca $1 \le \sqrt 2 \le 2 \le 2$. Genel olarak $d_1 = 2 d_\infty$ eşitliği ancak ve ancak $|x_1 - y_1| = |x_2 - y_2|$ ise, yani $x$'ten $y$'ye giden doğru parçası bir köşegene paralel ise sağlanır.
:::

::: answer chk:ms-metric-spaces
1. Bu bir metrik değildir: $d(0, 2) = 4$ iken $d(0, 1) + d(1, 2) = 2$.
2. İki noktanın iç çarpımı 0'dır, bu yüzden büyük çember uzaklığı $\arccos 0 = \pi/2$'dir. Kirişin uzunluğu $\sqrt{1 + 1} = \sqrt 2 \approx 1.414$'tür ve bu, $\pi/2 \approx 1.571$'den küçüktür.
3. Alt uzay metriği $Y$ üzerindeki ayrık metriktir: $Y$'nin iki farklı noktası arasındaki uzaklık 1'dir.
:::

::: answer chk:ms-function-spaces
1. $x_k - y_k = \tfrac1k - \tfrac{1}{k+1} = \tfrac{1}{k(k+1)}$ ifadesi $k = 1$ için en büyüktür, bu yüzden $d_\infty(x, y) = \tfrac12$. Kısmi toplamlar teleskopik olarak $1 - \tfrac{1}{N+1}$'e eşittir, bu yüzden toplam 1'dir. Bu, $\ell^1$ içindeki bir uzaklık değildir, çünkü $x$ ve $y$, $\ell^1$ içinde değildir: harmonik seri ıraksar.
2. $[0, 1]$ üzerinde $f - g = x - x^2 \ge 0$ ve maksimumu $x = \tfrac12$ noktasında $\tfrac14$'tür. Böylece $d_\infty(f, g) = \tfrac14$ ve $d_1(f, g) = \int_0^1 (x - x^2) \, dx = \tfrac12 - \tfrac13 = \tfrac16$.
3. $\sum_k (1/\sqrt k)^2 = \sum_k 1/k$ ıraksar, bu yüzden dizi $\ell^2$ içinde değildir. Dizi 1 ile sınırlıdır, bu yüzden $\ell^\infty$ içindedir.
:::

::: answer chk:ms-hamming
1. Kelimeler 1, 2 ve 4. yerlerde farklıdır, bu yüzden $d_H = 3$. Düzenleme uzaklığı 2'dir: $\mathtt{0110}$ elde etmek için ilk harfi silin, sonra sona $\mathtt{0}$ ekleyin. Bir düzenleme yetmez: bir ekleme ya da silme uzunluğu değiştirir, bir değiştirme ise yalnızca bir yeri değiştirir.
2. Tablo; her satır $\mathtt{abc}$'nin bir başlangıç parçasına, her sütun $\mathtt{ca}$'nın bir başlangıç parçasına karşılık gelir:

| | $\varnothing$ | c | a |
| --- | --- | --- | --- |
| $\varnothing$ | 0 | 1 | 2 |
| a | 1 | 1 | 1 |
| b | 2 | 2 | 2 |
| c | 3 | 2 | 3 |

Böylece $d_E(\mathtt{abc}, \mathtt{ca}) = 3$.

3. $n = 5$ ve $e = 1$ ile sınır $6|C| \le 32$ verir, yani $|C| \le 5$. $\{\mathtt{00000}, \mathtt{11111}\}$ kodunun en küçük uzaklığı $5 \ge 3$'tür, bu yüzden bir hatayı düzeltir.
:::

::: answer chk:ms-p-adic
1. $360 = 2^3 \cdot 3^2 \cdot 5$, bu yüzden $|360|_2 = \tfrac18$, $|360|_3 = \tfrac19$, $|360|_5 = \tfrac15$ ve $|360|_7 = 1$.
2. $\tfrac12 - 5 = -\tfrac92$ ve $\tfrac12 - \tfrac1{11} = \tfrac{9}{22}$, bu yüzden iki 3-adik uzaklık da $\tfrac19$'dir.
3. Yuvar, $x - 4$'ü $9$'un böldüğü $x$ tam sayılarının kümesidir. $-10$ ile $10$ arasında bunlar $-5$ ve $4$'tür.
:::

::: answer chk:ms-balls
1. Yuvar, $|\arctan x| < 1$ olan $x$'lerin kümesidir, yani $(-\tan 1, \tan 1) \approx (-1.557, 1.557)$ açık aralığıdır.
2. Noktalar arasındaki üç uzaklık $3$, $4$ ve $(3, 0)$ ile $(0, 4)$ arasındaki uzaklıktır; bu uzaklık $d_1$ için 7, $d_2$ için 5 ve $d_\infty$ için 4'tür. Böylece çaplar 7, 5 ve 4'tür.
3. $\lVert a \rVert \le 1$ olan her $a$ noktası için @prop:ms-reverse-triangle gereğince $\lVert (3, 4) - a \rVert \ge 5 - \lVert a \rVert \ge 4$ olur ve eşitlik $a = (\tfrac35, \tfrac45)$ noktasındadır. Bu nokta hem çember üzerinde hem de dairenin içindedir, bu yüzden iki uzaklık da 4'tür.
:::

::: answer chk:ms-isometries
1. Hayır: $|2x - 2y| = 2|x - y|$. İkinci dönüşüm de bir izometrik gömme değildir, çünkü birebir değildir: $0$ ve $2\pi$ aynı görüntüye sahiptir.
2. Çarpanlardaki uzaklıklar $a = 3$ ve $b = d_H(\mathtt{000}, \mathtt{110}) = 2$'dir. Böylece $d_1 = 5$, $d_2 = \sqrt{13}$ ve $d_\infty = 3$.
3. @eq:ms-plane-comparison gereğince $d_2 \le d_1$, bu yüzden $c = 1$ işe yarar. @lem:ms-cauchy-schwarz-sums gereğince $|s| + |t| \le \sqrt 2 \sqrt{s^2 + t^2}$, bu yüzden $C = \sqrt 2$ işe yarar. $(0, 0)$ ve $(1, 1)$ noktaları için $d_1 = 2 = \sqrt 2 \, d_2$, bu yüzden daha küçük bir $C$ işe yaramaz.
:::

## Alıştırmalar

::: solution exr:ms-axioms-practice
1. $x \mapsto x^3$ birebir olduğu için @ex:ms-metric-from-injection gereğince bir metriktir.
2. Metrik değildir: $1 \ne \tfrac12$ olduğu hâlde $d(1, \tfrac12) = 0$. Simetri de sağlanmaz: $d(1, 0) = 1$ ve $d(0, 1) = 2$.
3. Bir metriktir. Pozitiflik ve simetri doğrudan görülür. Üçgen eşitsizliği için, $a, b \ge 0$ olduğunda $\sqrt{a + b} \le \sqrt a + \sqrt b$ olur, çünkü sağ tarafın karesi $a + b + 2\sqrt{ab}$'dir. Böylece $\sqrt{|x - z|} \le \sqrt{|x - y| + |y - z|} \le \sqrt{|x - y|} + \sqrt{|y - z|}$.
4. Metrik değildir: iki farklı nokta için $d((0, 0), (0, 1)) = 0$.
5. $|\log(x/y)| = |\log x - \log y|$ ve $\log$ birebir olduğu için @ex:ms-metric-from-injection gereğince bir metriktir.
:::

::: solution exr:ms-sequence-distances
1. $d_1(x, 0) = \sum_{k \ge 1} 2^{1-k} = 2$, $d_2(x, 0) = (\sum_k 4^{1-k})^{1/2} = (4/3)^{1/2} = 2/\sqrt 3$ ve $d_\infty(x, 0) = 1$.
2. $x_k - z_k$ tek $k$ için 0, çift $k$ için $2^{2-k}$'dir; bu yüzden farklar $2, 4, 6, \dots$ yerlerinde $1, \tfrac14, \tfrac1{16}, \dots$ olur. Böylece $d_1(x, z) = \tfrac43$, $d_2(x, z) = (\tfrac{16}{15})^{1/2} = 4/\sqrt{15}$ ve $d_\infty(x, z) = 1$.
3. $1/k$, $\ell^2$ ve $\ell^\infty$ içindedir ama $\ell^1$ içinde değildir. $(-1)^k$ yalnızca $\ell^\infty$ içindedir. $1/k^2$ üçünün de içindedir.
:::

::: solution exr:ms-hamming-practice
1. İlk iki kelime 2, 3, 6 ve 7. yerlerde farklıdır, bu yüzden uzaklık 4'tür. $\mathtt{GATTACA}$ ve $\mathtt{GACTATA}$ 3 ve 6. yerlerde farklıdır, bu yüzden uzaklık 2'dir.
2. Üç yerden ikisini değiştirin: $\mathtt{011}$, $\mathtt{110}$ ve $\mathtt{000}$.
3. $\binom40 + \binom41 + \binom42 = 1 + 4 + 6 = 11$.
4. $u \oplus v$ kelimesinin $i$'inci yeri ancak ve ancak $u_i \ne v_i$ ise 1'dir; bu yüzden $u \oplus v$'nin birleri, $d_H$'nin saydığı yerleri işaretler.
:::

::: solution exr:ms-p-adic-practice
1. $\tfrac{3}{40} = \tfrac{3}{2^3 \cdot 5}$, bu yüzden değerler $8$, $\tfrac13$, $5$ ve $1$'dir. $\tfrac{3}{40}$ ile çarpım $8 \cdot \tfrac13 \cdot 5 \cdot \tfrac{3}{40} = 1$'dir.
2. $2^{10} - 1 = 1023 = 3 \cdot 11 \cdot 31$. Böylece $|1023|_2 = 1$, $|1023|_3 = \tfrac13$ ve $|1023|_{11} = \tfrac1{11}$.
3. Koşul, $x - 1$'i $25$'in böldüğünü söyler: tam sayılar $1$, $26$, $51$ ve $76$'dır.
4. $n \ne 0$ için $v_p(n) \ge 0$, $n$ içindeki $p$'nin üssüdür, bu yüzden $|n|_p = p^{-v_p(n)} \le 1$; ayrıca $|0|_p = 0$.
:::

::: solution exr:ms-truncated-metric
1. $d(x, y) \ge 1$ ya da $d(y, z) \ge 1$ ise üçgen eşitsizliğinin sağ tarafı en az $1 \ge d'(x, z)$'dir. Aksi hâlde sağ taraf $d(x, y) + d(y, z) \ge d(x, z) \ge d'(x, z)$'dir.
2. $\varphi(t) = t/(1 + t) = 1 - 1/(1 + t)$ artandır, bu yüzden $\varphi(d(x, z)) \le \varphi(d(x, y) + d(y, z))$ ve
$$ \frac{a + b}{1 + a + b} = \frac{a}{1 + a + b} + \frac{b}{1 + a + b} \le \frac{a}{1 + a} + \frac{b}{1 + b} . $$
3. İki metrik de en çok 1'dir. $r \le 1$ için $\min(d, 1) < r$, ancak ve ancak $d < r$ olduğunda sağlanır. $r < 1$ için $d/(1 + d) < r$, ancak ve ancak $d < r/(1 - r)$ olduğunda sağlanır.
4. $|x - y| \le C \min(|x - y|, 1)$ eşitsizliği $|x - y| > C$ için sağlanmaz.
:::

::: solution exr:ms-quadrilateral
1. Üçgen eşitsizliği ile $d(x, y) \le d(x, x') + d(x', y') + d(y', y)$, bu yüzden $d(x, y) - d(x', y') \le d(x, x') + d(y, y')$. $(x, y)$ ile $(x', y')$'nün rollerini değiştirmek, $d(x', y') - d(x, y)$ için sınırı verir.
2. $n = 1$ için ispatlanacak bir şey yoktur. Eşitsizlik $x_0$'dan sonraki $n$ nokta için geçerliyse, üçgen eşitsizliği ile $d(x_0, x_{n+1}) \le d(x_0, x_n) + d(x_n, x_{n+1})$ olur ve tümevarım hipotezi $d(x_0, x_n)$'yi sınırlar.
3. Madde 1'de $x' = x$ ve $y' = z$ koyun, sonra yeniden adlandırın: $|d(x, y) - d(x, z)| \le d(y, z)$.
:::

::: solution exr:ms-ball-diameters
1. $D$, $E$ ve $S$; sırasıyla $d_1$, $d_2$ ve $d_\infty$ için kapalı birim yuvarları göstersin.

| Yuvar | $d_1$ | $d_2$ | $d_\infty$ |
| --- | --- | --- | --- |
| $D$ | 2 | 2 | 2 |
| $E$ | $2\sqrt2$ | 2 | 2 |
| $S$ | 4 | $2\sqrt2$ | 2 |

Değerlere $D$ için $(\pm 1, 0)$, $E$ için $\pm(1/\sqrt2, 1/\sqrt2)$ ve $(\pm 1, 0)$, $S$ için $\pm(1, 1)$ ile ulaşılır; üst sınırları @eq:ms-plane-comparison verir.

2. $d(y, z) \le d(y, x) + d(x, z) \le 2r$.
3. $\pm(r, 0, 0, \dots)$ dizileri arasındaki uzaklık $2r$'dir. $\mathbb{R}$'nin $\{0, 5\}$ alt uzayında $\overline{B}(0, 1) = \{0\}$.
:::

::: solution exr:ms-railway
1. $P$'den geçen bir doğru üzerinde $d(x, y) = \lVert x - y \rVert \le \lVert x \rVert + \lVert y \rVert$. Aksi hâlde $d(x, y) = \lVert x \rVert + \lVert y \rVert \ge \lVert x - y \rVert$.
2. Madde 1 pozitifliği verir ve simetri açıktır. $P$, $x$ ve $z$ aynı doğru üzerindeyse $d(x, z) = \lVert x - z \rVert \le \lVert x - y \rVert + \lVert y - z \rVert \le d(x, y) + d(y, z)$. Değilse $d(x, z) = \lVert x \rVert + \lVert z \rVert$. $y = P$ için sağ taraf aynıdır. $y \ne P$ için $y$, iki doğrudan birinin, diyelim $x$'ten geçen doğrunun dışındadır. O zaman $d(x, y) = \lVert x \rVert + \lVert y \rVert$ ve $d(y, z) \ge \lVert z \rVert - \lVert y \rVert$.
3. $P$ ile $x$'ten geçen doğrunun dışındaki bir $y$ noktası, ancak ve ancak $\lVert y \rVert < r - \lVert x \rVert$ olduğunda $B(x, r)$ içindedir. $r \le \lVert x \rVert$ için yuvar, doğrunun, merkezi $x$ ve uzunluğu $2r$ olan açık parçasıdır; $r > \lVert x \rVert$ için bu parça ile $P$ merkezli, yarıçapı $r - \lVert x \rVert$ olan açık dairenin birleşimidir. $B(P, r)$ yuvarı Öklid dairesidir.
:::

::: solution exr:ms-chord-arc
1. $\lVert u - w \rVert^2 = \lVert u \rVert^2 - 2 u \cdot w + \lVert w \rVert^2 = 2 - 2\cos\theta = 4 \sin^2(\theta/2)$ ve $\theta \in [0, \pi]$ için $\sin(\theta/2) \ge 0$.
2. $0 \le t \le \pi/2$ için $\tfrac{2}{\pi} t \le \sin t \le t$: sinüs burada içbükeydir, bu yüzden grafiği $(0, 0)$ ile $(\pi/2, 1)$ arasındaki kirişin üstünde ve 0'daki teğetin altında kalır. $t = \theta/2$ koyun ve 2 ile çarpın.
3. Antipodal $u$ ve $-u$ noktaları en büyük değerleri verir: çap, büyük çember uzaklığı için $\pi$, kiriş için 2'dir.
:::

::: solution exr:ms-isometry-practice
1. Birebir örten bir $f$ için $f(x) = f(y)$ ancak ve ancak $x = y$ olduğunda sağlanır, bu yüzden ayrık metrik için $d(f(x), f(y)) = d(x, y)$ olur ve $f$ örtendir.
2. Bir izometrik gömme birebirdir ve sonlu bir kümenin kendi içine birebir dönüşümü örtendir.
3. Yerlerin bir permütasyonu, $u$ ile $v$'nin farklı yerlerini görüntülerinin farklı yerlerine taşır, bu yüzden sayılarını korur. Sabit bir yer kümesinde bitleri ters çevirmek iki kelimeyi de aynı yerlerde değiştirir, bu yüzden kelimelerin uyuştuğu yerleri korur. $n = 2$ için 2 permütasyon ve 4 yer kümesi vardır ve 8 bileşke farklı dönüşümlerdir. Bunlar köşeleri $\mathtt{00}$, $\mathtt{10}$, $\mathtt{11}$ ve $\mathtt{01}$ olan karenin 8 simetrisidir.
:::

::: solution exr:ms-edit-compute
1. Program $d_E(\mathtt{intention}, \mathtt{execution}) = 5$ ve $d_E(\mathtt{sunday}, \mathtt{saturday}) = 3$ yazdırır.
2. $(i, j)$ elemanında, @eq:ms-edit-recursion içindeki ilk terim minimumu veriyorsa $(i - 1, j - 1)$'e geçin ve $a_i \ne b_j$ ise bir değiştirme kaydedin. Değilse silme ile $(i - 1, j)$'e ya da ekleme ile $(i, j - 1)$'e geçin. Sonunda listeyi ters çevirin. Karşılaştırmalar bu sırayla yapılınca program ilk çift için beş değiştirme bulur, $\mathtt{inten} \to \mathtt{execu}$; ikinci çift için $\mathtt{s}$'den sonra $\mathtt{a}$ ve $\mathtt{t}$ eklemelerini ve $\mathtt{n} \to \mathtt{r}$ değiştirmesini bulur.
3. $i$'inci satır yalnızca $(i - 1)$'inci satıra ihtiyaç duyar, bu yüzden uzunluğu $n + 1$ olan iki dizi yeter. Madde 2'deki geri adımlar ise bütün tabloya ihtiyaç duyar.
:::

::: solution exr:ms-hamming-lean
Mathlib üç olguyu her tip ailesi için ispatlar, bu yüzden bunlar `Fin n → Bool` kelimeleri için de geçerlidir:

```lean
example (n : ℕ) (x y z : Fin n → Bool) :
    hammingDist x z ≤ hammingDist x y + hammingDist y z :=
  hammingDist_triangle x y z

example (n : ℕ) (x y : Fin n → Bool) :
    hammingDist x y = hammingDist y x :=
  hammingDist_comm x y

example (n : ℕ) (x : Fin n → Bool) : hammingDist x x = 0 :=
  hammingDist_self x
```
:::

::: hint exr:ms-lp-spaces
1. $b > 0$ için $g(a) = a^p/p + b^q/q - ab$ fonksiyonunun $g'(a) = a^{p-1} - b$ türevi vardır, bu yüzden minimumu $a_0 = b^{1/(p-1)}$ noktasındadır. Orada $a_0^p = a_0 b = b^q$, bu yüzden $g(a_0) = b^q(\tfrac1p + \tfrac1q - 1) = 0$.
2. İki taraf da aynı çarpanla ölçeklenir, bu yüzden $\lVert x \rVert_p = \lVert y \rVert_q = 1$ alın. Madde 1, $\sum_k |x_k y_k| \le \tfrac1p + \tfrac1q = 1$ verir.
3. $S_N = \sum_{k \le N} |x_k + y_k|^p$ ve $(p - 1)q = p$ olmak üzere madde 2, $S_N \le (\lVert x \rVert_p + \lVert y \rVert_p) S_N^{1/q}$ verir. $S_N^{1/q}$'ya bölün ve $N \to \infty$ yapın.
4. Madde 3'ü $x - y$ ve $y - z$ için uygulayın.
5. $\lVert x \rVert_p = 1$ için her $|x_k| \le 1$, bu yüzden $|x_k|^r \le |x_k|^p$ ve $\sum_k |x_k|^r \le 1$.
:::

::: hint exr:ms-sequence-ultrametric
1. $m$ ve $m'$, $x, y$ ile $y, z$ dizilerinin ilk farklı oldukları yerler olsun. $\min(m, m')$ yerinden önce üç dizi de aynıdır, bu yüzden $d(x, z) \le 2^{-\min(m, m')} = \max(d(x, y), d(y, z))$.
2. $d(x, y) \le 2^{-m}$, $x$ ile $y$'nin $m$. yerden önce farklı olmadığı anlamına gelir, bu yüzden ilk $m - 1$ terim aynıdır. $m$. terim yuvarı yarıçapı $2^{-m-1}$ olan iki yuvara ayırır.
3. $m$ ilk farklılık yeriyse $f(x) - f(y) = \pm 2 \cdot 3^{-m} + \sum_{k > m} 2(x_k - y_k) 3^{-k}$ olur ve toplamın mutlak değeri en çok $3^{-m}$'dir.
4. İki farklı 0-1 dizisi bir yerde 1, her yerde en çok 1 farklıdır.
:::

::: hint exr:ms-indel-distance
1. En kısa bir listede eklenen hiçbir harf sonradan silinmez. $s$'nin hiç silinmeyen harfleri uzunluğu $\ell \le L$ olan bir ortak alt dizi oluşturur ve listede $(m - \ell) + (n - \ell)$ düzenleme vardır. Tersine, en uzun ortak alt diziyi tutun, gerisini silin ve ekleyin.
2. @thm:ms-edit-distance ispatını izleyin.
3. Bir değiştirme, bir silme ve bir eklemedir. $\mathtt{a}$ ve $\mathtt{b}$ için $d_E = 1$ ve $d_{ID} = 2$.
4. $a_i = b_j$ ise $D(i, j) = D(i - 1, j - 1)$, değilse $\min(D(i - 1, j), D(i, j - 1)) + 1$. $\mathtt{flaw}$ ve $\mathtt{lawn}$ için $L = 3$ ve $d_{ID} = 2$.
:::

::: solution exr:ms-hamming-perfect
1. $x_1$ yalnızca $s_1$ içinde, $x_2$ yalnızca $s_2$ içinde ve $x_4$ yalnızca $s_3$ içinde görünür, bu yüzden denklemler onları $x_3$, $x_5$, $x_6$ ve $x_7$'den belirler.
2. $c \oplus c'$ için her $s_j$, $c$ ve $c'$ için olanların 2 modülünde toplamıdır. @exr:ms-hamming-practice alıştırmasından, $d_H(c, c')$, $c \oplus c'$ içindeki 1'lerin sayısıdır ve $d_H(c, \mathtt{0000000})$, $c$ içindeki 1'lerin sayısıdır.
3. Yalnızca $i$ yerindeki bir 1, $s_1 + 2s_2 + 4s_3 = i \ne 0$ verir. $i \ne j$ yerlerindeki iki 1, $i$ ve $j$'nin 2 modülünde toplanmış ikili basamaklarını verir ve bu sıfır değildir. $\mathtt{1110000}$ kelimesi $C$ içindedir.
4. $16 \cdot (1 + 7) = 2^7$ ve ayrık 16 $S_c$ kümesinin birlikte 128 kelimesi vardır.
5. $i$ yerindeki biti ters çevirmek, $(s_1, s_2, s_3)$'e $i$'nin ikili basamaklarını ekler. $\mathtt{1111010}$ için $(s_1, s_2, s_3) = (0, 1, 0)$, bu yüzden $i = 2$ ve kod kelimesi $\mathtt{1011010}$'dır.
:::

::: hint exr:ms-kuratowski
1. @prop:ms-reverse-triangle gereğince $|d(z, x) - d(z, a)| \le d(x, a)$.
2. $|f_x(z) - f_y(z)| = |d(z, x) - d(z, y)| \le d(x, y)$ ve eşitlik $z = y$ noktasındadır.
3. Madde 1 ve madde 2.
4. $a$ olmadan aynı akıl yürütme.
5. $X = \{x_1, \dots, x_n\}$ için $B(X)$, $d_\infty$ ile $\mathbb{R}^n$'dir ve madde 4, $x$'i $(d(x_1, x), \dots, d(x_n, x))$'e gönderir.
:::

::: hint exr:ms-ostrowski
1. $\lVert 1 \rVert^2 = \lVert 1 \rVert \ne 0$ ifadesi $\lVert 1 \rVert = 1$ verir ve $\lVert -1 \rVert^2 = \lVert 1 \rVert$. Sonra üçgen eşitsizliği ile $\lVert n \rVert \le n \lVert 1 \rVert$ ve $\lVert a/b \rVert = \lVert a \rVert / \lVert b \rVert$.
2. $m^k = \sum_{i=0}^{L} a_i n^i$ yazın; burada basamaklar $0 \le a_i < n$ ve $n^L \le m^k$, bu yüzden $L \le k \log m / \log n$. Sonra $\lVert m \rVert^k \le \sum_i \lVert a_i \rVert \lVert n \rVert^i \le (L + 1)\, n \max(1, \lVert n \rVert)^L$. $(1 + k \log m / \log n)\, n$'nin $k$'inci dereceden kökü 1'e yakınsar.
3. $m = n_0$ ile madde 2, $1 < \lVert n_0 \rVert \le \max(1, \lVert n \rVert)^{\log n_0 / \log n}$ verir, bu yüzden $\lVert n \rVert > 1$. Sonra madde 2, $\lVert m \rVert^{1/\log m} \le \lVert n \rVert^{1/\log n}$ verir ve $m$ ile $n$'nin yerlerini değiştirmek eşitliği verir. Ortak değere $\alpha > 0$ için $e^\alpha$ deyin, bu yüzden $\lVert n \rVert = n^\alpha$. Sonra $2^\alpha = \lVert 1 + 1 \rVert \le 2$.
4. $\lVert x + y \rVert^k \le \sum_{i=0}^{k} \lVert \tbinom{k}{i} \rVert \lVert x \rVert^i \lVert y \rVert^{k-i} \le (k + 1) \max(\lVert x \rVert, \lVert y \rVert)^k$; $k$'inci dereceden kök alın ve $k \to \infty$ yapın. $\lVert n \rVert < 1$ olan tam sayılar toplamlar altında ve tam sayılarla çarpımlar altında kapalıdır ve sıfırdan farklı bir tam sayı içerirler, çünkü aksi hâlde mutlak değer aşikârdır. Bu yüzden bunlar, en küçük pozitif elemanları $p$'nin katlarıdır. $1 < a, b < p$ için $p = ab$ olsaydı $\lVert a \rVert = \lVert b \rVert = 1$ ve $\lVert p \rVert = 1$ olurdu, bu yanlıştır; bu yüzden $p$ asaldır. $p \nmid m$ için $n = p^k m$ yazın: o zaman $\lVert m \rVert = 1$ ve $\lVert n \rVert = \lVert p \rVert^k = |n|_p^\alpha$.
:::
