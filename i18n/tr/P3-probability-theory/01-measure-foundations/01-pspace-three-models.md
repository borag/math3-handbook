---
title: Bir madenî paranın üç modeli
source: content/P3-probability-theory/01-measure-foundations/01-pspace-three-models.md
source_hash: "8690fe21"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Hilesiz bir madenî para tekrar tekrar atılıyor. P1 bu tür dizileri sık kullandı ama ilk $n$ atışla çalıştı, yani $2^n$ sonuçlu sonlu bir uzayla. Bazı sorular bütün atışları aynı anda ister. “Hiç tura gelir mi?” ve “Turaların sıklığı $\frac12$'ye yakınsar mı?” bunlardan ikisidir. Bu tür sorular için bütün diziyi taşıyan bir olasılık uzayı gerekir. Bu kısım üç tane kurar ve üçünün uyuştuğunu gösterir.

## Çarpım modeli

Tura için $1$, yazı için $0$ yazın. Bir sonuç, sıfırlardan ve birlerden oluşan $\omega = (\omega_1, \omega_2, \ldots)$ dizisidir, yani örnek uzay $\Omega_A = \{0, 1\}^{\mathbb{N}}$ olur. $n$-inci atış, $\xi_n(\omega) = \omega_n$ koordinatıdır. $a_1, \ldots, a_n \in \{0, 1\}$ için
$$ C(a_1, \ldots, a_n) = \{ \omega \in \Omega_A : \omega_1 = a_1, \ldots, \omega_n = a_n \} $$ {#eq:pspace-cylinder}
kümesi $n$ uzunluğunda bir *silindir kümesidir*. İlk $n$ atışı sabitler, diğerlerini serbest bırakır. Modelin $\mathcal{F}_A$ σ-cebiri, silindir kümelerinin ürettiği σ-cebirdir; bu, $\{0, 1\}$'in sayılabilir sonsuz kopyasının çarpım σ-cebiridir. Hilesiz bir madenî para, $n$ uzunluğundaki her silindire $2^{-n}$ olasılığını vermelidir. Bu yüzden $\mathcal{F}_A$ üzerinde şu koşulu sağlayan bir $\mathbb{P}_A$ olasılığı isteriz:
$$ \mathbb{P}_A \big( C(a_1, \ldots, a_n) \big) = 2^{-n} \quad \text{şu değerlerin her biri için: } n \text{ ve } a_1, \ldots, a_n . $$ {#eq:pspace-fair}
@fig:pspace-opening içindeki (a) ağacı $\Omega_A$'yı çizer: bir dal bir sonuçtur ve daldaki $n$ derinliğindeki düğüm, ilk $n$ atışın silindiridir. Ortadaki bazı atışların serbest olduğu bir silindir, @eq:pspace-cylinder içindeki silindirlerin sonlu bir birleşimidir. @fig:pspace-cylinders içindeki resim “ilk atış tura ve üçüncü atış yazı” kümesini gösterir. Bu küme $C(1, 0, 0) \cup C(1, 1, 0)$'dır ve olasılığı $\frac14$'tür.

::: figure fig:pspace-cylinders {fig=p3-pspace-cylinders width=0.9}
“İlk atış tura ve üçüncü atış yazı” kümesi iki modelde. Üstte, üç atışlık ağacın $100$ ve $110$ yapraklarının birleşimidir; her birinin olasılığı $\frac18$'dir. Altta, her $d_1 d_2 d_3$ yaprağı, ikili basamakları $d_1 d_2 d_3$ ile başlayan noktaların aralığının üzerinde durur ve küme $[\frac12, \frac58) \cup [\frac34, \frac78)$ olur; uzunluğu $\frac14$'tür.
:::

Her uzunluktaki silindir kümeleri, boş kümeyle birlikte bir π-sistemi oluşturur: iki silindir ya ayrıktır ya da biri ötekini içerir. Bunlar $\mathcal{F}_A$'yı üretir. Bu yüzden π-λ teoremi, @eq:pspace-fair koşulunu sağlayan en çok bir olasılık olduğunu verir (@thm:pspace-law-unique). Böyle bir olasılığın var olması, sayılabilir sonsuz sayıda olasılığın çarpımları üzerine bir teoremdir (N6, Kısım 7.7). Sonraki model ona kısa bir yol sunar.

## İkili basamaklar modeli

$\Omega_B = [0, 1)$ kümesini Borel kümeleri ve Lebesgue ölçüsü $\lambda$ ile birlikte alın; bu, P1, @thm:uniform-interval-exists içindeki düzgün olasılıktır. Her $x \in [0, 1)$ sayısının $x = \sum_{n \ge 1} d_n(x) 2^{-n}$ biçiminde bir ikili açılımı vardır; $d_n(x) \in \{0, 1\}$ basamakları $d_n(x) = \lfloor 2^n x \rfloor - 2 \lfloor 2^{n-1} x \rfloor$ ile verilir. Bu formül, sonu hep birlerden oluşmayan açılımı seçer; yani 2 tabanında $\frac12 = 0.1000\ldots$ olur, $0.0111\ldots$ olmaz. $n$-inci atış, $d_n$ basamağıdır.

İlk $n$ basamağın $a_1, \ldots, a_n$ olması olayı bir aralıktır:
$$ \{ x : d_1(x) = a_1, \ldots, d_n(x) = a_n \} = \big[ k 2^{-n}, (k + 1) 2^{-n} \big), \qquad k = \sum_{i=1}^n a_i 2^{n-i} . $$ {#eq:pspace-dyadic}
Uzunluğu $2^{-n}$'dir; @eq:pspace-fair koşulunun istediği değer budur. Bu, N6'daki ikili basamaklar teoreminin içeriğidir (@thm:fub-binary-digits): düzgün seçilen bir noktanın basamakları bağımsız adil atışlardır. @fig:pspace-cylinders içindeki resimde ağacın her yaprağı kendi aralığının üzerinde durur.

## Programın modeli

Üçüncü model bir programdır. Go'nun `PCG` üreteci sabit bir tohumla 64 bitlik sözcüklerden oluşan bir akış verir ve her bit bir atıştır. `examples/P3/laws` paketinin fonksiyonları `Toss(rng, n)` ile $n$ atış çeker. Bu model bir olasılık uzayı değildir; çünkü program, tohumdan bitlere giden deterministik bir dönüşümdür. Yine de yararlıdır, çünkü sıklıkları öbür iki modelin olasılıkları gibi davranır; P1, Bölüm 13'teki testler bu tür üreteçler için bunu göstermişti. Ayrıca program her zaman dizinin yalnızca sonlu bir başlangıç parçasını verir.

## Üç modelde tek soru

::: example ex:pspace-first-head-even (İlk tura çift sırada)
$E$ olayı “ilk tura çift sırada gelir” olsun. Çarpım modelinde ilk tura, $k - 1$ sıfırlı $C(0, \ldots, 0, 1)$ silindirinde $k$-ıncı sıradadır ve bu silindirin olasılığı $2^{-k}$'dir. Bu silindirler ayrıktır ve $E$, çift $k$'lar üzerinden bunların birleşimidir. Böylece $E \in \mathcal{F}_A$ olur ve
$$ \mathbb{P}_A(E) = \sum_{j \ge 1} 2^{-2j} = \frac{1/4}{1 - 1/4} = \frac13 . $$
İkili basamaklar modelinde, $x$'in ilk $1$ basamağı $2^{-k} \le x < 2^{-k+1}$ olduğunda $k$-ıncı sıradadır. Bu yüzden $E$, çift $k$'lar üzerinden $[2^{-k}, 2^{-k+1})$ aralıklarının birleşimidir; @fig:pspace-opening içindeki (b) resminde olduğu gibi; toplam uzunluğu $\frac14 + \frac1{16} + \cdots = \frac13$'tür. $x = 0$ noktasında $1$ basamağı yoktur ve hiçbir aralıkta değildir; çarpım modelinde de bütün terimleri sıfır olan dizi, birleşimdeki hiçbir silindirde değildir. Her iki kümenin de olasılığı $0$'dır.

Paketin `TestThreeModels` testi, $1$ tohumuyla $64$ atışlık $n = 100\,000$ dizi çalıştırır. İlk tura bunların $0.33109$ oranında çift sırada geldi; beklenen $\frac13 = 0.33333$'tür. @fig:pspace-cylinders içindeki küme bunların $0.25128$ oranında ortaya çıktı; beklenen $0.25$'tir. $\frac13$ civarındaki bir sıklığın standart hatası $\sqrt{(1/3)(2/3)/n} = 0.0015$'tir ve ölçülen sıklık $\frac13$'ten $1.5$ standart hata uzaktadır.
:::

@ex:pspace-first-head-even içindeki uyuşma bir rastlantı değildir. Bir $x$ noktasını basamak dizisine gönderin: $D(x) = (d_1(x), d_2(x), \ldots)$. Çarpım modelinin $\xi_n$ atışı, $D(x)$ noktasında alındığında $d_n(x)$ basamağıdır. Sonraki sonuç, $D$'nin düzgün olasılığı çarpım olasılığına taşıdığını söyler.

::: proposition prop:pspace-three-models (Basamaklar düzgün dağılımı çarpım dağılımına taşır)
$D \colon [0, 1) \to \{0, 1\}^{\mathbb{N}}$ dönüşümü, Borel kümelerinden $\mathcal{F}_A$'ya ölçülebilirdir. $A \in \mathcal{F}_A$ için $\mathbb{P}_A(A) = \lambda(D^{-1}(A))$ formülü, $\mathcal{F}_A$ üzerinde @eq:pspace-fair koşulunu sağlayan bir olasılık tanımlar ve bu olasılık tektir.
:::

::: proof
@eq:pspace-dyadic ile $D^{-1}(C(a_1, \ldots, a_n))$ bir aralıktır, yani bir Borel kümesidir. Silindirler $\mathcal{F}_A$'yı ürettiği için $D$, @prop:pspace-measurable-generator ile ölçülebilirdir. $A \mapsto \lambda(D^{-1}(A))$ küme fonksiyonu bir olasılıktır: ters görüntüler tümleyenleri ve ayrık birleşimleri korur ve $\lambda$ sayılabilir toplamsaldır. $n$ uzunluğundaki bir silindirde, @eq:pspace-dyadic aralığının $2^{-n}$ uzunluğunu verir; bu, @eq:pspace-fair koşuludur. Teklik @thm:pspace-law-unique ile gelir, çünkü silindirler ve $\emptyset$, $\mathcal{F}_A$'yı üreten bir π-sistemi oluşturur.
:::

Demek ki çarpım modeli vardır ve ikili basamaklar modeli, $D$ dönüşümü üzerinden görülen çarpım modelidir. @sec:pspace-laws içindeki dille, basamak dizisi $\{0, 1\}^{\mathbb{N}}$ içinde bir rastgele elemandır ve dağılımı $\mathbb{P}_A$'dır. Atışlarla ilgili her soru bu dağılımla ilgili bir sorudur ve iki model ona aynı cevabı verir.

## Bütün dizinin olayları

Sonlu bir başlangıç parçası, “ilk atış tura ve üçüncü atış yazı” gibi olayları belirler. İlgi çeken birçok olayı hiçbir başlangıç parçası belirlemez. $S_n = \xi_1 + \cdots + \xi_n$, ilk $n$ atıştaki tura sayısı olsun. Turaların sıklığının $\frac12$'ye yakınsaması olayı şudur:
$$ \Big\{ \frac{S_n}{n} \to \frac12 \Big\} = \bigcap_{k \ge 1} \bigcup_{N \ge 1} \bigcap_{n \ge N} \Big\{ \Big| \frac{S_n}{n} - \frac12 \Big| < \frac1k \Big\} . $$ {#eq:pspace-frequency-event}
İçten okuyun: her $k$ için, bir $N$'den itibaren sıklık $\frac12$'ye $\frac1k$ kadar yakın kalır. Her $\{ |S_n/n - \frac12| < \frac1k \}$ kümesi ilk $n$ atışa bağlıdır, yani silindirlerin sonlu bir birleşimidir. Sayılabilir birleşimler ve kesişimler bizi $\mathcal{F}_A$ içinde tutar. Böylece olay $\mathcal{F}_A$ içindedir ve bir olasılığı vardır. Borel 1909'da bu olasılığın $1$ olduğunu gösterdi [@borel1909] ve P1, Kısım 10.4 bunu dördüncü bir momentle ispatladı. İkili basamaklar modelinde olay, $1$ basamağının sıklığı $\frac12$ olan $x$'lerin kümesidir.

Program bu olayı belirleyemez. İstediğimiz uzunlukta bir başlangıç parçası verir ve bu parçadaki sıklık, limit hakkında kesin bir şey söylemez. Olayı kesin kılan, öbür iki modeldir. Program da teoremlerin ne söylediğini, @fig:pspace-opening içindeki (c) resminde olduğu gibi gösterir. Cildin iş bölümü budur: teoremler bir olasılık uzayında yaşar, programlar onları başlangıç parçaları üzerinde dener.

::: pitfall pit:pspace-two-expansions (Bir sayının iki açılımı)
$\frac12$ gibi bir dyadik rasyonel sayının iki ikili açılımı vardır: $0.1000\ldots$ ve $0.0111\ldots$. $D$ dönüşümü birincisini kullanır, bu yüzden tümü birlerle biten diziler $D$'nin değeri değildir. Bunun zararı yoktur. Böyle diziler sayılabilir sayıdadır; her biri, olasılıkları $2^{-n} \to 0$ olan azalan bir silindir dizisinin kesişimidir, bu yüzden hepsinin kümesinin $\mathbb{P}_A$ olasılığı $0$'dır. Açılım seçimini unutmak ise $d_n$'yi iyi tanımlı olmayan bir fonksiyon yapar.
:::

::: check chk:pspace-three-models
1. İkili basamakları $1, 0, 1$ ile başlayan $[0, 1)$ noktalarının aralığını ve uzunluğunu bulun.
2. “İkinci atış tura” olayını, $2$ uzunluğundaki silindirlerin birleşimi olarak ve ikili basamaklar modelinde aralıkların birleşimi olarak yazın.
3. İlk turanın $3$'e bölünen bir sırada gelme olasılığını bulun.
:::
