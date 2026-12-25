---
title: Hangi parça aynı kalır, hangi parça büyür?
source: content/S8-patterns-rules-and-data/02-growing-patterns/02-grw-what-changes.md
source_hash: "1f582576"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Canan 10 numaralı artı için kaç karo gerektiğini bilmek istiyor. 4, 5, 6 numaralı artıları ve böyle 10'a kadar hepsini kurabilir. Ama daha hızlı bir yol var: her artının nasıl yapıldığına bakın. @fig:grw-stays içinde ortadaki karo koyu, kollar açık renkli.

::: figure fig:grw-stays {fig=s8-grw-stays width=1}
Aynı artılar, ortadaki karo koyu ve kollar açık renkli. Her artıda 1 orta karo ve 4 kol var.
:::

Orta karo her artıda var. Aynı kalır. Kollar büyür: 1. adımda her kolda 1 karo, 2. adımda her kolda 2 karo, 3. adımda her kolda 3 karo var. Yani her adımda bir kolda adım numarası kadar karo var.

::: example ex:grw-cross-ten (10 numaralı artı)
10 numaralı artıda 1 orta karo ve onar karoluk 4 kol var. Bu, $1 + 4 \times 10 = 1 + 40 = 41$ karo eder. Canan'ın yalnızca 30 karosu var, bu yüzden bu artıyı kuramaz.
:::

Bu bakış birçok büyüyen örüntüde işe yarar. Aynı kalan parçayı bulun. Sonra büyüyen parçaları bulun ve her adımda her parçada kaç öğe olduğunu söyleyin.

::: proposition prop:grw-parts (Aynı kalan ve büyüyen parçalar)
Büyüyen bir örüntüde $s$ öğelik, aynı kalan bir parça ve büyüyen $g$ parça var. 1. adımda büyüyen her parçada 1 öğe, 2. adımda 2 öğe var ve böyle devam eder. O zaman 10. adımda $s + g \times 10$ öğe vardır ve her adımda kendinden önceki adımdan $g$ öğe fazla vardır.
:::

::: proof (Neden işe yarar)
10\. adımda büyüyen $g$ parçanın her birinde 10 öğe var. Bu, $g \times 10$ öğe eder ve aynı kalan $s$ öğeyle birlikte $s + g \times 10$ olur. Bir adımdan sonrakine geçerken büyüyen her parça bir öğe daha alır. Büyüyen $g$ parça var, bu yüzden adım $g$ öğe fazla olur.
:::

::: example ex:grw-corner-ten (Kim'in 10 numaralı L şekli)
@fig:grw-dots içindeki Kim'in L şekillerinde köşedeki nokta aynı kalır. 2 kol büyür ve $n$. adımda her kolda $n$ nokta var. Böylece 10. adımda $1 + 2 \times 10 = 21$ nokta var.
:::

::: example ex:grw-which-cross (Hangi artıda 61 karo var?)
Bir artıda 1 orta karo ve 4 kol var. Artıda 61 karo varsa kollarda $61 - 1 = 60$ karo vardır. 4 kolun her birinde $60 \div 4 = 15$ karo var. Demek ki bu, 15 numaralı artıdır.
:::

::: pitfall pit:grw-forget-middle (Orta karoyu unutmak)
Eren “10 numaralı artıda onar karoluk 4 kol var. Yani 40 karo var” diyor. Orta karoyu unuttu. Aynı kalan parça her adımda vardır, bu yüzden onu hep ekleyin: $1 + 40 = 41$.
:::

::: check chk:grw-what-changes
1. 20 numaralı artıda kaç karo var?
2. Kim'in 50 numaralı L şeklinde kaç nokta var?
3. Canan 30 karosuyla en büyük hangi artıyı kurabilir? Kaç karo artar?
:::
