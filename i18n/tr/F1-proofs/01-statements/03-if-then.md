---
title: Eğer-ise ve ancak ve ancak
source: content/F1-proofs/01-statements/03-if-then.md
source_hash: "6f23ead2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir arkadaşınız size söz veriyor: “Yarın yağmur yağarsa şemsiyemi alırım.” Yarın gelir ve @fig:stmt-promise-cases içinde gösterildiği gibi dört durumdan biri olur. Yağmur yağar ve arkadaşınız şemsiyeyi alır. Yağmur yağar ve arkadaşınız şemsiyeyi evde bırakır. Hava kuru olur ve arkadaşınız yine de şemsiyeyi alır. Hava kuru olur ve şemsiye evde kalır. Hangi durumlarda arkadaşınız sözünü bozmuştur?

::: figure fig:stmt-promise-cases {fig=f1-promise-cases width=1}
“Yağmur yağarsa şemsiyemi alırım” sözünün dört durumu. Yalnızca (b) durumu, yani yağmur var ama şemsiye yok, sözü bozar. (c) ve (d) durumlarında yağmur yağmaz ve söz kuru günler hakkında bir şey söylemez, bu yüzden tutulmuş olur.
:::

Yalnızca ikinci durumda. İlk durumda söz tutulmuştur. Son iki durumda yağmur yağmamıştır ve söz kuru günler hakkında bir iddia taşımaz: arkadaşınız şemsiye alabilir ya da almayabilir. Bozulmamış bir söz tutulmuş sayılır. Matematik “eğer” sözcüğü için aynı tercihi yapar.

::: definition def:implication (Koşullu önerme)
$p$ ve $q$ birer önerme olsun. “Eğer $p$ ise $q$” ya da “$p$, $q$'yu gerektirir” diye okunan $p \Rightarrow q$ **koşullu önerme** (implication), $p$ doğru ve $q$ yanlış olduğunda yanlış, diğer üç durumda doğru olan önermedir. $p \Rightarrow q$ içinde $p$ önermesine hipotez, $q$ önermesine hüküm denir.
:::

::: lean def:implication
:::

| $p$ | $q$ | $p \Rightarrow q$ |
| --- | --- | --- |
| D | D | D |
| D | Y | Y |
| Y | D | D |
| Y | Y | D |

Son iki satır çoğu okuru önce şaşırtır: hipotez yanlış olduğunda, hüküm ne olursa olsun koşullu önerme doğrudur. İşte matematikten gelen gerekçe. “Her $n$ tam sayısı için $n > 2$ ise $n^2 > 4$” önermesinin doğru olmasını istiyoruz. Bu önerme her $n$ tam sayısı için bir koşullu önerme kurar ve hepsi doğru olmalıdır.

1. $n = 3$ için koşullu önerme “$3 > 2$ ise $9 > 4$” olur. İki parça da doğrudur: ilk satır.
2. $n = 1$ için “$1 > 2$ ise $1 > 4$” olur. İki parça da yanlıştır: son satır.
3. $n = -3$ için “$-3 > 2$ ise $9 > 4$” olur. Hipotez yanlış, hüküm doğrudur: üçüncü satır.

Üçüncü ya da son satır Y verseydi, $n = -3$ ya da $n = 1$ yüzünden bütün tam sayılar hakkındaki önerme yanlış olurdu. Oysa önerme doğrudur: 2'den büyük hiçbir tam sayının karesi 4 ya da daha az değildir. Demek ki hipotezi yanlış olan satırlar D vermelidir. Bir koşullu önerme yalnızca hipotezinin geçerli olduğu durumlar hakkında bir şey iddia eder.

::: example ex:stmt-implications (Koşullu önermeler ve doğruluk değerleri)
1. “$2 + 2 = 4$ ise 7 asaldır” doğrudur: ilk satır.
2. “7 asal ise $7$ çifttir” yanlıştır: ikinci satır.
3. “$2 + 2 = 5$ ise 7 çifttir” doğrudur: son satır.
4. “$2 + 2 = 4$ ise Ay'da hava yoktur” iki parçanın birbiriyle ilgisi olmasa da ilk satıra göre doğrudur.
:::

Dördüncü örnek, $p \Rightarrow q$ önermesinin $p$'nin $q$'ya yol açtığını ya da $q$'nun $p$'den bir nedenle çıktığını söylemediğini gösterir. Yalnızca “$p$ doğru ve $q$ yanlış” durumunun olmadığını söyler. Bir ispatta koşullu önerme için her zaman bir neden veririz ama koşullu önermenin doğruluğu nedene bağlı değildir.

## Bağlaçların resimleri

Bir resim, dört tabloyu hatırlamaya yardım eder. Olabilecek bütün durumları, örneğin bir yılın bütün günlerini, bir dikdörtgenin noktaları olarak düşünün. $p$ önermesi bazı günlerde doğrudur, bu günler dikdörtgenin bir $P$ bölgesidir. $q$ ise bir $Q$ bölgesinin günlerinde doğrudur. O zaman $p$ ve $q$ ile kurulan her formül bir bölgede doğrudur, buna doğruluk kümesi denir ve @fig:stmt-venn-connectives bunları boyalı gösterir. Değilleme $P$'nin dışında doğrudur. Tümel evetleme $P$ ile $Q$'nun çakıştığı yerde, tikel evetleme ise ikisinden en az birinin noktayı kapladığı yerde doğrudur. $p \Rightarrow q$ yalnızca $P$'nin $Q$ dışında kalan kısmında, yani yağmurlu ve şemsiyesiz günlerde yanlıştır; bu yüzden başka her yerde doğrudur.

::: figure fig:stmt-venn-connectives {fig=f1-venn-connectives width=1}
Dört formülün doğruluk kümeleri. Her panelde dikdörtgen bütün durumları, soldaki $P$ diski $p$'nin doğru olduğu durumları, sağdaki $Q$ diski ise $q$'nun doğru olduğu durumları içerir. Boyalı bölge formülün doğru olduğu yerdir. (d) $p \Rightarrow q$ koşullu önermesi yalnızca $P$'nin $Q$ dışında kalan kısmında yanlıştır.
:::

$p \Rightarrow q$ resmi onu görmenin ikinci bir yolunu verir: koşullu önerme bütün durumlarda ancak ve ancak $P$, $Q$'nun içinde kalıyorsa doğrudur. Bölüm 4 bu resmi kümeler diline çevirir.

## “Eğer” demenin birçok yolu

Matematik $p \Rightarrow q$ önermesini birçok biçimde söyler. Aşağıdaki altı cümlenin hepsi aynı anlama gelir.

1. Eğer $p$ ise $q$.
2. $p$ olduğunda $q$.
3. Ancak $q$ ise $p$.
4. $p$, $q$ için yeterlidir.
5. $q$, $p$ için gereklidir.
6. $p$ olduğu her durumda $q$.

Üçüncü biçim, okurların en sık yanlış okuduğu biçimdir. “Bir sayı ancak çiftse 4'e bölünür” cümlesi şunu söyler: bir sayı 4'e bölünüyorsa çifttir. Her çift sayının 4'e bölündüğünü söylemez. “Ancak” sözcüğü iddiayı öbür tarafa taşır: çift olmak 4'e bölünmek için gereklidir, çünkü o olmadan bölünme olamaz. “Olmadıkça” sözcüğü bir biçim daha verir: “$q$ olmadıkça $p$”, $\neg q \Rightarrow p$ demektir. “Girdi bir sayı olmadıkça program durur” şu demektir: girdi bir sayı değilse program durur.

## Karşıt ve iki yönlü koşullu önerme

$p \Rightarrow q$ önermesinin iki parçasının yerini değiştirirseniz $q \Rightarrow p$ elde edersiniz, buna $p \Rightarrow q$ önermesinin **karşıt**ı (converse) denir. Bir koşullu önermenin ve karşıtının doğruluk değerleri farklı olabilir. Bir $n$ tam sayısı için “$n$, 4'e bölünüyorsa $n$ çifttir” koşullu önermesi her $n$ için doğrudur. Karşıtı olan “$n$ çiftse $n$, 4'e bölünür” önermesi $n = 6$ için yanlıştır. Bir koşullu önerme ve karşıtı birlikte doğru olduğunda, onları bir bağlaç daha ile birleştiririz.

::: definition def:stmt-biconditional (İki yönlü koşullu önerme)
$p$ ve $q$ birer önerme olsun. “$p$ ancak ve ancak $q$” diye okunan $p \Leftrightarrow q$ **iki yönlü koşullu önerme** (biconditional), $p$ ile $q$'nun doğruluk değerleri aynı olduğunda doğru, farklı olduğunda yanlış olan önermedir.
:::

::: lean def:stmt-biconditional
:::

| $p$ | $q$ | $p \Leftrightarrow q$ |
| --- | --- | --- |
| D | D | D |
| D | Y | Y |
| Y | D | Y |
| Y | Y | D |

Ad ne yaptığını söyler. “$q$ ise $p$” ifadesi $q \Rightarrow p$, “ancak $q$ ise $p$” ifadesi $p \Rightarrow q$ demektir. Dolayısıyla “$p$ ancak ve ancak $q$” iki koşullu önermenin birlikteliğidir ve @sec:equivalence yukarıdaki tablonun $(p \Rightarrow q) \wedge (q \Rightarrow p)$ tablosu olduğunu ispatlar. İngilizce kitaplar “if and only if” ifadesini “iff” diye kısaltır ve aynı önerme için “$p$, $q$ için gerekli ve yeterlidir” der. Bir tanım çoğu zaman “ancak ve ancak” demek istediği yerde “ise” kullanır. “Bir tam sayı, bir tam sayının iki katıysa çifttir” cümlesi çift tam sayıları tanımlar, yani bir tam sayının iki katı olmayan tam sayılar çift değildir.

::: example ex:stmt-iff (İki yönlü koşullu önermeler)
1. “Bir doğal sayı ancak ve ancak son basamağı 0 ise 10'a bölünür” her doğal sayı için doğrudur.
2. Bir $x$ gerçek sayısı için “$x^2 = 1$ ancak ve ancak $x = 1$” önermesi $x = -1$ için yanlıştır: sol taraf doğru, sağ taraf yanlıştır.
3. Bir $n$ tam sayısı için “$n$ ancak ve ancak $n^2$ çiftse çifttir” her $n$ için doğrudur. Bölüm 3 bunu ispatlar.
:::

::: pitfall pit:stmt-converse
Bir koşullu önermeyi okurken en sık yapılan hata, onun karşıtını okumaktır. “Bir fonksiyon türevlenebilirse süreklidir” analizin bir teoremidir; “bir fonksiyon sürekliyse türevlenebilirdir” yanlıştır. Bir koşullu önermeyi kullanmadan önce hipotezini ve hükmünü bulun ve bildiğinizin hipotez olduğunu kontrol edin.
:::

::: pitfall pit:stmt-only-if
“Ancak $q$ ise $p$” ifadesi “$q \Rightarrow p$” değildir. Biçimi bildiğiniz bir durumda deneyin: “sınavı ancak sınava girerseniz geçersiniz” doğrudur ama “sınava girerseniz geçersiniz” doğru değildir.
:::

::: check chk:stmt-if-then
1. “$3 < 2$ ise $3 = 5$” ve “$3 < 2$ ancak ve ancak $3 = 5$” önermelerinin doğruluk değerlerini bulun.
2. “Bir üçgen ancak ikizkenarsa eşkenardır” cümlesini “eğer ... ise ...” biçiminde yazın. Karşıtını yazın. İkisinden hangisi doğrudur?
3. $p$ ve $q$'nun hangi doğruluk değerleri için $p \Rightarrow q$ doğru ve $q \Rightarrow p$ yanlıştır?
4. “Tatlıyı ancak tabağınızı bitirirseniz alırsınız” sözü veriliyor. Tabağınızı bitiriyorsunuz ve tatlı almıyorsunuz. Söz bozulmuş mudur?
:::
