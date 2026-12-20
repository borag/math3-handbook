---
title: Üçgen sistemler
source: content/C3-numerical-linear-algebra/02-backward-stability/06-bks-triangular.md
source_hash: "8b56278b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Yerine koyma, her doğrudan çözücünün son adımıdır: LU, Cholesky ve QR ayrışımlarının hepsi bir ya da iki üçgen sistemle biter. C1, ileri yerine koymanın en güçlü anlamda geriye doğru kararlı olduğunu ispatladı (@thm:dls-triangular-backward): alt üçgen bir $T$ için hesaplanan $\hat{x}$ şunu sağlar:
$$ (T + \Delta T) \hat{x} = b , \qquad \lvert \Delta T \rvert \le \gamma_n \lvert T \rvert , $$ {#eq:bks-triangular-backward}
ve aynısı geriye doğru yerine koyma için de geçerlidir. @sec:bks-backward-error içindeki dille, $\omega_{\lvert T \rvert, 0}(\hat{x}) \le \gamma_n$. $\Delta T$ değişimi her elemana göre bağıldır ve $b$ hiç değişmez.

## İleri hata

Bileşen bazında bir geri hata, Bölüm 1'deki bileşen bazında koşul sayılarını gerektirir (@def:cond-skeel). $\Delta b = 0$ olduğunda @eq:cond-componentwise-bound içindeki 2 çarpanı kaybolur.

::: proposition prop:bks-triangular-componentwise (Yerine koymanın ileri hatası) {lean="none: the rounding model is an assumption about the hardware, as in A2"}
$T$, $n$ mertebesinde tersinir bir üçgen matris olsun ve $\hat{x}$, $Tx = b$ sisteminin standart model altında yerine koyma ile hesaplanan çözümü olsun. $\gamma_n \operatorname{cond}(T) < 1$ ise şu eşitsizlik geçerlidir:
$$ \frac{\lVert x - \hat{x} \rVert_\infty}{\lVert x \rVert_\infty} \le \frac{\gamma_n \operatorname{cond}(T, x)}{1 - \gamma_n \operatorname{cond}(T)} . $$ {#eq:bks-triangular-forward}
:::

::: proof
@eq:bks-triangular-backward ile $T \hat{x} = b - \Delta T \hat{x} = T x - \Delta T \hat{x}$ olur, yani $x - \hat{x} = T^{-1} \Delta T \, \hat{x}$. Eleman eleman modül alın ve $\lvert \hat{x} \rvert \le \lvert x \rvert + \lvert x - \hat{x} \rvert$ eşitsizliğini kullanın:
$$ \lvert x - \hat{x} \rvert \le \gamma_n \lvert T^{-1} \rvert \, \lvert T \rvert \, \lvert x \rvert + \gamma_n \lvert T^{-1} \rvert \, \lvert T \rvert \, \lvert x - \hat{x} \rvert . $$
Monoton olan $\infty$-normunu alın. Bu, $\lVert x - \hat{x} \rVert_\infty \le \gamma_n \operatorname{cond}(T, x) \lVert x \rVert_\infty + \gamma_n \operatorname{cond}(T) \lVert x - \hat{x} \rVert_\infty$ verir. $\lVert x - \hat{x} \rVert_\infty$ için çözün.
:::

## $\kappa$'nın öngördüğünden daha doğru

@eq:bks-triangular-forward sınırı, $\kappa_\infty(T)$'nin çok altında kalabilen $\operatorname{cond}(T, x)$ değerini içerir. O zaman yerine koyma, norm bazında $\kappa_\infty(T) u$ kuralının öngördüğünden çok daha doğrudur. N. Higham, bunun uygulamada sık görüldüğünü gösterdi [@higham2002, Bölüm 8]. Bu, pivotlamalı bazı ayrışımların üçgen çarpanları için geçerlidir; örneğin sütun pivotlamalı QR'nin $R$ çarpanı ya da tam pivotlamalı Cholesky'nin çarpanı. Bunlarda $\kappa(T)$ çok büyük olsa bile $\operatorname{cond}(T, x)$ çoğu zaman küçüktür.

`TestTriangular` testi bu etkiyi, elemanları bağımsız normal dağılımlı alt üçgen matrislerle gösterir. Bu matrisler kötü koşulludur ve koşulları $n$ ile hızla büyür. Test her $n$ için $\kappa_\infty(L)$, $\operatorname{cond}(L)$ ve $\operatorname{cond}(L, x)$ değerlerini 512 bitlik aritmetikte bir ters ile hesaplar. Ayrıca çift duyarlıkta ileri yerine koymanın bağıl hatasını hesaplar.

| $n$ | $\kappa_\infty(L)$ | $\operatorname{cond}(L)$ | $\operatorname{cond}(L, x)$ | hata |
| --- | --- | --- | --- | --- |
| 10 | $1.77 \cdot 10^3$ | 413 | 13.8 | $2.46u$ |
| 20 | $5.19 \cdot 10^{11}$ | $6.92 \cdot 10^9$ | 36.7 | $2.86u$ |
| 40 | $1.81 \cdot 10^{12}$ | $6.58 \cdot 10^{10}$ | 214 | $24.9u$ |
| 60 | $6.89 \cdot 10^{19}$ | $2.50 \cdot 10^{18}$ | 133 | $13.2u$ |

$n = 60$ için norm bazında kural hiç doğru basamak öngörmez, çünkü $\kappa_\infty(L) u \approx 7600$. Oysa hata $13.2u$'dur; bu, $\operatorname{cond}(L, x) u$ değerinin yaklaşık $10^{-1}$ katıdır. $n \le 40$ için @eq:bks-triangular-forward sınırı geçerlidir ve test onu kontrol eder. $n = 60$ için geçerli değildir, çünkü $\gamma_{60} \operatorname{cond}(L) \approx 1.7 \cdot 10^4$. Payı olan $\gamma_n \operatorname{cond}(L, x) \approx 8 \cdot 10^3 u$ ise bu testte hata için hâlâ bir üst kestirimdir.

Ders, üçgen sistemlerin ötesine geçer. Norm bazında koşul sayısı, verinin en kötü değişimini anlatır. Yerine koyma böyle bir değişim yapmaz, çünkü geri hatası bileşen bazındadır. Bu yüzden onun için doğru koşul sayısı bileşen bazında olandır.

::: check chk:bks-triangular
1. $T$'nin satırları $(1, 0)$ ve $(10^6, 1)$ olsun. $\kappa_\infty(T)$, $\operatorname{cond}(T)$ ve $x = (1, -10^6)$ için $\operatorname{cond}(T, x)$ değerlerini hesaplayın.
2. @eq:bks-triangular-forward neden 2 çarpanını içermez, @eq:cond-componentwise-bound ise içerir?
3. Tabloda hangi $n$ değerleri için @prop:bks-triangular-componentwise bir sınır verir ve bu sınır sağlanır mı?
:::
