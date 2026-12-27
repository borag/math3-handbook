---
title: Modüllerin Hom'u
source: content/A6-modules/06-hom-adjunction/01-hadj-hom.md
source_hash: "c6016ebb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Modüller arasındaki dönüşümler

$M$ ve $N$ sol $R$-modülleri için $\operatorname{Hom}_R(M, N)$, $M \to N$ homomorfizmalarının kümesidir (@def:modh-homomorphism). $(f + g)(m) = f(m) + g(m)$ ile bu küme bir değişmeli gruptur. Değişmeli bir halka üzerinde bu küme aynı zamanda bir $R$-modüldür ve işlem $(rf)(m) = rf(m)$ ile verilir (@prop:modh-hom-module). Değişmeli olmayan bir halka üzerinde $rf$ dönüşümünün $R$-doğrusal olması gerekmez, çünkü $(rf)(sm) = rsf(m)$ ile $s(rf)(m) = srf(m)$ farklı olabilir. @sec:hadj-adjunction modül yapısını bunun yerine bir çift modülden alır.

Modüller arasındaki dönüşümler bu gruplar üzerinde etki eder. Bir $u: M' \to M$ homomorfizması $u^*: \operatorname{Hom}_R(M, N) \to \operatorname{Hom}_R(M', N)$, $h \mapsto hu$ dönüşümünü verir. Bir $v: N \to N'$ homomorfizması da $v_*: \operatorname{Hom}_R(M, N) \to \operatorname{Hom}_R(M, N')$, $h \mapsto vh$ dönüşümünü verir. İkisi de toplamsaldır. $(uu')^* = u'^* u^*$, $(vv')_* = v_* v'_*$ ve $v_* u^* = u^* v_*$ kuralları birleşme özelliğinden çıkar: örneğin son kuralın her iki tarafı da $h$'yi $vhu$'ya gönderir.

## Devirli bir modülden çıkan dönüşümler

$R/I$ modülünden çıkan bir homomorfizma, $1 + I$ elemanının görüntüsüyle belirlenir ve bu görüntüyü $I$ sıfırlamalıdır. Bir sol ideal $I$ ve bir sol $R$-modül $N$ için şunu tanımlayalım:
$$ N[I] = \{ n \in N : an = 0 \text{ şu değerlerin her biri için: } a \in I \} . $$

::: proposition prop:hadj-cyclic-hom (Devirli bir modülden çıkan dönüşümler)
1. $I$, $R$'nin bir sol ideali ve $N$ bir sol $R$-modül olsun. $\operatorname{Hom}_R(R/I, N) \to N[I]$, $f \mapsto f(1 + I)$ dönüşümü değişmeli gruplar arasında bir izomorfizmadır.
2. $R$ bir esas ideal bölgesi olsun, $a, b \in R$ sıfırdan farklı olsun ve $d = \gcd(a, b)$ olsun. O zaman $R$-modülleri olarak $\operatorname{Hom}_R(R/(a), R/(b)) \cong R/(d)$ olur. Homomorfizmalar, $c \in R$ için $x + (a) \mapsto c\tfrac{b}{d}x + (b)$ biçimindedir ve $c$ ile $c'$ aynı dönüşümü ancak ve ancak $c \equiv c' \pmod d$ ise verir.
:::

::: proof
1. $n = f(1 + I)$ olsun. $a \in I$ için $an = f(a + I) = f(0) = 0$ olur, yani $n \in N[I]$. Tersine, $n \in N[I]$ için $f_n(r + I) = rn$ olsun. $r + I = r' + I$ ise $r - r' \in I$ ve $(r - r')n = 0$ olur. Böylece $f_n$ iyi tanımlıdır ve $R$-doğrusaldır. $f(r + I) = rf(1 + I)$ olduğundan $f \mapsto f(1 + I)$ ile $n \mapsto f_n$ dönüşümleri birbirinin tersidir. İkisi de toplamsaldır.

2. Burada $R$ değişmelidir, dolayısıyla $N[I]$ bir alt modüldür ve 1. maddedeki dönüşüm $R$-doğrusaldır. $N = R/(b)$ ve $I = (a)$ olsun. $a = da'$ ve $b = db'$ yazalım; burada $a'$ ile $b'$ aralarında asaldır. $x \in R$ için $b \mid ax$ ancak ve ancak $b' \mid a'x$ ise, yani $b' \mid x$ ise gerçekleşir. Böylece $N[(a)]$, $cb' + (b)$ sınıflarının kümesidir. $R$'den $N[(a)]$'ya giden $c \mapsto cb' + (b)$ örten dönüşümünün çekirdeği $\{c : db' \mid cb'\} = (d)$ olur. 1. madde gereğince $1 + (a)$'yı $cb' + (b)$'ye gönderen homomorfizma $x + (a) \mapsto cb'x + (b)$ dönüşümüdür.
:::

::: lean prop:hadj-cyclic-hom
:::

$R = \mathbb{Z}$ için 2. madde @prop:modh-hom-cyclic önermesidir. $\mathbb{Z}/4 \to \mathbb{Z}/6$ için $d = 2$ ve $b/d = 3$ bulunur, yani iki homomorfizma $x \mapsto 0$ ve $x \mapsto 3x$ dönüşümleridir. @fig:hadj-cyclic ikincisini çiziyor. $R = k[x]$ için 2. madde, @sec:hadj-commuting kısmının aracıdır.

::: figure fig:hadj-cyclic {fig=a6-hadj-cyclic width=0.85}
$\mathbb{Z}/4 \to \mathbb{Z}/6$ homomorfizmaları. (a) İki saat üzerinde $x \mapsto 3x$ dönüşümü: $0$ ve $2$, $0$'a; $1$ ve $3$, $3$'e gider. (b) $1$'in görüntüsü için adaylar: $\mathbb{Z}/6$'nın bir $y$ elemanı ancak ve ancak $4y = 0$ ise bir homomorfizma verir ve yalnızca $y = 0$ ile $y = 3$ bunu sağlar.
:::

::: example ex:hadj-cyclic (Tam sayılar üzerinde homomorfizma grupları)
1. $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}/n, \mathbb{Z}) = 0$, çünkü $\mathbb{Z}$'de $n$ ile sıfırlanan sıfırdan farklı eleman yoktur.
2. $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}/n, \mathbb{Q}/\mathbb{Z}) \cong \mathbb{Z}/n$. $\mathbb{Q}/\mathbb{Z}$'de $n$ ile sıfırlanan elemanlar $0, \tfrac1n, \dots, \tfrac{n-1}{n}$ sınıflarıdır.
3. $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Q}, \mathbb{Z}) = 0$. $f: \mathbb{Q} \to \mathbb{Z}$ toplamsal olsun. Her $n \geq 1$ için $f(1) = nf(\tfrac1n)$ olur, yani her $n$ sayısı $f(1)$'i böler ve $f(1) = 0$ çıkar. O zaman $bf(\tfrac ab) = f(a) = af(1) = 0$ olur, dolayısıyla $f(\tfrac ab) = 0$.
4. Her değişmeli grup $M$ için $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}, M) \cong M$ (@prop:modh-hom-from-r).
:::

## Toplamlar ve çarpımlar

Bir direkt toplamdan çıkan dönüşüm, her toplam terimi üzerinde bir dönüşümden oluşan bir ailedir. Bir çarpıma giden dönüşüm ise koordinat dönüşümlerinin bir ailesidir. $\iota_i: M_i \to \bigoplus_i M_i$ içerme dönüşümleri, $\pi_j: \prod_j N_j \to N_j$ izdüşümler olsun.

::: proposition prop:hadj-sums-products (Hom, toplamlar ve çarpımlar)
$(M_i)_{i \in I}$ ve $(N_j)_{j \in J}$ sol $R$-modüllerinin aileleri olsun; $M$ ve $N$ de sol $R$-modüller olsun.

1. $\operatorname{Hom}_R\bigl(\bigoplus_i M_i, N\bigr) \cong \prod_i \operatorname{Hom}_R(M_i, N)$, $f \mapsto (f\iota_i)_i$.
2. $\operatorname{Hom}_R\bigl(M, \prod_j N_j\bigr) \cong \prod_j \operatorname{Hom}_R(M, N_j)$, $f \mapsto (\pi_j f)_j$.
3. $I$ ve $J$ sonluysa $\operatorname{Hom}_R\bigl(\bigoplus_i M_i, \bigoplus_j N_j\bigr)$, $f_{ji} \in \operatorname{Hom}_R(M_i, N_j)$ olan $[f_{ji}]$ matrislerinin grubudur ve bileşke, matris çarpımıdır.
:::

::: proof
1. $\bigoplus_i M_i$'nin her elemanı sonlu bir $\sum_i \iota_i(m_i)$ toplamıdır, dolayısıyla $f$, $f\iota_i$ dönüşümleriyle belirlenir. Tersine, $f_i: M_i \to N$ dönüşümleri için $f\bigl((m_i)_i\bigr) = \sum_i f_i(m_i)$ dönüşümü sonlu bir toplamdır, $R$-doğrusaldır ve $f\iota_i = f_i$ sağlanır. Bu birebir ve örten dönüşüm toplamsaldır.

2. Çarpıma giden bir $f$ dönüşümü, koordinatları $\pi_j f$ ile belirlenir. Tersine, $f_j: M \to N_j$ dönüşümleri için $m \mapsto (f_j(m))_j$ dönüşümü $R$-doğrusaldır ve koordinatları $f_j$'dir.

3. Sonlu $J$ için direkt toplam ve çarpım aynı modüldür. 1. ve 2. maddeler gereğince $f$, $f_{ji} = \pi_j f \iota_i$ dönüşümleriyle belirlenir. $\bigoplus_j N_j$'den çıkan bir $g$ için $\sum_j \iota_j \pi_j = 1$ kuralı $\pi_k g f \iota_i = \sum_j (\pi_k g \iota_j)(\pi_j f \iota_i)$ eşitliğini verir.
:::

::: lean prop:hadj-sums-products
:::

Üçüncü madde $J$'nin sonlu olmasını ister. Sonsuz $J$ için $\bigoplus_j N_j$'ye giden bir dönüşümün sonsuz sayıda sıfırdan farklı $\pi_j f$ koordinatı olabilir. Bu yüzden $\operatorname{Hom}(M, \bigoplus_j N_j)$, $\bigoplus_j \operatorname{Hom}(M, N_j)$'den büyük olabilir. $M = \bigoplus_{n \geq 1} \mathbb{Z}$ ve $J = \{1, 2, \dots\}$ olsun. $M$'nin birim dönüşümü $\operatorname{Hom}(M, \bigoplus_j \mathbb{Z})$ içindedir ama bütün koordinatları sıfırdan farklıdır, dolayısıyla $\bigoplus_j \operatorname{Hom}(M, \mathbb{Z})$ içinde değildir. Aynı şekilde 1. madde bir toplam değil, bir çarpım verir: $\operatorname{Hom}_{\mathbb{Z}}\bigl(\bigoplus_{n \geq 1} \mathbb{Z}, \mathbb{Z}\bigr) \cong \prod_{n \geq 1} \mathbb{Z}$ ve bu grup sayılabilir değildir.

## Sonlu değişmeli gruplar

$A = \bigoplus_i \mathbb{Z}/a_i$ ve $B = \bigoplus_j \mathbb{Z}/b_j$ olsun. @prop:hadj-sums-products ve @prop:hadj-cyclic-hom gereğince şu izomorfizma vardır:
$$ \operatorname{Hom}_{\mathbb{Z}}(A, B) \cong \bigoplus_{i, j} \mathbb{Z}/\gcd(a_i, b_j) . $$ {#eq:hadj-hom-groups}
Bu, @eq:tnsm-groups içindeki $A \otimes B$ için bulunan devirli grup listesinin aynısıdır. Dolayısıyla sonlu değişmeli gruplar için, @alg:tnsm-groups içindeki değişmez çarpanlarla, $\operatorname{Hom}(A, B) \cong A \otimes B$ olur. İzomorfizma, $A$ ve $B$ için seçilen ayrışımlara bağlıdır.

::: algorithm alg:hadj-hom-groups (Sonlu değişmeli gruplar arasında Hom) {lean="none: the proof needs the second part of the result on Hom between cyclic groups, which is not in Lean yet"}
Girdi: $A$'nın $u_i$ üreteçleriyle $a_1 \mid \dots \mid a_s$ değişmez çarpanları ve $B$'nin $w_j$ üreteçleriyle $b_1 \mid \dots \mid b_t$ değişmez çarpanları. Çıktı: $\operatorname{Hom}(A, B)$'nin değişmez çarpanları ve @eq:hadj-hom-groups içindeki her devirli toplam teriminin bir üreteci.

1. her $(i, j)$ çifti için: $g_{ij} \gets \gcd(a_i, b_j)$
2. $\varphi_{ij} \gets$ $u_i \mapsto (b_j/g_{ij})\, w_j$ ve $k \neq i$ için $u_k \mapsto 0$ olan dönüşüm
3. $d_1 \mid \dots \mid d_u \gets$ $\bigoplus_{i, j} \mathbb{Z}/g_{ij}$ grubunun değişmez çarpanları (@alg:tnsm-groups algoritmasının 2'den 7'ye kadar olan adımları)
4. $d_1, \dots, d_u$ değerlerini ve $\varphi_{ij}$ dönüşümlerini döndürün

$\varphi_{ij}$ dönüşümünün mertebesi $g_{ij}$'dir ve $\operatorname{Hom}(A, B)$'nin mertebesi $\prod_{i, j} g_{ij}$'dir.
:::

$A = B = \mathbb{Z}/2 \oplus \mathbb{Z}/4$ için en büyük ortak bölenler $2, 2, 2, 4$'tür. Böylece $\operatorname{End}(A)$ halkasının $32$ elemanı vardır ve bir grup olarak $(\mathbb{Z}/2)^3 \oplus \mathbb{Z}/4$'tür. `examples/A6/hom` içindeki `HomGroups` fonksiyonu bu algoritmayı izler ve `TestHomGroups` testi bu sayıları kontrol eder.

::: check chk:hadj-hom
1. $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}/6, \mathbb{Z}/9)$ grubunu bulun ve dönüşümlerini listeleyin.
2. $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}/4 \oplus \mathbb{Z}, \mathbb{Q}/\mathbb{Z})$ grubunu bulun.
3. $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Q}/\mathbb{Z}, \mathbb{Z}) = 0$ olduğunu gösterin.
4. $\operatorname{End}_{\mathbb{Z}}(\mathbb{Z}/3 \oplus \mathbb{Z}/9)$ halkasının mertebesini bulun.
:::
