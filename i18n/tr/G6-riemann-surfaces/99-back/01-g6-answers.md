---
title: "Testin cevapları"
source: content/G6-riemann-surfaces/99-back/01-g6-answers.md
source_hash: "8f150e74"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Hazır mısınız?

Bunlar, kitabın başındaki @sec:g6-are-you-ready testinin cevaplarıdır. Her cevaptan sonra parantez içinde, ilgili beceriyi öğreten N5, G4 ya da G5 kısmı verilmiştir. Bir soruyu yapamadıysanız o kısmı okuyun, sonra soruyu yeniden çözün.

1. $z^2 + 1 = (z - i)(z + i)$ olduğundan $i$'deki kutup basittir ve rezidü, $1/(z + i)$'nin $i$'deki değeridir. Bu $1/(2i) = -i/2$'dir. (N5, Kısım 6.1.)
2. $|z| = 1$ çemberi üzerinde $|3z| = 3$ ve $|z^5 + 1| \leq 2 < 3$'tür. Rouché teoremi gereğince $z^5 + 3z + 1$'in diskte, katlılıklarıyla sayıldığında, $3z$'nin sıfırları kadar sıfırı vardır. Demek ki orada yalnız bir sıfırı vardır. (N5, Kısım 7.3.)
3. $0 < |z| < 1$ üzerinde geometrik seri $1/(z - 1) = -(1 + z + z^2 + \cdots)$ verir. Demek ki $1/(z(z - 1)) = -1/z - 1 - z - z^2 - \cdots$ olur. $1/z$'nin katsayısı $-1$'dir ve 0'daki rezidü budur. (N5, Kısım 5.1 ve 5.2.)
4. Dönüşüm $f(z) = (1 + iz)/(1 - iz)$'dir. Gerçekten de $f(0) = 1$, $f(1) = (1 + i)/(1 - i) = (1 + i)^2/2 = i$ olur ve $z \to \infty$ iken $f(z) \to i/(-i) = -1$'dir. Bir Möbius dönüşümü üç noktanın görüntüsüyle belirlenir, bu yüzden bundan başkası yoktur. Gerçek $x$ için $1 + ix$ ve $1 - ix$ sayılarının modülü aynıdır, bu yüzden $f$ gerçek doğruyu birim çemberin içine gönderir. Bir Möbius dönüşümü çemberleri ve doğruları çemberlere ve doğrulara gönderir, bu yüzden $\infty$ ile birlikte gerçek doğrunun görüntüsü birim çemberin tamamıdır. (N5, Kısım 9.2 ve 9.3.)
5. $u_{xx} + u_{yy} = 2 - 2 = 0$'dır, bu yüzden $u$ harmoniktir. Bir $v$ eşleniği $v_y = u_x = 2x$ ve $v_x = -u_y = 2y$ eşitliklerini sağlar, dolayısıyla bir sabit farkıyla $v = 2xy$'dir. O zaman $u + iv = (x + iy)^2 = z^2$ olur. (N5, Kısım 8.1.)
6. Bir periyot paralelkenarında $\wp$'nin, $\Lambda$'nın noktasında, mertebesi 2 olan yalnız bir kutbu vardır. Eliptik bir fonksiyonun, katlılıklarıyla sayıldığında, kutupları kadar sıfırı vardır, bu yüzden $\wp$'nin iki sıfırı vardır. $\wp'$ türevi tek fonksiyondur ve periyotları $\Lambda$'dır, bu yüzden her $\omega$ periyodu için $\wp'(\omega/2) = -\wp'(-\omega/2) = -\wp'(\omega/2)$ olur. Demek ki $\wp'$ üç yarım periyotta, $\omega_1/2$, $\omega_2/2$ ve $(\omega_1 + \omega_2)/2$'de sıfır olur. Mertebesi 3 olan bir kutbu vardır, dolayısıyla üç sıfırı vardır; bunlar sıfırların hepsidir ve her biri basittir. (N5, Kısım 13.2, 13.3 ve 13.4.)
7. Geçiş dönüşümü, orijin çıkarılmış $\mathbb{R}^2$ üzerinde $u \mapsto u/\|u\|^2$, yani birim çembere göre evirmedir. Karmaşık koordinatta $u \mapsto u/|u|^2 = 1/\bar{u}$'dur. Holomorf değildir: Jacobi determinantı $-1/\|u\|^4 < 0$'dır, bu yüzden yönlendirmeyi ters çevirir. $\varphi_S$'nin yerine karmaşık eşleniğini koyarsanız geçiş dönüşümü $u \mapsto 1/u$ olur ve bu holomorftur. Bölüm 1, $\mathbb{P}^1$'in haritalarını bu yolla kurar. (G4, Kısım 1.3.)
8. $d(x \, dy - y \, dx) = dx \wedge dy - dy \wedge dx = 2 \, dx \wedge dy$. (G4, Kısım 8.4.)
9. $0 \leq t \leq 2\pi$ için $x = \cos t$ ve $y = \sin t$ alın. O zaman $x^2 + y^2 = 1$ ve $x \, dy - y \, dx = (\cos^2 t + \sin^2 t) \, dt = dt$ olur. Demek ki integral $2\pi$'dir. (G4, Kısım 8.6 ve 9.4.)
10. $\omega$ formu $d\theta$ açı formudur. Bir hesap $d\omega = 0$ verir, bu yüzden $\omega$ kapalıdır. Orijin çıkarılmış $\mathbb{R}^2$ üzerinde tam değildir. $\omega = df$ olsaydı, eğrisel integrallerin temel teoremi gereğince $\omega$'nın her kapalı eğri üzerindeki integrali 0 olurdu, ama soru 9, $2\pi$ verir. (G4, Kısım 8.6.)
11. $T^2$ bağlantılı olduğundan $H^0(T^2) = \mathbb{R}$'dir. $H^1(T^2) = \mathbb{R}^2$'dir ve iki çarpanın açı formları olan kapalı $d\theta_1$ ve $d\theta_2$ formları bir taban verir. $H^2(T^2) = \mathbb{R}$'dir ve $d\theta_1 \wedge d\theta_2$ bir taban verir. (G4, Kısım 10.4.)
12. $\pi_1(T^2) \cong \mathbb{Z}^2$'dir; bu, $\pi_1(S^1) \cong \mathbb{Z}$'nin iki kopyasının çarpımıdır. $T^2$'nin her noktasının, kenarı 1 olan açık bir karenin görüntüsü olan ve ters görüntüsü, karenin $\mathbb{Z}^2$ ile ötelenmişlerinin ayrık birleşimi olan bir komşuluğu vardır. Dönüşüm her ötelenmişi homeomorfizmayla komşuluk üzerine gönderir, bu yüzden bir örtüdür. Düzlem basit bağlantılıdır, bu yüzden evrensel örtüdür. Güverte grubu, $(s, t) \mapsto (s + m, t + n)$ ötelemeleriyle etki eden $\mathbb{Z}^2$'dir. (G5, Kısım 2.5, 4.1, 4.4 ve 4.5.)
13. $M_3$ yüzeyi, $a_1 b_1 a_1^{-1} b_1^{-1} a_2 b_2 a_2^{-1} b_2^{-1} a_3 b_3 a_3^{-1} b_3^{-1}$ kelimesiyle $12$-gendir. Bir köşesi, 6 ayrıtı ve bir yüzü vardır, dolayısıyla $\chi = 1 - 6 + 1 = -4$'tür. Genel olarak $\chi(M_g) = 2 - 2g$'dir. (G5, Kısım 5.5 ve 8.5.)
14. Her $w \neq 0$'ın, $\zeta = e^{2\pi i/3}$ olmak üzere üç küpkökü, $z$, $\zeta z$ ve $\zeta^2 z$ vardır, bu yüzden örtünün 3 yaprağı vardır. Güverte grubu, $z \mapsto \zeta z$'nin ürettiği 3 mertebeli devirli gruptur. Her lif üzerinde geçişli etki eder, bu yüzden örtü normaldir. (G5, Kısım 4.1 ve 4.4.)
15. $a$ ve $b$ ilmekleri bir kez kesişir ve düzlemin yönlendirmesi için $a \cdot b = 1$'dir. Form alternedir, bu yüzden $b \cdot a = -1$ ve $a \cdot a = b \cdot b = 0$'dır. $a$, $b$ tabanında kesişim formunun matrisinin satırları $(0, 1)$ ve $(-1, 0)$'dır. (G5, Kısım 11.6.)
