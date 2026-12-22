---
title: "Sönüm ve enerjinin iki yarısı"
source: content/N9-partial-differential-equations/08-energy-methods/08-pne-damping.md
source_hash: "f58ee5ff"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Sönümlü dalgalar

Gerçek teller durur. En basit model, hızla orantılı bir sürtünme ekler:
$$ u_{tt} + a \, u_t = \Delta u \ \text{ şurada: } U \times [0, \infty) , \qquad u = 0 \ \text{ şurada: } \partial U \times [0, \infty) , $$ {#eq:pne-damped}
burada $a > 0$ bir sabittir. @eq:pne-wave-energy eşitliğindeki gibi $E' = -a \int_U u_t^2 \, dx \le 0$ elde edilir. Ama $E$ ne kadar hızlı düşer? $u_t = 0$ olan bir anda hiç düşmez. Çare, enerjiyi biraz değiştirmektir.

::: proposition prop:pne-damped (Üstel azalma) {lean="none: needs the energy identity for the damped wave equation on a bounded domain, which Mathlib does not have"}
$U$ sınırlı ve sınırı pürüzsüz olsun, $\lambda_1$ onun ilk Dirichlet özdeğeri olsun ve $u$, @eq:pne-damped probleminin $\bar U \times [0, \infty)$ üzerinde $C^2$ sınıfından bir çözümü olsun. $0 < \beta \le \frac a2$ ve $\gamma = \beta (a - \beta) < \lambda_1$ olsun. O zaman şu geçerlidir:
$$ E(t) \le \frac{6 \lambda_1}{\lambda_1 - \gamma} \, e^{-2\beta t} \, E(0) \qquad (t \ge 0) . $$ {#eq:pne-damped-decay}
:::

@exr:pne-damped ispatı ister. Değiştirilmiş enerji $F = \frac12 \int_U \big( (u_t + \beta u)^2 + |\nabla u|^2 - \gamma u^2 \big) \, dx$'tir. $F' \le -2\beta F$'yi sağlar ve Poincaré eşitsizliği gereğince $E$ ile karşılaştırılabilir.

Bu hangi hızları verir? $a < 2\sqrt{\lambda_1}$ ise $\beta = \frac a2$'ye izin vardır, çünkü $\gamma = \frac{a^2}{4}$'tür. Hız $a$'dır. $a \ge 2\sqrt{\lambda_1}$ ise şunun altındaki her $\beta$'ya izin vardır:
$$ \beta^* = \frac{a - \sqrt{a^2 - 4\lambda_1}}{2} $$ {#eq:pne-best-rate}
çünkü $\beta^* (a - \beta^*) = \lambda_1$'dir. Demek ki $2\beta^*$'ın altındaki bütün hızlar mümkündür. İlk mod bu hızların en iyi olduğunu gösterir. $\varphi_1$ ilk özfonksiyon olsun ve bir aralıkta olduğu gibi $\bar U$ üzerinde $C^2$ sınıfından olduğunu varsayalım. O zaman $\beta^2 - a\beta + \lambda_1 = 0$ ise $e^{-\beta t} \varphi_1$, @eq:pne-damped problemini çözer. $a < 2\sqrt{\lambda_1}$ için köklerin gerçek kısmı $\frac a2$'dir ve enerji, sınırlı bir çarpan farkıyla, $e^{-at}$ gibi düşer. $a > 2\sqrt{\lambda_1}$ için küçük olan kök $\beta^*$'dır. $a = 2\sqrt{\lambda_1}$ için kök çift katlıdır ve $(1 + \frac a2 t) \, e^{-at/2} \varphi_1$ de bir çözümdür. Enerjisi $t^2 e^{-at}$ büyüklüğündedir. Demek ki burada $a$ hızının kendisi yanlıştır ve daha küçük her hız doğrudur.

Demek ki $a = 2\sqrt{\lambda_1}$ en iyisidir. Daha çok sürtünmeyle tel durgun hâle ağır ağır sürünerek döner.

::: example ex:pne-damped-string (Bir telin en iyi sönümü)
$U = (0, 1)$ olsun, dolayısıyla $\lambda_1 = \pi^2$'dir. En iyi sönüm $a = 2\pi$'dir; bu, ilk modun *kritik sönümüdür*. O zaman büyük $t$ için enerji her birim zamanda $e^{-2\pi} = 0.0019$'a yakın bir çarpanla düşer. İlk mod durgun hâlden başladığında ilk birim zaman, $\frac a2 t$ terimi yüzünden, yalnızca $0.050$ çarpanını verir. $a = 1$ ile hız $1$'dir. $a = 20$ ile $20 - \sqrt{400 - 4\pi^2} = 1.013$'tür, neredeyse hiç fazla değildir. @fig:pne-damped hızı bütün $a$'lar için gösteriyor.
:::

::: figure fig:pne-damped {fig=n9-pne-damped width=0.75}
Uzunluğu $1$ olan sönümlü bir telin enerjisinin, $a$ sönümüne göre azalma hızı: $a \le 2\pi$ için $a$ hızı ve $a \ge 2\pi$ için $a - \sqrt{a^2 - 4\pi^2}$. En büyük değer $a = 2\pi$'de $2\pi$'dir. İnce eğri, $\pi^2$ yerine $4\pi^2$ ile, ikinci modun hızıdır. Hiçbir zaman birincinin altında değildir.
:::

## Kinetik ve potansiyel enerji

Şimdi $a = 0$ olsun. Enerjinin her yarısı ne yapar?

::: example ex:pne-plucked (Çekilip bırakılan tel)
@ex:pwv-plucked örneğinde uzunluğu $1$ olan tel $x = \frac14$'te $1$ yüksekliğine çekilir ve $c = 1$'dir. Sinüs katsayıları $b_k = \frac{32 \sin(k\pi/4)}{3 k^2 \pi^2}$'dir. $g$'nin serisini o örneğin formülüne koyun. O zaman, burada $g$'nin bir köşesi olmasına karşın, @prop:psv-string önermesindeki gibi $u = \sum_k b_k \cos k\pi t \, \sin k\pi x$'tir. $k$ modunun enerjisi her zaman $\frac14 k^2 \pi^2 b_k^2$'dir ve kinetik kısmı $\frac14 k^2 \pi^2 b_k^2 \sin^2 k\pi t$'dir. Toplam şudur:
$$ E = \sum_{k=1}^\infty \frac{k^2 \pi^2 b_k^2}{4} = \frac{256}{9\pi^2} \sum_{k=1}^\infty \frac{\sin^2 (k\pi/4)}{k^2} = \frac{256}{9\pi^2} \cdot \frac{3\pi^2}{32} = \frac83 . $$
Bu, $\frac12 \int_0^1 g'^2 \, dx = \frac12 \big( 16 \cdot \frac14 + \frac{16}{9} \cdot \frac34 \big)$'tür. Başlangıçta bunun tamamı potansiyeldir. $0 < t < \frac14$ için yalnızca iki köşe arasındaki parça hareket eder. Uzunluğu $2t$, aşağı doğru hızı $\frac83$'tür, dolayısıyla kinetik enerji $\frac{64}{9} t$'dir. $t = \frac14$'te $\frac{16}{9}$'a kadar büyür, $t = \frac34$'e kadar orada kalır ve $t = 1$'de $0$'a düşer. Sonra her şey yinelenir. @fig:pne-string bunu gösteriyor. Yarılar yalnızca tek tek anlarda eşittir, ama $0 \le t \le 1$ üzerindeki ortalamalarının ikisi de $\frac43$'tür.
:::

::: figure fig:pne-string {fig=n9-pne-string width=0.8}
@ex:pne-plucked örneğindeki çekilip bırakılan telin, serinin $4000$ terimiyle hesaplanmış kinetik ve potansiyel enerjisi ve bunların $\frac83$ olan toplamı.
:::

Bütün doğru üzerinde dalga kaçıp gider ve o zaman denge kesindir.

::: proposition prop:pne-equipartition (Eşit yarılar) {lean="none: needs the Fourier transform solution of the wave equation in R^n with the Riemann-Lebesgue lemma for the energies, a long computation not done here"}
$g \in C^2(\mathbb{R})$ ve $h \in C^1(\mathbb{R})$, $|x| \ge R$ için $0$ olsun ve $u$, bu verilerle $u_{tt} = u_{xx}$'i çözsün. O zaman bütün $t \ge R$ için şu geçerlidir:
$$ \frac12 \int_{\mathbb{R}} u_t^2 \, dx = \frac12 \int_{\mathbb{R}} u_x^2 \, dx = \frac E2 . $$ {#eq:pne-equipartition}
:::

Buna **enerjinin eş bölüşümü** (equipartition of energy) denir: her yarı aynı payı alır. Nedeni d'Alembert formülüdür: $u$, sola giden bir dalga artı sağa giden bir dalgadır. Bunlardan biri için $u_t = \pm u_x$'tir, dolayısıyla yarıları eşittir. $R$ anında ikisi ayrılmıştır (@exr:pne-equipartition).

::: check chk:pne-damping
1. Kenarı $1$ olan kare bir zarın sönümü hangi $a$ için en iyidir ve en iyi hız nedir?
2. $U = (0, 1)$ ve $a = 3$ olsun. $e^{-\beta t} \cos(\omega t) \sin \pi x$'in @eq:pne-damped problemini çözdüğü $\beta$ ve $\omega > 0$'ı bulun. @prop:pne-damped hangi hızı verir?
3. $g = 0$ olsun ve $h \ne 0$, $|x| \ge R$ için $h = 0$'ı sağlasın. $t = 0$'da ve $t = R$'de iki yarı nedir?
:::
