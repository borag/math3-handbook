---
title: Herhangi bir sırayla
source: content/S1-numbers-to-100/05-adding/03-any-order.md
source_hash: "9c3f3b83"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:domino-turn içindeki dominoya bakın. Bir yarısında 2 nokta, öbür yarısında 5 nokta var. Hepsi birlikte 7 nokta eder. Şimdi dominoyu yarım tur döndürün. 5 solda, 2 sağda. Şimdi kaç nokta var?

::: figure fig:domino-turn {fig=s1-domino-turn width=0.67}
Bir domino ve aynı dominonun ters çevrilmiş hâli. İkisinde de 7 nokta var.
:::

Hâlâ 7 nokta var. Dominoyu çevirmek ne bir nokta ekler ne de bir nokta çıkarır. Yani $2 + 5 = 7$ ve $5 + 2 = 7$.

::: proposition prop:add-any-order (Herhangi bir sırayla toplayın)
İki sayıyı toplarken hangi sırayla toplarsanız toplayın aynı toplamı bulursunuz. Örneğin $2 + 5$ ve $5 + 2$ ikisi de 7'dir.
:::

::: proof (Neden işe yarar)
Toplam, iki gruptaki nesnelerin birlikte kaç tane olduğunu söyler. $2 + 5$ yerine $5 + 2$ toplarsanız nesneler aynıdır, yalnızca saymanın sırası değişir. Bölüm 1'de saymanın sırasının sayıyı değiştirmediğini görmüştünüz (@prop:count-any-order).
:::

Bu bilgi işinizi kolaylaştırır. $6 + 3 = 9$ olduğunu biliyorsanız $3 + 6 = 9$ olduğunu da bilirsiniz. İleriye doğru sayarken her zaman büyük sayıdan başlayabilirsiniz.

::: example ex:one-plus-nine (Bir artı dokuz)
$1 + 9$ kaçtır? 1'den başlayıp ileriye doğru 9 sayı mı sayacaksınız? O zaman dokuz sayı söylemeniz gerekir. Sırayı çevirin: $9 + 1$. 9'un 1 fazlası 10'dur. Yani $1 + 9 = 10$.
:::

::: check chk:any-order
1. $4 + 5 = 9$. $5 + 4$ kaçtır?
2. Hangisinde ileriye doğru saymak daha hızlıdır: $2 + 7$ mi, $7 + 2$ mi?
3. $3 + 6$ ile $6 + 3$ aynı mıdır?
:::
