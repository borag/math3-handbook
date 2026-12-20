---
title: "Özdeşlikleri ispatlamak"
source: content/S19-trigonometry/08-identities/03-idn-proving.md
source_hash: "39b9f04f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

S11'de özdeşlik, her sayının sağladığı bir denklemdir; $2(x + 3) = 2x + 6$ buna bir örnektir. Tanjant içeren ya da kesirli denklemlerde bir sorun vardır: bazı sayılar bu denklemlerin tanım kümesinde değildir. Bu kısımda trigonometrik özdeşliğin anlamını belirleyeceğiz, bir özdeşliğin nasıl ispatlanacağını ve bir denklemin özdeşlik olmadığının nasıl gösterileceğini göreceğiz.

## Özdeşlik nedir

::: definition def:idn-identity (Trigonometrik özdeşlik)
Sinüs, kosinüs, tanjant ve cebir işlemleriyle kurulmuş, $x$ değişkenli iki ifade arasındaki bir denklemi düşünün. Denklemin iki tarafının da tanımlı olduğu her $x$ gerçek sayısı için denklem sağlanıyorsa, bu denkleme **trigonometrik özdeşlik** denir.
:::

Buna göre $\sin^2 x + \cos^2 x = 1$ bir trigonometrik özdeşliktir ve iki taraf da her $x$ için tanımlıdır. $1 + \tan^2 x = \frac{1}{\cos^2 x}$ denklemi de bir trigonometrik özdeşliktir. İki taraf da ancak ve ancak $\cos x \ne 0$ ise tanımlıdır ve orada denklem @cor:idn-tangent sonucuna göre sağlanır. Bir özdeşlik yazarken çoğu zaman tanım kümesini de ekleriz: “$\cos x \ne 0$ olan her $x$ için”.

İki tarafın da tanımlı olduğu ve farklı değerler aldığı tek bir $x$ sayısı varsa, denklem özdeşlik değildir. Böyle bir sayı bir karşı örnektir. Bir denklemi çürütmek için tek bir karşı örnek yeter.

::: example ex:idn-not (Özdeşlik olmayan denklem)
$\sin 2x = 2\sin x$ bir özdeşlik midir?

$x = \frac{\pi}{2}$ için sol taraf $\sin\pi = 0$, sağ taraf $2\sin\frac{\pi}{2} = 2$ olur. Demek ki bu bir özdeşlik değildir. @fig:idn-sample içindeki resim iki grafiği gösteriyor. Grafikler 0, $\pi$ ve $2\pi$ noktalarında kesişir, bu yüzden yalnızca bu üç sayıda yapılan bir kontrol hiçbir fark bulamazdı.
:::

::: figure fig:idn-sample {fig=s19-idn-sample width=0.7}
$y = \sin 2x$ (düz çizgi) ve $y = 2\sin x$ (kesikli çizgi) grafikleri. $0$, $\pi$ ve $2\pi$ noktalarında aynıdır, $(0, 2\pi)$ aralığının geri kalanında farklıdır.
:::

Hesap makinesiyle birkaç sayıda yapılan bir kontrol, bir denklemin yanlış olduğunu gösterebilir. Ama bir denklemin özdeşlik olduğunu asla gösteremez, çünkü kontrol edilecek sonsuz sayıda sayı vardır. Yine de bir ispata başlamadan önce kontrol yapmak yararlıdır: denklem $x = 1$ için tutmuyorsa ispatlanacak bir şey yoktur.

## Bir özdeşlik nasıl ispatlanır

Bir özdeşliğin ispatı, bir taraftan öbür tarafa giden eşit ifadelerden oluşan bir zincirdir. Her adımda cebir ya da önceden bildiğimiz bir özdeşlik kullanılır; @eq:idn-pythagorean ya da @prop:rad-symmetry içindeki bir kural bunlara örnektir. Üç yaygın plan vardır:

1. daha karmaşık taraftan başlayın ve onu adım adım öbür tarafa dönüştürün;
2. iki tarafı ayrı ayrı aynı üçüncü ifadeye dönüştürün;
3. iki tarafın farkının 0 olduğunu gösterin.

Her adımda hangi kuralı kullandığınızı söyleyin. Kesirleri ortak paydada yazın ve başka bir yol göremiyorsanız $\tan x$ yerine $\frac{\sin x}{\cos x}$ yazın.

::: example ex:idn-square (Bir taraftan öbür tarafa)
Her $x$ için $(\sin x + \cos x)^2 = 1 + 2\sin x\cos x$ olduğunu ispatlayın.

Sol taraftan başlayın ve toplamın karesi kuralını (@thm:sp-square-sum) kullanın:
$$ (\sin x + \cos x)^2 = \sin^2 x + 2\sin x\cos x + \cos^2 x = 1 + 2\sin x\cos x . $$
Son adım @eq:idn-pythagorean ile yapılır.
:::

::: example ex:idn-fourth-power (İki kare farkı)
Her $x$ için $\sin^4 x - \cos^4 x = \sin^2 x - \cos^2 x$ olduğunu ispatlayın.

İki kare farkına göre sol taraf şöyledir:
$$ (\sin^2 x - \cos^2 x)(\sin^2 x + \cos^2 x) = (\sin^2 x - \cos^2 x) \cdot 1 . $$
:::

::: example ex:idn-fraction (Kesirler ve tanım kümeleri)
$\sin x \ne 0$ olan her $x$ için şu eşitliği ispatlayın:
$$ \frac{1 - \cos x}{\sin x} = \frac{\sin x}{1 + \cos x} $$

Önce tanım kümesi. Sol taraf için $\sin x \ne 0$ gerekir. Sağ taraf için $\cos x \ne -1$ gerekir. $\sin x \ne 0$ ise $\cos^2 x = 1 - \sin^2 x < 1$ olur, yani $\cos x \ne -1$ olur. Böylece iki taraf da ancak ve ancak $\sin x \ne 0$ ise tanımlıdır. Böyle bir $x$ için sol tarafı 1'e eşit olan $\frac{1 + \cos x}{1 + \cos x}$ ile çarpın:
$$ \frac{1 - \cos x}{\sin x} = \frac{(1 - \cos x)(1 + \cos x)}{\sin x\,(1 + \cos x)} = \frac{\sin^2 x}{\sin x\,(1 + \cos x)} = \frac{\sin x}{1 + \cos x} . $$
Ortadaki adım Pisagor özdeşliğinin üçüncü biçimidir. Son adımda $\sin x \ne 0$ ile bölünür.
:::

::: example ex:idn-tan-sum (Tanjantla)
$\sin x \ne 0$ ve $\cos x \ne 0$ olan her $x$ için $\tan x + \frac{1}{\tan x} = \frac{1}{\sin x\cos x}$ olduğunu ispatlayın.

Tanjantı sinüs ve kosinüsle yazın ve ortak payda kullanın:
$$ \frac{\sin x}{\cos x} + \frac{\cos x}{\sin x} = \frac{\sin^2 x + \cos^2 x}{\sin x\cos x} = \frac{1}{\sin x\cos x} . $$
:::

::: pitfall pit:idn-backwards (İddiadan başlamayın)
$\sin x = \sqrt{1 - \cos^2 x}$ için yanlış bir ispat: iki tarafın karesini alın, $\sin^2 x = 1 - \cos^2 x$ bulursunuz, bu doğrudur, öyleyse iddia doğrudur. Oysa iddia $x = -\frac{\pi}{2}$ için yanlıştır: sol taraf $-1$, sağ taraf 1'dir. Kare alma geri döndürülebilir bir işlem değildir ve doğru bir ifadede biten bir zincir, başlangıcı hakkında hiçbir şey ispatlamaz. Bir taraftan başlayın, öbür tarafta bitirin.
:::

::: check chk:idn-proving
1. $\cos(x + \pi) = \cos x + 1$ bir özdeşlik midir? Bir karşı örnek bulun ya da ispatlayın.
2. Her $x$ için $\cos^2 x - \sin^2 x = 1 - 2\sin^2 x$ olduğunu ispatlayın.
3. $\frac{\sin x}{\tan x} = \cos x$ özdeşliğinin tanım kümesi nedir?
:::
