---
title: Notlar
source: content/S11-expressions-and-equations/12-how-many-solutions/notes.md
source_hash: "bf9a03b2"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: "Bora Gonul"
---

## Tarihçe

İskenderiyeli Diofantos, *Arithmetica* adlı eserini 250 yılı civarında yazdı. Yalnızca pozitif rasyonel çözümler arıyordu [@oconnor1999b]. $4 = 4x + 20$ denklemini “saçma” olarak nitelendirdi, çünkü bu denklem onun için anlamı olmayan bir cevaba götürüyordu [@oconnor1999b]. Bugün bu denklemin $x = -4$ çözümüne sahip olduğunu söylüyoruz. Bir denklemin çözümünün olup olmaması, izin verdiğimiz sayılara bağlıdır.

::: note {for=history}
Biliyor musunuz? Diofantos için $4 = 4x + 20$ denkleminin çözümü yoktu, bizim için ise bir çözümü var. Denklem değişmedi. Sayı kümesi değişti. @exr:how-diophantus içinde bu denklemi doğal sayılarla, pozitif sayılarla ve bütün sayılarla inceliyorsunuz.
:::

Muhammed bin Musa el-Harezmi, 800'lerin başında halife el-Memun döneminde Bağdat'ta çalıştı [@oconnor1999a]. El-cebr ve el-mukabele üzerine yazdığı kitabında, önce her denklemi altı standart biçimden birine indirger. Bu biçimlerden biri, bugün $ax = b$ diye yazdığımız “köklerin sayılara eşit olması”dır [@oconnor1999a]. Demek ki @sec:the-form-ax-equals-b içindeki plan, yani bir denklemi kısa bir standart biçime getirip sonra cevabı okumak, bin yıldan daha eskidir.

## Buradan nereye

Bu üç durum birçok yerde yeniden karşınıza çıkar. Sonraki bir ciltte iki bilinmeyenli iki birinci dereceden denklemi aynı anda çözeceksiniz. Her denklem bir doğrudur ve iki doğru ya bir noktada kesişir, ya hiç kesişmez ya da aynı doğrudur. Bunlar yine tek çözüm, çözümün olmaması ve bir doğrunun her noktasının çözüm olması durumlarıdır. $x^2 = 9$ gibi ikinci dereceden denklemlerin iki çözümü, bir çözümü olabilir ya da hiç çözümü olmayabilir. Orada her iki tarafın karesini almak ve bilinmeyen içeren bir ifadeye bölmek olağan adımlar, @sec:steps-that-change-solutions içindeki kontroller de olağan alışkanlıklar hâline gelir.

Parametreler matematikte ve bilimde her yerdedir. Sabit bir hızla yapılan bir yolculuğun ne kadar süreceğini sorduğunuzda, $d = vt$ gibi bir formülde $v$ bir parametredir. Lean kütüphanesi Mathlib'de [@mathlib2026], $ax = b$ hakkındaki teorem gibi sonuçlar, $0$ olmayan bir sayıya bölmenin genel kurallarından elde edilir.

## Başka kitaplar

Euler'in *Elements of Algebra* [@euler1984] adlı kitabı ilk kez 1770'te Almanca basılmıştır ve birçok denklemi sözcüklerle, her seferinde bir adım atarak çözer. Gelfand ve Shen [@gelfand1993], her adım üzerinde düşünmenizi sağlayan kısa problemler verir. Rusczyk [@rusczyk2007], birinci dereceden denklemler hakkında daha zor birçok problem içerir. Wu [@wu2020] öğretmenler için yazar ve bir denklemi çözmenin ne anlama geldiğini ve bir çözümün adımlarının neden gerekçe gerektirdiğini açıklar.
