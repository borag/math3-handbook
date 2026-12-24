---
title: 10, 100 ve 1000'e bölmek
source: content/S4-big-numbers/04-multiply-by-ten/03-tens4-dividing.md
source_hash: "de88e1d9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölme, çarpmanın ters işlemidir (S3, Bölüm 6). 10 ile çarpmak rakamları sola kaydırır, bu yüzden 10'a bölmek onları geri sağa kaydırır. Bu kısımda sonu sıfırla biten sayıları böleceksiniz.

## Sağa geri dönüş

$360 \div 10$ kaçtır? Şunu sorun: hangi sayının 10 katı 360'tır? $36 \times 10 = 360$ olduğunu biliyorsunuz. O hâlde $360 \div 10 = 36$.

Basamak tablosunda rakamlar bir basamak sağa kayar ve birler basamağındaki 0 düşer. @fig:tens4-divide içindeki (a) resmine bakın.

::: figure fig:tens4-divide {fig=s4-tens4-divide width=0.95}
(a) $360 \div 10$: 3 ve 6 bir basamak sağa kayar, 0 düşer: 36. (b) $4500 \div 100$: 4 ve 5 iki basamak sağa kayar, iki sıfır düşer: 45.
:::

Aynı biçimde, 100'e bölmek rakamları iki basamak sağa, 1000'e bölmek üç basamak sağa kaydırır.

::: proposition prop:tens4-divide (10, 100 ve 1000'e bölmek)
Sonu en az bir 0 ile biten bir doğal sayı alın. 10'a bölünce her rakam bir basamak sağa kayar ve son 0 düşer. Sonu en az iki sıfırla biten bir sayı 100'e bölününce iki sıfırını kaybeder. Sonu en az üç sıfırla biten bir sayı 1000'e bölününce üç sıfırını kaybeder.
:::

::: proof (Neden işe yarar)
4500'ü alın. Son iki sıfırını silerseniz 45 bulursunuz. 100 ile çarpmak iki sıfırı geri koyar: $45 \times 100 = 4500$ (@prop:tens4-hundred-thousand). Yani 45, 100 ile çarpılınca 4500 veren sayıdır. $4500 \div 100$'ün anlamı da budur. Aynı gerekçe 10 için, 1000 için ve sonunda yeterince sıfır olan her sayı için geçerlidir.
:::

## 100'lük paketler

Okulda şimdi 4500 kurşun kalem var. Kalemleri 100'lük paketlere koyuyor. Kaç paket gerekir? $4500 \div 100 = 45$ paket. @fig:tens4-packs içindeki resme bakın: 10 paketlik 4 sıra 4000 kalemdir, 5 paketlik bir sıra da 500 kalemdir.

::: figure fig:tens4-packs {fig=s4-tens4-packs width=0.7}
100'lük paketlerde 4500 kalem: 10 paketlik dört sıra ve 5 paketlik bir sıra. Bu, 45 pakettir.
:::

::: example ex:tens4-divide (10'a, 100'e ve 1000'e bölme)
\(a) $6300 \div 10$'u, (b) $6300 \div 100$'ü ve (c) $72\,000 \div 1000$'i bulun.

*Cevap.* (a) Bir 0 düşer: 630. Kontrol edin: $630 \times 10 = 6300$. (b) İki sıfır düşer: 63. Kontrol edin: $63 \times 100 = 6300$. (c) Üç sıfır düşer: 72. Kontrol edin: $72 \times 1000 = 72\,000$.
:::

::: pitfall pit:tens4-zero-middle (Yalnızca sondaki sıfırlar düşer)
Kim $4050 \div 10 = 45$ yazıyor. İki sıfırı da attı. Oysa yalnızca birler basamağındaki 0 düşer. Ortadaki 0 onlar basamağının yerini tutar ve o da kayar: $4050 \div 10 = 405$. Kontrol edin: $405 \times 10 = 4050$.
:::

Bu bölümde yalnızca sonunda yeterince sıfır olan sayıları böleriz. Örneğin $4050 \div 100$ kalansız çıkmaz: 4050, 40 yüzlük ve 50'dir. Her sayıyı nasıl böleceğinizi Bölüm 6 gösterir.

::: check chk:tens4-dividing
1. $870 \div 10$'u, $5600 \div 100$'ü ve $9000 \div 1000$'i bulun.
2. Bir kutuya 10 yumurta sığıyor. 1200 yumurta kaç kutuyu doldurur?
3. Eren $3080 \div 10 = 38$ yazıyor. Doğru cevap nedir?
:::
