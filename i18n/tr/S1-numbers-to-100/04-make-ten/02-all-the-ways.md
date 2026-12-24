---
title: Bütün yollar
source: content/S1-numbers-to-100/04-make-ten/02-all-the-ways.md
source_hash: "1e1e0279"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

7, 5 ile 2'den oluşur. 4 ile 3'ten ya da 6 ile 1'den de oluşur. Bir sayı iki parçaya birden fazla yolla ayrılabilir. Bütün yolları bulduğumuzdan nasıl emin olabiliriz?

Önce bütün pullar koyu olsun. Sonra her adımda bir pulu beyaza çevirin. @fig:split-six bunu 6 pul için gösteriyor. Koyu parça her adımda bir eksilir, beyaz parça bir artar. Bütün 6 olarak kalır.

::: figure fig:split-six {fig=s1-split-six width=0.48}
Altı sayma pulu. Her sırada, üstteki sıradan bir fazla beyaz pul var. Sağda her sıranın iki parçası.
:::

Sıralar “6 ile 0”dan “0 ile 6”ya gider. Koyu parça 6'dan 0'a kadar her sayıyı bir kez alır. Bu yüzden hiçbir yol atlanmaz ve hiçbir yol iki kez bulunmaz. 6 için 7 yol vardır.

“4 ile 2” ve “2 ile 4” sıralarına bakın. Aynı iki sayı 6 eder, yalnızca sıraları farklıdır. 4 ile 2'nin 6 ettiğini biliyorsanız 2 ile 4'ün de 6 ettiğini bilirsiniz.

::: example ex:ways-for-four (4 için bütün yollar)
4 koyu pulla başlayın ve her adımda bir pulu beyaza çevirin: 4 ile 0, 3 ile 1, 2 ile 2, 1 ile 3, 0 ile 4. 4 için 5 yol vardır.
:::

## Oyun: Sallayıp dökme

Bir ya da iki kişilik bir oyun. Bir yüzü koyu, öbür yüzü beyaz olan 6 sayma pulu, bir bardak ve kâğıt gerekir. Madenî paralar da olur: tura koyu, yazı beyazdır.

1. Pulları bardağa koyun. Bardağı sallayın ve pulları @fig:shake-spill ile gösterildiği gibi masaya dökün.
2. Koyu pulları ve beyaz pulları sayın. Parçaları söyleyin: “4 ile 2, 6 eder”.
3. İki parçayı kâğıda yazın. O ikili zaten varsa yanına bir işaret koyun.
4. 6 için bütün 7 yolu bulana kadar oynayın. Hangi yol en çok geldi?

::: figure fig:shake-spill {fig=s1-shake-spill width=0.74}
(a) Bardağı sallayın. (b) Pullar masada: bazıları koyu, bazıları beyaz.
:::

::: check chk:all-the-ways
1. 5'i iki parçaya ayırmanın bir yolunu bulun.
2. @fig:split-six içinde 6'yı iki parçaya ayırmanın kaç yolu var?
3. 3 ile 5, 8 eder. 5 ile 3 kaç eder?
:::
