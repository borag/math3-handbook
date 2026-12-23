---
title: "Eğme ve türetilmiş denklikler"
source: content/A10-homological-algebra/13-total-derived-functors/07-tdrf-tilting.md
source_hash: "4870c568"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Eğme modülleri

İki halkanın modül kategorileri ancak ve ancak halkalardan birinin, endomorfizma halkası öteki halka olan sonlu üreteçli projektif bir üreteci varsa denktir (@thm:mrt-morita). Türetilmiş kategoriler için üretecin yerine daha zayıf bir şey koyabiliriz. $T$'nin kopyalarının sonlu direkt toplamlarının direkt toplam terimleri için $\operatorname{add} T$ yazın.

::: definition def:tdrf-tilting (Eğme modülü) {lean="none: Mathlib has no tilting modules and tilting complexes"}
Şu koşulları sağlayan bir $T$ sol $R$-modülüne **eğme modülü** (tilting module) denir:

1. $T$'nin sonlu üreteçli projektif modüllerle sonlu bir çözülümü vardır;
2. bütün $i > 0$ için $\operatorname{Ext}^i_R(T, T) = 0$'dır;
3. bütün $T^i$'leri $\operatorname{add} T$'de olan bir $0 \to R \to T^0 \to \dots \to T^r \to 0$ tam dizisi vardır.
:::

$S = \operatorname{End}_R(T)^{\mathrm{op}}$ olsun. O zaman $T$, $x \cdot s = s(x)$ ile bir $(R, S)$-çift modüldür. @thm:tdrf-adjunction gereğince şu funktör
$$ \Psi = T \otimes^{\mathbf{L}}_S -\colon \mathsf{D}(S) \to \mathsf{D}(R) \quad \text{şunun sol eşleniğidir:} \quad \Phi = \mathbf{R}\operatorname{Hom}_R(T, -) . $$ {#eq:tdrf-tilting-pair}

::: theorem thm:tdrf-tilting (Eğme modülleri denklik verir) {lean="none: the statement uses tilting modules and tilting complexes, which Mathlib does not have"}
$T$, $R$ üzerinde bir eğme modülü, $S = \operatorname{End}_R(T)^{\mathrm{op}}$ olsun. O zaman $\Phi\colon \mathsf{D}(R) \to \mathsf{D}(S)$ ve $\Psi$, üçgenlenmiş kategorilerin birbirinin tersi olan denklikleridir. $\Phi$, $T$'yi $S$'ye gönderir.
:::

::: proof
$u\colon P \to T$, 1. koşuldaki gibi bir çözülüm olsun, dolayısıyla $P$ sınırlı bir komplekstir.

*Birim.* $\operatorname{Hom}^\bullet_R(P, T)$ kompleksinin kohomolojisi $\operatorname{Ext}^i_R(T, T)$'dir. 2\. koşul gereğince $S \to \operatorname{Hom}^\bullet_R(P, T)$, $s \mapsto s \circ u$ dönüşümü, sağ $S$-modül komplekslerinin bir kuazi izomorfizmasıdır. $E$ sol $S$-modüllerin K-projektif bir kompleksi olsun. Koniye uygulanan @lem:tdrf-flat gereğince
$$ E \to \operatorname{Hom}^\bullet_R(P, T) \otimes_S E $$
bir kuazi izomorfizmadır. Burada $P$ sınırlıdır ve terimleri sonlu üreteçli ve projektiftir. @thm:tdrf-perfect-dual teoremindeki gibi
$$ \operatorname{Hom}^\bullet_R(P, T) \otimes_S E \to \operatorname{Hom}^\bullet_R(P, T \otimes_S E), \qquad (f \otimes y)(p) = (-1)^{|y||p|}f(p) \otimes y , $$
dönüşümü bir izomorfizmadır. Bileşke, $y$'yi $p \mapsto u(p) \otimes y$ dönüşümüne gönderir, çünkü $|p| \neq 0$ için $u(p) = 0$'dır. Bu, $E \to \Phi\Psi(E)$ birimidir. Dolayısıyla birim, $\mathsf{D}(S)$'nin her nesnesi için bir izomorfizmadır.

*Kobirim.* $\mathsf{D}(R)$'deki $X$ için kobirimi seçkin bir $\Psi\Phi(X) \to X \to Y \to \Psi\Phi(X)[1]$ üçgenine tamamlayın. $\Phi(X)$'in birimi ile kobirimin $\Phi$ görüntüsünün bileşkesi birim morfizmadır. Dolayısıyla kobirimin $\Phi$ görüntüsü bir izomorfizmadır ve $\Phi(Y) = 0$'dır. Yani bütün $n$ için $\operatorname{Hom}_{\mathsf{D}(R)}(T, Y[n]) = 0$'dır. Aynısı $\operatorname{add} T$'deki her modül için geçerlidir. 3\. koşuldaki diziyi kısa tam dizilere kesin ve bunların üçgenlerini sağdan sola doğru kullanın. Dolayısıyla bütün $n$ için $H^n(Y) = \operatorname{Hom}_{\mathsf{D}(R)}(R, Y[n]) = 0$'dır ve $Y = 0$'dır. Kobirim bir izomorfizmadır.
:::

Sonlu üreteçli projektif bir $T$ üreteci için teorem, kompleksler düzeyinde Morita teoremidir.

## Üç köşeli sıra

::: example ex:tdrf-tilting (Açılış sorusunun yanıtı)
$R$ ve $[i, j]$ modülleri @ex:tdrf-opening içindeki gibi olsun ve şunu alalım:
$$ T = P_1 \oplus P_3 \oplus S_3, \qquad S_3 = [3, 3] = P_3/P_2 . $$ {#eq:tdrf-tilting-module}
@fig:tdrf-summands üç toplam terimini gösterir. $0 \to P_2 \to P_3 \to S_3 \to 0$ çözülümü her $X$ modülü için şunu verir:
$$ \operatorname{Hom}_R(S_3, X) = \ker(X_3 \to X_2), \qquad \operatorname{Ext}^1_R(S_3, X) = \operatorname{coker}(X_3 \to X_2) . $$ {#eq:tdrf-ext-s}
İkinci uzay $X = P_1$, $P_3$ ve $S_3$ için $0$'dır, dolayısıyla 2. koşul sağlanır. $R = P_1 \oplus P_2 \oplus P_3$ olduğundan 3. koşul $0 \to R \to P_1 \oplus P_3 \oplus P_3 \to S_3 \to 0$ dizisidir. Dolayısıyla $T$ bir eğme modülüdür.

Farklı toplam terimleri arasındaki sıfırdan farklı dönüşümler, skalerler farkıyla, $P_1 \to P_3$ ve $P_3 \to S_3$'tür ve bileşkeleri $0$'dır. Dolayısıyla $\operatorname{End}_R(T)$'nin boyutu $5$'tir. $S = \operatorname{End}_R(T)^{\mathrm{op}}$ üzerindeki bir sol modül, bileşkesi $0$ olan bir $N_c \to N_b \to N_a$ sırasıdır; burada $a$, $b$, $c$; $P_1$, $P_3$, $S_3$'e aittir. Bu, @eq:tdrf-relation içindeki $R/ke_{13}$ cebiridir. Dolayısıyla $\mathsf{D}(R) \simeq \mathsf{D}(R/ke_{13})$'tür.
:::

::: figure fig:tdrf-summands {fig=a10-tdrf-summands width=0.85}
$T$'nin üç toplam terimi ve aralarındaki dönüşümler. Dolu bir nokta bir $k$ uzayıdır. İki okun bileşkesi $0$'dır, çünkü $P_1$'in $P_3$'teki görüntüsü $P_3 \to S_3$'ün $P_2$ çekirdeğindedir.
:::

$\Phi(X)$'in sırasının $a$, $b$ ve $c$'deki elemanları $X_1$, $X_3$ ve $\mathbf{R}\operatorname{Hom}_R(S_3, X)$'tir. @eq:tdrf-ext-s ile bütün görüntüleri elde ederiz. Boyutları $(a, b, c)$ sırasıyla yazarız.

| $X$ | $[1,1]$ | $[2,3]$ | $[1,3]$ | $[3,3]$ | $[2,2]$ | $[1,2]$ |
|---|---|---|---|---|---|---|
| $H^0(\Phi(X))$ | $(1,0,0)$ | $(0,1,0)$ | $(1,1,0)$ | $(0,1,1)$ | $0$ | $(1,0,0)$ |
| $H^1(\Phi(X))$ | $0$ | $0$ | $0$ | $0$ | $(0,0,1)$ | $(0,0,1)$ |

Dört modül modüllere gider, $[2, 2]$ ise $1$ derecesindeki bir modüle gider. $[1, 2] = P_2$ modülü iki kohomoloji grubu olan bir komplekse gider. Bu kompleks ayrışmazdır, çünkü $P_2$ öyledir; dolayısıyla kohomoloji gruplarının toplamı değildir. @eq:tdrf-relation-resolution gereğince bunun nedeni $\operatorname{Ext}^2_S(S_c, S_a) = k$'dir. @fig:tdrf-tilting iki halkayı da tek bir şeritte gösterir.

::: figure fig:tdrf-tilting {fig=a10-tdrf-tilting width=1.0}
Tek bir $\mathsf{D}^b(R) \simeq \mathsf{D}^b(S)$ kategorisinin bir parçası. Noktalar ayrışmaz nesnelerdir, oklar ise komşular arasındaki dönüşümlerdir. Dolu bölge: altı $R$-modül. Halkalar: $\Phi$'nin $S$-modüllere gönderdiği beş nesne.
:::

Her halka $0$ derecesindeki nesneler olarak kendi modüllerini seçer. İki seçimin dört ortak nesnesi vardır.

::: algorithm alg:tdrf-quiver (Bir sadak cebiri üzerinde Ext grupları)
Girdi: kapalı yolu olmayan, sıfır bağıntıları olan sonlu bir sadak ve sonlu bir cisim üzerinde iki $M$ ve $N$ temsili. Çıktı: $\operatorname{Ext}^i(M, N)$'nin boyutları.

1. Her $v$ köşesi için, $v$'ye giren okların görüntülerine göre $M_v$'nin bir tabanını seçin. Bu, $P_v$ modüllerinin bir toplamından $M$ üzerine bir dönüşüm verir.
2. Çekirdeği bulun ve $0$ olana kadar onunla 1. adıma dönün.
3. $\operatorname{Hom}(P_v, N) = N_v$ ile $\operatorname{Hom}(-, N)$'yi uygulayın ve matrislerin ranklarını bulun.
:::

İkinci adım biter, çünkü çekirdek daha sonraki köşelerde yaşar. Program, $\operatorname{End}_R(T)$'nin $5$ boyutunu ve 2. koşulun sıfırlarını bulur.

```go file=examples/A10/tdrf/quiver.go region=ext
    var dims, ranks []int
    amb, sub := m, whole(m) // sub is the module to cover, inside amb
    var last []Gen
    for {
        gens := q.generators(amb, sub, p) // step 1
        if len(gens) == 0 {
            break
        }
        dim := 0 // of Hom(sum of P_v, N) = sum of N_v
        for _, g := range gens {
            dim += n.Dim[g.Vertex]
        }
        if len(dims) > 0 {
            ranks = append(ranks, q.rank(last, gens, n, p)) // step 3
        }
        dims = append(dims, dim)
        amb, sub = q.cover(amb, gens, p) // step 2
        last = gens
    }
    ext := append([]int(nil), dims...)
    for i, r := range ranks { // the matrix from term i to term i+1
        ext[i] -= r
        ext[i+1] -= r
    }
```

## Türetilmiş denklikler

Bir halkanın türetilmiş kategorisi, eğme modülü olmadan da $R$'ninkiyle aynı olabilir. O zaman $T$ modülünün yerini kompleksler alır.

::: definition def:tdrf-equivalence (Türetilmiş denklik ve eğme kompleksi) {lean="none: Mathlib has no tilting modules and tilting complexes"}
$R$ ve $S$ halkaları arasında bir **türetilmiş denklik** (derived equivalence), üçgenlenmiş kategorilerin bir $\mathsf{D}(R) \to \mathsf{D}(S)$ denkliğidir. $R$ üzerinde bir **eğme kompleksi** (tilting complex), iki özelliği olan mükemmel bir $T$ kompleksidir. Birincisi, bütün $n \neq 0$ için $\operatorname{Hom}_{\mathsf{D}(R)}(T, T[n]) = 0$'dır. İkincisi, $R$, $\mathsf{D}(R)$'nin $T$'yi içeren ve direkt toplam terimleri altında kapalı olan en küçük üçgenlenmiş alt kategorisine aittir.
:::

Bir eğme modülü bir eğme kompleksidir. Bir $\mathsf{D}(S) \to \mathsf{D}(R)$ denkliği $S$'yi bir eğme kompleksine gönderir, çünkü mükemmel kompleksler kompakt nesnelerdir (@thm:dcat-perfect). Rickard karşıtını ispatladı.

::: theorem thm:tdrf-rickard (Rickard) {lean="none: the statement uses tilting modules and tilting complexes, which Mathlib does not have"}
$R$ ve $S$ halkaları için şunlar denktir.

1. Bir $\mathsf{D}(R) \to \mathsf{D}(S)$ türetilmiş denkliği vardır.
2. $R$ üzerindeki ve $S$ üzerindeki sonlu üreteçli projektif modüllerin sınırlı komplekslerinin homotopi kategorileri, üçgenlenmiş kategoriler olarak denktir.
3. $R$ üzerinde $\operatorname{End}_{\mathsf{D}(R)}(T)^{\mathrm{op}} \cong S$ olan bir $T$ eğme kompleksi vardır.
:::

Teoremi ispatlamıyoruz. Bkz. [@rickard1989] ve sınırsız kompleksler için [@keller1994]. Sorun, $S$'nin $T$ üzerinde yalnızca homotopi farkıyla etki etmesidir, dolayısıyla $T$ çift modüllerin bir kompleksi değildir.

::: check chk:tdrf-tilting
1. $R$, $R$ üzerinde bir eğme modülü müdür? $S$ hangi halkadır?
2. $[1, 1] \oplus [2, 2] \oplus [3, 3]$'ün $R$ üzerinde bir eğme modülü olmadığını gösterin.
3. @ex:tdrf-tilting içindeki $\Phi(P_3)$ nedir? $S$ üzerinde projektif midir?
:::
