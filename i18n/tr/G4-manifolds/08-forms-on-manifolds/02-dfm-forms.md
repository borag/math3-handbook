---
title: Manifoldlar üzerinde diferansiyel formlar
source: content/G4-manifolds/08-forms-on-manifolds/02-dfm-forms.md
source_hash: "82f32fa3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir manifold üzerinde $1$-form, Bölüm 7'deki gibi bir kovektör alanıdır. @fig:dfm-opening içindeki (a) paneli, düzlemde bir fonksiyonun $df$ diferansiyelini seviye çizgilerinin istifi olarak çiziyor. $(df)_p(v)$ değeri, $v$'nin kestiği çizgileri sayar. Bir $2$-form her teğet uzaya alterne bir $2$-tensör yerleştirir. (b) paneli bunlardan birini $S^2$ üzerinde, her biri bir dönüş yönü taşıyan küçük karelerden oluşan bir alan olarak çiziyor. Bu kısım resmi kesinleştirir.

## Alterne tensörlerin demeti

$M$ pürüzsüz bir $n$-manifold olsun. Bölüm 7'de, $p$ noktasındaki lifi $T^k(T_p^*M)$ olan $T^kT^*M$ demetini kurduk. Her lifin içinde alterne tensörler, yani $\Lambda^k(T_p^*M)$ bulunur. $\Lambda^kT^*M$, bu uzayların $M$'ye izdüşümle birlikte ayrık birleşimi olsun.

$(U, (x^i))$ bir harita olsun. Her $p \in U$ için $dx^1|_p, \dots, dx^n|_p$ kovektörleri, koordinat vektörlerinin dual tabanını oluşturur (@eq:tgt-df-coordinates). Böylece @prop:dfm-wedge-basis gereğince $dx^I|_p$ tensörleri $\Lambda^k(T_p^*M)$ uzayının tabanını oluşturur ve her $\alpha \in \Lambda^k(T_p^*M)$ için $\alpha = \sum_I \alpha_I \, dx^I|_p$ olur; burada
$$ \alpha_I = \alpha\Big( \frac{\partial}{\partial x^{i_1}}\Big|_p, \dots, \frac{\partial}{\partial x^{i_k}}\Big|_p \Big) . $$ {#eq:dfm-components}
İkinci bir $(\tilde{x}^j)$ haritasında @eq:tgt-covector-change, her $d\tilde{x}^j$ ifadesini $dx^i$'lerin bir bileşimi olarak yazar. Bunlardan $k$ tanesinin kama çarpımını alın ve @eq:dfm-wedge-det ile açın:
$$ d\tilde{x}^J = \sum_I \det\Big( \frac{\partial \tilde{x}^{j_a}}{\partial x^{i_b}} \Big)_{a, b = 1}^{k} \, dx^I . $$ {#eq:dfm-basis-change}
Katsayılar, Jacobi matrisinin $k \times k$ minörleridir ve kesişim üzerinde pürüzsüz fonksiyonlardır. @sec:vbd-constructions içindeki gibi, $(dx^I)$ çatıları $\Lambda^kT^*M$ uzayına, geçiş fonksiyonları bu minörler olan, rankı $\binom{n}{k}$ olan pürüzsüz bir vektör demeti yapısı verir. Bu demet, $T^kT^*M$ demetinin bir alt demetidir ve $\Lambda^1T^*M = T^*M$ olur.

::: definition def:dfm-k-form (Diferansiyel form)
$\Lambda^kT^*M$ demetinin pürüzsüz bir $\omega$ kesitine, yani her $p$ noktasında $T_pM$ üzerinde $p$'ye göre pürüzsüz değişen alterne bir $k$-tensör $\omega_p$ veren kesite, $M$ üzerinde $k$ dereceli bir **manifold üzerinde diferansiyel form** (differential form on a manifold) ya da $k$-form denir. Bir $0$-form, pürüzsüz bir fonksiyondur. $M$ üzerindeki $k$-formların vektör uzayını $\Omega^k(M)$ ile gösteririz.
:::

Yani bir $k$-form, $k$ mertebeli alterne bir kovaryant tensör alanıdır (@def:tlie-tensor-field). Bir haritada şu biçimdedir:
$$ \omega = \sum_{I} \omega_I \, dx^I = \sum_{i_1 < \dots < i_k} \omega_{i_1 \dots i_k} \, dx^{i_1} \wedge \dots \wedge dx^{i_k} , $$ {#eq:dfm-form-coordinates}
burada bileşenler @eq:dfm-components ile verilir ve $\omega$, ancak ve ancak bileşenleri bir atlasın her haritasında pürüzsüz ise pürüzsüzdür. $k > n$ için $\Lambda^k(T_p^*M) = 0$ olduğundan, $n$'den büyük dereceli sıfırdan farklı form yoktur. $n$ dereceli formlar üst formlardır ve bir haritada her biri $f \, dx^1 \wedge \dots \wedge dx^n$ biçimindedir.

@sec:dfm-alternating içindeki işlemler her noktada çalışır. $\alpha \in \Omega^k(M)$ ve $\beta \in \Omega^l(M)$ için $(\alpha \wedge \beta)_p = \alpha_p \wedge \beta_p$ kama çarpımı bir $(k + l)$-formdur. Bir haritadaki bileşenleri, @eq:dfm-wedge gereğince $\alpha$ ve $\beta$ bileşenlerinin çarpımlarının toplamlarıdır, dolayısıyla pürüzsüzdür. Bir $f$ fonksiyonu için $f \wedge \beta = f \beta$ olur. Kama çarpımıyla $\Omega(M) = \bigoplus_k \Omega^k(M)$ toplamı bir cebirdir ve 1'den 3'e kadar olan kurallar bu cebirde geçerlidir. Bir $X$ vektör alanı için $(i_X \omega)_p = i_{X_p} \omega_p$ içsel çarpımı bir $(k - 1)$-formdur ve $i_X(\omega)(X_2, \dots, X_k) = \omega(X, X_2, \dots, X_k)$ olur.

## Küre üzerinde formlar

Kürenin alanı ölçen bir $2$-formu vardır. $p \in S^2$ ve $v, w \in T_pS^2 = p^\perp$ için şunu alın:
$$ \omega_p(v, w) = \det(p, v, w) = p \cdot (v \times w) . $$ {#eq:dfm-area-form}
Bu, $v$ ve $w$ bakımından alterne ve çift doğrusaldır. Ortonormal bir $v$, $w$ çifti için $v \times w$ vektörü $\pm p$'dir, dolayısıyla $\omega_p(v, w) = \pm 1$ olur. $(v, w)$ dışarıdan bakıldığında saat yönünün tersine dönüyorsa işaret $+$'dır; bu, @fig:dfm-opening içindeki karelerin dönüş yönüdür. Böylece $\omega_p(v, w)$, $v$ ve $w$ vektörlerinin paralelkenarının bu işaretle alınmış alanıdır. $\omega$ formuna $S^2$'nin alan formu deriz. @ex:dfm-oriented-plane ile $\mathbf{n} = p$ alındığında $\omega$, $\mathbb{R}^3$ üzerindeki
$$ \Phi = x \, dy \wedge dz + y \, dz \wedge dx + z \, dx \wedge dy $$ {#eq:dfm-area-form-r3}
$2$-formunun $S^2$'ye teğet vektörlere kısıtlanmasıdır.

::: example ex:dfm-area-spherical (Küresel koordinatlarda alan formu)
$x = \sin\varphi \cos\theta$, $y = \sin\varphi \sin\theta$, $z = \cos\varphi$ küresel koordinatlarını alın; $0 < \varphi < \pi$ ve $\theta$, uzunluğu $2\pi$ olan bir aralıkta olsun. Koordinat vektörleri şunlardır:
$$ \partial_\varphi = (\cos\varphi \cos\theta, \ \cos\varphi \sin\theta, \ -\sin\varphi) , \qquad \partial_\theta = (-\sin\varphi \sin\theta, \ \sin\varphi \cos\theta, \ 0) . $$
Vektörel çarpımları $\partial_\varphi \times \partial_\theta = \sin\varphi \, p$'dir. Böylece @eq:dfm-area-form gereğince $\omega(\partial_\varphi, \partial_\theta) = \sin\varphi$ ve @eq:dfm-components gereğince şu bulunur:
$$ \omega = \sin\varphi \, d\varphi \wedge d\theta . $$ {#eq:dfm-area-spherical}
Bileşen pozitiftir, bu yüzden $(\varphi, \theta)$ haritası @fig:dfm-opening içindeki karelerle aynı yönde döner. @fig:dfm-area-form içindeki $\pi/3 \le \varphi \le \pi/2$, $\pi/6 \le \theta \le \pi/3$ hücresi haritada bir dikdörtgendir. Küre üzerindeki alanı, N2'deki yüzey alanı formülüyle $\int_{\pi/6}^{\pi/3} \int_{\pi/3}^{\pi/2} \sin\varphi \, d\varphi \, d\theta = \frac{\pi}{6} \cdot \frac12 = \frac{\pi}{12}$'dir. Arşimet aynı sayıyı verir: $0$ ile $\frac12$ yükseklikleri arasındaki bandın alanı $2\pi \cdot \frac12$'dir ve hücre bunun $\frac{1}{12}$'si kadardır.
:::

::: figure fig:dfm-area-form {fig=g4-dfm-area-form width=1.0}
$S^2$'nin alan formu iki haritada. (a) Küre üzerinde $\pi/3 \le \varphi \le \pi/2$, $\pi/6 \le \theta \le \pi/3$ hücresi, ekvatordan $30^\circ$ enlemine kadar, bir köşede $\partial_\varphi$ ve $\partial_\theta$ koordinat vektörleriyle. (b) Hücre $(\varphi, \theta)$ haritasında, $\theta$ yatay ve $\varphi$ dikey çizilmiş bir dikdörtgendir. Alanı, $\sin\varphi$ fonksiyonunun hücre üzerindeki integralidir: $\pi/12 \approx 0.2618$. (c) Hücre, kuzey kutbundan stereografik haritada; $1 \le r \le \sqrt3$ dairesel halkasının $\pi/6$ ile $\pi/3$ açıları arasında kalan parçasıdır. $4/(1 + u^2 + v^2)^2$ fonksiyonunun bunun üzerindeki integrali yine $\pi/12$'dir.
:::

@eq:smf-stereographic içindeki $(u, v) = \varphi_N(x, y, z)$ stereografik haritasında aynı form şudur:
$$ \omega = -\frac{4}{(1 + u^2 + v^2)^2} \, du \wedge dv , $$ {#eq:dfm-area-stereo}
bunu @ex:dfm-stereo-pullback ispatlar. $4/(1 + u^2 + v^2)^2$ yoğunluğu, güney kutbunun görüntüsü olan orijin yakınında büyüktür ve harita kuzey kutbu yakınındaki bölgeyi sıkıştırdığı için uzakta küçüktür. İşaret $-$'dir: kürenin dışından bakıldığında harita saat yönünde döner.

## Simit üzerinde formlar

$T^2 = S^1 \times S^1$ simidinde, @ex:smf-torus içindeki iki açı haritası $2\pi$'nin katları kadar bir öteleme ile farklıdır. Bu yüzden iki açının $d\theta$ ve $d\varphi$ diferansiyelleri haritaya bağlı değildir. $\theta$ ve $\varphi$, $T^2$ üzerinde fonksiyon olmasalar da bunlar $T^2$'nin tamamında tanımlı iki $1$-formdur. Kama çarpımları
$$ d\theta \wedge d\varphi $$
hiçbir noktada $0$ olmayan bir $2$-formdur. $2$ boyutlu bir uzayın $\Lambda^2$ uzayı $1$ boyutlu olduğundan, $T^2$ üzerindeki her $2$-form, $T^2$ üzerinde pürüzsüz bir $f$ fonksiyonu için $f \, d\theta \wedge d\varphi$ biçimindedir. Her $1$-form, pürüzsüz $a$ ve $b$ fonksiyonlarıyla $a \, d\theta + b \, d\varphi$ biçimindedir. @fig:dfm-opening içindeki (c) paneli, karşılıklı kenarları yapıştırılmış kare üzerinde $d\theta \wedge d\varphi$ formunu çiziyor: her küçük hücrenin alanı ve dönüş yönü aynıdır.

## Çevre uzaysız formlar

Bir form teğet uzaylarda yaşar, bu yüzden manifoldun çevresinde bir uzaya ihtiyaç duymaz. Bölüm 1'den iki örnek bunu gösterir.

::: example ex:dfm-projective (Projektif düzlem üzerinde formlar)
$\pi \colon S^2 \to \mathbb{R}P^2$, $p$ noktasını $[p]$ doğrusuna göndersin (@def:smf-real-projective-space) ve $a(p) = -p$ antipodal dönüşüm olsun. Her noktanın yakınında $\pi$ bir difeomorfizmadır ve $\pi \circ a = \pi$ olur. Bu yüzden $\mathbb{R}P^2$ üzerinde bir $k$-form, $S^2$ üzerinde $p$ ve $-p$ noktalarında aynı olan bir $k$-form $\eta$ ile aynı şeydir. Burada $p$ noktasındaki $v$ vektörü, $-p$ noktasındaki $da_p(v) = -v$ ile eşleşir, dolayısıyla koşul $\eta_{-p}(-v_1, \dots, -v_k) = \eta_p(v_1, \dots, v_k)$ olur.

Alan formu bu testi geçemez: $\omega_{-p}(-v, -w) = \det(-p, -v, -w) = -\omega_p(v, w)$. Yani $\omega$, $\mathbb{R}P^2$ üzerindeki bir formdan gelmez. $z \, \omega$ formu geçer, çünkü $z$ çarpanı da işaret değiştirir. $x \, dy - y \, dx$ $1$-formu da geçer: $-p$ noktasında $-v$ üzerinde $(-x)(-v^2) - (-y)(-v^1) = x v^2 - y v^1$ verir. Böylece $\mathbb{R}P^2$, ekvatorun görüntüsünde $0$ olan $z \, \omega$ $2$-formunu taşır. Bölüm 9, $\mathbb{R}P^2$ yönlendirilebilir olmadığından, $\mathbb{R}P^2$ üzerindeki her $2$-formun bir sıfırı olduğunu gösterir.
:::

::: example ex:dfm-so3 (Dönme grubu üzerinde formlar)
Bir dönme matrisinin $R_{ij}$ elemanları $SO(3)$ üzerinde pürüzsüz fonksiyonlardır (@thm:smf-so3), dolayısıyla $dR_{ij}$ diferansiyelleri $SO(3)$ üzerinde $1$-formlardır. Birim elemanda teğet uzay
$$ \hat{a} = \begin{pmatrix} 0 & -a_3 & a_2 \\ a_3 & 0 & -a_1 \\ -a_2 & a_1 & 0 \end{pmatrix} , \qquad a \in \mathbb{R}^3 , $$
biçimindeki antisimetrik matrislerin uzayıdır ve $dR_{ij}|_I(\hat{a}) = \hat{a}_{ij}$ olur. Böylece $dR_{32}$, $dR_{13}$ ve $dR_{21}$, $I$ noktasında $a_1$, $a_2$ ve $a_3$ değerlerini alır. Bunlar $\hat{e}_1, \hat{e}_2, \hat{e}_3$ tabanının dual tabanını oluşturur ve $dR_{32} \wedge dR_{13} \wedge dR_{21}$ $3$-formu, $I$ noktasında $(\hat{a}, \hat{b}, \hat{c})$ üzerinde $\det(a, b, c)$ değerini alır. Bu form $I$'da $0$ değildir, dolayısıyla süreklilik gereğince $I$ yakınında da $0$ değildir. Bölüm 12, bu formu sol ötelemelerle $I$'dan her noktaya taşır ve $SO(3)$ üzerinde hiçbir yerde $0$ olmayan bir $3$-form elde eder.
:::

## N2'nin formları {#sec:dfm-forms-link-n2 link=N2}

N2, $U \subseteq \mathbb{R}^n$ açık kümesi üzerinde $k$ dereceli bir [[differential-form|diferansiyel form]] tanımını $\sum_I a_I \, dx_I$ ifadesi olarak verdi (@def:k-form) ve @def:wedge-product ile kama çarpımını tanımladı. Bir açık küme, tek haritası birim dönüşüm olan bir manifolddur. Bu haritada @eq:dfm-form-coordinates, $dx_i$ yerine $dx^i$ yazılmış hâliyle N2'nin ifadesidir. Yani N2'nin formları, $\mathbb{R}^n$'in açık kümeleri üzerinde @def:dfm-k-form içindeki formlardır ve N2'nin [[wedge-product|kama çarpımı]] bu kısımdaki kama çarpımıdır. N2, $dx_I$ simgelerini biçimsel olarak okudu. Burada $dx^I|_p$, $T_pU = \mathbb{R}^n$ üzerinde alterne bir tensördür ve vektörler üzerindeki değeri, onların matrisinin bir minörüdür. Bir manifoldda yeni olan şey, N2'nin değişken değiştirmesiyle geri çekme olarak karşılaştığı @eq:dfm-basis-change harita değişimidir.

::: check chk:dfm-forms
1. $\mathbb{R}^2$ üzerindeki $dx \wedge dy$ $2$-formunu, $x = r \cos t$, $y = r \sin t$ kutupsal koordinatlarında @eq:dfm-basis-change ile yazın.
2. $S^2$'nin $p = (0, 0, 1)$ noktasında $\omega_p(e_1, e_2)$ ve $\omega_p(e_2, e_1)$ değerlerini hesaplayın.
3. $S^2$ üzerindeki $z \, dz$ $1$-formu, $\mathbb{R}P^2$ üzerindeki bir formdan gelir mi?
:::
