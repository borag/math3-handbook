---
title: Sinüs, kosinüs ve akrabaları
source: content/N5-complex-analysis/02-complex-power-series/05-cps-trigonometric.md
source_hash: "dfa23dbc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N1 içindeki sinüs ve kosinüs serilerinin yakınsaklık yarıçapı sonsuzdur, bu yüzden bu seriler bütün düzlemde fonksiyonlar tanımlar.

::: definition def:cps-sin-cos (Karmaşık sinüs ve kosinüs)
$\mathbb{C}$ üzerinde aşağıdaki eşitliklerle verilen fonksiyonlara **karmaşık sinüs** (complex sine) ve **karmaşık kosinüs** (complex cosine) denir:
$$ \sin z = \sum_{k=0}^{\infty} \frac{(-1)^k z^{2k+1}}{(2k + 1)!} , \qquad \cos z = \sum_{k=0}^{\infty} \frac{(-1)^k z^{2k}}{(2k)!} . $$ {#eq:cps-sin-cos}
Karmaşık hiperbolik sinüs ve kosinüs $\sinh z = (e^z - e^{-z})/2$ ve $\cosh z = (e^z + e^{-z})/2$ ile tanımlanır.
:::

::: lean def:cps-sin-cos
:::

@eq:cps-sin-cos içindeki seriler, @prop:cps-euler-formula ispatındaki gibi $e^{iz}$ serisinin tek ve çift dereceli kısımlarıdır, ama bu kez $z$ karmaşıktır. Bu yüzden her karmaşık $z$ için şu eşitlikler geçerlidir:
$$ e^{iz} = \cos z + i \sin z , \qquad \cos z = \frac{e^{iz} + e^{-iz}}{2} , \qquad \sin z = \frac{e^{iz} - e^{-iz}}{2i} $$ {#eq:cps-sin-cos-exp}
Kosinüs çift, sinüs tek fonksiyondur. Terim terim türev almak $\sin' = \cos$ ve $\cos' = -\sin$ verir, dolayısıyla her iki fonksiyon da $\mathbb{C}$ üzerinde holomorftur. @eq:cps-sin-cos-exp formülleri ayrıca $\cos(iz) = \cosh z$ ve $\sin(iz) = i \sinh z$ olduğunu gösterir.

## Özdeşlikler geçerlidir

N1'in gerçek sayılar için ispatladığı, sinüs, kosinüs ve üstel fonksiyon arasındaki her özdeşlik karmaşık sayılar için de geçerlidir. @eq:cps-sin-cos-exp formülleri ve üstel fonksiyonun toplama kuralı şunu verir:
$$ \cos^2 z + \sin^2 z = \frac{(e^{iz} + e^{-iz})^2 - (e^{iz} - e^{-iz})^2}{4} = \frac{4 e^{iz} e^{-iz}}{4} = 1 , $$
ve aynı yolla şunlar elde edilir:
$$ \sin(z + w) = \sin z \cos w + \cos z \sin w , \qquad \cos(z + w) = \cos z \cos w - \sin z \sin w . $$ {#eq:cps-addition}
Üstel fonksiyonun $2\pi i$ periyodu, $\sin z$ ve $\cos z$ için $2\pi$ periyodunu verir, çünkü $e^{i(z + 2\pi)} = e^{iz} e^{2\pi i} = e^{iz}$.

## Gerçek ve sanal kısımlar

@eq:cps-addition toplam formülleri $z = x$ ve $w = iy$ ile gerçek ve sanal kısımları verir:
$$ \sin(x + iy) = \sin x \cosh y + i \cos x \sinh y , \qquad \cos(x + iy) = \cos x \cosh y - i \sin x \sinh y . $$ {#eq:cps-sin-parts}
$\cosh^2 y = 1 + \sinh^2 y$ ve $\sin^2 x + \cos^2 x = 1$ ile modüller şöyledir:
$$ |\sin(x + iy)|^2 = \sin^2 x + \sinh^2 y , \qquad |\cos(x + iy)|^2 = \cos^2 x + \sinh^2 y . $$ {#eq:cps-sin-modulus}
Gerçek sayı doğrusu üzerinde her iki fonksiyon da $1$ ile sınırlıdır. Düzlemde ise hiç sınırlı değildirler: sanal eksen üzerinde $|\sin(iy)| = |\sinh y|$ olur ve bu, $e^{|y|}/2$ gibi büyür. Genel olarak $|\sin z| \le \cosh(\operatorname{Im} z)$ olur. Bölüm 4, $\mathbb{C}$ üzerinde sınırlı bir holomorf fonksiyonun sabit olduğunu ispatlar, bu yüzden böyle olması gerekir.

@fig:cps-sin-rectangle bir dikdörtgenin sinüs altındaki görüntüsünü gösteriyor. @eq:cps-sin-parts gereğince $y = b > 0$ yatay doğrusu, yarı eksenleri $\cosh b$ ve $\sinh b$ olan ve odakları $\pm 1$ olan elipsin üst yarısına gider.

::: figure fig:cps-sin-rectangle {fig=n5-cps-sin-rectangle width=0.8}
(a) Izgarası olan $-\pi/2 \le x \le \pi/2$, $0 \le y \le 1$ dikdörtgeni. (b) Onun $\sin z$ altındaki görüntüsü: yarı eksenleri $\cosh 1 = 1.543$ ve $\sinh 1 = 1.175$ olan elipsin üst yarısı. Yatay ızgara doğruları odakları $\pm 1$ olan yarım elipslere, düşey olanlar ise aynı odaklara sahip hiperbol yaylarına gider.
:::

## Sıfırlar

::: proposition prop:cps-trig-zeros (Sinüsün ve kosinüsün sıfırları gerçektir)
$k$ tam sayı olmak üzere, $\sin z$ fonksiyonunun $\mathbb{C}$ içindeki sıfırları $k\pi$ sayılarıdır, $\cos z$ fonksiyonunun sıfırları ise $\pi/2 + k\pi$ sayılarıdır.
:::

::: proof
@eq:cps-sin-modulus gereğince $\sin(x + iy) = 0$ olması $\sin^2 x + \sinh^2 y = 0$ demektir. İki terim de $\ge 0$ olduğundan $\sinh y = 0$ ve $\sin x = 0$ olur. Birincisi $y = 0$ verir, ikincisi ise @prop:elem-periodic gereğince $x = k\pi$ verir. Kosinüs için @eq:cps-addition gereğince $\cos z = \sin(\pi/2 - z)$ olur, bu yüzden sıfırları $\pi/2 - k\pi$ sayılarıdır.
:::

::: lean prop:cps-trig-zeros
:::

## Tanjant ve hiperbolik fonksiyonlar

$\tan z = \sin z / \cos z$ tanjantı, kosinüsün sıfırları olan $\pi/2 + k\pi$ noktaları dışında holomorftur ve periyodu $\pi$'dir. Kosinüsün her sıfırının yakınında $|\tan z| \to \infty$ olur. Bölüm 5 bu tür noktalara kutup der. $\operatorname{Im} z \to \infty$ iken $\tan z \to i$ olur, çünkü
$$ \tan z = -i \, \frac{e^{2iz} - 1}{e^{2iz} + 1} $$
ve $|e^{2iz}| = e^{-2 \operatorname{Im} z} \to 0$. $\cosh z = \cos(iz)$ fonksiyonunun sıfırları $i(\pi/2 + k\pi)$, $\sinh z$ fonksiyonunun sıfırları ise $ik\pi$ noktalarıdır.

::: check chk:cps-trigonometric
1. $\cos i$ ve $\sin(\pi/2 + i)$ değerlerini gerçek sayı olarak hesaplayın.
2. Her $z$ için $\sin \bar z = \overline{\sin z}$ olduğunu gösterin.
3. $\cos z = 3$ olan bütün $z$ sayılarını bulun.
:::
