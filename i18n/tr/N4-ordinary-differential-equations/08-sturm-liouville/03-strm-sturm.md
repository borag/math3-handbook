---
title: Sturm teoremleri
source: content/N4-ordinary-differential-equations/08-sturm-liouville/03-strm-sturm.md
source_hash: "4187a5ed"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sabit bir $\lambda$ için $-(p y')' + q y = \lambda w y$ denklemi, $Q = \lambda w - q$ olmak üzere $(p y')' + Q y = 0$ denklemidir. 1836'da Sturm, bu denklemin çözümlerinin sıfırlarını denklemi çözmeden inceledi. Sonuçları iki denklemi karşılaştırır: daha büyük bir $Q$ katsayısı çözümlerin daha hızlı salınmasını sağlar. Bu kısımda karşılaştırma teoremini ve ayırma teoremini ispatlayacak, sonra bunları sıfırların aralıklarına uygulayacağız. Bu kısımda $p$, $J$ aralığında $C^1$ sınıfından ve $p > 0$'dır, $Q$ ise $J$ üzerinde süreklidir.

## Sıfırlar basittir

$y \ne 0$, $J$ üzerinde $(p y')' + Q y = 0$ denklemini çözsün. $y(t_0) = 0$ ise $y'(t_0) \ne 0$ olur, çünkü aksi hâlde başlangıç değer probleminin tekliği gereğince $y = 0$ olurdu. Demek ki her sıfır basittir: $y$ orada işaret değiştirir. Sıfırların $J$ içinde yığılma noktası yoktur. $J$ içinde $t_n \to t_0$ olacak biçimde farklı sıfırlar $t_n$ olsaydı, süreklilikten $y(t_0) = 0$ olurdu ve $y'(t_0) = \lim \big( y(t_n) - y(t_0) \big) / (t_n - t_0) = 0$ çıkardı, bu ise yanlıştır. Dolayısıyla kompakt bir aralık yalnızca sonlu sayıda sıfır içerir ve son sıfır olmayan her $t_1$ sıfırının bir sonraki sıfırı $t_2$ vardır, öyle ki $(t_1, t_2)$ üzerinde $y \ne 0$'dır. $t_1$ ve $t_2$'ye ardışık sıfırlar deriz.

## Karşılaştırma teoremi

::: theorem thm:strm-comparison (Sturm karşılaştırma teoremi)
$p$, $C^1$ sınıfından ve $p > 0$ olsun; $Q_1 \le Q_2$, $J$ üzerinde sürekli olsun. $u \ne 0$, $(p u')' + Q_1 u = 0$ denklemini çözsün ve $J$ içinde $t_1 < t_2$ ardışık sıfırlarına sahip olsun; $v$ ise $(p v')' + Q_2 v = 0$ denklemini çözsün. O zaman $v$'nin $(t_1, t_2)$ içinde bir sıfırı vardır ya da $[t_1, t_2]$ üzerinde $Q_1 = Q_2$ olur ve $v$, $u$'nun sabit bir katıdır.
:::

::: proof
$v$'nin $(t_1, t_2)$ içinde sıfırı olmadığını varsayalım. $u$ ya da $v$'nin işaretini değiştirerek $(t_1, t_2)$ üzerinde $u > 0$ ve $v > 0$ alabiliriz. $W = p \, (u' v - u v')$ olsun. @prop:strm-lagrange önermesindeki gibi şu bulunur:
$$ W' = (p u')' v - u (p v')' = (Q_2 - Q_1) \, u v \ge 0 \quad \text{aralık: } (t_1, t_2) , $$ {#eq:strm-picone}
Yani $W$, $[t_1, t_2]$ üzerinde azalmaz. $u(t_1) = 0$ ve $t_1$'in sağında $u > 0$ olduğundan $u'(t_1) > 0$ ve $W(t_1) = p(t_1) u'(t_1) v(t_1) \ge 0$ olur. Aynı biçimde $u'(t_2) < 0$ ve $W(t_2) = p(t_2) u'(t_2) v(t_2) \le 0$ olur. Azalmayan, $\ge 0$ bir değerden başlayıp $\le 0$ bir değerde biten bir fonksiyon $[t_1, t_2]$ üzerinde $0$'dır. O zaman $W' = 0$ olur, yani $(t_1, t_2)$ üzerinde $(Q_2 - Q_1) u v = 0$ ve $u v > 0$ olduğundan orada $Q_1 = Q_2$ çıkar. Süreklilikten $[t_1, t_2]$ üzerinde $Q_1 = Q_2$ olur. Şimdi $u$ ve $v$ aynı denklemi çözer ve Wronskiyenleri $u' v - u v' = W / p$ sıfırdır; bu yüzden @prop:lvar-wronskian-zero gereğince $v$, $u$'nun bir katıdır.
:::

İstisnai durumda $v = c u$'nun sıfırları $t_1$ ve $t_2$'nin kendileridir. Yani her durumda $v$'nin $[t_1, t_2]$ kapalı aralığında bir sıfırı vardır; Bölüm 6 teoremi bu biçimde kullanmıştı. @fig:strm-comparison içindeki resim en basit durumu gösteriyor. $\sin t$ fonksiyonu $y'' + y = 0$ denklemini çözer ve ardışık sıfırları $0$ ile $\pi$'dir. $y'' + 4 y = 0$ denkleminin her $\sin(2t - \varphi)$ çözümünün $(0, \pi)$ içinde bir sıfırı vardır, hatta bir ya da iki sıfırı vardır, çünkü sıfırları birbirinden $\pi/2$ uzaktadır.

::: figure fig:strm-comparison {fig=n4-strm-comparison width=1.0}
$[0, 2\pi]$ üzerinde $y'' + y = 0$ denkleminin $\sin t$ çözümü (sürekli çizgi) ve $y'' + 4 y = 0$ denkleminin $\sin 2t$ çözümü (kesikli çizgi). İkinci denklemin katsayısı daha büyüktür ve $\sin t$'nin iki ardışık sıfırı arasında bu denklemin her çözümünün bir sıfırı vardır.
:::

## Ayırma teoremi

::: theorem thm:strm-separation (Sturm ayırma teoremi)
$u$ ve $v$, $J$ üzerinde $(p y')' + Q y = 0$ denkleminin doğrusal bağımsız çözümleri olsun. $u$'nun iki ardışık sıfırı arasında $v$'nin tek bir sıfırı vardır.
:::

::: proof
$Q_1 = Q_2 = Q$ alınan @thm:strm-comparison, $v$, $u$'nun katı olmadığından $(t_1, t_2)$ içinde $v$'nin bir sıfırını verir. $v$'nin $(t_1, t_2)$ içinde iki sıfırı olsaydı, $u$ ile $v$'nin rolleri değiştirilmiş aynı teorem aralarında $u$'nun bir sıfırını verirdi, bu ise yanlıştır.
:::

Demek ki iki bağımsız çözümün sıfırları sırayla gelir. @fig:strm-interlace içindeki resim, $t$ kaydırıldıktan sonra bir Airy denklemi olan $y'' + (1 + t) y = 0$ denkleminin $[0, 10]$ üzerindeki iki çözümünü gösteriyor. $u(0) = 0$, $u'(0) = 1$ olan $u$ çözümünün sıfırları $0$, $2.16$, $3.74$, $5.09$, $6.31$, $7.43$, $8.48$ ve $9.47$'dir. $v(0) = 1$, $v'(0) = 0$ olan $v$ çözümünün sıfırları $1.33$, $3.08$, $4.51$, $5.78$, $6.94$, $8.02$ ve $9.03$'tür ve her aralıkta bir tane vardır. @thm:lvar-abel gereğince Wronskiyenleri $u v' - u' v$ sabittir, burada $-1$'dir.

::: figure fig:strm-interlace {fig=n4-strm-interlace width=1.0}
$[0, 10]$ üzerinde $y'' + (1 + t) y = 0$ denkleminin $u$ (sürekli çizgi, $u(0) = 0$, $u'(0) = 1$) ve $v$ (kesikli çizgi, $v(0) = 1$, $v'(0) = 0$) çözümleri ve işaretlenmiş sıfırları. $u$ ile $v$'nin sıfırları sırayla gelir. Katsayı $1$'den $11$'e büyür ve sıfırlar arasındaki aralıklar $2.16$'dan $0.99$'a küçülür.
:::

## Sıfırların aralıkları

Çözümleri $\sin\big( \sqrt{c} \, (t - t_1) \big)$ olan ve sıfırları birbirinden $\pi / \sqrt{c}$ uzaklıkta bulunan sabit katsayılı $y'' + c y = 0$ denklemiyle karşılaştırma, aralıklar için sınırlar verir.

::: example ex:strm-spacing (Aralıklar için sınırlar)
$u \ne 0$, $J$ üzerinde $0 < m \le Q \le M$ olmak üzere $u'' + Q u = 0$ denklemini çözsün ve $t_1 < t_2$, $u$'nun ardışık sıfırları olsun. O zaman şu eşitsizlikler geçerlidir:
$$ \frac{\pi}{\sqrt{M}} \le t_2 - t_1 \le \frac{\pi}{\sqrt{m}} . $$
Alt sınır için @thm:strm-comparison teoremini $u$'ya ve $v'' + M v = 0$ denklemini çözen $v = \sin\big( \sqrt{M} (t - t_1) \big)$'ye uygulayın. Bu, $(t_1, t_2)$ içinde $v$'nin bir sıfırını verir ya da $v$, $u$'nun bir katıdır ve $t_2$, $v$'nin bir sıfırıdır. $v$'nin $t_1$'den sonraki ilk sıfırı $t_1 + \pi / \sqrt{M}$ olduğundan $t_1 + \pi / \sqrt{M} \le t_2$ olur. Üst sınır için $\sin\big( \sqrt{m} (t - t_1) \big)$ fonksiyonunun ardışık sıfırları $t_1$ ve $t_1 + \pi / \sqrt{m}$'dir ve roller değiştirilmiş teorem $(t_1, t_1 + \pi/\sqrt{m}]$ içinde $u$'nun bir sıfırını verir. Böyle ilk sıfır $t_2$'dir.
:::

Bir $t$ noktasının çevresindeki kısa bir aralıkta @fig:strm-interlace içindeki resimde görülen $1 + t$ katsayısı bir sabite yakındır ve oradaki aralıklar $\pi / \sqrt{1 + t}$'ye yakındır. $[0, 10]$'un tamamında örnek $\pi / \sqrt{11} = 0.947 \le t_2 - t_1 \le \pi$ sonucunu verir ve $2.16, 1.58, 1.35, \dots, 0.99$ aralıkları bu sınırların içinde kalır.

Bölüm 6, karşılaştırma teoremini @eq:frob-bessel-normal normal biçimindeki Bessel denklemine uygulamıştı; bu denklemin $1 + (\frac14 - \nu^2)/x^2$ katsayısı $\nu = 0$ için $1$'den büyük, $\nu = 1$ için $1$'den küçüktür. @fig:strm-bessel-zeros içindeki resim sonucu gösteriyor: $J_0$'ın sıfırları arasındaki aralıklar $\pi$'den küçüktür, $J_1$'in sıfırları arasındaki aralıklar $\pi$'den büyüktür ve ikisi de $\pi$'ye yakınsar. @ex:frob-interlace örneğinin ispatladığı gibi $J_0$ ile $J_1$'in sıfırları sırayla gelir. Ayırma teoremi bunu vermez, çünkü $J_0$ ve $J_1$ farklı denklemleri çözer.

::: figure fig:strm-bessel-zeros {fig=n4-strm-bessel-zeros width=1.0}
$[0, 20]$ üzerinde $\sqrt{x} \, J_0$ (sürekli çizgi) ve $\sqrt{x} \, J_1$ (kesikli çizgi) fonksiyonları ve sıfırları. $J_0$'ın sıfırları $2.405, 5.520, 8.654, \dots$ olup aralıkları $\pi$'nin altındaki $3.115, 3.134, 3.138, \dots$ değerleridir. $J_1$'in sıfırları $3.832, 7.016, 10.173, \dots$ olup aralıkları $\pi$'nin üstündeki $3.184, 3.158, 3.150, \dots$ değerleridir.
:::

## Salınımlı denklemler

::: definition def:strm-oscillatory (Salınımlı denklem)
$[t_0, \infty)$ üzerindeki $(p y')' + Q y = 0$ denkleminin sıfırdan farklı bir $y$ çözümünün sonsuz sayıda sıfırı varsa bu denkleme **salınımlı denklem** (oscillatory equation) denir. Aksi hâlde denklem salınımsızdır.
:::

::: lean def:strm-oscillatory
:::

@thm:strm-separation gereğince, bir çözümün sonsuz sayıda sıfırı varsa her çözümün vardır, çünkü birinci çözümün her aralığında ikinci çözümün bir sıfırı bulunur. Salınımlı bir çözümün sıfırları sonsuza ıraksar, çünkü sınırlı bir aralıkta yalnızca sonlu sayıda sıfır bulunur. $Q \ge m > 0$ ve $p = 1$ ise denklem @ex:strm-spacing gereğince salınımlıdır ve sıfırları arasındaki aralıklar en çok $\pi / \sqrt{m}$'dir. Sınır durum Euler denklemidir.

::: example ex:strm-kneser (Euler denklemi karar verir)
$[1, \infty)$ üzerinde $y'' + \frac{c}{t^2} y = 0$ denkleminin, @ex:strm-euler örneğindeki gibi $r (r - 1) + c = 0$ olmak üzere $t^r$ çözümleri vardır. $c > \frac14$ için bunlar $\mu = \sqrt{c - \frac14}$ olmak üzere $\sqrt{t} \cos(\mu \ln t - \varphi)$'dir ve sonsuz sayıda sıfırı vardır. $c \le \frac14$ için bunlar $c_1 t^{r_1} + c_2 t^{r_2}$'dir, $c = \frac14$ için $\sqrt{t} (c_1 + c_2 \ln t)$'dir ve her birinin $[1, \infty)$ içinde en çok bir sıfırı vardır. Şimdi $Q$ sürekli olmak üzere $y'' + Q y = 0$ olsun. Bir $c > \frac14$ ve yeterince büyük her $t$ için $Q(t) \ge c / t^2$ ise karşılaştırma teoremi, Euler çözümünün herhangi iki sıfırı arasına $y$'nin bir sıfırını koyar, dolayısıyla denklem salınımlıdır. $t \ge 1$ için $Q(t) \le \frac{1}{4 t^2}$ ise ve $y$'nin iki sıfırı $t_1 < t_2$ olsaydı, $c = \frac14$ olan Euler denkleminin $\sqrt{t}$ çözümünün $[t_1, t_2]$ içinde bir sıfırı olurdu, bu ise yanlıştır. O hâlde her çözümün $[1, \infty)$ içinde en çok bir sıfırı vardır.
:::

Örnekteki Kneser testi, salınıma $Q$'nun pozitif olup olmamasının değil, $\frac{1}{4 t^2}$'ye göre büyüklüğünün karar verdiğini gösterir. $y'' + \frac{1}{5 t^2} y = 0$ denkleminin katsayısı pozitiftir ve denklem salınımsızdır. @eq:frob-bessel-normal biçimindeki Bessel denkleminde $Q \to 1$ olur ve denklem her $\nu$ için salınımlıdır.

::: check chk:strm-sturm
1. $y'' + (2 + \sin t) y = 0$ denkleminin her çözümünün, uzunluğu $\pi$ olan her aralıkta bir sıfırı olduğunu gösterin.
2. $y'' + e^t y = 0$ denkleminin bir çözümünün sıfırları $0$ ve $1$ olup aralarında hiç sıfırı olmayabilir mi?
3. $[1, \infty)$ üzerinde $y'' + \frac{1}{t^2} y = 0$ denklemi salınımlı mıdır?
:::
