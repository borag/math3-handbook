---
title: Kâğıt üzerinde bölme
source: content/S4-big-numbers/06-long-division/02-ldiv-written.md
source_hash: "c75e2fab"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bloklar paylaştırmanın neden işe yaradığını gösterir ama yer kaplar ve zaman alır. Şimdi aynı adımları kâğıda yazıyoruz. Kâğıttaki her satır, bloklarla yapılan bir adımdır.

## Sayıların adları

$936 \div 6 = 156$ işleminde böldüğümüz sayı olan 936, **bölünen**dir. Bölerken kullandığımız sayı olan 6, **bölen**dir. Cevap olan 156, **bölüm**dür. Sonunda bir şey artarsa bu, S3'te olduğu gibi kalandır.

İşlemi @fig:s4-ldiv-layout içindeki gibi yazarız. Bölen, eğri bir çizginin soluna yazılır. Bölünen bir çizginin altında durur. Bölüm çizginin üstüne yazılır, her basamağın üzerine bir rakam gelir. Kâğıt üzerinde bölmenin bu yoluna **yazılı bölme** denir. Okulda aynı işlemi başka bir düzenle yazarsınız: bölen sağda durur, bölüm de bölenin altına yazılır. Adımlar ve sonuç aynıdır.

::: figure fig:s4-ldiv-layout {fig=s4-ldiv-layout width=0.75}
936'nın 6'ya yazılı bölmesi. Bölen olan 6 solda, bölünen olan 936 çizginin altında, bölüm olan 156 ise üstte yer alır. 936'nın altındaki satırlar paylaştırmanın adımlarıdır.
:::

## Dört adım, tekrar tekrar

İşte $936 \div 6$ işlemi kâğıt üzerinde. Her adımı @fig:s4-ldiv-share içindeki bloklarla karşılaştırın.

1. *Bölün.* 9 yüzlük 6 tepsiye paylaştırılınca her tepsiye 1 yüzlük düşer. 1'i 9'un üzerine yazın.
2. *Çarpın.* $1 \times 6 = 6$. 6'yı 9'un altına yazın. Bunlar dağıttığımız yüzlüklerdir.
3. *Çıkarın.* $9 - 6 = 3$. Bunlar artan 3 yüzlüktür.
4. *Aşağı indirin.* Sıradaki rakamı, 3'ü, öbür 3'ün yanına yazın. Şimdi bloklarda olduğu gibi 33 onluğumuz var.

Sonra dört adım yeniden gelir. Bölün: 33 onluk 6 tepsiye paylaştırılınca her tepsiye 5 onluk düşer, bu yüzden 5'i 936'nın 3'ünün üzerine yazın. Çarpın: $5 \times 6 = 30$. Çıkarın: $33 - 30 = 3$. 6'yı indirin: 36 birlik var. Bir kez daha bölün: $36 \div 6 = 6$, bu yüzden 6'yı 6'nın üzerine yazın. Çarpın: $6 \times 6 = 36$. Çıkarın: $36 - 36 = 0$. İndirilecek rakam kalmadı, bu yüzden dururuz. Bölüm 156, kalan 0'dır.

@fig:s4-ldiv-cycle dört adımı bir halka olarak gösteriyor.

::: figure fig:s4-ldiv-cycle {fig=s4-ldiv-cycle width=1}
Yazılı bölmenin dört adımı: bölün, çarpın, çıkarın ve sıradaki rakamı aşağı indirin. Sonra yeniden bölün. Rakam kalmayınca durun.
:::

::: proposition prop:ldiv-steps (Dört adım)
Bölün, çarpın, çıkarın ve sıradaki rakamı aşağı indirin. Bu dört adımı rakam kalmayana kadar tekrarlayın. Üstteki rakamlar bölümü oluşturur. Sonda artan sayı kalandır ve bölenden küçüktür.
:::

::: proof (Neden işe yarar)
Dört adımın her turu, @fig:s4-ldiv-share içindeki bir satırdır. Bölmek, bir basamağı paylaştırmaktır. Çarpmak, dağıttığımız blokları saymaktır. Çıkarmak, artan blokları bulmaktır. Sıradaki rakamı aşağı indirmek, artanı bir sonraki basamağa çevirip o basamağın bloklarını eklemektir. Böylece kâğıt, blokların yaptığını yapar ve cevap aynı olur.
:::

## İki bölme daha

::: example ex:ldiv-168-paper (İlk basamağın üzerinde rakam yok)
$168 \div 7$ işlemini kâğıt üzerinde bulun. @fig:s4-ldiv-steps (a) içindeki resme bakın. 1 yüzlük 7 tepsi için çok azdır, bu yüzden 1'in üzerine rakam yazmayız. Bunun yerine 16 onlukla başlarız. Bölün: $16 \div 7 = 2$, çünkü $7 \times 2 = 14$ ve $7 \times 3 = 21$ çok büyüktür. 2'yi 6'nın üzerine yazın. Çarpın: 14. Çıkarın: $16 - 14 = 2$. 8'i indirin: 28. Bölün: $28 \div 7 = 4$. Çarpın: 28. Çıkarın: 0. Demek ki $168 \div 7 = 24$.
:::

::: figure fig:s4-ldiv-steps {fig=s4-ldiv-steps width=0.85}
İki yazılı bölme. (a) $168 \div 7 = 24$: 1'in üzerine rakam yazılmaz. (b) $757 \div 4 = 189 \text{ kalan } 1$: en alttaki 1, kalandır.
:::

::: example ex:ldiv-757-paper (Sonda bir kalan)
$757 \div 4$ işlemini @fig:s4-ldiv-steps (b) içindeki gibi kâğıt üzerinde bulun. Bölün: $7 \div 4 = 1$; çarpın: 4; çıkarın: 3; 5'i indirin: 35. Bölün: $35 \div 4 = 8$; çarpın: 32; çıkarın: 3; 7'yi indirin: 37. Bölün: $37 \div 4 = 9$; çarpın: 36; çıkarın: 1. Rakam kalmadı, bu yüzden 1 kalandır: $757 \div 4 = 189 \text{ kalan } 1$.
:::

::: pitfall pit:ldiv-rest-too-big (Artan, bölenden küçük olmalıdır)
Canan $757 \div 4$ işlemini yapıyor. 35 onluk için 7 yazıyor, çünkü $4 \times 7 = 28$. Sonra $35 - 28 = 7$ buluyor. Ama 7 onluk, 4 tepsinin her birine bir onluk daha vermeye yeter. Bir çıkarmadan sonra artan sayı bölene eşit ya da bölenden büyükse üstteki rakam çok küçüktür. Burada rakam 8 olmalıdır.
:::

::: check chk:ldiv-written
1. $846 \div 6$ işlemini yazılı bölmeyle bulun. Bölüneni, böleni ve bölümü söyleyin.
2. $952 \div 7$ işlemini bulun.
3. $695 \div 4$ işlemini bulun. Kalan kaçtır?
:::
