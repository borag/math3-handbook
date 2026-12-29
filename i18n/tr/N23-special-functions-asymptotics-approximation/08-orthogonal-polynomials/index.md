---
title: Ortogonal polinomlar
source: content/N23-special-functions-asymptotics-approximation/08-orthogonal-polynomials/index.md
source_hash: "b4229237"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir program, pürüzsüz bir fonksiyonun $[-1, 1]$ üzerindeki integralini fonksiyonun beş değeriyle ve dokuz doğru basamakla hesaplayabilir. Bu beş nokta bir polinomun sıfırlarıdır. Aynı polinomlar, bir fizikçi bir yükün potansiyelini açtığında ve bir kimyacı bir atomdaki bir elektronu betimlediğinde ortaya çıkar. @fig:opol-simpson, ilginç olan en küçük durumu üç noktayla gösteriyor.

Bu bölüm, doğru üzerindeki pozitif bir ölçüyle başlar. Momentleri sonluysa Gram-Schmidt yöntemi, birbirine ortogonal olan bir polinom dizisi verir. Bütün teoriyi üç olgu taşır. Polinomlar üç terimli bir indirgeme bağıntısını sağlar. Sıfırları gerçek ve basittir ve iç içe geçer. Sıfırlar ve Christoffel'in $\lambda_n(x)$ sayıları, en iyi integral kuralının düğümleri ve ağırlıklarıdır.

İndirgeme bağıntısı, üç köşegenli simetrik bir matristir. Demek ki bölüm, bir ölçüden bir matrise giden ve geri dönen yolla da ilgilidir. Böyle her matris, toplam kütlesi 1 olan bir ölçüden gelir; girdileri sınırlıysa yalnızca bir ölçüden gelir. Sınırsız girdiler için iki farklı ölçünün momentleri aynı olabilir.

İkinci yarı Jacobi, Gegenbauer, Laguerre ve Hermite ailelerini ele alır. Onlarda her şey için açık formüller vardır: türevler, diferansiyel denklemler, normlar ve üreteç fonksiyonları. Sonunda, bu polinomların büyük bir derece için nasıl göründüğünü ve bir programın onların sıfırlarını nasıl hesapladığını soruyoruz.

::: figure fig:opol-simpson {fig=n23-opol-simpson width=1}
(a) $e^x$ fonksiyonu, Simpson kuralının düğümleri (kareler) ve $0$ ile $\pm \sqrt{3/5}$ düğümleri (noktalar). (b) Çift $m$ için, $x^m$'nin $[-1, 1]$ üzerindeki integrallerinde iki kuralın hataları. Simpson kuralı 3. dereceye kadar, öteki kural 5. dereceye kadar doğrudur.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir ölçünün ortonormal polinomlarını ve onların indirgeme bağıntısını bulmak;
- Christoffel-Darboux formülünü kullanmak ve Christoffel fonksiyonunun neyi ölçtüğünü açıklamak;
- sıfırların gerçek ve basit olduğunu ve iç içe geçtiğini ispatlamak;
- bir ölçünün Gauss kuralını kurmak ve hatasını sınırlamak;
- bir indirgeme bağıntısından ölçüsüne geri dönmek ve momentleri aynı olan iki farklı ölçü vermek;
- birçok durumda polinomların $L^2(\mu)$ içinde tam olup olmadığına karar vermek;
- klasik bir ailenin Rodrigues formülünü, diferansiyel denklemini, normunu ve üreteç fonksiyonunu türetmek;
- büyük bir derece için Legendre polinomlarını, aralığın içinde ve uçlarının yakınında, betimlemek;
- düğümleri ve ağırlıkları bir matristen hesaplamak ve polinomun katsayılarının neden kötü bir başlangıç olduğunu söylemek.

## Ön koşullar

N1'den Rolle teoremi (@thm:rolle), Weierstrass teoremi (@thm:weierstrass-approximation) ve Gauss integrali (@thm:gaussian-integral) gerekir. N3'ten bir köşegen dizisinin seçimi (@prop:asc-diagonal) ve [[chebyshev-polynomial|Chebyshev polinomları]] gerekir. N4'ten Legendre polinomları (@def:frob-legendre-poly, @thm:frob-legendre-orthogonal), Sturm karşılaştırma teoremi (@thm:strm-comparison) ve Bessel fonksiyonlarının serisi (@def:frob-bessel) gerekir.

N5'ten özdeşlik teoremi (@thm:cif-identity), Hurwitz teoremi (@thm:argp-hurwitz) ve Beta integrali (@prop:gz-beta-gamma) gerekir. N6'dan [[dominated-convergence-theorem|baskın yakınsaklık]] (@thm:mct-dominated), seriler ve integraller üzerine teoremler (@cor:mct-series-signed) ve monoton fonksiyonlardan elde edilen ölçüler (@thm:omeas-stieltjes) gerekir. N7'den tam bir ortonormal aile için ölçüt (@thm:hilb-parseval) gerekir. N8'den Fourier dönüşümünün birebirliği (@cor:ftr-injective) gerekir. A1'den Gram-Schmidt yöntemi (@thm:gram-schmidt) ve simetrik matrisler için spektral teorem (@thm:spectral-real) gerekir.

Bu cildin Bölüm 1'inden bir yarı doğru üzerindeki holomorf integraller (@lem:gmfn-parameter) ve [[pochhammer-symbol|Pochhammer sembolü]] gerekir. Bölüm 2'den iki gama fonksiyonunun bölümü (@cor:eums-ratio), Bölüm 6'dan Laplace integrali (@prop:sdpt-legendre-integral) gerekir. @sec:opol-classical, Bölüm 7'nin hipergeometrik fonksiyonunu kullanır. Hiçbir ispat Bölüm 3, 4 ya da 5'i kullanmaz.

$x > 0$ için $\ln x$ doğal logaritmadır. Karmaşık $z \ne 0$ için $\operatorname{Log} z = \ln |z| + i \operatorname{Arg} z$, $-\pi < \operatorname{Arg} z \le \pi$ olan esas logaritmadır ve $z^s = e^{s \operatorname{Log} z}$'dir. $P_n$ sembolü her zaman bir Legendre polinomudur, $p_n$ ise her zaman bir ortonormal polinomdur. Boş toplam 0, boş çarpım 1'dir.
