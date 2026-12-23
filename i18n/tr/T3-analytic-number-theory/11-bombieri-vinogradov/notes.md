---
title: "Notlar"
source: content/T3-analytic-number-theory/11-bombieri-vinogradov/notes.md
source_hash: "56abc7ea"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Hipotezin ortalama olarak geçerli olup olmadığı sorusu teoremden eskidir. A. Rényi 1948'de, çift sayıları bir asal ile az sayıda asal çarpanı olan bir sayının toplamı olarak yazmak için modüller üzerinden bir ortalama kullandı [@renyi1948]. M. B. Barban sıfırların yoğunluğuyla bir yöntem geliştirdi [@barban1966]. 1965'te E. Bombieri bu bölümün teoremini kendi büyük eleğiyle ispatladı [@bombieri1965]. Aynı yıl A. I. Vinogradov onu, $x^{1/2 - \varepsilon}$'a kadar olan modüller için, Barban'ın yolundan giderek yayımladı [@vinogradov1965]. P. X. Gallagher 1968'de sıfırlara gerek duymayan daha kısa bir ispat verdi [@gallagher1968]. R. C. Vaughan $\frac{L'}{L}$ kullanımının yerine kendi özdeşliğini koydu [@vaughan1980]; metindeki ispat budur.

H. Davenport ve H. Halberstam kareler ortalaması teoremini 1966'da ispatladı [@davenporthalberstam1966]. Teoremin adı Barban'ı da onurlandırır [@barban1966]. E. C. Titchmarsh, $\sum \tau(p - 1)$ için olan sabiti 1930'da, genelleştirilmiş hipotez altında buldu [@titchmarsh1930]. Yu. V. Linnik formülü hiçbir hipotez olmadan, kendi dispersiyon yöntemiyle ispatladı [@linnik1963]. P. D. T. A. Elliott ve H. Halberstam sanılarını 1970'te yayımlanan bir makalede ortaya koydu [@elliotthalberstam1970].

## Buradan nereye

Bölüm 12, Riemann hipotezi hakkında bilinenleri toplar. Orada, buradaki hatalar gibi, sıfırlar ortalama olarak sayılır. Planlanan T9 (Elek Yöntemleri) cildi, hipotezin yerine bu teoremi kullanır.

## Başka kitaplar

[@davenport2000, Bölüm 28] teoremi bu yolla ispatlar; Bölüm 29'da kareler ortalaması vardır. [@iwanieckowalski2004, Bölüm 17] asallardan daha genel dizileri ele alır. [@bombieri1987], teoremi bulanın kaleminden, elekle ve uygulamalarla birlikte tam bir anlatımdır.

Mathlib'de [@mathlib2026] bir karakterin arkasındaki ilkel karakter `DirichletCharacter.primitiveCharacter`, $L(s, \chi)$ fonksiyonu için modül değişikliği ise `DirichletCharacter.LFunction_changeLevel` adıyla bulunur. Sonuncusu @lem:anbv-reduction için modeldir. Orada modüller üzerinden bir ortalama değer bulamadık. Bu bölüm için bir Lean modülü `Math3/T3/Ch11BombieriVinogradov.lean` olurdu. Onda yeni olan @lem:anbv-reduction ve @thm:anbv-bombieri-vinogradov olurdu.
