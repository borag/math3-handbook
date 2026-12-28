---
title: "Parçalardan oluşan sistemler"
source: content/S21-counting-and-probability/09-independent-events/04-idp-systems.md
source_hash: "5c4c0d04"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir makine parçalardan oluşur ve her parça bozulabilir. Mühendisler şunu sorar: her parçanın ne kadar güvenilir olduğunu biliyorsak makine ne kadar güvenilirdir? Parçalar birbirinden bağımsız bozulduğunda bu soruyu bağımsız olayların çarpım kuralı cevaplar. Bu kısım parçaları birleştirmenin en basit iki yolunu ele alır.

## Seri ve paralel

Seri bir sistemde parçalar bir zincir oluşturur ve sistem ancak her parça çalıştığında çalışır. Paralel bir sistemde parçalar birbirinin kopyasıdır ve sistem en az bir parça çalıştığında çalışır.

@fig:idp-systems iki yolu gösterir. Bir lamba bozulunca bütün dizinin söndüğü bir lamba dizisi seri bağlıdır. Tek motorla uçabilen bir uçağın iki motoru paralel bağlıdır.

::: figure fig:idp-systems {fig=s21-idp-systems width=0.9}
Solda: seri bağlı üç parça. Bir sinyal ancak üç parça da çalıştığında soldan sağa geçer. Sağda: paralel bağlı üç parça. Bir sinyal en az bir parça çalıştığında geçer.
:::

::: theorem thm:idp-systems (Seri ve paralel)
Bir sistemin parçaları birbirinden bağımsız çalışsın ve $i = 1, \ldots, n$ için $i$ numaralı parça $p_i$ olasılıkla çalışsın.

1. Seri bir sistem $p_1 p_2 \cdots p_n$ olasılıkla çalışır.
2. Paralel bir sistem $1 - (1 - p_1)(1 - p_2) \cdots (1 - p_n)$ olasılıkla çalışır.
:::

::: proof
1. Seri sistem, ancak ve ancak bütün parçalar çalışırsa çalışır. Bağımsızlık gereğince bunun olasılığı $p_1 p_2 \cdots p_n$ olur.
2. Paralel sistem, ancak ve ancak bütün parçalar bozulursa bozulur. Bozulmalar da bağımsızdır (iki parça için @thm:idp-complement, $n$ parça için @exr:idp-mutual-n), bu yüzden bütün parçalar $(1 - p_1) \cdots (1 - p_n)$ olasılıkla bozulur. Tümleyenini alın.
:::

Seri bir sistem en zayıf parçasından daha zayıftır, paralel bir sistem ise en güçlü parçasından daha güçlüdür.

::: example ex:idp-chain (Uzun bir zincir)
Bir makinenin seri bağlı 10 parçası var ve her parça 0.99 olasılıkla çalışıyor. Makine $0.99^{10} \approx 0.904$ olasılıkla çalışır. Her parça yüz denemede yalnızca bir kez bozulsa da makinelerin yaklaşık onda biri bozulur. Böyle 100 parça olsaydı makine $0.99^{100} \approx 0.366$ olasılıkla çalışırdı.
:::

::: example ex:idp-pumps (Yedek bir pompa)
Bir pompa 0.9 olasılıkla çalışıyor. Paralel bağlı ikinci bir pompayla çalışma olasılığı şudur:
$$ 1 - 0.1 \cdot 0.1 = 0.99. $$
Bozulma olasılığı 0.1'den 0.01'e düşer. Üçüncü bir pompa $1 - 0.001 = 0.999$ verir. Her yedek parça bozulma olasılığını 10'a böler.
:::

## Karma sistemler

Daha büyük sistemler blokları seri ve paralel olarak birleştirir. Önce her bloğun olasılığını bulun, sonra blokları birleştirin.

::: example ex:idp-mixed (Bir pompa ve iki vana)
Su, 0.9 olasılıkla çalışan bir pompadan geçer, sonra her biri 0.8 olasılıkla çalışan paralel bağlı iki vanadan geçer. Vana bloğu $1 - 0.2^2 = 0.96$ olasılıkla çalışır. Pompa ve vana bloğu seri bağlıdır, bu yüzden sistem şu olasılıkla çalışır:
$$ 0.9 \cdot 0.96 = 0.864. $$
Yedek bir pompa, üçüncü bir vanadan daha çok işe yarar: iki pompa ve iki vana $0.99 \cdot 0.96 \approx 0.950$ verirken bir pompa ve üç vana $0.9 \cdot 0.992 \approx 0.893$ verir.
:::

::: pitfall pit:idp-common-cause (Ortak neden)
Formüller bağımsız bozulmalar ister. Tek bir elektrik hattını paylaşan iki pompa ya da yakıtı tek bir depodan alan iki motor birlikte bozulabilir. O zaman $0.1 \cdot 0.1$ çarpımı gerçek olasılıktan çok daha küçük kalır. Mühendisler buna ortak neden arızası der. Çarpmadan önce şunu sorun: tek bir olay birkaç parçayı aynı anda bozabilir mi?
:::

::: check chk:idp-systems
1. Seri bağlı dört parçanın her biri 0.95 olasılıkla çalışıyor. Sistemin çalışma olasılığını bulun.
2. Paralel bağlı iki parça 0.7 ve 0.6 olasılıkla çalışıyor. Sistemin çalışma olasılığını bulun.
3. En az 0.99 olasılıkla çalışan bir sistem elde etmek için, olasılığı 0.5 olan kaç parçayı paralel bağlamak gerekir?
:::
