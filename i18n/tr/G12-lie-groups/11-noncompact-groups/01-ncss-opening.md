---
title: "Bir matrisi parçalamanın üç yolu"
source: content/G12-lie-groups/11-noncompact-groups/01-ncss-opening.md
source_hash: "6a0b4b05"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$G = SL(2, \mathbb{R})$ olsun. Dönmelerin $K = SO(2)$ alt grubu, köşegen elemanları pozitif olan köşegen matrislerin $A$ alt grubu ve $\begin{pmatrix} 1 & x \\ 0 & 1 \end{pmatrix}$ matrislerinin $N$ alt grubu vardır.

::: example ex:ncss-three (Bir matris, üç çarpanlara ayrılış)
$g = \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}$ olsun.

*Dönme, köşegen, üçgen.* Birinci sütunun uzunluğu $\sqrt5$'tir. $e_1$'i bu sütunun yönüne götüren $k$ dönmesi şunu verir:
$$ g = kan = \begin{pmatrix} 0.8944 & -0.4472 \\ 0.4472 & 0.8944 \end{pmatrix} \begin{pmatrix} 2.2361 & 0 \\ 0 & 0.4472 \end{pmatrix} \begin{pmatrix} 1 & 0.6 \\ 0 & 1 \end{pmatrix} . $$ {#eq:ncss-kan}
Burada $k = \frac{1}{\sqrt5}\begin{pmatrix} 2 & -1 \\ 1 & 2 \end{pmatrix}$, $a = \operatorname{diag}(\sqrt5, \frac{1}{\sqrt5})$'tir ve $n$'nin elemanı $\frac35$'tir.

*Dönme çarpı pozitif matris.* Kutupsal ayrışım (@thm:spec-polar) gereğince $g = kp$'dir; burada $p$, $g^Tg$'nin pozitif kareköküdür. Bizim $g$'mizin kendisi, özdeğerleri pozitif olan simetrik bir matristir, dolayısıyla burada $p = g$ ve $k = 1$'dir.

*Dönme, köşegen, dönme.* $g$'nin özdeğerleri $\frac{3 \pm \sqrt5}{2}$'dir ve $g = kDk^{-1}$'dir; burada
$$ D = \operatorname{diag}(2.6180, 0.3820) = \exp\operatorname{diag}(0.9624, -0.9624) . $$ {#eq:ncss-kdk}
$2.6180$ sayısı, $\varphi = \frac{1 + \sqrt5}{2}$ altın oranı için $\varphi^2$'dir ve $0.9624 = 2\log\varphi$'dir.
:::

İki köşegen matris farklıdır. @eq:ncss-kan içindekinde bir sütunun uzunluğu, @eq:ncss-kdk içindekinde ise $g(S^1)$ elipsinin yarı eksenleri vardır.

Her çarpanlara ayrılış, üst yarı düzlemin $\tau \mapsto \frac{2\tau + 1}{\tau + 1}$ hareketi hakkında başka bir şey söyler. $i$ noktası $g(i) = \frac{2i + 1}{i + 1} = \frac{3 + i}{2}$'ye gider. @eq:ncss-kan içinde $n$ çarpanı $i$'yi yatay bir doğru boyunca $i + 0.6$'ya taşır. Sonra $a$, $5$ ile çarpar ve $3 + 5i$'yi verir. Son olarak $k$, sabit noktası olan $i$ çevresinde döndürür. @eq:ncss-kdk içinde birinci çarpan $i$'yi sabit bırakır ve $D$ onu dosdoğru yukarı, $\varphi^4i$'ye taşır. Son çarpan yeniden $i$ çevresinde döndürür. Demek ki $i$, $4\log\varphi = 1.9248$ hiperbolik uzaklığı kadar hareket eder; bu, $\log D$'nin elemanının iki katıdır.

## Çerçeve {#sec:ncss-setting}

Bu bölümde $\mathfrak{g} \ne 0$, Killing formu $\kappa$ olan, sonlu boyutlu gerçek bir yarı basit Lie cebiridir. $G$ harfi, Lie cebiri $\mathfrak{g}$ olan bağlantılı bir Lie grubunu gösterir. $G$'nin bir matris grubu olduğunu ya da $Z(G)$ merkezinin sonlu olduğunu *varsaymıyoruz*. Bir ifade bunlardan birini gerektiriyorsa bunu söyler. Merkez ayrıktır, çünkü $\mathfrak{g}$'nin merkezi $0$'dır. $\operatorname{Ad} \colon G \to \operatorname{Aut}(\mathfrak{g})$ dönüşümünün çekirdeği $Z(G)$'dir (@cor:gliea-center).

Her teoremi üç grup test eder.

1. $SL(2, \mathbb{R})$ ya da onun $\pm 1$'e göre bölüm grubu. Burada her şeyi hesaplayabiliriz.
2. $\widetilde{SL}(2, \mathbb{R})$ evrensel örtü grubu. Merkezi sonsuz devirlidir ve bir matris grubu değildir (@thm:lcor-not-matrix). Teoremlerin $K$ grubu $\mathbb{R}$ olacaktır; bu grup kompakt değildir.
3. $SU(2)$ gibi kompakt bir grup. Orada $K = G$'dir ve öteki çarpanlar aşikârdır. $SU(2) \times SL(2, \mathbb{R})$ gibi bir çarpımın kompakt bir basit çarpanı ve kompakt olmayan bir basit çarpanı vardır.

Bölüm 8'de $\Phi$ harfi, bir maksimal simide göre kökleri gösterir. Bu bölümde Kısım 11.4'ün kısıtlanmış köklerini gösterir.

::: check chk:ncss-opening
1. $g = \begin{pmatrix} 0 & -1 \\ 1 & 1 \end{pmatrix}$ için $k$, $a$, $n$ matrislerini bulun.
2. $g = \begin{pmatrix} 0 & -2 \\ \frac12 & 0 \end{pmatrix}$ için, $D$ birinci elemanı en az $1$ olan bir köşegen matris olmak üzere, $k_1$, $D$, $k_2$'yi bulun.
3. $\operatorname{diag}(e^t, e^{-t})$, $i$ noktasını ne kadar uzağa taşır?
:::
