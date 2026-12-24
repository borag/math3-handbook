---
title: Birden fazla şeritli makineler
source: content/D14-computational-complexity/01-time-hierarchy/02-tihi-machines.md
source_hash: "b1528c05"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bu cildin makinesi

F5 cildindeki makineler, girdiyi tutan şeride yazar. Burada girdinin kendine ait bir şeridi vardır ve makine bu şeridi yalnızca okuyabilir. Böylece bir makinenin belleğinden, girdisini katmadan söz edebiliriz.

::: definition def:tihi-machine (Makine) {lean="none: Turing.FinTM2 of Mathlib has stacks and no read-only input tape"}
Bir $M$ *makinesinin* salt okunur bir girdi şeridi ve $k \geq 1$ çalışma şeridi vardır. Her şeridin hücreleri tam sayılarla numaralanmıştır ve her şeridin bir kafası vardır.

1. Girdi, uzunluğu $n$ olan bir $x \in \{0, 1\}^*$ kelimesidir. Girdi şeridinin $1, \dots, n$ hücrelerinde bulunur ve bu şeridin diğer bütün hücreleri boştur. Girdi kafası $1$ hücresinde başlar. $0, \dots, n + 1$ hücrelerinden hiçbir zaman ayrılmaz: bu aralığın dışına yapılan bir hareketin etkisi yoktur.
2. Çalışma şeritleri başlangıçta boştur. Her hücre, sonlu bir $\Gamma$ alfabesinin bir sembolünü tutabilir. Bu alfabe $0$, $1$ ve boşluk sembolünü içerir.
3. $M$'nin sonlu bir durum kümesi vardır. Bu kümede bir başlangıç durumu, bir kabul durumu $q_{\mathrm{acc}}$ ve bir ret durumu $q_{\mathrm{rej}}$ bulunur. Makine son iki durumda durur.
4. Diğer her durumda bir $\delta$ geçiş fonksiyonu, duruma ve kafaların altındaki $k + 1$ sembole bakar. Yeni durumu, çalışma şeritlerindeki $k$ yeni sembolü ve her kafa için bir hareketi verir: bir hücre sola, bir hücre sağa ya da yerinde kalma.

$M$, $q_{\mathrm{acc}}$ durumunda durursa $x$'i *kabul eder*. Her $x$ üzerinde duruyorsa ve kabul ettikleri tam olarak $x \in A$ olanlarsa, bir $A \subseteq \{0, 1\}^*$ kümesine *karar verir*. Bir fonksiyonu *hesaplayan* bir makinenin bir şeridi daha vardır: çıktı şeridi. Makine değeri oraya soldan sağa yazar ve onu hiçbir zaman okumaz.
:::

Sonraki kesimlerin her biri bir noktayı değiştirir. @sec:tihi-ntime kısmında ve Bölüm 5'te, tahminler için ve bir madenî para için, iki geçiş fonksiyonu vardır. Bölüm 3, çalışma şeritlerinin makinenin ziyaret ettiği hücrelerini sayar. Bölüm 4'te ek bir şerit, bir kâhine sorulan soruları tutar.

::: definition def:tihi-dtime (Deterministik zaman) {lean="none: Mathlib has only Turing.TM2ComputableInPolyTime, for functions"}
$T \colon \mathbb{N} \to \mathbb{N}$, $T(n) \geq n + 1$ koşulunu sağlayan bir fonksiyon olsun. Bir makine, her $n$ uzunluğundaki her girdi üzerinde en çok $T(n)$ adımdan sonra duruyorsa $T$ *zamanında* çalışır. Bütün $A$ kümelerinden, bir $c$ sabiti ve $A$'ya $c \, T$ zamanında karar veren bir makine bulunanların sınıfına [[multitape-time-class|**DTIME sınıfı**]]$(T)$ (class DTIME) denir.
:::

Çalışma şeritlerinin sayısı ve alfabe kümeye bağlı olabilir ama girdiye bağlı olamaz. $T(n) \geq n + 1$ koşulu, makineye girdisini ve ondan sonraki boşluğu okuyacak zamanı verir. Bir formül $n + 1$'den küçük olduğunda $n + 1$'i kastederiz. Buna göre $\mathrm{DTIME}(n)$, $\mathrm{DTIME}(n + 1)$ demektir. Bir sınırın içinde $\log m$ en az $1$ demektir.

Sonlu sayıda istisnanın bir maliyeti yoktur. Makine, sonlu bir kelime tablosunu durumlarında tutabilir ve girdiyi okurken bu tabloya bakabilir. Bu yüzden bir sınırı bütün büyük $n$ değerleri için ispatlamak yeter.

::: proposition prop:tihi-one-tape (Bir şerit ve birden fazla şerit) {lean="none: Mathlib has no time classes"}
$T(n) \geq n + 1$ olsun. Tek şeritli makineler için @def:pnp-time-class tanımındaki $\mathrm{TIME}$ sınıfıyla, $\mathrm{TIME}(T) \subseteq \mathrm{DTIME}(T) \subseteq \mathrm{TIME}(T^2)$ olur. Özel olarak, şerit sayısı ne olursa olsun $\mathrm{P} = \bigcup_{k \geq 1} \mathrm{DTIME}(n^k)$ olur.
:::

::: proof
F5 cildindeki tek şeritli bir makine $A$'ya en çok $c \, T(n)$ adımda karar versin. @def:tihi-machine tanımındaki türden bir makine girdiyi bir çalışma şeridine kopyalar, geri yürür ve sonra ilk makinenin yaptığını çalışma şeridi üzerinde yapar. Bu, en çok $(c + 2) T(n) + 1$ adım sürer.

Tersine, $k$ çalışma şeritli bir makine $A$'ya en çok $c \, T(n)$ adımda karar versin. F5 cildindeki türden $k + 1$ şeritli bir makine girdiyi bir kez okur, böylece en az $n$ adım atar. Sonra ilk şeridini girdi şeridi olarak kullanıp aynı şeyi yapar. @thm:pnp-multitape gereğince tek şeritli bir makine $A$'ya $O(T(n)^2)$ adımda karar verir. $\mathrm{P}$ hakkındaki önerme buradan çıkar, çünkü bir polinomun karesi bir polinomdur.
:::

## Her makine için bir kod

Köşegen yöntemi, bütün makinelerin bir listesini gerektirir. Bir $M$ makinesinin tablosunu, sabit bir yolla, bir $u \in \{0, 1\}^*$ kelimesi olarak yazarız ve $u$'ya $M$'nin *betimlemesi* deriz. Betimleme, çalışma şeritlerinin sayısını, alfabenin büyüklüğünü, durumları ve $\delta$'nın bütün değerlerini listeler. $j \geq 0$ olmak üzere her $u10^j$ kelimesi, $M$'nin bir *kodudur*. Bu biçimde olmayan her kelime, ilk adımında reddeden makinenin bir kodudur. Kodu $\alpha$ olan makine için $M_\alpha$ yazarız. Böylece iki olgu elde ederiz.

- Her kelime tek bir makinenin kodudur.
- Her makinenin, $|u| + 1$'den başlayarak her uzunlukta bir kodu vardır.

F5 cildinde programlar için, uzunluklar olmadan, benzer bir olgu vardı (@prop:halt-padding).

$i \geq 1$ için $i$. kelime, $i$'nin ikilik yazılışının ilk basamağı olan $1$ atılmış hâlidir. Buna göre $\varepsilon, 0, 1, 00, 01$ kelimelerinin numaraları $1, 2, 3, 4, 5$'tir. $\alpha$, $i$. kelimeyse $M_\alpha$ için $M_i$ de yazarız. $M_1, M_2, \dots$ listesinde her makine sonsuz kez geçer.

İki kelimenin $\langle x, y \rangle$ *ikilisi*, her harfi iki kez yazılmış $x$, sonra $01$, sonra $y$'dir. Örneğin $\langle 10, 111 \rangle = 1100\,01\,111$. Uzunluğu $2|x| + 2 + |y|$'dir ve tek bir geçiş her iki parçayı da bulur.

## Sabit çarpanlar önemli değildir

$\mathrm{DTIME}(T)$ tanımında bir $c$ çarpanı vardır. $T(n)$, $n$'den daha hızlı büyüyorsa bu çarpan hiçbir şeyi değiştirmez: daha büyük bir alfabeyle bir makine her adımda daha çok iş yapar.

::: theorem thm:tihi-speedup (Doğrusal hızlanma) {lean="none: Mathlib does not count the steps of such machines"}
$T(n) \geq n + 1$ olsun ve $M$, bir $A$ kümesine $T$ zamanında karar versin. Her $\varepsilon > 0$ gerçek sayısı için öyle bir $c$ sabiti ve öyle bir $M'$ makinesi vardır ki $M'$, $A$'ya en çok şu kadar adımda karar verir:
$$ (1 + \varepsilon) \, n + \varepsilon \, T(n) + c $$ {#eq:tihi-speedup}
Bu teoreme [[linear-speedup-theorem|**doğrusal hızlanma teoremi**]] (linear speedup theorem) denir.
:::

Fikir @fig:tihi-speedup içinde görülüyor. $M'$'nin bir hücresi, $M$'nin $m$ hücrelik bir bloğunu tutar. $M$'nin bir kafası $m$ adımda yalnızca kendi bloğunu ve iki komşudan birini ziyaret eder. Bu yüzden $M'$ üç blok okur, $M$'nin sonraki $m$ adımda ne yaptığını tablosunda bulur ve sonucu yazar.

::: figure fig:tihi-speedup {fig=d14-tihi-speedup width=0.9}
$M'$'nin bir hücresinde $M$'nin altı hücresi. Üstte, kafası ortadaki blokta olan bir $M$ şeridi. Ok, kafanın altı adımda ne kadar uzağa gidebileceğini gösterir. Altta, aynı şeridin $M'$ için hâli. $M'$'nin durumu, $M$'nin kafasının blok içindeki konumunu tutar; burada bu konum $4$'tür.
:::

::: proof
Bir $m \geq \frac 6\varepsilon$ doğal sayısını sabit tutalım. $M'$ makinesinde $M$'nin $k$ çalışma şeridi ve girdiyi üzerinde tuttuğu bir şerit daha vardır. Her çalışma şeridinde $M'$'nin bir hücresi, $M$'nin $m$ hücrelik bir bloğunu tek bir sembol olarak tutar.

*Girdi.* $M'$, $x$'i bir kez okur, her seferinde $m$ harfi durumunda toplar ve bunları ek şeride tek bir sembol olarak yazar. $x$'ten önceki ve sonraki boşlukları da işaretler, böylece daha sonra $M$'nin girdi kafasının nerede durması gerektiğini bilir. Bu $n + 1$ adım sürer ve en çok $\frac nm + 2$ adım daha, ek şeridin kafasını geri getirir. Bundan sonra girdi şeridinin rolünü ek şerit üstlenir.

*Bir aşama.* Bir aşamanın başında $M'$'nin her kafası, $M$'nin karşılık gelen kafasını içeren bloğun üzerindedir. $M'$'nin durumu, $M$'nin durumunu ve kafaların kendi blokları içindeki $k + 1$ konumunu tutar. $M'$'nin bütün kafaları dört adımda sola, sağa, sağa, sola hareket eder. Artık durum her şeridin üç bloğunu bilir ve $M$'nin kafaları sonraki $m$ adım boyunca bunların içinde kalır. Bu yüzden $M'$'nin tablosu, bu adımlardan sonraki yeni blokları, konumları ve durumu verir.

Bir bloğun bir komşusundan öbürüne giden bir yolda en az $m + 1$ hareket vardır, bu yüzden $M$'nin bir kafası $m$ adımda bunlardan en çok birini ziyaret eder. $M'$ ortadaki bloğu yazar ve, varsa, bu komşuya geçer. Sonra komşuyu yazar ve $M$'nin kafasının şimdi içinde bulunduğu bloğa geçer. Bunlar iki adımdır. $M$ bu $m$ adım sırasında durursa $M'$ bunun yerine aynı cevapla durur.

*Sayım.* Bir aşamada en çok $6$ adım, toplamda da en çok $\frac{T(n)}m + 1$ aşama vardır. Bu yüzden toplam, bir $c$ sabitiyle, en çok şudur:
$$ n + \frac nm + \frac{6 \, T(n)}m + c $$
$m$'nin seçimi gereği bu, en çok @eq:tihi-speedup ile verilen sayıdır.
:::

$\varepsilon = \frac1{10}$ için $m = 60$ gerekir. $M$'nin yalnızca $0$, $1$ ve boşluk sembolleri olsa bile, $M'$'nin alfabesindeki sembollerin sayısı $3^{60} > 10^{28}$ sayısından büyüktür. Demek ki teorem gerçek bilgisayarlar hakkında hiçbir şey söylemez; yalnızca bir zaman sınırındaki sabit bir çarpanın bu modelde bir anlamı olmadığını söyler. @eq:tihi-speedup içindeki $n$ terimi kalır, çünkü girdinin her hücresinde bir harf vardır. Tek şeritli makineler için bir terim daha vardır (@exr:tihi-one-tape-speedup).

::: check chk:tihi-machines
1. $\langle 011, 0 \rangle$ ikilisini yazın. $001101\,01$ hangi iki kelimeyi verir? $011$ kelimesinin numarası kaçtır?
2. Bir makine $40 n^2$ zamanında çalışıyor. @thm:tihi-speedup için verilen ispat, bütün büyük $n$ değerleri için $n^2$ adımın altında kalmak üzere hangi $m$'yi alır?
3. İspat, $M$'nin kafasının bir aşamaya ortadaki blokta başladığını nerede kullanır?
:::
