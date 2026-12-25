---
title: Testin cevapları
source: content/N20-geometric-measure-theory/99-back/01-n20-answers.md
source_hash: "e0076636"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Hazır mısınız?

Bunlar, kitabın başındaki @sec:n20-are-you-ready sorularının cevaplarıdır. Her cevabın ardından gelen parantez, o beceriyi öğreten daha önceki bir kitabın kısmını belirtir. Bir soruyu kaçırdıysanız o kısmı okuyun, sonra soruyu yeniden çözün.

1. $s$ boyutu $2 \cdot 3^{-s} = 1$ denklemini sağlar, bu yüzden $s = \log 2/\log 3 = 0.6309$ olur. $\mathcal{H}^s$ ölçüsü $3^s = 2$ çarpanıyla büyür. (N6, Kısım 13.3 ve 13.5.)
2. Limitler 1, $1/2$ ve $1/4$'tür. Teorem, hemen her $x$ için limitin $f(x)$ olduğunu söyler. Kenarların noktaları istisnadır ve hepsi birlikte bir sıfır kümesi oluşturur. (N6, Kısım 10.4.)
3. En uzun aralık $(4.5, 8)$'dir ve $(3, 5)$ onunla kesişir. Öbür ikisinden $(1, 4)$ daha uzundur ve $(0, 2)$ onunla kesişir. Dolayısıyla lemma $(4.5, 8)$ ve $(1, 4)$ aralıklarını seçer. Üç kat büyütüldüklerinde $(1, 11.5)$ ve $(-2, 7)$ olurlar ve bunlar $(0, 8)$ olan birleşimi örter. (N6, Kısım 10.2.)
4. İlk integraller Riemann toplamlarıdır ve limitleri $\int_0^1 f \, dx$'tir. İkinci integral $f(j)$'dir ve bu, büyük $j$ için 0'dır. Her $\nu_j$'nin kütlesi 1'dir ve limit ölçü 0'dır. Kütle sonsuza kaçar. (N6, Kısım 12.6.)
5. $\{f > t\}$ kümesi, 0 etrafındaki $1 - t$ yarıçaplı açık disktir. Dolayısıyla $\int f \, dx = \int_0^1 \pi(1 - t)^2 \, dt = \pi/3$ olur; bu, birim disk üzerindeki 1 yükseklikli bir koninin hacmidir. (N6, Kısım 7.6.)
6. $|x|$'in zayıf türevi $x < 0$ için $-1$, $x > 0$ için $1$'dir. $u$ basamak fonksiyonu ve bir $\varphi$ test fonksiyonu için $-\int u \varphi' \, dx = -\int_0^1 \varphi' \, dx = \varphi(0)$ elde ederiz. Yerel integrallenebilir hiçbir $g$, bütün $\varphi$'ler için $\int g \varphi \, dx = \varphi(0)$ eşitliğini sağlamaz. 0 yakınında 0 olan test fonksiyonları, hemen her yerde $g = 0$ verir. O zaman integral, $\varphi(0) = 1$ olan bir $\varphi$ için de 0 olur. Dağılım anlamında türev, $\delta_0$ nokta kütlesidir. (N11, Kısım 1.2 ve N7, Kısım 12.6.)
7. Bir sıfır kümesi üzerinde yapılan bir değişiklikten sonra $u$ orada Hölder süreklidir: $1/2$ yarıçaplı yuvardaki $x$ ve $y$ için $|u(x) - u(y)| \le C|x - y|^\gamma$. $C$ ve $\gamma > 0$ sayıları yalnızca boyuta ve 1 ile 4'e bağlıdır. $A$'nın pürüzsüzlüğü hiçbir rol oynamaz. (N11, Kısım 9.3.)
8. Alan $\int_U \sqrt{1 + |\nabla u|^2} \, dx \, dy$, denklem ise $\operatorname{div}\big(\nabla u/\sqrt{1 + |\nabla u|^2}\big) = 0$'dır. $ax + by + c$ için diverjansın içindeki vektör alanı sabittir, bu yüzden bu fonksiyon denklemi sağlar. $x^2 + y^2$ için sol taraf 0 noktasında 4'tür, bu yüzden bu fonksiyon denklemi sağlamaz. (N11, Kısım 11.1.)
9. $d\omega = 2 \, dx \wedge dy$. Çember, $D$ birim diskinin sınırıdır, bu yüzden integral $\int_D 2 \, dx \, dy = 2\pi$ olur. (G4, Kısım 8.4 ve 9.5.)
10. $dx = \cos\theta \, dr - r\sin\theta \, d\theta$ ve $dy = \sin\theta \, dr + r\cos\theta \, d\theta$. Çarpım $(r\cos^2\theta + r\sin^2\theta) \, dr \wedge d\theta = r \, dr \wedge d\theta$ olur. (G4, Kısım 8.3.)
11. $(2x, 2y, -2z)$ türevi yalnızca 0'da sıfır olur ve $F(0) = 0$'dır. Dolayısıyla her $c \ne 0$ bir regüler değerdir. 0'ın düzey kümesi bir konidir. Bu küme, tepe noktasının yakınında bir yüzey değildir: bir yüzeyin küçük bir parçası, bir noktası çıkarılınca bağlantılı kalır, koni ise iki parçaya ayrılır. (G4, Kısım 3.5.)
12. Minörler 1, 2 ve $-2$'dir, bu yüzden alan $\sqrt{1 + 4 + 4} = 3$ olur. İç çarpımlar $5 \cdot 5 - 4 \cdot 4 = 9$ determinantını verir ve bunun karekökü 3'tür. (A2, Kısım 12.6.)
13. Aile sınırlı ve eş süreklidir, bu yüzden bir alt dizi $[0, 1]$ üzerinde düzgün yakınsar. Limit aynı eşitsizliği sağlar, çünkü eşitsizlik her nokta çiftinde geçerlidir ve limite geçer. (N3, Kısım 10.3.)
14. Bir alt dizi, zayıf-yıldız topolojisinde normu en çok 1 olan bir fonksiyonele yakınsar. Limit 0 olabilir. $L^2(0, 2\pi)$ üzerinde $\sin(jx)/\sqrt\pi$ ile iç çarpımlar, normu 1 olan fonksiyonellerdir. Bessel eşitsizliği gereğince her fonksiyon üzerinde 0'a giderler. (N7, Kısım 7.5 ve N7, Kısım 2.5.)
15. Ortalama değer özelliği gereğince $u(0)$, $\cos^2\theta$'nın ortalamasıdır ve bu $1/2$'dir. Gradyan için sınır $|\nabla v(0)| \le 2/R$'dir, bu yüzden $\nabla v(0) = 0$ olur. Aynısı diğer her noktada da geçerlidir, bu yüzden $v$ sabittir. Bu, Liouville teoremidir. (N9, Kısım 3.2 ve 3.5.)
