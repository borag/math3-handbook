---
title: Teorem
source: content/A4-rings/07-chinese-remainder-rings/02-rcrt-theorem.md
source_hash: "41b6815e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$R$ değişmeli bir halka ve $I_1, \dots, I_k$ bu halkanın idealleri olsun. Her $R \to R/I_i$ bölüm dönüşümü bir homomorfizmadır. Bunları yan yana koyarak şu dönüşümü elde ederiz:
$$ \varphi \colon R \to R/I_1 \times R/I_2 \times \dots \times R/I_k , \qquad r \mapsto (r + I_1, r + I_2, \dots, r + I_k) . $$ {#eq:rcrt-map}
Hedef, $k$ halkanın çarpımıdır ve işlemler Bölüm 1'de iki halka için yapıldığı gibi her bileşende ayrı ayrı yapılır. Bu çarpım @sec:rcrt-products kısmında ayrıntılı incelenir. Her bileşen bir homomorfizma olduğu için $\varphi$ bir halka homomorfizmasıdır. Bir $r$ elemanı, ancak ve ancak her $I_i$ içinde bulunuyorsa $0$'a gider. Yani
$$ \ker \varphi = I_1 \cap I_2 \cap \dots \cap I_k . $$
Birinci izomorfizma teoremi (@thm:rquo-first-isomorphism), $R/(I_1 \cap \dots \cap I_k)$ halkasını $\varphi$'nin görüntüsüne izomorf yapar. Görüntünün ne zaman her şey olduğunu **halkalar için Çin kalan teoremi** (Chinese remainder theorem for rings) söyler.

## Çin kalan teoremi

::: theorem thm:rcrt-crt (Halkalar için Çin kalan teoremi)
$I_1, \dots, I_k$, değişmeli bir $R$ halkasının ikişer ikişer aralarında asal idealleri olsun. O zaman @eq:rcrt-map ile verilen $\varphi$ dönüşümü örtendir ve bir halka izomorfizması doğurur:
$$ R / (I_1 I_2 \cdots I_k) \;\cong\; R/I_1 \times R/I_2 \times \dots \times R/I_k . $$
Burada $I_1 \cdots I_k = I_1 \cap \dots \cap I_k$ olur.
:::

::: proof
$i$'yi sabitleyin. @lem:rcrt-coprime-product gereğince $I_i$, öbür ideallerin çarpımı olan $P_i = \prod_{j \neq i} I_j$ ile aralarında asaldır. Bu yüzden $a_i + e_i = 1$ olacak şekilde $a_i \in I_i$ ve $e_i \in P_i$ vardır. O zaman
$$ e_i \equiv 1 \pmod{I_i}, \qquad e_i \equiv 0 \pmod{I_j} \text{ şu durumda: } j \neq i , $$ {#eq:rcrt-ei}
çünkü $e_i = 1 - a_i$ ve $j \neq i$ için $e_i$, $P_i \subseteq I_j$ içinde bulunur. Böylece $\varphi(e_i)$ elemanının $i$. bileşeni $1$, öbür bütün bileşenleri $0$'dır.

$(r_1 + I_1, \dots, r_k + I_k)$ çarpımın herhangi bir elemanı olsun. Şunu alın:
$$ r = r_1 e_1 + r_2 e_2 + \dots + r_k e_k . $$
$I_i$ modülünde $r_i e_i$ dışındaki her terim $0$'dır ve $r_i e_i \equiv r_i$ olur. Yani $\varphi(r) = (r_1 + I_1, \dots, r_k + I_k)$ ve $\varphi$ örtendir. Çekirdeği $I_1 \cap \dots \cap I_k$'dir ve bu, @prop:rcrt-product-inter gereğince $I_1 \cdots I_k$'ye eşittir. Birinci izomorfizma teoremi izomorfizmayı verir.
:::

::: lean thm:rcrt-crt
:::

Bütün işi $e_i$ elemanları yapar. $I = I_1 \cdots I_k$ modülündeki sınıfları, $R/I$ içinde şunları sağlar:
$$ e_i^2 = e_i, \qquad e_i e_j = 0 \text{ şu durumda: } i \neq j, \qquad e_1 + e_2 + \dots + e_k = 1 $$ {#eq:rcrt-idempotents}
Her eşitlik, @eq:rcrt-ei gereğince her $I_j$ modülünde geçerlidir. $\varphi$, $R/I$ üzerinde birebir bir dönüşüm doğurduğu için eşitlik $I$ modülünde de geçerlidir. Demek ki $e_i$ elemanları, $R/I$ içinde idempotent elemanlardır (@def:rng-idempotent). $\mathbb{Z}/15$ içinde bunlar, @fig:rcrt-opening içindeki $10$ ve $6$ sayılarıdır.

İzomorfizma onların görüntülerini sabitlediği için $e_i$ elemanları $I$ modülünde tektir. $R$ içindeki $a_i$ ve $e_i$ elemanları tek değildir ama her seçim işe yarar.

::: example ex:rcrt-x2-minus-1 (Rasyonel katsayılı polinomların bir bölüm halkası)
$\mathbb{Q}[x]$ içinde $(x - 1)$ ve $(x + 1)$ idealleri aralarında asaldır, çünkü
$$ \tfrac12 (x + 1) - \tfrac12 (x - 1) = 1 . $$
Çarpımları $(x^2 - 1)$'dir. $1$ ve $-1$ noktalarında değerlendirme $\mathbb{Q}[x]/(x - 1) \cong \mathbb{Q}$ ve $\mathbb{Q}[x]/(x + 1) \cong \mathbb{Q}$ verir (@prop:pring-factor-theorem). Böylece teorem şunu verir:
$$ \mathbb{Q}[x]/(x^2 - 1) \cong \mathbb{Q} \times \mathbb{Q}, \qquad f \mapsto (f(1), f(-1)) . $$
Elemanlar, değerleri $(1, 0)$ olan $e_1 = \tfrac12 (x + 1)$ ve değerleri $(0, 1)$ olan $e_2 = \tfrac12 (1 - x)$'dir. $a + bx$ sınıfı $(a + b, a - b)$'ye gider ve $(s, t)$, $s e_1 + t e_2$ elemanından gelir.
:::

## Tam sayılar

$R = \mathbb{Z}$ için teorem, F1'deki Çin kalan teoremidir ve şimdi bir halka izomorfizması olarak ortaya çıkar.

::: corollary cor:rcrt-f1 (Tam sayılar için Çin kalan teoremi)
$m_1, \dots, m_k$ ikişer ikişer aralarında asal pozitif tam sayılar ve $M = m_1 m_2 \cdots m_k$ olsun. O zaman
$$ \mathbb{Z}/M \cong \mathbb{Z}/m_1 \times \mathbb{Z}/m_2 \times \dots \times \mathbb{Z}/m_k $$
halka olarak, $x \mapsto (x \bmod m_1, \dots, x \bmod m_k)$ ile izomorftur. Herhangi $a_1, \dots, a_k$ tam sayıları için
$$ x \equiv a_1 \pmod{m_1}, \quad \dots, \quad x \equiv a_k \pmod{m_k} $$
sisteminin bir çözümü vardır ve herhangi iki çözüm $M$'nin bir katı kadar farklıdır.
:::

::: proof
@ex:rcrt-coprime-z gereğince $m_i \mathbb{Z}$ idealleri ikişer ikişer aralarında asaldır ve çarpımları $M\mathbb{Z}$'dir. @thm:rcrt-crt teoremini uygulayın. Sistemin bir çözümü, $\varphi(x) = (a_1, \dots, a_k)$ olan bir $x$'tir. $\varphi$ örten olduğu için çözüm vardır ve iki çözüm, $M\mathbb{Z}$ çekirdeğinin bir elemanı kadar farklıdır.
:::

::: lean cor:rcrt-f1
:::

Bu sonuç, F1'deki @thm:chinese-remainder ve @cor:pc-crt-many sonuçlarını içerir. A3'teki $\mathbb{Z}/mn \cong \mathbb{Z}/m \times \mathbb{Z}/n$ grup izomorfizmasını da içerir (@thm:sdp-crt), çünkü bir halka izomorfizması toplamayı korur. İspat bir yöntem verir. $M_i = M / m_i$ sayısı $m_i$ ile aralarında asal olduğu için $m_i$ modülünde bir $u_i$ tersi vardır ve $e_i = u_i M_i$ elemanı, öbür ideallerin çarpımı olan $M_i \mathbb{Z}$ içinde bulunur.

::: algorithm alg:rcrt-integers (Bir tam sayıyı kalanlarından geri kurma)
1. $M \gets m_1 m_2 \cdots m_k$, $x \gets 0$
2. $i = 1, \dots, k$ için:
3. | $M_i \gets M / m_i$
4. | $u_i \gets$ genişletilmiş Öklid algoritmasıyla bulunan, $M_i$'nin $m_i$ modülündeki tersi
5. | ters yoksa durun: modüller ikişer ikişer aralarında asal değildir
6. | $e_i \gets u_i M_i$
7. | $x \gets x + a_i e_i$
8. $x \bmod M$ değerini döndürün
:::

`crt` paketi `math/big` ile hesap yapar, bu yüzden çarpımlar hiçbir zaman taşmaz. $1$ modülü atlanır, çünkü her tam sayı $1$ modülünde $0$'dır:

```go file=examples/A4/crt/crt.go region=integers
M := big.NewInt(1)
for _, mi := range m {
    M.Mul(M, mi)
}
x := new(big.Int)
for i, mi := range m {
    if mi.Cmp(one) == 0 {
        continue // modulo 1 every number is 0
    }
    Mi := new(big.Int).Quo(M, mi)        // the product of the other moduli
    u := new(big.Int).ModInverse(Mi, mi) // u Mi = 1 mod m_i
    if u == nil {
        return nil, ErrNotCoprime // gcd(Mi, m_i) > 1
    }
    e := u.Mul(u, Mi) // e_i: 1 mod m_i and 0 mod m_j for j != i
    x.Add(x, e.Mul(e, a[i]))
}
return x.Mod(x, M), nil
```

::: example ex:rcrt-sunzi (Sunzi'nin problemi)
$x \equiv 2 \pmod 3$, $x \equiv 3 \pmod 5$ ve $x \equiv 2 \pmod 7$ olacak şekilde $x$'i bulun. Burada $M = 105$.

- $M_1 = 35 \equiv 2 \pmod 3$ ve tersi $u_1 = 2$, bu yüzden $e_1 = 70$.
- $M_2 = 21 \equiv 1 \pmod 5$, bu yüzden $u_2 = 1$ ve $e_2 = 21$.
- $M_3 = 15 \equiv 1 \pmod 7$, bu yüzden $u_3 = 1$ ve $e_3 = 15$.

O zaman $x = 2 \cdot 70 + 3 \cdot 21 + 2 \cdot 15 = 233$ ve $233 - 210 = 23$. $70$, $21$ ve $15$ sayıları $2$, $3$, $2$ kalanlarına bağlı değildir, bu yüzden $3$, $5$ ve $7$ modüllü her sistemi çözerler.
:::

## Modüller aralarında asal olmalıdır

$I + J = R$ koşulu olmadan dönüşüm örten olmayabilir. @fig:rcrt-not-coprime içindeki resim en küçük durumu, $R = \mathbb{Z}$ ve $I = J = 2\mathbb{Z}$ için gösteriyor. Burada $IJ = 4\mathbb{Z}$, oysa $I \cap J = 2\mathbb{Z}$.

::: figure fig:rcrt-not-coprime {fig=a4-rcrt-not-coprime width=0.8}
Aralarında asal olmayan $I = J = 2\mathbb{Z}$ idealleri için $\mathbb{Z}/4 \to \mathbb{Z}/2 \times \mathbb{Z}/2$, $k \mapsto (k \bmod 2, k \bmod 2)$ dönüşümü. $0$ ve $2$ sınıfları $(0, 0)$'a, $1$ ve $3$ sınıfları $(1, 1)$'e gider. $(0, 1)$ ve $(1, 0)$ hücrelerine hiçbir şey gelmez.
:::

Dönüşüm ne birebirdir ne de örten. Başka hiçbir dönüşüm de yardım etmez: iki halka izomorf değildir. $\mathbb{Z}/2 \times \mathbb{Z}/2$ içinde her $y$ elemanı için $y + y = 0$ olur, oysa $\mathbb{Z}/4$ içinde $1$ elemanı için $1 + 1 = 2 \neq 0$. @exr:rcrt-needs-coprime, $R/(I \cap J) \to R/I \times R/J$ dönüşümünün yalnızca $I + J = R$ ise örten olduğunu gösterir.

::: pitfall pit:rcrt-same-order (Eşit büyüklük yetmez)
$\mathbb{Z}/4$ ve $\mathbb{Z}/2 \times \mathbb{Z}/2$ halkalarının her birinde dört eleman vardır ve izomorf değildirler. Teorem aralarında asal idealler ister. Tam sayılar için $\mathbb{Z}/mn \cong \mathbb{Z}/m \times \mathbb{Z}/n$ ancak ve ancak $\gcd(m, n) = 1$ ise geçerlidir. Aksi hâlde toplamsal gruplar bile farklıdır, çünkü $\mathbb{Z}/mn$ devirlidir ve $\mathbb{Z}/m \times \mathbb{Z}/n$ devirli değildir.
:::

::: check chk:rcrt-theorem
1. $4$ ve $9$ modülleri için $e_1$ ve $e_2$ elemanlarını bulun ve $x \equiv 3 \pmod 4$, $x \equiv 7 \pmod 9$ sistemini çözün.
2. @ex:rcrt-x2-minus-1 örneğindeki elemanları kullanarak $f(1) = 5$ ve $f(-1) = 1$ olan, derecesi en çok $1$ olan $f$ polinomunu bulun.
3. $\mathbb{Z}/30$ içinde $6 \cdot 10 \cdot 15 = 0$ olduğunu gösterin ve bunu $2\mathbb{Z}$, $3\mathbb{Z}$ ve $5\mathbb{Z}$ idealleriyle açıklayın.
:::
