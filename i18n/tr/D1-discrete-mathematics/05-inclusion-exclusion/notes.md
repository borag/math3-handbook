---
title: Notlar
source: content/D1-discrete-mathematics/05-inclusion-exclusion/notes.md
source_hash: "83308202"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Şapkalar problemi bir kâğıt oyununa dayanır. P. R. de Montmort, 1708 tarihli şans oyunları kitabının ilk basımında, bir takımın on üç kartıyla oynanan bir oyunu inceledi. Bir oyuncu birden on üçe kadar sayarken kartlar tek tek açılır; Montmort, hiçbir kartın kendi sayısının söylendiği anda gelmemesi olasılığını sordu. İkinci basımda [@montmort1713] çözümünü ve Nicolaus Bernoulli ile mektuplaşmalarını yayımladı. Bu mektuplar @thm:derangement-count teoremindeki sayımı ve @exr:ie-derangement-recurrence alıştırmasındaki indirgeme bağıntısını verir. @thm:inclusion-exclusion teoremindeki $n$ küme için işaret kuralını A. de Moivre şans üzerine çalışmasında kullandı; on dokuzuncu yüzyılda J. J. Sylvester ve başkaları onu genel olarak ifade etti.

L. Euler, on sekizinci yüzyılda kalanlar üzerine çalışmasında F1 Bölüm 9'daki $\varphi(n)$ sayısını inceledi ve çarpım formülünü ispatladı. $\varphi$ harfi C. F. Gauss'tan, “totient” adı Sylvester'dan gelir. Katları silen kalbur çok daha eskidir: M.Ö. üçüncü yüzyılda İskenderiye'de çalışan Eratosthenes'e atfedilir. Bu bölümdeki biçimiyle işaretli kalburlar, sayılar kuramında asalları Kısım 6'dakiler gibi sınırlarla sayan kalbur kuramının çıkış noktasıdır.

E. Lucas, @exr:ie-menage alıştırmasındaki ménage problemini sayılar kuramı kitabında ortaya koydu [@lucas1891]. J. Touchard alıştırmadaki formülü 1934'te tam bir ispat vermeden buldu [@touchard1934]. I. Kaplansky 1943'te, madde 2'deki komşu çiftlerinin sayımıyla birlikte, içerme ve dışlamayla ispatı verdi [@kaplansky1943]. C. E. Bonferroni, Kısım 6'daki eşitsizlikleri 1936'da olayların birleşiminin olasılıkları için yayımladı [@bonferroni1936]. İstatistik, birçok testi aynı anda denetlemek için bunları bugün de kullanır.

## Buradan nereye

Bölüm 6, $D_n = (n-1)(D_{n-1} + D_{n-2})$ gibi indirgeme bağıntılarını genel olarak çözer. Bölüm 7, $D_n$ formülünü bir üstel üreteç fonksiyondan yeniden bulur. Bölüm 8, Kısım 4'teki $S(n, k)$ Stirling sayılarını kendi indirgeme bağıntılarıyla inceler. Genel ilkenin, herhangi bir sonlu kısmi sıralı küme için Möbius ters çevirme denen ve D2 Kombinatorik'in ele aldığı bir biçimi vardır; @thm:inclusion-exclusion bunun $[n]$'nin alt kümeleri için olan durumudur. Sayılar kuramında aynı fikir, Möbius fonksiyonunu ve asalları sayan kalburları verir. P1 Olasılık, ilkeyi ve Bonferroni eşitsizliklerini olayların birleşiminin olasılığı için kullanır ve ilk örnek olarak düzensiz sıralamaları ele alır.

## Başka kitaplar

[@levin2019, Bölüm 1] çevrim içi ücretsizdir; ilke üzerine, düzensiz sıralamaları, örten fonksiyonları ve çok sayıda alıştırmayı içeren bir kısmı vardır. [@lovasz2003], içerme ve dışlamayı aynı örneklerle aynı hızda işler. [@stanley2012, Bölüm 2], ménage problemi ve Möbius ters çevirme dâhil, kombinatorikteki kalbur yöntemleri için başvuru kaynağıdır. [@graham1994, Kısım 4.9] $\varphi(n)$ ve Möbius fonksiyonunu inceler, [@graham1994, Bölüm 5] ise düzensiz sıralamaları sayar. [@hardy2008, Bölüm 16], sayılar kuramında $\varphi(n)$ fonksiyonunun özelliklerini ispatlar.
