---
title: "Bir doğru üzerinde birimler"
source: content/T2-algebraic-number-theory/07-unit-theorem/01-unth-opening.md
source_hash: "498d8565"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathcal{O}_K$'nin bir birimi, $\mathcal{O}_K$'de tersi olan bir elemandır. @prop:nrmd-units gereğince birimler, $\mathcal{O}_K$'nin normu $1$ ya da $-1$ olan elemanlarıdır. Çarpma altında bir $\mathcal{O}_K^{\times}$ grubu oluştururlar. Onlarla bir baş belası olarak karşılaştık. Bir $(\alpha)$ ideali üretecini yalnızca bir birim çarpanı farkıyla bilir. Aralarında asal olan tam sayıların bir çarpımı bir $m$-inci kuvvetse çarpanları yalnızca birim çarpanları farkıyla $m$-inci kuvvettir (@sec:idfn-dedekind). Denklem çözmek için birimleri bilmemiz gerekir. Grup ne kadar büyük olabilir?

Bir sanal kuadratik cisimde küçüktür. $a + b\sqrt{-5}$ için norm $a^2 + 5b^2$'dir ve bu yalnızca $a = \pm1$ ve $b = 0$ için $1$'dir. Normu $1$ olan noktalar bir elipsin üzerindedir ve bir elips sonlu sayıda kafes noktası içerir. $\sqrt2$ için elipsin yerini bir hiperbol çifti alır ve orada birimlerin sonu hiç gelmez.

::: example ex:unth-root-two ($\mathbb{Z}[\sqrt2]$'nin birimleri)
$\eta = 1 + \sqrt2$ olsun. Normu $-1$, tersi $\sqrt2 - 1$'dir. Demek ki $k \in \mathbb{Z}$ olan bütün $\pm\eta^k$'ler birimdir. Başka birim olmadığını gösteririz.

T1, $x^2 - 2y^2 = 1$'in çözümlerini betimler. $\sqrt2$'nin sürekli kesrinin periyodunun uzunluğu $1$'dir, dolayısıyla $x^2 - 2y^2 = -1$'in en küçük pozitif çözümü $\eta$'dır ve $\eta^2 = 3 + 2\sqrt2$ esas çözümdür (@thm:pell-negative). Bundan dolayı normu $1$ olan birimler $\pm\eta^{2k}$'lerdir (@thm:pell-all-solutions). $u$, normu $-1$ olan bir birimse $u\eta$'nın normu $1$'dir, dolayısıyla $u\eta = \pm\eta^{2k}$ ve $u = \pm\eta^{2k-1}$ olur.
:::

Demek ki $\mathbb{Z}[\sqrt2]$'nin birimleri bir işaret ve bir üsten ibarettir. Mutlak değer işareti unutur ve logaritma çarpımı bir toplama dönüştürür:
$$ \log\lvert\pm\eta^k\rvert = k\log(1 + \sqrt2) = k \cdot 0.881\ldots . $$
Bunlar @fig:unth-opening içindeki eşit aralıklı noktalardır. $\eta' = 1 - \sqrt2$ eşleniği için $\lvert\eta'\rvert = 1/\eta$'dır, dolayısıyla $\lvert u'\rvert$'nün logaritması $\lvert u\rvert$'nun logaritmasının ters işaretlisidir ve bize yeni bir şey söylemez.

Derecesi daha yüksek bir cisimde ne olur? Tablonun ikinci sütunundaki sayılar birimdir, çünkü üçüncü sütundaki sayıyla çarpımları $1$ ya da $-1$'dir.

| Cisim | Birim | İşaret farkıyla tersi |
| --- | --- | --- |
| $\mathbb{Q}(\sqrt[3]2)$ | $1 + \sqrt[3]2 + \sqrt[3]4$ | $\sqrt[3]2 - 1$ |
| $\mathbb{Q}(\sqrt[3]7)$ | $4 + 2\sqrt[3]7 + \sqrt[3]{49}$ | $2 - \sqrt[3]7$ |
| $a^3 + a^2 - 2a - 1 = 0$ olan $\mathbb{Q}(a)$ | $a$ | $a^2 + a - 2$ |
| aynı cisim | $1 + a$ | $a^2 - 2$ |

İlk iki cisimde her birim, işaret farkıyla, tablodakinin bir kuvveti midir? Üçüncü cisimde $a$ ve $1 + a$ bağımsız mıdır, yoksa birincinin bir kuvveti ikincinin bir kuvveti midir? Hangi cisimlerde üçüncü bir bağımsız birime yer vardır? Cevaplar tek bir fikirden gelir. Logaritmayı gömmelerin yalnızca birinde değil, her birinde alırız.

::: check chk:unth-opening
1. $1 + \sqrt2$'nin hangi kuvvetlerinin normu $1$'dir? $(1 + \sqrt2)^3$'ü $a + b\sqrt2$ biçiminde yazın ve tersini bulun.
2. $\mathbb{Z}[\sqrt3]$'ün bir $u > 1$ birimini ve onun normunu bulun.
3. $\sqrt[3]3 - 1$'in $\mathbb{Q}(\sqrt[3]3)$'ün tam sayılar halkasının bir birimi olmadığını, $\sqrt[3]9 - 2$'nin ise bir birim olduğunu gösterin.
:::
