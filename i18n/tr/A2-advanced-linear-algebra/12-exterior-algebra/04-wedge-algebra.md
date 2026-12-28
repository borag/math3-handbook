---
title: Dış cebir
source: content/A2-advanced-linear-algebra/12-exterior-algebra/04-wedge-algebra.md
source_hash: "6fed040f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdiye kadar vektörlerin kama çarpımını aldık. Bir $k$-vektör ile bir $l$-vektörün de kama çarpımı alınabilir ve sonuç bir $(k + l)$-vektördür. Bu çarpımla bütün derecelerin dış kuvvetleri tek bir cebir oluşturur.

::: proposition prop:wedge-product-exists (Bir $k$-vektör ile bir $l$-vektörün kama çarpımı) {lean="none: Mathlib has the wedge map of exterior powers, but this library has not stated its uniqueness for the book's exterior power yet"}
$k, l \ge 0$ olsun. $(\alpha, \beta) \mapsto \alpha \wedge \beta$ biçiminde yazılan ve şu koşulu sağlayan tek bir çift doğrusal $\Lambda^k V \times \Lambda^l V \to \Lambda^{k+l} V$ dönüşümü vardır:
$$ (v_1 \wedge \dots \wedge v_k) \wedge (w_1 \wedge \dots \wedge w_l) = v_1 \wedge \dots \wedge v_k \wedge w_1 \wedge \dots \wedge w_l $$
her $v_1, \dots, v_k, w_1, \dots, w_l \in V$ için. $k = 0$ ya da $l = 0$ için bu dönüşüm bir skalerle çarpmadır.
:::

::: proof
Sabit $w_1, \dots, w_l$ için $(v_1, \dots, v_k) \mapsto v_1 \wedge \dots \wedge v_k \wedge w_1 \wedge \dots \wedge w_l$ dönüşümü $k$-doğrusal ve alternedir, bu yüzden @def:wedge-exterior-power $\Lambda^k V$ üzerinde bir $L_w$ doğrusal dönüşümü verir. Sabit $\alpha$ için $(w_1, \dots, w_l) \mapsto L_w(\alpha)$ dönüşümü $l$-doğrusal ve alternedir ve evrensel özellik $\Lambda^l V$ üzerinde bir $M_\alpha$ doğrusal dönüşümü verir. $\alpha \wedge \beta = M_\alpha(\beta)$ olarak tanımlayın. Kama çarpımları $\Lambda^k V$ ve $\Lambda^l V$'yi gerdiği için bu dönüşüm tektir.
:::

::: definition def:wedge-exterior-product (Dış çarpım) {lean="none: the definition is the map of the statement on the wedge of a k-vector and an l-vector, which this library has not stated yet"}
@prop:wedge-product-exists içindeki dönüşüme, bir $k$-vektör ile bir $l$-vektörün **dış çarpım**ı (exterior product) ya da kama çarpımı denir.
:::

::: proposition prop:wedge-product-rules (Kama çarpımının kuralları) {lean="none: the statement uses the wedge of a k-vector and an l-vector, which this library has not stated yet"}
$\alpha \in \Lambda^k V$, $\beta \in \Lambda^l V$ ve $\gamma \in \Lambda^m V$ olsun.

1. Çarpım birleşmelidir: $(\alpha \wedge \beta) \wedge \gamma = \alpha \wedge (\beta \wedge \gamma)$.
2. Çarpım dereceli değişmelidir: $\beta \wedge \alpha = (-1)^{kl} \, \alpha \wedge \beta$.
3. $k$ tek sayı ise ve $F$ içinde $1 + 1 \ne 0$ ise $\alpha \wedge \alpha = 0$ olur.
4. $\{1, \dots, n\}$ kümesinin $S$ ve $T$ alt kümeleri için, $S$ ile $T$ kesişiyorsa $e_S \wedge e_T = 0$ olur. Kesişmiyorsa $e_S \wedge e_T = (-1)^m e_{S \cup T}$ olur; burada $m$, $s \in S$, $t \in T$ ve $s > t$ olan $(s, t)$ ikililerinin sayısıdır.
:::

::: proof
Madde 1 ve 2'deki üç çarpımın hepsi çift doğrusal ya da üç doğrusaldır ve kama çarpımları her $\Lambda^j V$'yi gerer, bu yüzden $\alpha = v_1 \wedge \dots \wedge v_k$, $\beta = w_1 \wedge \dots \wedge w_l$ ve $\gamma = x_1 \wedge \dots \wedge x_m$ kama çarpımlarını almak yeterlidir. Bu durumda 1. maddenin iki tarafı da $k + l + m$ vektörün hepsinin, sıralarıyla alınan kama çarpımıdır. 2. madde için $v_1 \wedge \dots \wedge v_k \wedge w_1 \wedge \dots \wedge w_l$ içinde $w_1$'i komşularla $k$ yer değiştirmeyle başa, sonra $w_2$'yi $k$ yer değiştirmeyle ikinci yere taşıyın ve böyle devam edin. Her yer değiştirme işareti değiştirir ve toplam $kl$ yer değiştirme vardır. 3. madde, 2. maddede $\beta = \alpha$ alınarak elde edilir: $\alpha \wedge \alpha = -\alpha \wedge \alpha$, yani $2\, \alpha \wedge \alpha = 0$. 4. madde için ortak bir indis tekrarlanan bir vektör verir ve kama çarpımı 0 olur. $S$ ve $T$ ayrıksa, $e_{s_1} \wedge \dots \wedge e_{s_k} \wedge e_{t_1} \wedge \dots \wedge e_{t_l}$'nin indislerini, her $e_t$'yi $s > t$ olan $e_s$'lerin soluna geçirerek sıralayın. Bu, böyle her ikili için bir yer değiştirmedir.
:::

Bir bilgisayarın ihtiyacı olan tek şey 4. maddedir. Bir $k$-vektör $\binom{n}{k}$ sayıdan oluşan bir listedir ve `examples/A2/exterior` içindeki `Wedge` fonksiyonu iki listeyi 4. maddenin işaretleriyle çarpar. $S \cup T$'yi aşağıdaki `merge` fonksiyonuyla bulur; bu fonksiyon sıralı iki listeyi birleştirir ve bunu yaparken $s > t$ olan ikilileri sayar.

```go file=examples/A2/exterior/exterior.go region=merge
// merge sorts the concatenation of s and t. It returns the union, the
// sign of the sorting permutation, and false if s and t meet.
func merge(s, t []int) ([]int, float64, bool) {
    u := make([]int, 0, len(s)+len(t))
    sign := 1.0
    i, j := 0, 0
    for i < len(s) || j < len(t) {
        switch {
        case j == len(t) || (i < len(s) && s[i] < t[j]):
            u = append(u, s[i])
            i++
        case i == len(s) || t[j] < s[i]:
            // t[j] jumps over the len(s)-i elements of s still waiting.
            if (len(s)-i)%2 == 1 {
                sign = -sign
            }
            u = append(u, t[j])
            j++
        default:
            return nil, 0, false
        }
    }
    return u, sign, true
}
```

::: pitfall pit:wedge-square (Bir 2-vektörün kendisiyle çarpımı)
@prop:wedge-product-rules önermesinin 3. maddesi yalnızca tek sayı olan $k$ değerleri içindir. Bir $u \wedge v$ kama çarpımının karesi 0'dır, ama kama çarpımlarının bir toplamının karesi sıfırdan farklı olabilir. $\Lambda^2 F^4$ içindeki $\omega = e_1 \wedge e_2 + e_3 \wedge e_4$ için şu olur:
$$ \omega \wedge \omega = e_1 \wedge e_2 \wedge e_3 \wedge e_4 + e_3 \wedge e_4 \wedge e_1 \wedge e_2 = 2\, e_1 \wedge e_2 \wedge e_3 \wedge e_4 , $$
son adım 2. madde gereğincedir. @sec:wedge-plucker kısmında bu eşitlik, $\omega$'nın iki vektörün kama çarpımı olmadığını göstermek için kullanılır.
:::

## Bütün dereceler için tek bir cebir

::: definition def:wedge-exterior-algebra (Dış cebir)
$V$, boyutu $n$ olan bir vektör uzayı olsun. $V$'nin **dış cebir**i (exterior algebra), şu direkt toplamdır:
$$ \Lambda V = \Lambda^0 V \oplus \Lambda^1 V \oplus \dots \oplus \Lambda^n V $$
ve çarpımı, @def:wedge-exterior-product içindeki kama çarpımını çift doğrusallıkla genişleten çarpımdır: $(\sum_k \alpha_k) \wedge (\sum_l \beta_l) = \sum_{k, l} \alpha_k \wedge \beta_l$, burada $k + l > n$ ise $\alpha_k \wedge \beta_l = 0$'dır. $\Lambda^k V$'nin bir elemanına $k$. dereceden homojen eleman denir.
:::

::: lean def:wedge-exterior-algebra
:::

@prop:wedge-product-rules gereğince $\Lambda V$ üzerindeki çarpım birleşmeli ve çift doğrusaldır, $1 \in \Lambda^0 V$ de bir birim elemandır. Dolayısıyla $\Lambda V$ birimli, birleşmeli bir cebirdir. Boyutu $2^n$'dir ve $\{1, \dots, n\}$'nin her alt kümesi için bir tane olmak üzere $e_S$'lerden oluşan bir tabanı vardır (@fig:wedge-subsets). 2. madde gereğince çift dereceli elemanlar her elemanla değişmelidir.

## Tek testte bağımsızlık

@prop:wedge-alternating-rules önermesinin 4. maddesi, bağımlı vektörlerin kama çarpımının 0 olduğunu söyler. Bunun karşıtı da doğrudur ve vektörlerin bütün bileşimleri hakkındaki bir soruyu tek bir hesaba çevirir.

::: theorem thm:wedge-independence (Tek bir kama çarpımıyla bağımsızlık) {lean="none: this library has only one direction, not that independent vectors have a nonzero wedge"}
$V$ sonlu boyutlu olsun. $v_1, \dots, v_k \in V$ vektörleri ancak ve ancak $v_1 \wedge \dots \wedge v_k \ne 0$ ise doğrusal bağımsızdır.
:::

::: proof
Vektörler bağımlıysa, @prop:wedge-alternating-rules önermesinin 4. maddesi gereğince kama çarpımları 0'dır. Bağımsızlarsa, onları $V$'nin bir $v_1, \dots, v_n$ tabanına genişletin. Bu taban için @thm:wedge-basis gereğince $v_1 \wedge \dots \wedge v_k = e_{\{1, \dots, k\}}$, $\Lambda^k V$'nin bir taban elemanıdır, dolayısıyla 0 değildir.
:::

Koordinatlarla söylersek: $[v_1 \; \cdots \; v_k]$ matrisinin rankı ancak ve ancak $k \times k$ minörlerinden en az biri 0'dan farklı ise $k$'dir.

::: corollary cor:wedge-span (Germeye ait olma) {lean="none: the statement uses the wedge of a vector and a k-vector, which this library has not stated yet"}
$v_1, \dots, v_k$ doğrusal bağımsız ve $\omega = v_1 \wedge \dots \wedge v_k$ olsun. Bir $v$ vektörü ancak ve ancak $v \wedge \omega = 0$ ise $v_1, \dots, v_k$'nın germesindedir.
:::

::: proof
$v_1, \dots, v_k$ bağımsız olduğu için $v$ ancak ve ancak $v, v_1, \dots, v_k$ bağımlı ise germededir. @thm:wedge-independence gereğince bu ancak ve ancak $v \wedge v_1 \wedge \dots \wedge v_k = 0$ ise doğrudur.
:::

::: example ex:wedge-plane-equation (Bir kama çarpımından düzlemin denklemi)
@ex:wedge-r3 örneğinde $u = (1, 2, 0)$ ve $v = (0, 1, 3)$ için $\omega = u \wedge v = e_1 \wedge e_2 + 3\, e_1 \wedge e_3 + 6\, e_2 \wedge e_3$ bulundu. $w = (x, y, z)$ için @prop:wedge-product-rules önermesinin 4. maddesi $w \wedge e_1 \wedge e_2 = z\, e_{123}$, $w \wedge e_1 \wedge e_3 = -y\, e_{123}$ ve $w \wedge e_2 \wedge e_3 = x\, e_{123}$ verir; burada $e_{123} = e_1 \wedge e_2 \wedge e_3$'tür. Böylece şu elde edilir:
$$ w \wedge \omega = (6x - 3y + z)\, e_1 \wedge e_2 \wedge e_3 , $$
ve @cor:wedge-span gereğince $u$ ile $v$'nin gerdiği düzlem $6x - 3y + z = 0$ düzlemidir. $(6, -3, 1)$ vektörü $u \times v$ vektörel çarpımıdır; bunun nedeni @sec:wedge-volume kısmında açıklanır.
:::

::: check chk:wedge-algebra
1. $(e_1 + e_4) \wedge e_2 \wedge e_3$'ü $\Lambda^3 F^4$'ün $e_S$ tabanında yazın.
2. $\Lambda F^4$ içinde $e_{\{2, 4\}} \wedge e_{\{1, 3\}}$'ü bulun.
3. $(1, 1, 0)$, $(0, 1, 1)$ ve $(1, 0, -1)$ doğrusal bağımsız mıdır? Tek bir kama çarpımıyla cevap verin.
4. $\Lambda F^5$'in boyutu kaçtır? Çift dereceli kısmının boyutu kaçtır?
:::
