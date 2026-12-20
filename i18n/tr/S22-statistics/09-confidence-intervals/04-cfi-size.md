---
title: "Örneklem ne kadar büyük olmalı?"
source: content/S22-statistics/09-confidence-intervals/04-cfi-size.md
source_hash: "2699b247"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir anket başlamadan önce anketi hazırlayanlar istedikleri hata payını, sonra da örneklemin büyüklüğünü seçer. Daha büyük bir örneklem daha pahalıdır, bu yüzden yeterince büyük olan en küçük örneklemi isterler. Sorun şudur: hata payı $p$'ye bağlıdır ve $p$'yi henüz kimse bilmez.

## En büyük hata payı

::: lemma lem:cfi-quarter (İki parçanın çarpımı)
Her $p$ sayısı için $p(1 - p) \le \frac14$ olur ve eşitlik yalnızca $p = \frac12$ için sağlanır.
:::

::: proof
Tam kareye tamamlayın: $\frac14 - p(1 - p) = p^2 - p + \frac14 = \left(p - \frac12\right)^2$. Bir kare en az 0'dır ve yalnızca $p - \frac12 = 0$ olduğunda 0'dır.
:::

Demek ki her $p$ için $\sqrt{\frac{p(1 - p)}{n}} \le \sqrt{\frac{1}{4n}} = \frac{1}{2\sqrt{n}}$ olur. Hata payı $p = \frac12$ iken en büyüktür. $p = \frac12$ için yeterince büyük olan bir örneklem, her $p$ için yeterince büyüktür.

::: theorem thm:cfi-size (Bir örneklemin büyüklüğü)
$z^{*}$, $C$ düzeyi için kritik değer olsun, $m > 0$ olsun ve $n$ şu koşulu sağlasın:
$$ n \ge \left(\frac{z^{*}}{2m}\right)^2 , $$
O zaman 0 ile 1 arasındaki her $p$ için $z^{*}\sqrt{\frac{p(1 - p)}{n}} \le m$ olur. $p = \frac12$ için bu koşul aynı zamanda gereklidir.
:::

::: proof
@lem:cfi-quarter gereğince $z^{*}\sqrt{\frac{p(1 - p)}{n}} \le \frac{z^{*}}{2\sqrt{n}}$ olur. İki taraf da pozitif olduğu için $n \ge \left(\frac{z^{*}}{2m}\right)^2$ koşulundan $\sqrt{n} \ge \frac{z^{*}}{2m}$ elde ederiz. Böylece $\frac{z^{*}}{2\sqrt{n}} \le m$ olur. $p = \frac12$ için hata payı tam olarak $\frac{z^{*}}{2\sqrt{n}}$'dir ve $\frac{z^{*}}{2\sqrt{n}} \le m$ eşitsizliği yeniden $n \ge \left(\frac{z^{*}}{2m}\right)^2$ koşulunu verir.
:::

::: example ex:cfi-size-3 (3 puanlık hata payı)
%95 düzeyi ve $m = 0.03$ için $\left(\frac{1.96}{0.06}\right)^2 \approx 1067.1$ olur. Büyüklük, en az 1067.1 olan bir doğal sayı olmalıdır. Bu yüzden $n = 1068$ olan bir örneklem yeterlidir. Pek çok anketin yaklaşık 1000 kişiye sorması ve “$\pm$ 3 puan” bildirmesi bu yüzdendir.
:::

@fig:cfi-size içindeki resim, %1 ile %10 arasındaki hata payları için gereken büyüklüğü gösteriyor. Bölüm 8'deki karekök kuralına göre hata payını yarıya indirmek için dört kat büyük bir örneklem gerekir. %1'lik bir hata payı için 9604 kişi gerekir. %5'lik bir hata payı için yalnızca 385 kişi yeterlidir.

::: figure fig:cfi-size {fig=s22-cfi-size width=1}
%95'lik bir aralığın $m$ hata payı için, her $p$ değerinde gerektirdiği örneklem büyüklüğü. $m = \%1$ için 9604, $m = \%3$ için 1068 ve $m = \%5$ için 385'tir.
:::

::: example ex:cfi-size-99 (Daha yüksek bir düzey)
%99 düzeyi ve $m = 0.03$ için $\left(\frac{2.576}{0.06}\right)^2 \approx 1843.3$ olur, yani $n = 1844$. Daha yüksek düzey, %95'lik aralığa göre 776 kişi daha gerektirir.
:::

::: pitfall
@thm:cfi-size teoremindeki formül evrenin büyüklüğünü içermez. 20 000 kişilik bir kasaba ile 80 milyonluk bir ülke, 3 puanlık hata payı için aynı 1068 kişilik rastgele örneklemi gerektirir. Pek çok kişi ülkenin çok daha fazlasını gerektireceğini sanar.
:::

::: check chk:cfi-size
1. %95'lik bir hata payının en çok 2 puan olması için örneklem ne kadar büyük olmalıdır?
2. 2401 kişilik bir anket $\hat{p} = 0.5$ bildiriyor. Bu anketin %95'lik hata payını bulun.
3. $p = 0.3$ için $p(1 - p)$ değerini bulun ve bunun $\frac14$'ten küçük olduğunu kontrol edin.
:::
