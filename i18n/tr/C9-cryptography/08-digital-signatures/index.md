---
title: Dijital imzalar
source: content/C9-cryptography/08-digital-signatures/index.md
source_hash: "a0114a6d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir bankaya şu metin ulaşıyor: “42 numaralı hesaba 500 öde.” Metin açık bir ağ üzerinden geldi ve onu herkes göndermiş olabilir. Banka ile yazan kişinin ortak bir sırrı yoksa banka metni kimin yazdığını nasıl kontrol edebilir? Bölüm 4'ün mesaj doğrulama kodu ortak bir anahtar gerektirir. İmza ise yalnızca herkesin okuyabileceği bir açık anahtar gerektirir. Gizli kısım imzalayanda kalır. Ama imzalayan onu özenle kullanmalıdır. @fig:dsig-line, aynı rastgele sayıyı iki kez kullanan özensiz bir imzalayanın iki imzasını gösterir. İki nokta bir doğru üzerindedir ve doğrunun eğimi gizli anahtardır.

::: figure fig:dsig-line {fig=c9-dsig-line width=0.8}
Bir imzalayanın aynı taahhütle verdiği iki Schnorr cevabı, $\mathbb{F}_{1019}^2$ düzleminin $(e, s)$ noktaları olarak. İkisi de $1019$ modülünde çizilen $s = 77 + 123 e$ doğrusu üzerindedir. İki nokta doğruyu belirler ve doğrunun eğimi $x = 123$ gizli anahtarıdır.
:::

Bu bölüm bir imzanın neye direnmesi gerektiğini tanımlar ve buna direnen şemalar kurar. İlk şemalar yalnızca tek yönlü bir fonksiyon gerektirir ve tek yönlü fonksiyonlar varsa imzaların da var olduğunu gösterir. Ardından kullanımdaki şemalar gelir: tam özetli RSA, Schnorr imzaları ve akrabaları olan DSA, ECDSA ve EdDSA, eşleşmelerden elde edilen kısa imzalar. İspatları rastgele kâhin modelini kullanır ve Schnorr için verilen ispat yeni bir araç gerektirir: çatallanma lemması. Son kısım Bölüm 6'nın ortadaki adamına döner ve onu imzalı anahtarlarla durdurur.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- seçilmiş mesajlar altında taklit edilemezliği ifade etmek ve bir imzayı bir mesaj doğrulama kodundan ayırt etmek;
- ders kitabı RSA imzalarını taklit etmek ve önce özet almanın bir şemaya uzun mesajları imzalama olanağı verdiğini ispatlamak;
- Lamport şemasıyla ve Winternitz zincirleriyle imzalamak ve fonksiyon tek yönlü olduğunda birincisinin güvenli olduğunu ispatlamak;
- tam tanım kümeli özetin taklit edilme olasılığını, özet sorgularının sayısı cinsinden kaybıyla birlikte, RSA problemiyle sınırlamak;
- Schnorr'un kimlik doğrulamasını çalıştırmak ve tek bir taahhüde verilen iki cevaptan anahtarı elde etmek;
- çatallanma lemmasını ispatlamak ve onunla Schnorr imzalarının taklit edilemez olduğunu ispatlamak;
- yinelenen bir nonce'un DSA ve ECDSA'yı neden kırdığını ve EdDSA'nın nonce'unu mesajdan nasıl aldığını açıklamak;
- BLS imzalarını birleştirmek ve hileli bir anahtarın yalın birleştirmeyi neden kırdığını söylemek;
- bir sertifika zincirini okumak ve yeni anahtarlarla yapılan imzalı bir değişimin nasıl ileriye dönük gizlilik verdiğini açıklamak.

## Ön koşullar

Bölüm 1'den oyunlar ve avantaj (@def:secd-game, @def:secd-advantage), ihmal edilebilir fonksiyonlar (@def:secd-negligible) ve indirgemeler (@def:secd-reduction) gerekir. Bölüm 4'ten mesaj doğrulama kodları (@def:hmsg-mac), çakışma direnci (@def:hmsg-collision-resistant), Merkle ağaçları (@def:hmsg-merkle-tree, @thm:hmsg-merkle-tree) ve rastgele kâhin modeli (@def:hmsg-random-oracle) gerekir. Bölüm 5'ten RSA problemi (@def:rsac-rsa-problem) ve $N = 1\,032\,247$, $e = 3$, $d = 171\,703$ örnek anahtarı gerekir. Bölüm 6'dan örnek grup, yani $(\mathbb{Z}/2039)^\times$ içinde $g = 4$ ile üretilen, mertebesi $q = 1019$ olan alt grup ve hesaplamalı Diffie-Hellman problemi (@def:dlgc-cdh) gerekir. Kısım 8.6, T4'ten ECDSA'yı (@def:eccr-ecdsa) ve Edwards eğrilerini (@def:eccp-edwards) kullanır, Kısım 8.7 ise Bölüm 7'nin eşleşmesini (@prop:eccp-modified-pairing) kullanır. A1'den Cauchy-Schwarz eşitsizliği (@thm:cauchy-schwarz) gerekir. P1'den Jensen eşitsizliği (@thm:jensen) ve birleşim sınırı (@thm:union-bound) gerekir. Kısım 8.1 ve 8.2 ayrıca “tek yönlü fonksiyon” sözünü Bölüm 2'deki gibi (@def:owfn-one-way) kullanır. Böyle bir $f$ fonksiyonunu verimli bir algoritma hesaplar ve düzgün dağılımlı bir $x$ için, $f(x)$ değerini alan her verimli saldırgan, $f(x') = f(x)$ olan bir $x'$ elemanını ancak ihmal edilebilir olasılıkla bulur.
