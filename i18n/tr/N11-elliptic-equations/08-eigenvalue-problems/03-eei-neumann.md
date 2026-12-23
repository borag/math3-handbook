---
title: "Neumann özdeğerleri"
source: content/N11-elliptic-equations/08-eigenvalue-problems/03-eei-neumann.md
source_hash: "277d5260"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Serbest bir sınır

Zarın kenarı serbestçe hareket etsin ya da ısıtılmış bir odanın duvarlarını yalıtın. O zaman sınır koşulu $\partial_\nu u = 0$'dır. Zayıf biçimde, @def:ewk-neumann tanımındaki gibi, bu koşul görünmez: yalnızca daha çok test fonksiyonu alırız. $U$ bağlantılı bir Lipschitz bölgesi olsun. $H^1(U)$'da şunu sağlayan bir $u \ne 0$ fonksiyonu varsa $\mu$ sayısı, $U$'da $-\Delta$'nın bir **Neumann özdeğeri**dir (Neumann eigenvalue):
$$ \int_U \nabla u \cdot \nabla v \, dx = \mu \int_U u v \, dx \qquad \text{şunların hepsi için: } v \in H^1(U) . $$ {#eq:eei-neumann-weak}
Sabit fonksiyonlar bunu $\mu = 0$ ile sağlar.

::: proposition prop:eei-neumann (Neumann özdeğerleri)
$U$ bağlantılı bir Lipschitz bölgesi olsun.

1. Neumann özdeğerleri, $\mu_k \to \infty$ olan bir $0 = \mu_1 < \mu_2 \le \mu_3 \le \cdots$ dizisi oluşturur ve bu dizide her biri, özuzayının sonlu boyutu kaçsa o kadar kez yer alır. $\mu_k$'ler için, $L^2(U)$'nun tam bir ortonormal sistemini oluşturan $\psi_k$ özfonksiyonları vardır ve
$$ \mu_k = \min_{\dim E = k} \ \max_{u \in E, \, u \ne 0} \frac{\lVert \nabla u \rVert^2}{\lVert u \rVert^2} , $$ {#eq:eei-neumann-minmax}
burada $E$, $H^1(U)$'nun $k$ boyutlu alt uzaylarını dolaşır.
2. Bütün $k$'ler için $\mu_k \le \lambda_k$'dir; burada $\lambda_k$'ler Dirichlet özdeğerleridir.
3. Ortalaması $u_U$ olan bütün $u \in H^1(U)$ için
$$ \lVert u - u_U \rVert \le \frac{1}{\sqrt{\mu_2}} \, \lVert \nabla u \rVert , $$ {#eq:eei-best-constant}
ve daha küçük hiçbir sabit olanaklı değildir.
:::

İspat @exr:eei-neumann-proof alıştırmasıdır. @thm:eei-spectrum ispatını $\int \nabla u \cdot \nabla v + \int uv$ biçimi için yineler. Bölge bir Lipschitz bölgesi olmalıdır, çünkü $H^1(U)$'nun $L^2(U)$'ya kompakt gömülmesine ihtiyacımız vardır ve çok sayıda küçük odası olan bir bölge bunu yitirebilir.

Demek ki $p = 2$ için Poincaré-Wirtinger eşitsizliğindeki (@thm:esm-poincare-wirtinger) en iyi sabit $\mu_2^{-1/2}$'dir. $U = (0, \pi)$ için, @ex:esm-wirtinger örneğinin bulduğu gibi, $\cos x$ özfonksiyonuyla $\mu_2 = 1$'dir.

$\mu_2$ sayısının ısıtılmış bir odada bir anlamı vardır. $v$ sıcaklığı, yalıtılmış duvarlarla $v_t = \Delta v$'yi sağlar. $\sum_k c_k \psi_k$ başlangıç değeri için sıcaklık şudur:
$$ v(x, t) = \sum_k c_k \, e^{-\mu_k t} \, \psi_k(x) . $$
Birinci terim, değişmeyen ortalama sıcaklıktır. Geri kalanın normu en çok, $t = 0$'daki normunun $e^{-\mu_2 t}$ katıdır. Genişliği $w$ olan dar bir koridorla bağlı iki odada @ex:esm-dumbbell, $\mu_2 < 2w$ olduğunu gösterir. Isı odadan odaya istediğimiz ölçüde yavaş gider.

## Daha büyük odalar daha hızlı olabilir

Dirichlet özdeğerleri için daha küçük bir bölgenin tonları daha tizdir. Birçok okur burada da aynısını bekler.

::: example ex:eei-rectangles (Bir karenin içinde bir dikdörtgen)
$(0, l) \times (0, h)$ dikdörtgeninin özfonksiyonları $\cos \frac{j \pi x}{l} \cos \frac{k \pi y}{h}$, Neumann özdeğerleri şunlardır:
$$ \pi^2 \Big( \frac{j^2}{l^2} + \frac{k^2}{h^2} \Big) , \qquad j, k = 0, 1, 2, \dots $$ {#eq:eei-rectangle}
(@exr:eei-neumann-rectangle). Demek ki $\mu_2 = \pi^2 / \max(l, h)^2$'dir: yalnızca uzun kenar önemlidir. Birim kare için $\mu_2 = \pi^2 = 9.870$'tir. Kenarları $1.3$ ve $0.1$ olan, $45$ derece döndürülmüş bir dikdörtgen bu kareye sığar, çünkü $\frac{1.3 + 0.1}{\sqrt2} = 0.990 < 1$'dir. Onun için $\mu_2 = \frac{\pi^2}{1.69} = 5.840$'tır. Daha küçük kümenin özdeğeri *daha küçüktür* (@fig:eei-neumann).
:::

::: figure fig:eei-neumann {fig=n11-eei-neumann width=0.95}
(a) Birim kare, kenarları $1.3$ ve $0.1$ olan döndürülmüş bir dikdörtgen içerir. Çizgiler, dikdörtgenin ikinci Neumann özfonksiyonunun düzey eğrileridir. (b) İki kümenin ilk beş özdeğeri; kare için noktalar, dikdörtgen için halkalar. $2$. sırada daha büyük kümenin değeri daha büyüktür: $5.840$'a karşı $9.870$.
:::

::: pitfall pit:eei-neumann-monotone (Sıfırla genişletme)
Bölge monotonluğunun ispatı bir deneme fonksiyonunu $0$ ile genişletir. $H^1(\tilde U)$'nun sınırda $0$ olmayan bir fonksiyonunun bu adımdan sonra bir sıçraması vardır ve artık $H^1(U)$'da değildir. Demek ki @cor:eei-monotone sonucunun 3. maddesinin ispatı @eq:eei-neumann-minmax için bozulur ve @ex:eei-rectangles gereğince iddiası yanlıştır.
:::

::: check chk:eei-neumann
1. Bağlantılı bir bölge için neden $\mu_2 > 0$'dır? İki ayrık diskin birleşimi için $\mu_2$ nedir?
2. $k \ge 2$ olan bir $\psi_k$ özfonksiyonunun ortalamasının $0$ olduğunu gösterin.
3. $a < 1$ olan $(0, a)^2$ karesi birim karenin içindedir. $\mu_2$'leri karşılaştırın. Bu, @ex:eei-rectangles ile çelişir mi?
4. @prop:eei-neumann önermesinin 2. maddesini iki min-max formülünden gösterin.
:::
