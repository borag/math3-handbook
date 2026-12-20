---
title: Notlar
source: content/F4-formal-mathematics/08-sets-functions-quotients/notes.md
source_hash: "108f5d6f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Church'ün 1940 tarihli basit tipler teorisi, Kısım 8.1'in yaptığı gibi, bir kümeyi bir tipten doğruluk değerleri tipine giden bir fonksiyon olarak ele aldı. Fonksiyonlar için bir genişleme aksiyomu vardı [@church1940]. Bishop 1967'de, bir kümenin elemanları için bir kuralla ve bu elemanlar arasındaki bir eşitlik bağıntısıyla verildiğini yazdı [@bishop1967]. Tip teorisi bu fikri benimsedi: bir denklik bağıntısı taşıyan bir tip, sonradan setoid adını aldı ve bölüm tipi bulunmayan teorilerde bölüm kümesinin yerini tutar. Martin-Löf'ün tip teorisinde [@martinlof1984] bölüm tipi yoktur ve onun içlemsel biçiminde fonksiyon genişlemesi ispatlanamaz. Lean, çekirdeğe Kısım 8.6'daki bölüm tiplerini verir ve fonksiyon genişlemesi bir teorem olur. *Theorem Proving in Lean 4*, bu kurulumu aksiyomlar ve hesaplama üzerine olan bölümünde açıklar [@avigad2024tpil]. Mathlib, ilk yıllarından itibaren sonlu kümeleri çoklu kümeler üzerine, çoklu kümeleri de listelerin bir bölüm tipi olarak kurdu [@mathlib2020]. @exr:sfq-cantor içindeki köşegen yöntemi, Cantor'un 1891 tarihli makalesinden gelir [@cantor1891].

## Buradan nereye

A2, Bölüm 2 bölüm uzaylarını, A3, Bölüm 3 ise bölüm gruplarını kurar. Mathlib ikisini de Kısım 8.6'daki bölüm tipleri üzerine kurar ve bunları `V ⧸ W` ve `G ⧸ N` olarak yazar. F3, Zermelo ve Fraenkel aksiyomlarıyla kümelere temel kavram olarak geri döner ve onları bu kitabın tipleriyle karşılaştırır. Bölüm 9, vektör kümeleri, paketli yapılar olarak doğrusal dönüşümler ve paketli eşlemelerle bir doğrusal cebir bölümünü biçimselleştirir.

## Başka kitaplar

*Mathematics in Lean* [@avigad2020mil], kümeler ve fonksiyonlar bölümünde kümeleri ve fonksiyonları, görüntüler ve ters görüntüler üzerine birçok alıştırmayla ele alır, sonlu kümelere ve bölüm tiplerine daha sonra döner. *Theorem Proving in Lean 4* [@avigad2024tpil], `Quot`, `Quot.lift` ve `Quot.sound` ilkellerini ve bunlardan `funext` ispatını verir.
