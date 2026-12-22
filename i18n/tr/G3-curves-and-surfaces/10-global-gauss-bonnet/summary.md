---
title: Özet
source: content/G3-curves-and-surfaces/10-global-gauss-bonnet/summary.md
source_hash: "7cbdf18a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Regüler bölge, sınırı sonlu sayıda ayrık eğrisel çokgenden oluşan kompakt bir kümedir (@def:ggb-regular-region). Bir üçgenleme onu, yalnızca bir köşede ya da bir ayrıtın tamamında buluşan üçgenlere ayırır ve her iç ayrıt iki üçgenin içinde yer alır (@def:ggb-triangulation). Üçgenlemeler vardır (@thm:ggb-triangulations-exist). Simidin $m, n \ge 3$ için bir ızgara üçgenlemesi vardır, ayrıca $7$ köşeli bir üçgenlemesi de vardır.
- Bir üçgenlemenin Euler karakteristiği $\chi = V - E + F$ değeridir (@def:ggb-euler-characteristic). Bir üçgenin ya da bir ayrıtın içine köşe eklemek onu değiştirmez (@thm:ggb-refinement). Dışbükey bir çokyüzlü için $V - E + F = 2$ olur. Bu, Legendre'ın küresel çokgenlerin alanlarını kullanan ispatından gelir (@thm:ggb-euler-polyhedra).
- Regüler bir bölge için $\sum \int_{C_i} \kappa_g\,ds + \iint_R K\,dA + \sum \theta_l = 2\pi\chi(\mathcal{T})$ olur (@thm:ggb-gauss-bonnet-region). Kompakt yönlendirilmiş bir yüzey için $\iint_S K\,dA = 2\pi\chi(S)$ olur (@thm:ggb-gauss-bonnet). Demek ki $\chi$ üçgenlemeye bağlı değildir ve bir difeomorfizma onu korur (@thm:ggb-chi-invariant).
- Küreye difeomorf her yüzeyin toplam eğriliği $4\pi$'dir. Simide difeomorf her yüzeyin toplam eğriliği $0$'dır ve yüzeyde $K < 0$ olan noktalar vardır (@prop:ggb-torus-total). Pürüzsüz çemberler boyunca yapıştırılan bölgelerin Euler karakteristikleri toplanır (@lem:ggb-gluing) ve $k$ delikli küre için $\chi = 2 - k$'dir.
- Cinsi $g$ olan kompakt bağlantılı bir yüzey, yani $g$ kulplu bir küre (@def:ggb-genus), $\chi = 2 - 2g$ ve $\iint K\,dA = 4\pi(1 - g)$ değerlerine sahiptir (@prop:ggb-genus-chi). Cins, yüzeyi difeomorfizma farkıyla belirler (@thm:ggb-classification). $K > 0$ ise $S$ küreye difeomorftur (@prop:ggb-positive-sphere) ve iki basit kapalı jeodezik kesişir (@prop:ggb-closed-geodesics-meet).
- Bir vektör alanının yalıtılmış bir sıfırının indeksi, alanın bir haritada küçük bir çember boyunca dolanım sayısıdır (@def:ggb-index). Bu indeks çembere ya da haritaya bağlı değildir (@prop:ggb-index-independent). Kompakt yönlendirilmiş bir yüzeydeki bir alanın indeksleri toplanınca $\chi(S)$ eder (@thm:ggb-poincare-hopf). Bu yüzden küre gibi $\chi \ne 0$ olan bir yüzeydeki her alanın bir sıfırı vardır (@thm:ggb-hairy-ball). Simidin ise hiç sıfırı olmayan alanları vardır.
- Dışbükey bir çokyüzlünün açı eksiklikleri toplanınca $4\pi$ eder (@thm:ggb-descartes). Kapalı bir ağda toplamları $2\pi(V - E + F)$ olur (@thm:ggb-discrete-gauss-bonnet). @alg:ggb-discrete, $V$, $E$, $F$ değerlerini ve açı eksikliklerini sayar. Cinsi $0$'dan $3$'e kadar (ikisi dahil) olan ağlarda $\chi = 2, 0, -2, -4$ ve $2\pi\chi$ toplamlarını yuvarlama hatası farkıyla bulur.
