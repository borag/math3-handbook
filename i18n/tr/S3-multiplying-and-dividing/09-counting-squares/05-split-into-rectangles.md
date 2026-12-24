---
title: Dikdörtgenlere ayırın
source: content/S3-multiplying-and-dividing/09-counting-squares/05-split-into-rectangles.md
source_hash: "2be3bf6d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:csq-split içindeki şekil bir dikdörtgen değildir. Bir L'dir. Ama onu tek bir çizgiyle iki dikdörtgene kesebilirsiniz. Üst parçada 3 kareden oluşan 2 satır var, yani 6 kare. Alt parçada 6 kareden oluşan 2 satır var, yani 12 kare. L'nin alanı $6 + 12 = 18$ karedir.

::: figure fig:csq-split {fig=s3-csq-split width=0.8}
İki dikdörtgene ayrılmış bir L şekli: (a) L; (b) 6 karelik bir parça ve 12 karelik bir parça.
:::

::: proposition prop:csq-split (Parçaları toplayın)
Bir şekli üst üste binmeyen parçalara keserseniz, şeklin alanı parçaların alanlarının toplamıdır.
:::

::: proof (Neden işe yarar)
Şeklin her karesi bir parçanın içindedir ve yalnızca bir parçanın içindedir. Bu yüzden parçaların sayılarını topladığınızda şeklin her karesini bir kez saymış olursunuz.
:::

::: example ex:csq-big (Büyük bir dikdörtgen)
Bir dikdörtgende 13 kareden oluşan 4 satır var. @sec:split-tens-and-ones kısmındaki gibi her satırı 10 kareye ve 3 kareye ayırın. İki parçada $4 \times 10 = 40$ ve $4 \times 3 = 12$ kare vardır. Alan $40 + 12 = 52$ karedir.
:::

::: pitfall pit:csq-overlap (Bir parçayı iki kez saymayın)
Eren, @fig:csq-split içindeki L'yi 3 kareden oluşan 4 satırlı yüksek bir parçaya ve 6 kareden oluşan 2 satırlı geniş bir parçaya ayırıyor. $12 + 12 = 24$ buluyor. Ama iki parça üst üste biniyor: sol altta bulunan 3 karelik 2 satır ikisinin de içinde. Şekli, her kare yalnızca bir parçada olacak biçimde kesin.
:::

## Oyun: Izgarayı doldurun

İki oyunculu bir oyun. İki zar, 10 satırdan oluşan ve her satırda 10 kare bulunan bir ızgara ve her oyuncu için bir kurşun kalem gerekir. İki zarı atın. Bir zar satır sayısını, öbür zar her satırdaki kare sayısını verir. Bu dikdörtgeni ızgara üzerinde, kullanılmış kare olmayan bir yere çizin ve alanını içine yazın. Bu büyüklükte bir dikdörtgen sığmazsa sıranız boşa gider. Hiçbir oyuncu çizemeyince her oyuncu dikdörtgenlerinin alanlarını toplar. Toplamı büyük olan kazanır. @fig:csq-game dört turdan sonraki bir oyunu gösteriyor.

::: figure fig:csq-game {fig=s3-csq-game width=0.6}
Izgarayı doldurun oyunu, dört turdan sonra: Canan 3'e 4 ve 2'ye 5 çizdi, Eren ise 6'ya 1 ve 4'e 4 çizdi.
:::

::: check chk:csq-split
1. Bir şekil, 4 kareden oluşan 3 satırlı bir dikdörtgenden ve 2 kareden oluşan 2 satırlı bir dikdörtgenden meydana geliyor. Alanını bulun.
2. 12 kareden oluşan 3 satırlı bir dikdörtgenin alanını bulun. Onu onluklara ve birliklere ayırın.
3. Oyunda Eren 5 ve 6 atıyor. Dikdörtgenin içine hangi alanı yazar?
:::
