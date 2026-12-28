---
title: Çözümler
source: content/S22-statistics/10-significance-tests/solutions.md
source_hash: "566c3289"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:tst-hypotheses
1. $H_0\colon \mu = 1000$ ve $H_a\colon \mu < 1000$. Burada $\mu$, fabrikanın bütün ampullerinin ortalama ömrüdür.
2. $\binom{6}{3} = 20$.
3. 3 fincanlık kümelerden yalnızca biri doğrudur, bu yüzden olasılık $\frac{1}{20} = 0.05$'tir.
:::

::: answer chk:tst-pvalue
1. Sıfır hipotezi doğru olsaydı, gözlenen sonuç kadar ya da ondan daha uç bir sonuç 1000 denemede yaklaşık 2 kez çıkardı.
2. Hayır. $\frac{1}{70} \approx 0.014$ olan p-değeri 0.01'in altında değildir.
3. p-değeri, $H_0$'ın doğru olduğu varsayımıyla hesaplanır. $H_0$'ın ya da $H_a$'nın olasılığı değildir.
:::

::: answer chk:tst-proportion
1. $\hat{p} = 0.56$ ve $H_0$ altında standart hata $\sqrt{0.25/400} = 0.025$'tir, bu yüzden $z = \frac{0.06}{0.025} = 2.4$.
2. Tek yönlü: $1 - \Phi(2.4) \approx 0.008$. İki yönlü: yaklaşık 0.016.
3. p-değeri, $H_0$ doğruymuş gibi hesaplanan bir olasılıktır. $H_0$ altında standart hata $\sqrt{p_0(1 - p_0)/n}$'dir.
:::

::: answer chk:tst-mean
1. $\operatorname{SE} = \frac{1.0}{10} = 0.1$ ve $z = \frac{6.8 - 7}{0.1} = -2$. İki yönlü p-değeri $2\bigl(1 - \Phi(2)\bigr) \approx 0.046$'dır ve %5 düzeyinde anlamlıdır.
2. 12 ve 14.6 değerleri aralığın dışındadır, bu yüzden reddedilir. 13 değeri aralığın içindedir, bu yüzden reddedilmez.
3. Aralık, $\bar{x}$'in her iki yanındaki değerleri dışarıda bırakır. Tek yönlü bir test yalnızca bir yanda reddeder, bu yüzden aralıkla değil, tek yönlü bir sınırla uyuşur.
:::

::: answer chk:tst-errors
1. Birinci tür hata: ilacın etkisi yokken çalışıyor diye karar veririz. İkinci tür hata: ilaç çalışırken etkisi yok diye karar veririz.
2. $p = 0.65$ için standart hata $\sqrt{0.65 \cdot 0.35/100} \approx 0.0477$'dir. Testin gücü $1 - \Phi\left(\frac{0.582 - 0.65}{0.0477}\right) = 1 - \Phi(-1.42) \approx 0.92$'dir.
3. Yalnızca daha büyük bir $n$. Daha küçük bir $\alpha$ kesme noktasını dışarı iter, 0.5'e daha yakın bir $p$ ise eğriyi kesme noktasına doğru öteler. İkisi de gücü düşürür.
:::

::: answer chk:tst-important
1. $0.001 < 0.05$ olduğu için anlamlıdır. Önemli değildir: 100 puanın 0.3 puanı çok küçük bir farktır. Büyük örneklem küçük bir farkı anlamlı yapar.
2. $1 - 0.95^{10} \approx 0.40$.
3. Bir aralık, etkinin büyüklüğünü ve bu konudaki belirsizliği gösterir. p-değeri ise yalnızca $H_0$'a karşı kanıtın ne kadar güçlü olduğunu gösterir.
:::

## Alıştırmalar

::: solution exr:tst-state
(a) $H_0\colon p = \frac16$, $H_a\colon p > \frac16$, tek yönlü. (b) $H_0\colon \mu = 165$, $H_a\colon \mu \neq 165$, iki yönlü. (c) $H_0\colon p = 0.5$, $H_a\colon p < 0.5$, tek yönlü.
:::

::: solution exr:tst-read-p
(a) Doğru: p-değeri böyle okunur. (b) Yanlış: p-değeri $H_0$'ın olasılığı değildir. (c) Yanlış, çünkü $0.08 > 0.05$. (d) Doğru, çünkü $0.08 < 0.10$.
:::

::: solution exr:tst-z-compute
$\hat{p} = \frac{315}{900} = 0.35$ ve $H_0$ altında standart hata $\sqrt{0.4 \cdot 0.6/900} \approx 0.0163$'tür. Böylece $z = \frac{0.35 - 0.40}{0.0163} \approx -3.06$.
:::

::: solution exr:tst-sides-p
Tek yönlü: $1 - \Phi(1.5) \approx 0.067$. İki yönlü: yaklaşık 0.134. İkisi de 0.05'in altında değildir.
:::

::: solution exr:tst-level-decide
0.05 düzeyinde: 0.003 ve 0.04. 0.01 düzeyinde: yalnızca 0.003.
:::

::: solution exr:tst-errors-name
Birinci tür hata, yangın yokken çalan alarmdır. İkinci tür hata, yangın sırasındaki sessizliktir. İkinci tür hata daha kötüdür, çünkü can kaybına yol açabilir. Bu yüzden alarmlar kolayca çalacak biçimde yapılır.
:::

::: solution exr:tst-tea-six
20 kümeden $\binom{3}{k}\binom{3}{3 - k}$ = 1, 9, 9, 1 tanesinde $k$ fincan bulunur, bu yüzden olasılıklar 0.05, 0.45, 0.45 ve 0.05'tir. En iyi sonucun, yani 3'ünün de bulunmasının p-değeri $\frac{1}{20} = 0.05$'tir ve bu 0.05'in altında değildir. Bu yüzden bu tasarım %5 düzeyinde hiçbir zaman anlamlı bir sonuç veremez.
:::

::: solution exr:tst-dice
$\hat{p} = 0.2$ ve $H_0$ altında standart hata $\sqrt{\frac16 \cdot \frac56/600} \approx 0.0152$'dir. Böylece $z = \frac{0.2 - 0.1667}{0.0152} \approx 2.19$ ve p-değeri $1 - \Phi(2.19) \approx 0.014$'tür. 0.05 düzeyinde, altı gelme sayısı hilesiz bir zardan beklenene göre anlamlı biçimde fazladır.
:::

::: solution exr:tst-mean-test
$\operatorname{SE} = \frac{8}{10} = 0.8$ ve $z = \frac{52.1 - 50}{0.8} \approx 2.63$. İki yönlü p-değeri $2\bigl(1 - \Phi(2.63)\bigr) \approx 0.009$'dur. Veriler $\mu = 50$ iddiasını %5 ve %1 düzeyinde reddeder. Piller iddia edilenden daha uzun dayanıyor.
:::

::: solution exr:tst-interval-test
3.0 ve 5.0 değerleri aralığın dışındadır ve reddedilir. 3.5 ve 4.0 değerleri içeridedir ve reddedilmez.
:::

::: solution exr:tst-restate
Bir örnek cümle: $H_0$ doğruysa, p-değeri verilerin $H_0$'dan bizimki kadar ya da daha uzak çıkmasını ne sıklıkla göreceğimizi gösterir. (a) p-değeri yalnızca şansın etkili olduğunu varsayar. Bu varsayımın olasılığı değildir. (b) Büyük bir p-değeri yalnızca verilerin $H_0$'a uyduğunu gösterir. Parametrenin başka değerleri de uyabilir.
:::

::: solution exr:tst-power-200
$H_0$ altında standart hata $\sqrt{0.25/200} \approx 0.0354$'tür, bu yüzden kesme noktası $0.5 + 1.645 \cdot 0.0354 \approx 0.558$'dir. $p = 0.6$ için standart hata $\sqrt{0.24/200} \approx 0.0346$'dır. Testin gücü $1 - \Phi\left(\frac{0.558 - 0.6}{0.0346}\right) = 1 - \Phi(-1.21) \approx 0.89$'dur, şekildeki gibi.
:::

::: solution exr:tst-many-10
$1 - 0.95^{10} \approx 0.40$. Her test için düzey 0.005 alınırsa $1 - 0.995^{10} \approx 0.049$.
:::

::: solution exr:tst-big-n
100 atış için standart hata 0.05'tir, bu yüzden $z = 0.2$ ve p-değeri yaklaşık 0.84'tür. 10 000 atış için standart hata 0.005'tir, bu yüzden $z = 2$ ve p-değeri yaklaşık 0.046'dır. Aynı 0.01 farkı küçük bir örneklemde şanstır, büyük bir örneklemde ise anlamlıdır, çünkü standart hata $\frac{1}{\sqrt{n}}$ gibi küçülür.
:::

::: solution exr:tst-t-small
$\bar{x} = 498$ ve $0, 4, -1, -3, 0$ sapmaları $s = \sqrt{26/4} \approx 2.55$ verir. Böylece $\operatorname{SE} \approx 1.14$ ve $t = \frac{498 - 500}{1.14} \approx -1.75$. $|t| < 2.776$ olduğu için test %5 düzeyinde anlamlı değildir.
:::

::: hint exr:tst-duality-level
@thm:tst-duality ispatını izleyin. Test, $2\bigl(1 - \Phi(|z|)\bigr) < 1 - C$ olduğunda, yani $\Phi(|z|) > \frac{1 + C}{2} = \Phi(z^{*})$ olduğunda anlamlıdır.
:::

::: hint exr:tst-half
$z > 0$ için iki yönlü p-değeri, @prop:tst-two-sided gereğince $2\bigl(1 - \Phi(z)\bigr)$'dir. $z < 0$ için $1 - \Phi(z)$ tek yönlü p-değeri $\frac12$'den büyüktür.
:::

::: hint exr:tst-tea-general
$m$ fincanlık $\binom{2m}{m}$ kümenin her birinin olasılığı aynıdır ve yalnızca biri doğrudur. O zaman $\binom{8}{4} = 70$ ve $\binom{10}{5} = 252$.
:::

::: hint exr:tst-bonferroni
$A_i$, $i$. testin anlamlı çıkması olayı olsun. $k$ üzerinden tümevarımla $P(A_1 \text{ veya } \cdots \text{ veya } A_k) \le P(A_1) + \cdots + P(A_k)$ olduğunu gösterin.
:::

::: hint exr:tst-power-grow
Test, $\hat{p} > 0.5 + 1.645\sqrt{0.25/n}$ olduğunda reddeder. Merkezi 0.6, standart hatayı $\sqrt{0.24/n}$ alarak standartlaştırın. $1.645 \cdot 0.5 = 0.8225$ olduğuna ve $w$, $-\infty$'a giderken $\Phi(w)$'nin 0'a gittiğine dikkat edin.
:::
