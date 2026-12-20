---
title: Başlangıç değer problemleri
source: content/C1-numerical-analysis/10-one-step-methods/01-osm-ivp.md
source_hash: "bcd56467"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N1, tek bir bilinmeyen fonksiyon için @eq:ode-ivp [[initial-value-problem|başlangıç değer problemini]] inceledi. Uygulamadaki çoğu problemde birden fazla bilinmeyen vardır: cisimlerin konumları ve hızları, nüfusların büyüklükleri, bir tepkimedeki derişimler. Bu yüzden bu bölümde bilinmeyen $y : [t_0, T] \to \mathbb{R}^{n}$ fonksiyonudur ve problem şudur:
$$ y'(t) = f(t, y(t)), \qquad y(t_0) = y_0 , $$ {#eq:osm-ivp}
burada $f : [t_0, T] \times \mathbb{R}^{n} \to \mathbb{R}^{n}$ ve $y_0 \in \mathbb{R}^{n}$ alınır. N1'in $x$ yazdığı değişkeni, zamanı anımsatsın diye $t$ ile gösteriyoruz.

## Varlık ve farkların büyümesi

$\mathbb{R}^{n}$ üzerinde bir [[norm]] $\lvert \cdot \rvert$ seçelim; programlar maksimum normu kullanır. Şu eşitsizlik sağlanıyorsa $f$ fonksiyonu $y$ değişkeninde $L$ sabitiyle bir [[lipschitz-condition|Lipschitz koşulunu]] sağlar:
$$ \lvert f(t, y) - f(t, z) \rvert \le L \, \lvert y - z \rvert \quad \text{şu değerlerin her biri için: } t \in [t_0, T] \text{ ve } y, z \in \mathbb{R}^{n} . $$ {#eq:osm-lipschitz}
$f$ fonksiyonunun $y$'ye göre sürekli kısmi türevleri varsa ve $\partial f / \partial y$ [[jacobian-matrix|Jacobi matrisinin]] operatör normu dışbükey bir küme üzerinde en çok $L$ ise @eq:osm-lipschitz orada geçerlidir. Bu, N2'deki ortalama değer eşitsizliğidir.

Picard ve Lindelöf teoreminin (@thm:picard-lindelof) ve Grönwall eşitsizliğinin (@thm:gronwall) ispatları mutlak değeri yalnızca üçgen eşitsizliği aracılığıyla, $\lvert \int g \rvert \le \int \lvert g \rvert$ biçiminde kullanır. Bu eşitsizlik vektör değerli bir $g$ fonksiyonu ve her norm için geçerlidir: Riemann toplamları için üçgen eşitsizliğinden, dolayısıyla integral için de geçerlidir. Bu yüzden iki sonuç da $\mathbb{R}^{n}$ içinde kelimesi kelimesine geçerlidir. $f$ sürekliyse ve @eq:osm-lipschitz sağlanıyorsa, @eq:osm-ivp probleminin $[t_0, T]$ üzerinde tek bir çözümü vardır ve $y$ ile $z$ gibi iki çözüm şunu sağlar:
$$ \lvert y(t) - z(t) \rvert \le e^{L (t - t_0)} \, \lvert y(t_0) - z(t_0) \rvert . $$ {#eq:osm-growth}
Başlangıç değerindeki bir fark $e^{L(t - t_0)}$ çarpanıyla büyüyebilir ve bir sayısal yöntemin hataları da aynı biçimde büyür. Lipschitz koşulu yalnızca sınırlı bir küme üzerinde geçerliyse çözüm, o kümeden çıkana kadar vardır; bizim örneklerimiz sınırlı kümelerin içinde kalır.

## Yüksek mertebeden denklemler

Bir $u$ bilinmeyeni için $m$. mertebeden bir denklem,
$$ u^{(m)} = g(t, u, u', \dots, u^{(m - 1)}) , $$
$y_1 = u$, $y_2 = u'$, ..., $y_m = u^{(m - 1)}$ bilinmeyenleriyle $\mathbb{R}^{m}$ içinde birinci mertebeden bir sisteme dönüşür:
$$ y_1' = y_2, \quad \dots, \quad y_{m - 1}' = y_m, \quad y_m' = g(t, y_1, \dots, y_m) . $$
Başlangıç değerleri $u(t_0), u'(t_0), \dots, u^{(m - 1)}(t_0)$ olur. Aynı biçimde $d$ bilinmeyenli ikinci mertebeden denklemlerin bir sistemi, $\mathbb{R}^{2d}$ içinde birinci mertebeden bir sisteme dönüşür. Böylece bu bölümdeki her yöntem @eq:osm-ivp için yazılır ve bütün bu problemlere uygulanabilir.

Otonom olmayan bir sistem de [otonom]{.idx} yapılabilir, yani sağ tarafı $t$'den arındırılabilir: $y_{n + 1}' = 1$ olacak biçimde $y_{n + 1} = t$ bileşenini ekleyin. Bunu @sec:osm-runge-kutta kısmında kullanacağız.

## Test problemleri

Bölüm birkaç problemi tekrar tekrar kullanır.

- *Azalma ve büyüme.* $y' = \lambda y$ skaler denkleminin çözümü $e^{\lambda t} y_0$'dır. Bu bölümdeki her yöntem bu denklemde, bir $R$ fonksiyonuyla $y_{n + 1} = R(h\lambda) \, y_n$ biçimine iner ve bu, yöntem hakkında çok şey söyler. $\lambda = 1$ ile bu, @fig:osm-opening içindeki problemdir.
- *Sarkaç.* Uygun birimlerde bir sarkacın $u$ açısı $u'' = -\sin u$ denklemini sağlar. Sistem olarak $y_1' = y_2$, $y_2' = -\sin y_1$ olur. $E = \frac{1}{2} y_2^{2} - \cos y_1$ enerjisi çözümler boyunca sabittir, çünkü $E' = y_2 y_2' + \sin y_1 \, y_1' = 0$.
- *Avcı ve av.* $u' = u (2 - v)$, $v' = v (u - 1)$ Lotka-Volterra denklemleri, $u$ av sayısını ve $v$ avcı sayısını betimler. Çözümleri kapalı eğrilerdir ve bir yöntem onları kapalı tutmalıdır.
- *Kepler problemi.* Sabit bir Güneş'in çevresindeki $q \in \mathbb{R}^{2}$ konumundaki bir gezegen $q'' = -q / \lvert q \rvert_2^{3}$ denklemini sağlar. Bu, $\mathbb{R}^{4}$ içinde bir sistemdir ve $\frac{1}{2} \lvert q' \rvert_2^{2} - 1 / \lvert q \rvert_2$ enerjisi ile $q_1 q_2' - q_2 q_1'$ açısal momentumu sabittir. $q = (1 - e, 0)$ ve $q' = (0, \sqrt{(1 + e)/(1 - e)})$ ile başlayınca yörünge, dış merkezliği $e$ ve periyodu $2\pi$ olan bir elipstir.

Sarkaç, yöntemler arasındaki ilk farkı gösterir. Her çözüm, $E$ fonksiyonunun kapalı bir seviye eğrisi üzerinde hareket eder. @fig:osm-pendulum içindeki resim, Euler yöntemini ve @sec:osm-runge-kutta kısmındaki klasik Runge-Kutta yöntemini, ikisi de $0.1$ adımıyla, gösterir. Runge-Kutta çözümü eğrisinin üzerinde kalır. Euler çözümü dışa doğru kayar, enerjisi 200 adımda $1.2$ artar ve çok daha geniş salınımlı bir eğri üzerinde biter.

::: figure fig:osm-pendulum {fig=c1-osm-pendulum width=0.75}
$h = 0.1$ adımıyla, $(1, 0)$ noktasından başlayıp $0 \le t \le 20$ için çizilen $y_1' = y_2$, $y_2' = -\sin y_1$ sarkacı. Gri: $E = \frac{1}{2} y_2^{2} - \cos y_1$ enerjisinin seviye eğrileri. Vurgu rengi: enerjisi $10^{-4}$'ten daha az değişen klasik Runge-Kutta yöntemi. Siyah: dışa doğru spiral çizen ve $1.2$ enerji kazanan Euler yöntemi.
:::

Euler yöntemi burada yanlış çalışmıyor. N1'in ispatladığı gibi, sabit bir zamanda hatası $h$ büyüklüğündedir ve adım küçüldükçe spiral sıkılaşır. Ama uzun bir zaman aralığındaki hata büyüktür ve bir yönü vardır: enerji ekler. @sec:osm-long-time kısmında bu konuya döneceğiz.

::: check chk:osm-ivp
1. $u''' + u u'' = 0$, $u(0) = 0$, $u'(0) = 0$, $u''(0) = 1$ problemini, başlangıç değeriyle birlikte birinci mertebeden bir sistem olarak yazın.
2. Sarkaç sistemi için maksimum normunda bir Lipschitz sabiti bulun.
3. $L = 2$ olan bir sistemin iki çözümü $t = 0$ anında $10^{-8}$ kadar farklıdır. Fark $t = 5$ anında en çok ne kadar büyük olabilir?
:::
