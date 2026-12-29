---
title: Herkül ve hidra
source: content/F13-proof-theory/06-indp-unprovable/04-indp-hydra.md
source_hash: "626a2b42"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Herkül'ün ikinci görevi, çok başlı bir hayvan olan Lerna hidrasını öldürmekti. Bir başı kesince yenileri çıkıyordu. Kirby ve Paris bu hikâyeden matematiksel bir oyun yaptı ve onu Goodstein dizileri hakkındaki teoremleriyle birlikte yayımladı [@kirby1982]. Hidra bir ağaçtır, başlar onun yapraklarıdır ve yeni başlar belirli bir biçimde çıkar. Herkül her adımda bir baş keser. Hidra gittikçe büyür. Herkül kazanabilir mi?

## Kurallar

::: definition def:indp-hydra (Hidra ve savaş) {lean="none: planned in math3-lean on the codes of Chapter 3"}
Bir *hidra*, her düğümün çocuklarının soldan sağa bir sırası olan, köklü, sonlu bir ağaçtır. Bir *baş*, çocuğu olmayan ve kök olmayan bir düğümdür.

**Hidra oyunu** (hydra game), bir ilk $s \ge 0$ aşamasından başlayarak $s, s + 1, s + 2, \dots$ ile numaralanan *aşamalarla* ilerler. $n$ numaralı aşamada Herkül bir $x$ başı seçer ve onu keser. $p$, $x$'in ebeveyni olsun.

1. $p$ kökse hiçbir şey büyümez.
2. $p$ kök değilse $q$, $p$'nin ebeveyni, $T$ de hidranın, kesimden sonra $p$'den yukarıdaki parçası olsun. Hidra $q$'da, $T$'nin hemen yanında, $T$'nin $n$ yeni kopyasını çıkarır. Demek ki $q$'nun, zarar gören dalın yerinde şimdi $n + 1$ eşit dalı vardır.

Sonra $n + 1$ numaralı aşama başlar. Yalnızca kök kalınca *savaş* biter ve o zaman Herkül kazanmıştır. Bir *strateji*, hangi başı keseceğini söyleyen bir kuraldır.
:::

Yeni kopyaların sayısı aşamanın numarasıdır. Demek ki hidra gittikçe daha hızlı büyür. @fig:indp-hydra-step 2 numaralı aşamadaki bir kesimi gösterir.

::: figure fig:indp-hydra-step {fig=f13-indp-hydra-step width=0.95}
2 numaralı aşamada bir kesim. Solda, kesilecek başı işaretlenmiş olarak, kesimden önceki hidra vardır. Bu başın $p$ ebeveyninde bir baş kalır. Sağda kesimden sonraki hidra vardır. $q$ büyük ebeveyninde zarar gören dalın iki kopyası çıkmıştır, demek ki üç eşit dal vardır. Hidranın öbür parçaları değişmez.
:::

::: example ex:indp-small-battles (Küçük hidralar)
Bütün savaşlar 1 numaralı aşamada başlar.

1. *Kökte bir baş.* Herkül onu keser ve 1 adım sonra kazanır. Kökte $k$ baş varsa $k$ adım gerekir, çünkü hiçbir şey büyümez.
2. *Bir boyun üzerinde bir baş.* Kökün bir $p$ çocuğu, $p$'nin de bir $x$ çocuğu vardır. Herkül 1 numaralı aşamada $x$'i keser. Şimdi $p$'nin çocuğu yoktur ve kök, $p$'nin 1 kopyasını alır. Demek ki kökte iki baş vardır ve 2 adım daha gerekir. Bu 3 adım eder.
3. *Bir boyun ve bir baş.* 2. maddedeki hidraya kökte bir baş ekleriz. Herkül önce bu başı keserse boyun 2 numaralı aşamada kesilir ve üç baş verir. Bu $1 + 1 + 3 = 5$ adım eder. Boyunla başlarsa $1 + 3 = 4$ adımı vardır.

Demek ki kesimlerin sırası uzunluğu değiştirir.
:::

@fig:indp-hydra-battle daha uzun bir savaşın başlangıcını gösterir. Hidra üç ayrıtlı bir yoldur ve bir başı vardır. İki adım sonra üç başı, üç adım sonra altı başı vardır.

::: figure fig:indp-hydra-battle {fig=f13-indp-hydra-battle width=0.95}
1 numaralı aşamada, üç ayrıtlı bir yolla başlayan bir savaşın ilk sekiz hidrası. Herkül her zaman sağdaki başı keser. Her hidranın altında aşaması ve ordinali yazar. Savaş 37 adım sürer.
:::

## Bir hidranın ordinali

Bir adımda başların sayısı artabilir, düğümlerin sayısı da. Azalan nedir? Zarar gören dal basitleşir ve buna karşılık hidra daha basit dalın birçok kopyasını alır. Bu, @thm:onot-multiset teoremindeki durumdur: bir şeyin yerine sonlu sayıda daha küçük şey konur. Onu bütün yüksekliklerde aynı anda kullanmak için her düğüme bir ordinal veririz.

Çocuğu olmayan bir düğüm 0 ordinalini alır. Bir düğümün çocuklarının ordinalleri $\alpha_1, \dots, \alpha_k$ ise düğüm
$$ \omega^{\alpha_1} \oplus \omega^{\alpha_2} \oplus \dots \oplus \omega^{\alpha_k} , $$ {#eq:indp-hydra-ordinal}
ordinalini alır; buradaki toplam @def:onot-natural-sum içindeki doğal toplamdır. *Hidranın ordinali* kökünün ordinalidir. Doğal toplam sıraya bağlı değildir, bu yüzden dalların sırasının ordinal üzerinde etkisi yoktur. @prop:onot-trees gereğince ordinal bize hidrayı bu sıra dışında söyler: kodlar köklü ağaçlardır ve $\varepsilon_0$'dan küçük her kod bir hidranın ordinalidir.

Dört örnek verelim. Yalnızca bir kök olan hidranın ordinali 0'dır. Kökte $k$ baş varsa ordinal $k$'dir. @ex:indp-small-battles içindeki boynun ordinali $\omega^1 = \omega$, bir baş daha eklenince $\omega + 1$'dir. Üç ayrıtlı bir yolun ordinali $\omega^\omega$'dır. $k + 2$ ayrıtlı bir yolun ordinali $e_k$'dir, çünkü altta bir ayrıt daha, alta bir $\omega$ koyar.

@fig:indp-hydra-battle içindeki sekiz hidranın ordinalleri şunlardır:
$$ \omega^\omega , \; \omega^2 , \; \omega \cdot 3 , \; \omega \cdot 2 + 4 , \; \omega \cdot 2 + 3 , \; \omega \cdot 2 + 2 , \; \omega \cdot 2 + 1 , \; \omega \cdot 2 . $$
Her adımda düşerler. Nedeni şudur.

::: theorem thm:indp-hydra-ends (Herkül her zaman kazanır) {lean="none: planned in math3-lean on the codes of Chapter 3"}
Her kesim hidranın ordinalini küçültür. Demek ki her savaş, her hidradan ve her ilk aşamadan başlayarak, her stratejiyle biter. Hidra her adımda, aşamanın numarası yerine, yeni kopyaların herhangi bir sonlu sayısını seçebiliyorsa da bu doğru kalır.
:::

::: proof
Hidra bu adımda $r$ kopya çıkarsın; burada $r$ herhangi bir doğal sayıdır. Ordinalleri kesimden köke kadar izleriz.

*Ebeveynde.* $\rho$, kesimden sonra $p$'nin ordinali olsun. Kesimden önce $p$'nin bir çocuğu daha, ordinali 0 olan $x$ başı vardı. Demek ki ordinali $\rho \oplus \omega^0 = \rho \oplus 1$'di. @prop:onot-natural-sum önermesinin 2. maddesi gereğince $\rho < \rho \oplus 1$. $p$ kökse iddia budur.

*Büyük ebeveynde.* $p$'nin ebeveyni $q$ olsun ve $\sigma$, $q$'nun öbür çocuklarına ait kuvvetlerin doğal toplamı olsun. $q$'nun ordinali $\sigma \oplus \omega^{\rho \oplus 1}$'di. Şimdi $\sigma \oplus \omega^\rho \cdot (r + 1)$'dir, çünkü $r + 1$ eşit dal $r + 1$ eşit terim verir. $\rho < \rho \oplus 1$'den $\omega^\rho < \omega^{\rho \oplus 1}$ elde ederiz. @prop:onot-natural-sum önermesinin 4. maddesi gereğince, $\omega^{\rho \oplus 1}$'den küçük sonlu sayıda ordinalin doğal toplamı $\omega^{\rho \oplus 1}$'den küçüktür. Demek ki $\omega^\rho \cdot (r + 1) < \omega^{\rho \oplus 1}$. Önermenin 2. maddesi gereğince $q$'nun ordinali küçülür.

*Daha aşağıda.* Bir $z$ düğümünün, ordinali $\eta$'dan $\eta' < \eta$'ya inmiş bir $y$ çocuğu olsun ve $z$'de başka hiçbir şey değişmesin. $z$'nin ordinali $\sigma \oplus \omega^\eta$'dan $\sigma \oplus \omega^{\eta'}$'ne gitti; burada $\sigma$ öbür çocuklara aittir. O da küçüldü. Bunu $q$'dan köke kadarki düğümler için kullanırız. Demek ki hidranın ordinali küçülür.

Sonsuz bir savaş, ordinallerin sonsuz bir azalan dizisini verirdi ve böyle bir dizi yoktur. Demek ki her savaş biter. Ancak hiç baş kalmayınca bitebilir ve o zaman yalnızca kök vardır.
:::

Teoremin şaşırtıcı bir yanı vardır: Herkül kötü oynayamaz. Bir plana ihtiyacı yoktur ve hiçbir plan hidrayı kurtaramaz. Hidra 1 numaralı aşamada bir milyon kopya çıkarabilir ve yine de kaybeder.

::: pitfall pit:indp-hydra-below (Kopyalar nerede büyür?)
Kopyalar kesilen başın *büyük ebeveyninde*, yaranın bir düzey altında çıkar. Ebeveynde çıkabilselerdi hidra kazanabilirdi. Bir baş kesin ve aynı düğümde iki yeni baş çıkmasına izin verin: o zaman savaş hiç bitmez. İspat, bütün bir dalın yerine daha küçük bir dalın kopyalarının konmasını gerektirir ve iki yeni baş, eskisinden küçük değildir.
:::

## Bir savaş ne kadar uzun olabilir?

Kopya sayıları serbest değil, kuralların sayıları olduğunda uzunluğun bir sınırı vardır. Her adımda, aralarından seçim yapılacak sonlu sayıda baş vardır. Bir $s$ aşamasında bir $h$ hidrasından başlayan bütün savaşların ağacını düşünün. Her düğümünün sonlu sayıda ardılı vardır ve teorem gereğince ağacın sonsuz bir yolu yoktur. König lemması gereğince ağaç sonludur. Demek ki $(h, s)$'den başlayan en uzun bir savaş vardır. Kopya sayısını hidra seçebiliyorsa argüman işlemez ve @ex:indp-small-battles örneğinin 2. maddesindeki hidra için bile bir sınır yoktur.

Küçük hidralar için bir program, 1 numaralı aşamadan başlayan bütün savaşlara bakabilir.

| Hidra | En kısa savaş | En uzun savaş |
| --- | --- | --- |
| $\omega$ | 3 | 3 |
| $\omega + 1$ | 4 | 5 |
| $\omega \cdot 2$ | 7 | 9 |
| $\omega^2$ | 10 | 13 |

Bu dört durumda en uzun savaş bir stratejiden gelir: küçük dallar sağdaysa her zaman sağdaki başı kesmek. Sonraki kısım bu stratejiyi inceler.

::: check chk:indp-hydra

1. Ordinali $\omega^{\omega + 2} + \omega$ olan bir hidra çizin. Kaç başı vardır?
2. 3 numaralı aşamadaki bir kesim, ebeveyninin iki başı daha olan ve büyük ebeveyni kök olan bir başa gelir. Ordinal nasıl değişir?
3. İspat neden ordinallerin olağan toplamını değil, doğal toplamı kullanır?
4. Herkül her adımda birbiri ardına iki baş keser ve iki kesim de aynı aşamadan sayılır. Yine her zaman kazanır mı?
:::
