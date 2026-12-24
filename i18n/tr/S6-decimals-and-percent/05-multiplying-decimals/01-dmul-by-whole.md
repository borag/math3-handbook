---
title: Bir ondalık gösterim ile bir doğal sayının çarpımı
source: content/S6-decimals-and-percent/05-multiplying-decimals/01-dmul-by-whole.md
source_hash: "f5b9440e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$4 \times 3$ işleminin $3 + 3 + 3 + 3$ olduğunu biliyorsunuz. Bir doğal sayıyla çarpma, tekrarlı toplamadır ve öbür sayı bir ondalık gösterim olduğunda da bu doğrudur.

## Sayı doğrusunda sıçramalar

Eren bir sıraya 4 karo diziyor. Her karo 0.3 m uzunluğunda. Sıra ne kadar uzun? Uzunluk $0.3 + 0.3 + 0.3 + 0.3$ olur ve bunu $4 \times 0.3$ diye yazarız. @fig:dmul-hops içinde 0.3 uzunluğundaki 4 sıçrama 1.2'de biter.

::: figure fig:dmul-hops {fig=s6-dmul-hops width=0.95}
Onda birlerle 0'dan 1.5'e kadar bir sayı doğrusu. 0.3 uzunluğundaki dört sıçrama 0'dan başlar ve 1.2'de biter.
:::

Onda birlerle de sayabilirsiniz. 0.3, 3 tane onda bir olduğu için $4 \times 0.3$, $4 \times 3 = 12$ tane onda bir eder. 12 tane onda bir, 1 birlik ve 2 tane onda bir eder, yani 1.2'dir. Karo sırası 1.2 m uzunluğundadır.

Sayıların sırası çarpımı değiştirmez, bu yüzden $0.3 \times 4$ de 1.2'dir.

## Alt alta

Daha büyük bir ondalık gösterim için sütunları kullanın. $3 \times 2.35$ işlemini yapın. 2.35'i yazın ve 3'ü, doğal sayılarda yaptığınız gibi, son rakamın altına yazın. Sonra @fig:dmul-columns içindeki gibi sağdan başlayarak eldelerle çarpın.

::: figure fig:dmul-columns {fig=s6-dmul-columns width=0.3}
2.35 çarpı 3, alt alta. Eldeler 3'ün ve 2'nin üstündedir. Çarpım 7.05'tir.
:::

- $3 \times 5 = 15$ tane yüzde bir. 5 yazın, 1 tane onda bir elde var.
- $3 \times 3 + 1 = 10$ tane onda bir. 0 yazın, 1 birlik elde var.
- $3 \times 2 + 1 = 7$ birlik. 7 yazın.

Böylece $3 \times 2.35 = 7.05$ olur. İşlem $3 \times 235 = 705$ ile aynıdır. Tek yeni adım noktadır. 2.35'te noktadan sonra 2 rakam var, bu yüzden çarpımda da noktadan sonra 2 rakam olur.

::: proposition prop:dmul-by-whole (Bir ondalık gösterim ile bir doğal sayının çarpımı)
Bir ondalık gösterimi bir doğal sayıyla çarpmak için nokta yokmuş gibi çarpın. Sonra noktayı, çarpımda noktadan sonraki rakam sayısı ondalık gösterimdekiyle aynı olacak biçimde koyun.
:::

::: proof (Neden işe yarar)
2.35, 235 tane yüzde bir eder. Bu yüzden $3 \times 2.35$, $3 \times 235 = 705$ tane yüzde bir eder ve 705 tane yüzde bir 7.05'tir. Noktadan sonra yalnız bir rakamı olan ondalık gösterim onda birleri sayar. O zaman çarpım da onda birleri aynı biçimde sayar.
:::

::: example ex:dmul-boards (Bir raf için tahtalar)
Canan'ın 6 tahtaya ihtiyacı var ve her tahta 0.75 m uzunluğunda. Toplam kaç metre tahta gerekir? Önce $6 \times 75 = 450$ işlemini yapın. 0.75'te noktadan sonra 2 rakam var, bu yüzden $6 \times 0.75 = 4.50$ olur. Noktadan sonra sondaki sıfır sayıyı değiştirmez, bu yüzden Canan'ın 4.5 m tahtaya ihtiyacı vardır.
:::

::: pitfall pit:dmul-point-under (Noktaları alt alta getirmeyin)
Toplamada noktalar alt alta gelir. Çarpmada ise doğal sayı son rakamın altına yazılır ve çarpımın noktası sayarak bulunur. Bazı öğrenciler $3 \times 2.35$ işleminde 3'ü 2'nin altına yazar ve sonra noktayı yanlış yere koyar. Önce tahmin edin: 2.35, 2'ye yakındır, bu yüzden çarpım 6'ya yakındır. 70.5 cevabı çok büyüktür.
:::

::: check chk:dmul-by-whole
1. $5 \times 0.4$ işlemini sayı doğrusunda sıçramalarla bulun.
2. $4 \times 1.25$ ve $7 \times 0.06$ işlemlerini yapın.
3. Eren, $5 \times 0.8 = 0.40$ olduğunu söylüyor. Haklı mı? Onda birlerle açıklayın.
:::
