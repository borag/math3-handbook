---
title: Hartogs teoremi ve alefler
source: content/F3-set-theory/06-cardinals/02-crd-hartogs.md
source_hash: "90b7a23c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sayılamaz bir ordinal var mıdır? Cantor teoremi sayılamaz bir küme verir: $\mathcal{P}(\omega)$. Ama bu küme üzerinde bir iyi sıralama vermez. Bu kısım her $A$ kümesi için, $A$ içine bire bir gönderilemeyen bir ordinal kurar. İspat değiştirme aksiyomunu kullanır, seçimi kullanmaz. Bununla sonsuz kardinalleri sırayla, alefler olarak sıralarız.

## Hartogs sayısı

::: definition def:crd-hartogs (Hartogs sayısı)
Bir $A$ kümesinin **Hartogs sayısı** (Hartogs number) $h(A)$, $A$ içine bire bir gönderilemeyen en küçük ordinaldir.
:::

::: lean def:crd-hartogs
:::

Tanımın anlamlı olması için böyle bir ordinalin var olduğunu bilmemiz gerekir. $n$ elemanlı sonlu bir $A$ kümesi için $h(A) = n + 1$ olur. $A = \omega$ için $h(A)$, sayılamaz en küçük ordinaldir.

::: theorem thm:crd-hartogs (Hartogs teoremi)
Her $A$ kümesi için, $A$ içine bire bir gönderilemeyen bir ordinal vardır. Hartogs sayısı $h(A)$, $A$ içine bire bir gönderilebilen ordinallerin kümesidir ve bir kardinaldir. İspat seçim aksiyomunu kullanmaz.
:::

::: proof
$W$, $B \subseteq A$ ve $R \subseteq B \times B$, $B$ üzerinde bir iyi sıralama olacak biçimdeki $(B, R)$ ikililerinin kümesi olsun. $W$ bir kümedir: $\mathcal{P}(A) \times \mathcal{P}(A \times A)$ kümesinden ayırma ile elde edilir. $W$ içindeki her ikilinin, @thm:wo-ordinal-type gereğince, bir sıra tipi vardır ve değiştirme aksiyomu şu kümeyi verir:

$$
H = \{\operatorname{type}(B, R) : (B, R) \in W\}.
$$

Bir $\alpha$ ordinali, ancak ve ancak $A$ içine bire bir gönderilebiliyorsa $H$ içindedir. $f \colon \alpha \to A$ bire bir ise, $B = f[\alpha]$ görüntüsü, sıralaması $f$ ile taşınmış olarak, tipi $\alpha$ olan iyi sıralı bir alt kümedir. Tersine, $\alpha$, $(B, R)$ ikilisinin tipi ise, $\alpha$ üzerinden $B$ üzerine giden izomorfizma, $A$ içine bir bire bir fonksiyondur.

$H$ ordinallerden oluşan bir kümedir ve aşağı doğru kapalıdır: $\beta < \alpha$ ise ve $\alpha$, $A$ içine bire bir gönderilebiliyorsa, $\beta \subseteq \alpha$ da gönderilebilir. Demek ki $H$ ordinallerden oluşan geçişken bir kümedir, yani bir ordinaldir (@def:wo-ordinal). Hiçbir ordinal kendisinin elemanı değildir, bu yüzden $H \notin H$ ve $H$, $A$ içine bire bir gönderilemez. $H$'nin altındaki her ordinal $H$ içindedir ve $A$ içine bire bir gönderilebilir. Böylece $H$, $A$ içine bire bir gönderilemeyen en küçük ordinaldir ve $H = h(A)$ olur.

Bir $\beta < h(A)$ ordinalinin $h(A)$ ile eşgüçlü olduğunu varsayalım. O zaman $h(A) \approx \beta$ olur ve $\beta$, $A$ içine bire bir gönderilebildiği için $h(A)$ da $A$ içine bire bir gönderilebilirdi. Bu yanlıştır, bu yüzden $h(A)$ bir başlangıç ordinalidir.
:::

::: lean thm:crd-hartogs
:::

@fig:crd-hartogs içindeki resim fikri gösterir. $A$'nın iyi sıralı alt kümelerinin sıra tipleri, ordinallerin bir başlangıç dilimini doldurur ve $h(A)$ bu dilimin hemen ardındaki ilk ordinaldir. Dikkat isteyen adım $H$ kümesidir. $A$ içine bire bir gönderilebilen bütün iyi sıralamaların sınıfı bir küme değildir. Ama her biri $A$'nın bir alt kümesinin iyi sıralamasına izomorftur ve bunlar yalnızca bir küme oluşturur.

::: figure fig:crd-hartogs {fig=f3-crd-hartogs width=0.8}
Bir $A$ kümesinin Hartogs sayısı. $A$'nın iyi sıralı her $W$ alt kümesinin bir sıra tipi vardır ve bu sıra tipleri ordinallerin bir başlangıç dilimini oluşturur. Hartogs sayısı $h(A)$, hepsinin ardındaki en küçük ordinaldir, bu yüzden $A$ içine bire bir gönderilemez.
:::

$A$ bir iyi sıralamaya sahipse $|A| < h(A)$ olur ve ikisinin arasında kesin olarak yer alan bir kardinal yoktur. $|A| < \kappa$ ise, @prop:crd-compare gereğince $\kappa$, $A$ içine bire bir gönderilemez, dolayısıyla $h(A) \le \kappa$ olur. Böylece $h(\kappa)$, $\kappa$'dan büyük en küçük kardinaldir. $\kappa^+ = h(\kappa)$ yazarız ve buna $\kappa$'nın *ardıl kardinali* deriz.

## Alefler

Bölüm 4'teki sonlu ötesi özyineleme, @thm:tfr-recursion, @prop:tfr-three-cases içindeki gibi üç durumla, artık sonsuz kardinalleri sırayla verir.

::: definition def:crd-aleph (Alef)
$\alpha$ ordinali üzerinde özyineleme ile şunları tanımlayalım:

1. $\omega_0 = \omega$;
2. $\omega_{\alpha + 1} = \omega_\alpha^+ = h(\omega_\alpha)$;
3. $\lambda$ bir limit ordinal ise $\omega_\lambda = \sup \{\omega_\alpha : \alpha < \lambda\}$.

$\omega_\alpha$ kardinali $\aleph_\alpha$ olarak da yazılır ve indeksi $\alpha$ olan **alef**tir (aleph).
:::

::: lean def:crd-aleph
:::

$\omega_\alpha$ ve $\aleph_\alpha$ adları aynı kümeyi gösterir. Onu bir ordinal olarak kullanırken, örneğin bir dizinin tanım kümesi olarak, $\omega_\alpha$ yazarız. Bir büyüklük olarak kullanırken $\aleph_\alpha$ yazarız. @fig:crd-cardinal-line içindeki resim ilk üçünü ordinaller doğrusu üzerinde gösterir.

::: figure fig:crd-cardinal-line {fig=f3-crd-cardinal-line width=1}
Ordinaller bir doğru üzerinde; $\omega$, $\omega_1$ ve $\omega_2$ başlangıç ordinalleri işaretli. $\omega$ ile $\omega_1$ arasında $\omega + 1$, $\omega \cdot 2$, $\omega^2$ ve $\omega^\omega$ gibi sayılabilir sonsuz ordinaller yer alır. $\omega_1$ ile $\omega_2$ arasında büyüklüğü $\aleph_1$ olan ordinaller yer alır.
:::

::: proposition prop:crd-alephs (Alefler sonsuz kardinalleri sıralar)
1. Her $\omega_\alpha$ bir sonsuz kardinaldir ve $\alpha < \beta$ ise $\omega_\alpha < \omega_\beta$ olur.
2. $\alpha \mapsto \omega_\alpha$ dönüşümü bir normal fonksiyondur.
3. Her sonsuz kardinal, tek bir $\alpha$ için $\omega_\alpha$'dır.
:::

::: proof
1. $\alpha$ üzerinde tümevarımla, üç durumla. $\omega$ bir sonsuz kardinaldir ve @thm:crd-hartogs gereğince $h(\omega_\alpha)$, $\omega_\alpha$'dan büyük bir kardinaldir. $\lambda$ bir limit ordinal olsun, $\beta < \omega_\lambda$ alalım ve $\beta \approx \omega_\lambda$ varsayalım. O zaman bir $\alpha < \lambda$ için $\beta < \omega_\alpha$ olur. Şimdi $\omega_{\alpha + 1} \subseteq \omega_\lambda$, $\beta \subseteq \omega_\alpha$ içine bire bir gönderilir. Bu, $\omega_{\alpha + 1}$'in $h(\omega_\alpha)$ olarak seçilmesiyle çelişir. Demek ki $\omega_\lambda$ bir kardinaldir. $\omega_\alpha < \omega_{\alpha + 1}$ olduğu için dönüşüm kesin artandır ve limitlerde supremum alınır.

2. Dönüşüm madde 1 gereğince kesin artandır ve tanımın 3. durumu gereğince süreklidir. Bu, @def:tfr-normal tanımıdır.

3. $\kappa$ bir sonsuz kardinal olsun. Ordinaller üzerinde kesin artan bir fonksiyon, tümevarımla, $\alpha \le \omega_\alpha$ sağlar, dolayısıyla $\kappa \le \omega_\kappa$ olur. $\alpha$, $\kappa \le \omega_\alpha$ olan en küçük ordinal olsun. $\alpha = 0$ ise $\kappa = \omega$ olur. $\alpha = \gamma + 1$ ise $\omega_\gamma < \kappa$ olur. Böylece @prop:crd-compare gereğince $\kappa$, $\omega_\gamma$ içine bire bir gönderilemez ve $h(\omega_\gamma) \le \kappa$ olur. Dolayısıyla $\kappa = \omega_\alpha$ olur. $\alpha$ bir limit ise her $\gamma < \alpha$ için $\omega_\gamma < \kappa$ olur, bu yüzden $\omega_\alpha \le \kappa$ ve yine $\kappa = \omega_\alpha$ olur. İndeks, madde 1 gereğince tektir.
:::

::: lean prop:crd-alephs
:::

Madde 2 ile Bölüm 4'teki sabit nokta teoremi, @thm:tfr-fixed-point, $\aleph_\kappa = \kappa$ olan bir $\kappa$ kardinali verir. Bunların en küçüğü $\omega$, $\omega_\omega$, $\omega_{\omega_\omega}$ ve böyle devam eden kardinallerin supremumudur. Böyle bir kardinalin altında $\kappa$ tane daha küçük kardinal vardır.

## Sayılamaz ilk ordinal

$\omega_1 = h(\omega)$ ordinali, $\omega$ içine bire bir gönderilebilen ordinallerin kümesidir, yani sayılabilir ordinallerin kümesidir. Sayılamaz en küçük ordinaldir. $\omega^\omega$ ya da Bölüm 5'teki $\varepsilon_0$ gibi her sayılabilir ordinal onun altında yer alır. Bölüm 3, her sayılabilir ordinalin $\mathbb{Q}$'nun bir alt kümesinin tipi olduğunu gösterdi (@thm:wo-countable-in-q). Böylece $\omega_1$, aynı zamanda $\mathbb{Q}$'nun iyi sıralı alt kümelerinin sıra tiplerinin kümesidir.

$\aleph_1$ kardinali, sayılamaz en küçük kardinaldir. $\mathbb{R}$ kümesi sayılamazdır, bu yüzden $\mathbb{R}$ bir iyi sıralamaya sahip olur olmaz $\aleph_1 \le |\mathbb{R}|$ olur. F1'deki süreklilik hipotezi, @rem:card-continuum-hypothesis, $|\mathbb{R}| = \aleph_1$ olduğunu söyler. ZFC ne bu önermeyi ne de değillemesini ispatlar.

::: example ex:crd-omega-one-limit ($\omega_1$ içindeki sayılabilir bir dizi sınırlıdır)
$\alpha_0, \alpha_1, \alpha_2, \dots$ sayılabilir ordinaller olsun. Bunların supremumu, sayılabilir kümelerin sayılabilir bir birleşimi olan $\bigcup_n \alpha_n$ birleşimidir. Her $n$ için bir $f_n \colon \omega \to \alpha_n$ bire bir örten fonksiyon seçilirse, @prop:card-countable-union ispatı gereğince birleşim sayılabilirdir. Demek ki supremum sayılabilir bir ordinaldir ve $\omega_1$'in altında yer alır. Bölüm 8, $\omega_1$'in bu özelliğine düzenlilik der.
:::

::: check chk:crd-hartogs
1. $h(\{a, b, c\})$ nedir? $h(\omega + 5)$ nedir?
2. @thm:crd-hartogs ispatındaki $H$ kümesi neden bir ordinaldir?
3. $\omega_\omega$ bir ardıl kardinal midir? Bir limit ordinal midir?
:::
