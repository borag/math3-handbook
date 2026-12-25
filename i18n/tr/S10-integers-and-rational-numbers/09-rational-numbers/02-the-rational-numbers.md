---
title: Rasyonel sayılar
source: content/S10-integers-and-rational-numbers/09-rational-numbers/02-the-rational-numbers.md
source_hash: "8c0311c1"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: ""
---

Dört görevliye yeniden bakın. Eren ve Chen seviyeyi iki tam sayının bölümü olarak yazar ve @prop:rq-three-ways gereğince Ayşe'nin yazımı onlarınkine eşittir. Dina $-0.75$ yazar, ama $-0.75 = -\tfrac{75}{100} = -\tfrac{3}{4}$ olduğu için onun sayısı da iki tam sayının bölümüdür. $-5$ tam sayısı da bir bölümdür: $-5 = \tfrac{-5}{1}$. Farklı türlerden pek çok sayının ortak bir yanı vardır. Bunlar iki tam sayının bölümüdür. Bu ortak yan, geniş bir sayı ailesine adını verir.

::: definition def:rq-rational (Rasyonel sayı) {lean="none: the school definition as a quotient of integers; Mathlib has the type Rat of fractions in lowest terms, and Rat.num_div_den shows that each one is such a quotient"}
$b$ 0 olmamak üzere, $a$ ve $b$ tam sayılarının $\tfrac{a}{b}$ biçimindeki bölümü olan sayıya **rasyonel sayı** denir. Bütün rasyonel sayıların kümesini $\mathbb{Q}$ ile gösteririz.
:::

“Rasyonel” sözcüğü, “oran” anlamındaki “ratio” sözcüğünden gelir: bir rasyonel sayı iki tam sayının oranıdır. $\mathbb{Q}$ harfi de “bölüm” anlamındaki “quotient” sözcüğünden gelir. @prop:rq-three-ways gereğince paydayı her zaman pozitif yapabiliriz. Böylece her rasyonel sayı bir kesir ya da bir kesrin ters işaretli sayısıdır ve onu en sade hâline getirebiliriz.

::: example ex:rq-rational (Rasyonel sayılar)
1. Her tam sayı rasyoneldir: $4 = \tfrac{4}{1}$, $0 = \tfrac{0}{1}$ ve $-12 = \tfrac{-12}{1}$.
2. Her kesir ve her negatif kesir rasyoneldir: $\tfrac{2}{3}$, $-\tfrac{7}{3}$.
3. $-2.5$ sayısı rasyoneldir: $-2.5 = -\tfrac{25}{10} = -\tfrac{5}{2}$.
4. $-1\tfrac{1}{4}$ tam sayılı kesri rasyoneldir: $-1\tfrac{1}{4} = -\tfrac{5}{4}$.
5. Bir rasyonel sayının birçok yazımı vardır: $-\tfrac{1}{2} = \tfrac{-2}{4} = \tfrac{3}{-6} = -0.5$.
:::

@fig:rq-sets bildiğimiz sayı ailelerini gösteriyor. Doğal sayılar tam sayıların içinde, tam sayılar da rasyonel sayıların içindedir.

::: figure fig:rq-sets {fig=s10-rq-sets width=0.75}
Her doğal sayı bir tam sayı, her tam sayı da bir rasyonel sayıdır. Rasyonel sayılar ayrıca 0'ın iki yanında, tam sayıların arasında kalan, kesirle ya da ondalık gösterimle yazılan sayıları da içerir.
:::

## Sonlu ondalık gösterimler

::: proposition prop:rq-decimal-ends (Ondalık gösterimi sonlu olan her sayı rasyoneldir)
Pozitif ya da negatif olsun, ondalık gösterimi sonlu olan her sayı bir rasyonel sayıdır.
:::

::: proof
Ondalık gösteriminde noktadan sonra $k$ basamak olan bir sayı alın. Bu sayıyı bu basamakların her biri için 10 ile, toplam $k$ kez çarpın. Bu işlem noktayı $k$ basamak sağa taşır, böylece sonuç bir $n$ tam sayısı olur. Demek ki alınan sayı, $n$'nin $k$ tane 10'un çarpımına bölümüdür; bu çarpım 10, 100, 1000 gibi bir sayıdır. Bu, iki tam sayının bölümüdür. Örneğin, $-0.125 = \tfrac{-125}{1000} = -\tfrac{1}{8}$.
:::

## Devirli ondalık gösterimler

Şimdi ters yöne, kesirden ondalık gösterime gidin. 1'i 3'e yazılı bölmeyle bölün: basamaklar $0.333\ldots$ olur ve 3 tekrar tekrar gelir. Noktalar, basamakların sonsuza kadar sürdüğünü söyler. Aynı şekilde, 18 bloğunun tekrar ettiği $-\tfrac{2}{11} = -0.181818\ldots$ eşitliğini elde ederiz.

::: proposition prop:rq-repeat (Bir kesrin ondalık gösterimi sonludur ya da devirlidir)
$b$ 0 olmamak üzere $a$ ve $b$ doğal sayıları için, $a$'nın $b$'ye yazılı bölmeyle bölünmesi sona erer ya da basamakları en çok $b - 1$ basamaklı bir döngü hâlinde tekrar eder.
:::

::: proof
Yazılı bölmenin her adımında $b$'ye böler ve bir kalan elde edersiniz. Kalan her zaman $0, 1, \ldots, b - 1$ sayılarından biridir. Kalan 0 ise bölme işlemi sona erer. Değilse her kalan, $b - 1$ tane sayı olan $1, \ldots, b - 1$ sayılarından biridir. Böylece en çok $b - 1$ adım sonra bir kalan ikinci kez ortaya çıkar. Buradan sonra bölme işlemi önceki adımların aynısını yapar, çünkü her adım yalnızca kalana bağlıdır. Bu yüzden basamaklar tekrar eder.
:::

Ondalık gösterimi devirli olan sayılar da rasyoneldir, ama bunun ispatı sonraki kitapların konularını gerektirir. Kısacası, bir sayının rasyonel olması için ondalık gösteriminin sonlu ya da devirli olması gerekli ve yeterlidir.

::: example ex:rq-rational-non (Rasyonel sayı olmayan bir örnek)
1'lerin arasında önce bir 0, sonra iki 0, sonra üç 0 bulunan ve böyle devam eden $0.101001000100001\ldots$ ondalık gösterimine bakın. 0 blokları büyür, bu yüzden ondalık gösterim ne sona erer ne de tekrar eder. @prop:rq-repeat gereğince bu, bir rasyonel sayının ondalık gösterimi değildir. Ayrıca $\tfrac{3}{0}$ bir rasyonel sayı değildir: Bölüm 6'da gösterildiği gibi, o bir sayı bile değildir.
:::

## Sonlu ondalık gösterimler için bir yöntem

::: example ex:rq-method-decimal (Ondalık gösterimden kesre)
Gölün cuma günkü seviyesi $-1.35$ metredir. Bu sayıyı en sade hâlinde bir kesir olarak yazın.

Adım 1. Noktadan sonraki basamakları sayın. 2 basamak var, bu yüzden 100 ile çarpın: $-1.35 = \tfrac{-135}{100}$.

Adım 2. 135 ve 100'ün en büyük ortak bölenini bulun. $135 = 3^3 \times 5$ ve $100 = 2^2 \times 5^2$, bu yüzden $\operatorname{EBOB}(135, 100) = 5$.

Adım 3. Payı ve paydayı 5'e bölün: $\tfrac{-135}{100} = \tfrac{-27}{20}$.

Adım 4. Böylece $-1.35 = -\tfrac{27}{20} = -1\tfrac{7}{20}$. Kontrol: $-27 \div 20 = -1.35$.
:::

::: pitfall pit:rq-dots (Noktalar önemlidir)
$0.333$ ondalık gösterimi üç basamaktan sonra sona erer. Bu sayı $\tfrac{333}{1000}$'tür; $\tfrac{1}{3}$ değerine yakındır ama ona eşit değildir. Yalnızca 3'lerin sonsuza kadar sürdüğü $0.333\ldots$ sayısı $\tfrac{1}{3}$ değerine eşittir. Bir hesap makinesi, az sayıda basamağa yeri olduğu için $\tfrac{1}{3}$ değerini $0.3333333$ olarak gösterir. Ekran, cevabın kendisini değil, cevaba yakın bir sayıyı gösterir.
:::

::: check chk:rq-the-rational-numbers
1. $-7$, $0.6$ ve $-2\tfrac{2}{3}$ sayılarını iki tam sayının bölümü olarak yazın.
2. $-0.45$ sayısını en sade hâlinde bir kesir olarak yazın.
3. $-\tfrac{5}{6}$ kesrinin ondalık gösterimini bulun. Sonlu mu, devirli mi?
4. Doğru mu yanlış mı: her tam sayı bir rasyonel sayıdır ve her rasyonel sayı bir tam sayıdır.
:::
