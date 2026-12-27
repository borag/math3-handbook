---
title: Yönlendirme
source: content/G4-manifolds/09-integration-stokes/01-stk-orientation.md
source_hash: "761f2500"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir yüzey üzerine çizilen küçük bir çemberin bir dönme yönü vardır. Kürede bu yönü her noktada sürekli değişecek biçimde seçebiliriz, örneğin dışarıdan bakınca saat yönünün tersine. Möbius şeridinde bunu yapamayız: dönen küçük bir çemberi şeridin çevresinde bir kez dolaştırırsanız çember ters yöne dönerek geri gelir. Bu kısım bu resmi bir tanıma dönüştürür.

## Bir vektör uzayının yönlendirmeleri

$\mathbb{R}^2$ içinde $(e_1, e_2)$ tabanı saat yönünün tersine, $(e_2, e_1)$ tabanı saat yönünde döner. Bir tabanı öbürüne çeviren matrisin [[determinant|determinant]] değeri $-1$'dir. Genel olarak, $n \ge 1$ boyutlu gerçek bir $V$ vektör uzayının sıralı iki tabanı, birini öbürüne çeviren matrisin determinantı pozitifse aynı yönlendirmeye sahiptir. Determinantlar çarpıldığı için bu bir denklik bağıntısıdır ve tam iki sınıfı vardır. Bu sınıflardan birinin seçilmesine $V$ **vektör uzayının yönlendirmesi** (orientation) denir. Bu sınıfın tabanlarına pozitif taban, öbürlerine negatif taban denir. $n = 0$ için yönlendirme, $+1$ ya da $-1$ işaretinin seçilmesidir.

Yönlendirilmiş uzaylar arasındaki tersinir bir $A \colon V \to W$ doğrusal dönüşümü, pozitif tabanları pozitif tabanlara götürüyorsa yönlendirmeleri korur. $V = W$ için bu, ancak ve ancak $\det A > 0$ ise geçerlidir. $V$ üzerinde sıfırdan farklı bir alterne $n$-tensör $\alpha$ da bir yönlendirme verir: $\alpha(v_1, \dots, v_n) > 0$ olan tabanlar. @eq:dfm-wedge-det gereğince, böyle iki tensör ancak ve ancak biri öbürünün pozitif katı ise aynı yönlendirmeyi verir.

## Bir manifoldun yönlendirmeleri

Bir manifold üzerinde her teğet uzayın bir yönlendirmesini seçeriz ve seçimin sürekli değişmesini isteriz. Bir harita, tanım kümesi üzerinde böyle bir seçim verir: her noktada koordinat tabanı $(\partial_1, \dots, \partial_n)$.

::: definition def:stk-orientation (Manifoldun yönlendirmesi)
$M$, $n \ge 1$ boyutlu, sınırı olan ya da olmayan pürüzsüz bir manifold olsun. $M$'nin noktasal yönlendirmesi, her $p \in M$ için $T_pM$'nin bir yönlendirmesini seçer. Bir $(U, x)$ haritasının koordinat tabanı $U$'nun her noktasında pozitifse harita pozitiftir, her noktasında negatifse negatiftir. $M$'nin her noktası, pozitif ya da negatif bir haritanın tanım kümesinde yer alıyorsa noktasal yönlendirme süreklidir. Sürekli bir noktasal yönlendirmeye **manifoldun yönlendirmesi** (orientation of a manifold) denir. Yönlendirmesi olan manifolda **yönlendirilebilir** (orientable) denir. Yönlendirilmiş manifold, seçilmiş bir yönlendirmesi olan manifolddur.
:::

::: lean def:stk-orientation
:::

$0$-manifold bir nokta kümesidir ve onun yönlendirmesi her noktada bir işaretin seçilmesidir. $M$ bağlantılı ve yönlendirilebilirse tam iki yönlendirmesi vardır. Gerçekten de süreklilik gereğince iki yönlendirme bir açık kümede çakışır ve bir açık kümede çakışmaz, bu kümelerden biri de boştur. Yönlendirilmiş bir $M$'nin ters yönlendirmesi $-M$ ile yazılır.

Haritalar ikinci bir betimleme verir. İki pozitif harita $(U, x)$ ve $(V, y)$, pozitif $(\partial / \partial x^i)$ tabanını pozitif $(\partial / \partial y^j)$ tabanına, $y \circ x^{-1}$ geçişinin Jacobi matrisiyle çevirir. Dolayısıyla geçişin [[jacobian-determinant|Jacobi determinantı]] $x(U \cap V)$ üzerinde pozitiftir.

::: definition def:stk-oriented-atlas (Yönlendirilmiş atlas)
Bütün geçiş dönüşümlerinin her noktada pozitif Jacobi determinantı olduğu bir atlasa $M$'nin **yönlendirilmiş atlas**ı (oriented atlas) denir.
:::

::: lean def:stk-oriented-atlas
:::

$n \ge 2$ ise ya da $\partial M$ boşsa, bir yönlendirmenin pozitif haritaları bir sonraki paragrafa göre yönlendirilmiş bir atlas oluşturur. Tersine, yönlendirilmiş bir atlas bir yönlendirme tanımlar: $p$ noktasında, atlasın $p$'deki herhangi bir haritasının koordinat tabanının sınıfını alın. Geçişlerin determinantları pozitif olduğu için sınıf haritaya bağlı değildir ve atlasın her haritası pozitiftir. Böylece $n \ge 2$ boyutlu ya da sınırı olmayan bir manifold, ancak ve ancak yönlendirilmiş bir atlası varsa yönlendirilebilirdir.

Tanım kümesi bağlantılı olan bir harita, verilen bir yönlendirme için pozitif ya da negatiftir, çünkü determinantın işareti bağlantılı bir küme üzerinde değişemez. Negatif bir harita, ilk koordinatının işareti değiştirilince pozitif olur. Ancak $n = 1$ ise ve harita $\partial M$ ile kesişiyorsa bu geçerli değildir, çünkü bu değişiklik $\mathbb{H}^1$'i korumaz. $\partial_t$ yönlendirmesiyle $[a, b]$ aralığı bunu gösterir: $b$ yakınındaki, değerleri $\mathbb{H}^1$ içinde olan her harita, örneğin $b - t$, negatiftir. Yani $[a, b]$ yönlendirilmiştir ama yönlendirilmiş atlası yoktur ve tanım bu yüzden negatif haritalara izin verir. Bu nedenle bir manifoldu birkaç bağlantılı haritayla yönlendirmek için yalnızca geçiş determinantlarının işaretlerine bakmamız yeter.

## Küreler ve simitler

::: example ex:stk-sphere-atlas ($S^n$ küresi)
@eq:smf-stereo-n içindeki $\varphi_N$ ve $\varphi_S$ stereografik haritaları $S^n$'yi örter ve @exr:smf-stereo-sn gereğince aralarındaki geçiş $\mathbb{R}^n \setminus \{0\}$ üzerinde $u \mapsto u / |u|^2$ evirmesidir. Jacobi matrisi, $\hat u = u / |u|$ olmak üzere $|u|^{-2}(I - 2 \hat u \hat u^{T})$'dir. $I - 2 \hat u \hat u^{T}$ matrisi, $\hat u$'ya dik hiperdüzleme göre yansımadır ve determinantı $-1$'dir. Dolayısıyla determinant $-|u|^{-2n}$'dir ve negatiftir. $\varphi_S$ yerine, $\varphi_S$'yi ve ardından ilk koordinatın yansımasını alın. Yeni geçişin determinantı $|u|^{-2n} > 0$ olur ve iki harita yönlendirilmiş bir atlas oluşturur. Böylece her $n \ge 1$ için $S^n$ yönlendirilebilirdir.
:::

::: example ex:stk-torus-atlas ($T^n$ simidi)
$T^n = S^1 \times \dots \times S^1$ simidinin açı haritaları, her noktayı $n$ açısına götürür ve her açı $2\pi$ uzunluklu bir açık aralıktadır. Bu tür iki haritanın kesişiminde açılar, her bileşende $2\pi$'nin sabit katlarıyla farklıdır. Böylece her geçiş bir ötelemedir, Jacobi matrisi $I$ ve determinantı $1$'dir. Açı haritaları yönlendirilmiş bir atlas oluşturur ve $T^n$ yönlendirilebilirdir.
:::

Yönlendirilebilir bir manifoldun her açık alt kümesi, kısıtlanmış haritalarla yönlendirilebilirdir. Yönlendirilmiş manifoldların $M \times N$ çarpımı, geçişlerinin determinantı iki çarpanın $\det(\cdot) \det(\cdot)$ çarpımı olan çarpım haritalarıyla yönlendirilir.

## Möbius şeridi ve projektif uzaylar

@ex:vbd-mobius-band içindeki açık Möbius şeridi $E_1$, düzlemin $(t, v) \sim (t + 2\pi, -v)$ ile bölümüdür. $q \colon \mathbb{R}^2 \to E_1$ bölüm dönüşümü, yani bir yerel difeomorfizma olsun ve $\tau(t, v) = (t + 2\pi, -v)$ olsun. O zaman $q \circ \tau = q$ ve $\det d\tau = -1$'dir.

::: proposition prop:stk-mobius (Möbius şeridi) {lean="none: this library has orientations of manifolds, but not this result"}
Açık Möbius şeridi $E_1$ yönlendirilebilir değildir.
:::

::: proof
$E_1$'in bir yönlendirmesi olduğunu varsayalım. Düzlemin her $z$ noktasında, $dq_z$'nin $E_1$'in yönlendirmesine götürdüğü $T_z\mathbb{R}^2$ yönlendirmesini seçin. $q$ küçük diskleri $E_1$'in açık kümeleri üzerine difeomorf olarak götürdüğü için bu, düzlemin sürekli bir noktasal yönlendirmesidir. Düzlem bağlantılıdır, bu yüzden her noktada standart yönlendirme ya da onun tersidir. $q \circ \tau = q$ eşitliğinden $dq_{\tau(z)} \circ d\tau_z = dq_z$ bulunur. Böylece $d\tau_z$, $z$'deki seçilmiş yönlendirmeyi $\tau(z)$'deki seçilmiş yönlendirmeye götürür ve $\det d\tau > 0$ olur. Bu, $\det d\tau = -1$ ile çelişir.
:::

Aynı akıl yürütme, bağlantılı bir örtünün yönlendirmesini ters çeviren difeomorfizmalar grubuyla alınan her bölüm uzayı için geçerlidir. Gerçek projektif uzay $\mathbb{R}P^n$, $S^n$'nin $a(p) = -p$ antipodal dönüşümüyle bölümüdür (@def:smf-real-projective-space) ve $\pi \colon S^n \to \mathbb{R}P^n$ bölüm dönüşümü bir yerel difeomorfizmadır (@thm:smf-projective). $S^n$'yi dış normalle yönlendirin: $T_pS^n$'nin bir $(v_1, \dots, v_n)$ tabanı, $(p, v_1, \dots, v_n)$ tabanı $\mathbb{R}^{n+1}$'in pozitif tabanıysa pozitiftir. O zaman $-p$ noktasında $da_p(v_i) = -v_i$ olur ve $(-p, -v_1, \dots, -v_n)$ tabanı, determinant anlamında $(p, v_1, \dots, v_n)$ tabanının $(-1)^{n+1}$ katıdır. Yani $a$, $n$ tek sayıysa $S^n$'nin yönlendirmesini korur, $n$ çift sayıysa tersine çevirir. @fig:stk-projective, $n = 2$ durumunu gösterir.

::: figure fig:stk-projective {fig=g4-stk-projective width=1.0}
$S^2$'nin antipodal dönüşümü yönlendirmeyi tersine çevirir. (a) Kuzey kutbu yakınında, dışarıdan bakınca saat yönünün tersine dolaşılan küçük bir $p_1 p_2 p_3$ üçgeni ve güney kutbu yakınındaki, dışarıdan bakınca saat yönünde dolaşılan $-p_1, -p_2, -p_3$ görüntüsü. (b) Aynı iki üçgen, kuzey kutbunun üstünden ve güney kutbunun altından dönme yönleriyle birlikte görülüyor.
:::

::: proposition prop:stk-projective ($\mathbb{R}P^n$'nin yönlendirilebilirliği) {lean="none: the statement uses the smooth structure of the projective space, which this library has not defined yet"}
$n \ge 1$ için $\mathbb{R}P^n$ ancak ve ancak $n$ tek sayı ise yönlendirilebilirdir.
:::

::: proof
$n$ tek sayı olsun. $[p] = \pi(p)$ noktasında $T_{[p]}\mathbb{R}P^n$'ye, $d\pi_p$'nin $T_pS^n$ yönlendirmesinden götürdüğü yönlendirmeyi verin. $\pi \circ a = \pi$ olduğundan ve $a$ yönlendirmeyi koruduğundan $-p$ noktası da aynı yönlendirmeyi verir. $S^n$'nin küçük tanım kümeli pozitif haritalarının $\pi$ altındaki görüntüleri bu noktasal yönlendirmenin pozitif haritalarıdır, dolayısıyla yönlendirme süreklidir.

$n$ çift sayı olsun ve $\mathbb{R}P^n$'nin bir yönlendirmesi olduğunu varsayalım. Onu @prop:stk-mobius ispatındaki gibi $\pi$ ile $S^n$'ye geri çekin. $S^n$ bağlantılı olduğundan geri çekme, dış yönlendirme ya da onun tersidir. $\pi \circ a = \pi$ olduğundan $a$ geri çekmeyi korur, ancak $a$, $S^n$'nin yönlendirmesini tersine çevirir. Bu bir çelişkidir.
:::

@prop:smf-so3-ball gereğince $SO(3)$, $\mathbb{R}P^3$'e homeomorftur. $SO(3)$ yönlendirilebilirdir, çünkü her Lie grubu, sol değişmez vektör alanlarından oluşan bir çatıyla yönlendirilebilirdir (@exr:stk-lie-orientable). Bölüm 12 bu alanlara geri döner.

N2 ve G3 içindeki yüzey yönlendirmeleri özel durumlardır. $\mathbb{R}^3$ içindeki bir $S$ yüzeyinin [[surface-orientation|yüzey yönlendirmesi]] sürekli bir $N$ birim normalidir. Bu normal, $\det(N, v, w) > 0$ olan $(v, w)$ tabanlarıyla $T_pS$'yi yönlendirir ve G3'ün pozitif haritaları bu yönlendirmenin pozitif haritalarıdır. @prop:stk-mobius, N2'deki şeride, kenarı çıkarılarak uygulanınca @prop:mobius-not-orientable sonucunu verir, çünkü yönlendirilebilir bir yüzeyin açık alt kümesi yönlendirilebilirdir.

::: check chk:stk-orientation
1. $\mathbb{R}^3$'ün $(e_2, e_3, e_1)$ ve $(e_2, e_1, e_3)$ tabanlarından hangileri $(e_1, e_2, e_3)$ ile aynı yönlendirmeye sahiptir?
2. $E_1$'in $(0, 2\pi) \times \mathbb{R}$ üzerindeki $(t, v) \mapsto [t, v]$ haritası ile $(\pi, 3\pi) \times \mathbb{R}$ üzerindeki harita iki şeritte kesişir. Her şeritte geçiş determinantının işaretini bulun.
3. $S^3$'ün antipodal dönüşümü dış yönlendirmeyi korur mu?
:::
