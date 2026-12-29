---
title: "Sayısal yöntemler: Nyström ayrıklaştırması ve hızlı çokkutup yöntemleri"
source: content/N24-integral-equations/12-numerical-methods/index.md
source_hash: "dc97721a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Çözümünü yazabildiğimiz integral denklemi azdır. Bir bilgisayar yalnızca toplamlara ihtiyaç duyar. Bir kural integralin yerine $n$ nokta üzerinden bir toplam koyarsa integral denklemi $n$ doğrusal denkleme dönüşür ve bunları her bilgisayar çözebilir. Bunu Bölüm 1'de lambalar için, Bölüm 2'de determinant için ve Bölüm 5'te bir elipsin içindeki bir potansiyel için yaptık. Her defasında sonuçları yazdırdık ve onlara güvendik.

Bu bölüm bu güvenin ne zaman yerinde olduğunu söyler. Toplamlar yöntemi, onu 1930'da anlatan E. J. Nyström'ün adını taşır [@nystrom1930]. İlk sürprizi, toplamların, en iyi kurallar için bile, integral operatörüne normda yakınsamamasıdır. Çözümler yine de yakınsar. Kısım 3 bunu doğru yapan özelliği, Kısım 4-6 da hızı bulur. Kapalı bir eğri üzerinde pürüzsüz veriler için hata, $\frac1n$'nin her kuvvetinden daha hızlı azalır. İlk resim, 32 eşit adımdan üç basamak, beş noktadan ise dokuz basamak gösterir.

Sonra neyin ters gidebileceğine bakarız. Çekirdekte bir logaritma varsa ağırlıkların bunu bilmesi gerekir. Potansiyeli eğrinin yakınında istersek toplamın görmediği bir tepe vardır. $n$ büyükse matris yoğundur ve bir çözücünün her adımı $n^2$ işleme mal olur. Son sorunun cevabı, V. Rokhlin ile L. Greengard'ın hızlı çokkutup yöntemidir [@rokhlin1985; @greengardrokhlin1987]. Bu yöntem $N$ yükün potansiyellerini, bütün yüklerin yerlerinde, $N$ gibi büyüyen bir sürede toplar.

Bu bölümün her tablosu iki Go paketinden, `examples/N24/nystrom` ve `examples/N24/multipole` paketlerinden, gelir. İspatlar hataların büyüklüğünü verir, tablolar da bu büyüklüklerin doğru olduğunu gösterir.

::: figure fig:nyst-errors {fig=n24-nyst-errors width=0.72}
@sec:nyst-opening kısmındaki yöntemin $[0, 1]$ üzerindeki en büyük hatası, yamuk kuralı, Simpson kuralı ve Gauss kuralları için, düğüm sayısına karşı. Düşey ölçek logaritmiktir. Gauss kuralları yedi düğümle bilgisayarın sayılarının doğruluğuna ulaşır.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- ikinci tür bir integral denklemini bir doğrusal sisteme dönüştürmek ve çözümü düğümlerin arasında bulmak;
- yaklaşık operatörlerin neden normda yakınsamadığını ve çözümlerin neden yine de yakınsadığını açıklamak;
- hatayı, çözümler ve determinantlar için, çekirdeğin pürüzsüzlüğünden ve kuraldan öngörmek;
- kapalı bir eğri üzerindeki düğüm sayısını, karmaşık düzlemdeki bir şeridin genişliğinden seçmek;
- çekirdeğinde logaritma olan bir denklemi, birinci tür Symm denklemini de, çözmek;
- zayıf bir tekilliği çarpım integrasyonuyla ve dereceli bir ağla ele almak;
- bir potansiyeli eğriye yakın bir noktada hesaplamak;
- çokkutup açılımlarını ve yerel açılımları hata sınırlarıyla yazmak ve hızlı yöntemin neden yaklaşık $N$ işlem gerektirdiğini söylemek;
- Nyström yöntemini izdüşüm yöntemleriyle karşılaştırmak ve yinelemeli çözücülerin ikinci tür denklemler için neden az adıma ihtiyaç duyduğunu söylemek.

## Ön koşullar

Bu ciltten sürekli çekirdekler için Fredholm alternatifi ve serisiyle birlikte determinant gerekir (@sec:fdet-alternative, @sec:fdet-series). @sec:nyst-periodic, @sec:nyst-logarithm ve @sec:nyst-close kısımları çift tabaka potansiyelini ve Bölüm 5'in elipsini kullanır (@sec:layr-double, @sec:layr-dirichlet). @sec:nyst-close kısmı ayrıca 1 yoğunluğunun potansiyelini (@lem:layr-gauss) ve Bölüm 6'nın iki programını (@alg:plem-near, @alg:plem-singular) gerektirir. @sec:nyst-logarithm kısmı ayrıca kapalı bir eğri üzerindeki Symm denklemini (@sec:siec-logarithm) ve @sec:volt-weak kısmındaki zayıf tekilliği olan denklemleri kullanır. @sec:nyst-method, @sec:nyst-convergence ve @sec:nyst-rates kısımlarını Bölüm 2'den sonra okuyabilirsiniz.

N1'den hatalarıyla birlikte yamuk kuralı ve Simpson kuralı gerekir (@thm:trapezoidal-error, @thm:simpson-error, @prop:num-trapezoid-expansion). N3'ten Arzelà-Ascoli teoremi (@thm:asc-arzela-ascoli) ve Neumann serisi (@prop:cmap-neumann) gerekir. N5'ten Cauchy formülü, Morera teoremi (@thm:cif-morera) ile Taylor ve Laurent serileri (@thm:laur-laurent) gerekir. N7'den Banach-Steinhaus teoremi (@thm:omap-banach-steinhaus), Pólya'nın kuadratür üzerine teoremi (@prop:omap-quadrature) ve Fredholm alternatifi (@thm:fred-alternative) gerekir. @sec:nyst-projection kısmı ayrıca Riesz teorisini ve kompakt bir operatörün spektrumunu (@thm:fred-riesz, @thm:fred-spectrum), sıfır uzayları ve görüntüler zincirlerini (@prop:fred-chains, @exr:fred-riesz1918) ve Gelfand formülünü (@thm:sptr-gelfand) gerektirir.

Bir fonksiyonun $\lVert \cdot \rVert$ normu maksimum normudur, bir operatörün normu da buna karşılık gelen normdur. Bir *kural*, gerçek ağırlıklı, farklı düğümlerden oluşan sonlu bir listedir. Kısım 5-7'de kapalı bir eğri üzerindeki bir fonksiyon, $t$ parametresinin $2\pi$ periyotlu bir fonksiyonudur. $n$ harfi düğümleri ya da adımları sayar; $N$, bir eğri üzerindeki düğümlerin sayısı ya da yüklerin sayısıdır.
