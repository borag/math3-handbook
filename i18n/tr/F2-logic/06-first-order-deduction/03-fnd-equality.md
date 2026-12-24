---
title: Eşitlik
source: content/F2-logic/06-first-order-deduction/03-fnd-equality.md
source_hash: "d6c7f5d0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$=$ sembolü her birinci mertebeden dile aittir ve her yapı onu özdeşlik olarak yorumlar (@def:fol-satisfaction). Bu yüzden eşitliğin kuralları, bağlaçların kuralları gibi mantığa aittir. İki kural yeter: her terim kendisine eşittir ve eşit olanlar birbirinin yerine konabilir.

::: definition def:fnd-equality-rules (Eşitlik kuralları)
$t$ ve $u$ birer terim, $x$ bir değişken ve $\varphi$, içinde $t$'nin ve $u$'nun $x$ için yerine konabilir olduğu bir formül olsun.

1. ${=}\mathrm{I}$ kuralının öncülü yoktur ve sonucu $t = t$'dir.
2. ${=}\mathrm{E}$ kuralı, $t = u$ ve $\varphi[t/x]$ öncüllerinden $\varphi[u/x]$ sonucunu çıkarır.

$$ \dfrac{\phantom{t}}{t = t}\ {=}\mathrm{I} \qquad \dfrac{t = u \quad \varphi[t/x]}{\varphi[u/x]}\ {=}\mathrm{E} $$
Bu iki kurala **eşitlik kuralları** (rules for equality) denir.
:::

::: lean def:fnd-equality-rules
:::

${=}\mathrm{E}$ kuralında $\varphi$ formülü, $u$'nun $t$'nin yerini alacağı yerleri $x$ ile işaretler. $t$'nin öbür bulunuşları kalabilir. @fig:fnd-equality içindeki resim bir adımı gösterir: $y = z$ ve $f(y) \cdot y = e$ öncüllerinden, $\varphi$ formülü $f(x) \cdot y = e$ olmak üzere, kural $f(z) \cdot y = e$ sonucunu verir. Yalnızca $f$'nin altındaki $y$ yaprağı değişir.

::: figure fig:fnd-equality {fig=f2-fnd-equality width=0.95}
${=}\mathrm{E}$ kuralı, bir terim ağacının tek bir yaprağının değişmesi olarak. Burada $f(x) \cdot y = e$ olan $\varphi$ formülü, değişecek yaprakta $x$'i taşır. İki örneği $\varphi[y/x]$ (öncül) ve $\varphi[z/x]$ (sonuç) formülleridir. İkinci $y$ yaprağı $\varphi$ içinde işaretli değildir, bu yüzden kalır.
:::

$\varphi$ üzerindeki koşul, ${\forall}\mathrm{E}$ kuralında olduğu gibi, yakalanmayı engeller. $x = y$ ve $\forall y \, P(x)$ öncüllerinden, $z$ işaretçili $\varphi = \forall y \, P(z)$ formülü $\forall y \, P(y)$ sonucunu verirdi. $y$ terimi $\varphi$ içinde $z$ için yerine konabilir değildir, bu yüzden bu adıma izin verilmez. Bu doğrudur: $\{0, 1\}$ kümesi ve $P = \{0\}$ ile kurulan yapıda, $x = y = 0$ altında iki öncül de doğrudur ve $\forall y \, P(y)$ yanlıştır.

::: proposition prop:fnd-equality-derived (Simetri, geçişkenlik ve kongrüans)
Bütün $t$, $u$, $v$, $t_1, \dots, t_n$ ve $u_1, \dots, u_n$ terimleri, $n$-li her $f$ fonksiyon sembolü ve $n$-li her $R$ bağıntı sembolü için:

1. $t = u \vdash u = t$;
2. $t = u, u = v \vdash t = v$;
3. $t_1 = u_1, \dots, t_n = u_n \vdash f(t_1, \dots, t_n) = f(u_1, \dots, u_n)$;
4. $t_1 = u_1, \dots, t_n = u_n, R(t_1, \dots, t_n) \vdash R(u_1, \dots, u_n)$.
:::

::: proof
$x$, terimlerde bulunmayan bir değişken olsun. Madde 1 için $\varphi$ formülü $x = t$ olsun. O zaman $\varphi[t/x]$ formülü $t = t$'dir ve onu ${=}\mathrm{I}$ verir. $\varphi[u/x]$ formülü ise $u = t$'dir:
$$ \dfrac{t = u \qquad \dfrac{\phantom{t}}{t = t}\ {=}\mathrm{I}}{u = t}\ {=}\mathrm{E} $$
Madde 2 için $\varphi$ formülü $t = x$ olsun. $u = v$ ve $\varphi[u/x]$ (yani $t = u$) öncüllerinden kural $\varphi[v/x]$ sonucunu, yani $t = v$'yi verir. Madde 3 için ${=}\mathrm{I}$ ile elde edilen $f(t_1, \dots, t_n) = f(t_1, \dots, t_n)$ ile başlayın ve her adımda sağdaki bir argümanı değiştirin. Adım $i$, $t_i = u_i$ öncülünü ve $f(t_1, \dots, t_n) = f(u_1, \dots, u_{i-1}, x, t_{i+1}, \dots, t_n)$ formülünü kullanır. $n$ adımdan sonra sağ taraf $f(u_1, \dots, u_n)$ olur. Madde 4, $R(u_1, \dots, u_{i-1}, x, t_{i+1}, \dots, t_n)$ formülü ve $R(t_1, \dots, t_n)$ öncülüyle aynı biçimde gösterilir. Buradaki hiçbir formülde niceleyici yoktur, bu yüzden her terim yerine konabilirdir.
:::

::: lean prop:fnd-equality-derived
:::

Demek ki $=$, fonksiyon ve bağıntı sembollerinin saygı gösterdiği bir denklik bağıntısıdır ve kuralların onun hakkında söyleyebildiği her şey budur. Bölüm 7 bunu kullanır: önce $=$'in bu türden bir denklik bağıntısı olarak yorumlandığı, sonra özdeşliğe çevrildiği yapılar kurar.

## Birinci mertebeden türetimler

Artık kuralları bir araya getirebiliriz.

::: definition def:fnd-derivable (Birinci mertebeden türetim)
$\mathcal{L}$ birinci mertebeden bir dil olsun. Formülleri $\mathcal{L}$'nin formülleri olan ve adımları @fig:pnd-rule-chart, @def:fnd-forall-rules, @def:fnd-exists-rules ya da @def:fnd-equality-rules içindeki kuralların, koşullarıyla birlikte, örnekleri olan bir türetime (@def:pnd-derivation) **birinci mertebeden türetim** (first-order derivation) denir. Açık varsayımları @def:pnd-open-assumption tanımındaki gibidir. Bir $\Gamma$ formül kümesi ve $\mathcal{L}$'nin bir $\varphi$ formülü için $\Gamma \vdash \varphi$, sonucu $\varphi$ olan ve bütün açık varsayımları $\Gamma$ içinde bulunan bir birinci mertebeden türetimin var olması demektir.
:::

::: lean def:fnd-derivable
:::

@fig:fnd-quantifier-rules içindeki resim altı yeni kuralı gösterir. Türetimler üzerinde tümevarım (@lem:pnd-induction-derivations) birinci mertebeden türetimler için de çalışır, her yeni kural için bir durum daha vardır. Zayıflatma (@prop:pnd-weakening) aynı ispatla doğrudur, çünkü $\Gamma$'dan bir türetim her daha büyük kümeden de bir türetimdir. @prop:pnd-move-assumption önermesinin ispatı yalnızca koşulsuz olan ${\to}\mathrm{I}$ ve ${\to}\mathrm{E}$ kurallarını kullanır, bu yüzden $\Gamma \cup \{\varphi\} \vdash \psi$ ancak ve ancak $\Gamma \vdash \varphi \to \psi$ ise doğrudur. Kesme de bundan çıkar: $\Gamma \vdash \varphi$ ve $\Delta \cup \{\varphi\} \vdash \psi$ öncüllerinden $\Delta \vdash \varphi \to \psi$ elde ederiz ve ${\to}\mathrm{E}$ $\Gamma \cup \Delta \vdash \psi$ sonucunu verir. $\varphi$'nin türetimini $\varphi$ yapraklarına eklemek de işe yarardı ama bu yaprakların altındaki bir koşulu bozabilir, bu yol ise sorunu önler. Bölüm 3'ün türetilmiş kuralları, örneğin üçüncü hâlin olmazlığı (@prop:pnd-excluded-middle), bütün birinci mertebeden formüller için de geçerlidir.

::: figure fig:fnd-quantifier-rules {fig=f2-fnd-quantifier-rules width=0.95}
$\forall$, $\exists$ ve $=$ için kurallar, @fig:pnd-rule-chart düzeninde ve her kuralın koşulu altında. İki özdeğişken koşulu renklidir.
:::

::: check chk:fnd-equality
1. $x = y \vdash f(f(x)) = f(f(y))$ ve $t = u, u = v \vdash v = t$ türetimlerini yapın.
2. $x = y$ ve $R(x, x)$ öncüllerinden $R(x, y)$ adımını hangi $\varphi$ formülleri verir, $R(y, y)$ sonucunu hangileri verir?
3. $\vdash \forall x \, \exists y \, (x = y)$ türetimini yapın.
:::
