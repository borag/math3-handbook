---
title: Hiperbolik fonksiyonlar
source: content/N1-calculus/16-elementary-functions/08-elem-hyperbolic.md
source_hash: "81ba9bd5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sinüs ve kosinüs serileri, exp serisinin tek kısmı ve çift kısmıdır, yalnızca işaretler sırayla değiştirilmiştir. İşaretleri korursak iki fonksiyon daha elde ederiz.

::: definition def:sinh (Hiperbolik sinüs)
Şu eşitlikle tanımlanan $\sinh : \mathbb{R} \to \mathbb{R}$ fonksiyonuna **hiperbolik sinüs** (hyperbolic sine) denir:
$$ \sinh x = \frac{e^x - e^{-x}}{2} = \sum_{k=0}^\infty \frac{x^{2k+1}}{(2k+1)!} = x + \frac{x^3}{6} + \frac{x^5}{120} + \cdots . $$ {#eq:elem-sinh}
:::

::: lean def:sinh
:::

::: definition def:cosh (Hiperbolik kosinüs)
Şu eşitlikle tanımlanan $\cosh : \mathbb{R} \to \mathbb{R}$ fonksiyonuna **hiperbolik kosinüs** (hyperbolic cosine) denir:
$$ \cosh x = \frac{e^x + e^{-x}}{2} = \sum_{k=0}^\infty \frac{x^{2k}}{(2k)!} = 1 + \frac{x^2}{2} + \frac{x^4}{24} + \cdots . $$ {#eq:elem-cosh}
:::

::: lean def:cosh
:::

Seriler @eq:elem-exp-series eşitliğinden çıkar: $e^x + e^{-x}$ toplamında tek kuvvetler birbirini götürür, çift kuvvetler ikiye katlanır. $e^x - e^{-x}$ farkında ise durum tersidir. Böylece $\cosh$ çifttir, $\sinh$ tektir, $\cosh 0 = 1$ ve $\sinh 0 = 0$ olur. Ayrıca $\cosh x + \sinh x = e^x$ eşitliği vardır.

::: proposition prop:elem-hyperbolic
Bütün gerçek $x$ ve $y$ için:

1. $\sinh' = \cosh$ ve $\cosh' = \sinh$.
2. $\cosh^2 x - \sinh^2 x = 1$.
3. $\sinh(x + y) = \sinh x \cosh y + \cosh x \sinh y$ ve $\cosh(x + y) = \cosh x \cosh y + \sinh x \sinh y$.
4. $\cosh x \ge 1$ ve $\sinh$, $\mathbb{R}$'yi $\mathbb{R}$'ye gönderen kesin artan bir birebir örten fonksiyondur.
:::

::: proof
Madde 1, $\exp' = \exp$ eşitliğinden ve zincir kuralından çıkar: $(e^{-x})' = -e^{-x}$. Madde 2 için $(\cosh x - \sinh x)(\cosh x + \sinh x) = e^{-x} e^x = 1$ olur. Madde 3 için sağ tarafı tanımlarla açın. İlk formül için
$$ \tfrac14 \big[(e^x - e^{-x})(e^y + e^{-y}) + (e^x + e^{-x})(e^y - e^{-y})\big] = \tfrac14 \big[2 e^{x+y} - 2 e^{-x-y}\big] = \sinh(x + y) , $$
ikinci formül için de aynı işlem yapılır. Madde 4 için, bütün terimler en az 0 olduğundan $\cosh x = 1 + x^2/2 + \dots \ge 1$ olur, dolayısıyla $\sinh' = \cosh > 0$ olur. Ayrıca $x \ge 0$ için $\sinh x \ge x$ ve $\sinh$ tek fonksiyon olduğundan $x \to \pm\infty$ iken $\sinh x \to \pm\infty$ olur. @thm:intermediate-value her gerçek değeri verir.
:::

::: lean prop:elem-hyperbolic
:::

Madde 2'yi @prop:sin-sq-add-cos-sq ile karşılaştırın. $(\cos t, \sin t)$ noktası $x^2 + y^2 = 1$ çemberi üzerindedir. $(\cosh t, \sinh t)$ noktası ise $x^2 - y^2 = 1$ hiperbolü üzerindedir. $\cosh t \ge 1$ olduğundan bu nokta hiperbolün sağ kolundadır. Adın kaynağı budur. @fig:elem-sinh-cosh iki resmi de gösteriyor. Önermenin 4. maddesine göre $t$, $\mathbb{R}$ üzerinde dolaşırken nokta sağ kolun tamamını bir kez dolaşır.

::: figure fig:elem-sinh-cosh {fig=n1-sinh-cosh width=1}
(a) $[-2.2, 2.2]$ üzerinde hiperbolik kosinüs (U biçimli eğri) ve hiperbolik sinüs. Büyük $x$ için ikisi de $e^x/2$ eğrisine (noktalı) yakındır, çünkü ondan $\pm e^{-x}/2$ kadar farklıdırlar. (b) $(\cosh t, \sinh t)$ noktası $x^2 - y^2 = 1$ hiperbolünün sağ kolu boyunca ilerler. $t = 1$ için nokta $(1.5431, 1.1752)$'dir. $y = \pm x$ asimptotları kesikli çizilmiştir.
:::

Bazı değerler: $\cosh 1 = 1.5430806$, $\sinh 1 = 1.1752012$, $\cosh 2 = 3.7621957$. Asılı duran bir zincir, ölçeklenmiş $\cosh$ grafiğinin biçimini alır. Hiperbolik fonksiyonlar Bölüm 17'de de $y'' = y$ denkleminin çözümleri olarak geri gelir. Orada $y'' = -y$ denkleminin $\sin$ ve $\cos$ çözümleri yanlarında yer alır.

$\sinh$ fonksiyonunun tersinin kapalı bir ifadesi vardır. $\sinh x = y$ denklemini çözmek için $u = e^x > 0$ alın. O zaman $u - 1/u = 2y$ olur, yani $u^2 - 2yu - 1 = 0$ ve pozitif kök $u = y + \sqrt{y^2 + 1}$ olur. Böylece
$$ \operatorname{arsinh} y = \ln\big(y + \sqrt{y^2 + 1}\big) , $$ {#eq:elem-arsinh}
örneğin $\operatorname{arsinh} 1 = \ln(1 + \sqrt 2) = 0.8813736$. Sinüsün tersi için gerçek doğru üzerinde $\exp$ ve $\ln$ cinsinden böyle bir formül yoktur.

::: check chk:elem-hyperbolic
1. $\tanh x = \sinh x / \cosh x$ fonksiyonunun $\tanh' = 1 - \tanh^2$ eşitliğini sağladığını gösterin ve $\pm\infty$'daki limitlerini bulun.
2. $\cosh(\ln 2)$ ve $\sinh(\ln 2)$ değerlerini kesin olarak hesaplayın.
3. $\operatorname{arsinh} y$ fonksiyonunun türevini @eq:elem-arsinh eşitliğinden bulun ve sonucu @thm:inverse-derivative ile kontrol edin.
:::
