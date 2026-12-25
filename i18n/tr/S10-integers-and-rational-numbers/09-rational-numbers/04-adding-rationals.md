---
title: Rasyonel sayılarla toplama ve çıkarma
source: content/S10-integers-and-rational-numbers/09-rational-numbers/04-adding-rationals.md
source_hash: "3ef7df7d"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: ""
---

Bir hafta süren yağmurdan sonra gölün seviyesi işaretin $\tfrac{2}{3}$ metre üzerindedir. Sonra $\tfrac{3}{4}$ metre düşer. Yeni seviye nedir? Düşüş, $-\tfrac{3}{4}$ ile gösterilen bir değişimdir, bu yüzden yeni seviye $\tfrac{2}{3} + (-\tfrac{3}{4}) = \tfrac{2}{3} - \tfrac{3}{4}$ olur. @fig:rq-add, iki hareketi on ikide birlik adımlarla bir doğru üzerinde gösterir. İlk hareket on ikide sekiz birim sağa, ikinci hareket on ikide dokuz birim sola gider. Böylece seviye işaretin on ikide bir altında kalır: $\tfrac{2}{3} - \tfrac{3}{4} = -\tfrac{1}{12}$.

::: figure fig:rq-add {fig=s10-rq-add width=0.9}
$\tfrac{2}{3} + (-\tfrac{3}{4})$ toplamı iki hareket olarak: 0'dan $+\tfrac{8}{12}$ hareketi, ardından $-\tfrac{9}{12}$ hareketi. Hareketler $-\tfrac{1}{12}$ noktasında biter.
:::

Bu hareketler Bölüm 3'teki hareketlerdir. Burada 1 birimlik adımların yerine on ikide bir birimlik adımlar vardır. Bu yüzden tam sayılarla ilgili kuralların yeniden işe yaraması gerekir. Gerçekten de işe yarar.

::: proposition prop:rq-add-rules (Toplama ve çıkarma kuralları)
Bölüm 3 ve 4'teki kurallar bütün rasyonel sayılar için geçerlidir:

1. Aynı işaretli iki sayıyı toplamak için mutlak değerlerini toplayın ve işareti koruyun.
2. Farklı işaretli iki sayıyı toplamak için küçük mutlak değeri büyük olandan çıkarın ve mutlak değeri büyük olan sayının işaretini alın.
3. Bir sayıyı çıkarmak için onun ters işaretli sayısını ekleyin: $p - q = p + (-q)$.
:::

::: proof
Bölüm 3 ve 4'te kurallar, toplama işleminin özelliklerinden, $q + (-q) = 0$ eşitliğinden ve çıkarmanın eksik sayıyı bulma anlamından geliyordu. Bölüm 3, toplama işleminin özelliklerinin kesirler ve ondalık gösterimle yazılan sayılar için de geçerli olduğunu doğru üzerindeki hareketlerle göstermişti. İspatlarda bundan başka hiçbir şey kullanılmadı. Sayıların tam sayı olduğu da kullanılmadı. Bu yüzden aynı ispatlar, kelimesi kelimesine, bütün rasyonel sayılar için de işe yarar.
:::

Kesirler için bir araç daha vardır. Ortak payda pozitif bir $d$ sayısı olduğunda paylar tam sayıdır ve
$$\frac{a}{d} + \frac{c}{d} = \frac{a + c}{d}.$$
Bu eşitlik doğrudur, çünkü $\tfrac{a}{d}$ kesri, uzunluğu $\tfrac{1}{d}$ olan adımlardan $a$ tanesidir. $\tfrac{c}{d}$ kesri de uzunluğu $\tfrac{1}{d}$ olan adımlardan $c$ tanesidir. Bu adımlar birlikte, uzunluğu $\tfrac{1}{d}$ olan adımlardan $a + c$ tanesini oluşturur. Böylece kesirlerin toplamında pay, tam sayıların toplamı olur.

::: example ex:rq-add (Toplamlar ve farklar)
1. $\tfrac{2}{3} - \tfrac{3}{4} = \tfrac{8}{12} - \tfrac{9}{12} = \tfrac{-1}{12} = -\tfrac{1}{12}$.
2. $\tfrac{3}{4} - \tfrac{5}{6} = \tfrac{9}{12} - \tfrac{10}{12} = -\tfrac{1}{12}$.
3. $-\tfrac{2}{5} + (-\tfrac{1}{10}) = \tfrac{-4}{10} + \tfrac{-1}{10} = \tfrac{-5}{10} = -\tfrac{1}{2}$.
4. $(-7) - (-3) = (-7) + 3 = -4$.
5. $-1.5 + 0.25 = -1.25$: işaretler farklıdır ve $1.5 - 0.25 = 1.25$.
:::

::: example ex:rq-add-non (Örnek olmayan bir durum)
Leo, $(-\tfrac{1}{2}) + (-\tfrac{1}{3}) = -\tfrac{2}{5}$ yazıyor. Payları kendi aralarında, paydaları kendi aralarında topluyor. Ama iki negatif sayının toplamının 0'a uzaklığı, bu sayıların her birinin 0'a uzaklığından büyüktür. $-\tfrac{2}{5}$ ise $-\tfrac{1}{2}$ ile $-\tfrac{1}{3}$ arasındadır. Ortak payda 6 alınırsa toplam $\tfrac{-3}{6} + \tfrac{-2}{6} = \tfrac{-5}{6}$ olur.
:::

## Her toplam ve fark için bir yöntem

::: example ex:rq-method-add (Negatif bir kesri çıkarma)
$-\tfrac{5}{6} - (-\tfrac{3}{8})$ işleminin sonucunu bulun.

Adım 1. Çıkarmayı, ters işaretli sayıyla toplamaya dönüştürün: $-\tfrac{5}{6} - (-\tfrac{3}{8}) = -\tfrac{5}{6} + \tfrac{3}{8}$.

Adım 2. Ortak payda bulun. $\operatorname{EKOK}(6, 8) = 24$ olduğundan $-\tfrac{5}{6} = \tfrac{-20}{24}$ ve $\tfrac{3}{8} = \tfrac{9}{24}$ olur.

Adım 3. Payları tam sayı olarak toplayın: $(-20) + 9 = -11$.

Adım 4. Böylece cevap $\tfrac{-11}{24} = -\tfrac{11}{24}$ olur. Cevabın büyüklüğünü kontrol edin: $-\tfrac{5}{6}$ yaklaşık $-0.83$ ve $\tfrac{3}{8} = 0.375$ olur. Toplam yaklaşık $-0.46$ olur; $-\tfrac{11}{24}$ de yaklaşık $-0.46$ olur.
:::

::: pitfall pit:rq-numerator-sign (Önce işareti paya yazın)
$-\tfrac{3}{4} + \tfrac{1}{6}$ işleminde, toplamadan önce $-\tfrac{3}{4} = \tfrac{-9}{12}$ yazın. Sonra $\tfrac{-9}{12} + \tfrac{2}{12} = \tfrac{-7}{12}$ olur. Sık yapılan bir hata, $\tfrac{9}{12} + \tfrac{2}{12} = \tfrac{11}{12}$ yazıp en son başa bir eksi işareti koymaktır. Bu da $-\tfrac{11}{12}$ sonucunu verir. İki sayının işaretleri farklıdır, bu yüzden mutlak değerleri toplanmamalı, çıkarılmalıdır.
:::

::: check chk:rq-adding-rationals
1. $\tfrac{1}{4} - \tfrac{2}{3}$ ve $-\tfrac{1}{4} - \tfrac{2}{3}$ işlemlerinin sonucunu bulun.
2. $-2\tfrac{1}{2} + 1\tfrac{3}{4}$ işleminin sonucunu bulun.
3. Sıcaklık $-1.8$ derecedir ve 2.5 derece yükselir. Yeni sıcaklık kaç derecedir?
4. Hesap yapmadan, $-\tfrac{5}{7} + \tfrac{2}{3}$ toplamı pozitif mi, negatif mi? Neden?
:::
