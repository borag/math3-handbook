---
title: "Varlık problemi"
source: content/G6-riemann-surfaces/04-hodge-decomposition/01-hodg-examples.md
source_hash: "e16a7508"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bazı yüzeyler üzerinde bir formül meromorf bir fonksiyon verir. Başkalarında formül yoktur ve bir fonksiyonun var olduğunu ispatlamak gerekir. Bu kısım iki durumu ve Riemann'ın ikincisi için düşündüğü fikri anlatır.

## Formülü olan ve olmayan yüzeyler

$\mathbb{P}^1$ üzerinde $z$ fonksiyonu meromorftur ve yalnız bir kutbu, $\infty$'da basit bir kutbu vardır. Bir $\mathbb{C}/\Lambda$ simidi üzerinde $\wp$ fonksiyonu meromorftur ve yalnız bir çift katlı kutbu vardır (@def:ell-wp, @thm:ell-wp-elliptic). $y^2 = x^5 - 1$'in yüzeyi üzerinde $x$ ve $y$ koordinatları meromorftur. Her durumda yüzey, fonksiyonları yoluyla bilinir.

::: example ex:hodg-l-shape (L'den yapıştırılmış bir yüzey)
$a, b > 0$ olsun ve $P$, $[0, 1]^2$ birim karesinden, onun sağındaki $[1, 1 + a] \times [0, 1]$ dikdörtgeninden ve üstündeki $[0, 1] \times [1, 1 + b]$ dikdörtgeninden oluşan L biçimli çokgen olsun. Karşılıklı kenarları ötelemelerle yapıştırın: sol kenar $\{ 0 \} \times [0, 1]$'i $\{ 1 + a \} \times [0, 1]$'e, $\{ 0 \} \times [1, 1 + b]$ kenarını $\{ 1 \} \times [1, 1 + b]$'ye, alt kenar $[0, 1] \times \{ 0 \}$'ı $[0, 1] \times \{ 1 + b \}$'ye ve $[1, 1 + a] \times \{ 0 \}$'ı $[1, 1 + a] \times \{ 1 \}$'e. Bölüm uzayına $X_{a, b}$ deyin.

$P$'nin içindeki bir noktada $z = x + iy$ koordinatı bir haritadır. Bir kenarın içindeki bir noktada, yapıştırılan iki kenarın her birinden yarım disk bir diske tamamlanır ve bir öteleme farkıyla $z$ yine haritadır. Bütün köşeler tek bir $q$ noktası olur. Oradaki iç açılar beş köşede $\pi/2$, $(1, 1)$ köşesinde $3\pi/2$ ve yapıştırılan iki kenarın düz bir doğru boyunca buluştuğu $(1, 0)$ ve $(0, 1)$'in her birinde $\pi$'dir. Toplam $6 \pi$'dir. Demek ki $q$'nun küçük bir komşuluğu, toplam açısı $6 \pi$ olan, yani üç tur dönen bir konidir ve $q$'daki bir harita, $z$ köşeden başlayarak ölçülmek üzere $w^3 = z$ olan bir $w$ fonksiyonudur. Bütün geçiş dönüşümleri holomorftur ve $X_{a, b}$ kompakt bir Riemann yüzeyidir.

Yapıştırmanın tek bir köşesi, dört kenarı ve tek bir yüzü vardır, dolayısıyla $\chi = 1 - 4 + 1 = -2$ ve cins $2$'dir. $dz$ formu ötelemeler altında değişmezdir, dolayısıyla $X_{a, b}$ üzerinde holomorf bir diferansiyeldir. $q$'da bu, $d(w^3) = 3 w^2 \, dw$'dir ve $2$ mertebeli bir sıfırı vardır.
:::

Genel $a$ ve $b$ için bu inşa, ikinci bir holomorf diferansiyel ya da sabit olmayan bir meromorf fonksiyon için hiçbir formül vermez. Kafes yoktur, bu yüzden $\wp$ için olduğu gibi periyodik bir toplam da yoktur. Aynı şey, verilen bir yüzeyden diskler kesilip bunlar başka bir biçimde geri yapıştırılarak yapılan bir yüzey için de geçerlidir. Bölüm, cinsi $g$ olan her kompakt $X$ Riemann yüzeyi için $\dim \Omega(X) = g$ olduğunu ve $X$'in sabit olmayan meromorf fonksiyonları olduğunu ispatlar.

## Riemann'ın fikri

Holomorf bir fonksiyonun gerçek kısmı harmoniktir ve harmonik bir fonksiyonun her noktanın yakınında holomorf bir eşi vardır. Bu yüzden önce, davranışı verilen harmonik fonksiyonlar aranabilir. Bir $D$ bölgesi üzerindeki gerçek bir $u$ fonksiyonu için Dirichlet integrali

$$ E(u) = \int_D (u_x^2 + u_y^2) \, dx \, dy $$ {#eq:hodg-dirichlet-integral}

$u$'nun enerjisini ölçer. $u$'nun enerjisi, aynı sınır değerlerini taşıyan bütün fonksiyonlar arasında en küçük olsun. O zaman $D$ içinde kompakt destekli her pürüzsüz $v$ için $t \mapsto E(u + t v)$ fonksiyonu en küçük değerini $t = 0$'da alır. Oradaki türevi $0$'dır ve kısmi integrasyon şunu verir:

$$ 0 = 2 \int_D (u_x v_x + u_y v_y) \, dx \, dy = - 2 \int_D (u_{xx} + u_{yy}) \, v \, dx \, dy . $$

$v$ keyfî olduğundan $u$ harmoniktir. Riemann bu akıl yürütmeyi kendi yüzeyleri üzerinde harmonik fonksiyonlar bulmak için kullandı ve ona Dirichlet ilkesi adını verdi [@riemann1851; @riemann1857]. En küçük enerjiye ulaşıldığını kendiliğinden doğru saydı: enerjiler $\ge 0$ olan sayılardır, dolayısıyla bir infimumları vardır.

Bir infimum bir minimum olmayabilir. Weierstrass 1870'te bir örnek verdi [@weierstrass1870].

::: example ex:hodg-weierstrass (Minimumu olmayan enerji)
$[-1, 1]$ üzerinde $\varphi(-1) = 0$ ve $\varphi(1) = 1$ olan $C^1$ sınıfından $\varphi$ fonksiyonları için $J(\varphi) = \int_{-1}^{1} x^2 \varphi'(x)^2 \, dx$ olsun. $\varepsilon > 0$ için şunu koyun:

$$ \varphi_\varepsilon(x) = \frac{1}{2} + \frac{\arctan(x/\varepsilon)}{2 \arctan(1/\varepsilon)} , \qquad \varphi_\varepsilon'(x) = \frac{1}{2 \arctan(1/\varepsilon)} \cdot \frac{\varepsilon}{x^2 + \varepsilon^2} . $$

$x^2 \le x^2 + \varepsilon^2$ olduğundan

$$ J(\varphi_\varepsilon) \le \frac{1}{4 \arctan(1/\varepsilon)^2} \int_{-1}^{1} \frac{\varepsilon^2 \, dx}{x^2 + \varepsilon^2} = \frac{2 \varepsilon \arctan(1/\varepsilon)}{4 \arctan(1/\varepsilon)^2} = \frac{\varepsilon}{2 \arctan(1/\varepsilon)} \to 0 . $$

Demek ki $J$'nin infimumu $0$'dır. Ona ulaşılmaz: $J(\varphi) = 0$ olsaydı $x \ne 0$ için $\varphi' = 0$ olurdu ve $\varphi$ sabit olurdu.
:::

Riemann'ın sonuçları doğruydu, ama ispatta bir boşluk vardı. Schwarz harmonik fonksiyonların varlığını başka bir yöntemle ispatladı [@schwarz1870]. Hilbert 1900'de en küçük enerjiye geri döndü ve Riemann'ınkiler gibi durumlarda minimumun var olduğunu ispatladı [@hilbert1900]. Weyl 1940'ta ortogonal izdüşümlerle yöntemi kısalttı [@weyl1940]. Biz bu son yolu izliyoruz.

Planın üç adımı vardır.

1. Pürüzsüz $1$-formların iç çarpım uzayını tamlayın. Bir tam uzayda bir minimumlaştırıcı dizi yakınsar, dolayısıyla kapalı bir alt uzayın en küçük uzaklıktaki bir noktası vardır.
2. Soyut bir uzayın elemanı olan limitin pürüzsüz bir form olduğunu gösterin.
3. Bu yolla bulunan harmonik formları kullanarak meromorf diferansiyeller kurun ve $df$ olan birini bulmak için parametreleri sayın.

::: check chk:hodg-examples
1. @ex:hodg-l-shape örneğinde $a = b = 1$ olsun. $P$'yi üç birim kareye kesin ve yapıştırılmış yüzeyin köşelerini, kenarlarını ve karelerini sayın. Cinsi yeniden bulun.
2. @thm:sdf-degree gereğince, cinsi $g$ olan kompakt bir yüzey üzerinde sıfırdan farklı bir holomorf diferansiyelin, yüzeyin sabit olmayan bir meromorf fonksiyonu olduğunda, mertebeleriyle sayıldığında $2g - 2$ sıfırı vardır. Bunu $X_{a, b}$ üzerindeki $dz$ için kontrol edin.
3. @ex:hodg-weierstrass örneğindeki $J(\varphi)$'yi $\varphi(x) = (1 + x)/2$ için hesaplayın ve $\varphi_\varepsilon$'un daha iyi sonuç verdiği bir $\varepsilon$ bulun.
:::
