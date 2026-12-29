---
title: İdeal araçlarla kısa ispatlar
source: content/F13-proof-theory/01-hilberts-program/07-hilp-speedup.md
source_hash: "2dfa1f8b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İdeal bir yöntemin, bir gerçek önerme hakkında yeni hiçbir şey ispatlamadığını varsayalım. O zaman yararsız mıdır? Hilbert ideal öğeleri başka bir nedenle de övüyordu: İspatları kısaltırlar. Bu kısımda bunu kesinleştiririz. Bir cümlenin $\mathsf{PA}$'da bir ispatı olabilir ve en kısa ispatı, her hesaplanabilir sınırın izin verdiğinden daha uzun olabilir. Tek bir aksiyom daha ise kısa bir ispat verir.

## En kısa ispat ne kadar uzundur?

Bir ispatı koduyla ölçeriz. Sembol sayısı gibi başka bir ölçü sayıları değiştirirdi, teoremi değiştirmezdi, çünkü karşılaştırma için her hesaplanabilir fonksiyona izin veririz.

$\mathsf{PA}^{+}$, $\mathsf{PA}$'nın diline çevrilmiş $\mathrm{Con}_{\mathsf{PA}}$ ek aksiyomuyla $\mathsf{PA}$ teorisi olsun. @thm:hilp-second gereğince $\mathsf{PA}$'dan daha çok cümle ispatlar. İkisinin de ispatladığı cümlelere bakarız. İkinci bir teorinin, birincinin bazı teoremleri için çok daha kısa ispatlarının olmasına **ispatların kısalması** (speed-up of proofs) denir.

Fikir, “benim kısa bir ispatım yok” diyen bir cümledir. $\mathsf{PA}$'da bunun kısa bir ispatı olsaydı cümle yanlış olurdu ve $\mathsf{PA}$ bunu sonlu bir kontrolle görebilirdi. Dolayısıyla $\mathsf{PA}$ tutarsız olurdu. Demek ki cümle doğrudur. Bu akıl yürütmenin kendisi kısadır ve $\mathsf{PA}$'nın tutarlı olduğunu kullanır. O, $\mathsf{PA}^{+}$'da bir ispattır. $\mathsf{PA}$'da da bir ispat vardır, ama hiçbirinin bu cümleyle bitmediğini görmek için bütün kısa ispatları gözden geçirmek gerekir.

::: theorem thm:hilp-speedup (Bir tutarlılık önermesiyle kısalma) {lean="none: Mathlib has no arithmetization of proofs"}
$f \colon \mathbb{N} \to \mathbb{N}$ hesaplanabilir bir fonksiyon olsun. Şunları sağlayan bir $A$ cümlesi ve bir $p$ sayısı vardır:

1. $p$, $A$'nın $\mathsf{PA}^{+}$'da bir ispatının kodudur;
2. $\mathsf{PA}$, $A$'yı ispatlar;
3. $A$'nın $\mathsf{PA}$'da, kodu en çok $f(p)$ olan hiçbir ispatı yoktur.
:::

::: proof
Cümle $p$'yi bilmek zorundadır ve $p$ bu cümlenin bir ispatıdır. Bu döngüden kaçınırız. Her $n$ programı için bir $L(\bar{n})$ cümlesi kurar ve programı en sonda seçeriz.

*Formül.* $\varphi_x$, $x$ programının hesapladığı fonksiyon olsun. @thm:murec-normal-form gereğince “$s$, $x$ programının $x$ girdisinde duran bir hesabını kodlar” ilkel özyinelemeli bir bağıntıdır ve çıktı ilkel özyinelemeli bir $U(s)$ fonksiyonudur. $H(x, s)$, $s$'nin bu özelliği taşıyan en küçük sayı olduğunu söylesin. $H$'yi @sec:hilp-pra kısmındaki gibi niceleyicisiz yazarız. Böylece her $x$ için $H(x, s)$'yi en çok bir $s$ sağlar ve $\mathsf{PRA}$ bunu ispatlar. @lem:hilp-diagonal lemmasını, @thm:hilp-second ispatındaki gibi, $\operatorname{tr}$ fonksiyonuyla kullanırız. @def:hilp-contains-pra gereğince $\mathsf{PRA}$, $\operatorname{tr}$'nin $\ulcorner L(\dot{x}) \urcorner$'i $\ulcorner L^{\circ}(\dot{x}) \urcorner$'e götürdüğünü ispatlar. Dolayısıyla $\mathsf{PRA}$'nın şunu sağlayan bir $L(x)$ formülü vardır:
$$ \mathsf{PRA} \vdash L(x) \leftrightarrow \forall s \, \forall q \, \bigl( H(x, s) \wedge q \le U(s) \rightarrow \neg \mathrm{Prf}_{\mathsf{PA}}(q, \ulcorner L^{\circ}(\dot{x}) \urcorner) \bigr) . $$ {#eq:hilp-speedup-formula}
$L(\bar{n})$ cümlesi şöyle der: “$n$ programı $n$ girdisinde $b$ çıktısıyla duruyorsa, benim $\mathsf{PA}$'da, kodu en çok $b$ olan hiçbir ispatım yoktur.”

*Bütün $x$ değerleri için $\mathsf{PA}^{+}$'da bir ispat.* Şunu gösteririz:
$$ \mathsf{PRA} \vdash \mathrm{Con}_{\mathsf{PA}} \rightarrow L(x) . $$ {#eq:hilp-speedup-con}
$\mathsf{PRA}$ içinde çalışın ve $L(x)$'in yanlış olduğunu varsayın. O zaman $H(x, s)$, $q \le U(s)$ ve $\mathrm{Prf}_{\mathsf{PA}}(q, \ulcorner L^{\circ}(\dot{x}) \urcorner)$ olan $s$ ve $q$ vardır. Bu üç olgunun $C(x, s, q)$ tümel evetlemesinde niceleyici yoktur. @eq:hilp-sigma-complete gereğince $\mathsf{PA}$, $C^{\circ}(\dot{x}, \dot{s}, \dot{q})$'yu ispatlar. @eq:hilp-speedup-formula gereğince $C(x, s, q) \rightarrow \neg L(x)$, $\mathsf{PRA}$'nın bir teoremidir, dolayısıyla @lem:hilp-operations gereğince $\mathsf{PA}$, $\neg L^{\circ}(\dot{x})$'i ispatlar. Ama $q$, $L^{\circ}(\dot{x})$'in $\mathsf{PA}$'da bir ispatıdır. Demek ki $\mathsf{PA}$, $\bot$'yi ispatlar ve $\mathrm{Con}_{\mathsf{PA}}$ yanlıştır.

@eq:hilp-speedup-con ifadesinin çevirisi $\mathsf{PA}$'nın bir teoremidir. Dolayısıyla $\mathsf{PA}^{+}$, $\forall x \, L^{\circ}(x)$'i ispatlar. Böyle bir ispat alın ve $n$'nin sayı terimiyle bir ${\forall}\mathrm{E}$ adımı ekleyin. $h(n)$ sonucun kodu olsun. $h$ fonksiyonu ilkel özyinelemelidir ve $h(n)$, $L^{\circ}(\bar{n})$'nin $\mathsf{PA}^{+}$'da bir ispatıdır.

*Programın seçimi.* $n \mapsto f(h(n))$ fonksiyonu hesaplanabilirdir. $e$ onun için bir program, $A$, $L^{\circ}(\bar{e})$ ve $p = h(e)$ olsun. O zaman $p$, $A$'nın $\mathsf{PA}^{+}$'da bir ispatıdır ve $e$ programı $e$ girdisinde şu çıktıyla durur:
$$ \varphi_e(e) = f(h(e)) = f(p) . $$

*Kısa ispat yoktur.* $q \le f(p)$'nin, $A$'nın $\mathsf{PA}$'da bir ispatının kodu olduğunu varsayalım. $s$, $H(e, s)$'yi sağlayan sayı olsun, yani $U(s) = f(p)$. O zaman $C(\bar{e}, \bar{s}, \bar{q})$ doğrudur ve $\mathsf{PRA}$ onu @lem:hilp-computes gereğince ispatlar. Dolayısıyla $\mathsf{PRA}$, $\neg L(\bar{e})$'yi, $\mathsf{PA}$ da $\neg A$'yı ispatlar. O zaman $\mathsf{PA}$ tutarlı değildir. Ama $\mathsf{PA}$ tutarlıdır, dolayısıyla böyle bir $q$ yoktur.

*Uzun bir ispat.* Bir önceki adım gereğince $\neg \mathrm{Prf}_{\mathsf{PA}}(\bar{q}, \overline{\ulcorner A \urcorner})$, sonlu sayıdaki $q \le f(p)$ değerlerinin her biri için doğrudur. $\mathsf{PRA}$ bu cümleleri, ayrıca $H(\bar{e}, \bar{s})$ ve $U(\bar{s}) = \overline{f(p)}$'yi ispatlar. Başka hiçbir $s$'nin $H(\bar{e}, s)$'yi sağlamadığını da ispatlar. @eq:hilp-speedup-formula gereğince $\mathsf{PRA}$, $L(\bar{e})$'yi, dolayısıyla $\mathsf{PA}$, $A$'yı ispatlar.
:::

$f$ fonksiyonu, hesaplanabilir olduğu sürece istediğiniz kadar hızlı büyüyebilir. $\mathsf{PA}$'nın, $f$ için programın her zaman durduğunu ispatlaması gerekmez. İspat yalnızca programın tek bir girdide durduğunu kullanır ve bu sonlu bir hesaptır.

::: example ex:hilp-speedup-tower ($f(p) = 2^p$ için cümle)
$f(p) = 2^p$ için $A$ cümlesi, $\mathsf{PA}$'da kodu en çok $2^p$ olan bir ispatının olmadığını söyler. Burada $p$ bir harf değil sabit bir sayıdır: $A$'nın $\mathsf{PA}^{+}$'daki bir ispatının kodu. $\mathrm{Con}_{\mathsf{PA}}$'ya güvenen birinin, kodu $p$ olan tek bir ispata ihtiyacı vardır. Yalnızca $\mathsf{PA}$'ya güvenen birinin ise kodu $2^p$'nin üstünde olan bir ispata ihtiyacı vardır.

Daha hızlı fonksiyonlar vardır. Kuleler $2_0 = 1$ ve $2_{k + 1} = 2^{2_k}$ ile tanımlanır. Dolayısıyla $2_1 = 2$ ve $2_2 = 4$, sonra $2_3 = 16$ ve $2_4 = 65\,536$. $f(p) = 2_p$ fonksiyonu hesaplanabilirdir. Demek ki bir cümle ve onun $\mathsf{PA}^{+}$'daki ispatının $p$ kodu için, $\mathsf{PA}$'daki her ispatın kodu $p$ tane ikiden oluşan bir kulenin üstündedir (@fig:hilp-speedup). Hiçbir bilgisayar onu saklayamaz. Yine de teorem gereğince vardır.
:::

::: figure fig:hilp-speedup {fig=f13-hilp-speedup width=1.0}
İki ispatın kodları bir kuleler ölçeğinde. Doğru üzerindeki işaretler, eşit aralıklarla $2_0, 2_1, 2_2, \dots$ kuleleridir, bu yüzden sağa doğru bir adım $x$'i $2^x$'e götürür. $\mathrm{Con}_{\mathsf{PA}}$ eklenmiş $\mathsf{PA}$'daki ispatın $p$ kodu soldadır. $f(p) = 2_p$ için, $\mathsf{PA}$'daki hiçbir ispatın kodu $2_p$ işaretine kadar olan bölgede değildir ve en kısa ispatın kodu bu işaretin sağında bir yerdedir.
:::

Teorem yalnızca $\mathsf{PA}$ hakkında değildir. İspat, $\mathsf{PRA}$'yı içeren ve aksiyomlarının ilkel özyinelemeli bir listesi olan her tutarlı $T$ teorisi için geçerlidir. Ehrenfeucht ve Mycielski genel bir neden verir [@ehrenfeuchtmycielski1971]: $\neg B$ aksiyomu eklenmiş $T$ karar verilemezse $B$ aksiyomu, $T$'nin bazı teoremlerinin ispatlarını, verilen herhangi bir hesaplanabilir fonksiyonun ölçüsünden daha çok kısaltır. Dolayısıyla bir gerçek önerme ilkece sonlu yöntemlerle, uygulamada ise ideal yöntemlerle ispatlanabilir olabilir.

Bölüm 2'de başka türden bir kısalma vardır. Orada teori aynı kalır ve tek bir kural, kesme, ispatları bir kule kadar kısaltır.

::: check chk:hilp-speedup

1. $n$ programı $n$ girdisinde durmuyorsa $L(\bar{n})$ doğru mudur?
2. İspat @thm:hilp-provable-completeness teoremini nerede, yalnızca @lem:hilp-computes lemmasını nerede kullanır?
3. Teorem, $\mathsf{PA}$'nın $A$'yı ispatladığı olgusuyla neden çelişmez?
:::
