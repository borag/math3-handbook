---
title: Tam sayılar üzerinde hesaplamalar
source: content/A6-modules/05-tensor-modules/03-tnsm-over-z.md
source_hash: "b518b2ba"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Devirli gruplar

Bu kısımda $\otimes$, $\otimes_{\mathbb{Z}}$ anlamına gelir ve dengeli dönüşüm, her değişkende toplamsal olan bir dönüşümdür (@ex:tnsm-balanced örneğindeki 3. madde). @sec:tnsm-balanced kısmında $\mathbb{Z}/4 \times \mathbb{Z}/6$ için yapılan akıl yürütme, herhangi iki devirli grup için işe yarar.

::: proposition prop:tnsm-cyclic-groups (Devirli grupların tensör çarpımı)
$m, n \geq 1$ ve $d = \gcd(m, n)$ olsun. O zaman $\mathbb{Z}/m \otimes \mathbb{Z}/n \cong \mathbb{Z}/d$ olur ve izomorfizma $a \otimes b \mapsto ab \bmod d$ ile verilir. Özellikle, $m$ ve $n$ aralarında asal olduğunda $\mathbb{Z}/m \otimes \mathbb{Z}/n = 0$ olur.
:::

::: proof
$\mu(a, b) = ab \bmod d$ dönüşümü iyi tanımlıdır, çünkü $d$ sayısı $m$ ve $n$'yi böler. Ayrıca her değişkende toplamsaldır. Bu yüzden @thm:tnsm-universal, $\tilde\mu(a \otimes b) = ab \bmod d$ olan bir $\tilde\mu$ verir. $\tilde\mu(1 \otimes 1) = 1$ olduğundan $\tilde\mu$ örtendir.

Her saf tensör $a \otimes b = ab\,(1 \otimes 1)$ biçimindedir, yani $1 \otimes 1$ grubu üretir. Bézout'a göre $u, v \in \mathbb{Z}$ için $d = um + vn$ olur ve
$$ d\,(1 \otimes 1) = u\,(m \otimes 1) + v\,(1 \otimes n) = u\,(0 \otimes 1) + v\,(1 \otimes 0) = 0 . $$
Böylece grubun en çok $d$ elemanı vardır ve örten $\tilde\mu$ dönüşümü birebir ve örtendir.
:::

::: lean prop:tnsm-cyclic-groups
:::

$\mathbb{Z}/4 \otimes \mathbb{Z}/6$ içinde $d = 2$ olur. Bu yüzden $ab$ tek sayı olduğunda $a \otimes b$ saf tensörü $1 \otimes 1$'dir, aksi hâlde $0$'dır (@fig:tnsm-cyclic).

::: figure fig:tnsm-cyclic {fig=a6-tnsm-cyclic width=0.95}
$\mathbb{Z}/4 \otimes \mathbb{Z}/6$ içindeki $24$ $(a, b)$ ikilisi için $a \otimes b$ saf tensörleri. $a$ satırlar boyunca, $b$ sütunlar boyunca gider. Her biri $ab\,(1 \otimes 1)$ ve $2\,(1 \otimes 1) = 0$ olduğundan, $a$'sı ve $b$'si tek sayı olan altı boyalı hücre $1 \otimes 1$'dir, diğer $18$ hücre $0$'dır.
:::

$\mathbb{Z}/4 \otimes \mathbb{Z}/9$ örneğindeki gibi mertebeler aralarında asal olduğunda sonuç $0$'dır. Ayrıca @prop:tnsm-unit gereğince $\mathbb{Z} \otimes \mathbb{Z}/n \cong \mathbb{Z}/n$ olur. Bu, $\mathbb{Z}$ yerine $\mathbb{Z}/0$ okunduğunda önermenin kendisidir.

## Burulma ve rasyonel sayılar

Bir burulma grubunda her elemanın mertebesi sonludur (@def:modh-torsion).

::: proposition prop:tnsm-q-torsion (Rasyonel sayılar burulmayı yok eder)
$T$ bir burulma değişmeli grubu olsun. O zaman $\mathbb{Q} \otimes T = 0$ olur. Özellikle her $n \geq 1$ için $\mathbb{Q} \otimes \mathbb{Z}/n = 0$ olur.
:::

::: proof
Saf tensörler için $q \otimes t = 0$ olduğunu göstermek yeter. $nt = 0$ olan bir $n \geq 1$ alalım. O zaman
$$ q \otimes t = \Bigl(n \cdot \frac{q}{n}\Bigr) \otimes t = \frac{q}{n} \otimes nt = \frac{q}{n} \otimes 0 = 0 . $$
:::

::: lean prop:tnsm-q-torsion
:::

@fig:tnsm-torsion, $\frac12 \otimes 1$ için zinciri gösterir. İspat yalnızca şunu kullanır: her $n \geq 1$ için $\mathbb{Q}$'nun her elemanı, bir elemanın $n$ katıdır. Bu yüzden $\mathbb{R}$ ya da $\mathbb{Q}/\mathbb{Z}$ gibi bu özelliği olan her $D$ grubu için $D \otimes T = 0$ olduğunu gösterir. Bölüm 7 bu gruplara bölünebilir grup der.

::: figure fig:tnsm-torsion {fig=a6-tnsm-torsion width=0.95}
$\mathbb{Q} \otimes \mathbb{Z}/n = 0$ neden olur? Üstte: $\mathbb{Q} \otimes \mathbb{Z}/3$ içinde $\frac12 \otimes 1$ tensörü dört hamleyle $0$'a eşit olur. Altta: $nt = 0$ olan $q \otimes t$ için aynı hamleler ve her hamlenin kullandığı kural.
:::

::: example ex:tnsm-q-q ($\mathbb{Q} \otimes \mathbb{Q}$ grubu)
$\mu(x, y) = xy$ çarpımı, $\tilde\mu(x \otimes y) = xy$ olan bir $\tilde\mu : \mathbb{Q} \otimes \mathbb{Q} \to \mathbb{Q}$ verir. $c$ ve $e \geq 1$ tam sayıları için $y = c/e$ olsun. O zaman
$$ x \otimes \frac{c}{e} = \Bigl(e \cdot \frac{x}{e}\Bigr) \otimes \frac{c}{e} = \frac{x}{e} \otimes c = \frac{cx}{e} \otimes 1 = xy \otimes 1 . $$
Böylece her tensör bir $z$ için $z \otimes 1$ biçimindedir ve $\psi(z) = z \otimes 1$ örtendir. $\tilde\mu\psi(z) = z$ olduğundan $\psi$ bir izomorfizmadır ve tersi $\tilde\mu$'dür.
:::

$\mathbb{Z} \otimes \mathbb{Z}/3 \cong \mathbb{Z}/3$ içinde $1 \otimes 1 \neq 0$ olur, ama $\mathbb{Q} \otimes \mathbb{Z}/3$ içinde $1 \otimes 1 = 0$ olur. Demek ki $1 \otimes 1$'in $0$ olup olmaması $1$ elemanına değil, ilk çarpan $1$'i içeren modüle, yani $\mathbb{Z}$ ya da $\mathbb{Q}$'ya bağlıdır.

::: example ex:tnsm-2z ($2 \otimes 1$ tensörü)
$\mathbb{Z} \otimes \mathbb{Z}/2$ içinde $2 \otimes 1 = 1 \otimes 2 = 1 \otimes 0 = 0$ olur. $2\mathbb{Z} \otimes \mathbb{Z}/2$ içinde bu geçerli olmaz, çünkü $1 \notin 2\mathbb{Z}$ ve $2 \otimes 1 \neq 0$ olur: $2\mathbb{Z} \times \mathbb{Z}/2$ üzerindeki $(2k, b) \mapsto kb \bmod 2$ dönüşümü dengelidir ve $(2, 1)$ ikilisini $1$'e gönderir.
:::

Böylece $\iota : 2\mathbb{Z} \to \mathbb{Z}$ içerme dönüşümü birebirdir, ama $\iota \otimes \mathrm{id}$ sıfırdan farklı $2 \otimes 1$ tensörünü $0$'a gönderir (@sec:tnsm-right-exact).

## Bir ideale göre bölümler

@prop:tnsm-cyclic-groups, $\mathbb{Z}/m\mathbb{Z}$'den herhangi bir bölüm halkasına genişler. $R$ halkasının iki yanlı bir $I$ ideali ve bir $M$ sol $R$-modülü için $IM$, $a \in I$ ve $m \in M$ olmak üzere $am$ elemanlarının ürettiği alt grup olsun. $r(am) = (ra)m$ olduğundan bu bir alt modüldür.

::: theorem thm:tnsm-quotient (Bölüm halkasıyla tensör çarpımı)
$R$ bir halka, $I$ iki yanlı bir ideal ve $M$ bir sol $R$-modül olsun. O zaman $(r + I) \otimes m \mapsto rm + IM$ izomorfizmasıyla sol $R$-modülleri olarak şu geçerlidir:
$$ R/I \otimes_R M \cong M/IM $$
:::

::: proof
Sol taraf, @prop:tnsm-bimodule gereğince bir sol $R$-modüldür. $\beta(r + I, m) = rm + IM$ dönüşümü iyi tanımlıdır, çünkü $r - r' \in I$ için $(r - r')m \in IM$ olur. Dönüşüm dengelidir, çünkü $\beta((r + I)s, m) = rsm + IM = \beta(r + I, sm)$. Bu yüzden @thm:tnsm-universal, $\varphi((r + I) \otimes m) = rm + IM$ olan bir $\varphi$ verir. $x$ saf tensörleri için $\varphi(sx) = s\varphi(x)$ olduğundan $\varphi$ $R$-doğrusaldır.

Ters için $\psi(m) = (1 + I) \otimes m$ olsun. $a \in I$ için $\psi(am) = (a + I) \otimes m = 0$ olur. Bu yüzden $\psi$, bir $\bar\psi : M/IM \to R/I \otimes_R M$ dönüşümü indükler. O zaman $\varphi\bar\psi(m + IM) = m + IM$ olur ve $\bar\psi\varphi((r + I) \otimes m) = (1 + I) \otimes rm = (r + I) \otimes m$ olur. Böylece $\bar\psi\varphi$ saf tensörler üzerinde, dolayısıyla her yerde birim dönüşümdür.
:::

::: lean thm:tnsm-quotient
:::

Değişmeli bir halkanın $I$ ve $J$ idealleri için $M = R/J$ alınırsa $IM = (I + J)/J$ olur. Böylece $R/I \otimes_R R/J \cong R/(I + J)$ bulunur (@thm:modh-isomorphism-theorems). Örneğin $\mathbb{Q}[x]/(x - 1) \otimes_{\mathbb{Q}[x]} \mathbb{Q}[x]/(x + 1) = 0$ olur, çünkü $(x + 1) - (x - 1) = 2$ sayısı $\mathbb{Q}[x]$ içinde tersinir elemandır.

## Sonlu değişmeli gruplar

Sonlu bir değişmeli grup, $1 < a_1 \mid \dots \mid a_s$ değişmez çarpanlarıyla $A \cong \mathbb{Z}/a_1 \oplus \dots \oplus \mathbb{Z}/a_s$ biçimindedir (@cor:snf-abelian-groups). $B \cong \bigoplus_j \mathbb{Z}/b_j$ ile birlikte, @prop:tnsm-cyclic-groups ve @prop:tnsm-direct-sums (@sec:tnsm-right-exact kısmında ispatlanır) şunu verir:
$$ A \otimes B \cong \bigoplus_{i, j} \mathbb{Z}/\gcd(a_i, b_j) . $$ {#eq:tnsm-groups}

::: algorithm alg:tnsm-groups (İki sonlu değişmeli grubun tensör çarpımı) {lean="none: this library has only the step for two cyclic groups"}
Girdi: $A$'nın $a_1 \mid \dots \mid a_s$ ve $B$'nin $b_1 \mid \dots \mid b_t$ değişmez çarpanları. Çıktı: $A \otimes B$'nin değişmez çarpanları.

1. $L \gets$ bütün $(i, j)$ ikilileri için $\gcd(a_i, b_j)$ sayılarının listesi
2. $L$'nin $1$ olan elemanlarını atın
3. $L$'nin her elemanını $p^e$ asal kuvvetlerine ayırın
4. her $p$ asalı için: $p$'nin üslerini $e_1(p) \geq e_2(p) \geq \dots$ biçiminde sıralayın
5. $u \gets$ en çok üssü olan asalın üs sayısı
6. $k = 1, \dots, u$ için: $d_{u + 1 - k} \gets \prod_p p^{e_k(p)}$; $p$'nin listesi bittikten sonra $e_k(p) = 0$ alın
7. $d_1 \mid d_2 \mid \dots \mid d_u$ değerlerini döndürün

4'ten 6'ya kadar olan adımlar @thm:snf-elementary teoreminin 2. maddesidir. $A \otimes B$'nin mertebesi $\prod_{i, j} \gcd(a_i, b_j)$ olur.
:::

$A = \mathbb{Z}/2 \oplus \mathbb{Z}/12$ ve $B = \mathbb{Z}/4 \oplus \mathbb{Z}/18$ alalım. 1. adım $L = (2, 2, 4, 6)$ verir. 3. adım $2$, $2$, $2^2$, $2$ ve $3$ verir. $2$'nin üsleri $2, 1, 1, 1$ ve $3$'ün üssü $1$ olduğundan $u = 4$, $d_4 = 2^2 \cdot 3 = 12$ ve $d_3 = d_2 = d_1 = 2$ olur:
$$ (\mathbb{Z}/2 \oplus \mathbb{Z}/12) \otimes (\mathbb{Z}/4 \oplus \mathbb{Z}/18) \cong \mathbb{Z}/2 \oplus \mathbb{Z}/2 \oplus \mathbb{Z}/2 \oplus \mathbb{Z}/12, $$
bu, mertebesi $2 \cdot 2 \cdot 4 \cdot 6 = 96$ olan bir gruptur.

`examples/A6/tensor` içindeki `TensorGroups` fonksiyonu, @eq:tnsm-groups grubunu sunan bir matrisin köşegenine $\gcd(a_i, b_j)$ sayılarını koyar. Değişmez çarpanları, `examples/A4/smith` içindeki `StructureOf` ile Smith normal biçiminden okur:

```go file=examples/A6/tensor/tensor.go region=groups
var d []int64
for _, x := range a {
    for _, y := range b {
        d = append(d, gcd(x, y))
    }
}
if len(d) == 0 {
    return nil
}
m := make([][]int64, len(d))
for i := range m {
    m[i] = make([]int64, len(d))
    m[i][i] = d[i]
}
return smith.StructureOf(m).Invariant
```

Testleri, programın yukarıda bulunan grupları verdiğini kontrol eder. Serbest bir kısım, öbür grubun kopyalarını ekler: @thm:tnsm-free gereğince $\mathbb{Z}^r \otimes B \cong B^r$ olur.

::: check chk:tnsm-over-z
1. $\mathbb{Z}/6 \otimes \mathbb{Z}/15$ grubunu ve içindeki $2 \otimes 5$ elemanının mertebesini bulun.
2. $\mathbb{Q} \otimes \mathbb{Z}$ ve $\mathbb{Q} \otimes (\mathbb{Z} \oplus \mathbb{Z}/5)$ gruplarını bulun.
3. @thm:tnsm-quotient teoremini kullanarak $\mathbb{Z}[x]/(x) \otimes_{\mathbb{Z}[x]} \mathbb{Z}[x]/(x - 2) \cong \mathbb{Z}/2$ olduğunu gösterin.
4. $(\mathbb{Z}/2 \oplus \mathbb{Z}/4) \otimes \mathbb{Z}/6$ grubunun değişmez çarpanlarını bulun.
:::
