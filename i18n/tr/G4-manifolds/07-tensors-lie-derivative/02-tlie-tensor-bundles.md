---
title: Tensör demetleri
source: content/G4-manifolds/07-tensors-lie-derivative/02-tlie-tensor-bundles.md
source_hash: "ca7127b1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir kovektör tek bir teğet vektör alır ve doğrusal olarak bir sayı verir. Bir iç çarpım iki vektör alır ve her birinde doğrusaldır. Bu kısım, her vektörde doğrusal olan $k$ vektörlü fonksiyonları $M$ üzerinde vektör demetleri olarak toplar ve tensör alanlarını bu demetlerin kesitleri olarak tanımlar.

## Bir vektör uzayında kovaryant tensörler

$V$, $n$ boyutlu bir gerçek vektör uzayı olsun. $V$ üzerinde $k$. mertebeden bir **kovaryant tensör** (covariant tensor), yani kovaryant $k$-tensör, bir [[multilinear-map|çok doğrusal]] $A \colon V^k \to \mathbb{R}$ fonksiyonudur (@def:wedge-multilinear). $V$ üzerindeki kovaryant $k$-tensörler bir $T^k(V^*)$ vektör uzayı oluşturur. Bir $1$-tensör bir kovektördür, yani $T^1(V^*) = V^*$ olur ve bir $2$-tensör bir [[bilinear-form|çift doğrusal form]]dur (@def:form-bilinear). $T^0(V^*) = \mathbb{R}$ koyarız.

$A \in T^k(V^*)$ ile $B \in T^l(V^*)$ tensörlerinin tensör çarpımı, şu $(k + l)$-tensördür:
$$ (A \otimes B)(v_1, \dots, v_{k + l}) = A(v_1, \dots, v_k) \, B(v_{k + 1}, \dots, v_{k + l}) . $$
Bu çarpım $(A, B)$ çiftinde çift doğrusaldır ve birleşmelidir. $e_1, \dots, e_n$, $V$'nin bir tabanı ve $\varepsilon^1, \dots, \varepsilon^n$ dual tabanı olsun. $A$ çok doğrusal olduğundan, bir $k$-tensör $A$, $A_{i_1 \dots i_k} = A(e_{i_1}, \dots, e_{i_k})$ bileşenleriyle belirlenir ve
$$ A = \sum_{i_1, \dots, i_k} A_{i_1 \dots i_k} \, \varepsilon^{i_1} \otimes \dots \otimes \varepsilon^{i_k} . $$ {#eq:tlie-tensor-basis}
$\varepsilon^i(e_j) = \delta^i_j$ olduğundan, iki taraf da taban vektörlerinin her $(e_{j_1}, \dots, e_{j_k})$ listesinde aynı değeri alır. Böylece $n^k$ tane $\varepsilon^{i_1} \otimes \dots \otimes \varepsilon^{i_k}$ tensörü $T^k(V^*)$ uzayını gerer. Bunların taban vektörleri listelerindeki değerleri bağımsız olduklarını gösterir. Yani bunlar bir tabandır ve $\dim T^k(V^*) = n^k$ olur. @thm:tp-basis gereğince $T^k(V^*)$, $k$ çarpanlı $V^* \otimes \dots \otimes V^*$ [[tensor-product|tensör çarpımı]]dır.

Bir $k$-tensör, argümanlarından ikisi yer değiştirince değişmiyorsa simetriktir. $k = 2$ için $A$'nın tabandaki matrisi (@def:form-matrix) $(A_{ij})$ matrisidir ve $A$ ancak ve ancak bu matris simetrik ise simetriktir. İki kovektörün simetrik çarpımı şu simetrik tensördür:
$$ \alpha \beta = \tfrac{1}{2} (\alpha \otimes \beta + \beta \otimes \alpha) , \qquad \alpha^2 = \alpha\alpha = \alpha \otimes \alpha . $$ {#eq:tlie-symmetric-product}
Simetrik bir $2$-tensör $A = \sum_{i, j} A_{ij} \, \varepsilon^i \varepsilon^j$ biçimindedir. $i \le j$ olan $\varepsilon^i \varepsilon^j$ çarpımları, boyutu $n(n + 1)/2$ olan simetrik $2$-tensörlerin bir tabanıdır. Bu gösterimde $\mathbb{R}^2$'nin standart iç çarpımı $dx^2 + dy^2$ olur ve G3'teki $E \, du^2 + 2F \, du \, dv + G \, dv^2$ birinci temel formu her noktada simetrik bir $2$-tensördür.

Taban $\tilde{e}_j = \sum_i P^i_j e_i$ olarak değişince, çok doğrusallık gereğince bileşenler şuna dönüşür:
$$ \tilde{A}_{j_1 \dots j_k} = A(\tilde{e}_{j_1}, \dots, \tilde{e}_{j_k}) = \sum_{i_1, \dots, i_k} A_{i_1 \dots i_k} \, P^{i_1}_{j_1} \cdots P^{i_k}_{j_k} , $$ {#eq:tlie-tensor-change}
$k = 2$ için bu $\tilde{A} = P^{\mathsf T} A P$ olur. Bu, bir çift doğrusal formun matrisi için bilinen kuraldır.

## Tensör demetleri

$M$, pürüzsüz bir $n$-manifold olsun. Bu kurulumu her teğet uzaya uygulayın. $M$ üzerindeki kovaryant $k$-tensörlerin **tensör demeti** (tensor bundle) şudur:
$$ T^k T^*M = \bigsqcup_{p \in M} T^k(T_p^*M) , $$
burada izdüşüm, $T_pM$ üzerindeki bir tensörü $p$'ye gönderir. Bir $(U, (x^i))$ haritası $T_pM$'nin $\partial/\partial x^i|_p$ tabanını ve böylece $p$'deki her tensörün bileşenlerini verir. Demetin doğal haritası, $p$'deki bir $A$ tensörünü $(x^1(p), \dots, x^n(p))$ noktasına ve $n^k$ tane $A_{i_1 \dots i_k}$ bileşenine gönderir. Sonraki önerme, iki haritanın tabanları için @eq:tlie-tensor-change eşitliğidir.

::: proposition prop:tlie-change-of-components (Bileşenlerin değişimi) {lean="none: this library has not stated it yet"}
$(U, (x^i))$ ve $(\tilde{U}, (\tilde{x}^j))$, $M$'nin haritaları ve $A$, $p \in U \cap \tilde{U}$ noktasında bir kovaryant $k$-tensör olsun. Bileşenlerinin iki haritadaki değerleri şu bağıntıyla ilişkilidir:
$$ \tilde{A}_{j_1 \dots j_k} = \sum_{i_1, \dots, i_k} A_{i_1 \dots i_k} \, \frac{\partial x^{i_1}}{\partial \tilde{x}^{j_1}}(p) \cdots \frac{\partial x^{i_k}}{\partial \tilde{x}^{j_k}}(p) . $$ {#eq:tlie-change-of-components}
$k = 2$ için bu $\tilde{A} = J^{\mathsf T} A J$ olur. Burada $J$, elemanları $J^i_j = \partial x^i/\partial \tilde{x}^j(p)$ olan matristir.
:::

::: proof
Haritaların rolleri birbiriyle yer değiştirdiğinde, @prop:tgt-change-of-coordinates gereğince $\partial/\partial \tilde{x}^j|_p = \sum_i (\partial x^i/\partial \tilde{x}^j)(p) \, \partial/\partial x^i|_p$ olur. Böylece @eq:tlie-tensor-change içindeki $P$ matrisinin elemanları $P^i_j = \partial x^i/\partial \tilde{x}^j(p)$ olur ve bu $J$'dir.
:::

$k = 1$ için bu, kovektörler için @eq:tgt-covector-change kuralının öbür taraftan okunuşudur. $J$'nin elemanları $p$'nin pürüzsüz fonksiyonlarıdır ve $J$ tersinirdir, tersi $(\partial \tilde{x}^j/\partial x^i)$ matrisidir. Yani bileşenlerin değişimi, $\mathbb{R}^{n^k}$'nin tersinir doğrusal dönüşümlerinden oluşan pürüzsüz bir ailedir: $T^*M$'nin geçiş fonksiyonunun $(J^{\mathsf T}) \otimes \dots \otimes (J^{\mathsf T})$ tensör kuvvetidir. Bu dönüşümler koçevrim koşulunu sağlar. Bu nedenle @thm:vbd-cocycle ve @sec:vbd-constructions gereğince $T^kT^*M$, rankı $n^k$ olan bir vektör demetidir, yani $T^*M \otimes \dots \otimes T^*M$ tensör kuvvetidir. Bileşenlerin değişimi simetriyi koruduğundan, simetrik tensörler bir altdemet oluşturur. Bu altdemetin rankı $\binom{n + k - 1}{k}$'dir; $k = 2$ için bu, $n(n + 1)/2$'dir.

::: definition def:tlie-tensor-field (Tensör alanı)
$M$ üzerinde $k$. mertebeden bir kovaryant **tensör alanı** (tensor field), $T^kT^*M$ demetinin bir $A$ kesitidir: her $p$ noktasına, $T_pM$ üzerinde bir $k$-tensör $A_p$ karşılık getirir. $M \to T^kT^*M$ dönüşümü olarak pürüzsüzse pürüzsüzdür ve her $A_p$ simetrikse simetriktir.
:::

::: lean def:tlie-tensor-field
:::

Bir haritada bir tensör alanı şöyledir:
$$ A = \sum_{i_1, \dots, i_k} A_{i_1 \dots i_k} \, dx^{i_1} \otimes \dots \otimes dx^{i_k} , \qquad A_{i_1 \dots i_k} = A\Big( \frac{\partial}{\partial x^{i_1}}, \dots, \frac{\partial}{\partial x^{i_k}} \Big) , $$ {#eq:tlie-tensor-components}
ve $A$ ancak ve ancak bir atlasın her haritasında bileşen fonksiyonları pürüzsüz ise pürüzsüzdür. Bir $1$-tensör alanı bir kovektör alanıdır ve bir $0$-tensör alanı bir fonksiyondur.

Bir tensör alanı ve $k$ vektör alanı, $p$ noktasındaki değeri $A_p(X_{1,p}, \dots, X_{k,p})$ olan bir $A(X_1, \dots, X_k)$ fonksiyonu verir. $A$ ve $X_i$ pürüzsüzse bu fonksiyon pürüzsüzdür, çünkü bir haritada $\sum A_{i_1 \dots i_k} X_1^{i_1} \cdots X_k^{i_k}$ olur. Tersine, tüm pürüzsüz $X_i$ alanları için $A(X_1, \dots, X_k)$ pürüzsüzse $A$ pürüzsüzdür. Bunu bir haritanın $p$ noktası yakınında görmek için $\psi$, $p$ yakınında $1$ olan ve desteği haritada kalan bir tümsek fonksiyonu olsun (@prop:pou-cutoff). $\psi \, \partial/\partial x^i$ alanları, dışarıda $0$ konarak $M$ üzerinde pürüzsüz alanlara genişletilir ve $p$ yakınında $A(\psi \, \partial/\partial x^{i_1}, \dots)$ fonksiyonu $A_{i_1 \dots i_k}$ bileşenidir.

$A(X_1, \dots, X_k)$ fonksiyonu her alanda $C^\infty(M)$ üzerinde doğrusaldır: $A(\dots, fX_i, \dots) = f A(\dots, X_i, \dots)$, çünkü $p$'deki değer yalnızca $p$'deki vektörlere bağlıdır. Parantez bu testi geçemez, çünkü türetme kuralı gereğince $[X, fY] = f[X, Y] + (Xf) Y$ olur. Bu yüzden $(X, Y) \mapsto \omega([X, Y])$ dönüşümü, $\omega = 0$ olmadıkça bir tensör alanı değildir.

## Tensör alanlarının geri çekilmesi

$F \colon M \to N$ pürüzsüz bir dönüşüm ve $A$, $N$ üzerinde bir kovaryant $k$-tensör alanı olsun. Geri çekmesi, $M$ üzerinde şu tensör alanıdır:
$$ (F^*A)_p(v_1, \dots, v_k) = A_{F(p)}\big( dF_p(v_1), \dots, dF_p(v_k) \big) . $$ {#eq:tlie-pullback-tensor}
$k = 1$ için bu @eq:tlie-pullback-covector eşitliğidir. Tanımdan $F^*(A \otimes B) = F^*A \otimes F^*B$ ve $F^*(hA) = (h \circ F) \, F^*A$ çıkar. @eq:tlie-pullback-rules ile koordinatlarda geri çekme bir yerine koymadır: $y^j$ yerine $F^j(\mathbf{x})$, her $dy^j$ yerine $\sum_i (\partial F^j/\partial x^i) \, dx^i$ yazın ve çarpımları açın. Böylece $A$ pürüzsüzse $F^*A$ da pürüzsüzdür. $k = 2$ için $F^*A$'nın matrisi $DF^{\mathsf T} \, (A \circ F) \, DF$ olur. $F$ bir harita değişimi ise bu @prop:tlie-change-of-components önermesidir.

::: example ex:tlie-polar-metric (Kutupsal koordinatlarda düzlem)
$\mathbb{R}^2$ üzerinde $g = dx^2 + dy^2$ olsun ve @ex:tlie-polar-pullback örneğindeki gibi $P(r, t) = (r\cos t, r\sin t)$ alın. $dx = \cos t \, dr - r\sin t \, dt$ ve $dy = \sin t \, dr + r\cos t \, dt$ ile $dr \, dt$ içeren terimler birbirini götürür ve
$$ P^*g = (\cos t \, dr - r\sin t \, dt)^2 + (\sin t \, dr + r\cos t \, dt)^2 = dr^2 + r^2 \, dt^2 . $$ {#eq:tlie-polar-metric}
Matris $\operatorname{diag}(1, r^2)$ olur. Bu, sütunları $(\cos t, \sin t)$ ve $(-r\sin t, r\cos t)$ olan $J = DP$ matrisi için $J^{\mathsf T} J$ matrisidir.
:::

::: check chk:tlie-tensor-bundles
1. $\dim V = 2$ iken $T^3(V^*)$ uzayının boyutu kaçtır? $\mathbb{R}^3$ üzerindeki simetrik $2$-tensörlerin uzayının boyutu kaçtır?
2. $dx \otimes dy$ simetrik midir? Onu, simetrik bir tensörle argümanları yer değiştirince işaret değiştiren bir tensörün toplamı olarak yazın.
3. $c(s) = (\cos s, \sin s)$, $\mathbb{R}$'den $\mathbb{R}^2$'ye bir dönüşüm olsun. $c^*(dx^2 + dy^2)$ ve $c^*(x \, dx + y \, dy)$ ifadelerini hesaplayın.
:::
