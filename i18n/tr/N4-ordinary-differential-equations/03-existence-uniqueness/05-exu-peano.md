---
title: Teklik bozulduğunda
source: content/N4-ordinary-differential-equations/03-existence-uniqueness/05-exu-peano.md
source_hash: "ee0938f2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Lipschitz koşulu varlık ve tekliği birlikte verdi. Bu iki parça farklı şeyler ister. N3'teki Peano teoremi, her sürekli sağ taraf için bir çözüm verir. Bu kısım, sürekliliğin teklik vermediğini gösterir. Sonra Lipschitz koşulundan daha zayıf bir koşul altında teklik veren Osgood teoremini ispatlar.

## Lipschitz koşulu olmadan varlık

N3'te Peano teoremi, bir dikdörtgen üzerinde sürekli her $f$ için $y' = f(t, y)$, $y(a) = y_0$ probleminin $[a, a + h]$ üzerinde bir çözümünü verdi. Burada $h = \min(\alpha, r/M)$ idi, tıpkı Picard ve Lindelöf teoremindeki gibi (@thm:asc-peano). İspat, Arzelà ve Ascoli teoremiyle Euler çokgenlerinin bir limitini aldı. İspat, $[a, a + \alpha] \times \bar B(\mathbf{x}_0, r)$ kutusu üzerindeki sistemler için değişiklik yapılmadan çalışır. Çokgenlerin hızı en çok $M$'dir, $\mathbb{R}^n$'ye giden sınırlı ve eş sürekli bir dönüşüm ailesi oluştururlar ve bir alt dizi düzgün olarak bir çözüme yakınsar. @thm:exu-picard-lindelof içindeki yansıtma sol tarafı verir. Böylece $U$ açık kümesi üzerinde sürekli bir $\mathbf{f}$ için $U$'nun her noktasından geçen bir çözüm vardır.

Teorem hangi çokgenlerin yakınsadığını söylemez, yalnızca bir alt dizinin yakınsadığını söyler. Birkaç çözüm olduğunda farklı alt diziler farklı çözümleri seçebilir.

## Birçok çözüm

::: example ex:exu-cube-root ($y' = 3y^{2/3}$ denklemi)
$f(t, y) = 3y^{2/3} = 3 (y^2)^{1/3}$ sağ tarafı $\mathbb{R}^2$ üzerinde süreklidir. @prop:exu-c1-lipschitz gereğince $y > 0$ ve $y < 0$ yarı düzlemlerinin her birinde yerel Lipschitz'tir. $y = 0$ yakınında yerel Lipschitz değildir. $(0, 0)$ noktasından $y = 0$ ve $y = t^3$ çözümleri geçer. Her $a \le 0 \le b$ için
$$ y(t) = \begin{cases} (t - a)^3 & t < a , \\ 0 & a \le t \le b , \\ (t - b)^3 & t > b \end{cases} $$
fonksiyonu da $\mathbb{R}$ üzerinde bir çözümdür: üç parçanın her birinde denklemi çözer ve $a$ ile $b$ noktalarında parçalar $0$ değeri ve $0$ türevi ile birleşir. Bir parçanın eksik olduğu $a = -\infty$ ve $b = \infty$ durumları daha da fazla çözüm verir. Yani $(0, 0)$ noktasından, her biri bütün $\mathbb{R}$ üzerinde tanımlı olan sonsuz sayıda çözüm geçer.
:::

@fig:exu-nonunique içindeki resim $(0, 0)$ noktasından geçen çözümleri gösterir. Çözümler $y = 0$ ekseni ile $y = t^3$ kübik eğrisi arasındaki bölgeyi doldurur: bu bölgenin her noktası bunlardan birinin üzerindedir. $y_1 \ne 0$ olan bir $(t_1, y_1)$ noktasının $t_1$ yakınında, yarı düzlemde @thm:exu-picard-lindelof gereğince tek bir çözümü vardır. Teklik yalnızca çözümlerin $y = 0$ doğrusuna değdiği yerde bozulur ve orada çözümler doğruyu terk etmeden önce istedikleri kadar bekleyebilir.

::: figure fig:exu-nonunique {fig=n4-exu-nonunique width=0.75}
$y' = 3y^{2/3}$ denkleminin $(0, 0)$ noktasından geçen çözümleri. Her biri bir süre, $a \le 0 \le b$ olan bir $[a, b]$ aralığında $y = 0$ ekseninde kalır ve ondan sağda kaydırılmış $(t - b)^3$ kübiği, solda $(t - a)^3$ kübiği boyunca ayrılır. Vurgulu eğri $a = b = 0$ olan $y = t^3$ eğrisidir. Eksen ile kübik arasındaki boyalı bölgenin her noktası, orijinden geçen bir çözümün üzerindedir.
:::

::: pitfall pit:exu-numerics-nonunique (Bir program tek bir çözüm seçer)
$y(0) = 0$ başlangıç değeriyle $y' = 3y^{2/3}$ için Euler yöntemi, $f(t, 0) = 0$ olduğundan her $k$ için $y_k = 0$ verir. Runge-Kutta yöntemlerinin her biri de aynısını verir. Program bir çözüm döndürür ve başka çözümlerin var olduğuna dair hiçbir işaret vermez. Başlangıç değerindeki $10^{-16}$ büyüklüğünde bir yuvarlama hatası, eksenden hemen ayrılan $(t + 10^{-16/3})^3$ çözümünü verir. Bir program teklik sorusuna karar veremez. Bunu yalnızca $f$'nin analizi yapabilir.
:::

## Osgood koşulu

Lipschitz koşulu, $\lVert \mathbf{f}(t, \mathbf{x}) - \mathbf{f}(t, \mathbf{y}) \rVert$ değerini uzaklığın doğrusal bir fonksiyonuyla sınırlar. $y' = 3y^{2/3}$ için $0$ yakınındaki sınır $3|y - z|^{2/3}$ olur. Bu sınır küçük uzaklıklar için doğrusaldan çok daha büyüktür. Osgood iki durum arasındaki kesin çizgiyi buldu: bu, $1/\omega$ fonksiyonunun $0$ yakınındaki integralinin bir özelliğidir.

::: definition def:exu-osgood-condition (Osgood koşulu)
$\omega \colon [0, \infty) \to [0, \infty)$ sürekli ve artan olsun; $\omega(0) = 0$ olsun, $r > 0$ için $\omega(r) > 0$ olsun ve şu eşitlik sağlansın:
$$ \int_0^{1} \frac{dr}{\omega(r)} = \infty . $$ {#eq:exu-osgood-integral}
$\omega$ modüllü **Osgood koşulu** (Osgood condition) aşağıdaki eşitsizliktir. $\mathbf{f} \colon U \to \mathbb{R}^n$ dönüşümü bu eşitsizliği sağlıyorsa $\omega$ modülüyle Osgood koşulunu sağlar:
$$ \lVert \mathbf{f}(t, \mathbf{x}) - \mathbf{f}(t, \mathbf{y}) \rVert \le \omega(\lVert \mathbf{x} - \mathbf{y} \rVert) \qquad \text{şu noktaların her biri için: } (t, \mathbf{x}), (t, \mathbf{y}) \in U . $$
:::

::: lean def:exu-osgood-condition
:::

Lipschitz koşulu, integralin $\int_0^1 dr/(Lr) = \infty$ olduğu $\omega(r) = Lr$ durumudur. $0 < r \le e^{-1}$ için $\omega(r) = r \log(1/r)$ ve $r > e^{-1}$ için $e^{-1}$ sabitiyle sürdürülen modül de @eq:exu-osgood-integral koşulunu sağlar, çünkü $\int_\varepsilon^{1/e} dr/(r \log(1/r)) = \log \log(1/\varepsilon)$ olur. Örnekteki $\omega(r) = 3r^{2/3}$ modülü sağlamaz: $\int_0^1 dr/(3r^{2/3}) = 1$. @fig:exu-osgood içindeki resim üç integrali karşılaştırır.

::: figure fig:exu-osgood {fig=n4-exu-osgood width=0.75}
Üç modül için $G(\varepsilon) = \int_\varepsilon^{1/e} dr/\omega(r)$ integralinin $\log_{10}(1/\varepsilon)$ karşısındaki grafiği. $\omega(r) = r$ için doğrusal büyür. $\omega(r) = r \log(1/r)$ için $\log \log (1/\varepsilon)$ gibi, yavaş ama sınırsız büyür: vurgulu eğri. $\omega(r) = 3r^{2/3}$ için $e^{-1/3} \approx 0.72$ değerinin altında kalır (kesikli çizgi). İlk iki modül teklik verir, üçüncüsü vermez.
:::

::: theorem thm:exu-osgood (Osgood teklik teoremi)
$\mathbf{f}$, $U$ üzerinde sürekli olsun ve bir $\omega$ modülüyle Osgood koşulunu sağlasın. $\mathbf{x}$ ve $\mathbf{y}$, @eq:exu-system denkleminin bir $J$ aralığındaki çözümleri olsun ve bir $t_0 \in J$ için $\mathbf{x}(t_0) = \mathbf{y}(t_0)$ olsun. O zaman $J$ üzerinde $\mathbf{x} = \mathbf{y}$ olur.
:::

::: proof
$u(t) = \lVert \mathbf{x}(t) - \mathbf{y}(t) \rVert$ olsun. $t > t_0$ için $u = 0$ olduğunu gösteririz. Yansıtılmış alan aynı koşulu sağladığından, $t \mapsto 2t_0 - t$ yansıtması diğer tarafı verir. $J$ içinde bir $t_1 > t_0$ için $u(t_1) > 0$ olduğunu varsayalım. İntegral denklemleri $t_0 \le t \le t_1$ için şunu verir:
$$ u(t) \le \int_{t_0}^t \omega(u(s)) \, ds . $$
$\varepsilon > 0$ için $U_\varepsilon(t) = \varepsilon + \int_{t_0}^t \omega(u(s)) \, ds$ olsun. O zaman $U_\varepsilon$, $C^1$ sınıfındadır, $U_\varepsilon \ge \varepsilon > 0$ ve $u < U_\varepsilon$ olur. $\omega$ artan olduğundan $U_\varepsilon' = \omega(u) \le \omega(U_\varepsilon)$ olur.

$r > 0$ için $G(r) = \int_r^1 ds/\omega(s)$ olsun. Bu, $G' = -1/\omega$ olan azalan bir $C^1$ fonksiyonudur ve @eq:exu-osgood-integral gereğince $r \to 0$ iken $G(r) \to \infty$ olur. Zincir kuralından şu elde edilir:
$$ \frac{d}{dt} G(U_\varepsilon(t)) = -\frac{U_\varepsilon'(t)}{\omega(U_\varepsilon(t))} \ge -1 , $$
dolayısıyla $G(U_\varepsilon(t_1)) \ge G(\varepsilon) - (t_1 - t_0)$ olur. Şimdi $U_\varepsilon(t_1) > u(t_1)$ ve $G$ azalan olduğundan $G(u(t_1)) \ge G(U_\varepsilon(t_1)) \ge G(\varepsilon) - (t_1 - t_0)$ olur. $\varepsilon \to 0$ alalım: sağ taraf sonsuza ıraksar ama sol taraf sabit bir sayıdır. Bu bir çelişkidir, dolayısıyla $u = 0$ olur.
:::

İspat, $Lu$ doğrusal fonksiyonu yerine $\omega$ kullanılan Grönwall eşitsizliğinin ispatıdır. $\omega(r) = Lr$ olan Lipschitz durumunda $G$ fonksiyonu $-\log(r)/L$ olur ve $G(U_\varepsilon(t_1)) \ge G(\varepsilon) - (t_1 - t_0)$ eşitsizliği $U_\varepsilon(t_1) \le \varepsilon e^{L(t_1 - t_0)}$ olduğunu söyler. Bu, $C = \varepsilon$ ile Grönwall sınırıdır.

$f(0) = 0$ olan $f(y) = -y \log|y|$ fonksiyonu, $0$ yakınında hiçbir Lipschitz koşulunu sağlamaz, çünkü $f'(y) = -\log|y| - 1$ sınırsızdır. Küçük bir $\delta$ için $|y| < \delta$ şeridinde $3r\log(1/r)$ modülüyle Osgood koşulunu sağlar. Böylece teorem $y' = -y\log|y|$ için teklik verir ve @exr:exu-log-lipschitz alıştırması bu sınırı ispatlar ve çözümleri bulur.

::: check chk:exu-peano
1. $y' = \sqrt{|y|}$ denkleminin $y(0) = 0$ olan iki çözümünü bulun.
2. $\omega(r) = r^2$, @eq:exu-osgood-integral koşulunu sağlar mı? Bu modülle Osgood koşulunu hangi $\mathbf{f}$ fonksiyonları sağlar?
3. Euler yöntemi ve $y' = 3y^{2/3}$, $y(0) = 1$ probleminin gerçek çözümleri, @pit:exu-numerics-nonunique içindeki sorunu neden göstermez?
:::
