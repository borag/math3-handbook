---
title: "Notlar"
source: content/A15-finite-group-theory/05-fusion/notes.md
source_hash: "fa72ad07"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Frobenius teoremini 1901'de, bugün adını taşıyan gruplar üzerine makalesiyle aynı yıl yayımladı [@frobenius1901a]. Şunu gösterdi: mertebesi $p$ ile aralarında asal olan ve bir $p$-alt grubu normalleyen her eleman onu merkezliyorsa, mertebesi $p$ ile aralarında asal olan elemanlar karakteristik bir alt grup oluşturur. Bu, @thm:fusn-frobenius teoreminde 3'ten 1'e geçen adımdır. Makalenin sonunda teoremi, Burnside'ın bir sonucunu ispatlamak için kullandı: $p, q, r$ tek sayı olan farklı üç asal olmak üzere, mertebesi $p^4qr$ olan bir grup çözülebilirdir.

Grün, 1935 tarihli bir makalesinde bir grubun değişmeli $p$-bölüm gruplarını inceledi ve bunları bir normalleyeninkilerle karşılaştırdı [@grun1936]. Higman 1953'te odak serilerini ve odak alt grubunu tanıttı [@higman1953]. Alperin teoremi 1967'den kalmadır [@alperin1967]. Üç yıl sonra Goldschmidt, yine de yeterli olan daha kısa bir alt grup listesi verdi [@goldschmidt1970a]. Kısım 5.5'in esas alt grupları onun listesine yakındır.

Thompson'ın 1959 ve 1964 tarihli makalelerinin başlığı aynıdır [@thompson1959; @thompson1964]. Birincisi 23 sayfa, ikincisi dört sayfadır. Ardından Glauberman, merkezî bir involüsyon üzerine ve $Z(J(P))$ alt grubu üzerine birer teorem verdi [@glauberman1966; @glauberman1968].

Kısım 5.8'deki kategori, ona Frobenius kategorisi diyen Puig'e dayanır [@puig2006]. Broto, Levi ve Oliver 2003'te onu topolojiyle ilişkilendirdi [@broto2003]. Craven'ın kitabı ile Aschbacher, Kessar ve Oliver'ın kitabı füzyon sistemlerine giriştir [@craven2011; @aschbacher2011].

## Buradan nereye

Bölüm 6, bir Frobenius çekirdeğinin nilpotent olduğunu göstermek için @thm:fusn-thompson teoremini kullanır. Bölüm 11, $p$-yerel alt grupların sonlu basit grupların sınıflandırılmasındaki yerini açıklar. Orada bir involüsyonun merkezleyeni bilinir ve grup bulunmak istenir. A26 füzyonu bloklar için kullanır: her bloğun bir $p$-alt grubu ve onun üzerinde bir füzyon sistemi vardır.

Bir $P$ alt grubunun füzyonu, $P$'nin hangi kohomoloji sınıflarının $G$'den geldiğini de belirler. $n \ge 1$ için $H^n(G, \mathbb{Z})$'nin $p$-parçası, $H^n(P, \mathbb{Z})$'nin, @eq:fusn-maps içindeki bütün dönüşümlerin koruduğu sınıflarından oluşur [@cartaneilenberg1956, Bölüm XII]. A10'da bunun araçları vardır.

## Başka kitaplar

Isaacs füzyonu ve Frobenius teoremini transfer üzerine bölümde, Thompson teoremini ise iki bölüm sonra ele alır [@isaacs2008, Bölüm 5 ve 7]. Kurzweil ve Stellmacher $Z(Q)$ üzerindeki etkiyi daha sistemli bir biçimde kullanır [@kurzweil2004, Bölüm 9]. Füzyon sistemleri için Aschbacher, Kessar ve Oliver'ın kitabının birinci kesimi iyi bir sonraki adımdır [@aschbacher2011, Kesim I].

Mathlib'de odak alt grubu `Subgroup.focalSubgroup`, teorem ise `Subgroup.commutator_inf_eq_focalSubgroup` olarak vardır [@mathlib2026]. Alperin teoremi, esas alt gruplar, Frobenius'un ve Thompson'ın $p$-nilpotent gruplar üzerine teoremleri ve füzyon sistemleri orada yoktur.
