---
title: Normlu uzaylarda türevler ve ters fonksiyon teoremi
source: content/N3-real-analysis/11-banach-derivatives/index.md
source_hash: "7bfdc4ed"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir fonksiyonun bir noktadaki türevi, fonksiyona o noktanın yakınında yaklaşan doğrusal dönüşümdür. N1 bu fikri tek değişkenli fonksiyonlar için kullandı ve aynı sözcükler normlu uzaylar arasındaki dönüşümler için de anlamlıdır. @fig:bder-opening içindeki resim, karmaşık kare alma dönüşümü $z \mapsto z^2$'yi düzlemin bir dönüşümü olarak gösterir. Dönüşüm küçük bir kareyi eğri bir şekle gönderir. Türevi ise kareyi, eğri şekli neredeyse kaplayan bir paralelkenara gönderir. İki şekil, büyüklüğü $|h|^2$ olan bir kalanla birbirinden ayrılır. Bu kalan, karenin $|h|$ büyüklüğüne göre küçüktür.

::: figure fig:bder-opening {fig=n3-bder-opening width=0.8}
$f(x, y) = (x^2 - y^2, 2xy)$ dönüşümü $a = (1, 0.5)$ yakınında. (a) $a$ çevresinde kenarı $0.5$ olan bir kare ve bir ızgara. (b) Karenin $f$ altındaki görüntüsü ve kesik çizgiyle $f(a) + Df(a) h$ paralelkenarı. Burada $Df(a)$ matrisi $\begin{pmatrix} 2 & -1 \\ 1 & 2 \end{pmatrix}$'dir. Karenin bir köşesinde iki görüntü $|h|^2 = 0.125$ kadar ayrılır.
:::

Sonsuz boyutlu bir uzayda doğrusal bir dönüşümün sürekli olması gerekmez. Bu yüzden tanım, sınırlı bir doğrusal dönüşüm ister. Bu koşulla kalkülüsün kuralları geçerli olur: zincir kuralı, çarpım kuralı ve bir ortalama değer eşitsizliği. Eşitlikli ortalama değer teoremi $\mathbb{R}^2$'ye giden dönüşümler için geçersizdir ve bütün ispatlarda eşitsizlik onun yerini alır.

Ana sonuç, Banach uzaylarında ters fonksiyon teoremidir. Bir noktadaki türevi sınırlı bir tersi olan bir $C^1$ dönüşüm, o noktanın yakınında bire bir örtendir ve tersi yine $C^1$'dir. İspat, $f(x) = y$ denklemini Bölüm 8'deki büzülme ilkesiyle çözer. Kapalı fonksiyon teoremi bunun ardından gelir. Onunla birlikte, bir polinomun katsayıları hareket ettiğinde basit bir kökünün pürüzsüz biçimde hareket ettiği de görülür. Bölüm Newton yöntemiyle sona erer. Bu yöntem Banach uzaylarında da karesel yakınsar. Bir program, $-u'' = e^u$, $u(0) = u(1) = 0$ sınır değer problemini bir ızgara üzerinde çözer ve iki çözümünü bulur.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- normlu uzaylar arasındaki bir dönüşümün türevlenebilir olup olmadığına karar vermek ve türevini kalandan hesaplamak;
- sınırlı doğrusal ve çift doğrusal dönüşümlerin, $\int_0^1 f^2$ gibi integrallerin, $f \mapsto g \circ f$ dönüşümünün ve bir operatörün tersi olan $A \mapsto A^{-1}$ dönüşümünün türevini almak;
- Gâteaux türevlerini Fréchet türevlerinden ayırmak ve $0$ noktasında bütün yönlü türevleri olan ama orada sürekli olmayan bir dönüşüm vermek;
- zincir kuralını ve ortalama değer eşitsizliğini uygulamak ve açık bağlantılı bir küme üzerinde türevi sıfır olan bir dönüşümün sabit olduğunu göstermek;
- Banach uzaylarında ters fonksiyon teoremini ve kapalı fonksiyon teoremini büzülme ilkesiyle ispatlamak;
- Newton yönteminin karesel yakınsadığını ispatlamak ve onunla bir ızgara üzerinde bir sınır değer problemi çözmek.

## Ön koşullar

Bölüm 7 ve 8'den normlu ve Banach uzaylarına, sınırlı doğrusal dönüşümlere ve normlarına, $C^1[a, b]$ uzayına, büzülme ilkesine ve Neumann serisine ihtiyacınız var (@def:nsp-normed-space, @def:nsp-bounded-operator, @def:nsp-operator-norm, @thm:nsp-bounded-continuous, @prop:nsp-derivative-limit, @thm:cmap-banach, @prop:cmap-neumann). Bölüm 5 ve 6'dan kompakt kümeler üzerinde düzgün sürekliliğe ve bağlantılı kümelere ihtiyacınız var (@thm:mcont-heine-cantor, @def:mcon-connected). N1'den türeve, küçük o'ya, zincir kuralına, ortalama değer teoremine ve Newton yöntemine ihtiyacınız var (@def:derivative, @def:little-o-at-point, @thm:chain-rule, @thm:mean-value, @thm:newton-quadratic).
