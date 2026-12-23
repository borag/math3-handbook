---
title: "Türev kuralları"
source: content/N11-elliptic-equations/01-sobolev-spaces/05-esb-calculus.md
source_hash: "9171d48b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Çarpımlar ve bileşkeler

Zayıf türevler, her terimin bir anlamı olur olmaz, alışılmış kurallara uyar.

::: proposition prop:esb-chain (Çarpım ve zincir kuralı)
$1 \le p < \infty$ olsun.

1. $u$ ve $v$, $W^{1,p}(U)$'da ve sınırlıysa $uv \in W^{1,p}(U)$ ve $\partial_i (uv) = u \, \partial_i v + v \, \partial_i u$'dur.
2. $|f'| \le M$ olan $f \in C^1(\mathbb{R})$ verilsin ve $U$'nun ölçüsü sonsuzsa $f(0) = 0$ olsun. $u \in W^{1,p}(U)$ ise $f(u) \in W^{1,p}(U)$ ve $\partial_i f(u) = f'(u) \, \partial_i u$'dur.
:::

::: proof
*Madde 1.* $\varphi$ bir test fonksiyonu olsun ve desteğinin yakınında $u_\varepsilon = u * \rho_\varepsilon$ ve $v_\varepsilon = v * \rho_\varepsilon$ olsun. Bu pürüzsüz fonksiyonlar için şu geçerlidir:
$$ \int_U u_\varepsilon v_\varepsilon \, \partial_i \varphi \, dx = -\int_U (u_\varepsilon \, \partial_i v_\varepsilon + v_\varepsilon \, \partial_i u_\varepsilon) \, \varphi \, dx . $$
Bir $\varepsilon \to 0$ dizisi boyunca hemen her yerde $u_\varepsilon \to u$ ve $\varphi$'nin desteğinin yakınında $L^p$'de $\partial_i v_\varepsilon \to \partial_i v$'dir. Ayrıca $|u_\varepsilon| \le \lVert u \rVert_{L^\infty}$'dur. Demek ki $\varphi$'nin desteğinin yakınında $L^1$'de
$$ u_\varepsilon \, \partial_i v_\varepsilon - u \, \partial_i v = u_\varepsilon (\partial_i v_\varepsilon - \partial_i v) + (u_\varepsilon - u) \, \partial_i v \to 0 $$
olur: birinci terim $u_\varepsilon$'un sınırı gereğince, ikincisi baskın yakınsaklık gereğince. Öteki terimler benzerdir. Limitte iddiayı elde ederiz ve çarpım kuralının sağ tarafı $L^p(U)$'dadır.

*Madde 2.* @thm:esb-meyers-serrin gereğince $W^{1,p}(U)$'da $u_j \to u$ olan pürüzsüz $u_j$'ler vardır ve bir alt diziye geçtikten sonra hemen her yerde $u_j \to u$'dur. Ortalama değer teoremi gereğince $|f(u_j) - f(u)| \le M |u_j - u|$'dur, dolayısıyla $L^p(U)$'da $f(u_j) - f(u) \to 0$'dır. Gradyanlar için
$$ f'(u_j) \nabla u_j - f'(u) \nabla u = f'(u_j) (\nabla u_j - \nabla u) + \big( f'(u_j) - f'(u) \big) \nabla u , $$
eşitliği vardır ve iki terim de $L^p(U)$'da $0$'a yakınsar; ikincisi $2M |\nabla u|$ sınırıyla baskın yakınsaklık gereğince. Şimdi $f(u_j)$ için @eq:esb-weak-derivative eşitliğinde limite geçin. Son olarak $|f(u)| \le |f(0)| + M|u|$'dur ve bu $L^p(U)$'dadır.
:::

## Pozitif kısım

Bir fonksiyonu bir yükseklikte kesmek bu kitabın en yararlı işlemidir, çünkü denklemin hiçbir pürüzsüzlüğünü gerektirmez. Bir $t$ sayısı için $t_+ = \max(t, 0)$ ve $t_- = \max(-t, 0)$ olsun; o zaman $t = t_+ - t_-$ ve $|t| = t_+ + t_-$'dir. $t_+$ fonksiyonu $C^1$ sınıfından değildir. Köşesi zarar vermez.

::: lemma lem:esb-truncation (Kesme)
$1 \le p < \infty$ ve $u \in W^{1,p}(U)$ olsun.

1. $u_+$, $u_-$ ve $|u|$ fonksiyonları $W^{1,p}(U)$'dadır. $\{u > 0\}$ üzerinde hemen her yerde $\nabla u_+ = \nabla u$, $\{u \le 0\}$ üzerinde hemen her yerde $\nabla u_+ = 0$'dır.
2. Her $c \in \mathbb{R}$ için $\{u = c\}$ üzerinde hemen her yerde $\nabla u = 0$'dır.
3. $k \ge 0$ için $\min(u, k)$ ve $(u - k)_+$ fonksiyonları $W^{1,p}(U)$'dadır. Gradyanları sırasıyla $\{u < k\}$ üzerinde ve $\{u > k\}$ üzerinde $\nabla u$, başka yerlerde $0$'dır.
:::

::: proof
*Madde 1.* $\varepsilon > 0$ için, $t > 0$ iken $f_\varepsilon(t) = \sqrt{t^2 + \varepsilon^2} - \varepsilon$ ve $t \le 0$ iken $f_\varepsilon(t) = 0$ olsun. Bu fonksiyon $C^1$ sınıfındandır; $f_\varepsilon(0) = 0$ ve $0 \le f_\varepsilon' < 1$'dir. @prop:esb-chain gereğince şu geçerlidir:
$$ \int_U f_\varepsilon(u) \, \partial_i \varphi \, dx = -\int_{\{u > 0\}} \frac{u}{\sqrt{u^2 + \varepsilon^2}} \, \partial_i u \, \varphi \, dx . $$
$\varepsilon \to 0$ iken $f_\varepsilon(u) \to u_+$ olur ve kesir $1$'e yakınsar. İntegrantlar en çok $|u \, \partial_i \varphi|$ ve $|\varphi \, \partial_i u|$'dur. Demek ki $u_+$'nın zayıf türevi $\mathbf{1}_{\{u > 0\}} \partial_i u$'dur. Sonra $u_- = (-u)_+$ ve $|u| = u_+ + u_-$ eşitliklerini kullanın.

*Madde 2.* $c = 0$ için 1. madde $\nabla u = \nabla u_+ - \nabla u_- = \mathbf{1}_{\{u \ne 0\}} \nabla u$ verir. Başka bir $c$ için bunu, sabitlerin $W^{1,p}$'de olduğu $B \Subset U$ yuvarları üzerinde $u - c$ için kullanın.

*Madde 3.* Her $B \Subset U$ yuvarı üzerinde, $u - k$ için 1. madde $(u - k)_+$'nın gradyanını verir. $0 \le (u - k)_+ \le u_+$ olduğundan bu fonksiyon $L^p(U)$'dadır. Ayrıca $\min(u, k) = u - (u - k)_+$'dır.
:::

@fig:esb-truncation bu işlemleri gösteriyor. 2\. madde gereğince, 3. maddede $\{u = k\}$ kümesini hangi tarafta saydığımız önemli değildir.

::: figure fig:esb-truncation {fig=n11-esb-truncation width=0.95}
Bir aralık üzerinde bir $u$ fonksiyonu, $u_+$ pozitif kısmı ve $k$ yüksekliğindeki bir kesimin iki parçası olan $\min(u, k)$ ve $(u - k)_+$.
:::

::: example ex:esb-split (Enerji bir yükseklikte ikiye ayrılır)
$u \in H^1(U)$ ve $k \ge 0$ için $v = \min(u, k)$ ve $w = (u - k)_+$ olsun. O zaman $u = v + w$'dir ve hemen her yerde $\nabla v \cdot \nabla w = 0$'dır, çünkü her noktada ikisinden biri $0$'dır. Demek ki $\int |\nabla u|^2 = \int |\nabla v|^2 + \int |\nabla w|^2$'dir. Bölüm 9 bunu sonsuz çoklukta yükseklikte kullanır.
:::

## Lipschitz fonksiyonları ve değişken değiştirmeler

::: proposition prop:esb-lipschitz (Lipschitz fonksiyonları)
1. $u$, $U$'nun her kompakt alt kümesi üzerinde Lipschitz olsun. O zaman $u$'nun bir zayıf gradyanı vardır ve hemen her yerde klasik gradyana eşittir. $U$ üzerinde $|u(x) - u(y)| \le L|x - y|$ ise hemen her yerde $|\nabla u| \le L$'dir.
2. $B$ bir yuvar olsun. Bir $u \in L^\infty(B)$ fonksiyonunun $W^{1,\infty}(B)$'de olması, ancak ve ancak hemen her yerde bir Lipschitz fonksiyonuyla aynıysa geçerlidir. En küçük Lipschitz sabiti, sıfır ölçülü kümeler farkıyla, $|\nabla u|$'nun supremumudur.
:::

::: proof
*Madde 1.* $\varphi$ bir test fonksiyonu olsun. $\varphi$'nin desteği için bir kesme fonksiyonuyla çarpılıp $0$ ile genişletildikten sonra $u$, $\mathbb{R}^n$ üzerinde bir Lipschitz fonksiyonudur. Rademacher teoremi (@prop:phj-rademacher) gereğince $\frac{u(x + h e_i) - u(x)}{h}$ oranları hemen her $x$ için $\partial_i u(x)$'e yakınsar. Lipschitz sabitiyle sınırlıdırlar. Değişkenin bir kaydırması şunu verir:
$$ \int \frac{u(x + he_i) - u(x)}{h} \, \varphi(x) \, dx = -\int u(x) \, \frac{\varphi(x) - \varphi(x - he_i)}{h} \, dx , $$
ve $h \to 0$ için baskın yakınsaklık @eq:esb-weak-derivative eşitliğini verir. $u$'nun türevlenebilir olduğu bir noktada $|\nabla u|$, $\nabla u$ yönündeki eğimdir, dolayısıyla en çok $L$'dir.

*Madde 2.* Bir yön 1. maddedir. $u \in W^{1,\infty}(B)$ olsun ve hemen her yerde $|\nabla u| \le L$ olsun. Aynı merkezli daha küçük bir yuvar üzerinde küçük $\varepsilon$'lar için $|\nabla (u * \rho_\varepsilon)| = |(\nabla u) * \rho_\varepsilon| \le L$'dir. Bir yuvar dışbükeydir, dolayısıyla orada $L$, $u * \rho_\varepsilon$'un bir Lipschitz sabitidir. $\varepsilon \to 0$ için, sıfır ölçülü bir kümenin dışındaki bütün $x, y$'ler için $|u(x) - u(y)| \le L|x - y|$ elde ederiz. Demek ki $u$, hemen her yerde bir Lipschitz fonksiyonuyla aynıdır.
:::

Yuvarın yerine herhangi bir dışbükey açık küme konabilir, ama önerme her açık küme için doğru değildir. @pit:esb-boundary-smooth kutusunun yarıklı diskinde $u$'nun gradyanı sınırlıdır ve yarığın yakınında $u$, bir tarafta $0$'a, öteki tarafta $2\pi$'ye yakındır.

Bir sınırı düzleştirmek ya da bir fonksiyonu yansıtmak için, köşeleri olan dönüşümlerle değişken değiştiririz. Açık kümeler arasında birebir örten bir $\Phi \colon V \to U$ dönüşümüne, şunu sağlayan bir $M \ge 1$ sabiti varsa **bi-Lipschitz dönüşüm** (bi-Lipschitz map) denir:
$$ \frac1M |x - y| \le |\Phi(x) - \Phi(y)| \le M |x - y| \qquad \text{şunların hepsi için: } x, y \in V . $$

::: proposition prop:esb-change (Değişken değiştirme)
$\Phi \colon V \to U$, sabiti $M$ olan bir bi-Lipschitz dönüşüm, $1 \le p < \infty$ ve $u \in W^{1,p}(U)$ olsun. O zaman $u \circ \Phi \in W^{1,p}(V)$'dir, hemen her yerde $\nabla(u \circ \Phi) = D\Phi^T \, (\nabla u \circ \Phi)$'dir ve $\lVert u \circ \Phi \rVert_{W^{1,p}(V)} \le C \lVert u \rVert_{W^{1,p}(U)}$'dur. $C$ sabiti yalnızca $n$, $p$ ve $M$'ye bağlıdır.
:::

::: proof
*Ölçü.* $U$'da, kenarı $s$ olan bir küp, merkezi küpte ve yarıçapı $\sqrt n \, s$ olan bir yuvarın içindedir. Demek ki küpün $\Phi^{-1}$ altındaki görüntüsü, yarıçapı $\sqrt n M s$ olan bir yuvarın içindedir. Lipschitz dönüşümleri sıfır ölçülü kümeleri korur (@thm:cvar-lipschitz-null). Küçük küplerle örtmeler, $C_1 = \omega_n n^{n/2} M^n$ ile, her ölçülebilir $A \subseteq U$ için $|\Phi^{-1}(A)| \le C_1 |A|$ verir. Buradan önce basit fonksiyonlar için, sonra bütün ölçülebilir $g \ge 0$'lar için $\int_V g \circ \Phi \, dx \le C_1 \int_U g \, dx$ çıkar.

*Pürüzsüz fonksiyonlar.* $u \in C^\infty(U) \cap W^{1,p}(U)$ olsun. O zaman $u \circ \Phi$, $V$'nin kompakt alt kümeleri üzerinde Lipschitz'dir. $\Phi$'nin bileşenleri Lipschitz'dir, dolayısıyla $\Phi$ hemen her yerde türevlenebilirdir. Orada klasik zincir kuralı formülü verir ve @prop:esb-lipschitz gereğince bu, zayıf gradyandır. $D\Phi$'nin elemanları en çok $M$'dir ve ilk adım kestirimi verir.

*Bütün fonksiyonlar.* Böyle $u_j$'lerle $W^{1,p}(U)$'da $u_j \to u$ olsun. Kestirim gereğince $(u_j \circ \Phi)$, $W^{1,p}(V)$'de bir Cauchy dizisidir. İlk adım gereğince $L^p(V)$'de $u_j \circ \Phi \to u \circ \Phi$ ve $\nabla u_j \circ \Phi \to \nabla u \circ \Phi$'dir. Demek ki formül ve kestirim $u$ için geçerlidir.
:::

::: check chk:esb-calculus
1. $u \in H^1(U)$ olsun. $\nabla (u^2)$ hangi fonksiyondur ve $u$ sınırlıysa hangi uzaydadır?
2. $(\sin x)_+$'nın $(-\pi, \pi)$ üzerinde zayıf türevini hesaplayın.
3. $u \in H^1(U)$ ve $\int_U \nabla u \cdot \nabla u_- \, dx \ge 0$ olsun. $\nabla u_-$ için ne çıkar?
:::
