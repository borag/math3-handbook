---
title: "Alıştırmalar"
source: content/N15-several-complex-variables/07-weierstrass-preparation/exercises.md
source_hash: "2a6f440a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:wprp-orders {level=1}
$\mathcal{O}_2$'de $w$'ye göre mertebeyi bulun ya da filizin $w$'ye göre düzenli olmadığını gösterin. Filizin mertebesini de verin.

1. $\sin w - z$
2. $w^2 + zw + z^5$
3. $z e^w$
4. $\cos w - 1 + z^2$
5. $w - \sin w + zw$
:::

::: exercise exr:wprp-units {level=1}
$1 + z$, $e^z - 1$, $\cos(zw)$, $z + w + 2$ filizlerinden hangileri $\mathcal{O}_2$'nin tersinir elemanlarıdır? $f \in \mathcal{O}_n$'nin ancak ve ancak $1/f(0, z_n)$, $0$ yakınında holomorfsa tersinir olduğunu gösterin.
:::

::: exercise exr:wprp-sine {level=1}
$\sin w - z$'nin $w$'ye göre ve $z$'ye göre Weierstrass polinomunu bulun. Birincisini $z^5$ mertebesine kadar yazın.
:::

::: exercise exr:wprp-fourth {level=1}
$\mathcal{O}_2$'de $w^4$'ü $w^2 - z$'ye bölün. Sonra $w^4$'ü $w^2 + zw - z$'ye bölün.
:::

::: exercise exr:wprp-cubic-discriminant {level=1}
$w^3 + aw + b$'nin diskriminantını kuvvet toplamlarının $\det(s_{i + j - 2})$ determinantından hesaplayın. $a(0) = b(0) = 0$ olan hangi $a, b \in \mathcal{O}_1$ için küçük her $z \ne 0$ üzerindeki sıfırlar birbirinden farklıdır?
:::

::: exercise exr:wprp-principal {level=2}
$\mathcal{O}_1$'in her idealinin $0$ ya da $(z^m)$ olduğunu gösterin. $I$, $f_1, \dots, f_s$ ile üretilsin. $m$'yi nasıl bulursunuz? $(z^a)$ ile $(z^b)$'nin kesişimini $z$'nin hangi kuvveti üretir?
:::

::: exercise exr:wprp-irreducible {level=2}
Bu filizlerden hangileri $\mathcal{O}_2$'de indirgenemezdir? Ötekileri çarpanlarına ayırın.

1. $w^2 - z^2 - z^4$
2. $w^3 - z^4$
3. $w^2 - 2zw + z^2 - z^3$
:::

::: exercise exr:wprp-entire {level=2}
$\mathcal{O}(\mathbb{C})$ tam fonksiyonların halkası olsun.

1. Noether halkası olmadığını gösterin. Sonlu sayıda tam sayı dışında bütün tam sayılarda sıfır olan fonksiyonları kullanın.
2. $\sin \pi z$'nin sonlu sayıda indirgenemez elemanın bir çarpımı olmadığını, dolayısıyla halkanın faktöriyel olmadığını gösterin.
:::

::: exercise exr:wprp-no-isolated {level=2}
$n \ge 2$ olsun ve $f(0) = 0$ olan bir $f \in \mathcal{O}_n$ alın. $0$'ın her komşuluğunun $f$'nin sonsuz çoklukta sıfırını içerdiğini ve $\mathcal{O}_n/(f)$'nin $\mathbb{C}$ üzerindeki boyutunun sonsuz olduğunu gösterin. $\mathcal{O}_2$'de, $0$ yakınındaki tek ortak sıfırı $0$ olan iki filiz verin.
:::

::: exercise exr:wprp-hensel-root {level=2}
$F \in \mathcal{O}_{n - 1}[w]$ monik ve $\lambda$, $F(0, w)$'nin basit bir sıfırı olsun.

1. $F(z', a(z')) = 0$ ve $a(0) = \lambda$ olan tam olarak bir $a \in \mathcal{O}_{n - 1}$ olduğunu gösterin.
2. $\mathcal{O}_{n - 1}$'in her tersinir elemanının $\mathcal{O}_{n - 1}$'de tam olarak $m$ tane $m$. dereceden kökü olduğunu gösterin.
3. $a^3 - a + z = 0$ ve $a(0) = 1$ olan $a \in \mathcal{O}_1$'i $z^2$ mertebesine kadar hesaplayın.
:::

::: exercise exr:wprp-implicit {level=2}
$f_1, \dots, f_m$, $(x, y)$ koordinatlarıyla $\mathbb{C}^{d + m}$'de $0$ yakınında holomorf olsun, $f_j(0) = 0$ ve $\det(\partial f_i/\partial y_j)(0) \ne 0$ olsun. $0$ yakınında $f_1 = \dots = f_m = 0$'ın çözümlerinin, holomorf bir $h$ dönüşümünün $y = h(x)$ grafiği olduğunu göstermek için @thm:wprp-preparation teoremini kullanın, @thm:hsev-inverse teoremini kullanmayın.
:::

::: exercise exr:wprp-monomials {level=2}
$I = (z^aw^b, z^cw^e) \subseteq \mathcal{O}_2$ olsun, üsler $\ge 0$ olsun. $\mathcal{O}_2/I$'nın $\mathbb{C}$ üzerindeki boyutu ne zaman sonludur ve bu boyut nedir? $\mathcal{O}_n$'de sonlu koboyutlu bir ideal üretmek için en az kaç tek terimliye ihtiyacınız vardır?
:::

::: exercise exr:wprp-quartic {level=2}
$W = w^4 - 2z^3w^2 - 4z^5w + z^6 - z^7$ olsun. $W$'nin sıfırları $\zeta^4 = 1$ ile $h(\zeta z^{1/4})$ olacak biçimde bir $h(t)$ polinomu bulun. $W$'nin $\mathcal{O}_2$'de indirgenemez olduğunu gösterin.
:::

::: exercise exr:wprp-circle {level=2 compute=true}
$f$'nin Weierstrass polinomunun katsayılarını bir $z$ noktasında, $f$'nin ve $\partial_wf$'nin bir $|w| = \rho$ çemberi üzerindeki değerlerinden hesaplayan bir program yazın. Onu $z = 0.1$ ve $\rho = 1$'de $f = e^w - 1 - w + z$ ile test edin. Çember üzerinde 8, 16 ve 32 nokta alın. Hata neden bu kadar hızlı küçülür?
:::

::: exercise exr:wprp-completion {level=3}
$\hat{\mathcal{O}}_n = \mathbb{C}[[z_1, \dots, z_n]]$ olsun.

1. $\hat{\mathcal{O}}_n$'nin, $\mathcal{O}_n$'nin $\mathfrak{m}_n$'deki tamlaması olduğunu ve $\mathcal{O}_n$ üzerinde sadık düz olduğunu gösterin.
2. $A$, $\mathcal{O}_n$ üzerinde bir matris ve $b$, $\mathcal{O}_n$ üzerinde bir sütun olsun. $Ax = b$'nin $\hat{\mathcal{O}}_n$ üzerinde bir çözümü varsa $\mathcal{O}_n$ üzerinde de bir çözümü olduğunu gösterin.
3. @prop:wprp-formal içinde formal çözüm yakınsak çözümdür. 2. maddedeki gibi, yakınsamayan bir formal çözümü olan bir sistem verin.
:::

::: exercise exr:wprp-closed-field {level=3}
$z$'ye göre yakınsak Puiseux serilerinin bir cisim oluşturduğunu ve bu cismin cebirsel kapalı olduğunu gösterin.
:::

::: exercise exr:wprp-determinacy {level=4 source=nicolaescu2013}
$f(0) = 0$ olan bir $f \in \mathcal{O}_n$ alın ve $J = (\partial_1f, \dots, \partial_nf)$ olsun. $\mu = \dim_{\mathbb{C}} \mathcal{O}_n/J$ sonlu olsun. $0$ yakınında, $\varphi(0) = 0$ olan ve $f \circ \varphi$'yi bir polinom yapan holomorf bir $\varphi$ koordinat değişimi olduğunu gösterin; $\mu \ge 1$ ise bu polinom, $f$'nin $2\mu$. dereceden Taylor polinomudur. Şu adımları kullanın.

1. $\mu = 0$ durumunu çözün. $\mu \ge 1$ için $\mathfrak{m}_n^\mu \subseteq J$ ve $\mathfrak{m}_n^{2\mu + 1} \subseteq \mathfrak{m}_nJ^2$ olduğunu gösterin.
2. $g$, $f$'nin $2\mu$. dereceden Taylor polinomu olsun. $H_{ij} \in \mathfrak{m}_n$ ile $g - f = \sum_{i, j} \partial_if \, \partial_jf \, H_{ij}$ yazın.
3. $y_j = \sum_i \partial_if \, Y_{ij}$ ve $f \circ \varphi = g$ olan bir $\varphi(z) = z + y(z)$ arayın. Denklemi $n^2$ tane $Y_{ij}$ fonksiyonu için bir sistem olarak yazın ve kapalı fonksiyon teoremiyle çözün.
:::

::: exercise exr:wprp-lean-division {level=2 lean=true}
$R$ değişmeli bir halka ve $I$, $R$'nin $\bigcap_m I^m = 0$ olan bir ideali olsun. $W \in R[[X]]$'in $X^k$'deki katsayısı 1, $i < k$ için $X^i$'deki katsayıları $I$'da ve $i > k$ için $X^i$'deki katsayısı $0$ olsun. Lean'de ispatlayın: $WH = 0$, bütün $\ge k$ derecelerinde geçerliyse $H = 0$'dır. Demek ki $W$'ye bir bölmenin bölümü tek türlü belirlidir.
:::

## Konuşalım

- **Öğretin.** Bir arkadaşınıza, $e^w - 1 - w + z$'nin sıfırlarının neden $z$'ye göre holomorf olmadığını, toplamlarının ise neden holomorf olduğunu anlatın. @fig:wprp-zeros resmini kullanın.
- **Tartışın.** Hazırlık teoreminin integrallerle bir ispatı ve formal serilerle ve kestirimlerle bir ispatı vardır. Bu bölümün hangi olguları integralleri gerektirir?
- **Proje.** Bu bölümün programını üç değişkene genişletin. Sonra $e^w - 1 - w + z_1 + z_2w$'nin Weierstrass polinomunu 3. mertebeye kadar hesaplayın.
