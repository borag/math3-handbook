---
title: Çözümler
source: content/C9-cryptography/11-post-quantum/solutions.md
source_hash: "f6f73126"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:pqcs-opening
1. Burada $x = 10$ ve $y = 5$'tir, bu yüzden $15 > z$ olduğunda, yani 15 yılın altındaki her $z$ için bir sorun vardır.
2. 2025'teki kontrol, hiç kimsenin taklit edemediği bir zamanda yapıldı, bu yüzden o zaman imzayı anahtarın sahibinin attığını gösterdi. Sonraki bir taklitçi o geçmiş olayı değiştiremez. 2025'in şifreli metni farklıdır: 2025'ten beri saklanan bir kopyanın şifresi 2040'ta çözülebilir.
3. Kategori 3.
:::

::: answer chk:pqcs-module-lwe
1. $X^3 (1 + X) = X^3 + X^4 = -1 + X^3$, yani $16 + X^3$.
2. Sütunlar $a$, $Xa$, $X^2 a$ ve $X^3 a = -2 + X^3$'ün vektörleridir, bu yüzden şu elde edilir:
$$ M_a = \begin{pmatrix} 1 & 0 & 0 & -2 \\ 2 & 1 & 0 & 0 \\ 0 & 2 & 1 & 0 \\ 0 & 0 & 2 & 1 \end{pmatrix} . $$
3. $z^8 = -1$ ise $z^{16} = 1$ ve $z^8 \ne 1$'dir, bu yüzden $z$'nin mertebesi 16'yı böler, 8'i bölmez, yani 16'dır. Tersine, $z$'nin mertebesi 16 ise $z^8$'in mertebesi 2'dir, bu yüzden $z^8 = -1$'dir. İki kümenin de 8 elemanı vardır.
4. $A$ matrisinin $R_q$'da $km = 4$ elemanı vardır ve her birini $n = 4$ katsayısı belirler, bu yüzden onu 16 sayı belirler. $\bar A$ matrisinin boyutu $kn \times mn = 8 \times 8$'dir, yani 64 elemanı vardır.
:::

::: answer chk:pqcs-ntt
1. $X^{64} + 1$, $\Phi_{128}$'dir ve $q$ modülünde ancak ve ancak $q \equiv 1 \pmod{128}$ ise doğrusal çarpanlara ayrılır. 17, 97, 193 ve 257'nin 128 modülündeki kalanları 17, 97, 65 ve 1'dir. Demek ki yalnızca 257 olur.
2. $(1024/2) \log_2 1024 = 512 \cdot 10 = 5120$.
3. $j = 3$ için $\psi^{-6i}$ kuvvetleri $1, 4, 16, 13$'tür. Toplam $4 \cdot 1 + 0 \cdot 4 + 15 \cdot 16 + 2 \cdot 13 = 270 \equiv 15$'tir. Çarpan $n^{-1} \psi^{-3} = 13 \cdot 9^3 \equiv 8$'dir ve $8 \cdot 15 = 120 \equiv 1$ olur. Bu, $1 + 6X + X^3$'te $X^3$'ün katsayısıdır.
:::

::: answer chk:pqcs-ml-kem
1. ML-KEM-512 için $k = 2$, $d_u = 10$ ve $d_v = 4$'tür. $c_1$ parçasında 10 bitlik $2 \cdot 256 = 512$ sayı, yani 640 bayt, $c_2$'de 4 bitlik 256 sayı, yani 128 bayt vardır. Şifreli metin $768 = 32(10 \cdot 2 + 4)$ bayttır.
2. $48/97 + \frac12 < 1$ olduğundan $\mathrm{Compress}_1(24) = \lfloor 48/97 + \frac12 \rfloor \bmod 2 = 0$'dır. $1 \le 50/97 + \frac12 < 2$ olduğundan $\mathrm{Compress}_1(25) = 1$'dir. Bu, örnekteki 25'ten 72'ye kadar olan aralıkla uyuşur.
3. Örnek, $\mathcal{B}_1$'e $u$ ve $v_0$ değerlerini verir ve bunlar zaten $y$'yi içerir. $\mathcal{B}_1$ yalnızca $\lceil q/2 \rfloor m_\beta$ ekler ve sıkıştırır; iki adım da sır gerektirmeyen açık fonksiyonlardır.
:::

::: answer chk:pqcs-fo
1. $2Q\delta$ terimi şema başarısız olabildiği için, $Q/(\lvert \mathcal{M} \rvert - 1)$ terimi mesaj kümesi küçük olabildiği için vardır.
2. İkili $(1925, 1150)$'dir; bu, $530$'un $458$ rastgeleliğiyle elde edilen şifreli metnidir. Şifresi $1150 \cdot 1925^{-123} \equiv 530$ olarak çözülür. İkinci şifreleme $(1777, 930)$ verir; bu farklıdır, bu yüzden kapsül açma $H'(s, (1925, 1150))$ döndürür.
3. Yaklaşık $2^{64}/2^{256} = 2^{-192}$.
:::

::: answer chk:pqcs-ml-dsa
1. İmzalayan $z$'yi $\lvert z \rvert \le 20 - 5 = 15$ olduğunda tutar, bu yüzden tutulan cevaplar $\{-15, \dots, 15\}$ üzerinde düzgün dağılımlıdır. Bir deneme $31/41$ olasılıkla geçer.
2. Her cevabın ortalaması $c s = 2$'dir, bu yüzden ortalamalarının beklenen değeri 2'dir.
3. Koşul $z = -7$ ve $v = 2$ için sağlanmaz, çünkü $-9 \notin Y$'dir. Demek ki $-7$ cevabı $s = 2$ anahtarı için hiç ortaya çıkmaz, $s = -1$ için ise $-6$ nonce'undan ortaya çıkar. Tutulan cevap hangi anahtarın kullanıldığını gösterirdi.
4. Burada $k = 6$'dır, bu yüzden anahtar $32 + 32 \cdot 6 \cdot 10 = 1952$ bayttır. $t$'nin tamamıyla $32 + 32 \cdot 6 \cdot 23 = 4448$ bayt olurdu.
:::

::: answer chk:pqcs-slh
1. Burada $n = 32$'dir, bu yüzden $\mathrm{len} = 67$ zincir vardır ve bir tek seferlik imza $67 \cdot 32 = 2144$ bayttır.
2. 0 katmanının $2 \cdot 4 + 3 = 11$ ağacını.
3. Bir FORS imzası her ağacın $t$ gizli değerinden birini gösterir. Bir taklit, gösterilmiş değerlerin yeni bir mesajın $k$ sayısının hepsini kapsamasını gerektirir; bu, birkaç imzadan sonra olası değildir. Yeni bir özet üzerinde ikinci bir Winternitz imzası, her zinciri ikinci bir konumda gösterir. Bir zincirin sonraki her adımı alttaki konumdan çıkar, bu yüzden taklitçi, sağlama toplamı da içinde olmak üzere basamakları en az bu en küçük değerler kadar olan her özeti imzalayabilir. Sağlama toplamı bunu yalnızca bir imza için engeller.
:::

::: answer chk:pqcs-next
1. Yeni şema, Rainbow ve SIDH gibi, olağan bilgisayarlarla yapılan bir saldırıya yenik düşebilir. Türetmede iki sır da olunca, iki değişimden biri dayandığı sürece anahtarlar gizli kalır.
2. $1216 + 1120 = 2336$ bayt; bunların $32 + 32 = 64$'ü X25519'dan gelir.
3. Falcon imza şemasıdır ve yapılı kafesler üzerine kuruludur. HQC bir KEM'dir ve hata düzelten kodlar üzerine kuruludur.
:::

::: answer chk:pqcs-link-d5
1. $P^{-1}$ bir permütasyon matrisidir, bu yüzden $e P^{-1}$'de $e$'nin elemanları başka konumlardadır. Birlerin sayısı değişmez.
2. $y + g_1$; burada $g_1$, $G'$'nün ilk satırıdır. Bu, $(m + (1, 0, \dots, 0)) G' + e$'dir.
3. @prop:lcod-hard, girdinin bir parçası olan bir matris için en kötü durum hakkında bir ifadedir. Şema ise kod çözmenin, gizli bir Goppa kodunun $G'$ matrisi ve rastgele hatalar için zor olmasını gerektirir. Ayrıca $G'$'nün rastgele bir matris gibi görünmesini de gerektirir.
4. $sA = (4, 8, 12) \equiv (4, 1, 5)$'tir, bu yüzden 7 modülünde $b = (5, 1, 4)$ olur. $5 + 2 = 7$ ve $4 + 3 = 7$ olduğundan $H$'nin iki satırı da $(1, 2, 3)$'e diktir ve $H$'nin son iki sütunu birim matrisi oluşturur, bu yüzden $H$'nin rankı 2'dir. Demek ki $H$, $[3, 1]_7$ kodu $C_A$'nın bir parite denetim matrisidir. O zaman $H b^{\mathsf T} = (26, 24)^{\mathsf T} \equiv (5, 3)^{\mathsf T}$ olur ve $H e^{\mathsf T}$ de $(5, 3)^{\mathsf T}$'dir. Hatanın Hamming ağırlığı 3 üzerinden 2'dir, ama elemanları küçüktür.
:::

## Alıştırmalar

::: solution exr:pqcs-multiply
1. $\mathbb{Z}_{17}[X]$'teki çarpım $3 + X + 12X^2 + 9X^3 + X^4 + 8X^5 + 2X^6$'dır. $X^4 = -1$, $X^5 = -X$ ve $X^6 = -X^2$ ile bu, $(3 - 1) + (1 - 8) X + (12 - 2) X^2 + 9X^3$'tür, bu yüzden $ab = 2 + 10X + 10X^2 + 9X^3$ olur.
2. $(a_0, a_1, a_2, a_3) = (3, 1, 0, 2)$ ile $k$ satırındaki ve $j$ sütunundaki eleman, $k \ge j$ için $a_{k-j}$, $k < j$ için $-a_{4+k-j}$'dir:
$$ M_a = \begin{pmatrix} 3 & -2 & 0 & -1 \\ 1 & 3 & -2 & 0 \\ 0 & 1 & 3 & -2 \\ 2 & 0 & 1 & 3 \end{pmatrix}, \qquad M_a \begin{pmatrix} 1 \\ 0 \\ 4 \\ 1 \end{pmatrix} = \begin{pmatrix} 2 \\ -7 \\ 10 \\ 9 \end{pmatrix} . $$
$-7 \equiv 10$ olduğundan bu, $ab$'nin vektörüdür.
3. $X \cdot (-X^3) = -X^4 = 1$. Demek ki $X$ tersinir bir elemandır ve tersi $-X^3 = 16 X^3$'tür.
:::

::: solution exr:pqcs-transform
$1 + X$'in $2, 8, 15, 9$'daki değerleri $3, 9, 16, 10$, $X$'inkiler $2, 8, 15, 9$'dur. @thm:pqcs-ntt gereğince $\mathrm{NTT}(X + X^2) = \mathrm{NTT}(1 + X) \odot \mathrm{NTT}(X) = (6, 72, 240, 90) \equiv (6, 4, 2, 5)$ olur.

Ters için $n^{-1} = 13$, $\psi^{-1} = 9$ ve $\psi^{-2} = 13$'tür. $j = 0, 1, 2, 3$ için $\psi^{-2ij}$ kuvvetleri, $i = 0, \dots, 3$ ile, $(1, 1, 1, 1)$, $(1, 13, 16, 4)$, $(1, 16, 1, 16)$ ve $(1, 4, 16, 13)$'tür. $\sum_i \hat a_i \psi^{-2ij}$ toplamları $17$, $6 + 52 + 32 + 20 = 110$, $6 + 64 + 2 + 80 = 152$ ve $6 + 16 + 32 + 65 = 119$'dur. 17 modülünde bunlar $0, 8, 16, 0$'dır. $n^{-1} \psi^{-j}$ çarpanları $13, 15, 16, 8$'dir. Demek ki katsayılar $0$, $15 \cdot 8 = 120 \equiv 1$, $16 \cdot 16 = 256 \equiv 1$ ve $0$'dır; polinom $X + X^2$'dir.
:::

::: solution exr:pqcs-ml-kem-1024-bytes
- Kapsülleme anahtarı: $\hat t$'de 12 bitlik $4 \cdot 256 = 1024$ sayı, yani $1536$ bayt vardır. $\rho$ ile anahtar $1568$ bayttır.
- Şifreli metin: $c_1$'de $11$ bitlik $1024$ sayı, yani $1408$ bayt, $c_2$'de $5$ bitlik $256$ sayı, yani $160$ bayt vardır. Şifreli metin $1568$ bayttır.
- Kapsül açma anahtarı: $1536 + 1568 + 32 + 32 = 3168$ bayt.

Bunlar FIPS 203'ün Tablo 3'ündeki değerlerdir [@fips203]. Katsayı başına 12 bitle $u$ ve $v$, $5 \cdot 256 \cdot 12/8 = 1920$ bayt tutardı. Demek ki sıkıştırma, şifreli metnin $352$ baytını kazandırır.
:::

::: solution exr:pqcs-evaluation-at-one
1. $1$'de değer alma, $\mathbb{Z}_q[X]$'ten $\mathbb{Z}_q$ üzerine bir halka homomorfizmasıdır; sabitler kendilerine gittiği için örtendir. $1^n - 1 = 0$ olduğundan $(X^n - 1)$ ideali çekirdeğindedir. Demek ki $a(1)$, $a$'nın temsilcisine bağlı değildir ve dönüşüm $S_q$'dan $\mathbb{Z}_q$ üzerine bir homomorfizma verir.
2. Homomorfizmayı $b = sa + e$'ye uygulayın. $s(1)$ değeri, $q$ modülüne indirgemeden önce bir tam sayı olarak, $s$'nin $n$ katsayısının toplamıdır. Her katsayı $\{-1, 0, 1\}$ içindedir, bu yüzden $\lvert s(1) \rvert \le n$'dir. Aynısı $e(1)$ için de geçerlidir.
3. $(2n + 1)^2 < q$ alabiliriz, çünkü aksi hâlde sınır hiçbir şey söylemez. O zaman $n < q/2$'dir. Bir $(a, sa + e)$ ikilisi için $\sigma = s(1)$ alın. O zaman $\mathbb{Z}_q$'da $b(1) - \sigma a(1) = e(1)$'dir. $\lvert e(1) \rvert \le n < q/2$ olduğundan $e(1)$ tam sayısı kendi merkezlenmiş temsilcisidir ve test kabul eder. Şimdi $u$ düzgün dağılımlı olsun. Sabit $u_1, \dots, u_{n-1}$ katsayıları için $u(1)$ değeri $u_0$ artı bir sabittir, bu yüzden $\mathbb{Z}_q$ üzerinde düzgün dağılımlıdır ve $a$'dan bağımsızdır. $a$'yı sabitleyin. Test ancak ve ancak $u(1)$, en çok $(2n + 1)^2$ elemanı olan $\{\sigma a(1) + t : \lvert \sigma \rvert \le n, \lvert t \rvert \le n\}$ kümesinde ise kabul eder. Demek ki en çok $(2n + 1)^2/q$ olasılıkla kabul eder.
4. $(2n + 1)^2/q = 263\,169/8\,380\,417 \approx 0.0314$. Test gerçek ikilileri her zaman, düzgün dağılımlı ikilileri ise en çok $0.0314$ olasılıkla kabul eder. Demek ki avantajı en az $0.9686$'dır ve bir değer hesabı ile $\sigma$ için $2n + 1 = 513$ deneme gerektirir. Aynısı, modülünün $X - 1$ çarpanı olan her halkada geçerlidir.
5. Test $s(\psi)$ ve $e(\psi)$'nin küçük olmasını gerektirir. Şimdi $e(\psi) = \sum_i e_i \psi^i$'dir ve $\psi$'nin mertebesi $2n$ olduğundan $\psi^0, \dots, \psi^{n-1}$ kuvvetleri $\mathbb{Z}_q$'nun, tamamına yayılmış $n$ farklı elemanıdır. Bir program $e(\psi)$'nin dağılımını $n = 256$, $q = 8\,380\,417$ ve FIPS 204'ün $\psi = 1753$ kökü [@fips204, Kısım 2.5] için, $e_i \psi^i$'nin 256 dağılımının evrişimi olarak hesapladı. $\psi^{256} = -1$ olduğunu kontrol etti. Programın görebildiği kadarıyla dağılım $\mathbb{Z}_q$ üzerinde düzgündür: düzgün dağılımdan yaklaşık $2 \cdot 10^{-16}$ uzaklık bulur; bu, kayan noktalı sayıların hatasıdır. Gerçek uzaklık çok daha küçüktür. $e$, $a$ ve $s$'den bağımsız olduğundan $b(\psi) = s(\psi) a(\psi) + e(\psi)$ de her $a$ için düzgün dağılımlıdır. Demek ki yalnızca $a(\psi)$ ve $b(\psi)$'yi gören hiçbir test iki durumu birbirinden ayırt etmez. Özellikle gerçek bir ikili, madde 3'teki testi, düzgün dağılımlı bir ikiliyle yaklaşık aynı küçük olasılıkla geçer.
:::

::: solution exr:pqcs-no-512
1. $\mathbb{Z}_{3329}^\times$ grubunun $3328 = 2^8 \cdot 13$ elemanı vardır. Lagrange teoremi gereğince her elemanın mertebesi 3328'i böler, $512 = 2^9$ ise bölmez.
2. $x^2 = 17$ olsun. O zaman @sec:pqcs-ntt kısmındaki kareler gereğince $x^{256} = 17^{128} = -1$ ve $x^{512} = 17^{256} = 1$ olur. Demek ki $x$'in mertebesi 512'yi böler, 256'yı bölmez, yani 512'dir. Bu, madde 1 ile çelişir.
3. Adaylar $1 + 512 j$'dir. $j = 1, \dots, 14$ için küçük çarpanları vardır: $513 = 3^3 \cdot 19$, $1025 = 5^2 \cdot 41$, $1537 = 29 \cdot 53$, $2049 = 3 \cdot 683$, $2561 = 13 \cdot 197$, $3073 = 7 \cdot 439$, $3585 = 3 \cdot 5 \cdot 239$. Ayrıca $4097 = 17 \cdot 241$, $4609 = 11 \cdot 419$, $5121 = 3^2 \cdot 569$, $5633 = 43 \cdot 131$, $6145 = 5 \cdot 1229$, $6657 = 3 \cdot 7 \cdot 317$ ve $7169 = 67 \cdot 107$'dir. $j = 15$ için 87'ye kadar hiçbir asal $7681$'i bölmez ve $88^2 > 7681$'dir, bu yüzden 7681 asaldır. $7681 \equiv 1 \pmod{512}$ olduğundan @eq:pqcs-linear-split, $X^{256} + 1$'i 7681 modülünde 256 farklı doğrusal çarpana ayırır.
:::

::: solution exr:pqcs-kyber-split
@sec:pqcs-ntt kısmındaki kareler $\zeta^{128} = -1$ ve $\zeta^{256} = 1$ verir, bu yüzden $\zeta$'nın mertebesi 256'dır. @exr:pqcs-no-512, hiçbir elemanın mertebesinin 512 olmadığını gösterir.

$\mathrm{BitRev}_7$, $\{0, \dots, 127\}$'nin bir permütasyonudur, bu yüzden $2\,\mathrm{BitRev}_7(i) + 1$ üsleri $1, 3, \dots, 255$ tek sayılarının her birini bir kez alır. $\gamma_i = \zeta^{2\,\mathrm{BitRev}_7(i) + 1}$ koyun. O zaman $\gamma_i^{128} = (\zeta^{128})^{2\,\mathrm{BitRev}_7(i) + 1} = -1$ olur. $\zeta$'nın mertebesi 256 ve üsler 256'dan küçük farklı sayılar olduğundan $\gamma_i$'ler farklıdır. Demek ki 128 tane $\gamma_i$ sayısı, $\mathbb{Z}_q$ cisminde en çok 128 kökü olan $Y^{128} + 1$'in kökleridir ve şu geçerlidir:
$$ Y^{128} + 1 = \prod_{i=0}^{127} (Y - \gamma_i) . $$
$Y = X^2$ koyun. Bu, @eq:pqcs-kyber-split denklemini verir ve $\gamma_i$'ler farklı olduğundan $X^2 - \gamma_i$ çarpanları da farklıdır.

Bir cisim üzerinde derecesi 2 olan bir polinom ancak ve ancak bir kökü varsa indirgenebilirdir. $x^2 = \gamma_i$ olsun. O zaman $x^{256} = \gamma_i^{128} = -1$ ve $x^{512} = 1$ olur, yani $x$'in mertebesi 512'dir; bu ise olanaksızdır. Demek ki her çarpan indirgenemezdir.
:::

::: solution exr:pqcs-tries-one-coefficient
1. $y + v$ değeri, $-\gamma_1 + 1 + v$'den $\gamma_1 + v$'ye kadar olan ardışık $2\gamma_1$ tam sayı üzerinde düzgün dağılımlıdır. $\lvert y + v \rvert < \gamma_1 - \beta$ koşulu, $y + v$'nin, $-(\gamma_1 - \beta - 1)$'den $\gamma_1 - \beta - 1$'e kadar olan $2(\gamma_1 - \beta) - 1$ tam sayıdan biri olmasını ister. Bunların hepsi $y + v$'nin aralığındadır, çünkü $-\gamma_1 + 1 + v \le -(\gamma_1 - \beta - 1)$ ve $\gamma_1 + v \ge \gamma_1 - \beta > \gamma_1 - \beta - 1$'dir. Demek ki $v$ ne olursa olsun olasılık $(2(\gamma_1 - \beta) - 1)/(2\gamma_1)$'dir. Bütün bu tam sayılar $q/2$'nin çok altındadır, bu yüzden $\mathbb{Z}_q$'nun mutlak değeri $\mathbb{Z}$'ninkidir.
2. $c$ ve $s_1$'i sabitleyin. $c$ meydan okumasının $\tau$ tane $\pm 1$ katsayısı vardır ve $s_1$'in her katsayısının mutlak değeri en çok $\eta$'dır. Demek ki $c s_1$'in her katsayısı, mutlak değeri en çok $\eta$ olan $\tau$ terimin toplamıdır ve mutlak değeri en çok $\tau\eta = \beta$'dır. $y$'nin $n\ell$ katsayısı bağımsız ve düzgün dağılımlıdır. Madde 1 gereğince $z = y + c s_1$'in her katsayısı aynı olasılıkla ve diğerlerinden bağımsız olarak geçer. Demek ki $p_z = \big((2(\gamma_1 - \beta) - 1)/(2\gamma_1)\big)^{n\ell}$'dir ve bu her $c$ ve $s_1$ için geçerlidir. Kesirlerle yuvarlama yapmadan çalışan bir program ML-DSA-44, ML-DSA-65 ve ML-DSA-87 için $1/p_z = 1.8468$, $1.6158$, $1.5097$ ve $1/p_r = 2.3267$, $3.1674$, $2.5665$ ortalamalarını verir. Üç kümenin hepsinde $r_0$ üzerindeki kontrol, $z$ üzerindeki kontrolden daha çok denemeye mal olur. Nedeni, $\gamma_2 < \gamma_1$ olması ve $r_0$'ın, $k \ge \ell$ ile $nk$ katsayısı olmasıdır.
3. $e^{-x}$ fonksiyonu konvekstir ve $1 - x$ onun $0$'daki teğetidir. Demek ki her gerçek $x$ sayısı için $1 - x \le e^{-x}$'tir. $0 \le x \le 1$ için iki taraf da en az 0'dır ve $m$'inci kuvvet $(1 - x)^m \le e^{-mx}$ verir. Şimdi $x_1 = (2\beta + 1)/(2\gamma_1) \ge \beta/\gamma_1$ ile $p_z = (1 - x_1)^{n\ell}$ ve $x_2 = (2\beta + 1)/(2\gamma_2) \ge \beta/\gamma_2$ ile $p_r = (1 - x_2)^{nk}$'dir. Demek ki $p_z \le e^{-n\ell\beta/\gamma_1}$ ve $p_r \le e^{-nk\beta/\gamma_2}$, dolayısıyla $1/(p_z p_r) \ge e^{n\beta(\ell/\gamma_1 + k/\gamma_2)}$ olur. Yaklaşımın iki adımı da değeri küçültür, bu yüzden @sec:pqcs-ml-dsa kısmının tablosunun gösterdiği gibi @eq:pqcs-tries modelin ortalamasının altındadır.
:::

::: solution exr:pqcs-slh-sizes
@sec:pqcs-slh-dsa kısmındaki gibi bir imzanın üç parçası vardır. $R$ rastgeleleştiricisi $n$ bayttır. FORS imzasında, $k$ ağacın her biri için bir gizli değer ve $a$ özetlik bir yol, yani $k(1 + a)\,n$ bayt vardır. Hiperağaç imzasında, $d$ katmanın her biri için $\mathrm{len}$ değerlik bir tek seferlik imza ve $h'$ özetlik bir yol vardır. $d h' = h$ olduğundan bu $(d \cdot \mathrm{len} + h)\,n$ bayttır. Her değer ve her özet $n$ bayttır ve @eq:pqcs-len gereğince $\mathrm{len} = 2n + 3$'tür. Toplam, @eq:pqcs-slh-size içindeki değerdir.

128f için: $n = 16$ ve $\mathrm{len} = 35$'tir, bu yüzden $(1 + 33 \cdot 7 + 66 + 22 \cdot 35) \cdot 16 = (1 + 231 + 66 + 770) \cdot 16 = 1068 \cdot 16 = 17\,088$ olur. 256f için: $n = 32$ ve $\mathrm{len} = 67$'dir, bu yüzden $(1 + 35 \cdot 10 + 68 + 17 \cdot 67) \cdot 32 = (1 + 350 + 68 + 1139) \cdot 32 = 1558 \cdot 32 = 49\,856$ olur. İkisi de tabloyla uyuşur. `postquantum` paketinin `TestSLHSizes` testi altı kümenin hepsini kontrol eder.
:::

::: solution exr:pqcs-slh-work
1. Yüksekliği $h'$ olan bir ağacın $2^{h'}$ yaprağı vardır ve her yaprak bir tek seferlik anahtarın açık anahtarıdır. Bir ağacın kökü bütün yapraklarını gerektirir. Bir tek seferlik açık anahtarın $\mathrm{len}$ zinciri vardır ve @alg:dsig-winternitz gereğince bir zincirin sonu, 15 adım alan $f^{15}(x_i)$'dir. Demek ki $d$ ağaç $15 \, d \, 2^{h'} \mathrm{len}$ adıma mal olur. $f^{a_i}(x_i)$ tek seferlik imzaları bu zincirlerin üzerindedir ve ek adıma mal olmaz. Bir tek seferlik imzanın kontrolü her zincir için, her biri en çok 15 adım olan $f^{15 - a_i}(\sigma_i)$'yi hesaplar. $d$ katmanla bu, en çok $15 \, d \, \mathrm{len}$ adımdır. İki sayının bölümü $2^{h'}$'dür.
2. Bir program şu sayıları verir. $d = 7$, $h' = 9$ ve $\mathrm{len} = 35$ olan 128s için: imzalayan $15 \cdot 7 \cdot 512 \cdot 35 = 1\,881\,600$ adım, bir kontrol en çok $15 \cdot 7 \cdot 35 = 3675$ adım alır ve $14 \cdot 2^{12} = 57\,344$ FORS yaprağı vardır. $d = 22$ ve $h' = 3$ olan 128f için: imzalayan $15 \cdot 22 \cdot 8 \cdot 35 = 92\,400$ adım, bir kontrol en çok $15 \cdot 22 \cdot 35 = 11\,550$ adım alır ve $33 \cdot 2^6 = 2112$ FORS yaprağı vardır.
3. İmzaları daha kısa olan 128s kümesidir: 17 088 bayta karşı 7856 bayt. İmzalayanı daha hızlı olan 128f kümesidir: zincir adımlarının sayısı yaklaşık yirmide birine, FORS yapraklarının sayısı ise yirmi yedide birine iner. Bu sayımda kontrol 128s için daha hızlıdır, çünkü onun 22 değil, 7 katmanı vardır. f harfi hızlı imzalamayı belirtir ve bunun bedeli boyuttur.
:::

::: solution exr:pqcs-ntt-crt
1. $i \ne j$ için $(X - x_j) - (X - x_i) = x_i - x_j$, $\mathbb{Z}_q$ cisminin sıfırdan farklı bir elemanıdır, bu yüzden tersinirdir ve iki ideal aralarında asaldır. Temel ideallerin çarpımını, üreteçlerin çarpımı üretir. Demek ki ideallerin çarpımını, @eq:pqcs-linear-split gereğince, $\prod_i (X - x_i) = X^n + 1$ üretir.
2. $x$'te değer alma, $\mathbb{Z}_q[X]$'ten $\mathbb{Z}_q$ üzerine bir halka homomorfizmasıdır; sabitler kendilerine gittiği için örtendir. $X - x$ ile bölme $a = (X - x) h + a(x)$ verir, bu yüzden $a(x) = 0$ ancak ve ancak $X - x$, $a$'yı bölüyorsa olur. Çekirdek $(X - x)$'tir ve @thm:rquo-first-isomorphism izomorfizmayı verir.
3. Madde 1 ve @thm:rcrt-crt gereğince $a \mapsto (a \bmod (X - x_i))_i$ dönüşümü, $R_q$'dan $\prod_i \mathbb{Z}_q[X]/(X - x_i)$ üzerine bir izomorfizmadır. Madde 2 gereğince her çarpan $\mathbb{Z}_q$'dur ve bileşke dönüşüm $a \mapsto (a(x_0), \dots, a(x_{n-1})) = \mathrm{NTT}(a)$'dır.
4. $e_i = n^{-1} \sum_{l=0}^{n-1} x_i^{-l} X^l$ koyun. O zaman $e_i(x_i) = n^{-1} \cdot n = 1$ olur. $j \ne i$ için $\omega = \psi^2$ ile $e_i(x_j) = n^{-1} \sum_l \omega^{(j-i)l}$'dir ve $\omega^{j-i} \ne 1$'dir, bu yüzden toplam, @thm:pqcs-ntt ispatındaki $S_{j-i} = 0$'dır. Derecesi $n$'den küçük olan böyle iki eleman $X^n + 1$'in bir katı kadar farklıdır, bu yüzden $e_i$ bunların tek olanıdır. $a = \sum_i \hat a_i e_i$ elemanı bütün $j$'ler için $a(x_j) = \hat a_j$ sağlar, bu yüzden $a = \mathrm{NTT}^{-1}(\hat a)$'dır. Onun $X^l$ katsayısı $n^{-1} \sum_i \hat a_i x_i^{-l} = n^{-1} \psi^{-l} \sum_i \hat a_i \psi^{-2il}$'dir; bu da @eq:pqcs-intt denklemidir.
:::

::: solution exr:pqcs-reaction-attack
1. @def:dlgc-elgamal gereğince, $r = G(m^*)$ ile $c^* = (u, v) = (g^r, m^* h^r)$'dir. O zaman $c' = (ug, vh) = (g^{r+1}, m^* h^{r+1})$, $m^*$'ın $r + 1$ rastgeleliğiyle elde edilen şifreli metnidir. $g \ne 1$ olduğundan $ug \ne u$, bu yüzden $c' \ne c^*$'dır. $h = g^a$ olduğundan şifre çözme $(vh)(ug)^{-a} = v u^{-a} \cdot h g^{-a} = m^*$ verir. Demek ki $\mathrm{FO}^-[\mathrm{PKE}]$, $H(m^*) = K_0$ cevabını verir.
2. $b = 0$ ise cevap $K_b = K_0$'a eşittir ve saldırgan 0 döndürür; bu doğrudur. $b = 1$ ise ancak ve ancak $K_1 = K_0$ ise 0 döndürür. $K_1$ düzgün dağılımlıdır ve $K_0$'dan bağımsızdır, bu yüzden bunun olasılığı $1/\lvert \mathcal{K} \rvert$'dir. Demek ki $\Pr[b' = b] = \frac12 + \frac12 (1 - 1/\lvert \mathcal{K} \rvert)$ ve avantaj $\frac12 - 1/(2 \lvert \mathcal{K} \rvert)$'dir. $\mathrm{FO}[\mathrm{PKE}]$'de $m^*$'ın $G(m^*)$ rastgeleliğiyle ikinci şifrelemesi $c^* \ne c'$ verir, bu yüzden cevap $H'(s, c')$'dür.
3. Rastgelelik $457 = 456 + 1$'dir. Gerçekten de 2039 modülünde $4^{457} \equiv 991$ ve $530 \cdot 572^{457} \equiv 1820$'dir. Kontrol $\mathrm{Enc}(pk, 530; G(530)) = (1777, 930)$ hesaplar. Bu $c'$ değildir, bu yüzden reddeder.
4. Hayır. $(u, vg)$ ikilisi $m^* g \ne m^*$ mesajına çözülür; bu, oyuncak örnekte $530 \cdot 4 \equiv 81$'dir. $H(m^* g)$ cevabı, rastgele kâhinin $m^*$'dan başka bir noktadaki değeridir. Demek ki saldırgan $H$'ye $m^* g$'yi sormadıkça bu cevap $K_0$ ve $K_1$'den bağımsızdır; saldırgan ise $m^*$'ı bilmez. O zaman madde 2'deki kural $\frac12$ olasılıkla doğru tahmin eder.
:::

::: solution exr:pqcs-fo-tight
1. Saldırgan $m_0 \ne m_1$ olan iki mesaj gönderir, $\mathrm{Enc}(pk, m_0)$'ı kendisi hesaplar ve ancak ve ancak bu, meydan okumaya eşitse 0 döndürür. Her zaman haklıdır, çünkü $\mathrm{Enc}(pk, m_1)$, $m_1$'e çözülür ve bu yüzden $\mathrm{Enc}(pk, m_0)$'dan farklıdır. Avantajı $\frac12$'dir. Demek ki @thm:pqcs-fujisaki-okamoto teoreminin son iddiasının varsayımı böyle bir şema için hiçbir zaman sağlanmaz.
2. Bir anahtar çiftini sabitleyin. Adım 3, $Q_{H'}/\lvert \mathcal{S} \rvert$'ye mal olur. Burada $\delta_0 = 0$'dır, bu yüzden her $m$ için $\mathrm{Good}(m) = \mathcal{R}$'dir ve Adım 4 ile 7 hiçbir şeye mal olmaz. Adım 5 olduğu gibi geçerlidir: $\mathrm{PKE}_1 = \mathrm{Enc}(pk, \cdot)$ birebirdir. Adım 6, $E$, $\mathcal{A}$'nın $H$'ye $m^*$'ı sorması olayı olmak üzere, $\lvert \Pr_3[b' = b] - \frac12 \rvert \le \Pr_4[E]$ verir. Şimdi $\mathcal{B}_1$, $pk$'yi ve $c^* = \mathrm{Enc}(pk, m^*)$'ı alsın ve $\mathcal{A}$'yı Adım 8'deki gibi çalıştırsın. Her $H(m)$ sorgusu için $c = \mathrm{Enc}(pk, m)$'yi hesaplar; bu, $L(c)$ cevabı için zaten gereklidir. $c = c^*$ ise birebirlik gereğince $m = m^*$'dır; $\mathcal{B}_1$ durur ve $m$ döndürür. $E$ olayına kadar $\mathcal{A}$, $\mathsf{G}_4$'teki ile aynı dağılımı görür, bu yüzden $\Pr[\mathcal{B}_1 \text{ kazanır}] \ge \Pr_4[E]$'dir. Anahtar çiftleri üzerinden ortalama, sınırı verir. Çalışma süresi $\mathcal{A}$'nınki, $Q_H$ şifreleme ve tablolardır. $Q$ çarpanı Adım 8'deki tahminden gelmişti ve ikinci şifreleme tahminin yerine bir test koyar. 2 çarpanı ise burada gerekmeyen Adım 1'den gelmişti.
3. Rastgelelik varken meydan okuma, meydan okuyanın $r^*$ rastgeleliğiyle $\mathrm{Enc}(pk, m^*; r^*)$'dır. Bir $m$ adayını test etmek için saldırganın $\mathrm{Enc}(pk, m; r^*)$'ı hesaplaması gerekirdi ve $r^*$'ı bilmez. Simülasyonda $r^*$, $G(m^*)$'ın rolünü oynar ve hangi sorgunun $m^*$ olduğunu $\mathcal{B}_1$'e hiçbir şey söylemez.
:::

::: solution exr:pqcs-fors-count
1. $i$'yi ve yeni $b_i$ sayısını sabitleyin. $i$ ağacının önceki $r$ sayısının her biri, bağımsız olarak, $1 - 1/t$ olasılıkla $b_i$'den farklıdır. Demek ki $b_i$, $1 - (1 - 1/t)^r$ olasılıkla gösterilmiştir. Bütün sayılar bağımsızdır, bu yüzden $k$ ağaç $p_r$ çarpımını verir.
2. Bernoulli eşitsizliği gereğince $(1 - 1/t)^r \ge 1 - r/t$'dir. Demek ki $1 - (1 - 1/t)^r \le r/t$ ve $p_r \le (r/t)^k$ olur.
3. Burada $t = 4096$'dır. Bir program $\log_2 p_{175} = -64.11$ ve, $-64$'ün biraz üstünde olan, $\log_2 p_{176} = -64.00$ verir, bu yüzden ilk cevap $r = 176$'dır. Ayrıca $\log_2 p_{12\,410} = -1.00007$ ve $\log_2 p_{12\,411} = -0.9998$ verir, bu yüzden ikinci cevap $r = 12\,411$'dir. $\log_2 p_8 = -126.02$'nin gösterdiği gibi, madde 2'deki sınır küçük $r$ için yakındır.
4. Her deneme $p_8$ olasılıkla kazanır. Birleşim sınırı gereğince $2^{64}$ deneme en çok $2^{64} p_8 \le 2^{64} \cdot 2^{-126} = 2^{-62}$ olasılıkla kazanır. SLH-DSA'nın bir FORS anahtarı ortalama en çok yaklaşık iki kez kullanılır; bu, bu imza sayılarının çok altındadır.
:::

::: solution exr:pqcs-hybrid-oracle
1. $b$ hilesiz bir yazı turadan geldiği için $\Pr[b' = b] = \frac12 \Pr[b' = 1 \mid b = 1] + \frac12 \Pr[b' = 0 \mid b = 0]$'dır. Demek ki $\Pr[b' = b] - \frac12 = \frac12 \big(\Pr[b' = 1 \mid b = 1] - \Pr[b' = 1 \mid b = 0]\big)$ olur.

   İki oyunu da tek bir olasılık uzayına koyun. $S_1$, $S_2$, $T$'yi, $\mathcal{A}$'nın rastgele seçimlerini, rastgele bir $F$ fonksiyonunu ve 32 baytlık, bağımsız, düzgün dağılımlı bir $U$ dizgisini çekin. $x^* = (S_1, S_2, T)$ olsun ve $F'$, $F$'nin, $x^*$'daki değerinin yerine $U$ konmuş hâli olsun. O zaman $F'$ yine düzgün dağılımlı rastgele bir fonksiyondur, $S_1$, $S_2$ ve $T$'den bağımsızdır ve $F'(x^*) = U$'dur. Demek ki $b = 1$ olan oyun, $\mathcal{A}$'nın $F'$ kâhiniyle $(S_1, T, U)$ üzerinde çalıştırılmasıdır. $U$ düzgün dağılımlı ve $F$'den bağımsız olduğundan $b = 0$ olan oyun, $F$ kâhiniyle $(S_1, T, U)$ üzerinde çalıştırmadır.

   $F$ ve $F'$ fonksiyonları $x^*$ dışında aynıdır. Demek ki iki çalıştırma $x^*$'daki ilk sorguya kadar aynıdır ve bu sorgu ikisinde de aynı adımda gelir. $E$, ikinci çalıştırmada $\mathcal{A}$'nın $F$'ye $x^*$'ı sorması olayı olsun; bu, birinci çalıştırma için de aynı olaydır. O zaman iki çalıştırmadaki $\{b' = 1\}$ yalnızca $E$ üzerinde farklıdır ve @lem:secd-difference, $\lvert \Pr[b' = 1 \mid b = 1] - \Pr[b' = 1 \mid b = 0] \rvert \le \Pr[E]$ verir.

   İkinci çalıştırmada $S_2$ hiçbir yerde kullanılmaz. Çalıştırma, $S_1$, $T$, $U$, $F$ ve rastgele seçimlerin bir fonksiyonudur ve bunların hepsi $S_2$'den bağımsızdır. Demek ki her sorgu $S_2$'den bağımsızdır ve ikinci parçası $1/N$ olasılıkla $S_2$'ye eşittir. En çok $q$ sorgu üzerinden birleşim sınırı gereğince $\Pr[E] \le q/N$ olur. Bunlar birlikte $\lvert \Pr[b' = b] - \frac12 \rvert \le q/(2N)$ verir.

   Gerçek bir değişimde $T$, $S_2$'yi belirleyen şifreli metni içerir. O zaman bağımsızlık doğru değildir ve onun yerini, @sec:pqcs-next kısmındaki gibi, ikinci değişimin güvenliği almalıdır.

2. $q/(2N) = 2^{64}/2^{257} = 2^{-193}$.
3. $F(S_1, T)$ anahtarıyla saldırgan $F$'ye $(S_1, T)$'yi sorar ve ancak ve ancak cevap $Z$'ye eşitse 1 döndürür. $b = 1$ ise her zaman haklıdır. $b = 0$ ise yalnızca düzgün dağılımlı $Z$ cevaba eşit olduğunda yanılır; bunun olasılığı $2^{-256}$'dır. Demek ki $\Pr[b' = b] = \frac12 + \frac12 (1 - 2^{-256})$ ve avantaj $\frac12 - 2^{-257}$'dir. $S_1 \| S_2$ anahtarıyla saldırgan ancak ve ancak $Z$'nin ilk 32 baytı $S_1$'e eşitse 1 döndürür. Hiç sorgu gerektirmez ve aynı sayım $\frac12 - 2^{-257}$ avantajını verir. İki durumda da birinci değişimin kırılması oturum anahtarını kırar; türetmenin iki sırrı da almasının ve özetlemesinin nedeni budur.
:::

::: solution exr:pqcs-gauss-reject
1. $f(z)/g_v(z) = \exp\big((z - v)^2/(2\sigma^2) - z^2/(2\sigma^2)\big) = \exp\big((v^2 - 2zv)/(2\sigma^2)\big)$. $v \ne 0$ için bu, $z v \to -\infty$ iken sonsuza gider.
2. $v = 0$ ise $f = g_v$'dir ve $M > 1$ olduğundan $B$ boştur. $v \ne 0$ ve $z \in B$ olsun. O zaman $v^2 - 2zv > 2kT\sigma + T^2$ ve $v^2 \le T^2$'dir, bu yüzden $-zv > kT\sigma$ olur. $\lvert v \rvert \le T$ ile bölün: $-z \,\mathrm{sign}(v) > k\sigma T/\lvert v \rvert \ge k\sigma$. $f$ altında $z = \sigma X$'tir ve $-X$'in dağılımı $X$'inkidir. Demek ki $\int_B f \le \Pr[X > k] = \eta$ olur.
3. Bir tur $z$'yi $g_v$ yoğunluğuyla çeker ve onu $\min(1, f(z)/(M g_v(z)))$ olasılıkla kabul eder. Demek ki $u = \min(g_v, f/M)$ olmak üzere, $\int_A u$ olasılıkla kabul eder ve $A$'nın bir noktasını döndürür. @thm:rejection-correct ispatındaki gibi turlar bağımsızdır, bu yüzden çıktı, $P = \int u$ olmak üzere, $\int_A u / P$ olasılıkla $A$'dadır.
Şimdi $f/M - u$, $B$ üzerinde $f/M - g_v$, başka yerde 0'dır. $\varepsilon_A = \int_A (f/M - u)$ koyun. O zaman $0 \le \varepsilon_A \le \int_B f/M \le \eta/M$ olur. Demek ki $\varepsilon = \varepsilon_{\mathbb{R}}$ ile $P = 1/M - \varepsilon$ ve $(1 - \eta)/M \le P \le 1/M$'dir. $F = \int_A f$ yazın. O zaman şu geçerlidir:
$$ \frac{\int_A u}{P} - F = \frac{F - M\varepsilon_A}{1 - M\varepsilon} - F = \frac{F M \varepsilon - M \varepsilon_A}{1 - M\varepsilon} . $$
$F M \varepsilon$ ve $M \varepsilon_A$'nın ikisi de $[0, \eta]$ içindedir ve $1 - M\varepsilon \ge 1 - \eta$'dır. Demek ki fark mutlak değerce en çok $\eta/(1 - \eta)$'dır.
4. $x \ge k$ için $1 \le x/k$'dir ve $\varphi_1'(x) = -x \varphi_1(x)$'tir. Demek ki $\eta = \int_k^\infty \varphi_1(x)\,dx \le \int_k^\infty (x/k)\,\varphi_1(x)\,dx = \varphi_1(k)/k$ olur. $k = 12$ ve $\sigma = 12T$ için $M = \exp(1 + 1/288) \approx 2.728$'dir. Sınır $e^{-72}/(12\sqrt{2\pi}) \approx 2^{-108.8}$'dir. Demek ki ortalama tur sayısı en çok $M/(1 - \eta) \approx 2.73$'tür. Cevabın dağılımı, $v$'ye bağlı olmayan $f$'den her olay üzerinde $2^{-108}$'den az farklıdır.
$\mathbb{R}^m$'de $\lVert v \rVert \le T$ ile aynı ispat, $zv$ yerine $\langle z, v \rangle$ konarak işler. $f$ altında $\langle z, v \rangle$, standart sapması $\sigma \lVert v \rVert$ olan normal dağılımlıdır. Demek ki $M$, $m$ ile büyümez; @eq:pqcs-abort-box içindeki kutu ise $m$ ile büyümek zorundaydı.
:::

::: solution exr:pqcs-quantum-queries
1. Adım 3, $H'$'ye yapılan sorguları sayar ve bunlardan birinin $s$'de olması şansını her biri için $1/\lvert \mathcal{S} \rvert$ ile sınırlar. Adım 4 ve 7, $G$'nin rastgeleliğini her yeni noktada, nokta sorulduğunda çeker ve $Q\delta_0$'ı elde etmek için bu noktaları sayar. Adım 6, $\mathcal{A}$'nın $H$'ye $m^*$'ı sorması olan $E$ olayını kullanır. Adım 8, $G$'ye ve $H$'ye gönderilen noktaların listesini tutar ve bunlardan birini döndürür.
2. Bir kuantum sorgusu $\sum_x \alpha_x \lvert x, y \rangle$ durumunu $\sum_x \alpha_x \lvert x, y \oplus H(x) \rangle$'e götürür. Bir sorgu her noktaya aynı anda dokunabilir. Demek ki bir sorgunun belirli bir noktası yoktur, noktaların listesi yoktur ve “$\mathcal{A}$, $H$'ye $m^*$'ı sorar” olayı tanımlı değildir. Bir noktayı okumak için indirgemenin durumu ölçmesi gerekir ve bir ölçüm durumu değiştirir, $\mathcal{A}$'nın sonra ne yapacağını da değiştirebilir. Yalnızca bir nokta ilk kez sorulduğunda çekilen bir rastgelelik de olanaklı değildir. O zaman Adım 4 ve 7'nin maliyeti, $Q$ tanesini değil, rastgeleliği kötü olan bütün noktaları sayardı. Demek ki Adım 3, 4, 6, 7 ve 8 bu hâlleriyle başarısız olur.
3. Adım 1 hiçbir kâhin kullanmaz ve Adım 2 yalnızca anahtar çiftini sabitler. Adım 5 kâhinlerin nasıl tanımlandığını değiştirir, ama yeni fonksiyonların ortak dağılımı eskilerinkiyle aynıdır. O zaman, erişimi ne türden olursa olsun, her algoritma aynı dağılımı görür, bu yüzden Adım 5 değişiklik olmadan geçerlidir. Kuantum sorgular için bir ispat, diğer adımların yerine başka araçlar koymalıdır ve [@hhk2017] böyle ispatlar verir.
:::

::: solution exr:pqcs-failure-convolution
Yuvarlama dönüşümleri için kesin tam sayılarla, toplamlar için numpy'nin evrişimiyle çalışan bir Python programı çalıştırdık. $B_\eta$ dağılımları FIPS 203'ünkilerdir ve $(k, \eta_1, \eta_2, d_u, d_v)$ parametreleri $(2, 3, 2, 10, 4)$, $(3, 2, 2, 10, 4)$ ve $(4, 2, 2, 11, 5)$'tir [@fips203, Tablo 2].

1. $d = 10$ için hata $-2, \dots, 2$ değerlerini alır ve varyansı $0.9240$'tır. $d = 4$ için $-104, \dots, 104$ değerlerini alır ve varyansı $3607.665$'tir. $q$ tek sayı olduğundan ortalamalar 0 değil, $0.0006$ ve $0.0312$'dir. ML-KEM-1024 için $d = 11$, $-1, 0, 1$ değerlerini ve $0.3848$ varyansını, $d = 5$ ise $-52, \dots, 52$ değerlerini ve $902.04$ varyansını verir.
2. $B_\eta$'nın varyansı $\eta/2$'dir, yani $\eta = 2$ için 1'dir. ML-KEM-768 için üç parçanın varyansları sırasıyla $768 \cdot 1 \cdot 1 = 768$, $768 \cdot 1 \cdot (1 + 0.9240) = 1477.63$ ve $1 + 3607.665 = 3608.66$'dır. Toplam $5854.30$, standart sapma $76.513$'tür. Evrişimin standart sapması da $76.513$'tür. Parçalar bağımsız ve ortalamaları 0'a yakın olduğundan bu uyuşur.
3. ML-KEM-768 için $\log_2(256 \Pr[\lvert N_i \rvert \ge 832]) = -164.81$'dir; bu, FIPS 203'ün $-164.8$ değerine yuvarlanır. Program, ML-KEM-512 için $78.98$ standart sapmayla $-138.77$, ML-KEM-1024 için $57.84$ standart sapmayla $-174.76$ verir. Bunlar $-138.8$ ve $-174.8$'e, yani @prop:pqcs-correctness önermesindeki değerlere yuvarlanır.
4. Bir $m_i$ biti, $\mathrm{Decompress}_1(0) = 0$ ve $\mathrm{Decompress}_1(1) = 1665$ ile $x = \mathrm{Decompress}_1(m_i) + N_i$ verir. @prop:pqcs-correctness ispatı gereğince $\mathrm{Compress}_1(x) = 1$ ancak ve ancak $833 \le x \le 2496$ ise olur. Demek ki 0 biti $-832 \le N_i \le 832$ için, 1 biti $-832 \le N_i \le 831$ için doğru çözülür. İkisi de $-832 \le N_i \le 831$ olan 1664 değer için çözülür; bunu program da kontrol eder. Demek ki $\lvert N_i \rvert \le 831$ olan bir katsayı her zaman doğrudur ve bir başarısızlık $\lvert N_i \rvert \ge 832$ gerektirir. 256 katsayı üzerinden birleşim sınırı 256 çarpanını verir. Sınır biraz fazla sayar, çünkü $N_i = -832$ hiçbir zaman başarısız olmaz, $N_i = 832$ ise yalnızca 1 biti için başarısız olur.
:::

::: solution exr:pqcs-lean
```lean
example : orderOf (17 : ZMod 3329) = 256 := by
  have h : orderOf (17 : ZMod 3329) = 2 ^ (7 + 1) :=
    orderOf_eq_prime_pow (by decide) (by decide)
  simpa using h
```
Asal $p = 2$, üs $n = 7$'dir. Lean ikisini de $2^{7+1}$ türünden alır ve Mathlib 2'nin asal olduğunu bilir. Birinci `decide`, `ZMod 3329` içinde $17^{128} = 3328 \ne 1$ hesaplar, ikincisi $17^{256} = 1$ hesaplar. Sonra `simpa`, $2^{7+1}$'i 256'ya dönüştürür. Bunlar @sec:pqcs-ntt kısmındaki iki olgudur ve lemma, mertebenin 256'yı böldüğü, 128'i bölmediği argümanının yerini alır.
:::
