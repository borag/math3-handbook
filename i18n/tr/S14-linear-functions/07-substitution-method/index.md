---
title: "Yerine koyma yöntemiyle çözmek"
source: content/S14-linear-functions/07-substitution-method/index.md
source_hash: "7be0b628"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Canan 7 m uzunluğundaki bir kurdeleyi iki parçaya kesiyor. Uzun parça, kısa parçanın iki katından 1 m daha uzun. Her parça kaç metre? Kısa parçaya $x$ m, uzun parçaya $y$ m deyin. Bilgilerden $y = 2x + 1$, $x + y = 7$ sistemi çıkar. @fig:sub-opening iki doğruyu ve kesiştikleri noktayı gösteriyor.

::: figure fig:sub-opening {fig=s14-sub-opening width=0.55}
$y = 2x + 1$ ve $x + y = 7$ doğruları $(2, 5)$ noktasında kesişir. Yerine koyma yöntemi bu noktayı çizim yapmadan bulur: $y$ yerine $2x + 1$ yazın ve $x + (2x + 1) = 7$ denklemini çözün.
:::

İlk denklem, $y$ ile $2x + 1$'in aynı sayı olduğunu söyler. O hâlde ikinci denklemde $y$ yerine $2x + 1$ yazabiliriz: $x + (2x + 1) = 7$. Bu, S11'deki gibi tek bilinmeyenli bir denklemdir. Buradan $3x + 1 = 7$, yani $3x = 6$ ve $x = 2$ bulunur. Sonra $y = 2 \times 2 + 1 = 5$ olur. Parçalar 2 m ve 5 m uzunluğundadır. Kontrol edin: $2 + 5 = 7$ ve $5 = 2 \times 2 + 1$.

Bölüm 6'da kesişme noktasını bir grafik verdi, ama bazen yalnızca bir tahmin olarak. Bu bölümün yöntemi, iki birinci dereceden denklemden oluşan her sistemin kesin çözümünü verir. İki bilinmeyenli iki denklemi, nasıl çözeceğimizi zaten bildiğimiz tek bilinmeyenli bir denkleme dönüştürür.

::: note {for=teachers}
Bölüm, yerine koyma yöntemini tanımlar ve doğru olduğunu ispatlar: $y = mx + b$, $px + qy = r$ sistemi ile $y = mx + b$, $px + q(mx + b) = r$ sisteminin çözümleri aynıdır. İkinci kısım, $px + qy = r$ denklemini bir bilinmeyen için çözer ve katsayısı 1 ya da $-1$ olan bilinmeyen varsa onu seçer. Üçüncü kısım, yerine koymanın $(p + qm)x = r - qb$ denklemiyle bittiğini ve $ax = b$ için S11, Bölüm 12'deki üç durumun Bölüm 6'daki üç durumla örtüştüğünü ispatlar. Son kısım yerine koymayı hikâyelerde kullanır ve S9'daki oranda paylaştırma kuralını ispatlar. Sık yapılan hatalar şunlardır: parantezsiz yerine konan ifade, ifadenin geldiği denkleme yerine koyma ve yalnızca bir bilinmeyenle verilen çözüm. Öğrenciler ayrıca $0 = 0$ eşitliğini $x = 0$ diye okur.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- iki birinci dereceden denklemden oluşan bir sistemi yerine koyma yöntemiyle çözmek ve çözümü kontrol etmek;
- yerine koymanın bir sistemin çözümlerini neden değiştirmediğini açıklamak;
- hangi bilinmeyeni yalnız bırakacağınızı seçmek ve bir ifadeyi yerine koyarken parantez kullanmak;
- $0 = 5$ ya da $0 = 0$ gibi bir denklemden, sistemin hiç çözümü olmadığını ya da sonsuz çoklukta çözümü olduğunu anlamak;
- sonsuz çoklukta çözümü olan bir sistemin çözümlerini yazmak;
- oranda paylaştırma dâhil, hikâyeleri yerine koyma yöntemiyle çözmek.

## Başlamadan önce

Bölüm 6'dan [[system-of-equations|denklem sistemleri]], [[solution-of-system|sistemin çözümü]] ve tek çözüm, çözüm yok, sonsuz çoklukta çözüm durumlarını bilmeniz gerekir. S11'den bir ifadeyi başka bir ifadede [[substitution|yerine koymayı]], parantez açmayı ve [[linear-equation|birinci dereceden denklemleri]] [[equivalent-equations|denk denklemlerle]] çözmeyi bilmeniz gerekir. Ayrıca S11, Bölüm 12'den $a = 0$ olan $ax = b$ denklemlerini de bilmeniz gerekir; orada $0 = 0$ bir [[identity|özdeşlik]]tir. S9'dan $3 : 5$ gibi bir [[ratio|oran]] gerekir.
