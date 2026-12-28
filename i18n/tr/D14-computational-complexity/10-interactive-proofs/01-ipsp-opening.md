---
title: İki çizge ve gizli bir para
source: content/D14-computational-complexity/10-interactive-proofs/01-ipsp-opening.md
source_hash: "393feb7b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Öbür çizge

Köşeleri arasındaki birebir örten bir eşleme ayrıtları ayrıtlara, ayrıt olmayanları ayrıt olmayanlara götürüyorsa iki çizge izomorftur (@def:graph-isomorphism). Sizi iki çizgenin izomorf olduğuna ikna etmek için eşlemeyi gönderirim. Sizi izomorf *olmadıklarına* ikna etmek için göndereceğim bu kadar kısa bir şey yoktur. @fig:ipsp-graphs içinde yolun derecesi $1$ olan iki köşesi, yıldızın ise üç köşesi vardır. Ama izomorf olmayan birçok çizge ikilisinin dereceleri aynıdır. Bu yüzden benden bir neden istemeyin. Farkı görüp göremediğimi test edin.

1. Gizlice bir para atarsınız. $0$ gelirse birinci çizgeyi, $1$ gelirse ikincisini alın.
2. Köşelere rastgele bir sırayla yeni adlar verir ve ortaya çıkan $H$ çizgesini bana gönderirsiniz.
3. Size hangi çizgeyi aldığınızı söylerim.

İki çizgenin izomorf olmadığını varsayalım. O zaman $H$ bunlardan tam olarak birine izomorftur. Bütün birebir örten eşlemeleri arayabilirim ve cevabım her seferinde doğrudur.

İzomorf olduklarını varsayalım. O zaman $H$ bana yardımcı olmaz. Gönderebileceğiniz her çizge, birinci çizgeden ve ikinci çizgeden aynı olasılıkla gelir. Demek ki ne yaparsam yapayım $\frac12$ olasılıkla doğru cevap veririm. Yirmi bağımsız tekrardan sonra olasılık $2^{-20}$'dir, yani milyonda birden azdır.

::: example ex:ipsp-path-star (Yol ve yıldız)
Birinci çizge $1 - 2 - 3 - 4$ yolu, ikincisi merkezi $1$ olan yıldız olsun. Adların $4! = 24$ sırası vardır. Yolun iki simetrisi vardır: özdeşlik ve tersine çevirme. Demek ki $24$ sıra, her biri iki kez olmak üzere $12$ farklı yol verir. Yıldızın $3! = 6$ simetrisi ve her merkez için bir tane olmak üzere $\frac{24}{6} = 4$ farklı kopyası vardır. Hiçbir çizge iki listede birden değildir. @fig:ipsp-graphs içindeki kopya $3 - 1 - 4 - 2$ yoludur, demek ki para $0$ gelmiştir.

Şimdi ikinci çizge $3 - 1 - 4 - 2$ yolunun kendisi olsun. Paranın iki sonucu da, her birinin olasılığı $\frac{1}{12}$ olan aynı $12$ çizgeye götürür. $3 - 1 - 4 - 2$ gönderirseniz para, her biri $\frac12$ olasılıkla $0$ ya da $1$'dir.
:::

## Burada yeni olan nedir

Bu kısa konuşma bir sertifikadan (@def:npc-verifier) üç bakımdan farklıdır.

*Paralar.* Yanlış bir iddiayı küçük bir olasılıkla kabul edersiniz. Bu, her çizge ikilisi için ve her yalancı için geçerlidir, çünkü olasılık yalnızca sizin paralarınız üzerindendir.

*Sorular.* Cevabım mesajınıza bağlıdır. Bütün cevaplarımın önceden hazırlanmış bir listesi, gönderebileceğiniz her $H$ çizgesi için bir satır gerektirirdi.

*Bir sır.* Paranızı görmem. Görürsem testin hiçbir değeri kalmaz.

Bir şey önceki gibidir: sizin yalnızca polinom zamanınız vardır ve ispatlayan kişinin işini kimse sınırlamaz.

Bundan üç soru doğar. Sır gerekli midir? @sec:ipsp-public-coins ve @sec:ipsp-set-size, çizgeler için sırrın nasıl kaldırılacağını gösterir. Hangi kümelerin böyle konuşmaları vardır ve konuşma uzunsa ne kadar kazanırız? Bunu @sec:ipsp-sum-check ve @sec:ipsp-shamir cevaplar.

::: check chk:ipsp-opening
1. $0$ ya da $1$ parasına göre çizgeyi alıyorsunuz, ama köşelere yeni adlar vermeyi unutuyorsunuz. Eşit olmayan izomorf iki çizge için ne ters gider?
2. Yeni adlar için her zaman aynı sırayı kullanıyorsunuz ve ben bunu biliyorum. Argümanın hangi parçası geçersiz kalır?
3. Birinci çizge dört köşeli tam çizge, ikincisi dört köşeli ayrıtsız çizgedir. Kaç farklı $H$ çizgesi gönderebilirsiniz?
:::
