---
title: Dinamik programlama
source: content/D12-algorithms/08-dynamic-programming/index.md
source_hash: "883fc7e3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Fibonacci sayıları $F_n = F_{n-1} + F_{n-2}$ kuralını sağlar. $F_6$'yı bu kurala göre, her terim için bir çağrıyla hesaplayan bir program 25 çağrı yapar. @fig:dyp-opening bu çağrıları bir ağaç olarak gösteriyor. Ağaçta yalnızca yedi farklı soru geçer: $F_0, \dots, F_6$. Program $F_2$'yi beş kez, $F_1$'i sekiz kez yanıtlar. $F_{50}$ için $4 \cdot 10^{10}$'dan fazla çağrı yapar, oysa yalnızca 51 soru vardır. $F_0$'dan başlayarak doldurulan 51 yanıtlık bir tablo 49 toplama ister.

::: figure fig:dyp-opening {fig=d12-dyp-opening width=0.95}
Solda: $F_6$ için özyinelemenin 25 çağrısı, her biri argümanıyla etiketlenmiş. $F_2$ için yapılan beş çağrı vurgu renginde. Sağda: $F_0, \dots, F_6$ alt problemleri. Her $F_k$'dan, kullandığı $F_{k-1}$ ve $F_{k-2}$ alt problemlerine bir yay gider.
:::

Dinamik programlamanın fikri budur. Bir problemin yanıtını, aynı türden daha küçük problemlerin yanıtları cinsinden yazın. Küçük problemler çakışıyorsa her birini bir kez çözün ve yanıtını bir tabloda saklayın. Asıl iş doğru alt problemleri bulmaktır: sayıları bir tabloya sığacak kadar az olmalı, her yanıt da birkaç önceki yanıttan çıkacak kadar zengin olmalıdır. İndirgeme bağıntısı doğru kurulduktan sonra algoritma tablo üzerinde bir döngüdür ve ispatı aynı sıra üzerinde bir tümevarımdır.

Bölüm yöntemi ve maliyetini anlatarak başlar. Sonra her biri yeni türde bir alt problem içeren bir dizi problemi çözer. Bunlar bir aralık listesinin önekleri, iki kelimenin önek çiftleri ve bir kapasiteyle birlikte verilen bir öğe listesinin önekleridir. Ardından bir dizinin aralıkları, bir ağacın alt ağaçları ve bir şehir kümesinin alt kümeleri gelir. Bölüm, Bölüm 6'daki en kısa yolları dinamik program olarak okuyarak, yöntemin işe yaramadığı bir problemle ve Lean'de Fibonacci sayıları, binom katsayıları ve alt dizilerle biter.

`examples/D12/dynprog` Go paketi bölümdeki bütün algoritmaları, küçük girdiler üzerinde kaba kuvvete karşı testleriyle birlikte içerir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir problemin alt problemlerini bulmak, indirgeme bağıntısını yazmak ve tabloyu bellekleme ile yukarıdan aşağıya ya da alt problem çizgesinin bir sırasında aşağıdan yukarıya doldurmak;
- bir dinamik programın maliyetini, her alt problem için yapılan işin bütün alt problemler üzerinden toplamıyla sınırlamak ve tablodan bir çözümü geri elde etmek;
- ağırlıklı aralık çizelgelemeyi, en uzun artan ve en uzun ortak alt dizileri, düzenleme uzaklığını ve iki kelimenin hizalanmasını çözmek;
- 0-1 sırt çantasını ve alt küme toplamını sözde polinom zamanda çözmek ve bunun neden polinom zaman olmadığını açıklamak;
- bir matris çarpımı zincirinin en iyi sırasını, bir optimal ikili arama ağacını, bir ağacın en büyük bağımsız kümesini ve $n$ şehrin en kısa turunu $O(2^n n^2)$ adımda bulmak;
- Bellman-Ford ve Floyd-Warshall algoritmalarını dinamik program olarak okumak, optimallik ilkesini ve bu ilkenin geçersiz olduğu bir problemi ifade etmek.

## Ön koşullar

D1'den indirgeme bağıntılarını, [[catalan-number|Catalan sayılarını]] (@def:catalan-number, @thm:catalan-formula), [[longest-increasing-subsequence|en uzun artan alt dizi]] için sabır sıralamasını (@alg:patience-sorting, @prop:patience-sorting), [[independent-set|bağımsız kümeleri]] (@def:col-clique-independent) ve [[hamiltonian-cycle|Hamilton döngülerini]] (@def:hamiltonian-cycle) bilmeniz gerekir. F1'den [[fibonacci-number|Fibonacci sayılarını]] (@def:fibonacci) ve binom katsayılarını (@def:binomial-coefficient) bilmeniz gerekir. Bu ciltten kelime RAM'ini (@def:amz-word-ram), ikili arama ağaçlarını (@def:dst-bst), topolojik sırayı (@def:gra-topological, @alg:gra-dag-paths) ve Bellman-Ford ile Floyd-Warshall algoritmalarını (@alg:gra-bellman-ford, @alg:gra-floyd-warshall) bilmeniz gerekir.
