---
title: "Bir dönmenin açıları"
source: content/G12-lie-groups/08-maximal-tori/01-mtor-opening.md
source_hash: "5cb93a24"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$R(\theta) = \begin{pmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{pmatrix}$ olsun. $\theta_1, \dots, \theta_n$ açıları için $R(\theta_1, \dots, \theta_n)$, köşegen boyunca $R(\theta_1), \dots, R(\theta_n)$ blokları olan matris olsun. Büyüklük tek sayı ise sonda bir blok daha, $1$ sayısı, vardır. Demek ki $R(\theta_1, \dots, \theta_n)$, $SO(2n)$'de ya da $SO(2n + 1)$'dedir. Hangisi olduğunu bağlam söyler.

::: proposition prop:mtor-angles (Bir dönmenin açıları) {lean="none: the proof is long and is left to a later pass"}
1. $m = 2n$ ya da $m = 2n + 1$ olsun. Her $Q \in SO(m)$ için $P^{-1}QP = R(\theta_1, \dots, \theta_n)$ olan $P \in SO(m)$ ve açılar vardır.
2. $m = 2n + 1$ olsun. O zaman $R(\theta_1, \dots, \theta_n)$ ve $R(\theta'_1, \dots, \theta'_n)$, ancak ve ancak açılar, sıraları, işaretleri ve $2\pi$'nin katları farkıyla, aynı ise $SO(m)$'de eşleniktir.
:::

::: proof
*Madde 1.* Ortogonal bir matris normaldir. @cor:spec-real-normal-form gereğince, $Q$'nun $1$ ve $2$ mertebeli bloklardan oluştuğu bir ortonormal taban vardır. Mertebesi $1$ olan bloklar $\pm 1$'dir; mertebesi $2$ olan bloklar, gerçek olmayan iki özdeğeri olan ortogonal bloklardır, dolayısıyla $R(\theta)$ biçimindedir. $\det Q = 1$ olduğundan $-1$ elemanlarının sayısı çift sayıdır. Bunlardan ikisi bir $R(\pi)$ bloğu oluşturur. İki $1$ elemanı bir $R(0)$ bloğu oluşturur. $m$ tek sayı ise bir $1$ elemanı artar ve onu sona koyarız. Taban vektörleri ortogonal bir $P$ matrisinin sütunlarıdır. $\det P = -1$ ise ilk sütunun işaretini değiştirin. Bu, $\theta_1$'in yerine $-\theta_1$ koyar. $m = 1$ için ispatlanacak bir şey yoktur.

*Madde 2.* $R(\theta_1, \dots, \theta_n)$'nin özdeğerleri $1$ ve $e^{\pm i\theta_1}, \dots, e^{\pm i\theta_n}$ çiftleridir. Eşlenik matrislerin özdeğerleri, katlılıklarıyla birlikte aynıdır. Bir $1$ özdeğerini çıkarırsak kalanlar çiftleri, çiftler de açıları sıra ve işaret farkıyla belirler. Tersine, koordinat düzlemlerinden ikisinin yerlerini değiştiren matris, dört taban vektörünü iki yer değiştirmeyle permüte eder, dolayısıyla determinantı $1$'dir. $D$, bir düzlemin ikinci yerinde bir $-1$, son yerde bir $-1$ daha ve başka yerlerde $1$ olan köşegen matris olsun. O zaman $\det D = 1$'dir ve $D$ ile eşleme bir açının işaretini değiştirir.
:::

::: example ex:mtor-shift (Devirli kaydırma)
$0, \dots, 4$ indisleri $5$ modülünde alınmak üzere $Q\mathbf{e}_j = \mathbf{e}_{j+1}$ olsun. Demek ki $(Qv)_j = v_{j-1}$'dir. $k = 1, 2$ için $c_k$ ve $s_k$, koordinatları $\cos(2\pi jk/5)$ ve $\sin(2\pi jk/5)$ olan vektörler olsun. Toplama formülleri $\varphi = 72^\circ \cdot k$ ile şunları verir:
$$ Qc_k = \cos\varphi \; c_k + \sin\varphi \; s_k , \qquad Qs_k = -\sin\varphi \; c_k + \cos\varphi \; s_k . $$ {#eq:mtor-shift}
$c_1, s_1, c_2, s_2$ ve $(1, 1, 1, 1, 1)$ vektörleri ortogonaldir. Demek ki $Q$, $R(72^\circ, 144^\circ)$'ye eşleniktir. $Q^2$ karesinin açıları $144^\circ$ ve $288^\circ$'dir; ikincisi $360^\circ$ modülünde $-72^\circ$'dir. @prop:mtor-angles gereğince $Q$ ve $Q^2$ eşleniktir. Gerçekten de koordinatların $j \mapsto 2j$ permütasyonu bir kaydırmayı ötekine götürür.
:::

$\mathbb{R}^5$ için $(\theta_1, \theta_2)$ çiftinin değişiklikleri bir grup oluşturur: iki sıra ve dört işaret seçimi, yani sekiz değişiklik. Bunlar $|\theta_1| \le \pi$, $|\theta_2| \le \pi$ karesinin simetrileridir. Bu, bölümün ilk Weyl grubudur. $SO(5)$'in bir eşlenik sınıfı, $\pi \ge \theta_1 \ge \theta_2 \ge 0$ üçgeninin bir noktasıdır.

::: pitfall pit:mtor-even (Çift boyut)
$m$ çift sayı ise 2. madde yanlıştır. $\mathbb{R}^4$'te $A = R(90^\circ, 90^\circ)$ ve $B = R(90^\circ, -90^\circ)$ olsun. $D = \operatorname{diag}(1, 1, 1, -1)$ için $DAD^{-1} = B$'dir. $g \in SO(4)$ ile de $gAg^{-1} = B$ olduğunu varsayın. O zaman $D^{-1}g$, $A$ ile değişmelidir. $A^2 = -I$ olduğundan $D^{-1}g$ dönüşümü, $\mathbb{R}^4$ üzerindeki $A$ karmaşık yapısı için karmaşık doğrusaldır. Demek ki gerçek determinantı, karmaşık determinantının mutlak değerinin karesidir ve pozitiftir. Ama $\det(D^{-1}g) = -1$'dir. Boyut çift sayı olduğunda ikinci işareti alabilecek bir son vektör yoktur, dolayısıyla işaretler çiftler hâlinde değişir.
:::

Bu, matrislerin özdeğerlerini kullandı. Bölümün geri kalanı aynı nesneleri her kompakt bağlantılı $G$ grubunda bulur. Bunlar, her eşlenik sınıfıyla kesişen bir $T$ simidi, $T$'ye etki eden sonlu bir $W$ grubu ve sınıfların $T/W$ kümesidir.

::: check chk:mtor-opening
1. $\mathbb{R}^3$'ün bir dönmesi $u$ ekseni çevresinde $\theta$ kadar döndürür. Bir başkası aynı eksen çevresinde $-\theta$ kadar döndürür. Bunlar $SO(3)$'te eşlenik midir?
2. $\mathbb{R}^4$ üzerindeki $-I$ dönüşümünün açıları nedir?
3. $SO(4)$'te eşleme, iki açının hangi değişikliklerine izin verir ve bunlar kaç tanedir?
:::
