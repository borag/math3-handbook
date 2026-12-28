---
title: "%95 ne demek"
source: content/S22-statistics/09-confidence-intervals/03-cfi-meaning.md
source_hash: "a80ccb98"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

“Güven” sözcüğü bir duygu gibi gelir. İstatistikte ise bir yöntem hakkında bir ifadedir: çekebileceğimiz bütün örneklemler hakkında. Bir simülasyon bunun ne söylediğini gösterir.

## Elli aralık

$p = 0.4$ olan bir evrenden 100 büyüklüğünde 50 örneklem simüle ediyoruz ve her örneklemin %95'lik aralığını hesaplıyoruz. @fig:cfi-fifty içindeki resim sonucu gösteriyor. Bu simülasyonda 48 aralık $p = 0.4$ değerini içeriyor, 2 aralık ise onu ıskalıyor. Iskalayan iki örneklem $\hat{p} = 0.25$ ve $\hat{p} = 0.51$ verdi.

::: figure fig:cfi-fifty {fig=s22-cfi-fifty width=1}
Elli tane %95'lik güven aralığı. Her biri, $p = 0.4$ olan bir evrenden simüle edilmiş 100 büyüklüğünde bir örneklemden elde edildi. Kesikli çizgi $p$ değeridir. Kırk sekiz aralık bu çizgiyi keser. Siyah iki aralık onu kesmez.
:::

50 aralıktan kaçının $p$'yi içermediği de rastgeledir. Her aralık yaklaşık 0.05 olasılıkla $p$'yi içermez, bu yüzden 50 aralıktan ortalama 2.5 tanesi $p$'yi içermez. Simülasyon bir daha çalıştırılınca bu sayı 0, 2, 4 ya da 6 çıkabilir. Binlerce aralıkta, $p$ değerini içeren aralıkların oranı, Kısım 2'deki tam değer olan 0.948'e yaklaşır.

Bu simülasyonu, Bölüm 8'deki gibi bir hesap tablosuyla çalıştırabilirsiniz.

1. A1 ile CV1 arasındaki hücrelere `=EĞER(S_SAYI_ÜRET()<0,4;1;0)` yazın. Bunlar 100 çekiliştir.
2. CW1 hücresine $\hat{p}$ için `=ORTALAMA(A1:CV1)` yazın. CX1 hücresine hata payı için `=1,96*KAREKÖK(CW1*(1-CW1)/100)` yazın.
3. CY1 hücresine `=EĞER(MUTLAK(CW1-0,4)<=CX1;1;0)` yazın. Aralık 0.4 değerini içeriyorsa sonuç 1 olur.
4. Satırı 1000. satıra kadar aşağı kopyalayın ve CY sütununun ortalamasını hesaplayın.

CY sütununun ortalaması, doğru aralıkların oranıdır. Genellikle yaklaşık 0.93 ile 0.96 arasındadır.

## Doğru okuma

Demek ki “%95 güven” şu anlama gelir: yöntem, bütün örneklemlerin %95'i için parametreyi içeren bir aralık verir. 0.489 ile 0.551 arası gibi tek bir aralığı hesapladıktan sonra geriye bir olasılık kalmaz. $p$ parametresi sabit bir sayıdır ve aralık da sabittir. Aralık ya $p$ değerini içerir ya da içermez ve hangisi olduğunu bilmeyiz. Aralığa güveniriz, çünkü örneklemlerin %95'inde doğru sonuç veren bir yöntemden gelir.

::: pitfall
“$p$ değerinin 0.489 ile 0.551 arasında olma olasılığı %95'tir” demeyin. “%95 güvenle, $p$ değeri 0.489 ile 0.551 arasındadır” deyin ve bunun şu anlama geldiğini bilin: yöntem, bütün örneklemlerin %95'i için doğru bir aralık verir.
:::

::: pitfall
%95'lik bir güven aralığı bir sonraki örneklem hakkında bir ifade değildir. Aynı soruyu soran 1000 kişilik başka bir anketin $\hat{p}$ değeri, 0.95 olasılıkla 0.489 ile 0.551 arasına düşmek zorunda değildir. İki anket de $p$ çevresinde değişir ve ilk aralığın merkezi $p$ olmak zorunda değildir. $p = 0.5$ için binom dağılımıyla yapılan tam bir hesap, anket çiftlerinin yaklaşık %17'sinde ikinci $\hat{p}$ değerinin ilk aralığın dışına düştüğünü gösterir.
:::

## Başka düzeyler

%95'lik aralık tek seçenek değildir. %99'luk aralık $p$'yi daha seyrek dışarıda bırakır ama daha uzundur.

::: definition def:cfi-critical (Kritik değer)
$0 < C < 1$ olsun. $C$ düzeyi için **kritik değer** $z^{*}$, standart normal eğrinin altında $-z^{*}$ ile $z^{*}$ arasındaki alanı $C$ yapan $z^{*} > 0$ sayısıdır, yani $2\Phi(z^{*}) - 1 = C$ koşulunu sağlar.
:::

$\Phi$ fonksiyonu artandır, bu yüzden $2\Phi(z) - 1$ ifadesi $z = 0$ noktasında 0'dan başlayıp 1'e doğru artar ve $z^{*}$ değerini ikiye bölme yöntemiyle bulabiliriz: bir değer deneyin, sonra yukarı ya da aşağı gidin. Tablo üç yaygın düzeyi veriyor. @fig:cfi-levels içindeki resim üç alanı gösteriyor.

| $C$ düzeyi | %90 | %95 | %99 |
| --- | --- | --- | --- |
| $z^{*}$ | 1.645 | 1.960 | 2.576 |

::: figure fig:cfi-levels {fig=s22-cfi-levels width=1}
$C = 0.90$, 0.95 ve 0.99 için standart normal eğrinin ortadaki $C$ alanı. Daha yüksek bir düzey daha büyük bir kritik değer ister.
:::

::: proposition prop:cfi-level (Her düzeyde bir aralık)
Bir $T$ istatistiğinin örnekleme dağılımı normal olsun, merkezi $\theta$ ve standart hatası $\operatorname{SE}$ olsun. $z^{*}$ da $C$ düzeyi için kritik değer olsun. O zaman $T \pm z^{*}\operatorname{SE}$ aralığı $\theta$ değerini $C$ olasılıkla içerir. Daha yüksek bir düzey daha uzun bir aralık verir.
:::

::: proof
@prop:cfi-turn gereğince aralık, ancak ve ancak $\left|\frac{T - \theta}{\operatorname{SE}}\right| \le z^{*}$ ise $\theta$ değerini içerir. $T$'nin $z$ puanının dağılımı standart normaldir, bu yüzden bu olasılık $\Phi(z^{*}) - \Phi(-z^{*}) = 2\Phi(z^{*}) - 1 = C$ olur. $C_1 < C_2$ ise kritik değerler $z_1^{*} < z_2^{*}$ koşulunu sağlar, çünkü $2\Phi(z) - 1$ artandır. Böylece $C_2$ için aralık daha uzundur.
:::

::: example ex:cfi-levels-park (Üç düzeyde park)
$\hat{p} = 0.52$ ve $n = 1000$ olan anket için tahminî standart hata 0.0158'dir. %90'lık aralık $0.52 \pm 0.026$, yani 0.494 ile 0.546 arasıdır. %95'lik aralık $0.52 \pm 0.031$'dir. %99'luk aralık $0.52 \pm 0.041$, yani 0.479 ile 0.561 arasıdır.
:::

::: check chk:cfi-meaning
1. Bir sınıf, her biri kendi rastgele örnekleminden olmak üzere %90 düzeyinde 200 güven aralığı hesaplıyor. Bunlardan yaklaşık kaçı parametreyi içermez?
2. Bir öğrenci şöyle diyor: “%95'lik aralığım 0.30 ile 0.38 arası, yani $p$ bu aralıkta 0.95 olasılıkla yer alır.” Cümleyi düzeltin.
3. $\hat{p} = 0.5$ olan 400 büyüklüğünde bir örneklemden $p$ için %99'luk güven aralığını bulun.
:::
