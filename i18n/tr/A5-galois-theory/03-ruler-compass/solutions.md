---
title: Çözümler
source: content/A5-galois-theory/03-ruler-compass/solutions.md
source_hash: "cbb1ba0f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:rcc-rules
1. 1 noktasında gerçek eksene çizilen dikme, merkezi 1 olan ve 0'dan geçen çemberle $1 + i$ ve $1 - i$ noktalarında kesişir. Merkezleri 0 ve 1 olan, yarıçapı 1 olan çemberler $\frac12 \pm \frac{\sqrt 3}{2}i$ noktalarında kesişir. Bu iki noktadan geçen doğru gerçek eksenle $\frac12$ noktasında kesişir.
2. Merkezi 0 olan ve $z$'den geçen çember ile merkezi 1 olan ve $z$'den geçen çember $z$ ve $\bar z$ noktalarında kesişir, çünkü ikisi de gerçek eksene göre simetriktir. $z = \bar z$ gerçekse $\bar z = z$ zaten çizilebilirdir. 0 ve $z$ noktalarından geçen doğru, merkezi 0 olan ve $z$'den geçen çemberle $z$ ve $-z$ noktalarında kesişir.
3. Çıkarınca $x^2 - (x - 2)^2 = 0$ elde ederiz, yani $4x - 4 = 0$. Ortak kiriş $x = 1$ doğrusudur. Sonra $y^2 = 3$ olur ve çemberler $1 + i\sqrt 3$ ve $1 - i\sqrt 3$ noktalarında kesişir.
:::

::: answer chk:rcc-field
1. $i$ için: $a = 0$, $b = 1$, $r = 1$, dolayısıyla $x = y = \frac{1}{\sqrt 2}$ ve $\sqrt i = \frac{1 + i}{\sqrt 2}$. $-3 + 4i$ için: $r = 5$, dolayısıyla $x = \sqrt{1} = 1$ ve $y = \sqrt 4 = 2$. Gerçekten de $(1 + 2i)^2 = -3 + 4i$.
2. $x^2 + y^2 = 2$ içinde $y = x$ alın: o zaman $x^2 = 1$ olur ve kesişim noktaları $1 + i$ ve $-1 - i$'dir. Koordinatları $\mathbb{Q}$ içindedir, bu yüzden burada adımın derecesi 1'dir.
3. $\mathbb{Q} \subset \mathbb{Q}(\sqrt 2) \subset \mathbb{Q}(\sqrt 2, \sqrt{1 + \sqrt 2})$. Her adım, bir alttaki cismin bir elemanının karekökünü ekler.
:::

::: answer chk:rcc-degree
1. $\sqrt[4]{3} = \sqrt{\sqrt 3}$ çizilebilirdir. Derecesi 4'tür, çünkü $x^4 - 3$ polinomu 3 asalıyla Eisenstein ölçütünü sağlar. $\sqrt[5]{3}$ sayısının derecesi Eisenstein ölçütü gereğince 5'tir ve 5, 2'nin bir kuvveti değildir, bu yüzden çizilebilir değildir.
2. Rasyonel bir kök, 4'ü bölen bir tam sayı olurdu. $1, -1, 2, -2, 4, -4$ noktalarındaki değerler $2, 6, 6, 2, 56, -48$'dir. Demek ki kübik polinomun rasyonel kökü yoktur, indirgenemezdir ve gerçek kökünün derecesi 3'tür. Çizilebilir değildir.
3. Hayır. @thm:rcc-wantzel gereğince çizilebilir bir sayının derecesi 2'nin bir kuvvetidir, 12 ise değildir.
:::

::: answer chk:rcc-trisect
1. $\theta = 40^\circ$ alın. O zaman $\cos 3\theta = \cos 120^\circ = -\frac12$ olur, yani $c = \cos 40^\circ$ için $4c^3 - 3c = -\frac12$. 2 ile çarpın ve $x = 2c$ yazın: $x^3 - 3x + 1 = 0$.
2. $45^\circ$'lik açı üçe bölünebilir, çünkü $\cos 15^\circ = \frac{\sqrt 6 + \sqrt 2}{4}$ çizilebilirdir. $30^\circ$'lik açı cetvel ve pergelle üçe bölünemez. $10^\circ$ çizilebilir olsaydı iki katı olan $20^\circ$ de çizilebilir olurdu, bu da @prop:rcc-cos20 ile çelişir.
3. $4 \cdot \frac{27}{64} - 3 \cdot \frac34 = \frac{27}{16} - \frac{36}{16} = -\frac{9}{16}$. Demek ki $\cos\theta = \frac34$ rasyoneldir ve $\theta$ çizilebilirdir; $e^{i\theta} = \frac34 + \frac{\sqrt 7}{4}i$.
:::

::: answer chk:rcc-circle
1. Birim dairenin alanı $\pi$'ye eşit alanlı bir karenin kenarı $s$, $s^2 = \pi$ eşitliğini sağlar. $s$ çizilebilir olsaydı $s \cdot s = \pi$ de çizilebilir olurdu, çünkü çizilebilir sayılar bir cisim oluşturur.
2. İkisi de çizilebilir değildir. $\pi + \sqrt 2$ çizilebilir olsaydı $\pi = (\pi + \sqrt 2) - \sqrt 2$ de çizilebilir olurdu. $\pi^2$ çizilebilir olsaydı cebirsel olurdu ve o zaman $x^2 - \pi^2$ polinomunun kökü olan $\pi$ da cebirsel olurdu.
3. Evet. Her biri, $a, b, c$ tam sayıları için $ax^2 + bx + c$ polinomunun köküdür. Böyle polinomların kümesi sayılabilirdir ve her birinin en çok iki kökü vardır.
:::

::: answer chk:rcc-polygons
1. $12 = 2^2 \cdot 3$, $20 = 2^2 \cdot 5$ ve $51 = 3 \cdot 17$ sayıları @thm:rcc-polygon-necessary içindeki biçimdedir ve üç çokgen de çizilebilirdir. 14-gen çizilebilir değildir, çünkü $14 = 2 \cdot 7$ ve 7 bir Fermat asalı değildir.
2. $e^{2\pi i/9}$ sayısının derecesi $3 \cdot 2 = 6$, $e^{2\pi i/25}$ sayısının derecesi $5 \cdot 4 = 20$'dir.
3. $y = 2^2$ alın. O zaman $2^6 + 1 = y^3 + 1 = (y + 1)(y^2 - y + 1)$, dolayısıyla $5$, $65 = 5 \cdot 13$ sayısını böler. $y = 2^4$ ile aynı özdeşlik $4097 = 17 \cdot 241$ verir. Sayıların hiçbiri asal değildir.
:::

::: answer chk:rcc-converse
1. $4x^3 - 1$ türevinin tek bir gerçek sıfırı vardır: $x_0 = 4^{-1/3} \approx 0.63$. Demek ki $f$, $x_0$'a kadar azalır ve ondan sonra artar; $f(x_0) \approx -1.47 < 0$. $f$ iki uçta da $+\infty$'a ıraksadığı için tam olarak iki gerçek kökü vardır.
2. Evet. $x^2$ cinsinden ikinci dereceden denklem olarak kökler $x^2 = 2 \pm \sqrt 2$'dir, yani $x = \pm\sqrt{2 \pm \sqrt 2}$. Bunlar iki ikinci dereceden adımlık bir kuledeki sayılardır.
3. Derecesi 2 olan her sayı, kök formülüyle çizilebilirdir. Derecesi 8 olan her sayının çizilebilir olduğu ise doğru değildir. $\alpha$, @ex:rcc-quartic içindeki gerçek kök olsun ve $\beta = \sqrt\alpha$ alın. $\beta$ çizilebilir olsaydı $\alpha = \beta^2$ de çizilebilir olurdu. Oysa $\beta$, $\mathbb{Q}$ üzerinde indirgenemez olan $x^8 - x^2 - 1$ polinomunun köküdür.
:::

## Alıştırmalar

::: solution exr:rcc-sqrt-2-sqrt-3
$\left(\frac{\sqrt 6 + \sqrt 2}{2}\right)^2 = \frac{6 + 2 + 2\sqrt{12}}{4} = \frac{8 + 4\sqrt 3}{4} = 2 + \sqrt 3$. İki taraf da pozitiftir, bu yüzden eşittirler.

Çizim için $\sqrt 3$'ü, $-1$ ile $1$ arasındaki doğru parçası üzerinde kenarları 2 olan üçgenin yüksekliği olarak elde edin. $2 + \sqrt 3$'ü elde etmek için 2 ekleyin. Sonra @fig:rcc-square-root içindeki gibi, uzunluğu $3 + \sqrt 3$ olan bir çap üzerindeki çemberle karekökünü alın. Bir kule $\mathbb{Q} \subset \mathbb{Q}(\sqrt 3) \subset \mathbb{Q}(\sqrt 3, \sqrt{2 + \sqrt 3})$'tür. Özdeşliğe göre $\mathbb{Q} \subset \mathbb{Q}(\sqrt 2) \subset \mathbb{Q}(\sqrt 2, \sqrt 3)$ başka bir kuledir.
:::

::: solution exr:rcc-which-polygons
6-gen, 10-gen ve 15-gen çizilebilirdir. 9-gen ve 18-gen çizilebilir değildir, çünkü 9 onları böler.

- 6-gen: üçgenin her yayını ikiye bölün.
- 10-gen: beşgenin her yayını ikiye bölün.
- 15-gen: $\frac{2}{5} - \frac{1}{3} = \frac{1}{15}$. Yani beşgenin ikinci köşesinden üçgenin ilk köşesine dönen yay, çemberin on beşte biridir.
:::

::: solution exr:rcc-cos-22
İki kat açı formülüyle $\cos^2 22.5^\circ = \frac{1 + \cos 45^\circ}{2} = \frac{2 + \sqrt 2}{4}$ ve $\cos 22.5^\circ > 0$. Demek ki $\cos 22.5^\circ = \frac12\sqrt{2 + \sqrt 2}$. Bu sayı $\mathbb{Q} \subset \mathbb{Q}(\sqrt 2) \subset \mathbb{Q}(\sqrt 2, \sqrt{2 + \sqrt 2})$ kulesindedir, dolayısıyla açı çizilebilirdir.

$c = \cos 22.5^\circ$ ile $(4c^2 - 2)^2 = 2$ olur, yani $c$, $8x^4 - 8x^2 + 1$ polinomunun köküdür. $y = 2x$ alın; o zaman $y^4 - 4y^2 + 2$ polinomu 2 asalıyla Eisenstein ölçütünü sağlar. Demek ki $c$'nin derecesi 4'tür.
:::

::: solution exr:rcc-golden
@prop:rcc-pentagon gereğince $2\cos 72^\circ = \frac{\sqrt 5 - 1}{2}$. Dolayısıyla $1 + 2\cos 72^\circ = \frac{1 + \sqrt 5}{2} = \phi$. Sonra $\phi^2 = \frac{6 + 2\sqrt 5}{4} = \frac{3 + \sqrt 5}{2} = \phi + 1$. Kule $\mathbb{Q} \subset \mathbb{Q}(\sqrt 5)$'tir.
:::

::: solution exr:rcc-first-step
Çizilen doğru, $y = 0$ gerçek eksenidir. Bu doğru $x^2 + y^2 = 1$ çemberiyle $\pm 1$ noktalarında, $(x - 1)^2 + y^2 = 1$ çemberiyle 0 ve 2 noktalarında kesişir. Çember denklemlerini çıkarınca $2x - 1 = 0$ elde ederiz, yani çemberler $\frac12 \pm \frac{\sqrt 3}{2}i$ noktalarında kesişir. Yeni noktalar $-1$, $2$ ve $\frac12 \pm \frac{\sqrt 3}{2}i$'dir. Koordinatları $\mathbb{Q}(\sqrt 3)$ içindedir.

$F = \mathbb{Q}$ için @prop:rcc-new-point-degree, $d \in \mathbb{Q}$ olmak üzere $F(\sqrt d)$ öngörür. Burada rasyonel noktalar veren ilk iki kesişim için $d = 1$, üçüncü için $d = 3$'tür.
:::

::: solution exr:rcc-trisect-some
$30^\circ$'lik açı çizilebilirdir, çünkü $\cos 30^\circ = \frac{\sqrt 3}{2}$; bu açı $90^\circ$'yi üçe böler. $15^\circ$'lik açı $30^\circ$'nin yarısıdır ve $45^\circ$'yi üçe böler. $\theta$ çizilebilirse $\theta$'nın kendisi $3\theta$'yı üçe böler.

$\cos\varphi = \frac{11}{16}$ için $4c^3 - 3c = \frac{11}{16}$ içinde $c = \frac{a}{4}$ alın. 16 ile çarpınca $a^3 - 12a - 11 = 0$ olur. Burada $a = -1$ bir köktür ve
$$ a^3 - 12a - 11 = (a + 1)(a^2 - a - 11) . $$
Böylece üç $c$ kökü $-\frac14$ ve $\frac{1 \pm 3\sqrt 5}{8}$'tir ve hepsi çizilebilirdir. $4c^3 - 3c = \cos\varphi$ denkleminin kökleri $\frac{\varphi}{3}$, $\frac{\varphi + 2\pi}{3}$ ve $\frac{\varphi + 4\pi}{3}$ açılarının kosinüsleridir. Sayısal olarak $\varphi \approx 46.57^\circ$ ve $\cos(\varphi/3) = \frac{1 + 3\sqrt 5}{8} \approx 0.9635$. Demek ki $\varphi/3$ açısı çizilebilirdir ve $\varphi$ üçe bölünebilir.
:::

::: solution exr:rcc-nine-gon
İlk kısım, @sec:rcc-trisect kısmındaki “Kendinizi sınayın” kutusunun ilk maddesidir. $x^3 - 3x + 1$ polinomunun rasyonel kökü $\pm 1$ olurdu ve oradaki değerler $-1$ ve $3$'tür. Demek ki kübik polinom @thm:irrt-degree-three gereğince indirgenemezdir ve $2\cos 40^\circ$ sayısının derecesi 3'tür.

Düzgün 9-gen çizilebilir olsaydı $e^{2\pi i/9}$ çizilebilir olurdu ve gerçek kısmı $\cos 40^\circ$ da öyle olurdu. 3 derecesi 2'nin bir kuvveti değildir, bu yüzden bu olanaksızdır. @lem:rcc-prime-power de aynı sonucu verir: $e^{2\pi i/9}$ sayısının derecesi $3 \cdot 2 = 6$'dır, bu da 2'nin bir kuvveti değildir.
:::

::: solution exr:rcc-fourth-root
$\sqrt[4]{2} = \sqrt{\sqrt 2}$ sayısı $\mathbb{Q} \subset \mathbb{Q}(\sqrt 2) \subset \mathbb{Q}(\sqrt[4]{2})$ içindedir, dolayısıyla çizilebilirdir. $\sqrt[3]{2}$ ise @thm:rcc-cube gereğince çizilebilir değildir.

$s = \sqrt[4]{2} + \sqrt[3]{2}$ toplamı çizilebilir değildir. Çizilebilir olsaydı $s - \sqrt[4]{2} = \sqrt[3]{2}$ de çizilebilir olurdu, çünkü çizilebilir sayılar bir cisim oluşturur. $\sqrt[3]{2}\cdot\sqrt[3]{4} = \sqrt[3]{8} = 2$ çarpımı çizilebilirdir. Demek ki çizilebilir olmayan sayıların çarpımı ya da toplamı çizilebilir olabilir.
:::

::: solution exr:rcc-cos-2pi-9
@exr:rcc-nine-gon alıştırmasından $2\cos(2\pi/9)$, indirgenemez $x^3 - 3x + 1$ kübik polinomunun köküdür. Demek ki $\cos(2\pi/9)$ sayısının derecesi 3'tür. @lem:rcc-prime-power gereğince $\zeta = e^{2\pi i/9}$ sayısının derecesi 6'dır.

$c = \cos(2\pi/9)$ olsun. O zaman $\zeta + \zeta^{-1} = 2c$, yani $\zeta$, $\mathbb{Q}(c)$ üzerinde $x^2 - 2cx + 1$ polinomunun köküdür. $\zeta$ gerçek olmadığı ve $\mathbb{Q}(c) \subset \mathbb{R}$ olduğu için bu ikinci dereceden polinom $\mathbb{Q}(c)$ üzerinde indirgenemezdir. Böylece $[\mathbb{Q}(\zeta) : \mathbb{Q}(c)] = 2$ ve kule yasası gereğince $6 = 2 \cdot 3$.
:::

::: solution exr:rcc-quartic-tower
$\beta^2$ cinsinden ikinci dereceden denklem olarak $\beta^2 = 5 \pm 2\sqrt 6$. Demek ki $\beta = \pm\sqrt{5 \pm 2\sqrt 6}$ olur ve $+$ işareti için bu sayı $\mathbb{Q} \subset \mathbb{Q}(\sqrt 6) \subset \mathbb{Q}(\sqrt 6, \sqrt{5 + 2\sqrt 6})$ kulesindedir. $-$ işareti için $\sqrt{5 + 2\sqrt 6}$ yerine $\sqrt{5 - 2\sqrt 6}$ kullanın.

$(\sqrt 2 + \sqrt 3)^2 = 5 + 2\sqrt 6$ olduğundan dört kök $\pm\sqrt 2 \pm \sqrt 3$'tür. Kulenin tepesi $\mathbb{Q}(\sqrt 2 + \sqrt 3) = \mathbb{Q}(\sqrt 2, \sqrt 3)$'tür ve orta cismi $\mathbb{Q}(\sqrt 6)$'dır. $\mathbb{Q}(\sqrt 2)$ ya da $\mathbb{Q}(\sqrt 3)$ üzerinden giden kule aynı tepeye ulaşır.
:::

::: solution exr:rcc-polygon-list
Paket üzerinde bir döngü bunu yapar:

```text
for n := 3; n <= 300; n++ {
    if construct.PowerOfTwo(construct.Phi(n)) != construct.Constructible(n) {
        panic(n)
    }
}
```

Döngüde `panic` hiç çağrılmaz ve listede 37 eleman vardır; bu, `TestPhiAgrees` testidir:

- 100'e kadar: 3, 4, 5, 6, 8, 10, 12, 15, 16, 17, 20, 24, 30, 32, 34, 40, 48, 51, 60, 64, 68, 80, 85, 96.
- 101'den 300'e kadar: 102, 120, 128, 136, 160, 170, 192, 204, 240, 255, 256, 257, 272.

100'ün üstündeki tek sayı olan en küçük eleman $255 = 3 \cdot 5 \cdot 17$'dir. Tek sayı olan sonraki eleman 257 asalıdır.
:::

::: solution exr:rcc-lean-power-of-two
3, $2^n$ sayısını bölerse 3, 2'yi böler, çünkü 3 asaldır. Bu yanlıştır ve `omega` bunu görür:

```lean
example (n : ℕ) : ¬ (3 ∣ 2 ^ n) := by
  intro h
  have := Nat.Prime.dvd_of_dvd_pow Nat.prime_three h
  omega
```

@thm:rcc-cube içinde bu olgu, $\sqrt[3]{2}$ sayısının 3 derecesinin hiçbir $2^n$ sayısını bölmediğini gösterir.
:::

::: solution exr:rcc-phi-power-two
$n$'yi bölen ve tek sayı olan $p$ asalları ile $n$'yi tam olarak bölen $p^a$ kuvvetleri üzerinden $n = 2^k \prod p^{a}$ yazın. O zaman şunu buluruz:
$$ \varphi(n) = \varphi(2^k)\prod p^{a - 1}(p - 1) , $$
ve $\varphi(2^k)$, 1 ya da $2^{k-1}$'dir.

$\varphi(n)$ sayısının 2'nin bir kuvveti olduğunu varsayın. O zaman her $p^{a-1}(p - 1)$ çarpanı 2'nin bir kuvvetidir. Tek sayı olan $p$ asalı onu bölemez, bu yüzden $a = 1$. Ve $p - 1 = 2^m$, yani $p = 2^m + 1$. @exr:rcc-fermat-form içindeki 1. madde gereğince $m$, 2'nin bir kuvvetidir ve $p$ bir Fermat asalıdır.

Tersine, $n = 2^k p_1 \cdots p_r$ ve $p_i$ birbirinden farklı Fermat asalları ise $\varphi(n) = \varphi(2^k)\prod(p_i - 1)$, yani 2'nin kuvvetlerinin çarpımıdır.
:::

::: solution exr:rcc-trisect-criterion
1. @prop:rcc-new-point-degree ve @thm:rcc-tower ispatlarında alttaki cismin $\mathbb{Q}$ olduğu hiç kullanılmadı. $\mathbb{Q}$ yerine başlangıç noktalarının koordinatlarını içeren gerçek $F$ cismini koyun. Aynı argüman, çizilebilir bir noktanın $F$ üzerinde gerçek ikinci dereceden genişlemelerden oluşan bir kulede bulunduğunu gösterir. $i$'yi eklemek $F(i)$ üzerinde bir kule verir. Tersine, böyle bir kulenin her elemanı, aynı tümevarımla, 0, 1 ve $e^{i\varphi}$ noktalarından çizilebilirdir.
2. $\varphi$ açısı, ancak ve ancak $\cos(\varphi/3)$ başlangıç noktalarından çizilebilir ise üçe bölünebilir. $\cos(\varphi/3)$, @eq:rcc-triple gereğince $g = 4x^3 - 3x - \cos\varphi \in F[x]$ polinomunun köküdür. $g$'nin $F$ içinde bir kökü varsa $g$, bu doğrusal çarpan ile bir ikinci dereceden polinomun çarpımıdır ve üç kök de çizilebilirdir. $g$'nin $F$ içinde kökü yoksa, kübik olduğu için $F$ üzerinde indirgenemezdir. O zaman $\cos(\varphi/3)$ sayısının $F$ üzerindeki derecesi 3'tür. $F(i)$ üzerindeki bir kulenin her elemanının $F$ üzerindeki derecesi $2^{n+1}$'i böler. Demek ki $\cos(\varphi/3)$ başlangıç noktalarından çizilebilir değildir.
:::

::: solution exr:rcc-fermat-form
1. $m$'nin 1'den büyük ve tek sayı olan bir $q$ çarpanı olduğunu varsayın ve $m = jq$ yazın. $y = 2^j$ alın. $q$ tek sayı olduğu için $y + 1$, $y^q + 1 = 2^m + 1$ sayısını böler. Ve $1 < y + 1 < 2^m + 1$, dolayısıyla $2^m + 1$ asal değildir. Demek ki $m$'nin 1'den büyük ve tek sayı olan çarpanı yoktur ve $m$, 2'nin bir kuvvetidir.
2. $5 \cdot 2^7 + 1 = 641$ ve $5^4 + 2^4 = 625 + 16 = 641$. Demek ki 641 modülünde $5 \cdot 2^7 \equiv -1$. Dördüncü kuvvetini alınca $5^4 \cdot 2^{28} \equiv 1$ olur. $5^4 \equiv -2^4$ olduğundan $-2^{32} \equiv 1$ elde ederiz, yani 641, $2^{32} + 1$ sayısını böler.
3. $F_k = 2^{2^k} + 1$ olsun. O zaman $F_0 F_1 \cdots F_{k-1} = F_k - 2$, tümevarımla: $(F_k - 2)F_k = (2^{2^k} - 1)(2^{2^k} + 1) = F_{k+1} - 2$. Demek ki $j < k$ için $F_j$ ve $F_k$ sayılarının ortak böleni 2'yi böler. Bütün $F_k$ sayıları tek sayı olduğundan aralarında asaldırlar.
:::

::: solution exr:rcc-countable
Bir çizim, adımlardan oluşan sonlu bir listedir. Her adım, o ana kadar elde edilen sonlu sayıdaki noktadan ikisini ve üç hareketten birini belirtir. Demek ki uzunluğu $m$ olan çizimlerin sayısı sonludur ve çizimler, sonlu kümelerin sayılabilir bir birleşimidir. Her çizim sonlu sayıda nokta üretir. Dolayısıyla çizilebilir sayılar sayılabilirdir. $\mathbb{R}$ sayılamaz olduğundan çizilebilir olmayan bir gerçek sayı vardır.

$C$, çizilebilir sayıların cismi olsun. Her $n$ için $\sqrt[2^n]{2}$ sayısı, 2'den art arda $n$ kez karekök alınarak elde edildiği için $C$ içindedir. 2 asalıyla Eisenstein ölçütü gereğince indirgenemez olan $x^{2^n} - 2$ polinomunun köküdür. Demek ki her $n$ için $[C : \mathbb{Q}] \geq 2^n$ ve $C$ sonlu bir genişleme değildir. $C$'nin her elemanı, derecesi $2^n$ olan, sonlu bir genişleme olan bir kulede bulunur, dolayısıyla cebirseldir.
:::

::: solution exr:rcc-wantzel
1. Zincir $r_1, \dots, r_n$ olsun ve $r_j^2 = d_j$, $r_1, \dots, r_{j-1}$ sayılarından cisim işlemleriyle kurulsun. $K_j = \mathbb{Q}(r_1, \dots, r_j)$ alın. O zaman $d_j \in K_{j-1}$ ve $[K_j : K_{j-1}]$, 1 ya da 2'dir. Kök $K_n$ içindedir ve kule yasası gereğince $[K_n : \mathbb{Q}]$, $2^n$'yi böler. Kökün indirgenemez denkleminin derecesi, kökün $\mathbb{Q}$ üzerindeki derecesidir. Bu derece $[K_n : \mathbb{Q}]$'yi böler, dolayısıyla $2^n$'yi böler.
2. $x^3 - 2$ polinomunun rasyonel kökü yoktur, bu yüzden 3. dereceden indirgenemez bir polinomdur ve 3, $2^n$'yi bölmez. $a = \pm\frac{u}{16}$ için $4x^3 - 3x - a$ polinomunda $y = 4x$ alın. O zaman $y^3 - 12y \mp u = 0$. $a = \pm\frac12, \pm\frac14, \pm\frac34$ için $u$ değeri 8, 4 ya da 12'dir. Rasyonel bir kök, $u$'yu bölen bir tam sayı olurdu ve her birini denemek hiçbirinin kök olmadığını gösterir. $a = \frac{11}{16}$ için $y = -1$ bir köktür ve $a = -\frac{11}{16}$ için $y = 1$ köktür. Bu, @exr:rcc-trisect-some alıştırmasıdır.
3. $p$-gen çizilebilirse @lem:rcc-prime-power gereğince $e^{2\pi i/p}$ sayısının derecesi olan $p - 1$, 2'nin bir kuvvetidir. $p^2$-gen çizilebilirse $e^{2\pi i/p^2}$ sayısının derecesi $p(p - 1)$'dir ve tek sayı olan $p$ asalı bu sayıyı böler. Bu sayı 2'nin bir kuvveti değildir.
:::

::: solution exr:rcc-gauss
1. @exr:rcc-polygon-list içindeki liste, Gauss'un listesidir: her eleman, 2'nin bir kuvveti ile 3, 5, 17 ve 257 arasından seçilen birbirinden farklı asalların çarpımıdır.
2. Gauss'un iddiası, $n$-genin yalnızca bu $n$ değerleri için çizilebilir olduğudur. Bu, @thm:rcc-polygon-necessary içindeki ifadedir.
3. $\eta_0 = \sum_{k \in S}\zeta^k$ ve $\eta_1$, öbür sekiz sıfırdan farklı kalan sınıfı üzerindeki toplam olsun. $1 + \zeta + \dots + \zeta^{16} = 0$ olduğundan $\eta_0 + \eta_1 = -1$. $\eta_0\eta_1$ çarpımı, $s \in S$ ve $t \notin S$ için 64 tane $\zeta^{s + t}$ teriminden oluşur. $-1 = 16 \in S$ olduğundan $s + t \equiv 0$ hiç olmaz: $t = -s$ bir kare olurdu. Bir $q$ karesiyle çarpmak, toplamı $r$ olan çiftleri toplamı $qr$ olan çiftlere gönderir. Kare olmayan bir $m$ için $(s, t) \mapsto (mt, ms)$ dönüşümü onları toplamı $mr$ olan çiftlere gönderir. Böylece sıfırdan farklı her $r$, $64/16 = 4$ çiftin toplamıdır ve $\eta_0\eta_1 = 4\eta_0 + 4\eta_1 = -4$. Dolayısıyla $\eta_0$ ve $\eta_1$, $x^2 + x - 4$ polinomunun kökleridir. Sayısal olarak $\eta_0 \approx 1.562$ ve $\eta_1 \approx -2.562$, bunlar da $\frac{-1 \pm \sqrt{17}}{2}$'dir.
:::
