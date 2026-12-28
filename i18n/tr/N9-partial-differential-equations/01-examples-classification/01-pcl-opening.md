---
title: "Bir denklem, birçok çözüm"
source: content/N9-partial-differential-equations/01-examples-classification/01-pcl-opening.md
source_hash: "9eb21bbb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

En basit kısmi diferansiyel denklem, düzlem üzerindeki bir $u(x, y)$ fonksiyonu için $u_x = 0$'dır. Her sabit $y$ için $x \mapsto u(x, y)$ fonksiyonunun türevi $0$'dır, dolayısıyla bu fonksiyon sabittir. Bu sabit, $y$'ye bağlı olabilir, dolayısıyla herhangi bir $g$ fonksiyonuyla şu elde edilir:
$$ u(x, y) = g(y) $$
$u' = 0$ adi denkleminin çözümünde serbest bir sabit vardır. Burada serbest bir fonksiyon vardır. Bir çözüm seçmek için $u$'yu, $y$ ekseni gibi her yatay doğruyu kesen bir doğru üzerinde vermelisiniz. $x$ ekseni üzerindeki değerler yardım etmez: hepsi eşit olmak zorundadır ve yalnızca $g(0)$'ı verirler. Bu akıl yürütme, her yatay doğrunun bir aralıkta kestiği bir bölge gerektirir.

::: example ex:pcl-free-functions (İki serbest fonksiyon)
$u$, düzlemde $C^2$ sınıfından ve $u_{xx} = 0$ olsun. Sabit $y$ için $x \mapsto u(x, y)$ fonksiyonu afindir, dolayısıyla $u(x, y) = x g(y) + h(y)$ olur. $y$ ekseni üzerindeki $h(y) = u(0, y)$ ve $g(y) = u_x(0, y)$ değerleri $u$'yu belirler. Kaba bir kural olarak, iki değişkenli $m$ mertebeli bir denklemin çözümünde tek değişkenli $m$ serbest fonksiyon vardır.
:::

Bu kural bir teorem değildir. Kısım 1.5, bir doğru üzerindeki $u$ ve $u_y$'nin Laplace denklemi için kötü veriler olduğunu gösterir.

## Mertebe ve doğrusallık

Bir $\alpha = (\alpha_1, \dots, \alpha_n)$ [[multi-index|çoklu indisi]] için $D^\alpha u = \partial_{x_1}^{\alpha_1} \cdots \partial_{x_n}^{\alpha_n} u$ ve $|\alpha| = \alpha_1 + \dots + \alpha_n$ yazın. $|\alpha| = k$ olan bütün $D^\alpha u$ türevlerinin listesi için $D^k u$ yazın.

::: definition def:pcl-order-linear (Mertebe, doğrusal, yarı doğrusal, kuazi doğrusal) {lean="none: this library has only the linear operator, not the semilinear and quasilinear equations"}
$U \subseteq \mathbb{R}^n$ açık ve $m \ge 1$ olsun. $U$ üzerinde bir kısmi diferansiyel denklem, verilen bir $F$ fonksiyonuyla, $U$ üzerinde bilinmeyen bir $u$ fonksiyonu için şu biçimde bir denklemdir:
$$ F(x, u, Du, \dots, D^m u) = 0 , \qquad x \in U , $$
Denklemde $u$'nun $m$ mertebeli bir türevinin bulunduğu en büyük $m$ sayısına **kısmi diferansiyel denklemin mertebesi** (order of a partial differential equation) denir. Klasik çözüm, denklemin $U$'nun her noktasında sağlandığı bir $u \in C^m(U)$ fonksiyonudur.

1. Denklem $\sum_{|\alpha| \le m} a_\alpha(x) D^\alpha u = f(x)$ biçimindeyse doğrusaldır. Ayrıca $f = 0$ ise homojendir.
2. $\sum_{|\alpha| = m} a_\alpha(x) D^\alpha u + H(x, u, \dots, D^{m-1} u) = 0$ biçimindeyse yarı doğrusaldır.
3. $m$ mertebeli türevlere göre doğrusalsa, bu denkleme **kuazi doğrusal denklem** (quasilinear equation) denir: bu türevlerin katsayıları $a_\alpha(x, u, \dots, D^{m-1} u)$'dur ve öteki terimler en çok $m - 1$ mertebeli türevler içerir.
4. Kuazi doğrusal değilse tümüyle doğrusal olmayan bir denklemdir.
:::

Doğrusal bir denklem yarı doğrusaldır, yarı doğrusal bir denklem de kuazi doğrusaldır.

::: example ex:pcl-linearity (Dört denklem)
$x u_{xx} + y^2 u_y = u$ denklemi doğrusal, homojen ve $2$. mertebedendir. $u_t = u_{xx} + u^2$ denklemi $2$. mertebeden yarı doğrusaldır, çünkü karede $2$ mertebeli türev yoktur. $u_t + u u_x = 0$ denklemi $1$. mertebeden kuazi doğrusaldır ve yarı doğrusal değildir, çünkü $u_x$'in katsayısı $u$'yu içerir. $u_x^2 + u_y^2 = 1$ denklemi $1$. mertebeden ve tümüyle doğrusal olmayan bir denklemdir.
:::

Doğrusal bir denklemi $Lu = f$ olarak yazın. $Lu = f$ ve $Lv = g$ ise bütün $\alpha$ ve $\beta$ sabitleri için $L(\alpha u + \beta v) = \alpha f + \beta g$ olur. Demek ki $Lu = 0$'ın çözümleri bir vektör uzayı oluşturur ve $Lu = f$'nin iki çözümü arasındaki fark $Lu = 0$'ın bir çözümüdür. Demek ki sıfır veriler yalnızca $0$ çözümünü veriyorsa, doğrusal bir problemin en çok bir çözümü vardır.

::: check chk:pcl-opening
1. $u_y = 2y$ olan bütün $u \in C^1(\mathbb{R}^2)$ fonksiyonlarını bulun. $y = x$ doğrusu üzerindeki hangi veriler bunlardan birini seçer?
2. $u_t + u_{xxx} + u u_x = 0$ denkleminin mertebesi ve sınıfı nedir?
3. $u$ ve $v$ fonksiyonları $u_t + u u_x = 0$ denklemini çözüyor. $u + v$ de onu çözmek zorunda mıdır?
:::
