---
title: Notlar
source: content/A2-advanced-linear-algebra/07-rational-form/notes.md
source_hash: "46333514"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Henry Smith, 1861'de bir tam sayı matrisinin köşegen biçimini buldu [@smith1861]. Tam sayı katsayılı doğrusal denklem sistemlerini inceledi. $\mathbb{Z}$ üzerindeki satır ve sütun işlemlerinin her tam sayı matrisini, elemanları birbirini bölen bir köşegen matrise getirdiğini ve bu elemanların minörlerin EBOB'larının oranları olduğunu gösterdi.

Ferdinand Georg Frobenius aynı adımları 1879'da polinomlar üzerinde attı [@frobenius1879]. Bunları $xI - A$ matrisine uyguladı ve köşegen elemanlarına değişmez çarpanlar adını verdi. $A$ ile $B$'nin, ancak ve ancak $xI - A$ ile $xI - B$ denk ise benzer olduğunu ispatladı ve normal biçimi eşlik bloklarıyla yazdı. Birçok kitap bu biçime Frobenius normal biçimi der. “Rasyonel” sözcüğü, biçimin cismin yalnızca rasyonel işlemlerine ihtiyaç duyduğunu ve polinomların köklerine ihtiyaç duymadığını söyler.

Elemanter bölenler daha eskidir. Karl Weierstrass bunları 1868'de karmaşık sayılar üzerindeki çift doğrusal form demetleri için kullandı [@weierstrass1868]. Bunu Bölüm 6'nın notları anlatır. Frobenius, elemanter bölenlerin her cisim üzerinde değişmez çarpanlardan nasıl çıktığını gösterdi.

Modül bakış açısı daha sonra geldi. Emmy Noether ve okulu, operatörüyle birlikte bir vektör uzayını $F[x]$ üzerinde bir modül olarak okudu ve bir esas ideal bölgesi üzerindeki modüller için yapı teoremini ispatladı [@noether1927]. Bu bakış açısıyla rasyonel biçim, Jordan biçimi ve sonlu değişmeli grupların sınıflandırılması tek bir teoremin üç durumudur. Çoğu modern cebir kitabı bunu kullanır [@lang2002].

## Buradan nereye

A4 kitabı, Bölüm 9'da, bir esas ideal bölgesi üzerindeki sonlu üreteçli modüller için yapı teoremini ispatlar. İlk örneği bu bölümdeki $V_T$ modülüdür. @exr:rcf-smith-integers içindeki $\mathbb{Z}$ üzerindeki Smith biçimi, A3'te sonlu değişmeli grupları sınıflandırır. C1'de bir $p$ polinomunun kökleri, onun $C(p)$ eşlik matrisinin özdeğerleridir ve programlar kökleri bu yolla hesaplar. Bu kitabın Bölüm 9'u Schur biçimini verir. Sayısal programlar Jordan biçimi ile rasyonel biçimin yerine bu biçimi kullanır.

## Başka kitaplar

[@hoffmankunze1971, Bölüm 7], rasyonel biçimi devirli ayrışım teoremi ve kabul edilebilir alt uzaylarla ispatlar ve değişmez çarpanları bundan elde eder. [@roman2008, Bölüm 7], bu bölümün yaptığı gibi, baştan $F[x]$ üzerindeki modüllerle çalışır. [@lang2002, Bölüm XIV], esas ideal bölgesi üzerindeki yapı teoremini verir ve onu matrislere uygular. [@hornjohnson2013, Kısım 3.3], karmaşık matrisler için eşlik matrisini ve minimal polinomu ele alır. mathlib içinde esas ideal bölgesi üzerindeki modüller için yapı teoremi `Mathlib/Algebra/Module/PID.lean` dosyasındadır [@mathlib2026].
