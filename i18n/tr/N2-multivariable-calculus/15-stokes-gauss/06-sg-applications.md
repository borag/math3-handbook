---
title: Gauss yasası ve korunum yasaları
source: content/N2-multivariable-calculus/15-stokes-gauss/06-sg-applications.md
source_hash: "d53218a1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Gauss teoremi, her kapalı yüzey hakkındaki bir önermeyi her nokta hakkındaki bir önermeye çevirir. Fizik bunu iki yönde de kullanır. Bu kısımda üç yasayı bu yolla türetiyoruz: elektrik alanı için Gauss yasası, bir akışkan için süreklilik denklemi ve ısı denklemi.

Bir lemmaya ihtiyacımız var. Bu lemma, sürekli bir fonksiyonun küçük kutular üzerindeki integralleriyle belirlendiğini söyler.

::: lemma lem:sg-zero-integral (İntegralleri sıfır olan fonksiyon)
$g$, $U \subseteq \mathbb{R}^3$ açık kümesi üzerinde sürekli olsun ve $U$ içindeki her $Q$ kutusu için $\iiint_Q g \, dV = 0$ olsun. O zaman $U$ üzerinde $g = 0$ olur.
:::

::: proof
$U$'nun bir $\mathbf{p}$ noktası için $g(\mathbf{p}) > 0$ olduğunu varsayalım. Süreklilik gereğince $\mathbf{p}$ çevresinde $U$ içinde, üzerinde $g > g(\mathbf{p})/2$ olan küçük bir $Q$ küpü vardır. O zaman $\iiint_Q g \, dV \ge \frac{1}{2} g(\mathbf{p}) \operatorname{vol}(Q) > 0$ olur ve bu bir çelişkidir. $g(\mathbf{p}) < 0$ ise aynı akıl yürütmeyi $-g$ için uygulayın.
:::

::: lean lem:sg-zero-integral
:::

## Gauss yasası

Öyle birimler kullanıyoruz ki, $\mathbf{p}$ noktasındaki bir $q$ nokta yükü şu elektrik alanını oluşturur:
$$ \mathbf{E}(\mathbf{x}) = q \, \frac{\mathbf{x} - \mathbf{p}}{\lVert \mathbf{x} - \mathbf{p} \rVert^3} , \quad \mathbf{x} \ne \mathbf{p} . $$
Bu, Coulomb yasasıdır. SI birimlerinde fazladan sabit bir çarpan bulunur. Birkaç yükün alanı, alanlarının toplamıdır. @fig:sg-gauss-law içindeki resim, içinde bir yük, dışında bir yük bulunan kapalı bir yüzeyi gösteriyor.

::: figure fig:sg-gauss-law {fig=n2-gauss-law width=0.75}
İçinde bir $q_1$ yükü, dışında bir $q_2$ yükü bulunan $\partial W$ kapalı yüzeyinin bir kesiti ve her yükün alan çizgileri. $q_1$'in her alan çizgisi $\partial W$'yi dışa doğru keser. $q_2$'nin $\partial W$ ile karşılaşan her alan çizgisi $W$'ye girer ve ondan yeniden çıkar. Kesikli çember, $q_1$ çevresindeki küçük bir küredir ve @prop:sg-gauss-law ispatında kullanılır.
:::

::: proposition prop:sg-gauss-law (Gauss yasası) {lean="none: the proof needs Gauss's theorem in general, which this library has not stated yet"}
$W$, @thm:gauss-general içindeki gibi bir cisim olsun. $\mathbf{p}_1, \dots, \mathbf{p}_k$, $\partial W$ üzerinde olmayan ve yükleri $q_1, \dots, q_k$ olan noktalar olsun, $\mathbf{E}$ de bunların alanı olsun. O zaman şu eşitlik geçerlidir:
$$ \iint_{\partial W} \mathbf{E} \cdot \mathbf{n} \, dS = 4\pi \sum_{\mathbf{p}_i \in W} q_i . $$ {#eq:sg-gauss-law}
:::

::: proof
İki taraf da yükler üzerinden toplamdır, bu yüzden formülü $\mathbf{p}$ noktasındaki tek bir $q$ yükü için ispatlamak yeterlidir. @ex:sg-radial örneği $\mathbf{p}$ noktasına taşınırsa, alanın diverjansının her $\mathbf{x} \ne \mathbf{p}$ noktasında 0 olduğu görülür.

$\mathbf{p}$, $W$ içinde değilse alan, $W$'yi içeren bir açık küme üzerinde $C^1$ sınıfındandır ve @thm:gauss-general gereğince akı 0'dır. $\mathbf{p}$, $W$ içindeyse, $\partial W$ üzerinde olmadığı için $W$'nin iç kısmındadır. $\varepsilon > 0$ sayısını, $\mathbf{p}$ çevresindeki $\varepsilon$ yarıçaplı kapalı $B$ yuvarı $W$ içinde kalacak kadar küçük seçin. $W'$, $W$'den $B$'nin içi çıkarılmış cisim olsun. Sınırı, $\partial W$ ile $\partial B$ küresinin birleşimidir ve $\partial B$ üzerinde $W'$'nin dış normali $\mathbf{p}$'ye doğrudur. Vektör alanı $W'$ yakınında $C^1$ sınıfındandır, bu yüzden $W'$'den çıkan akı 0'dır:
$$ \iint_{\partial W} \mathbf{E} \cdot \mathbf{n} \, dS - \iint_{\partial B} \mathbf{E} \cdot \frac{\mathbf{x} - \mathbf{p}}{\varepsilon} \, dS = 0 . $$
İkinci integral, yükün çevresindeki bir küreden çıkan akıdır ve @ex:surf-inverse-square gereğince $4\pi q$'dur.
:::

Bu önermeye **Gauss yasası** (Gauss's law) denir. Akı yalnızca içerideki yüklere bağlıdır; yüzeyin biçimine ya da yüklerin konumlarına bağlı değildir. Dışarıdaki bir yük hiçbir katkı yapmaz, çünkü cisme giren her alan çizgisi ondan çıkar da.

Yük, birim hacim başına yük olarak sürekli bir $\rho$ yoğunluğuyla yayılmış olsun. O zaman Gauss yasası $\iint_{\partial W} \mathbf{E} \cdot \mathbf{n} \, dS = 4\pi \iiint_W \rho \, dV$ biçimini alır. $\mathbf{E}$, $C^1$ sınıfındaysa Gauss teoremi sol tarafı $\iiint_W \operatorname{div} \mathbf{E} \, dV$ biçimine getirir. Bu her $W$ kutusu için geçerlidir, bu yüzden @lem:sg-zero-integral şunu verir:
$$ \operatorname{div} \mathbf{E} = 4\pi \rho . $$ {#eq:sg-gauss-law-local}
Bu, yasanın bir noktadaki biçimidir ve Maxwell denklemlerinin ilkidir. Aynısı kütle çekimi için de geçerlidir: $\rho$ yerine kütle yoğunluğu gelir ve kütleler birbirini çektiği için bir eksi işareti eklenir.

## Süreklilik denklemi

Bir akışkanın $\mathbf{x}$ noktasında ve $t$ anında yoğunluğu $\rho(\mathbf{x}, t)$, hız alanı $\mathbf{u}(\mathbf{x}, t)$ olsun. $\rho \mathbf{u}$ vektörü [kütle akısı]{.idx}dır: @sec:surf-flux kısmında gördüğümüz gibi küçük bir yüzeyden birim zamanda geçen kütle $\rho \mathbf{u} \cdot \mathbf{n} \, dS$'dir. @fig:sg-continuity-equation küçük bir kutu için dengeyi gösteriyor.

::: figure fig:sg-continuity-equation {fig=n2-continuity-equation width=0.7}
Kenarları $\Delta x$, $\Delta y$ ve $\Delta z$ olan küçük bir kutu için kütle dengesi, yukarıdan görünüşle. Akışkan sol yüzden $x$ noktasındaki $\rho u_1$ kütle akısıyla girer ve sağ yüzden $x + \Delta x$ noktasındaki $\rho u_1$ kütle akısıyla çıkar. Fark ile yüzün alanının çarpımı $\partial(\rho u_1)/\partial x \, \Delta x \, \Delta y \, \Delta z$ değerine yakındır. Diğer iki yüz çifti, diverjansın diğer iki terimini verir.
:::

Bir $Q$ kutusu sabitleyin. $Q$ içindeki akışkanın $t$ anındaki kütlesi $M(t) = \iiint_Q \rho \, dV$'dir. Kütle yaratılmaz ve yok edilmez, bu yüzden $M$, kütlenin $\partial Q$ üzerinden çıkma hızıyla azalır:
$$ M'(t) = -\iint_{\partial Q} \rho \mathbf{u} \cdot \mathbf{n} \, dS = -\iiint_Q \operatorname{div}(\rho \mathbf{u}) \, dV , $$
burada ikinci eşitlik @thm:gauss-box gereğincedir. $\rho$ ve $\mathbf{u}$, $C^2$ sınıfından olsun. O zaman integral işareti altında türev alabiliriz: @lem:tech-differentiate-under ispatı gereğince $M'(t) = \iiint_Q \partial \rho / \partial t \, dV$ olur; bu ispat üç katlı integral için hiç değiştirilmeden işler. Böylece her $Q$ kutusu için $\iiint_Q \big( \partial \rho / \partial t + \operatorname{div}(\rho \mathbf{u}) \big) dV = 0$ olur ve @lem:sg-zero-integral **süreklilik denklemi**ni (continuity equation) verir:
$$ \frac{\partial \rho}{\partial t} + \operatorname{div}(\rho \mathbf{u}) = 0 . $$ {#eq:sg-continuity}
Akışkan sıkıştırılamıyorsa (su neredeyse sıkıştırılamaz) $\rho$ sabittir ve denklem $\operatorname{div} \mathbf{u} = 0$ olduğunu söyler. Böyle bir akışkanın hız alanı diverjanssızdır ve $\mathbf{u}$'nun her kapalı yüzeyden akısı 0'dır: her bölgeye ne kadar su girerse o kadarı çıkar.

Aynı akıl yürütme korunan her nicelik için geçerlidir: kütle, elektrik yükü, enerji. Yoğunluğu $c$, akısı $\mathbf{J}$ ise $\partial c / \partial t + \operatorname{div} \mathbf{J} = 0$ olur. Böyle bir denklem bir [korunum yasası]{.idx}dır.

## Isı denklemi

$T(\mathbf{x}, t)$, katı bir cisimdeki sıcaklık olsun. Birim hacim başına ısı enerjisi $\kappa T$'dir; burada $\kappa > 0$ sabiti, malzemenin birim hacim başına ısı sığasıdır. Isı sıcaktan soğuğa akar ve Fourier yasasına göre ısının akısı, iletkenlik denen bir $k > 0$ sabitiyle $\mathbf{J} = -k \nabla T$ olur. $\kappa \, \partial T / \partial t + \operatorname{div} \mathbf{J} = 0$ korunum yasası şu hâle gelir:
$$ \kappa \frac{\partial T}{\partial t} = k \operatorname{div} \nabla T = k \, \Delta T , $$ {#eq:sg-heat}
çünkü $\operatorname{div} \nabla T = T_{xx} + T_{yy} + T_{zz}$, @def:harmonic içindeki Laplace operatörüdür. Bu denkleme **ısı denklemi** (heat equation) denir. Zamanla değişmeyen bir sıcaklık için $\Delta T = 0$ olur: bu bir harmonik fonksiyondur. Bu bölümün notlarının anlattığı gibi, Ostrogradsky Gauss teoreminin kendi biçimini bu denklem üzerinde çalışırken buldu.

::: check chk:sg-applications
1. Bir $q$ yükü $[-1, 1]^3$ küpünün merkezinde duruyor. Simetriyi ve Gauss yasasını kullanarak alanının küpün bir yüzünden akısını bulun.
2. Bir akışkanın hız vektörü $\mathbf{u} = (x, y, -2z)$ olsun. Bu akış sabit bir yoğunlukla uyumlu mudur?
:::
