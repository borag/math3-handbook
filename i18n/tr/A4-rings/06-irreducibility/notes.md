---
title: Notlar
source: content/A4-rings/06-irreducibility/notes.md
source_hash: "3c7ed822"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Gauss, 1801'de her $p$ asalı için $\Phi_p(x)$ polinomunun indirgenemez olduğunu ispatladı. Bunu Disquisitiones'in VII. kısmında, çemberin eşit parçalara bölünmesini incelerken yaptı [@gauss1801]. İspatında, daha sonra ortaya çıkan kaydırma ve Eisenstein ölçütü kullanılmaz. Gauss ayrıca polinomlar için bir asal modülünde denkliklerle ilgili sekizinci bir kısım yazdı. Orada her derecedeki indirgenemez polinomları $p$ modülünde saydı ve @thm:irrt-count içindeki formülü buldu. Bu kısmı yayımlamadı. Kısım ancak ölümünden sonra yayımlandı.

Schönemann, @sec:irrt-eisenstein kısmındaki ölçütü 1846'da, bir asalın kuvvetleri modülünde denkliklerle ilgili uzun bir çalışmada yayımladı [@schonemann1846]. Onun biçimi @exr:irrt-schonemann alıştırmasındaki biçimdir. Eisenstein ölçütü 1850'de yayımladı [@eisenstein1850]. Ölçütü Gauss tam sayıları için de ifade etti, çünkü lemniskatın bölünmesi için ona ihtiyacı vardı. Ölçüt uzun yıllar yalnızca Eisenstein'ın adını taşıdı. Cox, iki ispatın hikâyesini ve her yazarın sonuca neden ihtiyaç duyduğunu anlatır [@cox2011].

Her $n$ için $\Phi_n$ polinomunun indirgenemezliğini 1850'li yıllarda Kronecker ve Dedekind ispatladı. A5, bu bölümdeki ispatlar gibi asallar modülünde indirgeme yapan bir ispat verir.

Sonlu cisimler üzerinde çarpanlara ayırma, 1967'de Berlekamp ile pratik bir yöntem hâline geldi [@berlekamp1967]. Berlekamp bu yönteme hata düzelten kodlar için ihtiyaç duymuştu. Zassenhaus, 1969'da bir asal modülünde çarpanlara ayırmayı Hensel lemmasıyla birleştirdi [@zassenhaus1969]. Bu, polinomları $\mathbb{Z}$ üzerinde çarpanlara ayırmak için ilk pratik yöntemi verdi. Lenstra, Lenstra ve Lovász 1982'de, kafeslere dayanan ve polinom zamanda çarpanlara ayıran bir yöntem buldu.

## Buradan nereye

Bölüm 7, halkalar için Çin kalan teoremini ispatlar. Bu teorem, Berlekamp yönteminde çarpanlara ayırmayı bir direkt çarpıma çeviren adımdır. A5 Galois Teorisi, $\mathbb{F}_{p^n}$ sonlu cisimlerini kurar ve @prop:irrt-frobenius-product önermesi, $\mathbb{F}_{p^n}$ cisminin $x^{p^n} - x$ polinomunun parçalanma cismi olduğu ifadesine dönüşür. A5 ayrıca her $\Phi_n$ polinomunun $\mathbb{Q}$ üzerinde indirgenemez olduğunu ispatlar ve @prop:irrt-mod-p-degrees içindeki çarpan derecelerini bir Galois grubunun elemanlarının devir tipleri olarak okur. Chebotarev teoremi, her örüntünün ne sıklıkla ortaya çıktığını söyler. O zaman $x^4 + 1$ polinomunun davranışının açık bir nedeni olur: Galois grubunda mertebesi 4 olan bir eleman yoktur.

Bilgisayar cebir sistemleri polinomları @sec:irrt-factoring kısmındaki yöntemlerle çarpanlara ayırır. 1982'deki kafes yöntemleri ve onların sonraki biçimleri hesaplama rafının bir parçasıdır.

## Başka kitaplar

[@knuth1997, Kısım 4.6.2], @sec:irrt-factoring kısmındaki algoritmaları ayrıntılı olarak verir: Berlekamp yöntemi, farklı derecelere göre çarpanlara ayırma ve $\mathbb{Z}$ üzerinde çarpanlara ayırma, bunların çalışma süreleriyle birlikte. [@lidl1997, Bölüm 3 ve 4], sonlu cisimler üzerindeki indirgenemez polinomları, sayılarını ve çarpanlara ayrılmalarını çok sayıda tabloyla ele alır. [@dummitfoote2004, Kısım 9.4 ve 14.3], bu bölümdeki ölçütleri ispatlar ve $\mathbb{F}_p$ üzerindeki indirgenemez polinomları sonlu cisimler teorisiyle sayar.
