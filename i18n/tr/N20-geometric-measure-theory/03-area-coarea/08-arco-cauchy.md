---
title: Cauchy formülü
source: content/N20-geometric-measure-theory/03-area-coarea/08-arco-cauchy.md
source_hash: "7c9c9a01"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir küpün gölgesi ortalama olarak ne kadar büyüktür? Gökyüzünün rastgele bir yerindeki güneş, bir yüzün alanının $1$ ile $\sqrt3$ katı arasında gölgeler düşürür. Cauchy formülü, her dışbükey cisim için ortalamayı yüzeyin alanından verir.

$\mathbb{R}^n$ içindeki bir *dışbükey cisim*, iç noktaları olan kompakt dışbükey bir $K$ kümesidir. Bir $e$ birim vektörü için $\pi_e$, $e^\perp$ üzerine ortogonal izdüşüm olsun; burada $e^\perp$, $e$'ye ortogonal olan vektörlerin uzayıdır. $\pi_e(K)$ kümesi, $K$'nin $e$ yönündeki *gölgesi*dir. Bu, $n - 1$ boyutlu bir uzayın kompakt dışbükey bir alt kümesidir. $e^\perp$ uzayının alt kümelerini $\mathcal{H}^{n-1}$ ile ölçeriz.

## Katlılıkla gölgeler

::: lemma lem:arco-shadow (Bir yönden görünen alan)
$K \subset \mathbb{R}^n$ bir dışbükey cisim olsun, $n \ge 2$. O zaman $\mathcal{H}^{n-1}(\partial K) < \infty$ olur ve $\partial K$ üzerinde, $|\nu| = 1$ olan, $\mathcal{H}^{n-1}$'e göre hemen her noktada $\partial K$'ye normal olan ve şu eşitliği sağlayan bir $\nu$ Borel dönüşümü vardır:
$$ \int_{\partial K} |\nu(x) \cdot e| \, d\mathcal{H}^{n-1}(x) = 2 \, \mathcal{H}^{n-1}(\pi_e(K)) \qquad \text{her birim vektör için: } e . $$ {#eq:arco-shadow}
:::

::: proof
*Gölgenin bir noktası üzerindeki $\partial K$ noktaları.* $q$, $\pi_e(K)$'nin bağıl içinin bir noktası olsun. $K$'nin içinin görüntüsü $e^\perp$ uzayının dışbükey açık bir alt kümesidir ve $\pi_e(K)$ içinde yoğundur. Demek ki bu görüntü bağıl içtir ve $q + \mathbb{R} e$ doğrusu $K$'nin bir $x$ iç noktasını içerir. Doğru, $K$ ile uç noktaları $a \ne b$ olan bir doğru parçasında kesişir ve bu uç noktalar $\partial K$ içindedir. $a$ ile $x$ arasındaki ya da $x$ ile $b$ arasındaki bir nokta $K$'nin bir iç noktasıdır, çünkü $x$ çevresindeki küçük bir yuvar ile bir uç nokta, $K$ içinde dışbükey bir küme gerer. Demek ki $q$'nun üzerinde $\partial K$'nin tam olarak iki noktası bulunur.

Gölgenin diğer noktaları onun bağıl sınırını oluşturur ve bu sınırın ölçüsü $0$'dır. Bunu görmek için $C$, $0$ noktası iç noktası olan $n - 1$ boyutlu kompakt dışbükey bir küme olsun. O zaman her pozitif $\lambda < 1$ için $\lambda C$ kümesi, $C$'nin içinin bir alt kümesidir. Buna göre $\partial C \subset C \setminus \lambda C$ olur ve bu farkın ölçüsü $(1 - \lambda^{n-1}) \, \mathcal{H}^{n-1}(C)$'dir. $\lambda \to 1$ alalım. Böylece şunu buluruz:
$$ \int_{e^\perp} \mathcal{H}^0 \big( \partial K \cap \pi_e^{-1}(q) \big) \, d\mathcal{H}^{n-1}(q) = 2 \, \mathcal{H}^{n-1}(\pi_e(K)) . $$ {#eq:arco-two-points}

*Normal.* $K$'nin içi sınırlı, dışbükey ve açık bir kümedir, bu yüzden bir Lipschitz bölgesidir (@ex:esb-domains). Dolayısıyla $\partial K$, ayrık Borel kümelerinin sonlu bir birleşimidir ve bu kümelerin her biri, bir dönmeden sonra bir Lipschitz fonksiyonunun grafiğinin bir parçasıdır. $\Phi(p) = (p, u(p))$, $p \in P$, böyle bir parça olsun ve $u$'nun türevlenebilir olduğu yerde şunu koyalım:
$$ \nu(\Phi(p)) = \frac{(-Du(p), 1)}{\sqrt{1 + |Du(p)|^2}} $$ {#eq:arco-normal}
Ölçüsü $0$ olan bir küme oluşturan diğer noktalarda $\nu$, sabit tutulan herhangi bir birim vektör olsun. @eq:arco-normal ile verilen vektör $\partial_i \Phi(p)$ vektörlerine ortogonaldir. $P$ kümesi sınırlıdır ve $J\Phi$ sınırlıdır, bu yüzden $\mathcal{H}^{n-1}(\partial K) < \infty$ olur.

*İki alan formülü.* $M = D\Phi(p)$ bir $n \times (n-1)$ matrisi olsun ve $\nu = \nu(\Phi(p))$ olsun. $e$ ek sütununu taşıyan $(M, e)$ matrisinin determinantı $\pm J_M \, (\nu \cdot e)$'dir. Bunu görmek için $e$'nin yerine $(\nu \cdot e) \, \nu$ koyun; bu vektörün $e$'den farkı $M$'nin sütunlarının bir bileşimidir. Ayrıca $\det (M, \nu)^2 = \det M^{\mathsf T} M$ olduğuna dikkat edin. Diğer sütunlardan $e$'nin katlarını çıkarırsak, determinantı aynı olan $(\pi_e M, e)$ matrisini elde ederiz. Bu determinantın mutlak değeri $J_{\pi_e M}$'dir. Böylece şu elde edilir:
$$ J(\pi_e \circ \Phi) = |\nu \cdot e| \, J\Phi \qquad \text{hemen her yerde, küme: } P . $$ {#eq:arco-tilt}
$P$ üzerinde $\pi_e \circ \Phi$ için alan formülü, sol tarafın integralinin $\mathcal{H}^0(\Phi(P) \cap \pi_e^{-1}(q))$ ifadesinin $q \in e^\perp$ üzerindeki integrali olduğunu söyler. $\Phi$ için @eq:arco-change-injective gereğince sağ tarafın integrali, $|\nu \cdot e|$'nin $\Phi(P)$ üzerindeki integralidir. $\partial K$'nin parçaları üzerinden toplayın ve @eq:arco-two-points eşitliğini kullanın.
:::

$|\nu \cdot e|$ çarpanı, normal ile ışığın yönü arasındaki açının kosinüsünün mutlak değeridir. Bir yüzeyin eğik bir parçasının gölgesi bu çarpan oranında daha küçüktür.

## Bütün yönler üzerinden ortalama

::: theorem thm:arco-cauchy (Cauchy yüzey alanı formülü)
$K \subset \mathbb{R}^n$ bir dışbükey cisim olsun, $n \ge 2$, ve $\sigma$, $S^{n-1}$'in yüzey ölçüsü olsun. O zaman şu eşitlik geçerlidir:
$$ \mathcal{H}^{n-1}(\partial K) = \frac{1}{\omega_{n-1}} \int_{S^{n-1}} \mathcal{H}^{n-1}(\pi_e(K)) \, d\sigma(e) . $$ {#eq:arco-cauchy}
:::

Bu formüle **Cauchy yüzey alanı formülü** (Cauchy's surface area formula) denir. Gölgelerin ortalaması, integralin $\sigma(S^{n-1}) = n \omega_n$ sayısına bölümüdür. Demek ki alan, ortalama gölgenin $\frac{n \omega_n}{\omega_{n-1}}$ katıdır. Bu çarpan düzlemde $\pi$, uzayda $4$'tür.

::: proof
Bir $\nu$ birim vektörü için $c(\nu) = \int_{S^{n-1}} |\nu \cdot e| \, d\sigma(e)$ olsun. $\sigma$ dönmeler altında değişmez olduğundan (@thm:cvar-polar), $c(\nu) = c$ değeri $\nu$'ye bağlı değildir. $c$'yi birim yuvardan buluruz. $K = \overline{B}(0, 1)$ için @lem:arco-shadow içindeki normal, $x \in S^{n-1}$ noktasında $\pm x$'tir ve gölgeler $n - 1$ boyutlu birim yuvarlardır. Küre üzerinde $\sigma = \mathcal{H}^{n-1}$ olduğundan (@prop:arco-surfaces) lemma şunu verir:
$$ c = \int_{S^{n-1}} |x \cdot e| \, d\sigma(x) = 2 \omega_{n-1} . $$ {#eq:arco-cosine}
Şimdi $K$ herhangi bir dışbükey cisim olsun. @eq:arco-shadow eşitliğinin $e \in S^{n-1}$ üzerinden integralini alın ve sonlu ölçülere göre olan integrallerin sırasını değiştirin (@thm:fub-tonelli):
$$ 2 \int_{S^{n-1}} \mathcal{H}^{n-1}(\pi_e(K)) \, d\sigma(e) = \int_{\partial K} c \, d\mathcal{H}^{n-1} = 2 \omega_{n-1} \, \mathcal{H}^{n-1}(\partial K) . $$
:::

$n = 1$ için bir dışbükey cisim bir doğru parçasıdır, sınırının iki noktası vardır ve iki gölgesi birer noktadır. O zaman formül $2 = 1 + 1$ olarak okunur.

::: example ex:arco-cube (Bir küpün ortalama gölgesi)
$K = [0, 1]^3$ olsun. $e_i$'ye ortogonal olan iki yüz üzerinde $|\nu \cdot e| = |e_i|$ olur; burada artık $e = (e_1, e_2, e_3)$'tür. Buna göre @eq:arco-shadow gölgeyi $|e_1| + |e_2| + |e_3|$ olarak verir. Gölge bir ayrıt boyunca $1$, bir yüzün köşegeni boyunca $\sqrt2$ ve küpün köşegeni boyunca $\sqrt3$'tür (@fig:arco-shadow). $|e_i|$'nin küre üzerindeki ortalaması $\frac{2 \omega_2}{4\pi} = \frac12$'dir. Demek ki ortalama gölge $\frac32$'dir ve bu $\frac64$'tür, yani küpün alanının dörtte biridir.
:::

::: figure fig:arco-shadow {fig=n20-arco-shadow width=0.95}
Işık yukarıdan gelirken birim küpün bir zemin üzerindeki üç gölgesi. Işık (a) bir ayrıt, (b) bir yüzün köşegeni, (c) küpün köşegeni boyunca düşer. Gölgelerin alanları $1$, $\sqrt2$ ve $\sqrt3$'tür.
:::

::: corollary cor:arco-monotone (Bir başkasının içindeki dışbükey cisim)
$K \subset K'$, $\mathbb{R}^n$ içinde dışbükey cisimler olsun, $n \ge 2$. O zaman $\mathcal{H}^{n-1}(\partial K) \le \mathcal{H}^{n-1}(\partial K')$ olur.
:::

::: proof
Her $e$ için $\pi_e(K) \subset \pi_e(K')$ olur. $e$ üzerinden integral alın ve @eq:arco-cauchy eşitliğini kullanın.
:::

İçteki cisim dışbükey olmalıdır. Birim disk içinde birçok ince sivri ucu olan bir yıldızın sınırı istediğiniz kadar uzun olabilir. İspat @eq:arco-two-points eşitliğinde bozulur: bir doğru sınırla ikiden fazla noktada kesişebilir.

Dıştaki kümenin dışbükey olması gerekmez. $K'$, $K$ dışbükey cismini içeren herhangi bir kompakt küme olsun. $\pi$, her noktayı $K$'nin ona en yakın noktasına göndersin. @thm:lsp-projection teoreminin 2. maddesindeki eşitsizlikler $x$ ve $x'$ noktaları için yazılıp toplanınca $|\pi x - \pi x'|^2 \le (x - x') \cdot (\pi x - \pi x')$ verir. Demek ki $\pi$'nin sabiti $1$'dir. $x \in \partial K$ için, $x$'ten geçen ve $K$'yi bir tarafında bırakan bir hiperdüzlem ile $x$'ten çıkan, bu hiperdüzleme ortogonal olan ve diğer tarafta kalan ışını alın. Bu ışının bütün noktalarına en yakın nokta $x$'tir. Işın $K'$ kümesinden $\partial K'$'nin bir noktasında çıkar. Demek ki $\pi$, $\partial K'$ kümesini $\partial K$ üzerine örten olarak gönderir ve @prop:haus-lipschitz eşitsizliği verir.

::: check chk:arco-cauchy
1. Cauchy formülü düzlemde $r$ yarıçaplı bir disk için ve dışbükey bir çokgenin gölgelerinin uzunlukları için ne söyler?
2. $\mathbb{R}^3$ içinde alanı $4\pi$ olan hangi dışbükey cisimlerin ortalama gölgesi $\pi$'dir?
3. @thm:arco-cauchy teoreminin ispatı birim yuvarı nerede kullanır?
:::
