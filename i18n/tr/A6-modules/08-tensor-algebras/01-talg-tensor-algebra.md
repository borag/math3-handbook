---
title: Tensör cebiri
source: content/A6-modules/08-tensor-algebras/01-talg-tensor-algebra.md
source_hash: "20fc1895"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tensör kuvvetleri

Bu bölümde $R$ bir değişmeli halkadır ve modül, $R$-modül demektir. Bir $f: M^k \to N$ dönüşümü, her değişkende doğrusal olduğunda $k$-doğrusaldır. $k$ çarpanlı $T^k(M) = M \otimes \dots \otimes M$ tensör kuvveti, @def:tnsm-tensor-product içindeki gibi, $M^k$ üzerindeki serbest modülden kurulur. Her $k$-doğrusal $f$ dönüşümü, $L(x_1 \otimes \dots \otimes x_k) = f(x_1, \dots, x_k)$ olacak biçimde tek bir $L: T^k(M) \to N$ doğrusal dönüşümü verir. $T^0(M) = R$ ve $T^1(M) = M$ alırız. $x_1 \otimes \dots \otimes x_k$ saf tensörleri $T^k(M)$'yi üretir.

::: lemma lem:talg-words (Serbest bir modülün tensör kuvvetleri)
$M$, $e_1, \dots, e_n$ tabanıyla serbest olsun. O zaman $T^k(M)$ serbesttir ve tabanı, $\{1, \dots, n\}$ içindeki sayılardan oluşan her $(i_1, \dots, i_k)$ dizisi için bir tane olmak üzere $n^k$ tane $e_{i_1} \otimes \dots \otimes e_{i_k}$ tensöründen oluşur.
:::

::: proof
$k$-doğrusallıkla açın: bu tensörler üretir. Bir $w = (i_1, \dots, i_k)$ dizisi için $x_{j,i}$, $x_j$'nin $i$. koordinatı olsun. $x_{1,i_1} \cdots x_{k,i_k}$ çarpımı $k$-doğrusaldır. Bu yüzden $T^k(M)$ üzerinde, $w$'nin tensöründe $1$, diğerlerinde $0$ olan bir $L_w$ doğrusal formu verir. Bir bağıntıya her $L_w$'yi uygulayın; katsayıların $0$ olduğunu görürsünüz.
:::

::: lean lem:talg-words
:::

$M = R^2$ ve $x, y$ tabanı için, $T^2(R^2)$'nin $x \otimes x$, $x \otimes y$, $y \otimes x$, $y \otimes y$ tabanını $xx$, $xy$, $yx$, $yy$ kelimeleri olarak okuruz.

## Bütün tensör kuvvetlerinin cebiri

::: definition def:talg-tensor-algebra (Tensör cebiri)
$M$ bir modül olsun. $M$'nin **tensör cebiri** (tensor algebra) şu direkt toplamdır:
$$ T(M) = \bigoplus_{k \geq 0} T^k(M) = R \oplus M \oplus (M \otimes M) \oplus \dots , $$
çarpımı ise tensörleri art arda yazan çarpımdır:
$$ (x_1 \otimes \dots \otimes x_p) \cdot (y_1 \otimes \dots \otimes y_q) = x_1 \otimes \dots \otimes x_p \otimes y_1 \otimes \dots \otimes y_q . $$ {#eq:talg-concatenate}
$T^k(M)$'nin elemanları $k$ dereceden homojendir.
:::

::: lean def:talg-tensor-algebra
:::

@eq:talg-concatenate eşitliğinin sağ tarafı $x_i$'lerde $p$-doğrusal, $y_j$'lerde $q$-doğrusaldır. Bu yüzden evrensel özellik, $T^p(M) \times T^q(M) \to T^{p+q}(M)$ çift doğrusal çarpımını verir. Saf tensörlerde $(uv)w$ ve $u(vw)$ aynı art arda yazmadır, dolayısıyla çarpım birleşmelidir ve birim eleman $1 \in R$'dir. Böylece $T(M)$ bir $R$-cebiridir (@def:tnsm-algebra). $M = R$ için $T(R) = R[x]$'tir. $M = R^2$ için $xy \neq yx$ olduğundan $T(R^2)$ değişmeli değildir.

## Serbest cebirler

Harflerden kelimeler kurmak, her harf kümesi için anlamlıdır.

::: definition def:talg-free-algebra (Serbest cebir)
$X$ bir küme olsun. **Serbest cebir** (free algebra) $R\langle X \rangle$, tabanı $k \geq 0$ olmak üzere $x_i \in X$ harflerinden oluşan bütün $x_1 x_2 \cdots x_k$ kelimeleri olan serbest $R$-modülüdür. Boş kelime $1$'dir. İki kelimenin çarpımı onları art arda yazar ve çift doğrusallıkla $R\langle X \rangle$'ye genişler. $X = \{x_1, \dots, x_n\}$ için $R\langle x_1, \dots, x_n \rangle$ yazarız.
:::

::: lean def:talg-free-algebra
:::

@lem:talg-words gereğince, $e_{i_1} \otimes \dots \otimes e_{i_k} \mapsto x_{i_1} \cdots x_{i_k}$ bir $T(R^n) \to R\langle x_1, \dots, x_n \rangle$ cebir izomorfizmasıdır (@fig:talg-words).

::: figure fig:talg-words {fig=a6-talg-words width=0.9}
$x$ ve $y$ harflerinden kelimeler bir ağaç olarak: her $w$ kelimesinin çocukları $wx$ ve $wy$'dir. $xyx$ kelimesine giden yol işaretlenmiştir.
:::

## Evrensel özellik

::: theorem thm:talg-universal (Tensör cebirinin evrensel özelliği)
$M$ bir modül, $A$ bir $R$-cebiri ve $f: M \to A$ bir doğrusal dönüşüm olsun. Öyle tek bir $R$-cebiri homomorfizması $F: T(M) \to A$ vardır ki her $x \in M$ için $F(x) = f(x)$ olur. Bu homomorfizma şudur:
$$ F(x_1 \otimes \dots \otimes x_k) = f(x_1) f(x_2) \cdots f(x_k) . $$
:::

::: proof
$f(x_1) \cdots f(x_k)$ çarpımı $k$-doğrusaldır, bu yüzden bir $F_k: T^k(M) \to A$ doğrusal dönüşümü verir. $F_0(r) = r \cdot 1$ ve $F = \sum_k F_k$ alın. Saf tensörlerde $F(uv) = F(u)F(v)$ olur, çünkü iki taraf da $f$ değerlerinin aynı çarpımıdır. İki taraf da çift doğrusaldır, bu yüzden eşitlik bütün $u, v$ için geçerlidir. Teklik: $x_1 \otimes \dots \otimes x_k = x_1 \cdots x_k$ olduğundan $M$, $T(M)$'yi bir cebir olarak üretir.
:::

::: lean thm:talg-universal
:::

Böylece bir serbest cebirin harflerini, değişmeli olmak zorunda olmayan herhangi bir $R$-cebirinin herhangi elemanlarına gönderebiliriz. @prop:pring-universal ile karşılaştırın.

::: example ex:talg-matrix-units (İki harf matris olarak)
$M_2(\mathbb{Z})$ içinde $x \mapsto E_{12}$ ve $y \mapsto E_{21}$ alın. Bu, $F(xy) = E_{11}$, $F(yx) = E_{22}$ ve $F(xyx) = E_{12}$ olan bir $F: \mathbb{Z}\langle x, y \rangle \to M_2(\mathbb{Z})$ verir. $F(xy)$, $F(x)$, $F(y)$, $F(yx)$ değerleri matris birimleridir, bu yüzden $F$ örtendir. $F(x^2) = 0$ olduğundan birebir değildir.
:::

::: check chk:talg-tensor-algebra
1. $\mathbb{Z}\langle x, y \rangle$ içinde $(x + y)^2$ ve $(x + y)^3$ ifadelerini açın. $(x + y)^3$ içinde kaç kelime görünür?
2. $T^3(\mathbb{Z}^3)$ ve $T^0(\mathbb{Z}^3) \oplus \dots \oplus T^3(\mathbb{Z}^3)$ modüllerinin ranklarını bulun.
3. @ex:talg-matrix-units içinde $F(yxy)$ ve $F((xy)^5)$ değerlerini bulun.
:::
