---
title: "Sınıf grubu sonludur"
source: content/T2-algebraic-number-theory/06-class-group/02-fcls-finite.md
source_hash: "c33c2191"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 5 her idealde küçük bir eleman buldu: $\mathcal{O}_K$'nin sıfırdan farklı her $\mathfrak{a}$ ideali, $\lvert\operatorname{N}(\alpha)\rvert \leq M_K\operatorname{N}\mathfrak{a}$ olan bir $\alpha \neq 0$ içerir (@thm:geon-small-element). Burada $K$, derecesi $n$ olan ve $r_2$ karmaşık gömme çifti bulunan bir sayı cismidir ve
$$ M_K = \Bigl( \frac4\pi \Bigr)^{r_2}\frac{n!}{n^n}\sqrt{\lvert d_K \rvert} $$
sayısı onun Minkowski sınırıdır (@eq:geon-mk). Bu kısımda küçük elemanı, her sınıfta küçük bir ideale dönüştürürüz.

## Her sınıfta küçük idealler

$\mathfrak{a}$'nın $\alpha$ elemanı ikinci bir ideal verir. $(\alpha) \subseteq \mathfrak{a}$ olduğundan $\mathfrak{a}$ ideali $(\alpha)$'yı böler (@prop:idfn-divides), dolayısıyla $\mathcal{O}_K$'nin bir $\mathfrak{c}$ ideali ile $(\alpha) = \mathfrak{a}\mathfrak{c}$ olur. Norm çarpımsaldır (@thm:idfn-norm-multiplicative) ve $(\alpha)$'nın normu $\lvert\operatorname{N}(\alpha)\rvert$'dır (@prop:idfn-norm-principal). Demek ki şu geçerlidir:
$$ \operatorname{N}\mathfrak{c} = \frac{\lvert\operatorname{N}(\alpha)\rvert}{\operatorname{N}\mathfrak{a}} \leq M_K . $$
Yeni $\mathfrak{c}$ ideali küçüktür, ama $\mathfrak{a}$'nın sınıfında değil, $[\mathfrak{c}] = [\mathfrak{a}]^{-1}$ sınıfındadır. Demek ki verilen bir $c$ sınıfında küçük bir ideal bulmak için teoremi $c^{-1}$ ters sınıfının bir idealine uygularız.

::: theorem thm:fcls-finite (Sınıf grubu sonludur)
$K$ bir sayı cismi olsun. $\operatorname{Cl}(K)$'nin her sınıfı, $\mathcal{O}_K$'nin $\operatorname{N}\mathfrak{c} \leq M_K$ olan bir $\mathfrak{c}$ idealini içerir. Demek ki $\operatorname{Cl}(K)$ sonlu bir gruptur.
:::

::: proof
$c$ bir sınıf olsun. Her sınıf $\mathcal{O}_K$'nin bir idealini içerir, çünkü bir $\mathfrak{b}$ kesirli ideali ve uygun bir pozitif $m$ tam sayısı için $m\mathfrak{b} \subseteq \mathcal{O}_K$'dir. $c^{-1}$ sınıfında böyle bir $\mathfrak{a}$ ideali seçin. @thm:geon-small-element gereğince $\mathfrak{a}$'da $\lvert\operatorname{N}(\alpha)\rvert \leq M_K\operatorname{N}\mathfrak{a}$ olan bir $\alpha \neq 0$ vardır. Yukarıdaki gibi, $\mathcal{O}_K$'nin $\operatorname{N}\mathfrak{c} \leq M_K$ olan bir $\mathfrak{c}$ ideali ile $(\alpha) = \mathfrak{a}\mathfrak{c}$ olur. $\operatorname{Cl}(K)$'de $(\alpha)$'nın sınıfı $1$'dir, dolayısıyla $[\mathfrak{c}] = [\mathfrak{a}]^{-1} = c$ olur.

Demek ki her sınıf, normu en çok $M_K$ olan ideallerden birini içerir. Böyle yalnızca sonlu sayıda ideal vardır (@prop:idfn-finite) ve bunların her biri tek bir sınıfta bulunur. Demek ki yalnızca sonlu sayıda sınıf vardır.
:::

::: lean thm:fcls-finite
:::

Bu sonuca **sınıf grubunun sonluluğu** (finiteness of the class group) denir. Bölüm 3'ün verdiği sözü tutar; o bölüm bunu yalnızca sanal kuadratik cisimler için ispatlamıştı (@prop:idfn-class-bound). İspat bir hesaplama yolu da verir. Normu en çok $M_K$ olan idealler sonlu bir liste oluşturur ve her sınıfın bu listede bir üyesi vardır. Teoremin söylemediği şey, listedeki hangi ideallerin aynı sınıfta olduğudur. Bu, sonraki iki kısmın işidir.

::: definition def:fcls-class-number (Sınıf sayısı)
$\operatorname{Cl}(K)$'nin mertebesine $K$'nin **sınıf sayısı** (class number) denir ve bu sayı $h_K$ diye yazılır.
:::

::: lean def:fcls-class-number
:::

Demek ki ancak ve ancak $\mathcal{O}_K$'nin her ideali esas ise $h_K = 1$'dir ve o zaman $\mathcal{O}_K$'de tek türlü çarpanlama geçerlidir (@prop:dede-class-trivial). Bir gerçek kuadratik cisim için $h_K$, Bölüm 8'in dar sınıf grubunun değil, Bölüm 3'ün sınıf grubunun mertebesidir.

## İlk sonuçlar

Sonlu bir grubun bir elemanının mertebesi grubun mertebesini böler. Demek ki sıfırdan farklı her $\mathfrak{a}$ kesirli ideali için $\mathfrak{a}^{h_K}$ esastır. @lem:idfn-power-principal ile, Bölüm 3'ün tek tek cisimler için kullandığı kuralı elde ederiz: $\mathfrak{a}^m$ esas ise ve $m$, $h_K$ ile aralarında asal ise $\mathfrak{a}$ esastır. @sec:fcls-equations kısmı bunu $m = 3$ ile uygular.

$M_K < 2$ olan bir cisim için $h_K = 1$'dir. Gerçekten, normu $1$ olan biricik ideal $\mathcal{O}_K$'dir, dolayısıyla her sınıf $\mathcal{O}_K$'yi içerir ve yalnız bir sınıf vardır. Bu, sekiz kuadratik cismin işini bitirir. Bunların altısı aşağıdadır; $\mathbb{Q}(\sqrt{-7})$ ve $\mathbb{Q}(\sqrt{13})$ ise bir alıştırmada ve kısım sonu sorularında okura bırakılmıştır. $\mathbb{Q}(\sqrt2)$, $\mathbb{Q}(\sqrt3)$ ve $\mathbb{Q}(\sqrt5)$ gerçek cisimleri için $r_2 = 0$'dır ve $\frac12\sqrt{d_K}$ sınırları şunlardır:
$$ \tfrac12\sqrt8 = 1.414\ldots, \qquad \tfrac12\sqrt{12} = 1.732\ldots, \qquad \tfrac12\sqrt5 = 1.118\ldots . $$
$\mathbb{Q}(i)$, $\mathbb{Q}(\sqrt{-2})$ ve $\mathbb{Q}(\sqrt{-3})$ sanal cisimleri için $r_2 = 1$'dir ve $\frac2\pi\sqrt{\lvert d_K\rvert}$ sınırları $1.273\ldots$, $1.800\ldots$ ve $1.102\ldots$'dir. Demek ki altı tam sayılar halkasının hepsi birer esas ideal bölgesidir ve onlarda tek türlü çarpanlama geçerlidir. $\mathbb{Z}[i]$ ve $\mathbb{Z}[\sqrt{-2}]$ için T1'in teorisi bunu kalanlı bir bölmeyle ispatladı.

::: example ex:fcls-minus-5 (Bir kez daha $\mathbb{Q}(\sqrt{-5})$ cismi)
Burada $d_K = -20$ ve $M_K = \frac2\pi\sqrt{20} = 2.847\ldots$'dir. Normu en çok $2$ olan idealler, $\mathcal{O}_K$ ve normu $2$ olan ideallerdir. $2$ dallandığından $\mathfrak{p}_2 = (2, 1 + \sqrt{-5})$ ile $(2) = \mathfrak{p}_2^2$ olur ve $\mathfrak{p}_2$, normu $2$ olan biricik idealdir. Demek ki $h_K \leq 2$'dir. Normu $2$ olan bir $a + b\sqrt{-5}$ elemanı, tam sayılarda çözümü olmayan $a^2 + 5b^2 = 2$ denklemini çözerdi. Demek ki $\mathfrak{p}_2$ esas değildir ve $h_K = 2$'dir. Bu, aynı sonucu daha çok çalışmayla ispatlayan A7 ile uyuşur (@prop:dede-class-z-sqrt-5).
:::

@prop:idfn-class-bound önermesinin sanal kuadratik cisimler için verdiği sınır $\sqrt{\lvert d_K\rvert/3} = 0.577\ldots\sqrt{\lvert d_K\rvert}$'dir. Bu, $M_K = 0.636\ldots\sqrt{\lvert d_K\rvert}$'den küçüktür, çünkü bir düzlem kafesinin en kısa vektörü, dışbükey bir cisimden daha keskin bir araçtır. Bir hesap için küçük olan sınır daha iyidir. @thm:fcls-finite teoreminin önemi, her derecede geçerli olmasındadır.

## Sınır ne kadar büyüktür?

Sabit tutulan bir $n$ derecesi ve imza için $M_K$, $\sqrt{\lvert d_K\rvert}$'nin bir sabit katıdır. $\frac{n!}{n^n}(\frac4\pi)^{r_2}$ sabiti hızla azalır: $n = 2, 3, 4, 6$ ve tümüyle karmaşık bir cisim için (ya da $n = 3$ için $r_2 = 1$ iken) $0.637$, $0.283$, $0.152$ ve $0.032$'dir. Ama diskriminant daha hızlı büyür. Derecesi $6$ olan $\mathbb{Q}(\zeta_7)$ siklotomik cismi için $\lvert d_K \rvert = 7^5$ ve $M_K = 4.13$'tür. Derecesi $10$ olan $\mathbb{Q}(\zeta_{11})$ için $\lvert d_K \rvert = 11^9$ ve $M_K = 58.96$'dır. Derecesi $22$ olan $\mathbb{Q}(\zeta_{23})$ için sınır yaklaşık $9.3 \cdot 10^6$'dır ve Bölüm 9 orada başka yollarla mertebesi $3$ olan bir sınıf bulur. Demek ki sınır küçük cisimler için bir araçtır. Onun altındaki ideallerin sayısı $h_K$ için yalnızca bir üst sınırdır ve çoğu zaman zayıf bir sınırdır.

::: check chk:fcls-finite
1. $\mathbb{Q}(\sqrt{-11})$ ve $\mathbb{Q}(\sqrt{13})$ için $M_K$'yi hesaplayın ve her iki sınıf sayısının da $1$ olduğu sonucuna varın.
2. İspatta @thm:geon-small-element teoremini $c$ sınıfının kendisinin bir idealine uygularsak küçük $\mathfrak{c}$ idealini hangi sınıf içerir? Argüman neden yine de her sınıfta küçük bir ideal olduğunu gösterir?
3. $h_K = 4$ ve $\mathfrak{a}^6$ esas olsun. $[\mathfrak{a}]$'nın olası mertebeleri nelerdir?
:::
