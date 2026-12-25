---
title: Bütün düzenli kardinaller aynı anda
source: content/F9-forcing/08-easton/07-east-class.md
source_hash: "3d5dd64c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:east-easton teoreminde $E$'nin tanım kümesi $M$'nin bir kümesidir. $M$'nin bütün düzenli $\kappa$ kardinalleri için de $2^\kappa = \kappa^{++}$ olabilir mi? O zaman plan $M$ için bir öz sınıftır, Easton çarpımı da öyledir. Koşullardan oluşan bir sınıfla zorlamaya **sınıf zorlaması** (class forcing) denir. Bu kısım fikri açıklar. Buradaki teoremin ispatı bir taslaktır ve sonraki bölümler onu kullanmaz.

## Ne ters gidebilir

$M$, ZFC'nin sayılabilir geçişken bir modeli olsun. $\mathbb{P} \subseteq M$, üzerinde bir sıralama olan bir sınıf olsun; öyle ki her ikisi de $M$'de parametrelerle tanımlanabilir olsun. Jenerik filtrenin tanımı önceki gibidir, ama şimdi $G$, $\mathbb{P}$'nin $M$'de parametrelerle tanımlanabilir olan her yoğun alt sınıfıyla kesişmelidir. Bunlardan sayılabilir sayıda vardır, dolayısıyla jenerik filtreler vardır. Adlar yine $M$'nin elemanlarıdır ve $M[G]$, adların bütün değerlerinin kümesidir. Bölüm 5'in ne kadarı hâlâ doğrudur?

::: example ex:east-class-collapse (Aksiyomları bozan bir sınıf)
$\mathbb{P} = \operatorname{Fn}(\omega, \mathrm{Ord}^M)$, yani $\omega$'dan $M$'nin ordinallerine giden bütün sonlu kısmi fonksiyonların sınıfı olsun. $g = \bigcup G$ olsun. $M$'nin her $\alpha$ ordinali için, görüntü kümesinde $\alpha$ bulunan koşullar yoğundur. Dolayısıyla $g$, $\omega$'dan $\mathrm{Ord}^M$ üzerine örten bir fonksiyondur.

*Her ordinal sayılabilirdir.* $\alpha \in M$ sonsuz bir ordinal olsun ve şöyle tanımlayalım:
$$ e_\alpha = \{(n, g(n)) : n \in \omega, \ g(n) < \alpha\} . $$
Bu kümenin $M$'de bir adı vardır, çünkü bunun için yalnızca $\beta < \alpha$ olan $\{(n, \beta)\}$ koşulları gerekir. Dolayısıyla $e_\alpha \in M[G]$ olur. Bu, $\omega$'nın bir alt kümesinden $\alpha$ üzerine örten bir fonksiyondur. Dolayısıyla $M[G]$, “her ordinal sayılabilirdir” cümlesini sağlar. ZFC, sayılamaz bir ordinalin var olduğunu ispatlar. O hâlde $M[G]$, ZFC'nin bir modeli değildir.

*$g$ için yerine koyma.* $g$ sınıfı $\omega$ üzerinde bir fonksiyondur ve görüntü kümesi $M[G]$'nin ordinalleri içinde sınırlı değildir. Dolayısıyla yerine koyma, $G$'yi yüklem olarak kullanabilen formüller için yanlıştır.
:::

$M$'deki bir koşullar kümesi, @thm:fnam-zfc gereğince bunu hiçbir zaman yapamaz. Orada kullanılan ve burada eksik olan nedir? Kuvvet kümesi aksiyomunun ispatında, bir kümenin alt kümeleri için bütün güzel adlar toplanır. $\mathbb{P}$ bir öz sınıfsa güzel adlar da bir öz sınıf oluşturabilir. Yerine koymanın ispatında her koşul için bir ad toplanır ve yine bunlardan gereğinden fazla olabilir.

Daha temel bir güçlük vardır. Zorlamanın özyinelemeyle tanımı bütün koşulları dolaşır. Koşullardan oluşan bir öz sınıf için, $\sigma = \tau$ ile ilgili olarak adlar üzerindeki özyineleme, sınıflar üzerinde bir özyinelemedir ve ZFC bu tür özyinelemelerin hepsi için bir çözüm vermez. Gerçekten de zorlama bağıntısı tanımlanabilir olmayan ve zorlama teoreminin geçerli olmadığı sınıf kısmi sıralı kümeleri vardır [@holyetal2016]. Dolayısıyla her sınıf kısmi sıralı kümesi için Bölüm 5'teki olguları yeniden ispatlamak ya da bunların geçerli olmasının bir nedenini bulmak gerekir.

## Easton çarpımı neden iyidir

$M$'de GCH doğru olsun. $E$, $M$'nin sonsuz düzenli kardinallerinin bir sınıfından $M$'nin kardinallerine giden ve $M$'de parametrelerle tanımlanabilir olan bir sınıf fonksiyonu olsun. $E$ azalmasın ve $M$'de $\operatorname{cf}(E(\kappa)) > \kappa$ olsun. $\mathbb{P}_E$'yi @def:east-product tanımındaki gibi tanımlarız; burada her koşul $M$'nin bir elemanıdır. Dolayısıyla bir koşulun desteği bir kümedir.

$M$'nin her düzenli $\lambda$ kardinali için kesme, $\mathbb{P}_E^{\le \lambda} \times \mathbb{P}_E^{> \lambda}$ çarpımını verir. Alt parça $M$'de bir *kümedir*. Üst parça bir öz sınıftır, ama $\lambda^+$-kapalıdır. @lem:east-split için verilen ispat değişmez. Dolayısıyla $\lambda$'nın alt kümeleriyle ilgili her soru, bir kümeyle zorlama hakkında bir soruya dönüşür.

::: theorem thm:east-class (Sınıflar için Easton teoremi)
$M$, $E$ ve $\mathbb{P}_E$ yukarıdaki gibi olsun ve $G$, $M$ üzerinde $\mathbb{P}_E$ için jenerik olsun. O zaman $M[G]$, $M$ ile aynı kardinallere ve kofinalitelere sahip bir ZFC modelidir ve $E$'nin tanım kümesindeki her $\kappa$ için $M[G]$'de $2^\kappa = E(\kappa)$ doğrudur.
:::

::: proof
*Bu bir taslaktır. Teorem [@easton1970] kaynağındadır ve [@jech2003, Teorem 15.18] bir ispat içerir.*

*Adım 1, küçük adlar.* Bir ad bir kümedir, dolayısıyla içinde geçen koşulların destekleri düzenli bir $\lambda$'nın altındadır. Dolayısıyla bu, $\mathbb{P}_E^{\le \lambda}$ küme kısmi sıralı kümesi için bir addır. $G^{\le \lambda}$ filtresi $M$ üzerinde bu kısmi sıralı küme için jeneriktir ve $M[G]$, artan $M[G^{\le \lambda}]$ modellerinin birleşimidir. Bunların her biri @thm:fnam-zfc gereğince ZFC'nin bir modelidir.

*Adım 2, zorlama tanımlanabilirdir.* $\sigma$ ve $\tau$, $\mathbb{P}_E^{\le \lambda}$ için adlar olsun. $p$'nin $\sigma = \tau$ ya da $\sigma \in \tau$ önermesini zorlayıp zorlamadığı, yalnızca $p$'nin $\lambda$'daki alt parçasına bağlıdır. Dolayısıyla atomik formüller için bağıntı, küme durumu gereğince tanımlanabilirdir. Diğer formüller için, formül üzerindeki alışılmış özyineleme tanımı ve zorlama teoremini verir.

*Adım 3, Easton lemması.* @lem:east-easton için verilen ispat, her adımda üst parçanın koşullarını seçer. En küçük ranklı koşullar arasından seçersek bu bir sınıf için de mümkündür. Dolayısıyla $M[G]$'de $\lambda$'dan ordinallere giden her fonksiyon $M[G^{\le \lambda}]$ içindedir.

*Adım 4, aksiyomlar.* Kapsam, temellendirme, çift, birleşim, sonsuzluk ve seçim aksiyomları sağlanır, çünkü $M[G]$, ZFC'nin geçişken modellerinin artan bir birleşimidir. $\lambda$'nın kuvvet kümesi için adım 3'ü kullanırız: $\lambda$'nın bütün alt kümeleri $M[G^{\le \lambda}]$ içindedir. $M[G]$'nin her kümesinden bir kardinale birebir örten bir fonksiyon vardır, dolayısıyla bütün kuvvet kümeleri vardır. Yerine koyma için $F$, $M[G]$'de tanımlanabilir olan ve tanım kümesi $\lambda$ olan bir sınıf fonksiyonu olsun. Easton lemmasının ispatındaki gibi, $G$'nin üst parçasında öyle bir koşul vardır ki ondan sonra alt parça her $F(\xi)$ değeri için bir ada karar verir. Dolayısıyla bütün bu adlar $M$'nin aynı kümesindedir. Bu, $F$'nin görüntü kümesini sınırlar; yerine koyma ve ayırma bundan çıkar.

*Adım 5, kardinaller ve kuvvetler.* @thm:east-easton için verilen ispat yalnızca alt parçaları ve adım 3'ü kullanır. Dolayısıyla değişmez.
:::

Bir formülün $\mathbf{L}$'de tanımladığı bir $E$ sınıfı için, @cor:east-consistency sonucundaki gibi yine bir tutarlılık biçimi vardır. Bu, @rem:cof-easton açıklamasındaki önermedir. Örneğin ZFC tutarlıysa, bütün düzenli $\kappa$ kardinalleri için $2^\kappa = \kappa^{++}$ olması tutarlıdır. Böyle bir modelde tekil kardinallerde ne olur? Küme durumu cevabı şimdiden gösterir.

::: check chk:east-class
1. @ex:east-class-collapse örneğinde $g$ neden $M[G]$'nin bir elemanı değildir?
2. Taslağın hangi adımı $\operatorname{Fn}(\omega, \mathrm{Ord}^M)$ için geçerli olmaz?
3. Bütün düzenli $\kappa$ için $E(\kappa) = \kappa^{++}$ olsun. $\mathbb{P}_E$'nin bir koşulunun desteği neden bir küme olmalıdır?
:::
