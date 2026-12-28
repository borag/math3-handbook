---
title: Özet
source: content/S22-statistics/10-significance-tests/summary.md
source_hash: "7266af9a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1. Bir test, yalnızca şansın etkili olduğunu söyleyen bir sıfır hipotezi $H_0$ ile ve bir alternatif $H_a$ ile başlar. İkisi de evren hakkındadır ve ikisi de veriyi görmeden önce belirlenir.
2. Test istatistiği, verinin $H_0$'ın öngördüğünden ne kadar uzak olduğunu ölçer. 8 fincanlı çay testinde rastgele seçen bir kişi, önce sütün konduğu 4 fincanın hepsini $\frac{1}{70}$ olasılıkla bulur.
3. p-değeri, sıfır hipotezi doğruysa bizimki kadar ya da bizimkinden daha uç bir sonuç elde etme olasılığıdır. $H_0$'ın doğru olma olasılığı değildir.
4. Bir sonucun p-değeri $\alpha$'dan küçükse sonuç $\alpha$ düzeyinde istatistiksel olarak anlamlıdır. Her zamanki 0.05 düzeyi, Fisher'a kadar giden bir alışkanlıktır.
5. Bir oran için $z = \frac{\hat{p} - p_0}{\sqrt{p_0(1 - p_0)/n}}$; bir ortalama için $z = \frac{\bar{x} - \mu_0}{s/\sqrt{n}}$ olur. Büyük $n$ için p-değeri, tek yönlü testte $1 - \Phi(z)$ ya da $\Phi(z)$, iki yönlü testte $2\bigl(1 - \Phi(|z|)\bigr)$ olur.
6. %5 düzeyinde iki yönlü bir test, $\mu_0$ değerini ancak ve ancak $\mu_0$, %95'lik $\bar{x} \pm 1.96\operatorname{SE}$ aralığının dışındaysa reddeder. Bir oran için uyuşma yaklaşıktır, tam değildir.
7. Birinci tür hata doğru bir $H_0$'ı reddeder ve olasılığı $\alpha$'dır. İkinci tür hata yanlış bir $H_0$'ı korur. Testin gücü, parametrenin verilen bir değerinde $H_0$'ı reddetme olasılığıdır ve $n$ ile birlikte artar.
8. Yeterince büyük bir örneklemde çok küçük bir fark bile anlamlı çıkar. Bir etkinin büyüklüğünü bir güven aralığıyla bildirin.
9. Düzeyi $\alpha$ olan $k$ bağımsız testte her $H_0$ doğruysa en az bir anlamlı sonuç çıkma olasılığı $1 - (1 - \alpha)^k$'dır. 0.05 düzeyinde 20 test için bu yaklaşık 0.64'tür.
10. Bir test yalnızca şans hatasını ölçer. Yanlı bir örneklemi düzeltmez ve bir farkın nedenini bulmaz.

## Semboller

| Sembol | Anlam | Kısım |
|---|---|---|
| $H_0$ | bir testin sıfır hipotezi | @sec:tst-hypotheses |
| $H_a$ | bir testin alternatif hipotezi | @sec:tst-hypotheses |
| $\alpha$ | bir testin anlamlılık düzeyi | @sec:tst-pvalue |
