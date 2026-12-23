---
title: "Asallardaki dalgalar"
source: content/T3-analytic-number-theory/07-explicit-formula/01-anxf-opening.md
source_hash: "fb3d4d6d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\psi(x) - x$ farkının ilk değerleri şunlardır.

| $x$ | $10$ | $20$ | $30$ | $40$ | $50$ | $60$ | $70$ | $80$ | $90$ | $100$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $\psi(x) - x$ | $-2.17$ | $-0.73$ | $-1.52$ | $-3.79$ | $-0.51$ | $-2.47$ | $-3.46$ | $-0.54$ | $-0.53$ | $-5.95$ |

Hiçbir kural görünmüyor. $x$'e birkaç dalga ekliyoruz ve bunların nereden geldiğini daha sonra soruyoruz.

## Tek bir dalga

$\zeta(s)$'nin gerçek eksenin yukarısındaki ilk sıfırı olan, $\gamma_\rho = 14.134725$ yükseklikli $\rho = \frac12 + i\gamma_\rho$'yu ve eşleniği $\bar\rho$'yu alın. $x > 0$ için $\frac{x^\rho}{\rho}$ ve $\frac{x^{\bar\rho}}{\bar\rho}$ sayıları eşleniktir, dolayısıyla toplamları gerçektir. $\rho = |\rho| e^{i\alpha}$ ve $x^\rho = \sqrt x \, e^{i\gamma_\rho \log x}$ yazın. O zaman şu eşitlik geçerlidir:
$$ \frac{x^\rho}{\rho} + \frac{x^{\bar\rho}}{\bar\rho} = \frac{2 \sqrt x}{|\rho|} \cos( \gamma_\rho \log x - \alpha ) , \qquad \alpha = \arg \rho = \arctan 2\gamma_\rho . $$ {#eq:anxf-wave}
Bu, $\log x$ değişkeninde bir dalgadır. Periyodu $\frac{2\pi}{\gamma_\rho}$, büyüklüğü ise $\frac{2}{|\rho|}$ çarpı $\sqrt x$'tir. $\alpha$ açısı $\frac\pi2$'den biraz küçüktür. Dolayısıyla dalga $\frac{2\sqrt x}{\gamma_\rho} \sin(\gamma_\rho \log x)$'e yakındır.

| sıfır | $\gamma_\rho$ | genlik $\frac{2}{\lvert \rho \rvert}$ | $\log x$'teki periyot |
| --- | --- | --- | --- |
| 1 | $14.134725$ | $0.1414$ | $0.4445$ |
| 2 | $21.022040$ | $0.0951$ | $0.2989$ |
| 3 | $25.010858$ | $0.0799$ | $0.2512$ |

$x$, $e^{0.4445} = 1.56$ katına çıkarsa ilk dalga bir kez yukarı ve aşağı gider. @fig:anxf-waves üç dalgayı ve toplamlarını gösterir.

::: figure fig:anxf-waves {fig=t3-anxf-waves width=0.95}
Üst kısım: @eq:anxf-wave ile verilen ilk üç dalganın $\sqrt x$'e bölünmüş hâli, $\log x$'e karşı: birinci (düz), ikinci (kesikli) ve üçüncü (noktalı). Alt kısım: üç dalganın toplamının eksi işaretlisi (kalın mavi eğri) ve $\frac{\psi(x) - x}{\sqrt x}$ (sıçramaları olan ince siyah çizgi).
:::

::: example ex:anxf-first-wave (x = 20.5'te on dalga)
Bu bölümün açıklayacağı şu pürüzsüz fonksiyonla başlıyoruz:
$$ x - \log 2\pi - \tfrac12 \log\Big( 1 - \frac{1}{x^2} \Big) , $$ {#eq:anxf-smooth-part}
$x = 20.5$'te değeri $18.6633$'tür. İlk dalganın genliği $0.1414 \cdot \sqrt{20.5} = 0.6402$'dir. Açısı $14.134725 \cdot 3.0204 - 1.5354 = 41.157$'dir ve bu sayının kosinüsü $-0.950$'dir. Demek ki dalga $-0.608$'dir ve onu çıkarırız.

| çıkarılan dalgalar | $0$ | $1$ | $2$ | $3$ | $4$ | $5$ | $10$ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| sonuç | $18.6633$ | $19.2717$ | $18.9985$ | $18.9389$ | $19.1537$ | $19.3905$ | $19.6556$ |

Gerçek değer $\psi(20.5) = \log 232\,792\,560 = 19.2657$'dir. İlk dalga hatanın hemen hemen tamamını onarır. Sonrakiler daha küçüktür ve gerçek değerin çevresinde yukarı aşağı gider.
:::

## Soru

@fig:anxf-opening içindeki eğriler, @eq:anxf-smooth-part fonksiyonu eksi ilk 10 ve ilk 50 dalgadır. $\psi(x)$'in bütün sıçramalarını, belirli bir keskinliğe kadar izlerler.

Dalgalar nereden gelir? Köprü Bölüm 1'dedir: $\sum \Lambda(n) n^{-s} = -\frac{\zeta'}{\zeta}(s)$. $\zeta(s)$'nin bir $\rho$ sıfırı, sağ tarafın bir kutbudur. $\psi(x)$'i $-\frac{\zeta'}{\zeta}(s)$'nin bir integrali olarak yazabilirsek rezidü teoremi her kutbu bir terime dönüştürür. $s = 1$'deki kutup $x$ ana terimini, sıfırlar ise dalgaları verir.

Kısım 7.2 integrali bulur, Kısım 7.3 ve 7.4 sıfırların arasından geçen yolları bulur, Kısım 7.5 ise integrali kaydırır.

::: check chk:anxf-opening
1. $\gamma_\rho = 100$ olan bir sıfırın dalgasının $\log x$'teki periyodu ve genliği nedir?
2. $\frac{\psi(x) - x}{\sqrt x}$'in ilk dalgasının $x = 20.05$ yakınında bir maksimumu vardır. Bir sonraki maksimumu hangi daha büyük $x$'in yakınındadır?
3. Bir sıfırın $\beta_\rho = 0.9$ olduğunu varsayın. Dalgasının büyüklüğü $x$ ile nasıl büyürdü?
:::
