---
title: Özet
source: content/G3-curves-and-surfaces/12-constant-curvature/summary.md
source_hash: "d52853e3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Yay uzunluğuyla parametrize edilmiş $(\varphi, \psi)$ profilli bir dönel yüzeyin $K$ eğriliği ancak ve ancak $\varphi'' + K\varphi = 0$ ise sabittir (@eq:ccs-profile). $K = 1$ için bu, küreyi, iğleri ve şişkinlikleri verir. $K = -1$ için hiperboloit türünü, koni türünü ve psödoküreyi verir (@thm:ccs-revolution). Psödoküre, traktrisin dönel yüzeyidir; $K = -1$ ve alanı $2\pi$'dir (@prop:ccs-pseudosphere).
- Geodezik kutupsal koordinatlarda, sabit $K$ eğrilikli bir yüzeyin metriği yalnızca $K$'ye bağlıdır (@eq:ccs-polar-metric). Bu yüzden aynı sabit eğriliğe sahip iki yüzey yerel olarak izometriktir. İzometrinin bir noktadaki diferansiyeli istenen herhangi bir dönüşüm olabilir (@thm:ccs-minding).
- Hiperbolik düzlem, $ds^2 = (du^2 + dv^2)/v^2$ metriğiyle $v > 0$ yarı düzlemidir. $K = -1$ olur (@thm:ccs-hyperbolic-curvature). Geodezikleri düşey doğrular boyunca ve merkezleri $u$ ekseni üzerinde olan yarım çemberler boyunca uzanır ve her zaman için tanımlıdır (@thm:ccs-hyperbolic-geodesics). Bir üçgenin alanı $\pi - (\alpha + \beta + \gamma)$'dır (@prop:ccs-hyperbolic-area). Psödoküre, $u$'nun $2\pi$ modülünde alındığı $v > 1$ bölgesidir (@ex:ccs-pseudosphere-map).
- Göbek noktası olmayan bir noktada $k_1$ yerel maksimuma, $k_2$ yerel minimuma sahipse orada $K \le 0$ olur (@thm:ccs-hilbert-lemma). Bu yüzden $K$ sabit olan ya da $K > 0$ ve $H$ sabit olan kompakt ve bağlantılı bir yüzey bir küredir (@thm:ccs-liebmann, @thm:ccs-constant-mean).
- Geodezikleri her zaman için tanımlı olan bir yüzeye tam yüzey denir. Hopf ve Rinow teoremi denk koşullar verir (@def:ccs-complete, @thm:ccs-hopf-rinow). $K \le 0$ için üstel dönüşüm, bütün teğet düzlemde bir yerel difeomorfizmadır (@thm:ccs-hadamard).
- $K = -1$ olan bir yüzeyde asimptotik eğriler bir Chebyshev ağı oluşturur; burada $E = G = 1$ ve $F = \cos\theta$'dır (@thm:ccs-chebyshev). $\theta$ açısı $\theta_{uv} = \sin\theta$ sine-Gordon denklemini sağlar (@thm:ccs-sine-gordon). Bu yüzden ağın her dörtgeninin alanı $2\pi$'den küçüktür (@prop:ccs-net-area). Hiperbolik düzlemdeki bir daire herhangi bir alana sahip olabilir. Bu yüzden $K = -1$ olan hiçbir tam yüzey $\mathbb{R}^3$ içinde bulunamaz (@thm:ccs-hilbert).
- Bir ızgara üzerindeki sine-Gordon denkleminin bir çözümü ve çatı denklemleri, bilgisayarla $K = -1$ olan yüzeyler verir (@alg:ccs-goursat, @alg:ccs-surface). Kink çözümü psödoküreyi verir.
- $K \le -\delta < 0$ olan hiçbir tam yüzey uzayda bulunamaz (@thm:ccs-efimov). Ama her kısa yüzeyin $C^1$ sınıfından izometrik gömmeleri vardır (@thm:ccs-nash-kuiper) ve düz simidin de böyle bir gömmesi vardır.
