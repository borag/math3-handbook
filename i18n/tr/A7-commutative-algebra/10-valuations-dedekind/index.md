---
title: "Değerleme halkaları, ayrık değerleme halkaları ve Dedekind bölgeleri"
source: content/A7-commutative-algebra/10-valuations-dedekind/index.md
source_hash: "8ed92f09"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{Z}[\sqrt{-5}]$ içinde $6$ sayısı $2 \cdot 3$'tür ve aynı zamanda $(1 + \sqrt{-5})(1 - \sqrt{-5})$'tir. Dört çarpan da indirgenemezdir, dolayısıyla orada bir sayının indirgenemezlere ayrılışı biricik değildir. A4 bir onarımı ispatsız ifade etmişti: sayıların yerine idealleri çarpanlara ayırın. Onarımdaki idealler kafeslerdir (@fig:dede-opening). İdealleri çarpanlara ayırmak neden işe yarar, hangi halkalar için işe yarar ve idealler sayı olmaktan ne kadar uzaktır?

::: figure fig:dede-opening {fig=a7-dede-opening width=0.95}
$\mathbb{Z}[\sqrt{-5}]$'in, karmaşık düzlemde alt kafesler olarak çizilmiş iki ideali. Solda: içi dolu noktalar $P = (2, 1 + \sqrt{-5})$'i, yani bütün noktaların yarısını oluşturur. Sağda: içi dolu noktalar $Q = (3, 1 + \sqrt{-5})$'i, yani bütün noktaların üçte birini oluşturur. İçi boş noktalar halkanın geri kalanıdır.
:::

Yanıtın iki kısmı vardır. Tek bir asalın yakınında halka bir ayrık değerleme halkasıdır: sıfırdan farklı her eleman, tersinir bir eleman çarpı belirli tek bir elemanın bir kuvvetidir, dolayısıyla bir ideal tek bir üsle verilir. Bir Dedekind bölgesi, sıfırdan farklı her asalda böyle görünen bir Noether bölgesidir. Orada sıfırdan farklı her ideal, tek bir biçimde asalların çarpımıdır ve üsler asal asal okunur. İdeal sınıf grubu, esas olmayan idealleri ölçer. $\mathbb{Z}[\sqrt{-5}]$ için iki elemanı vardır ve $6$'nın ideal çarpanlarının hepsi aşikâr olmayan sınıftadır. Sonda sınıf grubu, burulması olmayan sonlu üreteçli modülleri de sınıflandırır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir halkanın değerleme halkası olup olmadığına karar vermek, değer grubunu bulmak ve tam kapanışın değerleme halkalarının bir kesişimi olduğunu ispatlamak;
- boyutu $1$ olan bir yerel Noether bölgesinin ancak ve ancak tam kapalı ise ayrık değerleme halkası olduğunu ispatlamak;
- bir tamlık bölgesinin Dedekind bölgesi olup olmadığına karar vermek ve tam sayılar halkalarının öyle olduğunu ispatlamak;
- sıfırdan farklı bir idealin tersini almak ve onu değerlemelerle asallara ayırmak;
- $\mathbb{Z}[\sqrt{-5}]$'in sınıf grubunu bir kafesteki kısa bir vektörle hesaplamak;
- bir Dedekind bölgesi üzerindeki sonlu üreteçli burulmasız modüller hakkındaki Steinitz teoremini ispatlamak.

## Ön koşullar

A4'ten [[ring-norm|normuyla]] birlikte $\mathbb{Z}[\sqrt{-5}]$ halkası (Bölüm 3), [[principal-ideal-domain|esas ideal bölgeleriyle]] birlikte $P$, $Q$ ve $Q'$ idealleri (Bölüm 4) gerekir. Çin kalan teoremi (Bölüm 7) ile indeks ve Smith normal biçimi (Bölüm 9) de gerekir. A6'dan [[projective-module|projektif modüller]] (Bölüm 3), [[local-ring|yerel halkalar]] (Bölüm 9) ve Nakayama lemması (Bölüm 12) gerekir. Bu kitaptan [[krull-dimension|Krull boyutu]] (Bölüm 1), [[ring-localization|yerelleştirme]] (Bölüm 2), Noether halkaları (Bölüm 3) ve sonluluk teoremiyle birlikte [[integrally-closed-domain|tam kapalı bölgeler]] (Bölüm 5) gerekir. Bir çözüm primer ayrışımı (Bölüm 4) kullanır. A5'ten [[separable-extension|ayrılabilir genişlemeler]] (Bölüm 4) ve @exr:dede-kummer için siklotomik cisimler (Bölüm 7) gerekir. Kısım 10.2, A2'den [[zorns-lemma|Zorn lemmasını]] kullanır.
