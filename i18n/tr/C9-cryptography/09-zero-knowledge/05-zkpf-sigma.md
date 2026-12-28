---
title: Üç hamle
source: content/C9-cryptography/09-zero-knowledge/05-zkpf-sigma.md
source_hash: "de436dbe"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım 8.4'teki Schnorr protokolünün üç hamlesi vardır: bir taahhüt, bir meydan okuma ve bir cevap. Bu kısım bu biçime bir ad verir, tek bir taahhüde verilen iki cevabın onu bir bilgi ispatı yaptığını ispatlar ve böyle iki protokolü, iki önermeden birinin ispatında birleştirir.

## Sigma protokolleri

$R$, $(x, w)$ ikilileri $\lvert x \rvert$ cinsinden polinom zamanda kontrol edilebilen bir bağıntı olsun. $x$'e önerme, $w$'ye onun bir tanığı deriz.

::: definition def:zkpf-sigma (Sigma protokolü)
Sonlu bir $\mathcal{C}$ meydan okuma kümesiyle $R$ için bir **Sigma protokolü** (Sigma protocol), $(x, w)$ alan bir $\mathcal{P}$ ispatlayıcısı ile $x$ alan bir $\mathcal{V}$ doğrulayıcısından oluşan bir verimli algoritma çiftidir. Bir çalıştırma üç hamleden oluşur.

1. $\mathcal{P}$ rastgele seçimler yapar ve bir $a$ ilk mesajı gönderir.
2. $\mathcal{V}$, $\mathcal{C}$'den düzgün dağılımla çekilen bir $e$ meydan okuması gönderir.
3. $\mathcal{P}$ bir $z$ cevabı gönderir.

Ardından $\mathcal{V}$, $(x, a, e, z)$'nin deterministik bir kontrolüyle kabul eder ya da reddeder. $(a, e, z)$ üçlüsü bir konuşma kaydıdır ve kontrol başarılı olursa kabul edilen bir kayıttır. Protokolün üç özelliği vardır.

1. Tamlık: $(x, w) \in R$ için her dürüst çalıştırma kabul edilir.
2. Özel sağlamlık: verimli bir $\mathcal{E}$ algoritması, $x$'i ve $e \ne e'$ olan, kabul edilen iki $(a, e, z)$ ve $(a, e', z')$ konuşma kaydını alır ve $(x, w) \in R$ olan bir $w$ döndürür.
3. Dürüst doğrulayıcı için özel sıfır bilgi: verimli bir $\mathcal{S}$ algoritması $x$ ve $e \in \mathcal{C}$ alır ve $(a, z)$ döndürür. Her $(x, w) \in R$ ve her $e \in \mathcal{C}$ için $(a, e, z)$ üçlüsünün dağılımı, meydan okuması $e$ olan dürüst bir çalıştırmanın dağılımıdır. Diğer her $x$ ve her $e$ için de üçlü yine kabul edilir.
:::

Ad, bir çalıştırmanın, $\Sigma$ harfi gibi zikzak çizen üç okundan gelir. Model Schnorr'un protokolüdür (@def:dsig-identification). Önerme, $g$ üreteçli ve mertebesi bir $q$ asalı olan bir grupta $x = y$'dir ve tanık $y = g^w$ olan bir $w$'dir. İspatlayıcı düzgün dağılımlı bir $k$ için $a = g^k$ gönderir ve $z = k + e w \bmod q$ cevabını verir. Kontrol, @eq:dsig-schnorr-check içindeki gibi $g^z = a \, y^e$'dir. Özel sağlamlık @eq:dsig-extract eşitliğidir: $g^z y^{-e} = g^{z'} y^{-e'}$'nden $w = (z - z')(e - e')^{-1} \bmod q$ elde ederiz. Simülatör için, @eq:dsig-simulate içindeki gibi, düzgün dağılımlı bir $z$ çekin ve $a = g^z y^{-e}$ alın. Kısım 8.4, o zaman $(a, e, z)$'nin dağılımının dürüst bir çalıştırmanın dağılımı olduğunu ispatlar.

::: example ex:zkpf-schnorr-simulated (Simüle edilmiş bir konuşma kaydı)
$P = 2039$, $q = 1019$, $g = 4$ olan örnek grubu ve @ex:dsig-two-runs içindeki $y = 4^{123} \bmod 2039 = 572$ anahtarını alın. Simülatör $e = 5$ alır, $z = 500$ çeker ve $a = 4^{500} \cdot 572^{-5} \bmod 2039 = 1626$ hesaplar. Kontrol sağlanır: $4^{500} \bmod 2039 = 277$ ve $1626 \cdot 572^5 \bmod 2039 = 277$.

Dürüst bir ispatlayıcı, nonce'u $k = \log_4 1626 = 904$ olduğunda aynı konuşma kaydını gönderir, çünkü $904 + 5 \cdot 123 = 1519 \equiv 500 \pmod{1019}$ olur. Her $z$ bu biçimde tek bir nonce'a karşılık gelir. Demek ki simülatör ve dürüst ispatlayıcı her $(a, 5, z)$ konuşma kaydına $1/1019$ olasılığını verir.
:::

Üçüncü özellik yalnızca, $e$'yi $a$'dan bağımsız olarak çeken dürüst doğrulayıcıdan söz eder. $e$'yi $a$'dan hesaplayan bir doğrulayıcıyı simüle etmek daha zordur. Kısım 9.2'nin yöntemi meydan okumayı tahmin eder ve bir tahmin yalnızca $1/\lvert\mathcal{C}\rvert$ olasılıkla doğrudur. $\mathcal{C} = \{0, 1\}$ ile tahmin yarı yarıya doğrudur ve Kısım 9.2'nin çizge izomorfizması ispatı bu türden bir Sigma protokolüdür. Kısım 9.6 zayıf noktadan yararlanır: $e$, $a$'nın bir özeti olduğunda doğrulayıcıya hiç gerek kalmaz.

## Bilgi ispatları

Sağlamlık, yanlış bir önermenin seyrek olarak kabul edildiğini söyler. Schnorr'un protokolü için bu hiçbir şey söylemez, çünkü gruptaki her $y$'nin bir logaritması vardır. İspatlayıcının iddiası daha güçlüdür: bir tanık bildiğini söyler. Bunu, doğrulayıcıyı ikna eden her ispatlayıcıdan tanığı çıkaran bir algoritmayla kesinleştiririz.

$\mathcal{P}^*$, süresi üzerinde hiçbir sınır olmayan herhangi bir ispatlayıcı olsun. $\rho$ rastgele seçimlerini sabit tutun. O zaman ilk mesajı $a$, $\rho$'nun; cevabı $z$ ise $\rho$ ve $e$'nin bir fonksiyonudur. Bir algoritma $\rho$'yu seçebiliyor, $a$'yı isteyebiliyor ve aynı $\rho$ ile kendi seçtiği her meydan okumanın cevabını isteyebiliyorsa $\mathcal{P}^*$'a geri sarmalı erişimi vardır. Böyle her çağrı bir adım sayılır.

::: definition def:zkpf-knowledge (Bilgi ispatı)
$(\mathcal{P}, \mathcal{V})$, $R$ için bir protokol ve $\kappa \in [0, 1)$ olsun. Aşağıdaki özelliği taşıyan bir $\mathcal{K}$ algoritması varsa protokole bilgi hatası $\kappa$ olan bir **bilgi ispatı** (proof of knowledge) denir. Her $\mathcal{P}^*$ ispatlayıcısı ve her $x$ için $\varepsilon$, $\mathcal{P}^*$'ın $x$ üzerinde $\mathcal{V}$'nin kabul etmesini sağlaması olasılığı olsun. $\varepsilon > \kappa$ ise, $\mathcal{P}^*$'a geri sarmalı erişimi olan $\mathcal{K}$, en az $(\varepsilon - \kappa)^2$ olasılıkla, $\lvert x \rvert$ cinsinden polinom zamanda, $(x, w) \in R$ olan bir $w$ döndürür. $\mathcal{K}$ algoritmasına **bilgi çıkarıcı** (knowledge extractor) denir.
:::

$x$'in tanığı yoksa çıkarıcı başarılı olamaz. Demek ki hiçbir ispatlayıcı $\kappa$'dan büyük olasılıkla geçmez ve bir bilgi ispatının sağlamlık hatası en çok $\kappa$'dır. $\delta$ olasılıkla başarılı olan bir çıkarıcı yeni rastgele seçimlerle yeniden çalıştırılabilir. Yaklaşık $1/\delta$ çalıştırmadan sonra $1/2$'den büyük olasılıkla başarılı olur.

::: theorem thm:zkpf-knowledge (Özel sağlamlık bilgi verir)
Meydan okuma kümesi $N$ elemanlı olan, $R$ için bir Sigma protokolü, bilgi hatası $1/N$ olan bir bilgi ispatıdır.
:::

::: proof
$\mathcal{K}$ çıkarıcısı, $\mathcal{P}^*$ için $\rho$ rastgele seçimlerini ve $\mathcal{C}$'den düzgün dağılımla ve bağımsız olarak iki $e, e'$ meydan okumasını çeker. $a$'yı, $e$'nin $z$ cevabını ve $e'$'nün $z'$ cevabını ister. $(a, e, z)$ ve $(a, e', z')$ konuşma kayıtlarının ikisi de kabul edilirse ve $e \ne e'$ ise $\mathcal{E}(x, (a, e, z), (a, e', z'))$ döndürür. Aksi hâlde “başarısız” döndürür. $\mathcal{P}^*$'a üç çağrı yapar, bu yüzden polinom zamanda çalışır. Başarısız olmadığında çıktısı, özel sağlamlık gereğince bir tanıktır.

Sabit $\rho$ rastgele seçimleri için $p(\rho)$, $e \in \mathcal{C}$ meydan okumalarından $\mathcal{P}^*$'ın konuşma kaydının kabul edildiği olanların oranı olsun. O zaman $\varepsilon = \mathbf{E}[p(\rho)]$ olur. $\rho$ verildiğinde $e$ ve $e'$ meydan okumaları bağımsızdır, bu yüzden iki konuşma kaydı da $p(\rho)^2$ olasılıkla kabul edilir. Kabul edilen bir konuşma kaydıyla birlikte $e = e'$ olması olayının $\rho$ verildiğindeki olasılığı $p(\rho)/N$'dir. Buradan şu çıkar:
$$ \Pr[\mathcal{K} \text{ başarılı olur}] = \mathbf{E}\Bigl[p(\rho)^2 - \frac{p(\rho)}{N}\Bigr] \ge \varepsilon^2 - \frac{\varepsilon}{N} , $$ {#eq:zkpf-rewind}
burada eşitsizlik adımı $\mathbf{E}[p(\rho)^2] \ge \mathbf{E}[p(\rho)]^2$'yi, yani konveks $t \mapsto t^2$ fonksiyonu için Jensen eşitsizliğini (@thm:jensen) kullanır. $\varepsilon \ge 1/N$ için şu sağlanır:
$$ \varepsilon^2 - \frac{\varepsilon}{N} - \Bigl(\varepsilon - \frac{1}{N}\Bigr)^2 = \frac{1}{N}\Bigl(\varepsilon - \frac{1}{N}\Bigr) \ge 0 . $$
Demek ki $\mathcal{K}$ en az $(\varepsilon - 1/N)^2$ olasılıkla başarılı olur.
:::

@eq:zkpf-rewind içindeki $\varepsilon(\varepsilon - 1/N)$ sınırı, tek bir özet sorgusuyla çatallanma lemmasıdır (@lem:dsig-forking). Kısım 9.2'nin simülatörü gibi çıkarıcı da gücünü geri sarmadan alır. @fig:zkpf-extractor iki çalıştırmayı ve ortalama alma adımını gösterir.

::: figure fig:zkpf-extractor {fig=c9-zkpf-extractor width=0.95}
(a) @ex:dsig-two-runs içindeki sayılarla Schnorr'un protokolü için çıkarıcı. Tek bir $a = 360$ ilk mesajı iki meydan okuma alır, $692$ ve $165$ cevapları geçer ve $w = (692 - 165)/(5 - 9) \bmod 1019 = 123$ olur. (b) Rastgele seçimlerinin 16 değeri (satırlar) ve $N = 8$ meydan okuma (sütunlar) ile hileci bir ispatlayıcı için bir tablo. Dolu bir hücre kabul edilen bir konuşma kaydıdır ve 128 hücrenin 75'i doludur, bu yüzden $\varepsilon = 75/128 \approx 0.59$ olur. Çıkarıcı bir satır ve iki sütun seçer. İki sütun birbirinden farklı ve ikisi de dolu olduğunda, yani $99/256 \approx 0.39$ olasılıkla başarılı olur. @eq:zkpf-rewind sınırı $\varepsilon(\varepsilon - 1/8) = 4425/16\,384 \approx 0.27$ verir.
:::

## Eşit logaritmalar ve iki önermeden biri

Grubun birçok bağıntısı için Sigma protokolleri vardır. Chaum ve Pedersen'in protokolü [@chaumpedersen1993] iki logaritmanın eşit olduğunu ispatlar. Önerme, $h \in \mathbb{G}$ olmak üzere $(h, A, B)$'dir ve tanık, $A = g^w$ ve $B = h^w$ olan bir $w$'dir.

1. İspatlayıcı düzgün dağılımlı bir $k \in \mathbb{Z}/q\mathbb{Z}$ çeker ve $a = (a_1, a_2) = (g^k, h^k)$ gönderir.
2. Doğrulayıcı düzgün dağılımlı bir $e \in \mathbb{Z}/q\mathbb{Z}$ gönderir.
3. İspatlayıcı $z = k + e w \bmod q$ gönderir.

Doğrulayıcı, şu sağlanıyorsa kabul eder:
$$ g^z = a_1 A^e \quad \text{ve} \quad h^z = a_2 B^e . $$ {#eq:zkpf-dleq}
Bu, tek bir nonce ve tek bir meydan okumayla iki kez çalıştırılan Schnorr protokolüdür. @exr:zkpf-dleq üç özelliği ispatlar. Örneğin @eq:zkpf-elgamal-commitment içindeki $(C_1, C_2) = (g^r, g^m h^r)$ kutusu, ancak ve ancak $(h, C_1, C_2)$, tanığı $r$ olan doğru bir önermeyse $m = 0$ tutar. Demek ki ispatlayıcı $m = 0$ olduğunu gösterir ve $r$'yi göstermez.

Şimdi $R_0$ ve $R_1$, $\mathbb{Z}/q\mathbb{Z}$ meydan okuma kümesi ortak olan Sigma protokollü bağıntılar olsun. $x_0$'ın $R_0$ için ya da $x_1$'in $R_1$ için bir tanığı varsa $(x_0, x_1)$ önermesi doğrudur. İspatlayıcı bir $b$ tarafı için bir $w$ tanığı bilir. O tarafı dürüst olarak çalıştırır, diğer tarafı da önce seçtiği bir meydan okumayla simüle eder.

::: algorithm alg:zkpf-or (İki önermeden birinin ispatı)
1. girdi: $x_0, x_1$ önermeleri; ispatlayıcı için bir $b \in \{0, 1\}$ tarafı ve $x_b$ için bir $w$ tanığı
2. $\mathcal{P}$: düzgün dağılımlı bir $e_{1-b} \in \mathbb{Z}/q\mathbb{Z}$ çekin ve $1 - b$ tarafının simülatörünü onun üzerinde çalıştırıp $(a_{1-b}, z_{1-b})$ elde edin
3. $\mathcal{P}$: $b$ tarafının ilk hamlesini $w$ ile çalıştırıp $a_b$ elde edin ve $(a_0, a_1)$ gönderin
4. $\mathcal{V}$: düzgün dağılımlı bir $e \in \mathbb{Z}/q\mathbb{Z}$ gönderin
5. $\mathcal{P}$: $e_b := e - e_{1-b}$ alın, $b$ tarafında $e_b$'yi cevaplayıp $z_b$ elde edin ve $(e_0, z_0, e_1, z_1)$ gönderin
6. $\mathcal{V}$: $e_0 + e_1 = e$ ise ve $i = 0$ ve $i = 1$ için $(a_i, e_i, z_i)$, $i$ tarafında kabul edilen bir kayıtsa kabul edin
:::

::: proposition prop:zkpf-or (İki önermeden birinin ispatları)
@alg:zkpf-or, $x_0$ için ya da $x_1$ için bir tanıkla birlikte $(x_0, x_1)$ ikililerinin bağıntısı için bir Sigma protokolüdür. İki tarafın da tanığı olduğunda konuşma kayıtlarının dağılımı $b = 0$ ve $b = 1$ için aynıdır.
:::

İspat @exr:zkpf-or alıştırmasıdır. Bu yapı Cramer, Damgård ve Schoenmakers'e aittir [@cramer1994]. Özü $e_0 + e_1 = e$ kontrolüdür. İspatlayıcı iki meydan okumadan birini seçebilir, ikisini birden seçemez, bu yüzden bir tarafı dürüst olarak cevaplamalıdır. İkinci iddiaya göre doğrulayıcı, ispatlayıcının hangi tarafı bildiğini söyleyemez. @fig:zkpf-or, her tarafın bir eşit logaritmalar ispatı olduğu Kısım 9.6'daki oy için bu bölünmeyi gösterir.

::: figure fig:zkpf-or {fig=c9-zkpf-or width=0.95}
Kısım 9.6'daki oyda bölünmüş meydan okuma. Oy, $h = 1777$ anahtarı altında $(C_1, C_2) = (522, 701) = (4^{300}, 4 \cdot 1777^{300})$'dür. Taraf 0, $\log_g C_1 = \log_h C_2$ iddiasıdır ve yanlıştır. Taraf 1, $\log_g C_1 = \log_h (C_2/g)$ iddiasıdır ve doğrudur. İspatlayıcı $e_0 = 128$ ve $z_0 = 344$ seçmiş ve $a_0$'ı hesaplamıştır. O zaman $e = 840$ meydan okuması $e_1 = 712$ değerini belirler ve doğru taraf $z_1 = 51$ cevabını verir. Program iki tarafı da @eq:zkpf-dleq ile kontrol eder.
:::

::: check chk:zkpf-sigma
1. Örnek grupta $y = 572$ ile Schnorr'un protokolünde simülatör $e = 2$ alıyor ve $z = 10$ çekiyor. $a$'yı ve dürüst bir ispatlayıcının aynı konuşma kaydını göndereceği nonce'u hesaplayın.
2. Hileci bir ispatlayıcı, $N = 8$ meydan okumalı Schnorr protokolünü $1/2$ olasılıkla geçiyor. @thm:zkpf-knowledge içindeki çıkarıcının başarılı olma olasılığını alttan sınırlayın.
3. @alg:zkpf-or içinde doğrulayıcının $e_0 + e_1 = e$ olduğunu kontrol etmediğini varsayalım. Tanığı olmayan bir ispatlayıcı nasıl geçer?
:::
