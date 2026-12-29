---
title: Düzenlileştirici
source: content/N24-integral-equations/07-singular-equations/03-siec-regularizer.md
source_hash: "1e48277c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi $a$ ve $b$ fonksiyondur. $\varphi \mapsto a\varphi$ operatörü için de $a$ yazarız. @thm:siec-constant teoreminin ispatı $aI + bS$'yi $aI - bS$ ile çarpar. Çarpım $Sa$'yı içerir ve bu $aS$ değildir. Fark, *komütatör*dür:
$$ [a, S] = aS - Sa , \qquad \big( [a, S]\varphi \big)(t) = \frac{1}{\pi i} \operatorname{PV} \int_\Gamma \frac{a(t) - a(\tau)}{\tau - t} \, \varphi(\tau) \, d\tau . $$ {#eq:siec-commutator}
Payın, paydanın sıfır olduğu noktada bir sıfırı vardır. Demek ki komütatör $S$'den çok daha iyi bir operatördür (@fig:siec-commutator).

::: lemma lem:siec-commutator (Komütatör kompakttır) {lean="none: rests on the operator S, which is not in Mathlib"}
$a$, $\Gamma$ üzerinde sürekli bir fonksiyon olsun. O zaman $[a, S]$, $L^2(\Gamma)$ üzerinde kompakt bir operatördür. $a$ bir Lipschitz fonksiyonuysa
$$ \big( [a, S]\varphi \big)(t) = \int_\Gamma \frac{a(t) - a(\tau)}{\pi i \, (\tau - t)} \, \varphi(\tau) \, d\tau $$ {#eq:siec-commutator-kernel}
ve çekirdek sınırlıdır.
:::

::: proof
Çekirdeğin sınırlı olduğu Lipschitz fonksiyonlarıyla başlar ve ötekilere yaklaşırız.

*Lipschitz fonksiyonları.* $|a(t) - a(\tau)| \le L|t - \tau|$ olsun. @eq:siec-commutator-kernel içindeki $c(t, \tau)$ çekirdeği $t \ne \tau$ için süreklidir ve $|c| \le \frac L\pi$'dir. $|d\tau|$ yay uzunluğuyla $d\tau = \theta(\tau) |d\tau|$'dur; burada $\theta$ birim teğet vektördür ve sürekli bir fonksiyondur. Demek ki $c(t, \tau) \, \theta(\tau)$, $\Gamma$ üzerinde, @def:fdet-weak anlamında, $d = 1$ ve 0 üssüyle zayıf tekilliği olan bir çekirdektir. @thm:fdet-weak-compact gereğince $L^2(\Gamma)$ üzerinde kompakt bir $C_a$ operatörü verir. $\varphi \in C^{1/2}(\Gamma)$ için $a\varphi \in C^{1/2}(\Gamma)$'dır da. $aS\varphi - S(a\varphi)$ içindeki iki esas değer de vardır (@prop:plem-principal-value) ve farkları, integrandı sınırlı olan @eq:siec-commutator integralidir. Demek ki $L^2(\Gamma)$'nın yoğun bir alt uzayı üzerinde $[a, S]\varphi = C_a\varphi$'dir. İki operatör de $L^2(\Gamma)$ üzerinde sınırlıdır, dolayısıyla eşittirler.

*Sürekli fonksiyonlar.* $s \mapsto a(\gamma(s))$ fonksiyonu süreklidir ve periyodu $2\pi$'dir. Fejér teoremi (@thm:fejr-fejer) gereğince ona düzgün yakınsayan $p_n$ trigonometrik polinomları vardır. $a_n(\gamma(s)) = p_n(s)$ olsun. Bunlar @lem:plem-chord-arc gereğince $\Gamma$ üzerinde Lipschitz fonksiyonlarıdır. $a - a_n$ ile çarpmanın $L^2(\Gamma)$ üzerindeki normu en çok $\sup|a - a_n|$'dir. Demek ki
$$ \lVert [a, S] - [a_n, S] \rVert = \lVert (a - a_n)S - S(a - a_n) \rVert \le 2 \lVert S \rVert \sup_\Gamma |a - a_n| \to 0 . $$ {#eq:siec-commutator-limit}
$[a_n, S]$ operatörleri kompakttır ve kompakt operatörlerin norma göre bir limiti kompakttır (@prop:fred-ideal).
:::

::: figure fig:siec-commutator {fig=n24-siec-commutator width=0.95}
Birim çember üzerindeki iki çekirdeğin büyüklüğü, $[-\pi, \pi]$'deki $s$ ve $\sigma$'ya göre. Solda: $\sigma = s$ köşegeninde sınırlı olmayan, $S$'nin çekirdeği. İki köşe de koyudur, çünkü $s$ ile $s + 2\pi$ çemberin aynı noktasıdır. Sağda: $a(e^{is}) = \frac{|s|}{\pi}$ fonksiyonu için $aS - Sa$'nın, $\frac{1}{2\pi}$ ile sınırlı olan çekirdeği. Koyu, büyük demektir ve iki resmin ölçeği aynıdır.
:::

## Kompakt bir operatör farkıyla bölmek

::: definition def:siec-regularizer (Düzenlileştirici) {lean="none: Mathlib has the Fredholm property by a quasi-inverse, but no name for the operator B"}
$A$, bir $X$ Banach uzayı üzerinde sınırlı bir operatör olsun. $BA - I$ ve $AB - I$ kompaktsa $X$ üzerindeki sınırlı $B$ operatörüne, $A$ için, **operatörün düzenlileştiricisi** (regularizer of an operator) denir.
:::

Düzenlileştiricisi olan bir operatör bir Fredholm operatörüdür. Gerçekten de $BA = I + K_1$ ve $AB = I + K_2$ olsun. $A$'nın sıfır uzayı $I + K_1$'in sıfır uzayının içindedir ve bunun boyutu @thm:fred-riesz gereğince sonludur. $A$'nın görüntüsü $I + K_2$'nin görüntüsünü içerir ve bunun koboyutu @prop:fred-solvability gereğince sonludur. Tersine, @thm:fred-index-stable teoreminden sonra gördüğümüz gibi, her Fredholm operatörünün bir düzenlileştiricisi vardır. Demek ki bir düzenlileştirici, tersin yerini tutar ve farkları kompakt olan iki operatörün düzenlileştiricileri aynıdır.

@eq:siec-equation denklemi için $K$, $(K\varphi)(t) = \int_\Gamma k(t, \tau) \varphi(\tau) \, d\tau$ operatörü olsun; burada $k$, zayıf tekilliği olan bir çekirdektir ($d = 1$ ile @def:fdet-weak). Son ispattaki gibi $k(t, \tau) \, \theta(\tau)$ da böyle bir çekirdektir, dolayısıyla $K$, @thm:fdet-weak-compact gereğince $L^2(\Gamma)$ üzerinde kompakttır.

Bir Fredholm operatörünün indeksi, sıfır uzayının boyutu eksi görüntüsünün koboyutudur (@def:fred-index).

::: theorem thm:siec-fredholm (Tekil bir denklemin düzenlileştiricisi) {lean="none: rests on the operator S, which is not in Mathlib"}
$a$ ve $b$, $\Gamma$ üzerinde, her $t \in \Gamma$ için $a(t)^2 \ne b(t)^2$ olan sürekli fonksiyonlar olsun ve $k$ zayıf tekilliği olan bir çekirdek olsun. O zaman $L^2(\Gamma)$ üzerindeki
$$ A = aI + bS + K $$ {#eq:siec-operator}
operatörünün bir düzenlileştiricisi şudur:
$$ B = \frac{1}{a^2 - b^2} \, (aI - bS) . $$ {#eq:siec-regularizer}
Demek ki $A$ bir Fredholm operatörüdür. Sıfır uzayının boyutu sonludur, görüntüsü kapalıdır ve görüntüsünün koboyutu sonludur. $A$ operatörünün indeksi $K$'ye bağlı değildir.
:::

::: proof
Plan, çarpımı açmak ve her fonksiyonu $S$'nin soluna taşımaktır. Böyle her adımın bedeli bir komütatördür. $e = \frac{1}{a^2 - b^2}$ fonksiyonu süreklidir, çünkü $a^2 - b^2$ süreklidir ve sıfırı yoktur. $Sa = aS - [a, S]$, $Sb = bS - [b, S]$ ve $S^2 = I$ eşitliklerini kullanırız.

*$BA$ çarpımı.*
$$ \begin{aligned} (aI - bS)(aI + bS) &= a^2 I + abS - bSa - bSbS \\ &= a^2 I + abS - abS + b[a, S] - b^2 S^2 + b[b, S]S \\ &= (a^2 - b^2) I + b \big( [a, S] + [b, S]S \big) . \end{aligned} $$
$e$ ile çarptıktan sonra, $K$ ile birlikte, bu
$$ BA - I = eb \big( [a, S] + [b, S]S \big) + BK . $$ {#eq:siec-ba}

*$AB$ çarpımı.* $b$ yerine $-b$ ile aynı hesap şunu verir:
$$ (aI + bS)(aI - bS) = (a^2 - b^2)I + b \big( -[a, S] + [b, S]S \big) . $$
Burada $e$ fonksiyonu iki çarpanın arasındadır. $(aI + bS)e = e(aI + bS) - b[e, S]$'dir. Demek ki
$$ AB - I = eb \big( -[a, S] + [b, S]S \big) - b[e, S](aI - bS) + KB . $$ {#eq:siec-ab}

@lem:siec-commutator ve @prop:fred-ideal gereğince @eq:siec-ba ve @eq:siec-ab eşitliklerinin sağ taraflarındaki bütün terimler kompakttır. Demek ki $B$ bir düzenlileştiricidir ve $A$ bir Fredholm operatörüdür. Koboyutu sonlu olan bir görüntü kapalıdır (@lem:fred-closed-range). $K$ operatörü kompakttır, dolayısıyla @thm:fred-index-stable gereğince $aI + bS$ ile $A$'nın operatör indeksleri aynıdır.
:::

$a$ ve $b$ sabitse bütün komütatörler 0'dır ve $K = 0$ ile yeniden $BA = AB = I$ elde ederiz. Genel olarak kompakt bir parça kalır (@fig:siec-regularizer).

::: figure fig:siec-regularizer {fig=n24-siec-regularizer width=0.72}
$A$ operatörü ve onun $B$ düzenlileştiricisi. Gidiş dönüş yolu birim operatör değildir: kompakt bir $K_1$ parçası kalır.
:::

$A\varphi = f$ denklemi şimdi kompakt operatörlü, ikinci tür bir denklem verir:
$$ \varphi + K_1\varphi = Bf , \qquad K_1 = BA - I . $$ {#eq:siec-second-kind}
Yöntemin başlıca yararı budur: tekil denklemin her çözümü, Fredholm türünden bir denklemi çözer.

::: example ex:siec-regularizer (Çember üzerinde doğrusal katsayılar)
$\Gamma$ birim çember, $a(t) = 1 + t$ ve $b(t) = 1 - t$ olsun. O zaman $a + b = 2$ ve $a - b = 2t$'dir, dolayısıyla $a^2 - b^2 = 4t$'nin $\Gamma$ üzerinde sıfırı yoktur. $t$ ile komütatörü $\tau^n$ kuvvetleri üzerinde @eq:plem-circle ile hesaplarız. $n \ge 0$ için ve $n \le -2$ için $\tau^n$ ve $\tau^{n+1}$ fonksiyonları aynı işarete aittir ve $[t, S]\tau^n = 0$'dır. $n = -1$ için $t \cdot \big( -\frac1t \big) - S1 = -2$ elde ederiz. Demek ki
$$ [t, S]\varphi = -2\varphi_{-1} , $$ {#eq:siec-commutator-t}
burada $\varphi_n$, $\varphi = \sum_n \varphi_n t^n$ Fourier serisinde $t^n$'nin katsayısıdır. Komütatörün rankı 1'dir. Burada $[a, S]\varphi = -2\varphi_{-1}$ ve $[b, S]\varphi = 2\varphi_{-1}$'dir. $(S\varphi)_{-1} = -\varphi_{-1}$ olduğundan @eq:siec-ba şunu verir:
$$ BA\varphi = \varphi + \frac{1 - t}{4t} \, (-2\varphi_{-1} - 2\varphi_{-1}) = \varphi + \varphi_{-1} \Big( 1 - \frac1t \Big) . $$ {#eq:siec-ba-example}
Demek ki $A\varphi = 0$ yalnızca $1 - \frac1t$'nin katları için olabilir. Sonraki kısımda $1 - \frac1t$'nin bir çözüm olduğunu göreceğiz.
:::

::: pitfall pit:siec-back (Dönüş yolu)
$A\varphi = f$'nin her çözümü @eq:siec-second-kind denklemini çözer, ama karşıtı yanlış olabilir. Örnekte $1 - t$ yerine $b(t) = t - 1$ alın; böylece $A = (1 + t)I - (1 - t)S$ olur. Aynı hesap bütün $\varphi$'ler için $BA\varphi = \varphi$ verir. Demek ki $f = 1$ için $BA\varphi = Bf$ denkleminin tek çözümü şudur:
$$ \varphi = Bf = \frac{1}{4t} \big( (1 + t) + (1 - t)S \big) 1 = \frac{1}{2t} . $$
Ama $A \big( \frac{1}{2t} \big) = \frac{1 + t}{2t} + \frac{1 - t}{2t} = \frac1t \ne 1$'dir. $A\varphi = 1$ denkleminin çözümü yoktur. $B$ düzenlileştiricisinin 0'dan farklı elemanları olan bir sıfır uzayı vardır ve $B$ ile çarpma, denklemin bir parçasını yitirmiştir.
:::

Teorem, sıfır uzayının ve görüntüye göre bölüm uzayının boyutlarını vermez. Yalnızca ikisinin de sonlu olduğunu söyler. Sonraki kısım, $f$'nin hangi koşulları sağlaması gerektiğini gösterir.

::: check chk:siec-regularizer
1. $a$ bir sabitse $[a, S]$ nedir?
2. Birim çember üzerinde $a = 0$ ve $b(t) = t$ olsun. @thm:siec-fredholm, $A = bS$ için hangi $B$'yi verir ve $BA$ nedir?
3. @thm:siec-fredholm teoreminin ispatı $a^2 - b^2$'nin sıfırı olmadığını nerede kullanır?
:::
