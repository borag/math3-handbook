---
title: Düzlemde fizik
source: content/N5-complex-analysis/08-harmonic/07-harm-physics.md
source_hash: "3b8999ed"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Harmonik fonksiyonlar denge durumlarını anlatır. Bu kısım düzlemde üç model verir ve holomorf bir fonksiyonun bir akışı nasıl anlattığını gösterir.

## Üç model

İlk model durağan sıcaklıktır. Bir plakadaki ısı, bir $T$ sıcaklığı için $-k \nabla T$ akısıyla sıcaktan soğuğa akar. Durağan bir durumda her küçük diske giren ısı kadar ısı o diskten çıkar. Bu yüzden akının [[divergence]] değeri $0$'dır ve $\Delta T = 0$ olur. Kenar sıcaklıkları, @cor:harm-uniqueness gereğince, içerideki $T$'yi belirler.

İkinci model elektrostatiktir. Yük içermeyen bir bölgede elektrik alanı, bir $\varphi$ potansiyeli için $E = -\nabla \varphi$ ile verilir ve Gauss yasası $\operatorname{div} E = 0$ verir. Bu yüzden $\varphi$ harmoniktir. İletken, $\varphi$'nin sabit olduğu bir kümedir.

Üçüncü model ideal akıştır. Hız alanı $\mathbf{v}$ olan bir düzlem akışı, $\operatorname{div} \mathbf{v} = 0$ ise sıkıştırılamazdır, rotasyoneli $\partial_x v_2 - \partial_y v_1$ sıfır ise dönümsüzdür. Basit bağlantılı bir bölgede dönümsüz bir alan bir gradyandır, $\mathbf{v} = \nabla \varphi$. O zaman sıkıştırılamazlık $\Delta \varphi = 0$ demektir.

## Karmaşık potansiyel

::: definition def:harm-complex-potential (Karmaşık potansiyel)
$\varphi$, bir $U$ bölgesinde harmonik olsun ve $\psi$, $\varphi$'nin bir harmonik eşleniği olsun. $\Phi = \varphi + i\psi$ holomorf fonksiyonuna, hız alanı $\nabla \varphi$ olan akışın **karmaşık potansiyel**i (complex potential) denir. $\varphi$ fonksiyonu hız potansiyeli, $\psi$ ise akım fonksiyonudur.
:::

::: lean def:harm-complex-potential
:::

Karmaşık sayı olarak hız $v = \varphi_x + i\varphi_y$'dir. Cauchy-Riemann denklemleri $\Phi' = \varphi_x + i\psi_x = \varphi_x - i\varphi_y$ verir. Bu yüzden
$$ v = \overline{\Phi'(z)} , \qquad |v| = |\Phi'(z)| . $$ {#eq:harm-velocity}
Akışkanın parçacıkları $\psi$'nin seviye eğrileri boyunca hareket eder. Bir parçacığın $\gamma$ yolu boyunca, @sec:harm-conjugates gereğince, $\frac{d}{ds} \psi(\gamma(s)) = \nabla \psi \cdot \nabla \varphi = 0$ olur. Bu seviye eğrileri akım çizgileridir. $\Phi' = 0$ olan yerlerde akışkan durgundur. Bu noktalara durgunluk noktaları denir.

En basit örnek, $U > 0$ olmak üzere $\Phi(z) = Uz$'dir. Akım çizgileri yatay doğrulardır ve akış sağa doğru $U$ sabit hızına sahiptir. @exr:harm-source-vortex, $\Phi = \log z$ ve $\Phi = -i \log z$ akışlarını ele alır. Bunlar $0$'da bir kaynak ve $0$ çevresinde bir girdaptır.

## Bir diskin çevresindeki akış

::: example ex:harm-flow-disc (Düzgün bir akımdaki disk)
$|z| > 1$ üzerinde $\Phi(z) = z + 1/z$ olsun. $z = x + iy$ ile
$$ \psi(z) = \operatorname{Im} \Big( z + \frac{1}{z} \Big) = y - \frac{y}{x^2 + y^2} . $$
Birim çember üzerinde $\psi = 0$'dır, yani çember bir akım çizgisidir ve hiçbir akışkan onu geçmez. $z \to \infty$ iken $\Phi'(z) = 1 - 1/z^2 \to 1$ olur ve akış, hızı $1$ olan düzgün akışa yakınsar. Durgunluk noktaları $\Phi' = 0$ olan $z = \pm 1$'dir. $z = \pm i$ noktasında hız $|1 - 1/i^2| = 2$'dir, yani uzaktaki hızın iki katıdır.
:::

@fig:harm-flow akım çizgilerini gösteriyor. Akışkan $-1$'de ayrılır, diskin üstünde ve altında hızlanır ve $1$'de yeniden birleşir.

::: figure fig:harm-flow {fig=n5-harm-flow width=0.7}
Birim diskin çevresindeki $\Phi(z) = z + 1/z$ akışının $c = 0, \pm 0.25, \pm 0.5, \pm 1, \pm 1.5$ için $\psi = c$ akım çizgileri. $\psi = 0$ akım çizgisi, diskin dışındaki gerçek eksenden ve birim çemberden oluşur. $\pm 1$ durgunluk noktaları işaretlenmiştir. Hızın $2$ olduğu $\pm i$ yakınında akım çizgileri sıklaşır.
:::

Bölüm 9, diskin dışını konform dönüşümlerle başka şekillerin dışına dönüştürür. Bir konform dönüşümle bileşke yapılan harmonik fonksiyon harmonik kalır, bu yüzden bu akış bir kanat profilinin çevresindeki akışı verir.

## Yarı düzlem

Üst yarı düzlem $\mathbb{H} = \{ \operatorname{Im} z > 0 \}$ üzerindeki Dirichlet problemi kendi çekirdeğine sahiptir. $y > 0$ için şu çekirdeği tanımlayın:
$$ Q_y(x) = \frac{1}{\pi} \frac{y}{x^2 + y^2} = \frac{1}{\pi} \operatorname{Im} \frac{1}{x - iy} . $$ {#eq:harm-half-kernel}
@fig:harm-half-plane bunu gösteriyor.

::: figure fig:harm-half-plane {fig=n5-harm-half-plane width=0.6}
Üst yarı düzlemin $Q_y(x) = \frac{1}{\pi} \frac{y}{x^2 + y^2}$ Poisson çekirdeği, $-3 \le x \le 3$ ve $y = 0.25$, $0.5$, $1$ yükseklikleri için. Tepe değerleri $1/(\pi y) \approx 1.27$, $0.64$ ve $0.32$'dir. Her eğrinin $\mathbb{R}$ üzerindeki integrali $1$'dir.
:::

::: proposition prop:harm-half-plane (Yarı düzlemde Dirichlet problemi) {lean="none: the Poisson integral of the half plane is not in Mathlib; the proof is long"}
$g$, $\mathbb{R}$ üzerinde sürekli ve sınırlı olsun. O zaman
$$ u(x + iy) = \int_{-\infty}^{\infty} Q_y(x - t) \, g(t) \, dt = \frac{1}{\pi} \int_{-\infty}^{\infty} \frac{y \, g(t)}{(x - t)^2 + y^2} \, dt $$
fonksiyonu $\mathbb{H}$ üzerinde harmoniktir, $|u| \le \sup |g|$ olur ve $z$, $\mathbb{H}$ içinden $x_0 \in \mathbb{R}$'ye yaklaşırken $u(z) \to g(x_0)$ olur.
:::

::: proof
Çekirdek pozitiftir ve $\int_{-\infty}^{\infty} Q_y(s) \, ds = \frac{1}{\pi} \big[ \arctan(s/y) \big]_{-\infty}^{\infty} = 1$'dir. Bu yüzden integral yakınsar ve $|u| \le \sup |g|$ olur. $\delta > 0$ için $Q_y$'nin $[-\delta, \delta]$ dışındaki kütlesi $1 - \frac{2}{\pi} \arctan(\delta/y)$'dir ve $y \to 0$ iken $0$'a yakınsar. Bu iki olguyla @thm:harm-dirichlet-disc ispatı sınır değerlerini verir. $z = x + iy$ için $Q_y(x - t) = \frac{1}{\pi} \operatorname{Im} \frac{1}{t - z}$'dir. Bu yüzden $[-n, n]$ üzerindeki integral, $z$'nin holomorf bir fonksiyonunun sanal kısmıdır (@prop:cif-integral-holomorphic) ve harmoniktir. Kuyruklar $\mathbb{H}$ üzerinde yerel düzgün olarak $0$'a yakınsar ve harmonik fonksiyonların yerel düzgün limiti harmoniktir (@thm:harm-mean-value-converse).
:::

Çözüm tek değildir: her $c$ için $u + cy$ aynı sınır değerlerine sahiptir. Ama tek sınırlı çözüm odur (@exr:harm-unbounded). Olasılıkta $Q_y$, ölçeği $y$ olan Cauchy dağılımının yoğunluğudur.

::: check chk:harm-physics
1. $\Phi(z) = z + 1/z$ akışı için durgunluk noktalarını ve $z = 2$ noktasındaki hızı bulun.
2. Birinci çeyrek düzlemde $\Phi(z) = z^2$ karmaşık potansiyeline sahip akış hangisidir? Akım çizgilerini anlatın.
3. @prop:harm-half-plane ile, $\mathbb{H}$ üzerinde sınır değerleri $(0, \infty)$ üzerinde $1$ ve $(-\infty, 0)$ üzerinde $0$ olan sınırlı harmonik fonksiyonu bulun. Veride $0$'da bir sıçrama vardır, ama formül $0$ dışında yine de çalışır.
:::
