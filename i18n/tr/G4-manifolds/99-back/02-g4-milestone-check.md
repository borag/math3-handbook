---
title: Dönüm noktası kontrolü
source: content/G4-manifolds/99-back/02-g4-milestone-check.md
source_hash: "d46538b9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kontrol kitabın kilometre taşını sınar: sınırı olan, kompakt, yönlendirilmiş bir manifold için Stokes teoremi, $\int_M d\omega = \int_{\partial M} \omega$, ve onun ilk kullanımı olan de Rham grupları. Ayrıca oraya götüren araçları da sınar. 15 soru vardır: kitabın kesimleri için dört grup ve kilometre taşı için bir grup. Çoğu kişi kalemle yaklaşık iki saate ihtiyaç duyar. Cevaplar @sec:g4-milestone-answers kısmındadır ve her cevap yeniden okunacak kısımları belirtir.

## Manifoldlar ve dönüşümler

1. $\mathbb{R}P^2$ noktalarını $[x : y : z]$ ile yazın. $\mathbb{R}P^2$'yi örten üç harita verin ve tanım kümelerini belirtin. $\{x \ne 0\}$ üzerindeki haritadan $\{y \ne 0\}$ üzerindeki haritaya geçiş dönüşümünü, tanım kümesini ve Jacobi determinantını bulun. Atlas neden pürüzsüzdür? Determinant, kesişim üzerinde tek bir işaret korur mu?
2. $SO(3)$'ün, gerçek $3 \times 3$ matrislerin $M(3, \mathbb{R}) = \mathbb{R}^9$ uzayında kompakt bir gömülü altmanifold olduğunu gösterin. Boyutunu ve $I$ noktasındaki ve bir $A$ dönmesindeki teğet uzaylarını bulun. $SO(3)$ neden $O(3)$ içinde hem açık hem kapalıdır?
3. Her pürüzsüz manifoldun bir Riemann metriği olduğunu göstermek için birimin ayrışımını kullanın. Aynı yöntem, hiçbir yerde sıfır olmayan yerel vektör alanlarına uygulandığında $S^2$ üzerinde başarısız olur. Başarısız olan adımı bulun ve hangi teoremin hiçbir onarımın mümkün olmadığını gösterdiğini söyleyin.

## Alanlar ve demetler

4. $\mathbb{R}^2$ üzerinde $X = -y \, \partial_x + x \, \partial_y$ ve $Y = \partial_x$ olsun. $X$ ve $Y$'nin akışlarını bulun ve $[X, Y]$'yi hesaplayın. İki akış değişmeli midir? Cevabınızı orijinde, $Y$'nin akışını $1$ süresince ve $X$'in akışını $\pi/2$ süresince, iki sırayla da uygulayarak test edin.
5. $S^3$'ün teğet demetinin aşikâr olduğunu gösterin. Hangi teorem $TS^2$'nin aşikâr olmadığını söyler? $TS^2$ ile aşikâr bir doğru demetinin toplamının aşikâr olduğunu gösterin ve bunun neden teoremle çelişmediğini açıklayın.
6. $X$, 4. sorudaki alan olsun ve $Z = x \, \partial_x - y \, \partial_y$ olsun. $dx$ 1-formunun, $dx \wedge dy$ alan formunun ve $g = dx^2 + dy^2$ metriğinin $X$ ve $Z$ boyunca Lie türevlerini hesaplayın. İki vektör alanından hangileri alan formunu korur? Hangileri Killing alanıdır?

## Formlar ve integral

7. $\mathbb{R}^2 \setminus \{0\}$ üzerinde $\omega = (x \, dy - y \, dx)/(x^2 + y^2)$ olsun. $d\omega = 0$ olduğunu gösterin. $\omega$'nın kutupsal koordinatlarla ve $F(x, y) = (x^2 - y^2, 2xy)$ dönüşümüyle geri çekmesini bulun. Birim çember $C$ üzerinde, saat yönünün tersine dolaşarak $\int_C \omega$ değerini bulun ve $\omega$'nın tam olmadığı sonucunu çıkarın.
8. Şu manifoldlardan hangileri yönlendirilebilirdir: $\mathbb{R}P^2$, $\mathbb{R}P^3$, açık Möbius şeridi, $T^2$ ve $SO(3)$? $\mathbb{R}P^2$ ve $\mathbb{R}P^3$ için cevabınızı kürenin karşıt nokta dönüşümüyle ispatlayın.
9. Her $k$ için $H^k(\mathbb{R}^3 \setminus \{0\})$ grubunu bulun. $\mathbb{R}^2 \setminus \{0\}$ ile $\mathbb{R}^3 \setminus \{0\}$'ın homotopi denk olmadığını gösterin. $\mathbb{R}^3 \setminus \{0\}$ üzerindeki $(x \, dy \wedge dz + y \, dz \wedge dx + z \, dx \wedge dy)/(x^2 + y^2 + z^2)^{3/2}$ 2-formunun kapalı olduğunu ve tam olmadığını gösterin.

## İntegrallenebilirlik ve simetri

10. Bir $a$ gerçek sayısı için $\theta = dz - a y \, dx - x \, dy$ ve $D_a = \ker\theta$ olsun; bu, $\mathbb{R}^3$ üzerinde bir düzlem alanıdır. $D_a$'nın bir çatısını ve iki alanının parantezini bulun. Hangi $a$ için $D_a$ integrallenebilirdir? Cevabınızı $\theta \wedge d\theta$ ile kontrol edin ve $D_a$ integrallenebilir olduğunda yaprakları bulun.
11. $\mathbf{n} = (1, 1, 1)/\sqrt{3}$ ve $K = \hat{\mathbf{n}}$ olsun. $\exp(\frac{2\pi}{3} K)$ ifadesini Rodrigues formülüyle hesaplayın ve elde ettiğiniz dönmeyi tarif edin. Aynı üsteli veren bütün $B \in \mathfrak{so}(3)$ elemanlarını bulun.
12. $\rho \colon S^3 \to SO(3)$, $\rho(q)(v) = q v \bar{q}$, çift örtü olsun. $\rho$'nun 11. sorudaki dönmeye gönderdiği iki birim kuaterniyonu bulun. $t \mapsto \exp(tK)$, $0 \le t \le 2\pi$, döngüsü $SO(3)$ içinde kapalıdır. Onu $1$ noktasından başlayarak $S^3$'e yükseltin ve bitiş noktasını bulun. $SO(3)$'ün Betti sayıları nedir?

## Dönüm noktası

13. $\mathbb{R}^3$ üzerinde $\eta = z \, dx \wedge dy$ olsun. Dışa doğru yönlendirmeyle $\int_{S^2} \eta$ değerini, iki yarım küreyi grafik olarak alarak bulun ve sonra kapalı birim yuvar üzerinde Stokes teoremiyle yeniden bulun. Sonra $T$, dışa doğru yönlendirmeli $\psi(u, v) = ((2 + \cos v)\cos u, (2 + \cos v)\sin u, \sin v)$ simidi olsun. $\int_T \eta$ değerini $\psi$ üzerinden bulun ve sonra dolu simit üzerinde Stokes teoremiyle yeniden bulun. $\eta$'nın $T$'ye kısıtlaması tam mıdır?
14. $U$ ve $V$, $(\theta, \varphi)$ açılarında, $T^2$ simidinden sırasıyla $\varphi = 0$ çemberi ve $\varphi = \pi$ çemberi çıkarılarak elde edilen kümeler olsun. $U$, $V$ ve $U \cap V$ için de Rham gruplarını bulun. Bu örtünün Mayer-Vietoris dizisini ve her dönüşümün rankını kullanarak $H^0(T^2)$, $H^1(T^2)$ ve $H^2(T^2)$ gruplarını hesaplayın. $T^2$ ile $S^2$'nin difeomorf olmadığı, hatta homotopi denk bile olmadığı sonucunu çıkarın.
15. $F \colon S^2 \to S^2$, stereografik haritada $F(z) = z^3 - 3z$ ve $F(\infty) = \infty$ olan dönüşüm olsun. $\infty$ noktası dahil $F$'nin kritik noktalarını ve kritik değerlerini bulun. $\deg F$ değerini $0$'ın ters görüntülerinden hesaplayın ve $1$'in ters görüntüleriyle kontrol edin. $F$, özdeşlik dönüşümüne, karşıt nokta dönüşümüne ya da bir sabit dönüşüme pürüzsüz homotop mudur?

## Nereden başlamalı

12 ya da daha fazla soruyu doğru yaptıysanız ve bunların arasında 13, 14 ve 15. sorular da varsa kilometre taşına ulaştınız demektir ve @sec:g4-where-next içindeki ciltlere hazırsınız. Bir soruyu kaçırdıysanız cevabının belirttiği kısımları okuyun ve soruyu yeniden çözün. Aynı gruptan iki ya da daha fazla soruyu kaçırdıysanız o kesimin bölümlerini, düzeyi 2 olan alıştırmalarıyla birlikte yeniden okuyun.
