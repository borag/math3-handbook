---
title: Problemlerin aktarılması
source: content/N5-complex-analysis/09-conformal/09-conf-transfer.md
source_hash: "e7e4811b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir konform dönüşüm bir bölgeyi başka bir bölgeye taşır. Bu kısım, konform dönüşümün harmonik fonksiyonları da taşıdığını ve böylece Laplace denklemi için sınır değer problemlerini çözümün bilindiği bölgelere aktardığını gösterir.

## Harmonik fonksiyonlar ve holomorf dönüşümler

::: proposition prop:conf-harmonic-composition (Holomorf dönüşümler altında harmonik fonksiyonlar)
$f \colon U \to V$ holomorf olsun ve $u \colon V \to \mathbb{R}$ fonksiyonu $C^2$ sınıfından olsun. O zaman şu eşitlik sağlanır:
$$ \Delta (u \circ f) = |f'|^2 \, (\Delta u) \circ f . $$ {#eq:conf-laplacian-chain}
Özel olarak, $u$ fonksiyonu $V$ üzerinde bir [[harmonic-function]] ise $u \circ f$ fonksiyonu $U$ üzerinde harmoniktir.
:::

::: proof
@def:hol-wirtinger içindeki Wirtinger türevlerini kullanırız; burada $\Delta = 4 \frac{\partial^2}{\partial z \, \partial \bar z}$ olur. Bunlar için zincir kuralı şöyledir: $\frac{\partial}{\partial z} (u \circ f) = \big( \frac{\partial u}{\partial w} \circ f \big) \frac{\partial f}{\partial z} + \big( \frac{\partial u}{\partial \bar w} \circ f \big) \frac{\partial \bar f}{\partial z}$. $f$ holomorf olduğu için $\frac{\partial f}{\partial z} = f'$ ve $\frac{\partial \bar f}{\partial z} = \overline{\partial f / \partial \bar z} = 0$ olur, dolayısıyla şu eşitlik elde edilir:
$$ \frac{\partial}{\partial z} (u \circ f) = \Big( \frac{\partial u}{\partial w} \circ f \Big) f' . $$
Şimdi $\frac{\partial}{\partial \bar z}$ uygulayalım. $f'$ çarpanı holomorftur, bu yüzden $\frac{\partial f'}{\partial \bar z} = 0$ olur ve zincir kuralı $\frac{\partial}{\partial \bar z} \big( \frac{\partial u}{\partial w} \circ f \big) = \big( \frac{\partial^2 u}{\partial w \, \partial \bar w} \circ f \big) \overline{f'}$ verir. $4$ ile çarpın.
:::

::: lean prop:conf-harmonic-composition
:::

[[laplacian]], $|f'|^2$ çarpanını alır; bu çarpan, $f$ fonksiyonunun Jacobi matrisinin [[determinant|determinantıdır]]. Harmonik fonksiyonlar bu çarpana ihtiyaç duymaz: Laplace operatörleri önce de sonra da $0$'dır.

## Dirichlet problemi

$V$ bölgesi üzerindeki Dirichlet problemi, $V$ üzerinde harmonik, $\overline V$ üzerinde sürekli ve $\partial V$ sınırında verilen bir $\varphi$ fonksiyonuna eşit olan bir $u$ fonksiyonu arar. Sınırlı bir bölgede bu problemin en fazla bir çözümü vardır; bunu N2, @prop:hder-no-interior-max sonucundan türettiği harmonik fonksiyonlar için maksimum ilkesiyle gösterir. Bölüm 8, bu problemi disk üzerinde Poisson integraliyle çözer.

::: corollary cor:conf-dirichlet-transfer (Dirichlet probleminin aktarılması)
$f$, $U$ bölgesini $V$ bölgesi üzerine gönderen ve $\overline U$ kümesini $\overline V$ kümesi üzerine bir homeomorfizma olarak genişleyen bir konform dönüşüm olsun. $u$ fonksiyonu $V$ üzerinde $\varphi$ sınır değerleriyle Dirichlet problemini çözüyorsa, $u \circ f$ fonksiyonu $U$ üzerinde $\varphi \circ f$ sınır değerleriyle aynı problemi çözer.
:::

::: proof
$u \circ f$ fonksiyonu @prop:conf-harmonic-composition gereğince $U$ üzerinde harmoniktir, $\overline U$ üzerinde süreklidir ve $f$, $\partial U$ kümesini $\partial V$ kümesi üzerine gönderdiği için $\partial U$ üzerinde $\varphi \circ f$ fonksiyonuna eşittir.
:::

::: lean cor:conf-dirichlet-transfer
:::

Aynı yöntem sınırsız bölgeler için ve sıçramalı sınır değerleri için de işler; bunun için $u$ fonksiyonunun sınırlı olmasını ve sıçrama noktaları dışında sınıra kadar sürekli olmasını isteriz. Örnekler $\mathbb{H}$ üzerindeki üç basit çözümle başlar. $\operatorname{Im} w$ fonksiyonu harmoniktir; $\mathbb{H}$ üzerinde $\arg w = \operatorname{Im} \operatorname{Log} w$ fonksiyonu da öyledir ve değerleri $(0, \pi)$ aralığındadır. $\frac{1}{\pi} \arg w$ fonksiyonu pozitif gerçek eksende $0$, negatif gerçek eksende $1$'dir.

::: example ex:conf-dirichlet-regions (Şeritler, daire dilimleri ve yarım diskler)
1. $\{ 0 < \operatorname{Im} z < \pi \}$ şeridinde, $\mathbb{R}$ üzerinde $0$ ve $\mathbb{R} + i\pi$ üzerinde $1$ değerleriyle çözüm $u(z) = \frac{1}{\pi} \arg e^z = \frac{\operatorname{Im} z}{\pi}$ olur.
2. $\{ 0 < \arg z < \theta \}$ dilimi üzerinde, iki kenarda $0$ ve $1$ değerleriyle, $z^{\pi/\theta}$ dönüşümü $u(z) = \frac{1}{\pi} \arg z^{\pi/\theta} = \frac{\arg z}{\theta}$ verir.
3. Üst yarım diskte, $(-1, 1)$ üzerinde $0$ ve yay üzerinde $1$ değerleriyle, @ex:conf-half-disc şunu verir:
$$ u(z) = \frac{1}{\pi} \arg \Big( \frac{1 + z}{1 - z} \Big)^2 = \frac{2}{\pi} \arg \frac{1 + z}{1 - z} . $$ {#eq:conf-half-disc-solution}
$z = \frac{i}{2}$ noktasında bu, $\frac{2}{\pi} \arg \frac{(1 + i/2)^2}{5/4} = \frac{4}{\pi} \arctan \frac12 \approx 0.590$ verir.
:::

## Kanat çevresinde akış

Girdapsız ideal bir akışkanın düzlemsel akışında hız alanı, $F$ holomorf fonksiyonu için $\overline{F'(z)}$ ile verilir; $F$ karmaşık potansiyeldir. Akım çizgileri $\operatorname{Im} F$ fonksiyonunun seviye eğrileridir ve katı bir duvar bir akım çizgisi olmalıdır. $F(z) = z + \frac1z$ potansiyeli için birim çember üzerinde $\operatorname{Im} F = 0$ olur ve $\infty$ noktasında $F'(z) \to 1$ olur; bu yüzden birim diskin çevresindeki düzgün bir akışı tanımlar. $g$ dönüşümü bir kanat profilinin dışını konform olarak diskin dışı üzerine gönderiyorsa, $F \circ g$ kanat çevresindeki akıştır. Kutta ve Joukowski, keskin kenardaki hızı sonlu yapmak için $F$ fonksiyonuna bir girdap terimi ekledi ve kanadın kaldırma kuvvetini bundan türetti.

::: check chk:conf-transfer
1. $\{ \operatorname{Re} z > 0, \operatorname{Im} z > 0 \}$ çeyrek düzleminde, pozitif gerçek eksende $0$ ve pozitif sanal eksende $1$ değerini alan sınırlı harmonik fonksiyonu bulun.
2. $u(w) = |w|^2$ ve $f(z) = z^2$ için @eq:conf-laplacian-chain eşitliğini kontrol edin.
3. Gerçek eksenin $|x| \ge 1$ parçalarının $F(z) = z + \frac1z$ için akım çizgileri olduğunu gösterin ve akışın $\pm i$ noktalarındaki hızını, yani $|F'(z)|$ değerini bulun.
:::
