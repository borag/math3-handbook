---
title: "Bir çember üzerindeki tam sayı noktaları"
source: content/N13-harmonic-analysis/11-restriction/08-hrs-torus.md
source_hash: "1ee08cf0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Yüzey ölçüsü olmayan bir teorem

$\mathbb{T}^2$ simidi üzerinde bir fonksiyonun dönüşümü $\mathbb{Z}^2$ üzerinde yaşar ve bir çember $\mathbb{Z}^2$'nin yalnızca sonlu sayıda noktasını içerir. Demek ki bir çembere kısıtlama her integrallenebilir fonksiyon için tanımlıdır. Soru, sabitin çembere bağlı olup olmadığıdır. Dual biçimi, frekansları tek bir çember üzerinde olan trigonometrik polinomlar için bir sınırdır.

::: theorem thm:hrs-zygmund (Zygmund teoremi) {lean="none: new; Mathlib has no bound of the L4 norm of trigonometric polynomials"}
$\Lambda \subset \mathbb{Z}^2$, $\mathbb{R}^2$'nin, merkezi de yarıçapı da keyfî olan tek bir çemberi üzerinde bulunan sonlu bir küme olsun. $c_k \in \mathbb{C}$ ile $P(x) = \sum_{k \in \Lambda} c_k e^{2\pi i k \cdot x}$ olsun. O zaman
$$ \lVert P \rVert_{L^4(\mathbb{T}^2)} \le 3^{1/4} \, \lVert P \rVert_{L^2(\mathbb{T}^2)} . $$ {#eq:hrs-zygmund}
:::

Sabit bütün çemberler için aynıdır. İspat, integrallerin yerine toplamlarla, Kısım 11.6'nınkidir. $P$'nin karesini alırız. Sonra bir noktayı, çemberin iki noktasının toplamı olarak yazmanın yollarını sayarız.

::: proof thm:hrs-zygmund
$z$ çemberin merkezi, $\Lambda$, yeni noktalar için $c_k = 0$ olmak üzere, çember üzerindeki bütün tam sayı noktaları ve $A = \sum_k |c_k|^2 = \lVert P \rVert_2^2$ olsun. $P^2$ fonksiyonunun katsayıları $b_m = \sum_{k + l = m} c_k c_l$'dir. Demek ki Parseval teoremi şunu verir:
$$ \lVert P \rVert_4^4 = \lVert P^2 \rVert_2^2 = \sum_{m} |b_m|^2 , \qquad b_m = \sum_{k + l = m} c_k c_l \quad (k, l \in \Lambda) . $$ {#eq:hrs-energy}

*$m \ne 2z$ olan toplamlar.* $k, l \in \Lambda$ ile $k + l = m$ olduğunu varsayalım. O zaman $k$ hem çemberin hem de onun $\xi \mapsto m - \xi$ altındaki görüntüsünün üzerindedir. Bu görüntü, yarıçapı aynı ve merkezi $m - z \ne z$ olan bir çemberdir. İki farklı çemberin en çok iki ortak noktası vardır. $k$ bunlardan biriyse $l = m - k$ ya ötekidir ya da $k$'ye eşittir. Demek ki $b_m$ ya $0$'dır, ya $k \ne l$ ile $2 c_k c_l$'dir ya da $c_k^2$'dir. Buradan
$$ \sum_{m \ne 2z} |b_m|^2 \le \sum_{\{k, l\}, \, k \ne l} 4 |c_k|^2 |c_l|^2 + \sum_k |c_k|^4 = 2 \sum_{k \ne l} |c_k|^2 |c_l|^2 + \sum_k |c_k|^4 \le 2A^2 . $$

*$m = 2z$ toplamı.* Şimdi $l = 2z - k$, $k$'nin karşısındaki noktadır. Cauchy-Schwarz eşitsizliği gereğince $|b_{2z}| \le \sum_k |c_k| |c_{2z - k}| \le A$'dır. Hepsi birlikte $\lVert P \rVert_4^4 \le 3A^2$ verir.
:::

::: example ex:hrs-circle-five ($|k| = 5$ çemberi)
$|k| = 5$ çemberinin $12$ tam sayı noktası vardır: $(\pm 5, 0)$, $(0, \pm 5)$, $(\pm 3, \pm 4)$ ve $(\pm 4, \pm 3)$. Bütün katsayılar $1$ olsun; demek ki $\lVert P \rVert_2^2 = 12$'dir. $144$ sıralı $(k, l)$ çifti $73$ farklı $m$ toplamı verir. Bunların $60$'ı için $b_m = 2$, $12$ tane $2k$ toplamı için $b_m = 1$ ve $b_0 = 12$'dir. Demek ki
$$ \lVert P \rVert_4^4 = 60 \cdot 4 + 12 \cdot 1 + 144 = 396 , \qquad \frac{\lVert P \rVert_4^4}{\lVert P \rVert_2^4} = \frac{396}{144} = 2.75 . $$
@fig:hrs-circle noktaları ve iki tür toplamı gösteriyor.
:::

::: figure fig:hrs-circle {fig=n13-hrs-circle width=0.95}
$|k| = 5$ üzerindeki $12$ tam sayı noktası. Solda: $m = (7, 1)$ noktası bunların yalnız bir çiftinin toplamıdır. Çember bu iki noktada, yarıçapı aynı ve merkezi $m$ olan kesikli çemberle buluşur. Sağda: merkezden geçen altı kiriş, toplamı $0$ olan çiftleri birleştirir.
:::

$0$ merkezli bir çemberin $N$ tam sayı noktasının hepsinin katsayısı $1$ ise oranın dördüncü kuvveti $3 - \frac3N$'dir (@exr:hrs-equal). $N$'si istenildiği kadar büyük çemberler vardır. Örneğin $|k|^2 = 5^j$ çemberinin $4(j + 1)$ tam sayı noktası vardır. Demek ki @eq:hrs-zygmund içindeki $3$ sayısının yerine daha küçüğü konamaz.

Dualite gereğince teorem bir kısıtlama teoremidir. $f \in L^{4/3}(\mathbb{T}^2)$ ve her $\rho > 0$ için
$$ \Big( \sum_{|k| = \rho} |\hat f(k)|^2 \Big)^{1/2} \le 3^{1/4} \, \lVert f \rVert_{4/3} . $$ {#eq:hrs-zygmund-dual}
Bunu görmek için $P$, çember üzerindeki katsayıları $\hat f(k)$ olan polinom olsun. Sol tarafın karesi $\int f \overline P$'dir ve bu en çok $\lVert f \rVert_{4/3} \lVert P \rVert_4$'tür. $\mathbb{R}^2$'de $\frac43$ üssüne izin yoktur. Simit kompakttır, dolayısıyla sonsuzda kayıp yoktur. $\mathbb{Z}^2$'deki çemberin bir noktaya büzülen yayları yoktur ve Kısım 11.3'ün deneme fonksiyonları burada bulunmaz.

## Açık olan

::: remark rem:hrs-conjectures (Bu bölümün ötesinde üç önerme) {lean="none: open statements or statements without proof here"}
1. Birim küre için *kısıtlama sanısı*, $p < \frac{2n}{n+1}$ ve $\frac{n+1}{p'} \le \frac{n-1}{q}$ ise $\lVert \hat f \rVert_{L^q(\sigma)} \le C \lVert f \rVert_p$'nin geçerli olduğunu söyler. Bunlar Kısım 11.3'ün iki koşuludur. $n = 2$ için bu, @thm:hrs-plane teoremidir. $n \ge 3$ için, Aralık 2026 itibarıyla, hakemli bir ispat bilinmemektedir. @eq:hrs-dual-bounds gereğince $q = 1$ durumu, her $s > \frac{2n}{n-1}$ için öyle bir $C$ sabiti olduğunu söyler ki
$$ \lVert Eg \rVert_{L^s(\mathbb{R}^n)} \le C \, \lVert g \rVert_{L^\infty(\sigma)} \qquad (g \in L^\infty(\sigma)) . $$ {#eq:hrs-restriction-conjecture}
$n = 3$ için bu, $s > 3$ aralığıdır. Kısım 11.4, $s \ge 4$ verir ve Guth bunu $s > 3.25$ için ispatladı [@guth2016]. Wang ve Wu'nun bir ön baskısı bunu $s > \frac{22}{7}$ için ispatlar [@wangwu2024]. OpenAI'ın 24 Eylül 2026 tarihli bir ön baskısı, $n = 3$ için sanıyı $q = p < \frac32$ durumunda iddia eder ve bu, buradaki $s > 3$ aralığının tamamını içerir [@openai2026ag]. Ön baskının ana teoremi $q > p$ olan çiftleri ifade etmez ve bu bölüm onu kullanmaz.
2. *Bochner-Riesz sanısı*, $a > \max(a(p), 0)$ ve $1 \le p \le \infty$ ise $B_1^a$'nın $n \ge 2$ olan $L^p(\mathbb{R}^n)$ üzerinde sınırlı olduğunu söyler. $n = 2$ için bunu Carleson ve Sjölin ispatladı [@carlesonsjolin1972]. $n \ge 3$ için, Aralık 2026 itibarıyla, hakemli bir ispat bilinmemektedir. OpenAI'ın 24 Eylül 2026 tarihli bir ön baskısı $n = 3$ için bir ispat iddia eder [@openai2026ah] ve bu bölüm onu kullanmaz.
3. *Ayrıştırma* (decoupling), Bourgain ve Demeter'in bir teoremidir [@bourgaindemeter2015]. $S$ birim küre olsun ve onun $\delta$-komşuluğunu, çapı yaklaşık $\delta^{1/2}$ olan $\tau$ parçalarına ayırın. $\hat f$ bu komşulukta yaşasın ve $f_\tau$, $f$'nin dönüşümü $\tau$'da olan parçası olsun. O zaman $2 \le s \le \frac{2(n+1)}{n-1}$ ve her $\varepsilon > 0$ için
$$ \lVert f \rVert_s \le C_\varepsilon \, \delta^{-\varepsilon} \, \Big( \sum_\tau \lVert f_\tau \rVert_s^2 \Big)^{1/2} . $$ {#eq:hrs-decoupling}
:::

OpenAI'ın 25 Ekim 2026 tarihli bir ön baskısı, her $n \ge 2$ için Bochner-Riesz sanısının bir ispatını iddia eder [@openai2026aj]. Ayrıca, $\frac{n+1}{p'} = \frac{n-1}{q}$ olan çiftler dışında, her $n \ge 2$ için kısıtlama sanısının bir ispatını iddia eder. Bu, @eq:hrs-restriction-conjecture eşitsizliğini içerir. Ön baskı yazım sırasında hakem değerlendirmesinden geçmemiştir ve bu bölüm onu kullanmaz.

@eq:hrs-decoupling içinde $s$'nin üst sınırı Stein ve Tomas'ın üssüdür. Hem kısıtlama sanısının hem de Bochner-Riesz sanısının, her yönde bir doğru parçası içeren ince kümeler için sonuçları vardır. Bölüm 12 bunu açıklar.

::: check chk:hrs-torus
1. @ex:hrs-circle-five içindeki $|k| = 5$ çemberi için hangi $m$'lerde $b_m = 1$'dir ve neden?
2. Bir doğru üzerinde bulunan $\Lambda = \{0, 1, \dots, N-1\} \times \{0\}$ kümesini alın. $c_k = 1$ için $\lVert P \rVert_4^4$, $N^2$ ile karşılaştırıldığında ne kadar büyüktür?
3. İspat, $k$ ve $l$'nin ikisinin de aynı çember üzerinde olduğunu nerede kullanır?
:::
