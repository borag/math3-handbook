---
title: Tekil kardinaller
source: content/F9-forcing/08-easton/08-east-singular.md
source_hash: "12ba1339"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Easton teoremi, tekil bir $\kappa$ için $2^\kappa$ hakkında hiçbir şey söylemez. Çarpımda $\kappa$ için bir koordinat yoktur. Geriye ne kadar özgürlük kalır?

## Tekil bir kardinalin kuvveti

$\kappa$ tekil bir kardinal olsun. Önceki gibi $2^{<\kappa}$, $\mu < \kappa$ için $2^\mu$ değerlerinin supremumudur. ZFC'de şu geçerlidir:
$$ 2^\kappa = (2^{<\kappa})^{\operatorname{cf}(\kappa)} . $$ {#eq:east-singular-power}
Bunu görmek için $\theta = \operatorname{cf}(\kappa)$ olsun ve $\kappa$, $\alpha < \theta$ için $\kappa_\alpha < \kappa$ kardinallerinin supremumu olsun. Bir $X \subseteq \kappa$ kümesi $(X \cap \kappa_\alpha)_{\alpha < \theta}$ dizisiyle belirlenir. Böyle dizilerin sayısı en çok $(2^{<\kappa})^\theta$'dır. Diğer yönde $(2^{<\kappa})^\theta \le (2^\kappa)^\theta = 2^\kappa$ olur.

Demek ki $\operatorname{cf}(\kappa)$'dan $2^{<\kappa}$'ya giden fonksiyonları saymamız gerekir. Easton'ın bir modelinde bu fonksiyonlar küçük bir alt parçadan gelir.

::: proposition prop:east-singular (Easton'ın modellerinde tekil kardinaller)
$M[G]$, @thm:east-easton içindeki gibi olsun, $\kappa$ tekil bir kardinal olsun ve $M[G]$'de hesaplanan $\rho = 2^{<\kappa}$ olsun. O zaman $M[G]$'de şu geçerlidir:
$$ 2^\kappa = \begin{cases} \rho & \text{eğer } \operatorname{cf}(\rho) > \kappa, \\ \rho^+ & \text{eğer } \operatorname{cf}(\rho) \le \kappa . \end{cases} $$
Birinci durum, ancak ve ancak $\mu < \kappa$ için $2^\mu$ değerleri bir $\mu$'den itibaren sabitse ortaya çıkar.
:::

::: proof
$\theta = \operatorname{cf}(\kappa)$ olsun. Bu, $\kappa$'nın altında düzenli bir kardinaldir ve $M$'de ve $M[G]$'de aynıdır. Önce $M[G]$'de $\theta$'dan $\rho$'ya giden fonksiyonları sayarız. @cor:east-low gereğince bunların hepsi $M[G^{\le \theta}]$'dadır. @thm:east-easton ispatı, $|\mathbb{P}^{\le \theta}|$'nın $M$'de en çok, $M[G]$'de $2^\theta$ olan $\nu$ kardinali olduğunu gösterir. Demek ki en çok $\rho$'dur.

*Adlar.* $M$'de çalışırız. $M[G^{\le \theta}]$'da $\theta$'dan $\rho$'ya giden bir fonksiyonun basit biçimli bir adı vardır. Her $\xi < \theta$ için büyüklüğü en çok $\theta$ olan bir antizincire ve bu antizincirin her elemanı için $\rho$'nun altında bir değere ihtiyacımız vardır. Bu, $\theta \times \theta$'dan $\mathbb{P}^{\le \theta} \times \rho$'ya giden bir fonksiyondur (antizincirler tekrarlı olarak listelenebilir). Bunların sayısı en çok $\rho^\theta$'dır. Dolayısıyla $M[G]$'deki $\rho^\theta$, en çok $M$'nin $\rho^\theta$ kardinalidir. $M$'deki GCH ve @prop:cof-gch-powers gereğince bu, $\theta < \operatorname{cf}(\rho)$ ise $\rho$, $\operatorname{cf}(\rho) \le \theta$ ise $\rho^+$'dır. $\theta < \kappa \le \rho$ olduğuna dikkat edin.

*İki durum.* $M[G]$'de çalışırız. @eq:east-singular-power gereğince $\rho \le 2^\kappa = \rho^\theta \le \rho^+$ olur. Kofinalite yasası $\operatorname{cf}(2^\kappa) > \kappa$ der. $\operatorname{cf}(\rho) \le \kappa$ ise $2^\kappa \ne \rho$ olur, dolayısıyla $2^\kappa = \rho^+$'dır. $\operatorname{cf}(\rho) > \kappa$ ise $\theta < \operatorname{cf}(\rho)$ olur ve sayım $2^\kappa \le \rho$ verir.

*$\operatorname{cf}(\rho) > \kappa$ ne zaman geçerlidir?* $\mu_0 \le \mu < \kappa$ koşulunu sağlayan bütün $\mu$'ler için $2^\mu = \rho$ ise bütün bu $\mu$'ler için $\operatorname{cf}(\rho) > \mu$ olur. Demek ki $\operatorname{cf}(\rho) \ge \kappa$'dır. $\operatorname{cf}(\rho)$ kardinali düzenlidir, $\kappa$ ise düzenli değildir, dolayısıyla $\operatorname{cf}(\rho) > \kappa$ olur. Değerler bir yerden itibaren sabit değilse $\rho$, $\alpha < \theta$ için $2^{\kappa_\alpha}$ değerlerinin supremumudur ve bunların hiçbirine eşit değildir. Demek ki $\operatorname{cf}(\rho) = \theta \le \kappa$'dır.
:::

Böylece $2^\kappa$, $\kappa$'nın altındaki değerler verildiğinde, yine iki yasanın izin verdiği en küçük değerdir.

::: example ex:east-aleph-omega (ℵ_ω'da iki değer)
*Birinci model.* Bütün $n \in \omega$ için $E(\aleph_n) = \aleph_{n + 2}$ olsun. O zaman $\rho = 2^{<\aleph_\omega} = \sup_n \aleph_{n + 2} = \aleph_\omega$ olur. Kofinalitesi $\aleph_0$'dır. Demek ki $2^{\aleph_\omega} = \aleph_{\omega + 1}$'dir. GCH her $\aleph_n$'de bozulur ve $\aleph_\omega$'da geçerlidir.

*İkinci model.* Bütün $n \in \omega$ için $E(\aleph_n) = \aleph_{\omega + 1}$ olsun. O zaman $\rho = \aleph_{\omega + 1}$ olur. Kofinalitesi $\aleph_\omega$'dan büyüktür, dolayısıyla $2^{\aleph_\omega} = \aleph_{\omega + 1}$'dir. $E(\aleph_n) = \aleph_{\omega + 5}$ değerini $\aleph_{\omega + 1}$ yerine alırsak $2^{\aleph_\omega} = \aleph_{\omega + 5}$ elde ederiz (@fig:east-singular, sağda).
:::

::: figure fig:east-singular {fig=f9-east-singular width=0.92}
$\aleph_\omega$'daki değer. Solda: $2^{\aleph_n} = \aleph_{n + 2}$ değerleri, kofinalitesi fazla küçük olan $\aleph_\omega$'ya doğru yükselir. Bu yüzden $2^{\aleph_\omega}$ bir adım daha yukarıdadır. Sağda: değerler sabittir, $2^{\aleph_n} = \aleph_{\omega + 5}$, ve $2^{\aleph_\omega}$ aynı kardinaldir.
:::

## Tekil kardinaller hipotezi

Tekil bir $\kappa$ için @thm:cof-power-cof gereğince $\kappa^{\operatorname{cf}(\kappa)} > \kappa$ olur, ayrıca $\kappa^{\operatorname{cf}(\kappa)} \ge 2^{\operatorname{cf}(\kappa)}$'dır. İkinci sınır küçükse $\kappa^+$ mümkün olan en küçük değerdir.

::: definition def:east-sch (Tekil kardinaller hipotezi)
Kısaca SCH ile gösterilen **tekil kardinaller hipotezi** (singular cardinals hypothesis) şunu söyler: $\kappa$, $2^{\operatorname{cf}(\kappa)} < \kappa$ koşulunu sağlayan tekil bir kardinal ise $\kappa^{\operatorname{cf}(\kappa)} = \kappa^+$'dır.
:::

Bazı kitaplar başka bir biçim kullanır: $\kappa$ tekil bir güçlü limit kardinal ise $2^\kappa = \kappa^+$'dır. SCH bu biçimi gerektirir. $\kappa$ bir güçlü limit kardinal ise $2^{\operatorname{cf}(\kappa)} < \kappa$ ve $2^{<\kappa} = \kappa$ olur. Demek ki @eq:east-singular-power bize $2^\kappa = \kappa^{\operatorname{cf}(\kappa)} = \kappa^+$ verir. İkinci biçim yalnızca güçlü limit kardinallerden söz eder ve onun birinci biçimi gerektirdiğini iddia etmiyoruz.

::: proposition prop:east-sch-models (Easton'ın modellerinde SCH)
GCH, SCH'yi gerektirir. $M[G]$, @thm:east-easton içindeki gibiyse SCH $M[G]$'de doğrudur.
:::

::: proof
Birinci iddia, @prop:cof-gch-powers önermesinin 2. maddesidir. İkincisi için $\kappa$, $M[G]$'de tekil olsun ve $M[G]$'de $\theta = \operatorname{cf}(\kappa)$ ve $2^\theta < \kappa$ olsun. Son ispattaki gibi, $M[G]$'de $\theta$'dan $\kappa$'ya giden bütün fonksiyonlar $M[G^{\le \theta}]$'dadır ve $|\mathbb{P}^{\le \theta}| \le 2^\theta < \kappa$ olur. Demek ki bunların sayısı en çok $M$'nin $\kappa^\theta$ kardinalidir. $M$'deki GCH gereğince bu $\kappa^+$'dır. @thm:cof-power-cof gereğince daha küçük değildir.
:::

Demek ki GCH'nin bir modeli üzerinde bir Easton çarpımıyla SCH'yi yanlış yapamayız. SCH, ZFC'nin bir teoremi midir?

## Silver teoremi

1974'te Jack Silver, tekil kardinaller hakkında bir ZFC teoremi sundu.

::: theorem thm:east-silver (Silver)
$\kappa$, kofinalitesi sayılamaz olan tekil bir kardinal olsun. Her sonsuz $\mu < \kappa$ kardinali için $2^\mu = \mu^+$ ise $2^\kappa = \kappa^+$'dır.
:::

Demek ki kofinalitesi sayılamaz olan tekil bir kardinal hiçbir zaman GCH'nin bozulduğu ilk yer değildir. Örneğin bütün $\alpha < \omega_1$ için $2^{\aleph_\alpha} = \aleph_{\alpha + 1}$ ise $2^{\aleph_{\omega_1}} = \aleph_{\omega_1 + 1}$ olur.

Silver'ın ilk ispatı jenerik bir ultra kuvvet kullanıyordu [@silver1975]. Biz Baumgartner ve Prikry'nin yalnızca durağan kümeler kullanan ispatını veriyoruz [@baumgartnerprikry1976]. Fikir şudur. Bir $X \subseteq \kappa$ alt kümesi, $X \cap \kappa_\alpha$ başlangıç parçalarıyla betimlenir. $\kappa$'nın altındaki GCH gereğince $\alpha$'da yalnızca $\kappa_\alpha^+$ tane olanaklı parça vardır. Böylece $X$, $\operatorname{cf}(\kappa)$ üzerinde küçük değerli bir fonksiyona dönüşür. İki farklı küme, bir yerden itibaren farklı olan iki fonksiyon verir. Bu özelliği taşıyan kaç fonksiyon olabilir? Cevabı iki lemma verir ve ilk okumada bunların ispatlarını atlayabilirsiniz.

Kısmın geri kalanı için şunları sabit tutalım.

- $\kappa$, $\theta = \operatorname{cf}(\kappa) > \omega$ koşulunu sağlayan tekil bir kardinaldir ve her $\mu < \kappa$ için $2^\mu < \kappa$'dır.
- $(\kappa_\alpha)_{\alpha < \theta}$, supremumu $\kappa$ olan artan bir sonsuz kardinaller dizisidir. Bu dizi *süreklidir*: her limit $\alpha < \theta$ için $\kappa_\alpha = \sup_{\beta < \alpha} \kappa_\beta$ olur. Onu, limit adımlarında supremum alarak kofinal bir diziden elde ederiz. Bu supremumlar $\kappa$'nın altındadır, çünkü $\alpha < \theta = \operatorname{cf}(\kappa)$'dır.

Tanım kümesi $\theta$ olan iki $f$ ve $g$ fonksiyonu için $\{\alpha < \theta : f(\alpha) = g(\alpha)\}$ kümesi $\theta$'da sınırlıysa bu fonksiyonlara *hemen hemen ayrık* denir (@fig:east-silver). Bir ailenin herhangi iki farklı üyesi hemen hemen ayrıksa aile de hemen hemen ayrıktır.

::: figure fig:east-silver {fig=f9-east-silver width=0.9}
Tekil bir kardinalin altında hemen hemen ayrık fonksiyonlar. Yatay eksen $\theta = \operatorname{cf}(\kappa)$'dır ve gri merdivenin yükseklikleri $\kappa_\alpha$'dır. $f$ (noktalar) ve $g$ (halkalar) fonksiyonları solda bazı yerlerde aynı değeri alır, kesikli çizgiden itibaren ise hiçbir yerde almaz. Durağan bir küme üzerinde $f$, sabit bir $\kappa_\beta$ yüksekliğinin altında kalır.
:::

::: lemma lem:east-small-values (Küçük kümelerde değerler)
$F$, tanım kümesi $\theta$ olan ve her $\alpha$ için $f(\alpha) \in A_\alpha$ koşulunu sağlayan $f$ fonksiyonlarının hemen hemen ayrık bir ailesi olsun. $S = \{\alpha < \theta : |A_\alpha| \le \kappa_\alpha\}$ kümesi $\theta$'da durağan ise $|F| \le \kappa$'dır.
:::

::: proof
$\alpha \in S$ için $A_\alpha$'nın yerine, onun $\kappa_\alpha$'ya giden birebir bir fonksiyon altındaki görüntüsünü koyarız. $f \in F$ fonksiyonları da onunla birlikte değişir ve hemen hemen ayrık kalır. Demek ki $\alpha \in S$ için $A_\alpha \subseteq \kappa_\alpha$ varsayabiliriz. $\theta$'nın altındaki limit ordinaller bir club oluşturur. Demek ki $S$'deki bütün limit ordinallerin $S'$ kümesi de durağandır.

*Bir fonksiyon.* $f \in F$ ve $\alpha \in S'$ olsun. O zaman $f(\alpha) < \kappa_\alpha = \sup_{\beta < \alpha} \kappa_\beta$ olur. Demek ki $f(\alpha) < \kappa_{r(\alpha)}$ koşulunu sağlayan en küçük bir $r(\alpha) < \alpha$ vardır. $r$ fonksiyonu $S'$ üzerinde regresiftir. Fodor lemması (@thm:club-fodor) gereğince öyle bir durağan $T_f \subseteq S'$ kümesi ve öyle bir $\beta_f < \theta$ vardır ki bütün $\alpha \in T_f$ için $r(\alpha) = \beta_f$ olur. Demek ki $f$, $T_f$ üzerinde bir kardinalle sınırlıdır: bütün $\alpha \in T_f$ için $f(\alpha) < \kappa_{\beta_f}$'dir.

*Bütün fonksiyonlar.* $f$'yi $(T_f, f \restriction T_f)$ ikilisine göndeririz. Bu dönüşüm birebirdir. $f$ ve $g$'nin ikilileri aynıysa bu fonksiyonlar, $\theta$'da sınırsız olan durağan $T_f$ kümesi üzerinde aynı değerleri alır. $F$ hemen hemen ayrık olduğundan $f = g$ olur. Şimdi ikilileri sayarız. En çok $2^\theta$ tane $T_f$ kümesi vardır. Bir $T$ kümesi ve bir $\beta < \theta$ için $T$'den $\kappa_\beta$'ya giden en çok $\kappa_\beta^\theta$ fonksiyon vardır. $\mu$, $\kappa_\beta$ ile $\theta$'nın büyük olanı olsun. O zaman $\kappa_\beta^\theta \le 2^\mu < \kappa$ olur. Demek ki ikililerin sayısı en çok $2^\theta \cdot \theta \cdot \kappa = \kappa$'dır.
:::

Fonksiyonlar $\kappa_\alpha^+$ tane değer alabiliyorsa Fodor lemmasını doğrudan kullanamayız. İşin püf noktası, fonksiyonları birbiriyle karşılaştırmaktır. Bir $f$ fonksiyonunun altında her $\alpha$'da az yer vardır, çünkü $\kappa_\alpha^+$'nın altındaki bir ordinalin en çok $\kappa_\alpha$ tane öncülü vardır.

::: lemma lem:east-next-values (Bir sonraki büyüklükteki kümelerde değerler)
$F$, tanım kümesi $\theta$ olan ve her $\alpha$ için $f(\alpha) \in A_\alpha$ koşulunu sağlayan $f$ fonksiyonlarının hemen hemen ayrık bir ailesi olsun. $S = \{\alpha < \theta : |A_\alpha| \le \kappa_\alpha^+\}$ kümesi $\theta$'da durağan ise $|F| \le \kappa^+$'dır.
:::

::: proof
Önceki gibi, $\alpha \in S$ için $A_\alpha \subseteq \kappa_\alpha^+$ varsayabiliriz. $f \in F$ ve durağan bir $T \subseteq S$ kümesi için şöyle tanımlayalım:
$$ F_{f, T} = \{g \in F : g(\alpha) \le f(\alpha) \text{, şu elemanların hepsi için: } \alpha \in T\} , \qquad F_f = \bigcup_T F_{f, T} . $$

*$F_f$ küçüktür.* $\alpha \in T$ için, $g \in F_{f, T}$ olmak üzere $g(\alpha)$ değerleri $\{\gamma : \gamma \le f(\alpha)\}$ kümesindedir. $f(\alpha) < \kappa_\alpha^+$ olduğundan bu kümenin büyüklüğü en çok $\kappa_\alpha$'dır. Demek ki @lem:east-small-values lemmasını $F_{f, T}$ ailesine uygulayabiliriz ve $|F_{f, T}| \le \kappa$ elde ederiz. En çok $2^\theta < \kappa$ tane $T$ kümesi vardır, dolayısıyla $|F_f| \le \kappa$ olur.

*$F$ fazla büyük değildir.* $|F| > \kappa^+$ olduğunu varsayalım. $F' \subseteq F$, büyüklüğü $\kappa^+$ olan bir küme olsun. $\bigcup_{f \in F'} F_f$ birleşiminin büyüklüğü en çok $\kappa^+ \cdot \kappa = \kappa^+$'dır. Demek ki öyle bir $g \in F$ vardır ki $f \in F'$ olmak üzere hiçbir $F_f$'de bulunmaz.

$f \in F'$ olsun. O zaman $g \notin F_f$, $\{\alpha \in S : g(\alpha) \le f(\alpha)\}$ kümesinin durağan olmadığını söyler. $S$ kümesi durağandır ve durağan olmayan bu son küme ile $T = \{\alpha \in S : f(\alpha) < g(\alpha)\}$ kümesinin birleşimidir. Durağan olmayan iki kümenin birleşimi durağan değildir. Demek ki $T$ durağandır ve bu, $f \in F_{g, T} \subseteq F_g$ olduğunu gösterir. Bu, her $f \in F'$ için doğrudur. Demek ki $F' \subseteq F_g$ ve $\kappa^+ \le \kappa$ olur. Bu bir çelişkidir.
:::

::: proof
@thm:east-silver teoremini ispatlıyoruz. Bütün sonsuz $\mu < \kappa$ için $2^\mu = \mu^+$ ise bu $\mu$'ler için $2^\mu < \kappa$ olur, çünkü $\kappa$ bir limit kardinaldir. Demek ki yukarıdaki durumdayız. $X \subseteq \kappa$ için $f_X$, $\theta$ üzerinde şöyle verilen fonksiyon olsun:
$$ f_X(\alpha) = X \cap \kappa_\alpha \in \mathcal{P}(\kappa_\alpha) . $$
$X \ne Y$ olsun. İki kümeden yalnız birinde bulunan bir $\xi < \kappa$ vardır. $\xi < \kappa_\beta$ olsun. O zaman bütün $\alpha \ge \beta$ için $f_X(\alpha) \ne f_Y(\alpha)$ olur. Demek ki $f_X$ fonksiyonları, $2^\kappa$ üyesi olan hemen hemen ayrık bir aile oluşturur. Varsayım gereğince her $\alpha < \theta$ için $|\mathcal{P}(\kappa_\alpha)| = \kappa_\alpha^+$'dır. @lem:east-next-values bize $2^\kappa \le \kappa^+$ verir.
:::

İspat neyi kullandı? $2^{\kappa_\alpha} = \kappa_\alpha^+$ eşitliğine yalnızca durağan bir kümedeki $\alpha < \theta$'lar için ihtiyaç duyar. Bu, bütün $\mu < \kappa$ için $2^\mu < \kappa$ olmasını da gerektirir. Demek ki teoremin daha güçlü bir biçimi vardır: GCH, durağan bir kümedeki $\alpha$'lar için $\kappa_\alpha$'da geçerliyse $\kappa$'da da geçerlidir. @exr:east-silver-two alıştırmasında $\kappa$'nın altındaki değerleri $\kappa_\alpha^{++}$ olarak değiştirirsiniz.

Fodor lemması $\theta > \omega$ koşuluna ihtiyaç duyar. Bu yüzden ispat $\aleph_\omega$ hakkında hiçbir şey söylemez.

## Sayılabilir kofinalite

GCH, $\aleph_\omega$'da bozulup onun altında geçerli olabilir mi? Belirli büyük kardinaller tutarlıysa burada cevabı ZFC belirlemez. Üç sonucu ifade ediyoruz. İspatları bu kitabın çok ötesindedir.

- Menachem Magidor, süperkompakt bir kardinali olan bir modelden başladı. $\aleph_\omega$'nın bir güçlü limit kardinal olduğu ve $2^{\aleph_\omega} > \aleph_{\omega + 1}$ koşulunun sağlandığı bir model kurdu [@magidor1977]. Demek ki bu modelde SCH yanlıştır.
- İkinci bir makalede daha da büyük kardinaller kullandı. Yeni modelde GCH $\aleph_\omega$'nın altında doğrudur ve $2^{\aleph_\omega} = \aleph_{\omega + 2}$'dir [@magidor1977a]. Demek ki bu modelde Silver teoremi $\aleph_\omega$ için yanlıştır.
- Saharon Shelah, ZFC'nin bir sınır verdiğini buldu. $\aleph_\omega$ bir güçlü limit kardinal ise $2^{\aleph_\omega} < \aleph_{\omega_4}$'tür [@shelah1994].

Kısım 10.8, Magidor'un yola çıktığı büyük kardinallerin adlarını verir. Shelah'ın teoremindeki $\omega_4$ indisi bir baskı hatası değildir. Bu indis, onun $\prod_n \aleph_n$ gibi çarpımların olanaklı kofinaliteleri teorisinden gelir ve @exr:east-increasing bu teoriye doğru bir ilk adımdır.

::: check chk:east-singular
1. $E(\aleph_0) = \aleph_{\omega + 3}$ biricik değer olsun. $M[G]$'de $2^{\aleph_\omega}$ değerini bulun.
2. $\alpha < \omega_1$ olmak üzere her düzenli $\aleph_\alpha$ için $E(\aleph_\alpha) = \aleph_{\alpha + 2}$ olsun. $M[G]$'de $2^{\aleph_{\omega_1}}$ değerini bulun.
3. @lem:east-small-values ispatı, $(\kappa_\alpha)$ dizisinin sürekli olduğunu nerede kullanır?
4. $\kappa = \aleph_{\omega_1}$ olsun ve GCH bütün $\alpha < \omega_1$ için $\aleph_{\alpha + 1}$'de doğru olsun, doğru olduğu başka hiçbir yer de bilmeyelim. Silver teoreminin daha güçlü biçimi uygulanabilir mi?
:::
