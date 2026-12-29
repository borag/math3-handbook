---
title: Kalan kesmeler
source: content/F13-proof-theory/08-fragments/04-frag-free-cut.md
source_hash: "1a79272d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kesmesiz bir türetim kendisi hakkında doğruyu söyler: yalnızca sonunun parçalarını içerir (@cor:focl-subformula). Bunu $\mathsf{I}\Sigma_n$'nin teoremleri için kullanmak istiyoruz. Ama Bölüm 2'nin teoremi saf mantıkla ilgilidir. $\mathsf{I}\Sigma_n$'deki bir ispat aksiyomlar kullanır ve onu yalnızca $\neg B_1, \dots, \neg B_r, A$'nın, $B_i$ aksiyomlarının yoldan çekilip solda durduğu bir türetimi olarak yazabiliriz. Değillenmiş tümevarım aksiyomları uzun formüller olabilir ve parçaları bütün türetime yayılır. Bu kısımda tümevarımı bir kural yapıyoruz. O zaman kesmelerin çoğu kaldırılabilir ve hangilerinin kaldığını tam olarak söyleyebiliriz.

## Bir kural olarak tümevarım

Bundan sonra $\mathsf{I}\Sigma_n$'de, @sec:frag-isigma-one kısmının sonunda anlaştığımız gibi, $\mathsf{PRA}$'nın sembolleri vardır.

::: definition def:frag-induction-rule ($\mathsf{I}\Sigma_n$'nin hesabı) {lean="none: Mathlib has no sequent calculus for arithmetic"}
$n \ge 1$ olsun. $\mathsf{I}\Sigma_n$'nin hesabında @def:focl-calculus tanımının altı kuralı ve iki kural daha vardır.

- *Aritmetik aksiyomları.* $\Gamma, \neg \, S(t) = 0$ ve $\Gamma, \neg \, S(t) = S(u), t = u$ sekuentleri ve $\mathsf{PRA}$'nın bir tanımlayıcı eşitliğinin her $s = t$ örneği için $\Gamma, s = t$.
- *Tümevarım kuralı.* $\Sigma_n$'deki $A$ ve her $t$ terimi için, $y$ değişkeni sonuçta serbest değilse, $\Gamma, \neg A(y), A(S(y))$'den $\Gamma, \neg A(0), A(t)$'yi çıkarın.

$y$ değişkeni kuralın özdeğişkenidir, $\neg A(0)$ ve $A(t)$ esas formülleridir, $\Gamma$ da yan formülleridir.
:::

Sözle söylersek kural şunu der: başka hiçbir şeyin söz etmediği bir $y$ sayısı için $A(y)$, $A(S(y))$'yi veriyorsa $A(0)$, $A(t)$'yi verir.

::: proposition prop:frag-induction-rule (Kural ve şema) {lean="none: Mathlib has no sequent calculus for arithmetic"}
Ancak ve ancak $\mathsf{I}\Sigma_n$, $\Gamma$'nın formüllerinin tikel evetlemesini ispatlıyorsa hesap bir $\Gamma$ sekuentini türetir.
:::

::: proof
*Hesaptan teoriye.* Aritmetik aksiyomları açıktır. Kural için $\mathsf{I}\Sigma_n$'de öncülünden akıl yürütün. Sonucun serbest değişkenleri için değerler sabitleyin ve $\Gamma$'nın bütün formüllerinin yanlış olduğunu varsayın. $y$ değişkeni $\Gamma$'da geçmez. Demek ki öncül her $y$ için $A(y) \rightarrow A(S(y))$'yi verir. $A(0)$ sağlanıyorsa tümevarım aksiyomu gereğince $A(t)$ sağlanır.

*Teoriden hesaba.* $A$ için tümevarım aksiyomunu türetiriz. $B$, adımın bir yerde bozulduğunu söyleyen $\exists x \, ( A(x) \wedge \neg A(S(x)) )$ formülü olsun. @lem:focl-identity gereğince $\neg A(y), A(y)$'nin ve $\neg A(S(y)), A(S(y))$'nin türetimleri vardır. $\wedge$ ve $\exists$ kuralları $B, \neg A(y), A(S(y))$'yi verir. $B$ yan formülüyle ve $t$ olarak yeni bir $z$ değişkeniyle tümevarım kuralı $B, \neg A(0), A(z)$'yi verir. $\forall$ ve $\vee$ kuralları bundan aksiyomu yapar. Şimdi $\mathsf{I}\Sigma_n$, $\Gamma$'nın tikel evetlemesini ispatlasın. @cor:focl-complete gereğince bazı $B_i$ aksiyomları için $\neg B_1, \dots, \neg B_r, \Gamma$'nın bir türetimi vardır ve $B_i$'ler üzerindeki kesmeler onları kaldırır.
:::

$B$ yan formülü gerekliydi. Yan formüller olmasaydı kural, $A(y) \rightarrow A(S(y))$ adımının hiçbir varsayım olmadan ispatlanmasını isterdi. Böyle kurallar aksiyomlardan daha zayıf olabilir.

## Hangi kesmeler serbesttir?

Neden bütün kesmeler kaldırılamaz? Tümevarım kuralı sonucunda her zaman $\neg A(0)$ formülünü bırakır. Son sekuent onu içermiyorsa onu yalnızca $A(0)$'ın bir ispatıyla bir kesme götürür. @lem:focl-reduction ispatı bu kesmede yardımcı olmaz. O ispat, formülü yapan kurala rastlayana kadar yukarı çıkar ve burada bu, değişken bir $t$ ile bir tümevarımdır. Kaç adım açacağımızı bilmeyiz.

Demek ki tümevarım formülleri üzerindeki kesmeler kalır. İyi haber, öbürlerinin hepsinin gitmesidir. Bunu ifade etmek için, kesmelere izin verilen bir formül sınıfı belirleriz.

::: definition def:frag-free-cut (Serbest kesme) {lean="none: Mathlib has no sequent calculus for arithmetic"}
$\Phi$, değilleme normal biçimindeki formüllerin, bütün literalleri içeren bir kümesi olsun. Değilleme altında, Gentzen anlamında alt formül alma altında ve değişkenlerin yerine terim koyma altında kapalı olsun. Kesme formülü $\Phi$'de olmayan bir kesmeye $\Phi$ için **serbest kesme** (free cut) denir; bu kesme $\Phi$ için *serbesttir*. Bir $C$ formülünün *$\Phi$ üzerindeki rankı*, $C$ $\Phi$'deyse $\operatorname{rk}_\Phi(C) = 0$'dır. Değilse, $C$'nin parçalarının $\Phi$ üzerindeki en büyük rankının bir fazlasıdır.
:::

$\mathsf{I}\Sigma_n$'nin hesabı için $\Phi_n$, bütün $\Sigma_n$ ve $\Pi_n$ formüllerinin kümesi olsun. Koşullar sağlanır: $\exists y_1 \, \exists y_2 \, A$'nın bir parçası, aynı sınıftan bir $\exists y_2 \, A[t/y_1]$ formülüdür ve niceleyicisiz formüller $\Sigma_n$'dedir. Örneğin $L$, $P$ niceleyicisiz olmak üzere $\forall x \, \exists y \, P(x, y)$ olsun. $L$ $\Phi_1$'de değildir ve $\Phi_1$ üzerindeki rankı 1'dir. Olağan $\operatorname{rk}(L)$ rankı $P$'nin içindekileri de sayar.

::: theorem thm:frag-free-cut (Serbest kesmeler kaldırılabilir) {lean="none: Mathlib has no sequent calculus for arithmetic"}

1. $\Phi$, @def:frag-free-cut tanımındaki gibi olsun ve bütün aritmetik aksiyomlarının ve bütün tümevarım kurallarının esas formüllerini içersin. $\Gamma$'nın, yüksekliği en çok $d$ olan ve her kesme formülünün $\Phi$ üzerindeki rankı en çok $\rho$ olan bir türetimi bulunduğunu varsayalım. O zaman $\Gamma$'nın, yüksekliği en çok $2_\rho(d)$ olan ve serbest kesmesi olmayan bir türetimi vardır. $\Phi_n$ için olduğu gibi, $\Phi$'de olmak ilkel özyinelemeliyse yeni türetim birincisinin ilkel özyinelemeli bir fonksiyonudur ve $\mathsf{PRA}$ onun iddia edildiği gibi olduğunu ispatlar.
2. $n \ge 1$ olsun. $\mathsf{I}\Sigma_n$, $B$ $\Sigma_n$'de olmak üzere $\forall \vec{x} \, B(\vec{x})$ cümlesini ispatlıyorsa cümlenin, her formülü $\Sigma_n$'de ya da $\Pi_n$'de olan ya da bu $\Pi_{n + 1}$ cümlesinin bir parçası olan bir türetimi vardır. Bütün kesme formülleri $\Sigma_n$'de ya da $\Pi_n$'dedir.
3. Bu durumda serbest değişkenli $B(\vec{x})$ sekuentinin, bütün formülleri $\Sigma_n$'de ya da $\Pi_n$'de olan bir türetimi vardır.
:::

Plan, @thm:focl-cut-elimination ispatını yeniden baştan sona izlemektir. Onun lemmaları bir $C$ formülünü yukarı doğru, onu yapan kurallara kadar izler. Biz onları yalnızca $\Phi$'nin dışındaki bir $C$ için kullanırız. Böyle bir formül hiçbir zaman bir aritmetik aksiyomunun ya da bir tümevarım kuralının esas formülü değildir. Demek ki iki yeni adım türü $C$'yi yan formülleri arasında taşır.

::: proof

1. *Yerine koyma ve zayıflatma.* Bir türetimde serbest bir değişkenin yerine bir terim koyabilir ve bütün sekuentlere formüller ekleyebiliriz; yükseklik ve kesmelerin rankları aynı kalır. Önce bütün özdeğişkenlere yeni adlar verin. O zaman her adım, iki yeni kural için de, aynı türden bir adım olarak kalır.

   *Terslenme.* $\Gamma, C$'nin bir türetimi olsun ve $C$, $\Phi$'de olmayan bir $A \wedge B$ ya da $\forall x \, A$ olsun. O zaman $\Gamma, A$ ve $\Gamma, B$'nin ya da her $t$ için $\Gamma, A[t/x]$'in aynı sınırlarla türetimleri vardır. İspat @lem:focl-inversion lemmasınınkidir: bütün türetimde $C$'nin yerine yenisini koyun. Bir aritmetik aksiyomunda ya da bir tümevarım kuralında $C$ bir yan formüldür ve orada yerine yenisini koyabiliriz. $t$ bir özdeğişken içeriyorsa önce bu özdeğişkeni yeniden adlandırın.

   *İndirgeme.* $\operatorname{rk}_\Phi(C) = \rho \ge 1$ olsun. $\Gamma, C$'nin ve $\Gamma, \neg C$'nin, yükseklikleri $a$ ve $b$ olan ve bütün kesme formüllerinin $\Phi$ üzerindeki rankı $\rho$'dan küçük olan türetimleri olsun. O zaman $\Gamma$'nın, yüksekliği en çok $a + b$ olan aynı türden bir türetimi vardır. @lem:focl-reduction ispatındaki gibi, $C$ bir tümel evetleme olan ya da $\forall$ ile başlayan formül olsun ve $b$ üzerinde tümevarım kullanın. $\Gamma, \neg C$'nin türetiminin son adımı için iki yeni durum vardır.

   - Bir aritmetik aksiyomu. Esas formülleri $\Phi$'dedir, dolayısıyla $\Gamma$'dadır ve $\Gamma$ bir aksiyomdur.
   - Esas formülleri $\neg A(0)$ ve $A(t)$ olan bir tümevarım kuralı. Bunlar $\Phi$'dedir, dolayısıyla $\Gamma$'dadır. Öncül $\Gamma, \neg C, \neg A(y), A(S(y))$'nin içindedir. $\Gamma, C$'nin türetimine $\neg A(y)$ ve $A(S(y))$'yi ekleyin. Tümevarım hipotezi, yüksekliği en çok $a + b - 1$ olan $\Gamma, \neg A(y), A(S(y))$'yi verir. Aynı tümevarım kuralı $\Gamma$'yı çıkarır. Onun $y$ değişkeni $\Gamma$'da serbest değildir.

   $\neg C$, $\vee$ ya da $\exists$ için bir kuralın esas formülüyse yeni kesmenin formülü $C$'nin bir parçasıdır. Bu parçanın $\Phi$ üzerindeki rankı $\rho$'dan küçüktür.

   *Bütün serbest kesmeler.* Şimdi @thm:focl-cut-elimination ispatı, $\Phi$ üzerindeki rankla, sözcüğü sözcüğüne işler. Bütün kesme formüllerinin rankı 0 olunca biter ve bunlar $\Phi$'deki formüllerdir. Bütün adımlar, @rem:focl-primitive-recursive içindeki gibi, sonlu ağaçlar üzerinde işlemlerdir.

2. @prop:frag-induction-rule gereğince cümlenin bir türetimi vardır. Aritmetik aksiyomlarının ve tümevarım kurallarının bütün esas formülleri $\Phi_n$'dedir. Madde 1 gereğince serbest kesmesi olmayan bir türetim vardır. Sondan yukarı çıkın. Mantık sembollerinin kurallarında, bir öncüldeki yeni bir formül esas formülün bir parçasıdır. Bir kesmede ya da bir tümevarım kuralında $\Phi_n$'dedir. $\Phi_n$'deki formüllerin parçaları da $\Phi_n$'dedir.

3. $\mathsf{I}\Sigma_n$ cümleyi ispatlıyorsa $B(\vec{x})$'i de ispatlar. Madde 2'nin ispatını, kendisi $\Phi_n$'de olan $B(\vec{x})$ sekuenti için kullanın.
:::

::: example ex:frag-free-cut (Bir kesme gider, biri kalır)
$L$ yine $\forall x \, \exists y \, P(x, y)$ olsun ve $2^5$'in var olduğunu $L$'den türetelim. $L$'yi tümevarım kuralıyla türetiriz: $\neg \exists y \, P(0, y), \exists y \, P(x, y)$'den ve $\exists y \, P(0, y)$ ile bir kesmeden $\exists y \, P(x, y)$'yi elde ederiz ve $\forall$ kuralı $L$'yi verir. Sonra $\neg L, \exists y \, P(\bar{5}, y)$ ile bir kesme ispatı bitirir.

$L$ üzerindeki kesme serbesttir. İndirgeme $\neg L$ tarafında yukarı çıkar ve ispatın $L$'yi kullandığı 5 sayısını bulur. Demek ki $L$'nin türetiminde $x$ yerine $\bar{5}$ koyar. $\exists y \, P(0, y)$ üzerindeki kesme serbest değildir ve kalır. @fig:frag-free-cut iki türetimi de gösterir.
:::

::: figure fig:frag-free-cut {fig=f13-frag-free-cut width=1.0}
@ex:frag-free-cut içindeki türetimin, serbest kesme kaldırılmadan önceki ve sonraki hâli. $L$ formülü üzerindeki kesme gider ve 5 sayısı tümevarımın içine taşınır. Tümevarımın başlangıcı üzerindeki kesme iki türetimde de vardır.
:::

## Teoremin bedeli

Bir formülün $\Phi$ üzerindeki $\rho$ rankının bütün ispatlar için iyi olan bir sınırı yoktur. Demek ki $2_\rho(d)$ sınırı, yüksekliği ispata bağlı olan bir kuledir. Her sabit $\rho$ için $\rho$ tane üstele ihtiyacımız vardır, ama bütün ispatlar için birlikte $\rho \mapsto 2_\rho(d)$ fonksiyonuna ihtiyacımız vardır. Bu fonksiyon ilkel özyinelemelidir, dolayısıyla $\mathsf{PRA}$ ve $\mathsf{I}\Sigma_1$ teoremi bütün türetimler için birden ispatlayabilir. @sec:frag-consistency bunu kullanır. $2^x$'in bile tam olmadığı $\mathsf{I}\Sigma_0$ gibi bir teori ispatı izleyemez.

::: pitfall pit:frag-free-cut (Hangi anlamda serbest?)
Bir kesmenin serbest olup olmadığını formülünün sınıfına göre söyleriz. Birçok kitap bunun yerine kesme formülünün geldiği yere bakar ve formül ne bir aksiyomdan ne bir tümevarımdan geliyorsa kesmeye serbest der. O zaman $\Sigma_n$ formülleri üzerindeki bazı kesmeler de kaldırılabilir. Buna ihtiyacımız yoktur. Bizim tanımımızın üstünlüğü, bir kesmenin kalıp kalamayacağının bir tek formülden görülebilmesidir.
:::

::: check chk:frag-free-cut

1. Bu kesme formüllerinden hangileri $\Phi_1$ için serbesttir: $\exists y \, P(x, y)$, $\neg \exists y \, P(x, y)$, $\exists y \, P(0, y) \wedge \exists y \, P(\bar{1}, y)$?
2. Teoremin ispatı, $\Phi$'nin alt formül alma altında kapalı olduğunu nerede kullanır?
3. Kapalı $t = \bar{2}$ terimiyle tümevarım kuralının yerine kesmeler konabilir. Hangileri?
:::
