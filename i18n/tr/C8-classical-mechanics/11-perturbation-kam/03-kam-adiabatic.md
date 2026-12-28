---
title: "Adyabatik değişmezler"
source: content/C8-classical-mechanics/11-perturbation-kam/03-kam-adiabatic.md
source_hash: "64057ded"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir lambayı bir ipe asın ve lamba sallanırken ipi yavaşça içeri çekin. İş yaptığınız için enerji değişir. Genlik ve frekans da değişir. Ama bir büyüklük neredeyse sabit kalır ve bu, etkidir.

## Yavaş değişen bir parametre

$H(q, p, \tau)$, bir $\tau$ parametresine bağlı, bir serbestlik dereceli bir Hamilton fonksiyonu olsun. Parametrenin, $\tau = \varepsilon t$ ile, yavaşça hareket etmesine izin veririz. $1/\varepsilon$ anına kadar parametre $0$'dan $1$'e gider, dolayısıyla sonlu büyüklükte bir değişim yapar. Enerji de genel olarak aynısını yapar.

::: definition def:kam-adiabatic-invariant (Adyabatik değişmez)
Her $\kappa > 0$ için, $0 < \varepsilon < \varepsilon_0$ olduğunda ele alınan çözümlerin aşağıdaki koşulu sağladığı bir $\varepsilon_0 > 0$ varsa, $A(q, p, \tau)$ fonksiyonuna $H(q, p, \varepsilon t)$'nin bir **adyabatik değişmez**i (adiabatic invariant) denir:
$$ \bigl\lvert A\bigl( q(t), p(t), \varepsilon t \bigr) - A\bigl( q(0), p(0), 0 \bigr) \bigr\rvert < \kappa \qquad \text{şu aralık için: } 0 \le t \le \frac1\varepsilon . $$ {#eq:kam-adiabatic-def}
:::

::: lean def:kam-adiabatic-invariant
:::

::: proposition prop:kam-adiabatic (Etki bir adyabatik değişmezdir)
$[0, 1]$'i içeren bir açık aralıktaki her sabit $\tau$ için $H(q, p, \tau)$ sisteminin, $a < I < b$ olan bir bölge üzerinde $(\varphi, I)$ etki-açı değişkenleri olduğunu varsayın. Burada $I$, kapalı yörüngenin içindeki alanın $2\pi$'ye bölümüdür. Değişkenler $\tau$'ya pürüzsüz biçimde bağlı ve frekans $\nu(I, \tau) > 0$ olsun. $a < a' < b' < b$ olsun. O zaman $C$ ve $\varepsilon_0 > 0$ vardır, öyle ki $0 < \varepsilon < \varepsilon_0$ için $a' \le I(0) \le b'$ olan her çözüm şunu sağlar:
$$ \lvert I(t) - I(0)\rvert \le C\varepsilon \qquad \text{şu aralık için: } 0 \le t \le \frac1\varepsilon . $$ {#eq:kam-adiabatic-bound}
:::

::: lean prop:kam-adiabatic
:::

Bunu @exr:kam-adiabatic alıştırmasında ispatlarsınız. İspatı iki olgu taşır. Birincisi, dondurulmuş bir $\tau$ için $I$ sabit olduğundan, bir çözüm boyunca $I' = \varepsilon g(\varphi, I, \tau)$'dur. İkincisi, $g$'nin $\varphi$ üzerinden ortalaması $0$'dır. Nedeni bir alandır. $(\varphi, I) \mapsto (q, p)$ dönüşümü her $\tau$ için alanları korur. Demek ki $I = \text{sabit}$ eğrisi her $\tau$ için aynı $2\pi I$ alanını çevreler ve noktaları içe doğru olduğu kadar dışa doğru hareket eder. O zaman ortalama alma ilkesi $J' = 0$ verir ve bir açı ve $\nu > 0$ ile ilke, $\varepsilon$ büyüklüğünde bir hata farkıyla doğrudur.

$\nu > 0$ varsayımı gereklidir. Bir ayırıcı eğrinin yakınında frekans $0$'a gider ve orada etkinin değişimi $O(\varepsilon)$ değildir.

## Bir ipteki sarkaç

::: example ex:kam-pendulum-rope (Uzunluğu yavaşça büyüyen bir sarkaç)
Sarkacın kütlesi $1$ ve, $\tau = \varepsilon t$ ile, uzunluğu $\ell(\tau)$ olsun. Hamilton fonksiyonu, yalnızca zamana bağlı bir terim farkıyla, şudur:
$$ H(q, p, \tau) = \frac{p^2}{2\ell(\tau)^2} - g\ell(\tau)\cos q , $$ {#eq:kam-rope}
$q = 0$ etrafında, en alçak noktanın üzerindeki enerjisi $E$ olan küçük salınımlar için sistem, $\nu = \sqrt{g/\ell}$ olan bir osilatördür. Etkisi $I \approx E/\nu$'dür. Demek ki sabit bir etki şu demektir:
$$ E \propto \ell^{-1/2} , \qquad \text{genlik} \propto \ell^{-3/4} . $$ {#eq:kam-rope-laws}
İkinci yasa $E \approx \frac12g\ell\,q_{\max}^2$'den çıkar. Uzunluk yavaşça iki katına çıkarsa, en alçak noktanın üzerindeki enerji $0.71$ çarpanıyla, salınımın açısı $0.59$ çarpanıyla düşer.
:::

Büyük bir salınım için etkinin elemanter bir formülü yoktur, ama @prop:larn-pendulum onu eliptik integrallerle yazar. `examples/C8/kam` paketi etkiyi aritmetik-geometrik ortalamadan hesaplar ve sarkacı @alg:foe-rk4 yöntemiyle izler. $g = 1$, $\ell = 1 + \varepsilon t$ ve $q(0) = 1$ olan durgun bir başlangıç alırız.

| $\varepsilon$ | 0.01 | 0.005 | 0.0025 |
| --- | --- | --- | --- |
| $I$'nın en büyük göreli değişimi | 0.0083 | 0.0041 | 0.0021 |

$\varepsilon = 0.01$ için en alçak noktanın üzerindeki enerji $0.4597$'den $0.3329$'a düşer ve bu $\%28$'lik bir kayıptır. Etki $\%1$'den az değişir ve değişim $\varepsilon$ ile orantılıdır.

@fig:kam-adiabatic içinde yörünge biçimini değiştirir ve alanını korur.

::: figure fig:kam-adiabatic {fig=c8-kam-adiabatic width=0.95}
$\ell = 1 + \varepsilon t$ ve $\varepsilon = 0.01$ olan sarkaç. (a) $q$ ve $p$ düzleminde, ilk salınım (kesikli) ve son salınım (vurgulu) sırasındaki yörünge. Eğri dar ve yüksek olur, alanı ise aynı kalır. (b) $\varepsilon t$'ye karşı, her biri ilk değerine bölünmüş olarak, en alçak noktanın üzerindeki enerji (açık renkli) ve etki (vurgulu).
:::

@fig:kam-adiabatic(a) içindeki iki eğriye ispatın bir resmi olarak bakın. Birinci eğri üzerindeki bir nokta ailesi, sonuncunun yakınındaki bir aileye gider. Akış @thm:hmec-liouville gereğince alanları korur ve yavaş değişim eğrinin bütün noktalarına neredeyse aynı biçimde davranır.

::: check chk:kam-adiabatic
1. Kütlesi $1$ olan bir top, aralarındaki uzaklık $L$ olan iki duvar arasında $v$ hızıyla gidip geliyor. Etkisini bulun. $L$ yavaşça yarıya inerse enerjisine ne olur?
2. Salıncaktaki bir çocuk, vücudunu hareket ettirerek birkaç salınımda genliği iki katına çıkarıyor. Bu neden @prop:kam-adiabatic ile çelişmez?
:::
