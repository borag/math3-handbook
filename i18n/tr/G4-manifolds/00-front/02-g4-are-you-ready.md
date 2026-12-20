---
title: Hazır mısınız?
source: content/G4-manifolds/00-front/02-g4-are-you-ready.md
source_hash: "10aa7b90"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu test, bu kitabın G1 Topoloji, A2 İleri Doğrusal Cebir ve N2 Çok Değişkenli Analiz kitaplarından kullandığı becerileri kontrol eder. 15 sorudan oluşur. Soruları kalemle ve bilgisayar kullanmadan çözün. Çoğu kişi yaklaşık 60 dakikaya ihtiyaç duyar. Cevaplar kitabın sonunda, @sec:g4-answers kısmındadır ve her cevap, o beceriyi öğreten G1, A2 ya da N2 kısmının adını verir.

12 ya da daha fazla soruyu doğru yaptıysanız Bölüm 1 ile başlayın. Bir soruyu kaçırdıysanız, bu kitabın o beceriyi gerektiren bölümüne gelmeden önce cevabın adını verdiği kısmı okuyun. Soru 1 ile 4 arası Bölüm 1 ve 4 için gereklidir. Soru 5 ile 8 arası Bölüm 2, 7 ve 8 için gereklidir. Soru 9 ve 10 Bölüm 2 ve 3 için, soru 11 ile 15 arası ise Bölüm 8 ile 10 arası için gereklidir.

## Topoloji

1. Gerçek doğrunun iki kopyasını 0 dışında her noktada yapıştırın: $\mathbb{R} \times \{0, 1\}$ üzerinde, her $x \ne 0$ için $(x, 0)$ ile $(x, 1)$ noktalarını özdeşleştirin. Bölüm uzayının her noktasının $\mathbb{R}$'ye homeomorf bir açık komşuluğu olduğunu, ama bölüm uzayının Hausdorff olmadığını gösterin.
2. Hausdorff bir $X$ uzayının kompakt bir $K$ alt kümesinin $X$ içinde kapalı olduğunu ispatlayın. Sonra 1. sorudaki uzayda kapalı olmayan bir kompakt alt küme bulun.
3. $\mathbb{R}$'yi $U_1 = (-\infty, 1)$ ve $U_2 = (-1, \infty)$ açık kümeleriyle örtün. $\psi_1 + \psi_2 = 1$ olan, $\psi_1$'in desteği $U_1$ içinde ve $\psi_2$'nin desteği $U_2$ içinde olan $\psi_1, \psi_2 \colon \mathbb{R} \to [0, 1]$ sürekli fonksiyonlarını bulun.
4. $\mathbb{R}^n$'nin ikinci sayılabilir olduğunu gösterin: topolojisinin sayılabilir bir tabanını bulun.

## Çok doğrusal cebir

5. $\mathbb{R}^2$'nin $\mathbf{v}_1 = (1, 0)$, $\mathbf{v}_2 = (1, 1)$ tabanının dual tabanını bulun. Dual tabanın her fonksiyonelini $(x, y) \mapsto ax + by$ biçiminde yazın.
6. $\Lambda^2(\mathbb{R}^4)$ uzayının boyutu kaçtır? Bir taban verin.
7. $\mathbb{R}^2$ üzerinde $\alpha = dx + 2\, dy$ ve $\beta = 3\, dx - dy$ olsun. $\alpha \wedge \beta$ ifadesini $dx \wedge dy$'nin bir katı olarak hesaplayın ve çarpanı bir determinantla karşılaştırın.
8. $\omega$, $\mathbb{R}^2$ üzerinde her $\mathbf{u}$ için $\omega(\mathbf{u}, \mathbf{u}) = 0$ koşulunu sağlayan çift doğrusal bir form olsun. $\omega(\mathbf{u}, \mathbf{v}) = \omega(\mathbf{e}_1, \mathbf{e}_2)\det[\mathbf{u}\ \mathbf{v}]$ olduğunu ispatlayın. Burada $[\mathbf{u}\ \mathbf{v}]$, sütunları $\mathbf{u}$ ve $\mathbf{v}$ olan matristir.

## Türevler

9. $F(x, y) = (x^2 - y^2, 2xy)$ olsun. Ters fonksiyon teoremi, $\mathbb{R}^2$'nin hangi noktalarında $F$ için bir yerel ters verir? $F$, $\mathbb{R}^2 \setminus \{\mathbf{0}\}$ üzerinde bire bir midir?
10. 6'nın $f(x, y, z) = x^2 + 2y^2 + 3z^2$ için bir regüler değer olduğunu gösterin. $f = 6$ seviye kümesinin $(1, 1, 1)$ noktasındaki teğet düzlemini bulun.

## İntegraller ve formlar

11. $D$ birim daire olmak üzere $\iint_D e^{-(x^2 + y^2)} \, dA$ integralini kutupsal koordinatlarla hesaplayın.
12. $C$, orijin merkezli $r$ yarıçaplı çember olsun ve saat yönünün tersine bir kez dolaşılsın. $\oint_C (x \, dy - y \, dx)$ integralini hesaplayın ve cevabın dairenin alanıyla nasıl bağlantılı olduğunu söyleyin.
13. $f$, $\mathbb{R}^3$ üzerinde $C^2$ sınıfından bir fonksiyon olsun. $\operatorname{curl} \nabla f = \mathbf{0}$ olduğunu ispatlayın. İspat analizin hangi teoremini kullanır?
14. $\mathbb{R}^3$ üzerinde $\omega = y \, dx + z \, dy + x \, dz$ olsun. $d\omega$ ifadesini hesaplayın ve onu $(y, z, x)$ vektör alanının rotasyoneliyle karşılaştırın.
15. $S$, birim kürenin yukarı bakan normalli üst yarısı olsun ve $\mathbf{F} = (-y, x, 0)$ olsun. $\operatorname{curl} \mathbf{F}$ alanının $S$ üzerinden akısını ve $\mathbf{F}$'nin $S$'nin kenarı boyunca eğrisel integralini hesaplayın ve ikisinin uyuştuğunu kontrol edin.
