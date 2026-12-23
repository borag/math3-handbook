---
title: "Bölgenin biçimi"
source: content/N11-elliptic-equations/08-eigenvalue-problems/06-eei-shape.md
source_hash: "69d6f00e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Hareket eden bir sınır

Bir davul yapımcısı kasnağı bir yanından biraz zımparalar. Ton ne ölçüde değişir? Min-max formülü bize yönü söyler. Şimdi hızı hesaplıyoruz.

$U$ sınırlı, sınırı $C^\infty$ sınıfından olsun ve $V \colon \mathbb{R}^n \to \mathbb{R}^n$, $C^\infty$ sınıfından olsun. Her $x$ noktası $\Phi_t(x) = x + t V(x)$'e gider ve $U_t = \Phi_t(U)$'dur. Küçük $|t|$ için $\Phi_t$ dönüşümü, $\bar U$'nun bir komşuluğundan görüntüsünün üzerine bir difeomorfizmadır.

::: proposition prop:eei-hadamard (Hadamard varyasyon formülü)
$\lambda = \lambda_k(U)$, $-\Delta$'nın sıfır sınır değerleriyle basit bir özdeğeri olsun ve $\varphi$, onun $\lVert \varphi \rVert = 1$ olan özfonksiyonu olsun. O zaman $t \mapsto \lambda_k(U_t)$'nin $t = 0$'da bir türevi vardır ve
$$ \frac{d}{dt} \lambda_k(U_t) \Big|_{t=0} = - \int_{\partial U} (\partial_\nu \varphi)^2 \; V \cdot \nu \, dS . $$ {#eq:eei-hadamard}
:::

::: proof
*Sabit bir bölgeye dönüş.* $J_t = \det D\Phi_t > 0$ ve $A_t = J_t \, (D\Phi_t)^{-1} (D\Phi_t)^{-\mathsf T}$ koyun. @prop:esb-change gereğince $u \mapsto v = u \circ \Phi_t$ dönüşümü $H_0^1(U_t)$'yi $H_0^1(U)$'nun üzerine götürür ve
$$ \int_{U_t} \nabla u \cdot \nabla \tilde u \, dy = \int_U A_t \nabla v \cdot \nabla \tilde v \, dx , \qquad \int_{U_t} u \tilde u \, dy = \int_U J_t \, v \tilde v \, dx . $$
Demek ki $\lambda(t) = \lambda_k(U_t)$, $U$'da $A_t$ matrisi ve $\rho = J_t$ yoğunluğu için $k$. özdeğerdir. $D\Phi_t = I + t \, DV$ olduğundan, $\bar U$ üzerinde düzgün olarak,
$$ A_t = I + t A' + O(t^2) , \quad A' = (\operatorname{div} V) I - DV - (DV)^{\mathsf T} , \qquad J_t = 1 + t \operatorname{div} V + O(t^2) . $$
@cor:eei-monotone gereğince $t \to 0$ için $\lambda(t) \to \lambda$'dır.

*Özfonksiyonlar yakınsar.* $v_t \in H_0^1(U)$, $\int_U J_t v_t^2 \, dx = 1$ ve $\int_U v_t \varphi \, dx \ge 0$ ile $\lambda(t)$ için bir özfonksiyon olsun. Bu fonksiyonlar $H_0^1(U)$'da sınırlıdır. $t_j \to 0$ olsun. $v_{t_j}$'nin bir alt dizisi, bir $v$ fonksiyonuna $H_0^1(U)$'da zayıf, $L^2(U)$'da kuvvetli yakınsar. Denklemlerin limiti, bütün $\psi$'ler için $\int \nabla v \cdot \nabla \psi = \lambda \int v \psi$'dir ve $\lVert v \rVert = 1$'dir. $\lambda$ basit olduğundan $v = \varphi$ ya da $v = -\varphi$'dir ve işaret koşulu geriye $v = \varphi$'yi bırakır. Demek ki $t \to 0$ için $H_0^1(U)$'da $v_t \rightharpoonup \varphi$'dir.

*Türev.* $v_t$'nin denklemini $\varphi$ ile, $\varphi$'nin denklemini $v_t$ ile test edin. İkisinin farkı şudur:
$$ \int_U (A_t - I) \nabla v_t \cdot \nabla \varphi \, dx = \lambda(t) \int_U (J_t - 1) \, v_t \varphi \, dx + \big( \lambda(t) - \lambda \big) \int_U v_t \varphi \, dx . $$
$t$'ye bölün ve $t \to 0$ alın. Son integral $1$'e yakınsar. Demek ki türev vardır ve
$$ \lambda'(0) = \int_U \big( A' \nabla \varphi \cdot \nabla \varphi - \lambda \, (\operatorname{div} V) \, \varphi^2 \big) \, dx . $$ {#eq:eei-hadamard-volume}

*Sınır üzerinde bir integral.* @prop:eei-regularity gereğince $\varphi \in C^\infty(\bar U)$'dur. İntegrantın, şunun diverjansı olduğunu iddia ediyoruz:
$$ F = \big( |\nabla \varphi|^2 - \lambda \varphi^2 \big) V - 2 (V \cdot \nabla \varphi) \nabla \varphi . $$
Gerçekten,
$$ \operatorname{div} F = \big( |\nabla \varphi|^2 - \lambda \varphi^2 \big) \operatorname{div} V + V \cdot \nabla |\nabla \varphi|^2 - 2 \lambda \varphi \, V \cdot \nabla \varphi - 2 \nabla (V \cdot \nabla \varphi) \cdot \nabla \varphi - 2 (V \cdot \nabla \varphi) \Delta \varphi . $$
$\Delta \varphi = -\lambda \varphi$ olduğundan üçüncü ve son terim birbirini götürür. Dördüncüsü $-2 \, DV \, \nabla \varphi \cdot \nabla \varphi - V \cdot \nabla |\nabla \varphi|^2$'dir. Toplam, integranttır. $\partial U$ üzerinde $\varphi = 0$ ve $\nabla \varphi = (\partial_\nu \varphi) \nu$'dür. Demek ki $F \cdot \nu = (\partial_\nu \varphi)^2 \, V \cdot \nu - 2 (\partial_\nu \varphi)^2 \, V \cdot \nu$'dür ve diverjans teoremi @eq:eei-hadamard formülünü verir.
:::

Bu, **Hadamard varyasyon formülü**dür (Hadamard's variation formula). Olması gerektiği gibi, $V$'nin yalnızca sınırdaki normal kısmı etkilidir: sınır boyunca bir hareket bölgeyi $t$'ye göre ancak ikinci mertebede değiştirir. $(\partial_\nu \varphi)^2$ ağırlığı sınırın nerede duyarlı olduğunu söyler. Açısı $\pi$'den küçük olan bir köşenin yakınında küçüktür, dolayısıyla köşedeki bir kesik tonu az değiştirir. Bir kenarın ortasında büyüktür.

::: example ex:eei-disc-grows (Disk büyür)
$U$ birim disk ve $V(x) = x$ olsun. O zaman $U_t$, $1 + t$ yarıçaplı disktir ve $\lambda_1(U_t) = \frac{j_{0,1}^2}{(1 + t)^2}$'dir. $0$'daki türev $-2 j_{0,1}^2 = -11.566$'dır. Formül aynı şeyi başka sözcüklerle söyler:
$$ \int_{\partial U} (\partial_\nu \varphi)^2 \; x \cdot \nu \, dS = 2 \lambda . $$ {#eq:eei-rellich}
$\lambda_k((1 + t)U) = (1 + t)^{-2} \lambda_k(U)$ ölçeklemesi her $U$ için geçerlidir, dolayısıyla @eq:eei-rellich, @prop:eei-hadamard önermesindeki gibi her $U$ ve $\lambda$ için geçerlidir. $\varphi$'yi hesaplayan bir program onu bir test olarak kullanabilir. Disk için $\partial_\nu \varphi$ çember üzerinde sabittir ve değeri $-\sqrt{\lambda / \pi} = -1.357$'dir. Biçimi de değiştiren bir $V$ alanı için bkz. @fig:eei-hadamard.
:::

::: figure fig:eei-hadamard {fig=n11-eei-hadamard width=0.95}
(a) Birim disk ve $V(x, y) = \big( \frac14 (1 + x)^2, 0 \big)$ için, $t = 0.2$ ve $0.4$ olmak üzere, $U_t$ kümeleri. Oklar sınırın hareketini gösterir. (b) Deneme fonksiyonlarıyla hesaplanmış $\lambda_1(U_t)$ özdeğeri ve @eq:eei-hadamard formülünün, eğimi $-\frac12 j_{0,1}^2 = -2.892$ olan doğrusu.
:::

## En iyi biçim

Aynı alana sahip bütün zarlar arasında en pes ton hangisinindir? $V$ öyle olsun ki alan birinci mertebede aynı kalsın; bu $\int_{\partial U} V \cdot \nu \, dS = 0$ demektir. $U$ en iyisiyse @eq:eei-hadamard türevi bütün bu $V$'ler için $0$'dır. Demek ki $(\partial_\nu \varphi)^2$, $\partial U$ üzerinde sabittir. Diskin bu özelliği vardır ve cevap odur. **Faber-Krahn eşitsizliği** (Faber-Krahn inequality) şunu ifade eder: her sınırlı açık $U \subset \mathbb{R}^2$ kümesi için
$$ \lambda_1(U) \ge \frac{\pi \, j_{0,1}^2}{|U|} = \frac{18.168}{|U|} , $$ {#eq:eei-faber-krahn}
ve bir disk için eşitlik vardır. $\mathbb{R}^n$'de birinci özdeğeri en küçük olan, hacmi $|U|$ olan yuvardır. Faber ve Krahn düzlem durumunu 1923 ve 1925'te ispatladılar [@faber1923; @krahn1925]. İspat, $\varphi_1$'in düzey kümelerinin yerine aynı hacimli yuvarlar koyar ve keskin izoperimetrik eşitsizliği gerektirir. Onu N20 cildi verir. Bu eşitsizliği yalnızca @sec:eei-computing kısmındaki bir açıklama için kullanıyoruz.

Daha zayıf bir sınır burada bedelsizdir. $v = \varphi_1$ ile @lem:emx-volume, $\lVert \varphi_1 \rVert^2 \le C_n^2 \, |U|^{2/n} \, \lVert \nabla \varphi_1 \rVert^2$ verir, dolayısıyla
$$ \lambda_1(U) \ge \frac{1}{C_n^2 \, |U|^{2/n}} , \qquad \text{şunun için: } n = 2 : \quad \lambda_1(U) \ge \frac{8}{|U|} . $$ {#eq:eei-volume}
Birim kare için değer $19.74$'tür. $8 < 18.17 < 19.74$ sayıları, bir karenin bir diske ne denli yakın olduğunu gösterir.

İkinci özdeğer için en iyi biçim disk değildir. Toplam alanı $1$ olan iki eş disk için $\lambda_2 = \lambda_1 = 2 \pi j_{0,1}^2 = 36.34$'tür, alanı $1$ olan tek bir disk için ise $\lambda_2 = \pi j_{1,1}^2 = 46.12$'dir.

::: check chk:eei-shape
1. @eq:eei-hadamard formülünü $(0, l)$ aralığında $V(x) = x$ ve $\varphi = \sqrt{2/l} \, \sin \frac{\pi x}{l}$ ile test edin.
2. Birim karede sağ kenar $1$ hızıyla dışa doğru hareket eder. $\lambda_1$'in değişim hızını @eq:eei-hadamard ile bulun ve $\pi^2 (1 + \frac{1}{(1 + t)^2})$ ile karşılaştırın.
3. @eq:eei-hadamard bir karenin $\lambda_2 = \lambda_3$ özdeğeri için neden bozulabilir?
4. @eq:eei-volume, $1$ boyutunda $\lambda_1$ için hangi sınırı verir? Gerçek değerle karşılaştırın.
:::
