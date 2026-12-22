---
title: Vektör uzayları ve alt uzaylar
source: content/A1-linear-algebra/04-spaces/index.md
source_hash: "511e2506"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Düzlemdeki oklar başı kuyruğa getirilerek toplanır. İki fonksiyon nokta nokta toplanır: $f + g$ fonksiyonunun $x$ noktasındaki değeri $f(x) + g(x)$'tir. İki sonsuz dizi terim terim toplanır. Bunlar üç farklı türde nesnedir, ama @fig:spaces-opening toplamanın her resimde aynı göründüğünü ve bir sayıyla çarpmanın da öyle olduğunu gösteriyor. Bölüm 1'de $\mathbb{R}^n$ içindeki vektörler için sekiz kural ispatladık. Fonksiyonlar ve diziler aynı sekiz kurala, aynı ispatlarla uyar.

::: figure fig:spaces-opening {fig=a1-spaces-opening width=0.95}
Üç tür vektör. (a) İki ok $\mathbf{u}$ ve $\mathbf{v}$ ile toplamları. (b) $f(x) = x$ ve $g(x) = 1 - x^2$ fonksiyonları ile her $x$ noktasında toplanan $f + g$ toplamları. (c) $k = 0, \dots, 5$ için $a_k = k/2$ ve $b_k = (-1)^k$ dizileri ile terim terim toplanan toplamları.
:::

Bu bölüm sekiz kuralı bir tanım olarak alır. Vektör uzayı, bu kurallara uyan bir toplama ve sayılarla bir çarpma tanımlanmış herhangi bir kümedir. Kurallardan ispatladığımız her şey o zaman oklar, sayı listeleri, matrisler, polinomlar, fonksiyonlar ve diziler için aynı anda geçerli olur. Alt uzay, bir vektör uzayının kendi başına da vektör uzayı olan bir parçasıdır. Bir matrisin iki alt uzayı, yani sütun uzayı ve sıfır uzayı, Bölüm 2'deki soruları adlandırır. $A\mathbf{x} = \mathbf{b}$ sisteminin, $\mathbf{b}$ sütun uzayındaysa bir çözümü vardır ve sıfır uzayı kaç çözüm olduğunu tarif eder. Son kısım sayıların başka sayı sistemlerinden gelmesine izin verir ve 0 ile 1 sayılarıyla hataları düzelten bir kod kurar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir vektör uzayının sekiz kuralını söylemek ve bunlardan $0\mathbf{v} = \mathbf{0}$ ile $(-1)\mathbf{v} = -\mathbf{v}$ eşitliklerini ispatlamak;
- listelerden, matrislerden, polinomlardan, fonksiyonlardan ve dizilerden oluşan vektör uzayı örnekleri vermek;
- bir alt kümenin alt uzay olup olmadığına alt uzay testiyle karar vermek ya da olmadığını bir örnekle göstermek;
- bir vektör listesinin germesini, bu vektörleri içeren en küçük alt uzay olarak tarif etmek;
- bir matrisin sıfır uzayını ve sütun uzayını bulmak ve bir vektörün sütun uzayında olup olmadığını test etmek;
- iki alt uzayın toplamını ve kesişimini oluşturmak ve bir toplamın direkt olup olmadığına karar vermek;
- iki elemanlı cisimde hesap yapmak ve Hamming kodunun kelimelerini kodlamak, kontrol etmek ve düzeltmek.

## Ön koşullar

Bölüm 1'deki [[vector|vektörleri]], [[linear-combination|doğrusal bileşimleri]] ve [[span|germeleri]] ile vektör aritmetiğinin sekiz kuralını (@prop:vector-arithmetic) bilmeniz gerekir. Bölüm 2'den [[homogeneous-system|homojen sistemleri]], [[reduced-echelon-form|indirgenmiş basamak biçimini]] ve [[special-solution|temel çözümleri]], Bölüm 3'ten [[matrix|matrisleri]] ve bunların [[transpose|devriklerini]] bilmeniz gerekir. Bu bölüm, bu cilde eşlik eden ispat cildinden [[set>|kümeleri]], [[function>|fonksiyonları]] ve bir nesnenin tek olduğunu gösteren ispatları kullanır.
