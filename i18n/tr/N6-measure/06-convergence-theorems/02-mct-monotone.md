---
title: Monoton yakınsaklık teoremi
source: content/N6-measure/06-convergence-theorems/02-mct-monotone.md
source_hash: "c29d3b5e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Fonksiyonların arttığı bir örnekle başlayalım. $(0, 1]$ üzerinde $f(x) = x^{-1/2}$ olsun ve onu $n$ yüksekliğinde kesin: $f_n = \min(f, n)$. @fig:mct-monotone, $f_1, \dots, f_4$ fonksiyonlarının yükselerek $f$ altındaki alanı doldurduğunu gösteriyor.

::: figure fig:mct-monotone {fig=n6-mct-monotone width=0.8}
$(0, 1]$ üzerinde $f(x) = x^{-1/2}$ fonksiyonu (kesikli çizgi) ve $n = 1, 2, 3, 4$ için kesilmiş hâlleri $f_n = \min(f, n)$. Kesilmiş $f_n$ fonksiyonunun $(0, n^{-2})$ üzerinde $n$ yüksekliğinde düz bir tepesi vardır ve $[n^{-2}, 1]$ üzerinde $f$ ile aynıdır. Alanı $2 - \frac1n$ olur ve alanlar $f$ altındaki alan olan $2$'ye yükselir.
:::

$f_n$ fonksiyonunun düz tepesinin alanı $n \cdot n^{-2} = \frac1n$, geri kalanın alanı ise $\int_{n^{-2}}^{1} x^{-1/2} \, dx = 2 - \frac2n$ olur. Yani $\int f_n = 2 - \frac1n$. Limit olan $2$, $f$ fonksiyonunun has olmayan Riemann integralidir ve aşağıdaki teorem bunun aynı zamanda $\int f \, dm$ olduğunu söyler.

## Teorem

::: theorem thm:mct-monotone (Monoton yakınsaklık teoremi)
$f_1, f_2, \dots$, $f_1 \le f_2 \le \cdots$ olacak biçimde $X \to [0, \infty]$ ölçülebilir fonksiyonlar olsun ve $f = \lim_n f_n$ olsun. O zaman
$$ \int f \, d\mu = \lim_{n \to \infty} \int f_n \, d\mu . $$ {#eq:mct-monotone}
:::

Bu, **monoton yakınsaklık teoremi**dir (monotone convergence theorem). $f$ limiti her noktada vardır, çünkü $[0, \infty]$ içinde artan bir dizinin limitidir ve @thm:mfn-limits gereğince ölçülebilirdir. @eq:mct-monotone eşitliğinin iki tarafı da $\infty$ olabilir.

::: proof
$f_n \le f_{n + 1} \le f$ olduğundan $\int f_n$ integralleri artar ve en çok $\int f$ kadardır. Bu yüzden $L = \lim_n \int f_n$ limiti $[0, \infty]$ içinde vardır ve $L \le \int f$ olur.

Öbür eşitsizlik için $f_n$ fonksiyonlarının altında basit fonksiyonlar kurarız. @thm:mfn-simple-approx gereğince her $f_n$ fonksiyonunun $\varphi_{n, 1} \le \varphi_{n, 2} \le \cdots$ merdivenleri vardır. Bunlar $0 \le \varphi_{n, k} \le f_n$ olan ve $k \to \infty$ iken $\varphi_{n, k} \to f_n$ olan basit fonksiyonlardır. Şunu tanımlayın:
$$ \psi_k = \max(\varphi_{1, k}, \varphi_{2, k}, \dots, \varphi_{k, k}). $$
Her $\psi_k$ bir basit fonksiyondur ve her $\varphi_{n, k} \le \varphi_{n, k + 1}$ olduğundan $\psi_k \le \psi_{k + 1}$ olur. $n \le k$ için $\varphi_{n, k} \le f_n \le f_k$ olduğundan $\psi_k \le f_k \le f$ olur. Şimdi $n$'yi sabitleyin. $k \ge n$ için $\psi_k \ge \varphi_{n, k}$ olduğundan $\lim_k \psi_k \ge f_n$ olur. Bu her $n$ için geçerlidir, bu yüzden $\lim_k \psi_k \ge f$ olur ve $\psi_k \le f$ ile birlikte $\psi_k \to f$ buluruz.

Demek ki $\psi_k$ basit fonksiyonları $f$'ye doğru artar. @thm:lint-simple-increasing gereğince $\int \psi_k \to \int f$ olur. $\int \psi_k \le \int f_k \le L$ olduğundan $\int f \le L$ buluruz.
:::

Teorem yalnızca $f_n$ fonksiyonlarının artmasını ister, ne kadar arttıkları önemli değildir. $f_n$ fonksiyonları yalnızca hemen her yerde artıyorsa, sıralamanın bozulduğu sıfır ölçülü kümede hepsini $0$ yapın. @prop:lint-zero-ae gereğince hiçbir integral değişmez, bu yüzden hemen her yerde $f = \lim_n f_n$ olan her ölçülebilir $f$ için @eq:mct-monotone yine geçerlidir.

@sec:mct-escape kısmındaki diziler artmaz ve teorem onlara uygulanmaz. Azalan bir dizi de kütle kaybedebilir: $\mathbf{1}_{[n, \infty)}$ fonksiyonları $0$'a azalır ama her integral $\infty$'dur (@exr:mct-decreasing).

## Negatif olmayan fonksiyonların serileri

Terimleri negatif olmayan bir serinin kısmi toplamları artar, bu yüzden teorem bu tür serilerin terim terim integralini almayı sağlar.

::: proposition prop:mct-series
$g_1, g_2, \dots$, $X \to [0, \infty]$ ölçülebilir fonksiyonlar olsun. O zaman
$$ \int \sum_{k=1}^{\infty} g_k \, d\mu = \sum_{k=1}^{\infty} \int g_k \, d\mu . $$ {#eq:mct-series}
:::

::: proof
$S_n = g_1 + \dots + g_n$ kısmi toplamları ölçülebilirdir ve $\sum_k g_k$ fonksiyonuna doğru artar. @thm:lint-additive gereğince $\int S_n = \sum_{k \le n} \int g_k$ olur. $n \to \infty$ yapın ve @thm:mct-monotone teoremini kullanın.
:::

::: example ex:mct-series-geometric
$[0, 1)$ üzerinde $\sum_{k=0}^{\infty} x^k = \frac{1}{1 - x}$ olur. Terimler negatif değildir ve $\int_0^1 x^k \, dx = \frac1{k + 1}$ olduğundan @eq:mct-series, $\int_{[0, 1)} \frac{dx}{1 - x} = \sum_k \frac1{k + 1} = \infty$ sonucunu verir. Teorem, sonsuz olan integralleri de hesaplar.
:::

## Yoğunluklu ölçüler

::: proposition prop:mct-density-measure
$g : X \to [0, \infty]$ ölçülebilir olsun ve şunu tanımlayın:
$$ \nu(A) = \int_A g \, d\mu \qquad (A \in \mathcal{A}). $$
O zaman $\nu$, $\mathcal{A}$ üzerinde bir ölçüdür; $\mu(A) = 0$ olduğunda her zaman $\nu(A) = 0$ olur ve her ölçülebilir $f : X \to [0, \infty]$ için
$$ \int f \, d\nu = \int f g \, d\mu . $$ {#eq:mct-density}
:::

::: proof
$\nu(\varnothing) = 0$. $A_1, A_2, \dots$ ayrık ve birleşimleri $A$ ise $g \mathbf{1}_A = \sum_k g \mathbf{1}_{A_k}$ olur ve @prop:mct-series, $\nu(A) = \sum_k \nu(A_k)$ sonucunu verir. $\mu(A) = 0$ ise hemen her yerde $g \mathbf{1}_A = 0$ olur, bu yüzden @prop:lint-zero-ae gereğince $\nu(A) = 0$ olur.

$f = \mathbf{1}_A$ için @eq:mct-density, $\nu$ ölçüsünün tanımıdır. İki taraf da $f$ bakımından doğrusaldır (@thm:lint-additive), bu yüzden eşitlik basit $f \ge 0$ için geçerlidir. Genel bir $f$ için onun $\varphi_k \uparrow f$ merdivenlerini alın. O zaman $\varphi_k g \uparrow f g$ olur ve @thm:mct-monotone teoremini iki tarafa da uygulamak @eq:mct-density sonucunu verir.
:::

$\nu$ ölçüsüne, $\mu$'ye göre $g$ **yoğunluklu ölçü** (measure with density) deriz ve $\nu = g \cdot \mu$ yazarız. Örneğin $[0, \infty)$ üzerinde $g(x) = e^{-x}$ almak P1'deki üstel dağılımı verir ve $\nu([0, t]) = 1 - e^{-t}$ olur. Bölüm 9, hangi ölçülerin yoğunluğu olduğunu sorar ve yanıt Radon ve Nikodym teoremidir.

::: check chk:mct-monotone
1. $\int_0^1 \min(x^{-1/3}, n) \, dx$ integralini ve limitini bulun.
2. @thm:mct-monotone teoreminin ispatı her $\varphi_{n, k} \le \varphi_{n, k + 1}$ eşitsizliğini nerede kullanıyor?
3. $g = 2 \cdot \mathbf{1}_{[0, 1]}$ için $\nu = g \cdot m$ olsun. $\nu([\frac12, 3])$ değerini ve $\int x \, d\nu$ integralini bulun.
:::
