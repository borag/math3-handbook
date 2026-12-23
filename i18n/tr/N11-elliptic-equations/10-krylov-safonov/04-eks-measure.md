---
title: "Pozitif bir ölçü"
source: content/N11-elliptic-equations/10-krylov-safonov/04-eks-measure.md
source_hash: "c86ae499"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Buradan başlayarak $b = 0$ ve $c = 0$'dır. Yalnızca $n$, $a_0$ ve $a_1$'e bağlı bir sabite *evrensel* denir. $A$ matrisi ölçülebilirdir, sınırları bunlardır ve hakkında başka hiçbir şey bilinmez. Merkezi $x_0$, kenarı $l$ olan ve kenarları eksenlere paralel olan kapalı küp için $Q_l(x_0)$ yazarız; $Q_l = Q_l(0)$'dır.

## Sonraki üç kısmın planı

$u \ge 0$ bir çözüm olsun ve bir noktada $u \le 1$ olsun. Harnack eşitsizliği, $u$'nun yakındaki hiçbir noktada büyük olmadığını söyler. Ona üç adımda varırız.

1. Bir küpte $u$, ölçüsü pozitif olan bir küme üzerinde en çok $M$'dir (bu kısım).
2. Küpün, $u$'nun $M^k$'den büyük olduğu parçası bir kuvvet gibi azalır (@sec:eks-covering).
3. $u$ bir noktada büyük olsaydı ona yakın bir noktada daha büyük, sonra yine daha büyük olurdu ve sınırlı olmazdı (@sec:eks-harnack).

Denklemi doğrudan kullanan yalnızca birinci adımdır. Onu @thm:eks-abp aracılığıyla kullanır. Sonraki iki adım küpleri hareket ettirir.

## Bir engel

Maksimum ilkesini $u$'ya uygulamak için onu karşılaştıracağımız bir fonksiyona ihtiyacımız vardır.

::: lemma lem:eks-barrier (Engel)
Şunları sağlayan bir $\varphi \in C^2(\mathbb{R}^n)$ fonksiyonu ve $M \ge 2$ ile $C_\varphi$ evrensel sabitleri vardır:

1. $Q_3$ üzerinde $\varphi \ge 2$ ve $\mathbb{R}^n$ üzerinde $\varphi \le M$'dir;
2. $B_{2 \sqrt n}$ yuvarının dışında $\varphi \le 0$'dır;
3. özdeğerleri $a_0$ ile $a_1$ arasında olan her simetrik $A$ matrisi için $-A : D^2 \varphi \le C_\varphi \, \mathbf{1}_{Q_1}$'dir.
:::

::: proof
*$|x|$'in bir kuvveti.* $\alpha = n \, \frac{a_1}{a_0}$ olsun. $x \ne 0$ için $|x|^{-\alpha}$'nın Hesse matrisi $\alpha |x|^{-\alpha - 2} \big( (\alpha + 2) \frac{x \otimes x}{|x|^2} - I \big)$'dır. Demek ki
$$ A : D^2 |x|^{-\alpha} = \alpha \, |x|^{-\alpha - 2} \Big( (\alpha + 2) \frac{Ax \cdot x}{|x|^2} - \operatorname{tr} A \Big) \ge \alpha \, |x|^{-\alpha - 2} \big( (\alpha + 2) a_0 - n a_1 \big) > 0 . $$ {#eq:eks-power}
Yüksek bir kuvvet izi yener, çünkü pozitif olan tek bir ikinci türev $n - 1$ negatif olana karşı kazanır.

*$0$'da onarım.* $s \ge \frac1{16}$ için $g(s) = s^{-\alpha/2}$ olsun ve $0 \le s < \frac1{16}$ için $g$, bu fonksiyonun $\frac1{16}$'daki $2$. dereceden Taylor polinomu olsun. O zaman $g$, $C^2$ sınıfındandır. Azalandır, çünkü $[0, \frac1{16}]$ üzerinde $g'(s) = g'(\frac1{16}) + g''(\frac1{16}) (s - \frac1{16})$ türevi negatiftir. Şöyle tanımlayın:
$$ \varphi(x) = K \big( g(|x|^2) - (4n)^{-\alpha/2} \big) , \qquad K = \frac{2}{(9n/4)^{-\alpha/2} - (4n)^{-\alpha/2}} . $$ {#eq:eks-barrier}

*Üç iddia (@fig:eks-barrier).* $x \in Q_3$ için $|x|^2 \le \frac{9n}{4}$'tür, dolayısıyla $\varphi(x) \ge 2$'dir. $|x|^2 \ge 4n$ için $\varphi(x) \le 0$'dır. $M = \varphi(0)$, yani maksimum olsun. $|x| \ge \frac14$ için 3. iddia @eq:eks-power eşitsizliğinden çıkar. $B_{1/4}$ yuvarı $Q_1$'in içindedir ve orada $-A : D^2 \varphi \le \sqrt n \, a_1 \sup_{B_{1/4}} |D^2 \varphi| = C_\varphi$'dir.
:::

::: figure fig:eks-barrier {fig=n11-eks-barrier width=0.85}
Düzlemdeki @eq:eks-barrier engeli, $|x|$'in bir fonksiyonu olarak, logaritmik bir ölçekte, $\frac{a_1}{a_0} = 1$ için ($0$'da alttaki eğri) ve $\frac{a_1}{a_0} = 2$ için (üstteki eğri). $|x| \ge \frac14$ için bir kuvvet eksi bir sabittir. $Q_3$'ün, $|x| = \frac{3}{\sqrt2}$ olan köşelerinde $2$, $|x| = 2 \sqrt2$ için $0$'dır. $0$'daki yükseklikler $985$ ve yaklaşık $91\,000$'dir.
:::

## Ölçü kestirimi

::: lemma lem:eks-measure (Ölçü kestirimi)
Öyle $\varepsilon_0 > 0$ ve $\mu \in (0, \frac12]$ evrensel sabitleri vardır ki, @lem:eks-barrier lemmasındaki $M$ ile, şu doğrudur. $Q_{4 \sqrt n} \subset U$ olsun ve $u \in W^{2,n}_{\mathrm{loc}}(U)$, $Q_{4 \sqrt n}$'de $u \ge 0$ ile verilsin. $\lVert f_- \rVert_{L^n(Q_{4 \sqrt n})} \le \varepsilon_0$ ile $Q_{4 \sqrt n}$'de hemen her yerde $-A : D^2 u \ge f$ olsun ve $\min_{Q_3} u \le 1$ olsun. O zaman
$$ |\{ x \in Q_1 : u(x) < M \}| \ge \mu . $$ {#eq:eks-measure}
:::

Bu ifadeye **ölçü kestirimi** (measure estimate) denir. $W^{2,n}_{\mathrm{loc}}(U)$'daki fonksiyonlar @thm:esm-embedding gereğince süreklidir, dolayısıyla $Q_3$ üzerindeki minimuma ulaşılır.

::: proof
$B = B_{2 \sqrt n}$ ve $w = \varphi - u$ olsun. $B$'nin kapanışı $Q_{4 \sqrt n}$'nin içindedir ve $\partial B$ üzerinde $w \le 0$'dır, çünkü orada $\varphi \le 0 \le u$'dur. $Q_3$'ün $u \le 1$ olan bir noktasında $w \ge 2 - 1 = 1$'dir ve $Q_3 \subset B$'dir. $B$'de hemen her yerde
$$ -A : D^2 w \le C_\varphi \, \mathbf{1}_{Q_1} + f_- . $$
@thm:eks-abp teoremini $m = 0$ ile $B$'de $w$'ye uygularız. $B$'nin çapı $4 \sqrt n$'dir. $C_* = \frac{4 \sqrt n}{a_0} C_n$ ve Minkowski eşitsizliği ile
$$ 1 \le \max_{\bar B} w \le C_* \Big( C_\varphi \, |\{ w > 0 \} \cap Q_1|^{1/n} + \lVert f_- \rVert_{L^n(B)} \Big) . $$
$\varepsilon_0 = \frac{1}{2 C_*}$ olsun. O zaman son terimin katkısı en çok $\frac12$'dir. $w > 0$ olan yerde $u < \varphi \le M$'dir. Demek ki $\frac12 \le C_* C_\varphi \, |\{ u < M \} \cap Q_1|^{1/n}$'dir ve @eq:eks-measure, $\mu$ olarak $\frac12$ ile $(2 C_* C_\varphi)^{-n}$'nin küçüğü alınarak geçerlidir.
:::

@eq:eks-abp içindeki integral yalnızca fonksiyonun pozitif olduğu küme üzerindendir. Ölçü buradan gelir. Normu bütün $B$ üzerinden alan bir sınır hiçbir şey söylemezdi.

Kestirim neden doğrudur? $u$, $Q_1$'de hemen her yerde $M$'den büyük olsaydı engel orada $u$'nun altında kalırdı ve $Q_1$'in dışında engel bir alt çözümdür. Demek ki $u$, $Q_3$'e varıncaya dek engelin üstünde kalırdı ve orada $\le 1$ olamazdı. Olasılık diliyle: $Q_3$'te başlayan bir rastgele yürüyüş $Q_1$'e pozitif bir olasılıkla girer ve hatta $Q_1$'de ölçüsü neredeyse tam olan her kümeye uğrar. @sec:eks-computing kısmının sonu bu yürüyüş hakkında daha çok şey söyler.

::: check chk:eks-measure
1. $n = 1$ olsun. $[-2, 2]$ üzerinde içbükey bir $u \ge 0$ fonksiyonu bir $x_0 \in [-\frac32, \frac32]$ noktasında $u(x_0) \le 1$'i sağlıyor. $[-\frac32, \frac32]$ üzerinde $u \le 7$ olduğunu gösterin.
2. Onarım yapmadan $\varphi = K(|x|^{-\alpha} - (4n)^{-\alpha/2})$ alırsak $\varphi$'nin hangi özelliği bozulur?
3. @eq:eks-abp eşitsizliğinin yalnızca bir $p > n$ için $L^p$ normuyla ve başka bir sabitle geçerli olduğunu varsayın. Lemma yine çıkar mıydı? Hangi sayılar değişir?
:::
