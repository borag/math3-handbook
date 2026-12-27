---
title: "Lebesgue spektrumu"
source: content/N16-ergodic-theory/07-spectral-theory/08-kpm-lebesgue.md
source_hash: "c76200a5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Öbür uçta, operatörü uygun bir tabanın her fonksiyonunu ona ortogonal olan bir fonksiyona götüren sistemler vardır. $L^2_0(\mu) = \{ f \in L^2(\mu) : \int f \, d\mu = 0 \}$ olsun.

::: definition def:kpm-lebesgue (Sayılabilir Lebesgue spektrumu)
$L^2_0(\mu)$ içinde, $n \in \mathbb{Z}$ ve $j \ge 1$ için $U^n f_j$ fonksiyonları $L^2_0(\mu)$'nün bir ortonormal tabanını oluşturacak biçimde sonsuz sayıda $f_1, f_2, \dots$ fonksiyonu varsa, tersinir bir sistemin **sayılabilir Lebesgue spektrumu** (countable Lebesgue spectrum) vardır.
:::

O zaman $\sigma_{f_j} = m$ ve $L^2_0(\mu) = Z(f_1) \oplus Z(f_2) \oplus \cdots$'dir. Demek ki $L^2_0(\mu)$ üzerinde $U$ operatörü, $L^2(\mathbb{T}, m)$'nin sayılabilir sayıda kopyası üzerinde $e_1$ ile çarpmadır.

::: theorem thm:kpm-lebesgue (Sayılabilir Lebesgue spektrumlu sistemler)
1. Sayılabilir Lebesgue spektrumlu herhangi iki sistem spektral olarak izomorftur. Bunlar karıştırıcıdır.
2. Olasılığı pozitif olan en az iki sembolü bulunan, iki yönlü her Bernoulli kaydırmasının sayılabilir Lebesgue spektrumu vardır. Hiçbir sembolün olasılığı $1$ değilse semboller herhangi bir standart olasılık uzayından gelebilir.
3. Simidin her ergodik otomorfizmasının sayılabilir Lebesgue spektrumu vardır.
:::

::: proof
1. $f_j$ ve $f_j'$ iki sistemin fonksiyonları olsun. $U^n f_j \mapsto (U')^n f_j'$ ve $1 \mapsto 1$ olan üniter dönüşüm bir spektral izomorfizmadır. $h$ ve $h'$, $L^2_0(\mu)$'nün tabanının elemanlarıysa $\langle U^n h, h' \rangle$ çarpımı, $n \to \infty$ iken bir $n$'den itibaren $0$'dır. Demek ki @prop:wmx-dense-family gereğince sistem karıştırıcıdır.
2. $p$, sembollerin $S$ kümesi üzerindeki ölçü olsun. $L^2(S, p)$ uzayı ayrılabilirdir. $u_0 = 1, u_1, u_2, \dots$ bu uzayın sonlu ya da sonsuz bir ortonormal tabanı olsun. En azından $u_1$ elemanı vardır. $\mathbb{Z}$'den indislere giden, sonlu bir kümenin dışında $0$ olan bir $\kappa$ fonksiyonu için şöyle olsun:
$$ u_\kappa(x) = \prod_{i \in \mathbb{Z}} u_{\kappa(i)}(x_i) . $$ {#eq:kpm-products}
Koordinatlar bağımsızdır, dolayısıyla $u_\kappa$ ile $u_\iota$'nın iç çarpımı $\prod_i \langle u_{\kappa(i)}, u_{\iota(i)} \rangle$'dir. Demek ki $u_\kappa$'lar ortonormaldir. Bir silindirin göstergesi, tek tek koordinatların fonksiyonlarının bir çarpımıdır ve bunların her biri $L^2(S, p)$ içinde $u_j$'lerin bileşimlerinin bir limitidir. Demek ki $u_\kappa$'lar yoğun bir alt uzay gerer. Bunlar $L^2(\mu)$'nün bir ortonormal tabanıdır; $\kappa \ne 0$ olanlar da $L^2_0(\mu)$'nün bir ortonormal tabanıdır.

   $U$ operatörü $u_\kappa$'yı, $\kappa'(i) = \kappa(i - 1)$ olmak üzere $u_{\kappa'}$'ye götürür. Demek ki tabanı permüte eder ve $\kappa \ne 0$ için bütün $U^n u_\kappa$'lar birbirinden farklıdır. Her yörüngeden tek bir $f_j$ alırız. Sonsuz sayıda yörünge vardır, çünkü $0$'da ve $s$'de $1$, başka yerde $0$ olan $\kappa$'lar $s = 1, 2, 3, \dots$ için farklı yörüngelerdedir.
3. $A$ matris ve $B = A^{\mathsf T}$ olsun. @eq:mps-wave-toral gereğince $k \in \mathbb{Z}^d$ için $U e_k = e_{Bk}$'dir ve $B$, $\mathbb{Z}^d$'nin kendisi üzerine birebir örten bir dönüşümüdür. @thm:wmx-toral teoreminin ispatı gereğince $k \ne 0$ ise $n \in \mathbb{Z}$ için $B^n k$ vektörlerinin hepsi birbirinden farklıdır. Demek ki $k \ne 0$ olan $e_k$ dalgaları sonsuz yörüngelere ayrılır ve her birinden tek bir dalga alırız. $B$ ve $B^{-1}$ matrislerinin elemanları tam sayıdır, dolayısıyla $k$ ile $Bk$'nin koordinatlarının en büyük ortak böleni aynıdır. Demek ki $j = 1, 2, 3, \dots$ için $(j, 0, \dots, 0)$ vektörleri farklı yörüngelerdedir ve sonsuz sayıda yörünge vardır.
:::

@fig:kpm-orbits içindeki resim, kedi dönüşümü için 3. maddenin bazı yörüngelerini gösteriyor.

::: figure fig:kpm-orbits {fig=n16-kpm-orbits width=0.8}
$\lvert k_1 \rvert, \lvert k_2 \rvert \le 8$ olan sıfırdan farklı $k$ tam sayı vektörleri, kedi matrisinin devriği altında. Eğriler beş yörüngenin noktalarını birleştirir. Bir halka, her yörüngenin orijine en yakın noktasını işaretler.
:::

Demek ki bütün bu Bernoulli kaydırmalarının ve simit otomorfizmalarının operatörü aynıdır. Onları ayıran bir sayı yalnızca $U$'dan gelemez. Bölüm 8 böyle bir sayı bulur: entropi.

::: example ex:kpm-doubling (İkiye katlama dönüşümü)
Burada $U e_k = e_{2k}$'dir. $j$ tek sayı olmak üzere $e_j$ dalgaları ve $i \ge 0$ için $U^i e_j = e_{2^i j}$ görüntüleri, $L^2_0(m)$'nin ortonormal tabanıdır. Yörüngeler $e_j$'de başlar ve geçmişleri yoktur, dolayısıyla $U$ üniter değildir. $f = \sum_{j,i} c_{j,i} \, U^i e_j$ için $\sigma_f$ ölçüsünün yoğunluğu $\sum_j \big\lvert \sum_i c_{j,i} e_i \big\rvert^2$'dir. $f = e_1 + e_2$ için bu, $\lvert 1 + e_1 \rvert^2 = 2 + 2 \cos 2\pi x$'tir.
:::

@ex:kpm-skew örneğindeki çarpık çarpımın $H_c$ uzayının da böyle bir tabanı vardır. Demek ki bir sistemin ayrık spektrumlu bir parçası ve Lebesgue spektrumlu bir parçası olabilir.

::: check chk:kpm-lebesgue
1. $L^2_0(m)$ üzerinde kedi dönüşümü için @thm:kpm-spectral-theorem teoreminin $\sigma_{f_n}$'leri hangi ölçülerdir?
2. $T$'nin sayılabilir Lebesgue spektrumu olsun. $T^2$'nin de var mıdır?
3. $d \ge 1$ olsun. Koordinatlarının en büyük ortak böleni $d$ olan $k \in \mathbb{Z}^2$'lerin kümesinin, kedi matrisinin yörüngelerinin bir birleşimi olduğunu gösterin.
:::
