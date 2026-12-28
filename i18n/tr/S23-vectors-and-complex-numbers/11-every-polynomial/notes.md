---
title: Notlar
source: content/S23-vectors-and-complex-numbers/11-every-polynomial/notes.md
source_hash: "499868c4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Viète denklemleri, bilinen sayılar için harfler kullanarak yazdı; İngilizcedeki “coefficient” sözcüğü de ondan gelir. Bazı denklemlerin pozitif köklerinin katsayılarla nasıl ilişkili olduğunu da biliyordu [@oconnor2000a]. Albert Girard 1629 tarihli Invention nouvelle en l'algèbre adlı kitabında daha da ileri gitti. $n$. dereceden bir denklemin $n$ çözümü olduğunu söyledi ve @thm:fta-vieta teoremindeki kökler ile katsayılar arasındaki bağıntıları verdi [@oconnor2010]. Girard, çözümlerin $a + bi$ biçiminde olduğunu söylemedi. Böylece çözümlerin daha geniş bir sayı sisteminden gelebileceği olasılığını açık bıraktı [@oconnor1996a].

Bu önermeye her zaman inanılmadı. 1702'de Leibniz, $x^4 + t^4$ ifadesinin iki gerçek ikinci dereceden çarpanın çarpımı olmadığını ileri sürdü. Euler 1742 tarihli mektuplarında bunun yanlış olduğunu gösterdi [@oconnor1996a]. Bunu @ex:fta-leibniz örneğindekine benzer bir çarpanlara ayırmayla yaptı.

D'Alembert, 1746'da ispat için ilk ciddi girişimi yaptı. Fikri @exr:fta-min-modulus alıştırmasındaki fikirdi, ama ispatında boşluklar vardı. Euler 1749'da gerçek katsayılar için bir ispat denedi. Gauss 1799 tarihli doktora tezinde önceki ispatları eleştirdi, çünkü bu ispatlar köklerin bir yerde var olduğunu varsayıyor, sonra bunların karmaşık sayı olduğunu gösteriyordu. Gauss'un 1799 tarihli kendi ispatı topolojikti ve bugünkü ölçütlere göre onda da boşluklar vardı. 1814'te Argand, d'Alembert'in fikrine dayanan kısa bir ispat yayımladı. Gauss ikinci bir ispat verdi, bu ispat tam ve doğruydu, 1816'da da üçüncü bir ispat verdi. 1849'da birinci ispatının yeni bir biçimi olan dördüncü ispatını verdi ve karmaşık katsayılara izin verdi [@oconnor1996a]. Fine ve Rosenberger [@fine1997], bu ispatların çoğunu modern ayrıntılarla bir araya getirir.

## Buradan nereye

S15'teki ikinci dereceden bir denklemin köklerinin toplamı ve çarpımı, @thm:fta-vieta için $n = 2$ durumudur. N2 Çok Değişkenli Analiz kitabında kapalı bir eğrinin dolanım sayısı bir integraldir ve oradaki bir alıştırma, Kısım 3'teki yolla, cebirin temel teoremini bu integralle ispatlar. N3 Gerçek Analiz kitabı, kapalı bir daire üzerinde sürekli bir fonksiyonun bir en küçük değeri olduğunu ispatlar. Bu, @exr:fta-min-modulus ile birlikte tam bir ispat verir. N5 Karmaşık Analiz kitabı, dolanım sayısının bir çemberin içindeki kökleri saydığını, yani argüman ilkesini ispatlar ve teorem orada Liouville teoreminden birkaç satırda çıkar.

Cebirde, derecesi en az $1$ olan her polinomun bir kökü bulunduğu bir sayı sistemine cebirsel olarak kapalı denir. Teorem, $\mathbb{C}$'nin cebirsel olarak kapalı olduğunu söyler. Gerçek sayılar cebirsel olarak kapalı değildir. Karmaşık sayılar ise gerçek sayıları içeren ve cebirsel olarak kapalı olan en küçük sayı sistemidir.

Bu kitabın Lean kütüphanesinde teorem `Complex.exists_root` adını taşır ve `Complex.isAlgClosed`, $\mathbb{C}$'nin cebirsel olarak kapalı olduğunu ifade eder. Bir polinomun katlılığıyla sayılan kökleri `Polynomial.roots` ile verilir.

## Başka kitaplar

Fine ve Rosenberger [@fine1997], teoremin analiz, cebir ve topoloji yoluyla ispatlarını verir. Fefferman [@fefferman1967], @exr:fta-min-modulus alıştırmasındaki adımı iki sayfada ispatlar. Needham [@needham2023], dolanım sayısıyla yapılan ispatı birçok resimle anlatır. Stillwell [@stillwell2010] teoremin tarihini anlatır. Andreescu ve Andrica [@andreescu2005], polinomlar ve kökleri üzerine pek çok problem içerir.
