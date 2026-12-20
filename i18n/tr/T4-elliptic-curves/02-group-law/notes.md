---
title: Notlar
source: content/T4-elliptic-curves/02-group-law/notes.md
source_hash: "8fa5caca"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Diofantos ve Fermat, bilinen noktalardan geçen doğrularla kübikler üzerindeki eski rasyonel noktalardan yenilerini elde etti. Euler aynı yöntemi iki küpün toplamı için kullandı. André Weil bu adımları Diofantos'tan Legendre'a kadar izler [@weil1984]. Hiçbiri bir gruptan söz etmedi.

Henri Poincaré bu soruyu 1901'de sordu [@poincare1901]. Cinsi 1 olan bir kübik üzerindeki noktaları kiriş ve teğetle topladı ve bütün rasyonel noktaların kendilerinden elde edildiği en az nokta sayısını sordu. Bu sayı rank oldu ve Bölüm 4, onun sonlu olduğunu söyleyen Mordell'in cevabını ispatlar.

Arthur Cayley, @sec:glaw-associativity kısmındaki teoremin bir biçimini 1843'te ifade etti ve Isaak Bacharach onu 1886'da düzeltti. İki kübik durumu çoğunlukla Michel Chasles'a atfedilir.

Trygve Nagell 1928'de, rasyonel noktası olan ve cinsi 1 olan bir kübiği Weierstrass denklemine getirmenin açık bir yolunu verdi [@nagell1928]. Onun indirgemesi @thm:glaw-cubic-to-weierstrass teoremidir. Nokta bir büküm değilse @exr:glaw-nagell alıştırmasındaki ek adım gerekir.

Genel Weierstrass denklemi, teori 2 ve 3 modülünde indirgeme de dahil her karakteristikte işlesin diye kuruldu. J. W. S. Cassels, bir kübiğin grup işleminden başlayan kısa bir ders verdi [@cassels1991]. Dale Husemöller uzun biçimi ve normal biçimlerini ayrıntılı olarak yazdı [@husemoller2004].

## Buradan nereye

Bölüm 3, $E(\mathbb{Q})$ grubunun sonlu mertebeli noktalarını bulur ve eğrileri asal modüllerde indirger; orada $\Delta$ kötü asalları bulur. Bölüm 4 Mordell teoremini ispatlar, Bölüm 5 ise rankı inişle hesaplar.

Bölüm 6, $\#E(\mathbb{F}_p)$ sayısını Hasse teoremiyle sınırlar. Bölüm 7 bu grupları kriptografi ve çarpanlara ayırma için kullanır ve `examples/T4/ellcurve` üzerine kuruludur. Bölüm 8 $E(\mathbb{C})$'ye döner, Bölüm 9 ise grup işlemini ve j-değişmezini koruyan dönüşümleri inceler.

## Başka kitaplar

[@silvermantate2015, Bölüm 1] grup işlemini bu bölümün düzeyinde çizer ve birleşme özelliğini sekiz nokta teoremiyle açıklar. [@cassels1991] $p$-adik sayıları ekler. [@husemoller2004] uzun Weierstrass denklemini ve normal biçimlerini ayrıntılı olarak verir.

Mathlib'de [@mathlib2026] bir Weierstrass denklemi, `WeierstrassCurve.Δ` ve `WeierstrassCurve.j` ile birlikte bir `WeierstrassCurve` olarak yazılır. `WeierstrassCurve.Affine.Point.instAddCommGroup` örneği @thm:glaw-group-law teoremidir. @thm:glaw-j-classifies teoremi `WeierstrassCurve.exists_variableChange_of_j_eq` olarak yer alır. Mathlib birleşme özelliğini koordinat halkasının sınıf grubu üzerinden ispatlar.

## Bağlantılar

N5, Bölüm 13, $\mathbb{C}$ üzerindeki eliptik eğriyi bir kafesten kurar ve onun toplama teoremi (@thm:ell-addition), bu bölümün grup işleminin $\mathbb{C}$ üzerindeki hâlidir. A3, Bölüm 8, sonlu değişmeli grupların yapısını verir (@thm:fab-structure). Bu yapı, @sec:glaw-fields kısmındaki $E(\mathbb{F}_p)$ gruplarını betimler. A5, Bölüm 10, bir polinomun diskriminantını tanımlar (@def:cgal-discriminant) ve @def:glaw-discriminant, kübiğin diskriminantının 16 katıdır.
