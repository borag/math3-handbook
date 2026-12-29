---
title: Peano aritmetiğinin ispatlayamadığı doğru ifadeler
source: content/F13-proof-theory/06-indp-unprovable/index.md
source_hash: "ad2cb713"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

4 sayısını alın ve $2^2$ olarak yazın. Her 2'nin yerine 3 koyun ve 1 çıkarın. Bu, $3^3 - 1 = 26$ verir. 26'yı 3'ün kuvvetleriyle yazın, her 3'ün yerine 4 koyun ve 1 çıkarın. Bu, 41 verir. Sonra 60, 83, 109, 139 gelir ve sayılar, hiçbir bilgisayarın izleyemeyeceği kadar uzun süre yükselmeyi sürdürür. Bu dizi hiç 0'a ulaşır mı? Ulaşır ve her başka başlangıçtan çıkan dizi de ulaşır. İspat ordinalleri kullanır ve yarım sayfa uzunluğundadır.

1982'de Kirby ve Paris, Peano aritmetiğinin bu olguyu ispatlayamadığını gösterdi. İfade ispatlardan, programlardan ya da teorilerden hiç söz etmez. Sayılardan ve onların kuvvetlerinden söz eder ve bir okul sınıfı onunla oynayabilir. Bölüm 4 bize $\mathsf{PA}$ içinde ispatı olmayan doğru bir cümle vermişti: $\mathsf{PA}$'nın tutarlı olduğunu söyleyen cümle. Bu bölümde cümleler matematiğin başka yerlerinden gelir: sayılardan, ağaçlardan ve boyamalardan. @fig:indp-opening bunların ilkini iş başında gösterir.

::: figure fig:indp-opening {fig=f13-indp-opening width=0.95}
4'ten başlayan Goodstein dizisinin ilk dokuz terimi. Solda, terimden terime yükselen sayılar vardır. Sağda, her biri kendi basamağında duran, aynı terimlerin ordinalleri vardır ve bunlar terimden terime düşer.
:::

Bu bölümdeki bütün ispatlanamazlık sonuçlarının nedeni aynıdır. Her ifade, her başlangıç için bir sayı olduğunu söyler; bu sayı bir sürecin uzunluğu ya da bir aralığın sonu olabilir. Bu sayı, başlangıcın bir fonksiyonu olarak, $\mathsf{PA}$'nın tam olduğunu ispatladığı her fonksiyondan daha hızlı büyür. Böyle fonksiyonların var olduğu Bölüm 5'in sonucudur. Burada onları zararsız görünen ifadelerin içinde buluruz. @sec:indp-cichon bir Goodstein dizisinin uzunluğunu kesin olarak hesaplar, @sec:indp-goodstein da sonucu çıkarır. @sec:indp-hydra ve @sec:indp-hydra-unprovable aynısını Herkül ile bir ağaç arasındaki savaş için yapar. @sec:indp-ramsey ve @sec:indp-paris-harrington, bulunan ilk örneği, Paris ve Harrington'ın boyamalar hakkındaki bir ifadesini ele alır. @sec:indp-outlook kısmında yöntemin nereye kadar gittiğini sorarız.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir Goodstein dizisinin terimlerini ordinalleriyle birlikte hesaplamak ve dizinin hangi tabanda bittiğini söylemek;
- bu tabanın Hardy hiyerarşisinin bir değeri olduğunu ispatlamak ve $\mathsf{PA}$'nın bütün Goodstein dizilerinin bittiğini ispatlamadığı sonucuna varmak;
- “her başlangıç için bir ispat vardır” ile “bütün başlangıçlar için ortak bir ispat vardır” cümlelerini birbirinden ayırmak;
- her hidraya bir ordinal vermek ve Herkül'ün her stratejiyle kazandığını göstermek;
- bir savaşın uzunluğunu, $\mathsf{PA}$ için çok hızlı olan bir fonksiyonla karşılaştırmak;
- sonsuz Ramsey teoremini ve ondan Paris-Harrington ilkesini ispatlamak;
- bir Goodstein dizisinin terimlerini, görece büyük hiçbir küme tek renkli olmayacak biçimde boyamak ve $\mathsf{PA}$'nın bu yüzden ilkeyi neden ispatlayamadığını açıklamak.

## Ön koşullar

F3'ten kalıtsal tabanları (@eq:oar-bump, @lem:oar-hereditary) ve Goodstein dizilerini (@def:oar-goodstein, @thm:oar-goodstein) bilmeniz gerekir. Bölüm 3'ten kodları (@def:onot-code), doğal toplamı (@def:onot-natural-sum), normu (@def:onot-norm), temel dizileri (@def:onot-fundamental-sequence) ve formüller için sonlu ötesi tümevarımı (@def:onot-ti-schema) bilmeniz gerekir. Bölüm 4'ten @thm:gent-lower teoremine ihtiyacınız vardır. Bölüm 5'ten iki hiyerarşiye (@def:ptot-fast-growing, @def:ptot-hardy, @thm:ptot-hardy), @lem:ptot-search lemmasının arama programlarına ve @cor:ptot-epsilon sonucuna ihtiyacınız vardır.

İspatlanamayan bir ifadenin eksiksiz bir örneğini istiyorsanız Kısım 6.1-6.3'ü okuyun. Bundan sonra hidra hakkındaki kısımlar ile boyamalar hakkındaki kısımlar istediğiniz sırayla okunabilir.
