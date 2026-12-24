---
title: Özet
source: content/S22-statistics/09-confidence-intervals/summary.md
source_hash: "b5a4918a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1. Nokta tahmini, bir parametreyi tahmin eden tek bir sayıdır. %95 düzeyinde hata payı $1.96\operatorname{SE}$ değeridir ve bir tahmin “tahmin $\pm$ hata payı” biçiminde bildirilir.
2. Bir istatistiğin beklenen değeri parametreye eşitse bu istatistik yansız tahmindir. $\hat{p}$, $\bar{x}$ ve böleni $n - 1$ olan $s^2$ yansızdır; $s$ yansız değildir.
3. Hata payı yalnızca rastgele bir örneklemin şans hatasını kapsar. Yanlılığı kapsamaz.
4. $x$'in $p$'ye uzaklığı, ancak ve ancak $p$'nin $x$'e uzaklığı en fazla $m$ ise en fazla $m$'dir. Bu yüzden $\hat{p}$ bütün örneklemlerin %95'inde $p$'ye en fazla $1.96\operatorname{SE}$ uzaklıktaysa, $\hat{p} \pm 1.96\operatorname{SE}$ aralığı bütün örneklemlerin %95'inde $p$'yi içerir.
5. Güven aralığı, bütün örneklemlerin bilinen bir $C$ oranında parametreyi içeren bir aralık veren bir yöntemden gelir. $C$ değerine güven düzeyi denir.
6. Bir oran için %95'lik aralık $\hat{p} \pm 1.96\sqrt{\frac{\hat{p}(1 - \hat{p})}{n}}$ ifadesidir. En az 10 başarı ve 10 başarısızlık gerekir.
7. “%95 güvenle” demek, yöntem hakkında bir cümledir. Hesaplanmış tek bir aralık ya $p$'yi içerir ya da içermez. Aralık, bir sonraki örneklem hakkında kesin bir şey söylemez.
8. $z^{*}$ kritik değeri için $-z^{*}$ ile $z^{*}$ arasındaki alan $C$'dir: %90 için 1.645, %95 için 1.960, %99 için 2.576. Daha yüksek düzey daha uzun bir aralık verir.
9. $p(1 - p) \le \frac14$ olduğundan $n \ge \left(\frac{z^{*}}{2m}\right)^2$ her $p$ için en fazla $m$ olan bir hata payı verir. %95 düzeyi ve 3 puan için $n = 1068$.
10. Bir ortalama için aralık, büyük örneklemlerde $\bar{x} \pm z^{*}\frac{s}{\sqrt{n}}$ ifadesidir. Normal bir evrenden gelen küçük örneklemlerde $n - 1$ serbestlik dereceli $t^{*}$ kullanın.
11. Bağımsız örneklemlerde varyanslar toplanır, bu yüzden $\operatorname{SE}(\hat{p}_1 - \hat{p}_2) = \sqrt{\frac{p_1(1 - p_1)}{n_1} + \frac{p_2(1 - p_2)}{n_2}}$ olur. İki oranı, iki aralığın üst üste binmesine bakarak değil, farkın aralığıyla karşılaştırın.

## Semboller

| Sembol | Anlam | Kısım |
|---|---|---|
| $z^{*}$ | $C$ düzeyi için kritik değer; standart normal eğrinin altında, kendisiyle negatifi arasındaki alan $C$'dir | @sec:cfi-meaning |
| $t^{*}$ | $C$ düzeyi için $t$ dağılımının kritik değeri | @sec:cfi-mean |
