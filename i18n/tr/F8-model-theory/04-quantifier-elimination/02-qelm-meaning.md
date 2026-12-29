---
title: Eleme ne verir
source: content/F8-model-theory/04-quantifier-elimination/02-qelm-meaning.md
source_hash: "193c062a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir elemede her niceleyici kaybolur ve geriye kalan, parametreleri içeren en küçük yapıda kontrol edilebilir. Bu kısım üç sonuç çıkarır: gömmeler elemanter olur, teoriler tam olur ve cümleler karar verilebilir olur. Sonra, dili değiştirirsek her teoride niceleyici eleme olduğunu gösterir.

## Hatırlatma

Bir $T$ teorisinde, her $\varphi(x_1, \dots, x_n)$ formülü $T$ modülünde niceleyicisi olmayan bir $\theta(x_1, \dots, x_n)$ formülüne denkse niceleyici eleme vardır (@def:dfn-quantifier-elimination). “$T$ modülünde denk”, $T \models \forall x \, (\varphi \leftrightarrow \theta)$ demektir. Niceleyicisi olmayan bir formüle *niceleyicisiz* diyoruz. Atomik formüller ve onların değillemeleri *literaller*dir. $\psi$'nin literallerin bir tümel evetlemesi olduğu $\exists x \, \psi$ formüllerinden bir niceleyiciyi elemek yeter (@lem:dfn-qe-one). Gerisi tümevarımdır.

::: example ex:qelm-between (İki çözüm arasında)
Uç noktasız yoğun bir sıralamada hangi $x$'ler, $a < y < b$ koşulunun iki çözümünün kesin olarak arasındadır? Formül şudur:
$$ \exists y \, \exists z \, (a < y \wedge y < b \wedge a < z \wedge z < b \wedge y < x \wedge x < z) . $$
Önce $z$'yi eleriz. $z$, $a$ ve $x$'in üstünde ve $b$'nin altında olmalıdır. Yoğun bir sıralamada böyle bir $z$, ancak ve ancak $a < b$ ve $x < b$ ise vardır. Formül $a < b \wedge x < b \wedge \exists y \, (a < y \wedge y < b \wedge y < x)$ olur. İkinci adım benzerdir: bir $y$, ancak ve ancak $a < b$ ve $a < x$ ise vardır. Sonuç $a < b \wedge x < b \wedge a < x$'tir, daha kısası $a < x \wedge x < b$'dir. Demek ki iki çözüm arasındaki noktalar çözümlerin kendisidir.

$(\mathbb{Z}, <)$ içinde bu yanlıştır. $a = 0$ ve $b = 3$ için çözümler $1$ ve $2$'dir ve kesin olarak bunların arasında hiçbir tam sayı yoktur. Eleme, sıralamanın yoğun olduğunu iki kez kullandı.
:::

## Gömmeler ve tam teoriler

::: proposition prop:qelm-elementary (Alt modeller elemanterdir)
$T$'de niceleyici eleme olsun ve $\mathfrak{M}$ ile $\mathfrak{N}$, $T$'nin modelleri olsun.

1. $\mathfrak{A}$, hem $\mathfrak{M}$'nin hem $\mathfrak{N}$'nin bir alt yapısıysa, her $\varphi(x)$ formülü ve $A$ içindeki her $a$ sıralısı için $\mathfrak{M} \models \varphi(a)$, ancak ve ancak $\mathfrak{N} \models \varphi(a)$ ise geçerlidir.
2. $\mathfrak{M} \subseteq \mathfrak{N}$ ise $\mathfrak{M} \preccurlyeq \mathfrak{N}$ olur.
:::

::: proof
1. $\theta(x)$ niceleyicisiz ve $T$ modülünde $\varphi(x)$'e denk olsun. Niceleyicisiz bir formülün $a$ için doğruluk değeri bir yapıda ve onun alt yapılarında aynıdır (@prop:fol-substructure-qf). Dolayısıyla $\mathfrak{M} \models \varphi(a)$, ancak ve ancak $\mathfrak{A} \models \theta(a)$ ise geçerlidir ve aynısı $\mathfrak{N}$ için de doğrudur.
2. 1\. maddede $\mathfrak{A} = \mathfrak{M}$ alın.
:::

Demek ki $(\mathbb{Q}, <) \preccurlyeq (\mathbb{R}, <)$ olur ve bir kümenin her sonsuz alt kümesi bir elemanter alt yapıdır. $(\mathbb{Z}, <)$ içindeki çift tam sayılar elemanter bir alt yapı değildir (@ex:mstr-even-integers). Dolayısıyla $(\mathbb{Z}, <)$ teorisinde niceleyici eleme yoktur.

::: proposition prop:qelm-complete (Küçük bir yapıyla tamlık)
$T$'de niceleyici eleme olsun ve $T$'nin bir modeli olsun.

1. $T$'nin her modeline gömülebilen bir $\mathfrak{A}$ $\mathcal{L}$-yapısı varsa $T$ tamdır.
2. $\mathcal{L}$'nin sabit sembolü yoksa $T$ tamdır.
:::

::: proof
$\sigma$ bir cümle ve $\theta$, $T$ modülünde $\sigma$'ya denk olan niceleyicisiz bir cümle olsun.

1. Bir gömme, $\mathfrak{A}$'dan bir alt yapıya bir izomorfizmadır. Dolayısıyla $T$'nin her $\mathfrak{M}$ modeli için $\mathfrak{M} \models \sigma$, ancak ve ancak $\mathfrak{A} \models \theta$ ise geçerlidir. Sağ yan $\mathfrak{M}$'ye bağlı değildir. Demek ki $\sigma$, $T$'nin bütün modellerinde doğrudur ya da hepsinde yanlıştır.
2. Sabitler olmadan değişkensiz terim yoktur, dolayısıyla tek atomik cümle $\bot$'tur. Demek ki $\theta$, $\bot$'a ya da $\neg \bot$'a denktir ve $\sigma$, $T$'nin bütün modellerinde yanlıştır ya da hepsinde doğrudur.
:::

1\. maddede $\mathfrak{A}$ yapısının $T$'nin bir modeli olması gerekmez. Sonsuz vektör uzayları için $0$ uzayını alabiliriz. Koşuldan vazgeçilemez. Bölüm 5, bütün cebirsel kapalı cisimler için niceleyicileri birlikte eler ve o teori $1 + 1 = 0$ cümlesine karar vermez. Hiçbir halka hem $\mathbb{C}$'ye hem de karakteristiği $2$ olan bir cisme gömülmez.

## Karar verme

Niceleyicisiz bir cümlenin değişkeni yoktur. Adları olan sonlu sayıda elemandan söz eder ve doğruluğunu sık sık hesaplayabiliriz.

::: remark rem:qelm-decision (Elemeden karar vermeye)
$T$, önermenin 1. maddesindeki gibi olsun. Bir programın her formül için ona denk niceleyicisiz bir formül bulduğunu ve başka bir programın her niceleyicisiz cümlenin $\mathfrak{A}$ içinde doğru olup olmadığına karar verdiğini varsayalım. O zaman iki program birlikte, her $\sigma$ cümlesi için $T \models \sigma$ olup olmadığına karar verir.

Yalnızca elemenin mümkün olduğunu biliyorsak, ama bir program $T$'nin aksiyomlarını listeliyorsa, yine de niceleyicisiz formülü bulan bir program vardır. Bu program $T$'den bütün ispatları listeler ve niceleyicisiz bir $\theta$ ile $\forall x \, (\varphi \leftrightarrow \theta)$'nın bir ispatını bekler. Durduğunu biliriz, ama süre için bir sınırımız yoktur.
:::

İkinci yolun $T$ hakkında hiçbir fikre ihtiyacı yoktur ve uygulamada işe yaramaz. Kısım 4.6 ve 4.9 birinci yolu izler.

## Daha büyük bir dil

$\mathbb{R}$ için gördüğümüz gibi eleme dile bağlıdır. Onu, her formüle bir ad vererek zorlayabiliriz.

Bir $T$ $\mathcal{L}$-teorisi için $\mathcal{L}^+$, her $\varphi(x_1, \dots, x_n)$ $\mathcal{L}$-formülü ve onun serbest değişkenlerini içeren, $n \geq 1$ değişkenli her liste için $n$ yerli yeni bir $P_\varphi$ yüklemi eklenmiş $\mathcal{L}$ dili olsun. $T^+$, $\forall x \, (P_\varphi(x) \leftrightarrow \varphi(x))$ cümleleriyle birlikte $T$ olsun.

::: proposition prop:qelm-every-theory (Adlarla eleme)
1. $T$'nin her modelinin $T^+$'nın bir modeline tam olarak bir zenginleştirmesi vardır ve $T^+$'nın her modelinin indirgemesi $T$'nin bir modelidir.
2. $n \geq 1$ olan her $\psi(x_1, \dots, x_n)$ $\mathcal{L}^+$-formülü, $T^+$ modülünde bir $P_\varphi(x_1, \dots, x_n)$ formülüne denktir.
3. $\mathcal{L}$'nin bir sabit sembolü varsa $T^+$'da niceleyici eleme vardır. Yoksa $T^+$'da, ancak ve ancak $T$ tamsa ya da modeli yoksa niceleyici eleme vardır.
:::

::: proof
1. Aksiyomlar $P_\varphi$'nin kümesinin ne olduğunu söyler ve bu seçimle doğrudurlar.
2. Bir $P_\chi(t_1, \dots, t_k)$ atomik formülü, $\chi$'nin bağlı değişkenleri değiştirildikten sonra, $\chi(t_1, \dots, t_k)$'ye denktir. $\psi$'nin yeni yüklemler içeren bütün atomik parçalarının yerine bu yolla karşılıklarını koyun. Sonuç bir $\varphi(x_1, \dots, x_n)$ $\mathcal{L}$-formülüdür ve $P_\varphi(x_1, \dots, x_n)$'e denktir.
3. $n \geq 1$ için 2. maddeyi kullanın. Şimdi $\sigma$ bir $\mathcal{L}^+$-cümlesi olsun. $\sigma$ içinde geçmeyen bir $x$ değişkeniyle 2. madde gereğince $\sigma$, $x$'in her değeri için $P_\varphi(x)$'e denktir. Bir $c$ sabit sembolü varsa $\sigma$, niceleyicisiz $P_\varphi(c)$ cümlesine denktir. Sabit sembolü olmadığını varsayalım. $T$ tamsa $\sigma$ içindeki yeni yüklemlerin yerine 2. maddedeki gibi karşılıklarını koyun. Sonuç bir $\mathcal{L}$-cümlesidir, dolayısıyla $T$'nin bütün modellerinde doğrudur ya da hiçbirinde doğru değildir ve $\sigma$, $\neg \bot$'a ya da $\bot$'a denktir. $T$'nin modeli yoksa bütün cümleler $T^+$ modülünde denktir. $T$'nin bir modeli varsa ve $T^+$'da niceleyici eleme varsa, @prop:qelm-complete önermesinin 2. maddesi gereğince $T^+$ tamdır, $T$ de öyledir.
:::

Önerme kolaydır ve $T$ hakkında hiçbir bilgi vermez: yeni atomik formüller eski formüller kadar karmaşıktır. Bir eleme, atomik formüllerin tanımladığı kümeleri anlıyorsak yararlıdır. Demek ki iş, az sembollü bir dil seçmektir. Gerçek sayılar cismi için sıralama, tam sayıların toplaması için sabit sayılarla bölünebilme yeterlidir.

::: check chk:qelm-meaning

1. $T$, haklarında bir aksiyom bulunmayan $c$ ve $d$ sabitleriyle sonsuz kümelerin teorisi olsun. $T$'de niceleyici eleme vardır. $T$ tam mıdır?
2. Uç noktasız yoğun sıralamalarda $\forall y \, (y < a \to y < b)$ formülünden niceleyicileri eleyin.
3. $T$'de niceleyici eleme olsun ve $\mathfrak{A}$, $T$'nin bir $\mathfrak{M}$ modelinin bir alt yapısı olsun. $\mathfrak{A} \preccurlyeq \mathfrak{M}$ midir?
:::
