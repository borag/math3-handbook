---
title: Cetvel ve pergelle çizimler
source: content/A5-galois-theory/03-ruler-compass/index.md
source_hash: "d976e1ad"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Yunan geometriciler, kimsenin cetvel ve pergelle çözemediği üç problem bıraktı: bir küpün hacmini iki katına çıkarmak, bir açıyı üçe bölmek ve bir daireyi kareleştirmek (@fig:rcc-opening). İki bin yıl boyunca insanlar denedi ve başaramadı. 1837'de Pierre Wantzel ilk ikisinin yapılamayacağını gösterdi. Onun ispatı, cisim genişlemelerinin derecelerini saymaktır.

::: figure fig:rcc-opening {fig=a5-rcc-opening width=0.95}
Üç problem. Solda: ayrıtı 1 olan bir küp ve hacmi 2 olan, ayrıtı $\sqrt[3]{2}$ olan bir küp. Ortada: $60^\circ$'lik bir açı ve onun üçte biri olan $20^\circ$. Sağda: yarıçapı 1 olan bir daire ve alanı onunkine eşit, kenarı $\sqrt\pi$ olan bir kare.
:::

Fikir tek satıra sığar. Cetvel ve pergelle atılan her adım, derecesi 1 ya da 2 olan bir denklemi çözer. Bu yüzden çizebildiğimiz her uzunluk, her adımının derecesi 2 olan bir cisim kulesinin tepesinde yer alır ve onun $\mathbb{Q}$ üzerindeki derecesi 2'nin bir kuvvetidir. $\sqrt[3]{2}$ sayısının derecesi 3'tür ve 3, 2'nin kuvveti değildir.

S16, Bölüm 11 cevapları ifade etti ve ispatları bu bölüme bıraktı. Çizilebilir sayıların karekök almaya göre kapalı bir cisim oluşturduğunu ve bunların tam olarak ikinci dereceden genişlemeler kulelerinin tepesindeki sayılar olduğunu ispatlıyoruz. Bundan şu sonuçlar çıkar: küpün hacmi iki katına çıkarılamaz ve $60^\circ$'lik açı üçe bölünemez. $\pi$'nin aşkın olduğunu söyleyen Lindemann teoremi daire problemini kapatır. Onu ispatsız veriyoruz. Aynı derece sayımı, hangi düzgün çokgenlerin çizilebildiğini de söyler: düzgün yedigen çizilemez ve düzgün $n$-gen için $n$'nin, 2'nin bir kuvveti ile birbirinden farklı Fermat asallarının çarpımı olması gerekir. Son kısım, derece saymanın nerede durduğunu gösterir. Derecesi 4 olan bazı sayılar çizilebilir değildir ve bunu ancak Bölüm 6'daki Galois grubu söyleyebilir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- çizilebilir sayıları, $\mathbb{Q}$ üzerindeki ikinci dereceden genişlemeler kulelerinin tepesindeki sayılar olarak betimlemek;
- çizilebilir bir sayının derecesinin 2'nin bir kuvveti olduğunu ispatlamak ve bunu bir uzunluğun ya da bir açının çizilemeyeceğini göstermek için kullanmak;
- küpün hacminin iki katına çıkarılamayacağını ve $60^\circ$'lik açının üçe bölünemeyeceğini ispatlamak;
- $\cos 72^\circ = (\sqrt 5 - 1)/4$ değerinden düzgün beşgeni çizmek ve düzgün yedigenin ve düzgün 9-genin çizilemeyeceğini ispatlamak;
- düzgün $n$-gen için $n$ üzerindeki koşulu söylemek ve bu bölümün koşulun hangi kısmını ispatladığını belirtmek.

## Ön koşullar

S16, Bölüm 11'den cetvel ve pergelin kuralları (@sec:cns-rules) ve [[constructible-length|çizilebilir uzunluklar]] (@thm:cns-field) gerekir. Bölüm 1'den [[extension-degree|genişlemenin derecesi]], [[algebraic-degree|cebirsel bir elemanın derecesi]] ve kule yasası ile onun derecelerin birbirini böldüğünü söyleyen sonucu (@cor:fext-degree-divides) gerekir. A4, Bölüm 6'dan indirgenemez kübikler için test (@thm:irrt-degree-three) ve Eisenstein ölçütü (@thm:irrt-eisenstein) gerekir. F1'den [[euler-phi|Euler phi fonksiyonu]] gerekir.
