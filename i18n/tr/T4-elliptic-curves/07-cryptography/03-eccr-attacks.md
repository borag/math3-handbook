---
title: Ayrık logaritmaya saldırılar
source: content/T4-elliptic-curves/07-cryptography/03-eccr-attacks.md
source_hash: "187f5c45"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@def:eccr-dlp problemi ne kadar zordur? Bu kısımda her grupta çalışan yöntemleri, grup mertebesinin çarpanlarını kullanan bir yöntemi ve iki özel saldırıyı veriyoruz. Hepsi birlikte kullanımdaki anahtar boyutlarını açıklar.

## Karekök yöntemleri

$k = 0, 1, 2, \dots$ değerlerini sırayla denemek en çok $n$ grup işlemi gerektirir. [[baby-step-giant-step|Bebek adımları ve dev adımlar]] (@alg:ord-bsgs) bunu yaklaşık $2\sqrt{n}$ işleme indirir. $m = \lceil \sqrt{n} \rceil$ olsun. $0 \leq j < m$ için $jG$ bebek adımlarını saklayın. Sonra $i = 0, 1, \dots$ için $Q - i(mG)$ dev adımlarını, biri saklanan bir $jG$ noktası olana kadar hesaplayın. O zaman $Q = (im + j)G$ olur. Her $k < n$ sayısı, $0 \leq i, j < m$ olmak üzere $im + j$ biçimindedir, bu yüzden bir eşleşme olur. Yöntem $m$ nokta saklar.

Pollard'ın [[pollard-rho|rho yöntemi]] neredeyse hiç bellek gerektirmez. Noktaları, $x$ koordinatının 3'e göre kalanına bakarak $S_0$, $S_1$, $S_2$ olmak üzere üç kümeye ayırın. Bir yürüyüşü şöyle tanımlayın:
$$ f(R) = R + G \text{, şu küme üzerinde: } S_0 , \qquad f(R) = 2R \text{, şu küme üzerinde: } S_1 , \qquad f(R) = R + Q \text{, şu küme üzerinde: } S_2 , $$
ve $f(O) = G$ olsun. $R_0 = G$, $R_{i+1} = f(R_i)$ dizisinin her terimi $R_i = a_iG + b_iQ$ biçimindedir ve $a_i$, $b_i$ yol boyunca güncellenir. Grup sonlu olduğu için yürüyüş tekrar eder: bir $i < j$ için $R_i = R_j$ olur. O zaman $(a_i - a_j)G = (b_j - b_i)Q = k(b_j - b_i)G$ olur; bu, $k$ için mod $n$ bir denkliktir. @prop:prt-rho-birthday, tekrarın yalnızca iki nokta saklayarak nasıl bulunacağını gösterir.

::: example ex:eccr-rho ($\mathbb{F}_{101}$ üzerindeki eğride rho)
$\mathbb{F}_{101}$ üzerinde $y^2 = x^3 + x + 1$ eğrisinde mertebesi 105 olan $G = (8, 4)$ noktasını ve $Q = (64, 66)$ noktasını alın. $R_0 = G$ noktasından başlayan yürüyüşün döngüden önce 13 terimi ve 15 terimlik bir döngüsü vardır (@fig:eccr-rho). İlk tekrar $R_{28} = R_{13} = (66, 97)$ olur ve
$$ R_{13} = 37G + 41Q , \qquad R_{28} = 4G + 35Q . $$
Böylece $33G = -6Q$ ve $6k \equiv -33 \equiv 72 \pmod{105}$ elde edilir. Burada $\gcd(6, 105) = 3$ sayısı 72'yi böler, bu yüzden $2k \equiv 24 \pmod{35}$ ve $k \equiv 12 \pmod{35}$ olur. 12, 47 ve 82 adayları kontrol edilince $47G = Q$ bulunur.
:::

::: figure fig:eccr-rho {fig=t4-eccr-rho width=0.8}
@ex:eccr-rho içindeki rho yürüyüşü, $R_0 = G$ noktasından başlar. Kuyrukta $R_0, \dots, R_{12}$ olmak üzere 13 nokta, döngüde $R_{13}, \dots, R_{27}$ olmak üzere 15 nokta vardır. Bir sonraki adım $R_{13} = (66, 97)$ noktasına döner, döngüyü kapatır ve Yunan rho harfinin biçimini verir.
:::

Kuyruk ve döngü ne kadar uzundur? Rastgele bir dönüşümle verilen bir yürüyüş için cevap yaklaşık $\sqrt{n}$'dir.

::: theorem thm:eccr-rho-bound (Rastgele bir yürüyüşün uzunluğu)
$S$, $n$ elemanlı bir küme ve $x_0 \in S$ olsun. $f : S \to S$ dönüşümünü, $n^n$ dönüşümün hepsi arasından düzgün rastgele seçin ve $T$, $x_0, f(x_0), f(f(x_0)), \dots$ dizisinin farklı terimlerinin sayısı olsun. O zaman
$$ \mathbb{E}[T] = \sum_{k=1}^{n} \prod_{i=1}^{k-1} \left(1 - \frac{i}{n}\right) = \sqrt{\frac{\pi n}{2}} + O(1) . $$
:::

Toplam, ilk $k$ terimin $\prod_{i<k} (1 - i/n)$ olasılığıyla farklı olmasından gelir; bu, @prop:prt-rho-birthday içindeki gibidir. Rastgele dönüşümler [@knuth1997, Kısım 3.1] içinde ele alınır. Toplam Knuth'un $Q(n)$ fonksiyonudur ve asimptotiği [@knuth1968, Kısım 1.2.11.3] içindedir. Rho yönteminin $f$ yürüyüşü rastgele bir dönüşüm değildir. Deneyler, bu tür yürüyüşlerin rastgele bir dönüşüme yaklaştığını gösterir; ancak üç kümeli yürüyüş biraz daha yavaştır. Böylece rho yaklaşık $1.25\sqrt{n}$ adım ve sabit bellek gerektirir.

## Pohlig ve Hellman

$n$ sayısının küçük asal çarpanları varsa problem, asal mertebeli alt gruplardaki problemlere ayrılır [@pohlig1978].

::: proposition prop:eccr-pohlig-hellman (Pohlig-Hellman indirgemesi)
$G$ noktasının mertebesi $n$ olsun, $Q = kG$ olsun ve $q$ bir asal olmak üzere $q^e$, $q$'nun $n$'yi bölen en büyük kuvveti olsun. $0 \leq k_j < q$ olmak üzere $k \equiv k_0 + k_1q + \dots + k_{e-1}q^{e-1} \pmod{q^e}$ yazın ve $H = (n/q)G$ alın. O zaman $H$'nin mertebesi $q$'dur ve $j = 0, 1, \dots, e - 1$ için
$$ \frac{n}{q^{j+1}} \left( Q - (k_0 + k_1q + \dots + k_{j-1}q^{j-1})G \right) = k_jH . $$
Böylece $k \bmod q^e$ değeri $\langle H \rangle$ içindeki $e$ ayrık logaritmadan, $k \bmod n$ değeri ise $n$'yi bölen bütün $q$ sayıları için bu kalanlardan Çin kalan teoremi ile bulunur.
:::

İspat @exr:eccr-pohlig-proof alıştırmasıdır. Her alt grupta bebek adımları ve dev adımlar kullanılırsa maliyet, $n$'nin $q_i^{e_i}$ asal kuvvetleri üzerinden yaklaşık $\sum e_i (\log_2 n + 2\sqrt{q_i})$ işlemdir. Problem, yalnızca $n$'nin en büyük asal çarpanı kadar zordur, bu yüzden uygulamada $n$ asaldır.

::: example ex:eccr-pohlig (Mertebesi 105 olan bir grupta Pohlig-Hellman)
@ex:eccr-f101 içindeki eğride $Q = (6, 83)$ alın. Burada $105 = 3 \cdot 5 \cdot 7$ ve her üs 1'dir, bu yüzden $q = 3, 5, 7$ için $(105/q)Q = k_0 (105/q)G$ olur.

- $q = 3$: $35G = (28, 93)$ ve $35Q = (28, 93)$, yani $k \equiv 1 \pmod 3$.
- $q = 5$: $21G = (46, 76)$ ve $21Q = (86, 34) = 2 \cdot 21G$, yani $k \equiv 2 \pmod 5$.
- $q = 7$: $15G = (57, 44)$ ve $15Q = (72, 96) = 3 \cdot 15G$, yani $k \equiv 3 \pmod 7$.

Çin kalan teoremi $k = 52$ verir ve gerçekten $52G = (6, 83)$ olur.
:::

## Özel eğriler ve anahtar boyutları

İki tür eğriye daha hızlı saldırılar vardır. Çift doğrusal bir dönüşüm olan Weil eşleşmesi, $\langle G \rangle$ kümesini $\mathbb{F}_{q^r}$ cisminin çarpımsal grubuna gönderir; burada $n$, $q$ ile aralarında asal olduğunda $r$, $n \mid q^r - 1$ koşulunu sağlayan en küçük tam sayıdır. $r$ küçük olduğunda $\mathbb{F}_{q^r}^\times$ içindeki elek yöntemleri problemi çözer; bu, MOV saldırısıdır. $p \geq 5$ için $\mathbb{F}_p$ üzerindeki bir süpertekil eğrinin $p + 1$ noktası vardır (@sec:ecff-supersingular), dolayısıyla $n \mid p^2 - 1$ ve $r \leq 2$ olur. $\mathbb{F}_p$ üzerinde tam $p$ noktası olan bir eğriye anormal eğri denir ve bir $p$-adik yükseltme, onun ayrık logaritmalarını polinom zamanda çözer. Örneğin $y^2 = x^3 + x + 1$ eğrisinin $\mathbb{F}_{97}$ üzerinde tam 97 noktası vardır. İki saldırı da [@washington2008, Bölüm 5] içindedir ve standart eğriler her iki durumdan da kaçınır.

Sonlu bir cismin çarpımsal grubu için indeks hesabı, [[smooth-number|pürüzsüz]] sayıları birleştirerek ayrık logaritmaları alt üstel zamanda bulur. $\mathbb{F}_p$ üzerindeki genel bir eğri için böyle bir yöntem bilinmemektedir [@miller1986]. Dolayısıyla mertebesi $n$ asal olan bir eğri grubuna yapılan en iyi saldırılar yaklaşık $\sqrt{n}$ adım alır ve 256 bitlik bir eğri $2^{128}$ adım verir.

RSA (@prop:pc-rsa-correct), $n$ sayısını çarpanlarına ayırarak kırılır ve sayı cismi eleği çarpanlara ayırmayı alt üstel zamanda yapar. Bu yüzden aynı iş için bir RSA modülü, bir eğriden çok daha uzun olmalıdır. @fig:eccr-key-sizes, NIST tablosundaki boyutları karşılaştırır.

::: figure fig:eccr-key-sizes {fig=t4-eccr-key-sizes width=0.9}
Aynı güvenlik için bit cinsinden anahtar boyutları, logaritmik ölçekte [@barker2020]. Güvenlik düzeyleri 80, 112, 128, 192 ve 256 bittir. Bunlar için bir RSA modülü 1024, 2048, 3072, 7680 ve 15360 bit ister. Bir eğri grubu en az 160, 224, 256, 384 ve 512 bit ister. Eğri boyutları, rho yönteminin $\sqrt{n}$ adımından dolayı güvenlik düzeyinin iki katıdır.
:::

## Bir eğri seçmek

Saldırılar, $\mathbb{F}_p$ üzerindeki bir eğri ve onun $G$ taban noktası için bir test listesi verir.

1. Noktaları Schoof algoritmasıyla ya da karmaşık çarpımla sayın. $n$ asal ve $h$ kofaktörü küçük olmak üzere $\#E(\mathbb{F}_p) = hn$ olmasını isteyin. O zaman Pohlig-Hellman bir kazanç sağlamaz ve rho yaklaşık $\sqrt{n}$ adım ister.
2. MOV saldırısına karşı, bütün küçük $r$ için $n \nmid p^r - 1$ olmasını isteyin.
3. Anormal eğri saldırısına karşı $\#E(\mathbb{F}_p) \neq p$ olmasını isteyin.
4. Bir $R$ noktası için $G = hR$ alın ve $G = O$ ise başka bir $R$ deneyin. $n$ asal olduğu için o zaman $G$'nin mertebesi $n$ olur.

@ex:eccr-f101 içindeki eğri ilk testte başarısız olur. $105 = 3 \cdot 5 \cdot 7$ mertebesinin büyük bir asal çarpanı yoktur ve @ex:eccr-pohlig onun logaritmalarını üç küçük problem üzerinden çözer. P-256'nın kofaktörü 1, Curve25519'un kofaktörü 8'dir (@sec:eccr-ecdsa).

::: check chk:eccr-attacks
1. Bir eğri grubunun mertebesi $n \approx 2^{160}$ asal sayısıdır. Bebek adımları ve dev adımlar yaklaşık kaç grup işlemi gerektirir ve kaç nokta saklar?
2. Mertebesi $2^{10} \cdot q$ olan bir grupta, $q$ asal olmak üzere, Pohlig-Hellman yöntemini çalıştırın. Mertebesi 2 olan bir grupta kaç logaritma, mertebesi $q$ olan bir grupta kaç logaritma çözer?
3. $47G = Q$ gibi bir kontrol @ex:eccr-rho örneğini neden bitirir?
:::
