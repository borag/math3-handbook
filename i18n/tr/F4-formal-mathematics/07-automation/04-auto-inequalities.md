---
title: Eşitsizlikler
source: content/F4-formal-mathematics/07-automation/04-auto-inequalities.md
source_hash: "4c5a3dd2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Eşitsizlikler analizin ispatlarını doldurur. Adımların çoğu hipotezleri toplar, pozitif bir sayıyla çarpar ya da bir karenin negatif olmadığını not eder. Bu kısım doğrusal eşitsizlikler için `linarith` taktiğini verir ve onun arkasındaki teoremi ispatlar. Sonra doğrusal olmayan adımlar için `nlinarith`, `positivity` ve `gcongr` taktiklerini verir.

## linarith

`linarith` taktiği, hipotezlerin negatif olmayan katsayılarla toplanmasından çıkan bir hedefi ispatlar. İşte çözümü olmayan bir sistem: $x \ge 1$, $y \ge 1$ ve $x + y \le 1$.

```lean
example (x y : ℝ) (h1 : 1 ≤ x) (h2 : 1 ≤ y) (h3 : x + y ≤ 1) : False := by linarith
```

@fig:auto-linarith-certificate içindeki üç yarı düzlemin ortak noktası yoktur. Üç eşitsizliğin toplamı bunu tek satırda gösterir. Onları $1 - x \le 0$, $1 - y \le 0$ ve $x + y - 1 \le 0$ diye yazın ve toplayın: değişkenler birbirini götürür ve toplam, yanlış olan $1 \le 0$ olur. `trace.linarith` seçeneği, `linarith` taktiğinin tam olarak bunu bulduğunu gösterir. İşte uzun izin ilk ve son satırları:

```text
[linarith] after preprocessing, linarith has 3 facts:
  [1 - x ≤ 0, 1 - y ≤ 0, x + y - 1 ≤ 0]
...
    [linarith] found a contradiction: [(0, 1), (1, 1), (2, 1), (3, 1)]
  [linarith] ✅️  Building final expression
    [linarith]
          -1 + (1 - x) + (1 - y) + (x + y - 1)
        should be both 0 and negative
```

0 numaralı olgu, `linarith` taktiğinin her probleme eklediği $-1 < 0$ olgusudur. 1, 2 ve 3 numaralı olgular hipotezlerdir ve her biri 1 katsayısını alır. $-1 + (1 - x) + (1 - y) + (x + y - 1)$ toplamı `ring` ile $0$ olur, ama aynı zamanda negatiftir, çünkü bir negatif terimle $0$'dan büyük olmayan üç terimin toplamıdır. Bu `False` verir.

::: figure fig:auto-linarith-certificate {fig=f4-auto-linarith-certificate width=0.8}
$x \ge 1$, $y \ge 1$ ve $x + y \le 1$ yarı düzlemleri. İlk ikisi gölgeli çeyrek düzlemde kesişir. Bu çeyrek düzlem $x + y = 2$ doğrusunun üstünde kalır, bu yüzden üçüncü yarı düzlemle kesişmez. Üç eşitsizliğin $1, 1, 1$ katsayılarıyla toplamı, yanlış olan $1 \le 0$ eşitsizliğidir.
:::

`linarith`, bir $t \le c$ hedefini ispatlamak için onun değillemesi olan $t > c$ eşitsizliğini hipotezlere ekler ve aynı yolla bir çelişki arar. Katsayılar, aramanın önemli çıktısıdır.

::: definition def:auto-certificate (Sertifika) {lean="none: a notion about the output of a search, used in many forms"}
Bir önerme için **sertifika** (certificate), bir programın bulduğu ve önermenin ispatının arama yapılmadan hızla kontrol edilebildiği veridir. Çözümü olmayan bir doğrusal eşitsizlik sistemi için sertifika, her eşitsizlik için bir tane olmak üzere negatif olmayan katsayıların listesidir. Eşitsizliklerin bu katsayılarla toplamı, sayılar arasında yanlış bir eşitsizlik olmalıdır.
:::

Sertifika araması uzun ve karmaşık olabilir, ama kontrol bir `ring` çağrısı ve eşitsizliklerin toplanmasıdır. Bu yüzden `linarith` taktiğinin doğru olması gerekmez; yalnızca kontrolün doğru olması gerekir ve kontrolü çekirdek yapar. Mathlib aramaya bir kâhin (oracle) der. Sabitlenmiş sürümde varsayılan kâhin simpleks yöntemini kullanır, `linarith (oracle := .fourierMotzkin)` ise aşağıdaki yöntemi kullanır.

## Farkas lemması

Sistemin çözümü olmadığında neden her zaman bir sertifika vardır? `ℚ` ya da `ℝ` gibi sıralı bir cisim üzerindeki doğrusal eşitsizlikler için bu bir teoremdir. Her eşitsizliği $a \cdot x \le b$ ya da $a \cdot x < b$ biçiminde yazın. Burada $a \in K^n$, $b \in K$ ve $a \cdot x$, $a_j x_j$ terimlerinin toplamıdır.

::: theorem thm:auto-farkas (Farkas)
$K$ sıralı bir cisim olsun ve $x \in K^n$ için $i \in I$ olmak üzere $a_i \cdot x \le b_i$ ile $i \in J$ olmak üzere $a_i \cdot x < b_i$, doğrusal eşitsizliklerden oluşan sonlu bir sistem olsun. Sistemin çözümü, ancak ve ancak $\sum_i \lambda_i a_i = 0$ eşitliğini ve ya $\sum_i \lambda_i b_i < 0$ koşulunu ya da $\sum_i \lambda_i b_i = 0$ ile bir $i \in J$ için $\lambda_i > 0$ koşulunu sağlayan $\lambda_i \ge 0$ ($i \in I \cup J$) sayıları varsa yoktur.
:::

::: lean thm:auto-farkas
:::

$\lambda_i$ katsayıları sertifikadır: bileşim, $c < 0$ olmak üzere $0 \le c$ ya da $0 < 0$ biçimini alır. **Farkas lemması** (Farkas lemma) adı, onun bir biçimini 1902'de ispatlayan Julius Farkas'tan gelir [@farkas1902]. Aşağıdaki ispat, Fourier'nin 1826'da anlattığı [@fourier1826] ve Motzkin'in 1936'da yeniden incelediği [@motzkin1936] bir seferde bir değişkeni yok etme yöntemini kullanır.

$x_n$ değişkenini yok etme şöyle işler. $x_n$'nin katsayısı pozitif olan her eşitsizlik $x_n$ için bir üst sınır, katsayısı negatif olan her eşitsizlik bir alt sınır verir. Bir üst ve bir alt sınırdan oluşan her çift için iki eşitsizliği pozitif sayılarla çarpın ki $x_n$'nin katsayıları birbirinin toplamaya göre tersi olsun, sonra toplayın. Yeni eşitsizlik $x_n$ içermez. Alt sınırın üst sınırdan büyük olmadığını söyler. $x_n$ içermeyen eşitsizlikleri de tutun. @fig:auto-fourier-motzkin, $n = 2$ için bu adımı gösterir: yeni sistem, eski kümenin $x_1$ ekseni üzerindeki gölgesini tarif eder.

::: figure fig:auto-fourier-motzkin {fig=f4-auto-fourier-motzkin width=1.0}
Dört eşitsizlikten $y$'nin yok edilmesi. Solda: düzlemdeki çözüm kümesi, $y$ için iki üst sınır (renkli) ve iki alt sınırla. Sağda: bir üst ve bir alt sınırdan oluşan her çift $y$ içermeyen bir eşitsizlik verir ve bu dördü kümenin $x$ eksenine izdüşümünü tarif eder.
:::

::: proof
Katsayılar varsa çözüm yoktur: bir $x$ çözümü için her eşitsizliği $\lambda_i \ge 0$ ile çarpın ve toplayın. Sol taraf $(\sum_i \lambda_i a_i) \cdot x = 0$ olur, dolayısıyla $0 \le \sum_i \lambda_i b_i$ olur; kesin bir eşitsizliğe ait bir $\lambda_i > 0$ varsa $0 < \sum_i \lambda_i b_i$ olur. İki durum da $\lambda_i$ seçimiyle çelişir.

Karşıtı için $n$ üzerinde tümevarım kullanırız ve biraz daha fazlasını ispatlarız. Aşağıdaki sistemlerin her eşitsizliği, ilk sistemin eşitsizliklerinin negatif olmayan katsayılarla bir bileşimidir. Böyle bir eşitsizlik, ancak ve ancak bileşimde kesin bir eşitsizliğin katsayısı pozitif ise kesindir.

$n = 0$ ise her eşitsizlik $0 \le b_i$ ya da $0 < b_i$ biçimindedir. Sistemin çözümü yoktur, bu yüzden bunlardan biri yanlıştır: $b_i < 0$ ya da $i \in J$ ve $b_i \le 0$. $\lambda_i = 1$ alın, diğer bütün katsayıları $0$ alın.

$n \ge 1$ olsun. Sistemi $a_{i,n} > 0$ olan eşitsizliklerin $P$ kümesine, $a_{i,n} < 0$ olanların $N$ kümesine ve $a_{i,n} = 0$ olanların $Z$ kümesine ayırın. $p \in P$ ve $q \in N$ için, $p$ eşitsizliğinin $(-a_{q,n})$ katı ile $q$ eşitsizliğinin $a_{p,n}$ katının toplamı, $x_n$ için $0$ katsayısına sahiptir. $p$ ya da $q$ kesinse toplam da kesindir. $S'$, bütün çiftler için bu eşitsizliklerden ve $Z$'den oluşan sistem olsun. Yalnızca $x_1, \dots, x_{n-1}$ değişkenlerini içerir.

$S'$ sisteminin çözümü olmadığını gösteririz. $y = (x_1, \dots, x_{n-1})$ değerlerinin $S'$ sistemini sağladığını varsayın. Her $p \in P$, $y$'den hesaplanan bir $u_p$ için $x_n \le u_p$ ya da $x_n < u_p$ üst sınırını verir. Her $q \in N$ bir $\ell_q \le x_n$ ya da $\ell_q < x_n$ alt sınırını verir. $S'$ içindeki $(p, q)$ çiftinin eşitsizliği $\ell_q \le u_p$ der; $p$ ya da $q$ kesinse $\ell_q < u_p$ der. $P$ ve $N$ ikisi de boş değilse $\ell$ en büyük $\ell_q$, $u$ en küçük $u_p$ olsun. O zaman $\ell \le u$ olur. $\ell < u$ ise $K$ bir cisim olduğu için var olan $x_n = (\ell + u)/2$ değerini alın. $\ell = u$ ise bu değere ulaşan hiçbir sınır kesin değildir ve $x_n = \ell$ işe yarar. $N$ boşsa $x_n = u - 1$ alın, $P$ boşsa $x_n = \ell + 1$ alın (ikisi de boşsa $0$). Her durumda $(y, x_n)$ ilk sistemi sağlar, bu bir çelişkidir.

Tümevarımla $S'$ için, teoremin özelliğine sahip $\mu_k \ge 0$ katsayıları vardır. $S'$ sisteminin her $k$ eşitsizliği, $c_{k,i} \ge 0$ katsayılarıyla ilk sistemin bir bileşimidir. $\lambda_i = \sum_k \mu_k c_{k,i} \ge 0$ olsun. $\lambda_i$ ile bileşim, $S'$ sisteminin $\mu_k$ ile bileşimidir. Bu bileşimin $x_1, \dots, x_{n-1}$ katsayıları $\mu_k$ seçimi gereği $0$'dır; $x_n$ katsayısı da $0$'dır, çünkü $S'$ içindeki her eşitsizliğin orada katsayısı $0$'dır. Sağ tarafı aynıdır. Sağ taraf $0$ ise $S'$ içinde $\mu_k > 0$ olan kesin bir $k$ eşitsizliği vardır ve bu eşitsizlik, ilk sistemin kesin bir $i$ eşitsizliği üzerinde pozitif bir katsayıya sahiptir, dolayısıyla $\lambda_i > 0$ olur.
:::

İspat bir algoritmadır. Ayrıca `linarith` taktiğinin sıralı cisimler üzerinde neden tam olduğunu da gösterir: hipotezlerin ve değillenmiş hedefin ortak çözümü yoksa bir sertifika vardır ve kâhin bir tane bulur. `ℤ` ve `ℕ` üzerinde bu başarısız olur. $0 < 2x$ ve $2x < 2$ sisteminin rasyonel çözümü $x = 1/2$ vardır ama tam sayı çözümü yoktur, bu yüzden `linarith` bunda başarısız olur. Kısım 7.2'deki `omega` bunu ispatlar.

::: algorithm alg:auto-fourier-motzkin (Fourier ve Motzkin'in yok etme yöntemi, sertifikayla)
1. girdi: $n$ değişkenli $m$ eşitsizlik; $i$ eşitsizliğine $e_i$ katsayı vektörünü verin
2. $j = 1, \dots, n$ için:
3. | eşitsizlikleri $x_j$ katsayısının işaretine göre $P$, $N$ ve $Z$ olarak ayırın
4. | sistemi $Z$ ile ve her $p \in P$, $q \in N$ için $(-a_{q,j})\,p + a_{p,j}\,q$ toplamıyla değiştirin; katsayı vektörleri de aynı biçimde toplanır
5. $b < 0$ olmak üzere $0 \le b$ biçimindeki ya da $b \le 0$ olmak üzere $0 < b$ biçimindeki her eşitsizlik için:
6. | katsayı vektörünü döndürün: sistemin çözümü yoktur
7. “bir çözüm vardır” cevabını döndürün
:::

`examples/F4/fm` programı bunu kesin rasyonel sayılar `big.Rat` üzerinde uygular ve ispattaki $x_n$ seçimini de içerir; bu seçim, çözüm varsa onu verir. `Check` fonksiyonu bir sertifikayı test eder ve onu bulan koda güvenmez:

```go file=examples/F4/fm/fm.go region=check
// Check tests a certificate without trusting the code that found it: the
// multipliers are nonnegative, the combination of the left sides is zero,
// and the combination of the right sides is negative, or zero with a
// strict inequality in the combination.
func Check(sys []Ineq, n int, cert []*big.Rat) bool {
    if len(cert) != len(sys) {
        return false
    }
    sum := make([]*big.Rat, n)
    for k := range sum {
        sum[k] = rat(0)
    }
    b, strict := rat(0), false
    for i, q := range sys {
        if cert[i].Sign() < 0 {
            return false
        }
        for k := range n {
            sum[k].Add(sum[k], new(big.Rat).Mul(cert[i], q.A[k]))
        }
        b.Add(b, new(big.Rat).Mul(cert[i], q.B))
        strict = strict || q.Strict && cert[i].Sign() > 0
    }
    for k := range n {
        if sum[k].Sign() != 0 {
            return false
        }
    }
    return b.Sign() < 0 || b.Sign() == 0 && strict
}
```

@fig:auto-linarith-certificate içindeki sistemde program, `linarith` taktiğinin yaptığı gibi $(1, 1, 1)$ katsayılarını döndürür. $x + y \le 1$ yerine $x + y \le 3$ ile $(5/4, 3/2)$ çözümünü döndürür. Test, en çok üç değişkenli ve en çok beş eşitsizlikli 2000 rastgele sistem çalıştırır. 510 tanesinin çözümü yoktur ve her cevap `Check` testinden geçti.

Yok etmenin bir maliyeti vardır. $m/2$ üst ve $m/2$ alt sınırla bir adım $m^2/4$ eşitsizlik verir ve sonraki adım yine kare alır. Üç değişkenli bir testte 16 eşitsizlik önce 64, sonra 477, sonra 40 901 oldu. Mathlib'in varsayılan olarak doğrusal programlama yöntemi olan simpleks yöntemini kullanmasının nedeni bu büyümedir.

## nlinarith

Birçok eşitsizlik hipotezlerin çarpımını ister. $0 \le a \le b$ koşulundan $a^2 \le b^2$ çıkar, ama `linarith` $a^2$ ve $b^2$ ifadelerini atom olarak görür ve başarısız olur:

```text
example (a b : ℝ) (ha : 0 ≤ a) (hab : a ≤ b) : a ^ 2 ≤ b ^ 2 := by linarith
error: linarith failed to find a contradiction
a b : ℝ
ha : 0 ≤ a
hab : a ≤ b
a✝ : b ^ 2 < a ^ 2
⊢ False
failed
```

`nlinarith` taktiği önce hipotezleri ikişer ikişer çarpar ve çarpımları listeye ekler. Burada $(b - a) \cdot a \ge 0$ ve $(b - a)(b - a) \ge 0$, değillenmiş hedefle birlikte $a^2$, $ab$ ve $b^2$ atomlarında doğrusal bir sertifika verir. Çoğu zaman doğru çarpımı bir ipucu olarak vermeniz gerekir:

```lean
example (a b : ℝ) (ha : 0 ≤ a) (hab : a ≤ b) : a ^ 2 ≤ b ^ 2 := by nlinarith
example (a b : ℝ) : 2 * a * b ≤ a ^ 2 + b ^ 2 := by nlinarith [sq_nonneg (a - b)]
```

`sq_nonneg (a - b)` ipucu olmadan ikinci hedef başarısız olur, çünkü çarpılacak hipotez yoktur. İpucuyla hedef atomlarda doğrusaldır: $(a - b)^2 \ge 0$ eşitsizliği $a^2 - 2ab + b^2 \ge 0$ demektir.

## positivity

`positivity` taktiği `0 < e`, `0 ≤ e` ve `e ≠ 0` biçimindeki hedefleri ispatlar. $e$ ifadesinin sözdizimi ağacında, @fig:auto-positivity-tree içindeki gibi yapraklardan yukarı doğru yürür ve her düğüme çocuklarının işaretlerinden bir işaret verir. Örneğin bir kare $\ge 0$, bir üstel $> 0$, bir pozitif ile bir negatif olmayan terimin toplamı $> 0$ olur ve böyle devam eder.

::: figure fig:auto-positivity-tree {fig=f4-auto-positivity-tree width=0.9}
$x^2 + |x| + e^y + 1$ ifadesinin ağacı ve `positivity` taktiğinin her düğüme verdiği işaret. Yapraklar bir değişken (işaretsiz) ve $1 > 0$ sabitidir. Kare, mutlak değer ve üstel, biçimlerinden bir işaret alır. Her toplam, diğer terim $\ge 0$ olduğunda terimlerinin daha güçlü işaretini alır.
:::

```lean
example (x y : ℝ) : 0 < x ^ 2 + |x| + Real.exp y + 1 := by positivity
example (x : ℝ) (hx : 0 < x) : 0 < x ^ 2 + x / 3 + Real.sqrt x := by positivity
```

Bir değişken işaretini yalnızca `hx` gibi bir hipotezden alır. `positivity` aritmetik yapmaz: `0 < x - 1 + 2` hedefinde başarısız olur, çünkü `x - 1` ifadesinin işareti yoktur. (Burada hedef $x = -2$ için yanlıştır, ama `positivity` bu türden doğru hedeflerde de başarısız olur; örneğin `0 < x` hipoteziyle `0 < x - 1 + 2` hedefinde.) `0 < x ^ 2` hedefinde `failed to prove strict positivity, but it would be possible to prove nonnegativity if desired` şeklinde dürüst bir iletiyle başarısız olur. `x ≠ 0` hipoteziyle başarılı olur.

## gcongr

Aynı biçimdeki iki ifadeyi karşılaştırmak için farklı oldukları parçaları karşılaştırın. `gcongr` taktiği bunu yapar: iki tarafı eşleştirir ve farklı olan parçaların karşılaştırmalarını, ayrıca bir çarpanın işareti gibi yan koşulları hedef olarak bırakır. Bu hedefleri, yapabildiğinde hipotezlerden kapatır.

```lean
example (a b c : ℝ) (h : a ≤ b) (hc : 0 ≤ c) : a * c ≤ b * c := by gcongr
example (a b : ℝ) (h : a ≤ b) : Real.exp a + 1 ≤ Real.exp b + 1 := by gcongr
example (x : ℝ) (hx : 0 < x) (h1 : x < 1) : x ^ 2 < 1 := by
  calc x ^ 2 < 1 ^ 2 := by gcongr
    _ = 1 := one_pow 2
```

`hc` olmadan ilk örnek, `gcongr` taktiğinin ispatlayamadığı `0 ≤ c` hedefini bırakır. Bu doğrudur, çünkü $a \le b$ koşulu negatif $c$ için $ac \le bc$ sonucunu vermez. `bound` taktiği, `gcongr`, `positivity` ve Kısım 7.5'teki `aesop` ile bir aramayı birleştirir. Örneğin $0 \le x \le y$ koşulundan $x^n \le y^n$ sonucunu ispatlar.

::: check chk:auto-inequalities
1. $x \le 2$, $y \le 3$, $x + y \ge 6$ için elle bir sertifika bulun.
2. `ℝ` üzerinde `linarith`, $x + 2y \le 4$ ve $3x - y \le 2$ hipotezlerinden `x ≤ 8 / 7` sonucunu ispatlar ama `x ≤ 1` sonucunu ispatlamaz. `x ≤ 1` için neden hiçbir sertifika olamaz? Bunu gösteren noktayı verin.
3. `positivity` neden `0 < x ^ 2` hedefinde başarısız olur ama `0 < x ^ 2 + 1` hedefinde başarılı olur?
:::
