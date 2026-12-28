---
title: Temsil halkası
source: content/F14-monoidal-categories/09-representation-categories/04-rphf-fusion.md
source_hash: "76fb7e37"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısımda ve sonrakinde $G$ sonlu bir gruptur ve $\operatorname{Rep}_{\mathbb{C}}(G)$, onun sonlu boyutlu karmaşık vektör uzayları üzerindeki temsillerinin kategorisidir. @thm:msk-maschke gereğince her temsil [[irreducible-representation|indirgenemez temsillerin]] bir direkt toplamıdır. Demek ki tensör çarpımı hakkında bir soru kalır: iki indirgenemez temsilin çarpımı nasıl ayrılır?

## Tensör çarpımından bir halka

$V_1, \dots, V_k$, $V_1$ aşikâr olmak üzere, izomorfizma farkıyla indirgenemez temsiller, $\chi_1, \dots, \chi_k$ da karakterleri olsun. Bunların sayısı $G$'nin sınıflarının sayısı kadardır (@thm:chor-basis). $V_i \otimes V_j$ çarpımının karakteri $\chi_i \chi_j$'dir (@prop:chor-constructions). @cor:chor-multiplicity gereğince $V_l$'yi şu katlılıkla içerir:
$$ N_{ij}^l = \langle \chi_i \chi_j , \chi_l \rangle = \frac{1}{|G|} \sum_{g \in G} \chi_i(g) \chi_j(g) \overline{\chi_l(g)} . $$ {#eq:rphf-fusion}

::: definition def:rphf-representation-ring (Temsil halkası)
$R(G)$ **temsil halkası** (representation ring), $V_i V_j = \sum_l N_{ij}^l V_l$ çarpımıyla, $V_1, \dots, V_k$ üzerindeki serbest Abel grubudur.
:::

Bir $W$ temsili, $m_l$, $V_l$'nin $W$ içindeki katlılığı olmak üzere, $R(G)$'nin $[W] = \sum_l m_l V_l$ elemanını verir. O zaman $\otimes$, $\oplus$ üzerine dağıldığından $[W \oplus W'] = [W] + [W']$ ve $[W \otimes W'] = [W] [W']$ olur. Demek ki halka, birimi $V_1$ olan birleşmeli bir halkadır ve takas sayesinde değişmelidir. $V_i V_j$ çarpımları için olan eşitliklere *füzyon kuralları* da denir. $N_{ij}^l$ sayıları negatif değildir, ama $R(G)$'nin elemanlarının negatif katsayıları olabilir.

::: example ex:rphf-fusion-s3 (Üç harfin grubu)
$S_3$ grubunun $1$ aşikâr temsili, $s$ işaret temsili ve $V$ düzlemi vardır. Eleman sayıları 1, 3 ve 2 olan, $1$, $(12)$ ve $(123)$'ün sınıfları üzerindeki karakterler şunlardır:
$$ 1 = (1, 1, 1) , \qquad s = (1, -1, 1) , \qquad V = (2, 0, -1) . $$
Demek ki $s^2 = 1$ ve $sV = V$ olur. $V^2$'nin karakteri $(4, 0, 1)$'dir, yani üç satırın toplamıdır. Dolayısıyla (@fig:rphf-fusion-s3)
$$ s^2 = 1 , \qquad s V = V , \qquad V^2 = 1 + s + V . $$ {#eq:rphf-s3}
Artık yalnızca halkayla hesap yapabiliriz. Örneğin $V^3 = V + sV + V^2 = 1 + s + 3V$ olur. Genel olarak $V^n = a + b s + c V$ olsun. O zaman $V^{n + 1} = c + c s + (a + b + c) V$ olur. $c_n$, $V$'nin $V^n$ içindeki katlılığı ise bu, $n \ge 2$ için $c_{n + 1} = c_n + 2 c_{n - 1}$ verir. Dolayısıyla $n = 1, 2, \dots$ için katlılıklar şunlardır:
$$ 1, 1, 3, 5, 11, 21, \dots , \qquad c_n = \frac{2^n - (-1)^n}{3} . $$
:::

::: figure fig:rphf-fusion-s3 {fig=f14-rphf-fusion-s3 width=0.95}
$S_3$ grubu için $V$ ile çarpımlar. Solda: $X$'ten $Y$'ye bir ayrıt, $Y$'nin $X \otimes V$ içinde geçtiğini söyler. İlmek, $V \otimes V$'nin $V$'yi içerdiğini söyler. Sağda: her $n$ için bir sütun olmak üzere, $V^n$ içindeki katlılıklar. Her sayı, $1$'den o noktaya giden $n$ adımlı yürüyüşlerin sayısıdır.
:::

`examples/F14/fusion` içindeki Go programı katlılıkları karakter tablosundan bulur. Bize gereken üç tablonun elemanları tam sayıdır, dolayısıyla karmaşık eşlenik gerekmez.

```go file=examples/F14/fusion/fusion.go region=fusion
// Multiplicities returns the multiplicity of each irreducible
// representation in a representation with the character chi.
func (t Table) Multiplicities(chi []int) []int {
    m := make([]int, len(t.Chi))
    for k, irreducible := range t.Chi {
        sum := 0
        for c, size := range t.Size {
            sum += size * chi[c] * irreducible[c]
        }
        m[k] = sum / t.Order()
    }
    return m
}
```

## Halka ve karakter tablosu

$S_3$'ün $V$ düzleminin karakter değerleri $1$ üzerinde $2$, üç transpozisyon üzerinde $0$ ve iki dönme üzerinde $-1$'dir. $c_n$'nin formülü, grup üzerinden alınan $\frac{1}{6} (2 \cdot 2^n + 3 \cdot 0 \cdot 0^n + 2 \cdot (-1) (-1)^n)$ toplamıdır, dolayısıyla bu değerlerin kuvvetlerini içerir. Sonraki önerme bunların halkadan nasıl geldiğini gösterir.

::: proposition prop:rphf-character-ring (Temsil halkasının karakterleri)
$G$ sonlu bir grup olsun.

1. $V_i$'yi $\chi_i$'ye gönderen $R(G) \to \mathbb{C}^G$ dönüşümü birebir bir halka homomorfizmasıdır. $\mathbb{C} \otimes_{\mathbb{Z}} R(G)$'den $G$ üzerindeki [[class-function|sınıf fonksiyonları]] cebirine bir izomorfizmaya genişler.
2. Her $c$ sınıfı için karakter tablosunun $(\chi_1(c), \dots, \chi_k(c))$ sütunu, $N_i = (N_{ij}^l)_{j, l}$ matrisinin, özdeğeri $\chi_i(c)$ olan bir özvektörüdür.
3. $R(G)$ halkası, $V_1, \dots, V_k$ tabanıyla birlikte, karakter tablosunu sütunların sırası farkıyla belirler.
:::

::: proof
*Madde 1.* Dönüşüm @prop:chor-constructions gereğince çarpımları korur. @thm:chor-basis gereğince indirgenemez karakterler sınıf fonksiyonlarının bir tabanıdır ve bu her iki iddiayı da verir.

*Madde 2.* $\chi_i(c) \chi_j(c) = \sum_l N_{ij}^l \chi_l(c)$ eşitliği, $v$ sütunu için $N_i v = \chi_i(c) v$'nin $j$ satırıdır.

*Madde 3.* Sütunlar, taban üzerinde hesaplanan $R(G) \to \mathbb{C}$ halka homomorfizmalarıdır. Başka homomorfizma olmadığını gösteririz. Her biri, $\mathbb{C} \otimes R(G)$'den $\mathbb{C}$'ye bir $\varphi$ cebir homomorfizmasına genişler. Madde 1 gereğince bu cebir, her sınıf için bir tane olmak üzere, $\mathbb{C}$'nin kopyalarının çarpımıdır. $e_c$, $c$ sınıfı üzerinde 1, başka yerde 0 olan fonksiyon olsun. O zaman $c \ne d$ için $\varphi(e_c) \varphi(e_d) = 0$ ve $\sum_c \varphi(e_c) = 1$ olur. Demek ki tam olarak bir $c$ için $\varphi(e_c) = 1$'dir ve $\varphi$, $c$'deki değeri alma dönüşümüdür.
:::

Demek ki halka, tabanıyla birlikte, karakter tablosundan daha fazlasını bilmez. $D_4$ ve $Q_8$ gibi, tablosu aynı olan iki grup için bir yararı yoktur. Kategorinin kendisi gerekir.

::: check chk:rphf-fusion
1. $S_3$'ün $s$ işaret temsili için neden, karakter hesaplanmadan, $s V \cong V$ olur?
2. $S_3$ için $N_V$ matrisinin özvektörlerini bulun.
3. $G = \mathbb{Z}/2$ için $R(G)$ nedir?
:::
