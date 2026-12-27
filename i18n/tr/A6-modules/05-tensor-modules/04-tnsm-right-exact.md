---
title: Sağdan tamlık
source: content/A6-modules/05-tensor-modules/04-tnsm-right-exact.md
source_hash: "4232c536"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Dönüşümlerin tensör çarpımı

$f : M \to M'$ ve $g : N \to N'$, sırasıyla sağ ve sol $R$-modüllerinin homomorfizmaları olsun. $(m, n) \mapsto f(m) \otimes g(n)$ dönüşümü her değişkende toplamsaldır ve dengelidir:
$$ f(mr) \otimes g(n) = f(m)r \otimes g(n) = f(m) \otimes r\,g(n) = f(m) \otimes g(rn) . $$
Böylece @thm:tnsm-universal şu koşulu sağlayan bir $f \otimes g : M \otimes_R N \to M' \otimes_R N'$ homomorfizması verir:
$$ (f \otimes g)(m \otimes n) = f(m) \otimes g(n) . $$
Saf tensörler üzerinde kontrol edersek $(f'f) \otimes (g'g) = (f' \otimes g')(f \otimes g)$ ve $\mathrm{id}_M \otimes \mathrm{id}_N = \mathrm{id}$ elde ederiz. Vektör uzayları için bu, @prop:tp-map-product ile verilen dönüşümdür. $f \otimes \mathrm{id}_N$ yerine $f \otimes 1$ yazarız.

## Sıfıra dönüşen birebir bir dönüşüm

Şu dizi tamdır:
$$ 0 \to \mathbb{Z} \xrightarrow{\ 2\ } \mathbb{Z} \xrightarrow{\ \pi\ } \mathbb{Z}/2 \to 0 $$
@ex:exsq-two örneğindeki bu diziyi $\mathbb{Z}/2$ ile tensörleyin. @prop:tnsm-unit ve @prop:tnsm-cyclic-groups gereğince her terim $\mathbb{Z}/2$ olur ve ilk dönüşüm şuna dönüşür:
$$ (2 \otimes \mathrm{id})(k \otimes b) = 2k \otimes b = k \otimes 2b = k \otimes 0 = 0 , $$
$\pi \otimes \mathrm{id}$ ise bir izomorfizmadır. Şu yeni dizi tamdır:
$$ \mathbb{Z}/2 \xrightarrow{\ 0\ } \mathbb{Z}/2 \xrightarrow{\ \cong\ } \mathbb{Z}/2 \to 0 $$
Ama başına $0 \to$ eklenince tam değildir (@fig:tnsm-not-left-exact). $2\mathbb{Z} \cong \mathbb{Z}$ farkıyla bu, @ex:tnsm-2z örneğidir.

::: figure fig:tnsm-not-left-exact {fig=a6-tnsm-not-left-exact width=0.9}
Tensörleme birebir bir dönüşümü bozabilir. (a) $\mathbb{Z}$ üzerinde $2$ ile çarpma birebirdir; içi boş tek sayılar görüntüsünde değildir. (b) Bunun $\mathbb{Z}/2$ ile tensör çarpımı, $\mathbb{Z} \otimes \mathbb{Z}/2 \cong \mathbb{Z}/2$ üzerindeki $2 \otimes \mathrm{id}$ dönüşümüdür. $1 \otimes 1$ elemanını $2 \otimes 1 = 1 \otimes 2 = 0$ elemanına gönderir, yani sıfır dönüşümdür.
:::

Demek ki tensörleme soldan tam değildir, ama sağdan tamdır.

## Sağdan tamlık

::: theorem thm:tnsm-right-exact (Tensör çarpımı sağdan tamdır)
$N$ bir sol $R$-modül olsun ve sağ $R$-modüllerinin şu dizisi tam olsun:
$$ M' \xrightarrow{\ f\ } M \xrightarrow{\ g\ } M'' \to 0 $$
O zaman şu dizi de tamdır:
$$ M' \otimes_R N \xrightarrow{\ f \otimes 1\ } M \otimes_R N \xrightarrow{\ g \otimes 1\ } M'' \otimes_R N \to 0 $$
Aynı biçimde, sol $R$-modüllerinin tam bir $N' \to N \to N'' \to 0$ dizisi, her sağ $R$-modülü $M$ için tam bir $M \otimes_R N' \to M \otimes_R N \to M \otimes_R N'' \to 0$ dizisi verir.
:::

::: proof
İlk kısmı ispatlayalım. $L = \operatorname{im}(f \otimes 1)$ olsun.

$g \otimes 1$ örtendir, çünkü $M'' \otimes_R N$ içindeki her $g(m) \otimes n$ saf tensörü $(g \otimes 1)(m \otimes n)$ olarak yazılır.

$L \subseteq \ker(g \otimes 1)$, çünkü $(g \otimes 1)(f \otimes 1) = (gf) \otimes 1 = 0$.

$\ker(g \otimes 1) \subseteq L$. $g \otimes 1$, $\bar g(m \otimes n + L) = g(m) \otimes n$ ile tanımlanan bir $\bar g : (M \otimes_R N)/L \to M'' \otimes_R N$ dönüşümü indükler. $\bar g$ için bir sol ters $h$ kuracağız. $m'' \in M''$ için $g(m) = m''$ olacak şekilde bir $m$ seçin ve şunu tanımlayın:
$$ \beta(m'', n) = m \otimes n + L . $$
Bu, $m$'nin seçimine bağlı değildir: $g(m_1) = m''$ ise bir $m'$ için $m - m_1 = f(m')$ olur, dolayısıyla $(m - m_1) \otimes n \in L$ olur. $\beta$ dönüşümü dengelidir, çünkü $g(m + m_1) = g(m) + g(m_1)$, $g(mr) = g(m)r$ ve $mr \otimes n = m \otimes rn$. Böylece @thm:tnsm-universal, $h(g(m) \otimes n) = m \otimes n + L$ olan bir $h$ verir. O zaman $h\bar g$, $(M \otimes_R N)/L$ modülünü üreten $m \otimes n + L$ sınıflarını sabit bırakır, yani $h\bar g = \mathrm{id}$ olur. Demek ki $\bar g$ birebirdir ve $\ker(g \otimes 1) = L$ olur.
:::

::: lean thm:tnsm-right-exact
:::

Böylece $M'' \otimes_R N$, $M \otimes_R N$ modülünün $M' \otimes_R N$ modülünün görüntüsüne göre bölüm modülüdür. Bölüm 7, $- \otimes_R N$ birebir her dönüşümü birebir bırakıyorsa, dolayısıyla her tam diziyi tam bırakıyorsa $N$ modülüne düz der. Yukarıdaki örneğe göre $\mathbb{Z}/2$, $\mathbb{Z}$ üzerinde düz değildir.

## Direkt toplamlar

::: proposition prop:tnsm-direct-sums (Tensör çarpımları ve direkt toplamlar)
$(M_i)_{i \in I}$ sağ $R$-modüllerinden oluşan bir aile ve $N$ bir sol $R$-modül olsun. O zaman şu izomorfizma vardır:
$$ \Bigl(\bigoplus_{i \in I} M_i\Bigr) \otimes_R N \cong \bigoplus_{i \in I} (M_i \otimes_R N), \qquad (m_i)_i \otimes n \mapsto (m_i \otimes n)_i . $$
Aynı biçimde, bir sağ $R$-modülü $M$ ve sol $R$-modüllerinden oluşan bir $N_j$ ailesi için $M \otimes_R \bigoplus_j N_j \cong \bigoplus_j (M \otimes_R N_j)$ olur.
:::

::: proof
$m = (m_i)_i$ için yalnızca sonlu sayıda $m_i$ sıfırdan farklıdır, dolayısıyla $(m, n) \mapsto (m_i \otimes n)_i$ dönüşümü $\bigoplus_i (M_i \otimes_R N)$ içine giden dengeli bir dönüşümdür. Böylece @thm:tnsm-universal, $\Phi(m \otimes n) = (m_i \otimes n)_i$ olan bir $\Phi$ verir. $\iota_i$ içerme dönüşümleriyle (@def:modh-direct-sum) $\Psi(x) = \sum_i (\iota_i \otimes 1)(x_i)$ olsun. O zaman $\Psi\Phi(m \otimes n) = m \otimes n$ olur ve $x$ yalnızca bir sıfırdan farklı $x_k = m_k \otimes n$ koordinatına sahipse $\Phi\Psi(x) = x$ olur. Bu tür elemanlar direkt toplamı üretir, dolayısıyla $\Phi$ ve $\Psi$ birbirinin tersidir.
:::

::: lean prop:tnsm-direct-sums
:::

Örneğin $(\mathbb{Z} \oplus \mathbb{Z}/4) \otimes \mathbb{Z}/10 \cong \mathbb{Z}/10 \oplus \mathbb{Z}/2$.

## Serbest modüller

Bir [[free-module|serbest modül]], $R$'nin kopyalarının direkt toplamıdır (@def:modh-free).

::: theorem thm:tnsm-free (Serbest modüllerin tensör çarpımları)
$R$ bir halka olsun.

1. Her sol $R$-modülü $M$ için, sol $R$-modülleri olarak $R^n \otimes_R M \cong M^n$ olur ve izomorfizma $(r_1, \dots, r_n) \otimes m \mapsto (r_1 m, \dots, r_n m)$ ile verilir.
2. $R$ değişmeli olsun ve $E$ ile $F$, tabanları $(e_i)_{i \in I}$ ve $(f_j)_{j \in J}$ olan serbest $R$-modülleri olsun. O zaman $e_i \otimes f_j$ tensörleri $E \otimes_R F$ için bir tabandır. Dolayısıyla $R^m \otimes_R R^n \cong R^{mn}$ olur.
:::

::: proof
1. @prop:tnsm-direct-sums ve @prop:tnsm-unit gereğince
$$ R^n \otimes_R M \cong \bigoplus_{i = 1}^n (R \otimes_R M) \cong M^n, \qquad (r_i)_i \otimes m \mapsto (r_i \otimes m)_i \mapsto (r_i m)_i . $$
Her iki dönüşüm de @prop:tnsm-bimodule ile verilen etki için $R$-doğrusaldır.
2. $E = \bigoplus_i R e_i$ yazın. 1. maddedeki gibi, @prop:tnsm-direct-sums ve @prop:tnsm-unit, $E \otimes_R F \cong \bigoplus_{i \in I} F$ verir ve $e_i \otimes f_j$, $i$ konumundaki $f_j$ elemanına gider. Bu elemanlar $\bigoplus_i F$ için bir tabandır.
:::

::: lean thm:tnsm-free
:::

$x = \sum_i x_i e_i$ ve $y = \sum_j y_j f_j$ için $x \otimes y = \sum_{i, j} x_i y_j\, e_i \otimes f_j$ olur ve katsayılar matrisi $x y^{\mathsf T}$'dir. Örneğin $\mathbb{Z}^2 \otimes \mathbb{Z}^3$ içinde $(1, 2) \otimes (3, -1, 4)$ elemanının katsayıları $\begin{pmatrix} 3 & -1 & 4 \\ 6 & -2 & 8 \end{pmatrix}$ matrisidir. Bir saf tensörün katsayılar matrisinin rankı en çok $1$'dir, dolayısıyla $e_1 \otimes f_1 + e_2 \otimes f_2$ bir saf tensör değildir.

## Sunumdan tensör çarpımları

Sağdan tamlık, $M$ modülünün bir sunumunu $M \otimes_R N$ modülünün bir sunumuna dönüştürür. $R$ değişmeli olsun ve bir $l \times k$ matrisi $A$ için $M = R^l / AR^k$ olsun (@def:modh-presentation); yani $R^k \xrightarrow{A} R^l \to M \to 0$ tamdır. @thm:tnsm-right-exact ve @thm:tnsm-free teoreminin 1. maddesi gereğince şu dizi tamdır:
$$ N^k \xrightarrow{\ A\ } N^l \to M \otimes_R N \to 0 $$
Burada $A$, $N$ elemanlarından oluşan sütunlar üzerinde etki eder: $e_j \otimes n$, $Ae_j \otimes n = \sum_i a_{ij}\, e_i \otimes n$ elemanına, yani $(a_{1j} n, \dots, a_{lj} n)$ sütununa gider. Böylece $M \otimes_R N \cong N^l / AN^k$ olur. $N = R/I$ için bu, $A$ ile sunulan ve elemanları $I$ modülünde okunan modüldür.

$A = \begin{pmatrix} 4 & 6 \\ 6 & 4 \end{pmatrix}$ ile $M = \mathbb{Z}^2/A\mathbb{Z}^2$ alın. $2$ modülünde $A$ sıfırdır, dolayısıyla $M \otimes \mathbb{Z}/2 \cong (\mathbb{Z}/2)^2$ olur. $5$ modülünde $A$, $\begin{pmatrix} 4 & 1 \\ 1 & 4 \end{pmatrix}$ olur ve $\mathbb{Z}/5$ üzerinde rankı $1$'dir, dolayısıyla $M \otimes \mathbb{Z}/5 \cong \mathbb{Z}/5$ olur. $A$'nın Smith normal biçimi $\operatorname{diag}(2, 10)$, $M \cong \mathbb{Z}/2 \oplus \mathbb{Z}/10$ verir ve @eq:tnsm-groups ile uyuşur. Yöntem Smith normal biçimine ihtiyaç duymaz.

::: check chk:tnsm-right-exact
1. $0 \to \mathbb{Z} \xrightarrow{3} \mathbb{Z} \to \mathbb{Z}/3 \to 0$ dizisini $\mathbb{Z}/3$ ile tensörleyin. Hangi dönüşümler sıfır olur ve tamlık nerede bozulur?
2. Aynı diziyi $\mathbb{Z}/2$ ile tensörleyin. Sonuç, başında $0 \to$ olacak biçimde tam mıdır?
3. $\mathbb{Z}^2 \otimes \mathbb{Z}^2$ içindeki $(1, 2) \otimes (3, 1)$ elemanını $e_i \otimes f_j$ tabanında yazın.
4. @prop:tnsm-direct-sums ile $(\mathbb{Z} \oplus \mathbb{Z}/3) \otimes \mathbb{Z}/6$ modülünü bulun.
:::
