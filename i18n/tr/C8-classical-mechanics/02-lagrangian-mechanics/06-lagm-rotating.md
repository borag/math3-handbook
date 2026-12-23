---
title: "Dönen çerçeveler"
source: content/C8-classical-mechanics/02-lagrangian-mechanics/06-lagm-rotating.md
source_hash: "b196e416"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Newton denklemleri eylemsiz çerçevelerde geçerlidir, ayaklarınızın altındaki zemin ise döner. Lagrange denklemlerinde dönen bir çerçeve, zamana bağlı bir koordinat değişimidir. Onu $L$'ye koyuyor ve kuvvetleri okuyoruz [@arnold1989, §27; @landau1976, §39].

## Dönen bir çerçevenin kuvvetleri

$\mathbf{n}$ birim vektörü dönmenin ekseni, $\Omega$ açısal hızı ve $\boldsymbol{\Omega} = \Omega\mathbf{n}$ olsun. $A(t)$, $\mathbf{n}$ etrafında $\Omega t$ açısı kadar dönme olsun. Dönen çerçevedeki koordinatları $\mathbf{y}$ olan bir nokta, eylemsiz çerçevede $\mathbf{x} = A(t)\mathbf{y}$'dedir. O zaman $A'(t)\mathbf{y} = A(t)(\boldsymbol{\Omega} \times \mathbf{y})$'dir, dolayısıyla
$$ \mathbf{x}' = A(t)\bigl( \mathbf{y}' + \boldsymbol{\Omega} \times \mathbf{y} \bigr) . $$ {#eq:lagm-frame-velocity}

::: proposition prop:lagm-rotating-frame (Dönen bir çerçevede hareket)
Kütlesi $m$ olan bir noktanın, dönen çerçevede $t$'ye bağlı olmayan bir $U(\mathbf{y})$ potansiyel enerjisi olsun. Lagranjiyeni $\mathbf{y}$ koordinatlarında
$$ L(\mathbf{y}, \mathbf{v}) = \tfrac12 m\lvert\mathbf{v} + \boldsymbol{\Omega} \times \mathbf{y}\rvert^2 - U(\mathbf{y}) , $$ {#eq:lagm-frame-l}
ve Lagrange denklemleri şudur:
$$ m\mathbf{y}'' = -\nabla U - 2m\,\boldsymbol{\Omega} \times \mathbf{y}' - m\,\boldsymbol{\Omega} \times (\boldsymbol{\Omega} \times \mathbf{y}) . $$ {#eq:lagm-frame-equation}
:::

::: proof
$A(t)$ dönmesi uzunlukları korur, dolayısıyla @eq:lagm-frame-velocity, $T = \frac12 m\lvert\mathbf{y}' + \boldsymbol{\Omega} \times \mathbf{y}\rvert^2$ verir. $\mathbf{X}(\mathbf{y}, t) = A(t)\mathbf{y}$ ile @prop:lagm-lagrange-equations gereğince hareketler, @eq:lagm-frame-l Lagranjiyeninin Lagrange denklemlerinin çözümleridir. $\mathbf{u} = \mathbf{v} + \boldsymbol{\Omega} \times \mathbf{y}$ olsun. O zaman $\partial L/\partial\mathbf{v} = m\mathbf{u}$'dur. Bir $\mathbf{h}$ vektörü için $\frac12\lvert\mathbf{u}\rvert^2$'nin $\mathbf{y}$'ye göre $\mathbf{h}$ boyunca türevi $\mathbf{u} \cdot (\boldsymbol{\Omega} \times \mathbf{h}) = -(\boldsymbol{\Omega} \times \mathbf{u}) \cdot \mathbf{h}$'dir, dolayısıyla $\partial L/\partial\mathbf{y} = -m\,\boldsymbol{\Omega} \times \mathbf{u} - \nabla U$'dur. Lagrange denklemleri
$$ m(\mathbf{y}'' + \boldsymbol{\Omega} \times \mathbf{y}') = -m\,\boldsymbol{\Omega} \times \mathbf{y}' - m\,\boldsymbol{\Omega} \times (\boldsymbol{\Omega} \times \mathbf{y}) - \nabla U , $$
yani @eq:lagm-frame-equation denklemidir.
:::

::: lean prop:lagm-rotating-frame
:::

Sağdaki ikinci terim olan $-2m\,\boldsymbol{\Omega} \times \mathbf{y}'$, **Coriolis kuvveti**dir (Coriolis force) [@coriolis1835]. Yalnızca dönen çerçevede hareket eden bir noktaya etki eder ve hız vektörüne ortogonaldir, dolayısıyla iş yapmaz. Üçüncü terim merkezkaç kuvvetidir. Eksenden dışarı yönelir, büyüklüğü eksene olan uzaklığın $m\Omega^2$ katıdır ve $\nabla\bigl( \frac12 m\lvert\boldsymbol{\Omega} \times \mathbf{y}\rvert^2 \bigr)$'ye eşittir. Enerji fonksiyonu
$$ E = \tfrac12 m\lvert\mathbf{y}'\rvert^2 + U(\mathbf{y}) - \tfrac12 m\lvert\boldsymbol{\Omega} \times \mathbf{y}\rvert^2 , $$ {#eq:lagm-frame-energy}
olduğundan merkezkaç kuvvetinin bir potansiyeli vardır ve Coriolis kuvveti $E$'de geçmez.

::: pitfall pit:lagm-coriolis (Coriolis kuvveti küçük ölçeklerde küçüktür)
Dünya'da $\Omega$, saniyede $7.292 \times 10^{-5}$'tir. $30$ m/s hızındaki bir top en çok $2\Omega v = 0.0044$ m/s$^2$ ivme alır; bu, $g$'nin yaklaşık $1/2200$'üdür. Günlerce süren bir fırtınayı bu kuvvet döndürür. Bir lavabodaki suyu döndürmez.
:::

## Halkadaki boncuk

@ex:lagm-hoop-equation örneğindeki halkanın çerçevesinde boncuk yer çekimini ve merkezkaç kuvvetini hisseder. @eq:lagm-hoop denklemi, $q'' = -V'(q)$ korunumlu sistemidir; burada
$$ V(q) = -\frac{g}{R}\cos q - \frac{\Omega^2}{2}\sin^2 q . $$ {#eq:lagm-hoop-potential}

::: proposition prop:lagm-hoop (Boncuğun denge noktaları)
1. $\Omega^2 \le g/R$ ise $(-\pi, \pi]$'deki denge noktaları $0$ ve $\pi$'dir. En alçak nokta olan $0$ kararlı, $\pi$ kararsızdır.
2. $\Omega^2 > g/R$ ise, $\cos q_* = g/(R\Omega^2)$ olan iki denge noktası daha vardır: $\pm q_*$. Bunlar kararlıdır, $0$ ve $\pi$ ise kararsızdır. $\pm q_*$ etrafındaki küçük salınımların frekansı $\Omega\sin q_*$'dır.
:::

::: lean prop:lagm-hoop
:::

Bunu @exr:lagm-hoop alıştırmasında ispatlarsınız. Demek ki açısal hız $\sqrt{g/R}$'yi geçtiğinde en alçak nokta kararlılığını yitirir ve ondan iki yeni kararlı nokta ayrılır. Bu, N4'teki [[pitchfork-bifurcation|dirgen çatallanmasının]] mekanik bir sistemdeki hâlidir. @fig:lagm-hoop bütün açısal hızlar için denge noktalarını gösteriyor.

::: figure fig:lagm-hoop {fig=c8-lagm-hoop width=1.0}
(a) $q_*$ denge noktasında halkadaki boncuk, yer çekimi ve merkezkaç kuvvetiyle. Toplamlarının halka boyunca bileşeni yoktur. (b) $\Omega^2R/g$'ye karşı denge noktaları. Düz çizgiler kararlı, kesikli çizgiler kararsızdır. $\pm q_*$ dalları $0$'dan $\Omega^2 = g/R$'de ayrılır.
:::

::: example ex:lagm-hoop-numbers (25 santimetrelik bir halka)
$R = 0.25$ m ve $g = 9.81$ m/s$^2$ için kritik açısal hız saniyede $\sqrt{g/R} = 6.264$, yani dakikada $59.8$ turdur. Onun altında boncuk en altta durur. $\Omega^2 = 2g/R$'de, yani dakikada $84.6$ turda, $\cos q_* = \frac12$'dir ve boncuk $60$ derecede durur. Her açısal hızda $q_* < 90$ derecedir: boncuk hiçbir zaman merkezin yüksekliğinde durmaz.
:::

## Foucault sarkacı

1851'de Foucault, Dünya'nın dönmesini bir sarkaçla gösterdi [@foucault1851]. Sarkacın $\beta$ enleminde, uzunluğu $\ell$ olan uzun bir teli olsun ve salınımları küçük olsun. $(y_1, y_2)$, $y_1$ doğuya ve $y_2$ kuzeye olmak üzere, zemindeki bir çerçevede yatay konum ve $\nu^2 = g/\ell$ olsun. Birinci mertebede $\boldsymbol{\Omega}$'nın yalnızca $\Omega\sin\beta$ düşey bileşeni önemlidir ve merkezkaç kuvveti yalnızca $g$'nin değerini ve yönünü değiştirir. Demek ki @eq:lagm-frame-equation şu hâle gelir:
$$ y_1'' = -\nu^2y_1 + 2\Omega\sin\beta \, y_2' , \qquad y_2'' = -\nu^2y_2 - 2\Omega\sin\beta \, y_1' . $$ {#eq:lagm-foucault}
@exr:lagm-foucault alıştırmasında bu denklemleri çözersiniz: top bir düzlemde salınır ve düzlem $-\Omega\sin\beta$ açısal hızıyla döner. Eksi işareti, Dünya'nın kuzey yarısında, yukarıdan bakıldığında saat yönü demektir. Paris'te, $\beta = 48.85$ derecede, düzlem saatte $11.3$ derece döner ve tam bir dönüş $31.8$ saat sürer. Ekvatorda dönmez. @fig:lagm-foucault yolu, görebilmeniz için gerçekte olduğundan çok daha hızlı bir dönmeyle gösteriyor.

::: figure fig:lagm-foucault {fig=c8-lagm-foucault width=0.6}
$\nu = 1$ ve $\Omega\sin\beta = 0.05$ için yukarıdan Foucault sarkacı. Top, noktada durgun hâlden başlar. Her salınım kendi sağına sapar ve yol, sivri noktaları genlik çemberi üzerinde olan bir rozettir.
:::

::: check chk:lagm-rotating
1. Bir nokta eylemsiz bir çerçevede duruyor. Dönen bir çerçevedeki hareketini betimleyin ve onun için @eq:lagm-frame-equation denklemini $U = 0$ ile kontrol edin.
2. Bir tren $\beta > 0$ enleminde kuzeye gidiyor. Coriolis kuvveti onu hangi yana bastırır?
3. Foucault sarkacının düzlemi hangi enlemde $48$ saatte bir kez döner? Dünya'nın bir dönüşü için $24$ saat alın.
:::
