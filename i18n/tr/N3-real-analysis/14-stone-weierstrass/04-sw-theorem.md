---
title: Stone-Weierstrass teoremi
source: content/N3-real-analysis/14-stone-weierstrass/04-sw-theorem.md
source_hash: "02435a31"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:sw-algebras içindeki iki koşul yoğunluk için gereklidir. @sec:sw-lattices içindeki kafes biçimi, bu koşulların aynı zamanda yeterli olduğunu gösterir.

::: theorem thm:sw-stone-weierstrass (Stone-Weierstrass teoremi)
$K$ kompakt bir metrik uzay olsun ve $A$, $C(K)$'nin noktaları ayıran ve $K$'nin hiçbir noktasında sıfır olmayan bir alt cebiri olsun. O zaman $A$, $C(K)$ içinde yoğundur: her $f \in C(K)$ ve $\varepsilon > 0$ için $\lVert f - g \rVert_\infty < \varepsilon$ olan bir $g \in A$ vardır.
:::

::: proof
$K$ tek bir $x$ noktasından oluşuyorsa bir $g \in A$ için $g(x) \ne 0$ olur. Her $f \in C(K)$, $g$'nin sabit bir katıdır, bu yüzden $A = C(K)$.

$K$'nin en az iki noktası olsun ve $L = \overline A$ olsun. @prop:sw-closure-algebra gereğince $L$ bir cebirdir. @prop:sw-square-root ve @eq:sw-max-min gereğince $L$ bir kafestir. $A$ için uygulanan @lem:sw-two-points gereğince, $A \subseteq L$ kümesi, $x \ne y$ olan her nokta ikilisinde her $a$ ve $b$ değerini alır. Böylece @thm:sw-lattice $L$'ye uygulanabilir ve $L$, $C(K)$ içinde yoğundur. $L$ kapalı olduğundan $L = C(K)$.
:::

::: lean thm:sw-stone-weierstrass
:::

İspatın üç adımı vardır: $\sqrt t$ için yineleme, @lem:sw-two-points içindeki cebir ve @thm:sw-lattice içindeki kompaktlık akıl yürütmesi. İlk adım, Weierstrass teoremini değil, tek değişkenli belirli polinomları kullanır. Böylece bu teoremin üçüncü bir ispatını elde ederiz.

::: example ex:sw-weierstrass-again (Yine polinomlar)
$K = [a, b]$ üzerinde polinomlar, $1$ fonksiyonunu ve birebir $x$ fonksiyonunu içeren bir cebir oluşturur. @thm:sw-stone-weierstrass gereğince polinomlar $C[a, b]$ içinde yoğundur. $[0, 1]$ üzerinde çift polinomlar da yoğundur, çünkü $1$ fonksiyonunu ve birebir $x^2$ fonksiyonunu içerirler. Her $f \in C[0, 1]$, $x^2$ cinsinden polinomların düzgün limitidir.
:::

::: example ex:sw-lipschitz (Lipschitz fonksiyonları)
@ex:sw-algebras gereğince $K$ üzerindeki Lipschitz fonksiyonları bir cebir oluşturur. Bu cebir sabitleri içerir ve $x \ne y$ için $d(\cdot, x)$ fonksiyonu Lipschitz'tir ve $x$'i $y$'den ayırır. Böylece kompakt bir metrik uzayda her sürekli fonksiyon, Lipschitz fonksiyonlarının düzgün limitidir.
:::

Teoremin koşulları zayıflatılamaz. $A$, $x$ ve $y$ noktalarını ayırmıyorsa ya da $A$'nın bütün fonksiyonları $x$'te sıfırsa, @sec:sw-algebras kısmında görüldüğü gibi $A$ yoğun değildir. Bu durumlarda $A$'nın kapanışı yine de teoremle betimlenir; @exr:sw-vanishing-point alıştırması bunu bir noktada sıfır olan bir cebir için gösterir.

::: pitfall pit:sw-compact
Teorem kompakt bir $K$ uzayı ister. $\mathbb{R}$ üzerinde polinomlar, $1$ ve $x$ fonksiyonlarını içeren bir cebir oluşturur ama bu polinomlar, sınırlı sürekli fonksiyonların $C_b(\mathbb{R})$ uzayında yoğun değildir. $\lVert \sin - p \rVert_\infty < 1$ koşulunu sağlayan bir $p$ polinomu $\mathbb{R}$ üzerinde sınırlı, dolayısıyla sabit olurdu; $p = c$ olsun. O zaman $x = \pi/2$ ve $x = -\pi/2$ noktalarında $|\sin x - c| < 1$ olur, yani $c > 0$ ve $c < 0$ çıkar.
:::

Kompaktlığın rolünü görmenin ikinci bir yolu vardır. İspat, @thm:sw-lattice içinde sonlu örtüler ister. $\mathbb{R}$ üzerinde ise $U_y$ açık kümelerinin sonlu bir alt örtüsü olmayabilir.

::: check chk:sw-theorem
1. $e^x$ tarafından üretilen cebir $C[0, 1]$ içinde yoğun mudur? $\sin x$ tarafından üretilen cebir $C[0, \pi]$ içinde yoğun mudur?
2. $K$, $\mathbb{R}^2$ içindeki birim çember olsun. İki değişkenli polinomların $K$'ye kısıtlamalarının $C(K)$ içinde yoğun olduğunu gösterin.
3. @thm:sw-stone-weierstrass neden $[0, 1]$ üzerindeki sabit terimsiz polinomlara uygulanamaz? Bu cebirin kapanışı nedir?
:::
