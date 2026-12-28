---
title: Notlar
source: content/C9-cryptography/08-digital-signatures/notes.md
source_hash: "2eaf6a99"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Diffie ve Hellman, doğrulama için açık anahtarı olan imzaları, açık anahtarlı kriptografiyi başlatan makalede önerdiler [@diffie1976]. Lamport, 1979 tarihli bir raporda tek bir mesajı tek yönlü bir fonksiyonla imzaladı [@lamport1979]. Goldwasser, Micali ve Rivest, imzalama sorgularını birbiri ardına seçen bir saldırganla @def:dsig-unforgeable tanımını verdiler ve permütasyon çiftlerinden bu tanımı karşılayan bir şema kurdular [@goldwassermicalirivest1988]. Merkle, birçok tek seferlik anahtarı bir özet ağacıyla doğruladı; böylece tek bir kısa açık anahtar hepsini kapsar [@merkle1989b].

Fiat ve Shamir, mesajın ve ilk mesajın bir özetiyle bir kimlik doğrulama şemasını bir imza şemasına dönüştürdüler [@fiatshamir1987]. Schnorr, mertebesi asal olan bir grupta, kısa imzalı @alg:dsig-schnorr şemasını verdi [@schnorr1991]. Pointcheval ve Stern çatallanma lemmasını ve onunla böyle imzaların rastgele kâhin modelindeki güvenliğini ispatladılar [@pointchevalstern2000]. Bellare ve Neven lemmayı, rastgele değerlerden oluşan bir liste alan her algoritma için, @lem:dsig-forking içindeki biçimde ifade ettiler [@bellareneven2006].

Bellare ve Rogaway, tam tanım kümeli özet için verilen ispatın kesin kaybını hesapladılar ve rastgele seçimleri ve sıkı bir ispatı olan PSS şemasını önerdiler [@bellarerogaway1996]. Coron kaybı, özet sorgularının sayısından yaklaşık imzalama sorgularının sayısına indirdi [@coron2000]. Boneh, Lynn ve Shacham, eşleşmesi olan bir grupta tek bir grup elemanından oluşan imzaları buldular [@bls2004].

DSA ve ECDSA için deterministik nonce'lar 2013 tarihli RFC 6979'da [@rfc6979], EdDSA ise 2017 tarihli RFC 8032'de [@rfc8032] belirtilmiştir. Şubat 2023 tarihli FIPS 186-5 standardı RSA imzalarını, rastgele ya da deterministik nonce'larla ECDSA'yı ve EdDSA'yı onaylar. DSA artık orada belirtilmez ve yalnızca daha önce atılmış imzaları doğrulamak için kullanılabilir [@fips1865, Kısım 1].

## Buradan nereye

Bölüm 9, iddialarının ötesinde hiçbir şey göstermeyen ispatları inceler ve Schnorr'un kimlik doğrulama şemasını kullanır. Bölüm 11, bu bölümün şemalarından hangilerinin kuantum bilgisayarı olan bir saldırgana karşı güvenli kaldığını sorar. @sec:dsig-one-time kısmının şemaları yalnızca bir özet fonksiyonu kullanır ve Bölüm 11 onlara geri döner.

## Başka kitaplar

[@katzlindell2020, Bölüm 13] önce özet, sonra imza yöntemini, RSA imzalarını ve Schnorr şemasını, [@katzlindell2020, Kısım 14.4] ise Lamport'un, zincirlerin ve ağaçların imzalarını işler. [@bonehshoup2023, Bölüm 13 ve 14] genel olarak imzaları ve özet fonksiyonlarından elde edilen imzaları kesin avantajlarla ele alır. [@bonehshoup2023, Bölüm 15] eşleşmeleri ve birleştirmeli BLS imzalarını, [@bonehshoup2023, Bölüm 19] kimlik doğrulamayı ve üç hamleli protokollerden elde edilen imzaları, [@bonehshoup2023, Bölüm 21] ise kimlik doğrulamalı anahtar değişimini ele alır.
