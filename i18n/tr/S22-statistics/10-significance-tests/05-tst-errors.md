---
title: "İki tür hata"
source: content/S22-statistics/10-significance-tests/05-tst-errors.md
source_hash: "4bbfd1cc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir test bir kararla biter: $H_0$ reddedilir ya da reddedilmez. Bu karar iki biçimde yanlış olabilir. Jerzy Neyman ve Egon Pearson bu iki hatayı 1933'te adlandırdı.

## Birinci tür ve ikinci tür hata

::: definition def:tst-errors (İki tür hata)
$H_0$ doğruyken $H_0$'ı reddetmeye **birinci tür hata** (I. tip hata) denir. $H_0$ yanlışken $H_0$'ı korumaya **ikinci tür hata** (II. tip hata) denir.
:::

Dört durum bir tabloya sığar.

| | $H_0$ doğru | $H_0$ yanlış |
|---|---|---|
| $H_0$'ı reddederiz | birinci tür hata | doğru |
| $H_0$'ı koruruz | doğru | ikinci tür hata |

Bir mahkemede $H_0$, “yargılanan kişi masumdur” önermesidir. Birinci tür hata, masum bir kişiyi hapse gönderir. İkinci tür hata, suçlu bir kişinin serbest kalmasına yol açar. Mahkeme, suçun kuşkuya yer bırakmayacak biçimde kanıtlanmasını ister, çünkü birinci tür hatayı daha ağır sayar.

::: proposition prop:tst-type-one (Birinci tür hata olasılığı)
$H_0$ doğru olsun, test p-değeri $\alpha$'nın altında olduğunda $H_0$'ı reddetsin ve p-değeri, @prop:tst-two-sided önermesindeki gibi normal eğriden gelsin. O zaman büyük $n$ için birinci tür hata olasılığı $\alpha$'ya yakındır.
:::

::: proof
$H_a\colon p > p_0$ olan tek yönlü testi alalım; diğer durumlar benzerdir. $c$, $\Phi(c) = 1 - \alpha$ olan sayı olsun. $1 - \Phi(z)$ p-değeri, ancak ve ancak $\Phi(z) > \Phi(c)$ olduğunda, yani $\Phi$ artan olduğu için $z > c$ olduğunda $\alpha$'nın altındadır. @thm:tst-z-normal gereğince, $H_0$ altında $z > c$ olma olasılığı $1 - \Phi(c) = \alpha$'ya yakındır.
:::

Demek ki $\alpha$ düzeyi, önceden belirlenmiş birinci tür hata olasılığıdır. $\alpha = 0.05$ ve tek yönlü test için $c = 1.645$'tir. İki yönlü test için kesme noktası $|z| > 1.96$'dır.

## Testin gücü

İkinci tür hata olasılığını yalnızca $\alpha$ belirlemez. Bu olasılık, $H_0$'ın ne kadar yanlış olduğuna da bağlıdır: $p = 0.9$ olan bir madenî parayı yakalamak kolaydır, $p = 0.51$ olan bir parayı yakalamak zordur.

::: definition def:tst-power (Güç)
Parametre belli bir değerdeyken testin $H_0$'ı reddetme olasılığına, o değerde **testin gücü** denir. $H_0$'ın yanlış olduğu bir değer için güç, 1 eksi ikinci tür hata olasılığıdır.
:::

::: example ex:tst-power-coin (Bir madenî para için güç)
$H_0\colon p = 0.5$ hipotezini $H_a\colon p > 0.5$ hipotezine karşı, 100 atışla ve $\alpha = 0.05$ düzeyinde test edin. Test, $z > 1.645$ olduğunda, yani şu eşitsizlik sağlandığında $H_0$'ı reddeder:
$$ \hat{p} > 0.5 + 1.645 \cdot 0.05 \approx 0.582 . $$
Paranın $p = 0.6$ olduğunu varsayın. O zaman $\hat{p}$'nin merkezi 0.6, standart hatası $\sqrt{0.6 \cdot 0.4/100} \approx 0.049$ olur. $\hat{p} > 0.582$ olma olasılığı yaklaşık şudur:
$$ 1 - \Phi\left(\frac{0.582 - 0.6}{0.049}\right) = 1 - \Phi(-0.36) \approx 0.64 . $$
Demek ki $p = 0.6$ için güç yaklaşık 0.64'tür. İkinci tür hata olasılığı yaklaşık 0.36'dır: üç denemenin birinden fazlasında test, atışların %60'ında tura gelen bir parayı yakalayamaz.
:::

@fig:tst-power içindeki resim iki olasılığı alan olarak gösteriyor. 0.582 kesme noktasını $H_0$ ve $\alpha$ belirler. Güç, $p = 0.6$ eğrisinin altında kesme noktasının ötesinde kalan alandır.

::: figure fig:tst-power {fig=s22-tst-power width=1}
100 atış için $\hat{p}$'nin örnekleme dağılımları: $p = 0.5$ için (siyah) ve $p = 0.6$ için (renkli). Test, 0.582'nin sağında reddeder. $p = 0.5$ altında kesme noktasının ötesindeki gri alan 0.05'tir, yani birinci tür hata olasılığıdır. $p = 0.6$ altında kesme noktasının ötesindeki renkli alan 0.64'tür, yani güçtür.
:::

## Daha çok veri, daha çok güç

$n$ büyüdüğünde @thm:sdi-proportion gereğince @fig:tst-power içindeki iki eğri de daralır. Kesme noktası 0.5'e yaklaşır ve 0.6 eğrisi kesme noktasından uzaklaşır. Böylece güç artar. $n = 400$ için kesme noktası $0.5 + 1.645 \cdot 0.025 \approx 0.541$, $p = 0.6$ için standart hata $\sqrt{0.24/400} \approx 0.0245$ olur. Güç ise şudur:
$$ 1 - \Phi\left(\frac{0.541 - 0.6}{0.0245}\right) \approx 1 - \Phi(-2.40) \approx 0.99 . $$
@fig:tst-power-n içindeki resim gücü $n$'nin bir fonksiyonu olarak gösteriyor.

::: figure fig:tst-power-n {fig=s22-tst-power-n width=1}
Tura gelme olasılığının gerçek değeri 0.6 iken, $p = 0.5$ hipotezinin 0.05 düzeyindeki tek yönlü testinin gücü; $n$, 10 ile 400 atış arasında. Güç, 100 atış için 0.64, 200 atış için 0.89, 400 atış için 0.99'dur.
:::

Dikkatli bir planlayıcı, bir çalışmadan önce önemli olan en küçük etkiyi seçer ve bu etki için yüksek bir güç, çoğunlukla 0.8 ya da 0.9 veren $n$'yi bulur. Gücü düşük bir çalışma, var olan bir etkiyi çoğu zaman bulamaz. O çalışmanın “anlamlı değil” sonucu da pek az şey söyler.

::: pitfall
$\alpha$'yı düşünmeden küçültmeyin. Daha küçük bir $\alpha$ kesme noktasını daha öteye taşır. Böylece birinci tür hata olasılığını azaltır ama ikinci tür hata olasılığını artırır. Sabit bir $n$ için bir hatanın olasılığı azalırsa ötekininki artar. İkisini birden yalnızca daha çok veri azaltır.
:::

::: check chk:tst-errors
1. Yeni bir ilaç, $H_0$: “ilacın etkisi yoktur” ile test ediliyor. Birinci tür hatayı ve ikinci tür hatayı sözcüklerle anlatın.
2. @ex:tst-power-coin örneğinde $p = 0.65$ için gücü bulun.
3. Hangi değişiklik gücü artırır: daha büyük bir $n$, daha küçük bir $\alpha$ ya da 0.5'e daha yakın bir gerçek $p$?
:::
