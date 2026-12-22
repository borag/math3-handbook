---
title: Çözümler
source: content/F5-computability/13-hilberts-tenth-problem/solutions.md
source_hash: "f93f096e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:mrdp-problem
1. $a = 2x$ ve $a = 3x + 1$.
2. $a \ne b$ ancak ve ancak bir $x$ için $(a - b)^2 = x + 1$ ise geçerlidir.
3. $x_1 + 2$ yerine $x_1$ alınırsa $x_1 = 1$ değeri $a = x_2 + 2$ verirdi. Bu da asallar dâhil $2$'den itibaren her sayıdır.
:::

::: answer chk:mrdp-goal
1. Hayır. $K$ h.s. olduğundan @thm:mrdp-mrdp gereğince Diofant kümesidir. Ama $\overline{K}$ h.s. değildir (@prop:cenum-k-ce), bu yüzden @thm:mrdp-ce gereğince Diofant kümesi değildir.
2. Bu çarpan olmazsa $1 - p^2$ ifadesinin pozitif değerleri yalnızca $1$ olur. $a$ çarpanı, $p(a, x) = 0$ olan yerde değerin $a$ olmasını sağlar.
3. $\mathbb{Z}$ üzerinde bir yöntem, @sec:mrdp-problem kısmındaki dört kare yerine koymasıyla $\mathbb{N}$ üzerinde de bir yöntem verirdi. $\mathbb{N}$ üzerinde ise böyle bir yöntem yoktur.
:::

::: answer chk:mrdp-pell
1. $x_3(3) = 99$ ve $y_3(3) = 35$, ve $99^2 - 8 \cdot 35^2 = 9801 - 9800 = 1$.
2. $a - 1 = 4$ ile 1. maddeden $y_{10}(5) \equiv 10 \equiv 2 \pmod 4$.
3. $i = 0$ için sağlanmaz: $a = 2$ ve $n = 1$ ile $x_0 \equiv x_2 \pmod{x_1}$ olur ve $2$ ne $0$ ne de $4$'tür.
:::

::: answer chk:mrdp-exponential
1. \(7) denklemi: (5)'teki $b \equiv 1 \pmod{4y}$ koşulundan $t \equiv j \pmod{4y}$ çıkar. (6) denklemi: (5)'teki $b \equiv a \pmod u$ koşulundan $s \equiv x_j \pmod u$ çıkar.
2. Evet: $5 = 101_2$ ve $13 = 1101_2$. Gerçekten de $\binom{13}{5} = 1287$ tek sayıdır.
3. $\binom{n}{i}$ basamakları tabandan küçük olmalıdır, yoksa elde onları karıştırır ve bu sayılar $2^n$'ye kadar çıkabilir.
:::

::: answer chk:mrdp-bounded
1. $Q$'dan küçük ya da eşit her $p$ asalı $Q! = t$ sayısını böler ve hiçbir asal hem $t$'yi hem $1 + kt$'yi bölmez.
2. $288 = 15 \cdot 19 + 3$.
3. $u$'yu aşan ve $|P|$'yi bütün tanıklarda sınırlayan bir $Q$ gerekir. Böylece her $p > Q$ için kalanlar $x_i \le u$ olan tanıklar olur. $u$ olmadan böyle bir $Q$ yoktur. Sonra @cor:mrdp-bounded, $u$'yu bir bilinmeyen yaparak sınırı kaldırır.
:::

::: answer chk:mrdp-theorem
1. $\forall z < t \, \psi$ durumu, @cor:mrdp-bounded yoluyla.
2. $L_1$'in basamakları $1, 0, 0, 1, 0, 0, 1, 0$ ve $M_1$'in basamakları $1, 0, 0, 1, 0, 0, 0, 0$'dır.
3. Hiçbir komutun değiştirmediği bir yazmaç bütün çalışma boyunca $0$ tutar, bu yüzden $\mathrm{dec}(z, n + 1)$ her zaman $n + 1$'e atlar.
:::

## Alıştırmalar

::: solution exr:mrdp-odd-composites
$a = (2x + 3)(2y + 3)$: iki çarpan da tek sayıdır ve en az $3$'tür. Her bileşik tek sayının böyle bir çarpanlara ayrılışı vardır.
:::

::: solution exr:mrdp-order
$x \le y$, $\exists w \, (x + w = y)$ demektir. O zaman $z = \max(x, y)$, $(z = x \wedge y \le x) \vee (z = y \wedge x \le y)$ olur. $\min$ için aynısı $\le$ ters çevrilerek yapılır. @prop:mrdp-closure kullanın.
:::

::: solution exr:mrdp-descent
Adım, $(x, y) \mapsto (2x - 3y, 2y - x)$ dönüşümüdür. Sırayla $(26, 15)$, $(7, 4)$, $(2, 1)$, $(1, 0)$ verir. Bu dört adımdır, yani $(97, 56) = (x_4(2), y_4(2))$.
:::

::: solution exr:mrdp-coprime
$a, b \ge 1$ için $\gcd(a, b) = 1$ ancak ve ancak bir $x, y \in \mathbb{N}$ için $a x = b y + 1$ ise geçerlidir. $\gcd(a, b) = 1$ ise $a x \equiv 1 \pmod b$ olacak şekilde $x \ge 1$ alın. Tersine, bir ortak bölen $1$'i böler. $\gcd(a, 0) = a$ olduğundan küme $\{ (a, b) : \exists x \, \exists y \, a x = b y + 1 \} \cup \{ (0, 1) \}$ olur ve denklem $(1, 0)$ ikilisini de kapsar.
:::

::: solution exr:mrdp-not-divides
$x \nmid y$ ancak ve ancak $x = 0$ ve $y \ge 1$ ise ya da $1 \le r < x$ olmak üzere $y = q x + r$ ise geçerlidir. İki parça da Diofant'tır; $r = s + 1$ ve $r + w + 1 = x$ yazılır. Birleşimleri de Diofant'tır.
:::

::: solution exr:mrdp-double
$m = n$ ile $x_{2n} = x_n^2 + d y_n^2 = 2 x_n^2 - 1$ olur ($d y_n^2 = x_n^2 - 1$ olduğundan) ve $y_{2n} = 2 x_n y_n$. Böylece $x_6(2) = 2 \cdot 676 - 1 = 1351$ ve $y_6(2) = 2 \cdot 26 \cdot 15 = 780$.
:::

::: solution exr:mrdp-mod-a
$x_{n + 1} = 2a x_n - x_{n - 1}$ ile $n$ üzerinde tümevarım. $a - 1$ modülünde $2a \equiv 2$ ve $x_0 = 1$, $x_1 = a \equiv 1$, ve $2 - 1 = 1$. $a + 1$ modülünde $2a \equiv -2$ ve $x_1 = a \equiv -1$, ve $-2 (-1)^n - (-1)^{n - 1} = (-1)^{n + 1}$.
:::

::: solution exr:mrdp-power-two
$a$ ancak ve ancak $a = 0$ ise ya da $a$, $3$ veya daha büyük bir tek sayıya bölünüyorsa $2$'nin bir kuvveti değildir. Bu yüzden küme $\{ 0 \} \cup \{ (2x + 3)(y + 1) : x, y \in \mathbb{N} \}$ olur ve iki Diofant kümesinin birleşimidir. $2$'nin kuvvetleri $\{ a : \exists k \, a = 2^k \}$ kümesidir; @thm:mrdp-exponential ve @prop:mrdp-closure gereğince Diofant'tır.
:::

::: solution exr:mrdp-primes-bounded
$p$ ancak ve ancak $p \ge 2$ ve $\forall k \le p \, (k \le 1 \vee k = p \vee k \nmid p)$ ise asaldır. Parantez içindeki bağıntı @exr:mrdp-not-divides ve @prop:mrdp-closure gereğince Diofant'tır. $y = p$ ile @cor:mrdp-bounded bütün bağıntıyı Diofant yapar.
:::

::: solution exr:mrdp-register-small
Çalışma $(1; 0, 3)$, $(2; 0, 2)$'dir, yani $s = 1$. $B/2 > 2$ ve $B/2 > 3 + 1$ gerekir, bu yüzden $K = 4$ ve $B = 16$. Sonra $I = 17$, $R_1 = 3 + 2 \cdot 16 = 35$, $Z_1 = 17$, $L_1 = 1$, $L_2 = 16$, $M_1 = 1$ ve $X_1 = 16$. $R_1$ için (9) koşulu $35 + 16 = 51 \equiv 3 + 16 \cdot 35 = 563 \pmod{256}$ olur ve sağlanır. `TestRegisterSmall` bu sayıları kontrol eder.
:::

::: solution exr:mrdp-pell-units
$y \ge 1$ ise $x^2 = 1 + d y^2 \ge a^2$ olur, yani $x + y \sqrt{d} \ge \varepsilon$. $\alpha = x + y \sqrt{d} \ge 1$ olsun ve $\varepsilon^n \le \alpha < \varepsilon^{n + 1}$ olacak şekilde $n$ seçin. O zaman $\beta = \alpha (a - \sqrt{d})^n = r + s \sqrt{d}$ olur; $r, s$ tam sayıdır, $r^2 - d s^2 = 1$ ve $1 \le \beta < \varepsilon$. Tersi $r - s \sqrt{d}$, $(0, 1]$ aralığındadır, bu yüzden $r > 0$ ve $s \ge 0$. İlk iddia gereğince $(r, s) = (1, 0)$, yani $\alpha = \varepsilon^n$.
:::

::: solution exr:mrdp-gcd-y
$m = 0$ ya da $n = 0$ ise iddia açıktır, çünkü $y_0 = 0$. $g = \gcd(m, n)$ olsun. @prop:mrdp-congruences önermesinin 4. maddesi gereğince $y_g$, $y_m$ ve $y_n$'yi böler. Tersine $u, v \in \mathbb{N}$ ile $u m = v n + g$ yazın. O zaman $y_{um} = x_g y_{vn} + x_{vn} y_g$. $y_m$ ve $y_n$'nin bir ortak böleni $c$, $y_{um}$ ve $y_{vn}$'yi böler, dolayısıyla $x_{vn} y_g$'yi böler. $\gcd(x_{vn}, y_{vn}) = 1$ olduğundan $c \mid y_g$.
:::

::: solution exr:mrdp-infinitely-many
$p(x_1, \dots, x_k)$ verilsin; onu $z$'nin yer almadığı, $x_1, \dots, x_k, z$ değişkenlerinde bir polinom olarak düşünün. Bu polinomun $\mathbb{N}^{k + 1}$ içinde ancak ve ancak $p$'nin $\mathbb{N}^k$ içinde bir sıfırı varsa sonsuz çok sıfırı vardır. Bu yüzden yeni soru için bir algoritma Hilbert'in problemini çözerdi. Bu, @thm:mrdp-tenth ile çelişir.
:::

::: solution exr:mrdp-positive
$p(x_1, \dots, x_k) = 0$ denkleminin $\mathbb{N}$ içinde, ancak ve ancak $p(x_1 - 1, \dots, x_k - 1) = 0$ denkleminin pozitif tam sayılarda bir çözümü varsa bir çözümü vardır. Pozitif tam sayılar için bir algoritma, problemi $\mathbb{N}$ üzerinde çözerdi. Bu, @thm:mrdp-tenth ile çelişir.
:::

::: solution exr:mrdp-matiyasevich1970
Özdeşlik $n = 0$ için doğrudur ve $n + 1$ için değer $F_{n + 2} F_n - F_{n + 1}^2$'dir. Bu, $n$ için değerin eksilisine eşittir. Çözümler için $y$ üzerinde tümevarım kullanın. $y \le 1$ ise çözümler $(0, 1)$ ve $(1, 1)$'dir. $y \ge 2$ ise $1 \le x < y$ olur ve $y > 2x$ olsaydı $y(y - x) - x^2 > x^2 \ge 1$ çıkardı. Bu yüzden $(y - x, x)$, $y - x \le x < y$ olan bir çözümdür ve $(F_n, F_{n + 1})$'e eşittir, dolayısıyla $(x, y) = (F_{n + 1}, F_{n + 2})$.

$Q = \left(\begin{smallmatrix} 1 & 1 \\ 1 & 0 \end{smallmatrix}\right)$ ile $Q^n = F_n Q + F_{n - 1} \mathrm{Id}$, dolayısıyla $Q^{nl} \equiv F_{n - 1}^l \mathrm{Id} + l F_{n - 1}^{l - 1} F_n Q \pmod{F_n^2}$ ve $F_{nl} \equiv l F_{n - 1}^{l - 1} F_n$. @prop:mrdp-congruences önermesinin 4. maddesindeki gibi, $n \ge 3$ için $F_n \mid F_m$ iken $m = nl$ olur. $0 \le r < n$ olmak üzere $m = qn + r$ yazın. $q \ge 1$ ise toplam formülü $F_{i + j} = F_i F_{j + 1} + F_{i - 1} F_j$ şunu verir: $F_m = F_{qn} F_{r + 1} + F_{qn - 1} F_r$. Burada $F_n \mid F_{qn}$ ve özdeşlik gereğince $\gcd(F_{qn}, F_{qn - 1}) = 1$, dolayısıyla $F_n \mid F_r$. Bu $q = 0$ için de geçerlidir ve $F_r < F_n$ olduğundan $r = 0$ olur. Sonra $F_n^2 \mid F_m$ iken $F_n \mid l F_{n - 1}^{l - 1}$ çıkar, yani $F_n \mid l$.
:::

::: solution exr:mrdp-davis1973
$1 < r < p$ olmak üzere $p = rs$ ise $r \mid (p - 1)!$ olur. $p$ asal ise $(p - 1)!$'in hiçbir çarpanı $p$ ile bölünmez. Bu yüzden $p$ ancak ve ancak $p \ge 2$, $m = (p - 1)!$ ve $\gcd(m, p) = 1$ ise asaldır. Bu koşul @prop:mrdp-binomial ve @exr:mrdp-coprime gereğince Diofant'tır. İkiz asallar, $p$ ve $p + 2$ asal olan $p$'lerdir; bu bir tümel evetlemedir. Bu kümenin sonsuz olup olmadığı $\forall n \, \exists p > n$ biçiminde bir önermedir, bir çözülebilirlik sorusu değildir ve @exr:mrdp-infinitely-many gereğince böyle soruları karara bağlayan genel bir yöntem yoktur.
:::

::: solution exr:mrdp-compute
1. `CheckPell` hiçbir hata bulmaz. Denklemi, sınırları, toplam formüllerini ve @prop:mrdp-congruences önermesinin 1, 3 ve 4. maddelerini $50$'ye kadar her indis için, madde 5'i ve @prop:mrdp-step-down önermesini ise $m \le 12$ için $x_m$ modülünde kontrol eder.
2. `Check` her çift girdi için geçer ve $s = 3x/2 + 1$ olur: iki azaltmalık her tur üç adım sürer ve 1. satırdaki son test bir adım sürer.
3. $R_1$ için (9) koşulu sağlanmaz, çünkü basamaklar artık çalışmayı izlemez.
:::

::: solution exr:mrdp-lean
```lean
import Mathlib.NumberTheory.PellMatiyasevic

example : (26 : ℤ) ^ 2 - 3 * 15 ^ 2 = 1 := by norm_num

example (n : ℕ) :
    Pell.xn (by norm_num : 1 < 2) n * Pell.xn (by norm_num : 1 < 2) n
      - 3 * Pell.yn (by norm_num : 1 < 2) n * Pell.yn (by norm_num : 1 < 2) n = 1 :=
  Pell.pell_eq (by norm_num : 1 < 2) n
```

Mathlib'de `Pell.pell_eq`, $\mathbb{N}$ içinde $x_n^2 - (a \cdot a - 1) y_n^2 = 1$ eşitliğini söyler ve $a = 2$ için $2 \cdot 2 - 1$ çarpanı hesapla $3$'e iner. Bu, @def:mrdp-pell-sequence tanımındaki özdeşliktir ve $(26, 15)$, $n = 3$ için ikilidir.
:::
