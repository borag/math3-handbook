---
title: Geliş
source: content/G2-classical-geometry/01-hilbert-axioms/02-hax-incidence.md
source_hash: "e313cd1e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Hilbert, noktaların ve doğruların ne olduğunu söylemez. “Nokta”, “doğru” ve “üzerinde bulunur” sözcüklerini tanımsız terimler olarak alır ve aksiyomlar, bir ispatın bunlar hakkında kullanabileceği tek bilgilerdir. Alışılmış modern biçimi izleriz: bu biçimde bir doğru, noktalardan oluşan bir [[set]] olarak alınır ve “üzerinde bulunur”, “elemanıdır” anlamına gelir [@hartshorne2000, Bölüm 2]. Noktaların hepsini içeren bir doğru varsa bu noktalar doğrusaldır.

::: definition def:hax-incidence-geometry (Geliş geometrisi)
Elemanlarına nokta denen bir küme ile bu kümenin doğru denen alt kümelerinden oluşan bir aile şu koşulları sağlıyorsa bu yapıya **geliş geometrisi** (incidence geometry) denir:

- I1: birbirinden farklı herhangi iki $A$ ve $B$ noktası için ikisini de içeren tek bir doğru vardır;
- I2: her doğru en az iki nokta içerir;
- I3: doğrusal olmayan üç nokta vardır.
:::

::: lean def:hax-incidence-geometry
:::

$A \ne B$ olduğunda, $A$ ve $B$ noktalarından geçen doğruya $AB$ doğrusu deriz. I1'e göre birbirinden farklı iki doğrunun en çok bir ortak noktası vardır (@exr:hax-two-lines). İki doğrunun ortak noktası yoksa bu doğrulara paralel denir ve $\ell \parallel m$ yazılır.

## Modeller

Aksiyomlar tanımsız terimler hakkında önermelerdir. Terimlere bir anlam verdiğimizde her aksiyom, doğru ya da yanlış bir önerme olur.

::: definition def:hax-model (Model)
Her tanımsız terim için, her aksiyomu doğru bir önermeye dönüştüren bir anlam seçimine **aksiyom sisteminin modeli** (model of an axiom system) denir.
:::

::: lean def:hax-model
:::

Alışılmış doğrularıyla $\mathbb{R}^2$ düzlemi I1, I2 ve I3 aksiyomlarının bir modelidir; @sec:hax-cartesian kısmında bunun Hilbert'in bütün aksiyomlarının bir modeli olduğu ispatlanır. @fig:hax-models ve @fig:hax-fano içindeki resimlerde görülen küçük modeller ilk sorularımız için daha yararlıdır.

::: example ex:hax-small-models (Üç küçük model)
Bunların her biri bir geliş geometrisidir. I1'i kontrol etmek için her nokta çiftine bakmak yeter; I2 ve I3 açıktır.

- Üç noktalı model: $A$, $B$, $C$ noktaları ve $\{ A, B \}$, $\{ B, C \}$, $\{ A, C \}$ doğruları.
- Dört noktalı model: $A$, $B$, $C$, $D$ noktaları ve her biri iki noktalı altı doğru.
- [Fano düzlemi]{.idx}: $0, 1, \dots, 6$ noktaları ve yedi doğru: $\{ 0, 1, 4 \}$, $\{ 0, 2, 5 \}$, $\{ 0, 3, 6 \}$, $\{ 1, 2, 6 \}$, $\{ 2, 3, 4 \}$, $\{ 1, 3, 5 \}$, $\{ 4, 5, 6 \}$.
:::

::: figure fig:hax-models {fig=g2-hax-models width=1}
(a) Üç doğrusu olan üç noktalı model. (b) Altı doğrusu olan dört noktalı model. Resimlerdeki doğru parçaları yalnızca hangi noktaların bir doğru oluşturduğunu gösterir; bir modelin doğrusunda başka nokta yoktur.
:::

::: figure fig:hax-fano {fig=g2-hax-fano width=0.45}
Fano düzlemi. Yedi doğrusu üç kenar, üç kenarortay ve iç teğet çemberdir. Her doğruda üç nokta vardır ve her nokta üç doğru üzerindedir.
:::

## Modellerde paraleller

Üç model, paralellik sorusuna üç ayrı cevap verir. Üç noktalı modelde $\{ A, B \}$ doğrusunu ve $C$ noktasını alın. $C$'den geçen doğrular $\{ A, C \}$ ve $\{ B, C \}$'dir ve ikisi de $\{ A, B \}$ ile kesişir. Yani paralel yoktur. Dört noktalı modelde $C$'den geçen doğrular $\{ A, C \}$, $\{ B, C \}$ ve $\{ C, D \}$'dir ve bunlardan yalnızca $\{ C, D \}$, $\{ A, B \}$ ile kesişmez. Her doğru ve üzerinde olmayan her nokta aynı biçimde davranır, bu yüzden dört noktalı model Playfair aksiyomunu tek bir paralelle sağlar. Beş noktası olan ve her biri iki noktalı on doğrunun hepsini içeren modelde $\{ A, B \}$ doğrusunun $C$'den geçen iki paraleli vardır: $\{ C, D \}$ ve $\{ C, E \}$.

::: proposition prop:hax-fano-no-parallels (Fano düzleminde paralel yoktur)
Fano düzleminde herhangi iki doğru kesişir.
:::

::: proof
Liste, her noktanın tam üç doğru üzerinde olduğunu gösterir. $\ell$ bir doğru ve $P$, $\ell$ üzerinde olmayan bir nokta olsun. $\ell$ doğrusunun üç $Q$ noktasının her biri için I1, $P$ ve $Q$ noktalarından geçen $PQ$ doğrusunu verir. Bu üç doğru birbirinden farklıdır: bir doğru $P$'yi ve $\ell$'nin iki noktasını içerseydi I1'e göre $\ell$ olurdu, oysa $P$, $\ell$ üzerinde değildir. Böylece $P$'den geçen üç doğrunun hepsi $\ell$ ile kesişir ve $P$'den geçen hiçbir doğru $\ell$'ye paralel değildir. Birbirinden farklı iki $\ell$ ve $m$ doğrusu her zaman böyle bir çift verir: $P$ olarak $m$'nin $\ell$ üzerinde olmayan bir noktası alınır. Dolayısıyla $m$, $\ell$ ile kesişir.
:::

::: lean prop:hax-fano-no-parallels
:::

## Tutarlılık ve bağımsızlık

Bir model, bir aksiyom sistemi hakkında iki soruyu cevaplar. Birincisi tutarlılıktır. Aksiyomların sonuçları arasında bir çelişki olsaydı, bu çelişki her modelde doğru olurdu ve bu imkânsızdır. Yani modeli olan bir aksiyom sistemi, modeli kurduğumuz matematik tutarlı olduğu sürece tutarlıdır. Üç noktalı model sonlu bir kümedir, bu yüzden sonlu kümelerin aritmetiği tutarlıysa geliş aksiyomları da tutarlıdır.

İkinci soru bağımsızlıktır. Ne $S$ önermesi ne de onun değillemesi aksiyomlardan çıkmıyorsa $S$, aksiyom sisteminden bağımsızdır. Bunu ispatlamak için, aksiyomların $S$'nin doğru olduğu bir modelini ve $S$'nin yanlış olduğu bir modelini veririz.

::: proposition prop:hax-parallels-independent (Paraleller ve geliş aksiyomları)
Şu üç önermenin her biri I1, I2 ve I3'ten bağımsızdır. (a) Paralel yoktur. (b) Bir doğrunun dışındaki bir noktadan o doğruya tek bir paralel geçer. (c) Bir doğru ve onun dışında bir nokta vardır ki bu noktadan o doğruya en az iki paralel geçer.
:::

::: proof
Her önerme yukarıdaki modellerin bazılarında doğru, bazılarında yanlıştır. (a) önermesi üç noktalı modelde ve Fano düzleminde, (b) dört noktalı modelde, (c) beş noktalı modelde doğrudur.
:::

::: lean prop:hax-parallels-independent
:::

Yani geliş aksiyomları paralellik sorusunu açık bırakır. Öklid düzlemi, Bölüm 7'deki, antipodal noktaları özdeşleştirilmiş küre ve Bölüm 11'deki disk, I1, I2 ve I3 aksiyomlarını sağlar; bunlarda sırasıyla tek bir paralel, hiç paralel ve çok sayıda paralel vardır.

İki model, yalnızca noktalarının adlarında farklıysa izomorftur. Geliş geometrilerinin bir izomorfizması, nokta kümeleri arasında, her doğruyu bir doğruya götüren ve tersi de aynısını yapan birebir örten bir fonksiyondur. Üç noktalı her geliş geometrisi üç noktalı modelle izomorftur; @exr:hax-seven-points alıştırmasında Fano düzlemine benzeyen her geometrinin noktaları ve doğruları sayılır.

::: check chk:hax-incidence
1. Noktalar $1, 2, 3, 4$ ve doğrular $\{ 1, 2, 3 \}$, $\{ 1, 4 \}$, $\{ 2, 4 \}$, $\{ 3, 4 \}$ olsun. Bu bir geliş geometrisi midir? Paralel doğruları var mıdır?
2. Dört noktalı modelde $B$'den geçen hangi doğru $\{ A, D \}$ doğrusuna paraleldir?
3. Noktalar bir kürenin noktaları, doğrular da büyük çemberleri olsun. Hangi geliş aksiyomu sağlanmaz?
:::
