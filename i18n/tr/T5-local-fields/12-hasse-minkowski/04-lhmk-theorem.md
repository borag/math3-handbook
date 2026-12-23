---
title: "Teorem"
source: content/T5-local-fields/12-hasse-minkowski/04-lhmk-theorem.md
source_hash: "e3cb154f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: theorem thm:lhmk-hasse-minkowski (Hasse ve Minkowski) {lean="none: Mathlib has no Hasse-Minkowski theorem"}
$Q$, $\mathbb{Q}$ üzerinde $n \geq 1$ değişkenli bir kuadratik form olsun. $x \neq 0$ ve $Q(x) = 0$ olan bir $x \in \mathbb{Q}^n$, ancak ve ancak $\mathbb{Q}$'nun her $v$ yeri için $x_v \neq 0$ ve $Q(x_v) = 0$ olan bir $x_v \in \mathbb{Q}_v^n$ varsa vardır.
:::

Bu, [[hasse-minkowski-theorem|Hasse-Minkowski teoreminin]] tamamıdır. T2 onu ifade etti ve $n = 3$ durumunu ispatladı (@thm:padl-hasse-minkowski). Teorem, $x_v$ yerel sıfırları arasında hiçbir bağıntı istemez. Bunlar teker teker bulunabilir.

::: proof
$\mathbb{Q}$ üzerindeki bir sıfır, her $\mathbb{Q}_v$ üzerinde bir sıfırdır. Bu, bir yöndür. Öteki yön için $Q$'nun her $\mathbb{Q}_v$ üzerinde bir sıfırı olsun.

*Plan.* Rankı artırarak ilerliyoruz. Rank $2$ ve $3$ bilinen aritmetiktir. Rank $4$'te $Q$'yu iki ikili forma ayırıyor ve ikisinin de temsil ettiği bir rasyonel sayı arıyoruz. Bir önceki kısım, sembolleri doğru olan bir sayı bulur ve rank $3$, iki formun da onu temsil ettiğini gösterir. Rank $5$'ten itibaren yine bir ikili form ayırıyor ve onun bir değerini seçiyoruz. Değerin yalnızca sonlu sayıda yerde iyi olması gerekir, çünkü rankı $3$ olan bir birim formun bir sıfırı vardır.

*İndirgeme.* @thm:form-orthogonal-basis gereğince $a_i \in \mathbb{Q}$ ile $Q = a_1x_1^2 + \dots + a_nx_n^2$ alabiliriz. Bir $a_i$, $0$ ise $i$-inci birim vektör $\mathbb{Q}$ üzerinde bir sıfırdır. Demek ki bütün $a_i \neq 0$ olsun. $Q$'yu $\mathbb{Q}^\times$'in bir elemanıyla çarpabiliriz. $n = 1$ için hiçbir yerel sıfır yoktur ve ispatlanacak bir şey yoktur.

*Rank $2$.* $Q = x_1^2 - ax_2^2$ olsun. $\mathbb{R}$ üzerindeki sıfır $a > 0$ olduğunu, $\mathbb{Q}_p$ üzerindeki sıfır $a$'nın $\mathbb{Q}_p$'de bir kare olduğunu gösterir. Demek ki her $p$ asalı için $v_p(a)$ çift sayıdır. Dolayısıyla $a = \prod_p p^{v_p(a)}$ bir rasyonel sayının karesidir ve $Q$'nun bir sıfırı vardır.

*Rank $3$.* Bu, @thm:padl-ternary teoremidir. @sec:lhmk-computing kısmı, sıfırı da bulan ikinci bir ispat verir.

*Ortak değerler.* Şu gözlemi iki kez kullanacağız. $f$ ve $g$, bir cisim üzerinde dejenere olmayan formlar olsun ve $f \perp (-g)$'nin bir $(y, z)$ sıfırı olsun. O zaman $f$ ve $g$, $0$ olmayan ortak bir sayıyı temsil eder. $f(y) = g(z) \neq 0$ ise bu böyledir. $f(y) = g(z) = 0$ ise $y \neq 0$ ya da $z \neq 0$'dır. Demek ki formlardan biri izotroptur ve @prop:lqfm-isotropic gereğince her sayıyı, öteki formun değerlerini de, temsil eder.

*Rank $4$.* $Q = \langle a, b, -c, -d \rangle$ yazıyoruz. $v$ bir yer olsun. Gözlem gereğince, $\langle a, b \rangle$ ve $\langle c, d \rangle$'nin ikisinin de $\mathbb{Q}_v$ üzerinde temsil ettiği bir $x_v \in \mathbb{Q}_v^\times$ vardır. @lem:lqfm-binary-values gereğince
$$ (x_v, -ab)_v = (a, b)_v \quad \text{ve} \quad (x_v, -cd)_v = (c, d)_v . $$ {#eq:lhmk-common-value}
Lemma yerel cisimler için ifade edilmiştir, ama ispatı yalnızca sembolün çarpımsal olduğunu kullanır. Demek ki $\mathbb{R}$ için de doğrudur.

@thm:lhmk-given-symbols teoremini iki sayı, $-ab$ ve $-cd$, ile ve $(a, b)_v$ ve $(c, d)_v$ işaretleriyle kullanıyoruz. 1. ve 2. koşullar çarpım formülü gereğince geçerlidir ve 3. koşul @eq:lhmk-common-value eşitliğidir. Demek ki şunu sağlayan bir $x \in \mathbb{Q}^\times$ vardır:
$$ (x, -ab)_v = (a, b)_v \quad \text{ve} \quad (x, -cd)_v = (c, d)_v \quad \text{bütün yerler için: } v . $$
Aynı lemma gereğince $\langle a, b \rangle$, her $\mathbb{Q}_v$ üzerinde $x$'i temsil eder. Demek ki $\langle a, b, -x \rangle$ formunun her $\mathbb{Q}_v$ üzerinde bir sıfırı vardır. Rankı $3$'tür ve teoremi bu rank için zaten biliyoruz. Demek ki $\mathbb{Q}$ üzerinde bir sıfırı vardır ve @cor:lqfm-represents gereğince $\langle a, b \rangle$, $\mathbb{Q}$ üzerinde $x$'i temsil eder. Aynı biçimde $\langle c, d \rangle$, $\mathbb{Q}$ üzerinde $x$'i temsil eder. $au_1^2 + bu_2^2 = x = cu_3^2 + du_4^2$'den $Q$'nun $(u_1, u_2, u_3, u_4)$ sıfırını elde ederiz. $x \neq 0$ olduğundan bu, $0$ değildir.

*Rank $n \geq 5$.* Tümevarım kullanıyor ve teoremi $n - 1$ rankı için varsayıyoruz. $Q = h \perp (-g)$ yazıyoruz; burada
$$ h = \langle a_1, a_2 \rangle , \qquad g = \langle -a_3, \dots, -a_n \rangle . $$
$g$'nin rankı $n - 2 \geq 3$'tür. $S$, $\infty$'u, $2$'yi ve bir $i \geq 3$ için $v_p(a_i) \neq 0$ olan bütün $p$ asallarını içeren, yerlerden oluşan sonlu küme olsun.

$v \in S$ olsun. Ortak değerler üzerine gözlem gereğince, hem $h$'nin hem $g$'nin temsil ettiği bir $c_v \in \mathbb{Q}_v^\times$ vardır: $y_v \in \mathbb{Q}_v^2$ ile $h(y_v) = c_v = g(z_v)$. $h$ polinom dönüşümü süreklidir ve $c_v\mathbb{Q}_v^{\times 2}$ sınıfı açıktır. Demek ki $y_v$'ye yakın her $y$ için $h(y) \in c_v\mathbb{Q}_v^{\times 2}$'dir. İki koordinat için kullanılan zayıf yaklaşım gereğince, öyle bir $y \in \mathbb{Q}^2$ vardır ki aynı $y$, bütün $v \in S$ için $y_v$'ye yakındır. $c = h(y)$ olsun. O zaman
$$ c \in c_v\mathbb{Q}_v^{\times 2} \quad \text{şu yerlerin hepsi için: } v \in S . $$ {#eq:lhmk-choice}

Şimdi rankı $n - 1$ olan $Q_1 = \langle c \rangle \perp (-g)$ formuna bakın. Her $\mathbb{Q}_v$ üzerinde bir sıfırı olduğunu gösteriyoruz.

- $v \in S$ için $g$ formu $c_v$'yi temsil eder, dolayısıyla @eq:lhmk-choice gereğince $c$'yi temsil eder. Demek ki $Q_1$'in bir sıfırı vardır.
- $v \notin S$ için $g$, rankı en az $3$ olan bir birim formdur ve $v$, tek sayı olan bir asaldır. @prop:lqfm-unimodular gereğince $g$'nin bir sıfırı vardır ve $Q_1$'in de vardır.

Tümevarım varsayımı gereğince $Q_1$'in $\mathbb{Q}$ üzerinde bir sıfırı vardır. Demek ki, en az biri $0$'dan farklı olan ve $ct^2 = g(z)$ eşitliğini sağlayan $t \in \mathbb{Q}$ ve $z \in \mathbb{Q}^{n - 2}$ vardır. O zaman $h(ty) = t^2c = g(z)$'dir ve $(ty, z)$, $Q$'nun bir sıfırıdır. $0$ değildir: $z = 0$ ise $t \neq 0$'dır ve $h(y) = c \neq 0$ olduğundan $y \neq 0$'dır.
:::

@fig:lhmk-common-value rank $4$ için olan adımı, @fig:lhmk-induction ise rank $n - 1$'den rank $n$'ye adımı gösterir.

::: figure fig:lhmk-common-value {fig=t5-lhmk-common-value width=0.95}
$x^2 + 3y^2$ ve $5z^2 + 7w^2$ formları. Her yerde her kare sınıfı için bir kutu vardır. Dolu bir kutu, formun temsil ettiği bir sınıftır. Kalın çerçeve $3$'ün sınıfını işaretler. $3$ sayısı, her yerde, iki formun da temsil ettiği bir sınıftadır. $p \neq 2, 3, 5, 7$ için iki form da bütün birimleri temsil eder, dolayısıyla $3$ orada bir sorun değildir.
:::

::: example ex:lhmk-rank-four (Ortak bir değer)
$Q = x^2 + 3y^2 - 5z^2 - 7w^2$ olsun. Şunu sağlayan bir $c$ rasyonel sayısı arıyoruz:
$$ (c, -3)_v = (1, 3)_v = 1 \quad \text{ve} \quad (c, -35)_v = (5, 7)_v \quad \text{bütün yerler için: } v . $$
$(5, 7)_v$ işaretleri $v = 5$ ve $v = 7$ için $-1$, öteki yerlerde $1$'dir. $c = 3$'ü deniyoruz. Her zaman $(3, -3)_v = 1$ olduğundan birinci koşul geçerlidir. İkincisi için $(3, -35)_5 = \left(\frac35\right) = -1$, $(3, -35)_7 = \left(\frac37\right) = -1$, $(3, -35)_3 = \left(\frac{-35}3\right) = \left(\frac13\right) = 1$ ve, $-35 \equiv 5 \pmod 8$ olduğundan, $(3, -35)_2 = (-1)^{e(3)e(-35)} = 1$ hesaplıyoruz. Demek ki $c = 3$ bütün yerlerde doğrudur.

Şimdi iki form da $\mathbb{Q}$ üzerinde $3$'ü ve $12 = 4 \cdot 3$'ü de temsil etmelidir. $12 = 3^2 + 3 \cdot 1^2$ ve $12 = 5 \cdot 1^2 + 7 \cdot 1^2$ buluruz. Bu, $Q$'nun $(3, 1, 1, 1)$ sıfırını verir.
:::

::: figure fig:lhmk-induction {fig=t5-lhmk-induction width=0.95}
Rank $n - 1$'den rank $n$'ye adım. $h$ ikili kısmının yerine, onun değerlerinden biri olan $c$ konur. Sonlu $S$ kümesinde $c$ sayısı, $g$ onu temsil edecek biçimde seçilir. Öteki bütün yerlerde $g$'nin bir sıfırı vardır ve herhangi bir $c$ iyidir.
:::

::: example ex:lhmk-rank-five (Bütün yerler için aynı değer)
$Q = x_1^2 + x_2^2 + x_3^2 - 7x_4^2 - 15x_5^2$ olsun. Onu $h = \langle -7, -15 \rangle$ ve $g = \langle -1, -1, -1 \rangle$ ile $h \perp (-g)$ olarak yazıyoruz. Burada $S = \{\infty, 2\}$'dir. $-c$, $\mathbb{R}$'de ve $\mathbb{Q}_2$'de üç karenin toplamı olacak biçimde bir $c = -(7s^2 + 15t^2)$ değeri gerekir. $7$ değeri $2$'de kötüdür, $15$ de öyledir. Ama $7 + 15 = 22$ iyidir: $22 = 2 \cdot 11$'in değerlemesi tek sayıdır, dolayısıyla $\mathbb{Q}_2$'de $-1$ ile bir karenin çarpımı değildir. Gerçekten $22 = 9 + 9 + 4$'tür ve $(3, 3, 2, 1, 1)$ bir sıfırdır.

@ex:lhmk-one-bad-place gereğince $x_5$'siz formun $2$'de hiçbir sıfırı yoktur. Bir değişken daha yetti.
:::

::: pitfall pit:lhmk-one-variable-more (Sıfırlar ve yalnızca sıfırlar)
Teorem homojen denklemlerden ve bir sıfırdan söz eder. İkinci dereceden iki denklemden oluşan bir sistemin, her yerde bir çözümü varsa bir çözümü olduğunu söylemez. Bu genel olarak yanlıştır. @sec:lhmk-failure kısmındaki denklem bir örnek verir, çünkü $2y^2 = u^2 - 17w^2$, $uw = t^2$ sistemiyle aynıdır. Teorem, $Q(x) = a$'nın $\mathbb{Z}$'deki çözümleri hakkında da hiçbir şey söylemez. Orada her asaldaki koşul $\mathbb{Z}_p$'de bir koşuldur ve @sec:lhmk-integral kısmı, bunların hepsinin birlikte yetmediğini gösterir.
:::

::: check chk:lhmk-theorem
1. Rank $4$ için ispat Dirichlet teoremini nerede kullanır? Rank $5$ için ispat onu kullanır mı?
2. $\langle 1, 1 \rangle$ ve $\langle 3, 7 \rangle$'nin ikisinin de $\mathbb{Q}$ üzerinde temsil ettiği bir sayı bulun ya da böyle bir sayı olmadığını gösterin.
3. Rank $5$ için yapılan akıl yürütme rank $4$ için neden işlemez? $S$'nin dışındaki yerlere bakın.
:::
