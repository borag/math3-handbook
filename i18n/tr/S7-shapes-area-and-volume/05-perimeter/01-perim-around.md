---
title: Çevresini dolaşmak
source: content/S7-shapes-area-and-volume/05-perimeter/01-perim-around.md
source_hash: "543d30f4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Parmağınızı bu sayfanın bir köşesine koyun. Onu sayfanın kenarı boyunca, köşeye geri dönene kadar, tam çevresinde gezdirin. Parmağınız sayfanın dört kenarı boyunca ilerledi. Bu yolun uzunluğu sayfanın çevre uzunluğudur.

## Bir şeklin çevresinin uzunluğu

Bir düzlemsel şeklin **çevre uzunluğu**, kenarının tam çevresindeki uzunluğudur. Bulmak için kenarın bir noktasından başlayın, şeklin çevresini bir kez dolaşın ve başladığınız yere dönün. Yolun uzunluğu çevre uzunluğudur.

Çevre uzunluğu bir [[length|uzunluktur]]. Bu yüzden onu her uzunluk gibi santimetre, metre ya da milimetre ile ölçeriz. İngilizcedeki “perimeter” sözcüğü Yunancadan gelir: “peri” “çevresinde”, “meter” “ölçü” demektir.

Şekil bir [[polygon|çokgen]] ise kenarı doğru parçalarından oluşur. O zaman çevredeki yol her kenar boyunca bir kez ilerler. Bu yüzden bir çokgenin çevre uzunluğu kenar uzunluklarının toplamıdır.

@fig:perim-walk iki şeklin çevresini dolaşan bir karınca gösteriyor. Karınca noktadan başlar ve oklara uyar.

::: figure fig:perim-walk {fig=s7-perim-walk width=0.85}
Bir karınca iki şeklin çevresini noktadan başlayarak oklar boyunca dolaşır. (a) Kenarları 4 cm, 5 cm ve 3 cm olan bir üçgen. (b) Kenarları 4 cm, 2 cm, 2.5 cm, 2.5 cm ve 2 cm olan bir ev şekli.
:::

::: example ex:perim-triangle (Bir üçgenin çevresi)
@fig:perim-walk içindeki üçgenin kenarları 4 cm, 5 cm ve 3 cm'dir. Karınca altta 4 cm yürür, sonra uzun kenar boyunca 5 cm yürür, sonra başlangıca doğru 3 cm iner. Böylece çevre uzunluğu $4 + 5 + 3 = 12$ cm olur.
:::

::: example ex:perim-house (Bir evin çevresi)
Ev şeklinin beş kenarı vardır: 4 cm, 2 cm, 2.5 cm, 2.5 cm ve 2 cm. Onları yürüyüş sırasına göre toplayın. Çatının iki kenarı 2.5 cm'dir ve birlikte 5 cm eder. Öbür üç kenar $4 + 2 + 2 = 8$ cm eder. Böylece çevre uzunluğu $5 + 8 = 13$ cm olur.
:::

::: pitfall pit:perim-forgot-side (Unutulan bir kenar)
Canan ev şeklinin çevre uzunluğunu bulmaya çalışıyor. $4 + 2 + 2.5 + 2.5 = 11$ cm buluyor. Başlangıcı işaretlemediği için 2 cm'lik sol kenarı unuttu. Karıncanın yaptığı gibi başlangıca bir nokta koyun. Her kenarı eklerken işaretleyin ve noktaya geri döndüğünüzde durun. Çevre uzunluğu 13 cm'dir.
:::

## Eğri şekiller ve bir ip

Bir yaprağın düz kenarı yoktur, bu yüzden kenarları cetvelle toplayamazsınız. Ama bir ip parçası bükülebilir. İpi yaprağın kenarı boyunca, uçtan başlayıp tam çevresini dolaşarak yine uca kadar yerleştirin. İpi başlangıcıyla buluştuğu noktada tutun. Sonra ipi düz çekin ve bir cetvelin yanına koyun. @fig:perim-string içindeki resme bakın.

::: figure fig:perim-string {fig=s7-perim-string width=0.85}
(a) Kesik çizgiyle çizilmiş bir ip, bir yaprağın tam çevresini noktadan noktaya dolaşıyor. (b) Aynı ip bir cetvel üzerinde düz çekilmiş. 17 cm çizgisine ulaşıyor.
:::

İp, yaprağın kenarı kadar uzundur. 17 cm çizgisine ulaşıyor, bu yüzden yaprağın çevre uzunluğu yaklaşık 17 cm'dir. “Yaklaşık” deriz, çünkü ip her yerde kenarın tam üzerinde durmaz.

Bir tabağın, bir madenî paranın ya da bir kutunun çevre uzunluğunu da aynı biçimde ölçebilirsiniz. Bir dairenin çevre uzunluğunun kendi adı vardır: [[circumference>]]. Bunun kuralını Bölüm 8'de bulacaksınız.

## Kareli kâğıtta çevre uzunluğu

Kareleri 1 cm olan kareli kâğıtta her karenin kenarı 1 cm uzunluğundadır. Bu yüzden bir şekil kâğıdın çizgilerini izliyorsa çevre uzunluğunu sayabilirsiniz. Şeklin sınırında bulunan kare kenarlarını sayın, her santimetre için bir kenar. @fig:perim-edges içindeki (a) resmine bakın.

::: figure fig:perim-edges {fig=s7-perim-edges width=0.9}
Kareleri 1 cm olan kareli kâğıtta 4 kareye 3 karelik bir dikdörtgen. (a) Çevresindeki 14 kenar, 1'den 14'e numaralanmış. (b) Eren bunun yerine sınır boyundaki 10 kareyi numaralandırıyor.
:::

::: example ex:perim-count-edges (Kenarları sayın)
@fig:perim-edges içindeki (a) resminde yer alan dikdörtgen 4 kare uzunluğunda ve 3 kare yüksekliğindedir. Sol alt köşeden başlayın ve çevresini dolaşın. Altta 4 kenar, sağ yanda yukarı doğru 3 kenar, üstte 4 kenar ve sol yanda aşağı doğru 3 kenar vardır. Böylece çevre uzunluğu $4 + 3 + 4 + 3 = 14$ cm olur.
:::

::: pitfall pit:perim-count-squares (Kareleri değil, kenarları sayın)
Eren, @fig:perim-edges içindeki (b) resminde olduğu gibi dikdörtgenin sınırı boyundaki kareleri sayıyor ve 10 buluyor. Ama çevre uzunluğu bir uzunluktur, bu yüzden kareleri değil, 1 cm'lik uzunlukları sayarız. Bir köşedeki karenin sınırda iki kenarı vardır, köşenin her yanında bir tane. Eren her köşe karesini bir kez saydı, bu yüzden 4 kenar eksik kaldı: $10 + 4 = 14$.
:::

::: check chk:perim-around
1. Kenarları 6 cm, 8 cm ve 10 cm olan bir üçgenin çevre uzunluğu kaçtır?
2. Beş kenarlı bir şeklin kenarları 3 cm, 4.5 cm, 2 cm, 3 cm ve 1.5 cm'dir. Çevre uzunluğu kaçtır?
3. Kareleri 1 cm olan kareli kâğıtta bir dikdörtgen 5 kare uzunluğunda ve 2 kare yüksekliğindedir. Çevre uzunluğunu sayın.
4. Yuvarlak bir kutunun düz kenarı yoktur. Çevre uzunluğunu ölçmenin iki yolunu söyleyin.
:::
