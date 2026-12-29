---
title: Yapılar, teoriler ve elemanter dönüşümler
source: content/F8-model-theory/01-structures-theories/index.md
source_hash: "3ad879b5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Çift tam sayıların sıralaması, bütün tam sayıların sıralamasına benzer. Her çift sayıyı 2'ye bölersek birinci sıralama ikincisine dönüşür. Demek ki ikisinde de aynı cümleler doğrudur. Ama çift tam sayıları, @fig:mstr-opening içindeki gibi, bütün tam sayıların arasına geri koyun. 0 ve 2 sayıları üst satırda komşudur, alt satırda ise aralarında 1 noktası vardır.

::: figure fig:mstr-opening {fig=f8-mstr-opening width=0.95}
$-4$ ile $6$ arasında, çift tam sayıların sıralaması ve altında bütün tam sayıların sıralaması. Kesikli çizgiler her çift sayıyı kendisine bağlar. Üst satırda 0 ile 2 arasında hiçbir nokta yoktur, alt satırda ise 1 noktası vardır. İki satır da sonsuza kadar sürer.
:::

Demek ki çift tam sayıların tam sayılar içine içerme dönüşümü, noktaları hakkındaki bütün formüllerin doğruluğunu korumaz. İki yapı bütün cümlelerde uyuşabilir ve biri öbürünün içinde bulunabilir; yine de küçük yapının elemanları büyük yapıda özelliklerini değiştirebilir. Bu bölüm hiçbir şeyi değiştirmeyen dönüşümleri inceler. Bunlar F2'deki elemanter dönüşümlerdir.

Kısım 1.1 resimdeki iki sıralamayı ele alır ve bu cilde yön veren üç soruyu sorar. Kısım 1.2 ve 1.3, elemanlar için dile adlar ekler ve bir yapıyı bir cümle listesine çevirir. Bu listeyle Kısım 1.4 dönüşümleri genişletir, Kısım 1.5 de bir zincirin birleşimi olarak bir yapı kurar. Kısım 1.6 her büyüklükte bir model bulur, Kısım 1.7 ise tek bir büyüklükteki modelleri sayar. Kısım 1.8 bir kümenin hangi elemanları belirlediğini sorar. Kısım 1.9 tanımlanabilir kümelerden yeni elemanlar yapar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- örneklerde yapılar arasındaki bir içerme dönüşümünün elemanter olup olmadığına karar vermek ve elemanter olmadığını gösteren bir formül vermek;
- bir dile elemanlar için adlar eklemek ve bu adları yeniden kaldırmak;
- bir genişletme problemini bir cümle kümesine çevirmek ve onu kompaktlıkla çözmek;
- bir kısmi elemanter dönüşümü bütün yapının bir elemanter gömmesine genişletmek;
- verilen büyüklükte bir elemanter alt yapı ya da bir elemanter genişleme kurmak;
- Vaught testiyle bir teorinin tam olduğunu ispatlamak;
- kümeler, vektör uzayları, yoğun sıralamalar ve cebirsel kapalı cisimler için verilen büyüklükteki modelleri saymak;
- basit yapılarda bir kümenin tanımlanabilir kapanışını ve cebirsel kapanışını hesaplamak;
- tanımlanabilir bir denklik bağıntısının sınıflarıyla eleman olarak çalışmak ve gerçek bir sıralının bir sınıfın yerini tutup tutamayacağını test etmek.

## Ön koşullar

F2'den dillere, yapılara ve doğruluğa (@def:fol-structure, @def:fol-satisfaction) ve [[compactness-theorem|kompaktlığa]] (@thm:lsk-compactness) ihtiyacınız var. Tarski-Vaught testiyle birlikte [[elementary-substructure|elemanter alt yapılar]] da gerekir (@def:lsk-elementary-substructure, @thm:lsk-tarski-vaught). [[definable-set|Tanımlanabilir kümeler]] @def:dfn-definable içinde, [[complete-theory|tam teoriler]] @def:dfn-complete-theory içindedir. F3'ten sonsuz kardinallerin toplamları ve çarpımları (@thm:crd-hessenberg) gerekir. Örnekler vektör uzaylarının tabanlarını (@thm:fld-basis-exists) ve bir cismin [[transcendence-degree|aşkınlık derecesini]] (@thm:aclo-degree-invariant) kullanır.
