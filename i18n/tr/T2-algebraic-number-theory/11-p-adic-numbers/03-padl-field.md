---
title: "p-adik sayılar cismi"
source: content/T2-algebraic-number-theory/11-p-adic-numbers/03-padl-field.md
source_hash: "9711bb79"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir cismin tamlaması

N3, $\mathbb{Q}$'yu bir metrik uzay olarak tamladı ve sonuca $\mathbb{Q}_p$ adını verdi. Bunun yine bir cisim olmasına, aynısının sayı cisimleri için de geçerli olmasına ihtiyacımız vardır.

::: lemma lem:padl-completion (Bir cismin tamlaması)
$F$, bir mutlak değeri olan bir cisim ve $\hat F$, onun bir metrik uzay olarak tamlaması olsun. $F$'deki toplama, çarpma ve mutlak değer limitlerle $\hat F$'ye genişler ve $\hat F$'yi, bir mutlak değeri olan bir cisim yapar. $F$'nin mutlak değeri Arşimetçi değilse $\hat F$'ninki de değildir.
:::

::: proof
$x_n, y_n \in F$ ile $x_n \to x$ ve $y_n \to y$ olsun. Yakınsak diziler sınırlıdır, diyelim $M$ ile. $\lvert x_ny_n - x_my_m \rvert \leq M\lvert x_n - x_m \rvert + M\lvert y_n - y_m \rvert$'den $(x_ny_n)$'nin bir Cauchy dizisi olduğunu görürüz. Aynı kestirim, limitinin yalnızca $x$ ve $y$'ye bağlı olduğunu gösterir. Toplamlar için bu daha kolaydır. $x \neq 0$ ise, belli bir $n$'den başlayarak $\lvert x_n \rvert \geq c$ olan bir $c > 0$ vardır ve $\lvert 1/x_n - 1/x_m \rvert \leq c^{-2}\lvert x_n - x_m \rvert$ olur. Demek ki $(1/x_n)$, $x$'in bir tersine yakınsar. Bir cismin yasaları ve bir mutlak değerin kuralları terimler için geçerlidir, dolayısıyla limitler için de geçerlidir.
:::

::: lean lem:padl-completion
:::

Demek ki $\mathbb{Q}_p$, $\mathbb{Q}$'yu yoğun bir alt cisim olarak içeren bir cisimdir ve $\lvert x \rvert_p$ onun üzerinde Arşimetçi olmayan bir mutlak değerdir (N3, @exr:cmpl-qp-field). Tamdır. $x_n \in \mathbb{Q}$ ile $x_n \to x \neq 0$ olsun. @eq:padl-isosceles gereğince $\lvert x_n - x \rvert_p < \lvert x \rvert_p$ olur olmaz $\lvert x_n \rvert_p = \lvert x \rvert_p$ olur. Demek ki $\lvert x \rvert_p$ yine $p$'nin bir kuvvetidir ve $\lvert x \rvert_p = p^{-v_p(x)}$, sıfırdan farklı her $x \in \mathbb{Q}_p$ için $v_p(x) \in \mathbb{Z}$'yi tanımlar.

## p-adik tam sayılar halkası

2\. kural ve güçlü üçgen eşitsizliği gereğince kapalı birim yuvar, toplama ve çarpma altında kapalıdır.

::: definition def:padl-integers (Bir halka olarak p-adik tam sayılar)
$\mathbb{Z}_p = \{x \in \mathbb{Q}_p : \lvert x \rvert_p \leq 1\}$ halkasına **p-adik tam sayılar halkası** (ring of p-adic integers) denir.
:::

::: lean def:padl-integers
:::

::: proposition prop:padl-ring ($\mathbb{Z}_p$ halkası)
1. $\mathbb{Z}_p$, yerel üreteci $p$ ve kesirler cismi $\mathbb{Q}_p$ olan bir ayrık değerleme halkasıdır. Birimleri $\lvert x \rvert_p = 1$ olan $x$'lerdir ve sıfırdan farklı idealleri, $k \geq 0$ için $p^k\mathbb{Z}_p$'dir.
2. $k \geq 0$ için $\mathbb{Z} \to \mathbb{Z}_p$ içermesi bir $\mathbb{Z}/p^k\mathbb{Z} \cong \mathbb{Z}_p/p^k\mathbb{Z}_p$ izomorfizması verir. Özel olarak $\mathbb{Z}$, $\mathbb{Z}_p$'de yoğundur ve kalan sınıfı cismi $\mathbb{F}_p$'dir.
:::

::: proof
1. $v_p$ dönüşümü, $\mathbb{Q}_p$ üzerinde $v_p(p) = 1$ olan bir [[discrete-valuation|ayrık değerlemedir]] ve $\mathbb{Z}_p$ onun halkasıdır (A7, @def:dede-dvr, @def:dede-uniformizer). $v_p(x) = k$ olan bir eleman, $p^k$ ile bir birimin çarpımıdır. Demek ki bir ideali, elemanlarından $v_p$'si en küçük olan herhangi biri üretir.
2. Bir tam sayı ancak ve ancak $p^k$ onu bölüyorsa $p^k\mathbb{Z}_p$'nin içindedir, dolayısıyla dönüşüm birebirdir. $x \in \mathbb{Z}_p$ olsun. $\lvert x - \frac ab \rvert_p \leq p^{-k}$ olan, en sade biçimde bir $\frac ab$ kesri vardır. O zaman $\lvert \frac ab \rvert_p \leq 1$'dir, dolayısıyla $p$, $b$'yi bölmez. $c$, $bc \equiv 1 \pmod{p^k}$ olan bir tam sayı olsun. O zaman $\frac ab - ac = \frac ab(1 - bc)$, $p^k\mathbb{Z}_p$'nin içindedir ve $x - ac$ de öyledir. Demek ki dönüşüm örtendir.
:::

::: lean prop:padl-ring
:::

$x, y \in \mathbb{Z}_p$ için $x - y \in p^k\mathbb{Z}_p$ ise $x \equiv y \pmod{p^k}$ yazıyoruz. 2. madde gereğince bu, tam sayılar için alışılmış denkliktir. $a$'nın $p^k$ modülündeki sınıfı, merkezi $a$ ve yarıçapı $p^{-k}$ olan kapalı yuvardır. Demek ki $\mathbb{Z}_p$, yarıçapı $1/p$ olan $p$ yuvarın birleşimidir, bunların her biri yarıçapı $1/p^2$ olan $p$ yuvarın birleşimidir ve bu böyle devam eder. Yuvarlar bir ağaç oluşturur; @fig:padl-tree onu $p = 3$ için gösterir.

::: figure fig:padl-tree {fig=t2-padl-tree width=0.95}
$\mathbb{Z}_3$'te yarıçapı $1$, $\frac13$ ve $\frac19$ olan yuvarlar. Her yuvarın, bir sonraki basamağın her değeri için bir tane olmak üzere, üç parçası vardır. $\mathbb{Z}_3$'ün bir elemanı, bütün düzeylerden geçerek aşağı inen bir yoldur.
:::

::: proposition prop:padl-compact (Kompaktlık)
$\mathbb{Z}_p$ uzayı kompakttır. Demek ki $\mathbb{Q}_p$'nin her kapalı yuvarı kompakttır ve $\mathbb{Q}_p$'deki her sınırlı dizinin yakınsak bir alt dizisi vardır.
:::

::: proof
$\mathbb{Q}_p$ uzayı tamdır ve $\mathbb{Z}_p$ onun içinde kapalıdır. Her $k$ için, $0 \leq a < p^k$ olan $p^k$ tane $a + p^k\mathbb{Z}_p$ yuvarının birleşimidir, dolayısıyla tümüyle sınırlıdır. N3'teki @cor:cpt-closed-totally-bounded gereğince kompakttır. $\mathbb{Q}_p$'nin birden çok noktası olan bir kapalı yuvarı, bir $c \in \mathbb{Q}_p$ ve $k \in \mathbb{Z}$ için $c + p^k\mathbb{Z}_p$'dir ve $x \mapsto c + p^kx$ süreklidir.
:::

::: lean prop:padl-compact
:::

## Basamaklar

::: theorem thm:padl-expansion (p-adik açılım) {lean="none: Mathlib has no bijection between the digit sequences and the p-adic integers, and it needs a construction by limits"}
$\{0, 1, \dots, p - 1\}$ içindeki her $a_0, a_1, a_2, \dots$ basamak dizisi $\mathbb{Z}_p$'nin bir
$$ x = a_0 + a_1p + a_2p^2 + \cdots $$ {#eq:padl-expansion}
elemanını verir. $\mathbb{Z}_p$'nin her elemanının böyle tam olarak bir açılımı vardır. İki $x, y \in \mathbb{Z}_p$ elemanı ancak ve ancak ilk $k$ basamakları aynıysa $\lvert x - y \rvert_p \leq p^{-k}$ koşulunu sağlar.
:::

::: proof
$s_k = a_0 + a_1p + \dots + a_{k - 1}p^{k - 1}$ olsun. O zaman $s_{k + 1} \equiv s_k \pmod{p^k}$'dir, dolayısıyla $(s_k)$ tam sayılardan oluşan bir Cauchy dizisidir. $x$ limiti $\mathbb{Z}_p$'dedir ve $x \equiv s_k \pmod{p^k}$ koşulunu sağlar.

Basamaklar değiştiğinde $s_k$ tam sayıları $0, 1, \dots, p^k - 1$'i tam bir kez dolaşır, çünkü bu, $p$ tabanında yazılıştır. @prop:padl-ring önermesinin 2. maddesi gereğince her $x \in \mathbb{Z}_p$, $p^k$ modülünde bunlardan tam olarak birine denktir. Farklı $k$'ler için bu tam sayılar birbirine uyar, çünkü $s_{k + 1}$, ilk $k$ basamağıyla $s_k$'yi belirler. Demek ki $x$'in tek bir açılımı vardır, daha fazlası yoktur. Son olarak, $x \equiv y \pmod{p^k}$ ancak ve ancak iki $s_k$ tam sayısı aynıysa geçerlidir.
:::

@eq:padl-expansion serisine $x$'in **p-adik açılım**ı (p-adic expansion) denir. Sıfırdan farklı bir $x \in \mathbb{Q}_p$, $v = v_p(x)$ ve bir $u$ birimiyle $p^{v}u$'dur. Demek ki $a_v \neq 0$ ile $a_vp^v$ terimiyle başlayan bir açılımı vardır ve $v$ negatif olabilir.

$x \in \mathbb{Z}_p$'nin basamaklarını bulmak için $a_0 \equiv x \pmod p$ alın, $x$ yerine $(x - a_0)/p$ koyun ve yineleyin.

::: example ex:padl-digits (Rasyonel sayıların basamakları)
- $\mathbb{Q}_5$'te $-1 = 4 + 5 \cdot (-1)$'dir. Demek ki $-1$'in bütün basamakları $4$'tür.
- $\mathbb{Q}_5$'te $x = \frac13$ için: $3 \cdot 2 \equiv 1 \pmod 5$ olduğundan ilk basamak $2$'dir ve $(\frac13 - 2)/5 = -\frac13$ olur. Sonra $-\frac13 \equiv 3$ ve $(-\frac13 - 3)/5 = -\frac23$ olur. Sonra $-\frac23 \equiv 1$ ve $(-\frac23 - 1)/5 = -\frac13$ olur. Yine $-\frac13$'teyiz. Demek ki basamaklar $2, 3, 1, 3, 1, \dots$'dir ve periyot $3, 1$'dir.
- @sec:padl-opening kısmındaki $\xi$ limiti $\mathbb{Q}_7$'dedir ve basamakları, en düşük basamaktan başlayarak, $3, 1, 2, 6, 1, 2, \dots$'dir.
:::

::: proposition prop:padl-periodic (Rasyonel sayılar) {lean="none: the proposition is stated through the p-adic digits, and Mathlib has no p-adic expansion"}
$\mathbb{Z}_p$'nin bir elemanı ancak ve ancak basamak dizisi belli bir yerden sonra periyodikse bir rasyonel sayıdır.
:::

İspat @exr:padl-periodic alıştırmasıdır. Tek bir farkla, ondalıklar için olanla aynıdır. Negatif sayıların işarete ihtiyacı yoktur.

Toplamlar ve çarpımlar okuldaki gibi, en düşük basamaktan başlayarak, eldelerle hesaplanır. @fig:padl-digits her birinden bir örnek gösterir. Sağ uçtan hiçbir elde gelmez, dolayısıyla sonucun ilk $k$ basamağı sayıların yalnızca ilk $k$ basamağını gerektirir.

::: figure fig:padl-digits {fig=t2-padl-digits width=0.95}
$\mathbb{Q}_5$'te $\frac13$ ile $\frac72$'nin toplamı ve çarpımı, altı basamakla. En düşük basamak sağda durur, küçük sayılar ise eldelerdir.
:::

Bir bilgisayar sonlu sayıda basamak tutar. @alg:padl-arithmetic içinde bir $x$ sayısı, $u$, $p^n$ modülünde bilinmek üzere, $p^v u$ olarak saklanır. $u$ bir birimse $n$, doğru basamakların sayısıdır. Bir toplam basamak yitirebilir: $x$ ve $y$ birimleri altı basamakla biliniyorsa ve $x + y$'nin değerlemesi $4$ ise $x + y$'nin bilinen iki basamağı vardır.

::: algorithm alg:padl-arithmetic (Belirtilen duyarlıkla aritmetik) {lean="none: this library has not stated the count of the certain digits yet"}
Girdi: `Num` tipinin biçiminde, $p^v(u + O(p^n))$ olarak verilen iki $p$-adik sayı. Çıktı: kesin olan basamaklarla toplamları ve çarpımları.

```go file=examples/T2/padic/padic.go region=arithmetic
// Add returns x + y with the digits that are certain.
func (x Num) Add(y Num) Num {
    v := min(x.V, y.V)
    n := min(x.V+x.N, y.V+y.N) - v
    s := new(big.Int).Mul(x.U, pow(x.P, x.V-v))
    t := new(big.Int).Mul(y.U, pow(y.P, y.V-v))
    return reduce(x.P, v, n, s.Add(s, t))
}

// Mul returns xy with the digits that are certain.
func (x Num) Mul(y Num) Num {
    u := new(big.Int).Mul(x.U, y.U)
    return reduce(x.P, x.V+y.V, min(x.N, y.N), u)
}
```
:::

::: check chk:padl-field
1. $\mathbb{Q}_3$'te $-\frac12$'nin ve $\frac12$'nin basamaklarını bulun.
2. $\frac{10}{3}$, $\frac{3}{10}$ ve $\frac{7}{9}$ sayılarından hangileri $\mathbb{Z}_5$'tedir? Hangileri birimdir?
3. Bir $a + p^k\mathbb{Z}_p$ yuvarının açık ve kapalı olduğunu gösterin. Bu yuvar sonlu sayıda daha küçük yuvarın birleşimi midir?
:::
