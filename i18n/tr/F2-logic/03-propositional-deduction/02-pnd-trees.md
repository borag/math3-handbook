---
title: Ağaç olarak türetimler
source: content/F2-logic/03-propositional-deduction/02-pnd-trees.md
source_hash: "63503cbb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım bir ispatın biçimini belirler. Bir ispat, formüllerden oluşan bir ağaçtır. Yaprakları varsayımlardır, en altta bulunan kökü sonuçtur ve her iç düğüm, hemen üstündeki düğümlerden bir kuralla çıkar. Bazı kurallar, bir varsayımı ispatın bağlı olduğu şeyler listesinden çıkarır. Etiketler, böyle her kuralın hangi varsayımı çıkardığını kaydeder.

## Kurallar

::: definition def:pnd-rule (Çıkarım kuralı)
Şu biçimdeki bir şemaya **çıkarım kuralı** (inference rule) denir:
$$ \dfrac{\varphi_1 \quad \dots \quad \varphi_k}{\varphi} $$
Burada $\varphi_1, \dots, \varphi_k$ formülleri öncüllerdir ve $\varphi$ sonuçtur. Bir kuraldaki harfler herhangi formüllerin yerine geçer ve harflerin yerine konan formüllerin her seçimi kuralın bir örneğini verir. Bir kural, bir öncüldeki bir varsayımı kapatabilir: bu durumda o öncül için bir $\psi$ formülü adlandırır. Bu formül, öncülün üstüne $[\psi]$ biçiminde ve aralarında dikey noktalar olacak şekilde yazılır.
:::

Bu bölümün sistemi **doğal çıkarım**dır (natural deduction). Kuralları @fig:pnd-rule-chart içindeki on kuraldır ve @sec:pnd-and-implies, @sec:pnd-or-negation ile @sec:pnd-classical bunları bağlaç bağlaç açıklar. Her bağlaç için, sol sütunda onu getiren kurallar, sağ sütunda onu kullanan kurallar vardır. Örneğin ${\to}\mathrm{I}$ kuralı şöyle okunur: $\varphi$ varsayımından $\psi$ türettiyseniz $\varphi \to \psi$ sonucuna varabilirsiniz ve $\varphi$ varsayımına artık gerek kalmaz.

::: figure fig:pnd-rule-chart {fig=f2-pnd-rule-chart width=0.95}
Doğal çıkarımın kuralları. ${\to}\mathrm{I}$, ${\vee}\mathrm{E}$ ve RAA kuralları varsayımları kapatır. Kapatılan varsayımlar köşeli parantez ve etiketle gösterilir. Öncülleri doğru yapan her atamada sonuç doğrudur. Burada kapatılmış bir $[\alpha]$ varsayımının altındaki öncül, $\alpha \to$ öncül olarak sayılır. Şekildeki program bunu $\varphi$, $\psi$ ve $\chi$ için sekiz atamanın hepsinde kontrol eder.
:::

Formüller @def:plf-formula tanımındaki formüllerdir ve tek bir anlaşma vardır. Bu bölümde $\neg \varphi$, $\varphi \to \bot$ yerine geçer. Böylece değilleme için ayrı kurallara gerek kalmaz (@sec:pnd-or-negation).

## Türetimler

Bir türetim, her varsayım için altındaki bir kuralın onu kapatıp kapatmadığını kaydetmelidir. Her varsayımın yanına ve kapatma yapan her kuralın yanına bir etiket, yani bir doğal sayı yazarız. $n$ etiketli bir kural, adlandırdığı öncülde, üstündeki $n$ etiketli varsayımları kapatır. $0$ etiketi, açık kalan varsayımlar içindir.

::: definition def:pnd-derivation (Türetim)
Doğal çıkarımın **türetim**leri (derivation), her birinin sonucu ve açık varsayımlar kümesiyle birlikte, tümevarımla tanımlanır.

1. Her $\varphi$ formülü ve her $n$ doğal sayısı için, tek düğümü $\varphi$ olan ve $n$ etiketli ağaç bir türetimdir. Sonucu $\varphi$'dir ve açık varsayımlar kümesi $\{(\varphi, n)\}$'dir.
2. $\dfrac{\varphi_1 \ \dots \ \varphi_k}{\varphi}$ bir kuralın örneği olsun ve $i = 1, \dots, k$ için $D_i$, sonucu $\varphi_i$ ve açık varsayımları $A_i$ olan bir türetim olsun. Kural kapatma yapıyorsa ona bir $n \geq 1$ etiketi seçin, ${\vee}\mathrm{E}$ için iki etiket seçin. Kuralın $\psi$'yi $n$ etiketiyle kapattığı her $i$ öncülü için, $A_i$ içindeki her $(\chi, n)$ çiftinde $\chi = \psi$ olduğunu varsayın. O zaman kökü $\varphi$ olan, kuralı ve etiketini bir çizginin altında taşıyan ve çizginin üstünde $D_1, \dots, D_k$ alt ağaçlarını bulunduran ağaç bir türetimdir. Sonucu $\varphi$'dir. Açık varsayımları $A_1 \cup \dots \cup A_k$ içindeki çiftlerdir. Ancak kuralın $\psi$'yi $n$ etiketiyle kapattığı her $i$ öncülündeki $(\psi, n)$ çiftleri bunun dışındadır.
:::

::: definition def:pnd-open-assumption (Açık ve kapatılmış varsayımlar)
Bir türetimin yaprakları onun varsayımlarıdır. Bir varsayım, altındaki bir kural @def:pnd-derivation tanımındaki 2. adımda onun çiftini çıkarıyorsa **kapatılmış** (discharged) sayılır, aksi hâlde açıktır. $n$ etiketli kapatılmış bir $\varphi$ varsayımını $[\varphi]^n$ ile, açık bir varsayımı $\varphi$ ile yazarız.
:::

2\. adımdaki koşul bir hatayı dışarıda bırakır: $n$ etiketli bir kural, $n$ etiketli ama farklı bir formül taşıyan açık bir varsayımla karşılaşamaz. Koşul, tuhaf görünebilecek iki şeye izin verir. Bir kural, aynı formülü ve etiketi taşıyorlarsa birkaç varsayımı aynı anda kapatabilir. Bir kural, o öncülde etiketini taşıyan açık bir varsayım yoksa hiçbir şeyi kapatmayabilir. İkisi de @fig:pnd-discharge içinde görülür.

::: figure fig:pnd-discharge {fig=f2-pnd-discharge width=0.95}
Sol: $p$ varsayımının etiketi 1'dir ve ${\to}\mathrm{I}^1$ kuralı onu kapatır. $q$ varsayımının altında onun etiketini taşıyan bir kural yoktur, bu yüzden açık kalır ve ağaç $q$'dan $p \to (p \wedge q)$ türetir. Sağ: hiçbir varsayım 2 etiketini taşımadığı için ${\to}\mathrm{I}^2$ kuralı hiçbir şeyi kapatmaz ve ${\to}\mathrm{I}^1$ kuralı $p$'yi kapatır. Ağacın açık varsayımı yoktur.
:::

## Türetilebilirlik

::: definition def:pnd-derivable (Türetilebilir)
$\Gamma$ bir formül kümesi ve $\varphi$ bir formül olsun. Sonucu $\varphi$ olan ve açık varsayımlarının hepsinin formülü $\Gamma$ içinde bulunan bir türetim varsa $\varphi$, $\Gamma$'dan **türetilebilir** (derivable) denir ve $\Gamma \vdash \varphi$ yazılır. $\Gamma$ boşsa $\vdash \varphi$ yazarız. $\{\varphi_1, \dots, \varphi_m\} \vdash \varphi$ için $\varphi_1, \dots, \varphi_m \vdash \varphi$ yazarız.
:::

::: lean def:pnd-derivable
:::

$\Gamma$ kümesi sonsuz olabilir ve türetimin hepsini kullanması gerekmez. $\vdash$ sembolü “türetir” ya da “ispatlar” diye okunur. Bu sembol, @def:plf-consequence tanımındaki $\models$ sembolünün karşılığıdır: $\Gamma \models \varphi$ doğruluk atamaları hakkındadır, $\Gamma \vdash \varphi$ ise ağaçlar hakkındadır. Bölüm 4 bu iki bağıntının eşit olduğunu ispatlar.

::: example ex:pnd-discharge (İki ağacı okumak)
@fig:pnd-discharge içindeki sol ağaçta açık varsayımlar $\{(q, 0)\}$ olduğu için $q \vdash p \to (p \wedge q)$ olur. 2. adımdaki ${\wedge}\mathrm{I}$ türetiminin açık varsayımları $\{(p, 1), (q, 0)\}$'dir ve 1 etiketli ${\to}\mathrm{I}$ kuralı, öncülünde $p$'yi kapatır. $(p, 1)$ çiftinin formülü, koşulun istediği gibi $p$'dir. Sağ ağaçta $\vdash p \to (q \to p)$ olur. ${\to}\mathrm{I}^2$ kuralı hiçbir şeyi kapatmaz ve $(p, 1)$ çifti, $p$'yi kapatan en alttaki ${\to}\mathrm{I}^1$ kuralına ulaşır. Yaprağın etiketi 2 olsaydı, $q$'yu kapatan ${\to}\mathrm{I}^2$ kuralı $(p, 2)$ çiftiyle karşılaşırdı. Burada $p \ne q$ olduğu için ağaç bir türetim olmazdı.
:::

@fig:pnd-opening içindeki ağacın açık varsayımları $\emptyset$ olduğu için $\vdash (p \to q) \to (\neg q \to \neg p)$ olur. Son adımını keserseniz kalan ağacın açık varsayımı $(p \to q, 3)$ olur, yani $p \to q \vdash \neg q \to \neg p$. Aynı ağaç her formül hakkında bir önerme de gösterir: her adım kendi kuralının bir örneği olarak kaldığı için $p$ ve $q$ yerine herhangi $\varphi$ ve $\psi$ formüllerini koyabiliriz. Böylece bütün $\varphi$ ve $\psi$ formülleri için $\vdash (\varphi \to \psi) \to (\neg \psi \to \neg \varphi)$ olur.

::: check chk:pnd-trees
1. 0 etiketli, tek düğümlü $p$ ağacı bir türetim midir? Neyi gösterir?
2. $\dfrac{p \quad q}{p \wedge q}\ {\wedge}\mathrm{I}$ ağacının iki yaprağının da etiketi 0'dır. Bu ağaç hangi $\Gamma \vdash p \wedge q$ ifadelerini gösterir?
3. @fig:pnd-discharge içindeki sol ağaçta $q$ yaprağına 1 etiketini verin. Sonuç bir türetim midir?
:::
