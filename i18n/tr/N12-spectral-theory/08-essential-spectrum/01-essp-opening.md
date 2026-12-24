---
title: "Doğrudaki bir kuyu"
source: content/N12-spectral-theory/08-essential-spectrum/01-essp-opening.md
source_hash: "983c1e15"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$V = -c \operatorname{sech}^2 x$ ve $c > 0$ ile $L^2(\mathbb{R})$ üzerinde $H_V = -\frac{d^2}{dx^2} + V$ olsun. Potansiyel sınırlı ve gerçek değerlidir, dolayısıyla @prop:sadj-sum-product önermesinin 3. maddesi gereğince $H_V$, $H^2(\mathbb{R})$ üzerinde öz-eşleniktir. $s = \operatorname{sech} x$ ve $t = \tanh x$ yazın; öyle ki $s' = -st$, $t' = s^2$ ve $t^2 = 1 - s^2$ olur. O zaman
$$ s'' = s - 2s^3 , \qquad (s^2)'' = 4s^2 - 6s^4 , \qquad (st)'' = st - 6s^3 t . $$ {#eq:essp-sech-derivatives}
$c = 2$ için birinci özdeşlik $-s'' - 2s^2 \cdot s = -s$ verir, dolayısıyla $\operatorname{sech} x$, @ex:ston-sech-well örneğindeki gibi, $-1$ özdeğeri için bir özfonksiyondur. $c = 6$ için öteki ikisi $H_V s^2 = -4 s^2$ ve $H_V (st) = -st$ verir. Demek ki daha derin kuyunun, biri çift, biri tek olan iki özfonksiyonla, $-4$ ve $-1$ özdeğerleri vardır.

Bu fonksiyonlar $e^{-|x|}$ ve $e^{-2|x|}$ gibi azalır, dolayısıyla $H^2(\mathbb{R})$'dedir. $E = k^2 > 0$ için $H_V u = E u$ denkleminin de çözümleri vardır, $c = 2$ için $(\tanh x - ik) e^{ikx}$ (@exr:essp-sech-one), ama bunlar azalmaz ve özfonksiyon değildir. Serbest $H_0 = -\frac{d^2}{dx^2}$ operatörünün spektrumu $[0, \infty)$'dur ve özdeğeri yoktur (@prop:spub-laplacian). Demek ki kuyunun $0$'ın aşağısına özdeğerler eklediği ve $[0, \infty)$'u koruduğu görülüyor.

Bundan iki soru çıkar. $[0, \infty)$ hâlâ spektrumda mıdır ve bir pertürbasyon neden noktalar ekleyebilir de yarı doğruyu çıkaramaz? $0$'ın aşağısında başka özdeğerler var mıdır? Bu bölüm birinci soruyu, sonsuzda azalan bütün potansiyeller için cevaplar. Spektrumun yerinden oynayamayan parçası esas spektrumdur ve Weyl teoremi onun $H_0$ ve $H_V$ için aynı olduğunu söyler. @exr:essp-sech-family ikinci soruyu $-n(n + 1) \operatorname{sech}^2 x$ kuyuları için cevaplar.

::: check chk:essp-opening
1. $\lVert \operatorname{sech} \rVert^2 = 2$ ve $\lVert \operatorname{sech}^2 \rVert^2 = \frac43$ olduğunu gösterin.
2. $-6 \operatorname{sech}^2 x$ kuyusunun iki özfonksiyonu neden ortogonaldir? İki neden verin.
:::
