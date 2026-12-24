---
title: Kitap sonu değerlendirmesinin cevapları
source: content/G3-curves-and-surfaces/99-back/03-g3-milestone-answers.md
source_hash: "e78a3d60"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bunlar @sec:g3-milestone-check kısmının cevaplarıdır. Her cevabın ardından parantez içinde yeniden okunacak kısımlar verilmiştir. Doğru olan başka bir ispat da doğru sayılır. Normal ve asli eğriliklerin işaretleri birim normalin seçimine bağlıdır. Bu yüzden hangi normali kullandığını söyleyen ve ters işaretli çıkan bir cevap da doğrudur.

## Eğriler

1. Burada $\boldsymbol{\gamma}'(1) = (1, 2, 3)$, $\boldsymbol{\gamma}''(1) = (0, 2, 6)$ ve $\boldsymbol{\gamma}'''(1) = (0, 0, 6)$ olur. Sonra $\boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' = (6, -6, 2)$ bulunur. Bunun uzunluğu $\sqrt{76} = 2\sqrt{19}$'dur ve $\lVert\boldsymbol{\gamma}'\rVert = \sqrt{14}$'tür. Böylece $\kappa = 2\sqrt{19}/14^{3/2} \approx 0.166$ olur. Üç türevin determinantı $(6, -6, 2) \cdot (0, 0, 6) = 12$'dir, dolayısıyla $\tau = 12/76 = 3/19$ olur. (@sec:scv-any-parameter.)
2. $x = 3\cos t$ ve $y = \sin t$ ile $x'y'' - y'x'' = 3$ ve $x'^2 + y'^2 = 9\sin^2 t + \cos^2 t$ buluruz. Böylece $\kappa_s = 3/(9\sin^2 t + \cos^2 t)^{3/2}$ olur. En büyük değer $(\pm 3, 0)$ noktalarında $3$'tür, en küçük değer ise $(0, \pm 1)$ noktalarında $1/9$'dur. Bu dört nokta, dört tepe noktası teoreminin istediği tepe noktalarıdır. İntegral, dönen teğetler teoremine göre $2\pi$'dir, çünkü elips basittir ve saat yönünün tersine dolanır. (@sec:gpc-signed, @sec:gpc-turning-tangents, @sec:gpc-four-vertex.)
3. Hayır. İzoperimetrik eşitsizlik olan $L^2 \ge 4\pi A$ bize $36 \ge 12\pi \approx 37.7$ verirdi ve bu yanlıştır. (@sec:gpc-isoperimetric.)

## Yüzeyler ve formları

4. Burada $\mathbf{x}_u = (-v\sin u, v\cos u, 1)$ ve $\mathbf{x}_v = (\cos u, \sin u, 0)$ olur. Böylece $E = 1 + v^2$, $F = 0$ ve $G = 1$ bulunur. Alan $\int_0^{2\pi}\int_0^1 \sqrt{1 + v^2}\,dv\,du = \pi\bigl(\sqrt2 + \ln(1 + \sqrt2)\bigr) \approx 7.21$'dir. (@sec:ffm-definition, @sec:ffm-area.)
5. Orijinde $xy$'nin gradyanı $0$'dır, dolayısıyla $E = G = 1$, $F = 0$ olur ve ikinci temel form Hesse matrisidir: yukarı doğru normal için $e = 0$, $f = 1$, $g = 0$. Şekil operatörünün matrisi $\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$'dir. Özdeğerleri, $(1, 1)/\sqrt2$ ve $(1, -1)/\sqrt2$ doğrultularındaki asli eğrilikler olan $1$ ve $-1$'dir. Böylece $K = -1$ ve $H = 0$ olur. $\cos^2\theta\,\kappa_1 + \sin^2\theta\,\kappa_2$ normal eğriliği, yüzeyin içinde yer alan iki doğru boyunca, $(1, 0)$ ve $(0, 1)$ doğrultularında $0$'dır. (@sec:gmap-shape-operator, @sec:gmap-principal, @sec:gcv-graphs.)
6. @eq:gcv-torus içinde $A = 2$ ve $R = 1$ alınırsa $K = \cos v/(2 + \cos v)$ olur. Dış yarıda ($\cos v > 0$) pozitif, iç yarıda ($\cos v < 0$) negatiftir ve üst ile alt çemberlerde ($v = \pm\pi/2$) $0$'dır. $c \mapsto c/(2 + c)$ fonksiyonu artandır, bu yüzden en büyük değer dış ekvatorda $1/3$, en küçük değer iç ekvatorda $-1$'dir. Dış ekvatorda asli eğrilikler, yarıçapı $1$ olan meridyen çemberi boyunca $1$ ve yarıçapı $3$ olan paralel boyunca $1/3$'tür. Çarpımları $K = 1/3$'tür. (@sec:gcv-definitions, @sec:gcv-revolution.)

## İçsel geometri

7. $E = 1$ ve $F = 0$ olduğundan @thm:egr-orthogonal bize $K = -(\sqrt G)_{uu}/\sqrt G = -\cosh u/\cosh u = -1$ verir. Düzlemin bir parçasında $K = 0$'dır ve bir izometri Theorema Egregium gereğince $K$'yi korur. Bu yüzden bu yüzeyin hiçbir parçası düzlemin bir parçasına izometrik değildir. Minding teoremine göre bu yüzey, psödoküreye ve $\mathbb{H}$'ye yerel olarak izometriktir. (@sec:egr-theorem, @sec:ccs-minding.)
8. Birim kürede $\phi$ enlemindeki bir paralelin yarıçapı $r = \cos\phi$'dir. Clairaut bağıntısına göre $r\cos\theta$, jeodezik boyunca sabittir. Burada $\theta$, jeodeziğin paralelle yaptığı açıdır. Başlangıçta $r = 1$ ve $\theta = 30^\circ$'dir, dolayısıyla sabit $\cos 30^\circ$'dir. En yüksek noktada jeodezik bir paralele teğettir, yani $\theta = 0$ ve $\cos\phi = \cos 30^\circ$ olur. En yüksek enlem $30^\circ$'dir. Jeodezik, düzlemi ekvator düzlemiyle $30^\circ$'lik açı yapan bir büyük çemberdir ve bu çember de $30^\circ$ enlemine ulaşır. (@sec:geo-clairaut.)
9. Kutup noktası çevresindeki $\rho$ yarıçaplı jeodezik çember, $\rho$ kutup açısındaki paraleldir. Böylece $C(\rho) = 2\pi\sin\rho$ ve $A(\rho) = 2\pi(1 - \cos\rho)$ olur. $\sin\rho = \rho - \rho^3/6 + O(\rho^5)$ olduğundan $2\pi\rho - C(\rho) = \pi\rho^3/3 + O(\rho^5)$ buluruz. Böylece $3(2\pi\rho - C)/(\pi\rho^3) \to 1 = K$ olur. Aynı biçimde $12(\pi\rho^2 - A)/(\pi\rho^4) \to 1$ olur. (@sec:geo-polar-curvature.)
10. Yarıçapı $2$ olan kürede $K = 1/4$'tür. Açı fazlalığı $\pi/2 + 2\pi/3 - \pi = \pi/6$'dır. Yerel Gauss-Bonnet teoremine göre fazlalık $\iint K\,dA = A/4$'e eşittir, dolayısıyla alan $2\pi/3$'tür. (@sec:lgb-triangles.)

## Özel yüzeyler

11. Burada $\mathbf{x}_u = (-\cosh v\sin u, \cosh v\cos u, 0)$ ve $\mathbf{x}_v = (\sinh v\cos u, \sinh v\sin u, 1)$ olur. Böylece $E = G = \cosh^2 v$ ve $F = 0$ bulunur. Vektörel çarpım $\cosh v\,(\cos u, \sin u, -\sinh v)$'dir, dolayısıyla $N = (\cos u, \sin u, -\sinh v)/\cosh v$ olur. Sonra $e = -1$, $f = 0$ ve $g = 1$ bulunur. Böylece $H = (eG + gE)/(2EG) = 0$ ve $K = -1/\cosh^4 v$ olur. Toplam eğrilik $\int_0^{2\pi}\int_{-\infty}^{\infty} -\cosh^{-2} v\,dv\,du = -4\pi$'dir. $N$'nin üçüncü bileşeni $-\tanh v$'dir ve $(-1, 1)$ aralığındaki her değeri bir kez alır. Böylece Gauss dönüşümü, iki kutup çıkarılmış küreyi bir kez örter ve onun alanı olan $4\pi$, toplam eğriliğin mutlak değeridir. (@sec:msf-examples, @sec:msf-gauss-map.)
12. $v$ ekseni üzerinde yay uzunluğu $dv/v$'dir, dolayısıyla uzunluk $\int_1^2 dv/v = \ln 2$'dir. $\mathbb{H}$'deki bir jeodezik üçgenin alanı, $K = -1$ olduğundan, $\pi$ eksi iç açılar toplamıdır. Alan $\pi - (\pi/2 + \pi/4 + \pi/6) = \pi/12$'dir. (@sec:ccs-hyperbolic-plane, @sec:lgb-triangles.)

## Dönüm noktası

13. Elipsoit küreye difeomorftur, dolayısıyla $\chi = 2$ olur ve Gauss-Bonnet teoremi $\iint K\,dA = 4\pi$ verir. Simide difeomorf bir yüzeyde $\chi = 0$'dır, yani $\iint_S K\,dA = 0$ olur. $S$'nin orijine en uzak noktasında @thm:gcv-compact-elliptic gereğince $K > 0$'dır. Her yerde $K \ge 0$ olsaydı, $K$ sürekli ve o noktanın yakınında pozitif olduğundan integral pozitif olurdu. Demek ki bir yerde $K < 0$'dır. (@sec:ggb-theorem, @sec:gcv-compact.)
14. Bir köşe ile o köşedeki bir üçgenden oluşan çiftleri sayın: $3F = 6V$, dolayısıyla $F = 2V$ olur. Her ayrıt iki üçgende bulunur, bu yüzden $2E = 3F$ ve $E = 3V$ olur. Böylece $\chi = V - E + F = 0$ bulunur. Yüzey cinsi $1$ olan bir simittir ve $\iint_S K\,dA = 0$'dır. @sec:ggb-triangulations içindeki yedi köşeli simit bir örnektir. Her köşede beş üçgen olursa $F = 5V/3$ ve $E = 5V/2$ olur, dolayısıyla $\chi = V/6 > 0$ bulunur. $\chi > 0$ olan kompakt, bağlantılı, yönlendirilmiş bir yüzey küredir. Bu yüzden $\chi = 2$, $V = 12$ ve $\iint_S K\,dA = 4\pi$ olur. İkosahedron bir örnektir. (@sec:ggb-euler-characteristic, @sec:ggb-genus.)
15. Cins $2$ için $\chi = 2 - 2g = -2$ olur, dolayısıyla $\iint_S K\,dA = -4\pi$ bulunur. Poincaré-Hopf teoremine göre bir vektör alanının sıfırlarının indeksleri toplamı $\chi = -2$'dir. Hiç sıfırı olmayan bir alan toplamı $0$ verirdi, bu yüzden $S$ üzerindeki her vektör alanının bir sıfırı vardır. Her sıfırın indeksi $-1$ ise tam $2$ sıfır vardır. Ayrık Gauss-Bonnet teoremine göre ağın açı eksiklikleri toplamı $2\pi\chi = -4\pi$'dir. (@sec:ggb-genus, @sec:ggb-poincare-hopf, @sec:ggb-discrete.)
