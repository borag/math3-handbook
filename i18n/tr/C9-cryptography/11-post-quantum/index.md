---
title: Kuantum sonrası standartlar
source: content/C9-cryptography/11-post-quantum/index.md
source_hash: "394d2844"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bugün şifreli trafiğinizi kaydeden bir saldırgan onu yirmi yıl saklayabilir. O zamana kadar büyük bir kuantum bilgisayar yapılırsa Shor algoritması bir RSA modülünün çarpanlarını ve Bölüm 6 ile 7'nin ayrık logaritmalarını bulur ve eski trafik açılır. Demek ki bir anahtar değişimi o makineye şimdiden, kimse onu yapmadan önce, yapılacağı kesin olmasa da direnmelidir. NIST bu amaçla Ağustos 2024'te üç standart yayımladı: FIPS 203, 204 ve 205 [@fips203; @fips204; @fips205].

::: figure fig:pqcs-timeline {fig=c9-pqcs-timeline width=1.0}
NIST'in kuantum sonrası standartlar için yürüttüğü süreç ve her turdaki şema sayısı (3. turda 7 finalist ve 8 yedek vardı). Ağustos 2024 standartlarına kadar olan tarihler projenin zaman çizelgesinden [@nistpqctimeline2026], başvuru sayısı [@nistir8240] kaynağından alınmıştır. HQC'nin seçilmesi [@nisthqc2025], ek imzaların üçüncü turu [@nistir8610], eski şemaların 2035'e kadar kaldırılması planı [@nistpqc2026] kaynağından alınmıştır. Bütün sayfalar 25 Aralık 2026'da okunmuştur.
:::

Bu bölüm, bu standartların kullandığı matematiği inceler. Anahtarları bir polinom halkasında yaşar ve hızlı bir dönüşüm bu halkada çarpma yapar. Genel bir dönüşüm, seçilmiş açık metinler altında güvenli bir şemayı, seçilmiş şifreli metinler altında güvenli bir anahtar kapsüllemeye çevirir. Durup yeniden başlayan bir imzalayan anahtarını gizler. Bölüm 8'in zincirlerinden ve ağaçlarından, yalnızca bir özet fonksiyonuna dayanan bir imza doğar. Bölüm, standartların Aralık 2026'daki durumuyla ve kodlarla kurulan bir bağlantıyla biter.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- anahtarların neden büyük bir kuantum bilgisayar ortaya çıkmadan önce değiştiğini söylemek ve üç standardı tarihleriyle adlandırmak;
- $\mathbb{Z}_q[X]/(X^n + 1)$ halkasında, başa dönüşteki işaretle birlikte, hesap yapmak;
- modül LWE'yi ifade etmek ve onu örüntülü bir LWE örneği olarak yazmak;
- halkada sayı teorik dönüşümle çarpmak ve $X^{256} + 1$'in 3329 modülünde derecesi 2 olan 128 çarpana ayrıldığını ispatlamak;
- ML-KEM'in içindeki şemayı ifade etmek, şifreyi doğru çözdüğünü ve seçilmiş açık metinler altında güvenli olduğunu ispatlamak ve anahtarlarının ve şifreli metinlerinin baytlarını saymak;
- Fujisaki-Okamoto dönüşümünün güvenliğini rastgele kâhin modelinde, kesin kaybıyla ispatlamak ve ikinci şifrelemesi olmayan bir şemaya saldırıyı göstermek;
- reddetmenin, bir imza cevabının dağılımını anahtardan bağımsız kıldığını ispatlamak;
- ML-DSA'nın ortalama deneme sayısını ve anahtarlarıyla imzalarının boyutlarını parametrelerden türetmek;
- her SLH-DSA imzasının boyutunu parametrelerinden hesaplamak;
- bir standardın durumunu, tarihiyle birlikte, NIST'ten okumak.

## Ön koşullar

A4'ten [[quotient-ring|bölüm halkası]] (@def:rquo-quotient-ring) gerekir. A5'ten siklotomik polinomlar gerekir: bunlar $\mathbb{Q}$ üzerinde indirgenemezdir (@thm:cycl-irreducible) ve bir asal modülünde, asalın mertebesine göre çarpanlara ayrılır (@thm:cycl-mod-q). A2'den Fourier tabanı (@prop:cip-dft-unitary), P1'den reddetme örneklemesi (@thm:rejection-correct) gerekir. Bölüm 10'dan hatalarla öğrenme, SIS problemi ve güvenlik ispatıyla birlikte Regev'in şeması (@def:latw-lwe, @def:latw-sis, @def:latw-regev, @thm:latw-regev-secure) gerekir. Bu ciltten ayrıca Bölüm 1'in oyunlar arasında geçişi (@lem:secd-difference) ile seçilmiş açık metinler ve seçilmiş şifreli metinler altında güvenlik (@def:symc-cpa, @def:symc-cca) gerekir. Rastgele kâhin modeli (@def:hmsg-random-oracle), açık anahtarlı şifreleme ve anahtar kapsülleme (@def:rsac-public-key-encryption, @def:rsac-kem) ve ElGamal şifrelemesi (@def:dlgc-elgamal) gerekir. Bölüm 8'den Lamport ve Winternitz anahtarları, Merkle ağaçları ve Schnorr'un kimlik doğrulaması (@def:dsig-lamport, @alg:dsig-winternitz, @thm:dsig-merkle-many, @def:dsig-schnorr) gerekir.
