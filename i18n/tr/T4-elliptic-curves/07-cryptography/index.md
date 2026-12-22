---
title: Eliptik eğri kriptografisi ve Lenstra'nın çarpanlara ayırma algoritması
source: content/T4-elliptic-curves/07-cryptography/index.md
source_hash: "56ba5a01"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbb{F}_{101}$ üzerinde $y^2 = x^3 + x + 1$ eğrisinin $G = (8, 4)$ noktasını alın ve onu kendisiyle tekrar tekrar toplayın. $2G = (91, 1)$, $3G = (89, 33)$, $4G = (21, 30)$ katları, gözle görülür bir örüntü olmadan ızgara üzerinde sıçrar (@fig:eccr-opening). Yedi grup işlemi $G$'yi $66G = (32, 28)$ noktasına götürür. $(32, 28)$ noktasından 66 sayısına geri dönmek için bir arama gerekir gibi görünür.

::: figure fig:eccr-opening {fig=t4-eccr-opening width=0.95}
$\mathbb{F}_{101}$ üzerinde $y^2 = x^3 + x + 1$ eğrisinin 104 afin noktası ve $G = (8, 4)$ noktasının ilk on katı $G, 2G, \dots, 10G$. Katlar sırayla birleştirilmiş ve numaralanmıştır. $G$ noktasının mertebesi 105'tir, bu yüzden katları $O$ dâhil grubun 105 noktasının hepsini dolaşır.
:::

Hızlı bir ileri yön ile yavaş bir geri yön arasındaki bu fark, eliptik eğri kriptografisinin temelidir. İki kişi açık bir ortamda gizli bir nokta üzerinde anlaşabilir ve bir kişi, herkesin doğrulayabileceği bir iletiyi imzalayabilir. $E(\mathbb{F}_p)$ grupları bunu 256 bitlik anahtarlarla yapar. RSA için 3072 bit gerekir.

Aynı grup işleminin ikinci bir kullanımı vardır. Bileşik bir $n$ modülünde hesaplanan işlem, ancak ve ancak $n$'nin bir çarpanına rastlarsa bozulur. Lenstra bu bozulmayı bir çarpanlara ayırma yöntemine dönüştürdü. Yöntemin hızı $n$'nin en küçük asal çarpanına bağlıdır. Üçüncü kullanım ters yönde çalışır: mertebesi büyük bir asal olan bir noktası bulunan bir eğri, bir sayının asal olduğunu ispatlar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir eğri üzerinde ayrık logaritma problemini ifade etmek ve küçük bir cisim üzerindeki bir eğride Diffie-Hellman değişimini elle yürütmek;
- $nP$ noktasını yaklaşık $2 \log_2 n$ grup işlemiyle, ikiye katla ve topla yöntemiyle ya da Montgomery merdiveniyle, ayrıca Jacobi koordinatlarında ters alma olmadan hesaplamak;
- küçük ayrık logaritmaları bebek adımları ve dev adımlarla, rho yöntemiyle ve Pohlig-Hellman yöntemiyle çözmek ve anahtar boyutlarını açıklamak;
- bir sayıyı Lenstra yöntemiyle çarpanlarına ayırmak ve çarpanın neden ortaya çıktığını açıklamak;
- eliptik eğrilerden oluşan bir asallık sertifikasını kontrol etmek;
- ECDSA ile imzalamak ve doğrulamak, aynı nonce ile yapılmış iki imzadan gizli anahtarı bulmak.

## Ön koşullar

Bölüm 2'den grup işlemini (@def:glaw-group, @thm:glaw-group-law), formüllerini (@prop:glaw-formulas) ve @prop:glaw-f5-cyclic içindeki $E(\mathbb{F}_5)$ grubunu bilmeniz gerekir. Bölüm 6'dan Hasse sınırını (@thm:ecff-hasse), $E(\mathbb{F}_p)$ grubunun yapısını (@thm:ecff-structure) ve noktaların mertebelerinin bebek adımları ve dev adımlarla bulunmasını (@alg:ecff-order) bilmeniz gerekir. T1'den [[modular-exponentiation|ardışık kare alma]] (@alg:zn-power-mod, @prop:zn-power-cost), [[diffie-hellman|Diffie-Hellman değişimi]], [[baby-step-giant-step|bebek adımları ve dev adımlar]] (@alg:ord-bsgs), Pollard'ın $p - 1$ ve rho yöntemlerini (@prop:prt-pollard-p-1, @prop:prt-rho-birthday) ve Pocklington testini (@thm:prt-pocklington) bilmeniz gerekir. F1'den [[rsa|RSA]] yöntemini (@prop:pc-rsa-correct) bilmeniz gerekir.
