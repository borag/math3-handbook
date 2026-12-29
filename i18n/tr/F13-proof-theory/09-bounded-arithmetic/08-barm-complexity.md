---
title: Bunun P ve NP hakkında söyledikleri
source: content/F13-proof-theory/09-bounded-arithmetic/08-barm-complexity.md
source_hash: "545e942b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Tanık teoremi ispatlardan programlara gider. Demek ki bir problem için hızlı bir programın olmadığına inanıyorsak, $\mathsf{S}^1_2$'de belli bir önermenin bir ispatının olmadığını da biliriz. Bu kısım teoremi NP'deki kümelere uygular ve daha yüksek teoriler hakkında bilinenleri anlatır. Bugün hiç kimsenin cevaplayamadığı sorularla biter.

## İki cevabın da kısa tanıkları olduğunda

NP'deki bir kümenin evet cevabı için kısa tanıkları vardır. Bazı kümelerin hayır için de kısa tanıkları vardır. O zaman kümeye karar veren hızlı bir program var mıdır? Bu, genel olarak bilinmiyor. Ama nedeni $\mathsf{S}^1_2$'de ispatlanabiliyorsa vardır.

::: corollary cor:barm-delta (NP'de ve coNP'de olduğu ispatlanabilen kümeler) {lean="none: it rests on the witnessing theorem, which has no Lean proof here"}
$A(x)$ bir $\Sigma^b_1$ formülü, $B(x)$ de bir $\Pi^b_1$ formülü olsun; başka serbest değişkenleri olmasın. $\mathsf{S}^1_2$, $\forall x \, (A(x) \leftrightarrow B(x))$'i ispatlıyorsa $A$'nın tanımladığı küme P'dedir.
:::

::: proof
$D$ ve $E$ açık formüller olmak üzere, $A(x)$ formülü $\exists y \le t(x) \, D(x, y)$, $\neg B(x)$ de $\exists y \le s(x) \, E(x, y)$'dir. Bir niceleyici eksik olabilir, o zaman hiçbir şey yapmayan bir niceleyici ekleriz. $\mathsf{S}^1_2$, her $x$ için $A(x)$ ve $\neg A(x)$'ten birinin sağlandığını ve $\neg A(x)$'in $\neg B(x)$'i gerektirdiğini ispatlar. Demek ki şunu ispatlar:
$$ \forall x \, \exists w \; \Bigl( \bigl( w \le t(x) \wedge D(x, w) \bigr) \vee \bigl( w \le s(x) \wedge E(x, w) \bigr) \Bigr) . $$
$\exists w$'den sonraki parça açıktır. @thm:barm-witnessing gereğince $\mathsf{FP}$'deki bir $f$ fonksiyonu böyle bir $w$ bulur. $A(x)$'in doğru olup olmadığına karar vermek için $w = f(x)$'i hesaplayın ve ilk parçayı test edin. Doğruysa $w$, $A(x)$'in bir tanığıdır. Yanlışsa ikinci parça doğrudur, dolayısıyla $\neg B(x)$ doğru, $A(x)$ yanlıştır. Fonksiyon da test de polinom zaman alır.
:::

::: example ex:barm-factoring (Çarpanlar)
$F$, $x > 0$'ın $k$'nin altında bir asal böleni olacak biçimdeki $\langle x, k \rangle$ ikililerinin kümesi olsun. Evet için bir tanık bölendir. Hayır için bir tanık $x$'in bütün asal bölenlerinin listesidir: Bunların asal olduğu, tekrarlarıyla birlikte çarpımlarının $x$ olduğu ve hiçbirinin $k$'nin altında olmadığı kontrol edilir. Demek ki $F$ hem NP'de hem coNP'dedir. $F$ için hızlı bir program, $k$'yi basamak basamak arayarak her sayının çarpanlarını bulurdu.

Böyle bir programı hiç kimse bilmiyor. Hayır için tanığın doğru olmasının nedeni bir teoremdir: Bir asallar listesinin çarpımını bölen bir asal sayı, onlardan biridir. Örneğimiz için bu teoremin doğru olması yetmez. $\mathsf{S}^1_2$ bunu ve ayrıca her $x > 0$'ın böyle bir listenin çarpımı olduğunu ispatlayabilseydi, sonuç gereğince sayıları polinom zamanda çarpanlarına ayırabilirdik.
:::

Sonuç iki yönde de okunabilir. Zayıf bir teorideki bir ispatı hızlı bir programa çevirir. Hem NP'de hem coNP'de olan bir küme P'de değilse de bu çifte üyeliğin nedeni $\mathsf{S}^1_2$'den fazlasını gerektirir.

::: pitfall pit:barm-independence (Neyi göstermedik)
Teorem, $\mathsf{S}^1_2$'nin $\mathrm{P} = \mathrm{NP}$'yi ispatlamadığını mı, yoksa $\mathrm{P} \ne \mathrm{NP}$'yi ispatlamadığını mı söyler? İkisini de söylemez. $\mathsf{S}^1_2$'de $\mathrm{P} = \mathrm{NP}$'nin bir ispatı, NP-tam bir küme için hızlı bir programa götürürdü ve böyle bir programın olmadığını bilmiyoruz. Teorem iki bilinmeyen şeyi birbirine bağlar, hiçbirine karar vermez.
:::

## Daha yüksek teoriler

$i \ge 2$ için fonksiyonlar soru sorabilir. D14'ten hatırlayın: $\Delta^p_{i}$, $\Sigma^p_{i - 1}$'de bir kâhinle polinom zamanda karar verilen kümelerin sınıfıdır (@def:phie-delta). Sonraki iki teorem ispatsız ifade edilir. Bunlar Buss'ın teorileri hakkındadır, @sec:barm-theories gereğince bizimkiler hakkında da geçerlidir.

::: theorem thm:barm-higher (Buss) {lean="none: stated only; Mathlib has no theories of bounded arithmetic"}
$i \ge 1$ olsun.

1. $A$, $\Sigma^b_i$'de olmak üzere $\mathsf{S}^i_2 \vdash \forall x \, \exists y \, A(x, y)$ ise, $\Sigma^p_{i - 1}$'de bir kâhinle polinom zamanda hesaplanabilen bir fonksiyon $x$'ten $y$'yi bulur. Böyle her fonksiyon $\mathsf{S}^i_2$'deki bir ispattan gelir.
2. $\mathsf{S}^{i + 1}_2$ ve $\mathsf{T}^i_2$, $A$, $\Sigma^b_{i + 1}$'de olmak üzere, aynı $\forall x \, A(x)$ cümlelerini ispatlar.
:::

İlk maddenin ispatı bizim teoremimizinkiyle neredeyse aynıdır [@buss1998fragments, Kısım 3.2]. 2. madde gereğince iki teori en çok daha karmaşık cümlelerde ayrılır. Acaba hiç ayrılıyorlar mı?

::: theorem thm:barm-collapse (Eşit teoriler ve hiyerarşi) {lean="none: stated only; Mathlib has no theories of bounded arithmetic"}
$i \ge 1$ olsun.

1. (Krajíček, Pudlák ve Takeuti) $\mathsf{T}^i_2 = \mathsf{S}^{i + 1}_2$ ise $\Sigma^p_{i + 2} = \Pi^p_{i + 2}$'dir. Demek ki polinom hiyerarşisi bu düzeye çöker.
2. (Krajíček) $\mathsf{S}^i_2 = \mathsf{T}^i_2$ ise $\Delta^p_{i + 1}$'deki her kümeye, $\Sigma^p_i$'deki bir kâhine $O(\log n)$ soru sorarak polinom zamanda karar verilir. Burada $n$ girdinin uzunluğudur.
:::

Kaynaklar [@krajicek1991] ve [@krajicek1993, Sonuç 2.2]'dir. 1. maddede daha fazlası bile doğrudur: S. Buss ve D. Zambella, $\mathsf{T}^i_2$'nin o zaman çöküşü ispatladığını ve $\mathsf{T}^i_2$'nin $\mathsf{S}_2$ birleşiminin tamamına eşit olduğunu gösterdi [@buss1995a; @zambella1996]. 2. maddede $i = 1$ için sonuç, $\mathrm{P}^{\mathrm{NP}}$'nin $\mathrm{P}^{\mathrm{NP}[\log]}$'a eşit olmasıdır (@def:phie-few). Bu eşitliğin doğru olup olmadığı bilinmiyor ve hiyerarşiyi çökertip çökertmeyeceği de bilinmiyor. Demek ki @eq:barm-ladder merdivenindeki iki tür adımın koşulları farklıdır.

Aksiyomların hakkında hiçbir şey söylemediği bir küme için bir $\alpha$ sembolü eklersek ikinci sorunun bir cevabı vardır: $\mathsf{S}^i_2(\alpha)$ ve $\mathsf{T}^i_2(\alpha)$ bütün $i \ge 1$'ler için farklıdır [@krajicek1993, Sonuç 3.14]. İspat, iki küme sınıfının farklı olduğu bir kâhin bulur.

## Önermeler mantığında kısa ispatlar

$\mathsf{S}^1_2$, $B$ açık olmak üzere $\forall x \, B(x)$'i ispatlasın. Her $n$ uzunluğu için “$B(x)$, $n$ basamaklı bütün $x$'ler için sağlanır” önermesi, önermeler mantığının bir formülü olarak yazılabilir. Bu formülde her basamak için bir değişken, hesaplamanın adımları için de başka değişkenler vardır ve formül bir totolojidir. *Genişletilmiş Frege* (extended Frege) sisteminde, önermeler mantığındaki bir ispat, bir formülün kısaltması olarak yeni bir değişken de tanıtabilir. S. Cook 1975'te, önerme onun $\mathsf{PV}$ teorisinde ispatlanabilen bir eşitlikse böyle totolojilerin, uzunluğu en çok $n$'nin bir polinomu olan ispatları bulunduğunu ispatladı [@cook1975]. Genişletilmiş çözümleme (extended resolution) kullandı ve iki sistem birbirinden en çok bir polinom kadar farklıdır. Buss'ın bir teoremi gereğince $\mathsf{S}^1_2$, $\mathsf{PV}$'den daha çok $\forall x \, B(x)$ cümlesi ispatlamaz [@buss1998fragments, Kısım 3.3.1], dolayısıyla onun teoremlerinin de kısa ispatları vardır. $\mathsf{S}^1_2$'nin doğru bir $\forall x \, B(x)$'i *ispatlamadığını* göstermek için, onun totolojilerinin uzun ispatlar gerektirdiğini göstermek yeterdi. Uzun, $n$'nin her polinomundan daha uzun demektir. Hiçbir totoloji için böyle bir alt sınır bilinmiyor (Aralık 2026). Planlanan D24 cildi, önermeler mantığındaki ispatların uzunluklarıyla ilgilidir.

## Açık sorular

Aralık 2026'daki durum budur. Bu soruların hiçbirine hakem denetiminden geçmiş bir cevap bilmiyoruz.

- $\mathrm{P} = \mathrm{NP}$ midir? Polinom hiyerarşisi çöker mi?
- $\mathsf{S}^i_2 = \mathsf{T}^i_2$ olan bir $i \ge 1$ var mıdır? $\mathsf{T}^i_2 = \mathsf{S}^{i + 1}_2$ olan bir $i \ge 1$ var mıdır?
- Buss'ın yalnızca az sayıda sembolü olan dilinde $\mathsf{S}_2$ birleşimini sonlu sayıda aksiyom verebilir mi? Bu, ancak ve ancak bu $\mathsf{S}_2$ hiyerarşinin çöktüğünü ispatlıyorsa doğrudur [@buss1995a]. (Bizim dilimizde cevap, basit bir nedenle hayırdır: Sonsuz sayıda sembol vardır ve her biri bir aksiyom gerektirir.)
- $\mathsf{I}\Delta_0$, sonsuz sayıda asal sayı olduğunu ispatlar mı? J. Paris, A. Wilkie ve A. Woods bunu, bütün $x$'ler için $x^{\log x}$'in var olduğu ek aksiyomuyla ispatladı. Bu aksiyom $\#$ sembolü kadar güçlüdür [@pariswilkiewoods1988].

::: check chk:barm-complexity

1. Yalnızca $\forall x \, (A(x) \leftrightarrow B(x))$'in doğru olduğunu bilirsek @cor:barm-delta sonucunun ispatındaki hangi adım yürümez?
2. Polinom hiyerarşisinin çökmediğini varsayalım. O zaman @eq:barm-ladder içindeki kapsamalardan hangileri kesin kapsamadır?
3. $\mathrm{P} = \mathrm{NP}$ ise bundan $\mathsf{S}^1_2 = \mathsf{T}^1_2$ çıkar mı?
:::
