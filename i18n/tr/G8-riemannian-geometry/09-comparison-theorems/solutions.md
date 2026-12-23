---
title: "Çözümler"
source: content/G8-riemannian-geometry/09-comparison-theorems/solutions.md
source_hash: "eda0d895"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:rtop-opening
1. $k = 1$ için @eq:rtop-cosines gereğince $\cos c = \cos a \cos b + \sin a \sin b \cos\alpha$'dır. $a = b = \frac{\pi}{2}$ için bu $\cos\alpha$'dır, dolayısıyla $c = \alpha$'dır. $a = \pi$ için $-\cos t$'dir, dolayısıyla her $\alpha$ için $c = \pi - t$'dir: birinci kenar karşıt noktada biter.
2. $3^2 + 4^2 = 5^2$ olduğundan $\angle_0(3, 4, 5) = 90°$'dir. Kenarları $0.3$, $0.4$, $0.5$ olan üçgenin $k = 0$ için açısı aynıdır. $k = 1$ için kenarları $0.3$, $0.4$ ve açısı $90°$ olan menteşede $\cos c = \cos 0.3 \cos 0.4$'tür, dolayısıyla $c = 0.49510 < 0.5$'tir. $\operatorname{side}_1$ açıyla arttığından $\angle_1(0.3, 0.4, 0.5)$, $90°$'den büyüktür.
3. $\hat{y}(t) = \frac12(a^2 + t^2 - 2at\cos\alpha)$'dır. Dolayısıyla $\hat{y}'' = 1$, $\hat{y}(0) = \frac{a^2}{2} = \mathrm{md}_0(a)$ ve $\hat{y}'(0) = -a\cos\alpha$'dır.
:::

::: answer chk:rtop-hessian
1. İkisi de. 1\. madde $k = 1$ ile $\operatorname{Cut}(p)$'nin dışında, yani $r < \frac{\pi}{2}$ için geçerlidir ve $\operatorname{Hess} r \le \cot r \, (g - dr^2)$ verir. 2\. madde $k = 4$ ile, $r < D_4 = \frac{\pi}{2}$ için geçerlidir ve bu yine tanım bölgesinin tamamıdır. $\operatorname{Hess} r \ge 2\cot 2r \, (g - dr^2)$ verir.
2. 1\. maddede $r < D_k$ eşitsizliği bir sonuçtur: daha büyük bir eğrilik en geç $D_k$'de eşlenik noktalar getirir. 2\. maddede manifold $D_k$'den sonra sürebilir. Örneğin $K = 0 \le k$, her $k > 0$ için $\mathbb{R}^n$'de geçerlidir, ama $\mathrm{sn}_k(D_k) = 0$'dır, dolayısıyla sağ tarafın orada anlamı yoktur.
3. Bu, $k = 0$ için @eq:rtop-md-hessian eşitsizliğidir. $\partial_r$ üzerinde her zaman eşitlik vardır. $t \le t_0$ olan bütün $\sigma \ni \gamma'(t)$ düzlemleri için $K(\sigma) = 0$ ise $\gamma$ boyunca $t_0$'a kadar bütün yönlerde eşitlik vardır. Bu gereklidir de: $t_0$'daki normal vektörler üzerinde $\operatorname{Hess} r = \frac{1}{r}$ ise @lem:rtop-sturm lemmasının son cümlesi gereğince her $E$ paralel normal birim alanı için $(0, t_0)$ üzerinde $K(E, \gamma') = 0$'dır.
:::

::: answer chk:rtop-rauch
1. $|\tilde{J}| = t|\tilde{J}'(0)|$ olan ve eşlenik noktası bulunmayan $\tilde{M} = \mathbb{R}^n$ ile karşılaştırın. Demek ki bütün $t$'ler için $|J(t)| \ge t|J'(0)|$'dır ve $\frac{|J(t)|}{t}$ artandır.
2. Eğriliği büyük olanın, yani $\tilde{M}$'nin. $\tilde{M} = S^2$ ve $M = \mathbb{R}^2$ olsun. O zaman $M$'nin eşlenik noktası yoktur, ama $t > \pi$ için $\frac{|J|}{|\tilde{J}|} = \frac{t}{|\sin t|}$ oranı bazı aralıklar üzerinde artan değildir. Demek ki $\tilde\gamma$'nın ilk eşlenik noktasından sonra sonuç yanlıştır.
3. Burada $1 \le K \le 4$'tür, dolayısıyla sınırlar $\frac{\pi}{2}$ ve $\pi$'dir. Bütün jeodeziklerin ilk eşlenik noktası $\frac{\pi}{2}$'dedir (@ex:jac-cpn), çünkü her $\gamma'$, eğriliği $4$ olan bir düzlemin içindedir. Demek ki yalnızca alt sınır ortaya çıkar.
:::

::: answer chk:rtop-statement
1. $k = 0$ ile @thm:rtop-toponogov gereğince en çok $\sqrt{3^2 + 4^2} = 5$'tir. Düzlemde $5$'tir.
2. Çevre $3 < 2\pi$'dir. Demek ki her açı en az $\angle_1(1, 1, 1) = 69.465°$'dir.
3. Manifoldun tamamı üzerinde hayır. Küçük bir yuvar üzerinde ters yöndeki eşitsizlik geçerlidir (@cor:rtop-ball). Düz bir simit üzerinde $K \le 0$'dır, ama uzun bir menteşenin uç uzaklığı en çok çaptır ve bu yüzden düzlemdekinden küçüktür.
:::

::: answer chk:rtop-proof
1. $\operatorname{Hess} r_1$'in @thm:rtop-hessian ile kestiriminde ve @thm:svar-bonnet-myers ile $a, \ell \le D_k$'de. $k = 1$ ile uzunluğu $10$ olan bir çember üzerinde birinci kestirim hiçbir şey söylemez, çünkü normal yön yoktur, ikincisi ise yanlıştır.
2. $t_0 < t_1$ olsun ve $h$, $h(t_0) = u(t_0)$ ve $h(t_1) = u(t_1)$ olan doğrusal fonksiyon olsun. O zaman $u - h$, destek fonksiyonları anlamında $(u - h)'' \le 0$'ı sağlar. $[t_0, t_1]$'in uçlarında $0$'dır. $k = 0$ için @lem:rtop-minimum gereğince, $[0, t_1 - t_0]$'a kaydırılan bir aralık üzerinde, arada $u \ge h$'dir. Demek ki $u$ içbükeydir.
3. $c$'nin $p$'nin kesim noktaları kümesiyle karşılaştığı yerde türevlenebilir değildir ve bir destek fonksiyonu $C^2$ sınıfından olmalıdır.
:::

::: answer chk:rtop-klingenberg
1. Metriği $4$ ile çarpın. O zaman $0 < K \le 1$'dir ve injektiflik yarıçapı en az $\pi$'dir. Eski metrikte $\operatorname{inj}(M) \ge \frac{\pi}{2}$'dir. $p$'nin bir kesim noktasının $p$'ye uzaklığı en az bu sayıdır, dolayısıyla $\operatorname{diam} M \ge \frac{\pi}{2}$ de geçerlidir.
2. $K > 0$, daha kısa ilmekler veren @lem:svar-synge içinde kullanılır. $K \le 1$, $i_0 < \pi$ uzaklığına kadar eşlenik nokta olmadığı iddiası için kullanılır.
3. $q$'daki hız vektörü $c'(i_0)$'a ortogonaldir, $c$'nin yarılarının $q$'daki hız vektörleri ise $\pm c'(i_0)$'dır.
:::

::: answer chk:rtop-sphere
1. $S^n$ üzerinde: tanım gereğince kritik olan $p$ ve her birim vektörün $\Gamma_{-p}$'de olduğu $-p$. Başka bir noktanın $p$'ye yalnızca tek bir en kısa jeodeziği vardır, dolayısıyla düzenlidir. $\mathbb{R}P^2$ üzerinde: $p$ ve $p$'ye uzaklığı $\frac{\pi}{2}$ olan bütün noktalar. Böyle bir noktanın $p$'ye, yönleri zıt olan iki en kısa jeodeziği vardır.
2. Adım 1'de, $\cos D < 0$ için. $D = \frac{\pi}{2}$ için @eq:rtop-angle, $a$ ya da $b$, $\frac{\pi}{2}$ ise $\alpha = \frac{\pi}{2}$'ye izin verir.
3. Metriği $3.9$ ile çarpın. O zaman $\frac{1}{3.9} \le K \le 1$ ve $\frac{1}{3.9} > \frac14$'tür. Çift sayı olan $n$ için ispatı burada eksiksiz olan @thm:rtop-sphere gereğince $M$, $S^4$'e homeomorftur.
:::

::: answer chk:rtop-nonnegative
1. Evrensel örtü düzlemdir ve $\Gamma$ ötelemelerden oluşur. Düzlem için $\Gamma = \{1\}$'dir ve üreteç yoktur. Silindir için $\Gamma \cong \mathbb{Z}$'dir: en kısa eleman bir üreteçtir, dolayısıyla tek bir üreteç vardır. Simit için $\Gamma$ bir kafestir ve bir en kısa $g_1$ vektörü ile $\mathbb{Z}g_1$'in dışında bir en kısa $g_2$ vektörü onu üretir. (Üretmezse, başka bir vektörü $g_1$ ve $g_2$'nin tam sayı katlarıyla, $|x|, |y| \le \frac12$ olan $xg_1 + yg_2$'ye indirgeyin. Bu, $g_2$'den kısadır. Dolayısıyla $\mathbb{Z} g_1$'dedir ve ilk vektör $g_1$ ve $g_2$ ile üretilir.) Demek ki iki üreteç vardır.
2. Açıyı veren $|g_i^{-1}g_j| \ge |g_j|$ için. $|g_j|$ sayıları en küçüktür, çünkü $g_i^{-1}g_j$ aynı adımda bir adaydı.
3. $\tilde{M}$'de $g_i$ ve $g_j$ elemanları üç kenarı da en kısa olan bir üçgen verir. $M$'de üç köşenin hepsi $p$'dir ve ilmekler, uçları arasında en kısa jeodezikler değildir. Demek ki @thm:rtop-toponogov onlara uygulanmaz.
:::

::: answer chk:rtop-computing
1. $j$ fonksiyonu jeodezik boyunca bir Jacobi alanının uzunluğudur. $K \le 1.5625$ olduğundan @cor:rtop-conjugate-distance gereğince $(0, 2.5133)$'te sıfırı yoktur. Aradığımız jeodeziğin uzunluğu en çok $a + b$'dir.
2. İki kenarın uzunluğu $1$'dir. Bir $M_k^2$ düzleminde bir yansıma onların yerlerini değiştirir. Elipsoit üzerinde böyle bir izometri yoktur.
3. Uçlar jeodezik boyunca eşlenik ya da hemen hemen eşlenik olabilir. O zaman $j$, $0$'a yakındır ve $v$'nin düzeltmesi büyüktür ya da tanımlı değildir. Yöntem, en kısa olmayan bir jeodezik de bulabilir.
:::

## Alıştırmalar

::: solution exr:rtop-right-angle
Burada $\cos\alpha = 0$'dır. $k = 1$ için $\cos c = \cos^2 1$'dir, dolayısıyla $c = 1.274556$'dır. $k = 0$ için $c = \sqrt2 = 1.414214$'tür. $k = -1$ için $\cosh c = \cosh^2 1$'dir, dolayısıyla $c = 1.513374$'tür.
:::

::: solution exr:rtop-conjugate-bounds
$b = 4$ ve $a = 1$ ile @cor:rtop-conjugate-distance gereğince ilk eşlenik nokta, $[\frac{\pi}{2}, \pi]$ aralığındaki bir uzaklıktadır. $\frac12$ yarıçaplı küre üzerinde $K = 4$ ve uzaklık $\frac{\pi}{2}$'dir. Birim küre üzerinde $K = 1$ ve uzaklık $\pi$'dir.
:::

::: solution exr:rtop-pinching
$c = 1.2$ için kıstırma $1.2^{-4} = 0.48225$'tir (@ex:rtop-spheroid-pinching). $c < 1$ için, $c \le w \le 1$ ile $K = \frac{c^2}{w^4}$'tür. Demek ki $K$, $c^2$'den $c^{-2}$'ye gider ve kıstırma $c = 0.8$ için $c^4 = 0.4096$'dır. İki sayı da $\frac14$'ten büyüktür ve yüzeyler kompakt ve basit bağlantılıdır. Demek ki teorem, metriğin çarpılmasından sonra uygulanır.
:::

::: solution exr:rtop-hexagonal
Kafesin en kısa vektörleri $0°, 60°, \dots, 300°$ açılarındaki altı birim vektördür. $g_1$ bunlardan biri olsun. $g_1$'in alt grubu altısından yalnızca $\pm g_1$'i içerir, dolayısıyla $g_2$ öbür dördünden biridir. Açı $60°$ ya da $120°$'dir. Her durumda $g_1$ ve $g_2$ kafesi üretir: işaretler farkıyla ya iki komşudurlar ya da bir vektör ve ondan sonraki ikinci vektördürler ve böyle iki vektörün arasındaki vektör onların toplamıdır.
:::

::: solution exr:rtop-circle
$T_pM$'nin bir ortonormal tabanıyla $\xi(\theta) = \cos\theta \, e_1 + \sin\theta \, e_2$ olsun. $c(\xi(\theta)) > r$ olan bütün $\theta$'ların $A$ kümesi açıktır, çünkü $c$ süreklidir (@lem:svar-cut-continuous). Demek ki aralıkların bir birleşimidir ya da çemberin tamamıdır. $\theta \mapsto \exp_p(r\xi(\theta))$'nın hız vektörü, $\gamma_\xi$ boyunca $J(0) = 0$ ve $J'(0) = \xi'(\theta)$ olan Jacobi alanı için $J(r)$'dir (@prop:jac-dexp). Bu alan normaldir ve $|J'(0)| = 1$'dir. $\theta \in A$ için $(0, r]$ üzerinde eşlenik nokta yoktur. $M_k^2$'nin bir jeodeziğini, eğriliği küçük olan manifold olarak, $\gamma_\xi$ ile karşılaştırın. @thm:rtop-rauch gereğince $|J(r)| \le \mathrm{sn}_k(r)$'dir. $A$ üzerindeki integral en çok $2\pi \, \mathrm{sn}_k(r)$'dir. $r < \operatorname{inj}(p)$ ise bütün $\xi$'ler için $c(\xi) > r$'dir.
:::

::: solution exr:rtop-revolution
1. Merkezden çıkan bir meridyen boyunca normal olan Jacobi alanları, $E$ paralel olmak üzere, $f(r)E$'nin katlarıdır. Dolayısıyla bir $w \perp \partial_r$ birim vektörü için $\operatorname{Hess} r(w, w) = \frac{f'}{f}$ ve $\operatorname{Hess} r(\partial_r, \cdot) = 0$'dır. $W = f' \, \mathrm{sn}_k - f \, \mathrm{cs}_k$ olsun. O zaman $W(0) = 0$'dır ve $r < D_k$ olduğu sürece $W' = f'' \, \mathrm{sn}_k + kf \, \mathrm{sn}_k = (k - K) f \, \mathrm{sn}_k \le 0$'dır. Demek ki $W \le 0$'dır, yani $\frac{f'}{f} \le \frac{\mathrm{cs}_k}{\mathrm{sn}_k}$'dir. $k > 0$ olsun ve $b > D_k$ olduğunu varsayalım. $W \le 0$ gereğince $\frac{f}{\mathrm{sn}_k}$ oranı $(0, D_k)$ üzerinde azalandır, dolayısıyla $1$'i aşmaz ve $f(D_k) \le 0$'dır. Bu yanlıştır. Demek ki her yerde $r < D_k$'dir.
2. $r_0$'da eşitlik, $W(r_0) = 0$ demektir. $W$, $W(0) = 0$ ile azalan olduğundan $[0, r_0]$ üzerinde $0$'dır. Dolayısıyla orada $W' = 0$ ve $K = k$'dir.
:::

::: solution exr:rtop-equivalent
$|a - b| \le d \le \min(a + b, 2D_k - a - b)$ gerekir. Bu, varsayımlardan çıkar. Dolayısıyla @prop:rtop-cosines gereğince $\alpha_0 = \angle_k(a, b, d)$ açısı tanımlıdır ve $d = \operatorname{side}_k(a, b, \alpha_0)$'dır. $\operatorname{side}_k(a, b, \cdot)$ fonksiyonu $[0, \pi]$ üzerinde kesin artandır. Demek ki $\operatorname{side}_k(a, b, \alpha_0) \le \operatorname{side}_k(a, b, \alpha)$, ancak ve ancak $\alpha_0 \le \alpha$ ise geçerlidir.

Bu, iki kenarı da en kısa ve $a, b < D_k$ olan bir menteşe için 2\. maddeden 1\. maddeyi de verir. $d > 0$ uç uzaklığı $a + b + d < 2D_k$'yi sağlasın. Uçları bir en kısa jeodezikle birleştirin. O zaman 2\. madde $\alpha \ge \angle_k(a, b, d)$ verir.
:::

::: solution exr:rtop-long-sides
Kürenin merkezinden ölçüldüğünde, uzunluğu $\pi$ olan bir kenarın açısı $\frac{3}{2}\pi$'dir. $q = \frac23 e_3$ olsun ve kenarlar $e_1$ ve $e_2$ yönlerinde başlasın. $\frac23(\cos\varphi \, e_3 + \sin\varphi \, e_i)$ noktası $\varphi = \frac32\pi$ için $-\frac23 e_i$'dir. Demek ki uçlar $-\frac23 e_1$ ve $-\frac23 e_2$'dir; merkezdeki açı $\frac{\pi}{2}$ ve uzaklık $\frac23 \cdot \frac{\pi}{2} = \frac{\pi}{3}$'tür. Birim kürede, uzunluğu $\pi$ olan iki kenar da $-q$'da biter, dolayısıyla $\operatorname{side}_1(\pi, \pi, \frac{\pi}{2}) = 0$'dır. $K = \frac94 \ge 1$ ve $b = \pi \le D_1$'dir. Ama hiçbir kenar en kısa değildir, çünkü çap $\frac23\pi < \pi$'dir.
:::

::: solution exr:rtop-angle-sum
$k = 0$ için çevre üzerinde bir koşul yoktur. @thm:rtop-toponogov teoreminin 2\. maddesi gereğince her açı, kenarları aynı olan düzlem üçgeninin açısından küçük değildir ve bu açıların toplamı $\pi$'dir. $K \ge 1$ ve uzunluğu $1$ olan üç kenar için $3$ çevresi $2\pi$'den küçüktür. Demek ki her açı en az $69.465°$ ve toplam en az $208.39°$'dir.
:::

::: solution exr:rtop-diameter-pi
$\gamma$, $p$'den $q$'ya, uzunluğu $\pi$ olan bir en kısa jeodezik ve $\alpha$, $\gamma'(0)$ ile $c'(0)$ arasındaki açı olsun. $k = 1$, $a = \pi$ ve $b = t \le \pi$ ile @thm:rtop-toponogov gereğince $d(q, c(t)) \le \operatorname{side}_1(\pi, t, \alpha)$ elde ederiz. @eq:rtop-cosines gereğince $\cos \operatorname{side}_1(\pi, t, \alpha) = -\cos t$'dir, dolayısıyla bu, her $\alpha$ için $\pi - t$'dir. Öte yandan $d(q, c(t)) \ge d(q, p) - d(p, c(t)) \ge \pi - t$'dir. Demek ki eşitlik vardır. $t = \pi$ için $c(\pi) = q$ elde ederiz. Ayrıca $d(p, c(t)) \ge \pi - (\pi - t) = t$'dir, dolayısıyla $c$, $\pi$ anına kadar en kısadır.
:::

::: solution exr:rtop-horoball
*Limit.* $x \in M$ için $b_T(x) = d(\gamma(T), x) - T$ olsun. $T' > T$ için $d(\gamma(T'), x) \le d(\gamma(T), x) + T' - T$'dir, dolayısıyla $b_T(x)$, $T$ ile azalır. $d(\gamma(T), \gamma(0)) = T$ olduğundan en az $-d(\gamma(0), x)$'tir. Demek ki $b(x)$ limiti vardır. Bir nokta ancak ve ancak bir $T > 0$ için $b_T(x) < 0$ ise $B$'dedir ve bu, ancak ve ancak $b(x) < 0$ ise geçerlidir. Demek ki $M \setminus B = \{b \ge 0\}$'dır. $b \circ c$'nin içbükey olduğunu gösteriyoruz. $[0, L]$'nin uçlarında $\ge 0$ ise aralarında da $\ge 0$'dır ve bu, iddiadır. $n = 1$ için, bir ışını olan her tam $M$, iddianın açık olduğu $\mathbb{R}$'dir. $n \ge 2$ olsun ve $c$ birim hızlı olsun.

*İkinci türev.* $\ell_T(t) = d(\gamma(T), c(t))$ olsun ve $C$, $c$'nin bir noktasının $\gamma(0)$'a en büyük uzaklığı olsun. Demek ki $[0, L]$ üzerinde $\ell_T \ge T - C$'dir. $T > C$ olsun. $k = 0$ ile @prop:rtop-support gereğince $y = \frac12 \ell_T^2$ fonksiyonu için destek fonksiyonları anlamında $y'' \le 1$'dir. $z$, $y$'nin $t_0$'da $z''(t_0) \le 2$ olan bir destek fonksiyonu olsun. O zaman $t_0$'ın yakınında $\sqrt{2z} \ge \ell_T$'dir, $t_0$'da eşitlik vardır ve
$$ (\sqrt{2z})''(t_0) = \frac{z''(t_0)}{\ell_T(t_0)} - \frac{z'(t_0)^2}{\ell_T(t_0)^3} \le \frac{2}{T - C} . $$
Demek ki $\eta = \frac{2}{T - C}$ ile, $h_T = \ell_T - T$ olmak üzere, $h_T(t) - \frac{\eta}{2} t^2$ fonksiyonunun ikinci türevi destek fonksiyonları anlamında $\le 0$'dır. @chk:rtop-proof içindeki 2\. soru gereğince içbükeydir.

*Son.* $T \to \infty$ için $\eta \to 0$ ve her noktada $h_T \to b \circ c$'dir. İçbükey fonksiyonların bir limiti içbükeydir. Demek ki $b \circ c$ içbükeydir.
:::

::: solution exr:rtop-closed-length
@thm:rtop-klingenberg gereğince $\operatorname{inj}(M) \ge \pi$'dir. $c \colon [0, \ell] \to M$, $c(0) = c(\ell) = p$ olan birim hızlı bir jeodezik olsun. $v = c'(0)$ ve $w = -c'(\ell)$ olsun. O zaman $c(t) = \exp_p(tv)$ ve $c(\ell - t) = \exp_p(tw)$'dir, dolayısıyla
$$ \exp_p(\tfrac{\ell}{2} v) = c(\tfrac{\ell}{2}) = \exp_p(\tfrac{\ell}{2} w) . $$
$v \ne w$'dir. Değilse bütün $t$'ler için $c(\ell - t) = c(t)$'dir ve $t = \frac{\ell}{2}$'deki türev $c'(\frac{\ell}{2}) = 0$ verir. $\ell < 2\pi$ olduğunu varsayalım. O zaman $\frac{\ell}{2} v$ ve $\frac{\ell}{2} w$, $\exp_p$'nin üzerinde birebir olduğu, $\operatorname{inj}(M)$ yarıçaplı açık yuvarda farklı vektörlerdir. Bu bir çelişkidir. Demek ki $\ell \ge 2\pi$'dir. Kapalı bir jeodezik için $w = -v$'dir. İspat, $c$'nin kendini kesmediğini kullanmaz.
:::

::: solution exr:rtop-two-balls
$D_1$ ve $D_2$ yuvarlar ve $X$ sonuç olsun. $Y$, $h$ yerine birim dönüşümle yapıştırmanın sonucu olsun. $Y$ uzayı $S^n$'ye homeomorftur: $x \in D_1$'i $(x, \sqrt{1 - |x|^2})$'ye ve $x \in D_2$'yi $(x, -\sqrt{1 - |x|^2})$'ye götürün. Bu, kompakt bir uzaydan bir Hausdorff uzayı üzerine sürekli ve birebir örten bir dönüşümdür.

$H \colon D_1 \to D_1$'i, $0 \le r \le 1$ ve $|x| = 1$ için $H(rx) = r \, h(x)$ ile tanımlayın. Süreklidir, $|H(y)| = |y|$ olduğundan $0$'da da. Tersi $rx \mapsto r \, h^{-1}(x)$'tir, dolayısıyla $H$, sınır üzerinde $h$ olan bir homeomorfizmadır. $F \colon X \to Y$, $D_1$ üzerinde $H$ ve $D_2$ üzerinde birim dönüşüm olsun. $D_1$'in sınırındaki $x$ için $D_1$'deki $F(x) = h(x)$ noktası, $Y$'de $D_2$'deki $h(x)$'e yapıştırılmıştır ve bu, $X$'te $x$'e yapıştırılan noktanın görüntüsüdür. Demek ki $F$ iyi tanımlı ve süreklidir. Birebir örtendir, $X$ kompakttır ve $Y$ Hausdorff'tur. Demek ki $F$ bir homeomorfizmadır.

İspat bir difeomorfizma vermez. $h$ bir difeomorfizma ise $H$ genel olarak $0$'da türevlenebilir değildir: oradaki türevi, birim vektörler üzerinde $h$ olan bir doğrusal dönüşüm olurdu. Gerçekten de iki yuvardan bu biçimde yapıştırılmış, bir küreye difeomorf olmayan manifoldlar vardır.
:::

::: solution exr:rtop-count
1. Vektörlerin ikisi için $|v_i - v_j|^2 = 2 - 2\cos\alpha \ge 1$'dir. Demek ki $v_1, \dots, v_m$ çevresindeki $\frac12$ yarıçaplı açık yuvarlar ikişer ikişer ayrıktır. $|v_i| = 1$ olduğundan $0$ çevresindeki $\frac12$ yarıçaplı yuvardan da ayrıktırlar. $m + 1$ yuvarın hepsi $0$ çevresindeki $\frac32$ yarıçaplı yuvarın içindedir. Dolayısıyla $(m + 1)(\frac12)^n \le (\frac32)^n$'dir.
2. Vektörleri $[0, 2\pi)$'deki açılarına göre sıralayın. $m \ge 2$ ise, sonuncudan birinciye olanla birlikte, komşuların $m$ farkının toplamı $360°$'dir ve her biri en az $60°$'dir. Dolayısıyla $m \le 6$'dır. $0°, 60°, \dots, 300°$ açılarındaki altı birim vektör $6$'nın olanaklı olduğunu gösterir.
:::

::: solution exr:rtop-perimeter
$q = c(0)$ ve $r = c(b)$, $d(p, q) = a$, $d(p, r) = d$ ve $d(q, r) = b$ ile $c$'nin uçları olsun. $\ell(t) = d(p, c(t))$ olsun. @thm:svar-bonnet-myers gereğince bütün uzaklıklar en çok $\pi$'dir.

*Birinci durum: bir $s \in [0, b]$ için $\ell(s) = \pi$.* $c$'nin iki parçası da $c(s)$'den çıkan jeodeziklerdir. $c(s)$ ve $p$ noktaları için @exr:rtop-diameter-pi gereğince $[0, b]$ üzerinde $\ell(t) = \pi - |t - s|$'dir. Dolayısıyla $a = \pi - s$ ve $d = \pi - (b - s)$'dir ve $a + b + d = 2\pi$'dir. Çap $\pi$'dir.

*İkinci durum: $b = \pi$.* Aynı alıştırma gereğince, $q$ ve $r$ için, $q$'dan $p$'ye bir en kısa jeodezik $d(r, p) = \pi - a$'yı sağlar. Dolayısıyla $a + b + d = 2\pi$'dir ve çap $\pi$'dir.

*Üçüncü durum: $[0, b]$ üzerinde $\ell < \pi$ ve $b < \pi$.* $a + b + d \ge 2\pi$ olduğunu varsayalım. $s_1 = \pi - a > 0$ olsun. $a + b \ge 2\pi - d > \pi$ olduğundan $s_1 < b$'dir. @prop:rtop-support gereğince $y = 1 - \cos\ell$ fonksiyonu destek fonksiyonları anlamında $y'' + y \le 1$'i sağlar. $\varphi(t) = -\cos(t - s_1)$ fonksiyonu $\varphi'' + \varphi = 0$'ı sağlar. Dolayısıyla $u = \varphi - \cos\ell = y - 1 + \varphi$, destek fonksiyonları anlamında $u'' + u \le 0$'ı sağlar. Uçlarda
$$ u(0) = -\cos(\pi - a) - \cos a = 0 , \qquad u(b) = \cos(a + b) - \cos d . $$
$\pi < a + b < 2\pi$'dir ve $0 < 2\pi - a - b \le d < \pi$ ile $\cos(a + b) = \cos(2\pi - a - b)$'dir. Dolayısıyla $u(b) \ge 0$'dır. $k = 1$ ve $b < \pi$ ile @lem:rtop-minimum gereğince $[0, b]$ üzerinde $u \ge 0$ elde ederiz. $s_1$'de bu, $\cos\ell(s_1) \le \varphi(s_1) = -1$ der. Dolayısıyla $\ell(s_1) = \pi$'dir; bu, bu durumun varsayımıyla çelişir.

Demek ki üçüncü durumda $a + b + d < 2\pi$'dir, öbür ikisinde ise toplam $2\pi$ ve çap $\pi$'dir. Bu, iki maddeyi de ispatlar.
:::

::: solution exr:rtop-diameter-limit
1. $K = 1$ olan $\mathbb{R}P^n$'de birim vektörler için $[x]$ ve $[y]$ doğrularının uzaklığı $\arccos|\langle x, y \rangle|$'dir ve maksimumu $\frac{\pi}{2}$'dir. $\pi_1(\mathbb{R}P^n)$ grubu iki elemanlıdır ve $n \ge 2$ için $S^n$ basit bağlantılıdır. $1 \le K \le 4$ olan $\mathbb{C}P^n$'de uzaklık $\arccos|\langle z, w \rangle_{\mathbb{C}}|$'dir (@ex:rgeo-cpn) ve maksimumu yine $\frac{\pi}{2}$'dir. $n \ge 2$ için $H_2(\mathbb{C}P^n) \cong \mathbb{Z}$ homolojisi $S^{2n}$'ninki değildir.
2. $M = S^n/\Gamma$ bölüm uzayı $K = 1$ ile tam ve bağlantılıdır. Çapı $\frac{\pi}{2}$'den büyük olsaydı @thm:rtop-grove-shiohama gereğince $S^n$'ye homeomorf ve dolayısıyla basit bağlantılı olurdu. Ama $S^n \to M$ evrensel örtüdür ve $\pi_1(M) \cong \Gamma \ne \{1\}$'dir.
3. $a = d(p, x)$, $b = d(q, x)$ olsun ve $u'$, $x$'ten $q$'ya bir en kısa jeodeziğin başlangıç vektörü olsun. $x$ kritik olduğundan $\langle u, u' \rangle \ge 0$ olan bir $u \in \Gamma_x$ vardır. @thm:rtop-toponogov gereğince
$$ 0 = \cos d(p, q) \ge \cos a \cos b + \sin a \sin b \cos\alpha \ge \cos a \cos b \ge 0 , $$
    çünkü $0 < a, b \le \frac{\pi}{2}$'dir. Dolayısıyla $\cos a \cos b = 0$'dır ve $a$ ve $b$'den biri $\frac{\pi}{2}$'dir.
4. İki uzayda da: $p$ ve $p$'ye uzaklığı $\frac{\pi}{2}$ olan bütün noktalar. $0 < d(p, x) < \frac{\pi}{2}$ ise $x \notin \operatorname{Cut}(p)$'dir ve $\Gamma_x$ tek elemanlıdır, dolayısıyla $x$ düzenlidir. $d(p, x) = \frac{\pi}{2}$ olsun. $\mathbb{R}P^n$'de $x$'ten $p$'ye, yönleri zıt olan iki en kısa jeodezik vardır, dolayısıyla $x$ kritiktir. $\mathbb{C}P^n$'de, karmaşık çarpıma göre $z \perp w$ birim vektörleriyle $x = [w]$ ve $p = [z]$ olsun. $[\cos t \, w + \sin t \, e^{is} z]$ jeodezikleri $x$'ten $p$'ye götürür ve $e^{is}z$ yatay vektörlerine aittir. $v$, $w$'de yatay ise $\pm z$'den birinin onunla gerçek iç çarpımı $\ge 0$'dır. Demek ki $x$ kritiktir. En büyük uzaklıktaki birçok nokta kritiktir ve $p$'den tek bir $q$ noktasına giden akış yoktur.
:::

::: solution exr:rtop-thousand
Bunu `examples/G8/comparison` içindeki `TestThousandHinges` yapar. Noktalar, bir normal dağılımın elipsoide izdüşürülmüş rastgele noktalarıdır. Kenarlar $0.25$ ile $1.25$ arasındadır, dolayısıyla $a + b < 2.5133$'tür; açı ise $0.05\pi$ ile $\pi$ arasındadır. Adım, uzaklıktaki hata $10^{-5}$'in altında olacak biçimde, $h = 0.1$'dir. $1000$ uç uzaklığının hepsi, $k = 1.5625$ ve $k = 0.30864$ için $\operatorname{side}_k$ değerlerinin arasındadır. Konum bunların birincisinde $0$, ikincisinde $1$ olsun. Konumlar $0.0531$'den $0.9974$'e gider. Demek ki bu yüzey üzerinde iki sınıra da neredeyse ulaşılır.
:::

::: solution exr:rtop-lean
Açık aralık üzerinde oranın türevi $\frac{f'g - fg'}{g^2} \ge 0$'dır. Aralık dışbükeydir ve $\mathbb{R}$'nin dışbükey bir kümesi üzerinde, içeride türevi $\ge 0$ olan bir fonksiyon artandır.

```lean
example (f g : ℝ → ℝ) (b : ℝ) (hf : Differentiable ℝ f) (hg : Differentiable ℝ g)
    (hpos : ∀ t ∈ Set.Ioo 0 b, 0 < g t)
    (hW : ∀ t ∈ Set.Ioo 0 b, 0 ≤ deriv f t * g t - f t * deriv g t) :
    MonotoneOn (fun t => f t / g t) (Set.Ioo 0 b) := by
  apply monotoneOn_of_deriv_nonneg (convex_Ioo 0 b)
  · exact hf.continuous.continuousOn.div hg.continuous.continuousOn
      fun t ht => (hpos t ht).ne'
  · rw [interior_Ioo]
    exact fun t ht => ((hf t).div (hg t) (hpos t ht).ne').differentiableWithinAt
  · rw [interior_Ioo]
    intro t ht
    have h : deriv (fun t => f t / g t) t =
        (deriv f t * g t - f t * deriv g t) / g t ^ 2 :=
      deriv_div (hf t) (hg t) (hpos t ht).ne'
    rw [h]
    exact div_nonneg (hW t ht) (sq_nonneg _)
```
:::
