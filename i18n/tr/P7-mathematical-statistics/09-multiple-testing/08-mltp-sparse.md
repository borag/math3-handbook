---
title: Az sayıda ve zayıf etkiler
source: content/P7-mathematical-statistics/09-multiple-testing/08-mltp-sparse.md
source_hash: "c156e7ac"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

*Hangi* hipotezlerin yanlış olduğunu sormadan önce, aralarında yanlış olan var mı diye sorabiliriz.

## Bilinmeyen bir yerdeki tek bir etki

$X_1, \ldots, X_m$ bağımsız ve varyansı $1$ olan normal değişkenler olsun. $H_0$ altında bütün ortalamalar $0$'dır. $H_j$ altında $X_j$'nin ortalaması
$$ a = \sqrt{2 r \ln m} , \qquad r > 0 , $$ {#eq:mltp-signal}
ve bütün öteki ortalamalar $0$'dır. $j$ yeri bilinmez. $m$ standart normal değişkenin en büyüğü $\sqrt{2 \ln m}$'ye yakındır. *Maksimum testi*, $\max_i X_i \ge c_m$ ise $H_0$'ı reddeder; burada $c_m$, düzeyi tam olarak $\alpha$ yapan sayıdır.

::: proposition prop:mltp-max-test (Tek bir etki: maksimum yeter) {lean="none: not in Mathlib"}
$0 < \alpha < 1$ ve $m \to \infty$ olsun.

1. $r > 1$ ise maksimum testinin gücü her $j$ yeri için $1$'e gider.
2. $r < 1$ ise öyle $\varepsilon_m \to 0$ sayıları vardır ki $\alpha$ düzeyindeki her testin $m$ yer üzerinden ortalama gücü en çok $\alpha + \varepsilon_m$'dir.
:::

::: proof
$x = \sqrt{2 \ln m}$ olsun, dolayısıyla $a = \sqrt{r} \, x$ ve $m = e^{x^2 / 2}$'dir. $\varphi_0$, $N(0, 1)$'in yoğunluğu olsun ve $m \ge 2$ olduğunu varsayın.

*Madde 1.* Birleşim sınırı gereğince $\alpha \le m \, (1 - \Phi(c_m))$'dir. @prop:brown-gaussian-tail gereğince
$$ 1 - \Phi(x) \le \frac{\varphi_0(x)}{x} = \frac{1}{m \sqrt{2 \pi} \, x} , $$
olur ve büyük $m$ için bu $\frac{\alpha}{m}$'den küçüktür. Demek ki büyük $m$ için $c_m \le x$'tir. $H_j$ altındaki güç en az $P(X_j \ge x) = \Phi(a - x) = \Phi((\sqrt r - 1) \, x) \to 1$'dir.

*Madde 2.* $H_0$ altında $H_j$'nin olabilirlik oranı $L_j = \exp(a X_j - \frac{a^2}{2})$'dir. $L = \frac1m \sum_j L_j$ olsun ve $\phi$, $E_0 \phi \le \alpha$ olan bir test olsun. Ortalama gücü şudur:
$$ \frac1m \sum_j E_j \phi = E_0 [\phi L] \le \alpha + E_0 \lvert L - 1 \rvert . $$
$E_0 \lvert L - 1 \rvert \to 0$ olduğunu gösteririz. $L$'nin varyansı nadir bir olay yüzünden büyük olabilir ve bu olayı keseriz. $\tilde L = \frac1m \sum_j L_j \, \mathbf{1}\{X_j \le x\}$ olsun. Yoğunluğu $L_j \varphi_0$ olan bir değişkenin dağılımı $N(a, 1)$'dir. Demek ki
$$ b_m = E_0 \tilde L = \Phi(x - a) = \Phi((1 - \sqrt r) \, x) \to 1 . $$
olur. $0 \le \tilde L \le L$ ve $E_0 L = 1$ olduğundan şunu elde ederiz:
$$ E_0 \lvert L - 1 \rvert \le E_0 (L - \tilde L) + E_0 \lvert \tilde L - b_m \rvert + (1 - b_m) \le 2 (1 - b_m) + \sqrt{\operatorname{Var}_0 \tilde L} . $$
$\tilde L$'nin terimleri bağımsızdır ve $L_j^2 = e^{a^2} \exp(2 a X_j - 2 a^2)$'dir. Bu yüzden şu sağlanır:
$$ \operatorname{Var}_0 \tilde L \le \frac1m \, E_0 \big[ L_1^2 \, \mathbf{1}\{X_1 \le x\} \big] = \frac{e^{a^2}}{m} \, \Phi(x - 2a) . $$
Burada $\frac{e^{a^2}}{m} = m^{2 r - 1}$'dir. $r \le \frac14$ için sınır en çok $m^{-1/2}$'dir. $\frac14 < r < 1$ için $y = 2a - x = (2 \sqrt r - 1) \, x > 0$ olsun. @prop:brown-gaussian-tail gereğince şu sağlanır:
$$ m^{2r - 1} \, \Phi(-y) \le \frac{m^{2r - 1} \, m^{-(2 \sqrt r - 1)^2}}{\sqrt{2 \pi} \, y} = \frac{m^{-2 (1 - \sqrt r)^2}}{\sqrt{2 \pi} \, y} \to 0 . $$
:::

Yerler üzerindeki en küçük güç, en çok ortalama güç kadardır. Demek ki $r < 1$ için hiçbir testin gücü bütün yerlerde birden $\alpha + \varepsilon_m$'nin üstünde olamaz.

Limite yavaş yaklaşılır. $\alpha = 0.05$ ve $m = 10^6$ için maksimum testinin gücü $r = 0.5$ için $0.102$, $r = 1.5$ için $0.874$'tür.

## Birçok zayıf etki

Şimdi, $\frac12 < \beta < 1$ olan bir üsle, yaklaşık $m^{1 - \beta}$ etki bulunsun. $H_0$ altında bütün $X_i$'ler bağımsızdır ve dağılımları $N(0, 1)$'dir. $H_1$ altında bağımsızdırlar ve @eq:mltp-signal içindeki $a$ ile her birinin dağılımı $(1 - m^{-\beta}) \, N(0, 1) + m^{-\beta} N(a, 1)$'dir.

::: theorem thm:mltp-boundary (Saptama sınırı, [@donohojin2004] kaynağından, yalnızca ifade) {lean="none: stated here without a proof"}
Şunu alalım:
$$ \rho(\beta) = \begin{cases} \beta - \frac12 & \text{şunun için: } \frac12 < \beta \le \frac34 , \\ (1 - \sqrt{1 - \beta})^2 & \text{şunun için: } \frac34 < \beta < 1 . \end{cases} $$ {#eq:mltp-boundary}
$r > \rho(\beta)$ ise, iki hata olasılığının toplamı $0$'a giden testler vardır. $r < \rho(\beta)$ ise bu toplam her test dizisi için $1$'e gider.
:::

David Donoho ve Jiashun Jin bu sınırı Yuri Ingster'a atfeder [@donohojin2004]. Makalelerine göre maksimum testi yalnızca $r > (1 - \sqrt{1 - \beta})^2$ için işe yarar. Demek ki $\beta < \frac34$ için, başka testlerin başarılı olduğu bir bölgeyi kaçırır (@fig:mltp-boundary).

::: figure fig:mltp-boundary {fig=p7-mltp-boundary width=0.75}
@eq:mltp-boundary saptama sınırı (düz çizgi). Altındaki boyalı bölgede hiçbir test etkileri bulmaz. Onunla $(1 - \sqrt{1 - \beta})^2$ kesikli çizgisi arasında maksimum testi başarısız olur, ama yüksek eleştiri istatistiği başarılı olur.
:::

Sınırın üstündeki bütün bölgede başarılı olan ve $r$ ile $\beta$'ya ihtiyaç duymayan istatistik, **yüksek eleştiri istatistiği**dir (higher criticism) [@donohojin2004]. Küçük p-değerlerinin sayısını, bütün kesim noktalarında birlikte, ortalamasıyla karşılaştırır:
$$ \mathrm{HC}^* = \max_{i \, : \, 0 < p_{(i)} \le 1/2} \ \frac{\sqrt m \, \big( \frac{i}{m} - p_{(i)} \big)}{\sqrt{p_{(i)} (1 - p_{(i)})}} . $$ {#eq:mltp-criticism}
Büyük değerler $H_0$ aleyhinedir. On beş p-değeri için $\mathrm{HC}^* = 25.8$'dir. Bu, en küçük p-değerinin terimidir. @exr:mltp-criticism alıştırmasındaki test, $\ln m$'nin, burada $2.7$'nin, üstünde reddeder ve sınıra ulaşır; bağımsız p-değerlerine ihtiyaç duyar. Ama etkilerin var olduğunu bilmek, hangileri olduğunu söyleyebilmekten daha azdır.

::: check chk:mltp-sparse
1. $m = 10^6$ ve $r = 1$ için $a$'yı hesaplayın. $10^6$ standart normal değişkenden ortalama olarak kaçı onu aşar?
2. $\beta = 0.6$ için, yüksek eleştiri istatistiğinin işe yaradığı ve maksimum testinin yaramadığı $r$ değerlerini bulun.
3. $0.05$ düzeyindeki $250$ bağımsız testin $11$'i reddediyor. @eq:mltp-criticism içindeki terimi $p_{(11)} = 0.05$ ile hesaplayın. Bu ne söyler?
:::
