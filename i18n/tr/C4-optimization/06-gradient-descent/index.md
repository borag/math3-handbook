---
title: Gradyan inişi ve hızları
source: content/C4-optimization/06-gradient-descent/index.md
source_hash: "dcecd2bc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1847'de A. Cauchy kuyruklu yıldızların yörüngelerini hesaplamak istedi; bu iş büyük denklem sistemlerine yol açtı. Sistemi, bir kareler toplamını sıfıra eşitleme problemi olarak yazdı. Sonra bir tahminden, toplamın en hızlı düştüğü yöne, yani negatif gradyana doğru ilerlemeyi önerdi [@cauchy1847]. Bu yönteme gradyan inişi denir. Her adım ucuzdur; bu bölümün sorusu, yöntemin kaç adıma ihtiyaç duyduğudur.

Küçük bir örnek güçlüğü gösterir. Şu vadiyi alın:
$$ f(x, y) = \frac12 \left( x^2 + \kappa y^2 \right) , \qquad \kappa \ge 1 , $$ {#eq:gdes-valley}
Bu fonksiyonun minimum değeri $0$'dır ve orijinde alınır. $\kappa = 10$ için düzey eğrileri, genişliği yüksekliğinin yaklaşık üç katı olan elipslerdir. $(10, 1)$ noktasından başlayın ve her adımda negatif gradyan $-(x, 10 y)$ boyunca, o doğru üzerindeki en alçak noktaya gidin. İlk adımın adım uzunluğu $\frac2{11}$'dir ve adım $\frac9{11}(10, -1)$ noktasında biter. Sonraki her adım aynısını yapar, bu yüzden noktalar $(\frac9{11})^k (10, (-1)^k)$ olur ve değer her adımda $\frac{81}{121}$ çarpanıyla düşer. @fig:gdes-opening içindeki resim zikzakı gösterir. Uygun doğru boyunca tek bir adım minimuma ulaşacak olsa da yöntem $f$'yi $10^{-3}$'ün altına indirmek için $28$ adıma ihtiyaç duyar.

::: figure fig:gdes-opening {fig=c4-gdes-opening width=1}
@eq:gdes-valley vadisinde, $\kappa = 10$ ve $x_0 = (10, 1)$ için kesin doğru aramasıyla gradyan inişi, gerçek oranlarla çizilmiştir. Yinelemeler $x_k = (\frac9{11})^k (10, (-1)^k)$ noktalarıdır ve her biri bir sonraki daha küçük düzey eğrisi üzerindedir. Her adım kendinden önceki adıma ortogonaldir. $f(x_k) = 55 (\frac{81}{121})^k$ değeri ilk kez $k = 28$ için $10^{-3}$'ün altına düşer.
:::

Gradyan vadi boyunca değil, vadinin enine doğru yönelir. En büyük eğriliğin en küçük eğriliğe oranı $\kappa$ hızı belirler ve bu bölümdeki her hızda yer alır. Gradyanı Lipschitz olan dışbükey bir fonksiyon için hata $1/k$ gibi düşer. Fonksiyon aynı zamanda kuvvetli dışbükeyse hata her adımda $1 - 1/\kappa$ civarında sabit bir çarpanla düşer. Bu bölüm, bu hızları Bölüm 2'deki eşitsizliklerle ispatlar ve adım uzunluğu seçiminin onları bir sabit çarpandan fazla değiştirmediğini gösterir.

@sec:gdes-descent iniş yönlerini ve adım uzunluklarını tanımlar ve tek bir adımdaki azalmayı ispatlar. @sec:gdes-convex dışbükey fonksiyonlar için $1/k$ hızını ve dışbükey olmayan fonksiyonların gradyanı için bir hızı ispatlar. @sec:gdes-strong kuvvetli dışbükeylik altında doğrusal hızı ispatlar ve en iyi sabit adımı bulur. @sec:gdes-least-squares yöntemi en küçük kareler problemine uygular; orada yöntem Landweber yinelemesidir ve erken durdurma çözümü düzenlileştirir. @sec:gdes-line-search adımı kesin doğru aramasıyla ve Armijo koşuluyla geri izlemeyle seçer. @sec:gdes-projected kısıtları izdüşümlü gradyan yöntemi ve Frank-Wolfe yöntemiyle ele alır. @sec:gdes-practice durdurma kurallarını, ölçeklemeyi, yuvarlama hatalarını ve koordinat inişini tartışır. @sec:gdes-link-c1 gradyan inişini C1 ve C3'teki en dik iniş yöntemi ve eşlenik gradyan yöntemiyle ilişkilendirir.

Programlar `examples/C4/gradient/` içindedir. Her şekil, sayılarını kontrol eden `figs/C4/` içindeki bir programla çizilmiştir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- gradyan inişini sabit adımla, kesin doğru aramasıyla ve geri izlemeyle yazmak ve her adımın maliyetini söylemek;
- tek bir adımdaki azalmayı iniş lemmasından ispatlamak ve değeri düşüren sabit adımların aralığını vermek;
- dışbükey $L$-pürüzsüz fonksiyonlar için $L \lVert x_0 - x^* \rVert^2 / (2k)$ hızını ve kuvvetli dışbükeylik altında $(1 - \mu/L)^k$ doğrusal hızını ispatlamak;
- en iyi sabit adım $2/(\mu + L)$ değerini bulmak ve adım sayısını koşul sayısından kestirmek;
- kötü koşullu bir en küçük kareler probleminde gradyan inişinin yarı yakınsamasını açıklamak ve erken durdurmayı kullanmak;
- Armijo koşulunu ifade etmek ve geri izlemenin hızları koruduğunu ispatlamak;
- izdüşümlü gradyan yöntemini ve Frank-Wolfe yöntemini basit kümelerde çalıştırmak ve hızlarını ifade etmek;
- bir durdurma kuralı seçmek ve yuvarlama hatalarının bir büzülme üzerindeki etkisini sınırlamak;
- gradyan inişini Richardson yinelemesi, en dik iniş ve eşlenik gradyanlarla ilişkilendirmek.

## Ön koşullar

Bölüm 2'deki şu konuları bilmeniz gerekir: $L$-pürüzsüz fonksiyonlar (@def:cvxf-l-smooth), kuvvetli dışbükey fonksiyonlar (@def:cvxf-strongly-convex), birinci mertebe koşulu (@thm:cvxf-first-order) ve iniş lemması (@thm:cvxf-descent-lemma) ile onun sonuçları olan @eq:cvxf-sufficient-decrease ve @eq:cvxf-pl. Bölüm 1'deki kapalı dışbükey kümeye izdüşümü (@thm:cvxs-projection) ve Bölüm 3'teki varyasyonel eşitsizliği (@thm:kkt-variational) bilmeniz gerekir. N2'den gradyan inişini (@alg:gradient-descent), N3'ten büzülme dönüşümü teoremini (@thm:cmap-banach) bilmeniz gerekir. C1'den tekil değer ayrışımını (@thm:svd) ve en dik iniş yöntemini (@thm:itm-descent-rate) bilmeniz gerekir.
