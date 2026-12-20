---
title: "Hangi tarife daha ucuz? Doğrularla modeller"
source: content/S14-linear-functions/10-cheaper-plan/index.md
source_hash: "2b20b4fd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir telefon şirketi iki tarife sunuyor. A tarifesinin ücreti her ay 50, ayrıca her gigabayt veri için 4. B tarifesinin ücreti her ay 110, ayrıca her gigabayt için 1. Hangi tarife daha ucuz? $x$ gigabayt için A tarifesi $4x + 50$, B tarifesi $x + 110$ tutar. @fig:mdl-opening iki tutarı doğrular olarak gösteriyor.

::: figure fig:mdl-opening {fig=s14-mdl-opening width=0.6}
$x$ gigabayt için A tarifesinin aylık tutarı $y = 4x + 50$ ve B tarifesinin aylık tutarı $y = x + 110$. Doğrular $(20, 130)$ noktasında kesişir. Bu noktanın solunda A tarifesinin doğrusu daha aşağıdadır, sağında B tarifesininki.
:::

Cevap tek bir tarife değildir. Az veri için A tarifesi daha ucuzdur, çok veri için B tarifesi daha ucuzdur. Doğruların kesiştiği 20 gigabaytta iki tarife aynı tutar. Bu bölümde böyle hikâyeleri doğrusal fonksiyonlar olarak yazacak, karşılaştıracak ve Bölüm 6, 7 ve 8'deki yöntemlerle kesiştikleri yeri bulacağız.

::: note {for=teachers}
Bölüm, doğrusal modeli bir doğrusal fonksiyon olarak, sayılarının anlamı ve anlamlı girdileriyle birlikte tanımlar. Doğrusal modellerin toplamlarının ve farklarının da doğrusal model olduğunu ispatlar. Ayrıca birimli oranları farklı iki modelden birimli oranı küçük olanın tam olarak kesişme noktasının sağında daha düşük olduğunu ispatlar. Üçüncü kısım, bir maliyetin ve bir gelirin başa baş noktasını tanımlar ve onu bir sistemin çözümü olarak bulur. Son kısım, iki oranlı bir faturayı doğruların iki parçasından kurar ve bir modelin sınırlarını gösterir. Sık görülen hatalar şunlardır: birimli oranla başlangıç değerinin yer değiştirmesi, aralıkları vermeyip yalnızca kesişme noktasını veren bir cevap, aşağı yuvarlanmış bir başa baş sayısı ve yanlış birimdeki girdiler.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- sabit oranlı bir hikâyeyi doğrusal model olarak yazmak, eğiminin ve başlangıç değerinin ne anlama geldiğini söylemek;
- bir modelin anlamlı olduğu girdileri vermek;
- iki ya da üç tarifeden hangisinin her girdi için daha ucuz olduğuna karar vermek;
- bir maliyetin ve bir gelirin başa baş noktasını ve belli sayıda ürün için kârı bulmak;
- iki oranlı bir model kurmak ve onunla problemler çözmek;
- bir modelin ne zaman hikâyeye uymadığını açıklamak.

## Başlamadan önce

Bölüm 1'den [[linear-function|doğrusal fonksiyon]]u ve başlangıç değerini bilmeniz gerekir. Bölüm 3'ten $y = mx + b$ [[slope-intercept-form|eğim-kesişim biçimi]]ni, [[rate|birimli oran]] olarak eğimi ve [[y-intercept|y-kesişimi]]ni bilmeniz gerekir. Bölüm 6, 7 ve 8'den [[system-of-equations|iki denklemli bir sistem]]i grafikle, [[substitution-method|yerine koyma yöntemi]]yle ya da [[elimination-method|yok etme yöntemi]]yle çözmeyi bilmeniz gerekir. S11'den bir sözel problemin [[model|model]]ini kurmayı ve bir [[linear-inequality|birinci dereceden eşitsizlik]] çözmeyi bilmeniz gerekir.
