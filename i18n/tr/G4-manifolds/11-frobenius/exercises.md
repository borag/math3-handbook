---
title: Alıştırmalar
source: content/G4-manifolds/11-frobenius/exercises.md
source_hash: "1d469a5c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:frb-contact-forms {level=1}
$\theta = dz - x \, dy + y \, dx$ ve $\theta = dz - \frac{1}{2}(x \, dy - y \, dx)$ için $\theta \wedge d\theta$ ifadesini hesaplayın. Bunlardan hangileri kontak formdur? İkincisinin $z$ ekseni etrafındaki dönmeler altında değişmediğini gösterin.
:::

::: exercise exr:frb-sphere-rank {level=1}
$\mathbb{R}^n \setminus \{0\}$ üzerinde $\mathcal{D}_p = p^\perp$ olsun. Rankını bulun ve @eq:frb-kernel-frame ile $(0, \dots, 0, 1)$ noktasının yakınında bir yerel çatı verin.
:::

::: exercise exr:frb-which-involutive {level=1}
$\mathbb{R}^3$ üzerinde $\ker dz$, $\ker(dz + x \, dx)$ ve $\ker(dz + x \, dy)$ distribüsyonlarından hangileri involütiftir? İnvolütif olanların integral yüzeylerini bulun.
:::

::: exercise exr:frb-graph-frame {level=2}
$h$, $\mathbb{R}^2$ üzerinde pürüzsüz olsun ve $\mathcal{D}$, $z = h(x, y) + c$ yüzeylerinin teğet düzlemlerinden oluşan düzlem alanı olsun.

1. $X = \partial/\partial x + h_x \, \partial/\partial z$ ve $Y = \partial/\partial y + h_y \, \partial/\partial z$ alanlarının $\mathcal{D}$'nin bir çatısı olduğunu ve $[X, Y] = 0$ olduğunu gösterin.
2. $(0, 0, 1)$ yakınındaki $p^\perp$ düzlemlerinin $L_x, L_y$ çatısı değişmeli değildir. Parantezinin neden yine de düzlemlerin içinde kaldığını @thm:frb-integrable-involutive ile açıklayın.
:::

::: exercise exr:frb-radial-planes {level=2}
1. $\mathbb{R}^3 \setminus \{0\}$ üzerinde $x \, \partial/\partial x + y \, \partial/\partial y + z \, \partial/\partial z$ radyal alanına dik olan düzlemlerin involütif olduğunu @prop:frb-form-criterion ile ispatlayın.
2. $\mathbb{R}^3$ üzerinde $-y \, \partial/\partial x + x \, \partial/\partial y + \partial/\partial z$ alanına dik düzlemler involütif midir?
:::

::: exercise exr:frb-steering {level=2}
Direksiyon açısı $\psi$ olan bir arabanın konfigürasyonları $\lvert \psi \rvert < \pi/2$ koşuluyla $(x, y, \varphi, \psi)$ biçimindedir. Aks mesafesi $\ell > 0$ için sürüş ve direksiyon alanları şunlardır:
$$ V = \cos\varphi \, \frac{\partial}{\partial x} + \sin\varphi \, \frac{\partial}{\partial y} + \frac{\tan\psi}{\ell} \frac{\partial}{\partial \varphi} , \qquad S = \frac{\partial}{\partial \psi} . $$
$[V, S]$ ve $[V, [V, S]]$ ifadelerini hesaplayın ve $V$, $S$ ile bu iki parantezin her noktada teğet uzayı gerdiğini gösterin. @thm:frb-chow ne söylüyor?
:::

::: exercise exr:frb-compat-exp {level=2}
$u_x = u$, $u_y = u$ sisteminin @eq:frb-compatibility koşulunu sağladığını gösterin ve $(0, 0, c)$ noktasından geçen çözümü @prop:frb-total-equation yöntemiyle bulun. $u_x = u$, $u_y = 2u$ sistemi uyumlu mudur?
:::

::: exercise exr:frb-rank-two {level=3}
$\mathbb{R}^3$ içinde $0$ yakınındaki involütif bir $\mathcal{D}$ düzlem alanı için @thm:frb-frobenius teoreminin doğrudan bir ispatını verin.

1. @thm:vff-flow-box ile, $\mathcal{D}$ içinde bir $\partial/\partial y^1$ alanı olan koordinatlar ve $\mathcal{D}$ içinde $(a, b) \ne 0$ olan ikinci bir $Y = a \, \partial/\partial y^2 + b \, \partial/\partial y^3$ alanı bulun.
2. $[\partial/\partial y^1, Y]$ ifadesinin $Y$'nin bir katı olduğunu gösterin ve $(a, b)$'nin gerdiği doğrunun $y^1$'e bağlı olmadığı sonucunu çıkarın.
3. $(y^2, y^3)$ düzleminde $y^1 = 0$ üzerinde $a \, \partial/\partial y^2 + b \, \partial/\partial y^3$ alanını düzleştirin ve ispatı tamamlayın.
:::

::: exercise exr:frb-two-forms {level=3}
$\theta^1$ ve $\theta^2$, $M$ üzerinde her noktada bağımsız olan $1$-formlar olsun ve $\mathcal{D} = \ker\theta^1 \cap \ker\theta^2$ olsun. $\mathcal{D}$'nin ancak ve ancak $a = 1, 2$ için $d\theta^a \wedge \theta^1 \wedge \theta^2 = 0$ ise involütif olduğunu ispatlayın. Bunun iki form için @eq:frb-differential-ideal koşulu olduğunu gösterin.
:::

::: exercise exr:frb-leaf-space {level=3}
$\mathcal{D}$, @prop:frb-kronecker-leaves önermesindeki Kronecker distribüsyonu olsun ve $T^2/\mathcal{D}$, bölüm topolojisiyle donatılmış yapraklar kümesi olsun.

1. Rasyonel $\alpha$ için $T^2/\mathcal{D}$ uzayının bir çembere homeomorf olduğunu gösterin.
2. İrrasyonel $\alpha$ için $T^2/\mathcal{D}$ uzayının tek açık kümelerinin boş küme ve bütün uzay olduğunu gösterin.
3. İrrasyonel $\alpha$ için $T^2$ üzerinde her yaprakta sabit olan, sabit fonksiyonlardan başka pürüzsüz bir fonksiyon bulunmadığını gösterin.
:::

::: exercise exr:frb-frobenius1877 {level=4 source=frobenius1877}
Frobenius, Pfaff problemini ele aldı: bir $1$-formu mümkün olduğunca az fonksiyonla yazmak [@frobenius1877].

1. $g \ne 0$ olmak üzere $\theta = g \, dh$ ise $\theta \wedge d\theta = 0$ olduğunu gösterin.
2. Tersine, $\theta$'nın sıfırı olmasın ve $\theta \wedge d\theta = 0$ olsun. Her noktanın yakınında, $\ker\theta$'nın bir düz haritasıyla $\theta = g \, dh$ olduğunu gösterin.
3. $dz - y \, dx$ formunun hiçbir noktanın yakınında $g \, dh$ biçiminde olmadığını ama $dh_1 - h_2 \, dh_3$ biçiminde olduğunu gösterin.
:::

::: exercise exr:frb-deahna1840 {level=4 source=deahna1840}
Deahna, uygun koşulları sağlayan bir Pfaff denkleminin integral manifoldlarının olduğunu ilk ispatlayan kişidir [@deahna1840]. $\mathbb{R}^3$ içinde $a \, dx + b \, dy + c \, dz = 0$ denkleminin, bir integrasyon çarpanı olduğunda integral yüzeylerinin bulunduğu biliniyordu.

1. $\theta = a \, dx + b \, dy + c \, dz$ için $\theta \wedge d\theta = 0$ koşulunun, $F = (a, b, c)$ ile $F \cdot \operatorname{curl} F = 0$ dediğini gösterin.
2. $\theta = yz \, dx + 2xz \, dy + 3xy \, dz$ için bu koşulu kontrol edin ve $xyz \ne 0$ olan yerde $\mu\theta$ tam olacak şekilde bir $\mu$ fonksiyonu bulun. İntegral yüzeyler nelerdir?
3. Sıfırı olmayan ve $\theta \wedge d\theta = 0$ olan bir $\theta$'nın her noktanın yakınında bir integrasyon çarpanı olduğunu @exr:frb-frobenius1877 ile gösterin.
:::

::: exercise exr:frb-reeb1952 {level=4 source=reeb1952}
Reeb, kompakt bir yaprağın yakınındaki yaprakları inceledi [@reeb1952]. Reeb'in kararlılık teoremi şunu söyler: temel grubu sonlu olan kompakt bir yaprağın, kompakt yaprakların birleşimi olan bir komşuluğu vardır.

1. Dolu simidin Reeb yapraklanmasında, her iç yaprağın açık diskin birebir bir daldırmasının görüntüsü olduğunu ve yaprağın kapanışının sınır simidini içerdiğini gösterin.
2. Yapraklara transversal olan $x \in [0, 1]$, $y = 0$, $z = 0$ yayını alın. $(x_0, 0, 0)$ noktasından başlayarak bir yaprağı simidin etrafında bir kez izleyin ve yaprağın yayı bir sonraki kez nerede kestiğini bulun.
3. Simit yaprağının kararlılık teoremiyle neden çelişmediğini açıklayın.
:::

::: exercise exr:frb-chow1939 {level=4 source=chow1939}
Chow, @thm:frb-chow teoremini doğrusal kısmi diferansiyel denklem sistemleri için ispatladı [@chow1939]. Kontak düzlemleri için bunu elle ispatlayın.

1. Her $(a, b, c)$ noktasına, $(0, 0, 0)$ noktasından çıkan ve $\ker(dz - y \, dx)$'e teğet olan bir eğriyle ulaşıldığını gösterin. Gölge olarak $(0, 0)$ noktasından $(a, b)$ noktasına giden doğru parçasını ve uygun alanlı bir döngüyü kullanın.
2. İnvolütif bir $\mathcal{D}$ için, $p$ noktasından $\mathcal{D}$'ye teğet eğrilerle ulaşılan noktaların $p$'den geçen yaprağın içinde kaldığını gösterin.
3. $\mathbb{R}^3$ üzerinde rankı $2$ olan, ne involütif ne de her noktada parantez üreten bir distribüsyon bulun.
:::

::: exercise exr:frb-compute-surface {level=2 compute=true}
`examples/G4/frobenius` paketindeki `SolveXY` ve `SolveYX` fonksiyonlarını kullanın.

1. $u_x = yu$, $u_y = xu$, $u(0, 0) = 1$ için iki sırayı, $[-1, 1]^2$ içindeki $(a, b)$ noktalarından oluşan bir ızgarada $e^{ab}$ ile karşılaştırın. Hata adım sayısıyla nasıl değişiyor?
2. $z_x = y$, $z_y = 0$ kontak düzlemleri için iki sıranın $(a, b)$ noktasındaki farkını tablo hâlinde yazın ve $ab$ ile karşılaştırın.
3. Uyumlu olmayan $u_x = u$, $u_y = x$ için küçük $a$ ve $b$ değerlerinde iki sıranın $(a, b)$ noktasındaki farkını hesaplayın. `SolveXY` eksi `SolveYX` değerinin, daha yüksek mertebeden terimler farkıyla, $-ab$ çarpı $0$ noktasındaki $f_y + f_u g - g_x - g_u f$ kusuru olduğunu gösterin ve aynı kuralı madde 2'de kontrol edin.
:::

::: exercise exr:frb-lean {level=2 lean=true}
$[U, [V, W]] = [[U, V], W] + [V, [U, W]]$ biçimindeki Jacobi özdeşliği @eq:vff-jacobi, $U$ ile parantez almanın parantezin bir türetmesi olduğunu söyler. Mathlib'de bu, bir normlu uzayda $E \to E$ alanları için `VectorField.leibniz_identity_lieBracket` ile verilir. Aşağıdaki ifadeyi, `VectorField` ad alanını açan bir dosyada bunu kullanarak ispatlayın.

```lean
example {E : Type*} [NormedAddCommGroup E] [NormedSpace ℝ E] {U V W : E → E} {x : E}
    (hU : ContDiffAt ℝ 2 U x) (hV : ContDiffAt ℝ 2 V x) (hW : ContDiffAt ℝ 2 W x) :
    lieBracket ℝ U (lieBracket ℝ V W) x =
      lieBracket ℝ (lieBracket ℝ U V) W x + lieBracket ℝ V (lieBracket ℝ U W) x := by
  sorry
```
:::

::: lean exr:frb-lean
:::
