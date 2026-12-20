---
title: Vitali örtü lemması
source: content/N6-measure/10-differentiation/02-ldiff-vitali-lemma.md
source_hash: "83d5990f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Yuvarların birleşiminin ölçüsünü sınırlamak için ayrık yuvarlar isteriz, çünkü onların ölçüleri toplanır. Birbiriyle çakışan yuvarlardan oluşan bir aileden ayrık yuvarlar seçer ve bedelini bir sabitle öderiz. Aşağıdaki **Vitali örtü lemması** (Vitali covering lemma) bunu yapar. Bir $B = B(x, r)$ yuvarı için $3B = B(x, 3r)$ yazarız. Böylece @prop:omeas-dilation gereğince $m(3B) = 3^n m(B)$ olur.

::: theorem thm:ldiff-vitali-lemma (Vitali örtü lemması)
1. $B_1, \dots, B_k$, $\mathbb{R}^n$ içinde açık yuvarlar olsun. Bunların bazıları, $B_{i_1}, \dots, B_{i_j}$, ayrıktır ve şunu sağlar:
$$ \bigcup_{i=1}^{k} B_i \subseteq \bigcup_{l=1}^{j} 3 B_{i_l} , \qquad m\Big( \bigcup_{i=1}^{k} B_i \Big) \le 3^n \sum_{l=1}^{j} m(B_{i_l}) . $$ {#eq:ldiff-vitali}
2. $\mathcal{F}$, yarıçapları sınırlı olan, $\mathbb{R}^n$ içinde herhangi bir açık yuvar ailesi olsun. O zaman $\mathcal{F}$ ailesinin, ayrık yuvarlardan oluşan ve $\bigcup_{B \in \mathcal{F}} B \subseteq \bigcup_{B \in \mathcal{G}} 5B$ koşulunu sağlayan sayılabilir bir $\mathcal{G}$ alt ailesi vardır.
:::

Madde 1'in ispatı açgözlü bir seçimdir. @alg:ldiff-vitali bunu anlatır, @fig:ldiff-vitali ise çalışırken gösterir.

::: algorithm alg:ldiff-vitali (Ayrık yuvarların açgözlü seçimi)
1. girdi: $B_1, \dots, B_k$ açık yuvarları
2. yuvarları yarıçapları azalacak biçimde sıralayın ve hiçbir yuvarı seçilmiş saymadan başlayın
3. bu sıradaki her yuvar için: şimdiye kadar seçilmiş hiçbir yuvarla kesişmiyorsa onu seçin
4. seçilen yuvarları döndürün
:::

```go file=examples/N6/maximal/maximal.go region=vitali
for _, i := range order {
    ok := true
    for _, j := range chosen {
        if balls[i].Meets(balls[j]) {
            ok = false
            break
        }
    }
    if ok {
        chosen = append(chosen, i)
    }
}
```

::: figure fig:ldiff-vitali {fig=n6-ldiff-vitali width=0.8}
Düzlemde on iki daire (gri). Açgözlü seçim, vurgu renginde gösterilen ve birbirinden ayrık olan dört daireyi tutar. Yarıçapı üç katına çıkarılmış daireler (kesikli) on iki dairenin hepsini örter.
:::

::: proof
Madde 1 için: seçilen yuvarlar 3. adım gereğince ayrıktır. $B = B(x, r)$ seçilmemiş bir yuvar olsun. $B$, ondan önce gelen ve seçilmiş bir $B' = B(x', r')$ yuvarıyla kesişir. Dolayısıyla $r' \ge r$ olur. $y \in B$ ve bir $z \in B \cap B'$ noktası için şu sağlanır:
$$ |y - x'| \le |y - x| + |x - z| + |z - x'| < 2r + r' \le 3r' , $$
yani $B \subseteq 3B'$ olur. Seçilen her yuvar kendi üç katının içindedir, bu yüzden bütün yuvarların birleşimi üç katların birleşiminin içindedir. O zaman şu olur:
$$ m\Big( \bigcup_i B_i \Big) \le \sum_l m(3 B_{i_l}) = 3^n \sum_l m(B_{i_l}) . $$
Madde 2, @exr:ldiff-vitali-proof alıştırmasıdır.
:::

Algoritma her yuvarı seçilmiş olanlarla karşılaştırır, bu yüzden sıralamadan sonra en çok $k^2$ test yapar. Yarıçap sırası önemlidir. İlk seçilen küçük bir yuvar büyük bir yuvarı engelleyebilir ve büyük yuvarın küçüğün üç katının içinde olması gerekmez. Madde 2'de yarıçaplar sınırlı olmalıdır: $k = 1, 2, \dots$ için $B(0, k)$ yuvarları birbiriyle kesişir, bu yüzden $\mathcal{G}$ tek bir yuvardan oluşur ve $5B$ sınırlıdır.

::: check chk:ldiff-vitali-lemma
1. @alg:ldiff-vitali algoritmasını $\mathbb{R}$ içindeki $(0, 2)$, $(1, 4)$ ve $(3.5, 4.5)$ aralıklarına uygulayın. Hangilerini seçer? @eq:ldiff-vitali koşulunu kontrol edin.
2. $\mathbb{R}$ üzerinde, $I \subseteq J$ olan ve önce $I$'yı seçmenin $J$'nin $3I$ içinde olması koşulunu bozduğu iki aralık $I$ ve $J$ verin.
:::
