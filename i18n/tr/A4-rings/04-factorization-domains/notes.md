---
title: Notlar
source: content/A4-rings/04-factorization-domains/notes.md
source_hash: "4de09ae4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Öklid, adını taşıyan lemmayı ve onunla birlikte $\mathbb{Z}$ içinde çarpanlara ayırmanın tekliğini ispatladı, ama temel teoremi bugünkü biçimiyle ifade etmedi. Euler, 1770 tarihli cebir kitabında $a + b\sqrt{-2}$ ve $a + b\sqrt{-3}$ biçimindeki sayılarla hesap yaptı [@euler1770]. $x^2 + 2 = y^3$ denklemini, sol tarafı $(x + \sqrt{-2})(x - \sqrt{-2})$ olarak çarpanlarına ayırarak çözdü ve bu sayıları tek türlü çarpanlanıyormuş gibi ele aldı. $\mathbb{Z}[\sqrt{-2}]$ için bu doğrudur (@exr:ufd-sqrt-minus-two), ama $\mathbb{Z}[\sqrt{-3}]$ için yanlıştır (@sec:ufd-failure).

Gauss, $\mathbb{Z}[i]$ halkasını 1832'de, dördüncü dereceden kalanlar üzerine yazdığı ikinci makalede tanıttı. Bu halkada çarpanlamanın tek türlü olduğunu ispatladı, asallarını buldu ve dördüncü dereceden karşılıklılık yasasını bu asallar cinsinden ifade etti. Eisenstein de $\mathbb{Z}[\omega]$ halkasını aynı biçimde üçüncü dereceden karşılıklılık için kullandı [@lemmermeyer2000].

1847'de Lamé, siklotomik tam sayılarda tek türlü çarpanlamayı kullanan bir Fermat'nın son teoremi ispatı duyurdu ve Liouville bu adımdan hemen şüphe etti [@kleiner1998]. Kummer bu adımın geçersiz olduğunu daha önce görmüştü ve aynı yıl ideal sayılar teorisini yayımladı [@kummer1847]. Dedekind ideal sayıları, sıradan sayılardan oluşan kümeler olan ideallere dönüştürdü ve bütün cebirsel tam sayı halkalarında ideallerin tek türlü çarpanlandığını ispatladı [@dedekind1996]. 1877 tarihli makalesi bu teoriye iyi bir ilk okumadır.

Öklid bölgelerinin, PID'lerin ve UFD'lerin soyut sınıfları 1920'lerin ve 1930'ların cebirinden gelir. Motzkin 1949'da, her Öklid bölgesinde bulunan ve $\mathbb{Z}[\tfrac{1 + \sqrt{-19}}{2}]$ halkasında bulunmayan bir özellik buldu [@motzkin1949]. Campoli, bu halkanın bir PID olduğunu gösteren kısa bir ispat verdi [@campoli1988].

## Buradan nereye

Bölüm 5, Gauss lemmasını ispatlar ve $R$ bir UFD ise $R[x]$'in de UFD olduğunu gösterir. Böylece $\mathbb{Z}[x]$ ve $F[x_1, \dots, x_n]$ birer UFD'dir ve PID değildir. Bölüm 6, polinomların indirgenemezliğini test etmek için $F[x]$ içindeki tek türlü çarpanlamayı kullanır. Bölüm 9, bir PID üzerindeki sonlu üreteçli modülleri sınıflandırır. O bölümde, bu bölümün çarpanlaması bir modülün devirli parçalara ayrışmasına dönüşür. Bölüm 11, @lem:ufd-ascending-principal ile bir PID için yapıldığı gibi, ideallerin her artan zincirinin durduğu halkaları inceler.

T2 Cebirsel Sayılar Teorisi, sayı cisimlerinin tam sayı halkalarını inceler. Böyle her halkada idealler tek türlü çarpanlanır; @ex:ufd-ideal-factorization bunu $\mathbb{Z}[\sqrt{-5}]$ için gösterir. Sınıf grubu, halkanın bir PID olmaktan ne kadar uzak olduğunu ölçer. $\mathbb{Z}$ içindeki bir $p$ asalı, @thm:ufd-gaussian-primes içindeki gibi, daha büyük halkada ya ayrışır, ya eylemsiz kalır ya da dallanır. İki kare toplamı, ikili kuadratik formlar teorisinin bir özel durumu olur.

## Başka kitaplar

[@dummitfoote2004, Bölüm 8], Öklid bölgelerini, PID'leri ve UFD'leri bu bölümle aynı sırayla ele alır. $\mathbb{Z}[\tfrac{1 + \sqrt{-19}}{2}]$ halkasının bir PID olduğunu ve Öklid bölgesi olmadığını ispatlar, ayrıca $\mathbb{Z}[i]$ halkasının asallarını bulur. [@irelandrosen1990, Bölüm 1], $\mathbb{Z}$, $F[x]$, $\mathbb{Z}[i]$ ve $\mathbb{Z}[\omega]$ içinde tek türlü çarpanlamayı aynı Öklid argümanıyla ispatlar. Bölüm 9'u $\mathbb{Z}[\omega]$ halkasını üçüncü dereceden karşılıklılık için kullanır, Bölüm 17'si ise $n = 3$ için Fermat'nın son teoreminin hikâyesini anlatır.
