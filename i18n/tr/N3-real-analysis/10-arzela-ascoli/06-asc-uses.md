---
title: Diğer kullanımlar
source: content/N3-real-analysis/10-arzela-ascoli/06-asc-uses.md
source_hash: "24da8434"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım Arzelà-Ascoli teoremini üç başka yerde uygular. $c_0$ dizi uzayının kompakt kümelerini bulur, Lipschitz eğrileri arasında uzunluğu en küçük olan bir eğrinin var olduğunu ispatlar ve karmaşık analizdeki normal ailelere işaret eder.

## Dizi uzaylarının kompakt kümeleri

Bir dizi uzayı, kompakt bir küme üzerindeki sürekli fonksiyonların uzayı olabilir. Şu kümeyi alın:
$$ K = \{ 0 \} \cup \{ 1/n : n \ge 1 \} , $$
bu, $\mathbb{R}$'nin kompakt bir alt kümesidir. Bir $x \in c_0$ dizisine, $K$ üzerinde $f_x(1/n) = x_n$ ve $f_x(0) = 0$ olan $f_x$ fonksiyonunu karşılık getirin. $f_x$ fonksiyonu $1/n$ yalıtılmış noktalarında süreklidir ve $x_n \to 0$ olduğu için $0$'da da süreklidir. Tersine, $f(0) = 0$ olan her $f \in C(K)$, $c_0$ içindeki $x_n = f(1/n)$ dizisinden gelir. $x \mapsto f_x$ dönüşümü doğrusaldır ve sup normunu korur. Böylece $c_0$, $C(K)$ içinde kapalı olan $\{ f \in C(K) : f(0) = 0 \}$ alt uzayıyla özdeşleşir.

::: proposition prop:asc-c0-compact ($c_0$'ın kompakt kümeleri)
Bir $A \subseteq c_0$ kümesi, ancak ve ancak sınırlı ise ve kuyrukları düzgün olarak küçük ise göreli kompakttır; yani her $\varepsilon > 0$ için, bütün $n > N$ ve bütün $x \in A$ için $|x_n| < \varepsilon$ olacak biçimde bir $N$ vardır.
:::

::: proof
$c_0$'a karşılık gelen $C(K)$ alt uzayı kapalıdır. Bu yüzden $c_0$'ın bir kümesi, ancak ve ancak görüntüsü $C(K)$ içinde göreli kompakt ise $c_0$ içinde göreli kompakttır. @thm:asc-arzela-ascoli gereğince bu da ancak ve ancak görüntü sınırlı ve eş sürekli ise doğrudur. Bir $1/n$ noktasının $K$ içinde, $K$'nin başka hiçbir noktasını içermeyen bir yuvarı vardır, bu yüzden her aile $1/n$ noktasında eş süreklidir. $0$ noktasında eş süreklilik, her $\varepsilon > 0$ için, bütün $x \in A$ ve $t < \delta$ olan bütün $t \in K$ için $|f_x(t)| < \varepsilon$ olacak biçimde bir $\delta > 0$ ister. $N \ge 1/\delta$ alınırsa bu, bütün $n > N$ ve bütün $x \in A$ için $|x_n| < \varepsilon$ demektir.
:::

$c_n \ge 0$ ve $c_n \to 0$ olsun. Her $n$ için $|x_n| \le c_n$ olan $x \in c_0$ dizilerinin kümesi kapalıdır, $\max c_n$ ile sınırlıdır ve kuyrukları $\sup_{n > N} c_n$'den küçüktür. Dolayısıyla kompakttır. $\ell^2$ içinde aynı küme yalnızca $\sum c_n^2$ yakınsaksa kompakttır (@exr:cpt-l2-tails). $c_0$'ın $e_k$ birim vektörleri, kuyrukları küçük olmayan sınırlı bir küme oluşturur, çünkü $e_k$ dizisinin $k$. terimi $1$'dir. Bu, @cor:nsp-compact-ball ile uyumludur.

$1 \le p < \infty$ için $\ell^p$ içinde, kuyruklar $\sum_{n > N} |x_n|^p$ ile ölçülürse aynı test geçerlidir. Bir $A \subseteq \ell^p$ kümesi, ancak ve ancak sınırlı ise ve her $\varepsilon > 0$ için bütün $x \in A$ için $\sum_{n > N} |x_n|^p < \varepsilon^p$ olacak biçimde bir $N$ varsa göreli kompakttır. Tümüyle sınırlılık yoluyla ispat @exr:asc-lp-compact alıştırmasındadır. $\ell^p$ uzayı bir $C(K)$ uzayı değildir, bu yüzden bu test Arzelà-Ascoli teoreminden çıkmaz. Ama iki ispatın planı aynıdır: ilk $N$ terim için sonlu bir ağ ve geri kalanlar için düzgün bir sınır.

## Uzunluğu en küçük bir eğri

$\gamma \colon [0, 1] \to \mathbb{R}^n$ sürekli olsun. Eğrinin [uzunluk]{.idx}u şudur:
$$ \ell(\gamma) = \sup \Big\{ \sum_{i = 1}^{m} |\gamma(t_i) - \gamma(t_{i-1})| : 0 = t_0 < t_1 < \dots < t_m = 1 \Big\} , $$ {#eq:asc-length}
değerleri $[0, \infty]$ içindedir. $|\gamma(s) - \gamma(t)| \le L |s - t|$ olan bir eğri için $\ell(\gamma) \le L$ olur, çünkü her toplam en çok $L \sum (t_i - t_{i-1})$ kadardır. Uzunluk, düzgün yakınsaklığa göre sürekli değildir. $(0, 0)$ noktasından $(1, 1)$ noktasına giden ve $1/m$ büyüklüğünde $m$ basamağı olan merdivenin uzunluğu $2$'dir ve $m \to \infty$ iken bu merdivenler, uzunluğu $\sqrt2$ olan köşegene düzgün yakınsar. Düzgün bir limitte uzunluk azalabilir ama artamaz.

::: lemma lem:asc-length-lsc (Uzunluk alttan yarı süreklidir)
$\gamma_j$ ve $\gamma$, $[0, 1] \to \mathbb{R}^n$ sürekli eğrileri olsun ve $\gamma_j \to \gamma$ düzgün yakınsasın. O zaman $\ell(\gamma) \le \liminf_j \ell(\gamma_j)$ olur.
:::

::: proof
Bir $0 = t_0 < \dots < t_m = 1$ bölüntüsünü sabitleyin. @eq:asc-length içindeki her toplam $m + 1$ tane $\gamma(t_i)$ noktasına sürekli olarak bağlıdır, bu yüzden şu geçerlidir:
$$ \sum_{i = 1}^m |\gamma(t_i) - \gamma(t_{i-1})| = \lim_{j \to \infty} \sum_{i = 1}^m |\gamma_j(t_i) - \gamma_j(t_{i-1})| \le \liminf_{j \to \infty} \ell(\gamma_j) . $$
Bütün bölüntüler üzerinden supremum almak iddiayı verir.
:::

::: theorem thm:asc-shortest-curve (Uzunluğu en küçük bir eğri)
$K \subseteq \mathbb{R}^n$ kompakt olsun, $p, q \in K$ ve $L > 0$ olsun. $\Gamma$, $\gamma(0) = p$, $\gamma(1) = q$ olan ve bütün $s, t$ için $|\gamma(s) - \gamma(t)| \le L |s - t|$ koşulunu sağlayan $\gamma \colon [0, 1] \to K$ eğrilerinin kümesi olsun. $\Gamma$ boş değilse, $\Gamma$ içindeki eğrilerden birinin uzunluğu $\Gamma$ içindeki eğrilerin uzunluklarının en küçüğüdür.
:::

::: proof
$\Gamma$'yı sup normuyla $C([0, 1], \mathbb{R}^n)$ uzayının bir alt kümesi olarak düşünün. Bütün değerler sınırlı $K$ kümesinde olduğundan $\Gamma$ sınırlıdır. Bütün eğrileri için $\delta = \varepsilon/L$ alınabildiğinden eş süreklidir. Kapalıdır: $\Gamma$ içindeki eğrilerin düzgün limiti olan bir $\gamma$ eğrisinin değerleri kapalı $K$ kümesindedir, uç noktaları aynıdır ve Lipschitz sınırını sağlar, çünkü $|\gamma_j(s) - \gamma_j(t)| \le L|s - t|$ eşitsizliği limite geçer. Değerleri $\mathbb{R}^n$ içinde olan dönüşümler için @thm:asc-arzela-ascoli gereğince $\Gamma$ kompakttır.

$\lambda = \inf_{\gamma \in \Gamma} \ell(\gamma)$ olsun; bu, $[0, L]$ içinde bir sayıdır. $\ell(\gamma_j) \to \lambda$ olacak biçimde $\gamma_j \in \Gamma$ seçin. Bir alt dizi bir $\gamma \in \Gamma$ eğrisine düzgün yakınsar ve @lem:asc-length-lsc, $\ell(\gamma) \le \lambda$ verir. Böylece $\ell(\gamma) = \lambda$ olur.
:::

$L$ sınırı cevabı pek kısıtlamaz. Sonlu $\ell$ uzunluklu bir eğri, parametresi yayın uzunluğuyla orantılı olacak biçimde sabit hızla yeniden çizilebilir. Bu, aynı görüntüye sahip ve Lipschitz sabiti $\ell$ olan bir eğri verir. Bunu burada ispatlamıyoruz. $L$, $K$ içinde $p$'den $q$'ya giden bir eğrinin uzunluğundan küçük olmasın. O zaman teorem, $K$ içinde $p$'den $q$'ya giden sonlu uzunluklu bütün eğriler arasında uzunluğu en küçük olan bir eğri bulur.

::: example ex:asc-shortest-curve (Bir engelin çevresinden)
$K$, orijin merkezli $\tfrac12$ yarıçaplı açık daire çıkarılmış $[-1, 1]^2$ karesi olsun ve $p = (-1, -1)$, $q = (1, 1)$ olsun. $p$'den $q$'ya giden doğru parçası dairenin içinden geçer, bu yüzden $K$ içinde değildir. @thm:asc-shortest-curve gereğince uzunluğu en küçük olan bir eğri vardır. En kısa eğrinin önce çembere teğet bir doğru parçası boyunca, sonra çemberin bir yayı boyunca, sonra ikinci bir teğet doğru parçası boyunca gittiği gösterilebilir. Dairenin iki yanında birer tane olmak üzere böyle iki eğri vardır ve $(x, y) \mapsto (y, x)$ yansıması bunları birbirine dönüştürür. Yani uzunluğu en küçük olan eğri tek olmak zorunda değildir.
:::

İspat, en kısa eğrinin nasıl bulunacağını söylemez. Yalnızca minimize eden bir dizinin yakınsak bir alt dizisi olduğunu gösterir. Bu, varyasyonlar hesabının [doğrudan yöntem]{.idx}idir: kompaktlık Arzelà-Ascoli'den gelir, bir de minimize edilecek niceliğin alttan yarı sürekliliği gerekir.

## Normal aileler

Karmaşık analizde, $U \subseteq \mathbb{C}$ açık kümesi üzerindeki holomorf fonksiyonların bir ailesinde her dizinin, $U$'nun her kompakt alt kümesi üzerinde düzgün yakınsayan bir alt dizisi varsa, bu aileye [normal aile]{.idx} denir. N5'teki Montel teoremi, $U$'nun her kompakt alt kümesi üzerinde sınırlı olan bir ailenin normal olduğunu söyler. Cauchy integral formülü fonksiyonların türevlerini daha küçük bir kompakt küme üzerinde sınırlar, bu yüzden aile orada eş süreklidir. Sonra Arzelà-Ascoli teoremi ve artan bir kompakt küme dizisi üzerinde köşegen yöntemi alt diziyi verir. N5'teki Riemann dönüşüm teoremi, @thm:asc-shortest-curve ispatındaki gibi, böyle bir alt dizinin limiti olarak bir konform dönüşüm bulur.

::: check chk:asc-uses
1. $k \ge 1$ için $(1, \tfrac12, \dots, \tfrac1k, 0, 0, \dots)$ dizilerinin kümesi $c_0$ içinde göreli kompakt mıdır? $k$. ve $(k + 1)$. terimleri $1$ olan $(0, \dots, 0, 1, 1, 0, \dots)$ dizilerinin kümesi göreli kompakt mıdır?
2. $(0, 0)$'dan $(1, 1)$'e giden $m$ basamaklı merdivenin uzunluğunu ve merdivenin bir noktasından köşegene olan en büyük uzaklığı bulun.
3. @thm:asc-shortest-curve ispatı $K$'nin kapalı olduğunu nerede kullanır?
:::
