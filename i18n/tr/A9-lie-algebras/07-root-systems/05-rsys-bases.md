---
title: "Tabanlar"
source: content/A9-lie-algebras/07-root-systems/05-rsys-bases.md
source_hash: "4fa4242f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Rankı $\ell$ olan bir kök sisteminin $\ell$'den çok daha fazla kökü vardır. Bunların arasında, ötekileri tam sayı katsayılarla üreten $\ell$ tane ararız.

## Tanımlar

::: definition def:rsys-base (Taban ve basit kökler)
$\Phi$, $E$'de bir kök sistemi olsun. Aşağıdaki iki özelliği olan bir $\Delta \subseteq \Phi$ alt kümesine $\Phi$ **kök sisteminin tabanı** (base of a root system) denir.

- (B1) $\Delta$, $E$ vektör uzayının bir tabanıdır.
- (B2) Her kök, hepsi $\geq 0$ ya da hepsi $\leq 0$ olan $k_\alpha$ tam sayılarıyla bir $\beta = \sum_{\alpha \in \Delta} k_\alpha\alpha$ bileşimidir.

$\Delta$'nın elemanlarının her birine, bu tabanın bir **basit kök**ü (simple root) denir.
:::

::: lean def:rsys-base
:::

(B1) gereğince $k_\alpha$ katsayıları biriciktir ve $\ell$ rank olmak üzere $\Delta$'nın $\ell$ elemanı vardır. Kök sisteminin tabanı, vektör uzayının tabanıyla aynı şey değildir: (B2) daha fazlasını ister. $A_2$'de @fig:rsys-a2 içindeki $\alpha$ ve $\alpha + \beta$ kökleri, bir vektör uzayı olarak düzlemin bir tabanıdır. Ama $\beta = (\alpha + \beta) - \alpha$'nın her iki işaretten katsayıları vardır.

::: definition def:rsys-positive (Pozitif ve negatif kökler)
$\Delta$, $\Phi$'nin bir tabanı olsun. $k_\alpha$ katsayılarının hepsi $\geq 0$ olan bir köke $\Delta$'ya göre **pozitif kök** (positive root) denir. Hepsi $\leq 0$ ise ona negatif kök denir. İki küme için $\Phi^+$ ve $\Phi^-$ yazarız.
:::

::: lean def:rsys-positive
:::

$0 \notin \Phi$ olduğundan hiçbir kök her iki kümede birden değildir. Demek ki $\Phi$, $\Phi^+$ ile $\Phi^- = -\Phi^+$'nın ayrık birleşimidir ve ikisinin her birinde köklerin yarısı vardır.

## Aynaların dışında bir vektör

Bir tabanı nasıl bulabiliriz? Düşünce, bir yön seçmektir. Her $\alpha \in \Phi$ için $(\gamma, \alpha) \neq 0$ ise $\gamma \in E$'ye düzenli diyelim. Düzenli bir $\gamma$ için şöyle koyun:
$$ \Phi^+(\gamma) = \{\beta \in \Phi : (\beta, \gamma) > 0\} . $$ {#eq:rsys-half}
O zaman $\Phi$, $\Phi^+(\gamma)$ ile $-\Phi^+(\gamma)$'nın ayrık birleşimidir (@fig:rsys-regular-vector). Düzenli vektörler vardır. $E$'nin ortonormal bir $u_1, \dots, u_\ell$ tabanı ve $t \in \mathbb{R}$ için $\gamma(t) = u_1 + tu_2 + \dots + t^{\ell - 1}u_\ell$ olsun. Her $\alpha$ kökü için $(\gamma(t), \alpha)$, $\alpha$'nın sıfırdan farklı bir koordinatı olduğundan, $t$'nin $0$ olmayan bir polinomudur. Demek ki sonlu sayıda sıfırı vardır. $t$'nin sonlu bir kümenin dışındaki bütün değerleri düzenli bir vektör verir.

::: figure fig:rsys-regular-vector {fig=a9-rsys-regular-vector width=0.55}
$A_2$'nin resminde düzenli bir $\gamma$ vektörü. Kesikli çizgiler aynalardır ve $\gamma$ bunların hiçbirinin üzerinde değildir. Gölgeli yarı düzlem, $(v, \gamma) > 0$ olan $v$ vektörlerini içerir ve içindeki üç kök $\Phi^+(\gamma)$'dır.
:::

$\Phi^+(\gamma)$'nın bazı elemanları başka elemanların toplamıdır. $\beta \in \Phi^+(\gamma)$'ya, $\beta_1, \beta_2 \in \Phi^+(\gamma)$ olmak üzere $\beta = \beta_1 + \beta_2$ ise ayrışabilir, değilse ayrışmaz deriz. $\Delta(\gamma)$, ayrışmaz elemanların kümesi olsun. @fig:rsys-regular-vector içindeki resimde bunlar, yarı düzlemin en dıştaki iki köküdür.

## Geniş açılar

::: lemma lem:rsys-obtuse (Basit kökler geniş ya da dik açılar oluşturur)
$\alpha \neq \beta$, $\Phi$'nin bir tabanının iki elemanı ya da düzenli bir $\gamma$ vektörü için $\Delta(\gamma)$'nın iki elemanı olsun. O zaman $(\alpha, \beta) \leq 0$'dır.
:::

::: proof
Her iki durumda da $\alpha \neq -\beta$'dır. $(\alpha, \beta) > 0$ olduğunu varsayın. @cor:rsys-difference gereğince $\alpha - \beta$ bir köktür. Bir tabanda bu, $1$ ve $-1$ katsayılarının işaretleri farklı olduğundan (B2) ile çelişir. Şimdi $\alpha, \beta \in \Delta(\gamma)$ olsun. $\alpha - \beta$ ve $\beta - \alpha$ köklerinden biri $\Phi^+(\gamma)$'dadır. Bu $\alpha - \beta$ ise $\alpha = (\alpha - \beta) + \beta$ ayrışabilirdir. $\beta - \alpha$ ise $\beta = (\beta - \alpha) + \alpha$ ayrışabilirdir. İkisi de çelişkidir.
:::

::: lean lem:rsys-obtuse
:::

Aynı açık yarı uzayın içinde olan ve hiçbir dar açı oluşturmayan vektörler bağımsızdır. Bu, Öklid geometrisinin bir olgusudur ve kök sistemlerinin hiçbir aksiyomunu gerektirmez.

::: lemma lem:rsys-independent (Bir yarı uzayda geniş açılı vektörler) {lean="none: a lemma on obtuse vectors in a Euclidean space; Mathlib does not state it"}
$\gamma \in E$ olsun ve $S \subseteq E$, her $\alpha \in S$ için $(\alpha, \gamma) > 0$ ve $S$'deki bütün $\alpha \neq \beta$'lar için $(\alpha, \beta) \leq 0$ olan sonlu bir küme olsun. O zaman $S$ doğrusal bağımsızdır.
:::

::: proof
$c_\alpha$'lar gerçek sayı olmak üzere $\sum_{\alpha \in S} c_\alpha\alpha = 0$ olsun. $P$, $c_\alpha > 0$ olan $\alpha$'ların kümesi, $M$ de $c_\alpha < 0$ olan $\alpha$'ların kümesi olsun. Şöyle koyun:
$$ v = \sum_{\alpha \in P} c_\alpha\alpha = \sum_{\beta \in M} (-c_\beta)\beta . $$
$P$ ve $M$'nin ortak elemanı olmadığından $(v, v) = \sum_{\alpha \in P}\sum_{\beta \in M} c_\alpha(-c_\beta)(\alpha, \beta) \leq 0$'dır. Demek ki $v = 0$'dır. O zaman $0 = (v, \gamma) = \sum_{\alpha \in P} c_\alpha(\alpha, \gamma)$'dır ve bu toplamın her terimi pozitiftir. Demek ki $P$ boştur. Aynı biçimde $M$ boştur ve bütün $c_\alpha$'lar $0$'dır.
:::

## Tabanlar vardır

::: theorem thm:rsys-base-exists (Düzenli vektörlerden tabanlar) {lean="none: this library has only the existence of a base, not that the bases are the sets Δ(γ) of the regular vectors γ"}
$\Phi$, $E$'de bir kök sistemi olsun.

1. $\gamma \in E$ düzenli ise $\Delta(\gamma)$, $\Phi$'nin bir tabanıdır ve bu tabanın pozitif köklerinin kümesi $\Phi^+(\gamma)$'dır.
2. $\Phi$'nin her tabanı, düzenli bir $\gamma$ için $\Delta(\gamma)$'dır.

Özellikle $\Phi$'nin bir tabanı vardır.
:::

::: proof
1. *Her $\beta \in \Phi^+(\gamma)$, yinelemelere izin verilmek üzere, $\Delta(\gamma)$'nın elemanlarının bir toplamıdır.* Bunun yanlış olduğunu varsayın. $\Phi^+(\gamma)$'nın bu özelliği olmayan elemanları arasından $(\beta, \gamma)$'sı en küçük olan $\beta$'yı seçin. O zaman $\beta \notin \Delta(\gamma)$'dır, dolayısıyla $\beta_1, \beta_2 \in \Phi^+(\gamma)$ olmak üzere $\beta = \beta_1 + \beta_2$'dir. $(\beta_1, \gamma)$ ve $(\beta_2, \gamma)$ sayıları pozitiftir ve toplamları $(\beta, \gamma)$'dır, dolayısıyla ikisi de $(\beta, \gamma)$'dan küçüktür. $\beta$'nın seçimi gereği hem $\beta_1$ hem $\beta_2$, $\Delta(\gamma)$'nın elemanlarının toplamıdır, $\beta$ da öyledir. Bu bir çelişkidir.

*$\Delta(\gamma)$ bir kök sistemi tabanıdır.* @lem:rsys-obtuse ve @lem:rsys-independent gereğince $\Delta(\gamma)$ doğrusal bağımsızdır. Her kök $\Phi^+(\gamma)$'da ya da $-\Phi^+(\gamma)$'dadır. Demek ki birinci adıma göre $\Delta(\gamma)$'nın, hepsi $\geq 0$ ya da hepsi $\leq 0$ olan tam sayı katsayılarla bir bileşimidir. Bu, (B2)'dir. (R1) gereğince kökler $E$'yi gerer, dolayısıyla $\Delta(\gamma)$, $E$'yi gerer ve (B1) geçerlidir. $\Phi^+(\gamma)$'nın elemanları $\Delta(\gamma)$'ya göre pozitif, $-\Phi^+(\gamma)$'nınkiler negatiftir. Demek ki $\Phi^+(\gamma)$, pozitif köklerin kümesidir.

2. $\Delta$, pozitif kökleri $\Phi^+$ olan bir kök sistemi tabanı olsun. $\Delta$, $E$ vektör uzayının bir tabanı olduğundan $E \to \mathbb{R}^\ell$, $v \mapsto ((v, \alpha))_{\alpha \in \Delta}$ doğrusal dönüşümü birebirdir: vektör uzayının bir tabanına ortogonal olan bir vektör $0$'dır. Boyutlar eşittir, dolayısıyla dönüşüm birebir örtendir. Demek ki öyle bir $\gamma \in E$ vardır ki her $\alpha \in \Delta$ için $(\gamma, \alpha) = 1$ olur. Bir $\beta = \sum k_\alpha\alpha$ kökü için $(\beta, \gamma) = \sum k_\alpha$ elde ederiz. Bu, $\beta \in \Phi^+$ ise pozitif, $\beta \in \Phi^-$ ise negatif bir tam sayıdır. Demek ki $\gamma$ düzenlidir ve $\Phi^+(\gamma) = \Phi^+$'dır.

$\alpha \in \Delta$ olsun. $\beta_1, \beta_2 \in \Phi^+(\gamma)$ olmak üzere $\alpha = \beta_1 + \beta_2$ ise $1 = (\alpha, \gamma) = (\beta_1, \gamma) + (\beta_2, \gamma) \geq 2$'dir; bu bir çelişkidir. Demek ki $\alpha \in \Delta(\gamma)$ ve $\Delta \subseteq \Delta(\gamma)$'dır. 1. maddeye göre her iki küme $\Phi$'nin tabanıdır, dolayısıyla ikisinin de $\ell$ elemanı vardır. Demek ki $\Delta = \Delta(\gamma)$'dır.
:::

İspat (R4)'ü, iki kökün farkının bir kök olması gereken @lem:rsys-obtuse içinde kullanır. (R2) aynı yerde, @prop:rsys-pairs aracılığıyla girer. (R3) iki kez girer: $-\alpha \in \Phi$ verir ve @cor:rsys-difference ispatında kullanılır. (R1)'deki germe koşulu (B1)'i verir.

2\. maddenin yararlı bir sonucu vardır. Bir $\Delta$ tabanı, iki pozitif kökün toplamı olmayan pozitif köklerden oluşur. Demek ki $\Phi^+$, $\Delta$'yı belirler; $\Delta$ da tanım gereği $\Phi^+$'yı belirler.

## Bir tabanı hesaplama

::: algorithm alg:rsys-positive (Düzenli bir vektörün pozitif kökleri)
Girdi: kökler ve bir $\gamma$ vektörü. Çıktı: $\Phi^+(\gamma)$ ya da $\gamma$'nın düzenli olmadığı iletisi.

1. Her $\beta$ kökü için $(\beta, \gamma)$'yı hesaplayın. Sayı $0$ ise iletiyi vererek durun.
2. $(\beta, \gamma) > 0$ olan kökleri döndürün.
:::

::: algorithm alg:rsys-simple (Basit kökler)
Girdi: $\Phi^+(\gamma)$ kümesi. Çıktı: $\Delta(\gamma)$ tabanı.

1. $\Phi^+(\gamma)$'nın iki elemanının bütün $\beta_1 + \beta_2$ toplamlarını oluşturun.
2. $\Phi^+(\gamma)$'nın, bu toplamlar arasında olmayan elemanlarını döndürün.
:::

İkinci algoritma $\Delta(\gamma)$'nın tanımıdır ve @thm:rsys-base-exists, sonucun bir taban olduğunu söyler. Program parçasında `pos` pozitif kökleri tutar.

```go file=examples/A9/rootsys/rootsys.go region=simple
sum := map[string]bool{}
for _, a := range pos {
    for _, b := range pos {
        sum[a.plus(b, one).key()] = true
    }
}
for _, b := range pos {
    if !sum[b.key()] {
        simple = append(simple, b)
    }
}
```

::: example ex:rsys-b2-base ($B_2$'nin bir tabanı)
$\gamma = (2, 1)$'i ve $\pm\varepsilon_1$, $\pm\varepsilon_2$, $\pm\varepsilon_1 \pm \varepsilon_2$ köklerini alın. Pozitif kökler, değerleri $2, 1, 3, 1$ olan $\varepsilon_1$, $\varepsilon_2$, $\varepsilon_1 + \varepsilon_2$ ve $\varepsilon_1 - \varepsilon_2$'dir. Burada $\varepsilon_1 = (\varepsilon_1 - \varepsilon_2) + \varepsilon_2$ ve $\varepsilon_1 + \varepsilon_2$ toplamdır. Demek ki taban, açısı $135^\circ$ olan $\alpha_1 = \varepsilon_1 - \varepsilon_2$, $\alpha_2 = \varepsilon_2$'dir. Pozitif kökler $\alpha_1$, $\alpha_2$, $\alpha_1 + \alpha_2$ ve $\alpha_1 + 2\alpha_2$'dir.
:::

::: example ex:rsys-g2-base ($G_2$'nin bir tabanı)
@ex:rsys-g2-coordinates örneğinin on iki kökünü ve $\gamma = (4, -1, -3)$'ü alın. Hiçbir kök $\gamma$'ya ortogonal değildir, dolayısıyla $\gamma$ düzenlidir. Tablo pozitif kökleri değerlerine göre listeler.

| $(\beta, \gamma)$ | $\beta$ | İki pozitif kökün toplamı |
| --- | --- | --- |
| $2$ | $a = \varepsilon_2 - \varepsilon_3$ | hayır |
| $3$ | $b = \varepsilon_1 - 2\varepsilon_2 + \varepsilon_3$ | hayır |
| $5$ | $\varepsilon_1 - \varepsilon_2$ | $a + b$ |
| $7$ | $\varepsilon_1 - \varepsilon_3$ | $(a + b) + a$ |
| $9$ | $\varepsilon_1 + \varepsilon_2 - 2\varepsilon_3$ | $(2a + b) + a$ |
| $12$ | $2\varepsilon_1 - \varepsilon_2 - \varepsilon_3$ | $(3a + b) + b$ |

En küçük değer $2$'dir, dolayısıyla bir toplamın değeri en az $4$'tür ve $a$ ile $b$ toplam değildir. Öteki dördü toplamdır, dolayısıyla taban $\{a, b\}$'dir; $a$ kısa, $b$ uzundur.
:::

::: check chk:rsys-bases
1. @fig:rsys-a2 içindeki köklerle $A_2$'de, $\alpha$'yı içeren bütün tabanları listeleyin.
2. $\gamma = (1, 1)$, $B_2$ için düzenli midir? Kökleri $\pm\varepsilon_1$, $\pm\varepsilon_2$ olan $A_1 \times A_1$ için düzenli midir?
3. $\Delta$, $\Phi$'nin bir tabanı olsun. $-\Delta$'nın bir taban olduğunu gösterin ve pozitif köklerini bulun.
:::
