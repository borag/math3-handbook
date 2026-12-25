---
title: "Bir Abel kategorisinde kompleksler"
source: content/A10-homological-algebra/01-chain-complexes/02-chcx-complexes.md
source_hash: "69257e85"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kompleksler kategorisi

Bu kitapta $\mathcal{A}$ bir Abel kategorisidir; örneğin bir halka üzerindeki sol modüller. İlk tanım daha azını gerektirir.

::: definition def:chcx-complex (Kompleks ve komplekslerin morfizması)
$\mathcal{A}$ bir [[additive-category|toplamsal kategori]] olsun. $\mathcal{A}$'da bir $C$ **kozincir kompleksi** (cochain complex), bütün $i \in \mathbb{Z}$ için $C^i$ nesnelerinden ve $d^i\colon C^i \to C^{i+1}$ morfizmalarından oluşan, her $i$ için $d^{i+1} d^i = 0$ olan bir ailedir. $d^i$'ler *diferansiyellerdir*. Bir $f\colon A \to B$ **komplekslerin morfizması** (morphism of complexes), her $i$ için $f^{i+1} d_A^i = d_B^i f^i$ olan $f^i\colon A^i \to B^i$ morfizmalarından oluşan bir ailedir. $\mathcal{A}$'daki kompleksler ve morfizmaları bir $\mathsf{Ch}(\mathcal{A})$ kategorisi oluşturur.
:::

::: lean def:chcx-complex
:::

Her diferansiyel için $d$ yazarız; o zaman iki koşul $d^2 = 0$ ve $fd = df$ diye okunur. Dereceler önemli olduğunda $C$ yerine $C^\bullet$ yazarız. Diferansiyel dereceyi $1$ artırır. A6'daki gibi bir zincir kompleksinde $d_i\colon C_i \to C_{i-1}$ vardır ve bu, dereceyi azaltır. Onu şu kuralla bir kozincir kompleksi olarak okuruz:
$$ C^i = C_{-i} . $$ {#eq:chcx-index}
Demek ki içi dolu üçgenin yüzü $-2$ derecesinde, ayrıtları $-1$ derecesinde, köşeleri $0$ derecesindedir. Bundan sonra *kompleks*, kozincir kompleksi demektir.

Bir kompleks, yeterince küçük bütün $i$'ler için $C^i = 0$ ise *alttan sınırlı*, yeterince büyük bütün $i$'ler için $C^i = 0$ ise *üstten sınırlı*, ikisi de geçerliyse *sınırlıdır*. Tam alt kategoriler $\mathsf{Ch}^+(\mathcal{A})$, $\mathsf{Ch}^-(\mathcal{A})$ ve $\mathsf{Ch}^b(\mathcal{A})$'dır. $\mathcal{A}$'nın bir $M$ nesnesi, $0$ derecesinde $M$, öteki bütün derecelerde $0$ alınarak, aynı zamanda bir komplekstir.

## Kohomoloji

::: definition def:chcx-cohomology (Bir kompleksin kohomolojisi)
$C$ bir Abel kategorisinde bir kompleks olsun. $i$ derecesindeki *koçevrimler* ve *kosınırlar*, $C^i$'nin şu alt nesneleridir:
$$ Z^i(C) = \ker d^i, \qquad B^i(C) = \operatorname{im} d^{i-1} $$
$d^i d^{i-1} = 0$ olduğundan $B^i(C) \subseteq Z^i(C)$'dir. $C$'nin $i$ derecesindeki *kohomolojisi* $H^i(C) = Z^i(C)/B^i(C)$'dir. Her $i$ için $H^i(C) = 0$ ise $C$ kompleksine **asiklik kompleks** (acyclic complex) denir.
:::

::: lean def:chcx-cohomology
:::

Demek ki $C$, ancak ve ancak bir tam dizi ise asikliktir. Bir zincir kompleksi için $H_i(C) = H^{-i}(C)$'dir. Bir $f\colon A \to B$ morfizması $Z^i(A)$'yı $Z^i(B)$'nin içine ve $B^i(A)$'yı $B^i(B)$'nin içine gönderir. Demek ki $H^i(f)\colon H^i(A) \to H^i(B)$'yi indükler ve $H^i$ bir $\mathsf{Ch}(\mathcal{A}) \to \mathcal{A}$ toplamsal funktörüdür. @fig:chcx-anatomy parçaların birbirinin içinde nasıl durduğunu gösterir. Onları şu kısa tam diziler birleştirir:
$$ 0 \to Z^i(C) \to C^i \to B^{i+1}(C) \to 0, \qquad 0 \to B^i(C) \to Z^i(C) \to H^i(C) \to 0 . $$ {#eq:chcx-two-sequences}

::: figure fig:chcx-anatomy {fig=a10-chcx-anatomy width=0.95}
Bir kompleksin üç terimi. Her şerit bir $C^i$ nesnesidir. $B^i$ kosınırları $Z^i$ koçevrimlerinin içindedir ve aralarındaki renkli parça $H^i$ kohomolojisidir. Diferansiyel $Z^i$'yi $0$'a gönderir ve $C^i$'nin geri kalanını $B^{i+1}$ üzerine gönderir.
:::

Kohomoloji aynı zamanda bir çekirdektir. Diferansiyel bir $C^i/B^i(C) \to Z^{i+1}(C)$ morfizması indükler ve şu dizi
$$ 0 \to H^i(C) \to C^i/B^i(C) \to Z^{i+1}(C) \to H^{i+1}(C) \to 0 $$ {#eq:chcx-four-term}
tamdır. Ortadaki morfizmanın çekirdeği $Z^i(C)/B^i(C)$, görüntüsü $B^{i+1}(C)$, koçekirdeği $Z^{i+1}(C)/B^{i+1}(C)$'dir. Karşıt kategoride çekirdekler ile koçekirdekler yer değiştirir. Demek ki $H^i(C)$, onu ister $\mathcal{A}$'da ister $\mathcal{A}^{\mathrm{op}}$'ta hesaplayalım, aynı nesnedir ve kohomoloji hakkındaki her önermenin bir duali vardır.

::: example ex:chcx-small (Üç terimli bir kompleks)
$C$, $0, 1, 2$ derecelerinde $0 \to \mathbb{Z} \to \mathbb{Z}^2 \to \mathbb{Z} \to 0$ olsun; burada $d(n) = (2n, 2n)$ ve $d(u, v) = 3u - 3v$'dir. O zaman $d^2 = 0$'dır. $Z^0 = 0$'dır, dolayısıyla $H^0 = 0$ olur. $Z^1$, $(u, u)$'lardan, $B^1$ ise $(2n, 2n)$'lerden oluşur, dolayısıyla $H^1 \cong \mathbb{Z}/2$'dir. $2$ derecesinde $H^2 = \mathbb{Z}/3$'tür.
:::

## Her derecede çekirdekler ve tamlık

::: proposition prop:chcx-abelian (Kompleksler bir Abel kategorisi oluşturur)
$\mathcal{A}$ bir Abel kategorisi olsun. O zaman $\mathsf{Ch}(\mathcal{A})$ bir Abel kategorisidir. Çekirdekler, koçekirdekler ve biçarpımlar her derecede ayrı ayrı alınır. Komplekslerin bir $A \to B \to C$ dizisi, ancak ve ancak her $i$ için $A^i \to B^i \to C^i$ tam ise tamdır.
:::

::: proof
Morfizmalar her derecede toplanır ve biçarpımın terimleri $A^i \oplus B^i$'dir. $f\colon A \to B$ bir morfizma ve $k^i\colon K^i \to A^i$, $f^i$'nin bir çekirdeği olsun. O zaman $f^{i+1} d k^i = d f^i k^i = 0$'dır, dolayısıyla $k^{i+1} d_K = d k^i$ olan biricik bir $d_K\colon K^i \to K^{i+1}$ vardır. $k\, d_K d_K = d^2 k = 0$ ve $k$ her derecede mono olduğundan $K$ bir komplekstir. $fh = 0$ olan bir $h\colon X \to A$ morfizması her derecede tek bir $u^i\colon X^i \to K^i$ üzerinden çarpanlara ayrılır. $k$ mono olduğundan $u^i$'ler diferansiyellerle değişmelidir. Demek ki $K$, $f$'nin bir çekirdeğidir. Dual argüman koçekirdekleri verir.

$f$, $\mathsf{Ch}(\mathcal{A})$'da mono ise çekirdeği $0$'dır; dolayısıyla her $f^i$ monodur ve $f^i$, koçekirdeğinin çekirdeğidir. İkisi de her derecede ayrı ayrı alındığından $f$, koçekirdeğinin çekirdeğidir. Bir epi için bunun duali geçerlidir. Demek ki $\mathsf{Ch}(\mathcal{A})$ bir Abel kategorisidir. Görüntüler koçekirdeklerin çekirdekleridir, dolayısıyla onlar da her derecede ayrı ayrı alınır ve tamlık, bir görüntüyü bir çekirdekle karşılaştırır.
:::

::: lean prop:chcx-abelian
:::

## Euler karakteristiği ve hesap

Bazı sayılar için kohomolojinin kendisi gerekmez. $\lambda$, $\mathcal{A}$'nın her nesnesine bir değişmeli grubun bir elemanını eşlesin; öyle ki her $0 \to M' \to M \to M'' \to 0$ kısa tam dizisi için $\lambda(M) = \lambda(M') + \lambda(M'')$ olsun. Sonlu boyutlu vektör uzayları üzerinde boyut ve sonlu üreteçli değişmeli gruplar üzerinde rank bunun örnekleridir.

::: proposition prop:chcx-euler (Euler karakteristiği) {lean="none: the statement uses the Euler characteristic of a complex, which Mathlib does not have"}
$C$ sınırlı bir kompleks olsun. O zaman $\sum_i (-1)^i \lambda(C^i) = \sum_i (-1)^i \lambda(H^i(C))$ olur.
:::

::: proof
@eq:chcx-two-sequences gereğince $\lambda(C^i) = \lambda(B^i) + \lambda(H^i) + \lambda(B^{i+1})$'dir. Alterne toplamda her $\lambda(B^i)$ bir kez $(-1)^i$ işaretiyle, bir kez $(-1)^{i-1}$ işaretiyle geçer. Bu terimler birbirini götürür.
:::

Üçgen için bu, $3 - 3 + 1 = 1$ demektir. Tam sayı matrisleri için A6'nın @prop:exsq-homology-smith önermesi şu algoritmaya dönüşür.

::: algorithm alg:chcx-cohomology (Serbest grupların bir kompleksinin kohomolojisi)
Girdi: $C^i = \mathbb{Z}^{n_i}$ olan sınırlı bir kompleks ve $d^i$ tam sayı matrisleri. Çıktı: $H^i(C)$ grupları.

1. Her $i$ için $r_i$ rankını ve $d^i$'nin Smith normal biçiminin sıfırdan farklı $s_1, \dots, s_{r_i}$ köşegen elemanlarını bulun.
2. Her $i$ için $H^{i+1}(C) = \mathbb{Z}^{\,n_{i+1} - r_{i+1} - r_i} \oplus \mathbb{Z}/s_1 \oplus \cdots \oplus \mathbb{Z}/s_{r_i}$ döndürün.
:::

```go file=examples/A10/chcx/chcx.go region=cohomology
h := make(map[int]Group)
rank, torsion := 0, []int64(nil) // of the differential into degree i
for i := c.Low; i <= c.High(); i++ {
    r, t := smithData(c.D(i))
    h[i] = Group{Rank: c.Dim(i) - r - rank, Torsion: torsion}
    rank, torsion = r, t
}
```

::: check chk:chcx-complexes
1. Bir zincir kompleksinde $C_2 = \mathbb{Z}$, $C_1 = \mathbb{Z}^2$ ve $C_0 = \mathbb{Z}$'dir. Onu bir kozincir kompleksi olarak okuduğumuzda bu gruplar hangi derecelerde yer alır?
2. Vektör uzaylarının bir kompleksinin $0, 1, 2$ derecelerindeki terimleri $k^2 \to k^5 \to k^2$'dir ve $H^0 = H^2 = 0$'dır. $H^1$'in boyutu nedir?
3. $H^i(C)$ neden $Z^i(C)$'nin bir bölüm nesnesi ve $C^i/B^i(C)$'nin bir alt nesnesidir?
:::
