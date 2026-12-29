---
title: "Orijinsiz $\\mathbb{C}^2$"
source: content/N15-several-complex-variables/02-hartogs-extension/09-hart-punctured.md
source_hash: "65e0f39a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir polidisk üzerinde $(0, 1)$ tipindeki her $\bar\partial$-kapalı form, bir $u$ için $\bar\partial u$'dur. $\mathbb{C}^2$'den bir nokta çıkarın; bu artık yanlıştır. @cor:hart-isolated gereğince bu noktayı hiçbir holomorf fonksiyon görmez.

$N = \lvert z \rvert^2 + \lvert w \rvert^2$ yazın ve şu form verilsin:
$$ f = \frac{\bar z \, d\bar w - \bar w \, d\bar z}{(\lvert z \rvert^2 + \lvert w \rvert^2)^2} \qquad \text{şu küme üzerinde: } \Omega = \mathbb{C}^2 \setminus \{0\} . $$ {#eq:hart-form}

::: proposition prop:hart-punctured (Kapalı olan ama tam olmayan bir form) {lean="none: not in Mathlib"}
$f$ formu $\Omega = \mathbb{C}^2 \setminus \{0\}$ üzerinde pürüzsüzdür ve $\bar\partial f = 0$'dır. $\Omega$ üzerinde $\bar\partial u = f$ olan, $C^1$ sınıfından bir $u$ fonksiyonu yoktur. Bu, $\varepsilon > 0$ olan her $B(0, \varepsilon) \setminus \{0\}$ kümesi üzerinde de doğrudur.
:::

::: proof
*İki özdeşlik.* $\bar\partial N = z \, d\bar z + w \, d\bar w$'dir. Demek ki $\Omega$ üzerinde
$$ \bar\partial \Bigl( \frac{\bar w}{N} \Bigr) = \frac{N \, d\bar w - \bar w (z \, d\bar z + w \, d\bar w)}{N^2} = \frac{\lvert z \rvert^2 \, d\bar w - z \bar w \, d\bar z}{N^2} = z f , $$ {#eq:hart-first}
$$ \bar\partial \Bigl( \frac{- \bar z}{N} \Bigr) = \frac{- N \, d\bar z + \bar z (z \, d\bar z + w \, d\bar w)}{N^2} = \frac{- \lvert w \rvert^2 \, d\bar z + w \bar z \, d\bar w}{N^2} = w f . $$ {#eq:hart-second}

*Form kapalıdır.* @prop:hsev-dbar gereğince $z \, \bar\partial f = \bar\partial (z f) = \bar\partial\bar\partial (\bar w / N) = 0$'dır ve aynı biçimde $w \, \bar\partial f = 0$'dır. $\Omega$'nın her noktasında $z$ ve $w$'den en az biri 0'dan farklıdır, dolayısıyla $\bar\partial f = 0$'dır.

*Tam değildir.* $u \in C^1$ olduğunu ve $B(0, \varepsilon) \setminus \{0\}$ üzerinde $\bar\partial u = f$ olduğunu varsayın. $h = z u - \bar w / N$ koyun. @eq:hart-first gereğince $\bar\partial h = z f - z f = 0$'dır, dolayısıyla $h$, $B(0, \varepsilon) \setminus \{0\}$ üzerinde holomorftur. @cor:hart-isolated gereğince yuvara genişler, dolayısıyla 0 yakınında sınırlıdır. Ama $z = 0$ doğrusu üzerinde
$$ h(0, w) = - \frac{\bar w}{\lvert w \rvert^2} = - \frac1w , $$
ve bu, $w \to 0$ için sınırlı değildir.
:::

@eq:hart-first gereğince $z \ne 0$ için $\frac{\bar w}{zN}$ fonksiyonu bir çözümdür. @eq:hart-second gereğince $w \ne 0$ için $- \frac{\bar z}{wN}$ fonksiyonu bir çözümdür. Bu iki küme $\Omega$'yı örter, dolayısıyla denklemin her noktanın yakınında bir çözümü vardır. Başarılamayan, ikisini birbirine yapıştırmaktır.

Sonraki örnek için @sec:hart-reinhardt gerekir.

::: example ex:hart-one-over-zw (Başarısızlığı ölçen fonksiyon)
$zw \ne 0$ olan yerde iki çözümün farkı şudur:
$$ \frac{\bar w}{zN} + \frac{\bar z}{wN} = \frac{\lvert w \rvert^2 + \lvert z \rvert^2}{zwN} = \frac{1}{zw} . $$ {#eq:hart-difference}
Yapıştırmak için birinci çözümü $\{ z \ne 0 \}$ üzerinde holomorf bir $g_1$ fonksiyonuyla, ikincisini $\{ w \ne 0 \}$ üzerinde bir $g_2$ ile, $\frac{1}{zw} = g_2 - g_1$ olacak biçimde değiştirmemiz gerekir. $\nu = (-1, -1)$ olan Laurent katsayısına bakın. $\frac{1}{zw}$ için bu 1'dir. $\{ z \ne 0 \}$ Reinhardt bölgesi $w = 0$ olan noktalar içerir, dolayısıyla @thm:hart-laurent teoreminin 2 numaralı maddesi gereğince $g_1$'in katsayısı 0'dır. Aynısı $g_2$ için de doğrudur. Demek ki yapıştırma olanaksızdır. Bu, @prop:hart-punctured önermesinin $\Omega$ için ikinci bir ispatıdır.
:::

$n$ değişkende aynı formun tipi $(0, n - 1)$'dir, bkz. @exr:hart-bochner. Demek ki bir bölge üzerindeki denklem, bölgenin şekli hakkında bir şey söyler. Bölüm 5 ve 6, denklemin her zaman çözümünün olduğu bölgeleri bulur.

::: check chk:hart-punctured
1. $f$'yi $(1, 0)$ ve $(0, 1)$ noktalarında hesaplayın.
2. $z f$, $\Omega$ üzerinde tam mıdır? $z^2 w f$ tam mıdır?
3. $\{ (z, w) : \lvert z - 2 \rvert < 1 \}$ kümesi üzerinde $\bar\partial u = f$'nin bir çözümü var mıdır? Bir çözüm verin.
:::
