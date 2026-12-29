---
title: Green temsili
source: content/N24-integral-equations/05-boundary-integral-equations/02-layr-green.md
source_hash: "7ae534c4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir eğrinin içindeki bir harmonik fonksiyon, eğri üzerindeki iki integralin toplamıdır. Biri fonksiyonun eğri üzerindeki değerlerini, öteki normal türevini içerir. Bunu ispatlamadan önce eğrinin ne olduğunu saptarız ve düzlemi eğrinin yakınında inceleriz.

## Eğri ve komşuluğu

Bu bölümde $\Gamma$, bir [$C^2$ sınıfından kapalı eğri]{.idx}dir. Bu, $2\pi$ periyotlu, $C^2$ sınıfından, bütün $t$'ler için $\gamma'(t) \ne 0$ olan ve $[0, 2\pi)$ üzerinde birebir olan bir $\gamma \colon \mathbb{R} \to \mathbb{R}^2$ fonksiyonunun izidir. Jordan eğri teoremi (@thm:jordan-curve) gereğince $\Gamma$'nın tümleyeni, sınırlı olan $\Omega$ iç bölgesinden ve $\Omega'$ dış bölgesinden oluşur. İkisi de açık ve yol bağlantılıdır ve $\Gamma$ bunların her birinin sınırıdır.

Birim teğet vektör için $T = \gamma'/|\gamma'|$, bunun sağ tarafındaki normal için $n = (T_2, -T_1)$ yazarız. Parametrenin yönünü, $n$ vektörü $\Omega$'dan dışarı bakacak biçimde seçeriz; @lem:layr-tube, iki yönden birinin bunu yaptığını gösterir. O zaman $\Omega$ eğrinin solundadır. Uzunluk elemanı $ds = |\gamma'(t)| \, dt$'dir ve $|\Gamma|$, $\Gamma$'nın uzunluğudur. $x = \gamma(t)$'deki normal için $n(t)$ ya da $n(x)$ yazarız ve $\Gamma$ üzerindeki başka fonksiyonlar için de aynısını yaparız.

$n \cdot n = 1$ olduğundan $n'(t)$ türevi $n(t)$'ye ortogonaldir. Demek ki şunu sağlayan sürekli bir $\kappa$ fonksiyonu vardır:
$$ n'(t) = \kappa(t) \, |\gamma'(t)| \, T(t) , \qquad \gamma''(t) \cdot n(t) = - \kappa(t) \, |\gamma'(t)|^2 . $$ {#eq:layr-curvature}
İkinci formül $\gamma' \cdot n = 0$'ın türevidir. $\kappa(t)$ sayısı, @eq:cur-signed-curvature içindeki işaretiyle eğriliktir. $r$ yarıçaplı bir çember için $\kappa = \frac1r$'dir ve $\Omega$'nın bir girintisinin olduğu yerde $\kappa < 0$'dır.

::: lemma lem:layr-tube (Eğrinin komşuluğu) {lean="none: the library has no Jordan curve theorem and no parallel curves"}
Şu özellikleri olan $C \ge 1$ ve $\varepsilon_0 > 0$ sayıları vardır.

1. $|t - \tau| \le \pi$ ise $\frac1C |t - \tau| \le |\gamma(t) - \gamma(\tau)| \le C |t - \tau|$'dur.
2. $x, y \in \Gamma$ için $|(x - y) \cdot n(y)| \le C |x - y|^2$ ve $|n(x) - n(y)| \le C |x - y|$'dir.
3. $F(t, s) = \gamma(t) + s \, n(t)$ fonksiyonu $t \in [0, 2\pi)$ ve $|s| < \varepsilon_0$ için birebirdir ve değerleri, $\Gamma$'yı içeren bir açık küme oluşturur. $t$, $2\pi$ modülünde alındığında ters fonksiyonun sürekli türevleri vardır. $\gamma$'nın iki yönünden biri için, bütün $t$'ler için, $s < 0$ iken $F(t, s) \in \Omega$ ve $s > 0$ iken $F(t, s) \in \Omega'$ olur.
4. $|s| < \varepsilon_0$ ile $x = F(t, s)$ ise $\gamma(t)$, $\Gamma$'nın $x$'e en yakın olan tek noktasıdır ve bu uzaklık $|s|$'dir.
5. $0 < |s| < \varepsilon_0$ için, noktaları $F(t, s)$ olan $\Gamma_s$ [paralel eğri]{.idx}si, $C^1$ sınıfından bir basit kapalı eğridir. $F(t, s)$'deki birim normali $n(t)$, uzunluk elemanı $(1 + s \kappa(t)) \, ds(t)$'dir. $\Gamma_s$'nin $\Omega_s$ iç bölgesi, $s < 0$ ise $\Omega$'dan $s \le \sigma < 0$ olan $F(t, \sigma)$ noktaları çıkarılınca kalan küme, $s > 0$ ise $\Omega$ ile $0 \le \sigma < s$ olan $F(t, \sigma)$ noktalarının birleşimidir.
:::

::: proof
*Madde 1.* $\frac{\gamma(t) - \gamma(\tau)}{t - \tau} = \int_0^1 \gamma'(\tau + \sigma (t - \tau)) \, d\sigma$ oranı, $|t - \tau| \le \pi$ için $(t, \tau)$'nun sürekli bir fonksiyonudur ve $t = \tau$ için değeri $\gamma'(t)$'dir. Hiçbir yerde 0 değildir ve iki değişkende birlikte periyodu $2\pi$'dir. Demek ki mutlak değerinin pozitif bir minimumu ve sonlu bir maksimumu vardır.

*Madde 2.* $|t - \tau| \le \pi$ ile $x = \gamma(t)$ ve $y = \gamma(\tau)$ olsun. Taylor formülü gereğince $\gamma(t) - \gamma(\tau) - \gamma'(\tau)(t - \tau)$'nun mutlak değeri en çok $\frac12 \max |\gamma''| \, |t - \tau|^2$'dir ve $\gamma'(\tau) \cdot n(\tau) = 0$'dır. Bu ve madde 1 birinci sınırı verir. İkincisi, $|n(t) - n(\tau)| \le \max |n'| \, |t - \tau|$ ile madde 1'den çıkar. $C$'yi, bütün bu sınırlar geçerli olacak kadar büyük alırız.

*Madde 3.* $n$ fonksiyonu $C^1$ sınıfındandır, dolayısıyla $F$ de öyledir. @eq:layr-curvature gereğince
$$ \partial_t F = (1 + s \kappa(t)) \, \gamma'(t) , \qquad \partial_s F = n(t) . $$ {#eq:layr-tube-derivative}
$|s| \max |\kappa| < 1$ olsun. O zaman iki vektör doğrusal bağımsızdır, dolayısıyla @thm:inverse-function gereğince $F$ her noktanın yakınında birebirdir, değerleri bir komşuluğu doldurur ve oradaki ters fonksiyon $C^1$ sınıfındandır. $F$'nin bütün küçük $|s|$'ler için birebir olduğunu gösterelim. Değilse, $F(t_j, s_j) = F(t_j', s_j')$ ve $(t_j, s_j) \ne (t_j', s_j')$ olan $s_j, s_j' \to 0$ ve $t_j, t_j' \in [0, 2\pi)$ vardır. Bir alt dizi için $[0, 2\pi]$'de $t_j \to t$ ve $t_j' \to t'$ olur ve o zaman $\gamma(t) = \gamma(t')$'dür. Demek ki $2\pi$ modülünde $t = t'$'dür ve bu, büyük $j$ için, $F$'nin $(t, 0)$ yakınında birebir olmasıyla çelişir.

Demek ki $F$, bir $\varepsilon_0$ için $|s| < \varepsilon_0$ iken birebirdir. $s < 0$ olan noktalar bağlantılı bir $A$ kümesi oluşturur (bir dikdörtgenin görüntüsü); $s > 0$ olan noktalar da bağlantılı bir $A'$ kümesi oluşturur. Bunların hiçbiri $\Gamma$ ile kesişmez, dolayısıyla her biri ya $\Omega$'nın ya da $\Omega'$'nın içindedir. $\Gamma$'nın noktaları hem $\Omega$'nın hem $\Omega'$'nın sınır noktalarıdır ve $F$'nin değerleri $\Gamma$'nın bir komşuluğunu doldurur. Demek ki $A, A'$ kümelerinden biri $\Omega$'nın, öteki $\Omega'$'nın içindedir. $\gamma$'nın yönünü değiştirirsek $n$ işaret değiştirir ve iki küme yer değiştirir.

*Madde 4.* $\Gamma$ kompakt olduğundan $x$'e en yakın bir $\gamma(t') \in \Gamma$ noktası vardır. Uzaklığı en çok $|s| < \varepsilon_0$'dır. $|x - \gamma|^2$'nin $t'$'deki türevi 0'dır, dolayısıyla $x - \gamma(t')$, $\gamma'(t')$'ye ortogonaldir. Buradan $x = F(t', s')$ çıkar; burada $|s'|$ uzaklıktır. Madde 3 gereğince $t' = t$ ve $s' = s$'dir.

*Madde 5.* @eq:layr-tube-derivative gereğince $t \mapsto F(t, s)$'nin türevi, $\gamma'(t)$'nin pozitif bir katıdır. Demek ki $\Gamma_s$, teğet vektörü $T(t)$ ve uzunluk elemanı verilen eleman olan, $C^1$ sınıfından bir basit kapalı eğridir. $s < 0$ olsun, $\Omega_s$ lemmadaki küme olsun ve $W_s$; $\Omega'$, $\Gamma$ ve $s < \sigma < 0$ olan $F(t, \sigma)$ noktalarının birleşimi olsun. O zaman düzlemden $\Gamma_s$ çıkarılınca kalan küme, ayrık $\Omega_s$ ve $W_s$ kümelerinin birleşimidir. $W_s$ açıktır, çünkü $\Omega'$ ile $s < \sigma < \varepsilon_0$ olan $F(t, \sigma)$ noktalarının birleşimidir. Bu iki küme bağlantılıdır ve ortak noktaları vardır, dolayısıyla $W_s$ bağlantılıdır. $\Omega_s$'nin tümleyeni, kapalı olan $\Omega' \cup \Gamma$ ile $s \le \sigma \le 0$ olan $F(t, \sigma)$'ların kompakt kümesinin birleşimidir. Demek ki $\Omega_s$ açıktır. @thm:jordan-curve gereğince düzlemden $\Gamma_s$ çıkarılınca kalan kümenin tam olarak iki bağlantılı parçası vardır. Biri, sınırlı olmayan $W_s$'dir. Demek ki öteki, yani iç bölge, $\Omega_s$'dir. Küçük $\delta > 0$ için $F(t, s + \delta)$ noktaları $\Omega_s$'nin içinde değildir, dolayısıyla $n(t)$, $\Omega_s$'den dışarı bakar. $s > 0$ için ispat, $\Omega$ ile $\Omega'$'nın yerleri değiştirilerek aynıdır.
:::

@fig:layr-parallel, $s$'nin neden küçük olması gerektiğini gösteriyor. Yarı eksenleri 2 ve 1 olan elipste en büyük eğrilik, uzun eksenin uçlarında, $\frac{a}{b^2} = 2$'dir. $s < -\frac12$ için $1 + s\kappa$ çarpanı orada negatiftir ve $\Gamma_s$ eğrisi kendini keser.

::: figure fig:layr-parallel {fig=n24-layr-parallel width=0.8}
Yarı eksenleri 2 ve 1 olan elips ile onun $s = .3$, $s = -.3$ ve $s = -.8$ için paralel eğrileri. Her kısa çizgi bunların hepsine diktir. $s = -.8$ için olan eğrinin dört sivri noktası vardır ve eğri kendini keser.
:::

İki sonuç bu bölümün her kısmında kullanılır. Birincisi, akı içeren bir formüldür. $G$, $\Gamma_s$'yi ve onun $\Omega_s$ iç bölgesini içeren bir açık küme üzerinde $C^1$ sınıfından bir alan olsun. @prop:green-flux-form ve madde 5 gereğince
$$ \int_{\Omega_s} \operatorname{div} G \, dx = \int_\Gamma G(y + s \, n(y)) \cdot n(y) \, (1 + s \kappa(y)) \, ds(y) . $$ {#eq:layr-flux}
Bütün paralel eğriler $\Gamma$'nın parametresini taşır, dolayısıyla bu, sabit $\Gamma$ eğrisi üzerinde bir integraldir. İkinci sonuç bir eşitsizliktir. $x \in \mathbb{R}^2$ olsun, $x_0$, $\Gamma$'nın $x$'e en yakın bir noktası olsun ve $y \in \Gamma$ olsun. O zaman $|x - x_0| \le |x - y|$'dir ve dolayısıyla
$$ |x_0 - y| \le |x_0 - x| + |x - y| \le 2 \, |x - y| . $$ {#eq:layr-near}

## Temel çözüm

Düzlemin 0 noktasındaki bir birim yükün potansiyeli şudur:
$$ \Phi(x) = \frac{1}{2\pi} \log \frac{1}{|x|} , \qquad x \ne 0 . $$ {#eq:layr-phi}
Buna Laplace denkleminin [temel çözüm]{.idx}ü denir. $\nabla \Phi(x) = - \frac{x}{2\pi |x|^2}$'dir ve $\Phi$, $x \ne 0$ için harmoniktir. $x \ne y$ ve bir $n(y)$ birim vektörü için zincir kuralı şunu verir:
$$ \frac{\partial \Phi(x - y)}{\partial n(y)} = - \nabla \Phi(x - y) \cdot n(y) = \frac{(x - y) \cdot n(y)}{2\pi |x - y|^2} . $$ {#eq:layr-dipole}
Bu, @eq:layr-opening-kernel içindeki çekirdektir. $n(y)$ yönünde birbirine yakın duran, zıt işaretli iki yükün potansiyelidir.

::: remark rem:layr-signs (İşaretler)
Bu işaretle $\Phi$, yükünün yakınında büyük ve pozitiftir ve $\nabla \Phi$'nin 0 çevresindeki bir çemberden dışarı akısı $-1$'dir. $n$ normali, dışarıda çalıştığımızda da $\Omega$'dan dışarı bakar. Bazı kitaplarda $\Phi$'nin ya da $n$'nin işareti terstir. O zaman sonraki kısımların $\pm \frac12 \varphi$ terimleri işaret değiştirir. N8 ve N9 bu bölümün işaretini, $-\Delta\Phi = \delta$ ile, kullanır. N7'de $\Delta$'nın temel çözümü vardır; o $-\Phi$'dir.
:::

## Temsil

Bir harmonik fonksiyonun $\Gamma$ üzerindeki normal türevi çoğu zaman yalnızca bir taraftan limit olarak vardır. İyi durum için bir ada gerek duyarız.

::: definition def:layr-normal-derivative (Bir taraftan normal türev) {lean="none: the library has no closed curves of class C^2 and no boundary limits along their normals"}
$v$, $\Omega$'da harmonik olsun. $v$, $\Omega \cup \Gamma$ üzerinde sürekli bir fonksiyona genişliyorsa ve aşağıdaki koşul sağlanıyorsa, $v$ fonksiyonunun içeriden [normal türev]{.idx}i $g$'dir:
$$ \lim_{s \to 0, \, s < 0} \; n(y) \cdot \nabla v(y + s \, n(y)) = g(y) \qquad \text{düzgün olarak, şunlar için: } y \in \Gamma . $$ {#eq:layr-normal-derivative}
$\partial_n^{\mathrm{in}} v = g$ yazarız. $v$, $\Omega'$'da harmonikse ve $\Omega' \cup \Gamma$'ya sürekli olarak genişliyorsa ve $s > 0$ için limit düzgün olarak varsa, bu limit $\partial_n^{\mathrm{ex}} v$ dışarıdan normal türevidir. Normal, iki durumda da aynıdır.
:::

$g$ fonksiyonu, sürekli fonksiyonların düzgün limiti olarak süreklidir. $v$ ve $\nabla v$, $\Gamma$'ya sürekli olarak genişliyorsa $\partial_n^{\mathrm{in}} v = n \cdot \nabla v$'dir. Bu durumda $v$'nin $\Gamma$'ya kadar $C^1$ sınıfından olduğunu söyleriz.

::: theorem thm:layr-representation (Green temsili) {lean="none: the library has no Green formula for a region bounded by a closed curve"}
$u$, $\Omega$'da harmonik olsun ve içeriden bir $\partial_n u = \partial_n^{\mathrm{in}} u$ normal türevi olsun. O zaman
$$ \int_\Gamma \Big( \Phi(x - y) \, \partial_n u(y) - u(y) \, \frac{\partial \Phi(x - y)}{\partial n(y)} \Big) \, ds(y) = \begin{cases} u(x) & \text{şunlar için: } x \in \Omega , \\ 0 & \text{şunlar için: } x \in \Omega' . \end{cases} $$ {#eq:layr-representation}
Ayrıca $\int_\Gamma \partial_n u \, ds = 0$'dır.
:::

::: proof
Sabit $x$ için $G(y) = \Phi(x - y) \, \nabla u(y) - u(y) \, \nabla_y \Phi(x - y)$ olsun. $y \in \Omega$, $y \neq x$ için hem $u$ hem $y \mapsto \Phi(x - y)$ harmoniktir. Demek ki orada $\operatorname{div} G = \Phi \Delta u - u \Delta \Phi = 0$'dır.

*Dışarıda.* $x \in \Omega'$ ve $s < 0$ olsun. $G$ alanı, $\Gamma_s$ ve $\Omega_s$'yi içeren $\Omega$ üzerinde $C^1$ sınıfındandır. Demek ki @eq:layr-flux eşitliğinin sağ tarafı 0'dır. $s \to 0$ iken $u(y + s \, n(y))$ fonksiyonu ve $\nabla u(y + s \, n(y))$'nin normal bileşeni, varsayım gereğince $y$'ye göre düzgün yakınsar. $x \notin \Gamma$ olduğundan $\Phi(x - y - s \, n(y))$ fonksiyonları ve gradyanları da düzgün yakınsar. Limit, 0 değeriyle @eq:layr-representation olur.

*İçeride.* $x \in \Omega$ olsun ve $r$, $x$ çevresindeki $r$ yarıçaplı kapalı disk $\Omega$'nın içinde olacak kadar küçük olsun. Küçük $|s|$ için bu disk $\Omega_s$'nin içindedir. @prop:green-flux-form önermesini, $\Omega_s$'den bu disk çıkarılınca kalan küme için kullanırız. Önerme, $G$'nin $\Gamma_s$'den geçen akısının, $G$'nin $|y - x| = r$ çemberinden dışarı akısına eşit olduğunu söyler. Çember üzerinde normal $\frac{y - x}{r}$'dir. Orada $\Phi(x - y) = \frac{1}{2\pi} \log \frac1r$ sabittir ve $\nabla_y \Phi(x - y) \cdot \frac{y - x}{r} = - \frac{1}{2\pi r}$'dir. Demek ki akı şudur:
$$ \frac{1}{2\pi} \log \frac1r \int_{|y - x| = r} \nabla u \cdot \frac{y - x}{r} \, ds(y) + \frac{1}{2\pi r} \int_{|y - x| = r} u(y) \, ds(y) = 0 + u(x) . $$
Birinci integral, $\operatorname{div} \nabla u = 0$ olduğundan, disk için @prop:green-flux-form gereğince 0'dır ve ikinci terim @thm:harm-mean-value gereğince $u(x)$'tir. $s \to 0$ limiti önceki gibidir.

Son ifade, $\nabla u$ alanıyla @eq:layr-flux eşitliğinden aynı yolla çıkar.
:::

Formül, $\Gamma$ üzerinde hem $u$'yu hem $\partial_n u$'yu içerir. Ama ikisini birden seçemeyiz. @cor:harm-uniqueness gereğince $u$'nun $\Gamma$ üzerindeki değerleri $\Omega$'da $u$'yu, dolayısıyla $\partial_n u$'yu belirler. Demek ki formül bir sınır değer problemini çözmez. Bize hangi fonksiyonları kullanacağımızı söyler: $\Gamma$ üzerinde $\Phi$ ile ve onun normal türeviyle alınan integraller.

## Gauss lemması

$u = 1$ için temsil, yalnızca eğri üzerine bir ifadedir. Üçüncü bir durumu da vardır.

::: lemma lem:layr-gauss (Gauss) {lean="none: the library has no Jordan curve theorem and no flux through a closed curve"}
$$ \int_\Gamma \frac{\partial \Phi(x - y)}{\partial n(y)} \, ds(y) = \begin{cases} -1 & \text{şunlar için: } x \in \Omega , \\ -\frac12 & \text{şunlar için: } x \in \Gamma , \\ 0 & \text{şunlar için: } x \in \Omega' . \end{cases} $$ {#eq:layr-gauss}
$x \in \Gamma$ için integrand sınırlıdır ve integral olağan bir integraldir.
:::

::: proof
Birinci ve üçüncü durum, $u = 1$ ile @thm:layr-representation olur. $x \in \Gamma$ olsun. İntegrand, @lem:layr-tube içindeki madde 2 gereğince $\frac{C}{2\pi}$ ile sınırlıdır. $\nabla_y \Phi(x - y) = - \frac{y - x}{2\pi |y - x|^2}$'nin tekilliğini bir çarpanla kaldırırız. $\chi \colon [0, \infty) \to [0, 1]$, $C^1$ sınıfından olsun, $[0, \frac12]$ üzerinde $\chi = 0$ ve $[1, \infty)$ üzerinde $\chi = 1$ olsun ve
$$ G_r(y) = \chi \Big( \frac{|y - x|}{r} \Big) \, \nabla_y \Phi(x - y) , \qquad r > 0 . $$
Bu alan bütün düzlemde $C^1$ sınıfındandır. Onun için @eq:layr-flux eşitliğini $s < 0$ ile kullanır ve $s \to 0$ alırız. $\Omega_s$ kümeleri $\Omega$'ya büyür, dolayısıyla
$$ \int_\Gamma \chi \Big( \frac{|y - x|}{r} \Big) \frac{\partial \Phi(x - y)}{\partial n(y)} \, ds(y) = \int_\Omega \operatorname{div} G_r \, dy . $$
$\Phi$ harmonik olduğundan, $\rho = |y - x|$ ile $\operatorname{div} G_r = \nabla \big( \chi(|y - x|/r) \big) \cdot \nabla_y \Phi(x - y) = - \frac{1}{2\pi \rho r} \, \chi'(\rho/r)$'dir. $a(\rho)$, $x + \rho (\cos \theta, \sin \theta) \in \Omega$ olan $\theta \in [0, 2\pi)$ açılarının kümesinin ölçüsü olsun. $x$ çevresindeki kutupsal koordinatlarda (@thm:cvar-polar) sağ taraf şudur:
$$ - \int_{r/2}^r \frac{a(\rho)}{2\pi} \, \chi' \Big( \frac{\rho}{r} \Big) \frac{d\rho}{r} = - \int_{1/2}^1 \frac{a(r \sigma)}{2\pi} \, \chi'(\sigma) \, d\sigma . $$ {#eq:layr-gauss-angle}
$\rho \to 0$ iken $a(\rho) \to \pi$ olduğunu gösterelim. $0 < \varepsilon < \varepsilon_0$ olsun. @lem:layr-tube içindeki madde 4 gereğince $x - \varepsilon \, n(x)$'in $\Gamma$'ya uzaklığı $\varepsilon$'dur. Demek ki bu nokta çevresindeki $\varepsilon$ yarıçaplı açık disk $\Gamma$ ile kesişmez ve $\Omega$'nın içindedir. Aynı yolla $x + \varepsilon \, n(x)$ çevresindeki disk $\Omega'$'nın içindedir. $|\omega| = 1$ olan bir $x + \rho \omega$ noktası, $\omega \cdot n(x) < - \frac{\rho}{2\varepsilon}$ ise birinci diskin, $\omega \cdot n(x) > \frac{\rho}{2\varepsilon}$ ise ikinci diskin içindedir. Öteki $\omega$ yönlerinin açıları, ölçüsü 0'a yakınsayan bir küme doldurur. Bu, $a(\rho) \to \pi$ olduğunu gösterir.

$r \to 0$ iken @eq:layr-gauss-angle ifadesinin sağ tarafı $- \frac12 \int_{1/2}^1 \chi'(\sigma) \, d\sigma = - \frac12$'ye yakınsar. Sol tarafta $\chi$ çarpanı her $y \neq x$'te 1'e yakınsar ve integrand sınırlıdır. Demek ki sol taraf lemmadaki integrale yakınsar.
:::

Üç değerin basit bir resmi vardır. $\theta$, $y - x$ vektörünün sabit bir yönle yaptığı açı olsun; $x$'i içermeyen bir yay üzerinde $y = \gamma(t)$ için onu $t$'nin sürekli bir fonksiyonu olarak alın. Açının türevi şudur:
$$ \theta'(t) = \frac{(y_1 - x_1) \, y_2'(t) - (y_2 - x_2) \, y_1'(t)}{|y - x|^2} = \frac{(y - x) \cdot n(y)}{|y - x|^2} \, |\gamma'(t)| , $$ {#eq:layr-angle}
çünkü $n \, |\gamma'| = (y_2', - y_1')$'dür. Demek ki $\frac{\partial \Phi(x - y)}{\partial n(y)}$'nin bir yay üzerindeki integrali, $- \frac{1}{2\pi}$ çarpı yayın $x$'ten görüldüğü açıdır. Yayın dış tarafından görülen bir parçası negatif sayılır. İçerideki bir noktadan bütün eğri $2\pi$ açısı altında görülür. Eğri üzerindeki bir noktadan bu, teğetin iki yönü arasındaki açıdır, yani $\pi$'dir. Dışarıdan parçalar birbirini götürür (@fig:layr-angle).

::: figure fig:layr-angle {fig=n24-layr-angle width=0.98}
Bir çemberin aynı yayı, içerideki bir noktadan, çember üzerindeki bir noktadan ve dışarıdaki bir noktadan görülüyor. Açı $100^\circ$, $50^\circ$ ve $27.4^\circ$'dir. Bütün çember $2\pi$, $\pi$ ve $0$ açılarını verir; burada dış tarafından görülen parça negatif sayılır.
:::

::: check chk:layr-green
1. $\Omega$ birim disk ve $u(x) = x_1$ olsun. $\Gamma$ üzerinde $\partial_n u$ ve $u$ nedir? @eq:layr-representation eşitliğinin iki tarafını $x = 0$'da hesaplayın.
2. $u$, $\Omega$'da harmonik ve $\Gamma$'ya kadar $C^1$ sınıfından olsun. $\partial_n u$, $\Gamma$'nın her yerinde pozitif olabilir mi?
3. Bir eğrinin $x$'te bir köşesi var ve $\Omega$ bölgesi $x$'in yakınında $\pi$ yerine $\alpha$ açısını dolduruyor. Gauss lemmasında $-\frac12$'nin yerine hangi değer gelir?
:::
