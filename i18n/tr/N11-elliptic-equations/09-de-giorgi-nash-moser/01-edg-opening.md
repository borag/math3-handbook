---
title: "Hilbert'in sorusu"
source: content/N11-elliptic-equations/09-de-giorgi-nash-moser/01-edg-opening.md
source_hash: "4496239e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Hakkında az şey bildiğimiz doğrusal bir denklem

Hilbert'in 1900 listesindeki on dokuzuncu problem, düzenli varyasyonel problemlerin çözümlerinin her zaman analitik olup olmadığını sorar [@hilbert1902b]. $\mathbb{R}^n$ üzerinde, ikinci türevleri şunu sağlayan pürüzsüz bir $G$ fonksiyonu alın:
$$ a_0 |\xi|^2 \le D^2 G(p) \, \xi \cdot \xi \le a_1 |\xi|^2 \qquad \text{şunların hepsi için: } p, \xi \in \mathbb{R}^n . $$ {#eq:edg-convex}
$u$, sınır değerleri aynı olan bütün fonksiyonlar arasında $\int_U G(\nabla u) \, dx$'i en küçük yapıyorsa
$$ \operatorname{div} \nabla G(\nabla u) = 0 \quad \text{şurada: } U . $$ {#eq:edg-euler}
$u$ pürüzsüz müdür? $G(p) = \frac12 |p|^2$ için bu, Laplace denklemidir ve cevap evettir. Genel olarak @eq:edg-euler denkleminin $x_k$ yönünde türevini alırız. $v = \partial_k u$ fonksiyonu şunu sağlar:
$$ \operatorname{div} (A \nabla v) = 0 , \qquad A(x) = D^2 G(\nabla u(x)) . $$ {#eq:edg-linearized}
Bu, doğrusal bir denklemdir ve @eq:edg-convex gereğince düzgün eliptiktir. $A$ Hölder sürekli olsaydı Bölüm 6, $v \in C^{1,\gamma}$ verirdi. Ama $A$ ancak $\nabla u$ ölçüsünde pürüzsüzdür ve göstermek istediğimiz de budur. $\nabla u \in L^2$ olduğunu biliyoruz ve bu yüzden $A$ ölçülebilir ve sınırlıdır. Hepsi budur.

Bölüm 4'ün kestirimleri bir Lipschitz matrisi, Bölüm 6'nınkiler Hölder sürekli bir matris gerektirir. Meyers teoremi hiçbir şey gerektirmez. Bir $p > 2$ için $\nabla v \in L^p$ verir ve düzlemde bu yeter (@cor:ecz-plane). $n \ge 3$ için yetmez. Demek ki *her* sınırlı $A$ matrisi için neyin doğru olduğunu bulmalıyız.

## Ne ölçüde doğru olabilir?

::: proposition prop:edg-sharp-exponent (Daha pürüzsüz olmayan bir çözüm)
$0 < a_0 \le a_1$ ve $\alpha = \sqrt{a_0 / a_1}$ olsun. $\mathbb{R}^n$ üzerinde @eq:ewk-elliptic koşulunu $a_0$ ve $a_1$ ile sağlayan öyle bir simetrik $A$ matrisi vardır ki $u = r^\alpha \cos \theta$, her yuvarda $\operatorname{div}(A \nabla u) = 0$'ın bir zayıf çözümüdür. Burada $r$ ve $\theta$, $x_1$ ve $x_2$ düzlemindeki kutupsal koordinatlardır. $0$'ın yakınında bu $u$, ancak ve ancak $\gamma \le \alpha$ ise $C^{0,\gamma}$'dadır.
:::

::: proof
$e_r$ ve $e_\theta$, kutupsal koordinatların birim vektörleri olsun. $A(x)$, $e_\theta$'yı $a_0$ ile, $e_r$'yi ve düzleme dik vektörleri $a_1$ ile çarpsın. O zaman
$$ A \nabla u = a_1 \alpha \, r^{\alpha - 1} \cos \theta \, e_r - a_0 \, r^{\alpha - 1} \sin \theta \, e_\theta . $$
$r > 0$ için bu alan pürüzsüzdür ve diverjansı $(a_1 \alpha^2 - a_0) \, r^{\alpha - 2} \cos \theta = 0$'dır. $|\nabla u|^2 \le r^{2\alpha - 2}$'dir, bu yerel integrallenebilirdir ve bu yüzden her $B$ yuvarı için $u \in H^1(B)$'dir. $\varphi \in C_c^\infty(B)$ olsun. $\{ r > \varepsilon \}$ üzerinde kısmi integrasyon uygularız. $\{ r = \varepsilon \}$ üzerindeki integral en çok $C \varepsilon \cdot \varepsilon^{\alpha - 1} = C \varepsilon^\alpha \to 0$'dır. Demek ki $\int_B A \nabla u \cdot \nabla \varphi \, dx = 0$'dır. $u$ fonksiyonu $(x_1, x_2)$'ye göre $\alpha$ dereceden homojendir ve $r = 0$'dan uzakta pürüzsüzdür, dolayısıyla $C^{0,\alpha}$'dadır. Daha büyük hiçbir üs olanaklı değildir, çünkü $\theta = 0$ ışını üzerinde $u = r^\alpha$'dır.
:::

::: example ex:edg-four (Kontrast 4 ve kontrast 9)
$a_0 = 1$ ve $a_1 = 4$ için üs $\frac12$'dir (@fig:edg-sharp). $r^{1/2} \cos \theta$ fonksiyonu süreklidir, ama gradyanı sınırsızdır. $a_1 = 9$ için üs $\frac13$'tür. Isı ışınlar boyunca kolay, merkezin çevresinde zor akar. Bu yüzden sıcak yandaki bir ışın içeriye doğru uzun süre sıcak kalır ve farkın büyük bir parçası merkezin yakınında kapanır.
:::

::: figure fig:edg-sharp {fig=n11-edg-sharp width=0.9}
(a) Birim diskte $u = r^{1/2} \cos \theta$'nın düzey eğrileri. (b) $a_0 = 1$ ve $a_1 = 4$ için matris. Her elips, küçük bir çemberin $A$ altındaki görüntüsüdür. Uzun ekseni merkezi gösterir, dolayısıyla $A$'nın orada limiti yoktur.
:::

Demek ki umabileceğimizin en çoğu Hölder sürekliliktir ve $a_1 / a_0 \to \infty$ ise üs $0$'a gitmelidir. Düzlemde $\sqrt{a_0 / a_1}$, Piccinini ve Spagnolo'nun ispatlamadığımız bir teoremi [@piccininispagnolo1972] gereğince, simetrik matrisler arasındaki en kötü durumdur da.

Bir sıçrama her zaman pürüzsüzlüğe mal olmaz.

::: example ex:edg-wall (Yine duvar)
Birim karede $x_1 < \frac12$ için $A = 1$ ve $x_1 > \frac12$ için $A = 4$ olsun; sol kenarda $u = 1$, sağ kenarda $u = 0$ olsun ve ötekilerden akı olmasın. Çözüm yalnızca $x_1$'e bağlıdır ve @ex:ewk-wall örneğininkidir: eğimler $-1.6$ ve $-0.4$'tür. Lipschitz'dir, bu da $1$ üssü demektir. Düz bir ara yüz $\nabla u$'yu kırar, ama daha çoğunu değil. @fig:edg-opening içindeki tekil noktalar tanelerin köşelerde buluştuğu noktalardır ve @ex:edg-quadrants onların üssünü hesaplar.
:::

::: check chk:edg-opening
1. @prop:edg-sharp-exponent içinde $A$'nın tanımında $a_0$ ve $a_1$'in yerlerini değiştirin. Hangi üssü elde edersiniz? Bu, önermenin son cümlesiyle çelişir mi?
2. @prop:edg-sharp-exponent neden Meyers teoremiyle çelişmez? $n = 2$ ise hangi $p$ için $\nabla u \in L^p(B_1)$'dir?
3. $G(p) = \sqrt{1 + |p|^2}$ için $1$ boyutunda $D^2 G$'yi hesaplayın. @eq:edg-convex geçerli midir?
:::
