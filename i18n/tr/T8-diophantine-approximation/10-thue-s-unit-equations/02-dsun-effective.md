---
title: Çözümler için bir sınır
source: content/T8-diophantine-approximation/10-thue-s-unit-equations/02-dsun-effective.md
source_hash: "1df55e2b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir Thue denkleminin bütün çözümlerini, hesaplayabildiğimiz bir sayıyla sınırlarız. Araçlar, T2'deki birim teoremi ve Kısım 6.6'daki, logaritmalarda doğrusal formlar için bir alt sınırdır.

## Monik bir form ve cismi

$F$, derecesi $n \geq 3$, katsayıları tam sayı ve baş katsayısı $a_0$ olan indirgenemez bir form olsun. $G(X, y) = a_0^{n-1}F(X/a_0, y)$ formunun katsayıları tam sayı, baş katsayısı $1$'dir ve $F(x, y) = m$ eşitliği $G(a_0x, y) = a_0^{n-1}m$ verir. Bu yüzden $F$'nin monik olduğunu varsayabiliriz. O zaman $F(t, 1)$'in, cebirsel tam sayı olan bir $\theta$ kökü vardır. $K = \mathbb{Q}(\theta)$ olsun; gömmeleri $\sigma_1, \dots, \sigma_n$ olsun ve $\theta_l = \sigma_l(\theta)$ yazalım. $x, y$ tam sayıları için $\beta = x - \theta y$ ve $\beta_l = \sigma_l(\beta) = x - \theta_ly$ koyalım. O zaman $\operatorname{N}(\beta) = \beta_1\cdots\beta_n = F(x, y)$ olur; dolayısıyla bir çözüm, normu $m$ olan ve $\theta^2, \dots, \theta^{n-1}$ terimlerini içermeyen bir $\beta$ cebirsel tam sayısı verir.

@prop:unth-norm-equation gereğince normu $m$ olan elemanlar, normu $1$ olan birimler modülünde sonlu sayıda sınıfa ayrılır. @thm:unth-dirichlet gereğince birimler $\zeta\varepsilon_1^{b_1}\cdots\varepsilon_r^{b_r}$ biçimindedir; burada $\zeta$ bir birim kök, $\varepsilon_l$'ler sabit bir temel birimler sistemidir ve $r = r_1 + r_2 - 1$'dir. Dolayısıyla normu $\pm m$ olan elemanlardan oluşan öyle bir sonlu $M$ kümesi vardır ki normu $m$ olan her $\beta$ şu biçimdedir:
$$ \beta = \mu\,\varepsilon_1^{b_1}\cdots\varepsilon_r^{b_r}, \qquad \mu \in M,\ b_1, \dots, b_r \in \mathbb{Z} . $$ {#eq:dsun-beta-units}
Birim kök $\mu$'nün içine girer. Sonlu küme ve birimler hesaplanabilir (T2, Bölüm 7).

## Siegel özdeşliği

Üç farklı $i, j, k$ indisi için şu eşitlik geçerlidir:
$$ (\theta_i - \theta_k)\beta_j - (\theta_i - \theta_j)\beta_k = (\theta_j - \theta_k)\beta_i , $$ {#eq:dsun-siegel-identity}
bunu açarak görürüz. $\beta_i$ çok küçükse sol taraf neredeyse $0$'dır ve $\beta_j/\beta_k$ oranı, sabit olan $(\theta_i - \theta_j)/(\theta_i - \theta_k)$ sayısına çok yakındır. Bu oranın logaritması, logaritmalarda bir doğrusal formdur.

::: proposition prop:dsun-to-logarithms (Büyük bir çözümden küçük bir doğrusal forma) {lean="none: Mathlib has the unit theorem but no linear forms in logarithms"}
$F$ monik, indirgenemez ve derecesi $n \geq 3$ olsun; $m \neq 0$ olsun. Şu özelliğe sahip hesaplanabilir $Y_0 \geq 3$, $c_2, c_3 > 0$ sayıları ve cebirsel sayılardan oluşan sonlu bir $A$ kümesi vardır. $\lvert y\rvert \geq Y_0$ olan her çözüm için öyle farklı $i, j, k$ indisleri, bir $\alpha_0 \in A$ sayısı ve $\max_l\lvert b_l\rvert \leq c_3\log\lvert y\rvert$ koşulunu sağlayan $b_1, \dots, b_{r+1}$ tam sayıları vardır ki asal logaritmalarla yazılan
$$ \Lambda = \log\alpha_0 + b_1\log\alpha_1 + \dots + b_r\log\alpha_r + b_{r+1}\log(-1), \qquad \alpha_l = \frac{\sigma_j(\varepsilon_l)}{\sigma_k(\varepsilon_l)}, $$ {#eq:dsun-linear-form}
doğrusal formu $0 < \lvert\Lambda\rvert \leq c_2\lvert y\rvert^{-n}$ eşitsizliğini sağlar.
:::

İspatın planı:

1. Bir $\beta_i$ çarpanının büyüklüğü $\lvert y\rvert^{1-n}$ mertebesindedir, diğerlerinin hepsinin büyüklüğü ise yaklaşık $\lvert y\rvert$ kadardır.
2. Bu yüzden bütün $\log\lvert\beta_l\rvert$ sayıları $O(\log\lvert y\rvert)$ olur ve regülatör matrisi $b_l$'leri sınırlar.
3. Siegel özdeşliği, büyüklüğü $\lvert y\rvert^{-n}$ olan ve $1 + \Gamma = \alpha_0\alpha_1^{b_1}\cdots\alpha_r^{b_r}$ eşitliğini sağlayan bir $\Gamma \neq 0$ sayısı verir.
4. $\Lambda = \log(1 + \Gamma)$'dır ve $b_{r+1}$, $2\pi i$'nin katlarını sayar.

::: proof
$\gamma = \min_{l\neq l'}\lvert\theta_l - \theta_{l'}\rvert$ ve $M_0 = \lvert m\rvert^{1/n}$ olsun.

*Büyüklükler.* $\lvert y\rvert \geq 2M_0/\gamma$ olsun ve $i$, $\lvert\beta_i\rvert$ değeri en küçük olan bir indis olsun. @thm:dsun-thue ispatındaki gibi, $\lvert\beta_l\rvert \geq \gamma\lvert y\rvert/2$ eşitsizliği $l \neq i$ için geçerlidir ve @eq:dsun-small-factor gereğince $\lvert\beta_i\rvert \leq c_1\lvert y\rvert^{1-n}$ olur. Ayrıca $\lvert\beta_l\rvert \leq c_5\lvert y\rvert$ eşitsizliği bütün $l$'ler için $c_5 = M_0 + 2\max_l\lvert\theta_l\rvert$ ile geçerlidir, dolayısıyla $\lvert\beta_i\rvert \geq \lvert m\rvert(c_5\lvert y\rvert)^{1-n}$ olur. Demek ki $\bigl\lvert\log\lvert\beta_l\rvert\bigr\rvert \leq c_6\log\lvert y\rvert$ eşitsizliği, $\lvert y\rvert$ yeterince büyük olunca, bütün $l$'ler için geçerlidir.

*Üsler.* @eq:dsun-beta-units gereğince $\operatorname{Log}_K(\beta) - \operatorname{Log}_K(\mu) = \sum_lb_l\operatorname{Log}_K(\varepsilon_l)$ olur (@def:unth-log). $\operatorname{Log}_K(\varepsilon_l)$'lerin ilk $r$ koordinatından oluşan $r \times r$ matrisin determinantı $\pm R_K \neq 0$'dır (@def:unth-regulator). Bu matrisin tersi, $b_l$'leri $\beta$'nın ve sonlu sayıdaki $\mu$'nün eşleniklerinin logaritmalarıyla sınırlar. Dolayısıyla büyük $\lvert y\rvert$ için $\max_{l\leq r}\lvert b_l\rvert \leq c_7\log\lvert y\rvert$ olur.

*Küçük sayı.* $i$'den farklı $j \neq k$ indislerini seçelim. @eq:dsun-siegel-identity eşitliğini $(\theta_i - \theta_j)\beta_k$ ile bölelim:
$$ \Gamma = \frac{(\theta_i - \theta_k)\beta_j}{(\theta_i - \theta_j)\beta_k} - 1 = \frac{(\theta_j - \theta_k)\beta_i}{(\theta_i - \theta_j)\beta_k} . $$ {#eq:dsun-gamma}
Sağ taraf $0$ değildir, çünkü $\beta_i \neq 0$'dır; mutlak değeri de hesaplanabilir bir $c_8$ ile en çok $c_8\lvert y\rvert^{-n}$ olur. @eq:dsun-beta-units gereğince sol taraf $\alpha_0\alpha_1^{b_1}\cdots\alpha_r^{b_r} - 1$'dir; burada $\alpha_0 = \frac{(\theta_i - \theta_k)\sigma_j(\mu)}{(\theta_i - \theta_j)\sigma_k(\mu)}$ sonlu bir $A$ kümesini tarar.

*Logaritma.* $\lvert y\rvert$, $\lvert\Gamma\rvert \leq \frac12$ olacak kadar büyük olsun. Asal dal ile $\Lambda = \log(1 + \Gamma)$ koyalım. O zaman $\lvert\Lambda\rvert \leq \sum_{s\geq1}\lvert\Gamma\rvert^s/s \leq 2\lvert\Gamma\rvert$ olur ve $1 + \Gamma \neq 1$ olduğundan $\Lambda \neq 0$'dır. $\Lambda - \log\alpha_0 - \sum_lb_l\log\alpha_l$ farkı, $2\pi i$ ile bir $t$ tam sayısının çarpımıdır. Farktaki her sanal kısım mutlak değerce en çok $\pi$'dir, bu yüzden $2\pi\lvert t\rvert \leq \pi(2 + rc_7\log\lvert y\rvert)$ olur. $\log(-1) = \pi i$ olduğundan $b_{r+1} = 2t$ koyarız. Böylece $\lvert b_{r+1}\rvert \leq 2 + rc_7\log\lvert y\rvert$ olur ve bütün iddialar $c_2 = 2c_8$ ve uygun bir $c_3$ ile geçerlidir.
:::

Bütün $\theta_l$'ler gerçek olduğunda mutlak değerlerle çalışırız ve $\log(-1)$ terimi ortadan kalkar.

## Sınır

::: theorem thm:dsun-effective (Kısım 6.6'da ifade edilen sınırdan elde edilen etkin bir sınır) {lean="none: rests on a lower bound for linear forms in logarithms that Mathlib does not have"}
@thm:dbak-baker-wustholz teoremini varsayalım. $F$, derecesi $n \geq 3$ olan, tam sayı katsayılı, indirgenemez bir ikili form olsun ve $m \neq 0$ olsun. $F$ ve $m$'den hesaplanabilen öyle bir $Y$ sayısı vardır ki $F(x, y) = m$ denkleminin her tam sayı çözümü $\max(\lvert x\rvert, \lvert y\rvert) \leq Y$ eşitsizliğini sağlar.
:::

::: proof
$F$'nin monik olduğunu varsayabiliriz. $(x, y)$, $\lvert y\rvert \geq Y_0$ olan bir çözüm olsun ve $\Lambda$'yı @prop:dsun-to-logarithms önermesinden alalım. $\alpha_l = 1$ ya da $b_l = 0$ olan terimleri atalım. Diğer sayılar $F(t, 1)$'in, derecesi $d \leq n!$ olan parçalanma cismindedir ve sayıları en çok $r + 2 \leq n + 1$'dir. Bütün katsayılar mutlak değerce en çok $B = \max(3, c_3\log\lvert y\rvert)$ olur. $\Lambda \neq 0$ olduğundan @thm:dbak-baker-wustholz, $\log\lvert\Lambda\rvert > -C\log B$ eşitsizliğini sağlayan hesaplanabilir bir $C$ verir. Dolayısıyla $n\log\lvert y\rvert < \log c_2 + C\log\max(3, c_3\log\lvert y\rvert)$ olur. Sağ taraf $\log\log\lvert y\rvert$ gibi büyür, bu yüzden $\lvert y\rvert$ hesaplanabilir bir sayıyla sınırlıdır ve onunla birlikte $\lvert x\rvert \leq \lvert m\rvert^{1/n} + \max_l\lvert\theta_l\rvert\lvert y\rvert$ de sınırlıdır.
:::

Teorem Baker'a aittir ve 1968 tarihlidir [@baker1968b]. Bilinmeyen çözüm, doğrusal forma yalnızca $b_l$ üsleri yoluyla girer ve $e^{-C\log B}$ alt sınırı, $e^{-cB}$ biçimindeki üst sınırı yener. Sınır çok büyüktür ama Kısım 6.7'deki indirgeme onu aşağı çeker.

## Dereceden küçük bir üs

İspattaki $Y$ sınırı, $\lvert m\rvert$'nin her sabit kuvvetinden daha hızlı büyür. Feldman, doğrusal formlar için sınırları, $\lvert m\rvert$'nin bir kuvveti yetecek biçimde keskinleştirdi [@feldman1971].

::: theorem thm:dsun-feldman (Feldman, ispatsız) {lean="none: rests on a sharper lower bound for linear forms in logarithms that Mathlib does not have"}
$F$, derecesi $n \geq 3$ olan, tam sayı katsayılı, indirgenemez bir ikili form olsun. Yalnızca $F$'ye bağlı olan öyle hesaplanabilir $c, A > 0$ sayıları vardır ki her $m \neq 0$ tam sayısı için $F(x, y) = m$ denkleminin her çözümü $\max(\lvert x\rvert, \lvert y\rvert) \leq c\lvert m\rvert^A$ eşitsizliğini sağlar.
:::

::: corollary cor:dsun-effective-liouville (Feldman'ın üssü) {lean="none: rests on the stated theorem of Feldman"}
@thm:dsun-feldman teoremini varsayalım. $\alpha$, derecesi $n \geq 3$ olan gerçek bir cebirsel sayı olsun. $\alpha$'ya bağlı öyle hesaplanabilir $c > 0$ ve $\kappa < n$ sayıları vardır ki $\lvert\alpha - p/q\rvert > c/q^\kappa$ eşitsizliği bütün $p$ ve $q \geq 1$ tam sayıları için geçerlidir.
:::

::: proof
$F(x, y) = a_0(x - \alpha_1y)\cdots(x - \alpha_ny)$, $\alpha = \alpha_1$ sayısının minimal polinomunun, katsayıları aralarında asal tam sayılar olacak biçimde homojen yapılmış hâli olsun. $C$ ve $A$, @thm:dsun-feldman teoremindeki $c$ ve $A$ sayıları olsun ve $E = \lvert\alpha - p/q\rvert$ koyalım. $E \geq 1$ ise iddia her $c < 1$ için geçerlidir. $E < 1$ olsun. O zaman $m = F(p, q)$ tam sayısı $0$ değildir ve $c' = \lvert a_0\rvert\prod_{l\geq2}(\lvert\alpha\rvert + 1 + \lvert\alpha_l\rvert)$ olmak üzere $\lvert m\rvert \leq c'q^nE$ olur. $(p, q)$, $F(x, y) = m$ denkleminin bir çözümü olduğundan teorem $q \leq C\lvert m\rvert^A \leq C(c'q^nE)^A$ verir. Böylece $E \geq C^{-1/A}c'^{-1}q^{1/A-n}$ olur ve $\kappa = n - \frac1A$ işe yarar.
:::

$\kappa$ üssü $n$'nin ancak çok az altındadır. Bildiğimiz hakemli literatürde, derecesi $n \geq 3$ olan genel bir cebirsel sayı için Thue'nun ya da Roth'un üsleriyle hesaplanabilir hiçbir sabit bilinmemektedir. 2026-12-25 itibarıyla, 11 Aralık 2026 tarihli bir ön baskı Vojta sanısının etkin bir biçimini öne sürmektedir [@openai2026al]. Bu ön baskı hakemden geçmemiştir. Bizim kendi gözlemimize göre, doğru üzerinde, $\alpha$'nın eşlenikleri işaretli noktalar olarak alındığında, böyle bir eşitsizlik Roth teoreminde hesaplanabilir bir sabit verirdi. $\sqrt[3]2$ için Kısım 10.4 çok daha fazlasını verir.

::: check chk:dsun-effective
1. @eq:dsun-siegel-identity eşitliğini $n = 3$ için iki tarafı da açarak kontrol edin.
2. @prop:dsun-to-logarithms önermesinin ispatında $\Gamma$ neden $0$ olamaz?
3. @thm:dsun-feldman teoremindeki sınır $A = 100$ ile $F = x^3 - 2y^3$ için geçerliyse, @cor:dsun-effective-liouville hangi üssü verir?
:::
