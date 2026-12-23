---
title: "Pürüzsüz projektif düzlem eğrileri"
source: content/G6-riemann-surfaces/01-riemann-surfaces/07-rsurf-projective-curves.md
source_hash: "b50d6786"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Afin bir eğri hiçbir zaman kompakt değildir, çünkü sonsuza kaçar. Projektif düzlem $\mathbb{C}^2$'ye sonsuzda bir doğru ekler ve bir eğrinin oradaki kapanışı eğriye sonlu sayıda nokta ekler. Bu kısım, sonucun tekil noktası olmadığında kompakt olduğunu ve bileşenlerinin kompakt Riemann yüzeyleri olduğunu gösterir. Bölüm 2 onun bağlantılı olduğunu gösterir. Ana örnek yüzeylerden ikisini bu yolla bulur, $y^2 = x^5 - 1$'i ise ikinci bir haritayla kapatırız.

## Projektif düzlem

$\mathbb{P}^2$ projektif düzlemi, G5'in $\mathbb{C}P^2$ [[complex-projective-space|karmaşık projektif uzayıdır]], yani $\mathbb{C}^3$ içinde $0$'dan geçen karmaşık doğruların uzayıdır. $(x, y, z) \neq 0$'dan geçen doğru $(x : y : z)$ diye yazılır, dolayısıyla $\lambda \neq 0$ için $(x : y : z) = (\lambda x : \lambda y : \lambda z)$ olur. Bunlar noktanın [[homogeneous-coordinates|homojen koordinatlarıdır]]. $\mathbb{P}^2$, $S^5$ birim küresinin bir bölüm uzayı olarak, sayılabilir bir tabanı olan kompakt bir Hausdorff uzayıdır. Bir koordinatın $0$ olmadığı üç açık küme, $U_x$, $U_y$ ve $U_z$ onu örter. $U_z$ üzerinde $(x : y : z) \mapsto (x/z, y/z)$ dönüşümü, $\mathbb{C}^2$ üzerine, yani afin kısım üzerine bir homeomorfizmadır ve $z = 0$ doğrusu sonsuzdaki doğrudur. Aynı biçimde $\mathbb{P}^1$, $\mathbb{C}^2$ içindeki doğruların uzayıdır. Onun $(t : 1)$ noktası @ex:rsurf-sphere içindeki $t$ sayısıdır ve $(1 : 0)$, $\infty$'dur.

Derecesi $d$ olan homojen bir $F(x, y, z)$ polinomu $F(\lambda x, \lambda y, \lambda z) = \lambda^d F(x, y, z)$ eşitliğini sağlar. Demek ki $\mathbb{P}^2$ içindeki $C = \{ F = 0 \}$ sıfır kümesi iyi tanımlıdır. Bu özdeşliğin $\lambda$'ya göre $\lambda = 1$'de türevini almak Euler özdeşliğini verir [@euler1755]:
$$ x F_x + y F_y + z F_z = d \, F . $$ {#eq:rsurf-euler}

::: definition def:rsurf-projective-curve (Pürüzsüz projektif düzlem eğrisi)
$F(x, y, z)$, derecesi $d \ge 1$ olan homojen bir polinom ve $C$, onun $\mathbb{P}^2$ içindeki sıfır kümesi olsun. $F_x$, $F_y$ ve $F_z$'nin $\mathbb{C}^3 \setminus \{ 0 \}$ içinde ortak sıfırı yoksa $C$ kümesine **pürüzsüz projektif düzlem eğrisi** (smooth projective plane curve) denir.
:::

::: lean def:rsurf-projective-curve
:::

@eq:rsurf-euler gereğince üç kısmi türevin ortak bir sıfırı $F$'nin de bir sıfırıdır. Demek ki koşul, $C$'nin tekil noktası olmadığını söyler.

::: theorem thm:rsurf-projective-curve (Pürüzsüz projektif eğrilerin bileşenleri kompakt Riemann yüzeyleridir) {lean="none: Mathlib has no complex manifold structure on projective space or on a smooth curve in it"}
$C$, derecesi $d$ olan $F$ ile verilen pürüzsüz bir projektif düzlem eğrisi olsun.

1. $U_z$'nin $(x, y)$ afin koordinatlarında $C \cap U_z$ kümesi, $f(x, y) = F(x, y, 1)$'in sıfır kümesidir. Bu, pürüzsüz bir afin düzlem eğrisidir ya da $f$ sabitse boştur. Aynısı $U_x$ ve $U_y$ için de geçerlidir.
2. Bu üç afin eğrinin haritaları $C$ üzerinde holomorf bir atlas oluşturur ve $C$ kompakttır. Bu atlasla $C$'nin her bağlantılı bileşeni kompakt bir Riemann yüzeyidir.
:::

::: proof
Madde 1. $f_x(a, b) = F_x(a, b, 1)$ ve $f_y(a, b) = F_y(a, b, 1)$'dir. $(a, b)$, $f$, $f_x$ ve $f_y$'nin ortak bir sıfırı olsaydı, $(a, b, 1)$'deki @eq:rsurf-euler eşitliği $F_z(a, b, 1) = d F(a, b, 1) - a F_x - b F_y = 0$ verirdi. O zaman $(a : b : 1)$, üç kısmi türevin ortak bir sıfırı olurdu ve bu dışlanmıştır. Demek ki $f$, sabit olmadıkça, pürüzsüz bir afin düzlem eğrisi tanımlar.

Madde 2. @thm:rsurf-affine-curve gereğince atlasın her haritası, $x/z$, $y/z$, $y/x$, $z/x$, $x/y$ ve $z/y$ biçimindeki altı orandan birinin $C$'nin bir açık kümesine kısıtlamasıdır. Her $u/v$ oranı $C \cap \{ v \neq 0 \}$ üzerinde holomorftur. Örneğin $C \cap U_z$'nin bir haritasında $y/x$ oranı, ikincisi $0$ olmayan $y/z$ ve $x/z$ holomorf fonksiyonlarının oranıdır. Aynısı öteki iki afin kısmın haritalarında da geçerlidir. Demek ki her biri bir oranı başka bir oran cinsinden ifade eden geçiş dönüşümleri holomorftur. $C$ kümesi $\mathbb{P}^2$ içinde kapalıdır, çünkü $\mathbb{C}^3 \setminus \{ 0 \}$ içindeki ters görüntüsü kapalıdır. Demek ki kompakttır, Hausdorff'tur ve sayılabilir bir tabanı vardır; bileşenleri de kompakt Riemann yüzeyleridir.
:::

Aslında pürüzsüz bir projektif düzlem eğrisi bağlantılıdır, dolayısıyla kompakt bir Riemann yüzeyidir. İspatı elimizdekinden fazlasını gerektirir. @exr:rsurf-irreducible, $F$'nin indirgenemez olduğunu gösterir; Bölüm 2 ise indirgenemez bir polinomun yüzeyini kurar ve bağlantılı olduğunu gösterir. Fermat eğrileri için @exr:rsurf-fermat doğrudan bir ispat verir.

## Fermat eğrileri ve Klein kuartiği

Derecesi $d \ge 1$ olan **Fermat eğrisi** (Fermat curve) $x^d + y^d = z^d$'dir. **Klein kuartiği** (Klein quartic) ise $x^3 y + y^3 z + z^3 x = 0$'dır; Klein onu 1879'da büyük simetri grubu nedeniyle inceledi [@klein1879].

::: proposition prop:rsurf-fermat-klein-smooth (Fermat eğrileri ve Klein kuartiği pürüzsüzdür)
Fermat eğrileri ve Klein kuartiği pürüzsüz projektif düzlem eğrileridir.
:::

::: proof
Fermat eğrisi için kısmi türevler $d x^{d-1}$, $d y^{d-1}$ ve $-d z^{d-1}$'dir ve tek ortak sıfırları $0$'dır. Klein kuartiğinin $F$'si için bunlar şunlardır:
$$ F_x = 3 x^2 y + z^3 , \qquad F_y = x^3 + 3 y^2 z , \qquad F_z = y^3 + 3 z^2 x . $$
$(x, y, z)$ ortak bir sıfır olsun. $x = 0$ ise $F_x = z^3$, $z = 0$ verir, sonra $F_z = y^3$, $y = 0$ verir. Denklemler $x \mapsto y \mapsto z \mapsto x$ devirli kaydırması altında değişmez, bu yüzden $y = 0$ ya da $z = 0$ aynı biçimde $0$'a götürür. $xyz \neq 0$ ise $z^3 = -3 x^2 y$, $x^3 = -3 y^2 z$ ve $y^3 = -3 z^2 x$ olur. Çarpınca $(xyz)^3 = -27 (xyz)^3$, dolayısıyla $28 (xyz)^3 = 0$ çıkar; bu bir çelişkidir.
:::

::: lean prop:rsurf-fermat-klein-smooth
:::

$p$ elemanlı $\mathbb{F}_p$ cismi üzerinde aynı ispat $28 \neq 0$ iken, yani $p \neq 2, 7$ için işler. $p = 7$ için bozulur ve Klein kuartiğinin $\mathbb{F}_7$ üzerinde $(1 : 2 : 4)$ tekil noktası vardır: orada $F = 98$, $F_x = 70$, $F_y = 49$ ve $F_z = 56$ olur ve hepsi $7$'ye bölünür. $\mathbb{P}^2(\mathbb{F}_p)$'nin $p^2 + p + 1$ noktası olduğundan bir bilgisayar böyle noktaları arayarak bulur.

::: algorithm alg:rsurf-singular (Sonlu bir cisim üzerinde noktalar ve tekil noktalar)
1. girdi: tam sayı katsayılı homojen bir $F(x, y, z)$ polinomu ve bir $p$ asalı.
2. $\mathbb{P}^2(\mathbb{F}_p)$'nin noktalarını, $a, b \in \mathbb{F}_p$ olmak üzere $(a : b : 1)$, $(a : 1 : 0)$ ve $(1 : 0 : 0)$ biçiminde, her birini bir kez listeleyin.
3. Her nokta için $F$, $F_x$, $F_y$ ve $F_z$'yi $p$ modülünde hesaplayın.
4. $F = 0$ olan noktaları ve bunların arasında üç kısmi türevin sıfır olduğu noktaları saklayın.
5. $C$'nin $\mathbb{F}_p$ üzerindeki noktalarının sayısını ve tekil noktaların listesini döndürün.
:::

::: lean alg:rsurf-singular
:::

Go paketi `continuation`, @alg:rsurf-singular algoritmasını uygular. Klein kuartiği için $\mathbb{F}_2$, $\mathbb{F}_3$, $\mathbb{F}_5$ ve $\mathbb{F}_7$ üzerinde sırasıyla $3$, $4$, $6$ ve $8$ nokta bulur. $\mathbb{F}_2$, $\mathbb{F}_3$ ve $\mathbb{F}_5$ üzerinde hiç tekil nokta, $\mathbb{F}_7$ üzerinde ise yalnız bir tekil nokta, $(1 : 2 : 4)$ bulur. @fig:rsurf-fermat ve @fig:rsurf-klein, eğrilerin $z = 1$ haritasındaki gerçek noktalarını gösterir.

::: figure fig:rsurf-fermat {fig=g6-rsurf-fermat width=0.95}
Fermat eğrilerinin $z = 1$ haritasındaki gerçek noktaları. (a) $x^3 + y^3 = 1$ kübiği; iki ucunda da $x + y = 0$ doğrusuna yaklaşır ve bu, onun sonsuzdaki tek bir gerçek noktası olan $(1 : -1 : 0)$'ın yönüdür. (b) $x^4 + y^4 = 1$ kuartiği; sonsuzda gerçek noktası olmayan kapalı bir oval.
:::

::: figure fig:rsurf-klein {fig=g6-rsurf-klein width=0.6}
Klein kuartiğinin $z = 1$ haritasındaki gerçek noktaları, yani $x^3 y + y^3 + x = 0$ eğrisi. İki kolu vardır ve bunlardan biri $(0, 0)$'dan geçer. $y \to 0$ olan uçlar eğrinin sonsuzdaki $(1 : 0 : 0)$ noktasına, $|y| \to \infty$ olan uçlar $(0 : 1 : 0)$'a gider.
:::

## y² = x⁵ − 1'i kapatmak

$y^2 = x^5 - 1$'in $\mathbb{P}^2$ içindeki kapanışı $y^2 z^3 = x^5 - z^5$'tir ve sonsuzda yalnız bir noktası, $(0 : 1 : 0)$ vardır. Bu noktanın yakınında, $y = 1$ haritasında denklem $z^3 = x^5 - z^5$'tir ve kısmi türevlerinin hepsi $(0, 0)$'da sıfırdır. Demek ki kapanış orada tekildir ve Bölüm 8 onun ne kadar tekil olduğunu ölçer. İkinci bir harita bu sorunu ortadan kaldırır. Şunları alın:
$$ u = \frac{1}{x} , \qquad v = \frac{y}{x^3} , \qquad v^2 = \frac{x^5 - 1}{x^6} = u - u^6 . $$ {#eq:rsurf-second-chart}
$v^2 = u - u^6$ eğrisi yine @prop:rsurf-hyperelliptic-chart önermesindeki biçimdedir, çünkü $u - u^6$'nın birbirinden farklı altı kökü, $0$ ve beşinci dereceden birim kökler vardır. $x = 0$ olan noktaları çıkarılmış $y^2 = x^5 - 1$'i, $u = 0$ olan noktaları çıkarılmış $v^2 = u - u^6$'ya $(x, y) \mapsto (1/x, y/x^3)$ biholomorf dönüşümüyle yapıştırın. Bunun tersi $(u, v) \mapsto (1/u, v/u^3)$'tür. Sonuç, $x = \infty$'un üzerine yalnız bir nokta, $(u, v) = (0, 0)$ eklenmiş $y^2 = x^5 - 1$'dir; bu, Kısım 1.6'da $y$'nin iki değerinin büyük bir ilmek boyunca yer değiştirmesiyle uyuşur. Kapalı ve sınırlı olan $|x| \le 1$ ve $|u| \le 1$ parçalarının birleşimi olarak kompakttır. @exr:rsurf-infinity gereğince Hausdorff'tur. İki eğri de @prop:rsurf-hyperelliptic-chart gereğince bağlantılıdır ve bağlantılı bir yüzey, sonlu sayıda noktası çıkarılınca bağlantılı kalır. İki parça kesişir, bu yüzden sonuç bağlantılıdır. Her birinin sayılabilir bir tabanı olan iki açık kümenin birleşimi olarak, sayılabilir bir tabanı vardır. Demek ki kompakt bir Riemann yüzeyidir ve ona $y^2 = x^5 - 1$ demeyi sürdürürüz.

::: check chk:rsurf-projective-curves
1. Derecesi $d$ olan Fermat eğrisinin ve Klein kuartiğinin sonsuzdaki noktalarını bulun.
2. $xy = z^2$ koniğinin pürüzsüz olduğunu ve $\infty \mapsto (1 : 0 : 0)$ ile $t \mapsto (t^2 : 1 : t)$'nin $\mathbb{P}^1$'den onun üzerine birebir örten bir dönüşüm olduğunu gösterin.
3. $x^3 + y^3 = z^3$ Fermat kübiğinin $\mathbb{F}_2$ üzerindeki noktalarını sayın.
:::
