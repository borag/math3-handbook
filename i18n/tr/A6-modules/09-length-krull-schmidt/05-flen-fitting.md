---
title: Fitting lemması
source: content/A6-modules/09-length-krull-schmidt/05-flen-fitting.md
source_hash: "2b6bde61"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Bir endomorfizmanın ayrışımı

$f$, bir $M$ modülünün endomorfizması olsun. Kuvvetleri iki zincir verir:
$$ \ker f \subseteq \ker f^2 \subseteq \ker f^3 \subseteq \cdots , \qquad f(M) \supseteq f^2(M) \supseteq f^3(M) \supseteq \cdots . $$
$M$ sonlu uzunluklu ise iki zincir de durur. Fitting, bu durumda $M$'nin, $f$'nin nilpotent olduğu bir parçaya ve $f$'nin tersinir olduğu bir parçaya ayrıldığını göstermiştir [@fitting1933].

::: theorem thm:flen-fitting (Fitting lemması)
$M$ sonlu uzunluklu olsun ve $f$, $M$'nin bir endomorfizması olsun. Şu eşitliği sağlayan bir $n \geq 0$ vardır:
$$ M = \ker f^n \oplus f^n(M) . $$ {#eq:flen-fitting}
$f$, iki toplam terimini de kendi içine gönderir. $\ker f^n$ üzerinde $f$ nilpotenttir, $f^n(M)$ üzerinde ise $f$ bir otomorfizmadır.
:::

::: proof
@thm:flen-finite-length gereğince $M$ hem Noether hem de Artin modülüdür. Bu yüzden her $m \geq n$ için $\ker f^m = \ker f^n$ ve $f^m(M) = f^n(M)$ olacak bir $n$ vardır. $x \in \ker f^n \cap f^n(M)$ olsun ve $x = f^n(y)$ yazalım. O zaman $f^{2n}(y) = f^n(x) = 0$ olur. Dolayısıyla $y \in \ker f^{2n} = \ker f^n$ ve $x = f^n(y) = 0$ bulunur. Şimdi $m \in M$ alalım. $f^n(m) \in f^n(M) = f^{2n}(M)$ olduğundan $f^n(m) = f^{2n}(y)$ olacak bir $y$ vardır. O zaman şunu yazabiliriz:
$$ m = \bigl(m - f^n(y)\bigr) + f^n(y) , $$
burada birinci terim $\ker f^n$ içinde, ikinci terim $f^n(M)$ içindedir. Demek ki toplam direkttir ve $M$'ye eşittir.

$f^n(x) = 0$ ise $f^n(f(x)) = 0$ olur. Ayrıca $f(f^n(M)) = f^{n+1}(M) \subseteq f^n(M)$ geçerlidir. Böylece $f$, iki toplam terimini de kendi içine gönderir ve $f^n$, $\ker f^n$ üzerinde $0$'dır. $f^n(M)$ üzerinde $f$ örtendir, çünkü $f(f^n(M)) = f^{n+1}(M) = f^n(M)$. Aynı zamanda birebirdir, çünkü $\ker f \cap f^n(M) \subseteq \ker f^n \cap f^n(M) = 0$.
:::

::: lean thm:flen-fitting
:::

::: example ex:flen-fitting-matrix ($3 \times 3$ bir matris)
$A = \begin{bmatrix} 2 & 1 & 1 \\ 0 & 0 & 1 \\ 0 & 0 & 0 \end{bmatrix}$ matrisi $\mathbb{Q}^3$ üzerinde etki etsin. O zaman $A^2 = \begin{bmatrix} 4 & 2 & 3 \\ 0 & 0 & 0 \\ 0 & 0 & 0 \end{bmatrix}$ ve $A^3 = 2A^2$ olur. $A, A^2, A^3$ matrislerinin rankları $2, 1, 1$'dir. Bu yüzden zincirler $n = 2$'de durur ve şunlar elde edilir:
$$ \ker A^2 = \{(a, b, c) : 4a + 2b + 3c = 0\} , \qquad A^2(\mathbb{Q}^3) = \mathbb{Q}e_1 . $$
$\ker A^2$ düzleminde, $u = (0, 3, -2)$ ve $Au = (1, -2, 0)$ tabanıyla, $A$ şu dönüşümü yapar: $u \mapsto Au \mapsto 0$. $\mathbb{Q}e_1$ doğrusunda $A$, $2$ ile çarpmadır. $u, Au, e_1$ tabanında matris, $\begin{bmatrix} 0 & 0 \\ 1 & 0 \end{bmatrix}$ ve $\begin{bmatrix} 2 \end{bmatrix}$ bloklarından oluşan blok matristir.
:::

@fig:flen-fitting içindeki resim iki zinciri gösteriyor. Bir cisim üzerinde zincirler ranklardan okunur: $\dim f^k(V)$, $A^k$ matrisinin $r_k$ rankıdır ve $\dim \ker f^k = d - r_k$ olur.

::: figure fig:flen-fitting {fig=a6-flen-fitting width=0.9}
@ex:flen-fitting-matrix örneğindeki $A$ matrisi için zincirler. Solda: $\ker A^k$ çekirdeğinin $1, 2, 2, \dots$ boyutları artar ve $k = 2$'de durur. Sağda: $A^k(\mathbb{Q}^3)$'ün $2, 1, 1, \dots$ boyutları azalır ve $k = 2$'de durur. $k = 2$'den itibaren çekirdek ile görüntü yalnızca $0$'da kesişir ve birlikte $\mathbb{Q}^3$'ü gererler.
:::

::: algorithm alg:flen-fitting (Ranklarla Fitting ayrışımı) {lean="none: this library has not stated the loop on the ranks yet"}
Girdi: $\mathbb{Q}$ üzerinde $d \times d$ bir $A$ matrisi. Çıktı: @eq:flen-fitting eşitliğindeki $n$ ile $\ker A^n$ ve $A^n(\mathbb{Q}^d)$ için tabanlar.

1. $P \gets I$, $r_0 \gets d$, $k \gets 0$ olsun
2. şunu tekrarlayın: $P \gets PA$, $k \gets k + 1$, $r_k \gets \operatorname{rank} P$; $r_k = r_{k-1}$ olunca durun
3. $n \gets k - 1$ ve $P \gets A^n$ olsun
4. $n$'yi, $P$'nin sıfır uzayı için bir tabanı ve $P$'nin sütun uzayı için bir tabanı döndürün
:::

$A^{k+1}(V) = A^k(V)$ ise $A^{k+2}(V) = A(A^{k+1}(V)) = A^{k+1}(V)$ olur. Bu yüzden iki rank aynı olur olmaz görüntüler durur ve çekirdekler de onlarla birlikte durur. Ondan önce her adımda $r_k$ azaldığı için $n \leq d$ olur. `examples/A6/length` içindeki `Fitting` fonksiyonu algoritmayı kesin rasyonel sayılarla izler:

```go file=examples/A6/length/length.go region=fitting
p := identity(d)
rank := d
for {
    next := mul(p, a)
    r := Rank(next)
    if r == rank {
        break // the images stop, and p is A^n
    }
    n++
    p, rank = next, r
}
```

## Ayrışmaz modüller

::: definition def:flen-indecomposable (Ayrışmaz modül)
$M \neq 0$ ise ve $M = N \oplus K$ eşitliği $N = 0$ ya da $K = 0$ olmasını gerektiriyorsa $M$ modülüne **ayrışmaz modül** (indecomposable module) denir.
:::

::: lean def:flen-indecomposable
:::

@thm:lmod-summands-idempotents gereğince $M \neq 0$ modülü ancak ve ancak $\operatorname{End}_R(M)$'nin tek idempotentleri $0$ ve $1$ ise ayrışmazdır. Basit bir modül ayrışmazdır. $\mathbb{Z}$ de öyledir, çünkü sıfırdan farklı iki alt grup $a\mathbb{Z}$ ve $b\mathbb{Z}$ için kesişim $ab \neq 0$ elemanını içerir. $\mathbb{Z}/6 \cong \mathbb{Z}/2 \oplus \mathbb{Z}/3$ grubu ayrışmaz değildir. $3$ ile çarpma, $\operatorname{End}(\mathbb{Z}/6)$'nın bir idempotentidir, çünkü $\mathbb{Z}/6$ içinde $9 = 3$ olur.

::: corollary cor:flen-nilpotent-or-unit (Nilpotent ya da tersinir)
$M$, sonlu uzunluklu ve ayrışmaz bir modül olsun. O zaman $M$'nin her endomorfizması nilpotenttir ya da bir otomorfizmadır.
:::

::: proof
@eq:flen-fitting eşitliğinde toplam terimlerinden biri $0$'dır. $f^n(M) = 0$ ise $f$ nilpotenttir. $\ker f^n = 0$ ise $M = f^n(M)$ olur ve $f$ bir otomorfizmadır.
:::

::: lean cor:flen-nilpotent-or-unit
:::

Sonlu uzunluk gereklidir. Ayrışmaz $\mathbb{Z}$ modülünde $2$ ile çarpma ne nilpotenttir ne de örtendir. Zincirleri hiç durmaz: her $k$ için $\ker 2^k = 0$ olur ve $2^k\mathbb{Z}$ görüntüleri sonsuza kadar küçülür.

::: check chk:flen-fitting
1. $\mathbb{Z}/12$ için, $2$ ile çarpmanın Fitting ayrışımını bulun.
2. $\mathbb{Q}$ üzerinde $A = \begin{bmatrix} 0 & 1 \\ 0 & 1 \end{bmatrix}$ olsun. $n$'yi, $\ker A^n$'yi ve $A^n(\mathbb{Q}^2)$'yi bulun.
3. $\mathbb{Q}$'nun, bir $\mathbb{Z}$-modülü olarak ayrışmaz olduğunu gösterin.
:::
