---
title: Kompaktlık
source: content/F2-logic/04-propositional-completeness/05-psc-compactness.md
source_hash: "f5450dc4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 1, sonsuz bir formül kümesinin, sonlu alt kümelerinin her biri sağlanabilirken kendisinin sağlanamaz olup olamayacağını sormuştu (@sec:plf-consequence). Cevap hayırdır. Bu cevap, bu bölümdeki iki teoremden ve türetimlerin bir özelliğinden çıkar: bir türetim sonludur, bu yüzden sonlu sayıda varsayım kullanır.

## Kompaktlık teoremi

::: definition def:psc-finitely-satisfiable (Sonlu sağlanabilir)
Bir $\Gamma$ formül kümesinin her sonlu alt kümesi sağlanabilir ise $\Gamma$ kümesine **sonlu sağlanabilir** (finitely satisfiable) denir.
:::

::: lean def:psc-finitely-satisfiable
:::

Sağlanabilir bir küme sonlu sağlanabilirdir, çünkü $\Gamma$ kümesini sağlayan bir atama, $\Gamma$ kümesinin her alt kümesini de sağlar. Teoremin içeriği bunun karşıtıdır.

::: theorem thm:psc-compactness (Kompaktlık)
1. Bir formül kümesi ancak ve ancak sonlu sağlanabilirse sağlanabilirdir.
2. Her $\Gamma$ formül kümesi ve her $\varphi$ formülü için: ancak ve ancak $\Gamma$ kümesinin bir sonlu $\Gamma_0$ alt kümesi için $\Gamma_0 \models \varphi$ ise $\Gamma \models \varphi$ olur.
:::

::: proof
1. $\Gamma$ sonlu sağlanabilir olsun. $\Gamma$ kümesinin her sonlu alt kümesi sağlanabilirdir, bu yüzden @cor:psc-satisfiable-consistent gereğince tutarlıdır. @prop:psc-consistent-iff önermesinin 4. maddesi gereğince $\Gamma$ tutarlıdır ve @thm:psc-completeness gereğince sağlanabilirdir.
2. Sonlu bir $\Gamma_0 \subseteq \Gamma$ için $\Gamma_0 \models \varphi$ ise $\Gamma \models \varphi$ olur, çünkü $\Gamma$ kümesini sağlayan her $v$, $\Gamma_0$ kümesini de sağlar. Tersine, $\Gamma \models \varphi$ olsun. Tamlıktan $\Gamma \vdash \varphi$ çıkar. @prop:pnd-finite-assumptions gereğince sonlu bir $\Gamma_0 \subseteq \Gamma$ için $\Gamma_0 \vdash \varphi$ olur. Sağlamlıktan $\Gamma_0 \models \varphi$ çıkar.
:::

::: lean thm:psc-compactness
:::

Doğruluk hakkında bir ifade olan bu teoreme **kompaktlık teoremi** (compactness theorem) denir. Türetimlerden söz etmez, ama bizim ispatımız onlardan geçer ve ispatı işleten şey bir türetimin sonlu büyüklüğüdür. @sec:psc-konig, türetim kullanmayan ikinci bir ispat verir. 2. madde, sonsuz bir kümenin bir sonucunun her zaman sonlu bir nedeni olduğunu söyler. 1. madde aynı şeyi sağlanamazlık için söyler: sağlanamaz bir kümenin sağlanamaz bir sonlu alt kümesi vardır.

::: example ex:psc-chain (Sonlu bir neden)
$\Gamma = \{p_0\} \cup \{p_n \to p_{n + 1} : n \in \mathbb{N}\}$ olsun. O zaman $\Gamma \models p_5$ olur ve $\{p_0, p_0 \to p_1, \dots, p_4 \to p_5\}$ sonlu alt kümesi $p_5$ sonucunu zaten verir. Şimdi her $n$ için $\neg p_n \vee \neg p_{n + 1}$ formüllerini ekleyin. Yeni küme sağlanamazdır ve $\{p_0, p_0 \to p_1, \neg p_0 \vee \neg p_1\}$ sonlu alt kümesi sağlanamazdır.
:::

Teorem, uzayların bir özelliğinin adını taşır. Bütün atamaların kümesine, yani değişkenlerden $\{0, 1\}$ kümesine giden fonksiyonların kümesine bir topoloji verin: açık kümeler, tek bir formülü sağlayan atama kümelerinin birleşimleridir. Bu topolojiyle 1. madde, uzayın N3'teki anlamda kompakt olduğunu söyler. Bölüm 8, birinci mertebeden mantık için kompaktlık teoremini ispatlar. Orada teoremin modellerin büyüklüğü için güçlü sonuçları vardır.

## Kompaktlığı kullanmak

Kompaktlık, sonlu nesnelerden sonsuz nesnelere geçmemizi sağlar. Yöntemin üç adımı vardır.

1. Sonsuz problemi bir $\Gamma$ formül kümesi olarak yazın. Nesneyle ilgili her temel evet-hayır sorusu için bir değişken kullanın.
2. $\Gamma$ kümesinin her sonlu alt kümesinin sağlanabilir olduğunu gösterin. Sonlu bir alt küme sonlu sayıda değişkenden söz eder. Dolayısıyla problemin sonlu bir parçasını anlatır ve bu parçayı sonlu durumla çözeriz.
3. Kompaktlık, $\Gamma$ kümesini sağlayan bir atama verir ve sonsuz çözümü ondan okuruz.

Bölüm 1'in değişkenleri $p_0, p_1, \dots$ değişkenleridir. Bir problemde sık sık iki ya da daha fazla indisli değişkenler çıkar. Örneğin $i$ ülkesi ve $c$ rengi için $p_{i, c}$ gibi. İndis çiftlerinin kümesinden $\mathbb{N}$ kümesine giden bir birebir örten fonksiyon, F1, Bölüm 10'daki gibi, bu değişkenleri $p_0, p_1, \dots$ diye yeniden adlandırır. Bu yüzden çift indisleri serbestçe kullanırız.

::: example ex:psc-order (Bir sıralamayı genişletmek)
$X$ sayılabilir bir küme olsun ve $\leq$, $X$ üzerinde bir [[partial-order|kısmi sıralama]] (@def:partial-order) olsun. $X$ üzerinde bu sıralamayı içeren bir [[total-order|tam sıralama]] olduğunu gösteriyoruz. $X$ kümesinin her eleman çifti için bir $p_{x, y}$ değişkeni alın ve bunu “$x$, $y$'den önce gelir ya da ona eşittir” diye okuyun. $\Gamma$ kümesi, $X$ içindeki bütün $x$, $y$, $z$ için şunları içersin:
$$ p_{x, x}, \qquad p_{x, y} \wedge p_{y, x} \to \bot \ (x \neq y), \qquad p_{x, y} \wedge p_{y, z} \to p_{x, z}, \qquad p_{x, y} \vee p_{y, x}, $$
ve $x \leq y$ olan her çift için $p_{x, y}$. $\Gamma$ kümesini sağlayan bir atama, $\leq$ sıralamasını içeren bir tam sıralama tanımlar. $\Gamma$ kümesinin sonlu bir alt kümesi, $X$ kümesinin sonlu bir $Y \subseteq X$ alt kümesinden söz eder. $\leq$ sıralamasının $Y$ üzerindeki kısıtlaması, $Y$ içindeki bir minimal elemanı başa koyup işlemi tekrarlayarak $Y$ üzerinde bir tam sıralamaya genişler. $Y$ üzerindeki bu tam sıralama alt kümeyi sağlar. Kompaktlık gereğince $\Gamma$ sağlanabilirdir. Ayrıntılar için @exr:psc-order-extension alıştırmasına bakın.
:::

::: check chk:psc-compactness
1. $\{p_0 \vee p_1, \neg p_0\} \cup \{p_n \to \neg p_{n + 1} : n \geq 1\}$ kümesi sağlanabilir mi? Sonlu sağlanabilir mi?
2. $\Gamma$ sağlanamaz olsun. $\Gamma$ kümesi tek başına sağlanamaz bir formül içermek zorunda mıdır?
3. @thm:psc-compactness ispatı, bir türetimin sonlu olduğunu nerede kullandı?
:::
