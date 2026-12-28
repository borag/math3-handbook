---
title: Bir bicebir üzerinde modüller
source: content/F14-monoidal-categories/09-representation-categories/02-rphf-modules.md
source_hash: "2dec9389"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$A$, bir $K$ cismi üzerinde bir cebir, $V$ ve $W$ de sol $A$-modülleri olsun. $V \otimes W$ uzayı $A \otimes A$ üzerinde bir modüldür, çünkü her $A$ çarpanı kendi çarpanı üzerinde etki edebilir. Onu $A$ üzerinde bir modül yapmak için, @fig:rphf-coproduct içindeki gibi, $a \in A$'yı $A \otimes A$'ya göndermenin bir yolu gerekir. Hangi $\Delta \colon A \to A \otimes A$ dönüşümlerine izin vardır?

## Koçarpım tensör çarpımını verir

Bütün sol $A$-modüllerinin kategorisi için $\mathsf{Mod}_A$, unutkan funktör için $\omega \colon \mathsf{Mod}_A \to \mathsf{Vect}_K$ yazın. $\mathsf{Mod}_A$ üzerinde, $\omega$'nın bir katı monoidal funktör olduğu monoidal yapıları arıyoruz. Bu, $V \otimes W$'nin uzayının alışılmış tensör çarpımı, birimin uzayının $K$ olması ve $\alpha$, $\lambda$ ve $\rho$ dönüşümlerinin vektör uzaylarınınkiler olması demektir.

::: theorem thm:rphf-bialgebra (Modüllerin tensör çarpımları koçarpımlardır)
$A$, $K$ üzerinde bir cebir olsun. $\mathsf{Mod}_A$ üzerindeki, $\omega$'nın katı monoidal olduğu monoidal yapılar, $A$'yı bir [[bialgebra|bicebir]] yapan $(\Delta, \varepsilon)$ ikililerine birebir karşılık gelir. $(\Delta, \varepsilon)$'un yapısı şudur:
$$ a (v \otimes w) = \sum a_1 v \otimes a_2 w , \qquad a \cdot 1_K = \varepsilon(a) . $$ {#eq:rphf-tensor-action}
:::

::: proof
*Bir bicebirden bir monoidal kategoriye.* $\Delta$ ve $\varepsilon$ cebir homomorfizmaları olduğundan @eq:rphf-tensor-action, $V \otimes W$ ve $K$ modüllerini tanımlar. $f$ ve $g$ modül dönüşümleri ise $f \otimes g$ de öyledir. $(U \otimes V) \otimes W$ üzerinde bir $a$ elemanı $(\Delta \otimes 1) \Delta(a)$ ile, $U \otimes (V \otimes W)$ üzerinde ise $(1 \otimes \Delta) \Delta(a)$ ile etki eder. Bunlar eşittir, dolayısıyla $\alpha$ bir modül dönüşümüdür. $K \otimes V$ üzerinde $a$, $1 \otimes v \mapsto \sum \varepsilon(a_1) \otimes a_2 v = 1 \otimes av$ ile etki eder, dolayısıyla $\lambda$ bir modül dönüşümüdür; $\rho$ için de durum benzerdir. Tutarlılık yasaları geçerlidir, çünkü vektör uzayları için geçerlidirler.

*Bir monoidal kategoriden bir bicebire.* $A$ cebiri kendi üzerinde bir sol modüldür. Demek ki $A \otimes A$ bir modüldür ve $\Delta(a) = a (1 \otimes 1)$ diye tanımlarız. $\varepsilon(a)$'yı $a \cdot 1_K$ sayısı olarak tanımlarız.

$v \in V$ ve $w \in W$ olsun. $b \mapsto bv$ olan $r_v \colon A \to V$ ve $b \mapsto bw$ olan $r_w \colon A \to W$ dönüşümleri modül dönüşümleridir. $\otimes$, $\mathsf{Mod}_A$ üzerinde bir funktör olduğundan $r_v \otimes r_w \colon A \otimes A \to V \otimes W$ dönüşümü de öyledir. $1 \otimes 1$'i $v \otimes w$'ye gönderir. Demek ki
$$ a (v \otimes w) = (r_v \otimes r_w)(a (1 \otimes 1)) = (r_v \otimes r_w)(\Delta(a)) = \sum a_1 v \otimes a_2 w . $$
Bu, @eq:rphf-tensor-action eşitliğidir ve yapıyı $\Delta$'nın belirlediğini gösterir.

Geriye aksiyomları kontrol etmek kalır. $a, b \in A$ için, $A \otimes A$ modülüne uygulanan @eq:rphf-tensor-action içindeki birinci eşitlik $\Delta(ab) = a (b (1 \otimes 1)) = a \Delta(b) = \Delta(a) \Delta(b)$ verir. Ayrıca $\Delta(1) = 1 \otimes 1$'dir. $K$ üzerindeki etki bir $\varepsilon \colon A \to K$ homomorfizmasıdır. Şimdi $a$'yı, $A \otimes A \otimes A$'nın iki parantezlenişiyle $1 \otimes 1 \otimes 1$'e uygulayın. $\alpha$ bir modül dönüşümüdür, dolayısıyla $(\Delta \otimes 1) \Delta(a) = (1 \otimes \Delta) \Delta(a)$ olur. $\lambda \colon K \otimes A \to A$ dönüşümü $a (1 \otimes 1) = \sum \varepsilon(a_1) \otimes a_2$'yi $\sum \varepsilon(a_1) a_2$'ye ve aynı zamanda $a \lambda(1 \otimes 1) = a$'ya gönderir. $\rho$ dönüşümü öbür kobirim yasasını verir.
:::

İspatın bir adımı örgüler için yeniden gerekecek: modüller üzerindeki doğal bir kurulum, $1 \in A$'ya ne yaptığıyla belirlenir.

::: figure fig:rphf-coproduct {fig=f14-rphf-coproduct width=0.95}
Bir tensör çarpımı üzerindeki etki. $a$'nın ipi $\Delta$'da ayrılır; bir parça $V$ üzerinde, öbürü $W$ üzerinde etki eder. İkinci parçanın $W$'ye ulaşması için $V$'nin ipini geçmesi gerekir. Bu, vektör uzaylarının takasıdır. Sağda: $\Delta(g) = g \otimes g$ için $g$ elemanı her iki çarpan üzerinde etki eder.
:::

$A = K[G]$ için etki $g (v \otimes w) = gv \otimes gw$'dir, yani temsillerin tensör çarpımıdır (@def:rgal-tensor). Sonlu bir grup üzerindeki $K^G$ fonksiyonları için bir modül, $f$ fonksiyonunun $f(g)$ sayısıyla etki ettiği $V_g$ uzaylarının bir toplamıdır. $\Delta(f)(g, h) = f(gh)$ olduğundan $V_g \otimes W_h$ çarpımının derecesi $gh$'dir. Demek ki $\mathsf{Mod}_{K^G}$, $G$-dereceli uzayların kategorisidir.

Çarpanların sırası önemli midir? $1 \otimes 1 \in A \otimes A$ ile gördüğümüz gibi, $V \otimes W \to W \otimes V$ takası ancak ve ancak $\Delta$ kodeğişmeli ise bütün $V$ ve $W$ için bir modül dönüşümüdür. $G$ içinde $gh \neq hg$ olmak üzere $K^G$ için $V_g \otimes W_h$ ve $W_h \otimes V_g$ uzayları, 0 değillerse, izomorf bile değildir, çünkü dereceleri $gh$ ve $hg$'dir.

::: example ex:rphf-sweedler-modules (Sweedler cebiri üzerinde modüller)
$H$, karakteristiği 2'den farklı bir cisim üzerinde Sweedler cebiri (@ex:hpfm-sweedler) olsun. Bağıntıları $g^2 = 1$, $x^2 = 0$ ve $gx = -xg$'dir. $P$'nin tabanı $e_0, e_1$ olsun ve şunlar geçerli olsun:
$$ g e_0 = e_0 , \qquad g e_1 = -e_1 , \qquad x e_0 = e_1 , \qquad x e_1 = 0 . $$
Bu bir modüldür, çünkü $xg e_0 = e_1 = -gx e_0$'dır. $\Delta(x) = 1 \otimes x + x \otimes g$ olduğundan $x$, $P \otimes P$ üzerinde şöyle etki eder:
$$ e_0 \otimes e_0 \mapsto e_0 \otimes e_1 + e_1 \otimes e_0 , \qquad e_0 \otimes e_1 \mapsto -e_1 \otimes e_1 , \qquad e_1 \otimes e_0 \mapsto e_1 \otimes e_1 , $$
ve $e_1 \otimes e_1 \mapsto 0$. İkinci değerdeki işaret $x \otimes g$ içindeki $g$'den gelir. Bu işaret gereklidir: onsuz $x^2$, $e_0 \otimes e_0$'ı 0'a değil $2 e_1 \otimes e_1$'e gönderirdi.

Demek ki $P \otimes P$ iki alt modülün toplamıdır. Birini $e_0 \otimes e_0$ ve $e_0 \otimes e_1 + e_1 \otimes e_0$ gerer ve bu alt modül $P$'ye izomorftur. Öbürünü $e_0 \otimes e_1$ ve $e_1 \otimes e_1$ gerer; orada $g$'nin özdeğerleri $-1$ ve $1$'dir. Takas bir modül dönüşümü değildir: $e_0 \otimes e_1$'e önce $x$'i, sonra takası uygularsak $-e_1 \otimes e_1$, öbür sırada ise $e_1 \otimes e_1$ elde ederiz.
:::

## Antipot dualleri verir

Bir grubun bir $V$ temsili için $g$ elemanı $V^*$ üzerinde $f \mapsto f \circ g^{-1}$ ile etki eder (@def:rgal-dual). Bir Hopf cebiri için tersin yerini $S$ antipodu alır. @pit:rgpv-sides içindeki uzlaşımı kullanırız: bir $V^*$ [[dual-object|sol dualinin]] değerlendirmesi $V^* \otimes V \to K$'dir.

::: proposition prop:rphf-dual (Modüllerin dualleri)
$H$, $K$ üzerinde, herhangi bir boyutta bir Hopf cebiri, $V$ de sonlu boyutlu bir sol $H$-modülü olsun.

1. $(hf)(v) = f(S(h) v)$ ile $V^*$ dual uzayı, $\mathsf{Mod}_H$ içinde $V$'nin bir sol dualidir. $\operatorname{ev}$ ve $\operatorname{coev}$ dönüşümleri vektör uzaylarınınkilerdir.
2. $S$ birebir örten ise $(hf)(v) = f(S^{-1}(h) v)$ ile dual uzay, $v \otimes f \mapsto f(v)$ olan $\operatorname{ev}' \colon V \otimes {}^*V \to K$ ile, $V$'nin bir ${}^*V$ sağ dualidir.
3. $V \to V^{**}$ vektör uzayı izomorfizması $S^2(h) v$'yi, $h$'nin $v$'nin görüntüsüne uygulanmasına gönderir.
:::

::: proof
*Madde 1.* $S$ çarpımları ters çevirdiğinden $V^*$ bir modüldür. $e_1, \dots, e_n$, $V$'nin bir tabanı ve $e^1, \dots, e^n$ dual taban olsun; öyle ki $\operatorname{coev}(1) = \sum_i e_i \otimes e^i$. @eq:rgpv-zigzag zikzak denklemleri $v = \sum_i e^i(v) e_i$ ve $f = \sum_i f(e_i) e^i$ olduğunu söyler ve bu geçerlidir. Demek ki her iki dönüşümün de modül dönüşümü olması yeterlidir. Değerlendirme için
$$ \operatorname{ev}(h (f \otimes v)) = \sum (h_1 f)(h_2 v) = f\Bigl( \sum S(h_1) h_2 v \Bigr) = \varepsilon(h) f(v) . $$
Kodeğerlendirme için $V \otimes V^*$'ı, $v \otimes f$'nin $w \mapsto f(w) v$ dönüşümü olduğu $\operatorname{End}(V)$ ile özdeşleştiririz. O zaman $\operatorname{coev}(1) = 1_V$'dir. Bir $h$ elemanı $v \otimes f$'yi $w \mapsto \sum f(S(h_2) w) h_1 v$ dönüşümüne gönderir. Demek ki bir $\varphi$ endomorfizmasını $w \mapsto \sum h_1 \varphi(S(h_2) w)$'ye ve $1_V$'yi $w \mapsto \sum h_1 S(h_2) w = \varepsilon(h) w$'ye gönderir.

*Madde 2.* $S^{-1}$ dönüşümü de çarpımları ters çevirir. Onu $\sum S(h_1) h_2 = \varepsilon(h) 1$ ve $\sum h_1 S(h_2) = \varepsilon(h) 1$ eşitliklerine uygulayın. Bu şunu verir:
$$ \sum S^{-1}(h_2) h_1 = \varepsilon(h) 1 = \sum h_2 S^{-1}(h_1) . $$ {#eq:rphf-inverse-antipode}
Birinci eşitlik $\operatorname{ev}'$'nün bir modül dönüşümü olduğunu gösterir, çünkü $\operatorname{ev}'(h (v \otimes f)) = \sum f(S^{-1}(h_2) h_1 v)$'dir. İkincisi aynısını, madde 1'deki gibi, $\operatorname{coev}' \colon K \to {}^*V \otimes V$ için yapar.

*Madde 3.* $\hat{v}$, $V^*$ üzerindeki $f \mapsto f(v)$ formu olsun. O zaman $(h \hat{v})(f) = \hat{v}(S(h) f) = (S(h) f)(v) = f(S(S(h)) v)$ olur. Demek ki $h \hat{v}$, $S^2(h) v$'nin görüntüsüdür.
:::

Bir grup cebiri için madde 1, A8'deki dual temsildir ve $S^2 = 1$'dir; dolayısıyla sol ve sağ dualler aynıdır ve alışılmış dönüşümle $V \cong V^{**}$ olur. Genel olarak madde 2, $S$'nin tersini gerektirir. @thm:rphf-integrals gereğince, $H$'nin boyutu sonlu ise bu ters vardır. Madde 3, $V \cong V^{**}$ için neyin eksik olduğunu gösterir. Grup benzeri bir $u \in H$ elemanı bütün $h$ için $S^2(h) = u h u^{-1}$ eşitliğini sağlıyorsa $v \mapsto \widehat{uv}$ dönüşümü bunu onarır, çünkü $h \widehat{uv} = \widehat{S^2(h) u v} = \widehat{u h v}$ olur. Taft cebirinde $S^2(x) = qx = g x g^{-1}$'dir, dolayısıyla $u = g$ işe yarar.

::: check chk:rphf-modules
1. $\mathsf{Mod}_{K[G]}$'nin birim nesnesi hangi modüldür?
2. $K_-$, Sweedler cebirinin üzerinde $g = -1$ ve $x = 0$ ile etki ettiği doğru olsun. $x$, $P \otimes K_-$ üzerinde ve $K_- \otimes P$ üzerinde nasıl etki eder?
3. $K[x]$ cebirinin, $x$'in ilkel olduğu ve $x$'in grup benzeri olduğu koçarpımları vardır. Bu iki durumda $x$, $V \otimes W$ üzerinde nasıl etki eder?
:::
