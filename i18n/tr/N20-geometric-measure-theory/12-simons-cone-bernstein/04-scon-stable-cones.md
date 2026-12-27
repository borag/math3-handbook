---
title: Kararlı koniler düşük boyutlarda düzdür
source: content/N20-geometric-measure-theory/12-simons-cone-bernstein/04-scon-stable-cones.md
source_hash: "3cd39f81"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi kararlılık eşitsizliği ile Simons özdeşliği buluşuyor. Bir koninin kararlılığını $\varphi = \lvert A \rvert \rho$ ile test ederiz; burada $\rho$ daha sonra seçeceğimiz bir kesme fonksiyonudur.

::: proposition prop:scon-cone-inequality (Test fonksiyonu olarak eğrilikle kararlılık) {lean="none: Mathlib has no second fundamental form of a hypersurface"}
$M \subset \mathbb{R}^n \setminus \{0\}$, bütün $\lambda > 0$ için $\lambda M = M$ olan kararlı bir minimal hiperyüzey olsun. O zaman $M$ içinde kompakt destekli her Lipschitz fonksiyonu $\rho$ için

$$ 2 \int_M \frac{\lvert A \rvert^2 \rho^2}{r^2} \le \int_M \lvert A \rvert^2 \, \lvert \nabla \rho \rvert^2 . $$ {#eq:scon-cone-inequality}
:::

::: proof
$\lvert A \rvert$ fonksiyonunun $A = 0$ olan yerlerde türevlenebilir olması gerekmez. Bu yüzden $\delta > 0$ olmak üzere $C^\infty$ sınıfından bir fonksiyon olan $h = \sqrt{\lvert A \rvert^2 + \delta}$ fonksiyonunu alır ve $\varphi = h \rho$ ile test ederiz. O zaman

$$ \lvert \nabla \varphi \rvert^2 = \lvert \nabla h \rvert^2 \rho^2 + \frac12 \nabla h^2 \cdot \nabla \rho^2 + h^2 \lvert \nabla \rho \rvert^2 . $$

Bir kısmi integrasyon ve @thm:scon-simons-identity, $h^2 = \lvert A \rvert^2 + \delta$ ile birlikte şunu verir:

$$ \frac12 \int_M \nabla h^2 \cdot \nabla \rho^2 = - \frac12 \int_M \rho^2 \, \Delta \lvert A \rvert^2 = - \int_M \rho^2 \bigl( \lvert \nabla A \rvert^2 - \lvert A \rvert^4 \bigr) . $$

Bunu $\int \lvert A \rvert^2 h^2 \rho^2 \le \int \lvert \nabla \varphi \rvert^2$ eşitsizliğinde yerine koyarız. $\lvert A \rvert^2 h^2 \ge \lvert A \rvert^4$ olduğundan dördüncü mertebeden terimler düşer:

$$ \int_M \bigl( \lvert \nabla A \rvert^2 - \lvert \nabla h \rvert^2 \bigr) \rho^2 \le \int_M h^2 \lvert \nabla \rho \rvert^2 . $$ {#eq:scon-difference}

Şimdi $\lvert \nabla h \rvert^2 = \frac{1}{4 h^2} \bigl\lvert \nabla \lvert A \rvert^2 \bigr\rvert^2$ olur. @lem:scon-cone-gradient gereğince bu en çok $\frac{\lvert A \rvert^2}{h^2} \lvert \nabla A \rvert^2 - \frac{2 \lvert A \rvert^4}{h^2 r^2}$ kadardır. $\lvert A \rvert^2 \le h^2$ olduğundan @eq:scon-difference içindeki parantez en az $\frac{2 \lvert A \rvert^4}{h^2 r^2}$ kadardır. $\delta \to 0$ olsun. Solda $\frac{\lvert A \rvert^4}{h^2}$ artarak $\lvert A \rvert^2$'ye, sağda $h^2$ azalarak $\rho$'nun kompakt desteği üzerinde $\lvert A \rvert^2$'ye yakınsar.
:::

İki taraftaki eğrilik aynıdır, bu yüzden yalnızca $\rho$ fonksiyonu önemlidir. Onun en iyi büyüklüğü $r$'nin bir kuvvetidir.

::: theorem thm:scon-stable-cones (Simons) {lean="none: Mathlib has no second fundamental form of a hypersurface"}
$3 \le n \le 7$ olsun, $\Sigma$, $S^{n-1}$ küresinin boş olmayan, kompakt ve sınırı olmayan bir hiperyüzeyi olsun ve $M = \{ r \sigma : r > 0, \sigma \in \Sigma \}$ olsun. $M$ kararlı bir minimal hiperyüzey ise $0$'dan geçen bir $P$ hiperdüzlemi için $M = P \setminus \{0\}$ olur.
:::

::: proof
*Eğrilik sıfırdır.* $\Sigma$ üzerinde sürekli bir $\alpha \ge 0$ fonksiyonu ile $\lvert A \rvert^2 = r^{-2} \alpha(\sigma)$ yazılır. $\alpha_0 = \int_\Sigma \alpha > 0$ olduğunu varsayalım. $\psi \in C_c^1(\mathbb{R})$ olsun ve $\rho$ şu olsun:

$$ \rho = r^{(5-n)/2} \, \psi(\log r) . $$

$s = \log r$ ile @eq:scon-cone-inequality eşitsizliğinin sol tarafı $2 \alpha_0 \int \rho^2 r^{n-6} \, dr = 2 \alpha_0 \int \psi^2 \, ds$ olur. Sağda $\rho' = r^{(3-n)/2} \bigl( \psi' + \frac{5-n}{2} \psi \bigr)$ olur ve karışık terim olan $\int \psi \psi' \, ds$ integrali $0$'dır. $\alpha_0$ ile böldükten sonra

$$ 2 \int_{\mathbb{R}} \psi^2 \, ds \le \int_{\mathbb{R}} \psi'^2 + \Bigl( \frac{n-5}{2} \Bigr)^2 \psi^2 \, ds . $$ {#eq:scon-one-variable}

$\psi(s)$ yerine $\psi(s/L)$ koyun, $L$ ile bölün ve $L \to \infty$ olsun. $\psi'$ içeren terim $0$'a gider, dolayısıyla $2 \le \bigl( \frac{n-5}{2} \bigr)^2$ olur. Bu, $(n - 5)^2 \ge 8$ demektir. Ama $\lvert n - 5 \rvert \le 2$ eşitsizliği $3 \le n \le 7$ için geçerlidir, bu bir çelişkidir. O hâlde $\alpha_0 = 0$ ve $M$ üzerinde $A = 0$ olur.

*Koni tek bir hiperdüzlemdir.* $A = 0$ olduğundan $\nu$ normali $M$'nin her $M'$ bileşeni üzerinde sabittir, buna $\nu = a$ diyelim. $x \in M'$ noktasından geçen ışın $x$ noktasında $M$'ye teğettir, dolayısıyla $x \cdot a = 0$ olur. Demek ki $M'$, $P \setminus \{0\}$ kümesinin içindedir; burada $P$, $\{ x \cdot a = 0 \}$ hiperdüzlemidir. $M'$ kümesi $P$ içinde açıktır, çünkü her ikisinin boyutu $n - 1$'dir. $\mathbb{R}^n \setminus \{0\}$ içinde kapalıdır, çünkü $\Sigma$ kompakttır. $P \setminus \{0\}$ kümesi bağlantılıdır, çünkü $\dim P = n - 1 \ge 2$ olur. Dolayısıyla $M' = P \setminus \{0\}$ olur. $\mathbb{R}^n$ içinde $0$'dan geçen iki farklı hiperdüzlem, $n \ge 3$ iken en azından bir doğru boyunca kesişir, ama farklı bileşenler ayrıktır. O hâlde yalnızca bir bileşen vardır.
:::

İspat $(n - 5)^2 < 8$ olduğu sürece, yani şu aralıkta işler:

$$ 2.17 = 5 - 2\sqrt2 < n < 5 + 2\sqrt2 = 7.83 . $$ {#eq:scon-range}

Bu, kürelerin çarpımları üzerindeki koniler için testte çıkan $5 + 2\sqrt2$ sayısının aynısıdır (@ex:scon-test). Bunun bir nedeni vardır. Bu konilerde @lem:scon-cone-gradient bir eşitliktir ve $\lvert A \rvert$, $r^{-1}$'in bir katıdır. Dolayısıyla teoremin test fonksiyonu en iyisidir: bir kesmeyle birlikte $r^{(3-n)/2}$.

::: remark rem:scon-two-powers (Kesme yerine iki kuvvet)
Başka bir seçim, $r \le 1$ için $\rho = r^{a}$ ve $r \ge 1$ için $\rho = r^{b}$ almaktır. $\int \rho^2 r^{n-6} \, dr$ integrali $a > \frac{5-n}{2}$ ise $0$'da, $b < \frac{5-n}{2}$ ise $\infty$'da yakınsar. O zaman $0$ ve $\infty$ yakınındaki kesmeler az şey değiştirir ve @eq:scon-cone-inequality şunu verir:

$$ (2 - a^2) \int_{\{ r < 1 \}} \frac{\lvert A \rvert^2 \rho^2}{r^2} + (2 - b^2) \int_{\{ r > 1 \}} \frac{\lvert A \rvert^2 \rho^2}{r^2} \le 0 . $$

Dolayısıyla $a^2 < 2$ ve $b^2 < 2$ ise $A = 0$ olur. Her iki üs de ancak ve ancak $\frac{5-n}{2}$ sayısı $-\sqrt2$ ile $\sqrt2$ arasında kesin olarak bulunuyorsa seçilebilir, bkz. @fig:scon-powers.
:::

::: figure fig:scon-powers {fig=n20-scon-powers width=0.85}
Bir $n$ boyutu ile bir üsten oluşan ikililer. Şerit, karesi $2$'den küçük olan üslerin kümesidir. Doğru $\frac{5-n}{2}$'dir. $3$'ten $7$'ye kadar olan $n$ doğal sayıları için doğru şeridin içinde kalır, dolayısıyla onun üstünde $a$ üsleri ve altında $b$ üsleri vardır.
:::

$n = 8$ için bu akıl yürütme durur ve durmak zorundadır: $S^3 \times S^3$ üzerindeki koni @prop:scon-cone-stability gereğince kararlıdır ve bir hiperdüzlem değildir. $n = 2$ için teorem başka bir nedenle geçerli değildir. $0$'dan geçen bir doğru çiftinde $A = 0$ olur ve bu çift, $0$ dışında kesişmeyen dört ışından oluşur.

::: check chk:scon-stable-cones
1. @prop:scon-cone-inequality ispatı $M$'nin bir koni olduğunu nerede kullanır?
2. İspatın $8$ boyutunda işlemesi için @eq:scon-cone-inequality eşitsizliğinin solundaki sabitin hangi değeri gerekirdi?
3. $n = 7$ olsun. İki kuvvetli test fonksiyonu için $a$ ve $b$ üslerini verin.
:::
