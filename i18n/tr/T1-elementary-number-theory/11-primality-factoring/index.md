---
title: Asallık testleri ve çarpanlara ayırma
source: content/T1-elementary-number-theory/11-primality-factoring/index.md
source_hash: "f268dfa0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$n = 561$ asal mı? $n - 1 = 560 = 2^4 \cdot 35$ yazın ve $2^{35} \bmod 561 = 263$ hesaplayın. Dört kez kare almak $166$, $67$, $1$ ve $1$ verir. @fig:prt-opening içindeki resim bu zinciri gösteriyor. $67^2 \equiv 1$ ama $67 \not\equiv \pm 1 \pmod{561}$ olduğu için $67^2 - 1 = 66 \cdot 68$ sayısı 561'in katıdır, oysa iki çarpanın hiçbiri 561'in katı değildir. Bu yüzden $\gcd(66, 561) = 33$ ve $\gcd(68, 561) = 17$ has çarpanlardır. Asal bir $n$ 1'in böyle bir karekökünü hiçbir zaman göstermez. Demek ki 561 bileşiktir, oysa $2^{560} \equiv 1 \pmod{561}$ olduğundan Fermat testini geçer.

::: figure fig:prt-opening {fig=t1-prt-opening width=0.95}
$a = 2$ için $a^d, a^{2d}, \dots, a^{2^s d} \bmod n$ zinciri. Burada $n - 1 = 2^s d$ ve $d$ tek sayıdır. Carmichael sayısı $561$ için zincir $263, 166, 67, 1, 1$ olur: 67 terimi kare alınınca 1 verir ama $\pm 1$ değildir, bu yüzden 561 bileşiktir. Asal $577$ için $512, 186, 553, 576, 1, 1, 1$ zinciri, ilk 1'den önce $-1 = 576$ değerine rastlar.
:::

Bu bölüm yüzlerce basamaklı sayıların asallığını test eder ve onları çarpanlarına ayırmaya çalışır. $n$ modülünde kuvvet kullanan testler hızlıdır. Bileşik bir sayı bu testleri hemen hemen her zaman geçemez, ama testi geçmek bir ispat değildir. Bölüm ayrıca, $n - 1$ ya da $n + 1$ sayısının çarpanlara ayrılışı bilindiğinde asallığı ispatlayan testleri de verir. Çarpanlara ayırma çok daha zordur. En iyi yöntemler testlerden çok daha yavaştır ve RSA bu farka dayanır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir modüler kuvvetin basamak işlemlerini saymak ve büyük $n$ için deneme bölmesinin neden işe yaramadığını açıklamak;
- Fermat, Solovay-Strassen ve Miller-Rabin testlerini uygulamak ve yalan söyleyen tabanların payını sınırlamak;
- Carmichael sayılarını Korselt ölçütüyle tanımak;
- asallığı Lucas testi, Pocklington testi, Pépin testi ve Lucas-Lehmer testi ile ispatlamak;
- sayıları Fermat yöntemiyle ve Pollard'ın $p - 1$ ve rho yöntemleriyle çarpanlarına ayırmak;
- RSA anahtarları üretmek, Çin kalan teoremiyle şifre çözmek ve RSA'ya yönelik saldırıları adlandırmak.

## Ön koşullar

F1'den Fermat'nın küçük teoremi (@thm:fermat-little), karşıtıyla ilgili uyarı (@pit:pc-fermat-converse) ve RSA (@prop:pc-rsa-correct) gerekir. Bu ciltten Çin kalan dönüşümü (@thm:zn-crt-map) ve ardışık kare almanın maliyeti (@prop:zn-power-cost) gerekir. Ayrıca bir tersinir elemanın mertebesi ve ilkel kökler (@def:ord-order, @prop:ord-test, @thm:ord-which-n), Carmichael fonksiyonu (@def:ord-carmichael), Euler ölçütü (@thm:qres-euler-criterion) ve Jacobi sembolü (@def:rcp-jacobi) gerekir.
