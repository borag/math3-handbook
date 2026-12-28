---
title: Periyodik yörüngeler
source: content/N10-dynamical-systems/03-stable-manifolds/05-stm-periodic-orbits.md
source_hash: "02c10ace"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir akışın hiperbolik periyodik yörüngesinin de kararlı ve kararsız manifoldları vardır ve Poincaré dönüşümü bunları bir sabit noktanın manifoldlarına indirger. Kararlı manifold üzerindeki her çözüm yörüngeye gitgide yaklaşarak dolanır ve bundan fazlasını yapar: yörünge üzerindeki belirli bir çözümle adım uydurur. $\mathbb{R}^3$ içinde manifoldlar yüzeylerdir ve bir çarpanın işareti, bu yüzeylerin silindir mi yoksa Möbius şeridi mi olacağını belirler.

## Bir periyodik yörüngenin manifoldları

$\Gamma$, $x' = f(x)$ denkleminin $T$ periyotlu bir periyodik yörüngesi olsun. Burada $f$, $\mathbb{R}^n$ içindeki bir açık kümede $C^k$ sınıfındadır. $p \in \Gamma$ olsun, $\Sigma$, $p$ noktasından geçen ve $f(p)$'ye transversal olan bir hiperdüzlem olsun ve $P$, @thm:orb-poincare-map ile verilen Poincaré dönüşümü olsun. $\Gamma$'nın hiperbolik olduğunu varsayalım (@def:hgr-hyperbolic-cycle). Aşikâr olmayan çarpanlarından $n_s$ tanesi birim çemberin içinde, $n_u$ tanesi dışında olsun, yani $n_s + n_u = n - 1$. $\Gamma$'nın *kararlı kümesi*, $\operatorname{dist}(\varphi_t(x), \Gamma)$ uzaklığı $t \to \infty$ iken $0$'a yakınsayan $x$ noktalarının oluşturduğu $W^s(\Gamma)$ kümesidir. *Kararsız küme* $W^u(\Gamma)$ ise $t \to -\infty$ ile tanımlanır.

::: theorem thm:stm-periodic-orbit (Bir periyodik yörüngenin manifoldları)
Bu durumda $W^s_{\mathrm{loc}}(p)$, $p$ noktasının $P$ için yerel kararlı manifoldu olsun. Bu küme, $\Sigma$ içinde $n_s$ boyutlu bir $C^k$ disktir.

1. $\mathbb{R} \times W^s_{\mathrm{loc}}(p)$ kümesinden $\mathbb{R}^n$'ye giden $(t, x) \mapsto \varphi_t(x)$ dönüşümü $C^k$ sınıfındadır ve türevi birebirdir. Bu yüzden görüntüsü, her noktasının yakınında $n_s + 1$ boyutlu bir $C^k$ yüzeyidir. Bu yüzey $\Gamma$'yı içerir.
2. $\Gamma$'ya yakın bir nokta, ancak ve ancak çözümü $W^s_{\mathrm{loc}}(p)$ ile kesişiyorsa $W^s(\Gamma)$ içindedir.
3. Her $x \in W^s(\Gamma)$ noktasının bir *asimptotik fazı* vardır: $t \to \infty$ iken $\lVert \varphi_t(x) - \varphi_t(y) \rVert$ değeri üstel hızla $0$'a yakınsayacak biçimde bir $y \in \Gamma$ vardır.

Aynısı $W^u(\Gamma)$ için $t \to -\infty$ ve $n_u + 1$ boyutuyla geçerlidir.
:::

::: proof
@prop:hgr-cycle-multipliers gereğince $DP(p)$ matrisinin özdeğerleri aşikâr olmayan çarpanlardır. Bu yüzden $p$, $P$ için hiperbolik bir sabit noktadır ve @thm:stm-smooth, $W^s_{\mathrm{loc}}(p) = W^s_{B_r}(p)$ diskini verir.

1. Dönüşüm @thm:dep-differentiable gereğince $C^k$ sınıfındadır. $(t, x)$ noktasındaki türevi, $v$ diske teğet olmak üzere $(s, v)$ çiftini $s f(\varphi_t(x)) + D\varphi_t(x) v = D\varphi_t(x) \big( s f(x) + v \big)$ vektörüne gönderir, çünkü $D\varphi_t(x) f(x) = f(\varphi_t(x))$ olur. $D\varphi_t(x)$ matrisi tersinirdir ve $p$'ye yakın $x$ için $f(x)$ vektörü $\Sigma$'ya teğet değildir. Bu yüzden türev birebirdir. Görüntü $p$'nin yörüngesini, yani $\Gamma$'yı içerir.

2. $x_0 \in W^s_{\mathrm{loc}}(p)$ olsun. O zaman $P^m(x_0) \to p$ olur ve $\Sigma$'dan iki geçişi arasında çözüm, başlangıç değerine sürekli bağımlılık sayesinde (@thm:dep-continuous) $\Gamma$'nın $p$'den yine $p$'ye giden yayına yakın kalır. Dolayısıyla $\operatorname{dist}(\varphi_t(x_0), \Gamma) \to 0$ olur. Tersine, uzaklık $0$'a yakınsıyorsa çözüm bir zamandan sonra $\Gamma$ çevresindeki ince bir tüpte kalır. Orada her turda $\Sigma$'yı $p$ yakınında bir kez, $x_m = P^m(x_0)$ noktalarında keser. $\Gamma$'nın $p$ yakınında $\Sigma$ üzerindeki tek noktası $p$ olduğundan $x_m \to p$ olur. Büyük $m$ için bütün $x_m$ noktaları $B_r$ içindedir, yani $x_m \in W^s_{\mathrm{loc}}(p)$.

3. $x_0 \in W^s_{\mathrm{loc}}(p)$, $x$ noktasının çözümü üzerinde olsun. O zaman bir $\mu > 1$ ile $\lVert P^m(x_0) - p \rVert \le \mu^{-m} r$ olur. Dönüş zamanı $\tau$, $C^1$ sınıfındadır ve $\tau(p) = T$ olur. Bu yüzden $|\tau(P^m(x_0)) - T| \le C \mu^{-m}$ olur ve $s_m = \sum_{i < m} \big( \tau(P^i(x_0)) - T \big)$ toplamları geometrik hızla bir $s$ değerine yakınsar. $t_m = mT + s_m$ zamanlarında $\varphi_{t_m}(x_0) = P^m(x_0)$ olur. $y = \varphi_{-s}(p) \in \Gamma$ olsun. O zaman $\varphi_{t_m}(y) = \varphi_{s_m - s}(p)$ olur. Her iki nokta da geometrik hızla $p$'ye yakınsar ve $t_m$ ile $t_{m+1}$ arasında Grönwall eşitsizliği uzaklığı sabit bir katın içinde tutar. Bu, madde 3'ü $x_0$ için, dolayısıyla $x$ için ispatlar.
:::

## Uzayda eyer çevrimleri

$\mathbb{R}^3$ içinde $n_s = n_u = 1$ olan hiperbolik bir çevrim bir *eyer çevrimidir*. Aşikâr olmayan çarpanları $\mu_s$ ve $\mu_u$ gerçektir, çünkü karmaşık bir çiftin modülleri eşit olurdu. Çarpanlar aynı işaretlidir: Liouville formülüne (@thm:dep-liouville) göre monodromi matrisinin determinantı $\mu_s \mu_u = \exp \int_0^T \operatorname{tr} Df(\varphi_t(p)) \, dt > 0$ olur.

$P$'nin yerel kararlı manifoldu $p$ noktasından geçen bir yaydır ve $P$ onu kendi içine gönderir. $\mu_s > 0$ ise $P$ yayın her yarısını $p$'nin kendi tarafında tutar. $\mu_s < 0$ ise yarıların yerini değiştirir. $\Gamma$'nın $\Gamma$ yakınındaki kararlı manifoldu, yayın akışla birlikte $\Gamma$ çevresinde bir tur atmasıyla taranır. Yay geri geldiğinde $P$ ile kendisine yapıştırılır. Bu yüzden $\mu_s > 0$ ise bükülmesiz yapıştırılmış bir şerit, yani dairesel halka olur. $\mu_s < 0$ ise yarım bükümle yapıştırılmış bir şerit, yani Möbius şeridi olur. Kararsız manifold da aynı biçimde bir dairesel halka ya da Möbius şerididir ve türü aynıdır, çünkü $\mu_u$ ile $\mu_s$ aynı işaretlidir.

@ex:hgr-saddle-cycle içindeki eyer çevriminde iki çarpan da pozitiftir. Kararlı manifoldu çemberin yakınında $z = 0$ düzlemidir, yani bir dairesel halkadır. Kararsız manifoldu ise $r = 1$ silindiridir. Sıradaki örnek bunları büker.

::: example ex:stm-twisted-cycle (Bükülmüş bir eyer çevrimi)
$(r, \theta, z)$ silindirik koordinatlarında $u = r - 1$ olmak üzere şu sistemi alalım:
$$ \theta' = 1 , \qquad \begin{pmatrix} u \\ z \end{pmatrix}' = \left( \frac12 \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix} - 0.05 \, I - 0.15 \begin{pmatrix} \cos\theta & \sin\theta \\ \sin\theta & -\cos\theta \end{pmatrix} \right) \begin{pmatrix} u \\ z \end{pmatrix} . $$ {#eq:stm-twisted}
Sağ taraf $\theta$'ya yalnızca $\cos\theta$ ve $\sin\theta$ üzerinden bağlıdır. Bu yüzden bu, $\mathbb{R}^3$ içinden $z$ ekseni çıkarılarak elde edilen kümede pürüzsüz bir sistemdir ve $u = z = 0$ çemberi $2\pi$ periyotlu bir periyodik yörüngedir. $R(\phi)$, $(u, z)$ düzleminde $\phi$ kadar dönme olsun. Çözümün açısının yarısı kadar dönen $(\tilde u, \tilde z) = R(-\theta/2)(u, z)$ koordinatlarında sistem $\tilde u' = -0.2 \tilde u$, $\tilde z' = 0.1 \tilde z$ olur (@exr:stm-twisted). Bir turdan sonra $R(\pi) = -I$ olduğundan $\theta = 0$ üzerindeki Poincaré dönüşümü $(u, z) \mapsto (-e^{-0.4\pi} u, \, -e^{0.2\pi} z)$ olur ve çarpanlar $-0.2846$ ile $-1.8745$ olur. Kararlı manifold $\tilde z = 0$ kümesidir: $\theta$ açısındaki yarı düzlemde, çemberden geçen ve $(\cos\frac\theta2, \sin\frac\theta2)$ yönündeki doğrudur. $\theta$ bir tur atarken bu doğru $\pi$ kadar döner. Bu yüzden kararlı manifold bir Möbius şeridi olur. Kararsız manifold $\tilde u = 0$ da öyledir (@fig:stm-saddle-cycle).
:::

::: figure fig:stm-saddle-cycle {fig=n10-stm-saddle-cycle panels=2 width=1.0}
Uzayda iki eyer çevriminin, çevrimin (siyah) yakınındaki kararlı (gri) ve kararsız (vurgulu) manifoldları. (a) @ex:hgr-saddle-cycle içindeki çevrim, çarpanları pozitif: kararlı manifold $z = 0$ düzleminde bir dairesel halka, kararsız manifold $r = 1$ silindirinin bir parçasıdır. (b) @ex:stm-twisted-cycle içindeki çevrim, çarpanları negatif: iki manifold da Möbius şeridi olup her biri çevrimin çevresinde yarım tur yapar.
:::

::: check chk:stm-periodic-orbits
1. @ex:hgr-saddle-cycle içindeki çevrim için $W^s(\Gamma)$ ve $W^u(\Gamma)$ kümelerini tam olarak tarif edin ve $r > 0$ olan bir $(r, \theta, 0)$ noktasının asimptotik fazını verin.
2. $\mathbb{R}^3$ içinde bir eyer çevriminin kararlı manifoldu dairesel halka, kararsız manifoldu Möbius şeridi olabilir mi?
3. @ex:stm-twisted-cycle içinde $(u, \theta, z) = (0.1, 0, 0.1)$ noktasından geçen çözüm, bir turdan sonra $\theta = 0$ kesitini nerede keser?
:::
