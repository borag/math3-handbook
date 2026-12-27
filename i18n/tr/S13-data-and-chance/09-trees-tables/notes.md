---
title: Notlar
source: content/S13-data-and-chance/09-trees-tables/notes.md
source_hash: "f73dee6e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

On yedinci yüzyılın başlarında Galileo Galilei, üç zar atan oyuncuların bir sorusu üzerine kısa bir metin yazdı [@galilei1898]. 9 toplamı, 1 ile 6 arasındaki üç sayının toplamı olarak altı biçimde yazılabilir, örneğin $1 + 2 + 6$ ve $3 + 3 + 3$. 10 toplamı da altı biçimde yazılabilir. Yine de oyuncular 10'un 9'dan biraz daha sık geldiğini fark etmişti. Galileo, zarları birbirinden ayırarak üç zarın atışlarını saydı ve bunların sayısını “6 çarpı 36, yani 216” olarak buldu [@galilei1898]. Bu atışlardan 27'si 10 toplamını, yalnızca 25'i 9 toplamını verir. Altı biçim eş olasılıklı değildir: $3 + 3 + 3$ tek bir atıştan gelir, ama $1 + 2 + 6$ altı atıştan gelir.

Birkaç on yıl sonra, 1654'te Pascal ve Fermat, çift altı beklemek için iki zarı kaç kez atmak gerektiğini tartıştı [@oconnor1996p]. İki zarın bir atışında 36 çıktı vardır ve çift altı bunlardan biridir. Bu yüzden çarpma kuralı problemin tam merkezindedir.

::: note {for=history}
Biliyor musunuz? Galileo'nun metni, yaşadığı sürece basılmadı. Alıntıladığımız çeviri, toplu eserlerinin 1898'de Floransa'da çıkan baskısından gelir [@galilei1898].
:::

## Buradan nereye

Bölüm 10, bir oyunun adil olup olmadığına karar vermek için tablolar ve ağaç şemaları kullanır. @ex:tre-no-multiply içinde geri koymadan çekince olasılık $\tfrac{1}{3}$ çıkmıştı. Bu, $\tfrac{2}{3}$ ile $\tfrac{1}{2}$'in çarpımıdır. Buradaki $\tfrac{1}{2}$, ilk kırmızı pul çekildikten sonra ikinci pulun kırmızı olma olasılığıdır. Sonraki bir cilt buna koşullu olasılık der ve aşamalar birbirine bağlı olsa bile bir ağaç şemasındaki herhangi bir yol boyunca olasılıkların çarpıldığını gösterir. Sayma üzerine sonraki bir cilt, çarpma kuralını sıralamaları, kodları ve çeşitli seçimleri saymak için kullanır.

## Başka kitaplar

Grinstead ve Snell [@grinstead1997], aşamalar için ağaç şemaları çizer ve Galileo'nun zarlarını tartışır. Rusczyk, Patrick ve Boppana [@rusczyk2011], çarpma kuralıyla çözülen birçok sayma problemi verir. Kodaira [@kodaira1992c], sınıfta iki zarın tablolarını ve madenî paraların ağaç şemalarını kullanır.
