---
title: "d'Alembert formülü"
source: content/N9-partial-differential-equations/06-wave-equation/02-pwv-dalembert.md
source_hash: "b6480a16"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Varlık, teklik ve verilere bağımlılık

@eq:pwv-two-waves içinde, sonsuz bir tel üzerindeki verilere uyan $F$ ve $G$'yi arıyoruz. $t = 0$'da $F + G = g$ ve $c(F' - G') = h$ olması gerekir. İkinci koşul, $H$, $h$'nin bir ters türevi olmak üzere, $F - G = \frac1c H$ verir. Demek ki $F = \frac12 g + \frac{1}{2c} H$ ve $G = \frac12 g - \frac{1}{2c} H$'dir. İki dalganın toplamı bir sonraki teoremin formülüdür.

::: theorem thm:pwv-dalembert (d'Alembert formülü)
$c > 0$, $g \in C^2(\mathbb{R})$ ve $h \in C^1(\mathbb{R})$ olsun. Şunu alın:
$$ u(x, t) = \frac{g(x + ct) + g(x - ct)}{2} + \frac{1}{2c} \int_{x - ct}^{x + ct} h(y) \, dy . $$ {#eq:pwv-dalembert}

1. $u$ fonksiyonu $\mathbb{R}^2$ üzerinde $C^2$ sınıfındandır ve $u_{tt} = c^2 u_{xx}$ denklemini $u(x, 0) = g(x)$ ve $u_t(x, 0) = h(x)$ ile çözer.
2. $T > 0$ olsun. $\mathbb{R} \times [0, T]$ üzerinde bu verilerle $C^2$ sınıfından başka çözüm yoktur.
3. $\tilde u$, $\tilde g \in C^2(\mathbb{R})$ ve $\tilde h \in C^1(\mathbb{R})$ verileri için çözüm olsun. O zaman $0 \le t \le T$ ve bütün $x$'ler için şu geçerlidir:
$$ |u(x, t) - \tilde u(x, t)| \le \sup_{\mathbb{R}} |g - \tilde g| + T \sup_{\mathbb{R}} |h - \tilde h| . $$ {#eq:pwv-stability}
:::

::: lean thm:pwv-dalembert
:::

@eq:pwv-dalembert formülüne **d'Alembert formülü** (d'Alembert's formula) denir. N8'de $c = 1$ için formül vardır (@prop:fpde-dalembert). Burada yeni olan, $[0, T]$ üzerindeki kestirim ve, aşağıda, yalnızca sürekli olan verilerdir.

::: proof
*Madde 1.* Yukarıdaki $F$ ve $G$ fonksiyonları $C^2$ sınıfındandır, çünkü $H' = h$, $C^1$ sınıfındandır. Demek ki $u = F(x + ct) + G(x - ct)$, $C^2$ sınıfındandır ve denklemi çözer. $t = 0$'da $u = F + G = g$ ve $u_t = c(F' - G') = H' = h$'dir.

*Madde 2.* $w$ iki çözümün farkı olsun. $\mathbb{R} \times [0, T]$ üzerinde $C^2$ sınıfındandır ve denklemi, $t = 0$'da $w = w_t = 0$ ile çözer. $v = w_t + cw_x$ fonksiyonu $C^1$ sınıfındandır ve @eq:pwv-factors gereğince $v_t - cv_x = 0$'dır. Demek ki $s \mapsto v(x + ct - cs, s)$'nin türevi $[0, t]$ üzerinde $0$'dır ve şu geçerlidir:
$$ v(x, t) = v(x + ct, 0) = w_t(x + ct, 0) + cw_x(x + ct, 0) = 0 . $$
Demek ki $w_t + cw_x = 0$'dır. Şimdi $s \mapsto w(x - ct + cs, s)$'nin türevi $0$'dır ve $w(x, t) = w(x - ct, 0) = 0$'dır.

*Madde 3.* Doğrusallık gereğince $u - \tilde u$, $g - \tilde g$ ve $h - \tilde h$ ile @eq:pwv-dalembert ile verilir. İki değerin ortalaması en çok supremumdur. İntegral aralığının uzunluğu $2ct$'dir, dolayısıyla ikinci terim en çok $\frac{2ct}{2c} \sup|h - \tilde h|$'dir ve $t \le T$'dir.
:::

Tekliğin ispatı, $t = 0$'a kadar geriye doğru iki doğruyu izler. Çözümü yalnızca bu doğruların yakınında kullanır, dolayısıyla büyük $|x|$ için $u$'nun büyümesi üzerinde hiçbir koşul gerektirmez. 3\. maddedeki $T$ çarpanı gereklidir: $g = 0$ ve $h = 1$ için çözüm $u = t$'dir.

::: example ex:pwv-initial-speed (Bir aralıkta 1 başlangıç hızı)
$c = 1$ ve $g = 0$ olsun; $[-1, 1]$ üzerinde $h = 1$, başka yerlerde $h = 0$ olsun. Formül, $[x - t, x + t]$'nin $[-1, 1]$ içinde kalan parçasının uzunluğunun yarısını verir. $t < 1$ için bu, $|x| \le 1 - t$ orta parçasında $u = t$'dir. $t \ge 1$ için şu geçerlidir:
$$ u(x, t) = \begin{cases} 1 & \text{eğer } |x| \le t - 1 , \\ \frac12 (1 + t - |x|) & \text{eğer } t - 1 \le |x| \le t + 1 , \\ 0 & \text{eğer } |x| \ge t + 1 . \end{cases} $$
Örneğin $u(3, 2) = 0$, $u(3, 3) = \frac12$ ve $u(3, 4) = 1$'dir. $x = 3$'te tel $2$ anına kadar durgundur, $4$ anına kadar yukarı hareket eder ve sonra $1$ yüksekliğinde kalır. Geri dönmez. Dalga geçtikten sonra yükseklik $\frac12 \int_{\mathbb{R}} h$'dir.
:::

## Pürüzsüz olmayan veriler

Bu örnekteki $h$ hızı sıçrar ve çekilip bırakılan bir telin biçiminin bir köşesi vardır. Teorem böyle verileri kapsamaz. Formül onlar için hangi anlamda bir çözüm verir?

::: proposition prop:pwv-generalized (Sürekli veriler) {lean="none: Mathlib has no weak or generalized solutions of the wave equation with continuous data"}
$g$ ve $h$, $\mathbb{R}$ üzerinde sürekli olsun ve $u$, $t \ge 0$ için @eq:pwv-dalembert ile verilsin.

1. $g_k \in C^2(\mathbb{R})$ ve $h_k \in C^1(\mathbb{R})$ olsun ve her sınırlı aralık üzerinde düzgün olarak $g_k \to g$ ve $h_k \to h$ olsun. O zaman bu veriler için $u_k$ çözümleri, $\mathbb{R} \times [0, \infty)$'un her sınırlı alt kümesi üzerinde düzgün olarak $u$'ya yakınsar.
2. Böyle $g_k$ ve $h_k$ vardır.
:::

::: proof
$|x| \le R$ ve $0 \le t \le T$ olan bir nokta için formül yalnızca $I = [-R - cT, R + cT]$ üzerindeki verileri kullanır. Teoremin 3. maddesindeki gibi, orada $|u_k - u| \le \max_I |g_k - g| + T \max_I |h_k - h|$'dir ve bu $0$'a yakınsar. 2\. madde için $g_k(x)$, $k^2 \int_0^{1/k} \int_0^{1/k} g(x + y + z) \, dy \, dz$ çifte ortalaması ve $h_k(x) = k \int_0^{1/k} h(x + y) \, dy$ olsun. Bu fonksiyonlar $C^2$ ve $C^1$ sınıfındandır. Sınırlı aralıklar üzerinde düzgün yakınsarlar, çünkü $g$ ve $h$ kompakt aralıklar üzerinde düzgün süreklidir.
:::

Demek ki $u$ çözümlerin bir limitidir ve verilerin nasıl pürüzsüzleştirildiğine bağlı değildir. $u$'ya $g$ ve $h$ verileri için *genelleştirilmiş çözüm* deriz. Süreklidir ve $t = 0$'da $g$'ye eşittir, ama denklemdeki türevleri olmayabilir. $g$'nin bir köşesinde $u_t(x, 0) = h(x)$ bile geçerli olmayabilir, çünkü $\frac{1}{2t}\big( g(x + ct) + g(x - ct) - 2g(x) \big)$'in $0$'a yakınsaması gerekmez. $h$ sınırlı ve sonlu sayıda sıçramalı ise integraller uygun sınırlı $h_k$'ler için yine yakınsar ve aynı sözcükleri kullanırız.

## Bağımlılık bölgesi ve etki bölgesi

::: definition def:pwv-domains (Bağımlılık bölgesi, etki bölgesi)
$t > 0$ olsun. $(x, t)$ noktasının **bağımlılık bölgesi** (domain of dependence), $t = 0$ doğrusunun $[x - ct, x + ct]$ aralığıdır. $t = 0$ doğrusunun bir $K \subseteq \mathbb{R}$ kümesinin **etki bölgesi** (range of influence), $t \ge 0$ ve bir $y \in K$ için $|x - y| \le ct$ olan bütün $(x, t)$'lerin kümesidir.
:::

::: lean def:pwv-domains
:::

@fig:pwv-domains ikisini de gösteriyor. $u(x, t)$ değeri yalnızca bağımlılık bölgesindeki verilere bağlıdır. $g$ ve $h$, $K$'nin dışında $0$ ise $K$'nin etki bölgesinin dışında $u = 0$'dır. Demek ki hiçbir sinyal $c$'den hızlı değildir.

::: figure fig:pwv-domains {fig=n9-pwv-domains width=0.95}
Hız $c = 1$'dir. (a) $(3, 2)$'nin bağımlılık bölgesi $[1, 5]$'tir. (b) $[1, 2]$'nin etki bölgesi $x = 1 - t$ ve $x = 2 + t$ doğruları arasındadır.
:::

\(a) parçasındaki üçgen, $(3, 2)$ noktasına daha güçlü bir anlamda aittir. İçindeki her noktanın bağımlılık bölgesi $[1, 5]$ içindedir. Demek ki $[1, 5]$ üzerindeki veriler $u$'yu bütün üçgende belirler.

## Paralelkenar kuralı

::: proposition prop:pwv-parallelogram (Paralelkenar kuralı) {lean="none: needs the general solution F(x + ct) + G(x - ct) of the wave equation on an open set, which Mathlib does not have"}
$W \subseteq \mathbb{R}^2$ açık ve $u \in C^2(W)$ olsun. O zaman $u$, ancak ve ancak
$$ u(x, t) + u\big( x + c(\alpha - \beta), \, t + \alpha + \beta \big) = u(x + c\alpha, \, t + \alpha) + u(x - c\beta, \, t + \beta) $$ {#eq:pwv-parallelogram}
eşitliği, köşeleri bu dört nokta olan kapalı paralelkenarın $W$ içinde kaldığı bütün $\alpha, \beta > 0$ ve $(x, t)$'ler için geçerli ise, $W$ üzerinde $u_{tt} = c^2 u_{xx}$ denklemini çözer.
:::

Paralelkenarın kenarları, @fig:pwv-parallelogram içindeki gibi, $x \pm ct = \text{sabit}$ doğrularının parçalarıdır. $u = F(x + ct)$ için iki köşe çiftinin değerleri eşittir ve kural geçerlidir. $G(x - ct)$ için de aynısı doğrudur. @exr:pwv-parallelogram iki yönün de ispatını ister.

::: figure fig:pwv-parallelogram {fig=n9-pwv-parallelogram width=0.6}
$c = 1$, $(x, t) = (2, 0.5)$, $\alpha = 1.5$ ve $\beta = 1$ için @eq:pwv-parallelogram kuralı. İki dolu noktadaki değerlerin toplamı, iki boş noktadaki toplama eşittir.
:::

Kuralda hiçbir türev geçmez, dolayısıyla yalnızca sürekli olan bir fonksiyon onu sağlayabilir. Genelleştirilmiş çözümler sağlar: kural $u_k$'den limite geçer. Kuralı sıçramalı şema için yeniden kullanacağız.

::: check chk:pwv-dalembert
1. $c = 2$, $g(x) = x^2$ ve $h(x) = x$ olsun. $u$'yu bulun ve denklemi ve verileri kontrol edin.
2. Veriler $[-1, 1]$'in dışında $0$'dır ve $c = 1$'dir. $h = 0$ ise tel $x = 10$'da hangi anlarda hareket edebilir? Ya $h \ne 0$ ise?
3. İki problemin $g$ verileri en çok $0.01$, $h$ verileri en çok $0.02$ kadar farklıdır. $5$ anında çözümler birbirinden ne kadar uzak olabilir?
:::
