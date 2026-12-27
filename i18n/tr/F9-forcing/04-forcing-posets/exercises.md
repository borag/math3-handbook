---
title: Alıştırmalar
source: content/F9-forcing/04-forcing-posets/exercises.md
source_hash: "cff4158a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu alıştırmalarda $M$, ZFC'nin sayılabilir geçişken bir modelidir.

::: exercise exr:fpos-fn32-size {level=1}
$\operatorname{Fn}(3, 2)$'nin 27 koşulu olduğunu gösterin. $\operatorname{Fn}(n, k)$'nin kaç koşulu vardır?
:::

::: exercise exr:fpos-no-meet {level=1}
Bağdaşan iki koşulun en büyük ortak genişlemesinin olmadığı, beş elemanlı bir zorlama kısmi sıralı kümesi çizin.
:::

::: exercise exr:fpos-even-size {level=1}
Eleman sayısı çift olan koşulların $\operatorname{Fn}(\omega, 2)$ içinde yoğun bir küme oluşturduğunu gösterin. Bu küme açık mıdır?
:::

::: exercise exr:fpos-minimal-conditions {level=1}
$\mathbb{P}$, $p \le q$ ve $q \le p$ olmasının $p = q$ verdiği sonlu bir zorlama kısmi sıralı kümesi olsun. Bir koşulu yalnızca kendisi genişletiyorsa bu koşula *minimal* denir. Her yoğun kümenin bütün minimal koşulları içerdiğini ve minimal koşulların yoğun bir küme oluşturduğunu gösterin.
:::

::: exercise exr:fpos-minimal {level=2}
$p$, bir $\mathbb{P}$ zorlama kısmi sıralı kümesinin bir koşulu olsun.

1. $p$'yi yalnızca $p$'nin kendisinin genişlettiğini varsayın. $\{q : p \le q\}$ kümesinin bütün yoğun kümelerle kesişen bir filtre olduğunu gösterin.
2. Yalnızca şunu varsayın: $p$'nin bağdaşmayan iki genişlemesi yoktur. Aynısını $\{q : q \text{ şununla bağdaşır: } p\}$ için gösterin.
:::

::: exercise exr:fpos-no-full-generic {level=2}
Bir $M$ modeli kullanmadan, $\operatorname{Fn}(\omega, 2)$ üzerinde bütün yoğun kümelerle kesişen hiçbir filtre olmadığını gösterin.
:::

::: exercise exr:fpos-values-on-set {level=2}
$J \in M$ en az iki elemanlı olsun ve $g: \omega \to J$, $\operatorname{Fn}(\omega, J)$ üzerinde $M$'ye göre jenerik bir filtrenin fonksiyonu olsun. $A \in M$, $\omega$'nın sonsuz bir alt kümesi olsun. $\{g(n) : n \in A\}$ kümesini bulun. Cevabınız $A \notin M$ olan sonsuz kümeler için de geçerli midir?
:::

::: exercise exr:fpos-infinitely-often {level=2}
$g: \omega \to \omega$, $\operatorname{Fn}(\omega, \omega)$ üzerinde $M$'ye göre jenerik bir filtrenin fonksiyonu olsun. $g$'nin her değeri sonsuz kez aldığını gösterin. $M$ içindeki her $f: \omega \to \omega$ için $g(n) > f(n)$ olan sonsuz sayıda $n$ bulunduğunu gösterin.
:::

::: exercise exr:fpos-regular-union {level=2}
$\mathbb{R}$'nin, birleşimi düzenli açık olmayan iki düzenli açık kümesini bulun. Bunların $\operatorname{RO}(\mathbb{R})$ içindeki en küçük üst sınırı nedir? $\mathbb{R}$'nin hangi yoğun açık kümeleri düzenli açıktır?
:::

::: exercise exr:fpos-separative-quotient {level=2}
$\mathbb{P}$ bir zorlama kısmi sıralı kümesi olsun. $p$'nin her genişlemesi $q$ ile bağdaşıyorsa $p \preceq q$ yazın; $p \preceq q$ ve $q \preceq p$ ise $p \approx q$ yazın.

1. $\preceq$ bağıntısının yansıyan ve geçişken olduğunu ve $p \le q$ olmasının $p \preceq q$ verdiğini gösterin.
2. $\approx$ bağıntısının sınıflarının, $\preceq$ bağıntısından gelen sıralamayla ayırıcı bir kısmi sıralı küme oluşturduğunu gösterin. Buna $\mathbb{P}$'nin *ayırıcı bölümü* denir.
3. $p$'yi sınıfına götüren dönüşümün yoğun bir gömme olduğunu gösterin.
:::

::: exercise exr:fpos-same-completion {level=2}
$\operatorname{Fn}(\omega, 2)$ ve $\operatorname{Fn}(\omega, \omega)$'nın tamlamalarının izomorf olduğunu gösterin.
:::

::: exercise exr:fpos-tree-branch {level=2}
$T \in M$, doğal sayıların sonlu dizilerinden oluşan, elemanlarının bütün başlangıç parçalarını içeren, boş olmayan bir küme olsun. Sıralama @ex:fpos-tree içindeki sıralamadır. Her $s \in T$'nin $T$ içinde bağdaşmayan iki genişlemesi olduğunu varsayın. $G$, $T$ üzerinde $M$'ye göre jenerik olsun. $\bigcup G$'nin sonsuz bir dizi olduğunu, bütün sonlu başlangıç parçalarının $T$ içinde olduğunu ve kendisinin $M$ içinde olmadığını gösterin.
:::

::: exercise exr:fpos-almost-disjoint {level=3}
$\omega$'nın sonsuz alt kümelerinin $\subseteq$ ile oluşturduğu kısmi sıralı kümenin, büyüklüğü $\mathfrak{c}$ olan bir antizinciri olduğunu gösterin. $\omega$'nın yerine sayılabilir $2^{<\omega}$ kümesini koyabilirsiniz.
:::

::: exercise exr:fpos-countable-dense-subset {level=3}
$\mathbb{P}$, sayılabilir yoğun bir $D$ alt kümesi olan ayırıcı bir kısmi sıralı küme olsun. $\operatorname{RO}(\mathbb{P})$'nin $\mathcal{P}(S)$'ye, $\operatorname{RO}(\operatorname{Fn}(\omega, 2))$'ye ya da $\mathcal{P}(S) \times \operatorname{RO}(\operatorname{Fn}(\omega, 2))$ çarpımına izomorf olduğunu gösterin; burada $S$ boş olmayan sayılabilir bir kümedir. Üç durumun her biri için bir örnek verin. $\operatorname{RO}(\mathbb{P})$'nin atomlarıyla ve bunların en küçük üst sınırıyla başlayın.
:::

::: exercise exr:fpos-two-colors {level=3}
$A$ ve $B$, uç noktaları olmayan, boş olmayan sayılabilir yoğun doğrusal sıralamalar olsun. Her iki sıralamada da her eleman kırmızı ya da mavidir ve herhangi iki elemanın arasında bir kırmızı ve bir mavi eleman vardır. $A$'dan $B$'ye renkleri koruyan bir izomorfizma olduğunu gösterin.
:::

::: exercise exr:fpos-stone {level=4 source=stone1937}
$B$ bir tam Boole cebiri ve $X$ onun ultrafiltrelerinin kümesi olsun. $a \in B$ için $s(a) = \{U \in X : a \in U\}$ olsun. $B$'nin $\operatorname{RO}(X)$'e izomorf olduğunu gösterelim.

1. @thm:cho-zorn yardımıyla her $a \ne 0$ elemanının bir ultrafiltrede olduğunu gösterin. @thm:bool-stone ile, $s$'nin birebir olduğunu ve $\wedge$, $\vee$ ve $\neg$ işlemlerini koruduğunu gösterin.
2. $s(a)$ kümelerinin $X$ üzerinde bir topolojinin tabanını oluşturduğunu ve her birinin hem açık hem kapalı olduğunu gösterin. Bu topolojiyle $X$'e $B$'nin *Stone uzayı* denir.
3. $s$'nin, $B^+$ kısmi sıralı kümesinden $\operatorname{RO}(X)^+$ içine yoğun bir gömme olduğunu gösterin.
4. İspatı @thm:fpos-completion içindeki madde 3 ile bitirin. $B$'nin tam olduğunu nerede kullanıyorsunuz?
5. $S \subseteq B$ olsun. $s(\bigvee S)$'nin, $\bigcup \{s(a) : a \in S\}$ kümesinin kapanışı olduğunu gösterin.
:::

::: exercise exr:fpos-maximal-antichains {level=2 compute=true}
$\operatorname{Fn}(3, 2)$'nin maksimal antizincirlerini listeleyen bir program yazın. Bunların 154 tane olduğunu kontrol edin ve onları büyüklüklerine göre sayın. En büyüğünün büyüklüğü kaçtır?
:::

::: exercise exr:fpos-lean {level=2 lean=true}
Mathlib'de `Order.idealOfCofinals`, sayılabilir sayıda kofinal kümeyle kesişen bir ideal kurar; orada daha büyük elemanlar daha çok şey bilir. Bunu ters sıralamayla $\mathbb{P}$ için kullanın ve @lem:fpos-rasiowa-sikorski ifadesini Lean'de ispatlayın.
:::

## Konuşalım

- Bir doğal sayılar kümesinin neden sayılabilir bir modelin bütün taleplerini karşılayabildiğini ama var olan bütün talepleri karşılayamadığını bir arkadaşınıza açıklayın.
- Jenerik bir gerçek sayı, art arda bir milyon tane bir içerir. Bu onu özel yapar mı?
- *Öğretin.* Antizincirin, yoğun kümenin ve jenerik filtrenin ne olduğunu $\operatorname{Fn}(2, 2)$'nin dokuz koşuluyla gösterin.
- Proje: bir doğal sayılar kümesi için altı talep seçin ve bunların hepsini karşılayan kısa bir koşulu elle bulun.
