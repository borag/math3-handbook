---
title: Möbius fonksiyonu
source: content/D2-combinatorics/09-mobius-inversion/04-mob-mobius-function.md
source_hash: "a71ed931"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Zeta fonksiyonunun köşegen üzerindeki değeri 1'dir, bu yüzden @thm:mob-incidence-inverse ona bir ters verir. Bu ters, Möbius fonksiyonudur. Bir noktanın altındaki elemanlar üzerindeki toplamları ters çevirir ve kısmi sıralı kümelerin çarpımında çarpımsaldır. Çarpım kuralıyla onu Boole kafesinde buluruz ve içerme ve dışlama ilkesi buradan çıkar.

## İndirgeme bağıntısı

::: definition def:mob-mobius (Möbius fonksiyonu)
$P$ yerel sonlu bir kısmi sıralı küme olsun. $P$'nin zeta fonksiyonunun $I(P)$ içindeki tersi olan $\mu = \zeta^{-1}$ fonksiyonuna **kısmi sıralı kümenin Möbius fonksiyonu** (Möbius function of a poset) denir.
:::

::: lean def:mob-mobius
:::

::: proposition prop:mob-recursion ($\mu$ için indirgeme bağıntısı)
$P$ yerel sonlu bir kısmi sıralı küme olsun. O zaman her $s$ için $\mu(s, s) = 1$ olur ve $s < t$ için şu eşitlik vardır:
$$ \mu(s, t) = -\sum_{s \le u < t} \mu(s, u) = -\sum_{s < u \le t} \mu(u, t) . $$ {#eq:mob-recursion}
Özel olarak, $t$, $s$'yi örtüyorsa $\mu(s, t) = -1$ olur.
:::

::: proof
$\mu \zeta = \delta$ denklemi, $\sum_{s \le u \le t} \mu(s, u)$ toplamının $s = t$ için 1, $s < t$ için 0 olduğunu söyler. $u = t$ terimini öbür tarafa geçirirsek ilk biçimi elde ederiz. $\zeta \mu = \delta$ denklemi ikinci biçimi aynı yolla verir. $t$, $s$'yi örtüyorsa ilk toplamın tek terimi $\mu(s, s) = 1$ olur.
:::

::: lean prop:mob-recursion
:::

İlk biçim $s$'yi sabit tutar ve onun üstündeki elemanlar boyunca yükselir. @fig:mob-recursion içindeki resimde görüldüğü gibi her $\mu(s, t)$ değeri, $t$'nin altında önceden bulunmuş değerlerin toplamının eksilisidir. $\mu(s, t)$ değerleri yalnızca $[s, t]$ aralığına bir kısmi sıralı küme olarak bağlıdır, çünkü indirgeme bağıntısı bu aralığın dışına hiç çıkmaz. Bu yüzden $\mu$, izomorf iki aralığın uçlarında aynı değeri alır.

::: figure fig:mob-recursion {fig=d2-mob-recursion width=0.8}
Altı elemanlı bir kısmi sıralı kümede $\mu(\hat{0}, t)$ değerleri, alttan yukarıya üç adımda bulunmuştur. Her değer, $t$'nin altındaki renkli bölgedeki değerlerin toplamının eksilisidir. $a, b, c$ atomları $-1$ alır, $a$ ve $b$'nin üstündeki $d$ elemanı $-(1 - 1 - 1) = 1$ alır ve en üst eleman $-(1 - 3 + 1) = 1$ alır.
:::

$C_n$ zincirinde $[i, j]$ aralığı $j - i + 1$ elemanlı bir zincirdir. İndirgeme bağıntısı $\mu(i, i) = 1$, $\mu(i, i + 1) = -1$ ve sonra $j \ge i + 2$ için $\mu(i, j) = -(1 - 1) = 0$ verir. Demek ki $0, 1, 2, \dots$ sayıları üzerinde $\zeta$'nın tersi farktır: $g(n) = \sum_{k \le n} f(k)$ ise $f(n) = g(n) - g(n - 1)$ olur.

Sonlu bir kısmi sıralı küme için indirgeme bağıntısı bir algoritmadır. $u$ üzerindeki döngüsü, her elemanı altındaki elemanlardan sonra koyan bir listede yalnızca $t$'den önceki elemanları dolaşır.

::: algorithm alg:mob-mobius (Sonlu bir kısmi sıralı kümenin Möbius fonksiyonu)
1. girdi: $s_i < s_j$ olduğunda $i < j$ olacak biçimde sıralanmış $s_1, \dots, s_N$ üzerinde bir kısmi sıralı küme
2. $i = 1, \dots, N$ için:
3. | $\mu(s_i, s_i) \gets 1$
4. | $s_i < s_j$ olan $j = i + 1, \dots, N$ için:
5. | | $\mu(s_i, s_j) \gets -\sum \mu(s_i, s_k)$, toplam $i \le k < j$ ve $s_i \le s_k \le s_j$ olan $k$ üzerinden
6. $\mu(s_i, s_j)$ değerlerini döndürün
:::

Algoritma en çok $N^3$ karşılaştırma ve toplama kullanır. `examples/D2/poset` içinde bir kısmi sıralı küme, elemanları böyle bir listede olan, $s \le t$ bağıntısının matrisidir ve döngü şöyledir:

```go file=examples/D2/poset/poset.go region=mobius
for s := 0; s < p.N; s++ {
    mu[s][s] = 1
    for t := s + 1; t < p.N; t++ {
        if !p.Leq[s][t] {
            continue
        }
        var sum int64
        for u := s; u < t; u++ {
            if p.Leq[s][u] && p.Leq[u][t] {
                sum += mu[s][u]
            }
        }
        mu[s][t] = -sum
    }
}
```

## Möbius ters çevirmesi

Bir kısmi sıralı kümenin elemanları üzerinde tanımlı bir $f$ fonksiyonu, her noktada $f$'nin o noktanın altındaki elemanlar üzerinden toplanmasıyla yeni bir $g$ fonksiyonu verir. $g$'yi biliyorsanız Möbius fonksiyonu $f$'yi geri verir.

::: theorem thm:mob-inversion-below (Aşağıdan Möbius ters çevirmesi) {lean="none: this library has only one direction, for posets with a least element"}
$P$, her $\{s : s \le t\}$ kümesi sonlu olan bir kısmi sıralı küme olsun ve $f, g : P \to \mathbb{Q}$ olsun. O zaman şu denklik vardır:
$$ g(t) = \sum_{s \le t} f(s) \text{ şu elemanların hepsi için: } t \in P \quad \text{ancak ve ancak} \quad f(t) = \sum_{s \le t} g(s) \, \mu(s, t) \text{ şu elemanların hepsi için: } t \in P . $$ {#eq:mob-inversion-below}
:::

::: proof
$h : P \to \mathbb{Q}$ fonksiyonu ve $\alpha \in I(P)$ için, $h \alpha$, $t \mapsto \sum_{s \le t} h(s) \, \alpha(s, t)$ fonksiyonu olsun. Toplam sonludur. $\alpha, \beta \in I(P)$ için hem $(h \alpha) \beta$ hem de $h (\alpha \beta)$, $t$ noktasında $s \le u \le t$ üzerinden $h(s) \, \alpha(s, u) \, \beta(u, t)$ toplamını verir, dolayısıyla eşittirler. Ayrıca $h \delta = h$ olur.

@eq:mob-inversion-below denkliğinin sol tarafı $g = f \zeta$, sağ tarafı $f = g \mu$ demektir. $g = f \zeta$ ise $g \mu = f (\zeta \mu) = f \delta = f$ olur. $f = g \mu$ ise $f \zeta = g (\mu \zeta) = g$ olur.
:::

::: theorem thm:mob-inversion-above (Yukarıdan Möbius ters çevirmesi) {lean="none: this library has only one direction, for posets with a greatest element"}
$P$, her $\{t : t \ge s\}$ kümesi sonlu olan bir kısmi sıralı küme olsun ve $f, g : P \to \mathbb{Q}$ olsun. O zaman şu denklik vardır:
$$ g(s) = \sum_{t \ge s} f(t) \text{ şu elemanların hepsi için: } s \in P \quad \text{ancak ve ancak} \quad f(s) = \sum_{t \ge s} \mu(s, t) \, g(t) \text{ şu elemanların hepsi için: } s \in P . $$ {#eq:mob-inversion-above}
:::

::: proof
$\alpha h$, $s \mapsto \sum_{t \ge s} \alpha(s, t) \, h(t)$ fonksiyonu olsun. Öncekine benzer biçimde $\beta (\alpha h) = (\beta \alpha) h$ olur. Sol taraf $g = \zeta f$, sağ taraf $f = \mu g$ demektir ve her biri $\mu \zeta = \zeta \mu = \delta$ ile ötekinden çıkar.
:::

İki teoreme birlikte **kısmi sıralı kümede Möbius ters çevirmesi** (Möbius inversion on a poset) denir. Sonlu bir kısmi sıralı kümede her iki sonluluk koşulu da sağlanır. $0, 1, 2, \dots$ sayıları üzerinde ve zincirin $\mu$ fonksiyonuyla @eq:mob-inversion-below, $g(n) = f(0) + \dots + f(n)$ toplamının farklarının $f(n) = g(n) - g(n - 1)$ olduğu kuralıdır.

## Çarpımlar

::: theorem thm:mob-product (Çarpım teoremi)
$P$ ve $Q$ yerel sonlu kısmi sıralı kümeler olsun. $P \times Q$ kümesinin Möbius fonksiyonu şudur:
$$ \mu_{P \times Q}\bigl( (s, s'), (t, t') \bigr) = \mu_P(s, t) \, \mu_Q(s', t') . $$
:::

::: proof
$\nu$ sağ taraftaki fonksiyon olsun. @eq:mob-recursion eşitliğinin ilk biçimi gereğince, $\nu((s, s'), (u, u'))$ değerlerinin $(u, u') \in [(s, s'), (t, t')]$ üzerinden toplamının, $(s, s') = (t, t')$ iken 1, aksi hâlde 0 olduğunu göstermek yeterlidir. Bu aralık $[s, t] \times [s', t']$ olduğundan toplam şudur:
$$ \Bigl( \sum_{s \le u \le t} \mu_P(s, u) \Bigr) \Bigl( \sum_{s' \le u' \le t'} \mu_Q(s', u') \Bigr) = \delta(s, t) \, \delta(s', t') , $$
ve bu değer ancak ve ancak $s = t$ ve $s' = t'$ ise 1'dir.
:::

::: lean thm:mob-product
:::

Tümevarımla teorem ikiden fazla kısmi sıralı kümenin çarpımı için de geçerlidir. Bir zincir üzerindeki $\mu$ değerleriyle birlikte, zincirlerin her çarpımında $\mu$'yü verir. @fig:mob-product, $C_3 \times C_2$ üzerindeki değerleri gösteriyor.

::: figure fig:mob-product {fig=d2-mob-product width=0.55}
$C_3 \times C_2$ çarpımı bir ızgara olarak, $\mu((0, 0), (i, j)) = \mu(0, i) \, \mu(0, j)$ değerleriyle. Değeri 0'dan farklı olan noktalar yalnızca $[(0, 0), (1, 1)]$ karesinin dört renkli noktasıdır ve işaretleri bir dama tahtasındaki gibi dizilir. Izgara aynı zamanda $72 = 2^3 \cdot 3^2$ olmak üzere $D_{72}$ bölen kafesidir.
:::

## Boole kafesi ve içerme ve dışlama ilkesi

::: theorem thm:mob-boolean ($B_n$ kafesinin Möbius fonksiyonu)
Sonlu bir kümenin $S \subseteq T$ alt kümeleri için $\mu(S, T) = (-1)^{\lvert T \setminus S \rvert}$ olur.
:::

::: proof
@ex:mob-divisors-product örneğinde görüldüğü gibi $B_n$ Boole kafesi, $C_1$'in $n$ kopyasının çarpımıdır ve $S$, onun sıfırlardan ve birlerden oluşan vektörüdür. Her koordinatta $\mu_{C_1}$, iki küme aynıysa 1, eleman $T$'de olup $S$'de değilse $-1$ olur. @thm:mob-product gereğince $\mu(S, T)$, bu $n$ sayının çarpımıdır.
:::

::: lean thm:mob-boolean
:::

::: proposition prop:mob-inclusion-exclusion (Möbius ters çevirmesiyle içerme ve dışlama)
$A_1, \dots, A_n$, sonlu bir $U$ kümesinin alt kümeleri olsun. $J \subseteq [n]$ için $A_J$, $i \in J$ olan $A_i$ kümelerinin kesişimi olsun ve $A_\varnothing = U$ alınsın. O zaman şu eşitlik vardır:
$$ \Bigl\lvert U \setminus \bigcup_{i=1}^{n} A_i \Bigr\rvert = \sum_{J \subseteq [n]} (-1)^{\lvert J \rvert} \, \lvert A_J \rvert . $$
:::

::: proof
$x \in U$ için $M(x)$, $x \in A_i$ olan $i$ değerlerinin kümesi olsun. $J \subseteq [n]$ için $f(J)$, $M(x) = J$ olan $x$ sayısı olsun. Bir $x$ elemanı ancak ve ancak $J \subseteq M(x)$ ise $A_J$ içindedir, bu yüzden $g(J) = \lvert A_J \rvert$, $K \supseteq J$ üzerinden $f(K)$ toplamıdır. $B_n$ içinde @thm:mob-inversion-above ve @thm:mob-boolean gereğince şu bulunur:
$$ f(J) = \sum_{K \supseteq J} (-1)^{\lvert K \setminus J \rvert} \, \lvert A_K \rvert . $$
$J = \varnothing$ için sol taraf, hiçbir $A_i$ kümesinde olmayan elemanları sayar.
:::

::: lean prop:mob-inclusion-exclusion
:::

Bu, D1'deki @thm:inclusion-exclusion ile aynıdır ve ispat daha fazlasını verir: özellikleri tam olarak $J$ içindekiler olan elemanların sayısını. $B_N$ içinde aşağıdan biçimi alın: $g(T) = \sum_{S \subseteq T} f(S)$, burada $f(S) = a_{\lvert S \rvert}$ ve $g(T) = b_{\lvert T \rvert}$ olsun. O zaman @thm:mob-inversion-below ve @thm:mob-boolean, Bölüm 1'deki binom ters çevirmesini verir: $n \le N$ için $b_n = \sum_k \binom{n}{k} a_k$ ise $n \le N$ için $a_n = \sum_k (-1)^{n-k} \binom{n}{k} b_k$ olur.

::: check chk:mob-mobius
1. $\hat{0}$, üç atom ve $\hat{1}$ içeren kısmi sıralı küme için @eq:mob-recursion ile $\mu(\hat{0}, \hat{1})$ değerini hesaplayın.
2. @thm:mob-product ile $C_1 \times C_1 \times C_1$ içinde $\mu((0, 0, 0), (1, 1, 1))$ değerini bulun ve @thm:mob-boolean ile karşılaştırın.
3. $[3]$ kümesinin alt kümeleri üzerinde tanımlı bir fonksiyon için $g(J) = \sum_{K \subseteq J} f(K)$ ve $g(J) = 2^{\lvert J \rvert}$ olsun. @thm:mob-inversion-below ile $f(\{1, 2, 3\})$ değerini bulun.
:::
