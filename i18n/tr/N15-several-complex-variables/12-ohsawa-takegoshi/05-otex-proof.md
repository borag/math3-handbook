---
title: "Genişletme teoreminin ispatı"
source: content/N15-several-complex-variables/12-ohsawa-takegoshi/05-otex-proof.md
source_hash: "aa112eb1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$f(z')$ fonksiyonunu dilimin yakınında bir kesme fonksiyonuyla çarpıyor ve hatayı, dilim üzerinde 0 olan bir $u$ fonksiyonuyla düzeltiyoruz. Ağırlık dilim üzerinde tekildir, bu nedenle önce dilimi bölgeden çıkarıyoruz. Sonraki lemma onu geri koyar.

::: lemma lem:otex-removable (Dilim yeniden eklenebilir) {lean="none: not in Mathlib"}
$\Omega \subseteq \mathbb{C}^n$ açık ve $S = \{ z \in \Omega : z_n = 0 \}$ olsun. $u \in L^2_{\mathrm{loc}}(\Omega)$ olsun ve $\alpha$, katsayıları $L^2_{\mathrm{loc}}(\Omega)$'da olan bir $(0, 1)$-form olsun. Distribüsyonlar anlamında $\Omega \setminus S$ üzerinde $\bar\partial u = \alpha$ ise $\Omega$ üzerinde $\bar\partial u = \alpha$'dır.
:::

::: proof
$\beta \in C^\infty_c(\Omega)$'nın desteği $Q$ olsun. $\theta \in C^\infty(\mathbb{R})$, $(-\infty, 1]$ üzerinde $\theta = 0$ ve $[2, \infty)$ üzerinde $\theta = 1$ olan bir fonksiyon ve $\eta_\varepsilon(z) = \theta(\lvert z_n \rvert / \varepsilon)$ olsun. $\eta_\varepsilon \beta$ fonksiyonu $\Omega \setminus S$ üzerinde bir test fonksiyonudur. Demek ki şu geçerlidir:
$$ - \int_\Omega \alpha_j \, \eta_\varepsilon \, \beta \, d\lambda = \int_\Omega u \, \eta_\varepsilon \, \bar\partial_j \beta \, d\lambda + \int_\Omega u \, \beta \, \bar\partial_j \eta_\varepsilon \, d\lambda . $$
Son integralde integrali alınan fonksiyon yalnızca $Q_\varepsilon = \{ z \in Q : \varepsilon \le \lvert z_n \rvert \le 2 \varepsilon \}$ kümesi üzerinde 0'dan farklı olabilir ve orada $\lvert \bar\partial_j \eta_\varepsilon \rvert \le C / \varepsilon$'dur. $Q_\varepsilon$'un ölçüsü en çok $C' \varepsilon^2$'dir. Cauchy-Schwarz eşitsizliği gereğince son integral en çok şudur:
$$ \sup \lvert \beta \rvert \; \frac{C}{\varepsilon} \, \bigl( C' \varepsilon^2 \bigr)^{1/2} \Bigl( \int_{Q_\varepsilon} \lvert u \rvert^2 \, d\lambda \Bigr)^{1/2} \to 0 . $$
Öteki iki integralde $S$'nin dışında $\eta_\varepsilon \to 1$'dir ve baskın yakınsaklığı kullanıyoruz.
:::

$u \in L^2_{\mathrm{loc}}$ varsayımı gereklidir. $n = 1$ için $1/z$ fonksiyonu 0'ın dışında $\bar\partial u = 0$'ı sağlar, ama $\mathbb{C}$ üzerinde sağlamaz.

## Plan

@thm:otex-extension teoreminin ispatının beş adımı vardır.

1. Kapanışı $\Omega$'da kompakt olan daha küçük bir $\Omega_0$ kümesine ve pürüzsüz bir ağırlığa geçin.
2. $t = - 2 G_D(z_n, 0)$ alın ve $\Omega_0 \setminus S$ üzerinde $\varphi + 2 G_D + h_T(t)$ ve $g_T(t)$ ağırlıklarını kullanın. Form $\alpha = \bar\partial \bigl( f(z') \chi_T(t) \bigr)$'dir.
3. $\bar\partial u = \alpha$ denklemini @thm:otex-two-weight ile çözün. Kısım 12.3'teki özdeşlik sol taraftaki çarpanları kaldırır.
4. Dilim üzerinde $u = 0$ olduğunu gösterin. O zaman $F = f(z') \chi_T(t) - u$ bir genişlemedir.
5. $\Omega_0$'ı $\Omega$'ya büyütün ve pürüzsüz ağırlıkları $\varphi$'ye azaltın.

@fig:otex-cutoff içinde $\alpha$ formu, $T \to \infty$ için dilime doğru giden ince bir kabuk üzerinde 0'dan farklıdır.

::: figure fig:otex-cutoff {fig=n15-otex-cutoff width=0.95 panels=2}
Solda: $T = 3$ için, kısa bir aralıkta 0'dan 1'e giden $\chi_T(t)$ fonksiyonu. Sağda: $D = \Delta$ için $z_n$ düzlemi; burada $t = - 2 \log \lvert z_n \rvert$'dir. $\alpha$ formu yalnızca boyalı halka üzerinde 0'dan farklı olabilir ve halkanın içinde $f(z') \chi_T(t) = f(z')$'dür.
:::

## Beş adım

::: proof thm:otex-extension
$G(z_n) = G_D(z_n, 0)$, $c = c_D(0)$ ve $R = \sup_{D} \lvert z_n \rvert$ yazalım.

**Adım 1: daha küçük kümeler.** $\Omega$'nın bazı bileşenleri üzerinde $\varphi = -\infty$ olsun. Orada, $I < \infty$ olduğundan ve $f$ sürekli olduğundan, dilim üzerinde $f = 0$'dır ve $F = 0$ alıyoruz. Öteki bileşenlerin birleşimi @prop:plsh-operations önermesinin 1. maddesi gereğince sözde dışbükeydir. Demek ki her bileşen üzerinde $\varphi \not\equiv -\infty$ olduğunu varsayabiliriz. $p$, @thm:plsh-exhaustion içindeki fonksiyon ve $\Omega_m = \{ p < m \}$ olsun. Bu küme sözde dışbükeydir ve kapanışı $\{ p \le m \} \subset \Omega$ kompakt kümesinin içindedir. @thm:dbar-singular teoreminin ispatındaki gibi öyle $\varepsilon_1 > \varepsilon_2 > \cdots \to 0$ vardır ki $\varphi_{\varepsilon_m}$ yumuşatılmış fonksiyonu $\{ p \le m \}$ yakınında pürüzsüz ve çoklu alt harmoniktir. Şunu alıyoruz:
$$ \varphi_m = \varphi_{\varepsilon_m} + \frac{\lvert z \rvert^2}{m} . $$
Bu fonksiyonlar $\{ p \le m \}$ yakınında pürüzsüzdür, Levi formları pozitif tanımlıdır ve $\varphi$'ye azalırlar. Şunu iddia ediyoruz: *her $m$ için, $\Omega_m$'nin dilimi üzerinde $F_m(z', 0) = f(z')$ olan ve şunu sağlayan bir $F_m \in \mathcal{O}(\Omega_m)$ vardır:*
$$ \int_{\Omega_m} \lvert F_m \rvert^2 e^{-\varphi_m} \, d\lambda \le \frac{\pi}{c^2} \, I + \frac1m . $$ {#eq:otex-claim}
2, 3 ve 4. adımlar iddiayı sabit bir $m$ için ispatlar. $\Omega_m$ yerine $\Omega_0$, $\varphi_m$ yerine $\varphi_0$ ve $Q = \{ p \le m \}$ yazıyoruz.

**Adım 2: ağırlıklar ve form.** $S = \{ z_n = 0 \}$ olsun. $\Omega_0 \setminus S$ kümesi, $D \setminus \{0\}$'ın $z \mapsto z_n$ altındaki ters görüntüsüdür, dolayısıyla @prop:plsh-operations önermesinin 4. maddesi gereğince sözde dışbükeydir. Onun üzerinde $t = -2 G(z_n)$ pürüzsüzdür. $z \in Q$ noktalarının $z_n$ değerleri $D$'nin kompakt bir alt kümesini oluşturur. Orada $G$'nin negatif bir maksimumu vardır, dolayısıyla bir $t_0 > 0$ için $t \ge t_0$'dır. $\{ t = T \}$ kümeleri farklı $T$'ler için ayrıktır, dolayısıyla ölçüsü pozitif olanlar en çok sayılabilir çokluktadır. Bu $T$ sayılarından kaçınıyoruz. Şunları alalım:
$$ \Phi = \varphi_0 + 2 G(z_n) + h_T(t) , \qquad \psi = g_T(t) . $$ {#eq:otex-weights}
O zaman $g_T$, $[t_0, \infty)$ üzerinde sınırlı olduğundan $\psi$ sınırlıdır ve hemen her yerde $\bar\partial \psi = g_T'(t) \, \bar\partial t$'dir.

*Levi formu.* $G(z_n)$ ve $t$ fonksiyonları $z_n$'ye göre harmoniktir, dolayısıyla Levi formları 0'dır. @eq:plsh-levi-chi gereğince şu geçerlidir:
$$ L_\Phi(z; w) = L_{\varphi_0}(z; w) + h_T''(t) \, \Bigl\lvert \sum_{j=1}^n \partial_j t \; w_j \Bigr\rvert^2 . $$
$h_T'' \ge 0$ olduğundan bu form pozitif tanımlıdır. @lem:dbar-levi-norm gereğince bu şunu verir:
$$ \lvert \bar\partial t \rvert_\Phi^2 \le \frac{1}{h_T''(t)} \qquad \text{şu koşulla: } h_T''(t) > 0 . $$ {#eq:otex-dt}
Demek ki $t < T$ için @lem:otex-ode gereğince $\lvert \bar\partial \psi \rvert_\Phi^2 \le (g')^2 / h'' < 1$'dir. $t > T$ için $\bar\partial \psi = 0$'dır.

*Form.* @prop:otex-green önermesinin 1. maddesi gereğince $\lvert z_n \rvert \le R e^{G} = R e^{-t/2}$'dir. Demek ki $Q$'nun $t \ge T$ olan noktaları $\lvert z_n \rvert \le \varrho_T = R e^{-T/2}$'yi sağlar. $\delta > 0$, $Q$'nun $\Omega$'nın tümleyenine uzaklığından küçük olsun. $\varrho_T < \delta$ ise bu noktalar için $(z', 0) \in \Omega$'dır. $Q'$, $Q$'nun $\lvert z_n \rvert \le \delta$ olan noktalarına ait bütün $z'$'lerin kümesi olsun. Bu, $\Omega'$'nün kompakt bir alt kümesidir. Demek ki şu fonksiyon
$$ f_T(z) = f(z') \, \chi_T(t) \ \text{, şunun için: } t > T , \qquad f_T(z) = 0 \ \text{, şunun için: } t \le T , $$
$\Omega_0$ üzerinde pürüzsüzdür. $S$ üzerinde $t = \infty$ ve $\chi_T = 1$ alıyoruz. $\alpha = \bar\partial f_T$ olsun. $\Omega_0 \setminus S$ üzerinde $\alpha = f(z') \, \chi_T'(t) \, \bar\partial t$'dir. Demek ki $S$ yakınında $\alpha = 0$'dır ve $\alpha \ne 0$ yalnızca $T < t < T + 1$ için olabilir; orada $\bar\partial \psi = 0$'dır.

**Adım 3: kestirim.** *Sağ taraf.* $\Omega_0 \setminus S$ üzerinde şu geçerlidir:
$$ e^{2\psi - \Phi} = e^{2 g_T(t) - h_T(t) + t} \, e^{-\varphi_0} . $$ {#eq:otex-factor}
@eq:otex-dt gereğince @eq:otex-two-weight eşitsizliğinin sağ tarafı en çok şudur:
$$ E_T = \int_{\{ T < t < T + 1 \} \cap \Omega_0} \lvert f(z') \rvert^2 e^{-\varphi_0(z)} \, B(t) \, e^t \, d\lambda(z) , \qquad B = \frac{(\chi_T')^2}{h_T''} \, e^{2 g(T) - h_T} . $$
$J(\zeta)$, $\lvert f(z') \rvert^2 e^{-\varphi_0(z', \zeta)}$'nin, $(z', \zeta) \in \Omega_0$ olan bütün $z'$'lerin kümesi üzerindeki integrali olsun. Tonelli teoremi gereğince şu geçerlidir:
$$ E_T \le \sup_{\lvert \zeta \rvert \le \varrho_T} J(\zeta) \cdot \int_{\{ T < t < T + 1 \} \cap D} B(t) \, e^{t} \, d\lambda(z_n) . $$ {#eq:otex-split}

*Birinci çarpan.* $\lvert \zeta \rvert \le \delta$ için $J(\zeta)$'nın integrali alınan fonksiyonu $Q'$'nün dışında 0'dır ve ortak bir sayıyla sınırlıdır. $\zeta \to 0$ için $z'$'deki üst limiti en çok $\lvert f(z') \rvert^2 e^{-\varphi_0(z', 0)}$'dır ve $(z', 0) \notin Q$ ise 0'dır, çünkü $Q$ kapalıdır. Üst limitler için Fatou lemması gereğince ($Q'$ üzerindeki sabit üst sınırla) şu geçerlidir:
$$ \limsup_{\zeta \to 0} J(\zeta) \le \int_{\Omega'} \lvert f(z') \rvert^2 e^{-\varphi(z', 0)} \, d\lambda(z') = I , $$
çünkü $\varphi_0 \ge \varphi$'dir.

*İkinci çarpan.* @prop:otex-green önermesinin 3. maddesi gereğince, $H$ harmonik ve $e^{H(0)} = c$ olmak üzere, 0 yakınında $G(\zeta) = \log \lvert \zeta \rvert + H(\zeta)$'dır. $\ell$, 0 yakınında holomorf ve $\operatorname{Re} \ell = H$ olsun. $\omega = \zeta e^{\ell(\zeta)}$ fonksiyonu için $\lvert \omega'(0) \rvert = c$'dir, dolayısıyla 0 yakınında holomorf bir $\zeta(\omega)$ tersi vardır ve $\lvert \omega \rvert = e^{G} = e^{-t/2}$'dir. $\omega$ koordinatında ikinci çarpan, büyük $T$ için, şudur:
$$ \int B(t) \, \lvert \omega \rvert^{-2} \, \lvert \zeta'(\omega) \rvert^2 \, d\lambda(\omega) \le \sup_{\lvert \omega \rvert \le e^{-T/2}} \lvert \zeta'(\omega) \rvert^2 \cdot \pi \int_T^{T + 1} B(t) \, dt . $$ {#eq:otex-polar}
Burada $\lvert \omega \rvert = \varrho = e^{-t/2}$ ile kutupsal koordinatları kullandık, dolayısıyla $2 \pi \varrho^{-2} \varrho \, d\varrho$, $\pi \, dt$ olur. @eq:otex-tail gereğince son integral en çok 1'dir. Supremum $\lvert \zeta'(0) \rvert^2 = c^{-2}$'ye yaklaşır. Hepsi birlikte şunu verir:
$$ \limsup_{T \to \infty} E_T \le \frac{\pi}{c^2} \, I . $$ {#eq:otex-limit}

*Sol taraf.* @thm:otex-two-weight gereğince $\Omega_0 \setminus S$ üzerinde $\bar\partial u = \alpha$ olan ve şunu sağlayan bir $u$ vardır:
$$ \int_{\Omega_0 \setminus S} \lvert u \rvert^2 \bigl( 1 - \lvert \bar\partial \psi \rvert_\Phi^2 \bigr) \, e^{2 g_T(t) - h_T(t) + t} \, e^{-\varphi_0} \, d\lambda \le E_T . $$ {#eq:otex-left}
$t < T$ için $\lvert u \rvert^2 e^{-\varphi_0}$'ın çarpanı @eq:otex-ode gereğince en az 1'dir. $t > T$ için bu çarpan $e^{2 g(T) - h_T(t) + t}$'dir ve @lem:otex-tail lemmasının 2. maddesi gereğince en az 1'dir. Demek ki şu geçerlidir:
$$ \int_{\Omega_0} \lvert u \rvert^2 e^{-\varphi_0} \, d\lambda \le E_T . $$ {#eq:otex-u-bound}

**Adım 4: genişleme.** $\varphi_0$ ağırlığı $\Omega_0$ üzerinde sınırlıdır, dolayısıyla $u \in L^2(\Omega_0)$'dır. @lem:otex-removable gereğince $\Omega_0$'ın tamamı üzerinde $\bar\partial u = \alpha$'dır. $\alpha$ formu pürüzsüzdür. @thm:dbar-smooth teoreminin 1. maddesi gereğince $u \in C^\infty(\Omega_0)$ alabiliriz.

*Dilim üzerindeki değer.* $t > T + 1$ için $h_T$ fonksiyonu sabittir. Demek ki @eq:otex-left, bu küme üzerinde $\int \lvert u \rvert^2 e^{t} \, d\lambda < \infty$ olduğunu söyler. $S$ yakınında $e^t = e^{-2 G(z_n)}$ sayısı, bir $C > 0$ ile, en az $C \lvert z_n \rvert^{-2}$'dir. $\lvert z_n \rvert^{-2}$'nin, $S$'nin bir noktasının her komşuluğu üzerindeki integrali, $z_n$'nin kutupsal koordinatlarının gösterdiği gibi, sonsuzdur. @lem:dbar-vanish gereğince $S \cap \Omega_0$ üzerinde $u = 0$'dır.

$F = f_T - u$ olsun. O zaman $\bar\partial F = 0$'dır, dolayısıyla $F$, $\Omega_0$ üzerinde holomorftur ve dilim üzerinde $F(z', 0) = f(z')$'dür. $f_T$ fonksiyonu bütün $T$'ler için ortak bir sayıyla sınırlıdır ve $\lvert z_n \rvert > \varrho_T$ için 0'dır. Demek ki $T \to \infty$ için $\int_{\Omega_0} \lvert f_T \rvert^2 e^{-\varphi_0} \, d\lambda \to 0$'dır. @eq:otex-u-bound ve @eq:otex-limit ile, büyük $T$ için $F$'nin @eq:otex-claim eşitsizliğini sağladığını görüyoruz.

**Adım 5: limit.** $b$'yi ve $l \ge b$'yi sabit tutun. $m \ge l$ için $\Omega_b$ üzerinde $\varphi_m \le \varphi_l$'dir. Demek ki @eq:otex-claim şunu verir:
$$ \int_{\Omega_b} \lvert F_m \rvert^2 e^{-\varphi_l} \, d\lambda \le \frac{\pi}{c^2} \, I + \frac1m \qquad \text{şunlar için: } m \ge l . $$
$\varphi_l$ ağırlığı $\Omega_b$ üzerinde sınırlıdır. @eq:hsev-l2-bound gereğince $F_m$ fonksiyonları $\Omega_b$'nin her kompakt alt kümesi üzerinde ortak bir sayıyla sınırlıdır. @thm:hsev-montel ve köşegen dizisi seçimi gereğince bir alt dizi, $\Omega$ üzerinde bir $F \in \mathcal{O}(\Omega)$'ya yerel düzgün yakınsar ve $\Omega'$ üzerinde $F(z', 0) = f(z')$'dür. @thm:mct-fatou gereğince $\lvert F \rvert^2 e^{-\varphi_l}$'nin $\Omega_b$ üzerindeki integrali en çok $\frac{\pi}{c^2} I$'dır. Şimdi @thm:mct-monotone ile $l \to \infty$, sonra da $b \to \infty$ alın.
:::

## Bir noktadan

::: corollary cor:otex-point (Bir noktadan genişletme) {lean="none: not in Mathlib"}
$\Omega \subset \mathbb{C}^n$ sınırlı ve sözde dışbükey olsun ve $R > 0$, bütün $z, w \in \Omega$ için $\lvert z - w \rvert \le R$'yi sağlasın. $\varphi \in \operatorname{PSH}(\Omega)$ ve $a \in \Omega$ için $\varphi(a) > -\infty$ olsun. O zaman şunu sağlayan bir $F \in \mathcal{O}(\Omega)$ vardır:
$$ F(a) = 1 \qquad \text{ve} \qquad \int_\Omega \lvert F \rvert^2 e^{-\varphi} \, d\lambda \le (\pi R^2)^n \, e^{-\varphi(a)} . $$ {#eq:otex-point}
:::

::: proof
$a = 0$ alabiliriz. $0 \le k \le n$ için $\Omega^{(k)}$, $(x, 0) \in \Omega$ olan bütün $x \in \mathbb{C}^k$'lerin kümesi ve $\varphi^{(k)}(x) = \varphi(x, 0)$ olsun. @prop:plsh-operations önermesinin 4. maddesi gereğince $\Omega^{(k)}$ sözde dışbükeydir ve $\varphi^{(k)}$ çoklu alt harmoniktir. $0 \in \Omega$ olduğundan ve $\Omega$ açık olduğundan $\Omega$'nın bir noktasının her koordinatı mutlak değerce $R$'den küçüktür. Demek ki $k \ge 1$ için $\Omega^{(k)} \subseteq \mathbb{C}^{k-1} \times D(0, R)$'dir. $\Omega^{(0)}$ noktası üzerindeki 1 değeriyle başlıyoruz; orada integral $e^{-\varphi(0)}$'dır. @thm:otex-extension ile $n$ kez, $\Omega^{(k-1)}$'den $\Omega^{(k)}$'ye genişletiyoruz. @ex:otex-disc gereğince her adım $\pi R^2$ çarpanına mal olur.
:::

::: example ex:otex-centers (Merkezdeki sabitler)
$\varphi = 0$ ve $0$'ı içeren, 0'a göre yıldız biçimli bir $\Omega$ Reinhardt kümesi için, $F(0) = 1$ olan en iyi $F$, @ex:otex-ball içindeki gibi dönmeler üzerinden bir ortalama gereğince, 1 sabitidir. Demek ki normun karesinin en küçük değeri hacimdir.

Üç örnekte bütün koordinatlar için $\lvert z_j \rvert < 1$'dir, dolayısıyla yukarıdaki ispat her adımda $D = \Delta$ ile $\pi^n$ üst sınırını verir. $\Delta$ için hacim $\pi$'dir ve üst sınır keskindir. $B_2$ için hacim $\frac{\pi^2}{2} = 4.935$, üst sınır ise $\pi^2 = 9.870$'tir. @ex:berg-ellipsoid içindeki $\lvert z \rvert^2 + \lvert w \rvert^4 < 1$ elipsoidi için hacim $\frac23 \pi^2 = 6.580$'dir.
:::

::: check chk:otex-proof
1. @thm:otex-two-weight teoremini $\Phi$ ağırlığıyla $\Omega_0$'ın kendisi üzerinde neden uygulayamayız?
2. $h_T$'nin hangi özelliği dilim üzerinde $u = 0$ verir?
3. $c_D(0)$ sayısı ispatın neresinde devreye girer?
4. $\Omega = \Delta^n$, $\varphi = 0$ ve $a = 0$ olsun. @cor:otex-point sonucunun üst sınırını mümkün olan en küçük sayıyla karşılaştırın.
:::
