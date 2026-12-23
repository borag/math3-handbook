---
title: Tutarlılık
source: content/C1-numerical-analysis/11-multistep-methods/03-lmm-consistency.md
source_hash: "f47edb6f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Tek adımlı bir yöntemin artım fonksiyonu $h \to 0$ iken $f$'ye yakınsıyorsa, bu yöntem tutarlıdır (@def:osm-consistent). Çok adımlı bir yöntemde aynı fikir, karakteristik polinomlar üzerine iki koşula dönüşür.

## Katsayılar üzerine iki koşul

@eq:lmm-method yöntemi şu koşulları sağlıyorsa ona [[consistent-method|tutarlı yöntem]] deriz:
$$ \rho(1) = 0 \qquad \text{ve} \qquad \rho'(1) = \sigma(1) . $$ {#eq:lmm-consistent}
Birinci koşul, $y' = 0$ denkleminin sabit çözümlerinin, $f = 0$ için yöntemi sağladığını söyler: $y_{n + j} = c$ değerini @eq:lmm-method içine koyun, sol taraf $c \rho(1)$ olur. İkinci koşul, $y' = 1$ denkleminin $y = t$ çözümünün de yöntemi sağladığını söyler: $y_{n + j} = t_n + jh$ ve $f_{n + j} = 1$ için sol taraf $t_n \rho(1) + h \rho'(1)$, sağ taraf $h \sigma(1)$ olur. $k = 1$ ve $\rho(\zeta) = \zeta - 1$ için $\sigma(1) = 1$ koşulu $\beta_0 + \beta_1 = 1$ demektir ve $y_{n + 1} = y_n + h (\beta_0 f_n + \beta_1 f_{n + 1})$ tek adımlı yönteminin artım fonksiyonu $(\beta_0 + \beta_1) f$'ye yakınsar. Yani iki kavram birbiriyle uyumludur.

::: proposition prop:lmm-consistency (Tutarlılık)
1. @eq:lmm-method yöntemi ancak ve ancak $C_0 = C_1 = 0$ ise tutarlıdır ve bu da ancak ve ancak yöntemin mertebesi en az 1 ise olur.
2. Yöntem tutarlı olsun ve @eq:osm-ivp probleminin $y$ çözümü $C^{1}[t_0, T]$ içinde olsun. $\omega(\delta)$, $\lvert s - t \rvert \le \delta$ koşulunu sağlayan $s, t \in [t_0, T]$ için $\lvert y'(s) - y'(t) \rvert$ değerinin en büyük değeri olsun. O zaman
$$ \lvert \tau_{n + k} \rvert \le c \, h \, \omega(kh) , \qquad c = \sum_{j = 0}^{k} \big( j \lvert \alpha_j \rvert + \lvert \beta_j \rvert \big) , $$ {#eq:lmm-tau-small}
olur. Bu, $t_{n + k} \le T$ olan bütün $n$ için geçerlidir ve $h \to 0$ iken $\omega(kh) \to 0$ olur.
:::

::: proof
@eq:lmm-constants gereğince $C_0 = \sum_j \alpha_j = \rho(1)$ ve $C_1 = \sum_j j \alpha_j - \sum_j \beta_j = \rho'(1) - \sigma(1)$ olur. Bu yüzden 1. madde, $p = 1$ için @thm:lmm-order-conditions teoremidir. 2. madde için $t = t_n$ yazın ve
$$ y(t + jh) = y(t) + jh \, y'(t) + \int_0^{jh} \big( y'(t + s) - y'(t) \big) \, ds , \qquad y'(t + jh) = y'(t) + r_j , $$
alın. Burada integralin büyüklüğü en çok $jh \, \omega(kh)$'dir ve $\lvert r_j \rvert \le \omega(kh)$ olur. Bunları @eq:lmm-operator içine koyun. $y(t)$ ve $h y'(t)$ içeren terimlerin çarpanları $C_0 = 0$ ve $C_1 = 0$'dır. Geriye kalan en çok $\sum_j (j \lvert \alpha_j \rvert h + \lvert \beta_j \rvert h) \, \omega(kh)$ olur. Son olarak $y'$ kapalı aralıkta sürekli olduğundan [[uniform-continuity|düzgün sürekli]]dir ve $\delta \to 0$ iken $\omega(\delta) \to 0$ olur.
:::

::: lean prop:lmm-consistency
:::

2\. madde yalnızca $y \in C^{1}$ ister ve bu, $f$ sürekli olduğunda her zaman geçerlidir. Yakınsaklık ispatında kullandığımız biçim budur: yerel hatalar $o(h)$ olduğundan, $(T - t_0)/h$ adım üzerindeki toplamları 0'a yakınsar.

## Yanlış denklemi çözen bir yöntem

$\rho(1) = 0$ ama $\rho'(1) \ne \sigma(1)$ olan bir yöntem yakınsayabilir, ama yanlış fonksiyona yakınsar. Şu yöntemi alın:
$$ y_{n + 2} - y_n = h f_{n + 1} , \qquad \rho(\zeta) = \zeta^{2} - 1 , \quad \sigma(\zeta) = \zeta . $$
Burada $\rho'(1) = 2$ ve $\sigma(1) = 1$'dir. 2'ye bölün: $y_{n + 2} - y_n = 2h \cdot \frac{1}{2} f_{n + 1}$. Bu, $y' = \frac{1}{2} f(t, y)$ denklemi için açık orta nokta kuralıdır. Orta nokta kuralı yakınsar, bu yüzden $y' = y$, $y(0) = 1$ probleminde bu yöntem $e^{t}$'ye değil, $e^{t/2}$'ye yakın değerler verir. @sec:lmm-equivalence kısmında, yakınsak bir yöntemin $\rho'(1) = \sigma(1)$ koşulunu sağlaması gerektiğini genel olarak göstereceğiz.

## Tutarlılık yetmez

@fig:lmm-opening içindeki yöntemin mertebesi 3'tür, yani tutarlıdır, ama yine de başarısız olur. Birinci karakteristik polinomu $\rho(\zeta) = (\zeta - 1)(\zeta + 5)$, tutarlılığın istediği gibi 1 köküne ve ikinci bir kök olan $-5$'e sahiptir. @fig:lmm-roots içindeki resim, iki adımlı dört yöntem için $\rho$'nun köklerini gösteriyor. Diğer üç yöntem yakınsar ve ikinci kökleri kapalı birim diskin içinde yer alır.

::: figure fig:lmm-roots {fig=c1-lmm-roots width=0.85}
Birim çember ile birlikte, tutarlı dört 2 adımlı yöntem için birinci karakteristik polinom $\rho$'nun kökleri. (a) AB2, kökler $0$ ve $1$; (b) BDF2, kökler $\frac{1}{3}$ ve $1$; (c) Milne-Simpson, kökler $-1$ ve $1$, ikisi de çember üzerinde; (d) @fig:lmm-opening içindeki yöntem, kökler $1$ ve $-5$ (vurgulu), çok dışarıda.
:::

1 kökü çözüme aittir: $y$'nin yaklaşımını o taşır. Öbür kökler yalnızca indirgeme bağıntısına aittir ve bunlara [parazit kök]{.idx}ler denir. Bir sonraki kısım, $\rho$'nun bir kökünün yöntemin bir çözümüne nasıl dönüştüğünü ve diskin dışındaki bir kökün neden öldürücü olduğunu gösterir.

::: check chk:lmm-consistency
1. AB3, BDF2 ve Milne-Simpson yöntemi için @eq:lmm-consistent koşullarını kontrol edin.
2. $y_{n + 2} - y_{n + 1} = h (2 f_{n + 1} - f_n)$ yöntemi tutarlı mıdır? Mertebesi kaçtır?
3. $y_{n + 2} - y_n = h (f_{n + 2} + \beta_0 f_n)$ yönteminin tutarlı olması için $\beta_0$'ı bulun.
:::
