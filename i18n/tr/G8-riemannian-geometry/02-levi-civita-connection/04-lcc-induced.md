---
title: "Eskilerinden yeni koneksiyonlar"
source: content/G8-riemannian-geometry/02-levi-civita-connection/04-lcc-induced.md
source_hash: "ef00eb6e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$E$ üzerindeki bir koneksiyon ile $F$ üzerindeki bir koneksiyon, doğrusal cebirin $E$ ve $F$'den kurduğu bütün demetler üzerinde koneksiyonlar verir. Çarpım kuralı bunların hepsini bulur.

::: proposition prop:lcc-induced (İndüklenmiş koneksiyonlar)
$E$ ve $F$, $M$ üzerinde, hepsi $\nabla$ diye yazılan koneksiyonları olan demetler olsun. Aşağıdaki demetler üzerinde, $E$'nin $s$ kesitleri ve $F$'nin $u$ kesitleri için verilen kuralları sağlayan biricik koneksiyonlar vardır.

1. $E \oplus F$ üzerinde: $\nabla_X(s, u) = (\nabla_X s, \nabla_X u)$.
2. $E^*$ dual demeti üzerinde: $(\nabla_X \lambda)(s) = X(\lambda(s)) - \lambda(\nabla_X s)$.
3. $E \otimes F$ üzerinde: $\nabla_X(s \otimes u) = \nabla_X s \otimes u + s \otimes \nabla_X u$.
4. $\operatorname{Hom}(E, F)$ üzerinde: $(\nabla_X B)(s) = \nabla_X(Bs) - B(\nabla_X s)$.
5. Pürüzsüz bir $f \colon N \to M$ dönüşümüyle $f^*E \to N$ geri çekme demeti üzerinde: $v \in TN$ için $\nabla_v(s \circ f) = \nabla_{df(v)} s$.
:::

::: proof
1\. kural ispat gerektirmez. 4. kuralda $s$'nin yerine, bir $h$ fonksiyonuyla, $hs$ koyun. $(Xh) Bs$ terimleri birbirini götürür, dolayısıyla sağ taraf $s$'ye göre fonksiyonlar üzerinde doğrusaldır. Demek ki $\operatorname{Hom}(E, F)$'nin bir $\nabla_X B$ kesitini tanımlar. $B$ için çarpım kuralı $F$ üzerindekinden çıkar. 2. kural, aşikâr koneksiyonla, $F = M \times \mathbb{R}$ ya da, karmaşık bir demet için, $M \times \mathbb{C}$ durumudur.

3\. kural için $(s_j)$ ve $(u_b)$ çatılarını alın ve $\nabla_X$'i $s_j \otimes u_b$ üzerinde kuralla, bileşimler üzerinde çarpım kuralıyla tanımlayın. O zaman kural bütün $s \otimes u$ çarpımları için geçerlidir, çünkü $s$ ya da $u$ bir fonksiyonla çarpıldığında iki taraf aynı biçimde değişir. Demek ki tanım çatılara bağlı değildir.

5\. kural için, $E$'nin $U$ üzerindeki bir $(s_j)$ çatısı, $f^*E$'nin $f^{-1}(U)$ üzerindeki $(s_j \circ f)$ çatısını verir. Kural, koneksiyonun matrisinin $f^*\omega$ olmasını zorunlu kılar. @eq:lcc-change-of-frame gereğince iki çatıdaki matrislerin geri çekmeleri aynı koneksiyona aittir, çünkü geri çekme $d$ ile ve çarpımlarla değişmelidir.
:::

Matrisleri $\omega_E$ ve $\omega_F$ olan çatılarda $\operatorname{Hom}(E, F)$'nin bir kesiti, fonksiyonlardan oluşan bir $B$ matrisidir ve 4. kural şöyle okunur:
$$ \nabla B = dB + \omega_F B - B \, \omega_E . $$ {#eq:lcc-hom-matrix}
$E^*$ üzerindeki matris $-\omega_E^{\mathsf{T}}$'dir. Bir $c \colon I \to M$ eğrisi ve $I$ üzerindeki $d/dt$ alanı için 5. kural $c^*E$ üzerinde bir koneksiyon verir ve bu, @thm:lcc-along-curve teoremindeki $D_t$ dönüşümüdür.

$E$ üzerindeki bir $h$ çift doğrusal formu, yani $E^* \otimes E^*$'nin bir kesiti için, 2. ve 3. kurallar şunu verir:
$$ (\nabla_X h)(s, u) = X\big( h(s, u) \big) - h(\nabla_X s, u) - h(s, \nabla_X u) . $$ {#eq:lcc-bilinear}

## Bir metriği koruyan koneksiyonlar

$E$'nin bir metriği, yani lifler üzerinde pürüzsüz bir $\langle \cdot, \cdot \rangle$ iç çarpımlar ailesi olsun. Karmaşık bir demet üzerinde, birinci değişkene göre doğrusal olan Hermitsel iç çarpımlar alırız.

::: definition def:lcc-metric (Metrik koneksiyon)
$E$ üzerinde bir **metrik koneksiyon** (metric connection), bütün $X$ vektör alanları ve bütün $s$ ve $u$ kesitleri için
$$ X \langle s, u \rangle = \langle \nabla_X s, u \rangle + \langle s, \nabla_X u \rangle $$ {#eq:lcc-metric}
eşitliğini sağlayan bir koneksiyondur.
:::

@eq:lcc-bilinear gereğince bu, $\nabla \langle \cdot, \cdot \rangle = 0$ der: metriğin kendisi paraleldir.

::: proposition prop:lcc-metric (Metrik olmanın üç ifadesi)
Metriği olan bir $E$ demeti üzerindeki bir $\nabla$ koneksiyonu için aşağıdakiler denktir.

1. $\nabla$ bir metrik koneksiyondur.
2. $p$'den $q$'ya giden her $c$ eğrisi için $P_c \colon E_p \to E_q$ taşıması iç çarpımları korur.
3. Her ortonormal çatıda $\omega^i_j = -\overline{\omega^j_i}$'dir. Gerçek bir demet için bu, $\omega$'nın çarpık simetrik olduğunu söyler.
:::

Madde 1'in madde 2'yi gerektirdiğini görmek için $c$ boyunca iki paralel kesit için $\langle s, u \rangle$'nun türevini alın. Madde 3 için, bir ortonormal çatının kesitlerini @eq:lcc-metric içine koyun. @exr:lcc-prove-metric ayrıntıları ister.

Metriği olan her demetin bir metrik koneksiyonu vardır. Bir ortonormal çatının tanım kümesi üzerinde aşikâr koneksiyon böyle bir koneksiyondur. @prop:lcc-affine ispatındaki gibi bir $\sum_\alpha \chi_\alpha \nabla^\alpha$ toplamı @eq:lcc-metric eşitliğini korur, çünkü eşitlik $\nabla$'ya göre doğrusaldır ve $\sum_\alpha \chi_\alpha = 1$'dir.

::: example ex:lcc-subbundle (Altdemetler)
$E \subseteq M \times \mathbb{R}^N$, lifleri üzerinde $\mathbb{R}^N$'nin iç çarpımı olan bir altdemet olsun. İzdüşümle koneksiyon metriktir: $X \langle s, u \rangle = \langle Xs, u \rangle + \langle s, Xu \rangle$'dir ve $u$ liftedir, dolayısıyla $Xs$'nin yalnızca izdüşümü hesaba katılır. Aynısı $M \times \mathbb{C}^N$ içinde de geçerlidir.
:::

::: example ex:lcc-tautological (Totolojik doğru demeti)
$\mathbb{C}P^1$'in bir noktası, $\mathbb{C}^2$ içinde $0$'dan geçen bir doğrudur. $L \subseteq \mathbb{C}P^1 \times \mathbb{C}^2$ totolojik demetinin lifi, gerçek durumdaki gibi (@def:vbd-tautological), bu doğrudur. İzdüşümle koneksiyonu alın. $z \in \mathbb{C}$ olan $[1 : z]$ doğruları üzerinde $s = (1, z)$ kesiti bir çatıdır. Türevi $ds = (0, dz)$'dir. $(0, dz)$'nin $s$'nin doğrusuna izdüşümü $\frac{\langle (0, dz), s \rangle}{\langle s, s \rangle} s$'dir, dolayısıyla
$$ \omega = \frac{\bar{z} \, dz}{1 + |z|^2} . $$ {#eq:lcc-tautological-form}
:::

::: check chk:lcc-induced
1. $\nabla$, $E$ üzerinde bir koneksiyon olsun. $\operatorname{End} E$'nin hangi kesiti her zaman paraleldir?
2. $T^*M$ üzerinde $\nabla(dx^k)$'yi, $TM$ üzerindeki bir koneksiyonun Christoffel sembollerinden hesaplayın.
3. $c$, Riemann metriği olan yönlendirilmiş bir yüzeyde kapalı bir eğri, $\nabla$ de teğet demet üzerinde bir metrik koneksiyon olsun. $P_c$ neden bir dönmedir?
:::
