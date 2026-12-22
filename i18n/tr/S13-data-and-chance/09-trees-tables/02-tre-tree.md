---
title: Ağaç şemaları
source: content/S13-data-and-chance/09-trees-tables/02-tre-tree.md
source_hash: "59dd51b6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir tablonun iki yanı vardır, bu yüzden iki aşamaya uygundur. Üç aşama için ya da ikinci aşamanın birinciye bağlı olduğu durumlar için ağaç daha iyidir. Mai, iki kırmızı ve bir mavi pul bulunan bir torbadan iki pul çekiyor. İlk pulu geri koyup koymaması fark eder mi?

## Dallar ve yollar

::: definition def:tre-tree (Ağaç şeması) {lean="none: the school name for the drawing of a staged experiment as a rooted tree whose root-to-leaf paths are the outcomes"}
Aşamalı bir deneyin **ağaç şeması** tek bir noktadan başlar. Bu noktadan, birinci aşamanın her sonucuna bir dal gider. Bu dalların her birinin ucundan, ardından gelebilecek ikinci aşamanın her sonucuna bir dal gider ve bu böyle sürer. Başlangıçtan son dalın ucuna kadar giden bir yol, deneyin bir çıktısıdır.
:::

@fig:tre-opening içindeki bir madenî para ile bir çarkın ağacında 2 birinci dal vardır ve her birinin ardından 3 dal gelir, yani 6 yol vardır. Cildin giriş kısmındaki iki madenî paranın ağacında 4 yol vardır. İkinci aşama birincinin sonucuna bağlı olduğunda, her birinci sonucun ardından gelen dallar farklı olabilir.

::: definition def:tre-replacement (Geri koyarak ve geri koymadan) {lean="none: the school names for drawing twice from a finite set with or without returning the first item"}
Bir torbadan art arda iki nesne çekiyoruz. İkincisini çekmeden önce birinci nesneyi torbaya geri koyuyorsak **geri koyarak**, birinci nesneyi dışarıda tutuyorsak **geri koymadan** çekmiş oluruz.
:::

@fig:tre-bag, Mai'nin torbası için iki ağacı gösteriyor. Pullar $\text{R}_1$, $\text{R}_2$ ve B'dir.

::: figure fig:tre-bag {fig=s13-tre-bag width=0.95}
$\text{R}_1$, $\text{R}_2$ ve B bulunan bir torbadan iki pul. (a) Geri koyarak: her birinci dalın üç ikinci dalı vardır, 9 yol. (b) Geri koymadan: her birinci dalın iki ikinci dalı vardır, 6 yol. Noktalar iki kırmızı pullu yolları gösterir.
:::

::: example ex:tre-bag (İki kırmızı pul)
Geri koyarak çekince 9 yolun hepsi eş olasılıklıdır ve bunların 4 tanesinde iki kırmızı pul vardır, bu yüzden $P(\text{iki kırmızı}) = \tfrac{4}{9}$. Geri koymadan çekince 6 yolun hepsi eş olasılıklıdır ve bunların 2 tanesinde iki kırmızı pul vardır, bu yüzden $P(\text{iki kırmızı}) = \tfrac{2}{6} = \tfrac{1}{3}$. İlk kırmızı pulu dışarıda tutmak ikinci bir kırmızının olasılığını azaltır.
:::

Geri koymadan yapılan çekimleri bir tablo da gösterebilir, ama dokuz hücresinden üçünün, örneğin $\text{R}_1 \text{R}_1$ hücresinin, üstü çizilmelidir. Ağaç bu dalları baştan dışarıda bırakır.

::: example ex:tre-green (Yeşil pul çekilir mi?)
Bir torbada bir kırmızı, bir mavi ve bir yeşil pul var. Leo geri koymadan iki pul çekiyor. Bunlardan birinin yeşil olma olasılığını bulun.

Adım 1. Ağacı çizin. Birinci aşamanın dalları R, B ve G'dir. Her birinin ardından, kalan iki pula giden iki dal gelir.

Adım 2. 6 yolu sıralayın: RB, RG, BR, BG, GR ve GB. Hepsi eş olasılıklıdır.

Adım 3. Yeşil pul RG, BG, GR ve GB yollarında, yani 4 yolda vardır.

Adım 4. Olasılık $\tfrac{4}{6} = \tfrac{2}{3}$ olur. Kontrol edin: çekilmeyen tek pul torbada kalandır ve o pulun yeşil olma olasılığı $\tfrac{1}{3}$'dir.
:::

::: example ex:tre-not-tree (Örnek olmayan bir durum: aşama olmayan dallar)
İki madenî para için Leo, üç dallı tek bir nokta çiziyor: “0 tura”, “1 tura” ve “2 tura”. Bu, iki aşamanın ağaç şeması değildir, çünkü dalları önce birinci, sonra ikinci madenî paranın sonuçları değildir. Üç ucu da eş olasılıklı değildir. İki aşamanın ağacında 4 yol vardır ve bunların 2 tanesi 1 tura verir.
:::

::: pitfall pit:tre-gone (Pul artık torbada değil)
Leo geri koymadan çekerken her birinci dalın ardından aynı üç dalı, R, B ve G dallarını çiziyor. O zaman ağacında 9 yol olur ve GG yoluna izin verir: tek yeşil pullu bir torbadan iki yeşil pul. Bir pul dışarı çıkarıldıktan sonra ikinci aşamanın dalları yalnızca kalan pullara gider.
:::

::: check chk:tre-tree
1. İki çocuklu bir aile için, kız K ya da erkek E olmak üzere bir ağaç çizin. Bir kız ve bir erkek çocuk olma olasılığını bulun.
2. Bir torbada A, B, C ve D harfleri var. Geri koymadan iki harf çekiliyor. Ağacın kaç yolu vardır?
3. 2\. soruda, A'nın çekilme olasılığını bulun.
4. Bir torbada 1 kırmızı ve 3 beyaz pul var. İki beyaz pul çekme olasılığını geri koyarak ve geri koymadan bulun.
:::
