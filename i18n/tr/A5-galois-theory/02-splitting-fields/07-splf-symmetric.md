---
title: Simetrik polinomlar
source: content/A5-galois-theory/02-splitting-fields/07-splf-symmetric.md
source_hash: "b630643f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\alpha$ ve $\beta$, $x^2 + bx + c$ polinomunun kökleri olsun. S15, $\alpha + \beta = -b$ ve $\alpha\beta = c$ olduğunu gösterdi ([[vieta-formulas|Vieta formülleri]], @thm:vieta-formulas). S15 ayrıca $\alpha^2 + \beta^2 = b^2 - 2c$ gibi, $\alpha$ ve $\beta$ cinsinden her [[symmetric-expression|simetrik ifade]]nin $b$ ve $c$ ile hesaplanabileceğini gösterdi (@prop:vieta-symmetric). Lagrange aynı şeyin kök sayısı ne olursa olsun geçerli olduğunu gördü ve bunu denklemler üzerindeki çalışmasının başlangıç noktası yaptı. Bir K-otomorfizma kökleri permüte ettiği için, köklerin hiçbir permütasyonu altında değişmeyen bir ifade, $K$'nin bir elemanı olmaya doğal bir adaydır. Bu kısım, bunun gerçekten öyle olduğunu ispatlar.

## Simetrik ve temel simetrik polinomlar

$R$ bir değişmeli halka ve $R[x_1, \dots, x_n]$ de $n$ değişkenli polinomların halkası olsun (A4, @sec:pring-several). Bir $\pi \in S_n$ permütasyonu bu halka üzerinde değişkenleri permüte ederek etki eder:
$$ (\pi p)(x_1, \dots, x_n) = p(x_{\pi(1)}, \dots, x_{\pi(n)}) . $$

::: definition def:splf-symmetric (Simetrik polinomlar)
Her $\pi \in S_n$ için $\pi p = p$ ise $p \in R[x_1, \dots, x_n]$ polinomuna **simetrik polinom** (symmetric polynomial) denir. Şu polinomlara **temel simetrik polinom**lar (elementary symmetric polynomials) denir:
$$ e_k = \sum_{i_1 < i_2 < \dots < i_k} x_{i_1}x_{i_2}\cdots x_{i_k}, \qquad k = 1, \dots, n , $$
burada $e_0 = 1$ ve $k > n$ için $e_k = 0$ alınır. $k \geq 1$ için $p_k = x_1^k + x_2^k + \dots + x_n^k$ polinomlarına **kuvvet toplamı** (power sums) denir.
:::

::: lean def:splf-symmetric
:::

$n = 3$ için, $x, y, z$ değişkenleriyle şunlar bulunur:
$$ e_1 = x + y + z, \qquad e_2 = xy + xz + yz, \qquad e_3 = xyz . $$
Simetrik polinomların toplamları ve çarpımları simetriktir, bu yüzden simetrik polinomlar bir alt halka oluşturur. Bu alt halka, $e_1, \dots, e_n$ cinsinden her polinomu içerir. Temel simetrik polinomlar, kökleri $x_1, \dots, x_n$ olan polinomun katsayılarıdır. Çarpımı açınca şu eşitlik elde edilir:
$$ (t - x_1)(t - x_2)\cdots(t - x_n) = t^n - e_1t^{n-1} + e_2t^{n-2} - \dots + (-1)^n e_n , $$ {#eq:splf-vieta}
Bunun nedeni, $t^{n-k}$ katsayısının, $k$ çarpanın her seçimi için $x_i$'lerden $k$ tanesinin bir çarpımını toplamasıdır. Bu, $n$ kök için Vieta formülüdür. $\prod(x - \alpha_i)$ olarak parçalanan monik bir $f = x^n + a_{n-1}x^{n-1} + \dots + a_0$ için bu formül $e_k(\alpha_1, \dots, \alpha_n) = (-1)^k a_{n-k}$ olduğunu söyler.

## Temel teorem

İspat, tek terimlileri sıralar. $a = (a_1, \dots, a_n)$ için $x^a = x_1^{a_1}\cdots x_n^{a_n}$ yazın. Üsleri sözlük sırasına göre sıralayın: $a - b$'nin sıfırdan farklı ilk bileşeni pozitifse $a > b$ olsun. Böylece $x^3 > x^2y^5 > x^2y > xyz$ olur. Bu bir tam sıralamadır ve çarpımlara uyar: $a > b$ ise $a + c > b + c$. Sıfırdan farklı bir $p$ polinomunun baş terimi, $a$'sı en büyük olan $c\,x^a$ terimidir. Bir çarpımın baş terimi, baş terimlerin çarpımıdır. Bunun için baş katsayıların çarpımının sıfırdan farklı olması gerekir; bu, $R$ bir tamlık bölgesi olduğunda ya da katsayılardan biri 1 olduğunda sağlanır.

İspatı baş terimler hakkındaki iki olgu yürütür.

1. $p$ simetrik ve baş terimi $c\,x^a$ ise $a_1 \geq a_2 \geq \dots \geq a_n$ olur. Gerçekten $a_i < a_{i+1}$ olsaydı, $x_i$ ile $x_{i+1}$'in yerini değiştirmek $p$'nin, $a_i$ ile $a_{i+1}$ yer değiştirmiş $c\,x^{a'}$ terimini verirdi. O zaman $a' > a$ olurdu ve bu, $a$'nın seçimiyle çelişirdi.
2. $e_k$'nin baş terimi $x_1x_2\cdots x_k$'dir. Bu yüzden $e_1^{b_1}e_2^{b_2}\cdots e_n^{b_n}$ çarpımının baş terimi şudur:
$$ x_1^{b_1 + b_2 + \dots + b_n}\, x_2^{b_2 + \dots + b_n} \cdots x_n^{b_n} . $$

$a_1 \geq \dots \geq a_n$ verildiğinde, $b_i = a_i - a_{i+1}$ seçimi ($a_{n+1} = 0$ alınarak) bu baş terimi $x^a$ yapar. Yani $p$'den $c\,e_1^{b_1}\cdots e_n^{b_n}$ çıkarmak, $p$'nin baş terimini yok eder.

::: theorem thm:splf-symmetric-fundamental (Simetrik polinomlar üzerine temel teorem)
$R[x_1, \dots, x_n]$ içindeki her simetrik $p$ polinomu, katsayıları $R$ içinde olmak üzere $e_1, \dots, e_n$ cinsinden bir polinomdur: $p = q(e_1, \dots, e_n)$ olacak şekilde bir $q \in R[y_1, \dots, y_n]$ vardır. $q$ polinomu tektir.
:::

::: proof
Varlık. $p \neq 0$, toplam derecesi $d$ ve baş terimi $c\,x^a$ olan simetrik bir polinom olsun. 1. olgu gereğince $a_1 \geq \dots \geq a_n$ olur. $b_i = a_i - a_{i+1}$ ile $p' = p - c\,e_1^{b_1}\cdots e_n^{b_n}$ alın. 2. olgu gereğince $p'$ içinde $x^a$ terimi yoktur, dolayısıyla $p'$ sıfırdır ya da baş üssü $a$'dan küçüktür. $p'$ simetriktir ve toplam derecesi en çok $d$'dir, çünkü $e_1^{b_1}\cdots e_n^{b_n}$, $b_1 + 2b_2 + \dots + nb_n = a_1 + \dots + a_n \le d$ dereceli homojen bir polinomdur. Toplam derecesi en çok $d$ olan üslerin sayısı sonludur, bu yüzden adımı tekrarlamak sonlu adımda 0'a ulaşır. Çıkarılan terimleri toplamak, $p$'yi $e_k$'ler cinsinden bir polinom olarak yazar.

Teklik. $q \neq 0$ için $q(e_1, \dots, e_n) \neq 0$ olduğunu göstermek yeterlidir. $q = \sum c_b\,y^b$ olsun. 2. olgu gereğince $b \mapsto (b_1 + \dots + b_n, b_2 + \dots + b_n, \dots, b_n)$ dönüşümü $e^b = e_1^{b_1}\cdots e_n^{b_n}$ çarpımının baş üssüdür ve bu dönüşüm birebirdir. Dolayısıyla $c_b \neq 0$ olan $e^b$ çarpımlarının baş üsleri farklıdır. Bunların en büyüğü yalnızca bir $e^b$ içinde, $c_b \neq 0$ katsayısıyla bulunur ve başka hiçbir terim onu yok etmez.
:::

::: lean thm:splf-symmetric-fundamental
:::

İspat bir algoritmadır. @fig:splf-symmetric-reduction bu algoritmayı $x^3 + y^3 + z^3$ üzerinde çalıştırır.

::: algorithm alg:splf-symmetric-reduce (Temel simetrik polinomlar cinsinden bir simetrik polinom)
1. $q = 0$ olsun
2. $p \neq 0$ olduğu sürece:
3. | $c\,x^a$, $p$'nin baş terimi olsun; burada $a_1 \geq \dots \geq a_n$
4. | $i = 1, \dots, n$ için $b_i = a_i - a_{i+1}$ olsun; burada $a_{n+1} = 0$
5. | $q$'ya $c\,y_1^{b_1}\cdots y_n^{b_n}$ ekleyin ve $p$'den $c\,e_1^{b_1}\cdots e_n^{b_n}$ çıkarın
6. $q$'yu döndürün
:::

::: example ex:splf-sum-cubes (Üç küpün toplamı)
$p = x^3 + y^3 + z^3$ olsun. Baş terimi $x^3$'tür; $a = (3, 0, 0)$ ve $b = (3, 0, 0)$. $\sum x^2y$, $x^2y, x^2z, y^2x, y^2z, z^2x, z^2y$ altı teriminin toplamı olmak üzere $e_1^3 = p + 3\sum x^2y + 6xyz$ olduğundan şu bulunur:
$$ p - e_1^3 = -3\textstyle\sum x^2y - 6xyz . $$
Baş terimi $-3x^2y$'dir; $a = (2, 1, 0)$ ve $b = (1, 1, 0)$. $e_1e_2 = \sum x^2y + 3xyz$ olduğundan şu bulunur:
$$ p - e_1^3 + 3e_1e_2 = 3xyz = 3e_3 . $$
Böylece $x^3 + y^3 + z^3 = e_1^3 - 3e_1e_2 + 3e_3$ bulunur.
:::

::: figure fig:splf-symmetric-reduction {fig=a5-splf-symmetric-reduction width=0.95}
Baş terim algoritması $x^3 + y^3 + z^3$ üzerinde. $a_1 \geq a_2 \geq a_3$ olan 3. dereceden $(a_1, a_2, a_3)$ üsleri soldan sağa sözlük sırasıyla listelenmiştir: $(3,0,0)$, $(2,1,0)$, $(1,1,1)$. Her adım baş terimi yok eder ve sonraki baş terim daha küçüktür. Üç adım sırasıyla $e_1^3$, $-3e_1e_2$ ve $3e_3$ terimlerini çıkarır.
:::

`symmetric` paketinin `Reduce` fonksiyonu algoritmayı kesin rasyonel katsayılarla çalıştırır ve her adımı kaydeder.

```go file=examples/A5/symmetric/symmetric.go region=reduce
for !p.IsZero() {
    a, c := Lead(p) // a_1 >= a_2 >= ... >= a_n, since p is symmetric
    b := make([]int, n)
    term := Monomial(c, make([]int, n))
    for i := 0; i < n; i++ {
        b[i] = a[i]
        if i+1 < n {
            b[i] -= a[i+1]
        }
        term = Mul(term, Pow(es[i], b[i]))
    }
    out.add(b, c)
    steps = append(steps, Step{Lead: a, Coeff: new(big.Rat).Set(c), Exps: b})
    p = Add(p, big.NewRat(-1, 1), term) // the leading term cancels
}
```

Teoremin Lagrange'ın kullandığı bir sonucu vardır.

::: corollary cor:splf-symmetric-roots (Köklerin simetrik fonksiyonları) {lean="none: the proof is long and is left to a later pass"}
$f \in K[x]$, $n$. dereceden monik bir polinom olsun ve $L$ üzerinde $\prod(x - \alpha_i)$ olarak parçalansın. $p \in K[x_1, \dots, x_n]$ simetrik ise $p(\alpha_1, \dots, \alpha_n) \in K$ olur.
:::

::: proof
@thm:splf-symmetric-fundamental ile $K$ üzerinde bir $q$ için $p = q(e_1, \dots, e_n)$ yazın. @eq:splf-vieta gereğince her $e_k(\alpha_1, \dots, \alpha_n) = (-1)^k a_{n-k}$ değeri $K$ içindedir, bu yüzden $p(\alpha_1, \dots, \alpha_n) = q(-a_{n-1}, a_{n-2}, \dots)$ de $K$ içindedir.
:::

Örneğin $x^3 - 2$ polinomunun köklerinde $e_1 = e_2 = 0$ ve $e_3 = 2$'dir. Bu yüzden küplerinin toplamı $0 - 0 + 3 \cdot 2 = 6$ olur. Bu sonuç, her kök için $\alpha^3 = 2$ olmasından da çıkar.

## Newton özdeşlikleri

Kuvvet toplamları simetriktir, bu yüzden her $p_k$, $e_i$'lerin bir polinomudur. Newton, genel algoritmadan kaçınan ve şimdi **Newton özdeşlikleri** (Newton's identities) denen bir özyineleme buldu.

::: proposition prop:splf-newton-identities (Newton özdeşlikleri)
$R[x_1, \dots, x_n]$ içinde her $m \geq 1$ için şu eşitlik vardır:
$$ p_m - e_1p_{m-1} + e_2p_{m-2} - \dots + (-1)^{m-1}e_{m-1}p_1 + (-1)^m m\,e_m = 0 , $$
burada $k > n$ için $e_k = 0$ alınır.
:::

::: proof
$E(t) = \prod_{i=1}^n (1 - x_it)$ olsun. Çarpımı @eq:splf-vieta için yapıldığı gibi açmak $E(t) = \sum_{k=0}^n (-1)^k e_k t^k$ verir. Bunun $t$'ye göre türevi şudur:
$$ -E'(t) = \sum_{i=1}^n x_i \prod_{j \neq i}(1 - x_jt) . $$
$m$'yi sabitleyin ve $t^{m+1}$ modülünde hesaplayın. $(1 - x_it)(1 + x_it + \dots + x_i^m t^m) = 1 - x_i^{m+1}t^{m+1}$ olduğundan şu denklik vardır:
$$ \prod_{j \neq i}(1 - x_jt) \equiv E(t)\,(1 + x_it + \dots + x_i^mt^m) \pmod{t^{m+1}} . $$
$x_it$ ile çarpın ve $i$ üzerinden toplayın. Bu, şunu verir:
$$ -tE'(t) \equiv E(t)\,(p_1t + p_2t^2 + \dots + p_mt^m) \pmod{t^{m+1}} . $$
Sol tarafta $t^m$ katsayısı $-m(-1)^m e_m$ olur. Sağ tarafta bu katsayı $\sum_{k=0}^{m-1}(-1)^k e_k p_{m-k}$ olur. Her şeyi bir tarafa taşımak özdeşliği verir.
:::

::: lean prop:splf-newton-identities
:::

$m = 1, 2, 3$ durumları şöyle yazılır:
$$ p_1 = e_1, \qquad p_2 = e_1p_1 - 2e_2 = e_1^2 - 2e_2, \qquad p_3 = e_1p_2 - e_2p_1 + 3e_3 = e_1^3 - 3e_1e_2 + 3e_3 . $$
Sonuncusu @ex:splf-sum-cubes ile uyumludur. $m > n$ için son terim 0'dır ve her $p_m$, önceki $n$ tanesinin bir bileşimidir. Tersinden okunduğunda, $R$ içinde $m$'ye bölebildiğimizde, örneğin $\mathbb{Q}$ içinde, özdeşlikler $p_1, \dots, p_m$'den $e_m$'yi verir.

::: algorithm alg:splf-newton (Temel simetrik polinomlardan kuvvet toplamları)
1. $p_0 = n$ olsun
2. $m = 1, 2, \dots, k$ için:
3. | $p_m = \sum_{i=1}^{m-1} (-1)^{i-1}e_ip_{m-i} + (-1)^{m-1}m\,e_m$ olsun; burada $i > n$ için $e_i = 0$
4. $p_1, \dots, p_k$ değerlerini döndürün
:::

`PowerSums` fonksiyonu, bir polinomun, işaretleri @eq:splf-vieta içindeki gibi alınan katsayıları olan $e_1, \dots, e_n$ sayılarını alır ve kökleri bulmadan köklerin kuvvet toplamlarını döndürür.

```go file=examples/A5/symmetric/symmetric.go region=newton
for m := 1; m <= k; m++ {
    s := new(big.Rat)
    for i := 1; i <= m && i <= n; i++ {
        t := new(big.Rat)
        if i == m {
            t.Mul(big.NewRat(int64(m), 1), e[i])
        } else {
            t.Mul(e[i], p[m-i])
        }
        if i%2 == 0 {
            t.Neg(t)
        }
        s.Add(s, t)
    }
    p[m] = s
}
```

::: example ex:splf-newton-123 (1, 2, 3 sayılarının kuvvet toplamları)
$(x - 1)(x - 2)(x - 3) = x^3 - 6x^2 + 11x - 6$ polinomunun kökleri $1, 2, 3$ için $e_1 = 6$, $e_2 = 11$ ve $e_3 = 6$ olur. Newton özdeşlikleri şunu verir:
$$ p_1 = 6, \quad p_2 = 36 - 22 = 14, \quad p_3 = 84 - 66 + 18 = 36, \quad p_4 = 216 - 154 + 36 = 98 . $$
Doğrudan hesapla $1 + 4 + 9 = 14$, $1 + 8 + 27 = 36$ ve $1 + 16 + 81 = 98$ bulunur. `Elementaries` fonksiyonu özdeşlikleri tersine çalıştırır ve $6, 14, 36$'dan $6, 11, 6$'yı geri bulur.
:::

## Resültant

İki polinomun köklerinin simetrik bir fonksiyonu, polinomların ortak bir kökü olup olmadığını söyler ve $\alpha + \beta$ için bir polinom bulur.

::: definition def:splf-resultant (Resültant)
$f = a\prod_{i=1}^m(x - \alpha_i)$ ve $g = b\prod_{j=1}^n(x - \beta_j)$ polinomlarının dereceleri $m, n \geq 1$ olsun ve bütün kökleri bir $L \supseteq K$ cisminde bulunsun. $f$ ile $g$'nin **resültant**ı (resultant) şu ifadedir:
$$ \operatorname{Res}(f, g) = a^n\prod_{i=1}^m g(\alpha_i) = a^nb^m\prod_{i=1}^m\prod_{j=1}^n(\alpha_i - \beta_j) . $$
:::

::: lean def:splf-resultant
:::

$\prod_i g(\alpha_i)$ çarpımı, $\alpha_i$'lerin katsayıları $K$ içinde olan simetrik bir polinomudur. Bu yüzden $f/a$ için uygulanan @cor:splf-symmetric-roots gereğince $\operatorname{Res}(f, g)$, $K$ içindedir. Resültant, ancak ve ancak bir $\alpha_i$ bir $\beta_j$'ye eşitse, yani $f$ ile $g$'nin ortak bir kökü varsa 0 olur. Örneğin $\operatorname{Res}((x - 1)(x - 2), x^2 + 1) = g(1)g(2) = 2 \cdot 5 = 10$.

Resültant köklere gerek kalmadan hesaplanabilir. $f = \sum_0^m a_ix^i$ ve $g = \sum_0^n b_jx^j$ polinomlarının Sylvester matrisi, $m + n$ boyutlu bir kare matristir. İlk $n$ satırı $f$'nin $a_m, \dots, a_0$ katsayılarını içerir ve her satır bir üstündekine göre bir yer sağa kayar. Son $m$ satırı da $b_n, \dots, b_0$ katsayılarını aynı biçimde içerir. $m = n = 2$ için:
$$ S(f, g) = \begin{pmatrix} a_2 & a_1 & a_0 & 0 \\ 0 & a_2 & a_1 & a_0 \\ b_2 & b_1 & b_0 & 0 \\ 0 & b_2 & b_1 & b_0 \end{pmatrix} . $$
O zaman $\operatorname{Res}(f, g) = \det S(f, g)$ olur (@exr:splf-sylvester). Yani resültant, $f$ ve $g$'nin katsayılarının tam sayı katsayılı bir polinomudur ve katsayılar $K[y]$ gibi bir halkada olduğunda da anlamlıdır.

::: proposition prop:splf-resultant-sum (İki kökün toplamı için bir polinom) {lean="none: the product formula for the resultant of f(x) and g(y - x) is long and left to a later pass"}
$f, g \in K[x]$, dereceleri sırasıyla $m$ ve $n$ olan monik polinomlar olsun ve kökleri $\alpha_1, \dots, \alpha_m$ ile $\beta_1, \dots, \beta_n$ olsun. O zaman şu eşitlik vardır:
$$ h(y) = \operatorname{Res}_x\bigl(f(x), g(y - x)\bigr) = \prod_{i=1}^m\prod_{j=1}^n(y - \alpha_i - \beta_j) . $$
Bu, $K[y]$ içinde derecesi $mn$ olan monik bir polinomdur ve her $\alpha_i + \beta_j$ toplamı onun bir köküdür.
:::

::: proof
$f$ ve $g$'nin parçalandığı bir $L$ cismi üzerindeki rasyonel fonksiyonların $L(y)$ cisminde çalışın. $x$ cinsinden bir polinom olarak $G(x) = g(y - x)$ polinomunun derecesi $n$'dir ve kökleri $y - \beta_j$ elemanlarıdır. $f$ monik olduğundan tanım şunu verir:
$$ \operatorname{Res}_x(f, G) = \prod_{i=1}^m G(\alpha_i) = \prod_{i=1}^m g(y - \alpha_i) = \prod_{i=1}^m\prod_{j=1}^n(y - \alpha_i - \beta_j) . $$
Sağ taraf, $y$ cinsinden derecesi $mn$ olan monik bir polinomdur. Katsayıları, $\alpha_i$ ve $\beta_j$'lerin $K$ üzerinde polinomlarıdır ve her küme için ayrı ayrı simetriktir. @thm:splf-symmetric-fundamental önce, katsayılar $K[x_1, \dots, x_m]$ içinde alınarak $\beta_j$'ler için bir kez kullanılır. Teklik gereğince sonuç $x_i$'lerde hâlâ simetriktir, bu yüzden teorem $\alpha_i$'lere bir kez daha uygulanır. O zaman her katsayı, $f$ ve $g$'nin katsayılarının $K$ üzerinde bir polinomudur, dolayısıyla $K$ içindedir.
:::

::: example ex:splf-resultant-sqrt23 (√2 + √3 için bir polinom)
$f = x^2 - 2$ ve $g = x^2 - 3$ alın. O zaman şu bulunur:
$$ h(y) = \prod_{\pm, \pm}(y \mp \sqrt 2 \mp \sqrt 3) = \bigl((y - \sqrt 2)^2 - 3\bigr)\bigl((y + \sqrt 2)^2 - 3\bigr) = (y^2 - 1)^2 - 8y^2 = y^4 - 10y^2 + 1 , $$
bu, @ex:fext-minpoly-examples içindeki $\sqrt 2 + \sqrt 3$ sayısının minimal polinomudur. Sylvester determinantı aynı polinomu, ortada hiç karekök olmadan verir.
:::

`ResultantY` fonksiyonu, $\operatorname{Res}_x(f(x), g(x, y))$ ifadesini $y$ cinsinden bir polinom olarak hesaplar. $y$ cinsinden derecesi en çok $D = \deg f \cdot \deg_y g$ olur. Bu yüzden fonksiyon, Sylvester determinantını $\mathbb{Q}$ üzerinde $y = 0, 1, \dots, D$ için hesaplar ve interpolasyon yapar.

::: algorithm alg:splf-resultant (Q[y] üzerinde değer hesaplayarak resültant)
1. $D = \deg f \cdot \deg_y g$ olsun
2. $k = 0, 1, \dots, D$ için:
3. | $g(x, k) \in \mathbb{Q}[x]$ polinomunu kurun; $x$'e göre derecesi düşerse durun
4. | $r_k = \det S(f, g(x, k))$ değerini Gauss yok etmesiyle hesaplayın
5. $(k, r_k)$ noktalarından geçen, derecesi en çok $D$ olan polinomu döndürün
:::

```go file=examples/A5/symmetric/symmetric.go region=resultant
for k := 0; k <= d; k++ {
    y := big.NewRat(int64(k), 1)
    gy := g.at(y)
    if gy.Degree() != n {
        return nil, fmt.Errorf("symmetric: the degree of g in x drops at y = %d", k)
    }
    xs = append(xs, y)
    vs = append(vs, Resultant(f, gy))
}
```

@exr:splf-resultant-sextic bunu $\sqrt 2 + \sqrt[3]{3}$ üzerinde çalıştırır.

::: pitfall pit:splf-resultant-not-minimal (Resültant indirgenemez olmak zorunda değildir)
@prop:splf-resultant-sum içindeki $h$ polinomunun kökü $\alpha + \beta$'dır, ama katlı ya da fazladan çarpanları olabilir. $f = g = x^2 - 2$ için $h = y^2(y^2 - 8)$ olur ve kökleri $0, 0, \pm 2\sqrt 2$ sayılarıdır. $\sqrt 2 + \sqrt 2$ sayısının minimal polinomu $y^2 - 8$ çarpanıdır.
:::

::: check chk:splf-symmetric
1. $n = 2$ için $x^2y + xy^2$ ifadesini $e_1$ ve $e_2$ cinsinden yazın.
2. $x^3 - x - 1$ polinomunun köklerinde $e_1 = 0$, $e_2 = -1$, $e_3 = 1$'dir. $p_2$ ve $p_3$'ü hesaplayın.
3. $\operatorname{Res}(x^2 - 1, x^2 - 4)$ değerini tanımdan hesaplayın.
4. $x^2 + y^2 + z^2 - xy$ simetrik midir?
:::
