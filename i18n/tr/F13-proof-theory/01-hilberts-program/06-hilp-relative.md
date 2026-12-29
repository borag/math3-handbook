---
title: O tutarlıysa bu da tutarlıdır
source: content/F13-proof-theory/01-hilberts-program/06-hilp-relative.md
source_hash: "1060e4ac"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathsf{PRA}$, $\mathsf{PA}$'nın tutarlı olduğunu ispatlayamaz. Ama “$T$ tutarlıysa $S$ de tutarlıdır” biçiminde birçok önermeyi ispatlayabilir. Böyle bir önerme, kuşkuyu bir teoriden bir başkasına taşır. Bu, Hilbert programının işleyen bir parçasıdır ve bu kısım ne zaman işlediğini gösterir.

## Teoriler arasında yorumlar

F2, bir yapının başka bir yapıdaki yorumunu tanımladı (@def:dfn-interpretation). Aynı fikre, doğruluğun yerini ispatların aldığı teoriler için de ihtiyacımız var. Bizim biçimimiz daha basittir: $S$'nin bir nesnesinin rolünü $T$'nin tam olarak bir nesnesi oynar.

::: definition def:hilp-theory-interpretation (Bir teorinin yorumu) {lean="none: Mathlib has maps between languages, but no interpretations of theories"}
$S$ ve $T$ teoriler olsun ve $S$'nin dilinde sonlu sayıda sembol bulunsun. $S$'nin $T$'deki bir $\iota$ *yorumu*, $T$'nin formüllerinden oluşur. *Tanım kümesi* için bir $\delta(x)$ formülü vardır. $S$'nin her $R$ bağıntı sembolü için bir $R^{\iota}(\vec{x})$ formülü ve $S$'nin her $f$ fonksiyon sembolü ya da sabiti için bir $f^{\iota}(\vec{x}, y)$ formülü vardır. Bir $A$ formülünün $A^{\iota}$ çevirisi, $S$'nin sembollerinin yerine bu formülleri koyar ve bütün niceleyicileri $\delta$'ya kısıtlar. Eşitlik, eşitlik olarak kalır. $T$ teorisi şunları ispatlamalıdır:

1. $\exists x \, \delta(x)$;
2. her $f$ için: $\vec{x}$'in her bileşeni için $\delta$ sağlanıyorsa, tam olarak bir $y$, $\delta(y)$ ve $f^{\iota}(\vec{x}, y)$ koşullarını sağlar;
3. $S$'nin her $A$ aksiyomu için $A^{\iota}$.
:::

İçinde başka bir terim bulunan bir terim içeren atomik bir formül, @def:hilp-contains-pra içindeki gibi, önce içteki değerler için yeni değişkenlerle yazılır. “Kısıtlar”, $\forall x \, A$'nın $\forall x \, (\delta(x) \rightarrow A^{\iota})$'ya, $\exists x \, A$'nın ise $\exists x \, (\delta(x) \wedge A^{\iota})$'ya dönüştüğü anlamına gelir.

::: example ex:hilp-even-numbers (Çift sayılar üzerinde aritmetik)
$\mathsf{PA}$'yı, tanım kümesi çift sayılar olmak üzere $\mathsf{PA}$'da yorumlarız. $n$'nin rolünü $2n$ sayısı oynar. Bu yüzden şöyle olsun:
$$ \begin{aligned} & \delta(x) \colon \exists z \; x = z + z , & & S^{\iota}(x, y) \colon y = S(S(x)) , \\ & {+}^{\iota}(x, z, y) \colon y = x + z , & & {\cdot}^{\iota}(x, z, y) \colon y + y = x \cdot z . \end{aligned} $$
0 sabiti ve sıralama olduğu gibi kalır. Çarpımın bir düzeltmeye ihtiyacı vardır: $m \cdot n$'nin rolünü $2mn$ oynar ve bu, $2m \cdot 2n$'nin yarısıdır. Doğru $SS0 + SS0 = SSSS0$ cümlesi, $\mathsf{PA}$'nın sayıları hakkında $4 + 4 = 8$ önermesine dönüşür.

$\mathsf{PA}$, ilk iki koşulu çift sayılar için yasalarıyla ispatlar (@prop:pa-division). $\mathsf{Q}$'nun sekiz aksiyomunun çevirilerini de ispatlar. Bir $A(x)$ formülü için tümevarım aksiyomu şuna dönüşür:
$$ A^{\iota}(0) \wedge \forall x \, \bigl( \delta(x) \rightarrow ( A^{\iota}(x) \rightarrow A^{\iota}(S(S(x))) ) \bigr) \rightarrow \forall x \, ( \delta(x) \rightarrow A^{\iota}(x) ) , $$
$\mathsf{PA}$ bunu, $A^{\iota}(z + z)$ formülü için $z$ üzerinde kendi tümevarımıyla ispatlar. Sonsuz sayıda tümevarım aksiyomu vardır ve bir ispat kalıbı hepsi için iş görür. Bir program, $A$'yı alınca ispatı yazabilir.
:::

$\iota$, $S$'nin $T$'deki bir yorumuysa ve $T$ tutarlıysa $S$ tutarlıdır. Modellerle bu kısadır. $T$'nin bir modelini alın. $\delta$'yı sağlayan elemanlar, formüllerin verdiği bağıntılar ve fonksiyonlarla birlikte $S$'nin bir modelini oluşturur, dolayısıyla $S$ tutarlıdır (@cor:fnd-consistent-if-model). Ama bu akıl yürütme idealdir. Tamlık teoremini kullanır ve model sonsuz olabilir. Biz önermeyi $\mathsf{PRA}$'da istiyoruz ve orada ispatlarla çalışmamız gerekir.

::: theorem thm:hilp-relative ($\mathsf{PRA}$'da göreli tutarlılık) {lean="none: Mathlib has no arithmetization of proofs"}
$S$ ve $T$, aksiyomlarının ilkel özyinelemeli listeleri olan teoriler ve $\iota$, $S$'nin $T$'deki bir yorumu olsun. Şu koşullardan birinin sağlandığını varsayalım:

1. $S$ sonlu bir aksiyom listesiyle verilmiştir;
2. $\mathsf{PRA}$'nın şunu ispatladığı ilkel özyinelemeli bir $g$ fonksiyonu vardır: her $n$ için $g(n)$, $S$'nin $n$ numaralı aksiyomunun çevirisinin $T$'de bir ispatıdır.

O zaman $\mathsf{PRA} \vdash \mathrm{Con}_T \rightarrow \mathrm{Con}_S$.
:::

$S$ ve $T$ teorilerinin $\mathsf{PRA}$'yı içermesi gerekmez. Burada $\mathrm{Con}_T$, hiçbir $p$'nin $T$'de $\bot$'nin bir ispatı olmadığını söyler ve $\mathsf{PRA}$ bunu aksiyomların her ilkel özyinelemeli listesi için söyleyebilir.

::: proof
Plan, $S$'de $\bot$'nin bir ispatını $T$'de $\bot$'nin bir ispatına çeviren ilkel özyinelemeli bir $r$ fonksiyonu tanımlamaktır. Sonra $r$'nin bunu yaptığını $\mathsf{PRA}$'da kontrol ederiz.

*Birinci koşul ikinciyi verir.* $S$'nin aksiyomları $A_1, \dots, A_j$ ise $T$'de $A_1^{\iota}, \dots, A_j^{\iota}$'nın sabit ispatları vardır. $g$, bu $j$ kod arasından seçsin. @lem:hilp-computes gereğince $\mathsf{PRA}$, bunların her birinin denetlemeden geçtiğini ispatlar.

*Bir türetimin çevirisi.* $D$, $S$'nin dilinde, açık varsayımları $C_1, \dots, C_j$ ve sonucu $B$ olan bir türetim olsun. $D$ üzerinde özyinelemeyle $T$'nin dilinde bir $D^{\iota}$ türetimi kurarız. Sonucu $B^{\iota}$'dır. Açık varsayımları şunların arasındadır: $C_1^{\iota}, \dots, C_j^{\iota}$, $D$'nin bir yerinde serbest olan $x$ değişkenleri için $\delta(x)$ formülleri ve @def:hilp-theory-interpretation tanımının ilk iki koşulundan gelen, $T$'nin sonlu sayıda teoremi.

- Bağlaçların kuralları olduğu gibi kalır, çünkü çeviri bağlaçları değiştirmez.
- ${\forall}\mathrm{I}$ kuralı için $\delta(y)$'nin açık bir varsayım olabildiği bir $B^{\iota}(y)$ türetimi elimizdedir. Onu ${\to}\mathrm{I}$ ile kapatır, sonra ${\forall}\mathrm{I}$ kullanırız. Bu, $\forall x \, (\delta(x) \rightarrow B^{\iota}(x))$ verir. $y$ üzerindeki koşul yine sağlanır.
- ${\forall}\mathrm{E}$ kuralını bir $t$ terimiyle alın. İkinci koşul, $t$ üzerinde özyinelemeyle, “$\delta(y)$ olan tam olarak bir $y$, $t$'nin değeridir” önermesinin bir türetimini verir. Bunun varsayımları, $t$'nin $x$ değişkenleri için $\delta(x)$'tir. $B$ üzerinde özyinelemeyle, $B(t)^{\iota}$ formülü bu $y$ için $B^{\iota}(y)$'ye denktir. Dolayısıyla $\forall x \, (\delta(x) \rightarrow B^{\iota}(x))$, $B(t)^{\iota}$'yı verir.
- ${\exists}\mathrm{I}$ kuralında ve eşitlik kurallarında da terimler vardır ve $y$ aynı yolla $t$'nin yerini alır.
- ${\exists}\mathrm{E}$ kuralı bir $B(y)$ varsayımını kapatır. Çeviriden sonra kapatılan varsayım $\delta(y) \wedge B^{\iota}(y)$'dir ve bu hem $\delta(y)$'yi hem $B^{\iota}(y)$'yi verir.

Her durum, $B$'den, $t$'den ve $\iota$'nın sonlu sayıdaki formülünden yazılabilen bir türetim parçası ekler. Dolayısıyla $D \mapsto D^{\iota}$, değerler geçmişi özyinelemesiyle, kodlar üzerinde ilkel özyinelemelidir.

*Son.* $D$, $S$'de $\bot$'nin bir ispatı olsun. Açık varsayımları $S$'nin aksiyomlarıdır. $D^{\iota}$'da $n$ numaralı aksiyomun çevirisinin üstüne $g(n)$ ispatını, $T$'nin öbür teoremlerinin üstüne de sabit ispatları koyun. Geriye kalan tek varsayımlar, bazı $z$ değişkenleri için $\delta(z)$ formülleridir. $T$, $\exists z \, \delta(z)$'yi ispatlar ve $\bot$'nin serbest değişkeni yoktur, bu yüzden ${\exists}\mathrm{E}$ bu varsayımları birer birer kaldırır. $r(D)$ sonucu, $T$'de $\bot$'nin bir ispatıdır.

*$\mathsf{PRA}$ içinde.* “$D$ türetimler için denetlemeden geçerse $D^{\iota}$ da, adı verilen varsayımlarla geçer” önermesi, sınırsız niceleyicisi olmayan bir formüldür. $\mathsf{PRA}$ bunu, her kural için bir durumla, $D$'nin kodu üzerinde güçlü tümevarımla ispatlar. İkinci koşul, $\mathsf{PRA}$'nın $g$'nin değerleri için aynısını bildiğini söyler. Böylece $\mathsf{PRA}$ şunu ispatlar: $p$, $S$'de $\bot$'nin bir ispatıysa $r(p)$, $T$'de $\bot$'nin bir ispatıdır. Bu, $\neg \mathrm{Con}_S \rightarrow \neg \mathrm{Con}_T$ verir.
:::

Koşul 2, @ex:hilp-even-numbers için sağlanır. Sonlucu bir akıl yürütme, sonsuz sayıda ayrı ispat kullanamaz. Onları yazan tek bir kurala ve kuralın doğru olduğunun sonlucu bir ispatına ihtiyacı vardır. İki koşuldan hiçbiri sağlanmazsa sonuç geçerli olmayabilir. @exr:hilp-bare-interpretation, teoremleri $\mathsf{PA}$'nınkilerle aynı olan bir $S$ teorisi içerir, dolayısıyla özdeş çeviri onu $\mathsf{PA}$'da yorumlar. Ama $\mathsf{PRA}$, $\mathsf{PA}$ tutarlıysa $S$'nin de tutarlı olduğunu ispatlamaz.

F7, teorileri güçlerine göre karşılaştırmak için göreli tutarlılığı kullandı (@sec:tstr-ways). Orada koşullu önermeyi ispatlayan teori $\mathsf{PA}$ idi. Kümeler teorisi tipik bir durumdur. $\mathsf{PA}$'yı, sayılar olarak sonlu ordinallerle yorumlar ve bir kalıp bütün tümevarım aksiyomlarının çevirilerini ispatlar. Dolayısıyla $\mathsf{PRA}$, kümeler teorisi tutarlıysa $\mathsf{PA}$'nın da tutarlı olduğunu ispatlar. Kümeler teorisi tutarlıysa öbür yönde bu türden hiçbir yorum yoktur. Olsaydı $\mathsf{PRA}$, $\mathrm{Con}_{\mathsf{PA}}$'nın kümeler teorisinin tutarlılığını gerektirdiğini ispatlardı. Ama kümeler teorisi $\mathrm{Con}_{\mathsf{PA}}$'yı ispatlar, dolayısıyla @thm:hilp-second teoremine aykırı olarak kendi tutarlılığını ispatlardı.

## Korunumlu genişlemeler

Tutarlılık tek bir formül, $\bot$ hakkındadır. Aynı soru başka formüller için de anlamlıdır: Büyük teori, küçük teorinin nesneleri hakkında yeni bir şey ispatlar mı?

::: definition def:hilp-conservative (Korunumlu genişleme) {lean="none: Mathlib has no derivations for first-order logic"}
$S$'nin dili $T$'nin dilinin bir parçası olsun ve $T$, $S$'nin her teoremini ispatlasın. $\Phi$, $S$'nin cümlelerinden oluşan bir küme olsun. $S$, $\Phi$'nin $T$'nin ispatladığı her cümlesini ispatlıyorsa, $T$ teorisi *$\Phi$ için $S$ üzerinde korunumludur*. $\Phi$, $S$'nin bütün cümlelerinin kümesiyse $T$'ye $S$'nin bir **korunumlu genişleme**si (conservative extension) denir.
:::

$T$, $\mathsf{PRA}$'yı bir çeviriyle içeriyorsa ve $\Phi$'deki her $A$ için $T \vdash A^{\circ}$ olması $\mathsf{PRA} \vdash A$ olmasını gerektiriyorsa $T$, $\Phi$ için $\mathsf{PRA}$ üzerinde korunumludur deriz.

::: example ex:hilp-conservative (Yeni semboller ve yeni aksiyomlar)
$\mathsf{PA}$'ya bir $q$ fonksiyon sembolü ve tek bir $\forall x \, (q(x) \cdot q(x) \le x \wedge x < S(q(x)) \cdot S(q(x)))$ aksiyomu ekleyin. Böylece $q(x)$, $\sqrt{x}$'in tam kısmıdır. $\mathsf{PA}$'nın her modelinde böyle tam olarak bir fonksiyon vardır, çünkü $\mathsf{PA}$ bu özelliği tam olarak bir $y$'nin taşıdığını ispatlar. Böylece $\mathsf{PA}$'nın her modeli, yeni teorinin bir modeli olur. Yeni teori $\mathsf{PA}$'nın bir $A$ cümlesini ispatlıyorsa $A$, $\mathsf{PA}$'nın her modelinde doğrudur ve $\mathsf{PA}$ tamlık gereğince $A$'yı ispatlar (@thm:henk-completeness). Genişleme korunumludur.

$\mathrm{Con}_{\mathsf{PA}}$ aksiyomu eklenmiş $\mathsf{PA}$, $\mathsf{PA}$'nın korunumlu bir genişlemesi değildir. $\mathsf{PA}$'nın bir cümlesi olan $\mathrm{Con}_{\mathsf{PA}}$'yı ispatlar, $\mathsf{PA}$ ise onu ispatlamaz.
:::

Artık Hilbert'in ne istediğini başka bir biçimde söyleyebiliriz. $\mathsf{PRA}$ onun umduğu gibi $\mathrm{Con}_T$'yi ispatlasaydı $T$, @exr:hilp-pi-one-reflection gereğince gerçek önermeler için $\mathsf{PRA}$ üzerinde korunumlu olurdu. Tersine, $T$, $\Pi_1$ cümleleri için $\mathsf{PRA}$ üzerinde korunumluysa $T$ tutarlıdır, çünkü $\mathsf{PRA}$, $0 = 1$'i ispatlamaz. Demek ki gerçek önermeler için korunumluluk, Hilbert'in bir tutarlılık ispatından istediğini verir. Gödel'in teoremi, $\mathrm{Con}_{\mathsf{PRA}}$'yı ispatlayan hiçbir $T$ teorisinin bu özelliği taşımadığını gösterir. Ama daha zayıf teoriler taşıyabilir ve bunların bazıları sonsuz kümeler içerir. O zaman programdan geriye kalan soru şudur:

$$ \begin{gathered} \text{Hangi ideal yöntemler hangi sonlu yöntemler üzerinde korunumludur} \\ \text{ve hangi gerçek önermeler için?} \end{gathered} $$ {#eq:hilp-remaining-question}

Bu kitapta birkaç cevap vardır. $\mathsf{PA}$ ve onun sezgici biçimi, $\theta$ sınırlı olmak üzere $\forall x \, \exists y \, \theta$ biçimindeki aynı cümleleri ispatlar (Kısım 7.4). $\Sigma_1$ formülleri için tümevarımlı aritmetik, $\mathsf{PRA}$'nın ispatlamadığı böyle hiçbir cümleyi ispatlamaz (Kısım 8.5). Aynısı, analizin büyükçe bir bölümünün geliştirilebildiği bir sonsuz kümeler teorisi için de geçerlidir (Kısım 10.8).

::: check chk:hilp-relative

1. @ex:hilp-even-numbers içindeki yorum $\exists x \, (S0 + x = SS0)$ cümlesini neye dönüştürür ve sonuç doğru mudur?
2. Modellerle yapılan ispat neden $\mathsf{PRA} \vdash \mathrm{Con}_T \rightarrow \mathrm{Con}_S$ vermez?
3. $T$, tek bir $\bot$ cümlesi için $S$ üzerinde korunumlu olsun. Bu ne söyler?
:::
