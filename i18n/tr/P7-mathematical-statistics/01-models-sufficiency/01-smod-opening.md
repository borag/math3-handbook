---
title: On sayım ve toplamları
source: content/P7-mathematical-statistics/01-models-sufficiency/01-smod-opening.md
source_hash: "bfe27e3f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir detektör on saniyede
$$ 4, \ 2, \ 5, \ 3, \ 6, \ 1, \ 4, \ 3, \ 5, \ 3 $$ {#eq:smod-counts}
kadar parçacık saydı; toplam $36$. Alışılmış model, $X_1, \ldots, X_{10}$ sayımlarının bağımsız olduğunu ve her birinin ortalaması $\lambda$ olan Poisson dağılımına sahip olduğunu söyler. $\lambda > 0$ hızı bilinmemektedir. $X = (X_1, \ldots, X_{10})$ ve $S = X_1 + \cdots + X_{10}$ yazarız.

Ayşe'nin elinde on sayımın hepsi var. Eren'in elinde yalnızca $36$ sayısı var. Ayşe hız hakkında Eren'den daha çok şey biliyor mu?

## Toplam verildiğinde sayımların dağılımı

Toplamı $s$ olan $x_1, \ldots, x_{10} \ge 0$ doğal sayıları için model şunu verir:
$$ P_\lambda(X = x) = \prod_{i=1}^{10} e^{-\lambda} \frac{\lambda^{x_i}}{x_i!} = e^{-10\lambda} \, \frac{\lambda^s}{x_1! \cdots x_{10}!} . $$ {#eq:smod-poisson-joint}
$S$ toplamı, ortalaması $10\lambda$ olan Poisson dağılımına sahiptir, dolayısıyla $P_\lambda(S = s) = e^{-10\lambda} (10\lambda)^s / s!$ olur. Birinci sayıyı ikinciye bölün. $e^{-10\lambda}$ ve $\lambda^s$ çarpanları birbirini götürür:
$$ P_\lambda(X = x \mid S = s) = \frac{s!}{x_1! \cdots x_{10}!} \, 10^{-s} . $$ {#eq:smod-given-sum}
Bu ifade $\lambda$ içermez. $s$ parçacık birer birer düşerken ve her biri her kutuya $\frac1{10}$ olasılıkla düşerken, on kutudaki sayıların multinom dağılımıdır.

::: example ex:smod-split (On sayımın olasılığı)
@eq:smod-counts içindeki sayımlar ve $s = 36$ için @eq:smod-given-sum şunu verir:
$$ \frac{36!}{4! \, 2! \, 5! \, 3! \, 6! \, 1! \, 4! \, 3! \, 5! \, 3!} \cdot 10^{-36} = 1.44 \cdot 10^{-7} . $$
:::

## Eren kendi sayımlarını üretiyor

Eren @eq:smod-given-sum formülünü bir makine gibi kullanabilir. Bir rastgele sayı üreteciyle $36$ parçacığı on kutuya atar ve on yeni sayım $X' = (X_1', \ldots, X_{10}')$ elde eder. Her $\lambda$ ve toplamı $s$ olan her $x$ için şu geçerlidir:
$$ P_\lambda(X' = x) = P_\lambda(S = s) \, P_\lambda(X = x \mid S = s) = P_\lambda(X = x) . $$
Demek ki $\lambda$ ne olursa olsun $X'$, $X$ ile aynı dağılıma sahiptir. Eren $\lambda$'yı bilmez ve ona ihtiyacı da yoktur. Ayşe'nin kendi sayımlarında kullandığı her yöntem, Eren'in yeni sayımlarında da aynı başarı ve hata olasılıklarıyla işe yarar.

Bu akıl yürütme modelin içinde geçerlidir. Ayşe sayımların tek bir hızla Poisson dağılımlı olup olmadığından kuşku duyuyorsa elindeki on sayı ona yardımcı olur, $36$ sayısı ise olmaz. @sec:smod-computing bunu modelin bir testine dönüştürür.

::: example ex:smod-tosses (On atış)
Tura gelme olasılığı $p$ bilinmeyen bir madenî para on kez atılıyor ve $7$ tura geliyor. $7$ turalı $\binom{10}{7} = 120$ dizinin her birinin olasılığı $p^7 (1 - p)^3$'tür. Demek ki tura sayısı verildiğinde, $0 < p < 1$ olan her $p$ için bunların her birinin olasılığı $\frac{1}{120}$'dir. Yeni bir dizi üretmek için üzerinde H (tura) yazan yedi kart ile üzerinde T (yazı) yazan üç kartı karıştırın.
:::

::: check chk:smod-opening
1. Ortalamaları aynı olan iki bağımsız Poisson sayımı için $P_\lambda(X_1 = 4, X_2 = 2 \mid X_1 + X_2 = 6)$ olasılığını bulun.
2. Eren'e yalnızca en büyük sayım olan $6$ veriliyor. En büyük sayımın yeni sayımlar üretmeye neden yetmediğini, değerleri $\{0, 1\}$ kümesinde olan ve her biri $p$ olasılıkla $1$'e eşit olan iki sayımla açıklayın.
3. Detektörün yeri beş saniye sonra değiştirildi; bu yüzden hız önce $\lambda$, sonra $\lambda'$ oldu. Eren'e şimdi hangi iki sayı gerekir?
:::
