---
title: "Tam sayılar halkası bir Dedekind bölgesidir"
source: content/T2-algebraic-number-theory/03-ideal-factorization/02-idfn-dedekind.md
source_hash: "7f44e6bf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

A7 asıl işi bütün bir halka sınıfı için yaptı. Bu kısımda onu sayı cisimlerine uyguluyor ve ortaya çıkan asallara bakıyoruz. $K$, derecesi $n$ olan bir sayı cismidir.

## Bir sayı cisminin asalları

$\mathcal{O}_K$ halkası, $\mathbb{Z}$'nin $K$ içindeki [[integral-closure|tam kapanışıdır]] ve $\mathbb{Z}$ bir [[dedekind-domain|Dedekind bölgesidir]]. Demek ki A7, @prop:dede-closure gereğince $\mathcal{O}_K$ bir Dedekind bölgesidir. A7, @thm:dede-factorization gereğince $\mathcal{O}_K$'nin sıfırdan farklı her ideali, sıfırdan farklı asal ideallerin bir çarpımıdır ve çarpanlar sıra farkıyla biriciktir. Bu, A4'ün bütün cebirsel tam sayı halkaları için ifade ettiği Dedekind teoremidir.

::: definition def:idfn-prime (Bir sayı cisminin asalı)
$\mathcal{O}_K$'nin sıfırdan farklı bir asal idealine, bir $K$ **sayı cisminin asalı** (prime of a number field) denir.
:::

::: lean def:idfn-prime
:::

Demek ki $\mathbb{Q}$'nun bir $\mathfrak{p}$ asalı bir $p\mathbb{Z}$ idealidir. “Asal sayı” ise her zaman $\mathbb{Z}$'nin pozitif bir asalıdır.

::: proposition prop:idfn-primes (Asallar ve asal sayılar)
$\mathfrak{p}$, $K$'nin bir asalı olsun.

1. $\mathfrak{p}$ tek bir $p$ asal sayısı içerir ve $\mathfrak{p} \cap \mathbb{Z} = p\mathbb{Z}$ olur.
2. $\mathfrak{p}$ maksimaldir ve $\mathcal{O}_K/\mathfrak{p}$, $1 \leq f \leq n$ olmak üzere $p^f$ elemanlı sonlu bir cisimdir.
3. Her $p$ asal sayısı için, $K$'nin $p$'yi içeren asalları $p\mathcal{O}_K$ idealinin asal çarpanlarıdır. Bunlardan en az bir tane vardır ve sayıları sonludur.
:::

::: lean prop:idfn-primes
:::

İspat @exr:idfn-primes alıştırmasıdır. 3. maddedeki asalların $p$'nin üstünde olduğunu söyleriz. $\mathbb{Z}[\sqrt{-5}]$ içinde $\mathfrak{p}_2$ ideali $2$'nin üstündeki biricik asaldır, $\mathfrak{p}_3$ ve $\mathfrak{p}_3'$ ise $3$'ün üstündeki iki asaldır. Bölüm 4, herhangi bir sayı cisminde $p$'nin üstündeki asalları bulur.

## İçermek bölmektir

A7'nin aynı teoremi gereğince $\mathcal{O}_K$'nin sıfırdan farklı her $\mathfrak{a}$ [[fractional-ideal|kesirli idealinin]] biricik bir
$$ \mathfrak{a} = \prod_{\mathfrak{p}} \mathfrak{p}^{v_{\mathfrak{p}}(\mathfrak{a})} $$ {#eq:idfn-factorization}
ayrılışı vardır; üsler $\mathbb{Z}$'dedir ve hemen hemen hepsi $0$'dır. $\alpha \in K$, $\alpha \neq 0$ için $v_{\mathfrak{p}}(\alpha\mathcal{O}_K)$ üssü yerine $v_{\mathfrak{p}}(\alpha)$ yazıyoruz. Örneğin $\mathbb{Z}[\sqrt{-26}]$ içinde @eq:idfn-27 eşitliği $v_{\mathfrak{q}}(3) = 1$ ve $v_{\mathfrak{q}}(\beta) = 3$ ve $v_{\mathfrak{q}}(\beta') = 0$ verir. Demek ki $v_{\mathfrak{q}}(\beta/3) = 2$ ve $v_{\mathfrak{q}'}(\beta/3) = -1$'dir ve $\beta/3$ bir tam sayı değildir.

::: proposition prop:idfn-divides (İçermek bölmektir) {lean="none: this library has it only for integral ideals, not for fractional ideals"}
$\mathcal{O}_K$'nin sıfırdan farklı $\mathfrak{a}$ ve $\mathfrak{b}$ kesirli idealleri için aşağıdakiler denktir:

1. $\mathfrak{a} \subseteq \mathfrak{b}$;
2. $\mathcal{O}_K$'nin bir $\mathfrak{c}$ ideali için $\mathfrak{a} = \mathfrak{b}\mathfrak{c}$;
3. $K$'nin bütün $\mathfrak{p}$ asalları için $v_{\mathfrak{p}}(\mathfrak{a}) \geq v_{\mathfrak{p}}(\mathfrak{b})$.

Özel olarak, sıfırdan farklı her $\alpha \in K$ için, ancak ve ancak bütün $\mathfrak{p}$'ler için $v_{\mathfrak{p}}(\alpha) \geq v_{\mathfrak{p}}(\mathfrak{b})$ ise $\alpha \in \mathfrak{b}$ olur.
:::

::: proof
$\mathfrak{c} = \mathfrak{a}\mathfrak{b}^{-1}$ olsun. $\mathfrak{a} \subseteq \mathfrak{b}$ ise $\mathfrak{c} \subseteq \mathfrak{b}\mathfrak{b}^{-1} = \mathcal{O}_K$ olur, dolayısıyla $\mathfrak{c}$, $\mathcal{O}_K$'nin bir idealidir ve $\mathfrak{a} = \mathfrak{b}\mathfrak{c}$'dir. Tersine $\mathfrak{b}\mathfrak{c} \subseteq \mathfrak{b}$'dir. Demek ki 1 ile 2 denktir. A7, @thm:dede-factorization teoreminin birinci maddesi gereğince $\mathcal{O}_K$'nin bir $\mathfrak{c}$ idealinin üsleri en az $0$'dır ve üsleri böyle olan bir çarpım $\mathcal{O}_K$'nin bir idealidir. Bu, 2 ile 3'ün denkliğini verir. Son ifade $\mathfrak{a} = \alpha\mathcal{O}_K$ durumudur.
:::

Bu yüzden $\mathfrak{a} \subseteq \mathfrak{b}$ olduğunda $\mathfrak{b}$'nin $\mathfrak{a}$'yı böldüğünü söyleriz. Bölen, büyük olan idealdir. A7, @eq:dede-exponents kuralları şimdi $\mathbb{Z}$'deki gibi okunur: çarpımlar üsleri toplar, $\mathfrak{a} + \mathfrak{b}$ toplamı en büyük ortak bölendir ve $\mathfrak{a} \cap \mathfrak{b}$ kesişimi en küçük ortak kattır. İki ideal ancak ve ancak hiçbir asal ikisini birden bölmüyorsa [[coprime-ideals|aralarında asaldır]], yani $\mathfrak{a} + \mathfrak{b} = \mathcal{O}_K$'dir.

::: example ex:idfn-divisors-six (6'nın bütün bölenleri)
@ex:idfn-six gereğince $\mathbb{Z}[\sqrt{-5}]$ içinde $(6) = \mathfrak{p}_2^2\,\mathfrak{p}_3\,\mathfrak{p}_3'$ olur. Demek ki $6$'yı içeren tam $3 \cdot 2 \cdot 2 = 12$ ideal vardır; üslerin her seçimi için bir tane. @fig:idfn-lattice bunları gösterir. Altısının bir üreteci vardır: $1, 2, 3, 6, \alpha, \alpha'$. $6$ sayısının, işaret farkıyla, yalnızca bu bölenleri vardır.
:::

::: figure fig:idfn-lattice {fig=t2-idfn-lattice width=0.8}
$\mathbb{Z}[\sqrt{-5}]$'in $(6)$'yı bölen $12$ ideali. Bir ideal, bir başkasının bir asalla çarpımı olduğunda ikisini bir çizgi birleştirir ve büyük olan ideal yukarıdadır. İşaretli idealler esas olanlardır.
:::

İdeallerin çarpanlara tek türlü ayrılışı, @sec:idfn-opening kısmının bir adımını onarır.

::: proposition prop:idfn-product-power (Bir kuvvet olan bir çarpım)
$\mathfrak{a}$ ve $\mathfrak{b}$, $\mathcal{O}_K$'nin sıfırdan farklı ve aralarında asal idealleri olsun; bir $\mathfrak{c}$ ideali ve $m \geq 1$ için $\mathfrak{a}\mathfrak{b} = \mathfrak{c}^m$ olsun. O zaman $\mathfrak{a}$ ve $\mathfrak{b}$, ideallerin $m$-inci kuvvetleridir.
:::

::: proof
Her $\mathfrak{p}$ asalı için $v_{\mathfrak{p}}(\mathfrak{a})$ ve $v_{\mathfrak{p}}(\mathfrak{b})$'den biri $0$'dır ve toplamları $m\,v_{\mathfrak{p}}(\mathfrak{c})$'dir. Demek ki her $\mathfrak{p}$ için iki üs de $m$'ye bölünür.
:::

::: lean prop:idfn-product-power
:::

Sayılar için bu ifadenin önünde iki engel vardır. Çarpanları aralarında asal olan bir $\beta\gamma = \delta^m$ çarpımı, önerme gereğince $(\beta) = \mathfrak{a}^m$ verir. Ama $\mathfrak{a}$'nın üreteci olmayabilir; $\mathfrak{a} = (\varepsilon)$ ise de $\beta$, ancak bir birim çarpanı farkıyla $\varepsilon^m$'dir. @sec:idfn-classes kısmındaki sınıf grubu birinci engeli ölçer, Bölüm 7 ise ikincisini inceler.

::: check chk:idfn-dedekind
1. $\mathbb{Z}[\sqrt{-5}]$'in hangi idealleri $2$'yi içerir? Hangileri $1 + \sqrt{-5}$'i içerir?
2. $\mathfrak{p}_2^2 + \mathfrak{p}_2\mathfrak{p}_3$ ve $\mathfrak{p}_2^2 \cap \mathfrak{p}_2\mathfrak{p}_3$'ü asalların çarpımları olarak bulun. Bunlardan biri esas mıdır?
3. $\mathbb{Z}$ içinde, aralarında asal $a$ ve $b$ ile $ab = c^2$ denklemi $a$'nın bir kare olduğunu söylemez. Bu hangi engeldir?
:::
