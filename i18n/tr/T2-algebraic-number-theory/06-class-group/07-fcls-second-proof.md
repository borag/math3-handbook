---
title: "Hacim kullanmayan bir ispat"
source: content/T2-algebraic-number-theory/06-class-group/07-fcls-second-proof.md
source_hash: "87e7edc9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Birinci ispat Bölüm 5'in sayılar geometrisini kullandı. Adolf Hurwitz 1895'te başka bir ispat buldu [@hurwitz1895a]. Bu ispat, kalanlı bölmenin zayıf bir biçimine dayanır. Bu lemmayı güvercin yuvası ilkesiyle ispatlarız.

## Neredeyse bir bölme

Kalanlı bölmesi olan bir halkada $a$ ve $b \neq 0$ için, $a - wb$'nin $b$'den küçük olduğu bir $w$ buluruz. $\mathcal{O}_K$ halkalarının çoğunda bu geçersizdir, çünkü $a/b$ sayıları her tam sayıdan uzak olabilir. Ama $a/b$'nin ilk katlarından biri her zaman bir tam sayıya yakındır.

::: lemma lem:fcls-hurwitz (Hurwitz bölme lemması)
$K$ bir sayı cismi olsun. Öyle bir pozitif $T$ tam sayısı vardır ki $b \neq 0$ olan bütün $a, b \in \mathcal{O}_K$ için, $1 \leq t \leq T$ olan bir $t$ tam sayısı ve şu eşitsizliği sağlayan bir $w \in \mathcal{O}_K$ vardır:
$$ \lvert\operatorname{N}(ta - wb)\rvert < \lvert\operatorname{N}(b)\rvert . $$
:::

::: lean lem:fcls-hurwitz
:::

Buna **Hurwitz bölme lemması** (Hurwitz's division lemma) denir. $T = 1$ için bu, norma göre kalanlı bir bölmedir. Fikir şöyledir. $\gamma = a/b$ olsun ve $0, \gamma, 2\gamma, \dots$ katlarını bir $\omega_1, \dots, \omega_n$ tam tabanının koordinatlarıyla yazın. Bunların kesirli kısımları birim küpün noktalarıdır. Küpü $m^n$ eşit küçük küpe böleriz. $m^n + 1$ kattan ikisi aynı küçük küptedir ve bu ikisinin farkı, $1 \leq t \leq m^n$ olan ve bir $w$ tam sayısına yakın olan bir $t\gamma$ katıdır. @exr:fcls-hurwitz alıştırması bunu ayrıntılarıyla yapar ve şu değeri verir:
$$ T = m^n \quad \text{şu koşulla:} \quad m \geq C = \max_{\sigma}\sum_{i=1}^n \lvert\sigma(\omega_i)\rvert , $$ {#eq:fcls-hurwitz-constant}
burada $\sigma$, $K$'nin $\mathbb{C}$ içine gömmelerini dolaşır.

Bir sanal kuadratik cisim için lemmanın bir resmi vardır. $b$ ile bölün ve $z = a/b$ koyun. Norm mutlak değerin karesidir, dolayısıyla lemma $\lvert tz - w \rvert < 1$'i, yani şunu ister:
$$ \Bigl\lvert z - \frac wt \Bigr\rvert < \frac1t . $$
Demek ki $w \in \mathcal{O}_K$ ve $t \leq T$ olmak üzere $w/t$ noktalarının çevresindeki $1/t$ yarıçaplı açık diskler $K$'nin bütün noktalarını örtmelidir. Düzlemi örtmeleri yeter. @fig:fcls-hurwitz bunu $\mathbb{Q}(\sqrt{-5})$ için gösterir.

::: figure fig:fcls-hurwitz {fig=t2-fcls-hurwitz width=0.85}
Karmaşık düzlemde $\mathbb{Q}(\sqrt{-5})$'in tam sayıları. Solda, tam sayıların çevresindeki $1$ yarıçaplı diskler boşluklar bırakır, dolayısıyla kalanlı bölme yoktur. Sağda, tam sayıların yarılarının çevresindeki $\frac12$ yarıçaplı diskler boşlukları doldurur, dolayısıyla $T = 2$ yeter.
:::

## Lemmadan sonluluğa

::: proposition prop:fcls-divisors (Tek bir idealin bölenlerinin sınıfları)
$T$, @lem:fcls-hurwitz lemmasındaki gibi bir sayı olsun. O zaman $\operatorname{Cl}(K)$'nin her sınıfı, $\mathcal{O}_K$'nin $(T!)$ idealini bölen bir idealini içerir. Demek ki $\operatorname{Cl}(K)$ sonludur.
:::

::: proof
$\mathfrak{a}$, $\mathcal{O}_K$'nin verilen sınıftaki, sıfırdan farklı bir ideali olsun. $0 \neq \beta \in \mathfrak{a}$ olan $\lvert\operatorname{N}(\beta)\rvert$ sayıları pozitif tam sayılardır. Bu sayının en küçük olduğu bir $b \in \mathfrak{a}$ seçin.

$a \in \mathfrak{a}$ olsun. Lemma, $\lvert\operatorname{N}(ta - wb)\rvert < \lvert\operatorname{N}(b)\rvert$ olan $t \leq T$ ve $w \in \mathcal{O}_K$ verir. $ta - wb$ sayısı $\mathfrak{a}$'dadır, çünkü $a$ ve $b$ öyledir. $b$'nin seçimi gereğince bu sayı $0$'dır. Demek ki $ta = wb$ sayısı $(b)$'dedir. $t$ sayısı $a$'ya bağlıdır, ama her durumda $T!$'i böler. Demek ki bütün $a \in \mathfrak{a}$ için $T!\,a \in (b)$, yani şu olur:
$$ T!\,\mathfrak{a} \subseteq (b) . $$
Şimdi $\mathfrak{c} = T!\,b^{-1}\mathfrak{a}$ koyun. Kapsama gereğince $\mathfrak{c} \subseteq \mathcal{O}_K$'dir ve $\mathfrak{c}$, $\mathcal{O}_K$'nin bir idealidir. $\mathfrak{c}$, $\mathfrak{a}$ ile $K^\times$'in bir elemanının çarpımıdır, dolayısıyla $\mathfrak{a}$'nın sınıfındadır. $b \in \mathfrak{a}$ olduğundan $T! \in \mathfrak{c}$ olur. Demek ki $(T!) \subseteq \mathfrak{c}$'dir ve $\mathfrak{c}$, $(T!)$'i böler (@prop:idfn-divides).

İdeallerin tek türlü çarpanlanması gereğince $(T!)$'in yalnızca sonlu sayıda böleni vardır. Demek ki yalnızca sonlu sayıda sınıf vardır.
:::

::: lean prop:fcls-divisors
:::

İspat ne hacim ne de diskriminant kullanır. Yalnızca $\mathcal{O}_K$'nin sonlu bir tabanını, tam sayı değerleriyle normu ve ideallerin tek türlü çarpanlanmasını gerektirir. Aynı argüman, sonlu cisimler üzerindeki pürüzsüz afin eğrilerin koordinat halkaları için de işler.

## İki ispatı karşılaştırmak

::: example ex:fcls-two-bounds ($\mathbb{Q}(\sqrt{-5})$ için her iki ispat)
$1, \sqrt{-5}$ tabanıyla $C = 1 + \sqrt5 = 3.236\ldots$'dır, dolayısıyla @eq:fcls-hurwitz-constant içinde $m = 4$ ve $T = 4^2 = 16$ olur. Önerme, her sınıfın $(16!)$'in bir bölenini içerdiğini söyler ve $16! = 20\,922\,789\,888\,000$'dir. Bu idealin, normları $(16!)^2$'ye kadar çıkan, birçok böleni vardır. Birinci ispat yalnızca normu en çok $M_K = 2.847\ldots$ olan idealleri gerektirir ve bunlardan iki tane vardır.

Ama @fig:fcls-hurwitz burada $T = 2$'nin yettiğini gösterir. O zaman her sınıf $(2) = \mathfrak{p}_2^2$'nin bir bölenini içerir. Bölenler $\mathcal{O}_K$, $\mathfrak{p}_2$ ve $(2)$'dir ve hemen $h_K \leq 2$ elde ederiz.
:::

Disklerin düzlemi örttüğünü görmek için tek bir hücreye bakmak yeter. Simetri ve öteleme gereğince $0 \leq x \leq \frac12$ ve $0 \leq y \leq \frac12\sqrt5$ ile $z = x + yi$ olsun. $x^2 + y^2 < 1$ ise $z$, $0$'ın çevresindeki disktedir. Değilse $y \geq \sqrt{1 - x^2} \geq \frac12\sqrt3$ olur. Demek ki $z$'nin $y = \frac12\sqrt5$ doğrusuna düşey uzaklığı en çok $\frac12\sqrt5 - \frac12\sqrt3 < 0.26$'dır. $\frac12\sqrt{-5}$ ve $\frac12(1 + \sqrt{-5})$ noktaları bu doğrunun üzerindedir ve bunlardan birinin $z$'ye yatay uzaklığı en çok $\frac14$'tür. Demek ki $z$'nin ona uzaklığı $\frac12$'den küçüktür.

Genel olarak birinci ispat daha iyi sınırı verir ve hesaplar için olan odur. İkinci ispat daha az teori gerektirir ve Mathlib'in kullandığı odur: Lean'in bu kütüphanesi sonluluğu bu türden bir lemmadan çıkarır (notlara bakın).

::: check chk:fcls-second-proof
1. $1, i$ tabanıyla $\mathbb{Q}(i)$ için @eq:fcls-hurwitz-constant ile $C$, $m$ ve $T$'yi hesaplayın. Olası en iyi $T$ hangisidir?
2. İspat neden $T$'yi değil de $T!$'i kullanır?
3. @prop:fcls-divisors önermesinin ispatı, $\mathfrak{a}$'nın yalnızca toplamsal bir grup değil, bir ideal olduğunu nerede kullanır?
:::
