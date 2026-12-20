---
title: Zorlanmış sistemler
source: content/N4-ordinary-differential-equations/02-linear-systems/05-lsys-forced.md
source_hash: "c5095bcf"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Dışarıdan etki eden bir kuvvet, sisteme bir $\mathbf{b}(t)$ terimi ekler. @sec:lsys-systems kısmına göre $\mathbf{x}' = A\mathbf{x} + \mathbf{b}(t)$ için yalnızca bir özel çözüme ihtiyacımız vardır ve Bölüm 1'de bir doğrusal denklem için verilen yöntem bunu verir. Orada $x' = ax + b(t)$ denkleminin çözümü $e^{-at}$ integrasyon çarpanından gelmişti. Sistemler için bu çarpan $e^{-tA}$ matrisidir.

## Sabitlerin değişimi

::: theorem thm:lsys-variation-constants (Sabitlerin değişimi)
$A$ gerçek bir $n \times n$ matrisi olsun, $\mathbf{b}$ bir $J$ aralığında sürekli olsun ve $t_0 \in J$ ile $\mathbf{x}_0 \in \mathbb{R}^n$ verilsin. $\mathbf{x}' = A\mathbf{x} + \mathbf{b}(t)$ denkleminin $J$ üzerinde $\mathbf{x}(t_0) = \mathbf{x}_0$ koşulunu sağlayan tek çözümü şudur:
$$ \mathbf{x}(t) = e^{(t - t_0)A}\mathbf{x}_0 + \int_{t_0}^{t} e^{(t - s)A}\mathbf{b}(s) \, ds . $$ {#eq:lsys-variation}
:::

::: proof
Bir vektör fonksiyonunun integrali eleman eleman alınır. $\mathbf{x}$ herhangi bir çözüm olsun ve $\mathbf{z}(t) = e^{-tA}\mathbf{x}(t)$ yazalım. Çarpım kuralı ve @prop:lsys-exp-derivative ile şunu buluruz:
$$ \mathbf{z}'(t) = -Ae^{-tA}\mathbf{x}(t) + e^{-tA}\big(A\mathbf{x}(t) + \mathbf{b}(t)\big) = e^{-tA}\mathbf{b}(t) . $$
Sağ taraf süreklidir, bu yüzden analizin temel teoremiyle, eleman eleman, $\mathbf{z}(t) = \mathbf{z}(t_0) + \int_{t_0}^{t} e^{-sA}\mathbf{b}(s) \, ds$ olur. Bunu $e^{tA}$ ile çarpın, $\mathbf{z}(t_0) = e^{-t_0 A}\mathbf{x}_0$ eşitliğini ve @eq:lsys-group eşitliğini kullanın ve sabit $e^{tA}$ matrisini integralin içine alın: sonuç @eq:lsys-variation olur. Demek ki her çözüm bu biçimdedir. Tersine, @eq:lsys-variation fonksiyonu için $e^{-tA}\mathbf{x}(t) = e^{-t_0 A}\mathbf{x}_0 + \int_{t_0}^{t} e^{-sA}\mathbf{b}(s) \, ds$ olur ve bunun türevi $e^{-tA}\mathbf{b}(t)$'dir. Yukarıdaki hesabı tersten okumak, $\mathbf{x}$'in bir çözüm olduğunu gösterir.
:::

Ad, formülü bulmanın başka bir yolundan gelir. Homojen sistemin çözümleri, sabit bir $\mathbf{c}$ vektörü için $e^{tA}\mathbf{c}$ biçimindedir. Değişen bir $\mathbf{c}$ vektörüyle $\mathbf{x}(t) = e^{tA}\mathbf{c}(t)$ deneyin. O zaman $\mathbf{x}' = A\mathbf{x} + e^{tA}\mathbf{c}'$ olur ve $\mathbf{x}$, ancak ve ancak $\mathbf{c}' = e^{-tA}\mathbf{b}$ ise bir çözümdür. Bu, **sabitlerin değişimi** (variation of constants) yöntemidir ve @eq:lsys-variation onun sonucudur. Bölüm 5 aynı fikri değişken katsayılar için kullanır.

Formül, tepkilerin toplamı olarak da okunabilir. Kısa bir $[s, s + ds]$ zaman aralığında kuvvet, duruma $\mathbf{b}(s) \, ds$ küçük vektörünü ekler. Ondan sonra sistem serbestçe hareket eder ve $t$ anına gelindiğinde bu küçük itme $e^{(t - s)A}\mathbf{b}(s) \, ds$ olmuştur. Çözüm, $\mathbf{x}_0$'dan başlayan serbest hareketi ve bütün itmelerin etkilerini toplar.

## Basamak tepkisi

Kuvvet, $0$ anından itibaren sabit bir $\mathbf{b}$ vektörü olsun ve $A$ tersinir olsun. O zaman $t_0 = 0$ için @eq:lsys-variation içindeki integral şudur:
$$ \int_0^t e^{(t - s)A}\mathbf{b} \, ds = \int_0^t e^{uA} \, du \ \mathbf{b} = A^{-1}(e^{tA} - I)\mathbf{b} , $$
çünkü $A^{-1}e^{uA}$ fonksiyonunun türevi $e^{uA}$'dır. Böylece şunu buluruz:
$$ \mathbf{x}(t) = e^{tA}(\mathbf{x}_0 + A^{-1}\mathbf{b}) - A^{-1}\mathbf{b} . $$ {#eq:lsys-step}
$\mathbf{x}_\ast = -A^{-1}\mathbf{b}$ sabiti, zorlanmış sistemin denge noktasıdır; orada $A\mathbf{x}_\ast + \mathbf{b} = \mathbf{0}$ olur ve @eq:lsys-step, $\mathbf{x} - \mathbf{x}_\ast$ farkının serbest sistemi çözdüğünü söyler. $A$'nın bütün özdeğerlerinin gerçek kısımları negatifse $e^{tA} \to 0$ olur ve her çözüm yeni denge noktasına yakınsar. Sabit bir $f$ kuvvetiyle çekilen bir yay için denge noktası, gerilmiş konum olan $y = f/k$'dır ve kütle, sürtünme küçükse birkaç salınımdan sonra, orada durur. @sec:lsys-laplace bu tepkiyi bir devre için yeniden hesaplar.

## Periyodik kuvvetler

Şimdi kuvvet periyodik olsun: gerçek bir $\mathbf{c}$ vektörü ve $\omega > 0$ için $\mathbf{b}(t) = \cos(\omega t)\mathbf{c}$. Gerçek kısmı $\mathbf{b}$ olan $e^{i\omega t}\mathbf{c}$ ile çalışmak ve aynı biçimde bir çözüm aramak daha kolaydır: karmaşık bir $\mathbf{p}$ vektörüyle $\mathbf{x}(t) = e^{i\omega t}\mathbf{p}$. $\mathbf{x}' = i\omega e^{i\omega t}\mathbf{p}$ olduğundan bu fonksiyon, ancak ve ancak şu eşitlik sağlanırsa $\mathbf{x}' = A\mathbf{x} + e^{i\omega t}\mathbf{c}$ denkleminin bir çözümüdür:
$$ (i\omega I - A)\mathbf{p} = \mathbf{c} . $$
$i\omega$, $A$'nın bir özdeğeri değilse $i\omega I - A$ matrisi tersinirdir ve $\mathbf{p} = (i\omega I - A)^{-1}\mathbf{c}$ olur. Gerçek bir sistemin karmaşık bir çözümünün gerçek kısmı, kuvvetin gerçek kısmıyla birlikte gerçek bir çözümdür. Dolayısıyla:

::: proposition prop:lsys-periodic (Periyodik tepki)
$A$'nın hiçbir özdeğeri, bir $k$ tam sayısı için $ik\omega$ biçiminde değilse, $\mathbf{x}' = A\mathbf{x} + \cos(\omega t)\mathbf{c}$ denkleminin $2\pi/\omega$ periyotlu tek bir çözümü vardır; bu çözüm şudur:
$$ \mathbf{x}_p(t) = \operatorname{Re}\big( e^{i\omega t}(i\omega I - A)^{-1}\mathbf{c} \big) . $$ {#eq:lsys-periodic}
$A$'nın bütün özdeğerlerinin gerçek kısımları negatifse her çözüm, $t \to \infty$ iken $\mathbf{x}_p$'ye yaklaşır.
:::

::: proof
$\mathbf{x}_p$'nin bir çözüm olduğunu gösterdik ve periyodu $2\pi/\omega$'dır. Başka her çözüm $\mathbf{x}_p + e^{tA}\mathbf{y}_0$ biçimindedir. Bu çözüm aynı periyotla periyodikse, fark olan $e^{tA}\mathbf{y}_0$ da periyodiktir ve $e^{(2\pi/\omega)A}\mathbf{y}_0 = \mathbf{y}_0$ olur. O zaman $\mathbf{y}_0$ ya sıfırdır ya da $e^{(2\pi/\omega)A}$ matrisinin $1$ özdeğerine ait bir özvektörüdür. $e^{TA}$ matrisinin özdeğerleri, $A$'nın $\lambda$ özdeğerleri için $e^{T\lambda}$ sayılarıdır; çünkü $A$'nın Jordan biçimi $J$ için $e^{TJ}$ üçgendir ve köşegeninde bu sayılar bulunur. $T = 2\pi/\omega$ ile $e^{T\lambda} = 1$, bir $k$ tam sayısı için $\lambda = ik\omega$ demektir ve bunu dışarıda bırakmıştık. Demek ki $\mathbf{y}_0 = \mathbf{0}$. Son iddia için, bütün özdeğerlerin gerçek kısımları negatifse @eq:lsys-jordan-exp eşitliğinden $e^{tA}\mathbf{y}_0 \to \mathbf{0}$ olur.
:::

@eq:lsys-periodic formülü yalnızca $i\omega$'nın bir özdeğer olmamasını ister. Daha güçlü koşul teklik içindir: örneğin $A$'nın $0$ özdeğeri varsa, serbest sistemin sabit bir çözümü $\mathbf{x}_p$'ye eklenebilir.

Sistem kararlı olduğunda çözüm bu yüzden iki parçaya ayrılır: sönüp giden $e^{tA}\mathbf{y}_0$ kısmı, yani [geçici durum]{.idx}, ve kuvvetin canlı tuttuğu [durağan durum]{.idx} $\mathbf{x}_p$. Durağan durum başlangıç değerine bağlı değildir. Uzun bir süre sonra sistem nereden başladığını unutur ve kuvveti, kendi frekansıyla değil kuvvetin frekansıyla izler. @fig:lsys-forced bunu sönümlü bir yay için gösterir.

::: figure fig:lsys-forced {fig=n4-lsys-forced width=0.9}
$y(0) = 2$ ve $y'(0) = 0$ ile sönümlü yay $y'' + 0.4y' + y = \cos 1.5t$ (sürekli çizgi) ve onun durağan durumu (kesikli çizgi, vurgu rengi). Fark olan geçici durum $e^{-0.2t}$ gibi söner ve $t \approx 25$ sonrasında çözüm, kuvvetin $2\pi/1.5$ periyoduyla durağan durumu izler.
:::

::: example ex:lsys-forced-spring (Bir yayın durağan durumu)
$y'' + cy' + \omega_0^2 y = \cos \omega t$ için sistemi atlayıp karmaşık bir $Y$ sayısıyla $y = \operatorname{Re}(Ye^{i\omega t})$ arayabiliriz. Yerine koyma $(-\omega^2 + ic\omega + \omega_0^2)Y = 1$ verir, yani
$$ Y = \frac{1}{\omega_0^2 - \omega^2 + ic\omega}, \qquad |Y| = \frac{1}{\sqrt{(\omega_0^2 - \omega^2)^2 + c^2\omega^2}} . $$ {#eq:lsys-amplitude}
Durağan durum, $|Y|\cos(\omega t - \varphi)$ biçimindedir; burada $\varphi$ faz gecikmesidir ve $\omega_0^2 - \omega^2 + ic\omega$ sayısının argümanıdır. @fig:lsys-forced için $\omega_0 = 1$, $c = 0.4$ ve $\omega = 1.5$ değerleri $|Y| = 1/\sqrt{1.5625 + 0.36} = 0.721$ verir. @eq:lsys-amplitude genliği, @sec:lsys-order-n kısmının konusudur.
:::

::: check chk:lsys-forced
1. $x' = -x + 1$ denklemini $x(0) = 0$ ile @eq:lsys-variation kullanarak çözün ve Bölüm 1 ile karşılaştırın.
2. Sabit $\mathbf{b}$ ve kararlı $A$ ile $\mathbf{x}' = A\mathbf{x} + \mathbf{b}$ için $\mathbf{x}(t)$'nin limiti nedir?
3. @prop:lsys-periodic neden $i\omega$'nın bir özdeğer olduğu durumu dışarıda bırakır? $n = 2$ için hiçbir periyodik çözümün olmadığı bir örnek verin.
:::
