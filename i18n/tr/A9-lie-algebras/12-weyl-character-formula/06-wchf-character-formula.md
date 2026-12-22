---
title: "Weyl karakter formülü"
source: content/A9-lie-algebras/12-weyl-character-formula/06-wchf-character-formula.md
source_hash: "0f044995"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir Verma modülünün karakteri Bölüm 11'den bilinmektedir. $\operatorname{ch} L(\lambda)$'yı böyle karakterlerin bir bileşimi olarak yazarız. Bundan sonra Casimir elemanı ve $W$ altındaki simetri, katsayılar için hiçbir seçenek bırakmaz.

## Sonsuz sayıda terimi olan karakterler

Bir Verma modülünün sonsuz sayıda ağırlığı vardır, dolayısıyla karakteri $\mathbb{Z}[\Lambda]$'da değildir. Daha büyük bir halkaya ihtiyacımız vardır.

$\mathcal{E}$, $f_\mu \in \mathbb{Z}$ olan ve şu koşulu sağlayan $f = \sum_{\mu \in H^*} f_\mu e^\mu$ formel toplamlarının kümesi olsun. Öyle sonlu sayıda $\nu_1, \dots, \nu_r \in H^*$ vardır ki $f_\mu \neq 0$ olan her $\mu$, bir $i$ için $\mu \leq \nu_i$'yi sağlar. Böyle toplamları terim terim toplarız ve şöyle çarparız:
$$ fg = \sum_{\sigma} \Bigl(\sum_{\mu + \nu = \sigma} f_\mu g_\nu\Bigr)e^\sigma . $$

Çarpım tanımlıdır, çünkü içteki toplam sonludur. $\mu + \nu = \sigma$ olmak üzere $\mu \leq \nu_i$ ve $\nu \leq \nu'_j$ olduğunu varsayalım. O zaman $\nu_i - \mu$ ve $\nu'_j - \nu$, $Q^+$'nın, toplamı $\nu_i + \nu'_j - \sigma$ olan elemanlarıdır. $Q^+$'nın bir elemanı, sonlu sayıda yolla $Q^+$'nın iki elemanının toplamıdır. Ayrıca $\sigma \leq \nu_i + \nu'_j$'dür, dolayısıyla $fg \in \mathcal{E}$'dir. Demek ki $\mathcal{E}$ değişmeli bir halkadır ve $\mathbb{Z}[\Lambda]$'yı bir alt halka olarak içerir. $W$ grubu $\mathbb{Z}[\Lambda]$ üzerinde etki eder ama $\mathcal{E}$ üzerinde etki etmez, çünkü $w$, yukarıdan sınırlı bir toplamı yukarıdan sınırlı olmayan bir toplama dönüştürebilir.

$V$, en yüksek ağırlığı $\lambda \in H^*$ olan bir en yüksek ağırlık modülü olsun. Ağırlık uzayları sonlu boyutludur ve ağırlıkları $\leq \lambda$'dır (@thm:hwm-structure). Demek ki $\operatorname{ch} V = \sum_\mu (\dim V_\mu)e^\mu$, $\mathcal{E}$'dedir; $\operatorname{ch}$'yi $V$'nin alt modülleri ve bölüm modülleri için de aynı biçimde tanımlarız. Bir $U$ alt modülü için $\operatorname{ch} V = \operatorname{ch} U + \operatorname{ch}(V/U)$ kuralı, @prop:wchf-character-ring önermesinin ispatıyla geçerlidir.

::: lemma lem:wchf-verma-character (Bir Verma modülünün karakteri) {lean="none: Mathlib has no Verma modules and no formal characters of modules of infinite dimension"}
$\mathcal{E}$'de Weyl paydasının tersi vardır ve her $\lambda \in H^*$ için
$$ \operatorname{ch} M(\lambda) = e^\lambda\prod_{\alpha \in \Phi^+} (1 - e^{-\alpha})^{-1}, \qquad D \cdot \operatorname{ch} M(\lambda) = e^{\lambda + \rho} . $$
:::

::: proof
$\alpha \in \Phi^+$ için $\sum_{a \geq 0} e^{-a\alpha}$ geometrik toplamı $\mathcal{E}$'dedir ve $1 - e^{-\alpha}$ ile çarpımı $1$'dir. Demek ki $1 - e^{-\alpha}$'nın tersi vardır. Bu terslerin bütün $\alpha \in \Phi^+$ üzerinden çarpımı, $\geq 0$ olan tam sayılardan oluşan bütün $(a_\alpha)$ aileleri üzerinden $e^{-\sum a_\alpha\alpha}$'nın toplamıdır. @def:hwm-partition-function gereğince bu şudur:
$$ \prod_{\alpha \in \Phi^+} (1 - e^{-\alpha})^{-1} = \sum_{\gamma \in Q^+} p(\gamma)\, e^{-\gamma} . $$ {#eq:wchf-partition}
@cor:hwm-verma-dims gereğince $\operatorname{ch} M(\lambda) = \sum_\gamma p(\gamma)e^{\lambda - \gamma}$'dır. Bu, birinci eşitliktir. İkincisini elde etmek için onu $D = e^\rho\prod (1 - e^{-\alpha})$ ile çarpın.
:::

## Verma karakterlerinin bir bileşimi

$\lambda \in \Lambda^+$ olsun. $\operatorname{ch} L(\lambda)$'da hangi $\operatorname{ch} M(\mu)$ karakterleri ortaya çıkabilir? Şunu koyalım:
$$ S = \{\mu \in H^* : \mu \leq \lambda \text{ ve } \lvert\mu + \rho\rvert = \lvert\lambda + \rho\rvert\} . $$
Bu $\mu$'ler $\lambda - Q^+ \subseteq \Lambda \subseteq E$ içindedir ve $\mu + \rho$, $E$'nin bir küresi üzerindedir. Bir kafesin bir küre üzerinde sonlu sayıda noktası vardır, dolayısıyla $S$ sonludur. @prop:wchf-casimir-value gereğince $c$ Casimir elemanı, en yüksek ağırlık $S$'de olduğunda, bir en yüksek ağırlık modülü üzerinde hep aynı sayı olarak etki eder.

::: lemma lem:wchf-verma-expansion (Verma karakterleri cinsinden açılım) {lean="none: needs Verma modules and composition series, which Mathlib does not have for Lie modules"}
$\lambda \in \Lambda^+$ ve $S$ yukarıdaki sonlu küme olsun. $\mu \in S$ için, $a_\lambda = 1$ olan öyle $a_\mu$ tam sayıları vardır ki
$$ \operatorname{ch} L(\lambda) = \sum_{\mu \in S} a_\mu \operatorname{ch} M(\mu) . $$
:::

::: proof
Plan, her $\operatorname{ch} M(\mu)$'yü, $\nu \in S$ olan $\operatorname{ch} L(\nu)$ karakterlerinin bir toplamı olarak yazmak ve sonra bir üçgen matrisin tersini almaktır.

*$M$'den $L$'ye.* $V$, en yüksek ağırlığı $\mu \in S$ olan bir en yüksek ağırlık modülü olsun. $\operatorname{ch} V$'nin, $\nu \in S$ ve $\nu \leq \mu$ olan $\operatorname{ch} L(\nu)$ karakterlerinin bir toplamı olduğunu gösteriyoruz. Sonlu ve $\geq 1$ olan $d(V) = \sum_{\nu \in S} \dim V_\nu$ üzerinde tümevarım kullanın. $V$ indirgenemez ise $V \cong L(\mu)$'dür. Değilse $V'$, $V$'nin maksimal alt modülü olsun. Bütün ağırlıkları $\leq \mu$'dür ve $\mu - Q^+$'nın yalnızca sonlu sayıda elemanı verilen bir elemandan yüksektir. Demek ki $V'$'nün maksimal bir $\nu$ ağırlığı vardır. Sıfırdan farklı bir $u \in V'_\nu$'yü $\mathfrak{n}^+$ sıfırlar, dolayısıyla $u$ bir en yüksek ağırlık vektörüdür.

$c$ elemanı $V$ üzerinde $\lvert\mu + \rho\rvert^2 - \lvert\rho\rvert^2$, $u$ üzerinde $\lvert\nu + \rho\rvert^2 - \lvert\rho\rvert^2$ olarak etki eder. İki sayı eşittir ve $\nu \leq \mu \leq \lambda$'dır. Demek ki $\nu \in S$'dir. $U = U(\mathfrak{g})u$ olsun. O zaman $U$ ve $V/U$, en yüksek ağırlıkları $S$'deki $\nu$ ve $\mu$ olan en yüksek ağırlık modülleridir. Demek ki $d(U) \geq 1$ ve $d(V/U) \geq 1$'dir ve $d(U) + d(V/U) = d(V)$'dir. Tümevarımla iki karakter de iddia edilen biçimde toplamlardır, dolayısıyla $\operatorname{ch} V$ de öyledir.

*$L$'den $M$'ye.* Bunu $V = M(\mu)$'ye uygulayın. $\mu$ ağırlığının $M(\mu)$'deki katlılığı $1$'dir, dolayısıyla $\operatorname{ch} L(\mu)$ tam olarak bir kez geçer. Demek ki $\mu \in S$ için şu eşitlik geçerlidir:
$$ \operatorname{ch} M(\mu) = \operatorname{ch} L(\mu) + \sum_{\nu \in S,\; \nu < \mu} b_{\mu\nu} \operatorname{ch} L(\nu) $$
Burada $b_{\mu\nu} \geq 0$'lar tam sayılardır. $S$'nin elemanlarını, daha küçük ağırlıklar önce gelecek biçimde numaralayın. O zaman bu eşitliklerin, elemanları tam sayı olan ve köşegeninde $1$ bulunan bir üçgen matrisi vardır. Tersi de aynı türdendir. Tersteki $\lambda$ satırı iddiayı verir.
:::

## Formül

::: theorem thm:wchf-character-formula (Weyl karakter formülü) {lean="none: Mathlib has no Weyl character formula in v4.36.0"}
$\lambda \in \Lambda^+$ olsun. O zaman
$$ \operatorname{ch} L(\lambda) = \frac{\displaystyle\sum_{w \in W} \varepsilon(w)\, e^{w(\lambda + \rho)}}{\displaystyle\sum_{w \in W} \varepsilon(w)\, e^{w\rho}} . $$ {#eq:wchf-character-formula}
:::

Bu, **Weyl karakter formülü**dür (Weyl character formula). $\mathbb{Z}[\Lambda]$'da $A_\rho \cdot \operatorname{ch} L(\lambda) = A_{\lambda + \rho}$ demektir. Halka bir tamlık bölgesidir ve $A_\rho \neq 0$'dır, dolayısıyla bu eşitlik $\operatorname{ch} L(\lambda)$'yı belirler.

::: proof
Plan, $D \cdot \operatorname{ch} L(\lambda)$'yı $\mathcal{E}$'de hesaplamaktır. Casimir elemanı ortaya çıkan ağırlıkları sınırlar, $W$ altındaki simetri ise soruyu baskın ağırlıklara indirger. Bunlardan yalnız biri kalır.

*Az sayıda ağırlık.* @lem:wchf-verma-expansion ve @lem:wchf-verma-character gereğince
$$ D \cdot \operatorname{ch} L(\lambda) = \sum_{\mu \in S} a_\mu\, D \cdot \operatorname{ch} M(\mu) = \sum_{\mu \in S} a_\mu e^{\mu + \rho}, \qquad a_\lambda = 1 . $$ {#eq:wchf-surviving}
Buradaki her $\mu$, $\mu \leq \lambda$'yı ve $\lvert\mu + \rho\rvert = \lvert\lambda + \rho\rvert$'yu sağlar.

*Simetri.* Sol taraf $\mathbb{Z}[\Lambda]$'nın iki elemanının çarpımıdır ve orada $W$ etki eder. @prop:wchf-denominator önermesinin ispatı gereğince $w(D) = \varepsilon(w)D$'dir ve $w(\operatorname{ch} L(\lambda)) = \operatorname{ch} L(\lambda)$'dır. Demek ki çarpım alternedir. @lem:wchf-alternating gereğince çarpım, $\mu + \rho$'su kesin baskın olan $\mu \in S$'ler üzerinden $a_\mu A_{\mu + \rho}$'ların toplamıdır.

*Tek bir baskın ağırlık.* $\mu + \rho$ kesin baskın olmak üzere $\mu \in S$ olsun. O zaman $\mu \in \Lambda^+$'dır ve $k_i \geq 0$ olmak üzere $\lambda - \mu = \sum k_i\alpha_i$'dir. Demek ki
$$ 0 = \lvert\lambda + \rho\rvert^2 - \lvert\mu + \rho\rvert^2 = (\lambda + \mu + 2\rho, \lambda - \mu) = \sum_{i=1}^{\ell} k_i\,(\lambda + \mu + 2\rho, \alpha_i) . $$
Her $(\lambda + \mu + 2\rho, \alpha_i)$ pozitiftir, çünkü $\lambda$ ve $\mu$ baskındır ve $(\rho, \alpha_i) > 0$'dır. Demek ki bütün $k_i$'ler $0$'dır ve $\mu = \lambda$'dır. Bu nedenle $D \cdot \operatorname{ch} L(\lambda) = a_\lambda A_{\lambda + \rho} = A_{\lambda + \rho}$'dur. @prop:wchf-denominator gereğince $D = A_\rho$'dur.
:::

İspat, $Z(\mathfrak{g})$ merkezinden yalnızca Casimir elemanını kullandı, @thm:wchf-harish-chandra teoremini kullanmadı. @exr:wchf-laplacian, Verma modülleri olmadan ikinci bir ispat verir.

@eq:wchf-surviving gereğince bütün $a_\mu$'leri de biliyoruz. $S$'nin $a_\mu \neq 0$ olan elemanları $w(\lambda + \rho) - \rho$'lardır ve bunlar için $a_\mu = \varepsilon(w)$'dir, dolayısıyla
$$ \operatorname{ch} L(\lambda) = \sum_{w \in W} \varepsilon(w) \operatorname{ch} M(w(\lambda + \rho) - \rho) . $$ {#eq:wchf-verma-sum}
$\mathfrak{sl}_2$ için bu, $\operatorname{ch} V(m) = \operatorname{ch} M(m) - \operatorname{ch} M(-m - 2)$'dir.

## Örnekler

::: example ex:wchf-lambda-rho ($L(\rho)$ modülü)
$\lambda = \rho$ olsun. Pay $A_{2\rho}$'dur. $e^\mu \mapsto e^{2\mu}$ olan $\mathbb{Z}[\tfrac12\Lambda] \to \mathbb{Z}[\Lambda]$ halka homomorfizması $A_\rho$'yu $A_{2\rho}$'ya götürür. Demek ki payda özdeşliği gereğince $A_{2\rho} = \prod (e^\alpha - e^{-\alpha})$'dır. Her çarpan $(e^{\alpha/2} - e^{-\alpha/2})(e^{\alpha/2} + e^{-\alpha/2})$'dir ve
$$ \operatorname{ch} L(\rho) = \prod_{\alpha \in \Phi^+} (e^{\alpha/2} + e^{-\alpha/2}) = e^\rho\prod_{\alpha \in \Phi^+} (1 + e^{-\alpha}) . $$ {#eq:wchf-rho-module}
Demek ki $N = \lvert\Phi^+\rvert$ olmak üzere $\dim L(\rho) = 2^N$'dir. $\mathfrak{sl}_3$ için $L(\rho) = L(1, 1)$, boyutu $2^3 = 8$ olan adjoint modüldür. $0$'daki katlılığı, $\rho = \alpha_1 + \alpha_2$'yi birbirinden farklı pozitif köklerin toplamı olarak yazmanın yollarının sayısıdır, yani $2$'dir. @fig:wchf-alternating-sum payı gösterir. $B_2$ ve $G_2$ için boyutlar $16$ ve $64$'tür.
:::

::: figure fig:wchf-alternating-sum {fig=a9-wchf-alternating-sum width=0.72}
$\mathfrak{sl}_3$'ün $L(1, 1)$ modülü için payın altı terimi. Köklerin iki katları olan $w(\lambda + \rho)$ noktalarında, $\varepsilon(w)$ işaretleriyle dururlar. İşaretler altıgenin çevresinde almaşık olarak değişir. Küçük noktalar $L(1, 1)$'in ağırlıklarıdır.
:::

Rank ikide `examples/A9/characters` paketi, @eq:wchf-character-formula içindeki oranı bölme işlemiyle hesaplar. Payın, $(\mu, \rho)$'su en büyük olan terimini alır ve onu paydanın en büyük terimi olan $e^\rho$'ya böler. Sonra çıkarır ve bunu yineler. $A_2$, $B_2$ ve $G_2$ için ve $a, b \leq 3$ olan bütün $\lambda = (a, b)$'ler için sonuç Freudenthal formülüyle uyuşur.

::: check chk:wchf-character-formula
1. $D^{-1}$ neden $\mathbb{Z}[\Lambda]$'nın bir elemanı değildir?
2. Teorem $\lambda = 0$ için ne söyler?
3. $\mathfrak{sl}_3$ ve $\lambda = 0$ için $S$ kümesini listeleyin.
:::
