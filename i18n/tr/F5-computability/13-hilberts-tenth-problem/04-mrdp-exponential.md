---
title: Üs alma Diofant'tır
source: content/F5-computability/13-hilberts-tenth-problem/04-mrdp-exponential.md
source_hash: "bffc18c2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir polinomun derecesi sabittir, bu yüzden en çok girdilerinin sabit bir kuvveti kadar hızlı büyür. $m = n^k$ bağıntısı bunların hepsinden daha hızlı büyür. Buna rağmen Pell dizileri, bir polinom sisteminin bu bağıntıyı ifade etmesini sağlar.

::: definition def:mrdp-exponential-diophantine (Üstel Diofant bağıntısı)
$E$ ve $F$ değişkenlerden ve $\mathbb{N}$ içindeki sabitlerden $+$, $\cdot$ ve $u^v$ ile kurulmak üzere, $R(a) \iff \exists x_1 \cdots \exists x_k \, E(a, x) = F(a, x)$ biçimindeki bir $R \subseteq \mathbb{N}^n$ bağıntısına **üstel Diofant bağıntısı** (exponential Diophantine relation) denir.
:::

::: lean def:mrdp-exponential-diophantine
:::

Her Diofant bağıntısı üstel Diofant bağıntısıdır. Sonraki teorem karşıtını verir: her $u^v$ alt terimini, en içtekinden başlayarak, $w = u^v$ olan yeni bir $w$ bilinmeyeni ile değiştirin ve @prop:mrdp-closure önermesini kullanın.

::: theorem thm:mrdp-exponential (Üs alma Diofant'tır)
$\{ (a, k, y) : a \ge 2, \, k \ge 1, \, y = y_k(a) \}$ bağıntısı ve $\{ (m, n, k) : m = n^k \}$ bağıntısı Diofant'tır. Dolayısıyla her üstel Diofant bağıntısı Diofant'tır.
:::

::: proof
Adım 1. Bütün bilinmeyenler $\mathbb{N}$ üzerinde değişir ve $d = a^2 - 1$ olsun. $a \ge 2$ ve $k \ge 1$ için $y = y_k(a)$ eşitliğinin ancak ve ancak şu denklemleri sağlayan bilinmeyenler varsa geçerli olduğunu gösteririz:
$$ \begin{gathered} x^2 - d y^2 = 1 , \quad u^2 - d v^2 = 1 , \quad s^2 - (b^2 - 1) t^2 = 1 , \quad v = (r + 1) y^2 , \\ b = 1 + 4 p y = a + q u , \quad s = x + c u , \quad t = k + 4 w y , \quad y = k + e . \end{gathered} $$
Denklemleri (1)'den (8)'e kadar bu sırayla yazın. $a \ge 2$ ve $k \ge 1$ kısıtları $a = g + 2$ ve $k = h + 1$ olarak yazılır.

Denklemlerin sağlandığını varsayın. @thm:mrdp-pell-solutions gereğince bazı $i, n, j$ için $(x, y) = (x_i, y_i)$, $(u, v) = (x_n, y_n)$ ve $(s, t) = (x_j(b), y_j(b))$ olur. Burada $x_i$, $x_i(a)$ anlamına gelir; (5)'ten $b \ge a \ge 2$ çıkar. (8)'den $y \ge 1$ olur, dolayısıyla $i \ge 1$. (4)'ten $y_i^2 \mid y_n$ ve $v > 0$ olur, yani $n \ge 1$; @prop:mrdp-congruences önermesinin 4. maddesi $y \mid n$ verir. Böylece $i \le y_i \le n$. (5) ve 1. maddeden $t \equiv j \pmod{4y}$ olur, dolayısıyla (7)'den $j \equiv k \pmod{4y}$. (5) ve 2. maddeden $s \equiv x_j \pmod u$ olur, dolayısıyla (6)'dan $x_j \equiv x_i \pmod{x_n}$. $j$'nin $4n$ modülündeki kalanı $j'$ olsun. O zaman 5. maddeden $x_{j'} \equiv x_j$ olur ve @prop:mrdp-step-down önermesi $j' = i$ ya da $j' = 4n - i$ verir. $4y \mid 4n$ olduğundan $k \equiv \pm i \pmod{4y}$. $1 \le i \le y$ ve $1 \le k \le y$ olduğundan $k \equiv -i$ olamaz ve $k \equiv i$ denkliği $k = i$ olmasını gerektirir. Yani $y = y_k(a)$.

Tersine, $y = y_k(a)$ ve $x = x_k(a)$ olsun. $N = 2ky$, $u = x_N$ ve $v = y_N$ alın. 4. maddenin ispatındaki $y_{kl} \equiv l \, x_k^{l - 1} y_k \pmod{y_k^3}$ denkliği, $l = 2y$ için $y^2 \mid v$ verir. $v \ge 1$ olduğundan $r$ bulunur. Şimdi 1. maddeden $v$ çift sayıdır, dolayısıyla $u^2 = 1 + d v^2$ tek sayıdır. $y \mid v$ ve $\gcd(u, v) = 1$ olduğundan $\gcd(u, y) = 1$. Çin kalan teoremi gereğince $b \equiv 1 \pmod{4y}$ ve $b \equiv a \pmod u$ olan bir $b \ge a$ vardır; bu $p$ ve $q$'yu verir. $s = x_k(b)$ ve $t = y_k(b)$ olsun. O zaman 1. maddeden $t \equiv k \pmod{4y}$ ve $t \ge k$ olur; bu $w$'yi verir. Ayrıca 2. maddeden $s \equiv x \pmod u$ olur ve $x_k(a)$, $a$ ile birlikte büyüdüğünden $s \ge x$; bu $c$'yi verir. Son olarak $e = y - k \ge 0$.

Adım 2. $n, k \ge 1$ olsun; $z = y_{k + 1}(n + 1)$, $a = z + n^2 + 1$ ve $M = 2an - n^2 - 1$ alın. O zaman $n + 1$ tabanı için $(2a - 1)^k \le y_{k + 1}(a)$ sınırından $n^k < (2n + 1)^k \le z < M$ olur. @prop:mrdp-congruences önermesinin 3. maddesi, $m = n \le a$ ile, $x_k(a) - y_k(a)(a - n) \equiv n^k \pmod M$ verir. Dolayısıyla $m = n^k$ eşitliği ancak ve ancak $z = y_{k + 1}(n + 1)$, $a = z + n^2 + 1$, $M = 2an - n^2 - 1$, $x = x_k(a)$, $y = y_k(a)$ eşitliklerini ve şu denklemleri sağlayan $z, a, M, x, y, f, g, h$ varsa geçerlidir:
$$ x + y n + M f = m + y a + M g , \qquad m + h + 1 = M . $$
İkinci denklem $m < M$ olduğunu söyler, birincisi $m \equiv x - y(a - n) \pmod M$ olduğunu söyler; bu $m$'yi belirler. $z = y_{k + 1}(n + 1)$ ve $y = y_k(a)$ bağıntıları Adım 1 gereğince Diofant'tır ve $x = x_k(a)$ için $x^2 - d y^2 = 1$ eklenir. $n = 0$ ya da $k = 0$ durumları şöyledir: $k = 0$ ise $m = 1$, $n = 0 < k$ ise $m = 0$. Bütün durumları @prop:mrdp-closure ile birleştirin.
:::

::: lean thm:mrdp-exponential
:::

Tanıklar çok büyüktür. $a = 2$ ve $k = 2$ için `PellWitness` şu değerleri verir: $y = 4$, $N = 16$, $u = 708\,158\,977$, $b = 10\,622\,384\,657$ ve $s$ sayısı $21$ basamaklıdır. $2^3$ için `PowWitness` şunu verir: $z = 204$, $a = 209$, $M = 831$, $x = 36\,516\,689$, $y = 174\,723$, $f = 0$, $g = 420$ ve $h = 822$.

## Binomlar, faktöriyeller ve çarpımlar

::: proposition prop:mrdp-binomial (Binomlar, faktöriyeller, çarpımlar) {lean="none: the proof is long and is left to a later pass"}
Şu bağıntılar Diofant'tır: $m = \binom{n}{k}$; $m = x!$; $b \ge 1$ için $m = \prod_{k = 1}^{y} (a + b k)$; ve $a \preceq b$, yani $a$'nın ikilik tabandaki her $1$ basamağı $b$'nin de bir $1$ basamağıdır.
:::

::: proof
Binom. $u = 2^n + 1$ olsun. O zaman $(u + 1)^n = \sum_i \binom{n}{i} u^i$ olur ve her $\binom{n}{i} \le 2^n < u$ olduğundan $\binom{n}{k}$, $(u + 1)^n$ sayısının $u$ tabanındaki $k$ numaralı basamağıdır. Dolayısıyla $m = \binom{n}{k}$ eşitliği ancak ve ancak bazı $u, v, w$ için $u = 2^n + 1$, $(u + 1)^n = w u^{k + 1} + m u^k + v$, $v < u^k$ ve $m < u$ ise geçerlidir. Bu bir üstel Diofant bağıntısıdır, dolayısıyla @thm:mrdp-exponential gereğince Diofant'tır.

Faktöriyel. $r > (2x)^{x + 1}$ olsun. O zaman
$$ \frac{r^x}{\binom{r}{x}} = \frac{x!}{\prod_{i < x} (1 - i / r)} \le \frac{x!}{1 - x^2 / r} = x! + \frac{x! \, x^2}{r - x^2} < x! + 1 , $$
burada $\prod_{i < x} (1 - i/r) \ge 1 - x^2 / r$ ve $x \ge 1$ için $x! \, x^2 + x^2 < (2x)^{x + 1}$ kullanıldı. Yani $x! = \lfloor r^x / \binom{r}{x} \rfloor$ olur; başka bir deyişle $r = (2x)^{x + 1} + 1$ ile $m \binom{r}{x} \le r^x < (m + 1) \binom{r}{x}$ olur. Bu $x = 0$ için de geçerlidir.

Çarpım. $M = b (a + b y)^y + 1$ olsun; böylece $\gcd(b, M) = 1$ olur ve $b q \equiv a \pmod M$ olan bir $q$ vardır. O zaman
$$ b^y \, y! \binom{q + y}{y} = \prod_{k = 1}^{y} (b q + b k) \equiv \prod_{k = 1}^{y} (a + b k) \pmod M , $$
ve çarpım $M$'den küçüktür. Dolayısıyla çarpım, $b^y y! \binom{q + y}{y}$ sayısının $M$'ye göre kalanıdır; bu, ilk iki madde gereğince Diofant bir koşuldur.

Maskeleme. Buradaki $a \preceq b$, Bölüm 9'daki $x \le y$ anlamına gelen $x \preceq y$ formülü değildir. Lucas teoremi, $a_i$ ve $b_i$ ikili basamaklar olmak üzere $\binom{b}{a} \equiv \prod_i \binom{b_i}{a_i} \pmod 2$ olduğunu söyler [@lucas1878]. Bu, $(1 + X)^2 \equiv 1 + X^2$ olduğundan $(1 + X)^b \equiv \prod_i (1 + X^{2^i})^{b_i} \pmod 2$ denkliğinden çıkar. $\binom{0}{1}$ çarpanı $0$'dır, diğerleri $1$'dir; dolayısıyla $a \preceq b$ ancak ve ancak $\binom{b}{a}$ tek sayı ise geçerlidir, yani bir $w$ için $\binom{b}{a} = 2w + 1$ olur.
:::

Go paketi üç formülü $n \le 20$, $x \le 12$ ve $a, b, y \le 6$ için doğrudan hesapla karşılaştırarak kontrol eder ve $a \preceq b$ bağıntısını $a, b \le 64$ için bit düzeyindeki testle kontrol eder.

::: check chk:mrdp-exponential
1. Adım 1'de hangi denklem $j \equiv k \pmod{4y}$ olmasını, hangisi $x_j \equiv x_i \pmod u$ olmasını gerektirir?
2. $5 \preceq 13$ doğru mu? $\binom{13}{5} \bmod 2$ değerini hesaplayın.
3. Binom yöntemi için neden $u > 2^n$ gerekir?
:::
