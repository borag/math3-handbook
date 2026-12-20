---
title: "Bir iddia ve bir test"
source: content/S22-statistics/10-significance-tests/01-tst-hypotheses.md
source_hash: "96d1273a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir anlamlılık testi, bir evren ya da bir şans süreci hakkındaki bir iddiayla başlar. İddiayı doğrudan ispatlamaya çalışmayız. Karşıt görüşü, yani özel hiçbir şey olmadığını varsayarız ve verilerin bu görüşe uyup uymadığını sorarız.

## İki hipotez

::: definition def:tst-hypotheses (Sıfır hipotezi ve alternatif hipotez)
Aradığımız etkinin bulunmadığını, yani sonucun yalnızca şanstan geldiğini söyleyen ifadeye **sıfır hipotezi** denir ve $H_0$ ile gösterilir. Lehine kanıt bulmayı umduğumuz ifadeye **alternatif hipotez** denir ve $H_a$ ile gösterilir. İkisi de örneklem hakkında değil, bir parametre ya da bir şans süreci hakkında ifadelerdir.
:::

@fig:tst-opening içindeki çay testinde hipotezler şunlardır:

- $H_0$: tadımcı fincanları birbirinden ayıramaz ve 4 fincanı rastgele seçer;
- $H_a$: tadımcı fincanları, en azından kısmen, birbirinden ayırabilir.

Sıfır hipotezi, kesin olasılıklar veren hipotezdir. $H_0$ altında her sonucun ne sıklıkla çıkacağını hesaplayabiliriz. $H_a$ altında hesaplayamayız, çünkü “en azından kısmen” ifadesi pek çok beceri derecesine izin verir.

::: proposition prop:tst-tea (Sayarak çay testi)
Tadımcının 8 fincandan 4'ünü rastgele seçtiğini, yani her 4 fincanlık kümenin olasılığının aynı olduğunu varsayın. O zaman tadımcının, önce süt konan 4 fincandan tam $k$ tanesini bulma olasılığı şudur:
$$ \frac{\binom{4}{k}\binom{4}{4 - k}}{\binom{8}{4}} = \frac{\binom{4}{k}\binom{4}{4 - k}}{70}, \qquad k = 0, 1, 2, 3, 4 . $$
Özellikle 4'ünü de bulma olasılığı $\frac{1}{70}$'tir.
:::

::: proof
$\binom{8}{4} = \frac{8 \cdot 7 \cdot 6 \cdot 5}{4 \cdot 3 \cdot 2 \cdot 1} = 70$ tane 4 fincanlık küme vardır ve her birinin olasılığı $\frac{1}{70}$'tir. Önce süt konan tam $k$ fincan içeren bir küme, önce süt konan 4 fincandan $k$ tanesini ve önce çay konan 4 fincandan $4 - k$ tanesini içerir. Çarpma yoluyla sayma ilkesine göre böyle $\binom{4}{k}\binom{4}{4 - k}$ küme vardır. 70'e bölün. $k = 4$ için sayı $\binom{4}{4}\binom{4}{0} = 1$ olur.
:::

Beş sayı 1, 16, 36, 16 ve 1'dir ve toplamları olması gerektiği gibi 70'tir.

## Test istatistiği

Verileri değerlendirmek için, verilerin $H_0$'ın öngördüğünden ne kadar uzak olduğunu ölçen tek bir sayıya ihtiyacımız vardır.

::: definition def:tst-statistic (Test istatistiği)
Verilerden hesaplanan ve $H_0$ altındaki örnekleme dağılımı bilinen bir istatistiğe **test istatistiği** denir. Büyük değerler ya da merkezden uzak değerler, $H_0$ aleyhine kanıt sayılır.
:::

Çay testinde test istatistiği, bulunan, önce süt konan fincanların sayısıdır. $H_0$ altındaki dağılımı, @prop:tst-tea önermesindeki dağılımdır. Büyük bir sayı $H_0$ aleyhine kanıttır ve 4, 8 fincanın verebileceği en güçlü kanıttır.

::: example ex:tst-coin-claim (Bir madenî para)
Bir arkadaşınız, bir madenî paranın yazıdan çok tura geldiğini söylüyor. Parayı 100 kez atıp turaları sayıyoruz. Parametre, turanın olasılığı $p$'dir. Hipotezler $H_0\colon p = 0.5$ ve $H_a\colon p > 0.5$'tir. Doğal bir test istatistiği tura sayısı ya da örneklem oranı $\hat{p}$'dir. $H_0$ altında tura sayısının dağılımı, $n = 100$ ve $p = 0.5$ olan [[binomial-distribution-school|binom dağılımıdır]].
:::

::: example ex:tst-school-claim (Bir geçme oranı)
Bir okul, öğrencilerinin %80'inin ulusal bir sınavı geçtiğini söylüyor. Bir muhabir oranın daha düşük olduğunu düşünüyor. Hipotezler $H_0\colon p = 0.8$ ve $H_a\colon p < 0.8$'dir. Burada $p$, okulun bütün öğrencilerinin geçme oranıdır. Muhabir öğrencilerden rastgele bir örneklem alır ve $\hat{p}$'yi hesaplar.
:::

Sıfır hipotezi her zaman parametrenin tek bir değerini belirtir, örneğin $p = 0.5$ ya da $p = 0.8$. Bu değer, testin ihtiyaç duyduğu örnekleme dağılımını verir. Alternatif hipotez genellikle pek çok değere izin verir.

::: pitfall
Hipotezler evren hakkındadır, hiçbir zaman örneklem hakkında değildir. “$H_0\colon \hat{p} = 0.5$” yanlıştır: $\hat{p}$'yi örneklemden sonra biliriz ve test edilecek bir şey yoktur. $H_0\colon p = 0.5$ yazın. Hipotezleri ayrıca verilere bakmadan önce seçin. Sonra seçerseniz veriler iki kez kullanılmış olur.
:::

::: check chk:tst-hypotheses
1. Bir fabrika, ampullerinin ortalama 1000 saat dayandığını söylüyor. Bir alıcı daha az dayandıklarını düşünüyor. $H_0$ ve $H_a$'yı yazın.
2. Her türden 3 tane olmak üzere altı fincan çay rastgele bir sırayla veriliyor ve tadımcı 3 fincan seçiyor. 3 fincanlık kaç küme vardır?
3. İkinci soruda, $H_0$ altında tadımcının önce süt konan 3 fincanın üçünü de bulma olasılığı nedir?
:::
