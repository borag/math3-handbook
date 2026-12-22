---
title: "Theorema Egregium"
source: content/G3-curves-and-surfaces/07-theorema-egregium/index.md
source_hash: "ed1fd591"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir kâğıt, gerilmeden ve yırtılmadan bir silindire ya da bir koniye sarılabilir ama bir topun etrafına sarılamaz. Kâğıt bükülürken asli eğrilikler değişir: düz kâğıtta $k_1 = k_2 = 0$ olur, $r$ yarıçaplı silindirde ise $k_1 = 0$ ve $k_2 = -1/r$ olur. Bunların çarpımı değişmez. Gauss 1827'de bunun genel bir yasa olduğunu ispatladı. Gauss eğriliği yalnızca birinci temel forma bağlıdır, bu yüzden bütün uzunlukları koruyan bir bükme $K$ değerini de korur. Gauss bu sonuca en seçkin teorem dedi: Theorema Egregium. @fig:egr-opening içindeki resim, kâğıdın $K = 0$ olan üç biçimini gösterir.

::: figure fig:egr-opening {fig=g3-egr-opening width=1.0}
Bir kâğıt dikdörtgen (solda), gerilmeden bir silindir parçasına (ortada) ve bir koni parçasına (sağda) sarılmıştır. Üçünde de aynı ızgara çizgileri çizilmiştir. Asli eğrilikler değişir ama üç yüzeyin her noktasında $K = 0$ olur.
:::

İspat, bir haritanın $\mathbf{x}_u$, $\mathbf{x}_v$, $\mathbf{N}$ çatısının türevlerine bakar. Bu türevlerin teğet kısımlarını yalnızca $E$, $F$, $G$ fonksiyonlarına bağlı olan Christoffel sembolleri verir. $\mathbf{x}$ fonksiyonunun karışık üçüncü türevleri birbirine eşit olmalıdır ve bu, iki temel form arasında üç denklem verir: Gauss denklemi ve iki Codazzi-Mainardi denklemi. Gauss denklemi $K$ değerini Christoffel sembolleriyle ifade eder. Sonra bölüm, $K$ değerini yalnızca $E$, $F$, $G$ ve bunların türevleriyle yazan Brioschi formülünü ispatlar. Gauss denklemi ile Codazzi-Mainardi denklemleri aynı zamanda tek koşullardır: Bonnet teoremine göre bunları sağlayan altı fonksiyon, bir yüzeyin iki formudur ve yüzey bir rijit hareket farkıyla tektir. Bu, Bölüm 1'deki eğrilerin temel teoreminin yüzeyler için karşılığıdır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir haritanın çatısında $\mathbf{x}_u$, $\mathbf{x}_v$ ve $\mathbf{N}$ vektörlerinin türevlerini yazmak ve Christoffel sembollerini $E$, $F$, $G$ ile hesaplamak;
- karışık türevlerin eşitliğinden Gauss denklemini ve Codazzi-Mainardi denklemlerini elde etmek;
- Theorema Egregium'u ispatlamak, $K$ değerini Brioschi formülüyle ve bu formülün ortogonal ve izotermal koordinatlar için biçimleriyle $E$, $F$, $G$ üzerinden hesaplamak;
- kürenin bir parçasından düzleme uzunlukları koruyan hiçbir dönüşümün olmadığını ispatlamak ve karşılıklı noktalarda aynı $K$ değerine sahip olduğu hâlde izometrik olmayan iki yüzey vermek;
- Bonnet teoremini ifade etmek ve iki formun bir yüzeyi bir rijit hareket farkıyla belirlediğini ispatlamak;
- Bölüm 3'ten Bölüm 6'ya kadar gördüğünüz nicelikleri içsel ve dışsal olanlar diye ayırmak ve yalnızca $E$, $F$, $G$ ile verilen bir yüzeyle çalışmak.

## Ön koşullar

Bölüm 4'ten birinci temel formu ve yerel izometrileri (@def:ffm-first-fundamental-form, @thm:ffm-isometry-criterion) ve izotermal koordinatları (@def:ffm-isothermal) bilmeniz gerekir. Bölüm 5'ten Weingarten denklemlerini (@thm:gmap-weingarten) bilmeniz gerekir. Bölüm 6'dan Gauss eğriliğini ve bir haritadaki formülünü (@def:gcv-gauss-curvature, @thm:gcv-formulas) bilmeniz gerekir. Teklik ispatı @thm:scv-fundamental ispatını izler ve @thm:scv-linear-ode teoremini kullanır. N2'den [[mixed-partial-derivative|karışık kısmi türevleri]] ve Schwarz teoremini (@thm:schwarz), [[laplacian|Laplace operatörünü]] ve [[path-connected|yol bağlantılı]] kümeleri bilmeniz gerekir. A1'den $3 \times 3$ bir matrisin [[determinant|determinantını]] ve [[orthogonal-matrix|ortogonal matrisleri]] bilmeniz gerekir.
