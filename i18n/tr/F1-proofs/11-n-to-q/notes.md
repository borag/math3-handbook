---
title: Notlar
source: content/F1-proofs/11-n-to-q/notes.md
source_hash: "3b7b6436"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Tarihin büyük bölümünde doğal sayıların bir temele ihtiyacı yoktu. Öklid onlar hakkında olguları ispatladı ve kimse onların ne olduğunu sormadı. Bu soru on dokuzuncu yüzyılda, analizin gerçek sayıları sağlam bir zemine oturtulurken geldi. Richard Dedekind 1872'de gerçek sayıları rasyonel sayılardan kesimlerle kurdu [@dedekind1872]. Geriye başlangıç kalmıştı: doğal sayılar.

Hermann Grassmann 1861'de bir okul ders kitabında toplamayı ve çarpmayı özyineleme ile tanımlamış ve bunların kurallarını tümevarımla ispatlamıştı. Dedekind 1888 tarihli kitabında daha da ileri gitti [@dedekind1888]. Bizim Peano sistemimiz olan bir *einfach unendliches System* tanımladı, yani “basit sonsuz sistem”. Özyinelemeli tanımların bir ispata ihtiyaç duyduğunu da gördü. Özyineleme teoremini ispatladı ve bu türden herhangi iki sistemin, elemanlarının adları farkıyla aynı olduğunu ispatladı (@exr:nq-peano-unique). Giuseppe Peano aksiyomlarını bir yıl sonra, Latince yazılmış ve yeni bir mantık gösterimi kullanan kısa bir kitapta yayımladı [@peano1889]. Onun aksiyomları Dedekind'inkilerle aynı şeyi söyler ve Peano, Dedekind'in kitabını kaynak gösterdi. “Peano aksiyomları” adı, kısmen Peano'nun biçimi kısa ve alıntılaması kolay olduğu için yerleşti.

Heinrich Weber'in aktardığına göre Leopold Kronecker, tam sayıları Tanrı'nın yarattığını, geri kalan her şeyin insan işi olduğunu söyledi. Bu bölümdeki kurmalar, “tam sayılar” yerine “doğal sayılar” diyerek onun sözünü olduğu gibi kabul eder. John von Neumann 1923'te küme teorisine dayanan doğal sayıları verdi: $0 = \varnothing$ ve $s(n) = n \cup \{n\}$. Böylece her sayı, kendinden küçük sayıların kümesidir. Edmund Landau'nun 1930 tarihli Grundlagen der Analysis kitabı, Peano aksiyomlarından karmaşık sayılara kadar bütün zinciri 301 numaralı teoremle, hiç resim ve güdüleme olmadan kurdu [@landau1930]. Önsözü öğrenciden öğrendiklerini unutmasını ister. Bu bölüm de dahil, sonraki birçok kitap Landau'nun sırasını izler.

$\sqrt2$ noktasındaki boşluk da eskidir. MÖ 1800 ile 1600 arasına tarihlenen YBC 7289 Babil kil tableti, köşegeniyle birlikte bir kareyi ve $\sqrt2$ değerini 60 tabanında $1;24,51,10$ olarak gösterir. Bu değer yaklaşık $1.4142130$'dur. @sec:gaps-in-q içindeki yöntem, yani $b$ yerine $b$ ile $\frac{2}{b}$'nin ortalamasını koymak, bu tür değerler verir ve İskenderiyeli Heron onu birinci yüzyılda anlatmıştır. Yunanlılar, @thm:no-rational-square-two ispatından, karesi 2 olan hiçbir tam sayı oranının bulunmadığını biliyordu. Eudoxus, bu sorunu aşan bir uzunluk oranları teorisi kurdu ve tarihçiler Dedekind kesimlerini bu teoriyle karşılaştırır.

## Buradan nereye

N1, Bölüm 1, gerçek sayıları tam ve sıralı cisim olarak alır ve ilk sonuçları bu aksiyomdan ispatlar. @prop:rationals-gap içindeki boşluğu, farklı bir dönüşümle @prop:reals-rationals-gap olarak ifade eder: oradaki ispat $q$'yu $\frac{2q + 2}{q + 2}$'ye gönderir ve bu dönüşüm pozitif bir rasyonel sayıyı, iki yandan da tek adımda $\sqrt2$'ye doğru kaydırır. N1 ayrıca kesimlerle ve Cauchy dizileriyle yapılan kurmaları özetler. A1 genel olarak cisimlerle çalışır. @prop:nq-int-rules ve @prop:rat-pair-field-ops ispatları, cebirdeki bir kurmanın, yani bir tamlık bölgesinin kesirler cisminin ilk örnekleridir. S23 karmaşık sayıları ekler. Bölüm 12, bir ispat asistanının bu bölümdekine benzer ispatları nasıl kontrol ettiğini ve @sec:numbers-in-lean içindeki `MyNat` tümevarımsal tipinin neden kurulumu gereği bir Peano sistemi olduğunu gösterir.

## Başka kitaplar

Tao'nun “Analysis I” kitabı Peano aksiyomlarıyla başlar ve ilk bölümlerinde tam sayıları, rasyonel sayıları ve gerçek sayıları kurar. Her kuralı ispatlamanızı isteyen birçok alıştırma içerir [@tao2016]. Landau'nun “Foundations of Analysis” kitabı her ispatı eksiksiz verir [@landau1930]. Dedekind'in denemesi hâlâ okunabilir ve İngilizce çevirisi ücretsizdir [@dedekind1888]. Velleman'ın “How to Prove It” kitabı, bağıntılar bölümünde tam sayıları ve rasyonel sayıları bölüm kümeleri olarak kurar [@velleman2019]. Hammack'in “Book of Proof” kitabı aynı kurmaları daha kısa bir biçimde verir [@hammack2018]. Halmos'un “Naive Set Theory” kitabı doğal sayıları kümelerden kurar ve özyineleme teoremini ispatlar [@halmos1960]. Natural Number Game, @sec:nat-arithmetic içindeki kuralları Lean'de, bir web tarayıcısında, her seferinde bir seviye olarak ispatlamanızı sağlar [@buzzard2023]. Lean'in kendisi $\mathbb{Q}$ kümesini tanımlar. Mathlib'de `Mathlib/Data/Rat/Defs.lean` dosyası rasyonel sayıların ilk kurallarını ispatlar, `Mathlib/Basic/Real/Basic.lean` dosyası da $\mathbb{R}$ kümesini tanımlar [@mathlib2026].
