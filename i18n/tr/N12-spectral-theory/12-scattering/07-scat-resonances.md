---
title: "Rezonanslar"
source: content/N12-spectral-theory/12-scattering/07-scat-resonances.md
source_hash: "3c93599d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$f_+ = a \overline{f_-} + b f_-$ ve $W(f_-, \overline{f_-}) = 2ik$ olduğundan iletim katsayısı şudur:
$$ t(k) = \frac{2ik}{W(f_-(\cdot, k), f_+(\cdot, k))} . $$ {#eq:scat-t-wronskian}
$\operatorname{Im} k > 0$ için Volterra denklemi, artık $\pm\infty$'da azalan $f_\pm$'yi yine tanımlar ve sağ taraf $t$'yi oraya devam ettirir. Böyle bir $k$'de Wronskiyenin bir sıfırı, $f_+$'yı $f_-$'nin bir katı, yani iki uçta da azalan bir çözüm yapar, dolayısıyla $k^2$, $H$'nin bir özdeğeridir. $H$ öz-eşlenik olduğundan $k^2$ gerçektir, dolayısıyla $\kappa > 0$ ile $k = i\kappa$ ve $k^2 = -\kappa^2 < 0$'dır. $t$'nin üst yarı düzlemdeki kutupları, nokta etkileşiminde olduğu gibi, bağlı durumlardır.

$V$'nin desteği kompakt ise Volterra denklemi sınırlı bir aralık üzerinden alınır, $f_\pm$, $k$'nin tam fonksiyonlarıdır ve $t$, $\mathbb{C}$'de meromorftur. Alt yarı düzlemdeki kutuplarının özvektörleri yoktur: orada $f_+$, $+\infty$'da büyür. Yine de gerçek doğru üzerindeki saçılmayı biçimlendirirler.

::: definition def:scat-resonance (Saçılma rezonansı)
$V$'nin desteği kompakt olsun. $t$'nin devamının $\operatorname{Im} k < 0$ olan bir $k$ kutbuna $H$'nin bir **saçılma rezonansı** (scattering resonance) denir.
:::

::: example ex:scat-two-barriers (İki nokta engeli)
$\alpha > 0$ olmak üzere $0$'a ve $d$'ye $\alpha \delta$ engelleri koyun ve $\beta = \alpha / (2ik)$ olsun. $u = A e^{ikx} + B e^{-ikx}$'in $x_0$'daki bir engelin hemen solundaki $(A, B)$ düzlem dalga katsayıları, engelin hemen sağında şu hâle gelir:
$$ M_{x_0} \begin{pmatrix} A \\ B \end{pmatrix} , \qquad M_{x_0} = \begin{pmatrix} 1 + \beta & \beta e^{-2ikx_0} \\ -\beta e^{2ikx_0} & 1 - \beta \end{pmatrix} , $$
bu, @prop:scat-delta önermesinin ispatındaki gibi, sıçrama koşulundan çıkar. Burada $\det M_{x_0} = 1$'dir. Soldan gelen bir dalganın katsayıları en solda $(1, r)$, en sağda $(t, 0)$'dır, dolayısıyla $M = M_d M_0$ için $t = 1 / M_{22}$'dir ve şu geçerlidir:
$$ t(k) = \frac{1}{(1 - \beta)^2 - \beta^2 e^{2ikd}} = \frac{(2ik)^2}{(2ik - \alpha)^2 - \alpha^2 e^{2ikd}} . $$ {#eq:scat-two-barriers}
Kutuplar $(2ik - \alpha)^2 = \alpha^2 e^{2ikd}$ denkleminin çözümleridir. Gerçek $k \ne 0$ için sol tarafın modülü $4k^2 + \alpha^2 > \alpha^2$'dir ve $\operatorname{Im} k > 0$ için sol tarafın modülü daha da büyük, sağ tarafınki ise daha küçüktür, dolayısıyla bütün kutuplar alt yarı düzlemdedir. $\alpha \to \infty$ iken denklem $e^{2ikd} = 1$'e yakınsar ve kutuplar $k = n\pi/d$'ye yaklaşır. $1/\alpha$'ya göre ikinci mertebeye kadar açmak şunu verir:
$$ k_n = \frac{n\pi}{d + 2/\alpha} - i \, \frac{2 n^2 \pi^2}{\alpha^2 d^3} + O(\alpha^{-3}) . $$
$d = 1$ ve $\alpha = 20$ için Newton yöntemi $k_1 = 2.8619 - 0.0360i$, $k_2 = 5.7552 - 0.1330i$ ve $k_3 = 8.6956 - 0.2664i$ verir (@fig:scat-poles, @exr:scat-resonance-strength).
:::

::: figure fig:scat-poles {fig=n12-scat-poles width=0.95}
$\alpha$, $3$'ten $60$'a büyürken, $d = 1$ ile @eq:scat-two-barriers fonksiyonunun alt yarı düzlemdeki ilk üç kutbu. Noktalar $\alpha = 5, 10, 20, 40$'ı işaretler. $\alpha$ büyüdükçe kutuplar yukarıya, $n\pi$'nin yakınında gerçek eksene doğru hareket eder.
:::

Gerçek eksene yakın bir $k_n$ kutbunun yakınında $|t|^2$'nin sivri bir tepesi vardır (@fig:scat-resonance). $k_n^2 = E_r - \frac{i}{2} \Gamma$ yazın. $t$'nin orada basit bir kutbu olduğundan ve $E - k_n^2 \approx 2k_n (k - k_n)$ olduğundan $E_r$'nin yakınında şu geçerlidir:
$$ |t(k)|^2 \approx \frac{P \, (\Gamma/2)^2}{(E - E_r)^2 + (\Gamma/2)^2} , $$ {#eq:scat-breit-wigner}
bu, yüksekliği $P \le 1$ ve yarı yükseklikteki genişliği $\Gamma$ olan Breit ve Wigner eğrisidir. İki eşit engel için $P$, $1$'e yakındır. Enerjisi $E_r$'ye yakın olan ve engellerin arasına yerleştirilen bir paket dışarıya yavaşça sızar: $|e^{-itk_n^2}|^2 = e^{-\Gamma t}$ olduğundan içerideki olasılığı $e^{-\Gamma t}$ gibi azalır. Rezonansların betimlediği şey, engellerin arasındaki bu uzun ömürlü durumlardır. $\alpha = 20$ için birinci rezonansta $E_r = 8.189$ ve $\Gamma = 0.412$'dir, dolayısıyla yaklaşık $1/\Gamma = 2.4$ zaman birimi yaşar; bu enerjideki serbest bir dalga ise boşluğu $d/(2k) = 0.17$'de geçer.

::: figure fig:scat-resonance {fig=n12-scat-resonance width=0.95}
$k$'ye karşı, $0$ ve $1$'deki iki $20 \, \delta$ engelinin $|t(k)|^2$ değeri. Tepeler, @fig:scat-poles içindeki $\operatorname{Re} k_n$'lerin yakınındadır ve $n$ büyüdükçe, $|\operatorname{Im} k_n|$ gibi, genişler.
:::

Hızlı azalan ama desteği kompakt olmayan potansiyeller için ve daha yüksek boyutlarda rezonanslar, ağırlıklı uzaylar arasında bir operatör olarak devam ettirilen $R_H(z)$ rezolventinin kutuplarıdır. Büyük disklerdeki sayıları, dağılımları ve dalgaların azalmasına etkileri Dyatlov ve Zworski'nin kitabının konusudur [@dyatlovzworski2019].

::: check chk:scat-resonances
1. @fig:scat-resonance içindeki ikinci tepenin enerjisini ve genişliğini $k_2$'den bulun.
2. $t$'nin alt yarı düzlemdeki bir kutbu neden bir özdeğer olamaz?
:::
