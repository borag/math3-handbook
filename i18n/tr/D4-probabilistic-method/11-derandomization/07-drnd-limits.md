---
title: "Yöntemin ulaşamadıkları"
source: content/D4-probabilistic-method/11-derandomization/07-drnd-limits.md
source_hash: "464fe055"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Yöntem, hesaplaması kolay olan ve artmayan bir büyüklük gerektirir. Bu cildin bazı ispatları böyle bir büyüklük vermez.

## Yerel lemma

Bölüm 5'in yerel lemması, kötü olayların beklenen sayısı büyük olduğunda bile, bağımlılığı sınırlı kötü olaylardan hiçbirinin gerçekleşmemesinin olanaklı olduğunu gösterir. O zaman bu sayının koşullu beklenen değeri bir işe yaramaz. Bölüm 5'teki Moser ve Tardos algoritması iyi bir noktayı rastgele onarımlarla bulur [@mosertardos2010]. J. Beck, yerel lemmanınkinden çok daha güçlü bir koşul altında, ilk deterministik polinom zamanlı algoritmayı verdi [@beck1991]. K. Chandrasekaran, N. Goyal ve B. Haeupler, Moser ve Tardos algoritmasını deterministik yaptı. Koşullu beklenen değerler yöntemini, yerel lemmanınkinden biraz daha güçlü bir koşul altında, algoritmanın onarımlarının kaydına uyguladılar [@chandrasekarangoyalhaeupler2013].

## Spencer teoremi

Spencer teoremi (@thm:dsc-spencer), $n$ nokta üzerindeki $n$ kümenin, diskrepansı $\sqrt{n}$ mertebesinde olan bir boyamasını verir. @thm:drnd-set-balancing teoreminin algoritması yalnızca $\sqrt{2 n \ln(2n)}$ elde eder. Bölüm 10'un $\sqrt{n}$ mertebesine ulaşan algoritmaları rastgele yürüyüşlerdir (@sec:dsc-algorithms). N. Bansal ve J. Spencer, Bansal'ın rastgele yürüyüş algoritmasını [@bansal2010] deterministik yaptı [@bansalspencer2013]. A. Levy, H. Ramadas ve T. Rothvoss daha sonra başka bir deterministik algoritma buldu. Rastgele yürüyüşün yerine, bir kötümser kestirici gibi davranan ağırlıklarla seçilen adımlar koydular [@levyramadasrothvoss2017].

## Bir kaynak olarak rastgelelik

Polinom zamanlı her rastgele algoritmayı polinom zamanda deterministik yapan genel bir kural bilinmemektedir. Bu soru D14 Hesaplama Karmaşıklığı cildine aittir; D15 Rastgele Algoritmalar ise rastgele algoritmaları kendi başlarına ele alır. $k$'li bağımsızlıktan daha zayıf özellikleri ve çok daha az noktası olan örnek uzaylar o teorinin bir parçasıdır.

Bölüm 12 eşiklere geçer: bir parametre büyürken rastgele bir yapının birdenbire ortaya çıkan bir özelliği.

::: check chk:drnd-limits
1. Yerel lemma gerektiğinde, kötü olayların sayısının koşullu beklenen değeri neden işe yaramaz?
2. Bölüm 10'un, @thm:drnd-set-balancing teoreminin deterministik yapmadığı bir sonucunu söyleyin.
3. Levy, Ramadas ve Rothvoss'un algoritması bu bölümün hangi aracını kullanır?
:::
