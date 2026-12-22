---
title: "Bağlantı: izotermal koordinatlar"
source: content/G6-riemann-surfaces/01-riemann-surfaces/09-rsurf-link-g3.md
source_hash: "f188dcb7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

G3, $\mathbb{R}^3$ içindeki yüzeyleri birinci temel formlarıyla inceler. Bu kısım, bağlantılı ve yönlendirilmiş her düzgün yüzeyin bir Riemann yüzeyi olduğunu ve G3'ün cinsinin Kısım 1.8'in cinsi olduğunu gösterir. Sonraki bölümler buna dayanmaz.

## İzotermal koordinatlar {#sec:rsurf-link-g3-isothermal link=G3}

Düzgün bir $S$ yüzeyinin bir $\mathbf{x}(u, v)$ parametrizasyonu, $E = G$ ve $F = 0$ olduğunda izotermal koordinatlara sahiptir (@def:ffm-isothermal). O zaman birinci temel form, $\lambda > 0$ olmak üzere $\lambda (du^2 + dv^2)$'dir, dolayısıyla $\mathbf{x}$ açıları korur. @thm:ffm-isothermal-existence gereğince $S$'nin her noktası böyle bir parametrizasyonun görüntüsündedir. G3 bu teoremi ispatsız verir ve @thm:msf-isothermal onu minimal yüzeyler için ispatlar.

$S$ yönlendirilmiş olsun ve yalnızca yönlendirmeyle uyuşan izotermal parametrizasyonları kullanın. $z = u + i v$ yazın; böylece her $\mathbf{x}^{-1}$ tersi, değerleri $\mathbb{C}$'de olan bir haritadır. $\mathbf{x}$ ve $\mathbf{y}$ bunlardan ikisi ve $f = \mathbf{x}^{-1} \circ \mathbf{y}$ geçiş dönüşümleri olsun. İkisi de birinci temel formu $du^2 + dv^2$'nin pozitif bir katına geri çeker. Demek ki $f$'nin her noktadaki türevi ortogonal bir matrisin pozitif bir katıdır. Determinantı pozitiftir, bu yüzden bir dönme ile bir homotetinin çarpımıdır, yani bir $\begin{pmatrix} a & -b \\ b & a \end{pmatrix}$ matrisidir. Bunlar Cauchy-Riemann denklemleridir, bu yüzden $f$ holomorftur. Yönlendirmeyle uyuşan izotermal haritalar $S$ üzerinde holomorf bir atlas oluşturur. Bağlantılı ve yönlendirilmiş bir düzgün yüzey, $\mathbb{R}^3$'ün bir alt uzayı olarak, sayılabilir bir tabanı olan bir Hausdorff uzayıdır, bu yüzden bir Riemann yüzeyidir. Karmaşık yapısı yalnızca metriğe ve yönlendirmeye bağlıdır: yönlendirmeyi koruyan bir izometri biholomorf bir dönüşümdür.

Minimal bir yüzey için daha fazlası doğrudur. İzotermal bir parametrizasyonun koordinat fonksiyonları harmoniktir, bu yüzden her noktanın yakınında holomorf fonksiyonların gerçek kısımlarıdır. Bu, G3, Bölüm 11'deki Weierstrass gösterimidir. Tersine, Bölüm 9 her Riemann yüzeyinin, karmaşık yapısıyla uyumlu ve eğriliği sabit olan bir metrik taşıdığını gösterir.

## G3'ün cinsi {#sec:rsurf-link-g3-genus link=G3}

G3, kompakt ve bağlantılı bir yüzeyin cinsini ayrık kulplarıyla tanımlar (@def:ggb-genus) ve cinsi $g$ olan bir yüzeyin Euler karakteristiğinin $2 - 2g$ olduğunu gösterir (@thm:ggb-classification). @eq:rsurf-euler-genus gereğince aynı sayı Kısım 1.8'in cinsini belirler. Demek ki kompakt, bağlantılı ve yönlendirilmiş bir düzgün $S$ yüzeyi için G3'ün cinsi, yukarıdaki karmaşık yapının $g(S)$ cinsidir ve global Gauss-Bonnet teoremi şöyle okunur:
$$ \iint_S K \, dA = 2 \pi (2 - 2 g(S)) , $$
bu eşitlik @thm:ggb-gauss-bonnet teoreminden gelir. O teorem $\mathbb{R}^3$ içindeki yüzeyler hakkındadır, ama aynı formül kompakt ve yönlendirilmiş soyut bir yüzey üzerindeki bir metrik için de geçerlidir. Demek ki, sabit $K$ eğrilikli bir metriği olan kompakt bir Riemann yüzeyi üzerinde cins, $K$'nin işaretini belirler: $g = 0$ için $K > 0$, $g = 1$ için $K = 0$ ve $g \ge 2$ için $K < 0$. Bölüm 10 son durumu hiperbolik düzlemle birlikte kullanır.
