---
title: Hilbert problemi
source: content/N24-integral-equations/08-riemann-hilbert/07-rhpr-hilbert.md
source_hash: "0f14cdd5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdiye kadar eğri üzerindeki koşul, her taraftan bir tane olmak üzere iki fonksiyonu birbirine bağladı. Şimdi diskte yalnızca bir $F$ holomorf fonksiyonu vardır ve koşul, onun gerçek kısmı ile sanal kısmını birbirine bağlar. Dirichlet problemi bu türdendir: çember üzerinde $F$'nin gerçek kısmını verir. Bu kısımda $\Gamma$ birim çemberdir.

::: definition def:rhpr-hilbert (Hilbert problemi) {lean="none: Mathlib has no boundary value problem for a holomorphic function"}
$\lambda \colon \Gamma \to \mathbb{C} \setminus \{0\}$ ve $c \colon \Gamma \to \mathbb{R}$ sürekli olsun. Bu verilerle **Hilbert sınır değer problemi** (Hilbert's boundary value problem), $|z| \le 1$ için sürekli, $|z| < 1$ için holomorf olan ve aşağıdaki eşitliği sağlayan bir $F$ fonksiyonunu sorar:
$$ \operatorname{Re} \big( \overline{\lambda(t)} \, F(t) \big) = c(t) \qquad (|t| = 1) . $$ {#eq:rhpr-hilbert}
:::

$\lambda$ ve $F$ karmaşık sayıları için $\operatorname{Re}(\bar\lambda F)$ sayısı, düzlemdeki iki vektörün iç çarpımıdır. Demek ki koşul, $F(t)$'nin $\lambda(t)$ yönündeki bileşenini belirler. $c = 0$ için $F(t)$ vektörü $\lambda(t)$'ye diktir. $\lambda = \lambda_1 + i\lambda_2$ ve $F = u + iv$ ile denklem $\lambda_1 u + \lambda_2 v = c$'dir. Homojen problemin çözümlerinin gerçek katları çözümdür, ama $i$ katları genel olarak çözüm değildir. Bu yüzden gerçek sayılar üzerinde sayıyoruz.

## Yansımayla bir tahmin

Problemi önceki kısımların problemlerinden birine çevirebiliriz. Bir $F$ çözümü için içeride $\Phi(z) = F(z)$ ve dışarıda $\Phi(z) = \overline{F(1/\bar z)}$ koyun. İkinci fonksiyon $|z| > 1$ için holomorftur ve $\infty$'da sınırlıdır; çember üzerinde $\Phi^- = \overline F$'dir. $\bar\lambda F + \lambda \overline F = 2c$ denklemi şu hâle gelir:
$$ \Phi^+ = -\frac{\lambda}{\bar\lambda} \, \Phi^- + \frac{2c}{\bar\lambda} . $$ {#eq:rhpr-reflected}
Bu katsayının indeksi, $\kappa = \operatorname{wind} \lambda$ ile, $2\kappa$'dır. @thm:rhpr-homogeneous gereğince $\kappa \ge 0$ için homojen problemin $2\kappa + 1$ karmaşık sabiti vardır. Ama yalnızca $\Phi = \Phi_*$ olan çözümler bir $F$ fonksiyonundan gelir; burada $\Phi_*(z) = \overline{\Phi(1/\bar z)}$'dir. $\Phi$ bir çözümse $\Phi_*$ da bir çözümdür. $(\Phi_*)_* = \Phi$ ve $(i\Phi)_* = -i\Phi_*$'dır. Bu yüzden $c = 0$ için her çözüm, tam olarak bir yolla, simetrik $\Phi_1$ ve $\Phi_2$ ile $\Phi_1 + i\Phi_2$'dir. Demek ki simetrik çözümlerin gerçek boyutu, bütün çözümlerin gerçek boyutunun yarısıdır. $2\kappa + 1$ gerçek sabit bekliyoruz. $\kappa < 0$ için, bir o kadar karmaşık koşul yerine $-2\kappa - 1$ gerçek koşul bekliyoruz.

Teorem iki sayıyı da doğrular. Onu doğrudan ispatlıyoruz, çünkü doğrudan ispat çözümleri açık olarak verir.

## Teorem

$0 < \alpha < 1$, $\lambda \in C^\alpha(\Gamma)$ ve $\kappa = \operatorname{wind} \lambda$ olsun. @prop:rhpr-index gereğince şu eşitliği sağlayan gerçek bir $\omega \in C^\alpha(\Gamma)$ fonksiyonu vardır:
$$ \lambda(t) = t^\kappa \, |\lambda(t)| \, e^{i\omega(t)} . $$ {#eq:rhpr-omega}
Fourier katsayıları $\hat w_k$ olan gerçek bir $w \in C^\alpha(\Gamma)$ fonksiyonu için
$$ (Hw)(z) = \hat w_0 + 2 \sum_{k=1}^\infty \hat w_k z^k \qquad (|z| < 1) . $$ {#eq:rhpr-schwarz}
@eq:plem-circle gereğince bu, $2(Cw)(z) - \hat w_0$'dır. @thm:plem-privalov gereğince $|z| \le 1$'e Hölder sürekli bir fonksiyon olarak genişler. Çember üzerinde $\operatorname{Re} Hw = w$'dir, çünkü $\hat w_{-k} = \overline{\hat w_k}$'dir. Son olarak şunları koyarız:
$$ q = iH\omega , \qquad c_1(t) = \frac{c(t)}{|\lambda(t)|} \, e^{-\operatorname{Re} q(t)} , \qquad K = Hc_1 . $$ {#eq:rhpr-hilbert-data}
Demek ki çember üzerinde $\operatorname{Im} q = \omega$'dır.

::: theorem thm:rhpr-hilbert (Hilbert problemi) {lean="none: rests on thm:plem-privalov, which is not in Mathlib"}
$0 < \alpha < 1$, $\lambda, c \in C^\alpha(\Gamma)$, her $t$ için $\lambda(t) \ne 0$, $c$ gerçek ve $\kappa = \operatorname{wind} \lambda$ olsun.

1. $\kappa \ge 0$ ise her $c$ için bir çözüm vardır. Çözümler şunlardır:
$$ F(z) = e^{q(z)} \Big( z^\kappa K(z) + \sum_{k=0}^{2\kappa} h_k z^k \Big) \qquad \text{şu koşulla:} \quad h_{2\kappa - k} = -\overline{h_k} \quad (0 \le k \le 2\kappa) . $$ {#eq:rhpr-hilbert-solution}
$2\kappa + 1$ serbest gerçek parametreleri vardır.
2. $\kappa < 0$ ise ancak ve ancak aşağıdaki koşullar sağlanıyorsa bir çözüm vardır:
$$ \int_0^{2\pi} c_1(e^{i\theta}) \, e^{-ik\theta} \, d\theta = 0 \qquad (k = 0, 1, \ldots, -\kappa - 1) . $$ {#eq:rhpr-hilbert-conditions}
Bunlar $-2\kappa - 1$ bağımsız gerçek koşuldur. O zaman $F(z) = z^\kappa e^{q(z)} K(z)$ tek çözümdür.
:::

İspatın planı: $e^q$ çarpanı $\omega$'yı ve $|\lambda|$'yı ortadan kaldırır, böylece $\lambda$'dan geriye yalnızca $t^\kappa$ kalır. Sonra Fourier katsayılarını karşılaştırırız.

::: proof
*İndirgeme.* $F = e^q V$ yazın. Bu, $|z| \le 1$ için sürekli ve içeride holomorf olan $F$ ve $V$ fonksiyonları arasında birebir bir eşlemedir. Çember üzerinde $\overline{\lambda} = t^{-\kappa} |\lambda| e^{-i\omega}$ ve $e^q = e^{\operatorname{Re} q} e^{i\omega}$'dır. Demek ki $\bar\lambda F = |\lambda| e^{\operatorname{Re} q} \, t^{-\kappa} V$'dir ve @eq:rhpr-hilbert şuna denktir:
$$ \operatorname{Re} \big( t^{-\kappa} V(t) \big) = c_1(t) \qquad (|t| = 1) . $$ {#eq:rhpr-hilbert-reduced}

*Homojen problem.* $c_1 = 0$ ve $V(z) = \sum_{k \ge 0} h_k z^k$ olsun ve $k < 0$ için $h_k = 0$ koyun. $V$, $|z| \le 1$ için sürekli olduğundan $h_k$'ler, $V$'nin çember üzerindeki Fourier katsayılarıdır: $|z| = r$ üzerinde integral alın ve $r \to 1$ yapın. $t^{-\kappa} V$ fonksiyonunda $t^n$'nin katsayısı $h_{\kappa + n}$, eşleniğinde ise $\overline{h_{\kappa - n}}$'dir. Demek ki @eq:rhpr-hilbert-reduced, bütün $n \in \mathbb{Z}$'ler için $h_{\kappa + n} + \overline{h_{\kappa - n}} = 0$ der, yani
$$ h_{2\kappa - k} = -\overline{h_k} \qquad (k \in \mathbb{Z}) . $$ {#eq:rhpr-symmetry}
$k > 2\kappa$ için sol taraf 0'dır, dolayısıyla $h_k = 0$'dır. $\kappa < 0$ ise bunlar bütün $k \ge 0$'lardır ve $V = 0$'dır. $\kappa \ge 0$ ise $V$, derecesi en çok $2\kappa$ olan bir polinomdur. $h_0, \ldots, h_{\kappa - 1}$'i $\mathbb{C}$'de ve $h_\kappa$'yı $i\mathbb{R}$'de seçebiliriz; ötekiler bunlardan çıkar. Bunlar $2\kappa + 1$ gerçek parametredir. Tersine, böyle her polinom homojen problemi çözer.

*$\kappa \ge 0$ durumu.* $V = z^\kappa K$ fonksiyonu @eq:rhpr-hilbert-reduced denklemini çözer, çünkü çember üzerinde $\operatorname{Re} K = c_1$'dir. Bu, madde 1'i verir.

*$\kappa < 0$ durumu.* $V$ bir çözüm ve $W(z) = z^{-\kappa} V(z)$ olsun. O zaman $W$ içeride holomorftur, 0'da mertebesi en az $-\kappa$ olan bir sıfırı vardır ve çember üzerinde $\operatorname{Re} W = c_1$'dir. İndeksi 0 olan homojen durum gereğince, bir $\beta$ gerçek sayısıyla $W = K + i\beta$'dır. $\hat c_0 = \frac{1}{2\pi} \int_0^{2\pi} c_1 \, d\theta$ gerçek sayısıyla $z^0$'ın katsayısı $\hat c_0 + i\beta$'dır. Yalnızca $\hat c_0 = 0$ ve $\beta = 0$ ise 0'dır. $1 \le k \le -\kappa - 1$ için $z^k$'nin katsayıları $2\hat c_k$'dir ve 0 olmalıdırlar. Demek ki @eq:rhpr-hilbert-conditions koşulları gereklidir. Sağlanıyorlarsa $V = z^\kappa K$ içeride holomorftur ve problemi çözer.

$k = 0$ için koşul bir gerçek koşuldur, ötekilerin her biri iki gerçek koşuldur. Toplam $1 + 2(-\kappa - 1) = -2\kappa - 1$'dir. Bağımsızdırlar, çünkü $c_1$ herhangi bir gerçek trigonometrik polinom olabilir.
:::

$\kappa = 0$ ve $\lambda = 1$ için $q = 0$ ve $a \in \mathbb{R}$ ile $F = Hc + ia$'dır. Bu, $F$'nin gerçek kısmı için Dirichlet problemidir ve serbest parametre, eşlenik fonksiyondaki sabittir.

::: example ex:rhpr-hilbert (Çember boyunca vektör alanları)
$\lambda(t) = t$ ve $c = 0$ olsun. O zaman $\kappa = 1$ ve $q = 0$'dır ve çözümler $h_2 = -\overline{h_0}$ ve $h_1 \in i\mathbb{R}$ olan polinomlardır:
$$ F(z) = b + iaz - \bar b z^2 \qquad (a \in \mathbb{R}, \; b \in \mathbb{C}) . $$ {#eq:rhpr-tangent}
Üç gerçek parametre vardır. Gerçekten de $\operatorname{Re}(\bar t F(t)) = \operatorname{Re}(b \bar t + ia - \bar b t) = 0$'dır. $\lambda(t) = t$ yönü yarıçapın yönüdür, dolayısıyla $F(t)$ vektörü çembere teğettir (@fig:rhpr-hilbert). Bir nokta $F(z)$ hızıyla hareket ederse diskte kalır. 3 sayısı aynı zamanda @thm:conf-disc-automorphisms içindeki gerçek parametrelerin sayısıdır.
:::

::: figure fig:rhpr-hilbert {fig=n24-rhpr-hilbert width=0.95}
Solda: çemberin 16 noktasında $\lambda(t) = t$ yönü ve aynı noktalarda, homojen problemin $F(z) = 1 - z^2$ çözümünün $F(t)$ vektörleri. Bunlar $\lambda(t)$'ye diktir ve $\pm 1$'de 0'dır. Sağda: diskte $F$ alanı. Bütün vektörler, solda uzunluklarının üçte biriyle, sağda altıda biriyle çizilmiştir.
:::

## Eğik bir yönde türev

$u$ diskte bir harmonik fonksiyon ve $\ell(t)$, çemberin her noktasında, $|\ell(t)| = 1$ olan bir yön olsun. *Eğik türev problemi* çember üzerinde $u$'nun $\ell$ yönündeki türevini belirler. $F = u_x - iu_y$ fonksiyonu holomorftur ve
$$ \frac{\partial u}{\partial \ell} = \ell_1 u_x + \ell_2 u_y = \operatorname{Re}(\ell F) . $$ {#eq:rhpr-oblique}
Bu, $\lambda = \bar\ell$ ile Hilbert problemidir. Demek ki $\kappa = -\operatorname{wind} \ell$'dir. $F$'yi biliyorsak $u$, $F$'nin bir integralinin gerçek kısmıdır ve bir gerçek sabit daha serbesttir. Birinci türevleri çembere kadar sürekli olan $u$'ları ve Hölder sürekli verileri alıyoruz.

- Sabit bir $\ell$ yönü için indeks 0'dır ve her $c$ için bir çözüm vardır. 2 serbest gerçek sabiti vardır.
- $\ell(t) = t$ normal yönü için indeks $-1$'dir. Bir gerçek koşul vardır, $\int_0^{2\pi} c \, d\theta = 0$, ve $u$, bir sabit farkıyla tektir. Bu, @thm:layr-neumann içindeki gibi, Neumann problemidir.
- $\ell(t) = \bar t$ için indeks 1'dir. Her $c$ için bir çözüm vardır ve 4 serbest gerçek sabiti vardır.

$\Delta u = 0$ denklemi üç durumda da aynıdır. Problemin çözümlerinin fazla mı az mı olduğuna sınırdaki koşul karar verir. Bu türden bir operatörün indeksi, sınırdaki bir vektör alanının dönüşlerine bağlıdır.

::: check chk:rhpr-hilbert
1. Çember üzerinde $\operatorname{Re} F(t) = \operatorname{Re} t^2$ olan bütün $F$ fonksiyonlarını bulun.
2. $\lambda(t) = t^2$ için homojen problemin kaç gerçek parametresi vardır? Onları yazın.
3. $\ell(t) = t^2$ yönü iki kez döner. Eğik türev probleminde $c$ kaç koşul sağlamalıdır?
:::
