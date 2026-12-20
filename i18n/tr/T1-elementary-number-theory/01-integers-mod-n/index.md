---
title: "$\\mathbb{Z}/n\\mathbb{Z}$ halkası ve tersinir elemanlar grubu"
source: content/T1-elementary-number-theory/01-integers-mod-n/index.md
source_hash: "fd68b018"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$0, 1, \dots, 11$ sayılarının 12 modülündeki çarpımlarını @fig:zn-opening içindeki gibi bir tabloya yazın. Dört satır, yani 1, 5, 7 ve 11'in satırları, her kalanı birer kez içerir; bu yüzden bu sayıların her birinin 12 modülünde bir tersi vardır. Diğer satırlarda değerler tekrarlanır ve 0'a ilk sütundan başka yerlerde de ulaşılır: $3 \cdot 4 = 12 \equiv 0$, oysa çarpanlardan hiçbiri 0 değildir. Böylece 12 modülündeki kalanlar iki türe ayrılır. Bazıları bir denkliğin iki yanından sadeleştirilebilir, bazıları sadeleştirilemez.

::: figure fig:zn-opening {fig=t1-zn-opening width=0.85}
12 modülünde çarpımlar. $a$ satırı ile $b$ sütunundaki hücrede $ab \bmod 12$ yazılıdır. 1, 5, 7 ve 11 tersinir elemanlarının satırları (mavi) her kalanı birer kez içerir. Sıfırdan farklı diğer satırlarda turuncu bir hücre, sıfırdan farklı iki çarpanın 0 olan çarpımını gösterir.
:::

F1'de denklikleri, $n$ modülünde tersleri, Fermat ve Euler teoremlerini ve Çin kalan teoremini gördünüz. Bu bölüm bu bilgileri tek bir nesnede toplar: kalan sınıflarının toplamları ve çarpımlarıyla birlikte $\mathbb{Z}/n\mathbb{Z}$ kümesi. Sonra şu soruları sorar. Hangi doğrusal denklikleri çözebiliriz ve bunların kaç çözümü vardır? Bir polinomun $n$ modülünde kaç kökü olabilir? Bir $p$ asalı modülündeki kökler $p^2$, $p^3$ ve sonraki kuvvetler modülündeki kökleri nasıl verir? Ve $n$ yüzlerce basamaklı olduğunda bir bilgisayar bütün bunları ne kadar hızlı yapabilir?

Bu soruların cevapları bütün kitabın araçlarıdır. Bir dönüşüm olarak okunan Çin kalan teoremi, $n$ modülündeki her soruyu asal kuvvetleri modülündeki sorulara ayırır. Lagrange teoremi bir asal modülündeki köklerin sayısını sınırlar ve Wilson teoremini verir. Hensel yükseltmesi bir asaldan onun kuvvetlerine tırmanır. Bölümün Go paketi `modarith` hesapları yapar; Bölüm 2, 3, 4, 11 ve 12 bu paketi içe aktarır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $\mathbb{Z}/n\mathbb{Z}$ içinde hesap yapmak ve tersinir elemanları sıfır bölenlerden en büyük ortak bölen yardımıyla ayırt etmek;
- bir $ax \equiv b \pmod{n}$ doğrusal denkliğinin çözümü olup olmadığına karar vermek ve bütün çözümlerini bulmak;
- bir denklik sistemini, modüller aralarında asal olmadığında da çözmek;
- $n$ modülündeki bir denkliğin çözüm sayısını, asal kuvvetleri modülündeki çözüm sayılarından Çin kalan teoremiyle bulmak;
- bir polinomun bir asal modülündeki kök sayısını sınırlamak, Wilson teoremini ve karşıtını ispatlamak;
- $p$ modülündeki bir kökü $p^k$ modülündeki bir köke yükseltmek;
- kuvvetleri, tersleri ve sistemlerin çözümlerini az işlemle hesaplamak ve işlemleri saymak.

## Ön koşullar

F1'deki Bölüm 8'den [[divides|bölünebilirlik]] ve [[remainder|kalan]], [[greatest-common-divisor|en büyük ortak bölen]], [[bezout-identity|Bézout özdeşliği]] ve [[extended-euclidean-algorithm|genişletilmiş Öklid algoritması]] gerekir. Bölüm 9'dan [[prime|asallar]] ve [[euclid-lemma|Öklid lemması]], [[congruence|denklikler]] ve [[residue-class|kalan sınıfları]] ile [[modular-inverse|$n$ modülünde tersler]] gerekir. Aynı bölümden [[fermat-little-theorem|Fermat'nın küçük teoremi]], [[euler-phi|Euler phi fonksiyonu]], [[euler-theorem|Euler teoremi]] ve [[chinese-remainder-theorem|Çin kalan teoremi]] de gerekir. @sec:zn-residues [[quotient-set|bölüm kümelerini]] kullanır (F1, Bölüm 6). @sec:zn-lagrange ve @sec:zn-hensel tam sayı katsayılı polinomları ve bunların okulda öğretildiği gibi $x - a$ ile uzun bölmesini kullanır.
