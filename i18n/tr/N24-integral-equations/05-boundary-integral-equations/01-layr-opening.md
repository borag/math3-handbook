---
title: Kenarından bir harmonik fonksiyon
source: content/N24-integral-equations/05-boundary-integral-equations/01-layr-opening.md
source_hash: "a2b83fca"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\Omega$, noktaları $\gamma(t) = (2 \cos t, \sin t)$ olan $\Gamma$ elipsinin iç bölgesi olsun. $\Gamma$ üzerinde bir $f$ fonksiyonu verilmiştir, örneğin
$$ f(x) = e^{x_1} \cos x_2 , \qquad x = (x_1, x_2) \in \Gamma . $$
Aradığımız, $\Omega \cup \Gamma$ üzerinde sürekli, $\Omega$'da harmonik ve $\Gamma$ üzerinde $f$'ye eşit olan $u$ fonksiyonudur. Bu örnekte cevabı biliyoruz: $e^{x_1} \cos x_2$, $e^{x_1 + i x_2}$'nin gerçek kısmıdır, dolayısıyla bütün düzlemde harmoniktir ve $u$ odur. Bunu bilmiyormuş gibi davranırız ve formülü yalnızca hataları ölçmek için kullanırız.

**Fikir.** Sabit bir $y$ noktası için $\log |x - y|$ fonksiyonu $x \neq y$ için harmoniktir. $y$'ye göre herhangi bir sabit yöndeki türevi de öyledir. $n(y)$, $\Gamma$'nın $y$'deki, $\Omega$'dan dışarı bakan birim normali olsun. O zaman
$$ \frac{(x - y) \cdot n(y)}{2 \pi |x - y|^2} , \qquad x \neq y , $$ {#eq:layr-opening-kernel}
$x$'e göre harmoniktir ve $y$'nin $\Gamma$ üzerinde olduğu böyle fonksiyonların her toplamı da öyledir. Toplamı $\Gamma$'nın bütün noktaları üzerinden, sonra seçeceğimiz bir $\varphi$ yoğunluğuyla alırız:
$$ u(x) = \int_\Gamma \frac{(x - y) \cdot n(y)}{2 \pi |x - y|^2} \, \varphi(y) \, ds(y) , \qquad x \in \Omega . $$ {#eq:layr-opening-u}
Bu fonksiyon her sürekli $\varphi$ için $\Omega$'da harmoniktir. Geriye, $\varphi$'yi $u$'nun kenardaki değerleri $f$ olacak biçimde seçmek kalır.

**Denklem.** $\Gamma$ üzerinde $x = \gamma(t)$ ve $y = \gamma(\tau)$ koyun. @eq:layr-opening-u içindeki çekirdek, $ds(y) = |\gamma'(\tau)| \, d\tau$ ile birlikte, o zaman şudur:
$$ \frac{(\gamma(t) - \gamma(\tau)) \cdot n(\gamma(\tau)) \, |\gamma'(\tau)|}{2 \pi |\gamma(t) - \gamma(\tau)|^2} = - \frac{1}{\pi \, (5 - 3 \cos(t + \tau))} , $$ {#eq:layr-opening-ellipse}
Bunu @ex:layr-opening örneğinde gösteriyoruz. Çekirdeğin $t = \tau$'da bir tekilliği yoktur. $x$ içeriden $\gamma(t)$'ye giderken $u$'nun bu çekirdekli integrale yakınsamasını bekleyebiliriz. Bu yanlıştır: fazladan bir $-\frac12 \varphi$ terimi vardır. @sec:layr-double bunu ispatlar. Demek ki $\Gamma$ üzerinde $u = f$ koşulu şu denklemdir:
$$ - \frac12 \varphi(t) - \int_0^{2\pi} \frac{\varphi(\tau)}{\pi \, (5 - 3 \cos(t + \tau))} \, d\tau = f(t) , \qquad 0 \le t \le 2\pi , $$ {#eq:layr-opening-equation}
burada $\varphi(t)$ ve $f(t)$, $\gamma(t)$'deki değerlerdir. Bu, pürüzsüz çekirdekli bir ikinci tür denklemdir.

**Sayılar.** $N$ tane $t_j = \frac{2\pi j}{N}$ parametresi alın ve integralin yerine, eşit $\frac{2\pi}{N}$ ağırlıklı toplamı koyun. Eşit adımlı kural, periyodu $2\pi$ olan bir fonksiyon için yamuk kuralıdır. $N$ tane $\varphi_j \approx \varphi(t_j)$ sayısı için $N$ doğrusal denklem elde ederiz:
$$ - \frac12 \varphi_i - \frac2N \sum_{j=0}^{N-1} \frac{\varphi_j}{5 - 3 \cos(t_i + t_j)} = f(t_i) , \qquad i = 0, \dots, N - 1 . $$ {#eq:layr-opening-system}
@eq:layr-opening-u içinde aynı kural $u(x)$'i verir. Tabloda iki noktadaki $|u_N - u|$ hataları vardır; burada $u_N$, $N$ düğümle bulunan değerdir.

| $N$ | $(.5, .3)$'teki hata | $(1.9, 0)$'daki hata |
| --- | --- | --- |
| 8 | $2.7 \cdot 10^{-3}$ | 7.8 |
| 16 | $2.7 \cdot 10^{-3}$ | 2.2 |
| 32 | $3.8 \cdot 10^{-6}$ | .32 |
| 64 | $1.6 \cdot 10^{-11}$ | $8.5 \cdot 10^{-3}$ |
| 128 | $10^{-14}$'ten küçük | $6.4 \cdot 10^{-6}$ |

$u = 1.5751$ olan $(.5, .3)$'te 32 denklem $3.8 \cdot 10^{-6}$ hata verir. Elipsin içinde hiçbir ızgara yoktur. Bir noktadaki çözüm, $N$ terimli bir toplama mal olur. $N = 8$ için hatanın küçük olması rastlantıdır: $N = 8, 10, 12, 14, 16$ için işaretli hatalar $-.0027$, $-.013$, $.012$, $-.0067$ ve $.0027$'dir.

İkinci sütun çok daha kötüdür. $(1.9, 0)$ noktasının $\Gamma$'ya uzaklığı $.1$'dir ve @eq:layr-opening-u içindeki çekirdeğin orada yüksek ve dar bir tepesi vardır. $\varphi_j$ sayıları iyidir, ama son toplam tepeyi görmez. Kısım 12.7 bunu onarır.

::: example ex:layr-opening (Bir elips üzerinde çekirdek)
$a \ge b > 0$ olmak üzere $\gamma(t) = (a \cos t, b \sin t)$ olsun. Dış normal çarpı $|\gamma'(\tau)|$, $(b \cos \tau, a \sin \tau)$'dur. $\delta = \frac{t - \tau}{2}$ ve $\sigma = \frac{t + \tau}{2}$ koyun. İki kosinüsün ve iki sinüsün farkı için formüller şunu verir:
$$ \gamma(t) - \gamma(\tau) = 2 \sin \delta \, (- a \sin \sigma, \; b \cos \sigma) . $$
Normalle iç çarpım, $\sigma - \tau = \delta$ olduğundan, $2ab \sin \delta \, (\cos \sigma \sin \tau - \sin \sigma \cos \tau) = -2ab \sin \delta \sin(\sigma - \tau) = -2ab \sin^2 \delta$'dır. Ayrıca
$$ |\gamma(t) - \gamma(\tau)|^2 = 4 \sin^2 \delta \, (a^2 \sin^2 \sigma + b^2 \cos^2 \sigma) = 2 \sin^2 \delta \, \big( a^2 + b^2 - (a^2 - b^2) \cos 2\sigma \big) . $$
$\sin^2 \delta$ çarpanı sadeleşir ve çekirdek şudur:
$$ - \frac{ab}{2\pi \, \big( a^2 + b^2 - (a^2 - b^2) \cos(t + \tau) \big)} . $$ {#eq:layr-ellipse-kernel}
$a = 2$ ve $b = 1$ için bu, @eq:layr-opening-ellipse olur. $a = b$ için $-\frac{1}{4\pi}$ sabitidir.
:::

Sonraki kısımlar $-\frac12 \varphi$ terimini açıklar ve denklemin her $f$ için ve her pürüzsüz eğri için bir çözümü olduğunu gösterir. Sonra eğrinin dışına çıkarız ve verilen fonksiyon olarak kenardan geçen akışı alırız.

::: check chk:layr-opening
1. $N = 2$ için @eq:layr-opening-system sistemini yazın ve $f = 1$ için çözün. Kural $u(0)$ için hangi değeri verir?
2. $\int_0^{2\pi} \frac{d\tau}{5 - 3 \cos(t + \tau)} = \frac\pi2$ olduğunu gösterin. $f = 1$ için @eq:layr-opening-equation denklemini hangi $\varphi$ sabiti çözer?
3. $\Gamma$ bir çember ve $y$ sabitse, @eq:layr-opening-kernel çekirdeği hangi $x$ noktaları için pozitiftir?
:::
