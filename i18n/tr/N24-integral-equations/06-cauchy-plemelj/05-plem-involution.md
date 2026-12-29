---
title: Tekil operatörün karesi
source: content/N24-integral-equations/06-cauchy-plemelj/05-plem-involution.md
source_hash: "d4f90a77"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir tarafta holomorf olan fonksiyonlar

$\Gamma$ üzerindeki hangi fonksiyonlar bir holomorf fonksiyonun sınır değerleridir? Sıçrama formülleri tam bir cevap verir. İspat için, $\Gamma$ boyunca sürekli olarak birbirine uyan iki holomorf fonksiyonun tek bir holomorf fonksiyon oluşturduğunu bilmemiz gerekir.

::: lemma lem:plem-glue (Bir eğri boyunca yapıştırma) {lean="none: Mathlib has no theorem that a curve of class C1 is removable for continuous functions"}
$U \subseteq \mathbb{C}$ açık olsun ve $L \subseteq U$, $U$'da kapalı bir küme olsun. $L$'nin her noktasının öyle bir komşuluğu olduğunu varsayın ki $L$ orada, bir döndürmeden sonra, sürekli türevlenebilir bir gerçek fonksiyonun grafiğinin içinde kalsın. $f$, $U$ üzerinde sürekli ve $U \setminus L$ üzerinde holomorfsa $f$, $U$ üzerinde holomorftur.
:::

::: proof
$p \in L$ olsun. Bir döndürmeden sonra, merkezi $p$ olan öyle bir $B \subseteq U$ kapalı diski vardır ki $L$ orada, $|g'| \le G$ olan $y = g(x)$ grafiğinin içinde kalır. $\omega(r)$, $|z - w| \le r$ olan $z, w \in B$ için $|f(z) - f(w)|$'nin en büyük değeri olsun. $f$, $B$ üzerinde düzgün sürekli olduğundan $r \to 0$ iken $\omega(r) \to 0$'dır.

$T \subseteq B$ bir kapalı üçgen olsun. Onu düşey doğrularla, genişlikleri aynı $\delta$ olan $n$ şeride kesin. Sol ucu $x_j$ olan bir şeritte grafik, $g(x_j) - G\delta$ ile $g(x_j) + G\delta$ yükseklikleri arasındadır. $T$'nin şeritteki parçasını, $g(x_j) \pm (G + 1)\delta$ yüksekliklerindeki yatay doğrular boyunca kesin. Üst ve alt parça, $L$ ile kesişmeyen dışbükey çokgenlerdir. Demek ki $f$, her birinin çevresindeki bir dışbükey açık küme üzerinde holomorftur ve @thm:cint-cauchy-disc gereğince $f$'nin onun sınırı boyunca integrali 0'dır.

Ortadaki $Q$ parçası, kenarları $\delta$ ve $2(G + 1)\delta$ olan bir dikdörtgenin içinde, en çok 7 kenarlı bir çokgendir. Demek ki çevresi, yalnızca $G$'ye bağlı bir $B_1$ sayısıyla, en çok $B_1 \delta$'dır. Bir $q \in Q$ noktası için $\oint_{\partial Q} f(z) \, dz = \oint_{\partial Q} (f(z) - f(q)) \, dz$'dir ve bunun modülü en çok $B_1 \delta \, \omega(B_1 \delta)$'dır.

$f$'nin $T$'nin sınırı boyunca integrali, bütün parçaların sınırları boyunca integrallerin toplamıdır, çünkü her iç kenar zıt yönlerle iki kez geçer. Demek ki modülü en çok $n B_1 \delta \, \omega(B_1 \delta)$'dır. Burada $n\delta$, $T$'nin genişliğidir ve $n$'ye bağlı değildir. $n \to \infty$ için $\oint_{\partial T} f(z) \, dz = 0$ elde ederiz. @thm:cif-morera gereğince $f$, $B$'nin içinde holomorftur.
:::

$\Gamma$ eğrisi $L$ üzerindeki koşulu sağlar. Düzlemi $\gamma'(s) > 0$ olacak biçimde döndürürsek, @lem:plem-chord-arc gereğince $\Gamma$'nın $\gamma(s)$'ye yakın noktalarının parametreleri $s$'ye yakındır ve orada $\operatorname{Re} \gamma' > 0$'dır.

::: theorem thm:plem-boundary-values (Holomorf fonksiyonların sınır değerleri) {lean="none: new; Mathlib has no boundary values of Cauchy integrals"}
$0 < \alpha < 1$ ve $\varphi \in C^\alpha(\Gamma)$ olsun.

1. $S\varphi = \varphi$ olması için ancak ve ancak $\varphi$, $D \cup \Gamma$ üzerinde sürekli ve $D$'de holomorf olan bir fonksiyonun $\Gamma$'ya kısıtlaması olmalıdır. Bu fonksiyon $D$'de $C\varphi$'dir ve o zaman dış bölgede $C\varphi = 0$'dır.
2. $S\varphi = -\varphi$ olması için ancak ve ancak $\varphi$, dış bölge ile $\Gamma$'nın birleşimi üzerinde sürekli, dış bölgede holomorf olan ve $\infty$'da limiti 0 olan bir fonksiyonun $\Gamma$'ya kısıtlaması olmalıdır. Bu fonksiyon dış bölgede $-C\varphi$'dir ve o zaman $D$'de $C\varphi = 0$'dır.
3. $C^\alpha(\Gamma)$ üzerinde $S^2 = I$'dır.
4. $\Gamma$ üzerinde $\varphi = \Phi^+ - \Phi^-$ olan, madde 1 ve 2'deki gibi tam olarak bir $\Phi^+$, $\Phi^-$ fonksiyon çifti vardır. Bunlar $C\varphi$'nin iki taraftaki değerleridir.
:::

::: proof
*Teklik.* $F$, $D \cup \Gamma$ üzerinde sürekli ve $D$'de holomorf olsun; $G$, dış bölge ile $\Gamma$'nın birleşimi üzerinde sürekli, dış bölgede holomorf olsun ve $\infty$'da limiti 0 olsun. $\Gamma$ üzerinde $F = G$ ise $F = 0$ ve $G = 0$'dır. Gerçekten de ikisi birlikte, düzlemde sürekli olan ve $\Gamma$ üzerinde olmayan noktalarda holomorf olan bir fonksiyon oluşturur. @lem:plem-glue gereğince bu fonksiyon her yerde holomorftur. Sınırlıdır, dolayısıyla @thm:cif-liouville gereğince sabittir ve sabit, $\infty$'daki 0 limitidir.

Bu, 4. maddedeki tekliği ispatlar, çünkü iki çiftin farkı, $\Gamma$ üzerindeki değerleri aynı olan bir çifttir. Varlık @thm:plem-sokhotski-plemelj teoremidir. Bundan sonra $\Phi = C\varphi$ olsun.

*Madde 1.* $F$, 1. maddedeki özellikleri olan bir fonksiyon olsun ve $\Gamma$ üzerinde $F = \varphi$ olsun. O zaman $F$ ve 0, farkı $\varphi$ olan bir çift oluşturur. $\Phi^+$ ve $\Phi^-$ de öyledir. Teklik gereğince $D$'de $\Phi = F$, dış bölgede $\Phi = 0$'dır. Buradan $\Phi^- = 0$'dır ve bu, @eq:plem-jump gereğince $S\varphi = \varphi$ demektir. Tersine, $S\varphi = \varphi$ ise $\Phi^- = 0$ ve $\Phi^+ = \varphi$'dir. Demek ki $D$'deki $C\varphi$ aradığımız fonksiyondur ve ispatın birinci yarısı dış bölgede $C\varphi = 0$ verir.

*Madde 2.* Aynı yolla, $\Gamma$ üzerinde $F = \varphi$ ise 0 ve $-F$ çiftinin farkı $\varphi$'dir. Demek ki $D$'de $\Phi = 0$, yani $S\varphi = -\varphi$'dir ve dış bölgede $F = -\Phi$'dir. Tersine, $S\varphi = -\varphi$, $\Phi^+ = 0$ ve $-\Phi^- = \varphi$ verir.

*Madde 3.* @thm:plem-privalov gereğince $\Phi^+$ ve $\Phi^-$, $C^\alpha(\Gamma)$'dadır. Bunlar madde 1 ve 2'deki gibi sınır değerleridir, dolayısıyla $S\Phi^+ = \Phi^+$ ve $S\Phi^- = -\Phi^-$'dir. $S\varphi = \Phi^+ + \Phi^-$'ye $S$'yi uygulayın:
$$ S^2 \varphi = S\Phi^+ + S\Phi^- = \Phi^+ - \Phi^- = \varphi . $$
:::

Şu operatörler
$$ P_+ = \tfrac12 (I + S) , \qquad P_- = \tfrac12 (I - S) $$ {#eq:plem-projections}
$P_+ + P_- = I$'yı sağlar ve $S^2 = I$ eşitliği $P_+^2 = P_+$, $P_-^2 = P_-$ ve $P_+ P_- = 0$ verir. Bunlar izdüşümlerdir. Bu gösterimle $\Phi^+ = P_+ \varphi$ ve $\Phi^- = -P_- \varphi$'dir (@fig:plem-split). İkinci formüldeki işarete dikkat edin.

::: figure fig:plem-split {fig=n24-plem-split width=0.95}
Birim çember üzerinde gerçek bir $\varphi$ yoğunluğu ve onun iki parçası, $\Phi^+$ ve $-\Phi^-$, $s$ açısının fonksiyonları olarak. Solda: gerçek kısımlar. Toplamları $\varphi$'dir. Sağda: sanal kısımlar. Toplamları 0'dır. $\Phi^+$ fonksiyonu içeriye, $\Phi^-$ dışarıya devam eder.
:::

::: example ex:plem-one-over (İki kutbu olan yoğunluklar)
$a \in D$ olsun, $b$ dış bölgede olsun ve $\varphi(\tau) = \frac{1}{(\tau - a)(\tau - b)}$ olsun. Basit kesirlere ayırma şunu verir:
$$ \varphi(\tau) = \frac{1}{a - b} \left( \frac{1}{\tau - a} - \frac{1}{\tau - b} \right) . $$
Birinci kesir, $\infty$'daki değeri 0 olmak üzere dış bölgede, ikincisi $D$'de holomorftur. Demek ki $S\varphi(t) = -\frac{1}{a - b} \big( \frac{1}{t - a} + \frac{1}{t - b} \big)$'dir ve hiçbir integral gerekmez.
:::

::: pitfall pit:plem-infinity (Sonsuzdaki değer)
1 sabiti, dış bölgedeki bir holomorf fonksiyonun sınır değeridir, ama $S1 = 1$'dir, $-1$ değildir. $\infty$'daki limitin 0 olması koşulu atılamaz. O olmadan $\varphi = \Phi^+ - \Phi^-$ ayrılışı, yalnızca iki fonksiyona da eklenen ortak bir sabit farkıyla tektir.
:::

## Devrik operatör

::: proposition prop:plem-pairing (Çift doğrusal eşleme) {lean="none: rests on thm:plem-boundary-values"}
$0 < \alpha < 1$ ile $\varphi, \psi \in C^\alpha(\Gamma)$ için
$$ \int_\Gamma (S\varphi)(t) \, \psi(t) \, dt = -\int_\Gamma \varphi(t) \, (S\psi)(t) \, dt . $$ {#eq:plem-pairing}
:::

::: proof
$\Phi = C\varphi$ ve $\Psi = C\psi$ olsun. @eq:plem-jump-sum gereğince
$$ (S\varphi) \psi + \varphi \, S\psi = (\Phi^+ + \Phi^-)(\Psi^+ - \Psi^-) + (\Phi^+ - \Phi^-)(\Psi^+ + \Psi^-) = 2 \Phi^+ \Psi^+ - 2 \Phi^- \Psi^- . $$ {#eq:plem-products}
İki çarpımın da integralinin 0 olduğunu gösterelim. $\Phi^+ \Psi^+$ fonksiyonu $C^\alpha(\Gamma)$'dadır ve $D$'deki $\Phi\Psi$'nin sınır değeridir. @thm:plem-boundary-values içindeki madde 1 gereğince Cauchy integrali dış bölgede 0'dır. Demek ki @eq:plem-infinity, $\int_\Gamma \Phi^+ \Psi^+ \, dt = 0$ verir. $\Phi^- \Psi^-$ fonksiyonu dış bölgedeki $\Phi\Psi$'nin sınır değeridir, dolayısıyla madde 2 gereğince oradaki Cauchy integrali $-\Phi\Psi$'dir. @eq:plem-infinity gereğince $z \to \infty$ iken $z \, \Phi(z) \Psi(z) \to 0$'dır ve $\Phi^- \Psi^-$ yoğunluğu için aynı formül $\int_\Gamma \Phi^- \Psi^- \, dt = 0$ verir.
:::

Demek ki $S$'nin, $\int_\Gamma \varphi\psi \, dt$ eşlemesi için devrik operatörü $-S$'dir. Bölüm 7 bu eşlemeyi devrik denklem için kullanır. @exr:plem-transpose, integrallerin sırasını değiştirerek bir ispat ister.

## İki esas değerin sırasını değiştirme

$S^2 \varphi$'yi iki integralle yazın:
$$ (S^2 \varphi)(t) = -\frac{1}{\pi^2} \operatorname{PV} \int_\Gamma \frac{d\tau}{\tau - t} \operatorname{PV} \int_\Gamma \frac{\varphi(\tau_1)}{\tau_1 - \tau} \, d\tau_1 . $$
Sırayı değiştirebilseydik iç integral $\varphi(\tau_1) \operatorname{PV} \int_\Gamma \frac{d\tau}{(\tau - t)(\tau_1 - \tau)}$ olurdu. $\tau_1 \ne t$ için
$$ \frac{1}{(\tau - t)(\tau_1 - \tau)} = \frac{1}{\tau_1 - t} \left( \frac{1}{\tau - t} - \frac{1}{\tau - \tau_1} \right) , $$ {#eq:plem-fractions}
ve iki kesrin de esas değeri $\pi i$'dir. Demek ki iç integral 0'dır. O zaman $S^2 \varphi$ her $\varphi$ için 0 olurdu, ama $\varphi$'dir. İki sıranın sonuçları farklıdır ve Fubini teoremi esas değerler için geçerli değildir. Sonraki teorem farkı, iki değişkene de bağlı olan bir yoğunluk için verir.

::: theorem thm:plem-poincare-bertrand (Poincaré ve Bertrand) {lean="none: new; Mathlib has no principal value integrals"}
$0 < \alpha < 1$ olsun ve $\varphi \colon \Gamma \times \Gamma \to \mathbb{C}$, bir $N$ sayısıyla, $\Gamma$'nın bütün noktaları için
$$ |\varphi(\tau, \tau_1) - \varphi(\tau', \tau_1')| \le N \big( |\tau - \tau'|^\alpha + |\tau_1 - \tau_1'|^\alpha \big) $$ {#eq:plem-two-variables}
eşitsizliğini sağlasın. O zaman her $t \in \Gamma$ için
$$ \operatorname{PV} \int_\Gamma \frac{d\tau}{\tau - t} \operatorname{PV} \int_\Gamma \frac{\varphi(\tau, \tau_1)}{\tau_1 - \tau} \, d\tau_1 = -\pi^2 \varphi(t, t) + \int_\Gamma d\tau_1 \operatorname{PV} \int_\Gamma \frac{\varphi(\tau, \tau_1)}{(\tau - t)(\tau_1 - \tau)} \, d\tau . $$ {#eq:plem-poincare-bertrand}
Bütün esas değerler vardır. Sağdaki dış integral mutlak yakınsar.
:::

Bu, **Poincaré-Bertrand formülü**dür (Poincaré-Bertrand formula). @fig:plem-triangle, iki integrasyon sırasında hangi boşlukların olduğunu gösteriyor. İspatın planının dört adımı vardır.

1. $\varphi(\tau, \tau_1) = \varphi(\tau_1, \tau_1) + \chi(\tau, \tau_1)$ biçiminde ayırın; böylece $\chi$ köşegen üzerinde 0 olur.
2. Birinci parça için $S^2 = I$, solda $-\pi^2 \varphi(t, t)$ verir ve @eq:plem-fractions gereğince sağdaki integral 0'dır.
3. $\chi$ için $\frac{\chi(\tau, \tau_1)}{\tau_1 - \tau}$ çekirdeğinin zayıf bir tekilliği vardır, dolayısıyla $|\tau - t| > \varepsilon$ için Fubini teoremi geçerlidir.
4. İç integrallerin, $\varepsilon$'a bağlı olmayan ve $\tau_1$'e göre integrallenebilir olan bir sınırı vardır. Demek ki $\varepsilon \to 0$ alınabilir.

::: figure fig:plem-triangle {fig=n24-plem-triangle width=0.95}
$(t, t)$ noktasının yakınında iki integrasyon sırası. Solda: önce düşey bir doğru üzerinde $\tau_1$ üzerinden, $\tau_1 = \tau$'da bir boşlukla. Sağda: önce yatay bir doğru üzerinde $\tau$ üzerinden, $\tau = t$ ve $\tau = \tau_1$'de boşluklarla. İki boşluk $(t, t)$ noktasında birleşir.
:::

::: proof
Bu ispatta $B$ yalnızca $\Gamma$, $\alpha$ ve $N$'ye bağlıdır ve her yerde başka bir sayı olabilir.

*Adım 1.* $\omega(\tau_1) = \varphi(\tau_1, \tau_1)$ ve $\chi(\tau, \tau_1) = \varphi(\tau, \tau_1) - \omega(\tau_1)$ koyun. O zaman $\omega \in C^\alpha(\Gamma)$'dır ve @eq:plem-two-variables gereğince
$$ |\chi(\tau, \tau_1)| \le N |\tau - \tau_1|^\alpha , \qquad |\chi(\tau, \tau_1) - \chi(\tau', \tau_1)| \le N |\tau - \tau'|^\alpha . $$ {#eq:plem-chi}
@eq:plem-poincare-bertrand eşitliğinin iki tarafı da $\varphi$'ye göre doğrusaldır, dolayısıyla $\omega$ ve $\chi$'yi birbiri ardına ele alırız.

*Adım 2.* $\omega(\tau_1)$ yoğunluğu için soldaki iç integral $\pi i (S\omega)(\tau)$'dur. @thm:plem-privalov gereğince bu $C^\alpha(\Gamma)$'da bir fonksiyondur ve dış integral $(\pi i)^2 (S^2 \omega)(t) = -\pi^2 \omega(t) = -\pi^2 \varphi(t, t)$'dir. Sağdaki iç integral, @eq:plem-fractions gereğince, $\tau_1 \ne t$ için $\frac{\omega(\tau_1)}{\tau_1 - t} (\pi i - \pi i) = 0$'dır.

*Adım 3.* $m(\tau, \tau_1) = \frac{\chi(\tau, \tau_1)}{\tau_1 - \tau}$ olsun. @ex:plem-commutator içindeki gibi @eq:plem-chi şunu verir:
$$ |m(\tau, \tau_1)| \le N |\tau - \tau_1|^{\alpha - 1} , \qquad |m(\tau, \tau_1) - m(\tau', \tau_1)| \le B \, \frac{|\tau - \tau'|^\alpha}{|\tau - \tau_1|} \quad \text{eğer } |\tau - \tau_1| \ge 2 |\tau - \tau'| . $$ {#eq:plem-m-bounds}
@prop:plem-weak-kernel gereğince $h(\tau) = \int_\Gamma m(\tau, \tau_1) \, d\tau_1$ fonksiyonu her $\mu < \alpha$ için $C^\mu(\Gamma)$'dadır. Demek ki soldaki dış esas değer vardır. $\varepsilon > 0$ için $\frac{m(\tau, \tau_1)}{\tau - t}$ fonksiyonu, $|\tau - t| > \varepsilon$ olan bütün $(\tau, \tau_1)$'lerin kümesi üzerinde integrallenebilirdir ve @thm:fub-fubini gereğince
$$ \int_{|\tau - t| > \varepsilon} \frac{h(\tau)}{\tau - t} \, d\tau = \int_\Gamma J_\varepsilon(\tau_1) \, d\tau_1 , \qquad J_\varepsilon(\tau_1) = \int_{|\tau - t| > \varepsilon} \frac{m(\tau, \tau_1)}{\tau - t} \, d\tau . $$ {#eq:plem-j-epsilon}
$\tau_1 \ne t$ olsun. @eq:plem-m-bounds gereğince $\tau \mapsto m(\tau, \tau_1)$, $t$'nin yakınında bir Hölder koşulunu sağlar, $\tau_1$'in yakınında ise integrallenebilirdir. Demek ki $\varepsilon \to 0$ iken $J_\varepsilon(\tau_1)$, $\chi$ için @eq:plem-poincare-bertrand eşitliğinin sağ tarafındaki iç esas değere yakınsar.

*Adım 4.* Bütün $\varepsilon > 0$ için $|J_\varepsilon(\tau_1)| \le B |\tau_1 - t|^{\alpha - 1}$ olduğunu gösterelim. O zaman aynı sınır limit için de geçerlidir ve @eq:plem-j-epsilon içinde $\varepsilon \to 0$ için @thm:mct-dominated ispatı tamamlar. $d = |\tau_1 - t| > 0$ olsun. İntegrali $|\tau - t| = \frac d2$ ve $|\tau - t| = 2d$'de ayırırız.

- $|\tau - t| \ge 2d$ için $|\tau - \tau_1| \ge \frac12 |\tau - t|$'dir, dolayısıyla integrand en çok $B |\tau - t|^{\alpha - 2}$'dir. $\alpha < 1$ olduğundan integrali en çok $B d^{\alpha - 1}$'dir.
- $\frac d2 \le |\tau - t| < 2d$ için $\frac{1}{|\tau - t|} \le \frac2d$ ve $|\tau - \tau_1| < 3d$'dir. İntegral en çok $\frac{B}{d} \int_{|\tau - \tau_1| < 3d} |\tau - \tau_1|^{\alpha - 1} \, |d\tau| \le B d^{\alpha - 1}$'dir.
- $|\tau - t| < \frac d2$ için $m(\tau, \tau_1) = m(t, \tau_1) + (m(\tau, \tau_1) - m(t, \tau_1))$ yazın. @eq:plem-m-bounds gereğince birinci sayı en çok $N d^{\alpha - 1}$'dir ve @prop:plem-principal-value içindeki madde 4 gereğince $\frac{d\tau}{\tau - t}$'nin $\varepsilon < |\tau - t| < \frac d2$ üzerindeki integralleri sınırlıdır. İkinci terim en çok $\frac Bd \int_{|\tau - t| < d/2} |\tau - t|^{\alpha - 1} \, |d\tau| \le B d^{\alpha - 1}$ verir.

$|\tau - t| \le \varepsilon$ boşluğu üç bölgeyi küçültür ve bu sınırları değiştirmez.
:::

::: example ex:plem-check-bertrand (Sayılarla bir kontrol)
İşareti ve $-\pi^2$ sabitini yanlış yazmak kolaydır, bu yüzden onları test ederiz. $\varphi(\tau, \tau_1) = \frac{1}{\tau + 2\tau_1 + 7} + \operatorname{Re} \tau \operatorname{Im} \tau_1$ ve $t = \gamma(0)$ alın. Bir program @eq:plem-poincare-bertrand içindeki iki integrasyon sırasını da hesaplar.

| eğri | önce $\tau_1$, sonra $\tau$ | önce $\tau$, sonra $\tau_1$ | fark | $-\pi^2 \varphi(t, t)$ |
| --- | --- | --- | --- | --- |
| birim çember | $-0.98696 + 4.93480 i$ | $4.93480 i$ | $-0.98696$ | $-0.98696$ |
| yarı eksenleri 2 ve 1 olan elips | $-0.75920 + 10.96623 i$ | $10.96623 i$ | $-0.75920$ | $-0.75920$ |
:::

::: check chk:plem-involution
1. $\Gamma$ birim çember olsun. $\tau^3$, $\tau^{-1}$, $1$, $\operatorname{Re} \tau$ fonksiyonlarından hangileri $S\varphi = \varphi$'yi, hangileri $S\varphi = -\varphi$'yi sağlar?
2. $P_+$, bildiğiniz bir iç çarpım için bir ortogonal izdüşüm müdür?
3. @eq:plem-poincare-bertrand içinde $\varphi(\tau, \tau_1) = \tau_1 - \tau$ olsun. Üç terimin hepsini hesaplayın.
:::
