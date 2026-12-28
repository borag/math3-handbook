---
title: Diffie-Hellman ve ayrık logaritmalar
source: content/C9-cryptography/06-discrete-logarithms/index.md
source_hash: "ac2d95f1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Alice ve Bob, herkesin duyabildiği bir hat üzerinden konuşuyor. Alice $4^{123} \bmod 2039 = 572$ gönderir, Bob $4^{456} \bmod 2039 = 1777$ gönderir ve ikisi de aynı $348$ sayısını hesaplar. Dinleyen biri $572$ ve $1777$ sayılarını görür, $348$ sayısını görmez. T1 bu değişimi kuvvetler hakkında bir olgu olarak öğretti. Ama bu değişimde tam olarak güvenli olan nedir? Dinleyen, $348$ sayısını bulamamalıdır ve bu, ancak üsleri bulmak zorsa zor bir problemdir. Mesajları yalnızca okumakla kalmayıp değiştirebilen biri çok daha fazlasını elde eder. @fig:dlgc-middle, bir anahtarı Alice ile, başka bir anahtarı Bob ile paylaşan bir saldırganı gösterir; Alice de Bob da hiçbir aksaklık görmez.

::: figure fig:dlgc-middle {fig=c9-dlgc-middle width=1.0}
@sec:dlgc-opening kısmındaki değişim, taraflar arasında bir saldırgan varken, 2039 modülündeki kareler grubunda ve $g = 4$ ile. Alice $4^{123} = 572$, Bob $4^{456} = 1777$ gönderir. Saldırgan iki değeri de alıkoyar ve her tarafa $4^{789} = 1332$ gönderir. Alice 386 anahtarını, Bob 360 anahtarını hesaplar; saldırgan ikisini de hesaplar. Alice ve Bob, 348 anahtarını paylaştıklarına inanır.
:::

Bu bölüm, değişimi kesin olarak ifade edilmiş üç probleme dönüştürür ve bunların üzerine şifreleme kurar. Karar probleminin ortalamada, en kötü durumdaki kadar zor olduğunu ispatlar. ElGamal şifrelemesinin ancak ve ancak bu problem zor ise güvenli olduğunu ve Cramer ve Shoup'un bir şemasının, şifre çözme kâhini olan bir saldırgana direndiğini ispatlar. Sonra saldırılara döner. Yalnızca grup işlemini kullanan bir algoritma, asal $q$ mertebeli bir grupta yaklaşık $\sqrt{q}$ işlem gerektirir; rho yöntemi ve kangurular bu sınıra ulaşır. İndis hesabı $(\mathbb{Z}/p\mathbb{Z})^\times$ içinde daha iyisini yapar ve o grupların eliptik eğrilerden çok daha büyük sayılar gerektirmesinin nedeni budur. Bir kuantum bilgisayar bu logaritmaların hepsini bulurdu.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir Diffie-Hellman değişimini hesaplamak ve taraflar arasındaki bir saldırganın her biriyle nasıl bir anahtar paylaştığını göstermek;
- ayrık logaritma problemini, hesaplamalı Diffie-Hellman problemini ve karar Diffie-Hellman problemini ifade etmek, bunları indirgemelerle sıralamak ve karar probleminin $(\mathbb{Z}/p\mathbb{Z})^\times$ grubunun tamamında kolay olduğunu göstermek;
- grup elemanlarından oluşan bir üçlüyü rastgeleleştirmek ve ortalamada çalışan bir ayırt ediciyi her girdide çalışan bir ayırt ediciye dönüştürmek;
- ElGamal ile şifrelemek ve şifreyi çözmek, seçilmiş açık metinler altındaki güvenliğini karar varsayımından ispatlamak ve bir şifreli metni başka bir metnin şifreli metnine dönüştürmek;
- Cramer ve Shoup şemasının şifre çözme sorgularına neden direndiğini açıklamak ve ispatındaki oyunları izlemek;
- bebek adım-dev adım, rho ve kanguru yöntemlerini çalıştırmak ve her genel algoritmanın yaklaşık $\sqrt{q}$ grup işlemi gerektirdiğini ispatlamak;
- küçük bir çarpan tabanıyla, indis hesabı kullanarak bir asal modülündeki logaritmaları bulmak ve ortak kullanılan bir asalın neden tehlikeli olduğunu söylemek;
- ayrık logaritmanın periyot kafesini betimlemek ve bir kuantum bilgisayarın neyi değiştireceğini söylemek.

## Ön koşullar

T1'den bir sayının bir [[primitive-root|ilkel köke]] göre [[discrete-logarithm|indeksi]] (@def:ord-index, @def:ord-primitive-root, @thm:ord-primitive-p), [[legendre-symbol|Legendre sembolü]] (@def:qres-legendre) ve Euler ölçütü (@thm:qres-euler-criterion), bebek adım-dev adım yöntemi (@alg:ord-bsgs), rho yöntemi (@alg:prt-pollard-rho) ve [[diffie-hellman|Diffie-Hellman anahtar değişimi]] gerekir. T4'ten bir eğri üzerindeki ayrık logaritma (@def:eccr-dlp), rho yönteminin sınırı (@thm:eccr-rho-bound) ve Pohlig ile Hellman'ın yöntemi (@prop:eccr-pohlig-hellman) gerekir. A3'ten [[cyclic-group|devirli gruplar]] (@def:cos-cyclic) ve Lagrange teoremi (@thm:cos-lagrange, @cor:cos-prime-order) gerekir. P1'den Hoeffding eşitsizliği (@thm:hoeffding) gerekir. Bu ciltten oyunlar ve indirgemeler (@def:secd-game, @lem:secd-difference, @def:secd-reduction) ile seçilmiş açık metinler altında ve seçilmiş şifreli metinler altında güvenlik (@def:symc-cpa, @def:symc-cca) gerekir. Ayrıca çakışma direnci (@def:hmsg-collision-resistant), rastgele kâhin modeli (@def:hmsg-random-oracle) ve güvenlik oyunuyla birlikte açık anahtarlı şifreleme (@def:rsac-public-key-encryption, @def:rsac-pke-security) gerekir.

Bu bölümde $p$ bir asaldır, $\mathbb{G}$ üreteci $g$ olan, asal $q$ mertebeli devirli bir gruptur ve grup işlemini çarpım olarak yazarız. Örnek grup, $P = 2039 = 2 \cdot 1019 + 1$ modülündeki kareler grubudur; burada üreteç, mertebesi $q = 1019$ olan $g = 4$'tür.
