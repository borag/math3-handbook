---
title: Düz şeritler
source: content/G17-geometric-group-theory/09-cat-zero-spaces/06-catz-strips.md
source_hash: "b090222c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İki jeodezik doğru birbirine yakın kalıyorsa, aralarında düz bir şerit bulunur (@fig:catz-strip). Bu kısımda doğru, jeodezik doğru demektir. $c, c'$ iki doğru olsun. $d(c(t), c'(t))$ uzaklığı $t \in \mathbb{R}$ için sınırlıysa bu doğrular paraleldir.

::: theorem thm:catz-flat-strip (Düz şerit teoremi)
$c$ ve $c'$, bir CAT(0) uzayı $X$ içinde paralel doğrular olsun. $c'$'nün parametresi kaydırıldıktan sonra öyle bir $D \geq 0$ sayısı vardır ki şu eşitlik sağlanır:
$$ d(c(s), c'(t))^2 = D^2 + (s - t)^2 \qquad \text{bütün değerler için: } s, t \in \mathbb{R} . $$ {#eq:catz-strip}
$\mathbb{R} \times [0, D] \subset E^2$ şeridinden, her iki doğruyu içeren en küçük dışbükey kümeye bir izometri vardır. Bu izometri $(t, 0)$ noktasını $c(t)$'ye, $(t, D)$ noktasını $c'(t)$'ye gönderir.
:::

::: figure fig:catz-strip {fig=g17-catz-strip width=1.0}
(a) İki paralel doğru ve aralarındaki şerit. Renkli doğru parçası üzerinde üçgen eşitsizliğindeki eşitlik, düzlemdeki şeritten gelen dönüşümün uzaklıkları koruduğunu gösterir. (b) İkişer ikişer paralel olan üç doğru ve hepsinin üzerinden geçen bir yol. $c_1$'den $c_2$'ye giderken oluşan bir $b$ kaydırması $c$'yi fazla kısa yapardı.
:::

::: proof
*Doğruların uzaklıkları.* Her $a \in \mathbb{R}$ için $t \mapsto d(c(t + a), c'(t))$ fonksiyonu $\mathbb{R}$ üzerinde dışbükey ve sınırlıdır, bu yüzden sabittir. Demek ki sürekli bir $h$ fonksiyonu için $d(c(s), c'(t))^2 = h(s - t)$ olur. $\sqrt{h(u)} \geq |u| - \sqrt{h(0)}$ eşitsizliği geçerlidir, bu yüzden $h$'nin bir en küçük değeri $D^2$ vardır. $c'$'nün parametresini $h(0) = D^2$ olacak şekilde kaydıralım. O zaman $c(0)$, $c$'nin $c'(0)$'a en yakın noktasıdır ve @prop:catz-projection bütün $u$ değerleri için $h(u) \geq D^2 + u^2$ verir. $c(0), c(u), c'(u), c'(0)$ dörtgeninin kenarları $|u|, D, |u|, D$'dir ve köşegenlerinin kareleri $h(-u)$ ve $h(u)$'dur. @eq:catz-four-points gereğince şu eşitsizlik sağlanır:
$$ h(u) + h(-u) \leq 2D^2 + 2u^2 . $$
Demek ki $h(u) = D^2 + u^2$ olur, bu da @eq:catz-strip eşitliğidir. $D = 0$ ise $c = c'$ olur. $D > 0$ olsun.

*Şerit.* $\lambda \in [0, 1]$ için $c_\lambda(t)$, $[c(t), c'(t)]$ üzerinde $\lambda$ oranındaki nokta olsun. $\Phi(t, \lambda D) = c_\lambda(t)$ olsun. Önce $\Phi$'nin hiçbir uzaklığı büyütmediğini gösterelim. $p = (s, \lambda D)$ ve $q = (t, \mu D)$ olsun. @eq:catz-strip gereğince $c(s), c(t), c'(t)$ üçgeninin karşılaştırma üçgeni $(s, 0), (t, 0), (t, D)$'dir. Demek ki $d(c(s), \Phi(q)) \leq |(s, 0) - q|$ ve aynı yolla $d(c'(s), \Phi(q)) \leq |(s, D) - q|$ olur. $\Phi(p)$ noktası $\lambda$ oranında $[c(s), c'(s)]$ üzerinde bulunur. @eq:catz-fraction ve @eq:catz-stewart ile $d(\Phi(p), \Phi(q)) \leq |p - q|$ elde ederiz.

Şimdi $\lambda < \mu$ olsun. $p$ ve $q$'dan geçen doğru, iki sınır doğrusunu $P = (s_0, 0)$ ve $Q = (t_0, D)$ noktalarında, $P, p, q, Q$ sırasıyla keser. Buradan şu elde edilir:
$$ \begin{aligned} |P - Q| = d(\Phi(P), \Phi(Q)) &\leq d(\Phi(P), \Phi(p)) + d(\Phi(p), \Phi(q)) + d(\Phi(q), \Phi(Q)) \\ &\leq |P - p| + |p - q| + |q - Q| = |P - Q| . \end{aligned} $$
Bütün eşitsizlikler eşitliktir, bu yüzden $d(\Phi(p), \Phi(q)) = |p - q|$ olur. $\lambda = \mu$ için bu, süreklilikten çıkar.

*En küçük dışbükey küme.* $\Phi$ izometrisi doğru parçalarını jeodeziklere gönderir ve bunlar $X$ içinde biriciktir. Demek ki şeridin görüntüsü dışbükeydir. $c$ ve $c'$'yü içeren bir dışbükey küme, bütün $[c(t), c'(t)]$ doğru parçalarını, dolayısıyla görüntünün tamamını içerir.
:::

Bu teoreme **düz şerit teoremi** (flat strip theorem) denir. $\mathbb{H}^2$ içinde, köşeler bir doğru üzerinde değilse @prop:catz-examples, madde 3'teki eşitsizlik kesindir. Demek ki $\mathbb{H}^2$, $D > 0$ olan hiçbir düz şerit içermez ve paralel doğruların görüntüleri aynıdır.

## Bütün paralel doğrular

$c, c'$ iki doğru olsun. @eq:catz-strip bu doğrular için kaydırma yapmadan sağlanıyorsa, onlara eşleşmiş deriz. Teorem gereğince, $c$'ye paralel her doğru tek bir kaydırmadan sonra $c$ ile eşleşir. $c$ ile eşleşmiş iki doğru birbiriyle de eşleşmiş midir? Kaydırmalar, tur boyunca üst üste eklenebilirdi. Sıradaki ispat bunu tek bir yol kullanarak dışlar.

::: proposition prop:catz-product (Paralel doğrular bir çarpım oluşturur)
$c$, bir CAT(0) uzayı $X$ içinde bir doğru olsun ve $X_c$, $c$'ye paralel olan bütün doğruların birleşimi olsun. O zaman $X_c$ dışbükeydir ve bir CAT(0) uzayı $Y$ ile $\{y\} \times \mathbb{R}$ kümelerini $c$'ye paralel doğrulara gönderen bir $Y \times \mathbb{R} \to X_c$ izometrisi vardır. $X$ tam ise $X_c$ ve $Y$ de tamdır.
:::

::: proof
*Kaydırma yoktur.* $c_1$ ve $c_2$, $c$ ile $D_1$ ve $D_2$ uzaklıklarıyla eşleşmiş olsun. Bunlar birbirine paraleldir, bu yüzden @thm:catz-flat-strip gereğince öyle bir $D_3 \geq 0$ ve öyle bir $b$ kaydırması vardır ki $d(c_1(s), c_2(t))^2 = D_3^2 + (t - s + b)^2$ olur. $a = D_1 + D_2 + D_3$ diyelim. $s \in \mathbb{R}$ için şu noktaları ele alalım:
$$ c(0) , \qquad c_1(D_1 s) , \qquad c_2((D_1 + D_3)s - b) , \qquad c(as - b) $$
(@fig:catz-strip). @eq:catz-strip gereğince ardışık noktaların uzaklıkları $D_1\sqrt{1 + s^2}$, $D_3\sqrt{1 + s^2}$ ve $D_2\sqrt{1 + s^2}$'dir. İlk ve son noktanın uzaklığı $|as - b|$'dir. Demek ki $a^2(1 + s^2) \geq (as - b)^2$, yani şu eşitsizlik sağlanır:
$$ a^2 \geq b^2 - 2abs \qquad \text{bütün değerler için: } s \in \mathbb{R} . $$
Bu, $ab = 0$ olmasını zorunlu kılar. $a = 0$ ise $c_1 = c = c_2$ ve $b = 0$ olur. Demek ki her durumda $b = 0$'dır ve $c_1$ ile $c_2$ eşleşmiştir.

*Çarpım.* $Y$, $c$ ile eşleşmiş bütün doğruların kümesi olsun ve üzerindeki uzaklık $d(c_1, c_2) = d(c_1(0), c_2(0))$ olsun. Bunların herhangi ikisi eşleşmiş olduğundan, $(c_1, t) \mapsto c_1(t)$ dönüşümü $Y \times \mathbb{R}$'den $X_c$'ye bir izometridir. $c_1, c_2 \in Y$ olsun. Aralarındaki şerit, $c_1$ ile eşleşmiş doğrulardan oluşur. İlk adımı $c_1$ ile eşleşmiş doğrulara uygularsak, bunların $c$ ile de eşleşmiş olduğunu görürüz. Demek ki $X_c$, bu şeridi içerir ve dışbükeydir. Ayrıca $\{c'(0) : c' \in Y\}$ dışbükeydir, bu yüzden $Y$ bir CAT(0) uzayıdır.

*Tamlık.* $X$ tam ise ve $c_n \in Y$ bir Cauchy dizisi ise, $c_\infty(t) = \lim c_n(t)$ limitleri vardır ve $c_\infty$, $c$ ile eşleşmiş bir doğrudur. Demek ki $Y$ ve $X_c$ tamdır.
:::

$X = E^n$ için $Y$ uzayı $E^{n-1}$'dir. $T$ bir ağaç olmak üzere $X = T \times \mathbb{R}$ ve $c = \{y\} \times \mathbb{R}$ doğrusu için bu uzay $T$'dir.

::: corollary cor:catz-min (En küçük yer değiştirme kümesi bir çarpımdır)
$g$, bir CAT(0) uzayı $X$'in hiperbolik bir izometrisi olsun. O zaman $\operatorname{Min}(g)$, $Y$ bir CAT(0) uzayı olmak üzere $Y \times \mathbb{R}$'ye izometriktir ve $g(y, t) = (y, t + \ell(g))$ olur. $X$'in bir $h$ izometrisi $g$ ile değişmeliyse, $h$ dönüşümü $\operatorname{Min}(g)$'yi kendisine gönderir ve $Y$'nin öyle bir $h'$ izometrisi ve öyle bir $\tau(h)$ sayısı vardır ki $h(y, t) = (h'(y), t + \tau(h))$ olur. $X$ tam ise $Y$ de tamdır.
:::

::: proof
@prop:catz-axis gereğince $\operatorname{Min}(g)$ kümesi, $gc(t) = c(t + \ell(g))$ eşitliğini sağlayan $c$ doğrularının birleşimidir. Böyle iki $c, c'$ doğrusu için $d(c(t), c'(t))$ fonksiyonunun periyodu $\ell(g)$'dir. Demek ki bu fonksiyon sınırlıdır ve $c, c'$ paraleldir. Bir $c$ doğrusunu sabit tutalım ve $X_c = Y_c \times \mathbb{R}$, @prop:catz-product içindeki gibi olsun. O zaman $\operatorname{Min}(g)$, $\{y\} \times \mathbb{R}$ kümelerinin bir birleşimidir. Demek ki bu küme, $Y \subseteq Y_c$ olmak üzere $Y \times \mathbb{R}$'dir ve $\operatorname{Min}(g)$ dışbükey olduğundan $Y$ de dışbükeydir. $X$ tam ise kapalı $\operatorname{Min}(g)$ kümesi tamdır, $Y$ de tamdır.

$hg = gh$ olsun. O zaman $hc$ yine $ghc(t) = hc(t + \ell(g))$ eşitliğini sağlayan bir doğrudur. Demek ki $h$, her $\{y\} \times \mathbb{R}$ doğrusunu bir $\{h'(y)\} \times \mathbb{R}$ doğrusuna ve $(y, t)$'yi $(h'(y), t + \tau_y)$'ye gönderir. $y, y'$ doğrularının uzaklığı, $(y, 0)$ ile $(y', 0)$'ın uzaklığıdır ve bu uzaklığa yalnızca ikinci koordinatları eşit olan noktalar erişir. $h$ uzaklıkları koruduğundan $h'$ bir izometridir ve $\tau_y = \tau_{y'}$ olur. $h^{-1}$ dönüşümü de $g$ ile değişmelidir, bu yüzden $h'$ örtendir.
:::

::: check chk:catz-strips
1. Bir $T$ ağacı ile $\mathbb{R}$'nin çarpımında hangi doğrular bir $c \subset T \times \{0\}$ doğrusuna paraleldir?
2. $h$, @ex:catz-isometries içindeki kayan yansıma olsun. @cor:catz-min içindeki $Y$, $h'$ ve $\tau(h)$'yi $g = h$ için ve $g = h^2$ için bulun.
:::
