---
title: Yerel varlık ve teklik
source: content/N4-ordinary-differential-equations/03-existence-uniqueness/02-exu-local.md
source_hash: "c832b8cc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N3'teki yerel teorem, başlangıç anının sağındaki kısa bir aralıkta bir çözüm verir. Bu kısım sol tarafı da ekler ve teoremi açık bir küme üzerindeki bir sistem için ifade eder. Ayrıca, bir anda aynı değeri alan iki çözümün, ikisinin de var olduğu bütün aralıkta aynı olduğunu ispatlar. Bu iki ifade birlikte bölümün geri kalanının temelidir.

## Teorem

::: theorem thm:exu-picard-lindelof (Sistemler için Picard ve Lindelöf)
$\mathbf{f} \colon U \to \mathbb{R}^n$ sürekli ve $\mathbf{x}$'e göre yerel Lipschitz olsun, $(t_0, \mathbf{x}_0) \in U$ olsun. $a, r > 0$ sayıları şu kutu $U$ içinde kalacak biçimde seçilsin:
$$ R = [t_0 - a, t_0 + a] \times \bar B(\mathbf{x}_0, r) $$
$M > 0$, $\lVert \mathbf{f} \rVert$ için $R$ üzerinde bir sınır olsun ve $h = \min(a, r/M)$ olsun. O zaman @eq:exu-system, @eq:exu-initial başlangıç değer probleminin $[t_0 - h, t_0 + h]$ aralığında, değerleri $\bar B(\mathbf{x}_0, r)$ içinde olan tek bir çözümü vardır. Picard yinelemeleri ona düzgün yakınsar.
:::

::: proof
$R$ kutusu kompakttır, bu yüzden @lem:exu-compact-lipschitz, $\mathbf{f}$ için $R$ üzerinde bir Lipschitz sabiti $L$ verir. @thm:cmap-picard-local gereğince $[t_0, t_0 + h]$ aralığında, değerleri yuvarın içinde olan tek bir $\mathbf{x}_+$ çözümü vardır. N3 maksimum normunu kullandı. Başka bir norm için aynı ispat çalışır, çünkü yalnızca üçgen eşitsizliğini ve bir integralin normu için olan sınırı kullanır.

Sol taraf için, yansıtılmış kutu üzerinde $\mathbf{g}(s, \mathbf{y}) = -\mathbf{f}(2t_0 - s, \mathbf{y})$ olsun. Bu fonksiyonun aynı $M$ sınırı ve aynı $L$ sabiti vardır. Zincir kuralına göre, $[t_0 - h, t_0]$ üzerindeki bir $\mathbf{x}$ dönüşümü $\mathbf{f}$ için problemi ancak ve ancak $\mathbf{y}(s) = \mathbf{x}(2t_0 - s)$ fonksiyonu $[t_0, t_0 + h]$ üzerinde $\mathbf{y}' = \mathbf{g}(s, \mathbf{y})$, $\mathbf{y}(t_0) = \mathbf{x}_0$ problemini çözüyorsa çözer. Böylece $[t_0 - h, t_0]$ aralığında, değerleri yuvarın içinde olan tek bir $\mathbf{x}_-$ çözümü vardır.

$\mathbf{x}$, $[t_0 - h, t_0]$ üzerinde $\mathbf{x}_-$, $[t_0, t_0 + h]$ üzerinde $\mathbf{x}_+$ olsun. İkisi de kendi aralıklarında @eq:exu-integral integral denklemini sağlar, bu yüzden $\mathbf{x}$ onu $[t_0 - h, t_0 + h]$ üzerinde sağlar. $\mathbf{x}$ süreklidir, dolayısıyla @lem:ode-integral-equation gereğince bir çözümdür. Bütün aralıkta tanımlı ve değerleri yuvarın içinde olan bir çözümün iki yarıya kısıtlamaları çözümdür ve bunlar $\mathbf{x}_-$ ile $\mathbf{x}_+$'dır. Yinelemeler N3'e göre her yarıda yakınsar, bu yüzden bütün aralıkta yakınsar.
:::

::: lean thm:exu-picard-lindelof
:::

$h \le r/M$ sınırının bir resmi vardır. Çözüm $\mathbf{x}_0$'da başlar ve kutuda kaldığı sürece $\lVert \mathbf{x}' \rVert \le M$ hızıyla hareket eder. $|t - t_0|$ süresinde en çok $M|t - t_0|$ yol alır, bu yüzden $|t - t_0| = r/M$ olmadan yuvardan çıkamaz. @fig:exu-picard-box içindeki resim bunu tek bir denklem için gösterir: çözüm, başlangıç noktası çevresindeki $\pm M$ eğimli koninin içinde kalır ve $r/M < a$ olduğunda koni kutudan yan kenarlarından çıkar.

::: figure fig:exu-picard-box {fig=n4-exu-picard-box width=0.75}
$a = 1$ ve $r = 1$ ile $y' = y^2$, $y(0) = 1$ için teorem. $R = [-1, 1] \times [0, 2]$ kutusu $M = 4$ verir, bu yüzden $h = \tfrac14$ olur. Kesikli doğrular $y = 1 \pm 4t$ doğrularıdır ve $y = 1/(1 - t)$ çözümü (vurgulu) aralarındaki boyalı koninin içinde kalır. Teorem çözümü $[-\tfrac14, \tfrac14]$ üzerinde garanti eder. Çözüm $(-\infty, 1)$ üzerinde vardır ve kutudan $t = \tfrac12$ anında çıkar.
:::

::: example ex:exu-box-quadratic ($y' = y^2$ için aralık)
$U = \mathbb{R}^2$ üzerinde $y' = y^2$, $y(0) = 1$ alın. $a > 0$ ve $r > 0$ olan bir kutu $M = (1 + r)^2$ ve $h = \min(a, r/(1 + r)^2)$ verir. $r/(1 + r)^2$ fonksiyonunun maksimumu $r = 1$'de $\tfrac14$'dir, bu yüzden kutunun hiçbir seçimi $h = \tfrac14$'den fazlasını vermez. $1/(1 - t)$ çözümü $(-\infty, 1)$ üzerinde vardır. Teorem yalnızca tek bir kutu görür ve çözümün devam ettiğini göremez. @sec:exu-maximal çözümü kutudan kutuya sürdürür.
:::

## Her ortak aralıkta teklik

Teorem, değerleri yuvarın içinde olan çözümler arasında teklik verir. Kısa bir aralıktaki çözüm, hız argümanıyla yuvarda kalır, ama uzun bir aralıktaki çözüm yuvardan çıkabilir ve o zaman teorem bir şey söylemez. Grönwall eşitsizliği, yuvar olmadan teklik verir.

::: lemma lem:exu-uniqueness (Teklik)
$\mathbf{f}$, $U$ üzerinde sürekli ve $\mathbf{x}$'e göre yerel Lipschitz olsun. $\mathbf{x}$ ve $\mathbf{y}$, @eq:exu-system denkleminin sırasıyla $J_1$ ve $J_2$ aralıklarındaki çözümleri olsun ve bir $\tau \in J_1 \cap J_2$ için $\mathbf{x}(\tau) = \mathbf{y}(\tau)$ olsun. O zaman $J_1 \cap J_2$ üzerinde $\mathbf{x} = \mathbf{y}$ olur.
:::

::: proof
$J = J_1 \cap J_2$ kümesi $\tau$'yu içeren bir aralıktır. $t_1 > \tau$, $J$'nin bir noktası olsun. $\mathbf{x}(t_1) = \mathbf{y}(t_1)$ olduğunu gösteririz. $\tau$'nun solundaki noktalar, son ispattaki yansıtma ile gelir.

$K = \{ (t, \mathbf{x}(t)) : \tau \le t \le t_1 \} \cup \{ (t, \mathbf{y}(t)) : \tau \le t \le t_1 \}$ kümesi, $[\tau, t_1]$ üzerindeki iki sürekli dönüşümün görüntülerinin birleşimidir. Dolayısıyla $U$'nun kompakt bir alt kümesidir (@thm:mcont-compact-image). Her $t$ için $(t, \mathbf{x}(t))$ ve $(t, \mathbf{y}(t))$ noktaları $K$ içindedir, bu yüzden @lem:exu-compact-lipschitz şu koşulu sağlayan bir $L$ verir:
$$ \lVert \mathbf{f}(t, \mathbf{x}(t)) - \mathbf{f}(t, \mathbf{y}(t)) \rVert \le L \lVert \mathbf{x}(t) - \mathbf{y}(t) \rVert \qquad (\tau \le t \le t_1) . $$
$u(t) = \lVert \mathbf{x}(t) - \mathbf{y}(t) \rVert$ olsun. $\tau$'daki aynı değerden başlayan $\mathbf{x}$ ve $\mathbf{y}$ için integral denklemleri şunu verir:
$$ u(t) = \Big\lVert \int_\tau^t \big( \mathbf{f}(s, \mathbf{x}(s)) - \mathbf{f}(s, \mathbf{y}(s)) \big) \, ds \Big\rVert \le L \int_\tau^t u(s) \, ds . $$
$u$ süreklidir ve $u \ge 0$ olduğundan, $C = 0$ ile Grönwall eşitsizliği (@thm:gronwall) $[\tau, t_1]$ üzerinde $u = 0$ verir.
:::

Lipschitz koşulunun önemli olmasının nedeni bu lemmadır. Varlık için yalnızca süreklilik yeter, bunu @sec:exu-peano gösterir. Teklik için daha fazlası gerekir ve o olmadan çözümler ayrılabilir.

Teoremin iki durumunda kutuya gerek yoktur. $\mathbf{f}$ bir $J$ aralığı için $J \times \mathbb{R}^n$ üzerinde sürekliyse ve $[a, b] \subseteq J$ olan her $[a, b] \times \mathbb{R}^n$ şeridinde bir Lipschitz koşulunu sağlıyorsa, @thm:cmap-picard-lindelof, $t_0$'ı içeren böyle her $[a, b]$ üzerinde bir çözüm verir. Lemmaya göre bu çözümler aralıklarının buluştuğu yerde aynıdır, bu yüzden $J$'nin tamamında tek bir çözüm tanımlarlar. Bu, katsayıları $J$ üzerinde sürekli olan $\mathbf{x}' = A(t)\mathbf{x} + \mathbf{b}(t)$ doğrusal sistemleri için geçerlidir. Bunları Bölüm 5 inceler. Ayrıca $\mathbb{R}$ üzerindeki sarkaç için de geçerlidir.

::: example ex:exu-picard-pendulum (Sarkaç için Picard yinelemeleri)
$\mathbf{x}(0) = (0, 1)$ ile @eq:exu-pendulum sarkacı için yinelemeler $(0, 1)$ sabitiyle başlar. $x_2 = 1$ ve $\sin 0 = 0$ olduğundan ilk yineleme $\varphi_1(t) = (t, 1)$ olur. İkincisi $\varphi_2(t) = \big( t, 1 - \int_0^t \sin s \, ds \big) = (t, \cos t)$ olur. $\int_0^t \cos s \, ds = \sin t$ ve $\int_0^t \sin s \, ds = 1 - \cos t$ olduğundan üçüncüsü $\varphi_3(t) = (\sin t, \cos t)$ olur. Bu, doğrusal sarkaç $\theta'' = -\theta$ denkleminin çözümüdür ve küçük $t$ için gerçek çözüme yakındır. Yinelemeler, global Lipschitz sabiti $L = 1$ sayesinde her aralıkta yakınsar, ama aralık uzun olduğunda yavaş yakınsar: N3'teki sınırda $e^{2L(b - a)}$ çarpanı vardır.
:::

::: check chk:exu-local
1. $y' = 1 + y^2$, $y(0) = 0$ için, $a = 2$ ve $r = 1$ olan kutuda @thm:exu-picard-lindelof teoreminin $[-h, h]$ aralığını hesaplayın. Hangi $r$ en büyük $h$ değerini verir?
2. @thm:exu-picard-lindelof teoreminin $[t_0 - h, t_0 + h]$ üzerindeki çözümü, aynı problemin yuvardan çıkan bir çözümü de dahil olmak üzere, diğer her çözümüyle ortak aralıkta neden aynıdır?
3. $y = 0$ ve $y = t^3$ fonksiyonlarının ikisi de $y' = 3y^{2/3}$, $y(0) = 0$ problemini çözer. @lem:exu-uniqueness lemmasının hangi varsayımı bozulur?
:::
