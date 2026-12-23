---
title: "Tam sayılar halkası"
source: content/T2-algebraic-number-theory/01-number-fields/03-nfld-integers.md
source_hash: "532c5429"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{Q}$'nun tam sayıları, katsayıları tam sayı olan monik polinomların rasyonel kökleridir: böyle bir kök olan, en sade biçimdeki bir kesrin paydası $1$'dir. A7 bu özelliği, her halka genişlemesi için bir tanıma dönüştürdü. Onu devralıyoruz.

::: definition def:nfld-ring-of-integers (Tam sayılar halkası)
$K$ bir sayı cismi olsun. $\mathbb{Z}$'nin $K$ içindeki [[integral-closure|tam kapanışına]] $K$'nin $\mathcal{O}_K$ **tam sayılar halkası** (ring of integers) denir. Elemanları, monik bir $g \in \mathbb{Z}[x]$ polinomu için $g(\alpha) = 0$ olan $\alpha \in K$ elemanlarıdır. Bunlara $K$'nin tam sayıları deriz.
:::

::: lean def:nfld-ring-of-integers
:::

$\mathbb{Z}[x]$ içindeki monik bir polinomun kökü olan bir karmaşık sayıya çoğu zaman cebirsel tam sayı denir. Demek ki $\sqrt 2$, $i$, $\zeta_5$ ve $\sqrt 2 + \sqrt 3$, önceki kısmın polinomları gereğince cebirsel tam sayılardır. $\alpha$'nın bu özelliği, onu içeren $K$ cismine bağlı değildir. Kuşkuya yer bırakmamak için $\mathbb{Z}$'nin elemanlarına rasyonel tam sayılar da denir.

İki tam sayının toplamının bir tam sayı olduğu tanımdan açıkça görülmez. $\sqrt 2 + \sqrt[3]{2}$ için monik bir polinoma ihtiyacımız olurdu ve @exr:nfld-resultant-sum derecesi $6$ olan bir tane bulur. A7'nin teorisi bunu bütün çiftler için aynı anda yapar: A7, @prop:intx-tower gereğince $K$'nin $\mathbb{Z}$ üzerinde tam olan elemanları $K$'nin bir alt halkasını oluşturur. Demek ki $\mathcal{O}_K$ bir halkadır.

## Test

Kökü $\alpha$ olan birçok polinom vardır. Yalnız birine bakmak yeter.

::: proposition prop:nfld-minimal-polynomial (Minimal polinom belirler)
Bir $K$ sayı cisminin bir $\alpha$ elemanı ancak ve ancak $\mathbb{Q}$ üzerindeki minimal polinomunun katsayıları tam sayı ise $\mathcal{O}_K$'nin içindedir.
:::

::: proof
$m_\alpha \in \mathbb{Z}[x]$ ise $m_\alpha$, katsayıları tam sayı olan ve kökü $\alpha$ olan monik bir polinomdur, dolayısıyla $\alpha \in \mathcal{O}_K$ olur. Tersine, $\mathbb{Z}$ bir tek türlü çarpanlama bölgesidir, dolayısıyla tam kapalıdır (A7, @prop:intx-ufd-normal). O zaman A7, @lem:intx-minpoly, $\mathbb{Z}$ üzerinde tam olan bir elemanın minimal polinomunun $\mathbb{Z}[x]$ içinde bulunduğunu söyler.
:::

::: lean prop:nfld-minimal-polynomial
:::

@exr:nfld-minpoly ikinci yarıyı A7 olmadan, Gauss lemmasından ispatlar. Önerme, bir programın çalıştırabileceği bir test verir: @alg:nfld-arithmetic ile $m_\alpha$'yı bulun ve paydalarına bakın. $\alpha = \sqrt 2/2$ için minimal polinom $x^2 - \tfrac12$'dir, dolayısıyla $\alpha$ bir tam sayı değildir.

::: proposition prop:nfld-fractions (Tam sayılar ve kesirler)
$K$ bir sayı cismi olsun.

1. $\mathcal{O}_K \cap \mathbb{Q} = \mathbb{Z}$.
2. Her $\alpha \in K$, $\beta \in \mathcal{O}_K$ ve $m$ pozitif bir tam sayı olmak üzere $\beta/m$ biçimindedir. Demek ki $K$, $\mathcal{O}_K$'nin kesirler cismidir ve bir $\theta \in \mathcal{O}_K$ için $K = \mathbb{Q}(\theta)$ olur.
3. $K$'nin $\mathcal{O}_K$ üzerinde tam olan bir elemanı $\mathcal{O}_K$'nin içindedir.
4. $\mathcal{O}_K$'nin sıfırdan farklı her ideali pozitif bir tam sayı içerir.
:::

::: proof
1. $c \in \mathbb{Q}$ sayısının minimal polinomu $x - c$'dir, dolayısıyla iddia @prop:nfld-minimal-polynomial önermesidir.
2. İlk iddia, $A = \mathbb{Z}$ için A7, @lem:intx-denominators lemmasıdır; oradaki tam sayı negatifse işaretini değiştirin. $K = \mathbb{Q}(\alpha)$ ve $\alpha = \beta/m$ ise $K = \mathbb{Q}(\beta)$ olur.
3. Bu, $\mathbb{Z} \subseteq \mathcal{O}_K \subseteq \mathcal{O}_K[\alpha]$ için A7, @prop:intx-tower önermesinin 4. maddesidir.
4. $\beta \neq 0$, $I$ idealinin içinde olsun ve minimal polinomu $x^d + a_1x^{d-1} + \dots + a_d$ olsun. Bütün $a_i$'ler $\mathbb{Z}$'nin içindedir ve $a_d \neq 0$'dır, çünkü polinom indirgenemezdir ve $\beta \neq 0$'dır. O zaman $a_d = -\beta(\beta^{d-1} + a_1\beta^{d-2} + \dots + a_{d-1})$, $\beta\mathcal{O}_K \subseteq I$'nın içindedir, $\lvert a_d \rvert$ de öyledir.
:::

::: lean prop:nfld-fractions
:::

::: pitfall pit:nfld-monic (Paydaların büyüklüğüne değil, minimal polinoma bakın)
$(1 + \sqrt 5)/2$ sayısı, yazılışında bir payda olsa da bir tam sayıdır. $(1 + \sqrt 3)/2$ sayısı, aynı görünse de bir tam sayı değildir. Katsayıları tam sayı olan ama monik olmayan bir polinom hiçbir şey ispatlamaz: $\tfrac12$, $2x - 1$'in bir köküdür. Bir katsayısı kesir olan bir monik polinom da $\alpha$'nın tam sayı olmadığını ispatlamaz. $1$ sayısı $(x - 1)(x - \tfrac12)$'nin bir köküdür. Yalnızca minimal polinom belirler.
:::

Önermenin 1. maddesi, tam sayı sözcüğünün nedenidir: daha büyük bir cismin tam sayısı olan bir rasyonel sayı, eski anlamda bir tam sayıdır. 3. madde gereğince $\mathcal{O}_K$'de hiçbir şey eksik değildir.

## Kuadratik cisimler

Her kuadratik cisim, yalnız bir karesiz $d \neq 0, 1$ tam sayısı için $\mathbb{Q}(\sqrt d)$'dir. A7, @prop:intx-quadratic tam sayıları buldu.

::: example ex:nfld-quadratic (Kuadratik cisimlerin tam sayıları)
$d \neq 0, 1$ karesiz olsun. $\mathbb{Q}(\sqrt d)$'nin tam sayılar halkası, aşağıdaki $\omega$ ile $\mathbb{Z} + \mathbb{Z}\omega$'dır:
$$ \omega = \begin{cases} \sqrt d & \text{eğer } d \equiv 2, 3 \pmod 4, \\ (1 + \sqrt d)/2 & \text{eğer } d \equiv 1 \pmod 4. \end{cases} $$ {#eq:nfld-omega}
Demek ki $\mathbb{Z}[i]$, $\mathbb{Z}[\sqrt{-2}]$, $\mathbb{Z}[\sqrt{-5}]$ ve $\mathbb{Z}[\sqrt{10}]$ tam sayılar halkalarıdır. $-26 \equiv 2 \pmod 4$ olduğundan $\mathbb{Z}[\sqrt{-26}]$ de öyledir; bu, @sec:nfld-opening kısmının birinci sorusunu yanıtlar. $d = -23 \equiv 1 \pmod 4$ için tam sayılar $a + b(1 + \sqrt{-23})/2$ sayılarıdır ve $\omega$, $x^2 - x + 6$'nın bir köküdür.
:::

$d \equiv 1 \pmod 4$ için $\mathbb{Z}[\sqrt d]$ halkası fazla küçüktür. @fig:nfld-rings bunu $d = -3$ için gösterir: tam sayıların yarısı eksiktir. @fig:nfld-lattices, tam sayılar kafesinin $d < 0$ için aldığı iki biçimi gösterir: dikdörtgenlerden oluşan bir biçim ve satırları yarım birim kaymış olan bir biçim.

::: figure fig:nfld-rings {fig=t2-nfld-rings width=0.75}
$\omega = (1 + \sqrt{-3})/2$ olmak üzere $\mathbb{Q}(\sqrt{-3})$'ün tam sayıları. Dolu noktalar $\mathbb{Z}[\sqrt{-3}]$'tür, içi boş noktalar ise onun eksik bıraktığı tam sayılardır. $\mathbb{Z}[\sqrt{-3}]$'ün boyalı hücresinin alanı, kenarları $1$ ve $\omega$ olan hücrenin alanının iki katıdır.
:::

::: figure fig:nfld-lattices {fig=t2-nfld-lattices width=0.95}
$\mathbb{Q}(\sqrt{-5})$'in ve $\mathbb{Q}(\sqrt{-23})$'ün karmaşık düzlemdeki tam sayıları, aynı ölçekte, her biri @eq:nfld-omega ile verilen $1, \omega$ tabanının hücresiyle birlikte.
:::

## Gizlenen bir kübik tam sayı

$\mathbb{Q}(\sqrt[3]{2})$ ve $\mathbb{Q}(\sqrt[3]{10})$ içinde, $u, v, w \in \mathbb{Z}$ olmak üzere $u + v\theta + w\theta^2$ sayıları tam sayılardır. Başkaları var mıdır?

::: example ex:nfld-cbrt10 (Paydası 3 olan bir tam sayı)
$\theta = \sqrt[3]{10}$ ve $b = (1 + \theta + \theta^2)/3$ olsun. @ex:nfld-cbrt10-inverse gereğince $b = 3/(\theta - 1)$, dolayısıyla $\theta = 1 + 3/b = (b + 3)/b$ olur. Küpünü almak $(b + 3)^3 = 10b^3$, yani $9b^3 - 9b^2 - 27b - 27 = 0$ verir, dolayısıyla $b$ şunun bir köküdür:
$$ x^3 - x^2 - 3x - 3 . $$
Demek ki $b$, paydasına karşın, $\mathbb{Q}(\sqrt[3]{10})$'un bir tam sayısıdır.
:::

$b$ sayısı ve $\mathbb{Z}[\theta]$ halkası daha büyük bir halka üretir. Çarpımlar şunlardır:
$$ b\theta = b + 3, \qquad b^2 = b + 2 + \theta, \qquad \theta^2 = 3b - 1 - \theta . $$ {#eq:nfld-cbrt10-products}
Birincisi $b(\theta - 1) = 3$'ten çıkar. $b^3 - b^2 - 3b - 3 = 0$'ı $b$'ye bölmek $b^2 = b + 3 + 3/b$ verir ve $3/b = \theta - 1$'dir. Üçüncüsü $b$'nin tanımıdır. Demek ki $u, v, w$ tam sayılarıyla $u + v\theta + wb$ toplamları bir $R$ halkası oluşturur. Bir grup olarak $R$, $\mathbb{Z}[\theta]$'yı indeksi $3$ olacak biçimde içerir: $u + v\theta + wb$ sayısı ancak ve ancak $3 \mid w$ ise $\mathbb{Z}[\theta]$'nın içindedir. @fig:nfld-cubic-integer iki kafesi çizer.

::: figure fig:nfld-cubic-integer {fig=t2-nfld-cubic-integer width=0.95}
$\mathbb{Q}(\sqrt[3]{10})$'un $u + v\theta + w\theta^2$ sayısı, $(u, v, w)$ noktası olarak çizilmiştir. Solda: $\mathbb{Z}[\theta]$'nın bir hücresi ve $R$ halkasının onun köşegeni üzerinde eklediği iki nokta, $b$ ve $2b$. Sağda: aynı noktaların $w$-ekseni boyunca görünüşü. Dolu noktalar $\mathbb{Z}[\theta]$'dır ve eklenen her noktanın yanında, onun $w$ koordinatının kesirli kısmı yazılıdır.
:::

$R$ cismin bütün tam sayılarını içerir mi? Bir tam sayılar listesinin ne zaman eksiksiz olduğunu söyleyen bir araca ihtiyacımız var. Bölüm 2 bu aracı kurar ve $R$'nin $\mathbb{Q}(\sqrt[3]{10})$'un tam sayılar halkasının tamamı olduğunu ve $\mathbb{Q}(\sqrt[3]{2})$'nin $\mathbb{Z}[\sqrt[3]{2}]$'nin dışında tam sayısı olmadığını gösterir.

::: check chk:nfld-integers
1. $\sqrt 7/2$, $(3 + \sqrt{-7})/2$ ve $(1 + i)/\sqrt 2$ sayılarından hangileri cebirsel tam sayılardır?
2. $\mathbb{Z}[\sqrt{-5}]$'in $1 + \sqrt{-5}$ ile üretilen idealinde pozitif bir tam sayı bulun.
3. @ex:nfld-cbrt10 örneğinin gösterimiyle $b\theta^2$'yi $u + v\theta + wb$ olarak yazın.
:::
