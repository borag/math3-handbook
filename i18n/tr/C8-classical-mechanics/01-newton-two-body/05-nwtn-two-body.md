---
title: "İki cisim problemi"
source: content/C8-classical-mechanics/01-newton-two-body/05-nwtn-two-body.md
source_hash: "ab851b01"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Güneş sabit bir merkez değildir: her gezegen, Güneş kendisini nasıl çekiyorsa Güneş'i öyle çeker. Bu kısım, iki cismin hareketini kütle merkezlerinin düzgün bir hareketine ve bir cismin sabit bir merkezî alandaki hareketine ayırır [@arnold1989, §10], [@landau1976, §13].

$r = \lvert \mathbf{x}_1 - \mathbf{x}_2 \rvert > 0$ olmak üzere, kütleleri $m_1, m_2 > 0$ olan iki noktanın, $C^2$ sınıfından bir $U(r)$ potansiyel enerjisiyle hareketine **iki cisim problemi** (two-body problem) denir:
$$ m_1 \mathbf{x}_1'' = -U'(r) \frac{\mathbf{x}_1 - \mathbf{x}_2}{r} , \qquad m_2 \mathbf{x}_2'' = -U'(r) \frac{\mathbf{x}_2 - \mathbf{x}_1}{r} . $$ {#eq:nwtn-two-body}
Newton'un üçüncü yasasının söylediği gibi, kuvvetler eşit ve zıttır.

::: definition def:nwtn-reduced-mass (İndirgenmiş kütle)
$\mu = m_1 m_2/(m_1 + m_2)$ sayısına, kütleleri $m_1$ ve $m_2$ olan iki noktanın **indirgenmiş kütle**si (reduced mass) denir; böylece $1/\mu = 1/m_1 + 1/m_2$'dir.
:::

::: lean def:nwtn-reduced-mass
:::

İndirgenmiş kütle iki kütleden de küçüktür. Bir gezegen ve Güneş için $\mu$, gezegenin kütlesine yakındır.

::: theorem thm:nwtn-two-body (İki cisim probleminin indirgenmesi)
$m = m_1 + m_2$, $\mathbf{X} = (m_1\mathbf{x}_1 + m_2\mathbf{x}_2)/m$ ve $\mathbf{x} = \mathbf{x}_1 - \mathbf{x}_2$ olsun. O zaman $(\mathbf{x}_1, \mathbf{x}_2)$ ancak ve ancak şu denklemler sağlanırsa @eq:nwtn-two-body denklemlerini çözer:
$$ \mathbf{X}'' = \mathbf{0} \qquad \text{ve} \qquad \mu \, \mathbf{x}'' = -U'(\lvert \mathbf{x} \rvert) \frac{\mathbf{x}}{\lvert \mathbf{x} \rvert} . $$ {#eq:nwtn-relative}
Demek ki kütle merkezi düzgün hareket eder, $\mathbf{x}$ ise $U$ potansiyel enerjili merkezî alanda kütlesi $\mu$ olan bir nokta gibi hareket eder. Cisimlerin yerleri şunlardır:
$$ \mathbf{x}_1 = \mathbf{X} + \frac{m_2}{m} \mathbf{x} , \qquad \mathbf{x}_2 = \mathbf{X} - \frac{m_1}{m} \mathbf{x} , $$ {#eq:nwtn-bodies}
enerji de $E = \frac12 m \lvert \mathbf{X}' \rvert^2 + \frac12 \mu \lvert \mathbf{x}' \rvert^2 + U(\lvert \mathbf{x} \rvert)$'dir.
:::

::: proof
@eq:nwtn-bodies doğrudan bir hesapla kontrol edilir. $\mathbf{G} = -U'(r)\mathbf{x}/r$ olsun; böylece @eq:nwtn-two-body, $m_1\mathbf{x}_1'' = \mathbf{G}$ ve $m_2\mathbf{x}_2'' = -\mathbf{G}$ der. Bunlar geçerliyse $m\mathbf{X}'' = \mathbf{G} - \mathbf{G} = \mathbf{0}$ ve $\mathbf{x}'' = \mathbf{G}/m_1 + \mathbf{G}/m_2 = \mathbf{G}/\mu$'dür. Tersine, @eq:nwtn-relative geçerliyse @eq:nwtn-bodies gereğince $m_1\mathbf{x}_1'' = (m_1 m_2/m) \mathbf{x}'' = \mathbf{G}$ ve $m_2\mathbf{x}_2'' = -\mu\mathbf{x}'' = -\mathbf{G}$'dir.

Enerji için @eq:nwtn-bodies eşitliklerini $\frac12 m_1\lvert\mathbf{x}_1'\rvert^2 + \frac12 m_2\lvert\mathbf{x}_2'\rvert^2$'de yerine koyun. $\pm (m_1 m_2/m) \mathbf{X}' \cdot \mathbf{x}'$ karışık terimleri birbirini götürür ve $(m_1 m_2^2 + m_2 m_1^2)/m^2 = \mu$'dür.
:::

::: lean thm:nwtn-two-body
:::

Kütle merkezinin çerçevesinde $\mathbf{X} = \mathbf{0}$'dır ve iki cisim, bağıl yörüngenin $m_2/m$ ve $-m_1/m$ ile ölçeklenmiş kopyaları üzerinde dolanır. Demek ki @sec:nwtn-central kısmının sonuçları, $m$ yerine $\mu$ ile, $\mathbf{x}$ için geçerlidir.

Kütle çekimi için $U = -G m_1 m_2/r$'dir ve @eq:nwtn-relative şu hâle gelir:
$$ \mathbf{x}'' = -G(m_1 + m_2) \frac{\mathbf{x}}{\lvert \mathbf{x} \rvert^3} . $$ {#eq:nwtn-relative-gravity}
Bağıl konum, kütlesi $m_1 + m_2$ olan sabit bir merkezin alanındaki bir cisim gibi hareket eder. Bu, @sec:nwtn-kepler kısmının Kepler problemidir.

::: example ex:nwtn-two-body (Kütle oranı 3 olan iki cisim)
$G = 1$, $m_1 = 3/4$ ve $m_2 = 1/4$ olsun. O zaman $\mu = 3/16$ ve $G(m_1 + m_2) = 1$'dir, dolayısıyla $\mathbf{x}$ örnek yörüngenin denklemine uyar. $\mathbf{x} = (1, 0)$, $\mathbf{x}' = (0, 1.2)$ ve $\mathbf{0}$'da durgun kütle merkeziyle başlayın. O zaman $\mathbf{x}$ örnek elips üzerinde dolanır ve $\mathbf{x}_1 = \frac14 \mathbf{x}$, $\mathbf{x}_2 = -\frac34 \mathbf{x}$'tir. Ağır cisim, hafif cismin elipsinin üçte biri büyüklüğünde bir elips üzerinde, öteki yanda dolanır. @fig:nwtn-two-body içindeki resmin gösterdiği gibi, ikisinin de bir odağı kütle merkezindedir.
:::

::: figure fig:nwtn-two-body {fig=c8-nwtn-two-body width=0.85}
Kütle merkezlerinin (çarpı) etrafında, $m_1 = 3/4$ ve $m_2 = 1/4$ olan iki cisim. Doğru parçaları cisimleri beş eşit aralıklı anda birleştirir ve kütle merkezinden geçer. Bir Runge-Kutta hesabında kütle merkezi $10^{-12}$ duyarlıkla $\mathbf{0}$'da, $\mathbf{x}_1 - \mathbf{x}_2$ de $10^{-6}$ duyarlıkla örnek elips üzerinde kalır.
:::

::: pitfall pit:nwtn-two-body-sun (İki cisim, daha fazlası değil)
İndirgeme yalnızca iki cisim için kesindir. Güneş sisteminde gezegenler birbirini de çeker ve Güneş, bütün sistemin kütle merkezi etrafında hareket eder. İki cisim yörüngesi ana terimdir, öteki gezegenler küçük bir düzeltme ekler.
:::

::: check chk:nwtn-two-body
1. İki birim kütlenin indirgenmiş kütlesini ve $\mathbf{X} = \mathbf{0}$ iken konumlarını $\mathbf{x}$ cinsinden bulun.
2. @ex:nwtn-two-body örneğinde hafif cismin kütle merkezine en büyük uzaklığı nedir?
3. İki birim kütle birbirini $U = -1/r$ ile çekiyor. $\mathbf{x}$ için denklemi yazın. $m_1$ iki katına çıkarılır ve $U$ aynı kalırsa denklem nasıl değişir?
:::
