---
title: "Faz uzayı ve kanonik formu"
source: content/C8-classical-mechanics/07-hamiltonian-mechanics/04-hmec-symplectic.md
source_hash: "4acae57d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hamilton denklemleri her doğal haritada aynı biçimdedir. Bunun arkasında $T^*Q$ üzerindeki geometrik bir nesne, G4'ün kanonik $2$-formu vardır.

## Kanonik form

Üç olguyu hatırlayalım. $T^*Q$ üzerindeki $\lambda$ [[tautological-one-form|totolojik 1-formu]] her doğal haritada $\sum p_i\,dq^i$'dir (@def:dfm-tautological-form). Kanonik form $\omega = -d\lambda$'dır. @thm:dfm-symplectic-canonical gereğince her doğal haritada
$$ \omega = \sum_{i=1}^n dq^i \wedge dp_i . $$ {#eq:hmec-omega}
Bu bir [[symplectic-form|simplektik formdur]] (@def:dfm-symplectic-form): kapalıdır ve $i_X\omega = 0$ yalnızca $X = 0$ için geçerlidir. Demek ki pürüzsüz bir $H$ fonksiyonunun, $i_{X_H}\omega = dH$ olan tam olarak bir $X_H$ [[hamiltonian-vector-field|Hamilton vektör alanı]] vardır (@def:dfm-hamiltonian-field).

::: definition def:hmec-phase-space (Faz uzayı) {lean="none: math3-lean has this definition for a phase space that is an open set of a vector space, not yet for every symplectic manifold"}
Konfigürasyon uzayı $Q$ olan bir sistemin **faz uzayı** (phase space), $\omega = -d\lambda$ formuyla birlikte $T^*Q$ kotanjant demetidir. Daha genel olarak bir faz uzayı, bir $\omega$ simplektik formu olan bir $P$ manifoldudur. Onun üzerindeki bir Hamilton fonksiyonu, $P$ üzerinde, $t$'ye de bağlı olabilen pürüzsüz bir $H$ fonksiyonudur. Hareketleri, $X_H$ her anda alınmak üzere, $z' = X_H(z)$'nin çözümleridir.
:::

Sarkaç için $Q = S^1$'dir ve $T^*S^1$, @fig:hmec-cotangent içindeki gibi bir silindirdir. Açı silindirin etrafını dolaşır, momentum ise yüksekliktir. @fig:hmec-opening içindeki resmin $q = \pm\pi$'deki iki ucu silindir üzerinde bir doğrudur ve iki eyer bir noktadır.

::: figure fig:hmec-cotangent {fig=c8-hmec-cotangent width=0.62}
$H = \frac12p^2 - \cos q$'nun düzeyleriyle sarkacın $T^*S^1$ faz uzayı. Her düşey doğru bir $T_q^*S^1$ kotanjant uzayıdır. $H = 1$ ayırıcı eğrisi, tepedeki durgun durumdan iki kez geçer. İçindeki boyalı salınımların alanı $16$'dır; dönmeler silindirin etrafını dolaşır.
:::

::: proposition prop:hmec-coordinates (Koordinatsız Hamilton denklemleri) {lean="none: math3-lean proves this for a phase space that is an open set of a vector space, not yet for every symplectic manifold"}
1. $T^*Q$'nun her doğal haritasında, $z' = X_H(z)$'nin çözümleri @eq:hmec-hamilton Hamilton denklemlerinin çözümleridir. Demek ki bu denklemler bütün doğal haritalarda aynı biçimdedir.
2. $F \colon P \to P'$, faz uzayları arasında $F^*\omega' = \omega$ olan bir difeomorfizma ve $H'$, $P'$ üzerinde bir fonksiyon olsun. O zaman $F$, $H' \circ F$'nin hareketlerini $H'$'nün hareketlerine taşır.
:::

::: proof
1. $X$'in $q^i$ boyunca bileşenleri $a^i$, $p_i$ boyunca bileşenleri $b_i$ olsun. @eq:hmec-omega gereğince $i_X\omega = \sum(a^i\,dp_i - b_i\,dq^i)$'dir. Bu, ancak ve ancak $a^i = \partial H/\partial p_i$ ve $b_i = -\partial H/\partial q^i$ ise $dH$'dir. $X_H$'nin tanımı hiçbir harita kullanmaz.
2. $X$, $H' \circ F$'nin Hamilton alanı ve $Y = F_*X$, $F$'nin onu $P'$ üzerinde götürdüğü alan olsun. O zaman $F^*(i_Y\omega') = i_X(F^*\omega') = i_X\omega = d(H' \circ F) = F^*dH'$'dür. $F$ bir difeomorfizma olduğundan $i_Y\omega' = dH'$'dür, dolayısıyla $Y = X_{H'}$'dür.
:::

::: pitfall pit:hmec-conventions (İşaretler ve q'nun haritaları)
Bazı kitaplar $\omega = d\lambda = \sum dp_i \wedge dq^i$ tanımlar ya da $X_H$'yi $i_{X_H}\omega = -dH$ ile tanımlar. Her iki değişiklikle birlikte Hamilton denklemleri aynı kalır. Yalnızca bir değişiklikle her ok ters döner. Bu kitap $\omega = -d\lambda$ ve $i_{X_H}\omega = dH$ kullanır. Ayrıca $Q$'nun yeni bir haritası $q$ ile birlikte $p$'yi de değiştirir. $q$ için kutupsal koordinatlar kullanıp $p_x$ ve $p_y$'yi korursanız @eq:hmec-hamilton yanlış olur.
:::

::: example ex:hmec-polar-chart (Düzlemde kutupsal koordinatlar)
$0$'ın üstündeki noktalar çıkarılmış $T^*\mathbb{R}^2$'de $p_x\,dx + p_y\,dy$ kovektörü $p_r\,dr + p_\theta\,d\theta$'ya eşittir. $x = r\cos\theta$ ve $y = r\sin\theta$'dan $p_r = (xp_x + yp_y)/r$ ve $p_\theta = xp_y - yp_x$ elde ederiz. $\lambda$, $T^*Q$ üzerinde tek bir form olduğundan, başka hiçbir hesap yapmadan $dx \wedge dp_x + dy \wedge dp_y = dr \wedge dp_r + d\theta \wedge dp_\theta$'dır.
:::

## Kotanjant demet olmayan bir faz uzayı

$S^2$, dışa doğru yönlendirmesi ve şu alan formuyla, $\mathbb{R}^3$'teki birim küre olsun:
$$ \omega_u(a, b) = \det(u, a, b) , \qquad a, b \in T_uS^2 . $$ {#eq:hmec-sphere-form}
Bu form, bir yüzey üzerinde bir $2$-form olduğundan kapalıdır. $\omega_u(a, u \times a) = \lvert a\rvert^2$ olduğundan simplektiktir.

::: proposition prop:hmec-sphere (Küre üzerinde yükseklik)
$n$ bir birim vektör ve $H(u) = n \cdot u$ olsun. @eq:hmec-sphere-form formuyla $S^2$ üzerinde $X_H(u) = n \times u$'dur. Akışı $t$ süresi boyunca, $n$ etrafında $t$ açısı kadar, $n$'nin ucundan bakıldığında saat yönünün tersine dönmedir. Daha genel olarak, $F$, $S^2$'nin yakınında pürüzsüz bir fonksiyonsa kısıtlamasının alanı $X_F(u) = \nabla F(u) \times u$'dur. $\omega$ formu, $S^2$ üzerindeki hiçbir $\alpha$ $1$-formu için $d\alpha$ değildir.
:::

::: proof
$\nabla F(u) \times u$ vektörü $u$'ya diktir, dolayısıyla $T_uS^2$'dedir. $b \in T_uS^2$ için
$$ \det(u, \nabla F \times u, b) = b \cdot \bigl( u \times (\nabla F \times u) \bigr) = b \cdot \bigl( \nabla F - (u \cdot \nabla F)u \bigr) = b \cdot \nabla F = dF(b) . $$
Demek ki $i_{X_F}\omega = dF$'dir. $F(u) = n \cdot u$ için gradyan $n$'dir. $u' = n \times u$ denklemi $n \cdot u$'yu korur ve $u$'nun $n$'ye dik kısmını, $n$ etrafında pozitif yönde, $1$ açısal hızıyla döndürür. $\omega = d\alpha$ olsaydı, $S^2$'nin sınırı olmadığından, @thm:stk-stokes gereğince $\int_{S^2}\omega = 0$ olurdu. Ama integral, $4\pi$ alanıdır.
:::

::: lean prop:hmec-sphere
:::

$T^*Q$ üzerinde kanonik form $-d\lambda$'dır. Demek ki alan formuyla küre, kanonik formuyla bir kotanjant demet değildir. Yine de bir faz uzayıdır: üzerindeki her fonksiyon bir akış verir ve sonraki iki kısmın teoremleri onun için de geçerlidir. $n = e_3$ için önerme @eq:dfm-rotation-interior ile uyuşur ve @fig:hmec-sphere akışı gösterir.

::: figure fig:hmec-sphere {fig=c8-hmec-sphere width=0.55}
Birim küre üzerinde $H(u) = u_3$ yüksekliğinin akışı. $H$'nin düzeyleri enlem çemberleridir. Bütün noktalar eksen etrafında aynı açısal hızla döner. Boyalı bölge daha koyu olana gider ve alanı aynı kalır.
:::

Kutuplar durgun durumlardır, çünkü $H$'nin küre boyunca gradyanı yalnızca orada sıfırdır.

::: check chk:hmec-symplectic
1. $T^*\mathbb{R}$ üzerinde $H = qp$ için $X_H$'yi ve akışını bulun. Hareketler hangi eğriler üzerindedir?
2. $F(q, p) = (-p, q)$'nun $dq \wedge dp$'yi koruduğunu gösterin. $F$, $\frac12(p^2 + \nu^2q^2)$'nin hareketlerini hangi fonksiyonunkilere taşır?
3. Birim küre üzerinde $H(u) = \frac12u_3^2$'nin alanını bulun. Hangi noktalar durgundur?
:::
