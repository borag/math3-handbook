---
title: "Dikdörtgenler"
source: content/N9-partial-differential-equations/07-separation-eigenfunctions/02-psv-rectangles.md
source_hash: "5b360aa2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Sinüslerin çarpımları

$Q = (0, a_1) \times \dots \times (0, a_n)$, $\mathbb{R}^n$'de bir kutu olsun. $-X_i'' = \lambda_i X_i$ ve $\lambda = \lambda_1 + \dots + \lambda_n$ ise $X_1(x_1) \cdots X_n(x_n)$ çarpımı $-\Delta u = \lambda u$ denklemini çözer. Yan yüzlerde $0$ değeriyle bu, $m_i \ge 1$ tam sayılarıyla $m = (m_1, \dots, m_n)$ için şunu verir:
$$ s_m(x) = \prod_{i=1}^n \sin \frac{m_i \pi x_i}{a_i} , \qquad \lambda_m = \pi^2 \sum_{i=1}^n \frac{m_i^2}{a_i^2} . $$ {#eq:psv-box}
Bunlardan yeterince var mıdır? @sec:psv-weyl kısmı kosinüsleri de gerektirir, dolayısıyla biraz daha fazlasını ispatlıyoruz. Her değişkende iki listeden birini seçeriz: $m_i \ge 1$ olan bütün $\sin \frac{m_i \pi x_i}{a_i}$'ler ya da $m_i \ge 0$ olan bütün $\cos \frac{m_i \pi x_i}{a_i}$'ler.

::: proposition prop:psv-rectangle (Bir kutu üzerinde çarpımlar) {lean="none: Mathlib has no completeness of products of sine functions in L2 of a box"}
Her $x_i$ değişkeni için iki listeden birini seçin. Her listeden bir fonksiyon alınarak kurulan çarpımlar $L^2(Q)$'da ortogonaldir ve hiçbiri $0$ değildir. $f \in L^2(Q)$ bunların hepsine ortogonal ise hemen her yerde $f = 0$'dır. Demek ki normlarına bölündükten sonra $L^2(Q)$'nun bir tam ortonormal sistemini oluştururlar. Her çarpım, @eq:psv-box eşitliğindeki $\lambda_m$ ile $-\Delta u = \lambda_m u$ denklemini sağlar.
:::

::: proof
Bu fonksiyonlardan ikisinin çarpımının integrali, $(0, a_i)$ aralıkları üzerindeki $n$ integralin çarpımıdır. Orada farklı sinüsler ortogonaldir, farklı kosinüsler de öyledir.

*Bir değişken.* $f \in L^2(0, a)$ bütün sinüslere ortogonal olsun. $f$'nin $(-a, a)$ aralığına, tek fonksiyon olacak biçimde genişletilmiş hâli, tek fonksiyon olduğu için bütün kosinüslere, varsayım gereğince de bütün sinüslere ortogonaldir. Demek ki bütün Fourier katsayıları $0$'dır ve $[-\pi, \pi]$'den $[-a, a]$'ya ölçeklenen @thm:hilb-trig-complete gereğince hemen her yerde $f = 0$'dır. Kosinüsler için çift fonksiyon olacak biçimde genişletin.

*$n - 1$ değişkenden $n$ değişkene.* $x = (x', x_n)$ yazın. $f$ bütün $p(x') q(x_n)$ çarpımlarına ortogonal olsun. Her $p$ için $F_p(x_n) = \int f(x', x_n) p(x') \, dx'$ olsun. Fubini teoremi ve Cauchy-Schwarz eşitsizliği gereğince $F_p$ hemen her $x_n$ için tanımlıdır ve $L^2(0, a_n)$'dedir. Bütün $q$'lara ortogonaldir, dolayısıyla bir değişkenli durum gereğince hemen her yerde $F_p = 0$'dır. Yalnızca sayılabilir çoklukta $p$ vardır. Demek ki hemen her $x_n$ için bütün $F_p(x_n)$ sayıları $0$'dır ve $f(\cdot, x_n)$'nin karesi integrallenebilirdir. $n - 1$ değişkenli durum gereğince hemen her yerde $f(\cdot, x_n) = 0$'dır. Buradan $Q$ üzerinde hemen her yerde $f = 0$'dır.
:::

Bütün değişkenlerde sinüs alınırsa her çarpım $\partial Q$ üzerinde sıfırdır. Bütün değişkenlerde kosinüs alınırsa her yan yüzde normal yönündeki türev $0$'dır.

::: example ex:psv-square (Kare biçiminde zar)
$Q = (0, \pi)^2$ olsun. Özdeğerler $m^2 + k^2$'dir; sırayla $2, 5, 5, 8, 10, 10, 13, 13, \dots$. $5$ değeri çift katlıdır: $\sin x \sin 2y$ ve $\sin 2x \sin y$ birer çözümdür, bunların her bileşimi de öyledir. $\sin 2x = 2 \sin x \cos x$ olduğundan şu geçerlidir:
$$ \cos\alpha \, \sin x \sin 2y + \sin\alpha \, \sin 2x \sin y = 2 \sin x \sin y \, ( \cos\alpha \cos y + \sin\alpha \cos x ) . $$ {#eq:psv-five}
İlk iki çarpan içeride pozitiftir. Demek ki zar, $\cos\alpha \cos y = -\sin\alpha \cos x$ olan yerde durur. Bu, $\alpha = 0$ için $y = \frac\pi2$ doğrusu, $\alpha = \frac\pi4$ için $x + y = \pi$ köşegeni, $\alpha = \frac{3\pi}{4}$ için $y = x$ köşegeni, başka açılar için ise bir eğridir.
:::

::: definition def:psv-nodal (Düğüm kümesi)
Bir $U$ açık kümesi üzerinde sürekli bir $u$ fonksiyonunun **düğüm kümesi** (nodal set), $u(x) = 0$ olan $x \in U$ noktalarının kümesidir.
:::

::: lean def:psv-nodal
:::

@fig:psv-square-modes ailenin dört üyesini gösteriyor. Hepsi aynı tonu verir, dolayısıyla ton düğüm kümesini belirlemez. Titreşen bir levhanın üzerindeki kum böyle çizgilerde toplanır.

::: figure fig:psv-square-modes {fig=n9-psv-square-modes width=0.95}
$(0, \pi)^2$ karesi üzerinde $5$ özdeğeri için düğüm kümeleri: $\alpha = 0$, $\frac\pi8$, $\frac\pi4$ ve $\frac{3\pi}{4}$ ile @eq:psv-five fonksiyonu. Fonksiyon koyu parçada pozitif, açık renkli parçada negatiftir.
:::

## Bir kenarı sıcak olan bir levha

$Q = (0, a) \times (0, b)$ olsun. $Q$ üzerinde $\Delta u = 0$ olan, $y = b$ kenarında verilen $g(x)$ değerlerini, öteki üç kenarda $0$ değerini alan $u$'yu arıyoruz. $g$, $[0, a]$ üzerinde $g(0) = g(a) = 0$ ile $C^1$ sınıfından olsun ve $b_k$ onun sinüs katsayıları olsun. @sec:psv-rod kısmının $x = 0$, $x = a$ ve $y = 0$ için sıfır olan çarpımları şunu verir:
$$ u(x, y) = \sum_{k=1}^\infty b_k \, \frac{\sinh(k\pi y/a)}{\sinh(k\pi b/a)} \, \sin \frac{k\pi x}{a} . $$ {#eq:psv-plate}
$0 \le y \le b$ için oran $0$ ile $1$ arasındadır. $g'$ türevinin kosinüs katsayıları $\frac{k\pi}{a} b_k$'dir ve karelerinin toplamı sonludur. $\sum k^{-2}$ ile Cauchy-Schwarz eşitsizliği gereğince $\sum |b_k|$ sonludur. Demek ki seri $\overline Q$ üzerinde düzgün yakınsar, toplam orada süreklidir ve dört kenarın hepsinde doğru değerleri alır. $y \le b - \delta$ için oran, bütün büyük $k$'ler için en çok $2 e^{-k\pi\delta/a}$'dır. Demek ki türevler terim terim alınabilir ve $u$ harmoniktir. Dört kenarın hepsinde verilen ve köşelerde sıfır olan veriler için böyle dört çözümü toplayın.

$g = 1$ sabiti köşelerde sıfır değildir. Tek sayı olan $k$'ler için katsayıları $\frac{4}{k\pi}$'dir ve seri $y < b$ için yine yakınsar. Bir karenin merkezinde şunu verir:
$$ \sum_{k \ \text{tek sayı}} \frac{4}{k\pi} \, (-1)^{(k-1)/2} \, \frac{1}{2 \cosh(k\pi/2)} = 0.253716 - 0.003812 + 0.000099 - \cdots = 0.2500 . $$
Bölüm 3, kesin $\frac14$ değerini kareyi döndürerek bulmuştu (@ex:plp-hot-side).

::: check chk:psv-rectangles
1. $(0, \pi)^2$ karesinin, bağımsız üç özfonksiyonu olan en küçük özdeğeri hangisidir?
2. Kenarlarda $0$ değeriyle $(0, 2) \times (0, 1)$ dikdörtgeni için $\lambda_1$, $\lambda_2$ ve $\lambda_3$'ü bulun.
3. @prop:psv-rectangle önermesinin ispatı, $p$ çarpımlarının sayılabilir bir küme oluşturduğunu nerede kullanır?
:::
