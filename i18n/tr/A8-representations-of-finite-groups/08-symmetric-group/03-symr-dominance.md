---
title: "Baskınlık sıralaması"
source: content/A8-representations-of-finite-groups/08-symmetric-group/03-symr-dominance.md
source_hash: "71c2d4da"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\xi^\lambda$'nın hangi indirgenemez bileşenleri olabilir? Yanıt, bölüntüler üzerinde bir kısmi sıralama kullanır. Bu sıralamada bir bölüntü, diyagramının üst satırları uzun olduğunda büyüktür.

::: definition def:symr-dominance (Baskınlık sıralaması)
$\lambda$ ve $\mu$, $n$'nin bölüntüleri olsun. Şu koşul sağlanıyorsa $\mu$, $\lambda$'ya baskındır deriz ve $\mu \trianglerighteq \lambda$ yazarız:
$$ \mu_1 + \dots + \mu_i \ge \lambda_1 + \dots + \lambda_i \qquad \text{, şu değerlerin her biri için: } i \ge 1 . $$
Bu bağıntıya **baskınlık sıralaması** (dominance order) denir. $\mu \trianglerighteq \lambda$ ve $\mu \ne \lambda$ olduğunda $\mu \triangleright \lambda$ yazarız.
:::

::: lean def:symr-dominance
:::

Bağıntı yansımalı ve geçişkendir. Kısmi toplamlar parçaları belirlediğinden ters simetriktir. Demek ki bir kısmi sıralamadır. $(n)$ bölüntüsü bütün ötekilere baskındır ve bütün ötekiler $(1^n)$'ye baskındır. $n \le 5$ için herhangi iki bölüntü karşılaştırılabilir, ama $n = 6$ için $(4, 1, 1)$'in kısmi toplamları $4, 5, 6$, $(3, 3)$'ünküler $3, 6, 6$'dır. Hiçbiri ötekine baskın değildir. Aynısı $(4, 1^{n - 4})$ ve $(3, 3, 1^{n - 6})$ için de geçerlidir, dolayısıyla $n \ge 6$ için sıralama tam değildir. @fig:symr-dominance $6$'nın $11$ bölüntüsü üzerindeki sıralamayı gösterir.

::: figure fig:symr-dominance {fig=a8-symr-dominance width=0.95}
$6$'nın bölüntüleri üzerindeki baskınlık sıralamasının Hasse diyagramı; $(6)$ solda, $(1^6)$ sağdadır. $\mu \triangleright \lambda$ olduğunda ve aralarında hiçbir bölüntü bulunmadığında bir ayrıt soldaki $\mu$'yü sağdaki $\lambda$'ya bağlar. $(4, 1, 1)$, $(3, 3)$ ikilisi ile $(3, 1^3)$, $(2^3)$ ikilisi, karşılaştırılamadıkları için üst üste durur. Eşlenik almak resmi soldan sağa ters çevirir.
:::

Sözlük sırası baskınlık sıralamasını genişletir. Gerçekten, $\mu \triangleright \lambda$ olsun ve $i$, $\mu_i \ne \lambda_i$ olan ilk indis olsun. Kısmi toplamlar $i$'den önce eşittir ve $\mu_1 + \dots + \mu_i \ge \lambda_1 + \dots + \lambda_i$'dir, dolayısıyla $\mu_i > \lambda_i$ olur. @fig:symr-dominance içindeki simetri bir sonraki sonuçtur.

::: proposition prop:symr-dominance-transpose (Baskınlık ve eşlenik alma) {lean="none: the statement is a combinatorial fact about partitions and fillings, whose proof is long and left to a later pass"}
$\lambda$ ve $\mu$, $n$'nin bölüntüleri olsun. O zaman ancak ve ancak $\lambda' \trianglerighteq \mu'$ ise $\mu \trianglerighteq \lambda$ olur.
:::

::: proof
$\lambda$'nın diyagramının ilk $j$ sütunundaki kutuları satır satır sayın. Bu, $\lambda'_1 + \dots + \lambda'_j = \sum_i \min(\lambda_i, j)$ verir. $\min(a, j) = a - \max(a - j, 0)$ ve $\lambda_i$'lerin toplamı $n$ olduğundan
$$ \lambda'_1 + \dots + \lambda'_j = n - \sum_i \max(\lambda_i - j, 0) . $$
$\lambda_i - j$ sayıları $i$'ye göre azalır, dolayısıyla pozitif kısımlarının toplamı, $r \ge 0$ üzerinden $\sum_{i \le r}(\lambda_i - j)$ kısmi toplamlarının en büyüğüdür. $\lambda$'nın ve $\mu$'nün ilk $r$ parçasının toplamları için $\Lambda_r$ ve $M_r$ yazın. O zaman
$$ \sum_i \max(\lambda_i - j, 0) = \max_{r \ge 0}(\Lambda_r - rj) , $$
olur ve aynısı $\mu$ için de geçerlidir. $\mu \trianglerighteq \lambda$ ise her $r$ için $\Lambda_r \le M_r$'dir, dolayısıyla $\lambda$ için olan maksimum en çok $\mu$ için olan maksimum kadardır. Demek ki her $j$ için $\lambda'_1 + \dots + \lambda'_j \ge \mu'_1 + \dots + \mu'_j$, yani $\lambda' \trianglerighteq \mu'$ olur. Karşıtı için bunu $\lambda'$ ve $\mu'$'ye uygulayın ve $\lambda'' = \lambda$ ile $\mu'' = \mu$'yü kullanın.
:::

Bütün bölümü yürüten lemma iki doldurmayı karşılaştırır. @fig:symr-row-column lemmanın uygulandığı durumu gösterir.

::: lemma lem:symr-row-column (Sütunlara karşı satırlar) {lean="none: the statement is a combinatorial fact about partitions and fillings, whose proof is long and left to a later pass"}
$t$, $\lambda$'nın, $s$ de $\mu$'nün bir doldurması olsun, ikisi de $1, \dots, n$ sayılarıyla. $t$'nin aynı satırındaki iki sayının hiçbir zaman $s$'nin aynı sütununda bulunmadığını varsayın.

1. O zaman $\mu \trianglerighteq \lambda$ olur.
2. $\mu = \lambda$ ise her $i$ için, $t$'nin $i$ satırındaki sayılar tam olarak $s$'nin $1, \dots, \lambda_i$ sütunlarında, her birinde bir sayı olmak üzere bulunur.
:::

::: figure fig:symr-row-column {fig=a8-symr-row-column width=0.95}
Solda $(3, 2, 1)$'in bir $t$ doldurması, sağda $(3, 2, 1)$'in bir $s$ doldurması; $t$'nin satırları üç renktedir. $s$'nin her sütununda her renkten en çok bir sayı vardır. Lemmanın 2. maddesinin söylediği gibi, $t$'nin $i$ satırındaki sayılar $s$'nin ilk $\lambda_i$ sütunundadır, her birinde bir tane.
:::

::: proof
$i$'yi sabitleyin. $t$'nin ilk $i$ satırında $\lambda_1 + \dots + \lambda_i$ sayı vardır. $s$'nin $c$ sütununda, $t$'nin her satırından en çok bir sayı, dolayısıyla bu sayılardan en çok $i$ tane vardır. Bu sütunda toplam olarak da en çok $\mu'_c$ sayı vardır. $\mu$'nün ilk $i$ satırındaki kutuları sütun sütun saymak $\sum_c \min(\mu'_c, i) = \mu_1 + \dots + \mu_i$ verir. Demek ki
$$ \lambda_1 + \dots + \lambda_i \le \sum_c \min(\mu'_c, i) = \mu_1 + \dots + \mu_i . $$ {#eq:symr-row-column}
Bu, 1. maddeyi ispatlar. Şimdi $\mu = \lambda$ olsun. O zaman her $i$ için @eq:symr-row-column eşitsizliğinin iki ucu eşittir. Demek ki her $i$ için $s$'nin $c$ sütununda, $t$'nin ilk $i$ satırından tam olarak $\min(\lambda'_c, i)$ sayı vardır. $i - 1$ durumunu çıkarın: $c$ sütununda ancak ve ancak $\min(\lambda'_c, i) - \min(\lambda'_c, i - 1) = 1$ ise, yani $i \le \lambda'_c$ ise $t$'nin $i$ satırından bir sayı vardır. Bu, ancak ve ancak $c \le \lambda_i$ ise geçerlidir.
:::

::: check chk:symr-dominance
1. $(3, 3) \trianglerighteq (4, 1, 1)'$ doğru mudur? Önce $(4, 1, 1)'$'yü hesaplayın.
2. $(2, 2)$'nin bir $s$ ve $(3, 1)$'in bir $t$ doldurmasını, $t$'nin bir satırındaki sayıların hiçbir ikisi $s$'nin bir sütununda bulunmayacak biçimde bulun ya da böyle doldurmaların olmadığını gösterin.
3. $(n - 1, 1)$'in, $n$'nin $(n)$'den farklı her bölüntüsüne baskın olduğunu gösterin.
:::
