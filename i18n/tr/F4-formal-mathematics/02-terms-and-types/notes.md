---
title: Notlar
source: content/F4-formal-mathematics/02-terms-and-types/notes.md
source_hash: "5382a795"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Tipler bir paradoksa çare olarak doğdu. Russell 1901'de, kendi elemanı olmayan bütün kümelerin kümesinin bir çelişkiye yol açtığını buldu. 1908'de bir tip hiyerarşisi önerdi. Bu hiyerarşide bir topluluk yalnızca daha alçak tipteki nesneleri içerebilir [@russell1908]. Church, 1940'ta basit tipler teorisini tipli bir lambda hesabı olarak verdi [@church1940]. Bu hesapta her terimin bir tipi vardır, fonksiyonların fonksiyon tipleri vardır ve bir önerme, doğruluk değerleri tipinden bir terimdir. @sec:typ-functions kısmındaki `α → β` tipleri Church'ten gelir.

Önermelerin tip olarak okunması adım adım gelişti. Curry 1934'te, kombinatör mantığındaki temel kombinatörlerin tiplerinin, koşullu önerme mantığının aksiyomları olduğunu fark etti [@curry1934]. Howard bu eşleşmeyi, 1969 tarihli bir el yazmasında, niceleyiciler için bağımlı tiplerle sezgici mantığın tamamının doğal çıkarımına genişletti. Yazı 1980'de basıldı [@howard1980]. Aynı yıllarda de Bruijn, bağımsız olarak, Automath'ı aynı fikrin üzerine kurdu: Automath'ta bir ispat, önermesinin tipinden bir terimdir ve bir ispatı denetlemek bir tipi denetlemektir [@debruijn1970].

Martin-Löf, yapıcı matematiğin temeli olarak bir bağımlı tip teorisi verdi. 1971 tarihli ilk sürümünde bütün tiplerin tipi vardı. Girard 1972 tarihli tezinde bunun tutarsız olduğunu gösterdi [@girard1972]. Martin-Löf bunun yerine, bir evren dizisi içeren yüklemsel bir teori koydu [@martinlof1975]. 1984 tarihli dersleri [@martinlof1984] standart anlatımdır. Girard'ın tezi ayrıca çok biçimli fonksiyonların hesabı olan System F'yi de verdi. Coquand ve Huet, bağımlı tipleri ve System F'nin yüklemsel olmayan önermeler tipini 1988 tarihli yapılar hesabında birleştirdi [@coquand1988]. Coquand ve Paulin 1990'da buna tümevarımsal tipleri ekledi [@coquand1990]. Ortaya çıkan tümevarımsal yapılar hesabı, Rocq'un (eski adıyla Coq) mantığıdır. Bazı değişikliklerle Lean'in de mantığıdır. Lean buna tanımsal ispat ilgisizliğini, bölüm tiplerini ve en altta `Prop` bulunan `Sort u` evrenlerini ekler [@demoura2021]. @prop:typ-no-type-in-type içindeki Girard paradoksunun kısa biçimi Hurkens'e aittir [@hurkens1995].

## Buradan nereye

Bölüm 3, bir taktiğin ispat teriminin üzerine neyi eklediğini ve çekirdeğin terimi kabul ederken neyi denetlediğini gösterir. Bölüm 4, @sec:typ-inductive kısmındaki tümevarımsal tiplerden yapılar ve sınıflar kurar. Bölüm 8, @sec:typ-terms kısmındaki tipler üzerindeki yüklemler olarak kümelere geri döner. Bu kitabın dışında, F2 Mantık doğal çıkarımın kurallarını verir. Bunlar @fig:typ-connectives-table içindeki giriş ve eleme kurallarıdır. F7 Tip Teorisi, tümevarımsal yapılar hesabının biçimsel kurallarını, Girard paradoksunun ispatını ve bu bölümün ispatsız kullandığı, çekirdekle ilgili teoremleri verir.

## Başka kitaplar

*Theorem Proving in Lean 4* [@avigad2024tpil], bu bölümün konularını bağımlı tip teorisi, önermeler ve ispatlar, tümevarımsal tipler ile tümevarım ve özyineleme bölümlerinde, söz dizimi konusunda daha ayrıntılı işler. Natural Number Game [@buzzard2023], doğal sayıları @sec:typ-inductive kısmındaki gibi `zero` ve `succ` ile kurar ve aritmetik kurallarını tek tek ispatlar. Teori için Martin-Löf'ün dersleri [@martinlof1984] kısa ve açıktır. Howard'ın makalesi [@howard1980] ise tip olarak önermeler hakkındaki kendi anlatımı için okunmaya değerdir.
