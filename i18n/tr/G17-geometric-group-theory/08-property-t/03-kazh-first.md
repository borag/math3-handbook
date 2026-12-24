---
title: İlk sonuçlar
source: content/G17-geometric-group-theory/08-property-t/03-kazh-first.md
source_hash: "17271e5b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

(T) özelliğini kullanmak için temsillere ihtiyacımız var. $G$'nin bir $X$ kümesi üzerindeki her etkisi bir temsil verir: $G$, $\ell^2(X)$ üzerinde $(\pi(g)f)(x) = f(g^{-1}x)$ ile etki eder. O zaman $x$ noktasında $1$, başka her yerde $0$ olan $\delta_x$ fonksiyonu için $\pi(g)\delta_x = \delta_{gx}$ olur. Sabit kalan bir fonksiyon her yörünge üzerinde sabit değerlidir ve her sonsuz yörünge üzerinde $0$'dır.

::: theorem thm:kazh-generated (Sonlu üreteçli)
$(S, \varepsilon)$, $G$'nin bir Kazhdan çifti olsun. O zaman $S$, $G$'yi üretir. Dolayısıyla (T) özelliğine sahip bir grup sonlu üreteçlidir.
:::

::: proof
$H$, $S$'nin ürettiği alt grup olsun ve $G$, $\ell^2(G/H)$ üzerinde etki etsin. Her $s \in S$, $\delta_H$'yi sabit bırakır, çünkü $sH = H$ olur. Dolayısıyla $\delta_H$, $(S, \varepsilon)$-değişmezdir ve sabit kalan bir $\neq 0$ fonksiyon vardır. $G/H$ tek bir yörünge olduğundan sonludur. $G/H$'nin $m$ tane noktası olsun.

$m \geq 2$ olduğunu varsayalım. Şimdi $G$, $G/H$ üzerindeki toplamı $0$ olan fonksiyonların uzayı üzerinde etki etsin. $\delta_H - \frac1m$ fonksiyonu bu uzaydadır, $0$ değildir ve her $s \in S$ onu sabit bırakır. Dolayısıyla uzay, sabit kalan bir $\neq 0$ fonksiyon içerir. Ama bu fonksiyon sabit değerlidir ve toplamı $0$'dır, bu bir çelişkidir. Demek ki $m = 1$ ve $H = G$ olur.
:::

İspat hiçbir sayılabilirlik kullanmaz. Örneğin $\mathbb{Q}$, $SL(3, \mathbb{Q})$ grubu ve $\mathbb{N}$'nin bütün permütasyonlarının grubu (T) özelliğine sahip değildir.

::: proposition prop:kazh-quotient (Bölümler)
$q \colon G \to Q$ örten bir homomorfizma olsun. $(S, \varepsilon)$, $G$'nin bir Kazhdan çifti ise $(q(S), \varepsilon)$, $Q$'nun bir Kazhdan çiftidir.
:::

::: proof
$\pi$, $Q$'nun bir üniter temsili olsun. O zaman $\pi \circ q$, $G$'nin aynı uzay üzerindeki bir temsilidir. Aynı sabit vektörlere sahiptir ve $\pi$'nin $(q(S), \varepsilon)$-değişmez bir vektörü, $\pi \circ q$ için $(S, \varepsilon)$-değişmezdir.
:::

::: corollary cor:kazh-abelian (Sonlu değişmelileştirme)
$G$ (T) özelliğine sahipse $G / [G, G]$ sonludur. Özel olarak, örten bir $G \to \mathbb{Z}$ homomorfizması yoktur.
:::

::: proof
$\mathbb{Z}$ grubu (T) özelliğine sahip değildir. @eq:kazh-shift gereğince $\ell^2(\mathbb{Z})$ üzerindeki temsilinin hemen hemen değişmez vektörleri vardır ve $\neq 0$ olan hiçbir sabit vektörü yoktur. Dolayısıyla $\mathbb{Z}$, $G$'nin bir bölümü değildir. $G/[G, G]$ grubu değişmelidir ve @thm:kazh-generated gereğince sonlu üreteçlidir. Sonsuz olsaydı $\mathbb{Z}$ onun bir direkt çarpanı olurdu (@thm:fab-structure) ve $\mathbb{Z}$, $G$'nin bir bölümü olurdu.
:::

Bu, aşikâr olmayan serbest grupları ve cinsi en az $1$ olan kapalı yönlendirilebilir yüzeylerin temel gruplarını dışlar. Değişmelileştirmesinin $12$ elemanı olan $SL(2, \mathbb{Z})$ grubunu ise dışlamaz (@cor:bsth-sl2-free). Bu gruba bir sonraki kısımda geri döneceğiz.

Bir çarpan farkıyla, $\mathbb{Z}$ üzerindeki $f_n$ fonksiyonları, sınırı küçük olan kümelerin gösterge fonksiyonlarıdır. Böyle kümeleri olan gruplar, Bölüm 7'deki amenabl gruplardır.

::: theorem thm:kazh-amenable ((T) özelliğine sahip amenabl gruplar)
(T) özelliğine sahip amenabl bir grup sonludur.
:::

::: proof
$(S, \varepsilon)$, amenabl $G$ grubunun bir Kazhdan çifti olsun. @thm:kazh-generated gereğince $S$ kümesi $G$'yi üretir, simetrik $S' = S \cup S^{-1}$ kümesi de üretir. @def:amen-group ve @thm:amen-invariant gereğince $h(G, S') = 0$ olur. Dolayısıyla $|\partial F| < \frac12\varepsilon^2|F|$ koşulunu sağlayan sonlu ve boş olmayan bir $F \subseteq G$ kümesi vardır.

$G$, $\ell^2(G)$ üzerinde $(\rho(g)f)(x) = f(xg)$ ile etki etsin ve $f = |F|^{-1/2}\,1_F$ olsun. $\rho(s)1_F$ fonksiyonu, $Fs^{-1}$ kümesinin gösterge fonksiyonudur. $F$ ve $Fs^{-1}$ kümelerinin eleman sayıları aynıdır, bu yüzden $s \in S'$ için @eq:amen-count ile şunu elde ederiz:
$$ \| \rho(s)f - f \|^2 = \frac{|Fs^{-1} \setminus F| + |F \setminus Fs^{-1}|}{|F|} = \frac{2|Fs^{-1} \setminus F|}{|F|} \leq \frac{2|\partial F|}{|F|} < \varepsilon^2 . $$
Dolayısıyla $f$, $(S, \varepsilon)$-değişmezdir ve $\ell^2(G)$ içinde bütün $\rho(g)$'lerin sabit bıraktığı bir $\neq 0$ fonksiyon vardır. Bu fonksiyon sabit değerlidir, bu yüzden $G$ sonludur.
:::

Daha fazlası da doğrudur: (T) özelliğine sahip bir grubun amenabl bir gruptaki görüntüsü sonludur, çünkü görüntü amenabldır ve (T) özelliğine sahiptir. İki sınıf arasında birçok grup vardır. $F_2$ serbest grubu amenabl değildir ve (T) özelliğine sahip değildir.

::: check chk:kazh-first
1. $SL(3, \mathbb{Q})$ grubunun sonlu üreteçli olmadığını gösterin. Bundan (T) özelliğine sahip olmadığı neden çıkar?
2. $\mathbb{Z}/2 * \mathbb{Z}/3$ grubunun değişmelileştirmesi sonludur. Mertebesi kaçtır?
3. $G$ (T) özelliğine sahip olsun ve $f \colon G \to H$, polinom büyümeli bir gruba giden bir homomorfizma olsun. $f(G)$ hakkında ne söyleyebilirsiniz?
:::
