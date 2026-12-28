---
title: Adlar ve anahtarlar
source: content/C9-cryptography/08-digital-signatures/08-dsig-certificates.md
source_hash: "986f0c4e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir imza, gizli bir anahtarın sahibinin imzaladığını ispatlar. O sahibin kim olduğunu söylemez. Girişteki banka açık anahtarını yayımlar, ama anahtarı ağ üzerinden alan bir müşteri, onu bir saldırganın denetlediği aynı ağdan alır. Bölüm 6, böyle bir saldırganın Diffie-Hellman değişimine ne yapabileceğini gösterdi (@prop:dlgc-man-in-the-middle). Bu kısım adları anahtarlara bağlar ve ardından bu bağı değişimi onarmak için kullanır.

## Sertifikalar

::: definition def:dsig-certificate (Açık anahtar sertifikası)
Bir otoritenin, bir imza şemasının bir $(pk_{CA}, sk_{CA})$ anahtar çifti olsun. Bir $\mathit{id}$ adı ve bir $pk$ açık anahtarı için şu ikiliye **açık anahtar sertifikası** (public-key certificate) denir:
$$ \mathit{cert} = \big( (\mathit{id}, pk, \mathit{info}), \; \mathrm{Sign}_{sk_{CA}}(\mathit{id}, pk, \mathit{info}) \big) , $$
burada $\mathit{info}$, geçerlilik süresi ve $pk$'nin kendisinin sertifika imzalayıp imzalayamayacağı gibi verileri tutar. Bir zincir, $\mathit{cert}_1$'in bir kök anahtarla, $\mathit{cert}_{i+1}$'in de $\mathit{cert}_i$ içindeki anahtarla imzalandığı bir $\mathit{cert}_1, \dots, \mathit{cert}_n$ listesidir. Kök anahtara güvenen bir doğrulayıcı, her imza geçerliyse, her sertifika süresi içindeyse ve sonuncu dışındaki her anahtar sertifika imzalayabiliyorsa zinciri kabul eder. O zaman son anahtarı son adın anahtarı olarak alır.
:::

Doğrulayıcı bir anahtarı, kök anahtarı, önceden bilmeli ve onun sahibinin imzalamadan önce adları kontrol ettiğine güvenmelidir. İşletim sistemleri ve tarayıcılar böyle kök anahtarların bir listesini taşır. Bir sertifika yalnızca otoritenin adı anahtara bağladığını söyler. Sahibin dürüstlüğü hakkında hiçbir şey söylemez. TLS 1.3'te sertifikalar, iki taraf başka bir biçim üzerinde anlaşmadıkça, X.509 sürüm 3 biçimindedir [@rfc8446, Kısım 4.4.2.2].

Bir zincirin güvenliği en zayıf imzasının güvenliğidir. Otoritenin şemasının taklit edilemez olduğunu varsayalım. Bir saldırgan, hiçbir otoritenin onaylamadığı bir ad ve anahtar için bir zinciri kabul ettirsin. O zaman zincirin bir anahtarı altında bir imza taklit etmiştir. Bu anahtarların hepsi dürüst otoritelerinse bu, @def:dsig-unforgeable anlamında bir taklittir.

## İmzalı bir değişim

$A$ ve $B$ taraflarının imzalama anahtarları için sertifikaları vardır. Yeni bir ortak anahtar istiyorlar. Saldırgan ağı denetliyor. Diffie ve Hellman'ın değişimindeki gibi, $g$ ile üretilen ve mertebesi bir $q$ asalı olan bir grupta, her taraf çalıştırma için yeni bir üs çeker: $a$ ve $b$. Oturum anahtarı, bir $H$ özet fonksiyonu için $K = H(g^{ab})$'dir. İmzalar, $g^a$ ve $g^b$'nin yerine kendi değerlerini koyan ortadaki adamı durdurmalıdır.

Özensiz bir imzalama yolu şöyledir.

1. $A$, $g^a$ gönderir.
2. $B$, $g^b$'yi, $\mathit{cert}_B$ sertifikasını ve $\mathrm{Sign}_B(g^a, g^b)$ imzasını gönderir.
3. $A$ sertifikayı ve imzayı doğrular. $\mathit{cert}_A$ ve $\mathrm{Sign}_A(g^a, g^b)$ gönderir.
4. $B$ onları doğrular. Her taraf $K$'yi, aldığı sertifikadaki adla paylaştığı anahtar olarak alır.

@prop:dlgc-man-in-the-middle içindeki ortadaki adam burada başarısız olur: $g^b$'nin yerine başka bir değer koyarsa yeni ikiliyi $B$'nin anahtarı altında imzalayamaz. Ama imzalar kimin için olduklarını söylemez ve bu, bir saldırı için yeterlidir. Bu, Boneh ve Shoup'un kimliği yanlış bağlama saldırısıdır [@bonehshoup2023, Kısım 21.4.2]; burada, onların Alıştırma 21.1'indeki gibi, imzalı bir değişim üzerindedir.

::: proposition prop:dsig-identity-attack (Karşı tarafın adını içermeyen bir imza)
Özensiz protokolde $E$, kendine ait bir anahtar çifti için geçerli bir $\mathit{cert}_E$ sertifikası olan bir saldırgan olsun. O zaman $E$ şunu sağlayabilir: $A$, $B$ ile paylaştığına inandığı $K$ anahtarıyla bitirir; $B$ ise aynı $K$ anahtarıyla bitirir ve onu $E$ ile paylaştığına inanır. Saldırgan $K$'yi öğrenmez.
:::

::: proof
$E$ ilk iki mesajı değiştirmeden iletsin. O zaman $A$, $g^b$'yi, $\mathit{cert}_B$'yi ve $B$'nin $(g^a, g^b)$ için geçerli bir imzasını alır, bu yüzden $B$'yi karşı taraf olarak kabul eder. $A$, $\mathit{cert}_A$ ve $\mathrm{Sign}_A(g^a, g^b)$ gönderdiğinde saldırgan bunları çıkarır ve yerlerine, kendi anahtarıyla hesaplayabildiği $\mathit{cert}_E$ ve $\mathrm{Sign}_E(g^a, g^b)$ gönderir. İmzalanan mesaj aynı ikilidir, bu yüzden $B$ geçerli bir sertifika ve geçerli bir imza bulur ve $E$'yi karşı taraf olarak kabul eder. İki taraf da $K = H(g^{ab})$'yi değişmemiş $g^a$ ve $g^b$ değerlerinden hesaplar. Saldırgan, değişime yapılan edilgen bir saldırıdaki gibi, yalnızca $g^a$ ve $g^b$'yi bilir.
:::

Saldırgan hiçbir şey okumaz, ama $B$ karşı tarafta kimin olduğu konusunda yanılır. $B$ bir bankaysa ve $A$ karşı taraftakinin hesabına para yatırıyorsa para $E$'ye gider. Çare, karşı tarafın adını imzalamaktır. $A$, $g^a$ ile birlikte adını göndersin. O zaman $B$, $(g^a, g^b, \mathit{id}_A)$'yı, $A$ ise $(g^a, g^b, \mathit{id}_B)$'yi imzalar ve her taraf $K$'yi, aldığı sertifikadaki adla paylaşılmış sayar. Kontroller artık şunlardır. $A$, kendi adını içeren $(g^a, g^b, \mathit{id}_A)$ üzerindeki imzayı $\mathit{cert}_B$ içindeki anahtar altında doğrular. $B$, $\mathit{cert}_A$'nın kendi imzaladığı adı taşıdığını kontrol eder ve $(g^a, g^b, \mathit{id}_B)$ üzerindeki imzayı bu sertifikadaki anahtar altında doğrular. Yukarıdaki saldırıda $B$, $\mathit{id}_A$ adını imzalamıştır ama $\mathit{cert}_E$ alır, bu yüzden durur. $E$ bunun yerine ilk mesajda kendi adını gönderirse $B$'nin imzası $\mathit{id}_A$ üzerinde değil, $\mathit{id}_E$ üzerindedir ve $A$ durur. Boneh ve Shoup bu tür protokollerin tam tanımlarını ve ispatlarını verir [@bonehshoup2023, Kısım 21.9].

## İleriye dönük gizlilik

Sunucuların anahtarları sızar: bir makineye girilir ya da eski bir disk satılır. Bir saldırgan yıllar öncesinin trafiğini kaydetmiş olabilir. Sızan anahtar neyi açabilir?

::: definition def:dsig-forward-secrecy (İleriye dönük gizlilik)
Bir anahtar değişimi protokolünün oyununda saldırgan ağı denetler ve dürüst taraflar arasında istediği gibi çalıştırmalar başlatır. İki dürüst taraf arasında, iki tarafın da aynı mesajlarla ve bir $K$ oturum anahtarıyla bitirdiği bir çalıştırma seçer. O çalıştırma bittikten sonra bütün tarafların uzun süreli gizli anahtarlarını alır. Ardından hilesiz bir $b$ biti çekilir ve saldırgan, $b = 1$ ise $K$'yi, $b = 0$ ise aynı uzunlukta düzgün dağılımlı bir anahtarı alır. Bir $b'$ tahmini döndürür. Her verimli saldırganın $|\Pr[b' = b] - 1/2|$ avantajı ihmal edilebilirse protokolün **ileriye dönük gizlilik** (forward secrecy) özelliği vardır.
:::

$a$ ve $b$ üsleri çalıştırmanın sonunda silindiğinde imzalı değişimin bu özelliği vardır. Uzun süreli anahtarlar yalnızca imzalar. $K$'nin hesabına katılmazlar, bu yüzden çalıştırma bittikten sonra $K$ hakkında hiçbir şey söylemezler. Geriye $(g^a, g^b)$ ikilisi kalır. $H$ bir rastgele kâhin olarak modellendiğinde $K = H(g^{ab})$ anahtarı, $H$'nin $g^{ab}$'deki değerini sormamış olan herkese düzgün dağılımlı görünür. Onu soran bir saldırgan @def:dlgc-cdh içindeki hesaplamalı problemi çözmüştür. Bu bir taslaktır, tam bir ispat değildir, çünkü saldırgan başka çalıştırmalara da katılabilir. Boneh ve Shoup bu tür bir protokol için tanımları ve bir ispat verir [@bonehshoup2023, Kısım 21.9.3]. $A$'nın bir anahtarı $B$'nin uzun süreli açık anahtarı altında şifrelediği bir protokolle karşılaştırın. $B$'nin gizli anahtarını sonradan ele geçiren kişi, kaydedilmiş her çalıştırmanın şifresini çözer. TLS 1.3 böyle statik RSA ve Diffie-Hellman anahtar değişimlerini kaldırdı; açık anahtarlara dayanan bütün anahtar değişimlerinin ileriye dönük gizliliği vardır [@rfc8446, Kısım 1.2].

## TLS 1.3'ün biçimi

@fig:dsig-tls, web sitelerinin çoğundaki gibi yalnızca sunucu için bir sertifikayla, TLS 1.3'ün tam el sıkışmasını gösterir [@rfc8446, Kısım 2]. İstemci $g^a$ payını gönderir, sunucu $g^b$ ile cevap verir. Bundan sonra iki taraf da el sıkışmayı $g^{ab}$'den türetilen anahtarlarla şifreler. Sunucu, sertifika zincirini ve o ana kadarki konuşma kaydının tamamının özeti için bir imzayı, yani CertificateVerify mesajını gönderir; bu kayıt iki payı ve sunucunun kendi sertifikasını içerir. Her taraf bir Finished mesajıyla bitirir; bu mesaj, konuşma kaydının $g^{ab}$'den türetilen bir anahtar altındaki MAC'idir (@def:hmsg-mac). İmza sunucuyu bu çalıştırmaya bağlar. Finished mesajları iki tarafın da aynı mesajları gördüğünü gösterir.

::: figure fig:dsig-tls {fig=c9-dsig-tls width=0.86}
Yalnızca sunucu için bir sertifikayla TLS 1.3'ün tam el sıkışması. $g^a$ ve $g^b$ payları açık gider. Küme parantezi içindeki mesajlar $g^{ab}$'den türetilen anahtarlar altında şifrelenir. Sunucu, konuşma kaydının kendi sertifikasına kadarki kısmının özetini imzalar ve her Finished mesajı konuşma kaydının bir MAC'idir.
:::

İmzalanan içerik özetten fazlasıdır. Değeri 32 olan 64 bayt, ardından “TLS 1.3, server CertificateVerify” metni, bir sıfır baytı ve özettir [@rfc8446, Kısım 4.4.3]. Metin bu imzaları, @pit:hmsg-domains içindeki gibi, aynı anahtarın başka yerlerde attığı imzalardan ayırır. Baştaki 64 bayt, TLS'nin eski sürümlerine karşı, bir saldırganın kendi seçtiği 32 baytla başlayan bir mesaj için imza alabildiği bir saldırıyı durdurur.

::: check chk:dsig-certificates
1. Bir zincirde üç sertifika vardır. Doğrulayıcı kaç imzayı test eder ve hangi anahtarı önceden bilmelidir?
2. @prop:dsig-identity-attack içindeki saldırıda $E$ neden $K$'yi de öğrenemez?
3. Bir sunucu RSA ile imzalıyor ve istemcilerin kendi açık anahtarı altında gönderdiği bir oturum anahtarının şifresini de aynı anahtar çiftiyle çözüyor. Bu protokolün ileriye dönük gizliliği var mıdır?
:::
