---
title: Önce mantık, sonra niceleyiciler
source: content/F13-proof-theory/02-cuts-and-herbrand/06-focl-midsequent.md
source_hash: "121cee75"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@sec:focl-skolem kısmındaki içici türetiminin özel bir biçimi vardı. En üstte niceleyicisiz tek bir sekuent, altında ise yalnızca niceleyici adımları vardı. Gentzen, prenex formüllerin her türetiminin bu biçime getirilebileceğini buldu. Sonuca keskinleştirilmiş Hauptsatz adını verdi.

::: theorem thm:focl-midsequent (Orta sekuent teoremi) {lean="none: the calculus is not in Mathlib"}
$\Gamma$, prenex formüllerden oluşan türetilebilir sonlu bir küme olsun. O zaman $\Gamma$'nın, şunları sağlayan niceleyicisiz bir $\Delta$ sekuenti içeren kesmesiz bir türetimi vardır:

1. $\Delta$'nın üstünde yalnızca aksiyomlar ve $\wedge$ ile $\vee$ adımları vardır;
2. $\Delta$'nın altında yalnızca $\forall$ ve $\exists$ adımları vardır.
:::

$\Delta$ sekuenti *orta sekuent*tir. Niceleyici adımlarının tek öncülü vardır, dolayısıyla türetim $\Delta$'nın altında bir zincirdir. **Orta sekuent teoremi** (midsequent theorem) eşitlikle ve serbest değişkenlerle de geçerlidir. İspat için herhangi bir kesmesiz türetimle başlar, onun niceleyici adımlarını alır ve bunları birbiri ardına yaparız. Tek tehlike özdeğişken koşuludur, bu yüzden sıra doğru olmalıdır.

::: proof
@thm:focl-cut-elimination gereğince $\Gamma$'nın kesmesiz bir türetimi vardır. Önce onu *düzenli* yaparız: Her $\forall$ adımının kendi özdeğişkeni vardır ve bu değişken yalnızca adımın üstündeki sekuentlerde serbesttir. Bunun için $\forall$ adımlarını birer birer alın. @lem:focl-inversion lemmasının 2. maddesi gereğince, öncülün türetiminde özdeğişkenin yerini başka hiçbir yerde geçmeyen bir değişken alabilir. Ağacın biçimi değişmez.

$S_1, \dots, S_N$ bütün niceleyici adımları olsun ve bir adım, altında duran her adımdan önce gelecek biçimde sıralansın. $E_i$, $S_i$'nin yardımcı formülü, $F_i$ de esas formülü olsun. $\Delta_0$, $\Gamma$'nın formülleri ve $E_i$'ler arasındaki niceleyicisiz formüllerin kümesi olsun. @lem:focl-instances gereğince $\Delta_0$ geçerlidir ve @lem:focl-quantifier-free gereğince yalnızca $\wedge$ ve $\vee$ adımları olan bir türetimi vardır.

Şimdi $i = 1, \dots, N$ için $\Delta_i$'yi tanımlarız. $E_i$, $\Delta_{i-1}$'de değilse $\Delta_i = \Delta_{i-1}$ olsun. Oradaysa $\Delta_i$'yi $\Delta_{i-1}$'den $S_i$'nin kuralıyla çıkarın: $E_i$'nin yerine $F_i$'yi koyun, ama $E_i$, $\Gamma$'daysa ya da bir $j > i$ için $E_j$'ye eşitse onu koruyun. İddiamız şudur:

> $\Delta_i$'nin her formülü $\Gamma$'dadır ya da bir $j > i$ için $E_j$'ye eşittir.

$\Delta_0$ için bu, tanımdan açıktır. $i - 1$'den $i$'ye giden adımda, iddia kalmasına izin vermedikçe $E_i$ formülü gider. Yeni formül $F_i$'dir. Verilen türetimde $F_i$, $S_i$'nin sonucundadır. Onu köke kadar izleyin. Ya sonda hâlâ oradadır ve o zaman $\Gamma$'dadır ya da $S_i$'nin altındaki bir adımın yardımcı formülüdür. O adım bir $\wedge$ ya da $\vee$ adımı değildir, çünkü öyle olsaydı esas formülü, içinde bir niceleyici bulunan, $A \wedge B$ ya da $A \vee B$ biçiminde bir prenex formül olurdu. Demek ki $j > i$ olan bir $S_j$ adımıdır ve $F_i = E_j$'dir.

Sonra, $S_i$ özdeğişkeni $y$ olan bir $\forall$ adımıyken koşulu kontrol ederiz. $y$'nin $\Delta_i$'de serbest olmadığını göstermeliyiz. $\Gamma$'da serbest değildir. $j > i$ olan bir $E_j$'de $y$ serbest olsaydı, türetim düzenli olduğundan $S_j$'nin öncülü $S_i$'nin üstünde bir sekuent olurdu. O zaman $S_j$ de $S_i$'nin üstünde olurdu ve bu $j > i$ ile çelişir. Dolayısıyla iddia gereğince $\Delta_i$'nin hiçbir formülünde $y$ serbest değildir.

$i = N$ için iddia gereğince $\Delta_N$'nin bütün formülleri $\Gamma$'dadır. Verilen türetim $\Gamma$'daki bir $F$ formülünü hiç kullanmadıysa $F$ eksik olabilir. O zaman onun matrisini, her niceleyici için yeni bir değişkenle, $\Delta_0$'a ve bütün $\Delta_i$ sekuentlerine ekleriz. Sonunda niceleyicileri içeriden dışarıya doğru önüne koyarız. Değişkenler yenidir, dolayısıyla her $\forall$ adımı doğrudur.
:::

::: example ex:focl-midsequent (Adımlar sıralarını değiştirir)
@ex:focl-one-cut örneğinin sonunda, $H = \exists x \, (\neg P(x) \vee \neg Q(x))$ ve $G = P(c) \wedge P(d)$ olmak üzere $H, G$'nin kesmesiz bir türetimini elde etmiştik. Son adımı $\wedge$ adımıdır ve üstünde iki $\exists$ adımı durur. Bu adımların yardımcı formülleri $\neg P(c) \vee \neg Q(c)$ ve $\neg P(d) \vee \neg Q(d)$'dir. Dolayısıyla orta sekuent şudur:
$$ \neg P(c) \vee \neg Q(c), \quad \neg P(d) \vee \neg Q(d), \quad P(c) \wedge P(d). $$
Onun altında, önce $c$ sonra $d$ ile, iki $\exists$ adımı $H, G$'yi verir. @fig:focl-midsequent iki türetimi de gösterir. Eskisi erken dallanır ve her dalın bir örneğe ihtiyacı vardır. Yenisinde bütün örnekler tek bir sekuenttedir.
:::

::: figure fig:focl-midsequent {fig=f13-focl-midsequent width=1.0}
@ex:focl-midsequent içindeki türetimin değiş tokuştan önceki ve sonraki hâli. Solda $\wedge$ adımı sonuncudur. Sağda bu adım, işaretli olan orta sekuentin üstünde durur ve iki $\exists$ adımı sonunculardır. $H_c$ ve $H_d$, $H$'nin matrisinin iki örneğidir.
:::

$\Gamma$'nın formüllerinde $\exists$'ten başka niceleyici yoksa orta sekuent bir Herbrand tikel evetlemesidir. $\forall$ niceleyicileri de varsa, Herbrand fonksiyonlarının değerlerinin yerini değişkenlerin tuttuğu bir Herbrand tikel evetlemesidir. Demek ki @thm:focl-midsequent, Herbrand teoreminin ikinci bir biçimidir ve yeni fonksiyon sembollerine ihtiyaç duymaz.

Teorem, prenex olmayan formüller için yanlıştır. $\forall x \, P(x) \vee \exists x \, \neg P(x)$'i alın. Her kesmesiz türetimde son adımı bir $\vee$ adımı olmak zorundadır ve niceleyici adımları onun üstünde durmak zorundadır. Böyle formüller için önce bir prenex biçim alınır.

::: check chk:focl-midsequent
1. @sec:focl-skolem kısmındaki içici cümlesi türetiminin orta sekuenti nedir?
2. İspatta, bir adımın listede altındaki her adımdan önce gelmesine neden ihtiyaç duyarız?
3. Bir orta sekuent $\Gamma$'nın bir formülünü içerebilir mi?
:::
