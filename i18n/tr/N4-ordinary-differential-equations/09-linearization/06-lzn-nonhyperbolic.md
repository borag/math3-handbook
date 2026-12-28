---
title: Doğrusallaştırma başarısız olduğunda
source: content/N4-ordinary-differential-equations/09-linearization/06-lzn-nonhyperbolic.md
source_hash: "5958fc57"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Son üç kısmın teoremleri hiperbolik bir denge noktası gerektirir. Bu kısım, bu varsayımın atılamayacağını gösterir. Doğrusallaştırmanın özdeğerleri sanal eksen üzerinde olduğunda, yüksek mertebeden terimler olanı belirler ve aynı $A$ matrisi farklı davranışlarla uyumlu olabilir.

## Merkez olmayan bir merkez

::: proposition prop:lzn-center-fails (Doğrusallaştırma bir merkezde karar vermez) {lean="none: this library has only the equation of the radius and its solution, not the behaviour of the solutions for each sign of ε"}
Her $\varepsilon \in \mathbb{R}$ için
$$ x' = -y + \varepsilon x (x^2 + y^2) , \qquad y' = x + \varepsilon y (x^2 + y^2) $$ {#eq:lzn-center-family}
sisteminin $\mathbf{0}$ noktasındaki doğrusallaştırması, bir merkez olan $\mathbf{y}' = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix} \mathbf{y}$ sistemidir. Kutupsal koordinatlarda sistem $r' = \varepsilon r^3$, $\theta' = 1$ olur ve $r_0 > 0$ yarıçapından başlayan çözüm şudur:
$$ r(t) = \frac{r_0}{\sqrt{1 - 2 \varepsilon r_0^2 t}} . $$ {#eq:lzn-center-radius}
Yani $\varepsilon < 0$ için her çözüm $t \to \infty$ iken $\mathbf{0}$'a yakınsar. $\varepsilon > 0$ için $\mathbf{0}$ dışındaki her çözüm $t \to -\infty$ iken $\mathbf{0}$'a yakınsar ve $t$ arttıkça sınırsızdır. $\varepsilon = 0$ için her yörünge bir çemberdir.
:::

::: proof
$\varepsilon x(x^2 + y^2)$ ve $\varepsilon y(x^2 + y^2)$ terimleri üçüncü derecedendir, bu yüzden türevleri $\mathbf{0}$ noktasında sıfırdır ve oradaki Jacobi matrisi gösterilen matristir. $r^2 = x^2 + y^2$ olsun. O zaman şu eşitlikler geçerlidir:
$$ r r' = x x' + y y' = \varepsilon r^2 (x^2 + y^2) = \varepsilon r^4 , \qquad r^2 \theta' = x y' - y x' = x^2 + y^2 = r^2 , $$
dolayısıyla $r > 0$ olan her yerde $r' = \varepsilon r^3$ ve $\theta' = 1$ olur. $r' = \varepsilon r^3$ denklemi değişkenlerine ayrılır: $(r^{-2})' = -2 r^{-3} r' = -2\varepsilon$, yani $r(t)^{-2} = r_0^{-2} - 2\varepsilon t$ olur ve bu @eq:lzn-center-radius denklemidir. $\varepsilon < 0$ için bu çözüm her $t \ge 0$ için tanımlıdır ve $0$'a yakınsar. $\varepsilon > 0$ için her $t \le 0$ için tanımlıdır, $t \to -\infty$ iken $0$'a yakınsar ve $t \to 1/(2\varepsilon r_0^2)$ iken sonsuza ıraksar. $\varepsilon = 0$ için sabittir.
:::

Demek ki orijin $\varepsilon < 0$ için çekici, $\varepsilon > 0$ için itici ve $\varepsilon = 0$ için bir merkezdir. Bu üçü ikişer ikişer eşlenik değildir: bir eşleniklik, denge noktasına yakınsayan çözümleri yine denge noktasına yakınsayan çözümlere götürür. @fig:lzn-center-spiral iki spirali gösteriyor. Spiraller yavaştır: $\varepsilon < 0$ için uzaklık $t^{-1/2}$ gibi azalır, bu da her üstelden yavaştır. Bu yüzden @thm:lzn-attracting burada hiçbir $\mu > 0$ hızıyla geçerli olamaz.

::: figure fig:lzn-center-spiral {fig=n4-lzn-center-spiral width=0.8}
@eq:lzn-center-family sistemi, $\varepsilon = -0.1$ için (solda), $(1.2, 0)$ noktasından $0 \le t \le 60$ aralığında ve $\varepsilon = 0.1$ için (sağda), $(0.3, 0)$ noktasından $0 \le t \le 54$ aralığında. Kesikli çemberler başlangıç yarıçaplarını gösterir. Doğrusallaştırma her iki panelde de aynı merkezdir. Solda yarıçap $t = 60$ anında $0.28$'e düşmüştür. Sağda $t = 54$ anında $1.8$'e büyür ve çözüm $t = 1/(2 \cdot 0.1 \cdot 0.09) \approx 55.6$ anında patlar.
:::

$V(x, y) = x^2 + y^2$ fonksiyonu bu farkı ortaya çıkarır. Çözümler boyunca $V' = 2 r r' = 2\varepsilon r^4$ olur ve bunun işareti $\varepsilon$'un işaretidir. Çözümler boyunca azalan ve denge noktasında kesin minimumu olan bir fonksiyon, doğrusallaştırma hiçbir şey söylemese bile denge noktasının çekici olduğunu ispatlar. Bölüm 10, bunu hiperbolik olmayan birçok denge noktasını ele alan Lyapunov fonksiyonları yöntemine dönüştürür.

## Sıfır özdeğer

Sıfır özdeğer de aynı sorunu çıkarır. Bir boyutta $x' = -x^3$, $x' = x^3$ ve $x' = x^2$ denklemlerinin hepsinin $0$ noktasında doğrusallaştırması $y' = 0$'dır. Birincisi çeker, ikincisi iter, üçüncüsünde ise çözümler soldan yaklaşır ve sağa doğru uzaklaşır. @ex:lzn-sir içindeki SIR modelinde her $(S_0, 0)$ noktası bir denge noktasıdır ve özdeğerleri $0$ ile $\beta S_0 - \gamma$'dır. $0$ özdeğerinin özvektör doğrusu, denge noktalarından oluşan doğrudur. Eşiğin altında, $S_0 < \rho$ iken, yakındaki her çözüm bu doğrudaki bir denge noktasına yakınsar, ama genel olarak $(S_0, 0)$ noktasının kendisine yakınsamaz. Dolayısıyla hiçbir özdeğerin gerçek kısmı pozitif olmadığı hâlde denge noktası çekici değildir. $(S_0, 0)$ yakınında başlayan çözümler, doğrunun ona yakın başka noktalarında biter.

Hiperbolik olmayan bir denge noktasında, sistemde yapılan küçük bir değişiklik denge noktalarının sayısını da değiştirebilir ya da periyodik yörüngeler oluşturabilir. Bu değişiklikler, sonraki kısmın çatallanmalarıdır.

::: check chk:lzn-nonhyperbolic
1. $x' = -y - x^3$, $y' = x - y^3$ sisteminin orijini çekici midir? $V = x^2 + y^2$ kullanın.
2. $\varepsilon = 1$ ve $r_0 = 1$ için @eq:lzn-center-family sisteminin çözümü ne zaman patlar?
3. $\mathbf{0}$ noktasında doğrusallaştırması $\begin{pmatrix} 0 & 0 \\ 0 & -1 \end{pmatrix}$ olan ve $\mathbf{0}$ noktasının çekici olduğu düzlemsel bir sistem verin.
:::
