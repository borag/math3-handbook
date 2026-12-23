---
title: "Titreşen bir tel"
source: content/N7-functional-analysis/10-compact-spectral-theorem/01-cst-examples.md
source_hash: "8611e023"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Uzunluğu $1$ olan bir tel iki ucundan sabitlenmiştir. Bir mod, $u(x) \cos(\omega t)$ gibi, $u(x)$ biçimini koruyan ve yalnızca büyüklüğünü değiştiren bir harekettir. Dalga denklemi gereğince biçim,
$$ -u'' = \lambda u , \qquad u(0) = u(1) = 0 , $$
problemini çözer; burada, uygun birimlerde, $\lambda = \omega^2$'dir. $0$'dan başka çözümler, $n = 1, 2, \ldots$ için $\lambda = n^2 \pi^2$ ile $\sin(n \pi x)$'in katlarıdır. Bunlar @fig:cst-opening içindeki resmin modlarıdır.

## Bir integral denklemi olarak tel

Bölüm 3'ün $K$ operatörü, $L^2[0, 1]$ üzerinde çekirdeği $\min(x, y) - x y$ olan integral operatörüdür. Sürekli bir $f$ için $K f$ fonksiyonu, $u(0) = u(1) = 0$ ile $-u'' = f$ denkleminin çözümüdür (@sec:bop-examples). Demek ki $K$ diferansiyel operatörün tersini alır ve telin özdeğer problemi $K$ için bir özdeğer problemi olur.

::: proposition prop:cst-string (Tel ve $K$ operatörü)
$\lambda \in \mathbb{C}$ ve $u$, $[0, 1]$ üzerinde sürekli bir fonksiyon olsun. $u$, ancak ve ancak $u = \lambda K u$ ise iki kez sürekli türevlenebilirdir ve $-u'' = \lambda u$ ile $u(0) = u(1) = 0$ koşullarını sağlar.
:::

::: proof
$u$'nun problemi çözdüğünü varsayın. $f = \lambda u$ fonksiyonu süreklidir ve $u$ da $K f$ de $w(0) = w(1) = 0$ ile $-w'' = f$ denklemini çözer. Bunların $d$ farkı için $d'' = 0$'dır, dolayısıyla $d$ doğrusaldır ve $0$ ile $1$'de sıfırdır. Demek ki $u = K f = \lambda K u$ olur. Tersine, $u = \lambda K u$ olsun. O zaman $\lambda u$ sürekli olmak üzere $u = K(\lambda u)$'dur, dolayısıyla $u$ iki kez sürekli türevlenebilirdir, $-u'' = \lambda u$ ve $u(0) = u(1) = 0$ olur.
:::

::: lean prop:cst-string
:::

$\lambda \ne 0$ için $u = \lambda K u$ eşitliği, $\mu = 1/\lambda$ ile $K u = \mu u$ olduğunu söyler. Kısım 9.6, $K$'nin bütün özdeğerlerini bu yolla buldu: $\mu_n = 1/(n^2 \pi^2)$'dir ve $\mu_n$'nin özuzayı $\sin(n \pi x)$ ile gerilir. @fig:cst-eigenvalues içindeki resim bunları gerçek doğru üzerinde gösteriyor. Pozitiftirler, azalırlar ve $0$'a yakınsarlar; $0$, $\sigma(K)$'nin içindedir, ama bir özdeğer değildir.

::: figure fig:cst-eigenvalues {fig=n7-cst-eigenvalues width=0.8}
$K$'nin $\mu_n = 1/(n^2 \pi^2)$ özdeğerleri, $n = 1, \dots, 12$ için, gerçek doğru üzerinde noktalar olarak. İlk üçü etiketlenmiştir.
:::

## Matrisler ve plan

Gerçek simetrik bir $n \times n$ $A$ matrisi için, $\alpha_1, \dots, \alpha_n$ gerçek özdeğerleriyle, özvektörlerden oluşan ortonormal bir $v_1, \dots, v_n$ tabanı vardır. Bu, A1'in [[spectral-decomposition|simetrik matrisler için spektral teoremidir]] (@thm:spectral-real). Matris bu tabanda köşegendir:
$$ A x = \sum_{k=1}^{n} \alpha_k \langle v_k, x \rangle \, v_k . $$
A2 bunu normal operatörlere genişletir (@thm:spec-complex). İspatlar boyutu kullanır: karakteristik polinomun bir kökü vardır ya da $\langle x, A x \rangle$'in kompakt birim küre üzerinde bir maksimumu vardır.

$K$ için aynı formül şöyle olurdu:
$$ K f = \sum_{n=1}^{\infty} \frac{1}{n^2 \pi^2} \, \langle e_n, f \rangle \, e_n , \qquad e_n(x) = \sqrt2 \sin(n \pi x) . $$ {#eq:cst-string-expansion}
$f = 1$ için $\langle e_n, 1 \rangle = \sqrt2 \big( 1 - (-1)^n \big) / (n \pi)$ katsayıları çift $n$ için sıfırdır ve $K 1 = \frac12 x (1 - x)$, $-u'' = 1$ denklemini çözer. Demek ki formül şunu öne sürer:
$$ \frac{x (1 - x)}{2} = \frac{4}{\pi^3} \Big( \sin \pi x + \frac{\sin 3 \pi x}{27} + \frac{\sin 5 \pi x}{125} + \cdots \Big) . $$
$x = \frac12$'de bu, doğru olan $1 - \frac{1}{27} + \frac{1}{125} - \cdots = \frac{\pi^3}{32}$ toplamıdır. Kısım 10.2, @eq:cst-string-expansion eşitliğini her $f$ için ve her kompakt öz-eşlenik operatör için ispatlar.

Sonsuz boyutun iki bedeli vardır. Birim küre kompakt değildir, dolayısıyla $\langle x, T x \rangle$ supremumuna ulaşmayabilir ve bunun yerini operatörün kompaktlığı almak zorundadır. Ayrıca, $V$ ve $M$'nin gösterdiği gibi (Kısım 8.1), bir operatörün hiç özdeğeri olmayabilir. Kısım 10.2 ile 10.4 arası teoremi ve sonuçlarını ispatlar, Kısım 10.5 ile 10.8 arası bunları integral operatörlerine ve N4'e uygular.

::: check chk:cst-examples
1. $u(0) = 0$ ve $u'(1) = 0$ ile $-u'' = \lambda u$ denkleminin bir $u \ne 0$ çözümünün olduğu bütün $\lambda$'ları bulun ve çözümleri verin.
2. $u(x) = \sin(\pi x) + \sin(2 \pi x)$, $K$'nin bir özvektörü müdür? @prop:cst-string önermesini kullanın.
3. $K 1$ serisinin $x = \frac12$'deki ilk terimi $4/\pi^3$'tür. $\frac18$'e uzaklığı nedir ve neden ondan büyüktür?
:::
