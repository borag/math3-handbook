---
title: "İdeal sayılar"
source: content/T2-algebraic-number-theory/03-ideal-factorization/07-idfn-ideal-numbers.md
source_hash: "ea253de9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kummer, tek türlü çarpanlamanın bozulmasıyla ideallerden önce, mertebesi asal olan bir $\zeta$ birim köküyle kurulan $\mathbb{Z}[\zeta]$ halkalarında karşılaştı. T1, onun ispatlarını ideal sayılarla onardığını söylemişti. Kummer halkanın içinde olmayan bölenler ekledi ve her birini böldüğü sayılarla betimledi [@kummer1847]. Bu kısımda, bir kuvveti esas olan her ideal için böyle bir bölen buluyoruz. Bu sahici bir sayıdır, ama daha büyük bir cisimdedir.

## Daha büyük bir cisimde idealler

$K \subseteq L$ sayı cisimleri olsun. $\mathcal{O}_K$'nin bir $\mathfrak{a}$ ideali, $\mathcal{O}_L$'nin $\mathfrak{a}\mathcal{O}_L$ [[extended-ideal|genişletilmiş idealini]] üretir; bu, $x_i \in \mathfrak{a}$ ve $y_i \in \mathcal{O}_L$ olmak üzere $\sum x_iy_i$ sonlu toplamlarının kümesidir. Aynı sözcükleri kesirli idealler için de kullanıyoruz. Üreteçler, $(\mathfrak{a}\mathfrak{b})\mathcal{O}_L = \mathfrak{a}\mathcal{O}_L \cdot \mathfrak{b}\mathcal{O}_L$ ve $(\alpha\mathcal{O}_K)\mathcal{O}_L = \alpha\mathcal{O}_L$ olduğunu gösterir. Sıradaki lemma hiçbir şeyin yitirilmediğini söyler.

::: lemma lem:idfn-extension (Genişletme hiçbir şey yitirmez) {lean="none: this library has it only for integral ideals, not for fractional ideals"}
$K \subseteq L$ sayı cisimleri ve $\mathfrak{a}$, $\mathcal{O}_K$'nin sıfırdan farklı bir kesirli ideali olsun. O zaman $\mathfrak{a}\mathcal{O}_L \cap K = \mathfrak{a}$ olur. Demek ki $\mathcal{O}_K$'nin farklı idealleri $\mathcal{O}_L$'nin farklı ideallerini üretir.
:::

İspat @exr:idfn-extension alıştırmasıdır. Keyfî bir halka genişlemesi için lemma yanlıştır: $\mathbb{Z}$'nin sıfırdan farklı her ideali $\mathbb{Q}$ halkasının tamamını üretir.

## Her ideal için bir sayı

::: definition def:idfn-ideal-number (İdeal sayı)
$\mathfrak{a}$, $\mathcal{O}_K$'nin sıfırdan farklı bir ideali olsun. $K$'yi içeren bir $L$ sayı cisminin, $\mathfrak{a}\mathcal{O}_L = \beta\mathcal{O}_L$ olan bir $\beta$ tam sayısına $\mathfrak{a}$ için bir **ideal sayı** (ideal number) denir.
:::

::: lean def:idfn-ideal-number
:::

::: theorem thm:idfn-ideal-numbers (İdealler sayı olur) {lean="none: the proof adjoins an m-th root of an element, bounds the degree of the extension and factors the ideal in the larger ring of integers, a long argument that Mathlib does not have"}
$\mathfrak{a}$, $\mathcal{O}_K$'nin sıfırdan farklı bir ideali ve $m \geq 1$ ile $\mathfrak{a}^m = \alpha\mathcal{O}_K$ olsun. $\beta$, $x^m - \alpha$'nın $K$'nin bir genişlemesindeki bir kökü ve $L = K(\beta)$ olsun. O zaman $[L : K] \leq m$'dir ve $\beta$, $\mathfrak{a}$ için bir ideal sayıdır. Ayrıca şu geçerlidir:
$$ \mathfrak{a} = \{x \in \mathcal{O}_K : \beta \text{ sayısı } x \text{'i şurada böler: } \mathcal{O}_L\} . $$ {#eq:idfn-divisible}
:::

::: proof
$\beta$'nın $K$ üzerindeki minimal polinomu $x^m - \alpha$'yı böler, dolayısıyla $[L : K] \leq m$ olur. $\beta$ sayısı $\mathcal{O}_K$ üzerinde tamdır, dolayısıyla A7, @prop:intx-tower gereğince $\mathcal{O}_L$ içindedir. $\mathcal{O}_L$ içinde şu geçerlidir:
$$ (\mathfrak{a}\mathcal{O}_L)^m = \mathfrak{a}^m\mathcal{O}_L = \alpha\mathcal{O}_L = (\beta\mathcal{O}_L)^m . $$
$L$'nin her $\mathfrak{P}$ asalı için bu, $m\,v_{\mathfrak{P}}(\mathfrak{a}\mathcal{O}_L) = m\,v_{\mathfrak{P}}(\beta)$ verir. Demek ki iki idealin üsleri aynıdır ve $\mathfrak{a}\mathcal{O}_L = \beta\mathcal{O}_L$ olur. @lem:idfn-extension gereğince bir $x \in \mathcal{O}_K$ ancak ve ancak $\mathfrak{a}\mathcal{O}_L = \beta\mathcal{O}_L$ içindeyse $\mathfrak{a}$'dadır ve bu, @eq:idfn-divisible eşitliğidir.
:::

@eq:idfn-divisible gereğince ideal, $\mathcal{O}_K$'nin $\beta$'nın böldüğü bütün sayılarının kümesidir. Demek ki Kummer'in böleni ile Dedekind'in ideali, aynı nesnenin iki betimlemesidir. Büyük cisim seçimlere bağlıdır, ideal ise bağlı değildir.

::: example ex:idfn-sqrt-2 ($\mathfrak{p}_2$'nin arkasındaki sayı)
$\mathbb{Z}[\sqrt{-5}]$ içinde $\mathfrak{p}_2^2 = (2)$'dir. Demek ki $\sqrt 2$, $L = \mathbb{Q}(\sqrt{-5}, \sqrt 2)$ cisminde $\mathfrak{p}_2$ için bir ideal sayıdır. Bir $x \in \mathbb{Z}[\sqrt{-5}]$ sayısı ancak ve ancak $x/\sqrt 2$ bir cebirsel tam sayı ise $\mathfrak{p}_2$ içindedir. $x = 1 + \sqrt{-5}$ için $\gamma = (1 + \sqrt{-5})/\sqrt 2$ oranının karesi $-2 + \sqrt{-5}$'tir, dolayısıyla $\gamma$, $x^4 + 4x^2 + 9$'un bir köküdür. $\gamma' = (1 - \sqrt{-5})/\sqrt 2$ ile $\gamma\gamma' = 3$ ve $\sqrt 2\,\gamma = 1 + \sqrt{-5}$ elde ederiz. Demek ki $6$'nın iki ayrılışının $\mathcal{O}_L$ içinde ortak bir inceltmesi vardır:
$$ 6 = \sqrt 2 \cdot \sqrt 2 \cdot \gamma \cdot \gamma' . $$
$\mathfrak{p}_2\mathfrak{p}_3 = (1 + \sqrt{-5})$ olduğundan $\gamma$ ve $\gamma'$ sayıları, $\mathfrak{p}_3$ ve $\mathfrak{p}_3'$ için ideal sayılardır. @fig:idfn-ideal-number, $\mathfrak{p}_2$'yi ve onun $\sqrt 2$'ye bölünmüş hâlini gösterir.
:::

::: figure fig:idfn-ideal-number {fig=t2-idfn-ideal-number width=0.95}
Solda: $\mathbb{Z}[\sqrt{-5}]$'in noktaları arasında $\mathfrak{p}_2 = (2, 1 + \sqrt{-5})$ ideali. Sağda: aynı ölçekte, $x \in \mathfrak{p}_2$ için $x/\sqrt 2$ sayıları. Bunların hepsi cebirsel tam sayıdır ve sağdaki kafesin hücresinin alanı $\mathbb{Z}[\sqrt{-5}]$'inkiyle aynıdır.
:::

::: example ex:idfn-cube-root ($\mathfrak{q}$'nun arkasındaki sayı)
$\mathbb{Z}[\sqrt{-26}]$ içinde $\mathfrak{q}^3 = (1 + \sqrt{-26})$'dır. Demek ki $\mathfrak{q}$'nun, $\rho^3 = 1 + \sqrt{-26}$ olan bir $\rho$ ideal sayısı vardır. $K$'yi ve $\rho$'yu $\mathbb{C}$'nin içinde alıyoruz. $\rho'$, $\rho$'nun karmaşık eşleniği olsun; $\rho'^3 = 1 - \sqrt{-26}$'dır. O zaman $(\rho\rho')^3 = 27$ ve $\rho\rho' = \lvert \rho \rvert^2 > 0$, dolayısıyla $\rho\rho' = 3$ olur. $27$'nin iki ayrılışının ikisi de, bu kez sayılarla, $\rho\rho\rho\rho'\rho'\rho'$'nün gruplamalarıdır. $\theta = \rho + \rho'$ toplamı şunu sağlar:
$$ \theta^3 = \rho^3 + \rho'^3 + 3\rho\rho'\theta = 2 + 9\theta . $$ {#eq:idfn-theta}
Bu eşitlik @sec:idfn-equations kısmında geri gelir.
:::

::: remark rem:idfn-all-ideals (Bütün idealler için tek bir cisim)
$\operatorname{Cl}(K)$ sonlu olsun ve $\mathfrak{a}_1, \dots, \mathfrak{a}_h$, $\mathcal{O}_K$'nin sınıfları temsil eden idealleri olsun. $K$'ye bunların her biri için bir ideal sayı katın. Ortaya çıkan $L$ cisminde $\mathcal{O}_K$'nin her ideali esas olur, çünkü $\mathfrak{a} = \lambda\mathfrak{a}_i$, $\mathfrak{a}\mathcal{O}_L = \lambda\mathfrak{a}_i\mathcal{O}_L$ verir. Ama $\mathcal{O}_L$'nin üreteci olmayan yeni idealleri olabilir. Ayrıca $K$'nin, ikisi birden $0$ olmayan herhangi iki tam sayısı, $\mathcal{O}_L$ içinde bir en büyük ortak bölen kazanır ve bu bölen onların bir bileşimidir (@exr:idfn-gcd).
:::

::: check chk:idfn-ideal-numbers
1. $\mathbb{Z}[\sqrt{-6}]$'nın $(2, \sqrt{-6})$ ideali için bir ideal sayı bulun.
2. $7 + 3\sqrt{-5}$'in $\mathfrak{p}_2$ içinde olup olmadığına @eq:idfn-divisible ile karar verin. $\sqrt 2$'ye oranını ve bunun karesini bulun.
3. $\mathfrak{a}$ için bir ideal sayıyı $\mathfrak{a}$ ve $L$ belirler mi?
:::
