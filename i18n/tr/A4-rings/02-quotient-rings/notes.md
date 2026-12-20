---
title: Notlar
source: content/A4-rings/02-quotient-rings/notes.md
source_hash: "da7a5903"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Bir polinom modülünde hesap yapmak, halka kavramından daha eskidir. Cauchy 1847'de karmaşık sayıları, $x^2 + 1$ modülünde hesaplanan gerçek polinomlar olarak tanımladı. Bu, @ex:rquo-complex ile verilen örnektir. Kronecker 1887'de yöntemi genel hâle getirdi [@kronecker1887]. Cebirsel sayıların yerine, bir asal ile bir polinom gibi modül sistemleri modülünde alınan polinom sınıflarını koydu. Böylece bir polinomun kökleri için bir cismin var olduğunu önceden ispatlamadan bu köklerle hesap yapabildi. @thm:rquo-adjoin-root onun kurulumunun modern sözcüklerle anlatımıdır ve @exr:rquo-kronecker onun kurduğu ortamı izler.

Steinitz 1910'da cisimlerin soyut teorisini kurdu [@steinitz1910]. Bir kökün eklenmesini, her cismi her polinomun parçalandığı bir cismin parçası yapmak için kullandı. Emmy Noether 1920'lerde ideal teorisine ve izomorfizma teoremlerine genel biçimlerini verdi ve 1927 tarihli makalesi [@noether1927] bunları modüller için ifade eder. Asal ve maksimal idealler, Dedekind'in başlattığı cebirsel tam sayılar halkalarının ideal teorisinden gelir.

Krull 1929'da, birim elemanlı bir değişmeli halkanın her has idealinin bir maksimal idealin içinde yer aldığını ispatladı [@krull1929]. İspatında iyi sıralama teoremini kullandı. 1935 tarihli Zorn lemması [@zorn1935], @prop:rquo-maximal-exists için kısa ispatı verdi ve bu ispat bugün standart ispattır.

## Buradan nereye

Bölüm 3 tamlık bölgelerini inceler ve bir tamlık bölgesinin kesirler cismini kurar. Bölüm 4, $\mathbb{Z}$ ve $F[x]$ örneklerindeki gibi her idealin ne zaman esas ideal olduğunu sorar ve asal çarpanlara ayırmak için maksimal idealleri kullanır. Bölüm 6, $F[x]/(f)$ bir cisim olsun diye indirgenemez polinomlar için ölçütler verir. Bölüm 7, $I$ ve $J$ aralarında asal olduğunda $R/(IJ)$ bölüm halkasını bir çarpıma ayırır. Bölüm 11, her ideal zincirinin durduğu halkaları inceler ve noktalarla maksimal idealler arasındaki bağa geri döner.

A5, @thm:rquo-adjoin-root ile başlar. Bir polinomun parçalanma cismini kurmak için kökleri tek tek ekler ve her asal kuvvet için $p^n$ elemanlı bir sonlu cisim kurar. Değişmeli cebir, bir halkanın asal ideallerinin kümesini bir uzay olarak ele alır ve @fig:rquo-spec-z bunun ilk resmidir.

## Başka kitaplar

[@dummitfoote2004, Bölüm 7] bölüm halkalarını tanımlar, halkalar için izomorfizma teoremlerini ispatlar ve asal ve maksimal idealleri çok sayıda örnekle inceler. Aynı kitabın Bölüm 13'ü, $F[x]/(f)$ halkasını, $f$ polinomunun bir kökünü içeren bir cisim olarak kurar. [@dummitfoote2004, Bölüm 9] polinom halkalarını inceler ve $\mathbb{Z}[x]$ halkasının asal ideallerini verir.
