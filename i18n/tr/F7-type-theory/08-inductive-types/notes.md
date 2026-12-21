---
title: Notlar
source: content/F7-type-theory/08-inductive-types/notes.md
source_hash: "b1852052"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Gödel, T sistemini 1958'de, aritmetiğin Dialectica yorumunu veren makalesinde tanımladı [@godel1958]. Tait, T sisteminin terimlerinin normalleştiğini Bölüm 2'deki yöntemle ispatladı [@tait1967]. Martin-Löf, teorisindeki her tipin kurallarını oluşum, giriş, eleme ve eşitlik olarak ortaya koydu ve iyi temelli ağaçların W-tiplerini ekledi [@martinlof1984].

Coquand ve Paulin, yapılar hesabına tümevarımsal tipleri ekledi ve pozitif olan ama kesin pozitif olmayan bir kurucunun orada çelişki verdiğini gösterdi [@coquand1990]. Paulin-Mohring, Coq'taki tümevarımsal tanımların kurallarını parametreler, özyineleyici ve `Prop` içinden eleme üzerindeki kısıtlamalarla birlikte ortaya koydu [@paulinmohring1993]. Dybjer, indisli tümevarımsal aileler için eleme ve eşitlik kurallarını da içeren bir şema verdi [@dybjer1994]. Mendler, ikinci mertebeden λ-hesabına tümevarımsal tipleri ekledi ve tipler üzerinde pozitiflik koşulları koydu [@mendler1991]. Lean 4, çekirdeğinde tümevarımsal bildirimleri bu bölümün kurallarına göre denetler ve özyinelemeli tanımları özyineleyicilere derler [@demoura2021].

## Buradan nereye

Bölüm 9, bu bölümün bildirimlerini tümevarımsal yapılar hesabının kurallarına yerleştirir, iç içe ve karşılıklı tipleri sade tiplere indirger ve Lean'in özyineleyicilerini Coq'un korumalı sabit noktalarıyla yan yana koyar. Bölüm 10, hangi tümevarımsal önermelerin `Type` içine eleme yapabileceğini, yani `Acc`'in arkasındaki kuralı açıklar. Bölüm 11, eşitliği tümevarımsal bir aile olarak okur ve fonksiyon genişlemesine ve W-tiplerine döner. Bölüm 12 ise `funext` teoremini çekirdeğin bölüm tiplerinden ispatlar.

## Başka kitaplar

[@martinlof1984], W-tiplerinin ve teorinin öbür tiplerinin kurallarını verir. [@girard1989], F sisteminin yanında T sistemini, onun normalleşmesini ve tanımladığı fonksiyonları ele alır.
