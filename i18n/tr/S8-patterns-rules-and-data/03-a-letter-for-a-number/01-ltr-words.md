---
title: Sözcüklerden bir harfe
source: content/S8-patterns-rules-and-data/03-a-letter-for-a-number/01-ltr-words.md
source_hash: "f35af7ff"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Eren bir kare sırasının çubuklarını nasıl saydığını anlatıyor: “Kare sayısını alın. Onu 3 ile çarpın. Sonra 1 ekleyin.” Bu kural her sıra için işe yarar. @fig:ltr-words bunu 1, 2 ve 3 kare için gösteriyor.

::: figure fig:ltr-words {fig=s8-ltr-words width=1}
1, 2 ve 3 karelik sıralar için Eren'in kuralı. Kare sayısı değişiyor, kural aynı kalıyor.
:::

@fig:ltr-words içindeki her işlemde $\times$ 3 ve + 1 parçaları aynı kalıyor. Yalnızca kare sayısı değişiyor. Bu yüzden Eren kuralı bir kez yazıyor ve kare sayısı için bir kutu koyuyor:

$$\square \times 3 + 1.$$

Kuralı kullanmak için kare sayısını kutuya koyun. 4 kare için: $4 \times 3 + 1 = 13$.

Matematikçiler kutunun yerine bir harf kullanır. Eren kare sayısı için $n$ harfini seçiyor. O zaman çubuk sayısı şudur:

$$n \times 3 + 1, \quad \text{ya da} \quad 3 \times n + 1.$$

$n$ harfi bir sayıdır. Örüntünün adım numarasıdır, bu yüzden 1, 2, 3, 100 ya da başka herhangi bir adım numarası olabilir. Herhangi bir adımdaki sayıyı adım numarasından veren kurala örüntünün **genel kural**ı denir.

::: example ex:ltr-crosses (Canan'ın artıları)
@sec:grw-steps kısmındaki Canan'ın artılarında $n$. adımda bir orta karo ve $n$'er karoluk 4 kol var. Sözcüklerle: “Adım numarasını 4 ile çarpın ve 1 ekleyin.” Harfle: $4 \times n + 1$.
:::

::: example ex:ltr-corners (Kim'in L şekilleri)
Kim'in L şekillerinde bir köşe noktası ve $n$'er noktalık 2 kol var. Genel kural $2 \times n + 1$'dir.
:::

Genel kural, adım kuralıyla aynı şey değildir. Çubukların adım kuralı “4'ten başlayın ve her seferinde 3 ekleyin” der. Sonraki adımı kendinden önceki adımdan verir. $3 \times n + 1$ genel kuralı ise herhangi bir adımı, önceki adımlar olmadan, adım numarasından verir.

::: pitfall pit:ltr-jump-only (Sıçrama kuralın tamamı değildir)
Eren çubukların kuralını “$+ 3$” diye yazıyor. Bu, listenin yalnızca sıçramasıdır. Listenin nereden başladığını söylemez ve 100. adımı hemen vermez. $3 \times n + 1$ genel kuralı ikisini de söyler.
:::

::: check chk:ltr-words
1. $5 \times n + 2$ kuralını sözcüklerle söyleyin.
2. “Adım numarasını 6 ile çarpın ve 1 çıkarın” kuralını $n$ harfiyle yazın.
3. Çubuklardan bir üçgen sırası için $2 \times n + 1$ çubuk gerekiyor. 4 üçgen için kaç çubuk gerekir?
:::
