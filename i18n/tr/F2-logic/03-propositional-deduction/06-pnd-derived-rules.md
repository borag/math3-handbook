---
title: Türetilmiş kurallar
source: content/F2-logic/03-propositional-deduction/06-pnd-derived-rules.md
source_hash: "c8571e52"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdiye kadar tek tek türetimler kurduk. Bu kısım, bütün türetimler hakkındaki olguları aynı anda ispatlar. Varsayım ekleyebiliriz, bir türetimi başka bir türetimin bir varsayımının yerine koyabiliriz ve türetilmiş kuralları sistemin kuralları gibi kullanabiliriz. Araç, türetimler üzerinde tümevarımdır.

## Türetimler üzerinde tümevarım

::: lemma lem:pnd-induction-derivations (Türetimler üzerinde tümevarım)
$P$, türetimlerin bir özelliği olsun. $P$ özelliğinin tek düğümlü her türetimde geçerli olduğunu varsayalım. Ayrıca her kural için, öncüllerinin $D_1, \dots, D_k$ türetimlerinde $P$ geçerliyse, @def:pnd-derivation tanımının 2. adımının bunlardan kurduğu türetimde de $P$ geçerli olsun. O zaman $P$ her türetimde geçerlidir.
:::

::: proof
Düğüm sayısı üzerinde güçlü tümevarımla gösteririz. Tek düğümlü bir $D$ türetiminde $P$ vardır. Daha büyük bir türetim, 2. adımla, daha az düğümlü $D_1, \dots, D_k$ türetimlerinden kurulur. Tümevarım hipotezi gereğince bunlarda $P$ vardır, dolayısıyla $D$ türetiminde de $P$ vardır.
:::

::: lean lem:pnd-induction-derivations
:::

Bu, formüller üzerinde tümevarımla (@thm:plf-induction-formulas) aynı ilkedir ve aynı nedene dayanır: türetimler, tek düğümlü ağaçları içeren ve kurallar altında kapalı olan en küçük kümeyi oluşturur. İlk kullanım, etiketler üzerine bir gözlemdir. $D$ bir türetim, $(\varphi, n)$ de onun bir açık varsayımı olsun. Bu çifti taşıyan her yaprağa bunun yerine $0$ etiketini verin. $D$ üzerinde tümevarımla, elde edilen ağaç aynı sonuca sahip bir türetimdir ve açık varsayımları, $D$ türetiminin açık varsayımlarında $(\varphi, n)$ yerine $(\varphi, 0)$ konulmuş hâlidir. 2. adımın koşulu yalnızca etiketi kuralın etiketi olan çiftlere bakar ve $0$ hiçbir zaman böyle bir etiket değildir. Bu yüzden, işimize yaradığında, bütün açık varsayımların etiketinin $0$ olduğunu varsayabiliriz.

::: proposition prop:pnd-weakening (Zayıflatma)
$\Gamma \vdash \varphi$ ve $\Gamma \subseteq \Delta$ ise $\Delta \vdash \varphi$.
:::

::: proof
Açık varsayımlarının formülleri $\Gamma$ içinde olan bir $\varphi$ türetiminde, bu formüller $\Delta$ içindedir.
:::

::: lean prop:pnd-weakening
:::

::: proposition prop:pnd-finite-assumptions (Sonlu sayıda varsayım)
$\Gamma \vdash \varphi$ ise $\Gamma$'nın bir sonlu $\Gamma_0$ alt kümesi için $\Gamma_0 \vdash \varphi$ olur.
:::

::: proof
@lem:pnd-induction-derivations gereğince her türetimin yaprak sayısı sonludur. $\Gamma_0$, $\varphi$ formülünün $\Gamma$'dan bir türetiminin açık varsayımlarının formüllerinden oluşan küme olsun.
:::

::: lean prop:pnd-finite-assumptions
:::

@prop:pnd-finite-assumptions önermesinin tablolarda bu kadar kolay bir karşılığı yoktur. “$\Gamma \models \varphi$ ise $\Gamma$'nın bir sonlu $\Gamma_0 \subseteq \Gamma$ alt kümesi için $\Gamma_0 \models \varphi$ olur” önermesi, Bölüm 4'ün kompaktlık teoremidir ve orada ispatı tamlık üzerinden ve @prop:pnd-finite-assumptions ile yapılır.

## Kesme

::: proposition prop:pnd-cut (Kesme)
$\Gamma \vdash \varphi$ ve $\Delta \cup \{\varphi\} \vdash \psi$ ise $\Gamma \cup \Delta \vdash \psi$ olur.
:::

::: proof
$D$, $\varphi$ formülünü $\Gamma$'dan türetsin ve bütün açık varsayımlarının etiketi $0$ olsun. $E$ de $\psi$ formülünü $\Delta \cup \{\varphi\}$ kümesinden türetsin. $E$ türetiminin $\varphi$ formülünü taşıyan her açık yaprağını, @fig:pnd-cut içindeki resimdeki gibi, $D$ türetiminin bir kopyasıyla değiştirin. Sonucun, yani $E'$ türetiminin, $\psi$ formülünün bir türetimi olduğunu ve açık varsayımlarının, $E$ türetiminin $\varphi$ yaprakları dışındaki açık varsayımları ile $D$ türetiminin açık varsayımlarından oluştuğunu $E$ üzerinde tümevarımla gösteririz. $E$ türetiminin bir yaprağı ya olduğu gibi kalır ya da $D$ olur. $E$ türetiminin bir adımında öncüller, tümevarım hipoteziyle türetimlerdir ve 2. adımın koşulu sağlanır. $D$ kopyalarının eklediği çiftlerin etiketi $0$ olduğu için $E$ türetiminin hiçbir kuralı bunları kapatmaz ve koşul bunlara bakmaz. Diğer çiftler $E$ türetiminin çiftleridir. Böylece $E'$ türetiminin açık varsayımlarının formülleri $\Gamma \cup \Delta$ içindedir.
:::

::: lean prop:pnd-cut
:::

::: figure fig:pnd-cut {fig=f2-pnd-cut width=0.95}
Bir kesme. $p$ ve $r$ varsayımlarından $p \wedge r$ türetimindeki $p$ yaprağı, $p \wedge q$ varsayımından $p$ türetimiyle değiştirilir. Sonuç, $p \wedge q$ ve $r$ varsayımlarından $p \wedge r$ türetir.
:::

$D$ içindeki etiketler soruna yol açmaz: bunlar $D$ içindeki kurallara aittir ve $D$ çiftleri $E$ türetimine ulaşmadan önce kapatılır. $D$ türetiminin açık etiketleri, $E$ türetiminin aynı etiketli bir kuralına takılabilirdi. İspatın önce bunları $0$ yapmasının nedeni budur. @fig:pnd-cut küçük bir durumu gösterir. $E'$ türetimi, $D$ ile $E$ türetimlerinin toplamından büyük olabilir: $D$, $E$ türetiminin her $\varphi$ yaprağı için bir kez kopyalanır.

::: proposition prop:pnd-move-assumption (Varsayımı taşımak)
Her $\Gamma$ kümesi ve her $\varphi$ ile $\psi$ formülü için: ancak ve ancak $\Gamma \vdash \varphi \to \psi$ ise $\Gamma \cup \{\varphi\} \vdash \psi$ olur.
:::

::: proof
$D$, $\psi$ formülünü $\Gamma \cup \{\varphi\}$ kümesinden türetsin. $D$ içinde hiçbir yerde geçmeyen bir $n \geq 1$ etiketi seçin ve $\varphi$ formülünü taşıyan her açık yaprağa $n$ etiketini verin. Etiketler üzerine gözlemdeki gibi sonuç bir türetimdir ve onun hiçbir kuralının etiketi $n$ olmadığı için bu yapraklar hâlâ açıktır. Sonra ${\to}\mathrm{I}^n$ bunların hepsini kapatır ve $\Gamma$'dan $\varphi \to \psi$ verir. Tersine, $\Gamma$'dan $\varphi \to \psi$ türetiminden ve yeni $\varphi$ yaprağından, ${\to}\mathrm{E}$ kuralı $\Gamma \cup \{\varphi\}$ kümesinden $\psi$ verir.
:::

::: lean prop:pnd-move-assumption
:::

@prop:pnd-move-assumption önermesi, Bölüm 1'deki anlamsal çıkarımın (@prop:plf-semantic-deduction) karşılığıdır. Tekrarlanınca şunu verir: ancak ve ancak $\vdash \varphi_1 \to (\varphi_2 \to \dots (\varphi_m \to \psi) \dots)$ ise $\varphi_1, \dots, \varphi_m \vdash \psi$ olur.

## Türetilmiş kurallar

Kapatma yapmayan bir $\dfrac{\varphi_1 \ \dots \ \varphi_k}{\varphi}$ kuralı, her örneği için $\varphi_1, \dots, \varphi_k \vdash \varphi$ ise türetilmiş bir kuraldır. @prop:pnd-cut önermesi $k$ kez kullanılınca, türetilmiş bir kural türetimlerde sistemin bir kuralıymış gibi kullanılabilir: kendi türetiminin kısaltmasıdır. İşte üç tane; arkalarında @sec:pnd-or-negation ve @sec:pnd-classical kısımlarının türetimleri vardır:
$$ \dfrac{\varphi \to \psi \quad \neg \psi}{\neg \varphi}\ \mathrm{MT} \qquad \dfrac{\varphi}{\neg \neg \varphi}\ {\neg\neg}\mathrm{I} \qquad \dfrac{\neg \neg \varphi}{\varphi}\ {\neg\neg}\mathrm{E} $$
İlki, modus tollens, @fig:pnd-opening içindeki ağacın son iki adımı çıkarılmış hâlidir. İlk ikisi sezgicidir, üçüncüsü RAA ister.

::: proposition prop:pnd-de-morgan (De Morgan yasaları)
Her $\varphi$ ve $\psi$ formülü için:

1. $\neg (\varphi \vee \psi) \vdash_{\mathrm{i}} \neg \varphi \wedge \neg \psi$ ve $\neg \varphi \wedge \neg \psi \vdash_{\mathrm{i}} \neg (\varphi \vee \psi)$;
2. $\neg \varphi \vee \neg \psi \vdash_{\mathrm{i}} \neg (\varphi \wedge \psi)$;
3. $\neg (\varphi \wedge \psi) \vdash \neg \varphi \vee \neg \psi$.
:::

::: proof
1\. maddenin ilk yarısı @ex:pnd-de-morgan-or örneğidir. İkincisi için $[\varphi \vee \psi]^1$ varsayımını yapın. $[\varphi]^2$ durumunda ${\wedge}\mathrm{E}$, $\neg \varphi \wedge \neg \psi$ varsayımından $\neg \varphi$ verir ve ${\to}\mathrm{E}$, $\bot$ verir. $[\psi]^3$ durumu aynıdır. Sonra ${\vee}\mathrm{E}^{2, 3}$, $\bot$ verir ve ${\to}\mathrm{I}^1$, $\neg (\varphi \vee \psi)$ verir.

2 için $[\varphi \wedge \psi]^1$ varsayımını yapın. $[\neg \varphi]^2$ durumunda ${\wedge}\mathrm{E}$ ile $\varphi$ ve ${\to}\mathrm{E}$ ile $\bot$ elde edin. $[\neg \psi]^3$ durumu aynıdır. $\neg \varphi \vee \neg \psi$ üzerinde ${\vee}\mathrm{E}^{2, 3}$, $\bot$ verir ve ${\to}\mathrm{I}^1$, $\neg (\varphi \wedge \psi)$ verir.

3 için $[\neg (\neg \varphi \vee \neg \psi)]^1$ varsayımını yapın. $[\neg \varphi]^2$ varsayımından ${\vee}\mathrm{I}$ ile $\neg \varphi \vee \neg \psi$ elde edin, sonra 1. varsayımla $\bot$ elde edin ve $\mathrm{RAA}^2$ ile $\varphi$ elde edin. Aynı biçimde, $[\neg \psi]^3$ ve $\mathrm{RAA}^3$ ile $\psi$ elde edin. Sonra ${\wedge}\mathrm{I}$, $\varphi \wedge \psi$ verir ve $\neg (\varphi \wedge \psi)$ ile birlikte ${\to}\mathrm{E}$ kuralı $\bot$ verir. Son olarak $\mathrm{RAA}^1$, $\neg \varphi \vee \neg \psi$ verir.
:::

::: lean prop:pnd-de-morgan
:::

3\. maddenin türetimi RAA'yı üç kez kullanır ve RAA'dan kaçınılamaz: $\neg (p \wedge q) \nvdash_{\mathrm{i}} \neg p \vee \neg q$. Bölüm 4'ün üç değerli tablosu bunu göstermez ve ispat, sezgici mantığın Kripke modellerini kullanır [@vandalen2013]. F1'in tabloları farkı görmez, çünkü her yasanın iki tarafının tablosu aynıdır (@prop:de-morgan-logic).

::: check chk:pnd-derived-rules
1. $\varphi \to \psi$ ve $\neg \psi$ yapraklarıyla MT kuralının türetimini yazın.
2. $\varphi, \psi \vdash \varphi \wedge \psi$ türetiminden yola çıkarak ve @prop:pnd-move-assumption önermesini kullanarak $\vdash \varphi \to (\psi \to \varphi \wedge \psi)$ olduğunu gösterin.
3. Sonsuz bir $\Gamma$ için $\Gamma \vdash \varphi$ ise en çok on formüllü bir $\Gamma_0$ için $\Gamma_0 \vdash \varphi$ olur mu?
:::
