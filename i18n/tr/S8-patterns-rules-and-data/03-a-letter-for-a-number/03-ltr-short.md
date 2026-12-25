---
title: Bir kuralı yazmanın kısa yolu
source: content/S8-patterns-rules-and-data/03-a-letter-for-a-number/03-ltr-short.md
source_hash: "8c37128a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Matematikçiler $3 \times n$'yi daha kısa yazar: $3n$. Bir harfin yanına yazılan bir sayı, ikisini çarptığınız anlamına gelir. Böylece çubukların kuralı $3n + 1$, artıların kuralı $4n + 1$ olur.

Sayı önce gelir: $n3$ değil, $3n$ yazarız. $n \times 3 = 3 \times n$ olduğu için $3n$ kısa yazımı ikisi için de doğrudur.

::: example ex:ltr-short-forms (Kısa yazımlar)
$5 \times n$, $5n$ olur. $n \times 7$, $7n$ olur. $2 \times n + 9$, $2n + 9$ olur. $1 \times n$ ise $n$ diye yazılır.
:::

@fig:ltr-cups $3n + 1$'in sayma pullarıyla ne anlama geldiğini gösteriyor. Her bardakta $n$ pul var. 3 bardak ve 1 pul daha var. Bardakların içini göremezsiniz, bu yüzden $n$ herhangi bir sayı olabilir. Her bardakta 2 pul olduğunda $3 \times 2 + 1 = 7$ pul var. Her bardakta 5 pul olduğunda $3 \times 5 + 1 = 16$ pul var.

::: figure fig:ltr-cups {fig=s8-ltr-cups width=1}
Bardaklarla $3n + 1$. (a) $n$'er pullu 3 bardak ve 1 pul daha. (b) $n = 2$ için: 7 pul. (c) $n = 5$ için: 16 pul.
:::

::: example ex:ltr-three-times (Aynı sayının üç kez toplanması)
$n + n + n$, $n$'er pullu üç bardaktır, bu yüzden $n + n + n = 3n$. Aynı biçimde $n + n = 2n$.
:::

::: pitfall pit:ltr-digits (3n iki basamaklı bir sayı değildir)
$n = 5$ iken Eren $3n$'yi 35 diye okuyor. Ama $3n$, $3 \times n$ demektir, yani $3n$, $3 \times 5 = 15$'tir. 35'in iki rakamı 3 onluğu ve 5 birliği gösterir. $3n$'de ise 3 ile $n$ çarpılır.
:::

Bir toplamın parçalarının sırası toplamı değiştirmez. Bu yüzden $3n + 1$ ile $1 + 3n$ aynı kuraldır. Eren'in çubukları görme biçimi, “bir çubuk ve her kare için 3 çubuk”, $1 + 3n$'dir ve ikisi de 100. adımda 301 verir.

::: check chk:ltr-short
1. Kısa yazımla yazın: $8 \times n + 1$, $n \times 4$, $n + n + n + n$.
2. $n = 6$ için $7n$ ve $7n + 3$ ifadelerinin değerini bulun.
3. Kim, $n = 4$ için $2n$'nin 24 olduğunu söylüyor. Haklı mı?
:::
