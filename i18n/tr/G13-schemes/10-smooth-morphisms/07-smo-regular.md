---
title: "Pürüzsüz ve düzenli"
source: content/G13-schemes/10-smooth-morphisms/07-smo-regular.md
source_hash: "63617c6c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Düzenli şemalar

Cebirsel kapalı bir cisim üzerindeki bir varyete, bir noktadaki teğet uzayının boyutu doğru boyut ise o noktada pürüzsüzdür (@def:tspc-smooth). Bunu bir şema için söylemenin iki yolu vardır. Bunlardan biri bir tabandan söz etmez.

::: definition def:smo-regular (Düzenli şema)
Yerel olarak Noether olan bir $X$ şeması, $\mathcal{O}_{X,x}$ bir düzenli yerel halka ise (@def:rlr-regular-local) bir $x$ noktasında *düzenlidir*. Her noktada düzenli ise bir **düzenli şema**dır (regular scheme).
:::

::: lean def:smo-regular
:::

Demek ki $\operatorname{Spec} A$, ancak ve ancak $A$ bir düzenli halka ise (@def:rlr-regular-ring) düzenlidir. Serre'in bir teoremi gereğince bir Noether şeması üzerinde kapalı noktalar yeter. A7 bu teoremi ispatsız ifade eder (@sec:rlr-regular-rings) ve onu kullanmıyoruz.

$\operatorname{Spec}\mathbb{Z}$, $\mathbb{A}^n_{\mathbb{Z}}$ ve $\mathbb{A}^n_k$ şemaları düzenlidir (@prop:rlr-polynomial). Düzenli, $X$ şemasının bir özelliğidir. Pürüzsüz, bir $X \to S$ morfizmasının bir özelliğidir. Bir cisim üzerinde ikisini, $\operatorname{rk}_x\Omega_{X/k} = \dim_{\kappa(x)}\Omega_{X/k} \otimes \kappa(x)$ sayısıyla, karşılaştırabiliriz.

::: theorem thm:smo-regular (Bir cisim üzerinde pürüzsüz ve düzenli) {lean="none: the proof is long and is left to a later pass"}
$X$, bir $k$ cismi üzerinde yerel olarak sonlu tipli bir şema ve $x \in X$ olsun.

1. Şu geçerlidir:
$$ \dim\mathcal{O}_{X,x} + \operatorname{trdeg}_k\kappa(x) \le \operatorname{rk}_x\Omega_{X/k} . $$ {#eq:smo-jacobian-criterion}
Eşitlik, ancak ve ancak $X$, $x$'te $k$ üzerinde pürüzsüz ise geçerlidir. O zaman iki taraf da $x$'teki göreli boyuttur.
2. $X$, $x$'te $k$ üzerinde pürüzsüz ise $X$, $x$'te düzenlidir.
3. $k$ mükemmel ve $X$, $x$'te düzenli ise $X$, $x$'te $k$ üzerinde pürüzsüzdür.
:::

::: proof
$P = k[x_1, \dots, x_n]$ ile $X = \operatorname{Spec} P/J$ alabiliriz. $\mathfrak{q} \supseteq J$, $x$'in $P$'deki asalı ve $R = P_{\mathfrak{q}}$ olsun; maksimal ideali $\mathfrak{m}$ olsun ve $\kappa = \kappa(x)$ yazalım. $R$ halkası düzenlidir (@prop:rlr-polynomial). Boyutu $n - \operatorname{trdeg}_k\kappa$'dır (@prop:mph-dimension). $f \in \mathfrak{m}$ için $D(f) \in \kappa^n$, $\partial f/\partial x_i$'lerin $x$'teki değerlerinin vektörü olsun. Çarpım kuralı $D$'nin $\mathfrak{m}^2$ üzerinde $0$ olduğunu ve $D : \mathfrak{m}/\mathfrak{m}^2 \to \kappa^n$'nin $\kappa$-doğrusal olduğunu gösterir.

*Madde 1.* $\rho$, $f \in J$ olan bütün $D(f)$'lerin gerdiği uzayın boyutu olsun. @prop:smo-jacobian gereğince $\operatorname{rk}_x\Omega_{X/k} = n - \rho$'dur. $f_1, \dots, f_\rho \in J$'yi, $D(f_i)$ vektörleri doğrusal bağımsız olacak biçimde seçin. O zaman $f_i$'lerin $\mathfrak{m}/\mathfrak{m}^2$'deki sınıfları da doğrusal bağımsızdır. @prop:rlr-quotient gereğince $R' = R/(f_1, \dots, f_\rho)$ halkası, boyutu $n - \operatorname{trdeg}_k\kappa - \rho$ olan düzenli bir halkadır. $\mathcal{O}_{X,x} = R/JR$ halkası $R'$'nün bir bölüm halkasıdır. Bu, eşitsizliği ispatlar.

Eşitliğin geçerli olduğunu varsayın. $R'$ halkası bir tamlık bölgesidir (@thm:rlr-domain) ve sonlu boyutlu bir yerel tamlık bölgesinin kendisinden farklı bir bölüm halkasının boyutu daha küçüktür. Demek ki $\mathcal{O}_{X,x} = R'$, yani $JR = (f_1, \dots, f_\rho)R$'dir. $J$ sonlu üreteçli olduğundan, bir $h \in P \setminus \mathfrak{q}$'yu tersinir yaptıktan sonra $J$ ve $(f_1, \dots, f_\rho)$ uyuşur. Bu nedenle $x$'in yakınında $X$ şeması $\operatorname{Spec} P/(f_1, \dots, f_\rho)$'nun bir açık parçasıdır ve bir $\rho \times \rho$ minörü $x$'te $0$ değildir. @lem:smo-minor gereğince $X$, $x$'te göreli boyutu $n - \rho$ olan pürüzsüz bir şemadır.

Tersine, $X$, $x$'te pürüzsüz olsun. O zaman, $x$'te $0$ olmayan bir $r \times r$ minörüyle, standart bir $J = (f_1, \dots, f_r)$ sunumu alabiliriz. Demek ki $\rho = r$'dir, $f_1, \dots, f_r$ elemanları yukarıdaki seçimi sağlar ve $\mathcal{O}_{X,x} = R'$'dür. Bu yüzden eşitlik geçerlidir.

*Madde 2.* Son adımda $\mathcal{O}_{X,x} = R'$ düzenlidir.

*Madde 3.* @eq:smo-second dizisini $k \to \mathcal{O}_{X,x} \to \kappa$'ya uygular ve $\mathcal{O}_{X,x}$'in maksimal ideali için $\mathfrak{m}_x$ yazarız. $\mathfrak{m}_x/\mathfrak{m}_x^2 \to \kappa \otimes \Omega_{X/k} \to \Omega_{\kappa/k} \to 0$ dizisi tamdır. $X$, $x$'te düzenli olduğundan birinci uzayın boyutu $\dim\mathcal{O}_{X,x}$'tir. $k$ mükemmel olduğundan sonuncusunun boyutu @prop:smo-fields gereğince $\operatorname{trdeg}_k\kappa$'dır. Demek ki $\operatorname{rk}_x\Omega_{X/k} \le \dim\mathcal{O}_{X,x} + \operatorname{trdeg}_k\kappa$'dır. 1\. maddeyle birlikte eşitlik elde ederiz ve $X$, $x$'te pürüzsüzdür.
:::

1\. madde, herhangi bir cisim üzerinde, herhangi bir noktada Jacobi ölçütüdür. $k$ cebirsel kapalı ve $X$, bir $p$ kapalı noktası olan bir varyete olsun. O zaman $\kappa(p) = k$'dir ve $M = \kappa(p)$ ile @eq:smo-universal ve @thm:tspc-cotangent gereğince $\Omega_{X/k} \otimes \kappa(p)$, $T_pX$'in dualidir. Demek ki $X$, bu bölümün anlamında, ancak ve ancak $\dim T_pX = \dim\mathcal{O}_{X,p}$ ise $p$'de pürüzsüzdür. Bu, @def:tspc-smooth tanımıdır.

## Düzenli olup pürüzsüz olmayan

::: example ex:smo-regular-not-smooth ($\mathbb{F}_p(t)$ üzerinde iki şema)
$k = \mathbb{F}_p(t)$ olsun. $x^p - t$ polinomu $k$ üzerinde indirgenemezdir (A5, @ex:sepn-xp-t).

1. $X = \operatorname{Spec} k[x]/(x^p - t)$ olsun. Bu, $K = k(t^{1/p})$ cisminin spektrumudur, dolayısıyla $X$ düzenlidir ve boyutu $0$'dır. Ama $\Omega_{X/k} = K\,dx$'in rankı $1$'dir. Demek ki $X$, $k$ üzerinde pürüzsüz değildir.
2. $p$ tek sayı ve $f = y^2 - x^p + t$ ile $X = \operatorname{Spec} k[x, y]/(f)$ olsun. $y$'deki bu polinom, $k[x]$'in $x^p - t$ asal elemanıyla Eisenstein ölçütü gereğince indirgenemezdir, dolayısıyla $X$ bir tamlık şemasıdır. $f$'nin türevleri $0$ ve $2y$'dir. Demek ki $X$, $y \neq 0$ olan her noktada, jenerik noktasında da, pürüzsüzdür ve orada düzenlidir. $y = 0$ için $x^p = t$'dir. Bu, $\kappa(z) = k(t^{1/p})$ olan tek bir $z$ kapalı noktasıdır. Orada $\operatorname{rk}_z\Omega_{X/k} = 2$'dir ve $X$'in boyutu $1$'dir. Demek ki $X$, $z$'de pürüzsüz değildir.

    $R$, düzlemin $z$'deki yerel halkası olsun. Maksimal ideali $\mathfrak{m}$'yi $y$ ve $x^p - t$ üretir ve $\dim R = 2$'dir. Demek ki bu iki eleman $\mathfrak{m}/\mathfrak{m}^2$'nin bir tabanıdır. $f = y^2 - (x^p - t) \notin \mathfrak{m}^2$'dir. @cor:rlr-hypersurface gereğince $\mathcal{O}_{X,z} = R/(f)$ halkası düzenlidir. Demek ki $X$ her noktada düzenlidir.
:::

Bunun nedeni taban cisimdir. $s^p = t$ olan $k' = k(s)$ üzerinde birinci şema $(x - s)^p = 0$, ikincisi $y^2 = (x - s)^p$ olur. Birincisi indirgenmiş değildir, ikincisinin ise $(s, 0)$'da tekil bir noktası vardır. Pürüzsüzlük her taban değişiminde korunur (@prop:smo-permanence), düzenlilik korunmaz. @fig:smo-regular dört durumu karşılaştırır.

::: figure fig:smo-regular {fig=g13-smo-regular width=0.95}
Mükemmel bir cisim üzerinde ve, $p$ tek sayı olmak üzere, $\mathbb{F}_p(t)$ üzerinde dört şema. Sütunlar şemanın düzenli olup olmadığını, pürüzsüz olup olmadığını ve taban cismin cebirsel kapanışı üzerinde ne olduğunu söyler.
:::

İki örnekte de bunun yerine $t$'yi $\mathbb{F}_p$ üzerinde bir koordinat olarak alın. Birincisi, koordinatı $x$ olan doğruyu verir ve $t = x^p$'dir. İkincisinde $t = x^p - y^2$ denklemi, koordinatları $x$ ve $y$ olan afin düzlemi betimler ve bu düzlem $\mathbb{F}_p$ üzerinde pürüzsüzdür. Ama $t$ doğrusuna izdüşüm $y = 0$ eğrisinin hiçbir noktasında pürüzsüz değildir ve bu eğri $t$ doğrusunun üzerine gönderilir. Karakteristik $0$'da bu, pürüzsüz bir varyeteden çıkan bir dönüşüm için olamaz (G7, @thm:tspc-generic-smooth).

::: check chk:smo-regular
1. $\operatorname{Spec}\mathbb{Z}[x]/(x^2 - 5)$, $2$ üzerindeki noktada düzenli midir? Orada $\mathbb{Z}$ üzerinde pürüzsüz müdür?
2. $X$, $k$ üzerinde pürüzsüz olsun. $X$'in indirgenmiş olduğunu ve ayrıca bağlantılı ve Noether ise bir tamlık şeması olduğunu gösterin. @thm:rlr-domain teoremini kullanın.
3. $k = \mathbb{F}_2(t)$ olsun. $y^2 = x^3 + tx$ eğrisi hangi noktada $k$ üzerinde pürüzsüz değildir? Orada düzenli olduğunu gösterin.
4. $x^p = t$ için @thm:smo-regular teoreminin 3. maddesinin ispatı nerede bozulur?
:::
