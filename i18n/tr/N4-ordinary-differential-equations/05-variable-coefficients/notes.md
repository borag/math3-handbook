---
title: Notlar
source: content/N4-ordinary-differential-equations/05-variable-coefficients/notes.md
source_hash: "850e5b32"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Hoëné Wroński, Lagrange'ın analitik fonksiyonlar teorisine karşı yazdığı 1812 tarihli kitabında, bir fonksiyon kümesinden kurulan determinantları kullandı. Thomas Muir'in determinantlar tarihi bunları şöyle anlatır: satırları fonksiyonların ardışık farklarıdır ve bir yerde farkların yerine diferansiyeller geçer [@muir1906]. Satırlarında türevler bulunan @def:lvar-wronskian determinantı, bugün Wroński'nin adını taşır.

Niels Henrik Abel, @eq:lvar-abel-two formülünü 1827'de belirli integraller üzerine yazdığı bir makalede buldu [@abel1827]. $y'' + p y' + q y = 0$ denkleminin iki çözümü $y_1$, $y_2$ için $q$'yu yok etti ve integral aldı. Bu, $y_1 y_2' - y_2 y_1' = C e^{-\int p}$ sonucunu verdi. Bu, @exr:lvar-abel-direct alıştırmasındaki akıl yürütmedir. Özdeşliği, böyle denklemleri çözen belirli integraller arasındaki bağıntıları bulmak için kullandı. Joseph Liouville, bu biçimi $n$. mertebeden denklemler için 1838'de ispatladı [@liouville1838].

Émile Mathieu, @eq:lvar-mathieu denklemiyle 1868'de, elips biçimli sınırı olan bir zarın titreşimlerini incelerken karşılaştı [@mathieu1868]. Eliptik koordinatlarda dalga denklemi değişkenlerine ayrılır ve açısal çarpan $P$, $P'' + (R - 2h^2 \cos 2\alpha) P = 0$ denklemini sağlar. Bu, sabitler için başka adlar kullanılmış hâliyle @eq:lvar-mathieu denklemidir.

George William Hill, Ay'ın yörüngesinin Dünya'ya en yakın noktası olan yerberi noktasının hareketini inceledi. Uzun makalesi 1877'de ayrı bir yayın olarak çıktı ve 1886'da Acta Mathematica'da yeniden yayımlandı [@hill1886]. Problemi, katsayısı zamana bağlı bir kosinüs serisi olan ikinci mertebeden bir doğrusal denkleme indirgedi. Çözümü, @exr:lvar-hill-paper alıştırmasındaki gibi, üstel fonksiyonların bir serisi olarak yazdı ve katsayılar için sonsuz sayıda doğrusal denklem elde etti. Bunların determinantı sonsuz mertebedendir. Hill, $c$ üssü üzerindeki koşulun $\sin^2 \frac{\pi c}{2} = \nabla(0) \sin^2 \frac{\pi \sqrt{\theta_0}}{2}$ biçimini aldığını gösterdi. Burada $\nabla(0)$, bu determinantın $c = 0$ için değeri, $\theta_0$ ise katsayının sabit terimidir. $c$'nin gerçek olması için ölçütü de ifade etti. Bu ölçüt çözümün sınırlı kalıp kalmadığını belirler ve @thm:lvar-hill teoreminin içeriğidir.

Gaston Floquet, 1883'te katsayılarının ortak bir periyodu olan, herhangi mertebeden bir doğrusal denklemi ele aldı [@floquet1883]. Bir periyodun bir temel sisteme uyguladığı doğrusal dönüşümün çarpanları için $n$. dereceden denklemi kurdu ve her $s$ kökü için $f(t + T) = s f(t)$ özelliğini taşıyan bir çözüm bulunduğunu gösterdi. Katlı kökler için, @exr:lvar-floquet-paper alıştırmasındaki gibi, $t$'nin polinomları ortaya çıkar. Yöntemi, Fuchs'un doğrusal denklemler üzerine çalışmasını izledi.

## Buradan nereye

Bölüm 6, analitik katsayılı denklemlerin çözümlerini kuvvet serileri olarak bulur. @fig:lvar-basis içindeki Airy fonksiyonları ve @ex:lvar-legendre örneğindeki Legendre polinomları bundan çıkar. @eq:lvar-euler-cauchy ile verilen Euler-Cauchy denklemi ise düzgün tekil noktanın modelidir. Bölüm 7, @eq:lvar-green Green fonksiyonunu başlangıç koşulları yerine iki uçtaki sınır koşullarıyla kullanır. Bölüm 8, Sturm'un karşılaştırma teoremini ispatlar. Bu teorem, @sec:lvar-second-order kısmındaki sıfırların iç içe geçmesini ve @exr:lvar-euler-cauchy-solve alıştırmasındaki salınan çözümlerin sıfırlarını verir. İspatında Wronskiyen kullanılır.

Bölüm 9, doğrusal olmayan bir sistemi bir çözüm boyunca doğrusallaştırır. Bir denge noktasında doğrusal sistemin katsayıları sabittir. Ama bir periyodik yörünge boyunca sistem, @sec:lvar-floquet kısmındaki gibi periyodik bir sistemdir. O zaman çarpanlardan biri, yörünge boyunca kaymadan gelen $1$'dir ve öteki çarpanlar yörüngenin kararlılığını belirler. Bölüm 12 ve dinamik sistemler cildi bunu limit çevrimler için kullanır. Hill denkleminin kararlılık haritaları, Mathieu fonksiyonlarının eliptik bölgelerdeki ve periyodik ortamlardaki dalgaları anlattığı matematiksel fizik cildinde geri döner.

## Başka kitaplar

[@teschl2012, Bölüm 3], değişken katsayılı doğrusal sistemleri, esas matris çözümü, Liouville formülünü ve Floquet teorisini, ana örnek olarak Hill denklemiyle işler. [@hirsch2013, Bölüm 7], değişken katsayılı bir doğrusal sistemle, doğrusal olmayan bir sistemin bir çözümü boyunca varyasyonel denklem olarak karşılaşır.

Mathlib'de iki fonksiyonun Wronskiyeni tanımlı değildir. Ama bu, $2 \times 2$ bir matrisin `Matrix.det` determinantıdır ve `Matrix.det_fin_two_of` onu açar. @exr:lvar-lean bunu kullanır. Bir matrisin üsteli `NormedSpace.exp` ile verilir ve `Matrix.exp_add_of_commute`, birbiriyle değişmeli matrisler için $e^{A + B} = e^A e^B$ eşitliğini verir. @exr:lvar-scalar-multiple bu olguya dayanır [@mathlib2026].
