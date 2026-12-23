---
title: "İlkel özyinelemeli yüklemler"
source: content/F5-computability/03-primitive-recursion/03-prec-predicates.md
source_hash: "af1d6c44"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

“$x$ asal mı?” gibi bir test, $0$ ve $1$ değerlerini alan bir fonksiyondur. Bölüm 1, gösterge fonksiyonu hesaplanabilir olan bir kümeye karar verilebilir demişti (@def:rgm-decidable). Bu kısım hangi testlerin ilkel özyinelemeli olduğunu sorar ve sayı teorisinin olağan testlerinin, sınırlı bir arama biçimiyle birlikte, ilkel özyinelemeli olduğunu bulur.

::: definition def:prec-bounded-minimization (İlkel özyinelemeli yüklem, sınırlı minimizasyon)
$\chi_P(x) = 1$ ($P(x)$ sağlandığında) ve $\chi_P(x) = 0$ (aksi hâlde) olmak üzere, gösterge fonksiyonu $\chi_P$ ilkel özyinelemeli olan $P \subseteq \mathbb{N}^k$ yüklemine **ilkel özyinelemeli yüklem** (primitive recursive predicate) denir.

Bir $P \subseteq \mathbb{N}^{k + 1}$ yüklemi için, $x$ ve $z$ olmak üzere $k + 1$ argümanlı şu fonksiyona $P$'nin **sınırlı minimizasyon**u (bounded minimization) denir:
$$ \mu y \le z \, [P(x, y)] = \begin{cases} \text{şu koşulu sağlayan en küçük } y \le z \text{: } P(x, y) & \text{böyle bir sayı varsa,} \\ z + 1 & \text{aksi hâlde,} \end{cases} $$
:::

::: lean def:prec-bounded-minimization
:::

Sınırlı minimizasyon en geç $z$'de duran bir aramadır, bu yüzden her zaman bir değeri vardır. $z + 1$ değeri aramanın başarısız olduğunu bildirir. Bölüm 4 sınırı kaldırır ve o zaman bir arama sonsuza kadar sürebilir.

## Kapanış kuralları

::: theorem thm:prec-closure (Kapanış kuralları) {lean="none: the proof is long and is left to a later pass"}
$f \colon \mathbb{N}^{k + 1} \to \mathbb{N}$ ve $b \colon \mathbb{N}^k \to \mathbb{N}$ ilkel özyinelemeli fonksiyonlar, $P, Q$ da ilkel özyinelemeli yüklemler olsun.

1. $\sum_{y < z} f(x, y)$ sınırlı toplamı ve $\prod_{y < z} f(x, y)$ sınırlı çarpımı, $x$ ve $z$'nin ilkel özyinelemeli fonksiyonlarıdır.
2. $\neg P$, $P \wedge Q$ ve $P \vee Q$ yüklemleri ile $x = y$, $x < y$ ve $x \le y$ bağıntıları ilkel özyinelemelidir.
3. $x$ ve $z$'nin $\exists y < z \, P(x, y)$ ve $\forall y < z \, P(x, y)$ yüklemleri ilkel özyinelemelidir, $y \le z$ ile kurulan biçimler de öyledir.
4. Durumlarla tanım: $P_1, \dots, P_n \subseteq \mathbb{N}^k$ ilkel özyinelemeli yüklemler olsun ve her $x$ bunlardan tek birini sağlasın; $f_1, \dots, f_n$ de ilkel özyinelemeli olsun. $P_i(x)$ sağlandığında $f_i(x)$'e eşit olan fonksiyon ilkel özyinelemelidir.
5. $\mu y \le z \, [P(x, y)]$ sınırlı minimizasyonu ilkel özyinelemelidir, $x \mapsto \mu y \le b(x) \, [P(x, y)]$ de öyledir.
:::

::: proof
1. $s(x, z) = \sum_{y < z} f(x, y)$ olsun. O zaman $s(x, 0) = 0$ ve $s(x, z + 1) = s(x, z) + f(x, z)$ olur, bu bir ilkel özyinelemedir. Çarpım da aynıdır: başlangıçta $1$, adımda bir çarpım vardır.
2. $\chi_{\neg P} = 1 \mathbin{\dot -} \chi_P$, $\chi_{P \wedge Q} = \chi_P \cdot \chi_Q$ ve $P \vee Q$, $\neg(\neg P \wedge \neg Q)$'dur. $x = y$ bağıntısının göstergesi $\overline{\operatorname{sg}}(|x - y|)$, $x < y$ bağıntısının göstergesi $\operatorname{sg}(y \mathbin{\dot -} x)$'dir ve $x \le y$, $x < y \vee x = y$'dir. Bunların hepsi @prop:prec-arithmetic içindeki fonksiyonların bileşkeleridir.
3. $\exists y < z \, P(x, y)$ yükleminin göstergesi $\operatorname{sg}\bigl(\sum_{y < z} \chi_P(x, y)\bigr)$, $\forall y < z \, P(x, y)$ yükleminin göstergesi $\prod_{y < z} \chi_P(x, y)$'dir. $y \le z$ için $z$ yerine $z + 1$ yazın.
4. Fonksiyon $\sum_{i = 1}^{n} f_i(x) \cdot \chi_{P_i}(x)$'tir, çünkü $\chi_{P_i}(x)$, $P_i(x)$'i sağlayan tek $i$ için $1$, diğerleri için $0$'dır.
5. Şunu iddia ediyoruz:
$$ \mu y \le z \, [P(x, y)] = \sum_{w \le z} \prod_{y \le w} \bigl(1 \mathbin{\dot -} \chi_P(x, y)\bigr). $$ {#eq:prec-mu-sum}
$w$ için çarpım, $P(x, y)$'i sağlayan hiçbir $y \le w$ yoksa $1$, aksi hâlde $0$'dır. $y_0$, $P(x, y)$'i sağlayan en küçük $y \le z$ ise çarpım ancak ve ancak $w < y_0$ ise $1$ olur, dolayısıyla toplam $y_0$'dır. Böyle bir $y$ yoksa her çarpım $1$'dir ve toplam $z + 1$'dir. 1. ve 2. maddeler gereğince sağ taraf ilkel özyinelemelidir. $b(x)$ sınırı için $b$ ile bileşke alın.
:::

Bu kurallar, ilkel özyinelemeli tanımları gündelik matematiğin dilinde yazmamızı sağlar: bağlaçlar, sınırlı niceleyiciler, durumlar ve “bir sınıra kadar şunu sağlayan en küçük $y$”. F2'nin sınırlı formülleri (@def:pa-delta-zero), $s = t$ ve $s < t$ atomik formüllerinden bağlaçlar ve $\exists y < t$, $\forall y < t$ sınırlı niceleyicileriyle kurulur. Aritmetiğin bir $t$ terimi $0$, ardıl, $+$ ve $\cdot$ fonksiyonlarının bir bileşkesini gösterir, dolayısıyla ilkel özyinelemelidir ve bir $t$ sınırı ilkel özyinelemeli bir $b(x)$ sınırıdır. Bu yüzden 2. ve 3. maddeler gereğince, bir sınırlı formülün $\mathbb{N}$ içinde tanımladığı her küme ilkel özyinelemeli bir yüklemdir.

## Bölme ve asallar

$d \ge 1$ için $x$'in $d$'ye bölünmesinden çıkan tam bölüm ve kalan şunlardır:
$$ \operatorname{quot}(x, d) = \mu q \le x \, [\, x < (q + 1) \cdot d \,], \qquad \operatorname{rem}(x, d) = x \mathbin{\dot -} d \cdot \operatorname{quot}(x, d), $$
çünkü $q = \operatorname{quot}(x, d)$, $x < (q + 1)d$ olan en küçük $q$'dur ve en çok $x$'tir. $d = 0$ için bu formüller $x + 1$ ve $x$ verir; sabit herhangi bir seçim işe yarardı. Bunlarla, $d \ge 1$ sayısı ancak ve ancak $\operatorname{rem}(x, d) = 0$ ise $x$'i böler.

::: proposition prop:prec-nth-prime (Asallar) {lean="none: Mathlib has no proof that the n-th prime is primitive recursive"}
Şunlar ilkel özyinelemelidir:

1. “$x$ asaldır” yüklemi;
2. $p_0 = 2$, $p_1 = 3$, $p_2 = 5, \dots$ olacak biçimde asalları artan sırayla listeleyen $n \mapsto p_n$ fonksiyonu;
3. $p$'nin $x$ içindeki $\operatorname{ex}(p, x)$ üssü: $p \ge 2$ ve $x \ge 1$ için $p^e$'nin $x$'i böldüğü en büyük $e$; $x = 0$ ya da $p \le 1$ olduğunda $0$.
:::

::: proof
1. $x$, ancak ve ancak $x \ge 2$ ve $\forall d < x \, [\, d \le 1 \vee \operatorname{rem}(x, d) \ne 0 \,]$ ise asaldır. Bu, ilkel özyinelemeli yüklemler üzerinde sınırlı bir niceleyicidir.
2. $p$ asal olsun. $p$'den küçük ya da ona eşit her $q$ asalı $p!$'i böler, dolayısıyla $p! + 1$'in $q$'ya bölümünden kalan $1$'dir. $p! + 1 \ge 2$ sayısının bir asal çarpanı vardır ve bu çarpan onlardan biri değildir. Yani bu çarpan $p$'den büyük ve en çok $p! + 1$ olan bir asaldır. Böylece $p$'den sonraki asal şudur:
$$ \operatorname{next}(p) = \mu y \le p! + 1 \, [\, y > p \wedge y \text{ asal} \,], $$
bu, sınırı ilkel özyinelemeli olan bir sınırlı minimizasyondur. O zaman $p_0 = 2$ ve $p_{n + 1} = \operatorname{next}(p_n)$ olur; bu, $g(n, p) = \operatorname{next}(p)$ ile $\operatorname{Rec}(2, g)$ özyinelemesidir.
3. $p \ge 2$ ve $x \ge 1$ için $p^e > e$ olduğundan $p^{x + 1}$, $x$'i bölmez ve üs en çok $x$'tir. Yani $\operatorname{ex}(p, x) = \mu e \le x \, [\, \operatorname{rem}(x, p^{e + 1}) \ne 0 \,]$ olur ve durumlarla bir tanım, $x = 0$ ya da $p \le 1$ olduğunda değeri $0$ yapar.
:::

@fig:prec-bounded, $\operatorname{next}(7)$ için yapılan aramayı çiziyor. $7! + 1 = 5041$ sınırı $11$ cevabının çok üstündedir, ama sınırın yalnızca var olması gerekir: arama ilk isabette durur.

::: figure fig:prec-bounded {fig=f5-prec-bounded width=1.0}
$\mu y \le 7! + 1 \, [\, y > 7 \wedge y \text{ asal} \,]$ sınırlı minimizasyonu, $y = 0, 1, 2, \dots$ üzerinde bir tarama olarak. $2$, $3$, $5$ ve $7$ asalları $y > 7$ testini geçemez, $8$, $9$ ve $10$ asal değildir ve tarama $11$'de durur. Tarama, $5041 = 71^2$ sınırına yalnızca daha küçük her $y$ başarısız olsaydı ulaşırdı. Bu sayının $71$ asal çarpanı, @prop:prec-nth-prime ispatının vaat ettiği gibi $7$'den büyüktür.
:::

## Kodlar ilkel özyinelemelidir

Bölüm 1 bir ikiliyi $\pi(m, n) = T(m + n) + n$ ile (@eq:rgm-pairing), sonlu bir diziyi de
$$ \operatorname{code}() = 0, \qquad \operatorname{code}(a_1, \dots, a_k) = 1 + \pi(a_1, \operatorname{code}(a_2, \dots, a_k)), $$
ile kodlamıştı; $\operatorname{lh}(z)$ uzunluğu ve $\operatorname{entry}(z, i)$ elemanları da vardı (@thm:rgm-sequence-coding). Bölüm 1 bu fonksiyonların hesaplanabilir olduğunu ispatladı. Bunlar ilkel özyinelemelidir de; Bölüm 4 ile Bölüm 9'un ihtiyacı olan da budur.

::: proposition prop:prec-coding (Kodlama ilkel özyinelemelidir) {lean="none: the proof needs the n-th prime as a primitive recursive function, which this library has not stated yet"}
$\pi$ eşleme fonksiyonu, onun $\pi_1$ ve $\pi_2$ bileşenleri, $\operatorname{cons}(a, z) = 1 + \pi(a, z)$ fonksiyonu, her $k \ge 1$ için $(a_1, \dots, a_k) \mapsto \operatorname{code}(a_1, \dots, a_k)$ fonksiyonları, $\operatorname{lh}$ uzunluğu ve $\operatorname{entry}$ elemanları ilkel özyinelemelidir.
:::

::: proof
$T(d) = \operatorname{quot}(d(d + 1), 2)$ olduğundan $\pi$ ilkel özyinelemelidir. $T(m + n) \ge m + n$ olduğundan $m$ ve $n$ en çok $\pi(m, n)$'dir. Böylece şunlar elde edilir:
$$ \pi_1(z) = \mu m \le z \, [\, \exists n \le z \;\, \pi(m, n) = z \,], \qquad \pi_2(z) = \mu n \le z \, [\, \exists m \le z \;\, \pi(m, n) = z \,]. $$
O zaman $\operatorname{cons}$ bir bileşkedir ve $\operatorname{code}(a_1, \dots, a_k) = \operatorname{cons}(a_1, \operatorname{cons}(a_2, \dots \operatorname{cons}(a_k, 0) \dots))$, $\operatorname{cons}$'un $k$ kopyasının bileşkesidir.

Kod çözme için $\operatorname{hd}(z) = \pi_1(z \mathbin{\dot -} 1)$ ve $\operatorname{tl}(z) = \pi_2(z \mathbin{\dot -} 1)$ olsun. $z = \operatorname{code}(a_1, \dots, a_k)$ ve $k \ge 1$ ise $z - 1 = \pi(a_1, \operatorname{code}(a_2, \dots, a_k))$ olur, dolayısıyla $\operatorname{hd}(z) = a_1$ ve $\operatorname{tl}(z) = \operatorname{code}(a_2, \dots, a_k)$'dır. $\operatorname{tl}^{(i)}$, $\operatorname{tl}$'nin $i$ kez uygulanması olsun; bu, $t(z, 0) = z$, $t(z, i + 1) = \operatorname{tl}(t(z, i))$ ilkel özyinelemesidir. $i < k$ için $\operatorname{tl}^{(i)}(z)$, boş olmayan $(a_{i + 1}, \dots, a_k)$ dizisinin kodudur ve en az $1$'dir, ayrıca $\operatorname{tl}^{(k)}(z) = 0$'dır. $\operatorname{cons}(a, w) > w$ olduğundan $z$ kodu en az $k$'dir. Böylece şu elde edilir:
$$ \operatorname{lh}(z) = \mu i \le z \, [\, \operatorname{tl}^{(i)}(z) = 0 \,], $$
ayrıca $\operatorname{entry}(z, i)$, $1 \le i \le \operatorname{lh}(z)$ için $\operatorname{hd}(\operatorname{tl}^{(i - 1)}(z))$, aksi hâlde $0$'dır; bu, durumlarla bir tanımdır.
:::

F2, aritmetiğin formüllerini numaralandırdı (@def:inc-godel-number) ve bir sayının bir formülün ya da bir türetimin kodu olup olmadığını sınırlı döngülerle denetledi. Kodları asalların kuvvetlerinin çarpımlarıdır; asallar Bölüm 1'deki gibi $p_1 = 2$'den başlayarak sayılır, yani buradakinden bir yer sonra. @thm:prec-closure, @prop:prec-nth-prime ve @prop:prec-coding ile bu denetimlerin her biri ilkel özyinelemeli bir yüklemdir. Gödel bunu bu biçimiyle kullandı ve Bölüm 9 buna geri dönecek.

::: check chk:prec-predicates
1. $\mu y \le 10 \, [\, y^2 > 30 \,]$ ve $\mu y \le 4 \, [\, y^2 > 30 \,]$ değerlerini hesaplayın.
2. @eq:prec-mu-sum kullanarak $\mu y \le 3 \, [\, y \ge 2 \,]$ değerini çarpımların toplamı olarak hesaplayın.
3. $\pi_1(7)$, $\pi_2(7)$ değerlerini ve $z = \operatorname{code}(1, 0)$ için $\operatorname{lh}(z)$ değerini hesaplayın.
:::
