---
title: Notlar
source: content/F7-type-theory/07-dependent-types/notes.md
source_hash: "4a2079a8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Bağımlı tipler ispat denetimine, de Bruijn'in 1967'de Eindhoven'da başlattığı Automath diliyle girdi [@debruijn1970]. Martin-Löf, bu bölümdeki Π-tiplerini ve Σ-tiplerini bir yapıcı matematik teorisinin çekirdeği yaptı [@martinlof1975; @martinlof1984]. Onun ilk teorisinde bütün tiplerin tipi vardı ve Girard bunun tutarsız olduğunu gösterdi [@girard1972]. 1975 teorisinde onun yerine bir evren dizisi bulunur. Lean de bu planı izler.

Coquand ve Huet, Automath'ın bağımlı tiplerini F sisteminin impredikatif niceleyicisiyle yapılar hesabında birleştirdi [@coquand1988]. Barendregt, sekiz sistemi λ-küpünün köşelerine yerleştirdi [@barendregt1991]. Berardi ve Terlouw, sıraları, aksiyomları ve kuralları içeren genel biçimi verdi. Barendregt bunu derlemesinde aktarır; bu derleme @lem:dept-pts-basic içindeki özellikleri her saf tip sistemi için de ispatlar [@barendregt1992].

Değerlendirmeyle normalleştirme, basit tipli terimleri değerlendirmenin tersiyle normalleştiren Berger ve Schwichtenberg ile başladı [@berger1991]. Coquand, bir bağımlı tip teorisinde çevrimi denetlemek için kapanışlı değerleri ve geri okumayı kullandı [@coquand1996]. Bu bölümdeki denetleyicinin planı budur. İki yönlü denetimin iki kipini Pierce ve Turner'ın yerel tip çıkarımı yaygınlaştırdı [@pierce2000]. Dunfield ve Krishnaswami, yöntemi sağlamlığı ve tamlığıyla birlikte derler [@dunfield2021].

## Buradan nereye

Bölüm 8, `Nat` ve `Vec` gibi tümevarımsal tipleri ekler. Bölüm 9 bunları yapılar hesabıyla birleştirir. Bölüm 10 Lean'in evrenlerini, Bölüm 11 özdeşlik tipini, Bölüm 12 ise Lean'in çekirdeğini ve onun tanımsal eşitliğini inceler.

## Başka kitaplar

[@nederpelt2014], λ-küpünü köşe köşe tırmanır ve türetimleri eksiksiz verir. [@barendregt1992], saf tip sistemlerinin teorisini eksiksiz ispatlar.
