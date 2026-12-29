---
title: En iyi polinom yaklaşımı ve Chebyshev alternasyon teoremi
source: content/N23-special-functions-asymptotics-approximation/12-best-uniform-approximation/index.md
source_hash: "e6cfa9c3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir programın $-1 \le x \le 1$ için $e^x$'i iki çarpma işlemiyle hesaplaması gerektiğini varsayalım. 2. dereceden bir polinom daha fazlasını gerektirmez; örneğin Taylor serisinin başlangıcı olan $1 + x + \frac{x^2}{2}$. Bunun $x = 1$'deki hatası $0.218$'dir. $0.989040 + 1.130184 \, x + 0.554041 \, x^2$ polinomu aynı miktarda işlem ister ve hatası bütün aralıkta en çok $0.0451$'dir. 2. dereceden hiçbir polinom bundan daha iyi değildir. @fig:chba-exponential iki hatayı da gösteriyor.

::: figure fig:chba-exponential {fig=n23-chba-exponential width=0.8}
$[-1, 1]$ üzerinde, 2. dereceden iki $p$ polinomu için $e^x - p(x)$ hatası. Kesikli eğri $1 + x + \frac{x^2}{2}$'ye aittir ve $0.2183$'te biter. Düz çizgili eğri en iyi polinoma aittir. İşaretli dört noktada, $-1$, $-0.4370$, $0.5601$ ve $1$'de, dönüşümlü işaretlerle $\pm 0.04502$ değerlerini alır.
:::

En iyi polinomun hatası, iki yatay seviyeye dönüşümlü işaretlerle dört kez değer. Chebyshev bu örüntüyü polinomlar için buldu ve N3'te bunun bir ispatı vardır. Bu bölüm, örüntünün nereye kadar geçerli olduğunu sorar. Hangi fonksiyon uzaylarında her sürekli fonksiyonun tam olarak bir en iyi yaklaşımı vardır? Cevap, sıfırların sayısı üzerine bir koşuldur ve böyle uzaylarda dönüşümlü işaretler geri gelir.

Bu örüntü, en iyi yaklaşımı betimlemekten fazlasını yapar. Bütün öteki yaklaşımların hatası için bir alt sınır verir, ayrıca geometrik bir seri gibi yakınsayan bir yöntem verir. $[-1, 1]$ üzerinde küçük olan bir polinomun dışarıda neden bir Chebyshev polinomundan daha hızlı büyüyemeyeceğini açıklar. Bölümün sonunda polinomların yerine polinomların oranlarını koyarız. O zaman $|x|$ için hata, $\frac1n$ büyüklüğünden $3 e^{-\sqrt n}$'den küçük bir değere düşer.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir fonksiyon uzayının Haar uzayı olup olmadığına karar vermek ve bunun en iyi yaklaşım için ne anlama geldiğini söylemek;
- birkaç nokta ve işaretle, bir yaklaşımın en iyisi olduğunu ya da en iyiden ne kadar uzakta olduğunu göstermek;
- fonksiyon değiştiğinde en iyi yaklaşımın ne kadar değiştiğini söylemek için güçlü tekliği kullanmak;
- bir en iyi yaklaşımı değişim yöntemiyle hesaplamak ve yöntemin neden yakınsadığını açıklamak;
- bir polinomu ve türevlerini $[-1, 1]$ dışında, $[-1, 1]$ üzerindeki büyüklüğüyle sınırlamak;
- ortalama anlamında en iyi yaklaşımı, bir Chebyshev polinomunun sıfırlarında interpolasyonla bulmak;
- rasyonel bir fonksiyonun tipinin ne olduğunu söylemek ve $|x|$ için Newman sınırını ispatlamak.

## Ön koşullar

N3'ten polinomlarla en iyi düzgün yaklaşıma (@def:sw-best-approximation) ve $T_n(\cos \theta) = \cos n\theta$ olan $T_n$ polinomlarına (@def:sw-chebyshev-polynomial) ihtiyacınız vardır. [[equioscillation|Eş salınım teoremi]] (@thm:sw-equioscillation) aşağıdakilerin özel bir durumudur ve ispatlarımız onu kullanmaz. Kompakt kümelere de ihtiyacınız vardır: ekstrem değer teoremi (@thm:mcont-extreme-value), Heine-Borel teoremi (@thm:cpt-heine-borel) ve sonlu boyutlu normlu uzayların özellikleri (@cor:nsp-finite-dim). N1'den ara değer teoremi (@thm:intermediate-value) ve Rolle teoremi (@thm:rolle) gerekir. A2'den Lagrange interpolasyon formülü (@prop:dual-lagrange) gerekir. Ortalama üzerine olan kısım, N6'daki baskın yakınsaklığı (@thm:mct-dominated) kullanır.

Bu ciltten yalnızca @def:opol-classical içindeki $U_n$ polinomlarının adına ihtiyacınız vardır; bunlar için $U_{n-1}(\cos \theta) = \frac{\sin n\theta}{\sin \theta}$'dır. Metindeki hiçbir ispat 1'den 11'e kadar olan bölümleri kullanmaz.

Bu bölümde bütün fonksiyonlar, başka bir şey söylemediğimiz yerlerde, gerçek değerlidir. $K$, en az bir noktası olan kompakt bir metrik uzaydır ve $C(K)$, $\lVert f \rVert = \max_K |f|$ normuyla, sürekli $f \colon K \to \mathbb{R}$ fonksiyonlarının uzayıdır. $f$'nin bir $V \subseteq C(K)$ kümesine uzaklığı $\operatorname{dist}(f, V) = \inf_{v \in V} \lVert f - v \rVert$'dir. A1'deki gibi $\mathcal{P}_n$, derecesi en çok $n$ olan gerçek polinomların uzayıdır. Boyutu $n + 1$'dir. $f \in C[-1, 1]$'in $\mathcal{P}_n$'ye uzaklığını $E_n(f)$ ile gösteririz. $\operatorname{sgn} t$ sayısı $t > 0$, $t = 0$ ya da $t < 0$ için sırasıyla $1$, $0$ ya da $-1$'dir. $f$'ye bir $v$ yaklaşımının *hatası*, $f - v$ fonksiyonudur: fonksiyon eksi yaklaşım.
