---
title: Hilbert teoreminin ötesi
source: content/G3-curves-and-surfaces/12-constant-curvature/06-ccs-beyond.md
source_hash: "72fba38d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Hilbert teoremi iki soru bırakır. Eğrilik negatif ama sabit değilse ne olur, yüzey daha az pürüzsüzse ne olur? Bu kısım Efimov'un ve Nash ile Kuiper'in cevaplarını verir ve kompakt bir yüzeyi belirleyen veriler üzerine yakın tarihli bir sonucu anar.

## Efimov teoremi

Katenoit ve helikoit, $\mathbb{R}^3$ içinde kapalı küme oldukları için tamdır ve her noktada $K < 0$ değerine sahiptir. $\big( \cosh v\cos u, \ \cosh v\sin u, \ v \big)$ katenoidinde eğrilik $K = -1/\cosh^4 v$ olur ve bu, bel bölgesinden uzakta $0$'a yaklaşır. Efimov 1964'te bunun gerekli olduğunu ispatladı [@efimov1964].

::: theorem thm:ccs-efimov (Efimov)
$\mathbb{R}^3$ içinde, bir $\delta > 0$ sabiti için her noktada $K \le -\delta$ olan tam bir regüler yüzey yoktur.
:::

İspat uzundur ve sabit eğrilik isteyen sine-Gordon denklemini kullanmaz. $C^2$ sınıfındaki yüzeyler için işler. Yani negatif eğrilikli tam bir yüzeyde $\inf K = 0$ olmalıdır ya da yüzey bir yerde regüler yüzey olmaktan çıkmalıdır.

## İzometrik gömmeler

Hiperbolik düzlem soyut bir yüzey olarak vardır ve Hilbert teoremi onun uzayda regüler bir yüzey olarak var olmadığını söyler. Her iki teoremin arkasındaki soru, soyut bir yüzeyin uzaya ne zaman sığdığıdır.

$S$ soyut bir yüzey olsun. $C^1$ sınıfında, birebir olan, görüntüsü üzerine homeomorfizma olan ve diferansiyeli birinci temel formu koruyan bir $\mathbf{f} \colon S \to \mathbb{R}^3$ dönüşümüne, $S$'nin $\mathbb{R}^3$ içine bir **yüzeyin izometrik gömmesi** (isometric embedding of a surface) denir. Yani her $q$ noktasında, bütün $\mathbf{a}$ ve $\mathbf{b}$ teğet vektörleri için $\langle d\mathbf{f}_q\mathbf{a}, d\mathbf{f}_q\mathbf{b} \rangle = \langle \mathbf{a}, \mathbf{b} \rangle_q$ olur. O zaman $\mathbf{f}$ bütün eğrilerin uzunluklarını korur. Hiçbir eğriyi uzatmayan dönüşüme [kısa]{.idx} denir. Hilbert ve Efimov teoremleri, ikinci temel formu ve Gauss eğriliği olan $C^2$ sınıfı dönüşümlerle ilgilidir. $C^1$ sınıfı dönüşümlerde cevap farklıdır.

::: theorem thm:ccs-nash-kuiper (Nash ve Kuiper)
$S$ kompakt bir soyut yüzey olsun ve $\mathbf{f}_0 \colon S \to \mathbb{R}^3$ pürüzsüz, kısa bir gömme olsun. O zaman her $\varepsilon > 0$ için, her noktada $\lVert \mathbf{f} - \mathbf{f}_0 \rVert < \varepsilon$ olan, $C^1$ sınıfında bir izometrik $\mathbf{f} \colon S \to \mathbb{R}^3$ gömmesi vardır.
:::

Nash bunu 1954'te iki boyut daha fazlası olan bir uzay için ispatladı [@nash1954], Kuiper ise 1955'te $\mathbb{R}^3$'e indirdi [@kuiper1955]. Her yüzey, küçük çarpanlı bir homoteti ile kısa yapılabilir. Böylece birim kürenin yarıçapı $0.01$ olan bir yuvarın içine $C^1$ izometrik gömmeleri vardır. Karşılıklı kenarları yapıştırılmış $[0, 1]^2$ karesi olan ve $E = G = 1$, $F = 0$ değerlerine sahip düz simidin de uzaya bir $C^1$ izometrik gömmesi vardır. Onun $C^2$ izometrik gömmesi yoktur, çünkü @thm:gcv-compact-elliptic gereğince uzaydaki $C^2$ sınıfı her kompakt yüzeyde $K > 0$ olan bir nokta vardır. Aynı yöntem, hiperbolik düzlemden uzaya giden ve birinci temel formunu koruyan $C^1$ dönüşümler verir.

Yöntem uzunluğu küçük dalgalarla ekler, bunlara oluklar denir. Bir boyutta @fig:ccs-beyond içindeki resimdeki gibi işler. $r < 1$ yarıçaplı bir çember, uzunluğu $2\pi$ olan çember için kısadır. Normal yönde $N$ dalga ekleyin ve genliği uzunluk $2\pi$ olacak şekilde seçin. $N$ büyüdükçe dalgalar küçülür, eğriler yarıçapı $r$ olan çembere düzgün yakınsar ve uzunlukları $2\pi$ kalır. Bir yüzeyde bir dalga yalnızca tek bir doğrultuda uzunluk ekler. Nash ve Kuiper sırayla üç doğrultuda dalga ekler, frekansları adımdan adıma büyütür ve limitin sürekli bir teğet düzlemi olduğunu ama eğriliği olmadığını gösterir.

::: figure fig:ccs-beyond {fig=g3-ccs-beyond width=0.9}
Yarıçapı $r = 0.7$ olan çember (kesikli) ve ona yakın, uzunluğu $2\pi$ olan, $N = 12$ ve $N = 40$ dalgalı iki oluklu eğri. İkincisi çembere daha yakındır ve uzunluğu aynıdır.
:::

2012'de Borrelli, Jabrane, Lazarus ve Thibert düz simidin böyle bir gömmesini hesapladı ve çizdi [@borrelli2012]. Yüzeyleri, her biri öncekinden çok daha ince birkaç ölçekte olukludur ve normali, ölçekten ölçeğe tekrar eden, fraktala yakın bir örüntüyle döner. Resimler, dalgaların içinde dalgalarla kaplı bir simit gösterir.

## Bonnet çiftleri

Bonnet teoremi (@thm:egr-bonnet), $E$, $F$, $G$, $e$, $f$, $g$ altı fonksiyonunun bir yüzeyi rijit hareket farkıyla belirlediğini söyler. Genel olarak daha az veri yetmez. [Bonnet çifti]{.idx}, izometrik olan, karşılık gelen noktalarda aynı ortalama eğriliğe sahip olan ve eş olmayan bir yüzey çiftidir. Bonnet yerel örnekleri 1867'de buldu. Uzun süre kimse kompakt bir Bonnet çiftinin var olup olmadığını bilmedi. 2025'te Bobenko, Hoffmann ve Sageman-Furnas uzayda böyle bir çift oluşturan iki simit inşa etti [@bobenko2025]. Simitleri kendilerini keser ve gömülü kompakt yüzeyler için soru hâlâ açıktır.

## Hiperbolik düzlem nerede yaşar

$K = -1$ olan hiçbir tam yüzey uzayda bulunmadığı için hiperbolik düzlem soyut bir yüzey olarak incelenir. @thm:ccs-minding, @thm:ccs-hopf-rinow ve @thm:ccs-hadamard ile, $K = -1$ olan her tam ve basit bağlantılı yüzeyin $\mathbb{H}$ ile izometrik olduğu ispatlanabilir. Küre ve düzlemle birlikte, sabit eğrilikli üç modelden biridir. Onun başka resimleri de vardır, örneğin Poincaré diski; bu, yarı düzlemi açıları koruyarak birim disk üzerine gönderen bir dönüşüm altında $\mathbb{H}$'nin görüntüsüdür.

::: check chk:ccs-beyond
1. $(v\cos u, \ v\sin u, \ u)$ haritasında helikoit için $K = -1/(1 + v^2)^2$ olur. Efimov teoremi ona neden uygulanmaz?
2. Düz simidin uzayda $C^2$ sınıfında bir izometrik gömmesi neden yoktur?
3. @fig:ccs-beyond içindeki resimdeki oluklu eğriler yarıçapı $r$ olan çembere düzgün yakınsar. Uzunlukları çemberin uzunluğuna yakınsar mı?
:::
