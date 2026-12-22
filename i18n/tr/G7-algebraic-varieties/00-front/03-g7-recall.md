---
title: "G7'nin A7'den ve önceki ciltlerden hatırlattıkları"
source: content/G7-algebraic-varieties/00-front/03-g7-recall.md
source_hash: "cc23c2c8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kitap, A7'nin, G1'in ve kapanışının geri kalanının ispatladıklarını yeniden ispatlamaz. Bu sayfa kitabın hatırlattıklarını, her düşünce grubu için kısa bir paragrafla ve bölümlerin onları ilk kullandığı sırayla listeler. Her paragraf önceki ciltlerin etiketlerini verir, dolayısıyla tanımın ya da teoremin kendisini açabilirsiniz. Birçok bölümde geri gelen varyeteler @sec:g7-how-to-use kısmındadır.

## Bölüm 1'den itibaren kullanılanlar

**Sıfırlar ve idealler.** A4, bir $S$ polinomlar kümesinin $V(S)$ sıfır kümesini, afin varyeteleri ve bir noktalar kümesinin $I(X)$ idealini tanımladı (@def:noeth-variety). Afin varyetelerin sonlu birleşimleri ve kesişimleri afin varyetelerdir (@prop:noeth-variety-operations). Bir cisim üzerindeki polinom halkası Noether halkasıdır (@cor:noeth-polynomials). Demek ki sonlu sayıda denklem her zaman yeter ve afin varyetelerin azalan bir zinciri durur (@prop:noeth-varieties-stop).

**Nullstellensatz.** $k$ cebirsel kapalı olsun. Bir $f$ polinomu bir $J$ idealinin her ortak sıfırında sıfır oluyorsa $f$'nin bir kuvveti $J$'dedir (@thm:nlst-strong). Demek ki afin varyeteler radikal ideallere, indirgenemez olanlar asal ideallere, noktalar ise maksimal ideallere karşılık gelir (@prop:nlst-varieties). $X$'in koordinat halkası $k[x_1, \dots, x_n]/I(X)$'tir (@def:nlst-coordinate-ring). Her bölüm bu sözlüğü kullanır.

**İndirgenemez uzaylar.** Bir uzay, boş olmadığında ve daha küçük iki kapalı alt kümenin birleşimi olmadığında indirgenemezdir (@def:prsp-irreducible). Bir Noether uzayı sonlu sayıda indirgenemez bileşenin birleşimidir (@thm:prsp-components). A7 bunu bir Noether halkasının asal spektrumuna uyguladı (@def:prsp-spectrum), Bölüm 1 ise $k^n$'deki noktalar kümeleri için kullanır.

**Tek türlü çarpanlara ayırma ve idealler.** Bir cisim üzerinde herhangi sayıda değişkenli bir polinom halkası bir tek türlü çarpanlama bölgesidir (@cor:pring-z-ufd) ve Gauss lemması, bir halka üzerindeki çarpanlarla onun kesirler cismi üzerindeki çarpanları ilişkilendirir (@thm:pring-gauss-lemma, @lem:pring-divides-primitive). İkişer ikişer aralarında asal idealler için Çin kalan teoremi bir bölüm halkasını bir çarpım olarak yazar (@thm:rcrt-crt). Bölüm 1 ve 7 çarpanları düzlem eğrileri için, Bölüm 8 ve 12 ise halkaların çarpımını kullanır.

**Yerelleştirme.** $A_f$ halkası $a/f^n$ kesirlerini içerir (@def:lclz-away), $A_{\mathfrak{p}}$ ise $s \notin \mathfrak{p}$ olan $a/s$ kesirlerini içerir (@def:lclz-at-prime). $A$'dan çıkan ve paydaları tersinir elemanlara gönderen bir dönüşüm, kesirlere yalnız bir biçimde genişler (@thm:lclz-universal). Bölüm 1, $A_f$'yi $f \neq 0$ olan açık küme üzerindeki fonksiyonlar olarak, Bölüm 3 ise $A_{\mathfrak{p}}$'yi bir noktanın yakınındaki fonksiyonlar olarak okur. Bir modülün $0$ olduğunu ya da bir dizinin tam olduğunu test etmek için maksimal ideallere bakmak yeter (@prop:lclz-exact-local).

**Cebirlerin tensör çarpımları.** İki tabanın $e_i \otimes f_j$ tensörleri tensör çarpımının bir tabanını oluşturur (@thm:tnsm-free) ve iki cebirin tensör çarpımı bir cebirdir (@thm:tnsm-algebra). Bölüm 1 bu halkayı iki varyetenin çarpımı için kullanır.

**Resültant.** Tek değişkenli iki polinomun resültantı ancak ve ancak daha büyük bir cisimde ortak bir kökleri varsa $0$'dır (@def:splf-resultant). Bölüm 1, 3 ve 7 onu iki denklemden bir bilinmeyeni yok etmek için kullanır.

## Bölüm 2'den itibaren kullanılanlar

**Kuadratik formlar.** Cisimde $2 \neq 0$ olduğunda bir kuadratik form, simetrik bir çift doğrusal formla aynı şeydir (@thm:form-polarization) ve uygun bir tabanda karelerin katlarının bir toplamıdır (@thm:form-orthogonal-basis). Bölüm 2 projektif uzayın kuadriklerini bununla sınıflandırır.

## Bölüm 3'ten itibaren kullanılanlar

**Lüroth teoremi.** $K$ ile $K(t)$ arasındaki, $K$'den büyük her cisim, bir $u$ elemanı için $K(u)$'dur (@thm:aclo-luroth). Bölüm 3 bunu, bir parametreyle verilen eğriler üzerine bir önerme olarak okur.

## Bölüm 4'ten itibaren kullanılanlar

**Tam genişlemeler.** Tam elemanlar bir halka oluşturur ve bir tam genişlemenin tam genişlemesi tamdır (@prop:intx-tower). Üstte bulunma, $A$'nın her $\mathfrak{p}$ asalının, bir $B$ tam genişlemesinin bir $\mathfrak{q}$ asalı için $\mathfrak{q} \cap A$ olduğunu söyler (@thm:intx-lying-over) ve $A$ ile $B$'nin boyutu aynıdır (@cor:intx-dimension). Bölüm 4 bunu sonlu morfizmaların geometrisi olarak okur.

**Boyut.** Sonsuz bir cisim üzerinde Noether normalleştirmesi, sıfırdan farklı bir afin cebiri bir polinom halkası üzerinde sonlu kılar (@thm:nlst-noether-normalization). Bir afin bölgenin Krull boyutu, kesirler cisminin aşkınlık derecesidir (@thm:nlst-dimension) ve bu derece aşkınlık tabanına bağlı değildir (@thm:aclo-degree-invariant). Bir afin bölgede bir asalın yüksekliği ile bölüm halkasının boyutunun toplamı halkanın boyutudur (@prop:nlst-catenary). Krull teoremi gereğince bir Noether halkasında $n$ eleman üzerinde minimal olan bir asalın yüksekliği en çok $n$'dir (@thm:kpit-height).

**Ayrılabilir genişlemeler.** Karakteristiği 0 olan her cisim ve her sonlu cisim mükemmeldir (@thm:sepn-perfect-fields); cebirsel kapalı bir cisim de mükemmeldir. Sonlu ayrılabilir bir genişlemenin bir ilkel elemanı vardır (@thm:sepn-primitive-element). Bölüm 4 bununla, verilen bir varyeteye birasyonel olan bir hiperyüzey bulur, Bölüm 8 ise onu eğriler için kullanır. $K$'nin sonlu ayrılabilir bir genişlemesi üzerinde ayrılabilir olan bir eleman $K$ üzerinde ayrılabilirdir (@cor:sepn-separable-tower); bunu Bölüm 4 ve 12 kullanır.

**Nakayama lemması.** $M$, maksimal ideali $\mathfrak{m}$ olan bir yerel halka üzerinde sonlu üreteçli bir modül olsun. $\mathfrak{m}M = M$ ise $M = 0$'dır (@thm:jrad-nakayama). Bölüm 4-8 ve 12 bunu kullanır.

## Bölüm 5'ten itibaren kullanılanlar

**Düzenli yerel halkalar.** Bir yerel Noether halkasının gömme boyutu $\dim_k \mathfrak{m}/\mathfrak{m}^2$'dir (@def:rlr-edim) ve en az halkanın boyutu kadardır (@prop:rlr-dim-edim). İkisi eşit olduğunda halka düzenlidir (@def:rlr-regular-local). O zaman bir tamlık bölgesidir (@thm:rlr-domain) ve $\mathfrak{m}$'nin bir düzenli parametre sistemi vardır (@def:rlr-regular-parameters). $\mathfrak{m}$'nin tek bir $f \neq 0$ elemanına göre bölüm halkası, ancak ve ancak $f \notin \mathfrak{m}^2$ ise yine düzenlidir (@cor:rlr-hypersurface). Bölüm 5 bunların pürüzsüz noktalardaki yerel halkalar olduğunu gösterir. $\mathfrak{m}$'nin bütün kuvvetlerinin kesişiminin $0$ olduğunu da kullanır (@thm:acmp-krull-intersection).

## Bölüm 6'dan itibaren kullanılanlar

**Ayrık değerleme halkaları.** Boyutu 1 olan bir yerel Noether halkası ancak ve ancak bir ayrık değerleme halkasıysa düzenlidir (@prop:rlr-dimension-one). Maksimal idealinin tek bir $\pi$ üreteci, bir yerel üreteci vardır (@def:dede-uniformizer) ve sıfırdan farklı her eleman, $u$ tersinir bir eleman olmak üzere $u\pi^n$'dir (@lem:dede-powers). Bölüm 6 bir eğri üzerindeki sıfırların ve kutupların mertebelerini bununla verir, Bölüm 8 ise bu mertebelerden bölenler kurar.

**Kuvvet serileri.** Bir polinom halkasının orijindeki tamlaması, formal kuvvet serileri halkasıdır (@prop:acmp-power-series). Hensel lemması, basit bir kökü kalan sınıfı cisminden tam bir yerel halkaya kaldırır (@prop:acmp-hensel). Bölüm 6 ikisini de bir eğrinin çift katlı bir noktasını basit bir biçime getirmek için kullanır.

## Bölüm 7'den itibaren kullanılanlar

**Uzunluk ve Artin halkaları.** Bir modülün uzunluğu, bir bileşim serisinin uzunluğudur (@def:flen-length) ve kısa tam diziler üzerinde toplamsaldır (@thm:flen-length-additive). Bir cisim üzerinde sonlu boyutlu bir cebir bir Artin halkasıdır (@prop:nart-finite-algebra) ve bir Artin halkası, yerel Artin halkalarının bir çarpımıdır (@thm:nart-structure). Bölüm 7 iki eğrinin bir noktadaki kesişimini böyle bir boyutla ölçer.

**Hilbert polinomları.** Bir polinom halkası üzerinde sonlu üreteçli dereceli bir modül için, büyük dereceli parçaların boyutları bir polinomun değerleridir (@thm:hsam-hilbert). Bölüm 7 bir projektif varyetenin derecesini bundan okur.

## Bölüm 8'den itibaren kullanılanlar

**Dedekind bölgeleri.** Bir Noether tamlık bölgesi ancak ve ancak sıfırdan farklı her asaldaki yerelleştirmesi bir ayrık değerleme halkasıysa bir Dedekind bölgesidir (@prop:dede-local). Sıfırdan farklı her ideal yalnız bir biçimde asalların bir çarpımıdır (@thm:dede-factorization). Kesirler cisminin sonlu ayrılabilir bir genişlemesinde tam kapanış yine bir Dedekind bölgesidir (@prop:dede-closure). Bir esas ideal bölgesi üzerinde sonlu üreteçli, burulmasız bir modül serbesttir (@cor:snf-torsion-free). Bölüm 8 bu olguları pürüzsüz bir eğri üzerindeki fonksiyonlar için kullanır.

**Tam kapanış.** Bir tamlık bölgesinin kesirler cismindeki tam kapanışı yerelleştirmeyle değişmelidir (@prop:intx-normal-local). Tam kapalı bir Noether tamlık bölgesinin, kesirler cisminin sonlu ayrılabilir bir genişlemesindeki tam kapanışı sonlu bir modüldür (@thm:intx-finite-closure). Bir tek türlü çarpanlama bölgesi tam kapalıdır (@prop:intx-ufd-normal). Boyutu 1 olan bir yerel Noether tamlık bölgesi ancak ve ancak bir ayrık değerleme halkasıysa tam kapalıdır (@thm:dede-dvr). Bölüm 8 bir eğrinin pürüzsüz modelini tam kapanışla kurar, Bölüm 9 onu tekil noktaların patlatılmasıyla karşılaştırır, Bölüm 12 ise onu bir varyete yapar.

## Bölüm 10'dan itibaren kullanılanlar

**Dış kuvvetler ve Plücker koordinatları.** Boyutu $r$ olan bir alt uzay, sıfırdan farklı bir çarpan farkıyla, ayrışabilir bir $r$-vektör verir (@prop:wedge-subspace). Onun koordinatları Plücker koordinatlarıdır (@def:wedge-decomposable) ve $r = 2$ için Plücker bağıntıları hangi 2-vektörlerin ayrışabilir olduğuna karar verir (@thm:wedge-decomposable). Bölüm 10 Grassmann varyetesini bunlardan kurar ve onunla yüzeyler üzerindeki doğruları bulur, Bölüm 11 ise bu doğrulardan başlar.
