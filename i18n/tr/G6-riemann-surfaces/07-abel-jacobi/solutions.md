---
title: "Çözümler"
source: content/G6-riemann-surfaces/07-abel-jacobi/solutions.md
source_hash: "12e49f20"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ajac-torus
1. Koşul $\frac{1}{2} + \frac{i}{2} - 2a \in \Lambda$'dır. Demek ki $a \in \frac{1}{4}(1 + i) + \frac{1}{2}\Lambda$'dır ve bu, simidin dört noktasını verir.
2. Yeni bir $p_1$ başlangıç noktası her integrale $\int_{p_1}^{p_0} dz$ ekler. Toplam, bu sayının $\deg D$ katı kadar değişir. Demek ki derece $0$ için hiçbir şey değişmez, derece $1$ için ise toplam $\int_{p_1}^{p_0} dz$ sabiti kadar değişir.
3. Böyle bir fonksiyon yoktur. $2q - 2p$ esas olduğundan $5q - 5p$, $q - p$'ye doğrusal denktir ve $q - p$ esas değildir.
:::

::: answer chk:ajac-homology-basis
1. $2 \, a \cdot a + 2 \, a \cdot b + b \cdot a + b \cdot b = 2 - 1 = 1$. @prop:ajac-intersection önermesinin 2. maddesi gereğince bir taban oluştururlar.
2. $0$. Lemmanın ispatında iki kesişme $1$ ve $-1$ verir.
3. $a_1 = c_1$, $b_1 = c_2$, $a_2 = c_1 + c_3$, $b_2 = c_4$, $a_3 = c_1 + c_3 + c_5$, $b_3 = c_6$. O zaman $a_3 \cdot b_2 = c_3 \cdot c_4 + c_5 \cdot c_4 = 1 - 1 = 0$'dır.
:::

::: answer chk:ajac-bilinear
1. $dz \wedge d\bar z = -2i \, dx \wedge dy$ olduğundan sol taraf $\int dz \wedge d\bar z = -2i \operatorname{Im} \tau$'dur. Sağ taraf $1 \cdot \bar\tau - \tau \cdot 1 = -2i \operatorname{Im} \tau$'dur.
2. Bütün periyotları gerçek olamaz, çünkü o zaman @eq:ajac-positivity eşitliğinin sol tarafı $0$ olurdu. A-periyotlarının hepsi gerçek olabilir: normalleştirilmiş tabanın $\omega_1$'inin A-periyotları $1, 0, \dots, 0$'dır.
3. $\operatorname{Im} Z$'nin köşegeninde $-1$ elemanı vardır, dolayısıyla pozitif tanımlı değildir.
:::

::: answer chk:ajac-jacobian
1. $\bar\omega$ için aynı bağıntıyı elde etmek üzere $\sum_i r_i \int_{c_i} \omega = 0$ bağıntısının eşleniği alınır. Bu, $\bar r_i = r_i$ olmasını gerektirir.
2. Grup olarak $\operatorname{Jac} X \cong (\mathbb{R}/\mathbb{Z})^{2g}$'dir, dolayısıyla böyle $2^{2g}$ nokta vardır.
3. $A$'nın başlangıç noktası $p_0$ olmak üzere, $-2 A(p_1)$ kadar.
:::

::: answer chk:ajac-abel
1. $\wp$, derecesi $2$ olan bir fonksiyondur ve çift fonksiyondur. Demek ki bir $z$ için $\wp^*[t] = [z] + [-z]$'dir ve bu noktaların toplamı bütün $t$'ler için $0$'dır.
2. $\int_X \eta \wedge \omega$ integralleri $\sum_{k \geq 1} \int_{\gamma_k} \omega$'nın $2 \pi i$ katıdır. Bunlar periyotlardır, ama $0$ olmayabilirler. O zaman $\bar\partial G = \eta$ olan bir $G$ yoktur.
3. $f$'nin, mertebesi $2$ olan yalnız bir kutbu vardır, dolayısıyla derecesi $2$'dir. $g \geq 2$ için $X$ yüzeyi hipereliptiktir ve $p$ ile $q$, $f$'nin dallanma noktalarıdır.
:::

::: answer chk:ajac-inversion
1. $T^3 - 3T^2 + 3T - 1 = (T - 1)^3$'tür, dolayısıyla bölen $3 \cdot 1$, yani üç kez $1$ noktasıdır. $(1 + \varepsilon, 1, 1)$ ve $(1, 1 + \varepsilon, 1)$'in görüntüsü aynı olduğundan, dönüşüm $(1, 1, 1)$ yakınında birebir değildir.
2. $E$ efektif olmayabilir. Riemann-Roch teoremi onun yerine aynı sınıftaki efektif bir bölen koyar.
3. @thm:ajac-abel gereğince $A_2(D) = 0$, $D \sim 2 \infty$ demektir. $2 \infty$ bir kanonik bölendir. Demek ki çözümler $p + \sigma(p)$ bölenleridir; $2 \infty$ ve $w_k$ dallanma noktaları için $2 w_k$ bunların arasındadır.
:::

::: answer chk:ajac-theta
1. $m = 2$ ile @prop:ajac-theta-periodicity gereğince $\theta(z + 1 + 2\tau, \tau) = e^{-4 \pi i \tau - 4 \pi i z} \, \theta(z, \tau)$'dur.
2. Bütün $e^{\pi i n^2 \tau}$ terimlerinin mutlak değeri $1$'dir, dolayısıyla $0$'a yaklaşmazlar.
3. $e = \frac{1}{2}(1 + i)$ ya da bu sayı artı $\Lambda$'nın bir elemanı. Fonksiyon için, toplamlar eşit olacak biçimde $a_1 = \frac{1}{2}$, $a_2 = \frac{1}{2} - 1$ ve $b_1 = b_2 = 0$ alın. $1$ periyodu gereğince @eq:ajac-theta-quotient içindeki payın iki çarpanı aynıdır ve $f(z) = \big( \theta(z - \frac{i}{2}, i) / \theta(z - \frac{1}{2}(1 + i), i) \big)^2$'dir.
:::

## Alıştırmalar

::: solution exr:ajac-torus-matrix
1. $z \mapsto z/\omega_1$ dönüşümü, $\tau = \omega_2/\omega_1$ ile, $\mathbb{C}/(\mathbb{Z} + \tau\mathbb{Z})$ üzerine biholomorftur. @prop:ajac-torus-period gereğince $t \mapsto [t\omega_1]$ ve $t \mapsto [t\omega_2]$ yolları bir kanonik tabandır, $dz/\omega_1$ normalleştirilmiştir ve $Z = (\omega_2/\omega_1)$'dir.
2. $dz$'nin $a'$ ve $b'$ boyunca periyotları $1 + i$ ve $i$'dir, dolayısıyla $\tau' = i/(1 + i) = \frac{1}{2}(1 + i)$'dir. Bu, $p = q = s = 1$ ve $r = 0$ için @eq:ajac-change ile uyuşur.
:::

::: solution exr:ajac-torus-intersection
1. $a \cdot a = b \cdot b = 0$ ve $a \cdot b = 1 = - b \cdot a$'dır, dolayısıyla bilineerlik $ps - qr$ verir.
2. $3s - 5r = 1$'in bir çözümü $s = 2$, $r = 1$'dir, dolayısıyla $d = a + 2b$'dir.
3. $\gcd(p, q) = 1$ ise $ps - qr = 1$ olan $r, s$ vardır ve @prop:ajac-intersection gereğince $pa + qb$ ve $ra + sb$ sınıfları bir taban oluşturur. Bir asal sayı $p$ ve $q$'yu bölüyorsa, $pa + qb$ ile herhangi bir başka sınıfın $a, b$ tabanındaki determinantını böler, dolayısıyla determinant $\pm 1$ değildir. $p = q = 0$ durumu açıktır.
:::

::: solution exr:ajac-sphere
1. $\Omega(\mathbb{P}^1) = 0$'dır, dolayısıyla $\operatorname{Jac} \mathbb{P}^1 = \mathbb{C}^0$ bir noktadır ve $A$ sabittir.
2. $f(z) = z^2 (z - 1)/(z - i)^3$. Sonsuzdaki değeri $1$'dir, dolayısıyla orada sıfırı ya da kutbu yoktur. Bütün öteki çözümler $c \neq 0$ ile $cf$'dir.
3. Böleni $p - q$ olan fonksiyon vardır: sonlu $p$ ve $q$ için $(z - p)/(z - q)$. Derecesi $1$'dir ve $\mathbb{P}^1$ için bu bir çelişki değildir. $A$ bir daldırma da değildir, çünkü hiçbir holomorf diferansiyel $p$'de sıfırdan farklı değildir.
:::

::: solution exr:ajac-bilinear-check
$\theta \wedge \eta = (ps - qr) \, dz \wedge d\bar z$'dir, dolayısıyla sol taraf $-2i (ps - qr) \operatorname{Im} \tau$'dur. Periyotlar $A(\theta) = p + q$, $B(\theta) = p\tau + q\bar\tau$, $A(\eta) = r + s$ ve $B(\eta) = r\tau + s\bar\tau$'dur. Demek ki
$$ (p + q)(r\tau + s\bar\tau) - (p\tau + q\bar\tau)(r + s) = ps \, (\bar\tau - \tau) + qr \, (\tau - \bar\tau) = -2i \, (ps - qr) \operatorname{Im} \tau . $$
:::

::: solution exr:ajac-symmetric
1. $\omega'_i$ ve $\omega'_j$ için @thm:ajac-bilinear teoreminin 2. maddesi $\sum_k (\mathcal{A}_{ki} \mathcal{B}_{kj} - \mathcal{B}_{ki} \mathcal{A}_{kj}) = 0$, yani $\mathcal{A}^{\mathsf T} \mathcal{B} = \mathcal{B}^{\mathsf T} \mathcal{A} = (\mathcal{A}^{\mathsf T} \mathcal{B})^{\mathsf T}$ olduğunu söyler. $\mathcal{A}$ matrisi @prop:ajac-normalized gereğince tersinirdir. $M = \mathcal{A}^{-1}$ için $M^{\mathsf T} (\mathcal{A}^{\mathsf T} \mathcal{B}) M = \mathcal{B} \mathcal{A}^{-1}$ matrisi simetriktir.
2. $a'_k \cdot b'_l = - b_k \cdot a_l = \delta_{kl}$'dir ve öteki çarpımlar $0$'dır. Sınıflar bir taban oluşturur. Eski normalleştirilmiş diferansiyeller için yeni matrisler $\mathcal{A}' = Z$ ve $\mathcal{B}' = -I$'dır. Demek ki yeni periyot matrisi $\mathcal{B}' \mathcal{A}'^{-1} = -Z^{-1}$'dir.
:::

::: solution exr:ajac-torus-inverse
1. $X$ üzerinde kapalı bir yol, $\mathbb{C}/\Lambda$ üzerinde kapalı bir yola karşılık gelir ve $\omega$'nın integrali $dz$'nin integralidir. Demek ki $\omega$'nın periyotları $\Lambda$'nın elemanlarıdır. $p = \psi([z])$ için $[0]$'dan $[z]$'ye bir yolun görüntüsünü alın. O zaman $A(p) = [z]$'dir, dolayısıyla $A = \psi^{-1}$'dir.
2. $f = y - mx - c$ fonksiyonunun yalnızca bir kutbu vardır; bu kutup $\infty$'dadır ve mertebesi $3$'tür. Sıfırları, katlılıklarıyla, $p, q, r$'dir, dolayısıyla $\operatorname{div} f = p + q + r - 3 \infty$'dur. @thm:ajac-abel gereğince $A(p) + A(q) + A(r) = 3 A(\infty) = 0$'dır.
:::

::: solution exr:ajac-sym-sphere
1. Üç sayı $(aS + bT)(cS + dT)$'nin katsayılarıdır. $\mathbb{C}$ üzerinde sıfırdan farklı her $\alpha S^2 + \beta ST + \gamma T^2$ formu, sıra ve skalerler farkıyla biricik biçimde, iki doğrusal formun çarpımıdır. Demek ki dönüşüm iyi tanımlıdır, birebir ve örtendir. $(z_1 : 1), (z_2 : 1)$ sonlu nokta ikilileri üzerinde dönüşüm $(z_1 z_2 : z_1 + z_2 : 1)$'dir. $s_1 = z_1 + z_2$ ve $s_2 = z_1 z_2$ sayıları @eq:ajac-symmetric-chart haritasıdır ve aynı zamanda $\mathbb{P}^2$'nin afin koordinatlarıdır, dolayısıyla dönüşüm orada biholomorftur. Başka bir ikili için $\mathbb{C}^2$'nin, iki noktayı da sonlu yapan tersinir bir doğrusal dönüşümünü seçin. Bu, kuadratik formların katsayıları üzerinde tersinir bir doğrusal dönüşümle, dolayısıyla $\mathbb{P}^2$ üzerinde biholomorf bir dönüşümle etki eder ve birinci durum uygulanır.
2. Köşegen, kare olan formlara gider. Bu, $\beta^2 = 4 \alpha\gamma$ koniğidir. Sabit tutulan bir $(a : b)$ noktası için görüntü $(c, d)$'ye göre doğrusaldır, dolayısıyla bir doğrudur. Bu doğru konikle yalnızca $2 (a : b)$'nin görüntüsünde karşılaşır, dolayısıyla bir teğet doğrudur.
:::

::: solution exr:ajac-theta-heat
1. $\operatorname{Im} \tau \geq \lambda > 0$ için indisi $n$ olan terimin mutlak değeri en çok $e^{- \pi \lambda n^2 + 2 \pi |n| |\operatorname{Im} z|}$'dir. Bu sayıların toplamı sonludur. Demek ki seri her $\operatorname{Im} \tau \geq \lambda$ yarı düzlemi üzerinde düzgün yakınsar ve limit holomorftur.
2. Holomorf fonksiyonların yerel düzgün limitleri terim terim türetilebilir. $e^{\pi i n^2 \tau + 2 \pi i n z}$ terimi üzerinde $\partial/\partial\tau$ operatörü $\pi i n^2$ ile çarpmadır ve $\partial^2/\partial z^2$ operatörü $-4 \pi^2 n^2 = 4 \pi i \cdot \pi i n^2$ ile çarpmadır.
:::

::: solution exr:ajac-involution
1. $c \in \mathbb{C}$ için $x - c$ fonksiyonunun böleni, $p$ $c$'nin üzerinde bir nokta olmak üzere, $p + \sigma(p) - \infty_1 - \infty_2$'dir. @thm:ajac-abel gereğince, $x$'in sonlu olduğu bütün $p$'ler için $A(p) + A(\sigma(p)) = A(\infty_1) + A(\infty_2)$'dir. $p = \infty_1$ için bu, $\sigma(\infty_1) = \infty_2$ olduğundan geçerlidir.
2. $w$ başlangıç noktası olsun. O zaman $A(w) + A(\sigma(w)) = 0$'dır, dolayısıyla sabit $0$'dır. Bir $w_k$ dallanma noktası $\sigma$ altında sabittir, dolayısıyla $2A(w_k) = 0$'dır. Görüntüler @thm:ajac-embedding gereğince birbirinden farklıdır. $y$ fonksiyonunun böleni $\sum_k w_k - (g + 1)(\infty_1 + \infty_2)$'dir ve $A(\infty_1) + A(\infty_2) = 0$'dır, dolayısıyla $\sum_k A(w_k) = 0$'dır.
:::

::: solution exr:ajac-fibres
1. $x - c$ fonksiyonunun böleni $p + \sigma(p) - 2\infty$'dur, dolayısıyla $A(p) + A(\sigma(p)) = 0$'dır. Tersine, $A(p) + A(q) = 0$, $A(q) = A(\sigma(p))$ verir ve $A$ birebirdir.
2. @thm:ajac-inversion gereğince böyle bir $D$ vardır. $D \neq D'$ bölenlerinin görüntüsü aynı olsun. @prop:ajac-classes gereğince sıfırdan farklı bir $\omega \in \Omega(X)$, $D$ üzerinde sıfırdır. $\deg D = 2 = \deg K$ olduğundan $D = \operatorname{div} \omega$ kanoniktir. $2\infty = \operatorname{div}(dx/y)$ de öyledir ve $A_2(D) = A_2(2\infty) = 0$'dır. Bu, $x \neq 0$ için olanaksızdır. $-x$'in böleni $\sigma(p) + \sigma(q)$'dur.
:::

::: solution exr:ajac-cut-open
1. $P$ konvekstir ve $\kappa^* \theta$, $P$'nin, konveks alabileceğimiz bir komşuluğu üzerinde kapalıdır, dolayısıyla orada $\kappa^* \theta = dF$'dir. Eğrilerin $X$'teki alanı $0$'dır, dolayısıyla $\int_X \theta \wedge \eta$, $dF \wedge \kappa^* \eta = d(F \kappa^* \eta)$'nın $P$ üzerindeki integralidir. Çokgen üzerinde Stokes teoremi, saat yönünün tersine, $\partial P$ üzerindeki integrali verir.
2. $a_i$ üzerindeki $x$ ile $a_i^{-1}$ üzerindeki $x'$'in görüntüsü aynı olsun. O zaman $F(x') - F(x)$, $\kappa^* \theta$'nın sınır boyunca $x$'ten $x'$'e integralidir. $a_i$'nin $x$'ten sonraki kalanı ile $a_i^{-1}$'in $x'$'ten önceki kısmı birbirini götürür, dolayısıyla $F(x') - F(x) = B_i(\theta)$'dır. İki kenar şunu verir:
$$ \int_{a_i} F \eta - \int_{a_i} (F + B_i(\theta)) \, \eta = - B_i(\theta) A_i(\eta) . $$
$b_i$ üzerindeki $y$ ile $b_i^{-1}$ üzerindeki $y'$ için $y$'den $y'$'ye yol $a_i^{-1}$'in tamamını içerir, dolayısıyla $F(y') - F(y) = - A_i(\theta)$'dır. İki kenar $A_i(\theta) B_i(\eta)$ verir. $i$ üzerinden toplayın.
:::

::: solution exr:ajac-reciprocity
1. @thm:hodg-singularities gereğince kutupları ve rezidüleri bunlar olan bir diferansiyel vardır. $r_i$, bunun $a_i$ boyunca integrali olmak üzere, $\sum_i r_i \omega_i$'yi çıkarın. İki çözümün farkı holomorftur ve bütün A-periyotları $0$'dır, dolayısıyla @prop:ajac-normalized gereğince $0$'dır.
2. $P$ üzerinde $\kappa^* \omega_i = dF_i$ olsun ve $\theta = \theta_{pq}$ yazın. Sınır üzerinde $\theta$ pürüzsüzdür ve @exr:ajac-cut-open alıştırmasının 2. maddesindeki hesap yalnızca sınırı kullanır. $\omega_i, \theta$ ikilisi için bu hesap şunu verir:
$$ \int_{\partial P} F_i \, \kappa^* \theta = \sum_j \Big( \delta_{ij} \int_{b_j} \theta - Z_{ji} \int_{a_j} \theta \Big) = \int_{b_i} \theta . $$
İçeride $F_i \theta$, kutupları $p$ ve $q$, rezidüleri $F_i(p)$ ve $-F_i(q)$ olan bir meromorf diferansiyeldir. Stokes teoremi gereğince sınır integrali $2 \pi i (F_i(p) - F_i(q)) = 2 \pi i \int_q^p \omega_i$'dir.
3. $\Theta = \sum_k \theta_{p_k q_k}$ olsun. $A(D) = 0$ olduğundan, öyle $m_i, n_i$ tam sayıları vardır ki bütün $i$'ler için $\sum_k \int_{q_k}^{p_k} \omega_i = m_i + \sum_j Z_{ij} n_j$ olur. $\Theta' = \Theta - 2 \pi i \sum_j n_j \omega_j$ olsun. O zaman
$$ \int_{a_i} \Theta' = - 2 \pi i \, n_i , \qquad \int_{b_i} \Theta' = 2 \pi i \Big( m_i + \sum_j Z_{ij} n_j \Big) - 2 \pi i \sum_j n_j Z_{ij} = 2 \pi i \, m_i . $$
Kutupları çıkarılmış $P$ çokgeni, sınırı ile kutupların çevresindeki, sınıra doğru parçalarıyla bağlanan küçük çemberlerin birleşimine deforme edilebilir. Demek ki kutuplardan kaçınan her kapalı yol, $a_i, b_i$ eğrilerinin ve küçük çemberlerin bir toplamına homologdur. $\Theta'$'nın rezidüleri tam sayıdır, dolayısıyla her kapalı yol boyunca integrali $2 \pi i \mathbb{Z}$'dedir. O zaman $f = \exp \int \Theta'$ kutupların dışında iyi tanımlıdır ve $df/f = \Theta'$'dır. Rezidüsü $n$ olan bir kutbun yakınında, bir $z$ haritasıyla, $u$ holomorf ve $0$'dan farklı olmak üzere $f = z^n u$'dur. Bütün öteki noktalarda $f$ holomorftur ve $0$ değildir. Demek ki $\operatorname{div} f = D$'dir.
:::

::: solution exr:ajac-necessity
1. Bir $p$ noktasının yakınında, $D = \operatorname{div} f$ ile, $f$ ve $\psi$'nin ikisi de $z^{D(p)}$ çarpı sıfırı olmayan pürüzsüz bir fonksiyondur. Demek ki $u$ genişler. Yerel olarak $du/u = d \log u$ kapalıdır. Kapalı bir $c$ yolu için $\int_c du/u = \int_{u \circ c} dw/w$ integrali, $0$ çevresindeki bir dolanım sayısının $2 \pi i$ katıdır.
2. $\omega$'nın tipi $(1, 0)$'dır, dolayısıyla $du/u$'nun yalnızca $(0, 1)$ tipindeki parçası sayılır. $\bar\partial f = 0$ olduğundan bu parça $-\bar\partial\psi/\psi$'dir. Şimdi @eq:ajac-weak-integral eşitliğini kullanın.
3. $\theta = \frac{1}{2 \pi i} du/u$ formunun periyotları tam sayıdır. $c = \sum_j (A_j(\theta) \, b_j - B_j(\theta) \, a_j)$ olsun. @thm:ajac-bilinear gereğince $\int_X \theta \wedge \omega = \int_c \omega$'dır. 2\. madde ile, bütün $\omega$'lar için $\sum_k \int_{\gamma_k} \omega = - \int_c \omega$'dır, dolayısıyla @eq:ajac-chain gereğince $A(D) = 0$'dır.
:::

::: solution exr:ajac-inversion-two
1. $x_1 \neq x_2$ ve $y_1 y_2 \neq 0$ ile $p = (x_1, y_1)$ ve $q = (x_2, y_2)$ olsun. İki noktada da harita olarak $x$ alındığında, $\omega_1 = dx/y$, $\omega_2 = x \, dx/y$ için $A_2$'nin türevinin satırları $(1/y_1, x_1/y_1)$ ve $(1/y_2, x_2/y_2)$'dir. Determinantı $(x_2 - x_1)/(y_1 y_2) \neq 0$'dır. @thm:inverse-function gereğince $H$ bir açık küme içerir. $\sigma^* \omega_j = - \omega_j$ ve $\sigma(\infty) = \infty$ olduğundan $-A(p) = A(\sigma(p))$'dir, dolayısıyla $-H = H$'dir.
2. $u$, $i = 1, \dots, 4$ için $u(x(p_i)) = y(p_i)$ olan, derecesi en çok $3$ olan polinom olsun. $y - u(x)$ fonksiyonu $0$ değildir. Biricik kutbu $\infty$'dur ve mertebesi en çok $6$'dır, çünkü orada $y$'nin mertebesi $5$, $x$'in mertebesi $2$'dir. Demek ki böleni $p_1 + \dots + p_4 + r_1 + r_2 - 6\infty$'dur; burada $r_1, r_2$, $\infty$ olabilir. @thm:ajac-abel teoremindeki gereklik ile $A(p_1) + \dots + A(p_4) = - A(r_1) - A(r_2) = A_2(\sigma(r_1) + \sigma(r_2)) \in H$'dir.
3. 2\. maddedeki $(p_1, \dots, p_4)$ listeleri $X^4$'te yoğundur, toplam süreklidir ve $H$ kompakttır, dolayısıyla kapalıdır. Demek ki bütün listeler için $A(p_1) + \dots + A(p_4) \in H$'dir, yani $H + H \subseteq H$'dir. Ayrıca $0 = A_2(2\infty) \in H$ ve $-H = H$'dir. Demek ki $H$ bir alt gruptur. Bir açık küme içerir, dolayısıyla açıktır ve kosetleri de açıktır. $\operatorname{Jac} X$ bağlantılıdır, dolayısıyla $H = \operatorname{Jac} X$'tir.
:::

::: solution exr:ajac-jacobi
1. $0 \leq n_i \leq N$ olan $(N + 1)^3$ tane $\sum_i n_i v_i$ toplamı birbirinden farklıdır ve $C = \sum_i |v_i|$ olmak üzere, yarıçapı $CN$ olan bir disktedir. Diski, kenarı $C$ olan $4N^2$ kareyle örtün ve $M^2 \leq N/5 < (M + 1)^2$ olmak üzere her birini $M^2$ eş kareye bölün. Bunlar $(N + 1)^3$'ten az karedir, dolayısıyla iki toplam bunlardan birinin içindedir. Farkları, uzunluğu en çok $2C/M$ olan sıfırdan farklı bir periyottur ve bu uzunluk $0$'a yaklaşır. Demek ki sıfırdan farklı $w_n \to 0$ periyotları vardır. $f$, $z_0$'da holomorfsa bütün büyük $n$'ler için $f(z_0 + w_n) = f(z_0)$'dır ve özdeşlik teoremi gereğince $f$ sabittir.
2. @ex:ajac-fifth-periods gereğince periyotlar, $P_1 \neq 0$ ile, $P_1 \mathbb{Z}[\zeta]$'dır. $\mathbb{Z}[\zeta]$ halkası, irrasyonel olan $\zeta + \zeta^{-1} = \frac{1}{2}(\sqrt{5} - 1)$'i içerir. Demek ki $\mathbb{R}$'nin yoğun bir $S$ alt kümesini içerir ve $S + \zeta S$, $\mathbb{R} + \zeta\mathbb{R} = \mathbb{C}$'de yoğundur.
3. $A(X)$ kompakt ve dolayısıyla kapalı olduğundan $U$ açıktır. $(u, v) \in U$ ve $D = p_1 + p_2$ olsun. $0 = A(\infty)$ dışarıda bırakıldığından bu bölen @exr:ajac-fibres gereğince biriciktir. Noktaların hiçbiri $\infty$ değildir ve $p_2 \neq \sigma(p_1)$'dir. $A_2$'nin $D$'de tersinir bir türevi olduğunu gösteriyoruz. $p_1 \neq p_2$ ise, @thm:ajac-inversion teoreminin Adım 2'sindeki gibi, çekirdekteki bir vektör, $p_1$ ve $p_2$'de sıfırları olan bir $\omega = t_1 \omega_1 + t_2 \omega_2$ formudur. $p_1 = p_2$ ise bir $z$ haritasında $\omega_j = (h_{j0} + h_{j1} z + \cdots) \, dz$ olsun. $s_1, s_2$ koordinatlarında $A_2$'nin $j$. bileşeni $h_{j0} s_1 + \frac{1}{2} h_{j1} (s_1^2 - 2s_2) + \cdots$'dır ve yazılmayan terimlerin $s = 0$'daki türevi $0$'dır. Demek ki türevin satırları $(h_{j0}, -h_{j1})$'dir ve bunların arasındaki bir bağıntı, $p_1$'de mertebesi en az $2$ olan bir sıfırı olan bir $\omega$ formudur. İki durumda da $\omega \neq 0$, $D = \operatorname{div} \omega$ verirdi; bu, $A_2(D) = 0$ olan bir kanonik bölendir. Bu olanaksızdır. Demek ki $A_2$'nin $(u, v) \bmod \Lambda$ yakınında holomorf bir tersi vardır (@thm:inverse-function) ve bu ters $D$ yakınındaki bölenleri verir. $F = x$ ve $F = x^2$ ile @eq:ajac-power-sum gereğince $x(p_1) + x(p_2)$ ve $x(p_1)^2 + x(p_2)^2$ toplamları bölenin holomorf fonksiyonlarıdır, $x(p_1) \, x(p_2)$ çarpımı da öyledir. Fonksiyonlar yalnızca $(u, v)$'nin sınıfına bağlıdır, dolayısıyla $\Lambda$ altında değişmezdir.
:::

::: solution exr:ajac-riemann-zeros
$\varepsilon_i$'ler $\mathbb{C}^g$'nin birim vektörleri olsun ve $d\Theta/\Theta = \beta$ yazın.

1. $\theta = \omega_j$ için @exr:ajac-cut-open gereğince: $a_i$ üzerindeki $x$ ile $a_i^{-1}$ üzerindeki $x'$'in görüntüsü aynıysa $F(x') = F(x) + Z\varepsilon_i$'dir. $b_i$ üzerindeki $y$ ile $b_i^{-1}$ üzerindeki $y'$'nin görüntüsü aynıysa $F(y') = F(y) - \varepsilon_i$'dir. @prop:ajac-theta-periodicity gereğince
$$ \Theta(x') = e^{- \pi i Z_{ii} - 2 \pi i (F_i(x) - e_i)} \, \Theta(x) , \qquad \Theta(y') = \Theta(y) . $$
Demek ki $\beta(x') = \beta(x) - 2 \pi i \, dF_i(x)$ ve $\beta(y') = \beta(y)$'dir.
2. $\Theta$, $X$'in karmaşık yapısına göre holomorftur ve $\beta$'nın her sıfırda, rezidüsü sıfırın mertebesi olan basit bir kutbu vardır. Demek ki $\int_{\partial P} \beta$, sıfırların sayısının $2 \pi i$ katıdır. $b_i$ ve $b_i^{-1}$ kenarları birbirini götürür. $a_i$ ve $a_i^{-1}$ kenarları $2 \pi i \int_{a_i} dF_i = 2 \pi i$ verir. $i$ üzerinden toplam $2 \pi i g$'dir.
3. $F_j \beta$'nın rezidüleriyle $2 \pi i \sum_k F_j(w_k) = \int_{\partial P} F_j \beta$'dır. $n_i = \frac{1}{2 \pi i} \int_{a_i} \beta$ olsun. $F$, $a_i$ boyunca $\varepsilon_i$ kadar değiştiğinden ve böylece $\Theta$'nın iki uçtaki değeri aynı olduğundan bu bir tam sayıdır. $a_i$ ve $a_i^{-1}$ kenarları şunu verir:
$$ \int_{a_i} \big( F_j \beta - (F_j + Z_{ij})(\beta - 2 \pi i \, dF_i) \big) = 2 \pi i \Big( \int_{a_i} F_j \, dF_i - Z_{ij} n_i + Z_{ij} \Big) . $$
$b_i$ ve $b_i^{-1}$ kenarları $\delta_{ij} \int_{b_i} \beta$ verir. $y_j$, $b_j$ kenarının ilk noktası olsun. $b_j$ boyunca $F$ vektörü $Z\varepsilon_j$ kadar değişir, dolayısıyla bir $n'_j$ tam sayısıyla $\int_{b_j} \beta = - \pi i Z_{jj} - 2 \pi i (F_j(y_j) - e_j) + 2 \pi i \, n'_j$'dir. Buradan şu çıkar:
$$ \sum_k F_j(w_k) = e_j + \kappa_{0, j} + n'_j + \sum_i Z_{ji} (1 - n_i) , \qquad \kappa_{0, j} = \sum_i \int_{a_i} F_j \, dF_i - \tfrac{1}{2} Z_{jj} - F_j(y_j) . $$
Birinci formülün son iki terimi $\Lambda$'da bir vektör oluşturur ve $\kappa_0$, $e$'ye bağlı değildir.
:::

::: solution exr:ajac-compute
1. Altı basamakla
$$ Z = \begin{pmatrix} -0.333333 + 0.942809 \, i & -0.333333 - 0.471405 \, i \\ -0.333333 - 0.471405 \, i & 0.666667 + 0.942809 \, i \end{pmatrix} , $$
olur; bu, $\frac{1}{3} \left( \begin{smallmatrix} -1 + 2\sqrt{2} \, i & -1 - \sqrt{2} \, i \\ -1 - \sqrt{2} \, i & 2 + 2\sqrt{2} \, i \end{smallmatrix} \right)$ olduğunu düşündürür. Matris simetriktir ve $\operatorname{Im} Z$'nin özdeğerleri $\frac{1}{3}\sqrt{2}$ ve $\sqrt{2}$'dir.
2. Bir elemanın en büyük hatası yaklaşık $7 \cdot 10^{-4}$, $4 \cdot 10^{-7}$, $3 \cdot 10^{-10}$ ve $2 \cdot 10^{-13}$'tür. Sekiz düğüm daha eklemek hatayı $1000$'den fazlaya böler, dolayısıyla hata geometrik olarak düşer.
3. Yuvarlama farkıyla altı değer $0$'dır. Bunlar $p^{\mathsf T} q$'nun tek sayı olduğu noktalardır. $n$'yi $-q - n$ ile eşlemek, @prop:ajac-theta-zero içindeki gibi, bu altı değerin tam olarak $0$ olduğunu gösterir.
:::

::: solution exr:ajac-lean
Birinci lemma $\wp$'nin türevinin yerine Mathlib'in `derivWeierstrassP` dediği fonksiyonu koyar, ikincisi diferansiyel denklemdir.

```lean
import Mathlib.Analysis.SpecialFunctions.Elliptic.Weierstrass

example (L : PeriodPair) (z : ℂ) (hz : z ∉ L.lattice) :
    deriv L.weierstrassP z ^ 2 =
      4 * L.weierstrassP z ^ 3 - L.g₂ * L.weierstrassP z - L.g₃ := by
  rw [L.deriv_weierstrassP, L.derivWeierstrassP_sq z hz]
```
:::
