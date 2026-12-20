---
title: Büyüme ve azalma
source: content/N1-calculus/17-differential-equations/02-ode-exponential.md
source_hash: "1c8c06d1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$y' = ky$ denklemi, $k$ gerçek bir sabit olmak üzere, bir niceliğin büyüklüğüyle orantılı bir hızla değiştiğini söyler. Bölüm 16, $k = 1$ için $\exp$ fonksiyonunun bu denklemi sağladığını gösterdi. Burada denklemin bütün çözümlerini buluyoruz.

::: theorem thm:exp-ode-unique (y' = ky denkleminin çözümleri)
$k$ gerçek bir sayı ve $I$ bir aralık olsun. $y' = ky$ denkleminin $I$ üzerindeki çözümleri, $C$ gerçek bir sabit olmak üzere, $y(x) = Ce^{kx}$ fonksiyonlarıdır ve yalnızca bunlardır. $x_0 \in I$ ve gerçek bir $y_0$ için $y' = ky$, $y(x_0) = y_0$ başlangıç değer probleminin $I$ üzerinde tek bir çözümü vardır:
$$ y(x) = y_0\, e^{k(x - x_0)} . $$ {#eq:ode-exp-solution}
:::

::: proof
Zincir kuralı ve @thm:exp-derivative ile $(Ce^{kx})' = kCe^{kx}$ olur, yani her $Ce^{kx}$ bir çözümdür. Şimdi $y$, $I$ üzerinde herhangi bir çözüm olsun ve $g(x) = y(x) e^{-kx}$ alalım. Çarpım kuralıyla
$$ g'(x) = y'(x) e^{-kx} - k y(x) e^{-kx} = \big(y'(x) - k y(x)\big) e^{-kx} = 0 . $$
@prop:zero-derivative-constant gereğince $g$, $I$ üzerinde sabit bir $C$ değerini alır, dolayısıyla $y(x) = Ce^{kx}$ olur. Başlangıç koşulu $Ce^{kx_0} = y_0$ ile $C = y_0 e^{-kx_0}$ bulunur ve bu, @eq:ode-exp-solution denklemini verir.
:::

::: lean thm:exp-ode-unique
:::

$k = 1$ ve $y(0) = 1$ için teorem, $\exp' = \exp$ ve $\exp 0 = 1$ koşullarını sağlayan tek fonksiyonun $\exp$ olduğunu söyler. Bu, @exr:elem-exp-unique alıştırmasıydı. İspattaki hile, yani $e^{-kx}$ ile çarpıp çarpımın sabit olduğunu göstermek, @sec:ode-linear kısmında integrasyon çarpanı olarak geri dönecek. @fig:ode-exponential-family, $k = \tfrac12$ için çözümleri gösteriyor.

::: figure fig:ode-exponential-family {fig=n1-exponential-family width=0.8}
$y' = \tfrac12 y$ denkleminin $C = -2, -1, -\tfrac12, 0, \tfrac12, 1, 2$ için $y = Ce^{x/2}$ çözümleri. Hiçbir ikisi kesişmez ve $\pm\infty$'a gitmeyen tek çözüm $y = 0$'dır. $C = 1$ çözümü üzerinde işaretli noktalar $(0, 1)$, $(T, 2)$ ve $(2T, 4)$'tür; ikiye katlanma süresi $T = 2 \ln 2 = 1.386$'dır.
:::

Düzlemin her noktasından bu çözümlerden tek biri geçer, bu yüzden çözümler düzlemi kesişmeden doldurur.

## Büyüme ve azalma

Modellerde değişken çoğu zaman $t$ zamanıdır. $y(t)$, birey başına sabit doğum ve ölüm hızı olan bir nüfus olsun. Ya da her an faiz eklenen bir para miktarı olsun, ya da bir radyoaktif maddenin henüz bozunmamış atomlarının sayısı olsun. Her durumda $y'(t) = ky(t)$ olur ve @thm:exp-ode-unique ile $y(t) = y(0) e^{kt}$ bulunur.

$k > 0$ için nicelik büyür. Her $T = (\ln 2)/k$ süresinde ikiye katlanır, çünkü $y(t + T) = y(t) e^{kT} = 2y(t)$. $k < 0$ için nicelik azalır ve her $T_{1/2} = (\ln 2)/|k|$ süresinde yarısına düşer. Bu süreye yarı ömür denir. Yarı ömür, başlangıçta ne kadar madde olduğuna bağlı değildir: bir gram madde ile bir kilogram madde atomlarının yarısını aynı sürede kaybeder.

::: example ex:ode-carbon (Karbon tarihlemesi)
Karbon-14'ün yarı ömrü yaklaşık 5730 yıldır, dolayısıyla $k = -(\ln 2)/5730 = -1.2097 \times 10^{-4}$ yıl$^{-1}$ olur. Yaşayan bir ağaç havadan karbon-14 alır ve öldükten sonra karbon-14'ü bozunur. Eski bir odun parçasında, yeni odundaki karbon-14'ün $\%30$'u var. O zaman $e^{kt} = 0.3$ olur, yani
$$ t = \frac{\ln 0.3}{k} = 5730\, \frac{\ln(1/0.3)}{\ln 2} = 9953 \text{ yıl} . $$
Modelin gizli varsayımları vardır, örneğin havanın her zaman aynı miktarda karbon-14 içerdiği varsayımı. Doğruluğu sınırlayan bunlardır, matematik değil.
:::

::: example ex:ode-interest (Faiz)
Bir banka yılda $\%5$ faiz ödüyor. Faizi yılda bir kez eklerse 1 avro 10 yılda $1.05^{10} = 1.62889$ olur. Her ay $0.05/12$ eklerse sonuç $(1 + 0.05/12)^{120} = 1.64701$ olur. Faizi her an eklerse para $y' = 0.05\,y$ denklemini sağlar ve $e^{0.5} = 1.64872$ olur. Bu üç sayı birbirine yaklaşır, çünkü $(1 + x/n)^n \to e^x$ (@prop:elem-exp-limit). @sec:ode-euler kısmında, aylık toplamın Euler yönteminin $y' = 0.05\,y$ için bir aylık adımla verdiği sonucun ta kendisi olduğunu göreceğiz.
:::

::: check chk:ode-exponential
1. Bir madde gün başına $k = -0.1$ ile bozunuyor. Yarı ömrünü bulun.
2. $y' = -3y$, $y(1) = 2$ problemini çözün.
3. Bir nüfus her 20 yılda ikiye katlanıyor. 10 katına çıkması ne kadar sürer?
:::
