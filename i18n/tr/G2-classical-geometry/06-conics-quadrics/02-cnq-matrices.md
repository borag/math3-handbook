---
title: Konikler ikinci dereceden denklemler olarak
source: content/G2-classical-geometry/06-conics-quadrics/02-cnq-matrices.md
source_hash: "93d78a90"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:cnq-conics içindeki her konik, ikinci dereceden bir polinomun sıfır kümesidir, örneğin $x^2/a^2 + y^2/b^2 - 1$. Şimdi polinomdan başlıyoruz. $x = (x_1, x_2)$ için ikinci dereceden gerçek bir polinom şu biçimdedir:
$$ q(x) = a_{11} x_1^2 + 2 a_{12} x_1 x_2 + a_{22} x_2^2 + 2 b_1 x_1 + 2 b_2 x_2 + c = x^{\mathsf T} A x + 2 b^{\mathsf T} x + c , $$
burada $A = (a_{ij}) \ne 0$ simetrik bir matristir, $b = (b_1, b_2)$ bir vektördür ve $c$ bir sayıdır. $2$ çarpanları aşağıdaki formülleri kısaltır. İkinci dereceden kısım olan $x^{\mathsf T} A x$, @def:quadratic-form anlamında bir [[quadratic-form|kuadratik formdur]].

Bu bölümde bir konik, sıfırdan farklı bir çarpan farkıyla böyle bir $q$ polinomudur: $q$ ve $\lambda q$ aynı koniği verir. $Z(q) = \{x \in \mathbb{R}^2 : q(x) = 0\}$ kümesi, koniğin noktalarının kümesidir. İki koniğin nokta kümesi aynı olabilir. $x_1^2 + x_2^2 + 1$ ve $x_1^2 + 1$ polinomlarının ikisinin de nokta kümesi boştur, ama bunlar farklı koniklerdir. $\mathbb{C}$ üzerinde nokta kümeleri farklıdır.

## Koniğin matrisi

$x$ noktasına üçüncü bir koordinat olarak $1$ ekleyin ve @sec:graphics içindeki afin matrislerde olduğu gibi $\hat x = (x_1, x_2, 1)$ yazın.

::: definition def:cnq-conic-matrix (Koniğin matrisi)
$q(x) = x^{\mathsf T} A x + 2 b^{\mathsf T} x + c$ koniği için şu simetrik $3 \times 3$ matrise **koniğin matrisi** (matrix of a conic) denir:
$$ \hat A = \begin{pmatrix} A & b \\ b^{\mathsf T} & c \end{pmatrix} = \begin{pmatrix} a_{11} & a_{12} & b_1 \\ a_{12} & a_{22} & b_2 \\ b_1 & b_2 & c \end{pmatrix} . $$
:::

$q(x) = \hat x^{\mathsf T} \hat A \hat x$ olduğunu çarpımı açarak kontrol edin. Yani $q$, $\hat A$ matrisinin $\mathbb{R}^3$ üzerindeki kuadratik formunun $x_3 = 1$ düzlemine kısıtlamasıdır. Bölüm 9 formun tamamını kullanır ve @def:pmap-projective-conic içindeki projektif konikleri elde eder.

::: example ex:cnq-matrix (Bir matris)
$q = x^2 - xy - 2y^2 + x + 4y - 2$ koniği için
$$ A = \begin{pmatrix} 1 & -1/2 \\ -1/2 & -2 \end{pmatrix} , \qquad \hat A = \begin{pmatrix} 1 & -1/2 & 1/2 \\ -1/2 & -2 & 2 \\ 1/2 & 2 & -2 \end{pmatrix} . $$
Burada $\det A = -9/4$ ve $\det \hat A = 0$ olur. Gerçekten $q = (x - 2y + 2)(x + y - 1)$ olduğundan $Z(q)$, $(0, 1)$ noktasında birbirini kesen iki doğrudan oluşur. $(0, 1, 1)$ vektörü $\hat A$ matrisinin sıfır uzayındadır.
:::

## Koordinat değişimleri

$x = M x' + t$, tersinir bir $M$ matrisiyle verilen bir afin dönüşüm olsun. $1$ eklenmiş koordinatlarda bu dönüşüm, şu $\hat M$ ile $\hat x = \hat M \hat x'$ olur:
$$ \hat M = \begin{pmatrix} M & t \\ 0 & 1 \end{pmatrix} . $$
Böylece $q(M x' + t) = \hat x'^{\mathsf T} (\hat M^{\mathsf T} \hat A \hat M) \hat x'$ olur. Yeni koordinatlarda koniğin matrisi şudur:
$$ \hat A' = \hat M^{\mathsf T} \hat A \hat M , \qquad \text{ve ikinci dereceden kısım} \qquad A' = M^{\mathsf T} A M . $$ {#eq:cnq-change}
Yeni matrisler eskilerine kongrüenttir (@def:form-congruent). Sylvester'in eylemsizlik yasasına (@thm:form-sylvester) göre $A'$ matrisinin imzası $A$ matrisinin imzasıdır ve $\hat A'$ matrisinin imzası $\hat A$ matrisinin imzasıdır. Determinantlar pozitif bir çarpanla değişir: $\det \hat A' = (\det M)^2 \det \hat A$ ve $\det A' = (\det M)^2 \det A$. $q$ yerine $\lambda q$ almak determinantları $\lambda^3$ ve $\lambda^2$ ile çarpar. $\lambda < 0$ ise bu, her imzanın iki sayısının yerini değiştirir.

$x = x' + t$ ötelemesi doğrusal kısmı $A t + b$ yapar ve sabiti $q(t)$ yapar. $A$ tersinir ise $t = -A^{-1} b$ noktası doğrusal kısmı yok eder. Bu nokta koniğin merkezidir ve $q(t + x') = x'^{\mathsf T} A x' + q(t)$ olur. $\det A = 0$ ise merkez olmayabilir: $x_1^2 - x_2$ parabolünün merkezi yoktur.

## Dejenere konikler

::: definition def:cnq-degenerate (Dejenere konik)
Karmaşık katsayılı, birinci dereceden iki $\ell_1$, $\ell_2$ polinomu için $q = \ell_1 \ell_2$ ise $q$ koniğine **dejenere konik** (degenerate conic) denir. Aksi hâlde $q$ dejenere olmayan bir koniktir.
:::

Dejenere konikler arasında birbirini kesen iki doğru $x^2 - y^2 = (x - y)(x + y)$, iki paralel doğru $x^2 - 1$ ve çift doğru $x^2$ vardır. Bunlara tek gerçek noktası $0$ olan $x^2 + y^2 = (x + iy)(x - iy)$ ve gerçek noktası olmayan $x^2 + 1 = (x + i)(x - i)$ de bunlar arasındadır.

::: proposition prop:cnq-degenerate-det (Dejenere konikler ve determinant)
Bir $q$ koniği ancak ve ancak $\det \hat A = 0$ ise dejeneredir.
:::

::: proof
$q = \ell_1 \ell_2$ olsun ve $\ell_k(x) = u_k^{\mathsf T} \hat x$ olacak şekilde $u_k \in \mathbb{C}^3$ vektörleri alalım. O zaman
$$ q(x) = \hat x^{\mathsf T} u_1 u_2^{\mathsf T} \hat x = \hat x^{\mathsf T} \tfrac12 (u_1 u_2^{\mathsf T} + u_2 u_1^{\mathsf T}) \hat x . $$
$q$ polinomunu bu biçimde veren simetrik matris $\hat A$ matrisidir, çünkü $\hat A$ matrisinin elemanları $q$ polinomunun katsayılarıdır. Dolayısıyla $\hat A = \frac12 (u_1 u_2^{\mathsf T} + u_2 u_1^{\mathsf T})$ matrisinin rankı en çok $2$'dir ve $\det \hat A = 0$ olur.

Tersine, sıfırdan farklı bir gerçek $w$ vektörü için $\hat A w = 0$ olsun. $w_3 \ne 0$ ise $w$ vektörünü $w = (p, 1)$ olacak biçimde ölçekleyin ve $x = p + x'$ ötelemesini kullanın. Bu ötelemenin $\hat M$ matrisinin son sütunu $w$ olduğundan, $\hat A' = \hat M^{\mathsf T} \hat A \hat M$ matrisinin son sütunu $\hat M^{\mathsf T} \hat A w = 0$ olur. Buradan $q(p + x') = x'^{\mathsf T} A x'$ bulunur; bu, $\alpha x_1'^2 + 2 \beta x_1' x_2' + \gamma x_2'^2$ biçiminde bir kuadratik formdur. $\alpha \ne 0$ ise bu form $\alpha (x_1' - r_1 x_2')(x_1' - r_2 x_2')$ olur; burada $r_1$, $r_2$, $\alpha r^2 + 2 \beta r + \gamma$ polinomunun karmaşık kökleridir. $\alpha = 0$ ise form $x_2' (2 \beta x_1' + \gamma x_2')$ olur.

$w_3 = 0$ ise $w = (v, 0)$ olur; burada $v \ne 0$, $A v = 0$ ve $b^{\mathsf T} v = 0$ sağlanır. İkinci sütunu $v$ olan tersinir bir $M$ seçin ve $x = M x'$ dönüşümünü kullanın. Şimdi $\hat A'$ matrisinin ikinci satırı ve sütunu sıfırdır, dolayısıyla $q$, $x_2'$ değişkenine bağlı değildir. Bu, tek değişkenli bir $\alpha x_1'^2 + 2 \beta x_1' + \gamma$ polinomudur ve $A' \ne 0$ olduğundan $\alpha \ne 0$ olur. $\mathbb{C}$ üzerinde bu polinom $\alpha (x_1' - r_1)(x_1' - r_2)$ biçimindedir. Her iki durumda da $q$, birinci dereceden iki çarpanın çarpımıdır ve koordinat değişimi bunu korur.
:::

İspat daha fazlasını gösterir. İlk durumda, diskriminant $\beta^2 - \alpha\gamma$ pozitif, sıfır ya da negatif olduğuna göre $Z(q)$, $p$ noktasından geçen iki gerçek doğru, $p$ noktasından geçen tek bir doğru ya da yalnızca $p$ noktasıdır. İkinci durumda $Z(q)$ iki paralel doğru, tek bir doğru ya da boş kümedir. Yani dejenere bir koniğin gerçek noktaları en çok iki gerçek doğru üzerindedir.

::: check chk:cnq-matrices
1. $2xy - 4x + 6y - 1$ koniğinin $\hat A$ matrisini yazın.
2. $x^2 + 4xy + 4y^2 - 1$ koniği dejenere midir? Noktalarını betimleyin.
3. Bir öteleme $x$ noktasını $x + t$ noktasına gönderir. $\det \hat A$ nasıl değişir?
:::
