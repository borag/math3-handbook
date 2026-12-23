---
title: "Cins"
source: content/G6-riemann-surfaces/01-riemann-surfaces/08-rsurf-genus.md
source_hash: "558ae052"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kompakt bir Riemann yüzeyi her şeyden önce kompakt bir yüzeydir. G5, kompakt yüzeyleri homeomorfizma farkıyla sınıflandırdı. Bu kısım, bunlardan hangilerinin bir karmaşık yapı taşıdığını bulur ve onları birbirinden ayıran tek sayıya ad verir.

$X$ kompakt bir Riemann yüzeyi olsun. Bağlantılıdır ve Hausdorff'tur, haritaları da onu $2$ boyutlu bir topolojik manifold yapar. Demek ki G5 anlamında kapalı bir yüzeydir. Radó'nun üçgenlemeler üzerine teoremi (@thm:cw-rado) gereğince üçgenlerden oluşan bir $W$ ailesinin $X_W$ yüzeyine, @lem:cw-one-polygon gereğince de tek bir $w$ kelimesinin $X_w$ yüzeyine homeomorftur. Bir üçgenlemeye giden ikinci bir yol bu teoremi kullanmaz. $X$'in Kısım 1.2'deki pürüzsüz yapısının @thm:pou-triangulation gereğince pürüzsüz bir üçgenlemesi vardır ve @exr:rsurf-triangulable bunu ayrıntılı olarak yapar. O zaman @thm:cw-classification gereğince $X$; $S^2$, $g \ge 1$ olan $M_g$ yüzeyleri ve $h \ge 1$ olan $N_h$ yüzeyleri arasından yalnız birine homeomorftur.

$N_h$ yüzeyleri ortaya çıkmaz. @prop:rsurf-orientable gereğince $X$'in yönlendirilmiş bir atlası vardır. G5, Kısım 11.7'nin gösterdiği gibi, pürüzsüz bir manifold üzerinde yönlendirilmiş bir atlas homolojik bir yönlendirme verir, bu yüzden $X$, G5, Bölüm 11 anlamında yönlendirilebilirdir. @thm:pdual-top-homology gereğince $H_2(X) \cong \mathbb{Z}$ olur. $N_h$ yönlendirilebilir olmadığından aynı teorem $H_2(N_h) = 0$ verir. Homoloji topolojik bir değişmezdir, bu yüzden $X$ hiçbir $N_h$'ye homeomorf değildir. Bu, sıradaki tanımın ilk yarısını ispatlar.

::: definition def:rsurf-genus (Cins) {lean="none: the definition needs the classification of compact surfaces, which Mathlib does not have"}
$X$ kompakt bir Riemann yüzeyi olsun. O zaman $X$, $S^2$'ye ya da $g \ge 1$ olan yalnız bir $M_g$ yüzeyine homeomorftur. $X$ **kompakt Riemann yüzeyinin cinsi** (genus of a compact Riemann surface), birinci durumda $g(X) = 0$, ikinci durumda $g(X) = g$'dir.
:::

$M_g$'nin, $a_1 b_1 a_1^{-1} b_1^{-1} \cdots a_g b_g a_g^{-1} b_g^{-1}$ kelimesinin yüzeyi olduğunu hatırlayın. Hücre yapısının bir köşesi, $2 g$ ayrıtı ve bir yüzü vardır. Demek ki Euler karakteristiği $\chi(M_g) = 1 - 2g + 1$'dir. Hücresel zincir kompleksine uygulanan @prop:shom-euler gereğince bu sayı, homoloji gruplarının ranklarının almaşık toplamıdır da. Demek ki topolojik bir değişmezdir ve her kompakt Riemann yüzeyi için
$$ \chi(X) = \sum_{n=0}^{2} (-1)^n \operatorname{rank} H_n(X) = 2 - 2 g(X) . $$ {#eq:rsurf-euler-genus}
Burada $H_0(X) \cong H_2(X) \cong \mathbb{Z}$'dir, bu yüzden $H_1(X)$'in rankı $2g$'dir. $X$'in $V$ köşeli, $E$ ayrıtlı ve $F$ üçgenli herhangi bir üçgenlemesi $V - E + F = 2 - 2g$ verir. Bölüm 2 cinsi böyle hesaplar: $\mathbb{P}^1$'in bir üçgenlemesini holomorf bir dönüşüm boyunca yükseltir.

Ana örnek yüzeylerin ilk ikisinin cinsi artık bellidir. $\mathbb{P}^1$ küresi stereografik izdüşümle $S^2$'ye homeomorftur, dolayısıyla $g(\mathbb{P}^1) = 0$'dır. Bir $\Lambda = \mathbb{Z} \omega_1 + \mathbb{Z} \omega_2$ kafesi için, $1$'i $\omega_1$'e ve $i$'yi $\omega_2$'ye gönderen gerçek doğrusal dönüşüm, $\mathbb{Z}^2$'yi $\Lambda$ üzerine gönderir. Bu, bir $\mathbb{R}^2/\mathbb{Z}^2 \to \mathbb{C}/\Lambda$ homeomorfizması indükler. Kenarları ötelemeyle yapıştırılmış birim kare $a b a^{-1} b^{-1}$ kelimesidir, dolayısıyla $\mathbb{C}/\Lambda \cong M_1$ ve $g(\mathbb{C}/\Lambda) = 1$ olur.

$y^2 = x^5 - 1$ yüzeyi için yapraklarla yapılan bir sayım cevabı şimdiden düşündürür. Kısım 1.7 gereğince $\mathbb{P}^1$'in üzerinde, $x^5 - 1$'in beş kökünün üzerinde ve $\infty$'un üzerinde buluşan iki yaprağı vardır. $\mathbb{P}^1$'i, bu altı nokta köşeler arasında olacak biçimde üçgenleyin; böylece $V - E + F = 2$ olur. Üçgenlemeyi yüzeye yükseltin. Her ayrıtın ve her yüzün iki yükseltmesi vardır; yalnız bir yükseltmesi olan altı dal noktası dışında her köşenin de iki yükseltmesi vardır. Demek ki $\chi = 2 \cdot 2 - 6 = -2$'dir ve cins $2$'dir. Bölüm 2 bu sayımı Riemann-Hurwitz formülüne çevirir. Klein kuartiğinin cinsinin $3$, derecesi $d$ olan Fermat eğrisinin cinsinin ise $(d - 1)(d - 2)/2$ olduğunu da ispatlar (@fig:rsurf-genus).

::: figure fig:rsurf-genus {fig=g6-rsurf-genus width=0.95}
Cinsi $0$, $1$, $2$ ve $3$ olan yönlendirilebilir kapalı yüzeyler, her biri o cinsten bir ana örnek yüzeyle birlikte: $\mathbb{P}^1$ küresi, $\mathbb{C}/\Lambda$ simidi, $y^2 = x^5 - 1$ yüzeyi ve Klein kuartiği. Fermat kuartiğinin cinsi de $3$'tür.
:::

Cins topolojik bir değişmezdir ama karmaşık yapıyı belirlemez. Bütün $\mathbb{C}/\Lambda$ simitleri $M_1$'e homeomorftur. Bunların ikisi ancak kafesler benzerse, yani bir $a \ne 0$ için $\Lambda' = a \Lambda$ ise biholomorftur; Bölüm 7 bunu $j$-değişmeziyle ispatlar. Demek ki $M_1$ üzerindeki karmaşık yapılar, tek karmaşık parametreli bir aile oluşturur. Cins $0$ farklıdır: Bölüm 6, cinsi $0$ olan her kompakt Riemann yüzeyinin $\mathbb{P}^1$'e biholomorf olduğunu gösterir.

::: check chk:rsurf-genus
1. $\mathbb{P}^1$ ve $\mathbb{C}/(\mathbb{Z} + \mathbb{Z} i)$ kompakt Riemann yüzeylerinin cinsini ve her birinin $H_1$'inin rankını bulun.
2. Sekizyüzlünün köşelerini, ayrıtlarını ve yüzlerini sayın ve kürenin cinsinin $0$ olduğunu kontrol edin.
3. $\deg h = 3$ ve kökleri birbirinden farklı olmak üzere $y^2 = h(x)$ yüzeyinin, $\mathbb{P}^1$'in üzerinde dört dal noktası vardır. Yapraklarla yapılan sayımı yineleyin ve cinsini bulun.
:::
