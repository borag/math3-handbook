---
title: "Rayleigh ilkesi"
source: content/C8-classical-mechanics/04-small-oscillations/05-sosc-rayleigh.md
source_hash: "41557d65"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir kiriş daha sert yapıldığında ya da bir nokta sabitlendiğinde bir köprünün frekansları nasıl değişir? Frekanslar bir fonksiyonun uç değerleridir ve bu, cevabı verir.

## Uç değerler olarak frekanslar

Bir $x \ne 0$ sütunu için şöyle olsun:
$$ R(x) = \frac{U_2(x)}{T_2(x)} = \frac{x \cdot U_0x}{x \cdot T_0x} . $$ {#eq:sosc-quotient}
$T_0 = I$ için bu, A1'in [[rayleigh-quotient|Rayleigh bölümü]]dür. $s$ bir modun biçimiyse $R(s) = \lambda = \nu^2$'dir. Gradyan şudur:
$$ \nabla R(x) = \frac{2}{x \cdot T_0x}\bigl( U_0x - R(x)\,T_0x \bigr) . $$ {#eq:sosc-stationary}
Demek ki $R$, ancak ve ancak $x$, $\lambda = R(x)$ ile $U_0x = \lambda T_0x$'i çözerse $x$'te durağandır. Bu, Rayleigh ilkesidir: modların biçimleri $R$'nin durağan noktalarıdır.

::: proposition prop:sosc-minmax (Min-maks değerler olarak frekansların kareleri)
$\lambda_1 \le \dots \le \lambda_n$ ve $s_1, \dots, s_n$, @thm:sosc-normal-modes teoremindeki gibi olsun. $k = 1, \dots, n$ için
$$ \lambda_k = \min_{\dim S = k}\ \max_{x \in S, \, x \ne 0} R(x) = \max_{\dim S = n - k + 1}\ \min_{x \in S, \, x \ne 0} R(x) , $$ {#eq:sosc-minmax}
burada $S$, $\mathbb{R}^n$'nin verilen boyuttaki alt uzaylarını dolaşır. Özel olarak $\lambda_1 = \min R$ ve $\lambda_n = \max R$'dir.
:::

::: proof
$x = \sum_i y_is_i$ için @eq:sosc-diagonal gereğince $R(x) = \sum_i\lambda_iy_i^2 \big/ \sum_iy_i^2$'dir; bu, $\lambda_i$'lerin $y_i^2$ ağırlıklı bir ortalamasıdır. $S_k$, $s_1, \dots, s_k$'nin germesi, $S_k'$ de $s_k, \dots, s_n$'nin germesi olsun. $S_k$ üzerinde $R$'nin en büyük değeri $\lambda_k$'dir, $S_k'$ üzerinde ise en küçük değeri $\lambda_k$'dir.

$\dim S = k$ olsun. O zaman $\dim S + \dim S_k' = n + 1$'dir, dolayısıyla $S$ ile $S_k'$'nün ortak bir $x \ne 0$ vektörü vardır. Onun için $R(x) \ge \lambda_k$'dir. Demek ki $R$'nin $S$ üzerindeki maksimumu en az $\lambda_k$'dir ve $S = S_k$ için eşitlik vardır. İkinci formül için $\dim S = n - k + 1$ olsun. O zaman $S$ ile $S_k$'nin ortak bir $x \ne 0$ vektörü vardır ve $R(x) \le \lambda_k$'dir. Demek ki $S$ üzerindeki minimum en çok $\lambda_k$'dir ve $S = S_k'$ için eşitlik vardır.
:::

::: lean prop:sosc-minmax
:::

$T_0 = I$ için son cümle @thm:rayleigh teoremidir, @eq:sosc-minmax ise Courant ve Fischer teoreminin (@thm:man-courant-fischer) gerçek biçimidir.

Tek bir $x$ deneme biçimi bir sınır verir: $\lambda_1 \le R(x)$. Sınır, kaba bir tahmin için bile iyidir: $x = s_1$'de gradyan $0$'dır, dolayısıyla biçimdeki $\varepsilon$ büyüklüğünde bir hata $R$'yi yalnızca $\varepsilon^2$'nin bir katı kadar değiştirir.

::: example ex:sosc-trial (Tek bir tahminden zincirin en düşük frekansı)
$k = m = 1$ olan beş kütlelik zincir için $x_i = i(6 - i)$ parabolünü, yani $x = (5, 8, 9, 8, 5)$'i alın. Duvarlar $0$'da olmak üzere, komşuların farkları $5, 3, 1, -1, -3, -5$'tir. Demek ki $R(x) = \frac{70}{259}$'dur, yani farkların kareleri toplamının elemanların kareleri toplamına oranıdır ve $\sqrt{R(x)} = 0.519875$'tir. Gerçek değer $\nu_1 = 0.517638$'dir ve bundan yüzde yarımdan daha az düşüktür.
:::

## Daha sert ve daha ağır sistemler

::: proposition prop:sosc-stiffer (Daha sert ve daha ağır sistemler)
$\lambda_k$'ler $(T_0, U_0)$ için kökler olsun.

1. $U_0' - U_0$ pozitif yarı tanımlıysa, $(T_0, U_0')$ için $\lambda_k'$ kökleri bütün $k$'ler için $\lambda_k' \ge \lambda_k$ eşitsizliğini sağlar.
2. $T_0' - T_0$ ve $U_0$ pozitif yarı tanımlıysa, $(T_0', U_0)$ için $\lambda_k'$ kökleri bütün $k$'ler için $\lambda_k' \le \lambda_k$ eşitsizliğini sağlar.
:::

::: lean prop:sosc-stiffer
:::

Demek ki daha çok sertlik hiçbir zaman bir frekansı düşürmez ve daha çok kütle hiçbir zaman bir frekansı yükseltmez. İspat @exr:sosc-stiffer alıştırmasıdır. 2. maddede $U_0$ üzerindeki koşul gereklidir: $U_0$ negatif tanımlıysa $\lambda_k$'ler negatiftir ve daha çok kütle onları $0$'a yaklaştırabilir, yani yükseltebilir.

## Bir kısıt

Şimdi sistemin bir noktasını sabitleyin ya da iki noktayı bir çubukla birleştirin. $p$'den geçen holonom bir kısıtın birinci mertebeden kısmı, bir $c \ne 0$ sütunuyla, $c \cdot q = 0$'dır. Kısıtlanmış sistem, boyutu bir eksik olan bir manifold üzerinde, yine doğal bir sistemdir. $p$'deki kuadratik kısımları, $T_2$ ve $U_2$ formlarının $H = \{ q : c \cdot q = 0 \}$ hiperdüzlemine kısıtlamalarıdır. $U$ için bu, $p$'nin bir kritik nokta olmasını kullanır: o zaman kısıtın ikinci mertebeden terimlerinin önemi yoktur.

::: proposition prop:sosc-interlace (Bir kısıt)
$n \ge 2$ olsun ve $\lambda_1' \le \dots \le \lambda_{n-1}'$, $T_2$ ve $U_2$'nin bir $H$ hiperdüzlemine kısıtlamaları için kökler olsun. O zaman
$$ \lambda_1 \le \lambda_1' \le \lambda_2 \le \lambda_2' \le \dots \le \lambda_{n-1}' \le \lambda_n . $$ {#eq:sosc-interlace}
$H$'de bulunan her $s_k$ biçimi, aynı $\lambda_k$ ile, kısıtlanmış sistemin de bir modunun biçimidir.
:::

::: lean prop:sosc-interlace
:::

Bunu @exr:sosc-interlace alıştırmasında @prop:sosc-minmax ile ispatlayacaksınız. Yeni frekanslar eskilerin arasındadır, ama her zaman kesin eşitsizlikle değil. $\lambda_k = \lambda_{k+1}$ katlı bir kökse her kısıt için $\lambda_k' = \lambda_k$'dir. Bir mod kısıtı zaten sağlıyorsa da kısıt ona hiçbir şey yapmaz.

::: example ex:sosc-interlace (Bir zincirin bir kütlesini sabitlemek)
$k/m = 1$ olan beş kütlelik zinciri alın ve birinci kütleyi sabitleyin. Uçları sabit, dört kütlelik bir zincir kalır; frekansları $0.618034$, $1.175571$, $1.618034$ ve $1.902113$'tür. Bunlar @ex:sosc-chain-five örneğindeki beş sayıyı birbirinden ayırır.

Şimdi onun yerine ortadaki kütleyi sabitleyin. Her birinin frekansları $1$ ve $\sqrt3$ olan, ikişer kütlelik iki zincir kalır. Demek ki dört frekans $1, 1, \sqrt3, \sqrt3$'tür. Tam zincirin $2$ ve $4$ modlarında ortadaki kütle durgundur, dolayısıyla kısıtı sağlarlar ve kalırlar. @fig:sosc-interlace her iki durumu da gösterir.
:::

::: figure fig:sosc-interlace {fig=c8-sosc-interlace width=0.95}
Beş kütlelik zincirin frekansları (orta sıra), birinci kütle sabitken (üst sıra) ve ortadaki kütle sabitken (alt sıra). Halkalı bir nokta iki eşit frekansı gösterir. Kesikli çizgiler tam zincirin frekanslarını işaretler.
:::

::: check chk:sosc-rayleigh
1. Çift sarkaç için $(1, 1)$ deneme biçimini kullanın. $\nu_1$ için hangi sınırı elde edersiniz?
2. Uçları sabit bir zincire, kütlelerinden ikisi arasına bir yay daha takılır. Frekanslarına ne olur?
3. @ex:sosc-co2 örneğindeki molekülün birinci kütlesini sabitleyin. $0, 1, \frac{11}{3}$ sayılarından hangileri kalabilir?
:::
