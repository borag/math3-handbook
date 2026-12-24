---
title: Bir tutarı oluşturun
source: content/S2-adding-and-subtracting/10-coins-and-notes/03-make-an-amount.md
source_hash: "f73b3220"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Aynı fiyatı ödemenin birçok yolu vardır. @fig:money-ways, 25 lirayı oluşturmanın üç yolunu gösteriyor.

::: figure fig:money-ways {fig=s2-money-ways width=1}
25 lirayı oluşturmanın üç yolu: (a) 10, 10 ve 5; (b) 20 ve 5; (c) 5'lik beş madenî para. (b) yolu en az parça kullanır.
:::

Üç yol da 25 lira eder. (b) yolu yalnızca 2 parça kullanır. Bir satıcı az parçayı sever, çünkü az parça çabuk sayılır. En az parçalı yolu nasıl bulursunuz?

::: proposition prop:money-fewest (En az parça)
Bir tutarı en az parçayla oluşturmak için tutardan büyük olmayan en büyük parçayı alın. Onu tutardan çıkarın ve kalanla aynı işlemi yapın. Hiçbir şey kalmayınca durun.
:::

::: proof (Neden işe yarar)
Büyük bir parça, iki ya da daha fazla küçük parçanın işini yapar. 10'luk bir madenî para iki tane 5'lik madenî paranın, 20'lik bir kâğıt para da iki tane 10'luk madenî paranın işini yapar. Bu yüzden küçük parçalar yerine büyük bir parça aldığınızda her seferinde daha az parça kullanırsınız. Tutara sığan en büyük parça, parça sayısını en çok azaltır. Bu kitaptaki madenî paralar ve kâğıt paralar için bu yol her zaman en az parçayı verir. Bir yetişkin bunu 100'e kadar her tutar için kontrol edebilir.
:::

::: example ex:money-make-87 (87 lirayı oluşturun)
87 lirayı en az parçayla oluşturun. Sığan en büyük parça 50'dir ve $87 - 50 = 37$ lira kalır. Sonra 20 alınır ve 17 kalır. Sonra 10 alınır ve 7 kalır. Sonra 5 alınır ve 2 kalır. Sonra 2 alınır ve hiçbir şey kalmaz. Yani $87 = 50 + 20 + 10 + 5 + 2$: beş parça.
:::

::: pitfall pit:money-too-big (Çok büyük bir parça)
Eren, 40 lirayı en az parçayla oluşturmak istiyor. 50'lik bir kâğıt parayla başlıyor. Ama 50, 40'tan büyüktür: Eren fazla ödemiş olur. Tutardan büyük olmayan en büyük parçayı alın. 40 için bu 20'dir, sonra yine 20: $40 = 20 + 20$.
:::

::: check chk:money-make
1. 30 lirayı iki farklı yolla oluşturun.
2. 64 lirayı en az parçayla oluşturun.
3. Canan şöyle diyor: “9 lirayı üç madenî parayla oluşturabilirim.” Hangi üç madenî para?
:::
