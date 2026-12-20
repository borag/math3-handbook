---
title: Notlar
source: content/G3-curves-and-surfaces/04-first-fundamental-form/notes.md
source_hash: "0d7b8d75"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Bölümün en eski sonucu, bir kalotun alanıdır. Arşimet, Küre ve Silindir Üzerine eserinin Kitap I'inde bir kürenin yüzeyinin, en büyük dairesinin dört katı olduğunu ispatlar (Önerme 33). Ayrıca bir küre parçasının yüzeyinin, yarıçapı parçanın tepe noktasından taban çemberine çizilen doğru parçasına eşit olan bir daire olduğunu da ispatlar (Önermeler 42 ve 43) [@heath1897]. Birim küre üzerinde bu doğru parçasının uzunluğu $\sqrt{2h}$'dir, bu yüzden kalotun alanı @ex:ffm-cap içindeki $2\pi h$ olur.

Dünya haritaları daha sonra geldi. Gerardus Mercator denizciler için haritasını 1569'da yayımladı. Edward Wright ise 1599'da enlemlerin sekantlarını toplayarak haritanın aralıklarını hesapladı (@exr:ffm-mercator-1569). Lambert 1772'de genel olarak açıları koruyan haritaları ve alanları koruyan haritaları sordu [@lambert1772]. Konform konik izdüşümü buldu; Mercator izdüşümü ve stereografik izdüşüm bunun limit durumlarıdır. Ayrıca silindire yapılan alan koruyan izdüşümü ve @exr:ffm-lambert içindeki azimutal alan koruyan izdüşümü buldu.

Gauss, Kopenhag derneğinin ödül sorusunu 1822'de genel bir çözümle yanıtladı [@gauss1825]. Bir dönüşüm, ancak ve ancak iki yüzeyin $E$, $F$, $G$ katsayıları orantılıysa, görüntüsüne en küçük parçalarda benzerdir. Sanal birim yardımıyla problemi keyfî bir analitik fonksiyona indirger. Bu, izotermal koordinatlar yöntemidir (@exr:ffm-gauss1825). Gauss 1827 tarihli makalesinin Madde 10'unda $a^2 + b^2 + c^2 = E$ eşitliğini $F$ ve $G$ ile birlikte yazar ve orada $A^2 + B^2 + C^2 = EG - F^2$ olduğunu belirtir. Bu, @eq:ffm-gram eşitliğidir [@gauss1827]. Madde 12'de uzunluk elemanını $\sqrt{E\,dp^2 + 2F\,dp\,dq + G\,dq^2}$ biçiminde yazar. Başka bir yüzey üzerine açılan bir yüzeyde $E = E'$, $F = F'$, $G = G'$ olduğunu gözlemler. Bu, bizim @thm:ffm-isometry-criterion teoremimizdir.

@sec:ffm-maps içindeki gösterge, on dokuzuncu yüzyılın ikinci yarısında harita izdüşümlerini karşılaştırmak için onu kullanan Nicolas Auguste Tissot'nun adını taşır.

## Buradan nereye

Bölüm 5, $T_{\mathbf{p}}S$ üzerine ikinci bir kuadratik form ekler. Bu ikinci temel form, yüzeyin uzayda nasıl büküldüğünü ölçer. Bölüm 6, ikisini birleştirerek Gauss eğriliğini ve ortalama eğriliği verir. Bölüm 7, Gauss eğriliğinin yalnızca $E$, $F$, $G$ ve bunların türevlerine bağlı olduğunu ispatlar, bu yüzden yerel izometriler onu korur. Kürenin düzleme yerel izometrik olmamasının ve hiçbir Dünya haritasının bütün uzunlukları korumamasının nedeni budur. Bölüm 8, yerel olarak en kısa olan @def:ffm-length içindeki eğrileri, yani jeodezikleri bulur. Bölüm 11, minimal yüzeyler için @thm:ffm-isothermal-existence sonucunu ispatlar ve @prop:ffm-helicoid-catenoid içindeki ailenin minimal yüzeylerden oluştuğunu gösterir. Manifoldlar üzerine olan cilt, çevreleyen bir uzay olmadan, her teğet uzay üzerindeki bir birinci temel formdan, yani bir Riemann metriğinden başlar.

## Başka kitaplar

[@docarmo2016, Kısım 2-5 ve 4-2], birinci temel formu ve alanı, sonra da izometrileri ve konform dönüşümleri tanımlar ve ölçütü katsayılarla verir. [@pressley2010, Bölüm 6], eğrilerin uzunluklarını, izometrileri, konform dönüşümleri ve alan koruyan dönüşümleri ele alır ve Arşimet teoremini kürenin silindire dönüşümüyle ispatlar. Mathlib'de metrik uzayların izometrileri, doğrusal konform dönüşümler ve integraller için değişken değiştirme teoremi vardır; ancak $\mathbb{R}^3$ içindeki bir yüzeyin birinci temel formu yoktur [@mathlib2026].
