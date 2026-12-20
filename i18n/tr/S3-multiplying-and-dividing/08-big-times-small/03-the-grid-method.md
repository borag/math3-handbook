---
title: Izgara yöntemi
source: content/S3-multiplying-and-dividing/08-big-times-small/03-the-grid-method.md
source_hash: "8aec5b4d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bütün blokları çizmeniz gerekmez. Izgara, parçaları kısa bir biçimde gösterir. $4 \times 23$ için 4 satırlı bir dikdörtgen çizin. @fig:bts-grid içindeki gibi, onu 20 için geniş bir parçaya, 3 için dar bir parçaya ayırın. Her parçanın çarpımını içine yazın, sonra toplayın.

::: figure fig:bts-grid {fig=s3-bts-grid width=0.75}
$4 \times 23$ için ızgara: $4 \times 20 = 80$ ve $4 \times 3 = 12$, yani $4 \times 23 = 92$.
:::

::: proposition prop:bts-grid (Izgara parçaları toplar)
Izgarada her parça, küçük sayı ile büyük sayının bir parçasının çarpımıdır. Çarpım, parçaların toplamıdır. $4 \times 23$ için parçalar 80 ve 12'dir ve $80 + 12 = 92$.
:::

::: proof (Neden işe yarar)
Izgara, 23'lük 4 satırın kısa bir resmidir. Her satır 20 ve 3'ten oluşur. Geniş parça 4 tane 20'yi, dar parça 4 tane 3'ü tutar. İkisi birlikte 4 satırın tamamını tutar.
:::

::: example ex:bts-stamps (Pul tabakaları)
Bir tabakada 25 pul var. 6 tabakada kaç pul var? Izgara: $6 \times 20 = 120$ ve $6 \times 5 = 30$. Yani $6 \times 25 = 120 + 30 = 150$.
:::

::: pitfall pit:bts-two-is-twenty (23 içindeki 2, 2 onluktur)
Kim geniş parçaya $4 \times 2 = 8$ yazıyor ve $8 + 12 = 20$ buluyor. Ama 23 içindeki 2, 2 onluk demektir, yani 20'dir. Geniş parça $4 \times 20 = 80$'dir.
:::

::: check chk:bts-grid
1. $3 \times 24$ için bir ızgara çizin ve çarpımı bulun.
2. $5 \times 16$ için bir ızgara çizin ve çarpımı bulun.
3. Kim $4 \times 31 = 34$ buluyor. Izgarayı çizin ve onun hatasını bulun.
:::
