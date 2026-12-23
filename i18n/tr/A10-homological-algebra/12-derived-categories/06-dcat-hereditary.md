---
title: "Kohomoloji yettiğinde"
source: content/A10-homological-algebra/12-derived-categories/06-dcat-hereditary.md
source_hash: "f173e817"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kalıtsal halkalar

Değişmeli grupların bir kompleksi, her biri kendi derecesinde olan kohomoloji gruplarının toplamıdır. Nedeni, $\mathbb{Z}$'nin, Bölüm 5'in $\operatorname{Ext}^2 = 0$ diye ifade ettiği bir özelliğidir.

::: definition def:dcat-hereditary (Kalıtsal halka) {lean="none: the definition is left to a later pass, with the results that use it"}
Projektif bir sol $R$-modülün her alt modülü projektif ise $R$ halkasına (soldan) **kalıtsal halka** (hereditary ring) denir.
:::

$P$ projektif olmak üzere $K \subseteq P$ ise $K$ ancak ve ancak $\operatorname{pd}(P/K) \leq 1$ ise projektiftir (@thm:resl-syzygy). Her modül böyle bir bölüm modülüdür. Dolayısıyla $R$ ancak ve ancak bütün $M$ ve $N$ için $\operatorname{Ext}_R^2(M, N) = 0$ ise kalıtsaldır (@prop:exto-dimension). Cisimler ve esas ideal bölgeleri kalıtsaldır. $\mathbb{Z}/4$ ve $k[x, y]$ halkaları kalıtsal değildir.

::: theorem thm:dcat-hereditary (Kalıtsal bir halka üzerindeki kompleksler) {lean="none: the proof is long and is left to a later pass"}
$R$ kalıtsal, $X$ ve $Y$ de $R$-modül kompleksleri olsun.

1. $\mathsf{D}(R)$'de $X \cong \bigoplus_i H^i(X)[-i]$'dir.
2. Şu izomorfizma vardır:
$$ \operatorname{Hom}_{\mathsf{D}(R)}(X, Y) \cong \prod\nolimits_i \operatorname{Hom}_R(H^i(X), H^i(Y)) \times \prod\nolimits_i \operatorname{Ext}_R^1(H^i(X), H^{i-1}(Y)) . $$ {#eq:dcat-hereditary-hom}
:::

::: proof
*Madde 1.* @thm:dcat-unbounded gereğince $X$ yerine terimleri projektif olan bir $P$ kompleksi koyabiliriz. $B^{i+1} \subseteq P^{i+1}$ modülü projektiftir, dolayısıyla $d\colon P^i \to B^{i+1}$'in bir kesiti vardır. Dolayısıyla $P^i = Z^i \oplus L^i$'dir; burada $d$, $Z^i$ üzerinde $0$'dır ve $L^i$'yi izomorfizmayla $B^{i+1} \subseteq Z^{i+1}$'e götürür. Demek ki $P$, $i - 1$ ve $i$ derecelerindeki $L^{i-1} \to Z^i$ komplekslerinin direkt toplamıdır (@fig:dcat-hereditary). Ok monodur ve koçekirdeği $H^i(P)$'dir. Dolayısıyla bu parça $H^i(X)[-i]$'ye kuazi izomorftur.

*Madde 2.* $\bigoplus_j H^j(Y)[-j]$ kompleksinin her derecede bir terimi vardır, dolayısıyla $H^j(Y)[-j]$'lerin çarpımıdır da. Madde 1 ve @lem:dcat-coproducts gereğince sol taraf, bütün $i$ ve $j$ üzerinden $\operatorname{Hom}(H^i(X)[-i], H^j(Y)[-j]) \cong \operatorname{Ext}_R^{i-j}(H^i(X), H^j(Y))$ gruplarının çarpımıdır. Yalnızca $i - j = 0$ ve $i - j = 1$ sıfırdan farklı gruplar verir.
:::

::: figure fig:dcat-hereditary {fig=a10-dcat-hereditary width=0.95}
Kalıtsal bir halka üzerinde projektif modüllerin bir kompleksi. Solda: her terim $Z^i \oplus L^i$'dir ve diferansiyel, $L^i$'den $Z^{i+1}$'deki kosınırlara bir izomorfizmadır. Sağda: aynı kompleks, her kohomoloji modülü için bir tane olmak üzere, iki terimli komplekslerin toplamı olarak.
:::

Madde 1'deki izomorfizma $L^i$'lerin seçimine bağlıdır, dolayısıyla doğal değildir. Bir morfizmanın @eq:dcat-hereditary-hom içinde, kohomolojinin görmediği ikinci bir bileşeninin olması bundandır. Sonlu ranklı serbest gruplar için ispat bir algoritmadır.

::: algorithm alg:dcat-split (Serbest grupların bir kompleksini parçalamak)
Girdi: matrisleriyle verilen, sonlu üreteçli serbest grupların sınırlı bir $C$ kompleksi. Çıktı: her $i$ için $C^i$'nin, $L^i$ ve $Z^i$ olmak üzere iki parçalı bir tabanı. Burada $d$, $L^{i-1}$'in $j$ numaralı taban elemanını $Z^i$'nin $j$ numaralı taban elemanının bir $t_{ij}$ katına gönderir. O zaman, $Z^i$'nin artakalan elemanları için $t_{ij} = 0$ olmak üzere, $H^i(C) \cong \bigoplus_j \mathbb{Z}/t_{ij}$'dir.

En düşük dereceden en yükseğe doğru $i$ için:

1. $d^i$'nin $pd^iq$ Smith normal biçimini ve $r$ rankını bulun. $q$'nun ilk $r$ sütunu $L^i$'nin bir tabanıdır, ötekiler ise $Z^i$'nin bir tabanıdır.
2. $d^{i-1}$'i, $L^{i-1}$'in tabanından $Z^i$'nin tabanına bir $m$ matrisi olarak yazın.
3. $m$'nin Smith normal biçimini bulun ve bu iki tabanı onunla değiştirin.
:::

```go file=examples/A10/dcat/dcat.go region=split
// The last n-r columns of q are a basis of the cocycles.
_, q, r := normal(c.D(i), c.Dim(i+1), n)
s.Rest[i], s.Cocycles[i] = columns(q, 0, r), columns(q, r, n)
// m is the differential from Rest[i-1] to Cocycles[i].
m := chcx.Mul(inverse(q, n), chcx.Mul(c.D(i-1), s.Rest[i-1], k), k)[r:]
p, v, _ := normal(m, n-r, k)
s.Cocycles[i] = chcx.Mul(s.Cocycles[i], inverse(p, n-r), n-r)
s.Rest[i-1] = chcx.Mul(s.Rest[i-1], v, k)
s.Order[i] = diagonal(chcx.Mul(p, chcx.Mul(m, v, k), k))
```

Adım 3, $L^{i-1}$'in tabanını değiştirir. Bu, önceki adıma zarar vermez, çünkü $d^{i-2}$'nin değerleri $Z^{i-1}$'dedir ve onun tabanı aynı kalır. $Z^i$'nin yeni tabanı sonraki adıma zarar vermez, çünkü $d^i$, $Z^i$ üzerinde $0$'dır.

## İki kohomoloji nesnesi

Şimdi $\mathcal{A}$, yeterince injektif ya da projektif nesnesi olan herhangi bir Abel kategorisi olsun. Bir kompleks, kohomolojisinin toplamından ne kadar uzaktır?

::: proposition prop:dcat-two-degrees (Bir kompleksin sınıfı) {lean="none: the proof is long and is left to a later pass"}
$m \geq 1$ olsun, $X$ de $H^0(X) = A$, $H^m(X) = B$ olan ve başka kohomolojisi olmayan bir kompleks olsun.

1. $X$'in kesme üçgeninin üçüncü morfizması bir $e(X) \in \operatorname{Hom}(B[-m], A[1]) = \operatorname{Ext}^{m+1}(B, A)$ sınıfıdır. $X$ kompleksi ancak ve ancak $e(X) = 0$ ise $\mathsf{D}(\mathcal{A})$'da $A \oplus B[-m]$'ye izomorftur.
2. $X$, bir $X^0 \to X^1$ kompleksi olsun, dolayısıyla $m = 1$'dir. O zaman $e(X)$, işaret farkıyla, $0 \to A \to X^0 \to X^1 \to B \to 0$ tam dizisinin $\operatorname{Ext}^2(B, A)$'daki sınıfıdır.
:::

::: proof
*Madde 1.* $\tau^{\le 0}X \cong A$ ve $\tau^{\ge 1}X \cong B[-m]$'dir. $e(X) = 0$ ise @prop:tria-mono-splits ve @exr:tria-split gereğince $X \cong A \oplus B[-m]$ olur. Kesme üçgeni $X$'te doğaldır. Dolayısıyla $X$'ten $A \oplus B[-m]$'ye bir izomorfizma, $e(X)$'i toplamın sınıfına, yani $0$'a taşır.

*Madde 2.* $K$, $d$'nin görüntüsü olsun. $0$ ve $1$ derecelerindeki $K \to X^1$ kompleksi, $X$'in çekirdeği $A$ olan bir bölüm kompleksidir ve $B[-1]$'e kuazi izomorftur. Dolayısıyla $e(X)$, $0 \to A \to X \to (K \to X^1) \to 0$ dizisinin üçgeninin üçüncü morfizmasıdır. $0$ derecesine izdüşüm, bu diziden $0 \to A \to X^0 \to K \to 0$ dizisine bir morfizmadır. @thm:dcat-triangulated gereğince üçüncü morfizmalar onunla uyuşur. Dolayısıyla $e(X)$, $(K \to X^1) \to K$ izdüşümü ile ikinci dizinin sınıfının bileşkesidir. İşaret farkıyla izdüşüm, $0 \to K \to X^1 \to B \to 0$'ın $-1$ kadar kaydırılmış sınıfıdır. Bileşke, @thm:dcat-ext gereğince iki sınıfın Yoneda çarpımıdır.
:::

::: example ex:dcat-z4-complex (İki halka, iki yanıt)
$X$, $0$ ve $1$ derecelerindeki $\mathbb{Z}/4 \xrightarrow{2} \mathbb{Z}/4$ kompleksi olsun. Kohomolojisi her iki derecede de $\mathbb{Z}/2$'dir. $\mathbb{Z}$ üzerinde, @thm:dcat-hereditary gereğince $\mathbb{Z}/2 \oplus \mathbb{Z}/2[-1]$'e izomorftur.

$\mathbb{Z}/4$ üzerinde $X$, serbest modüllerin sınırlı bir kompleksidir. Dolayısıyla $\operatorname{Hom}_{\mathsf{D}(\mathbb{Z}/4)}(X, \mathbb{Z}/2[n])$, $\operatorname{Hom}^\bullet(X, \mathbb{Z}/2)$'nin kohomolojisidir ve $n > 0$ için $0$'dır. Toplam için $\operatorname{Ext}^n(\mathbb{Z}/2, \mathbb{Z}/2) \oplus \operatorname{Ext}^{n+1}(\mathbb{Z}/2, \mathbb{Z}/2)$ buluruz; bunun mertebesi her $n \geq 0$ için $4$'tür. Dolayısıyla $X$ toplam değildir ve $e(X)$, $\operatorname{Ext}^2_{\mathbb{Z}/4}(\mathbb{Z}/2, \mathbb{Z}/2)$'nin sıfırdan farklı elemanıdır. $0 \to \mathbb{Z}/2 \to \mathbb{Z}/4 \to \mathbb{Z}/4 \to \mathbb{Z}/2 \to 0$ dizisi, $\mathbb{Z}/4$ genişlemesinin kendisiyle eklemesidir. Dolayısıyla @ex:dcat-extension içindeki $h$ morfizması $\mathbb{Z}/4$ üzerinde $h[1]h \neq 0$'ı sağlar.
:::

::: example ex:dcat-two-variables (İki değişken)
Bir $k$ cismi için $R = k[x, y]$ olsun, $X$ de $0$ ve $1$ derecelerindeki
$$ R/(x^2, y) \to R/(x, y^2) , \qquad 1 \mapsto y , $$ {#eq:dcat-two-variables}
kompleksi olsun. Birinci modülün tabanı $1, x$, ikincisinin tabanı $1, y$'dir. Çekirdeği $x$, koçekirdeği $1$ gerer, dolayısıyla $H^0(X) \cong H^1(X) \cong k$'dir. $\operatorname{Ext}_R^2(k, k)$'daki sınıfı Bölüm 5'in $K$ Koszul çözülümüyle buluruz. Bu, $de = x\,e_y - y\,e_x$, $de_x = x$ ve $de_y = y$ olan $R \to R^2 \to R$'dir. Tam diziye bir morfizma şudur:
$$ \varphi_0(1) = 1 , \qquad \varphi_1(e_x) = 0 , \quad \varphi_1(e_y) = 1 , \qquad \varphi_2(e) = x . $$
Dolayısıyla $e$, $k$ çekirdeğinin bir üretecine gider. $\operatorname{Hom}(K, k)$'nın diferansiyelleri $0$'dır, dolayısıyla sınıf $0$ değildir ve $X$, $k \oplus k[-1]$'e izomorf değildir. Ama $k[x]$ ve $k[y]$ halkalarının her biri üzerinde aynı kompleks parçalanır (@fig:dcat-not-split).
:::

::: figure fig:dcat-not-split {fig=a10-dcat-not-split width=0.95}
@eq:dcat-two-variables kompleksi. $H^1$'in üretecinden $y$ ile bir adım, $d$'nin görüntüsüne gider. $d$ boyunca geri dönmek ve $x$ ile bir adım, $H^0$'ın üretecine götürür. Her adım $k$'nin $k$ ile bir genişlemesidir ve $\operatorname{Ext}_R^2(k, k)$'daki sınıf bunların çarpımıdır.
:::

::: check chk:dcat-hereditary
1. Hangi değişmeli grup kompleksleri $\mathsf{D}(\mathsf{Ab})$'de, diferansiyelleri sıfır olan bir komplekse izomorftur?
2. $X = \mathbb{Z}/2 \oplus \mathbb{Z}/2[-1]$ için $\operatorname{Hom}_{\mathsf{D}(\mathsf{Ab})}(X, X)$'i bulun.
3. $X$, $\mathbb{Z}/4$ üzerinde $H^0(X) = \mathbb{Z}/2$, $H^1(X) = \mathbb{Z}/2$ olsun ve başka kohomolojisi olmasın. Böyle $X$'lerin kaç izomorfizma sınıfı vardır?
:::
