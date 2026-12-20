---
title: İyi sıralama teoremi
source: content/F3-set-theory/07-axiom-of-choice/02-cho-well-ordering.md
source_hash: "3f4eade5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 6, bir kümenin kardinalini bir iyi sıralama ile tanımladı. Hangi kümelerin bir iyi sıralaması vardır? Seçimle hepsinin. Zermelo bunu 1904'te ispatladı [@zermelo1904]. Fikri kümeyi sıraya dizmektir: bir ilk eleman seçin, sonra kalanlardan bir sonraki elemanı seçin ve hiçbir şey kalmayana kadar ordinaller boyunca sürdürün.

::: theorem thm:cho-well-ordering (İyi sıralama teoremi)
Seçim aksiyomunu varsayın. O zaman her kümenin bir iyi sıralaması vardır.
:::

Her kümenin bir iyi sıralamasının olduğunu söyleyen önermeye **iyi sıralama teoremi** (well-ordering theorem) diyoruz.

::: proof
$A$ bir küme olsun ve $f$, $\mathcal{P}(A) \setminus \{\emptyset\}$ kümesi için bir seçim fonksiyonu olsun. $A$ kümesi kendisinin bir elemanı değildir, bu yüzden onu listenin sonu için bir işaret olarak kullanabiliriz. Sonlu ötesi özyineleme ile (@thm:tfr-recursion) her $\alpha$ ordinali için şunu tanımlayın:

$$
a_\alpha = \begin{cases} f(A \setminus \{a_\beta : \beta < \alpha\}) & \text{bu küme boş değilse,} \\ A & \text{aksi hâlde.} \end{cases}
$$

Her $\alpha < h(A)$ için $a_\alpha \ne A$ olduğunu varsayın; burada $h(A)$, @thm:crd-hartogs içindeki Hartogs sayısıdır. O zaman $\alpha < h(A)$ olan her $a_\alpha$, $\beta < \alpha$ olan bütün $a_\beta$'lardan farklı olan, $A$'nın bir elemanıdır. Yani $\alpha \mapsto a_\alpha$, $h(A)$'dan $A$'ya bir bire bir dönüşümdür. Bu, @thm:crd-hartogs ile çelişir. Öyleyse $a_\theta = A$ olan en küçük bir $\theta$ vardır. O zaman $A = \{a_\beta : \beta < \theta\}$ olur ve $\beta \mapsto a_\beta$ dönüşümü $\theta$'dan $A$ üzerine bire bir örten bir fonksiyondur. $a_\beta < a_\gamma$ ancak ve ancak $\beta < \gamma$ olması ile verilen sıralama, $\theta$ sıralamasının bir kopyası olduğu için $A$ üzerinde bir iyi sıralamadır.
:::

::: lean thm:cho-well-ordering
:::

@fig:cho-zermelo, özyinelemeyi yedi noktalı bir küme üzerinde gösteriyor. Seçim fonksiyonu bütün seçimleri, özyineleme başlamadan önce bir kerede yapar. İspatın can alıcı noktası budur: özyineleme her adım için bir kural ister ve bu kural $f$'dir.

::: figure fig:cho-zermelo {fig=f3-cho-zermelo width=0.7}
@thm:cho-well-ordering içindeki özyineleme, yedi noktalı bir $A$ kümesi üzerinde. $\alpha$ adımında seçim fonksiyonu $f$, henüz listelenmemiş noktalardan $a_\alpha$'yı seçer. $a_0, a_1, \dots, a_6$ listesi, $A$ üzerinde $7$ tipinde bir iyi sıralamadır.
:::

İspat bir iyi sıralamadan fazlasını verir. $\theta$ ordinali $A$ ile eşgüçlüdür, bu yüzden her kümenin @def:crd-cardinal anlamında bir $|A|$ kardinali vardır. Seçimle birlikte Bölüm 6 yalnızca verilmiş bir iyi sıralaması olan kümelere değil, bütün kümelere uygulanır.

::: corollary cor:cho-cardinal (Her kümenin bir kardinali vardır)
Seçim aksiyomunu varsayın. O zaman her $A$ kümesi tek bir $|A|$ kardinaliyle eşgüçlüdür ve herhangi $A$ ve $B$ kümeleri için $|A| \le |B|$ eşitsizliği ancak ve ancak $A$'dan $B$'ye bire bir bir fonksiyon varsa sağlanır.
:::

::: proof
@thm:cho-well-ordering gereğince $A$'nın bir iyi sıralaması vardır ve gerisini @prop:crd-compare verir.
:::

::: lean cor:cho-cardinal
:::

Hiç kimse $\mathbb{R}$ için bir iyi sıralama yazamaz. Teorem böyle bir sıralamanın var olduğunu söyler ve ispatı onu nasıl bulacağımızı söylemez.

::: check chk:cho-well-ordering
1. İspattaki özyinelemeyi $A = \{1, 2, 3\}$ üzerinde $f(X) = \max X$ seçim fonksiyonuyla çalıştırın. İyi sıralama nedir ve $\theta$ kaçtır?
2. Özyineleme sonun işareti olarak neden $\emptyset$ değil de $A$'yı kullanıyor?
3. $\omega$'nın boş olmayan alt kümeleri üzerinde $f(X) = \min X$ seçim fonksiyonuyla, $A = \omega$ için $\theta$ nedir?
:::
