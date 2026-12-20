---
title: Notlar
source: content/A4-rings/10-canonical-forms/notes.md
source_hash: "7422048f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Camille Jordan, kanonik biçimini 1870'te, ikameler üzerine yazdığı kitapta buldu [@jordan1870]. $\mathbb{Z}/p$ cisimleri üzerinde çalıştı, çünkü bu cisimler üzerindeki doğrusal ikamelerin gruplarını inceliyordu. Bir ikameyi, her birinde tek bir özdeğer bulunan bloklara indirgedi. Karl Weierstrass, 1868'de karmaşık sayılar üzerinde çift doğrusal formların demetlerini elemanter bölenleriyle zaten sınıflandırmıştı [@weierstrass1868]. Jordan ile Kronecker 1874'te iki yaklaşımdan hangisinin doğru olduğunu tartıştı [@brechenmacher2007]. @exr:canf-weierstrass, Weierstrass'ın teoremini tersinir matrisli demetler için ele alır.

Ferdinand Georg Frobenius ikisini 1879'da birleştirdi [@frobenius1879]. Tam sayılardan ve polinomlardan oluşan matrisleri elemanter işlemlerle köşegen biçime indirgedi. $A$ ile $B$'nin, ancak ve ancak $xI - A$ ile $xI - B$ aynı değişmez çarpanlara sahipse benzer olduğunu gösterdi ve rasyonel biçimi eşlik bloklarıyla yazdı. İspatı matris cebiriydi, modül kullanmıyordu. @exr:canf-frobenius onun minörlerin en büyük ortak bölenleriyle yaptığı işi ele alır.

Emmy Noether ve okulu, değişmeli grupların ve matrislerin tek bir teorinin iki durumu olduğunu gördü: esas ideal bölgesi üzerindeki modüller [@noether1927]. Bu bakışla, Bölüm 9'daki yapı teoremi rasyonel biçimi, Jordan biçimini ve A3'teki teoremi bir anda verir. Bu bölüm o bakışı izler. Cebirle ilgili modern kitaplar kanonik biçimleri bu yolla sunar [@lang2002].

## Buradan nereye

@sec:canf-finite-fields kısmındaki yöntem, bir sonlu cisim üzerindeki $\mathrm{GL}_n$ grubunun eşlenik sınıflarını her $n$ için sayar. Bu sınıflar, bu grupların karakterleri için başlangıç noktasıdır. Karakterler, A8 Sonlu Grupların Temsilleri'nin konusudur. $V_T$ modülü aynı zamanda, $\mathbb{Z}$ olmayan bir halka üzerindeki bir modülün ilk örneğidir. A6 Modüller, değişmeli olmayan halkalar üzerindeki modülleri inceler. A8'deki grup halkaları buna örnektir ve orada Bölüm 9'daki yapı teoremi artık bu biçimiyle geçerli değildir.

Sayısal doğrusal cebir Jordan biçiminden kaçınır. Elemanlardaki küçük bir değişiklik blokları değiştirebilir, bu yüzden biçim kayan noktalı sayılarla hesaplanamaz. Algoritmalar bunun yerine A2'deki Schur biçimiyle çalışır ve bu biçim kararlıdır.

## Başka kitaplar

[@dummitfoote2004, Bölüm 12], bu bölümdeki gibi yapı teoremini Kısım 12.1'de ispatlar, rasyonel kanonik biçimi Kısım 12.2'de, Jordan biçimini Kısım 12.3'te türetir. [@hoffmankunze1971, Bölüm 7], devirli ayrışım teoremini vektörler ve alt uzaylarla ispatlar ve sonda değişmez çarpanları $xI - A$ matrisinden hesaplar. [@lang2002, Bölüm XIV], bir vektör uzayının tek bir endomorfizmasını $V_T$ modülü üzerinden, aynı sözlükle ele alır.
