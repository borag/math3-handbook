---
title: Güvercin yuvası ilkesi
source: content/D1-discrete-mathematics/04-pigeonhole/index.md
source_hash: "b6883bce"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Beş mektubu dört posta kutusuna koyun. Nasıl yaparsanız yapın, bir kutuya iki mektup düşer. Bu, güvercin yuvası ilkesidir; F1 Bölüm 10'da, daha büyük bir sonlu kümeden daha küçük bir sonlu kümeye giden hiçbir fonksiyonun birebir olmadığı olgusu olarak karşımıza çıkmıştı. İlkenin ifadesi kolaydır ama kullanımları kolay değildir. İlke, bir şeyin var olduğunu nerede olduğunu söylemeden ispatlar ve her ispatın zor kısmı kutuları seçmektir.

::: figure fig:pigeons {fig=d1-pigeons width=0.65}
Dört kutuya gönderilen beş nesne. Oklar nasıl olursa olsun, bir kutu en az iki nesne alır. Burada bu kutu $C$ kutusudur ve 3 ile 4 numaralı nesneleri alır.
:::

@fig:pigeons içindeki resim ilginç olan en küçük durumu gösterir. Kısım 1 ilkeyi yeniden ifade eder ve toplama ilkesinden ispatlar. Kısım 2 genel biçimi verir: $m$ nesne $n$ kutuya girerse bir kutu bunların en az $m/n$ kadarını, yukarı yuvarlanmış olarak alır. Kısım 3, tam sayıların toplamlarından bir karedeki noktalara kadar klasik kullanımları toplar. Kısım 4, küçük paydalı kesirlerin bir gerçek sayıya ne kadar iyi yaklaşabildiğini söyleyen Dirichlet yaklaşım teoremini ispatlar. Kısım 5 Erdős-Szekeres teoremini ispatlar: birbirinden farklı sayılardan oluşan uzun bir dizinin uzun bir artan ya da uzun bir azalan alt dizisi vardır. Sabır sıralaması denen bir kart oyunu en uzun artan alt diziyi bulur. Kısım 6 sonsuz kümelere geçer. Orada ilke, konusu Bölüm 14 olan Ramsey teorisinin ilk adımı olur.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- güvercin yuvası ilkesini ve $\lceil m/n \rceil$ tavanıyla yazılan genel biçimini ispatlamak ve sınırın keskin olduğunu göstermek;
- bir problem için kutuları seçmek: kalanlar, tek sayı çarpanları, küçük kareler, aralıklar;
- Dirichlet yaklaşım teoremini ispatlamak ve verilen bir gerçek sayı için iyi kesirler bulmak;
- Erdős-Szekeres teoremini ikili etiketlerle ve sabır sıralamasıyla ispatlamak ve teoremin keskin olduğunu gösteren örnekleri vermek;
- sabır sıralamasıyla $O(N \log N)$ sürede bir en uzun artan alt dizi bulmak;
- sonsuz güvercin yuvası ilkesini kullanarak sonsuz monoton alt diziler bulmak.

## Ön koşullar

F1 Bölüm 10'daki [[pigeonhole-principle|güvercin yuvası ilkesine]] ve Bölüm 1'deki [[sum-rule|toplama ilkesine]] ihtiyacınız var. F1'den [[injective|birebir]] fonksiyonlara, [[finite-set|sonlu]] ve [[infinite-set|sonsuz kümelere]] ve F1 Bölüm 8'deki bölmede kalanlara ihtiyacınız var. Kısım 4, F1 Bölüm 5'teki gibi, $x$'ten büyük olmayan en büyük tam sayı olan $\lfloor x \rfloor$ tam değerini ve [[irrational-number|irrasyonel sayıları]] kullanır. Kısım 5, tanımını verdiği [[sequence|dizileri]] ve alt dizilerini kullanır.
