---
title: Sondan başa giderek kazanın
source: content/S8-patterns-rules-and-data/11-puzzles-with-rules/05-pzr-backwards.md
source_hash: "597fb991"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İki oyuncu 1'den 21'e kadar sayıyor. Sırayla oynuyorlar ve her turda bir oyuncu sıradaki 1, 2 ya da 3 sayıyı söylüyor. 21'i söyleyen oyuncu kazanıyor. Örneğin Kim “1, 2” diyor, Eren “3” diyor, Kim “4, 5, 6” diyor ve böyle devam ediyor.

Her seferinde kazanmanın bir yolu var mı? Sondan başlayın. 21'i söylemek istiyorsunuz. O hâlde 17'yi söylemek istiyorsunuz. Eren 17'den sonra ne derse desin, 18, 19 ya da 20'de durur ve siz 21'e kadar sayabilirsiniz. Aynı şekilde 17'den önce 13'ü, ondan önce de 9'u, 5'i ve 1'i söylemek istiyorsunuz. Bunu @fig:pzr-track içinde görebilirsiniz.

::: figure fig:pzr-track {fig=s8-pzr-track width=0.95}
1'den 21'e kadar olan sayılar. Kazandıran sayılar olan 1, 5, 9, 13, 17 ve 21 birbirinden 4 uzaktadır.
:::

::: proposition prop:pzr-four (Kazandıran sayılar)
Her turda 1, 2 ya da 3 sayı söylenen 21'e kadar oyunda kazandıran sayılar 1, 5, 9, 13, 17 ve 21'dir. Bunlar $4 \times n + 1$ sayılarıdır. İlk oyuncu 1'i söyler ve kazanır.
:::

::: proof
İki oyuncu birlikte bir turda her zaman 4 sayı söyleyebilir. Eren 1 sayı söylerse siz 3 söylersiniz. O 2 söylerse siz 2 söylersiniz. O 3 söylerse siz 1 söylersiniz. Böylece kazandıran bir sayıdan, 4 ilerideki bir sonrakine her zaman ulaşabilirsiniz ve 21'e varırsınız.
:::

::: example ex:pzr-twenty (20'ye kadar oyun)
Sonu 20 yapın. Dörder adımla sondan başa gidin: 20, 16, 12, 8 ve 4. İlk oyuncu 4'ü söyleyemez, çünkü en çok 3 sayı söyleyebilir ve 1, 2 ya da 3'te durur. Bu yüzden 4'ü ikinci oyuncu söyler ve ikinci oyuncu kazanır.
:::

::: pitfall pit:pzr-late (Sona kadar beklemek)
Eren rastgele oynuyor ve yalnızca 21'e yakın bir yerde kazanmaya çalışıyor. Ama Kim 17'yi söylediğinde Eren zaten kaybetmiştir. Başından değil, sonundan başlayarak plan yapın.
:::

::: check chk:pzr-backwards
1. Kim 13'ü söylüyor. Eren “14, 15” diyor. Kim ne söyler?
2. Her turda 1 ya da 2 sayı söylenen 21'e kadar oyunda hangi sayılar kazandırır?
3. Her turda 1, 2 ya da 3 sayı söylenen 30'a kadar oyunda ilk mi, ikinci mi oynamalısınız? Ne söylersiniz?
:::

## Oyun: 21'i söyleme

2 oyuncu için. Sırayla 1'den başlayarak sayın ve her turda 1, 2 ya da 3 sayı söyleyin. 21'i söyleyen oyuncu kazanır.

Kuralı bilmeyen bir arkadaşınıza karşı birkaç oyun oynayın. Sonra oyunu değiştirin: 30'a kadar sayın ya da her turda 1 ile 4 arasında sayı söyleyin. Oynamadan önce sondan başa giderek yeni kazandıran sayıları bulun.
