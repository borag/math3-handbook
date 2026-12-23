---
title: Presburger aritmetiği
source: content/F2-logic/10-peano-arithmetic/06-pa-presburger.md
source_hash: "68f9906d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Çarpmayı dışarıda bırakınca tablo değişir. Doğal sayıların toplamayla kurulan teorisinin basit bir aksiyom kümesi vardır ve bu küme her cümleye karar verir. Bölüm 9, bu teorinin niceleyici elemesini ifade etti ve tanımlanabilir kümelerini anlattı (@prop:dfn-presburger-periodic). Bu kısım aksiyomları verir ve sonuçlarını çıkarır.

::: definition def:pa-presburger (Presburger aritmetiği)
$\mathcal{L}_+ = \{0, S, +, <\}$ olsun. @def:pa-robinson içindeki Q1'den Q5'e kadar olan aksiyomlardan, Q8 aksiyomundan ve $\mathcal{L}_+$'nın bütün $\varphi$ formülleri için $\mathrm{I}_\varphi$ tümevarım aksiyomlarından oluşan $\mathsf{Pr}$ $\mathcal{L}_+$-cümleleri kümesine **Presburger aritmetiği** (Presburger arithmetic) denir.
:::

$\mathfrak{N}_+ = (\mathbb{N}, 0, S, +, <)$ yapısı $\mathsf{Pr}$'nin bir modelidir. @prop:pa-add-commutative içindeki madde 1-3'ün ve @prop:pa-order içindeki madde 1-4'ün ispatları yalnızca bu aksiyomları kullanır. Yani $\mathsf{Pr}$ bu yasaları ispatlar. Bunlarla birlikte, her standart $\bar{m}$ sayısına bölmeyi de ispatlar. Bunun için @prop:pa-division ispatında $y \cdot q$ yerine $q$'nun $m$ kopyasının toplamı alınır.

::: theorem thm:pa-presburger-complete (Presburger teoremi, ispatsız)
$\mathsf{Pr}$ tamdır, yani $\operatorname{Cn}(\mathsf{Pr}) = \operatorname{Th}(\mathfrak{N}_+)$. Öyle bir program vardır ki $\mathcal{L}_+$'nın her $\sigma$ cümlesi için $\mathfrak{N}_+ \models \sigma$ olup olmadığına karar verir.
:::

Teorem M. Presburger'e dayanır ve o, bunu bir niceleyici elemesiyle ispatlamıştır [@presburger1929]. Yöntem, @sec:dfn-quantifier-elimination içindeki yöntemdir. $m \geq 2$ için $x \equiv_m y$ denklikleri eklenir. Bunların her biri $\mathsf{Pr}$ içinde $\exists z \, (x = y + m z \vee y = x + m z)$ ile tanımlanır. Burada $m z$, $m$ tane $z$ teriminin toplamıdır. O zaman her formül, $\mathsf{Pr}$ içinde niceleyicisiz bir formüle denktir. Niceleyicisiz bir cümle sayı terimlerini karşılaştırır ve $\mathsf{Pr}$ ona @prop:pa-numerals içindeki gibi karar verir. Eleme bir programdır, bu yüzden karar yöntemini verir. Tamlık da bir karar yöntemi verir: $\mathsf{Pr}$'nin aksiyomları listelenebilir, bu yüzden @rem:dfn-complete-decidable uygulanır.

Örneğin $\forall x \, \exists y \, (x = y + y \vee x = S(y + y))$ cümlesi $\mathfrak{N}_+$ içinde doğrudur. Bu yüzden $\mathsf{Pr}$ onu ispatlar ve $\mathsf{Pr}$'nin her modeli onu sağlar. $\mathsf{Pr}$'nin standart olmayan her modelinde her eleman çift ya da tektir.

@thm:pa-order-type ispatı yalnızca toplamanın yasalarını, sıralamayı ve $\bar{2}$'ye bölmeyi kullandı. Bu yüzden $\mathsf{Pr}$ için de geçerlidir: $\mathsf{Pr}$'nin sayılabilir, standart olmayan bir modeli de $\mathbb{N} + \mathbb{Q} \times \mathbb{Z}$ sıra tipine sahiptir.

## Çarpma tanımlanamaz

$\mathbb{N}$'nin $\mathfrak{N}_+$ içinde tanımlanabilir alt kümeleri, bir noktadan sonra periyodik olan kümelerdir (@prop:dfn-presburger-periodic). @fig:pa-presburger-sets bunlardan bazılarını gösteriyor. Bu güçlü bir kısıttır ve çarpmayı dışarıda bırakır.

::: figure fig:pa-presburger-sets {fig=f2-pa-presburger-sets width=0.95}
$\{0, 1, \dots, 29\}$ kümesinin alt kümeleri, her satırda bir tane. Üyeler dolu kareler olarak çizilmiştir. İlk üç satır sırasıyla çift sayılar, $5$'e bölündüğünde kalanı $1$ ya da $2$ olan sayılar ve bir sonlu küme ile $20$'den itibaren bütün sayılardır. Her biri bir noktadan sonra periyodiktir, bu yüzden $\mathfrak{N}_+$ içinde tanımlanabilir. Kare sayılar kümesi tanımlanamaz: kare sayıların aralarındaki boşluklar büyür.
:::

::: proposition prop:pa-mul-not-definable (Çarpma toplamadan tanımlanamaz)
$\mathcal{L}_+$'nın hiçbir $\varphi(x, y, z)$ formülü, $\mathfrak{N}_+$ içinde $\{ (x, y, z) \in \mathbb{N}^3 : x \cdot y = z \}$ kümesini tanımlamaz.
:::

::: proof
$\varphi$'nin tanımladığını varsayalım. O zaman $\exists x \, \varphi(x, x, z)$ formülü $\{0, 1, 4, 9, \dots\}$ kareler kümesini tanımlar. Bu kümenin $N$'den itibaren $p$ periyoduyla periyodik olduğunu varsayalım. $n \geq \max(N, p)$ alalım. O zaman $n^2 \geq N$ ve $n^2$ bir karedir, bu yüzden $n^2 + p$ de bir karedir. Ama $n^2 < n^2 + p < n^2 + 2n + 1 = (n + 1)^2$ olduğundan kare değildir. Bu, @prop:dfn-presburger-periodic ile çelişir.
:::

::: lean prop:pa-mul-not-definable
:::

Yani $\mathfrak{N}_+$, $\mathfrak{N}$'den daha zayıf bir yapıdır. Çarpma eklenince tanımlanabilir kümeler arasında asallar, $2$'nin kuvvetleri ve Bölüm 11'in gösterdiği gibi bir programın listeleyebildiği her küme bulunur. Bunun bedeli tamlıktır. $\operatorname{Th}(\mathfrak{N})$ karar verilebilir değildir ve bir programın listeleyebildiği hiçbir aksiyom kümesi $\mathcal{L}_A$'nın her cümlesine karar vermez. Bölüm 11 bu teoremleri ifade eder.

::: check chk:pa-presburger
1. $\{ x : x \equiv_3 1 \}$ kümesi $\mathfrak{N}_+$ içinde tanımlanabilir mi? $\mathcal{L}_+$'nın bir formülünü verin.
2. Asal sayılar kümesi $\mathfrak{N}_+$ içinde tanımlanabilir mi? @prop:dfn-presburger-periodic önermesini kullanın.
3. @prop:pa-mul-not-definable ispatı için neden $n \geq p$ gerekir?
:::
