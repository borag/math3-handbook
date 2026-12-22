---
title: Önermeler ve doğruluk değerleri
source: content/F1-proofs/01-statements/01-truth-values.md
source_hash: "6fad5513"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İşte bir matematik kitabını dolduran türden beş cümle.

1. 7 bir asal sayıdır.
2. $2 + 2 = 5$.
3. Her gerçek sayının karesi en az 0'dır.
4. 2'den büyük her çift sayı iki asal sayının toplamıdır.
5. 90 ile 96 arasında bir asal sayı vardır.

Her cümle bir iddiada bulunur ve her iddia ya doğrudur ya yanlıştır. Birincisi doğrudur: 7'nin pozitif tam sayılar arasındaki tek bölenleri 1 ve 7'dir. İkincisi yanlıştır. Üçüncüsü doğrudur, çünkü $x^2 = x \cdot x$, aynı işaretli iki sayının çarpımıdır ya da 0'dır. Beşincisi yanlıştır: 91, $7 \cdot 13$'tür, 93, $3 \cdot 31$'dir, 95, $5 \cdot 19$'dur ve 90, 92, 94 ile 96 çifttir. Dördüncüsü 1742 tarihli Goldbach sanısıdır. Bilgisayarlar onu $4 \cdot 10^{18}$'e kadar her çift sayı için kontrol etti [@oliveiraesilva2014] ama kimsenin bir ispatı yok ve kimse onun doğru olup olmadığını bilmiyor. Yine de bu, ya doğru ya yanlış olan bir iddiadır; yalnızca hangisi olduğunu bilmiyoruz.

::: definition def:statement (Önerme)
Ya doğru ya yanlış olan, ikisi birden olmayan cümleye **önerme** (statement) denir. Bir önermenin **doğruluk değeri**, önerme doğruysa D, yanlışsa Y'dir.
:::

::: lean def:statement
:::

Demek ki beş cümlenin her biri bir önermedir. 1'den 5'e kadar olan cümlelerin doğruluk değerleri D, Y, D, bugün kimse tarafından bilinmiyor ve Y'dir. Yanlış bir önerme de yine bir önermedir: “$2 + 2 = 5$” açık bir iddiada bulunur ve bu iddia yanlıştır.

::: example ex:stmt-not-statements (Önerme olmayan cümleler)
Bu cümlelerin hiçbiri bir önerme değildir.

1. “7 bir asal sayı mıdır?” Bir soru iddiada bulunmaz.
2. “$x + 3 = 5$ denklemini çözün.” Bir komut iddiada bulunmaz.
3. “$x + 1 = 3$.” Doğruluğu $x$'e bağlıdır: cümle $x = 2$ iken doğru, $x = 5$ iken yanlıştır. $x$ bir değer alana kadar cümlenin doğruluk değeri yoktur.
4. “1000 büyük bir sayıdır.” “Büyük” sözcüğünün kesin bir anlamı yoktur, bu yüzden biz bir anlam belirleyene kadar cümle doğru ya da yanlış değildir.
:::

Örneğin üçüncü cümlesi bir ada layıktır. İçinde $x$ gibi bir harf bulunan ve harf bir değer aldığı anda önermeye dönüşen cümleye açık cümle denir. Bölüm 2 açık cümleleri, yani yüklemleri ve onları önermeye çeviren “her” ve “vardır” sözlerini inceler. “Her $x$ gerçek sayısı için $x^2 \ge 0$” bir önermedir ve doğrudur. “$x + 1 = 3$ olan bir $x$ gerçek sayısı vardır” da bir önermedir.

Bu bölümde önermelerin bütünüyle çalışırız ve içlerine bakmayız. Cebirde sayılara $x$ ve $y$ dediğimiz gibi, önermelere de küçük $p$, $q$, $r$, $s$ harfleriyle ad veririz. Örneğin $p$, “7 bir asal sayıdır” önermesi, $q$ da “$2 + 2 = 5$” önermesi olsun. O zaman $p$'nin doğruluk değeri D, $q$'nun doğruluk değeri Y'dir.

::: remark rem:stmt-liar (Önerme olamayan bir cümle)
“Bu cümle yanlıştır” cümlesi bir önerme olamaz. Doğru olsaydı söylediği geçerli olurdu, yani yanlış olurdu. Yanlış olsaydı söylediği geçersiz olurdu, yani doğru olurdu. Doğruluk değeri için yapılan her seçim diğerine götürür. Bu, yalancı paradoksudur. Matematik, bir önermenin kendi doğruluğu hakkında konuşmasına hiç izin vermeyerek bundan kaçınır.
:::

Kesin anlamlar önemlidir. “1 bir asal sayıdır” yanlış bir önermedir, çünkü asal sayı, pozitif bölenleri yalnızca 1 ve kendisi olan, 1'den büyük bir tam sayıdır ve 1, 1'den büyük değildir. Asal sayı için başka bir tanımı olan bir okuyucu cümleye başka bir doğruluk değeri verirdi. Bu yüzden her ispat, yazarın ve okuyucunun paylaştığı tanımlardan başlar ve Bölüm 3 oradan başlar.

::: pitfall pit:stmt-unknown-is-not-open
Goldbach sanısı gibi, doğruluk değerini kimsenin bilmediği bir önerme açık cümle değildir. İçinde bir değer bekleyen bir harf yoktur. Bugün doğru ya da yanlıştır ve bir ispat ya da bir karşı örnek bize hangisi olduğunu söyler. $x + 1 = 3$ gibi bir açık cümlenin ise $x$ bir değer alana kadar hiçbir doğruluk değeri yoktur.
:::

::: check chk:stmt-statements
1. Bu cümlelerden hangileri önermedir? Her önermenin doğruluk değerini yazın. (a) $3 > 5$. (b) $x^2 = 4$. (c) Kapıyı kapatın. (d) En büyük bir asal sayı vardır. (e) $10$, $4$'ün ya da $5$'in katıdır.
2. $x = 3$ olsun. $x^2 - 5x + 6 = 0$ açık cümlesi şimdi doğru bir önerme midir, yanlış bir önerme midir? $x = 4$ için ne olur?
3. Tam sayılar hakkında, doğruluk değerini bilmediğiniz bir önerme yazın.
:::
