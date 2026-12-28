---
title: "Bu kitap nasıl kullanılır"
source: content/N12-spectral-theory/00-front/01-n12-how-to-use.md
source_hash: "34ed43bb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Üç operatör basit görünür ve her biri sonlu boyutlu doğrusal cebirin bir kuralını bozar.

Birincisi konum operatörüdür: $L^2(\mathbb{R})$'deki bir $f$ fonksiyonunu $x$ ile çarpın. Simetriktir, $\langle g, xf \rangle = \langle xg, f \rangle$ olur, dolayısıyla özvektörlerden oluşan bir tabanı olmalıdır. Hiç özvektörü yoktur, çünkü $xf = \lambda f$, $\lambda$ noktasından uzakta $f = 0$ olmasını zorunlu kılar. Her fonksiyon üzerinde tanımlı da değildir: $f = 1/(1 + |x|)$ için $xf$, $L^2$'de değildir.

İkincisi bir aralık üzerindeki momentumdur, yani $L^2(0, 1)$ üzerinde $-i\,du/dx$. İki ucun yakınında sıfır olan pürüzsüz fonksiyonlar üzerinde simetriktir. Bir $\theta$ sayısı için $u(1) = e^{i\theta}u(0)$ koşulunu ekleyin; özdeğerleri $k \in \mathbb{Z}$ olmak üzere $\theta + 2\pi k$ olan bir operatör elde edersiniz. $[0, 2\pi)$ aralığındaki her $\theta$ farklı bir spektrum verir ve $-i\,d/dx$ formülündeki hiçbir şey hangisinin momentum olduğunu söylemez.

Üçüncüsü hidrojen atomunun enerjisidir, yani uygun birimlerde $L^2(\mathbb{R}^3)$ üzerinde $-\Delta - 1/|x|$. Özdeğerleri $n = 1, 2, 3, \ldots$ için $-1/(4n^2)$'dir ve bunlar hidrojen spektrumunun çizgilerini verir. Spektrumunda ayrıca $[0, \infty)$ yarı doğrusunun tamamı vardır ve orada hiçbir özdeğer yoktur. Elektron ya bağlıdır ya da uçup gider.

Bu kitabın dönüm noktası bunların üçünü de açıklar. Sınırlı olsun ya da olmasın, her öz-eşlenik operatör, uygun bir $L^2$ uzayında bir çarpma operatörüdür: bu, sınırsız öz-eşlenik operatörler için spektral teoremdir. Onunla, bir operatörün $e^{-itH}$ gibi fonksiyonları anlam kazanır ve Stone teoremi, üniter operatörlerin güçlü sürekli her grubunun bu biçimde olduğunu söyler. @fig:n12-chapter-graph içindeki resim, kitabın beş kesimdeki on iki bölümünü ve bölümlerin birbirine nasıl bağlı olduğunu gösteriyor.

::: figure fig:n12-chapter-graph {fig=n12-front-chapter-graph width=0.95}
Bu kitabın on iki bölümü, kısa başlıklarıyla, beş kesimin çerçeveleri içinde. Boyalı Bölüm 1-5, dönüm noktasının ispatını içerir. Bir bölümden ötekine giden bir ok, ikinci bölümün birincisini kullandığını söyler. Bir bölüm, art arda gelen okların oluşturduğu bir yolla kendisine ulaşan her bölüme de bağlıdır. Bir bölüm, kullandığı bir bölümün çoğu zaman yalnızca birkaç kısmını kullanır; aşağıdaki okuma yolları bunu hesaba katar. Yalnızca, başka hiçbir ok yolunun vermediği oklar çizilmiştir.
:::

## Neden okunmalı

Kuantum mekaniğinde bir durum, bir Hilbert uzayının birim vektörüdür; enerji, konum ya da momentum gibi bir gözlenebilir ise öz-eşlenik bir operatördür. Bir ölçümün olası değerleri operatörün spektrumunu oluşturur ve $H$ enerjisi için zaman evrimi $e^{-itH}$'dir. Kısmi diferansiyel denklemler teorisinde aynı operatörler, bir sınır koşuluyla $-\Delta$ olarak, $-\Delta + V$ olarak ve ısı ve dalga denklemlerinin üreteçleri olarak ortaya çıkar. Bu operatörlerin hiçbiri sınırlı değildir ve N7'nin kompakt operatörler için spektral teoremi onlara uygulanmaz.

Bu kitap, onlara uygulanan teoriyi verir. Bir formülle verilen bir operatörün öz-eşlenik olup olmadığına nasıl karar verileceğini ve öz-eşlenik olmadığında ne yapılacağını gösterir. Spektral teoremi ispatlar ve onu bir operatörün fonksiyonlarını tanımlamak için kullanır. Enerjilerden operatörler kurar, özdeğerleri pertürbasyonlar altında izler ve spektrumun yerini Weyl dizileri ve min-maks ilkesiyle belirler. Son üç bölüm bütün bunları harmonik salınıcı ve hidrojen atomu için, bir davulun özdeğerleri için ve bir potansiyelin saçtığı bir parçacık için kullanır.

Kitabı bitirdiğinizde şunları yapabilirsiniz:

- bir formül ve bir tanım kümesiyle verilen bir operatörün kapalı, simetrik ya da öz-eşlenik olup olmadığına ve kapanışının öz-eşlenik olup olmadığına karar vermek ve öz-eşlenik genişlemelerini bulmak;
- sınırlı ve sınırsız öz-eşlenik operatörler için spektral teoremi hem bir izdüşüm değerli ölçüyle hem de bir çarpma operatörüyle ifade etmek ve kullanmak;
- standart örneklerde, bir $f$ Borel fonksiyonu için $f(A)$'yı ve bir vektörün spektral ölçüsünü hesaplamak;
- Stone teoremiyle güçlü sürekli üniter gruplar ile üreteçleri arasında geçiş yapmak;
- bir kuadratik formdan öz-eşlenik bir operatör, özel olarak da herhangi bir açık kümenin Dirichlet Laplasyenini kurmak;
- bir Schrödinger operatörünün öz-eşlenik olduğunu Kato ve Rellich teoremiyle ve KLMN teoremiyle ispatlamak ve yalıtılmış bir özdeğeri bir pertürbasyon altında izlemek;
- esas spektrumu Weyl dizileriyle ve Weyl teoremiyle bulmak ve özdeğerlere min-maks ilkesiyle üstten ve alttan sınır vermek;
- harmonik salınıcının ve hidrojen atomunun spektrumlarını bulmak;
- Schatten sınıflarıyla çalışmak, bağlı durumları saymak ve Weyl yasasını ısı izinden ispatlamak;
- dalga operatörlerinin var olduğunu ispatlamak ve doğru üzerindeki bir potansiyelin yansımasını ve iletimini hesaplamak.

## Bu kitap kimler için

Kitap, N8 Fourier Analizi kitabını bitirmiş, lisansüstü programın birinci yılındaki öğrenciler içindir. Bir derse katılmadan çalışan yetişkinler için de yazılmıştır. Planlanan C14 Kuantum Mekaniği, N14 Operatör Cebirleri, N47 Rastgele ve Yarı Periyodik Schrödinger Operatörleri ve T11 Otomorf Formlar ciltleri bu kitaptan başlar.

Fiziğe ihtiyacınız yok. Her fizik sözcüğü ilk geçtiği yerde açıklanır ve fizik yalnızca soruları ortaya çıkarır. Önceki kitapların şu parçalarına ihtiyacınız var.

- N8'den: Bölüm 5'in $L^1$ üzerindeki dönüşümü ve Schwartz uzayı, Bölüm 6'nın Plancherel teoremi ve Hermite fonksiyonları ve Kısım 7.4'ün teta fonksiyonu. Ayrıca Kısım 8.7'nin $H^s(\mathbb{R}^n)$ Sobolev uzayları ile Bölüm 11'in belirsizlik ilkesi ve salınıcısı. Sonra Kısım 12.2, 12.5 ve 12.6'nın ısı denklemi, çarpanları, Schrödinger denklemi ve bu denklemin dağılma sınırı. N8'in N12'ye giden yolu Kısım 7.4'ü ve Bölüm 12'yi dışarıda bırakır. Kısım 7.4'ü ve Kısım 12.1-12.3, 12.5 ve 12.6'yı da okuyun, çünkü Kısım 12.2, 12.5 ve 12.6, Kısım 12.1 ve 12.3'e dayanır.
- N7'den: Hilbert uzayları ve Lax ve Milgram teoremi (Bölüm 2) ve çarpma operatörleri ile Volterra operatörleri (Bölüm 3). Ayrıca kapalı operatörler, kapalı grafik teoremi ve düzgün sınırlılık ilkesi (Bölüm 5) ve sınırlı bir operatörün spektrumu (Bölüm 8). Sonra Fredholm operatörleri (Bölüm 9), kompakt öz-eşlenik operatörler, min-max ilkesi, Hilbert-Schmidt operatörleri, Mercer teoremi ve iz sınıfı (Bölüm 10) ve sürekli fonksiyonel hesap (Bölüm 11).
- N6'dan: integral, yakınsaklık teoremleri, Fubini teoremi, kutupsal koordinatlar ve mutlak sürekli fonksiyonlar. Ayrıca içlerindeki kompakt kümelerle birlikte $L^p$ uzayları, Lebesgue ayrışımı, Radon-Nikodym teoremi ve ölçüler için Riesz temsil teoremi.
- N5'ten: Cauchy teoremi ve Cauchy integral formülü. N3'ten: Weierstrass teoremi, Stone ve Weierstrass teoremi ve Picard ve Lindelöf teoremi.
- A2'den: normal matrisler için spektral teorem, kutupsal ayrışım ve tekil değerler ve Weyl eşitsizlikleriyle birlikte Courant ve Fischer teoremi.

Bu kitabın kapanışında A1, F1, F3, G1, N1 ve N2 ile okul ciltleri de vardır. Önce @sec:n12-are-you-ready testini çözün. Yaklaşık 60 dakika sürer. Her cevap, o beceriyi öğreten kısmı belirtir; böylece yanlış bir cevap, başlamadan önce neyi okumanız gerektiğini söyler.

## Bir bölüm nasıl ilerler

Her bölüm aynı parçalardan oluşur.

1. Bir resim ve bölümün çözdüğü bir problem. Problem çoğu zaman, açık görünen ifadenin yanlış olduğu bir operatördür.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bölümün kullandığı, bu kitabın ve önceki kitapların bölümleri.
4. Kısımlar. Her soyut ifade önce, yazabileceğiniz bir operatör üzerinde görülür: bir çarpma operatörü, bir aralık üzerindeki türev ya da Fourier dönüşümü üzerinden $-\Delta$. Sonra tanımlar, tam ispatlı teoremler ve daha fazla örnek gelir. Uzun bir ispat, sözcüklerle verilen planıyla başlar. “Dikkat” adlı bir kutu, kolayca yapılabilecek bir hatayı belirtir.
5. Algoritmalar. Her bölüm, Go dilinde programlarla algoritmalar verir. Örnekler arasında bir spektral ölçü için Lanczos süreci, Schrödinger denklemi için bölünmüş adım yöntemi, bir davulun özdeğerleri için sonlu elemanlar ve doğru üzerinde saçılma için transfer matrisleri vardır. Programlar, her bölüm için bir paket olmak üzere, kitabın kaynağındaki `examples/N12` klasöründedir ve sayılarını kesin değerlerle karşılaştıran testler içerir. Paketler, bu sırayla Bölüm 1-12 için, `unbounded`, `extensions`, `spectralmeasure`, `functionalcalculus`, `stone`, `forms`, `perturbation`, `essential`, `minmax`, `schrodinger`, `heattrace` ve `scattering` paketleridir.
6. Lean. Lean, bir ispatın her adımını kontrol eden bir bilgisayar programıdır. Kütüphanesi Mathlib'de eşlenikleriyle birlikte kısmi doğrusal dönüşümler, bir C\*-cebirinde spektrum, sürekli fonksiyonel hesap ve sonlu boyutta spektral teorem vardır. Mathlib'de sınırsız operatörler için spektral teorem yoktur, dolayısıyla bu kitabın teoremlerinin çoğu hâlâ formal bir ispat beklemektedir. Her bölümde Lean ile bir alıştırma vardır. Lean'in nasıl okunacağını F1, Kısım 1.6'dan başlayarak öğretir.
7. Her kısmın sonunda “Kendinizi sınayın”: kısa sorular; cevaplar bölümün sonundadır.
8. Notlar: fikirlerin tarihi, sonraki matematikte nereye vardıkları ve başka kitaplar.
9. Bir özet.
10. Dört basamaklı bir merdiven üzerinde alıştırmalar. Bir yıldız (★), bir kısmın doğrudan kullanımıdır. İki yıldız (★★), bir yöntem seçimi ya da iki kısmın birlikte kullanımını gerektirir. Üç yıldız (★★★) bir fikir gerektirir ve bazılarında ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir; birçoğu özgün makalelerden alınmıştır. Her alıştırmanın, bölümünün sonunda bir çözümü ya da ipucu vardır.

Birkaç teorem ispatsız verilir, çünkü ispatları başka araçlar ya da kendilerine ait bir kitap gerektirir. Komütasyon bağıntıları üzerine Stone ve von Neumann teoremi ve dalga operatörlerinin asimptotik tamlığı bunlardan ikisidir. Metin bunların her birini işaretler ve ispatının nerede bulunacağını söyler. Beş bölüm bir Bağlantı kısmıyla biter; bu kısım, bölümün kapanışın dışındaki bir kitapla nerede buluştuğunu gösterir. Kısım 2.9 N4 Adi Diferansiyel Denklemler ile, Kısım 6.9 ve 9.8 N11 Eliptik Denklemler ile, Kısım 10.10 ve 11.10 ise N9 Kısmi Diferansiyel Denklemler ile buluşur. Bu kitabın başka hiçbir kısmı bir Bağlantı kısmını kullanmaz.

## Nasıl okunmalı

Bir operatörün tanım kümesi operatörün bir parçasıdır. Aynı $-d^2/dx^2$ formülü farklı tanım kümeleri üzerinde, spektrumları farklı olan operatörler verir ve bu konudaki hataların çoğu unutulmuş bir tanım kümesinden gelir. Bir operatör hakkında bir ifade okuduğunuzda üç soru sorun.

Birincisi, tanım kümesi nedir? Metin hiçbir zaman onsuz “$-d^2/dx^2$ operatörü” yazmaz ve her örnek hangi tanım kümesini aldığını söyler.

İkincisi, ifade bir çarpma operatörü için ne söyler? Spektral teorem gereğince her öz-eşlenik operatör bir çarpma operatörüdür ve $L^2(X, \mu)$ üzerindeki $M_g$ için ifadelerin çoğu, $g$ fonksiyonu hakkında ifadelere dönüşür. İfadeyi $M_g$ için ispatlayabiliyorsanız onu genellikle anlamışsınızdır.

Üçüncüsü, bir matris için ne söyler? Kitabın birçok teoremi, sonsuz boyutta ayakta kalan doğrusal cebir teoremleridir; bazıları ise ayakta kalmaz. İşin özü çoğu zaman bu farktır.

Birkaç operatör birçok bölümde geri gelir. Her yeni teoremi onların üzerinde deneyin.

- $L^2(0, 1)$ ve $L^2(\mathbb{R})$ üzerinde $x$ ile çarpma.
- Çeşitli sınır koşullarıyla, bir aralık, bir yarı doğru ve doğru üzerinde $-i\,d/dx$ türevi.
- $\mathbb{R}^n$ üzerindeki $-\Delta$ Laplasyeni; Fourier dönüşümü onu $4\pi^2|\xi|^2$ ile çarpmaya dönüştürür.
- $-d^2/dx^2 + x^2$ harmonik salınıcısı; özdeğerleri $1, 3, 5, \ldots$'tir ve özfonksiyonları Hermite fonksiyonlarıdır.
- $-d^2/dx^2 - 2\operatorname{sech}^2 x$ potansiyel kuyusu; bir özdeğeri vardır, bu $-1$'dir, ve hiçbir enerjide yansıması yoktur.
- $L^2(\mathbb{R}^3)$ üzerindeki $-\Delta - 1/|x|$ hidrojen atomu.

## Gösterim

$\mathcal{H}$ karmaşık, ayrılabilir bir Hilbert uzayıdır ve $\langle x, y \rangle$ iç çarpımı, N7'deki gibi, $y$'ye göre doğrusal, $x$'e göre eşlenik doğrusaldır. Bir $A$ operatörü, $\mathcal{H}$'nin bir alt uzayı olan $D(A)$ tanım kümesiyle birlikte gelir; $\operatorname{ran} A$ görüntüsü, $\ker A$ çekirdeğidir. $A \subset B$, $B$'nin $A$'yı genişlettiğini söyler. $\bar{A}$ kapanış, $A^*$ eşleniktir. $T$, N7'deki gibi, sınırlı bir operatördür.

Spektrum $\sigma(A)$, rezolvent kümesi $\rho(A)$'dır. Rezolvent, N7'nin işaretiyle, $R(z) = (z - A)^{-1}$'dir. Nokta, ayrık ve esas spektrum $\sigma_p(A)$, $\sigma_d(A)$ ve $\sigma_{ess}(A)$'dır. Öz-eşlenik bir $A$'nın izdüşüm değerli ölçüsü $E$'dir, yani $A = \int \lambda \, dE(\lambda)$'dır ve bir $x$ vektörünün spektral ölçüsü $\mu_x(\Omega) = \langle x, E(\Omega)x \rangle$'tir. Üreteci $A$ olan üniter grup $U(t) = e^{itA}$'dır. Bir $H$ enerjisinin Schrödinger grubu $e^{-itH}$'dir.

$-\Delta$, onu pozitif yapan işaretle, $H^2(\mathbb{R}^n)$ üzerindeki Laplasyendir; $-\Delta_U$ ise bir $U$ açık kümesinin Dirichlet Laplasyenidir. $H_0 = -\Delta$ serbest enerji, $H = -\Delta + V$ tam enerjidir. $H$ hiçbir zaman bir Hilbert uzayı değildir; Hilbert uzayı her zaman $\mathcal{H}$'dir. Bir form $q$ ile, tanım kümesi $Q(q)$ ile gösterilir. $N(\lambda, A)$, $\operatorname{ran} E((-\infty, \lambda))$ uzayının boyutudur. $\lambda$ en çok esas spektrumun alt ucu kadar olduğunda bu, $A$'nın $\lambda$'nın altındaki özdeğerlerinin katlılıklarıyla sayılan sayısıdır. Kompakt bir operatörün tekil değerleri $s_n(A)$'dır ve $\mathcal{S}_p$ Schatten sınıfıdır.

Fourier dönüşümü, integralde $e^{-2\pi i x \cdot \xi}$ ile, N8'dekidir, dolayısıyla $-\Delta$, $4\pi^2|\xi|^2$ ile çarpmadır. N8'in salınıcısı $-d^2/dx^2 + 4\pi^2x^2$'dir; bu kitap $-d^2/dx^2 + x^2$'yi kullanır ve ölçek değişikliğini Kısım 10.2 verir. “N7, Kısım 10.3” gibi bir gönderme N7'nin bir kısmını gösterir.

## Beş kesim

Bölüm 1 ve 2'den oluşan Kesim I, sınırlı olmayan operatörler hakkındadır. Bölüm 1 tanım kümesi olan operatörleri, kapalı ve kapatılabilir operatörleri ve bunların boş ya da $\mathbb{C}$'nin tamamı olabilen spektrumunu tanımlar. Bölüm 2 eşleniği ve öz-eşlenikliği tanımlar, buna karar veren ölçütleri verir ve simetrik bir operatörün bütün öz-eşlenik genişlemelerini von Neumann'ın eksiklik indeksleriyle bulur. Bu bölüm, bir yarı doğru üzerindeki operatörler için Weyl alternatifiyle biter.

Bölüm 3-5'ten oluşan Kesim II, dönüm noktasını ispatlar. Bölüm 3, sınırlı öz-eşlenik operatörler için spektral teoremi izdüşüm değerli ölçülerle ve çarpma biçimiyle ispatlar ve spektrumu üç türe ayırır. Bölüm 4 onu Cayley dönüşümü üzerinden sınırsız operatörlere genişletir. Bölüm 5 fonksiyonel hesabı kurar, Stone teoremini ispatlar, $e^{-itH}$'nin uzun zamandaki davranışını Wiener teoremi ve RAGE teoremiyle inceler ve Trotter çarpım formülünü ispatlar.

Bölüm 6 ve 7'den oluşan Kesim III, operatörler kurar ve onları pertürbe eder. Bölüm 6, Friedrichs genişlemesi ve herhangi bir açık kümenin Dirichlet Laplasyeniyle, kuadratik formlardan öz-eşlenik operatörler kurar. Bölüm 7, Kato ve Rellich teoremini hidrojen atomu için Kato teoremiyle birlikte, KLMN teoremini de Hardy eşitsizliğiyle birlikte ispatlar. Yalıtılmış özdeğerleri Riesz izdüşümleriyle ve analitik pertürbasyonlar boyunca izler ve rezolvent anlamında yakınsamayla biter.

Bölüm 8 ve 9'dan oluşan Kesim IV, spektrumun yerini belirler. Bölüm 8 ayrık spektrumu esas spektrumdan ayırır, kompakt pertürbasyonların esas spektrumu değiştirmediğini söyleyen Weyl teoremini ispatlar, Fredholm operatörleriyle buluşur ve periyodik operatörlerin bantlarını bulur. Bölüm 9 min-maks ilkesini ispatlar ve onu Dirichlet-Neumann kıskacı için, üstten ve alttan sınırlar için ve bağlı durumları saymak için kullanır.

Bölüm 10-12'den oluşan Kesim V teoriyi uygular. Bölüm 10 harmonik salınıcıyı ve hidrojen atomunu çözer. Bölüm 11 Schatten sınıflarını ve izi geliştirir, Birman-Schwinger ilkesini ispatlar ve Dirichlet Laplasyeninin özdeğerleri için Weyl yasasını ısı izinden ispatlar. Bölüm 12 dalga operatörlerini tanımlar, kısa menzilli potansiyeller için var olduklarını ispatlar, doğru üzerinde saçılmayı hesaplar ve rezonanslarla buluşur.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Aşağıdaki yollar daha kısadır. Her yol, kısımlarının kullandığı her kısmı içerir ve @fig:n12-chapter-graph resmini çizen program bunu kısım kısım kontrol eder. Bazı örnekler sonraki bir sonucu önceden alıntılar ve bunu söyler; örneğin Kısım 5.6'daki, tek bir bağlı durumu olan kuyu örneği Bölüm 12'nin iki olgusunu alıntılar. Böyle bir alıntı, bir kullanım sayılmaz. Bir yoldaki bütün bir bölüm, o bölümün Bağlantı kısmını içermez; bu kısmı ekleyebilir ya da atlayabilirsiniz.

- Dönüm noktası: Bölüm 1, Kısım 2.1-2.5 ve 3.1-3.7, Bölüm 4 ile Kısım 5.1-5.4.
- Planlanan C14 Kuantum Mekaniği cildine giden yol: Bölüm 1-5, 7, 8, 10 ve 12. Öteki bölümlerden Kısım 6.1-6.5, 9.1-9.3 ve 9.6.
- Planlanan N14 Operatör Cebirleri cildine giden yol: Bölüm 1-3 ile Kısım 4.1-4.7 ve 5.1-5.4.
- Planlanan N47 Rastgele ve Yarı Periyodik Schrödinger Operatörleri cildine giden yol: Bölüm 1-5, 7 ve 8. Öteki bölümlerden Kısım 6.1-6.5, 9.1-9.3 ve 11.1-11.5.
- Planlanan T11 Otomorf Formlar cildine giden yol: Bölüm 1-4. Öteki bölümlerden Kısım 5.1-5.3, 5.6, 6.1-6.7, 7.1-7.7, 7.9, 8.1-8.6, 9.1-9.4, 11.1-11.3, 11.6 ve 11.7.
- Planlanan C10 Sayısal KDD ve N32 Doğrusal Olmayan Eliptik ve Parabolik Düzenlilik ciltlerine giden yol: Bölüm 1, 4 ve 6. Öteki bölümlerden Kısım 2.1-2.6, 3.1-3.7, 5.1-5.3, 5.6, 7.1-7.7, 7.9, 8.1-8.6, 9.1-9.5 ve 9.7.
- Bir dönemlik ders: Bölüm 1-6 ile Kısım 7.1-7.4 ve 8.1-8.5. Bölüm 9'un min-maks ilkesi, Bölüm 7 ve 8'in daha fazlasını gerektirir, çünkü Kısım 9.1, Kısım 7.9'da hesaplanan özdeğerlerden ve Kısım 8.6'nın hapsedici potansiyellerinden başlar.
