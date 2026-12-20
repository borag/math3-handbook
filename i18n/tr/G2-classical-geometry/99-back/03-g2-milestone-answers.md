---
title: Dönüm noktası kontrolünün cevapları
source: content/G2-classical-geometry/99-back/03-g2-milestone-answers.md
source_hash: "fb1a579a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bunlar @sec:g2-milestone-check kısmındaki soruların cevaplarıdır. Her cevabın ardından parantez içinde yeniden okunacak kısımlar verilir. Başka bir doğru ispat da doğru kabul edilir.

## Öklid düzlemi ve uzayı

1. Düzlemde $3^2 = 9$ nokta ve $3^2 + 3 = 12$ doğru vardır. Her doğruda $3$ nokta bulunur ve her noktadan $4$ doğru geçer. $(0, 0)$ ve $(1, 2)$ noktalarından geçen doğru $y = 2x$ doğrusudur. Bu doğrunun noktaları $(0, 0)$, $(1, 2)$ ve $(2, 1)$'dir, çünkü $\mathbb{F}_3$ içinde $2 \cdot 2 = 4 = 1$. Paralelleri, $(0, 1)$, $(1, 0)$, $(2, 2)$ noktalarını içeren $y = 2x + 1$ ile $(0, 2)$, $(1, 1)$, $(2, 0)$ noktalarını içeren $y = 2x + 2$ doğrularıdır. (@sec:hax-finite-models.)
2. $\rho_{0, 90^\circ}(z) = iz$ ve $\rho_{1, 90^\circ}(w) = 1 + i(w - 1)$ için bileşke $z \mapsto 1 + i(iz - 1) = -z + 1 - i$ olur. Bu, $(1 - i)/2$ noktası etrafındaki yarım dönüştür. (@sec:ipl-classification ve @sec:ipl-composition.)
3. Toplam $1 + 6 + 3 + 8 + 6 = 24$ eleman vardır. Bunlar özdeşlik, $3$ yüz ekseni etrafında $\pm 90^\circ$ ve $180^\circ$ dönmeler, $4$ köşe ekseni etrafında $\pm 120^\circ$ dönmeler ve $6$ ayrıt ekseni etrafında $180^\circ$ dönmelerdir. Grup dört uzun köşegeni permüte eder, dördünü de yalnızca özdeşlik sabit tutar ve $24 = |S_4|$. (@sec:isp-solid-groups.)
4. $\Lambda$ kafesinin bir tabanında $\theta$ kadar dönmenin matrisi tam sayılı olur, bu yüzden izi $2 \cos \theta$, $-2, -1, 0, 1, 2$ değerlerinden biridir. Demek ki $\theta$, $\pi$, $2\pi/3$, $\pi/2$, $\pi/3$ ya da $0$'dır. Bir duvar kâğıdı grubunun ötelemeleri bir kafes oluşturur ve her elemanın doğrusal kısmı bu kafesi kendi üzerine taşır, bu yüzden hiçbir dönmenin mertebesi $5$ olamaz. (@sec:wpg-lattices ve @sec:wpg-wallpaper.)

## Afin geometri ve konikler

5. Evet. Çarpım $2 \cdot (1/2) \cdot 1 = 1$ olduğundan, Ceva teoremine göre üç doğru bir noktada kesişir. Barisentrik koordinatlarda $P = (0 : 1 : 2)$, $Q = (1 : 0 : 2)$ ve $R = (1 : 1 : 0)$'dır. $AP$, $BQ$ ve $CR$ doğruları sırasıyla $(x : 1 : 2)$, $(1 : y : 2)$ ve $(1 : 1 : z)$ noktalarını içerir, bu yüzden $(1 : 1 : 2) = (A + B + 2C)/4$ noktasında kesişirler. (@sec:afg-ceva-menelaus.)
6. Formun matrisinin satırları $(1, 2)$ ve $(2, 1)$'dir. $(1, 1)$ üzerinde özdeğer $3$, $(1, -1)$ üzerinde özdeğer $-1$'dir. Döndürülmüş koordinatlarda $u = (x + y)/\sqrt{2}$ ve $v = (x - y)/\sqrt{2}$ için denklem $3u^2 - v^2 = 1$ olur. Bu, eksenleri $y = x$ ve $y = -x$ olan bir hiperboldür. Hiperbol için $a \ge b$ gerekmediğinden bu, Öklid normal biçimidir. $u' = \sqrt{3}\, u$ ölçeklemesi afin normal biçimi $u'^2 - v^2 = 1$ verir. (@sec:cnq-euclidean ve @sec:cnq-affine.)

## Küre ve projektif düzlem

7. Her köşede beş yüz buluşur ve köşeden geçen eksen etrafında $2\pi/5$ kadar dönme bunları devirli olarak permüte eder. Bu yüzden küresel üçgenin her açısı $2\pi/5$'dir. Girard teoremine göre alanı $3 \cdot 2\pi/5 - \pi = \pi/5$'dir. O zaman $20 \cdot \pi/5 = 4\pi$ olur, bu da $S^2$'nin alanıdır. (@sec:sph-area.)
8. $q = 3$ için $q^2 + q + 1 = 13$ nokta ve $13$ doğru vardır, her doğruda $q + 1 = 4$ nokta bulunur. Doğru $(1, 0, 1) \times (0, 1, 1) = (-1, -1, 1) = (2, 2, 1)$ ile verilir, yani $2x + 2y + z = 0$ doğrusudur. Noktaları $[1 : 0 : 1]$, $[0 : 1 : 1]$, $[1 : 1 : 2]$ ve $[1 : 2 : 0]$'dır. (@sec:rpp-homogeneous ve @sec:rpp-axioms.)
9. $(A, B; C, D) = (c - a)(d - b)/((c - b)(d - a))$ ile $(0, 1; 2, 3) = (2 \cdot 2)/(1 \cdot 3) = 4/3$ buluruz. Harmonik eşlenik için $(0, 1; 2, D) = 2(D - 1)/D = -1$ eşitliği $2D - 2 = -D$ verir, yani $D = 2/3$. (@sec:pmap-cross-ratio.)

## Hiperbolik düzlem ve Klein programı

10. $\cosh \ln 2 = 5/4$ olduğundan hiperbolik Pisagor teoremi $\cosh c = 25/16$ verir, yani $c = \operatorname{arcosh}(25/16) \approx 1.016$. Öklid hipotenüsü $\sqrt{2} \ln 2 \approx 0.980$ olduğundan hiperbolik hipotenüs daha uzundur. (@sec:hyb-trigonometry.)
11. $\mathbb{D}$ içinde $d(0, r) = 2 \operatorname{artanh} r = \ln \frac{1 + r}{1 - r}$ olduğundan $d(0, 1/2) = \ln 3$. Cayley dönüşümü $\psi(z) = i(1 + z)/(1 - z)$, $0$'ı $i$'ye ve $1/2$'i $3i$'ye götürür ve $\mathbb{U}$ içinde $d(i, 3i) = \ln 3$. Üçgenin alanı eksikliğine eşittir: $\pi - \pi/2 - \pi/4 - \pi/6 = \pi/12$. (@sec:pdh-disc, @sec:pdh-half-plane ve @sec:pdh-metric.)
12. Zincir $\mathrm{E}(2) \subset \mathrm{Sim}(2) \subset \mathrm{AGL}_2(\mathbb{R}) \subset \mathrm{PGL}_3(\mathbb{R})$ biçimindedir. Afin dönüşümler, sonsuzdaki doğruyu koruyan projektif dönüşümlerdir. Benzerlikler uzaklıkları korumaz, $x \mapsto 2x$ bunu gösterir, ama açıları ve uzaklıkların oranlarını korur. Afin dönüşümler açıları da korumaz, $(x, y) \mapsto (x + y, y)$ kayması bunu gösterir, ama paralelliği ve bir doğru üzerindeki oranları korur. Projektif dönüşümler bunları da korumaz, çünkü sonsuzdaki doğruyu oynatabilirler. Dört grubun hepsi geliş ilişkisini ve bir doğru üzerindeki dört noktanın çapraz oranını korur. (@sec:erl-program ve @sec:erl-hierarchy.)

## Dönüm noktası

13. $x = y + 1$ ve $y = x + 1$ denklemlerinin çözümü yoktur, bu yüzden $f$ hiçbir noktayı sabit tutmaz. $f = \tau_{(1, 1)} \sigma_\ell$ yazın; burada $\ell$, $y = x$ doğrusudur ve $\sigma_\ell(x, y) = (y, x)$. $(1, 1)$ vektörü $\ell$'ye paraleldir, bu yüzden $f$, ekseni $\ell$ olan bir kayan yansımadır. $m_1 \colon x + y = 0$ ve $m_2 \colon x + y = 1$ doğruları için $\sigma_{m_1}(x, y) = (-y, -x)$ ve $\sigma_{m_2}(x, y) = (1 - y, 1 - x)$ olur, bu yüzden $\sigma_{m_2} \sigma_{m_1} = \tau_{(1, 1)}$. Böylece $f = \sigma_{m_2} \sigma_{m_1} \sigma_\ell$. Her yansımanın determinantı $-1$'dir, $f$'nin doğrusal kısmının determinantı da öyledir. Bu yüzden $f$'ye eşit olan $k$ yansımanın bir çarpımında $k$ tek sayıdır. Tek başına bir yansımanın sabit noktaları vardır, $f$'nin ise yoktur. Bu yüzden üç yansıma gerekir. (@sec:ipl-reflections, @sec:ipl-classification ve @sec:ipl-composition.)
14. $A$ dönüşümü küreyi $e_3$ ekseni etrafında $90^\circ$ döndürür ve $x_3 = 0$ ekvatoruna göre yansıtır. $\sigma_a(x) = (x_1, -x_2, x_3)$ ve $\sigma_b(x) = (x_2, x_1, x_3)$, sırasıyla $x_2 = 0$ ve $x_1 = x_2$ düzlemlerine göre yansımalar olsun. O zaman $\sigma_b \sigma_a e_1 = e_2$, $\sigma_b \sigma_a e_2 = \sigma_b(-e_2) = -e_1$ ve $\sigma_b \sigma_a e_3 = e_3$ olur, yani $\sigma_b \sigma_a$, $90^\circ$ açılı dönmedir. $\sigma_3(x) = (x_1, x_2, -x_3)$ ile $A = \sigma_3 \sigma_b \sigma_a$ buluruz. Soru 13'te olduğu gibi $\det A = -1$ ve $A$, $S^2$ üzerinde hiçbir noktayı sabit tutmaz, çünkü özdeğerleri $i$, $-i$ ve $-1$'dir. Bu yüzden üç yansıma gerekir. (@sec:sph-isometries.)
15. $\cosh \ln 2 = 5/4$ ve $\sinh \ln 2 = 3/4$ ile $A = r_{e_2} B_{\ln 2}$ matrisinin satırları $(5/4, 0, 3/4)$, $(0, -1, 0)$ ve $(3/4, 0, 5/4)$'tir. $x_2 = 0$ doğrusunun noktaları $p(s) = (\sinh s, 0, \cosh s)$'dir. O zaman $B_{\ln 2}\, p(s) = p(s + \ln 2)$ ve $r_{e_2}$, $p(s)$'yi sabit tutar, bu yüzden $A\, p(s) = p(s + \ln 2)$. $A$'nın bir sabit noktası $x$ için $x_2 = -x_2$ olur, yani $x$ bu doğru üzerindedir ve $A$ onu oynatır. Demek ki $A$, bu doğru boyunca bir kayan yansımadır. $B_{\ln 2}$'yi yansımalarla yazmak için $y = B_{\ln 2}\, e_3 = (3/4, 0, 5/4)$ alın. O zaman $\langle e_3 - y, e_3 - y \rangle = 9/16 - 1/16 = 1/2$, bu yüzden $n = \sqrt{2}\, (3/4, 0, 1/4)$ ile $r_n$, $e_3$ ile $y$'yi değiştirir ve $r_{e_1}$, $e_3$'ü sabit tutar. Böylece $G = B_{\ln 2}^{-1} r_n r_{e_1}$'in determinantı $1$'dir ve $G$, $e_3$ ile $e_2$'yi sabit tutar, yani $G = I$. Demek ki $B_{\ln 2} = r_n r_{e_1}$ ve $A = r_{e_2} r_n r_{e_1}$. Önceki sorularda olduğu gibi $\det A = -1$ ve $A$ hiçbir noktayı sabit tutmaz, bu yüzden üç yansıma gerekir. (@sec:hyb-lorentz-group ve @sec:hyb-classification.)
