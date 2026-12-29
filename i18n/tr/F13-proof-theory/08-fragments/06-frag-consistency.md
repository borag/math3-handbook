---
title: Her düzey altındakini görür
source: content/F13-proof-theory/08-fragments/06-frag-consistency.md
source_hash: "0aeca5b2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İkinci eksiklik teoremi gereğince $\mathsf{I}\Sigma_1$, $\mathsf{I}\Sigma_1$'in tutarlı olduğunu ispatlamaz. $\mathsf{I}\Sigma_2$ bunu ispatlar mı? Doğal bir deneme şudur: “Bütün aksiyomlar doğrudur, kurallar doğruluğu korur ve $0 = 1$ yanlıştır.” Sorun “doğru” sözcüğündedir. Hiçbir formül bütün cümleler için doğruluğu tanımlamaz (@thm:inc-tarski). Ama en çok $n$ niceleyici bloğu olan formüller için bir doğruluk formülü vardır. Serbest kesmeler kaldırıldıktan sonra da $0 = 1$'in bir ispatında yalnızca böyle formüller geçer.

## Bir sınıf için doğruluk

Bu kısımda $\mathcal{L}_A$ dilini, @def:frag-classes tanımındaki gibi, $\Sigma_n$ ve $\Pi_n$ içinde sınırlı formüllerle kullanırız. @def:frag-induction-rule tanımının hesabı $\mathcal{L}_A$ için de işler. Aritmetik aksiyomları artık $\mathsf{Q}$'nun aksiyomlarıdır. @def:pa-robinson tanımında bunların ikisinde sınırsız bir niceleyici vardır ve onları sınırlı formüllerle yazarız:

- Q3, $\Gamma, \; t = 0, \; \exists y < t \; t = S(y)$ olur;
- Q8, $\Gamma, \; \neg s < t, \; \exists z < t \; s + S(z) = t$ ve $\Gamma, \; s + S(u) \ne t, \; s < t$ olur.

$\mathsf{I}\Sigma_0$'da bu aynı şeydir, çünkü eski aksiyomların $y$ ve $z$ sayıları $t$'den küçüktür. Demek ki aksiyomların bütün esas formülleri sınırlıdır. $\Phi_n$, $\mathcal{L}_A$'nın değilleme normal biçimindeki bütün $\Sigma_n$ ve $\Pi_n$ formüllerinin kümesi olsun. @def:frag-free-cut tanımının istediği gibi kapalıdır. @thm:frag-free-cut ispatı yalnızca, aksiyomların ve tümevarım kurallarının esas formüllerinin $\Phi$'de olmasını kullandı. Demek ki teorem burada da geçerlidir.

Bir $s$ *ataması*, ihtiyacımız olan her değişkene bir sayı veren sonlu bir listenin kodudur. Öbür bütün değişkenler 0 sayılır. $s[x := v]$, $x$'in yeni değeri $v$ olan $s$ olsun ve $\operatorname{val}(t, s)$, $t$ teriminin değeri olsun. Terimler yalnızca $0, S, +, \cdot$ ile kurulur, dolayısıyla $\operatorname{val}$ ilkel özyinelemelidir. Sınırlı bir $\theta$ formülü için $\operatorname{Sat}_0(\theta, s)$, $\theta$'nın $s$ altında doğru olduğunu söylesin. Bu da ilkel özyinelemelidir: $\theta$'nın parçalarından geçin ve sınırlı bir niceleyicide sınırın altındaki bütün değerleri deneyin.

$\exists \vec{y} \, \forall \vec{z} \, \theta$'nın doğru olduğunu nasıl söyleriz? Formülün bin değişkeni olabilir, ama iki bloğu vardır. Demek ki doğruluk formülüne iki niceleyici gerekir. Birincisi $\vec{y}$ için bir değer listesi ister, ikincisi $\vec{z}$ için değer listelerinin hepsinden geçer:
$$ \mathrm{Tr}_{\Sigma_2}(a, s) \; = \; \exists p \, \forall q \; \; \operatorname{Sat}_0 \bigl( \text{sınırlı parça, şunun: } a, \; s[\vec{y} := p][\vec{z} := q] \bigr) . $$ {#eq:frag-truth-two}
Genel olarak $\mathrm{Tr}_{\Sigma_n}(a, s)$'de böyle $n$ niceleyici bulunsun. $a$'nın sınırlı parçasını bulmak için, sınırlı bir formül kalana kadar soldan niceleyicileri kaldırın. $a$'da bir blok eksikse onun niceleyicisi hiçbir şeyi değiştirmez. $\Pi_n$'deki $a$ için $\mathrm{Tr}_{\Pi_n}(a, s)$, $\neg \mathrm{Tr}_{\Sigma_n}(\neg a, s)$ olsun. F5'te sayı kümeleri için aynı formüller vardır (@prop:ahier-truth). Bize daha fazlası gerekir: zayıf bir teori, bunların doğruluk gibi davrandığını ispatlamalıdır.

::: lemma lem:frag-truth (Doğruluk formülleri) {lean="none: Mathlib has no truth definitions for arithmetic"}
$n \ge 1$ olsun. $\mathsf{I}\Sigma_1$'de $\mathrm{Tr}_{\Sigma_n}$ formülü $\Sigma_n$, $\mathrm{Tr}_{\Pi_n}$ de $\Pi_n$'dir. İki sınıfta da olan bir formül için denktirler. $a$'ya uyanı $\mathrm{Tr}(a, s)$ diye yazın. $\mathsf{I}\Sigma_1$, $\Phi_n$'deki formüllerin bütün kodları ve bütün $s$ atamaları için şunları ispatlar:

1. $\mathrm{Tr}$ literaller için doğrudur ve $\mathrm{Tr}(\neg A, s) \leftrightarrow \neg \mathrm{Tr}(A, s)$;
2. sınırlı $A$ ve $B$ için $\mathrm{Tr}(A \wedge B, s) \leftrightarrow \mathrm{Tr}(A, s) \wedge \mathrm{Tr}(B, s)$ ve $\vee$ için aynısı;
3. $\mathrm{Tr}(\exists x \, A, s) \leftrightarrow \exists v \, \mathrm{Tr}(A, s[x := v])$ ve $\forall$ için aynısı;
4. $\mathrm{Tr}(A[t/x], s) \leftrightarrow \mathrm{Tr}(A, s[x := \operatorname{val}(t, s)])$ ve $\mathrm{Tr}(A, s)$ yalnızca $A$'nın serbest değişkenlerinin değerlerine bağlıdır.

$\Phi_n$'deki her bir $A(x_1, \dots, x_k)$ formülü için ayrıca şunu ispatlar:

5. $s_i$, $x_i$'nin $s$'deki değeri olmak üzere, $\mathrm{Tr}(\ulcorner A \urcorner, s) \leftrightarrow A(s_1, \dots, s_k)$.
:::

::: proof
*Sınıf.* $\operatorname{Sat}_0$ ilkel özyinelemelidir, dolayısıyla @thm:frag-pra-in-isigma gereğince $\mathsf{I}\Sigma_1$'de $\Delta_1$'dir. $n$ niceleyicinin sonuncusu $\exists$ ise onu bir $\Sigma_1$ formülü olarak, değilse bir $\Pi_1$ formülü olarak yazın. Yeni niceleyiciler son bloğa katılır. Bir formülün $n$'den az bloğu varsa $\mathrm{Tr}_{\Sigma_n}$ ve $\mathrm{Tr}_{\Pi_n}$'nin bazı niceleyicileri hiçbir şey yapmaz ve geriye kalan aynıdır.

*Sınırlı formüller.* $\operatorname{Sat}_0$ için 1. ve 2. maddeler onun özyinelemesinin eşitlikleridir. $A$'nın $x < t \wedge B$ ya da $\neg x < t \vee B$ biçiminde olduğu ve yalnızca $t$'nin değerinin altındaki $v$ değerlerinin önemli olduğu 3. madde de öyledir. Madde 4 için $x$ ve $t$ sabit olsun. İddianın bütün $s$'ler için sağlandığı ifadesi için $A$ üzerinde tümevarım kullanın. Bu $\Pi_1$'dir. $A$'da $y$ için bir niceleyicide hipotezi $s[y := v]$'ye uygulayın. Bağlı değişkenlerle ilgili anlaşmamız gereğince $y$'nin $t$'de bulunmadığını varsayabiliriz, dolayısıyla $\operatorname{val}(t, s)$ değişmez. Serbest değişkenlerle ilgili iddianın ispatı aynıdır.

*Bloklar.* $\neg$ için 1. madde tanım gereğince geçerlidir. Madde 3'te $\exists x$, birinci bloğun birinci niceleyicisi olsun. Bu blok için bir değer listesi, bir $v$ değeriyle birlikte geri kalanlar için bir listedir. Demek ki $\exists p$, $\exists v \, \exists p'$ olarak ayrılabilir ve iddia budur. Madde 4 sınırlı durumdan çıkar, çünkü $p, q, \dots$ listeleri $x$'ten ve $t$'nin değişkenlerinden başka değişkenlere değer verir.

*Madde 5.* Bu, teorinin dışında $A$ üzerinde bir tümevarımdır. Her adım, sabit bir formülün kodu için 1-3 maddelerinden biridir.
:::

Madde 1-4, kodlar üzerinde niceleyicileri olan tek tek cümlelerdir. Madde 5 bir şemadır, her $A$ için bir teorem verir. Bu fark aşağıda önemli olacaktır.

## Bir tutarlılık ispatı

::: theorem thm:frag-consistency (Bir sonraki düzey tutarlılığı ispatlar) {lean="none: Mathlib has no fragments of arithmetic"}
$n \ge 1$ olsun.

1. $\mathsf{I}\Sigma_{n + 1}$, $\mathsf{I}\Sigma_n$'nin tutarlılığını, yani aksiyomların ilkel özyinelemeli bir listesinden yapılan $\mathrm{Con}_{\mathsf{I}\Sigma_n}$ cümlesini ispatlar.
2. $\mathsf{I}\Sigma_n$ bu cümleyi ispatlamaz. Demek ki $\mathsf{I}\Sigma_{n + 1}$, daha $\Pi_1$ cümleleri için, $\mathsf{I}\Sigma_n$'den güçlüdür.
3. $\mathsf{PA}$, her $n$ için $\mathrm{Con}_{\mathsf{I}\Sigma_n}$'yi ispatlar. “Bütün $n$'ler için $\mathsf{I}\Sigma_n$ tutarlıdır” tek cümlesini ise ispatlamaz.
:::

@fig:frag-consistency ispatın planını gösterir.

::: figure fig:frag-consistency {fig=f13-frag-consistency width=1.0}
Bir düzey, altındakini nasıl görür. Solda, alttaki teoride $0 = 1$'in bir ispatı serbest kesmelerini yitirir. Sağda, üstteki teori sonucu bir doğruluk formülüyle yukarıdan aşağıya okur ve bunun için gereken tümevarım onda vardır.
:::

Madde 1'in ispatının üç adımı vardır ve hepsi $\mathsf{I}\Sigma_{n + 1}$'in içinde yapılır:

1. $0 = 1$'in bir ispatını, bütün formülleri $\Phi_n$'de olan bir türetime çevirmek;
2. böyle her türetimin sonunun doğru olduğunu tümevarımla göstermek;
3. $0 = 1$'in doğru olmadığını görmek.

::: proof

1. $\mathsf{I}\Sigma_{n + 1}$'de akıl yürütürüz. $p$'nin $\mathsf{I}\Sigma_n$'de $0 = 1$'in bir ispatı olduğunu varsayalım.

   *Adım 1.* @prop:focl-equivalent ve @prop:frag-induction-rule ispatları $p$'yi, $\mathsf{I}\Sigma_n$'nin hesabında $0 = 1$ sekuentinin bir türetimine çevirir. @thm:frag-free-cut gereğince serbest kesmesi olmayan bir türetim vardır. Bu dönüşümler ilkel özyinelemelidir ve $\mathsf{PRA}$ yapmaları gerekeni yaptıklarını ispatlar. @thm:frag-pra-in-isigma gereğince teorimiz $\mathsf{PRA}$'yı içerir. Yeni türetimde, serbest kesmeler teoreminin 2. maddesindeki gibi, bütün formüller $\Phi_n$'dedir.

   *Adım 2.* Bütün formülleri $\Phi_n$'de olan bir $d$ türetimi için $V(d)$ şu ifade olsun:
$$ \text{her } s \text{ ataması için bir } A \text{ formülü vardır; bu formül } d \text{'nin son sekuentindedir ve şu sağlanır: } \mathrm{Tr}(A, s) . $$ {#eq:frag-valid-end}
   Sınıfı nedir? $\mathrm{Tr}$ bir $\Sigma_n$ ve bir $\Pi_n$ formülünden yapılmıştır, dolayısıyla hem bir $\Sigma_{n + 1}$ hem bir $\Pi_{n + 1}$ formülü olarak yazılabilir. Son sekuent sonlu bir listedir, dolayısıyla “onda bir formül vardır” sınırlı bir niceleyicidir. @lem:frag-bounded ve @thm:frag-collection gereğince bu, $\Pi_{n + 1}$'in dışına çıkarmaz. Önündeki “her $s$ için” ile $V(d)$, $\mathsf{I}\Sigma_{n + 1}$'de $\Pi_{n + 1}$'dir. @thm:frag-induction-least gereğince onun değillemesi için en küçük sayı ilkesi elimizdedir. Demek ki $V(d)$ bir $d$ için sağlanmıyorsa bu türden en küçük $d$ kodunu alın. Öncüllerinin türetimlerinin kodları daha küçüktür ve $V$ onlar için sağlanır. Son kurala bakarız. $s$, son sekuentin hiçbir formülünün altında doğru olmadığı bir atama olsun.

   - *Mantıksal aksiyomlar.* Böyle bir sekuentin bütün literallerinin $s$ altında yanlış olduğunu varsayalım. O zaman, $\sim$'yi kuran adımlar üzerinde tümevarımla, @lem:focl-axioms anlamında $t \sim u$ olan bütün terimlerin değerleri eşittir. Demek ki o lemma gereğince sekuentte $\top$ ya da eşit değerler arasında bir eşitlik ya da eşit değerlerle bir literal ve değillemesi vardır. @lem:frag-truth lemmasının 1. maddesi gereğince bunlardan biri doğrudur; bu bir çelişkidir. *Aritmetik aksiyomları* lemma ve $\mathsf{Q}$'nun yasaları gereğince doğrudur.
   - *$\wedge$ ve $\vee$ kuralları.* Esas formül sınırlıdır, çünkü $\Phi_n$'de en dıştaki sembolü böyle olan bir formülün önünde niceleyici yoktur. Madde 2'yi kullanın.
   - *$\forall$ kuralı.* Öncülde $A(y)$ vardır ve $y$ sonuçta serbest değildir. Her $v$ sayısı için yan formüller, madde 4 gereğince, $s[y := v]$ altında da yanlıştır. Demek ki $A(y)$ onun altında doğrudur. Madde 3 gereğince $\forall x \, A(x)$ esas formülü $s$ altında doğrudur; bu bir çelişkidir.
   - *$\exists$ kuralı.* $A(t)$ formülü $s$ altında doğrudur. Madde 4 ve 3 gereğince $\exists x \, A(x)$ de öyledir.
   - *Kesme.* $C$ ve $\neg C$'nin ikisi de $s$ altında doğru olurdu; bu, madde 1 ile çelişir.
   - *Tümevarım kuralı.* Öncül $\Gamma, \neg A(y), A(S(y))$'dir ve $\Gamma$, her $v$ için $s[y := v]$ altında yanlıştır. Demek ki madde 4 gereğince, her $v$ için $\mathrm{Tr}(A(y), s[y := v])$, $\mathrm{Tr}(A(y), s[y := S(v)])$'yi gerektirir. $\neg A(0)$ formülü $s$ altında yanlıştır, dolayısıyla $\mathrm{Tr}(A(y), s[y := 0])$ sağlanır. Şimdi $A$ $\Sigma_n$'dedir ve $\mathrm{Tr}_{\Sigma_n}(A(y), s[y := v])$, $v$ değişkenli bir $\Sigma_n$ formülüdür. $\Sigma_n$ tümevarımıyla bütün $v$'ler için, özel olarak $t$'nin değeri için sağlanır. Madde 4 gereğince $A(t)$ $s$ altında doğrudur; bu bir çelişkidir.

   *Adım 3.* Demek ki $V(d)$ bütün $d$'ler için sağlanır. Ama $0 = 1$ her atama altında yanlıştır. Dolayısıyla $p$ ispatı yoktur.

2. $\mathsf{I}\Sigma_n$ tutarlıdır, çünkü aksiyomları sayılar için doğrudur. $\mathsf{PRA}$'yı içerir ve aksiyomlarının ilkel özyinelemeli bir listesi vardır. Demek ki @thm:hilp-second uygulanabilir. $\mathrm{Con}_{\mathsf{I}\Sigma_n}$ bir $\Pi_1$ cümlesidir.

3. Birinci iddia madde 1'den çıkar, çünkü $\mathsf{PA}$, $\mathsf{I}\Sigma_{n + 1}$'i içerir. İkinci iddia için $p$, $\mathsf{PA}$'da $0 = 1$'in bir ispatı olsun. $p$'den, $p$'deki bütün tümevarım aksiyomları $\mathsf{I}\Sigma_n$'de ispatlanabilecek biçimde bir $n$ ve $\mathsf{I}\Sigma_n$'de $0 = 1$'in bir ispatı hesaplanabilir. $\mathsf{PRA}$ bunu ispatlar. Demek ki cümle $\mathrm{Con}_{\mathsf{PA}}$'yı gerektirir ve @thm:hilp-second gereğince $\mathsf{PA}$ onu ispatlamaz.
:::

$\Sigma_n$ tümevarımından fazlasına nerede ihtiyacımız vardır? Tümevarım kuralı durumunda değil: o, alttaki teorinin, doğruluk formülüyle çevrilmiş bir tümevarımıdır. Ona türetimin içinden geçen yol için ihtiyacımız vardır. $V(d)$ ifadesinde $\mathrm{Tr}$'nin önünde bütün atamalar üzerinde bir niceleyici vardır ve bunun bedeli bir düzey daha yukarı çıkmaktır.

Aynı ispat, doğruluk formülü olarak $\operatorname{Sat}_0$ ile, $n = 0$ için de işler. O zaman $V(d)$ $\Pi_1$'dir. Demek ki $\mathsf{I}\Sigma_1$, $\mathsf{I}\Sigma_0$'ın tutarlılığını ispatlar.

## Sonlu sayıda aksiyom

$\mathsf{I}\Sigma_n$'de her $\Sigma_n$ formülü için bir tümevarım aksiyomu vardır. Bir doğruluk formülüyle bunların hepsi bir tek cümlede söylenebilir.

::: proposition prop:frag-finite (Sonlu aksiyom sistemleri) {lean="none: Mathlib has no fragments of arithmetic"}
Her $n \ge 1$ için, $\mathsf{I}\Sigma_n$ ile aynı formülleri ispatlayan sonlu bir cümle kümesi vardır.
:::

::: proof
$I$ şu cümle olsun:
$$ \begin{aligned} \forall a \, \forall x \, \forall s \; \Bigl( & \mathrm{Tr}_{\Sigma_n}(a, s[x := 0]) \wedge \forall v \bigl( \mathrm{Tr}_{\Sigma_n}(a, s[x := v]) \rightarrow \mathrm{Tr}_{\Sigma_n}(a, s[x := S(v)]) \bigr) \\ & \rightarrow \forall v \, \mathrm{Tr}_{\Sigma_n}(a, s[x := v]) \Bigr) . \end{aligned} $$ {#eq:frag-one-axiom}
$\mathsf{I}\Sigma_1$'deki bir denklik dışında bu, $a$, $x$ ve $s$ parametreleriyle $\mathsf{I}\Sigma_n$'nin bir aksiyomudur. $\Sigma_n$'deki bir $A(x, \vec{z})$ formülü için aksiyomu geri elde etmek için hangi olgulara ihtiyacımız vardır? $A$ için @lem:frag-truth lemmasının 5. maddesine ihtiyacımız vardır. Bu, her $A$ için farklı bir teoremdir, ama ispatlarının ortak bir dağarcığı vardır. Şunları kullanırlar:

- lemmanın 1-3 maddeleri; bunlar sonlu sayıda cümledir;
- bütün $\vec{z}$'ler için bu değerleri veren bir atama bulunduğu olgusu ve $s[x := v]$ ile $\operatorname{val}$'ın yasaları; bunlar da sonlu sayıda cümledir;
- “$\ulcorner A \wedge B \urcorner$, $\ulcorner A \urcorner$ ile $\ulcorner B \urcorner$'nin tümel evetlemesidir” gibi, sabit formüllerin kodları hakkında doğru olgular. Bunlar doğru $\Sigma_1$ cümleleridir ve $\mathsf{Q}$ onları ispatlar (@thm:ginc-sigma-one-complete).

$\mathsf{I}\Sigma_1$ ilk iki türden cümleleri ispatlar ve bu ispatlar $\mathsf{I}\Sigma_1$'in yalnızca sonlu sayıda aksiyomunu kullanır. $F$, bu aksiyomların $\mathsf{Q}$'nunkilerle birlikte kümesi olsun. O zaman $F$, her $A$ için madde 5'i ispatlar. Demek ki $F$ ve $I$ birlikte, $\Sigma_n$'deki her $A$ için tümevarım aksiyomunu ispatlar. Bunların hepsi $\mathsf{I}\Sigma_n$'nin teoremleridir.
:::

::: corollary cor:frag-not-finite (Peano aritmetiğinin sonlu bir aksiyom sistemi yoktur) {lean="none: Mathlib has no fragments of arithmetic"}
Hiçbir sonlu cümle kümesi $\mathsf{PA}$ ile aynı formülleri ispatlamaz. Özel olarak $\mathsf{PA}$ hiçbir $\mathsf{I}\Sigma_n$ ile aynı değildir.
:::

::: proof
Sonlu $F$ kümesinin teoremlerinin $\mathsf{PA}$'nınkiler olduğunu varsayalım. $F$'nin cümlelerinin $\mathsf{PA}$'daki ispatları sonlu sayıda aksiyom kullanır. Demek ki $\mathsf{I}\Sigma_n$ $F$'nin tamamını ispatlayacak biçimde bir $n \ge 1$ vardır ve o zaman $\mathsf{I}\Sigma_n$, $\mathsf{PA}$'nın bütün teoremlerini ispatlar. Teoremin 3. maddesi gereğince kendi tutarlılığını ispatlar. Bu, madde 2 gereğince olanaksızdır.
:::

Demek ki $\mathsf{PA}$'daki sonsuz aksiyom listesi, onu yazma biçimimizin bir rastlantısı değildir. Sonlu bir listede her zaman bir şey eksiktir ve neyin eksik olduğunu bile söyleyebiliriz: onu içeren parçanın tutarlılığı.

::: check chk:frag-consistency

1. $\mathsf{I}\Sigma_n$'nin bir tümevarım aksiyomunun doğru olduğunu söylemek için neden yalnızca sınırlı formüller için doğruluk yetmez de $\mathrm{Tr}_{\Sigma_n}$ gerekir?
2. İspatın 2. adımında hangi durum $\Sigma_n$ tümevarımını, akıl yürütmenin hangi parçası daha fazlasını kullanır?
3. Serbest kesmeler önce kaldırılmazsa ispat nerede bozulur?
4. Bir arkadaşınız şöyle diyor: “$\mathsf{PA}$, her $\mathsf{I}\Sigma_n$'nin tutarlı olduğunu ispatlar. $\mathsf{PA}$'daki her ispat bir $\mathsf{I}\Sigma_n$'deki bir ispattır. Demek ki $\mathsf{PA}$, $\mathsf{PA}$'nın tutarlı olduğunu ispatlar.” Hata nerededir?
:::
