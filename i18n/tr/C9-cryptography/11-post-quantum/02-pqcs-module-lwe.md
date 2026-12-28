---
title: Yapılı kafesler
source: content/C9-cryptography/11-post-quantum/02-pqcs-module-lwe.md
source_hash: "3cfbda03"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Regev'in şemasında (@def:latw-regev) açık anahtar $q$ modülünde $(n + 1)m$ sayıdan oluşur, çünkü $A$ matrisinin $n$ satırı ve $m$ sütunu vardır ve içinde hiçbir şey yinelenmez. Bilinen saldırılara direnen bir boyut için bu birkaç megabayttır. FIPS 203 ve FIPS 204'ün şemaları örüntülü matrisler kullanır: $n \times n$ elemanlı her bloğu $n$ sayı belirler. Bloklar, katsayıları $q$ modülünde tam sayılar olan bir polinom halkasındaki çarpımlardır.

Bu kısım halkayı ve bölümün kalanının kullandığı kural olan çarpımını tanımlar. Sonra halka üzerinde hatalarla öğrenme problemini, Bölüm 10'un problemleriyle bağını ve neyi azalttığını ifade eder.

## $R_q$ halkası

$q \ge 2$ bir tam sayı olsun ve $\mathbb{Z}_q = \mathbb{Z}/q\mathbb{Z}$ yazalım. $n$, 2'nin bir kuvveti olsun.

::: definition def:pqcs-ring ($R_q$ halkası)
$R_q$ halkası, $\mathbb{Z}_q[X]$ polinom halkasının $X^n + 1$ ile üretilen ideale göre şu bölüm halkasıdır (@def:rquo-quotient-ring):
$$ R_q = \mathbb{Z}_q[X] / (X^n + 1) $$
Aynı biçimde $R = \mathbb{Z}[X]/(X^n + 1)$ olur.
:::

$X^n + 1$ monik olduğundan ona kalanlı bölme her katsayı halkası üzerinde yapılabilir. Demek ki $R_q$'daki her sınıfın, derecesi $n$'den küçük olan tek bir $a = a_0 + a_1 X + \dots + a_{n-1} X^{n-1}$ temsilcisi vardır. $a$'yı $(a_0, \dots, a_{n-1}) \in \mathbb{Z}_q^n$ vektörüyle özdeşleştiririz. Toplam, vektörlerin toplamıdır. Çarpım için $R_q$'da $X^n = -1$ olduğunu kullanırız.

$a, b \in R_q$ ve $c = ab$ olsun. $\mathbb{Z}_q[X]$ içinde $\sum_{i,j} a_i b_j X^{i+j}$ çarpımının derecesi en çok $2n - 2$'dir. Bir $k \ge 0$ için $i + j = k + n$ olan bir terim $X^{k+n} = -X^k$ olur. Demek ki $0 \le k < n$ için şu geçerlidir:
$$ c_k = \sum_{i=0}^{k} a_i \, b_{k-i} \; - \sum_{i=k+1}^{n-1} a_i \, b_{n+k-i} . $$ {#eq:pqcs-negacyclic}
Birinci toplam $i + j = k$ olan ikilileri, ikincisi $i + j = n + k$ olan ikilileri içerir. Bu, bir çevrimsel evrişimin çarpımıdır, ama başa dönen her terimde bir eksi işareti vardır. Buna negaçevrimsel çarpım denir.

Kuralın bir matris olarak bir resmi vardır. $X$ ile çarpma $(a_0, \dots, a_{n-1})$ vektörünü $(-a_{n-1}, a_0, \dots, a_{n-2})$ vektörüne gönderir: her katsayı derecede bir yer yukarı çıkar ve en üstteki, bir eksi işaretiyle, 0 derecesine geri gelir. $ab = \sum_j b_j \, X^j a$ olduğundan $ab$'nin vektörü $M_a b$'dir; burada $n \times n$ boyutlu $M_a$ matrisinin $j$ sütunu $X^j a$'nın vektörüdür. $k$ satırı ve $j$ sütunundaki elemanı, $k \ge j$ ise $a_{k-j}$, $k < j$ ise $-a_{n+k-j}$'dir. @fig:pqcs-ring bunu $n = 4$ için gösterir.

::: figure fig:pqcs-ring {fig=c9-pqcs-ring width=0.8}
$n = 4$ için $R_q$'daki $c = ab$ çarpımı, bir matris ile bir sütunun çarpımı olarak. $j$ sütunu $X^j a$'nın katsayılarını tutar. Köşegenin üstündeki boyalı elemanlar başa dönmüş katsayılardır ve $X^4 = -1$ olduğundan her biri bir eksi işareti taşır.
:::

::: example ex:pqcs-ring-product ($\mathbb{Z}_{17}[X]/(X^4 + 1)$ içinde bir çarpım)
$n = 4$, $q = 17$, $a = 3 + 5X^3$ ve $b = 2X + X^2$ alın. $\mathbb{Z}[X]$ içinde şu geçerlidir:
$$ ab = 6X + 3X^2 + 10X^4 + 5X^5 . $$
Şimdi $X^4 = -1$ ve $X^5 = -X$'tir, bu yüzden 17 modülünde $ab = -10 + (6 - 5)X + 3X^2 = 7 + X + 3X^2$ olur. @eq:pqcs-negacyclic gereğince $c_0 = a_0 b_0 - (a_1 b_3 + a_2 b_2 + a_3 b_1) = 0 - (0 + 0 + 5 \cdot 2) = -10 \equiv 7$'dir; bu aynı değerdir.
:::

$M_a$ matrisinin $n^2$ elemanı vardır, ama onu ilk sütunu, yani $a$'nın $n$ katsayısı belirler. Onu saklamak, göndermek ya da bir tohumdan türetmek $n^2$ değil, $n$ sayıya mal olur. Onunla bir çarpım, @eq:pqcs-negacyclic ile $\mathbb{Z}_q$'da $n^2$ çarpıma mal olur ve @sec:pqcs-ntt bunu yaklaşık $n \log_2 n$'ye indirir. Yapının nedeni bu tasarruftur.

## Neden $X^n + 1$

$X^n + 1$ polinomu keyfî bir seçim değildir. $n$, 2'nin bir kuvveti olduğunda bu bir siklotomik polinomdur.

$n = 2^m$ olsun. Bir $z$ karmaşık sayısı ancak ve ancak $z^n = -1$ ise $X^n + 1$'in bir köküdür. O zaman $z^{2n} = 1$ ve $z^n \ne 1$'dir, bu yüzden $z$'nin mertebesi $2n = 2^{m+1}$'i böler, ama $n = 2^m$'yi bölmez. Böyle tek bölen $2^{m+1}$'in kendisidir. Demek ki $X^n + 1$'in kökleri tam olarak, mertebesi $2n$ olan $n$ ilkel birim köktür ve bunların sayısı $\varphi(2n) = n$ olduğundan şu geçerlidir:
$$ X^n + 1 = \Phi_{2n} . $$
@thm:cycl-irreducible gereğince bu polinom $\mathbb{Q}$ üzerinde indirgenemezdir. Demek ki $\mathbb{Q}[X]/(X^n + 1)$, $\mathbb{Q}(\zeta_{2n})$'ye izomorf bir cisimdir. $R_q$ halkası $R$'nin $q$ modülüne indirgenmesidir.

$\mathbb{Z}_q$ üzerinde aynı polinom çarpanlara ayrılabilir. $q > 2$ bir asal ise $q \nmid 2n$ olur, $\Phi_{2n}$ polinomu $q$ modülünde @thm:cycl-mod-q ile betimlendiği gibi çarpanlara ayrılır ve @sec:pqcs-ntt bunu çarpmaları hızlandırmak için kullanır.

## Modül üzerinde hatalarla öğrenme

Bölüm 10, LWE'nin $A$ matrisini $\mathbb{Z}_q$'daki elemanlarla çekti. Şimdi elemanları $R_q$'nun elemanlarıdır, sır ve hatalar da öyledir. @def:latw-lwe tanımının kabullerini koruyoruz: vektörler satırdır ve $A$'nın her sütunu bir örnek verir.

$R$ üzerindeki bir dağılımdan çekilen bir elemanın katsayıları küçük tam sayılarsa o dağılıma küçük deriz. Standartlarda katsayılar bağımsızdır ve her birinin, $0$ çevresindeki kısa bir tam sayı aralığında sabit bir dağılımı vardır.

::: definition def:pqcs-module-lwe (Modül üzerinde hatalarla öğrenme)
$n$, 2'nin bir kuvveti, $q \ge 2$ ve $k, m \ge 1$ tam sayılar olsun; $\psi$, $R_q$ üzerinde bir dağılım, $\chi$ de $R$ üzerinde küçük bir dağılım olsun. $A \in R_q^{k \times m}$'yi düzgün dağılımla, $s \in R_q^{k}$'yi $\psi$'den bağımsız elemanlarla ve $e \in R^m$'yi $\chi$'den bağımsız elemanlarla çekin. Şunu koyun:
$$ b = sA + e \bmod q . $$ {#eq:pqcs-mlwe}
**Modül üzerinde hatalarla öğrenme** (module learning with errors) arama probleminde, $\mathrm{MLWE}_{n, k, q, \psi, \chi, m}$, girdi $(A, b)$'dir ve görev $s$'yi bulmaktır. Karar probleminde girdi, her biri $\frac12$ olasılıkla, ya $(A, b)$ ya da $u \in R_q^m$ düzgün dağılımlı olmak üzere $(A, u)$'dur ve görev hangisi olduğunu söylemektir. Bir $\mathcal{D}$ algoritmasının karar problemindeki avantajı $\lvert \Pr[\mathcal{D}(A, b) = 1] - \Pr[\mathcal{D}(A, u) = 1] \rvert$'dir.
:::

$b$'nin $j$ elemanı $b_j = \sum_{i=1}^{k} s_i a_{ij} + e_j$'dir; bu, $R_q$ üzerinde yaklaşık bir doğrusal denklemdir. $\psi$, $R_q$ üzerindeki düzgün dağılım olduğunda sır, @def:latw-lwe tanımındaki gibi düzgün dağılımlıdır. $\psi = \chi$ olduğunda sır, @prop:latw-normal-form önermesinin normal biçimindeki gibi küçüktür. O önermenin ispatı, $A$'nın ilk $k$ sütunu $R_q$ üzerinde tersinir bir matris oluşturduğunda $R_q$ üzerinde değişmeden geçerlidir. Standartlar küçük sırlar kullanır. Kısaca modül LWE yazarız.

İki durum eski problemlerdir. $k = 1$ için modül halkanın kendisidir ve problem, halkalar üzerinde hatalarla öğrenmedir: Lyubashevsky, Peikert ve Regev'in halka LWE problemi [@lpr2013]. $n = 1$ için halka $\mathbb{Z}_q[X]/(X + 1) \cong \mathbb{Z}_q$'dur ve problem, $k$ boyutunda @def:latw-lwe tanımındaki LWE'dir.

Genel olarak bir modül LWE örneği, örüntülü bir yalın LWE örneğidir. Yukarıdaki matris resmi gereğince $s_i a_{ij}$'nin vektörü $s_i M_{a_{ij}}^{\mathsf T}$ satırıdır; burada $s_i$'yi, onun $n$ katsayısının satırı için de yazıyoruz. Öyleyse $\bar A$, $(i, j)$ yerindeki bloğu $M_{a_{ij}}^{\mathsf T}$ olan $kn \times mn$ boyutlu matris olsun. O zaman $s$, $b$ ve $e$'nin katsayı satırları şunu sağlar:
$$ \bar b = \bar s \bar A + \bar e \bmod q , $$
bu, $kn$ boyutunda ve $mn$ örnekle @eq:latw-lwe denklemidir. $\bar A$ matrisinin $kmn^2$ elemanı vardır, ama onu $kmn$ sayı belirler. LWE'ye karşı her saldırı ona da uygulanır, @prop:latw-primal önermesinin kafesi de öyle.

## En kötü durumdan zorluk

Langlois ve Stehlé, @thm:latw-regev-worst-case teoreminin LWE için söylediğini modül LWE için ispatladılar [@langloisstehle2015]. En kötü durum artık modül yapısı olan bir kafestir. Rankı $k$ olan bir modül kafesi, $K = \mathbb{Q}[X]/(X^n + 1)$ olmak üzere, $K^k$'nin bir alt modülünün, kaynağın sabitlediği bir $\mathbb{R}^{kn}$ gömmesi altındaki görüntüsüdür. Boyutu $N = kn$'dir.

::: proposition prop:pqcs-module-worst-case (Langlois ve Stehlé)
$n$, 2'nin bir kuvveti, $k \ge 1$ ve $N = kn$ olsun; $\alpha \in (0, 1)$ ve çarpanları bilinen bir $q \ge 2$ tam sayısı $\alpha q > 2\sqrt{k} \, \omega(\sqrt{\log n})$ koşulunu sağlasın.

(a) Verimli bir algoritmanın, $q$ modülüyle ve genişliği en çok $\alpha q$ olan normal hatalarla, rankı $k$ olan arama modül LWE'yi çözdüğünü varsayalım. O zaman verimli bir kuantum algoritması, rankı $k$ olan her $L$ modül kafesinde şunu yapar. $\gamma = \tilde O(k \sqrt n / \alpha)$ ve ihmal edilebilir bir $\varepsilon$ ile, $L$'nin, uzunluğu en çok $\gamma \, \eta_\varepsilon(L)$ olan $N$ bağımsız vektörünü bulur.

(b) Ayrıca $q$, $q \le \mathrm{poly}(N)$ ve $q \equiv 1 \pmod{2n}$ olan bir asal ise karar problemi için verimli bir algoritma, arama problemi için de bir tane verir.
:::

Burada $\omega(\sqrt{\log n})$, $\sqrt{\log n}$'den daha hızlı büyüyen sabit bir fonksiyondur, $\tilde O$, Kısım 10.8'in gösterimidir ve $\eta_\varepsilon$, @def:latw-smoothing tanımındaki düzleştirme parametresidir. (a)'daki problem, $\lambda_N(L)$'nin yerinde $\eta_\varepsilon(L)$ bulunan bir $\mathrm{SIVP}_\gamma$ biçimidir. Önermeyi ispatlamıyoruz. Bu, kaynağın Teorem 4.7'sidir ve ispatı, bütün kafeslerin yerine modül kafesleriyle Kısım 10.8'in planını izler [@langloisstehle2015, Teorem 4.7]. Kaynakta hatalar, genişlikleri koordinattan koordinata farklı olabilen sürekli normal dağılımlardır ve sır, halkanın ölçeklenmiş bir $\frac1n R$ kopyasındadır [@lpr2013]. $k = N$ ve $n = 1$ için çarpan $\gamma = \tilde O(N/\alpha)$'dır; bu, @thm:latw-regev-worst-case teoremindeki çarpandır.

Önerme standartların parametrelerini kapsamaz. Hataları normal değildir ve $q = 3329$, $512$ modülünde $1$ değildir, bu yüzden (b) ona ifade edildiği biçimiyle uygulanmaz. Kaynağın Teorem 4.8'i, hataların genişliğinde bir bedelle, başka modüllere geçer. Regev teoreminde olduğu gibi (@pit:latw-reduction-parameters), önerme problemin seçimini destekler, içindeki sayıları değil. ML-KEM'in tasarımcıları onun güvenliğini, boyutu $kn$ olan yalın LWE'nin güvenliği olarak tahmin eder. Onların sözleriyle, “Kyber'in dayandığı MLWE problemine karşı bilinen en iyi saldırılar kafesteki yapıyı kullanmaz” [@kyberspec2021, Kısım 5.1].

## Yapı neyi azaltır

$q = 3329$ ile, ML-KEM-768'in $kn = 3 \cdot 256 = 768$ boyutunda baytları sayalım. $q < 2^{12}$ olduğundan $q$ modülünde bir sayı 12 bit tutar.

@def:latw-regev tanımındaki Regev şemasını $n = 768$ ile alın ve $m$, @eq:latw-leftover içindeki $\delta$'yı en çok $2^{-128}$ yapan en küçük örnek sayısı olsun. Bu $m = 9252$'dir. Açık anahtarda $(n + 1)m = 7\,114\,788$ sayı, yani $10\,672\,182$ bayt vardır. Mesajın her biti $n + 1$ sayılık bir şifreli metne mal olur. @exr:latw-many-bits içindeki gibi 256 sırdan oluşan bir matrisle, artık sınırı $m = 12\,236$ gerektirir ve anahtar $18\,794\,496$ bayta büyür, 256 bitin şifreli metni ise $1536$ bayta küçülür. $A$, 32 baytlık bir tohumdan gelse bile $B$'nin satırları $4\,698\,624$ bayt tutar.

ML-KEM-768, $k = 3$ ve $n = 256$ ile çalışır. $A$ matrisinin $R_q$'da 9 elemanı vardır, bu yüzden $\bar A$'nın $768^2 = 589\,824$ elemanının yerini $2304$ sayı tutar; aradaki çarpan $n = 256$'dır. Matris 32 baytlık bir tohumdan gelir. Anahtarın kalanı $R_q^3$'te bir vektör, yani $768$ sayıdır. @sec:pqcs-ml-kem kısmının saydığı gibi anahtar $1184$ bayt, 256 bitin bir şifreli metni $1088$ bayttır.

| Boyutu 768 olan şema, $q = 3329$ | Açık anahtar (bayt) | 256 bitin şifreli metni (bayt) |
|---|---|---|
| Regev, şifreli metin başına bir bit, $m = 9252$ | 10 672 182 | 295 296 |
| 256 sırla Regev, $m = 12\,236$ | 18 794 496 | 1536 |
| ML-KEM-768 | 1184 | 1088 |

ML-KEM'in şeması Regev'in şemasının harfi harfine aynısı değildir. Artık sınırına ihtiyaç duymaz, bu yüzden $m$, $(n + 1)\log_2 q$ dolayında değil, $k$'dir; ayrıca şifreli metni yuvarlar. Bu değişiklikleri @sec:pqcs-ml-kem verir.

::: check chk:pqcs-module-lwe
1. $\mathbb{Z}_{17}[X]/(X^4 + 1)$ içinde $X^3 \cdot (1 + X)$'i hesaplayın.
2. $a = 1 + 2X$ ve $n = 4$ için $M_a$ matrisini yazın.
3. $X^8 + 1$'in $\mathbb{C}$ içindeki köklerinin, mertebesi 16 olan ilkel birim kökler olduğunu gösterin.
4. $k = 2$ ve $n = 4$ olsun. $m = 2$ ile @def:pqcs-module-lwe tanımındaki $A$ matrisini $q$ modülünde kaç sayı belirler ve aynı örneğin yalın LWE olarak $\bar A$ matrisinin kaç elemanı vardır?
:::
